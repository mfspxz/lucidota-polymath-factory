# ROUND ORL1-THROUGHPUT — group-commit benchmark (MEASUREMENT ONLY)

Component: ORL1 receipt log (`organelles/crates/organelle-host/src/receipt_log.rs`)
Date: 2026-11-29 · Lane: throughput, per the operator's lane definition —
"Benchmark group commit separately, preserving durability guarantees."
**No change was landed to the shipped module.** All bench code lives in a
scratch copy (`~/workspace/polymath-factory/orl1-bench-work/organelles/`,
whose `receipt_log.rs` is byte-identical to the shipped file, sha256
`0727ceb1…`); the copy's `lib.rs` gained two bench-only re-exports and a
`__bench_receipt` constructor so the bench could drive the real
append/recovery path with chain-valid receipts. Logs:
`orl1-bench.log` (preliminary), `orl1-bench3.log` (Round-3 framing grid),
`orl1-bench3b.log` (Round-3 real grid + phases), `orl1-crash.log`
(crash injection). Runners: `run-orl1-bench.sh`, `run-orl1-bench3.sh`,
`run-orl1-bench3b.sh`, `run-crash.sh`. All runs under systemd
(`orl1-bench`, `orl1-bench3`, `orl1-bench3b`), release builds.

## 0. Filesystem and load context (read the numbers against this)

- `/home/hatch` is an **overlay mount on btrfs with `fsync=volatile`**
  (`/proc/mounts`), 250 GB device, ~48-51 GB free during the runs.
- The box is shared (1.5 vCPU quota, sibling agent lanes building
  concurrently). Load average during the Round-3 runs: **21-43**. Three
  load regimes were measured for the same fsync micro-benchmark, and the
  sync cost tracks load directly:

| Run | sync_all after 1-byte write, p50 | p99 | max |
|---|---|---|---|
| Preliminary (quieter) | 17.1 ms | 88.7 ms | 202 ms |
| Round-3, first attempt | 29.7 ms | 117.8 ms | 854 ms |
| Round-3, main run | 69.3 ms | 613.7 ms | **26,642 ms** |

- `sync_all` with **no preceding write** costs **0.5 µs** (nothing dirty
  → no-op), and `fdatasync` costs the same as `sync_all` after a write
  (p50 59.4 vs 69.3 ms): the cost is flushing dirty data through the
  overlay/btrfs stack, not metadata. **fdatasync is not a shortcut.**
- Absolute records/sec therefore vary ~4× with box load; every
  conclusion below is a *ratio* (sync share, group-vs-single at the same
  moment, CPU-vs-wall) and is consistent across all three regimes.

## 1. Semantics — what "Ok" guarantees, per variant

Both variants write the identical ORL1 framing
(`magic[4] | body_len u64 LE | body`). They differ only in *when* a
record is acknowledged.

| | A — per-record sync (shipped) | B — group commit, deferred ack |
|---|---|---|
| Operation | `write_all(frame)` + `sync_all()` per record | records written as submitted (streaming, no per-record sync); **one** `sync_all` per group of G |
| Ack point | `append` returns after its own sync | a record is acked only when the sync covering its group completes |
| **"Acked ⇒ durable"** | **guaranteed** | **guaranteed — identical** |
| Crash loses | nothing acked; ≤1 torn tail record (repaired on open) | nothing acked; unacked submissions (≤ G−1 pending + in-flight group) may or may not survive — they were never acked, so the caller still owns them |
| Caller obligation | none beyond handling Err | must retain/retry unacked submissions; must not treat *submission* as durability |
| Ack latency | one sync (~p50 41-69 ms here) | group fill time + one sync (see §3: p50 similar at small G, grows with G at large sizes) |
| Group size 1 | — | degenerates to exactly A |

The one real weakening is **not** durability of acked records — it is
that B separates *submission* from *acknowledgement*. Any caller that
currently does an external effect immediately after `append` returns
(the EffectStateLog confirm pattern) must wait for the group ack, or
keep group size 1 for that path. §5 verifies the invariant by crash
injection.

## 2. Preliminary run (old matrix — labelled preliminary)

First bench pass (N=10,000/cell, sizes {128 B, 4 KiB}, groups
{1, 8, 32, 128}), stopped early when the Round-3 spec superseded it.
Completed cells, quieter box:

- fsync micro (n=1000): sync after 1-byte write p50 **17.1 ms**,
  p99 88.7 ms; fdatasync p50 14.7 ms; no-write sync 0.5 µs.
- Framing A, 128 B, N=10,000: **29.4 rec/s**, wall 340.2 s, ack p50
  22.1 ms, p99 128.9 ms. (This is the full-N group-1 anchor for §3.)

## 3. Round-3 matrix

Grid: sizes {128 B, 1 KB, 4 KB, 64 KB, 1 MB, 64 MB} × groups
{1, 16, 64, 256, 1024}, two paths — **framing** (identical syscalls over
filler bodies; isolates the sync policy) and **real** (actual
`ReceiptLog::append` for group 1; a streaming group-commit prototype
over real serialized, chain-valid receipts for group >1).
Metrics per cell: records/sec, MB/sec (body bytes), ack p50/p99,
**synchronization time as its own component** (sync_s and its share of
wall), CPU time (so durable rec/s per CPU-second is computable), peak
RSS (process VmHWM at cell end).

**N deviation, disclosed:** the spec fixes the grid, not N. The first
attempt used N=10,000 for small sizes; at load 28-43 a single group-1
cell ran ~25 minutes, so N was rescaled to **2,000** (≤4 KB), **1,000**
(64 KB), **200** (1 MB), **16** (64 MB) — p99 still rests on ~20 samples
at N=2,000, and §2 carries the N=10,000 anchor at 128 B.

### 3.1 Framing grid (rec/s; sync share of wall in parentheses)

| Size | G=1 | G=16 | G=64 | G=256 | G=1024 |
|---|---|---|---|---|---|
| 128 B | 8.1 (98.7%) | 56.8 (99.4%) | 261.9 (99.6%) | 2,659.9 (96.7%) | 6,770.3 (97.4%) |
| 1 KB | 9.1 (99.2%) | 335.8 (98.9%) | 1,097.2 (98.7%) | 4,568.2 (74.3%) | 7,209.4 (57.5%) |
| 4 KB | 16.4 (98.9%) | 298.5 (97.3%) | 853.3 (94.5%) | 1,525.3 (57.6%) | 2,697.5 (32.4%) |
| 64 KB | 18.9 (98.9%) | 225.4 (88.7%) | 419.8 (55.1%) | 556.6 (17.4%) | 503.2 (9.1%) |
| 1 MB | 13.6 (91.8%) | 41.4 (19.3%) | 67.0 (30.1%) | 66.8 (7.2%) | 177.5 (27.4%) |
| 64 MB | 0.8 (8.3%) | 1.6 (2.8%) | 0.8 (1.2%) | 1.4 (1.0%) | 0.8 (1.7%) |

Ack latency, framing (p50): one sync's cost dominates at every group
size for small records (41-121 ms — a record waits for its group's
sync, and a sync costs what a sync costs). At 64 MB, ack p50 is
0.35 s (G=1) rising to 5.3-8.6 s (G≥16): the record waits for its
group's *writes*, not its sync. MB/sec peaks: 186 MB/s (1 MB, G=1024);
~105 MB/s (64 MB, G=16). Peak RSS: 2.4 MB (≤64 KB rows), 265 MB
(64 MB row — one record + frame buffers).

CPU-vs-wall (the operator's optimization target): framing 128 B G=1
spent **1.32 CPU-s in 247.2 wall-s** (1,515 durable rec per CPU-s);
G=1024 spent ~0.01 CPU-s for the same 2,000 durable records. Per-record
sync does not burn compute — it *idles* through sync waits. Group
commit converts idle wait into throughput at zero CPU cost.

### 3.2 Real grid (real receipts; body sizes as serialized)

The natural minimal receipt body is **494 B** (not 128 B — the fixed
fields alone exceed that; the 494 B row is the realistic receipt
workload). Rows for 4 KB / 64 KB / 1 MB / 64 MB are `note`-padded to
target.

| Size | A: append (G=1) | B: G=16 | B: G=64 | B: G=256 | B: G=1024 | Recovery of the written log |
|---|---|---|---|---|---|---|
| 494 B | 18.7-19.6 rec/s | 316.3 | 1,335.1 | 1,548.0 | **3,506.0** | 1.42 s / 2,000 rec |
| 4 KB | 20.0 | 263.5 | 595.2 | 870.2 | **1,420.0** | 1.88 s / 2,000 rec |
| 64 KB | 16.2 | 73.4 | 52.4 | **86.3** | 62.5 | 6.48 s / 1,000 rec |
| 1 MB | 4.4 | 6.4 | 8.4 | 7.8 | **13.0** | 20.6 s / 200 rec |
| 64 MB | 0.12 (137.5 s/16) | 0.18 | 0.28 | **0.31** | 0.24 | **48.4 s / 16 rec** |

- Small receipts: group commit is a **17× (G=16) to 179× (G=1024)**
  throughput multiplier on the shipped append, at equal durability
  for acked records. Ack p50 stays 24-45 ms at G≤64 — the latency cost
  of grouping is small because one sync already costs that much.
- The multiplier collapses with size: ~5× at 64 KB, ~3× at 1 MB,
  ~2.6× at 64 MB — because sync stops being the cost (§4).
- Real-path sync shares (B): 96.2% at 494 B/G=16 → 0.1-1.3% at 64 MB.
- Peak RSS: 3.9 MB (494 B row) → **1.33 GB** (64 MB grouped rows —
  the harness's size-search serialization loop holding several 64 MB
  bodies; a production `append_batch` over caller-owned receipts
  would not do this, but any design that buffers whole groups of
  64 MB records in RAM would — streaming writes are mandatory at
  that size, and this bench's writer does stream).
- Durable rec per CPU-second: A at 494 B = 2,222; B G=1024 = ~50,000
  (CPU granularity 0.01 s — order-of-magnitude only). A at 64 MB =
  0.82; B G=256 = 0.96 — at 64 MB even CPU stops being free
  (19.6 CPU-s per 16 appends: serialization + hashing are real work).

### 3.3 p99 honesty note

Several grouped cells show multi-second ack p99 (e.g. framing 128 B
G=16: p99 8.7 s). These are single stalled syncs under box contention
(the fsync micro saw a 26.6 s max in the same window), not a property
of group commit: with few syncs per cell, one stall *is* the p99.
They are reported, not smoothed away.

## 4. Phase attribution for large records (independent loops)

Each phase timed on its own loop over the same receipts, so a slow
large-record cell is attributed, not assumed. (Hashing = sha256 over
the serialized body, the proxy for `Receipt::compute_id` — sha256 over
canonical JSON of the same fields; byte counts near-identical.)

| Phase | 64 KB ×1,000 (62.5 MiB) | 1 MB ×200 (200 MiB) | 64 MB ×16 (1 GiB) |
|---|---|---|---|
| Construct + serialize (harness path) | 1.207 s | 6.331 s | 68.9 s ⚠ |
| Serialize only (clean pass) | 0.108 s | 0.611 s | 4.532 s (237 MB/s) |
| Hashing (sha256) | 0.127 s | 0.761 s | 2.399 s (448 MB/s) |
| Write only (no sync) | 0.088 s | 0.456 s | 5.711 s (188 MB/s) |
| One sync after all writes | 0.400 s | 0.152 s | 1.506 s |
| **Recovery (open + verify)** | **0.747 s** | **3.715 s** | **39.4 s** |

⚠ The 64 MB construct+serialize figure is harness-contaminated: the
size-search loop serializes each 64 MB body repeatedly while the
process already held ~1 GB under memory pressure (free RAM dipped to
~0.2 GB). The clean per-phase numbers are the serialize-only /
hashing / write rows. Do not attribute 68.9 s to the module.

**Attribution verdict** (the operator's correction, answered): a slow
64 MiB append is **not** an fsync problem. Per 64 MB record, one sync
is ~0.1 s of a ~8.6 s shipped-append latency; serialization ≈0.28 s,
hashing ≈0.15 s, write ≈0.36 s, and the rest is load/memory-pressure
variance on this box. Conversely at ≤64 KB the group-1 cost *is* ~99%
sync (§3.1) — fsync dominance is a small-record fact, not a
large-record one. The sleeper cost at large sizes is **recovery**:
39-48 s to open a 1 GiB log (full read + JSON parse + re-hash per
record, ~25 MB/s effective) — paid on every host start, untouched by
any sync policy.

## 5. Crash injection (kill -9 at each durability boundary)

Writer: streaming group commit over chain-valid receipts, events
(WROTE / SYNCING / SYNCED / ACK) flushed per line; driver kills at the
boundary, then the real `ReceiptLog::open` recovery runs. Invariant:
**acked ⊆ durable, and recovery loads exactly the durable prefix**
(contiguous, chain-verified).

| Scenario | Kill point | Acked at kill | Durable after recovery | Verdict |
|---|---|---|---|---|
| 64 KB, G=16 | mid-batch (2nd batch half-written) | 16 | 32 | **PASS** |
| 64 KB, G=16 | mid-sync (after SYNCING, before SYNCED) | 16 | 32 | **PASS** |
| 64 KB, G=16 | post-sync, pre-ack | 16 | 32 | **PASS** |
| 1 MB, G=16 | mid-sync | 16 | 32 | **PASS** |
| 64 KB, G=1 | mid-sync | 1 | 2 | **PASS** |
| 64 KB, G=1 | post-sync, pre-ack | 1 | 2 | **PASS** |

In every scenario the second batch was fully recovered although never
acked — correct `kill -9` semantics: process death does not drop the
OS page cache, so written records survive; the fsync boundary is what
a *machine* crash would enforce, and the ack discipline (never ack
before the covering sync returns) is what the post-sync-pre-ack
scenario pins: batch 2 was durable-but-unacked, and no acked record
was ever lost. Recovery outcome was `Loaded` (chain verified) in all
six — no torn frame occurred, because kills landed at event
boundaries between frame writes. **Limitation, stated:** no
`Repaired` (torn-tail) case was produced by this run; torn-tail repair
is covered by the module's own tests (round 1:
`torn_tail_truncated_on_reopen`), not by this injection pass. A
mid-frame kill needs sub-millisecond timing at 64 KB and is a
follow-up if that path wants injection coverage of its own.

**Negative result (harness, not module):** the first crash pass failed
6/6 — the bench writer started `seq` at 0 and recovery *correctly
refused the chain* ("non-monotonic seq 0 at offset 0: corruption —
refusing to load"). The module's fail-closed recovery caught an
invalid chain exactly as designed; the writer was fixed to start at
seq 1 and all scenarios re-ran green. Recorded here because the
failure is evidence *for* the recovery path.

## 6. Recommendation

**Land group commit — as an opt-in batch API for small records, not
as a change to `append`'s contract.**

1. **Worth it, decisively, at receipt sizes (≤4 KB):** 17-179×
   durable throughput on this box at identical acked-durability,
   near-zero CPU cost, ack p50 unchanged at G≤64. Sweet spot
   **G=64-256**: 494 B receipts hit 1,335-1,548 rec/s (vs 19.6
   shipped); G=1024 adds little over G=256 except ack-latency tail.
2. **Not a large-record fix:** at 64 KB the gain is ≤5×, at 64 MB
   ~2.6×, and sync is <1.3% of those cells. If large records ever
   matter, the targets are serialization and **recovery**
   (39-48 s/GiB on every open) — separate work, separately measured.
3. **API shape:** `append_batch(&[Receipt]) -> Result<BatchAck>` (one
   write of the concatenated frames, one sync, ack = the batch's
   head id) alongside the existing per-record `append`, default
   unchanged. Callers that act on durability (effect confirms) keep
   per-record append or await the batch ack.
4. **Cost estimate:** the bench prototype's grouping engine is ~60
   lines; a production version with the ack type, error semantics
   (partial-batch failure = fail-closed, mirroring `__test_break`
   behaviour), and tests ≈ **+60-90 LOC** in `receipt_log.rs`, plus
   host plumbing to surface batch acks — the plumbing, not the sync,
   is the real cost, because the host currently treats `append`'s
   return as synchronous truth.
5. **Do not** pursue fdatasync (measured: no cheaper here), and do
   not weaken the ack discipline to "ack on write" — §5 is the
   evidence that the deferred-ack form loses nothing.

## 7. Round verdict

- Semantics table: **recorded** (§1) — acked-durability identical
  across variants; the submission/ack split is the only weakening,
  named explicitly.
- Matrix: **complete** — 30 framing cells + 25 real cells + fsync
  micro in three load regimes + N=10,000 preliminary anchor.
- Phase attribution: **complete** — fsync dominance proven for small
  records and *disproven* for 64 MB; recovery identified as the
  large-record cost.
- Crash injection: **6/6 PASS** (after a harness bug that the
  module's own recovery correctly caught — §5).
- Code changes to the shipped module: **none** (measurement lane).
- Optimization target (durable rec/s per unit compute): group commit
  raises it ~25× at receipt sizes (2,222 → ~50,000 per CPU-s) because
  the shipped path spends its time waiting, not computing.
