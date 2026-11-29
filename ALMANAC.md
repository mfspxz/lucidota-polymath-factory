# THE TUNER'S ALMANAC — Polymath Factory / Kernel-Bench standing reference

*Stood up 2026-11-29 by operator order. Standing reference of
measured runs: what was executed, on what dataset, with what result.*

## Rules of this book

1. **Entries come only from measured runs.** A result enters when a lane
   executed it on this box or on estate data and left a report file.
   If it hasn't run, it is not an entry — it is a queue item
   (ALMANAC-QUEUE.md).
2. **Literature claims never enter as numbers.** A paper's figures may be
   named as claims, labelled LITERATURE-ONLY, and never used as a tuning
   value. Author-reported competitor numbers are claims, not data.
3. **Every entry names its dataset, its conditions, and its date.**
   A number without its dataset and box is a rumour.
4. **Evidence states:** MEASURED-HERE (executed on this box / estate
   data, report cited) · REPORT-BACKED (a signed estate report states
   it; not independently re-run by the almanac keeper) · LITERATURE-ONLY
   (from a paper; unverified here) · AWAITING-BENCH (entry reserved,
   sweep designed, no numbers yet — knobs listed, cells empty).
5. **Failure modes are part of the entry.**
6. Lanes update this file as results land; the queue file tracks what
   has not yet earned an entry.

**Reference box for all entries below:** this VM — 1.5 shared CPUs,
~6 GB RAM, noisy neighbours; all runs under systemd, 2026-11-29.
Treat throughput figures as ±2× run-to-run at large scales and up to
~6× at small ones (see Entry 5's caveat); correctness figures
(deltas, digests, counts) are exact.

Entry template (fixed): Name · One-line purpose · Reach for it when ·
Knobs · Measured behaviour · Failure modes / defect classes · Evidence
state · Source.

---

## Entry 1 — PageRank, four implementations, one definition

**Purpose:** rank nodes by stationary visit probability of a damped
random walk.

**Reach for it when:** you need an importance ordering over a directed
graph (Mneme knowledge graph is the estate consumer) — and you have
verified *which* PageRank your library actually computes (see failure
modes: three of four arms compute three different fixed points).

**Knobs**

| Knob | Values in measured runs | Measured effect |
|---|---|---|
| Implementation | independent f64 reference · graphapp (f32 actor) · petgraph 0.8.3 · rustkernel-graph (source + oracle proxy, not executed) | Different fixed points — table below |
| Damping d | 0.85 (all measured runs) | Sweep {0.5, 0.85, 0.95} designed (kernel-bench PLAN §3), not yet run |
| Dangling mode | leaky vs redistributed | Entry 2 |
| Tolerance | ref iterated to max-change < 1e-13 (32–176 iterations) | graphapp fixed tick counts (200–300) matched ref to ≤8.5e-9 where semantics agree |

**Measured behaviour** (differential vs the independent reference;
datasets: karate 34 n / 156 directed edges / 0 dangling · Langville–Meyer
11-node / 17 edges / 1 dangling · synth10k 10,000 n / 40,000 edges /
168 dangling, seed 2501)

| Arm | Karate max Δ (top-10) | LM11 max Δ | synth10k max Δ (top-10) | Mass Σ | Wall time, synth10k |
|---|---|---|---|---|---|
| graphapp (leaky) | 8.48e-9 (10/10) | 6.02e-2 — *all* of it the dangling leak; matches leaky oracle to 1.03e-7 | 4.16e-5 (10/10); matches leaky oracle to 6.14e-11 | 0.843 (LM11) · 0.917 (synth) | 2.11 s / 200 ticks |
| petgraph 0.8.3 | **1.29e-3 (8/10)** | 3.29e-3 (10/10) | 1.61e-6 (10/10) | renormalized to 1 each iteration | **123.7 s / 100 iters (~117× graphapp per iteration)** |
| rustkernel-graph | not executed (build blocked: `ringkernel-core 0.4.2` absent from local cargo cache, crates.io unreachable) | predicted vs ref 2.93e-1 via gather oracle | predicted top-10 overlap **0/10** | predicted Σ = 1.1935 on LM11 (mass *created*) | — |
| reference (f64, redistributed) | — (definition) | — | — | 1 exactly | ~instant (32 iterations) |

**Failure modes / defect classes**
- **petgraph's teleport term is nonstandard:** every non-predecessor
  receives a rank-weighted teleport `(1−d)·x[w]/N` instead of the
  uniform `(1−d)/N`, then the vector is renormalized — a different
  fixed point, worst exactly on small curated graphs (karate top-10
  8/10 with *no* dangling nodes). Proven by a transcribed clone
  reproducing its output bit-exactly (max Δ = 0.0). **Do not use
  petgraph `page_rank` as a reference arm.**
- **Transposed iteration (rustkernel-graph):** sums over out-neighbours
  with the neighbour's out-degree (the `A·D⁻¹` gather form) — ranks
  nodes by the importance of what they point *to*. Its own tests are
  structurally blind: a 4-node cycle has in = out per node, and karate
  is symmetric, so all variants coincide there. **Symmetric fixtures
  cannot detect transposition — always include an asymmetric,
  dangling-bearing set.**
- **Leaky dangling semantics (graphapp, deliberate):** Entry 2.
- Each arm passed its own test suite. Only differential execution
  against an independent reference separated them.

**Evidence state:** MEASURED-HERE (rustkernel arm: source-proven +
oracle-quantified, execution blocked — stated, not hidden).
**Source:** `~/workspace/polymath-factory/DIFF-PAGERANK.md` (signed,
sha256 d3697cba…); harness `~/workspace/polymath-factory/diff-pagerank/`.

---

## Entry 2 — Dangling-node semantics: leaky vs redistributed, and the normalize shortcut

**Purpose:** decide what a PageRank walk does at a node with no
out-edges — and what it costs.

**Reach for it when:** your graph has dangling vertices (estate graphs
do: the Mneme KG's dangling object edges are exactly this shape) and a
consumer is about to treat ranks as canonical.

**Knobs**

| Knob | Values | Measured effect |
|---|---|---|
| `DanglingMode` (graphapp `PageRank::from_edges_with_dangling`) | `Leaky` (default) / `Redistribute` | Tables below |
| Mailbox capacity C | any (fixtures ran with 0 drops) | Redistribution costs O(N) messages per dangling vertex per tick (60 dangling × 120 nodes = 7,200 extra msgs/tick on the synthetic); leaky costs O(0) |

**Measured behaviour** (each variant also verified against its own
independent f64 reference, < 1e-4 — the divergence is semantics,
not bugs; d = 0.85)

| Dataset | Leaky total mass | Redistributed total | Max abs Δ | L1 | Top-10 overlap |
|---|---|---|---|---|---|
| Karate (0 dangling) | 1.0 | 1.0 | **0.0 exactly** | 0.0 | 10/10 |
| Synthetic (120 n, 60 dangling = 50%, 200 ticks) | **0.261681** (73.8% of mass leaked) | 1.000000 | 0.012615 | 0.738319 | 10/10 |

Hand-solved closed forms, pinned as tests (d = 0.85, 300 ticks,
tolerance 1e-5): 2-node 0→1 — leaky [0.075, 0.13875] (Σ 0.21375),
redistributed [0.350877…, 0.649123…] (Σ 1.0); 3-node chain — leaky
[0.05, 0.0925, 0.128625] (Σ 0.271125).

**The normalize shortcut (operator's observation, verified on the
closed forms):** under uniform teleportation and uniform dangling
redistribution, the converged leaky vector is a positive scalar
multiple of the standard vector — **normalizing the leaky result
recovers the standard distribution**: 0.075 / 0.21375 = 0.350877…,
exactly the redistributed closed-form value. So the O(N)-per-dangling
redistribution traffic is unnecessary *when only the normalized
distribution is consumed*, assuming exact arithmetic and lossless
delivery. Top-10 *membership* was identical under both semantics on
every measured set — the head is robust; absolute values, mass, and
the tail are not.

**Failure modes / defect classes**
- Treating leaky ranks as probabilities on a dangling-heavy graph:
  73.8% of the mass is simply gone at 50% dangling.
- The equivalence needs lossless delivery: dropped contribution
  messages (mailbox overflow) break the proportionality. At-scale
  zero-drop verification is queued (ALMANAC-QUEUE).
- Any consumer of *unnormalized* mass still needs redistribution.

**Evidence state:** MEASURED-HERE.
**Source:** `~/workspace/polymath-factory/GRAPHAPP-FIXTURES.md`;
equivalence first stated by the operator 2026-11-29 and recorded in
`~/workspace/polymath-factory/REDTEAM-WAVE2-ERRATA.md`.

---

## Entry 3 — Cone recompute (self-correcting graph / WAK primitive)

**Purpose:** propagate an evidence correction through a conclusion
graph by recomputing only the affected dependency cone, with
invalidation conditions carried on the conclusions themselves.

**Reach for it when:** derived knowledge must stay consistent with
evidence without recomputing the whole graph per correction — and
you can state each conclusion's dependencies explicitly.

**Knobs**

| Knob | Values in measured run | Measured effect |
|---|---|---|
| Dependencies per conclusion | 3 (previous layer / previous two / any earlier) | Cone overlap + skip connections in the scenario |
| Conclusion granularity | fine-grained integer fold (mod 1009, avalanche) | Value-stability pruning ≈ 0 benefit (see failure modes) |
| Mailbox capacity | 16 (drops impossible by construction: ≤3 updates/actor/tick) | 0 drops |

**Measured behaviour** (graphapp substrate, unmodified engine; seeded
scenario seed 2501: 200 evidence + 8 layers × 160 conclusions =
1,280 conclusions / 1,480 actors; one correction to the median-cone
evidence node, 401 conclusions downstream)

| Measurement | Result |
|---|---|
| Build to fixed point | 9 ticks; 1,280 recompute events (each conclusion exactly once) |
| Recomputed after correction | **401 of 1,280 (31.3%)**; 603 recompute events — **52.9% fewer than full recomputation** |
| Conclusions untouched | 879 of 1,280 (**68.7%**) |
| Recomputes outside the cone | **0 — locality exact** |
| Differential vs from-scratch oracle | **0 mismatches at all 1,480 nodes** (regional ≡ full recompute) |
| Settle time | 10 ticks (one layer per tick, snapshot isolation) |
| Journal determinism | Sequential vs parallel-4: identical digest sequences, values, recompute counts (final digest `3ed35f715b99daaf…`) |
| Suite | 22/22 tests pass under systemd |

**Failure modes / defect classes**
- **Locality ≠ wall-clock (yet):** the engine still visits every actor
  every tick. The saving measured is recompute *events*, not time.
  Active-set scheduling is the named follow-up (queue).
- **Wavefront double-recompute:** 603 events for 401 nodes (1.50
  events/node) — a node whose dependencies sit in different layers
  can recompute on a partial wave, then again. Final values still
  equal the oracle; a level-synchronous schedule would give 1.0.
- **Value-stability pruning is workload-dependent:** with an avalanche
  conclusion function, a changed input reproduces the same value with
  probability ≈ 1/1009, so almost nothing prunes. Coarser conclusions
  (thresholds, categories) are where the halt rule pays — unmeasured.
- Invalidation conditions here are version-equality only; DAG only;
  corrections are host events (provenance not yet in-graph).

**Evidence state:** MEASURED-HERE.
**Source:** `~/workspace/polymath-factory/SPIKE-SELFCORRECT.md`;
code `~/workspace/kernel-bench/graphapp/src/selfcorrect.rs`.

---

## Entry 4 — Actor-substrate determinism under adversarial overflow (graphapp)

**Purpose:** a tick-based actor graph engine whose journal is
bit-identical across backends and thread counts — the property every
future backend (CUDA included) is verified against.

**Reach for it when:** you need executions that replay to identical
journal digests across backends and thread counts, including under
mailbox overflow. The journal is an unkeyed hash chain: it shows two
runs agree; authenticity needs a pinned anchor held outside the
artifact (failure modes, below).

**Knobs**

| Knob | Values probed | Measured effect |
|---|---|---|
| Backend | Sequential / Parallel-1 / Parallel-2 / Parallel-4 | Journal digest sequences identical in every configuration |
| Mailbox capacity C | 4 (forced overflow) vs 64 | Determinism held *with overflow active* (below) |
| Overflow policy | drop + count (never overwrite, never block) | Drops are counted on the destination header and in `dropped_total` — but see the journal accounting gap below |

**Measured behaviour** (adversarial probes, red team, executed —
not argued)

| Probe | Condition | Result |
|---|---|---|
| Determinism under overflow (Ledger fan-in) | C=4, 66 drops active | Sequential journal **equals** parallel-4 journal — attack REPELLED |
| Determinism under overflow (PageRank star) | C=4, 231 drops | Sequential journal **equals** parallel-4 — REPELLED |
| Determinism under generation flip | Legal between-tick `generating` flip | Journals identical — REPELLED |
| Bench differential (PageRank, 100k actors / 1M edges) | 53 ticks compared | Digest sequences identical across seq / par-1 / par-4 (`06596d65…`), zero drops |

**Failure modes / defect classes (all CONFIRMED by the same red team —
the evidentiary story around the determinism is weaker than the
determinism itself; hardening lane in flight)**
- **Fold incompleteness:** each class's `state_fold` omits fields
  (Ledger: violation flag, hlc_last; PageRank: deg_out; Counter:
  last/forwarded) — identical journal does **not** imply identical
  full state.
- **Unkeyed journal chain:** fabrication, tail truncation, and
  rewrite-with-recomputed-digests all pass `verify_chain`. Tamper
  evidence covers naive edits only; completeness needs a pinned
  anchor held outside the artifact.
- **Journal drop under-reporting:** injection and construction
  (on_init) drops appear in no journal record — a journal-only audit
  certifies zero drops for runs that dropped messages.
- **Debit-at-emit + drop-on-overflow destroys value:** Ledger pattern
  under fan-in overflow ended at 15,300 of 16,000 endowed; `inject()`
  mints value (one injected transfer credited 5,000 with no debit).
  Conservation is exact only at zero drops (Entry 5's test conditions).

**Evidence state:** MEASURED-HERE.
**Source:** `~/workspace/polymath-factory/REDTEAM-WAVE2.md` (signed,
sha256 747e5a0d…) + `~/workspace/polymath-factory/REDTEAM-WAVE2-ERRATA.md`;
`~/workspace/kernel-bench/graphapp/BUILD-REPORT.md`.

---

## Entry 5 — Graphapp tick throughput & footprint (CPU reference)

**Purpose:** what the CPU reference substrate costs per actor and
per tick, honestly, on a small shared box.

**Reach for it when:** sizing a deployment (tiny ↔ huge) or deciding
whether a workload fits the CPU reference before a GPU backend exists.

**Knobs**

| Knob | Values measured | Measured effect |
|---|---|---|
| Backend / workers | sequential · parallel-1 · parallel-4 | Sweep below — ordering *unstable* between repeats on this box (variance caveat) |
| Mailbox capacity C | 64 (16 = HARNESS-LIMIT) | Footprint 332 B/actor (C=64, bench-measured) vs **140 B/actor (C=16)**, from the crate's spec tests — the bench binary hardcodes C=64, so C=16 throughput is not bench-expressible) |

**Measured behaviour** (PageRank, synthetic seed 2501, out-degree 10,
C=64, 50 measured ticks, 3 repeats per cell, zero drops in all 27 runs;
sweep 2026-11-29 under heavy contention — load average 19.7→31.3 on
4 cores; full table in `BENCH-SMOKE-GRAPHAPP.md`)

| Actors (edges) | Backend | Ticks/s median | Ticks/s range | Msgs/s median |
|---|---|---|---|---|
| 1,000 (10k) | Sequential | 1990.9 | 433–2757 | 19.91M |
| 1,000 (10k) | Parallel-1 | 790.1 | 522–805 | 7.90M |
| 1,000 (10k) | Parallel-4 | 166.2 | 124–181 | 1.66M |
| 10,000 (100k) | Sequential | 162.6 | 132–166 | 16.26M |
| 10,000 (100k) | Parallel-1 | 79.0 | 67–265 | 7.90M |
| 10,000 (100k) | Parallel-4 | 42.7 | 14–61 | 4.27M |
| 100,000 (1M) | Sequential | 3.2 | 3.0–5.5 | 3.20M |
| 100,000 (1M) | Parallel-1 | 3.7 | 3.3–4.4 | 3.73M |
| 100,000 (1M) | Parallel-4 | 2.5 | 2.2–4.1 | 2.55M |

Journal head digests (hash-chained; identical across all backends and
repeats at each scale): 1k `744ee746…`, 10k `8658e89a…`, 100k
`6ba45e09…`. Note the 100k digest differs from the original
BUILD-REPORT's `06596d65…` because hardening fix P3 changed the journal
record contents (cumulative `dropped` folded into every record);
cross-era digest equality is not expected — determinism is within-build
and held 27/27.

Footprint (measured via `bytes_per_actor()`): PageRank 332 B (C=64) /
140 B (C=16); Ledger 1,640 B; Counter 352 B. Ledger conservation test
conditions: 64 accounts × 120 ticks, Σ balances = 64 × 10,000 exactly
after drain, >4,000 transfers, zero violations, zero drops.

**Failure modes / defect classes**
- **Variance dominates throughput on this box:** the 2026-11-29 sweep
  (3 repeats/cell, load 19.7→31.3) measured repeat spreads of 1.3–1.9×
  at 100k actors, 1.3–4.3× at 10k, and up to 6.4× at 1k (where runs are
  18–115 ms and thread overhead dominates; parallel-4 is the *slowest*
  backend at 1k). Backend ordering inverted between repeats at every
  scale, and the 100k medians (2.5–3.7 ticks/s) sit below the original
  4.6–8.2 single-run band — contention, not regression: digests stayed
  bit-identical and drops stayed zero. Quote 100k ticks/s as a
  **2.2–5.5 band across backends and repeats, conditions attached**;
  the stable outputs are digest equality and drops.
- RustGraph's published H100 figures (5.50 Gmsg/s etc.) are
  **LITERATURE-ONLY / UNVERIFIED** — proprietary code, never cited
  here as targets.

**Evidence state:** MEASURED-HERE.
**Source:** `~/workspace/kernel-bench/graphapp/BUILD-REPORT.md` §3;
sweep update `~/workspace/polymath-factory/BENCH-SMOKE-GRAPHAPP.md`
(2026-11-29).

---

## Entry 6 — Group commit for append-only receipt logs (ORL1) — MEASURED-HERE

**Purpose:** amortize per-record fsync across a batch without
acknowledging durability before synchronization completes — the
throughput question for every receipt/effect log in the estate.

**Reach for it when:** a writer's durability cost is dominated by
sync-per-record and the workload can batch — measured against the
standing metric: **durable records per second per unit of compute.**

**Knobs (sweep designed by operator spec, 2026-11-29; run 2026-11-29 — `ROUND-ORL1-THROUGHPUT.md`)**

| Knob | Sweep values |
|---|---|
| Record size | 128 B · 1 KB · 4 KB · 64 KB · 1 MB · 64 MB |
| Group size | 1 · 16 · 64 · 256 · 1,024 |
| Measured per cell | records/s · MB/s · p50/p99 latency · peak RAM · CPU time beside wall time · **phase timing independently: serialization, allocation, hashing, writing, synchronization, recovery** |
| Crash injection | kill writer mid-batch / mid-sync / post-sync-pre-ack → recover → verify: acknowledged ⊆ durable; recovery loads exactly the durable prefix |

**Measured behaviour (real path, chain-valid receipts; 2026-11-29):**

At receipt size (494 B natural body), shipped per-record append
(A) vs group commit (B), records/sec:

| Path | G=1 (A) | G=16 | G=64 | G=256 | G=1024 |
|---|---|---|---|---|---|
| 494 B | 18.7–19.6 | 316.3 | 1,335.1 | 1,548.0 | **3,506.0** |

Group commit is a **17× (G=16) to 179× (G=1024)** multiplier at
identical acked durability; ack p50 is unchanged at G≤64 (24–45 ms —
one sync already costs that much). Sweet spot G=64–256.

The multiplier **collapses with record size**, because sync stops
being the cost (sync share of wall: ~99% at ≤4 KB, <1.3% at 64 MB):

| Size | A (G=1) | Best B | Multiplier |
|---|---|---|---|
| 4 KB | 20.0 | 1,420.0 (G=1024) | ~71× |
| 64 KB | 16.2 | 86.3 (G=256) | ~5× |
| 1 MB | 4.4 | 13.0 (G=1024) | ~3× |
| 64 MB | 0.12 | 0.31 (G=256) | ~2.6× |

**Durable records per second per CPU-second** (the standing metric):
~2,222 (A, 494 B) → ~50,000 (B, G=1024) — **~25×** — because the
per-record path spends its time *waiting* on syncs, not computing
(framing 128 B G=1: 1.32 CPU-s in 247.2 wall-s). At 64 MB even CPU
stops being free (serialization + hashing are real work).

Phase attribution (independent loops): a slow 64 MiB append is NOT
an fsync problem (~0.1 s of ~8.6 s is sync; serialize ≈0.28 s,
hash ≈0.15 s, write ≈0.36 s per record, rest is load variance) —
fsync dominance is a small-record fact. `fdatasync` is NOT cheaper
than `sync_all` here (p50 59.4 vs 69.3 ms); a no-write sync is a
0.5 µs no-op — the cost is flushing dirty data. Crash injection at
every durability boundary: **6/6 PASS** (acked ⊆ durable; recovery
loads exactly the durable prefix; the post-sync-pre-ack batch was
durable-but-unacked, never acked early).

**Environment caveats — ratios, not absolutes:** `/home/hatch` is an
overlay mount on btrfs with `fsync=volatile`; box load during the
runs was 21–43 on a 1.5-vCPU shared box; a 1-byte-write sync's p50
moved 17.1 → 69.3 ms across load regimes (max 26.6 s), so absolute
rec/s vary ~4× with load. Every figure above is a same-moment ratio
or a range, consistent across three load regimes.

**Landed:** group commit shipped as the opt-in `append_batch` /
`PendingBatch` API in `organelle-host/src/receipt_log.rs` (commit
641e58d) with deferred-ack `BatchAck` semantics identical to
`append` for acked records; `append` itself unchanged. Host call
sites assessed, not migrated (see ROUND-ORL1-GROUP-COMMIT.md).

**Failure modes / defect classes (already proven in this code,
independent of the bench)**
- Writer/reader cap asymmetry: append accepted records recovery
  rejected (fixed, commit c39dd48 — writer now rejects
  > MAX_RECORD_BYTES before writing; at-cap appends and reloads).
- Mid-file corruption silently truncating valid records on recovery
  (fixed, same commit — only a torn *final* line is a crash artifact;
  anything else refuses, file unmodified).
- Acknowledging durability before synchronization completes — the
  anti-pattern this entry's metric exists to catch.

**Evidence state:** MEASURED-HERE.
**Source:** `~/workspace/polymath-factory/ROUND-ORL1-1.md`,
`~/workspace/polymath-factory/ROUND-ORL1-2.md`,
`~/workspace/polymath-factory/ROUND-ORL1-THROUGHPUT.md`; sweep spec =
operator Round 3 directive, 2026-11-29.

---

## Entry 7 — ORL1 recovery cost: opening a large log is the bottleneck — MEASURED-HERE

**Finding:** the large-record cost in the ORL1 receipt log is not
writing and not syncing — it is **recovery**. Opening a 1 GiB log
(16 records × 64 MB) costs **39–48 s** (39.4 s phase loop; 48.4 s in
the real-grid recovery column): recovery reads, JSON-parses, and
re-hashes every record (~25 MB/s effective) and is paid **on every
host start**, untouched by any sync policy. Smaller logs for scale:
2,000 receipts at 494 B recover in 1.42 s; 1,000 × 64 KB in 6.48 s;
200 × 1 MB in 20.6 s.

**Reach for it when:** a host with a large receipt/effect log starts
slowly, or anyone proposes fixing large-record pain with sync
policy — the measured bottleneck is elsewhere.

**Failure mode it names:** startup latency grows linearly with total
log bytes at ~25 MB/s; no checkpoint/skip mechanism exists in the
format today (anchors verify the chain but do not shorten the scan).

**Evidence state:** MEASURED-HERE. **Fix not yet designed** —
candidates (none measured): anchor-checkpointed partial scans,
parallel re-hash, a cheaper per-record integrity check on the
recovery path.
**Source:** `~/workspace/polymath-factory/ROUND-ORL1-THROUGHPUT.md`
§3.2, §4 (2026-11-29).

---

## Entry 8 — Louvain community detection, two arms, one ruler

**Purpose:** partition an undirected graph into communities
maximizing modularity Q_γ.

**Reach for it when:** concept clustering over the estate KG
(Mneme) — after reading the failure modes: the obtainable Rust arms
differ more in their constructors and optimizers than in their
claims, and every partition here was rescored by one shared ruler
(harness weighted Newman–Girvan modularity), never by its own
crate's number. The ruler agreed with both crates' internal Q to
all printed digits on every cell.

**Knobs**

| Knob | Values in measured runs | Measured effect |
|---|---|---|
| Implementation | rust-igraph 0.7.0 · scirs2-graph 0.6.5 | Different optima, different determinism (below) |
| Resolution γ | 0.5 / 1.0 / 1.5 / 2.0 (karate) | Communities 2 / 3–4 / 5 / 8 — monotone, as theory predicts |
| Node order (seed) | 0 / 2501 (rust-igraph has no pure node-id order mode) | Karate γ=1: Q 0.395217 (seed 0) vs **0.418803** (seed 2501); partitions differ, NMI 0.894673 |
| Weights | unweighted / Zachary weights | Weighted γ=1: Q 0.417290, 3 communities |

**Measured behaviour** (2026-11-29, EXPERIMENT-BATCH-1; karate 34 n /
78 e · SNAP email-Eu-core 1,005 n / 25,571 directed e · estate KG
78,817 n / 77,513 simple e)

- Karate γ=1 gate (Q within ±0.005 of 0.4188, count ∈ {3,4,5}):
  rust-igraph PASSES at seed 2501 and weighted; seed 0 lands in a
  local optimum 0.0236 below. scirs2 FAILS (Q 0.370726, 7
  communities).
- EUCORE γ=1: rust-igraph Q 0.417050 / 27 communities, NMI vs
  department labels 0.605583; scirs2 Q 0.382216 / 40 communities,
  NMI 0.689136; cross-NMI 0.798551. The PLAN cross-implementation
  agreement gate (ΔNMI ≤ 0.05) is DISPROVEN (Δ = 0.0836). Lower
  modularity, closer to ground truth — scirs2's partition is the
  better clustering of the two by NMI.
- Estate KG: Q = 0.988811, 1,452 communities, 6 levels — the
  verified KG is near-disconnected; that Q is a property of the
  graph, not an achievement of the optimizer.
- Ground-truth karate factions score Q = 0.391438 (weighted) under
  the ruler — the true split is not the modularity optimum.

**Failure modes / defect classes**

- **Constructor dominates kernel:** rust-igraph's graph build is
  quadratic-ish in E — KG cell wall 236.961 s vs Louvain kernel
  0.083 s (eucore: 13.964 s vs 0.009 s). Load/build time must be
  recorded separately from kernel time or this is invisible.
- **Order sensitivity:** a seeded shuffle is part of the result;
  report the seed with the Q or the number is not reproducible.
- **Nondeterminism:** scirs2 Louvain is not run-to-run stable at
  1,005 nodes (repeat 3: Q 0.382073, different membership) though
  stable at 34. A "seed" parameter does not guarantee determinism.
- Licence: rust-igraph declares GPL-2.0-or-later — fine for an
  internal harness, a decision for any production linkage. scirs2's
  stack cost 17m14s of compile for one function.

**Evidence state:** MEASURED-HERE.
**Source:** `~/workspace/polymath-factory/EXPERIMENT-BATCH-1.md`
§4.4; receipts `experiments/receipts.jsonl`; PLAN
`~/workspace/kernel-bench/PLAN.md` §4.

---

## Entry 9 — Connected components: the estate has an exact answer

**Purpose:** weak/strong component census; the estate consumer is
entity reconciliation (duplicate-node merging over the KG).

**Reach for it when:** you need component structure at any scale in
this estate — it is effectively free (≤ 0.7 s at 78,817 nodes) and
two independent implementations (harness DSU + petgraph, Kosaraju
≡ Tarjan) agreed on every cell in the battery.

**Measured behaviour** (2026-11-29, EXPERIMENT-BATCH-1)

- Karate WCC = 1 / largest 34. EUCORE: 20 WCC, largest **986**
  (published value, reproduced); 203 SCCs, largest 803.
- BA fixtures (seed 2501): exactly 1 component at m ∈ {1, 3},
  n ∈ {1k, 10k}, edge counts exact.
- **Estate entity reconciliation, exact known answer reproduced:**
  the same-(source_id, type) clique graph (721,193 edges) yields
  **547 non-singleton components covering 17,168 nodes; merged
  count 62,196** = 78,817 − 16,621. 0.636 s median wall, 64 MB
  peak RSS. This is the number any future reconciliation run must
  reproduce before its output is trusted.

**Failure modes / defect classes**

- Clique expansion is quadratic in group size (largest group 515 →
  132k pairs from one group); fine at this scale, the first thing
  to replace if group sizes grow.
- SCC counts on an edge list stored once (u→v) describe the stored
  orientation, not the underlying undirected graph — karate stored
  that way shows 34 singleton SCCs; gate SCC claims on directed
  data only.

**Evidence state:** MEASURED-HERE.
**Source:** `~/workspace/polymath-factory/EXPERIMENT-BATCH-1.md`
§4.1.

---

## Entry 10 — Cycle detection: planted truth, and a forest

**Purpose:** decide directed cyclicity, produce a witness, census
cyclic regions (SCCs > 1 + self-loops). Estate consumer: workflow
validation.

**Measured behaviour** (2026-11-29, EXPERIMENT-BATCH-1; fixtures =
chain DAG + k seeded back-edges, seed 2501)

- n ∈ {10, 100, 1000} × k ∈ {0, 1, 5}: 100% detection at k ≥ 1
  with a toposort witness node; zero false positives at k = 0;
  self-loop fixture detected (`self_loops: 1`, census 737 vs 736).
- **Estate KG parent hierarchy (30,264 edges): acyclic — 0 SCCs
  > 1, 0 self-loops. The hierarchy is a forest; there are no
  hierarchy cycles to repair.**

**Failure modes / defect classes**

- SCC count ≠ cycle count: planted back-edges sharing a backbone
  merge into one SCC (k = 5 → 1 SCC holding 736 cyclic nodes at
  n = 1000). Report the cyclic-node census alongside any SCC count.

**Evidence state:** MEASURED-HERE.
**Source:** `~/workspace/polymath-factory/EXPERIMENT-BATCH-1.md`
§4.2.

---

## Entry 11 — Topological sort: order is a property of the checker

**Purpose:** linear extension of a DAG. Estate consumer: Forge DAG
compilation.

**Measured behaviour** (2026-11-29, EXPERIMENT-BATCH-1; 1,000-node
seeded DAG, 1,510 edges)

- petgraph `toposort` under 3 insertion orders (as-authored,
  reversed, shuffled seed-2501): 3/3 outputs verified as valid
  linear extensions by an independent checker.
- The canonical lexicographic-Kahn order is identical across input
  orders (FNV 13125181585655641557, length 1,000) — canonicalize
  before comparing orders, or input order leaks into "the" result.
- Cyclic input (planted 1-cycle fixture) rejected with a witness.

**Failure modes / defect classes**

- A library toposort's raw output order depends on insertion
  order; any consumer diffing raw outputs across differently-built
  graphs will manufacture phantom changes.

**Evidence state:** MEASURED-HERE.
**Source:** `~/workspace/polymath-factory/EXPERIMENT-BATCH-1.md`
§4.3.

---

## Entry 12 — Hierarchical coarsening (H3): slower, smaller, and the graph decides

**Purpose:** test whether solving on a Louvain quotient graph and
refining beats solving flat — the sheaf programme's H3
(efficiency through abstraction), pre-registered in
REDTEAM-SHEAF.md §4.3 with the prediction on record that it fails
at ~79k nodes.

**Measured behaviour** (2026-11-29, EXPERIMENT-BATCH-1 §5; estate
KG 78,817 n / 77,513 e; quotient 1,452 communities / 903
inter-community edges)

- **Latency — criterion FAIL:** flat f64-oracle PageRank reaches
  L1 ≤ 1e-10 in 78 iterations / 0.030 s. Hierarchical: pure
  prolongation L1 = 1.587724 (useless); after refinement L1 =
  3e-06 but refinement takes 48 iterations vs flat's 47, wall
  0.018 s vs 0.016 s → 0.89× against a ≥ 2× bar; unamortized
  (coarsening included) 0.16× at kernel accounting. **The latency
  claim is DISPROVEN at estate scale; the pre-registered
  prediction is CONFIRMED.**
- **Memory — criterion PASS:** quotient + maps 329,716 B vs flat
  estimate 1,870,744 B → 82.4% saving (bar: 30%). Caveat: the
  quotient is nearly empty because this graph is near-disconnected
  (Entry 8); the saving is this graph's property.
- **Paths arm NOT-EXPRESSIBLE:** 0 of 1,000 sampled directed
  pairs are reachable; 16 sources reach 136 nodes total. A
  shortest-path workload needs a connected graph; this one is not.
- **Reachability over-approximation:** sound (false negatives 0)
  and useless here (mean false-positive fraction 0.9931).
- **Flat-arm cost warning:** petgraph 0.8.3 `page_rank` (100 fixed
  iterations) hit the 900 s cap on all 3 repeats on this graph —
  vs the oracle's 0.030 s to tolerance. Extends Entry 1's
  petgraph finding to estate scale.

**Reach for it when:** memory, not time, is the binding constraint
and the graph is sparse and cluster-heavy — and even then, measure
on your graph: every number above is this graph's structure
speaking.

**Failure modes / defect classes**

- Prolongation without refinement is not an approximation, it is a
  different (wrong) vector — L1 1.59 of a maximum 2.0.
- Refinement iteration counts erase the quotient's head start
  whenever the flat iteration is already cheap; coarsening pays
  only when flat iterations are expensive AND many queries
  amortize the coarsening.

**Evidence state:** MEASURED-HERE.
**Source:** `~/workspace/polymath-factory/EXPERIMENT-BATCH-1.md`
§5; protocol `REDTEAM-SHEAF.md` §4.3.

---

## Literature reference figures — LITERATURE-ONLY (appended 2026-11-29)

*The figures below are published results fetched from primary
sources. Per Rule 2 they are **claims with provenance, never tuning
values and never estate measurements**. They exist so estate numbers
can be judged against the field — under the commensurability
discipline of `~/workspace/polymath-factory/SOTA-GRAPH-TRAVERSAL.md`,
which also records which conversions are refused (msgs/s ≠ TEPS;
a tick is a full message round, not a traversal step).*

### L1 — Graph500 BFS (TEPS)

- **Leader (Nov 2024 list):** Fugaku, Kronecker scale 43, 152,064
  nodes / 7.30M cores — **204,068 GTEPS**.
- **GPU-system entry:** NVIDIA EOS DGX SuperPOD (RAPIDS cuGraph),
  scale 38, 416 DGX H100 nodes — **39,085 GTEPS**.
- **Best single node on the list:** Tianhe-HNU, scale 26, 1 node /
  64-core Xeon E7-4850 v4 — **1,845 GTEPS**.
- A 410,000 GTEPS vendor claim for the 2025 list circulates
  (NVIDIA/CoreWeave H100 cluster); not fetched in full — rumour-grade.
- **Evidence state:** LITERATURE-ONLY. **Source:** graph500.org,
  November 2024 BFS list; full table in SOTA-GRAPH-TRAVERSAL.md.

### L2 — Shared-memory framework kernels (Ligra / GAP / LAGraph / Galois)

- **Ligra (PPoPP 2013), Twitter (41M v, 1.46B e), 40-core machine:**
  BFS 0.321 s · PageRank 2.91 s/iteration · connected components
  3.86 s · Bellman-Ford SSSP 2.66 s.
- **GAP reference vs LAGraph+SuiteSparse:GraphBLAS (IPDPSW 2021),
  same 20-core Xeon E5-2698 v4 / 40 threads, GAP benchmark graphs:**
  Twitter (1,468M entries) — BFS 0.22 s (GAP) / 0.33 s (LAGraph);
  PageRank full run 15.16 s / 17.21 s; CC 0.23 s / 1.47 s; SSSP
  2.02 s / 8.54 s; triangle counting 79.58 s / 239.58 s.
  Kron (4,223M entries) — BFS 0.31 s / 0.52 s; TC 374.08 s / 917.99 s.
- **Galois BFS, Twitter: 0.461 s** on a 72-core Xeon E7-8867 v4
  machine, as measured by the Aspen paper (PLDI 2019, Table 12).
- **Evidence state:** LITERATURE-ONLY. **Source:** SOTA-GRAPH-TRAVERSAL.md
  Tables 1–5 (primary paper tables, fetched).

### L3 — GPU kernels (Gunrock, PPoPP 2016; 1× Tesla K40c)

- **BFS:** kron_g500-logn21 19.15 ms (9,510 MTEPS) · soc-orkut
  47.23 ms (4,503 MTEPS) · roadnet-CA 31 ms (178 MTEPS).
- **SSSP:** kron21 222.7 ms (818 MTEPS). **PageRank:** 176 ms per
  iteration (kron21 and soc-orkut). **CC:** soc-orkut 252.9 ms ·
  kron21 428.9 ms.
- **Evidence state:** LITERATURE-ONLY. **Source:** Gunrock Table 3,
  via SOTA-GRAPH-TRAVERSAL.md.

### L4 — Library-scale figures (igraph / NetworKit)

- **timlrx graph-benchmarks v2 (2020), GCP n1-standard-16:**
  web-Google (876k v, 5.1M e) — igraph PageRank 2.42 s, CC 1.38 s,
  SSSP 0.41 s; NetworKit PageRank 0.10 s. Pokec (30.6M e) —
  NetworKit PageRank 0.20 s vs igraph 59.55 s (gap is mostly
  stopping rules/formulation, not edge rate — see discipline note
  in SOTA-GRAPH-TRAVERSAL.md Table 3).
- **NetworKit paper (2016):** connected components on
  soc-LiveJournal in 5 s (2×8-core Xeon E5-2680).
- **Evidence state:** LITERATURE-ONLY. **Source:** SOTA-GRAPH-TRAVERSAL.md.

### L5 — Graph-database traversal latency (service latency, not kernel throughput)

- **Neo4j 5.26:** 1-hop ≈1.3 ms, 3-hop ≈1.6 ms (p50, net of
  transport floor). **Memgraph 2.22:** 1-hop below its 0.45 ms
  floor, 3-hop ≈0.6 ms net. Dataset SNAP cit-HepTh (27,769 v,
  352,768 e), local containers capped at 256 MB RAM, single
  independent 2026 benchmark.
- **Evidence state:** LITERATURE-ONLY. **Source:** SOTA-GRAPH-TRAVERSAL.md
  Table 6. Never average these into kernel-throughput comparisons.

---

*End of seeded entries (2026-11-29). Everything else the programme
intends to measure lives in ALMANAC-QUEUE.md until it has numbers.*
