# BENCH-SMOKE-GRAPHAPP — graphapp scaling sweep

**Date:** 2026-11-29 (~09:57–10:01 UTC). **Crate:** `~/workspace/kernel-bench/graphapp`
— source READ-ONLY throughout; nothing in the crate was edited.
**Harness:** the shipped bench binary `graphapp-bench` (`src/bin/bench.rs`).
**Execution:** release build + sweep both run as systemd units
(`bench-smoke-build`, `bench-smoke-sweep`) per the ancestry rule.
Raw evidence: `~/workspace/polymath-factory/bench-smoke/results.tsv` +
`bench-smoke/runs/a{1000,10000,100000}-r{1,2,3}.log`.

## Method, and the harness facts that shape the table

- One bench invocation runs **all three backends** (sequential, parallel-1,
  parallel-4) over the same synthetic graph (splitmix64, **seed 2501**,
  out-degree 10) and **asserts in-process** that the three full journal hash
  sequences are identical; it exits non-zero if they differ. One invocation =
  one repeat covering all three backends.
- Configuration per run: 3 warmup ticks + 50 measured ticks; the journal
  compared spans 54 records. Ticks/s is over the 50 measured ticks.
- **Binary freshness:** the pre-existing release binary (09:13 UTC) predated
  `src/lib.rs` / `src/merge.rs`; it was rebuilt from the unmodified source
  before the sweep (binary sha changed, 595,968 → 603,640 B).
- **Mailbox capacity C=16 is HARNESS-LIMIT.** C is the const generic
  `Engine::<_, _, 64>` hardcoded in `src/bin/bench.rs`; there is no CLI flag.
  Expressing C=16 would require editing the crate, which this mission forbids.
  All nine C=16 cells are recorded HARNESS-LIMIT below, not skipped.
- **Timeout policy:** 600 s per invocation (`timeout -k 10 600`); a kill by
  timeout records TIMEOUT-CAP, a SIGKILL otherwise records OOM-CAP.
  **Neither occurred** — the slowest single backend run was 22.6 s.
- **Contention, stated plainly:** this box was running ~15 other lanes during
  the sweep. Load average (1-min) rose from **19.7 to 31.3 on 4 cores** across
  the nine invocations. These are contended-box numbers; the spread column is
  part of the result, not noise to hide.
- Minor instrument note: the runner's per-invocation wall-clock column failed
  (empty in the TSV); per-backend elapsed times printed by the bench itself
  are the authoritative timings and are what ticks/s derives from.

## Determinism verdict — PASS, 27/27

The journal is hash-chained, so the head digest identifies the whole
sequence. Final head digest (16-hex prefix as printed by the harness) was
**identical across all 3 backends and all 3 repeats at every scale**:

| Actors | Head digest (prefix) | Matching runs |
|---|---|---|
| 1,000 | `744ee746e83b5803` | 9/9 |
| 10,000 | `8658e89a6f7db882` | 9/9 |
| 100,000 | `6ba45e094235b654` | 9/9 |

Every invocation also printed its `differential:` line (the in-process
full-sequence assert over 54 records passed; any failure would have exited
non-zero). **Drops: 0 in all 27 backend runs.**

Cross-era note: the 100k head digest differs from the original BUILD-REPORT
value (`06596d65…`). That is expected, not a regression: hardening fix P3
changed the journal record contents (the cumulative `dropped` counter is now
folded into every record's digest bytes — `src/journal.rs:51–58,90`), so
digests from the pre-hardening binary are not comparable to current ones.
The determinism claim is within-build, and within this build it is exact.

## Full cell table — C=64 (all cells measured)

Ticks/s per repeat; median and spread (max/min) across the 3 repeats.
Msgs/s median in parentheses. Drops = 0 everywhere; digest per scale as above.

### 1,000 actors · 10,000 edges

| Backend | Rep 1 | Rep 2 | Rep 3 | Median | Spread |
|---|---|---|---|---|---|
| Sequential | 1990.9 | 2756.9 | 433.0 | **1990.9** (19.91M msg/s) | 6.4× |
| Parallel-1 | 790.1 | 805.0 | 521.8 | **790.1** (7.90M) | 1.5× |
| Parallel-4 | 124.0 | 166.2 | 181.3 | **166.2** (1.66M) | 1.5× |

At 1k actors a run is 18–115 ms; thread-spawn and scheduling overhead
dominate and parallel-4 is the *slowest* backend. Treat these cells as
overhead measurements, not throughput measurements.

### 10,000 actors · 100,000 edges

| Backend | Rep 1 | Rep 2 | Rep 3 | Median | Spread |
|---|---|---|---|---|---|
| Sequential | 132.0 | 166.2 | 162.6 | **162.6** (16.26M msg/s) | 1.3× |
| Parallel-1 | 264.7 | 66.8 | 79.0 | **79.0** (7.90M) | 4.0× |
| Parallel-4 | 42.7 | 61.4 | 14.2 | **42.7** (4.27M) | 4.3× |

### 100,000 actors · 1,000,000 edges

| Backend | Rep 1 | Rep 2 | Rep 3 | Median | Spread |
|---|---|---|---|---|---|
| Sequential | 3.2 | 5.5 | 3.0 | **3.2** (3.20M msg/s) | 1.8× |
| Parallel-1 | 4.4 | 3.7 | 3.3 | **3.7** (3.73M) | 1.3× |
| Parallel-4 | 4.1 | 2.5 | 2.2 | **2.5** (2.55M) | 1.9× |

Footprint confirmed in every run: **332 B/actor** at C=64 (PageRank).

## HARNESS-LIMIT cells — C=16 (not run, reason recorded)

| Actors | Backends | Status |
|---|---|---|
| 1,000 | seq / par-1 / par-4 | HARNESS-LIMIT |
| 10,000 | seq / par-1 / par-4 | HARNESS-LIMIT |
| 100,000 | seq / par-1 / par-4 | HARNESS-LIMIT |

Reason (all nine cells): mailbox capacity is the const generic
`Engine::<_, _, 64>` in `src/bin/bench.rs`; the harness exposes `--actors`,
`--deg`, `--ticks` only. The C=16 footprint figure in ALMANAC Entry 5
(140 B/actor) comes from the crate's spec tests, not from this bench.

## OOM-CAP / TIMEOUT-CAP cells

None. All 9 invocations exited 0; peak single-backend elapsed 22.6 s
(100k, parallel-4, rep 3) against a 600 s cap.

## Reading of the sweep

- **Scaling:** ticks/s falls ~10× per 10× of actors at fixed out-degree —
  per-tick work is linear in messages (10/actor), so msgs/s is the stable
  unit: ~16–20M msg/s at 1k–10k actors (cache-resident), ~2.5–3.7M msg/s
  at 100k actors under load 20–31.
- **Backend ordering is not stable on this box.** At 100k the medians order
  par-1 (3.7) > seq (3.2) > par-4 (2.5); individual repeats invert it
  (rep 2: seq 5.5 fastest, par-4 2.5 slowest). This reproduces the original
  BUILD-REPORT observation (an earlier run flipped seq/par-4 the other way)
  with a full sweep behind it: on 1.5 shared vCPUs with load ≫ cores,
  worker count is not a throughput lever; it is a variance lever.
- **The 100k medians sit below the original single-configuration band
  (4.6 / 6.0 / 8.2)** — consistent with the much heavier contention during
  this sweep (load 20–31 vs a quieter box). The honest band at 100k is now
  **2.2–5.5 ticks/s across backends and repeats**, with the conditions
  attached; see the ALMANAC Entry 5 replacement below.
- **The stable outputs remain the exact ones:** digest equality (27/27)
  and zero drops (27/27). Throughput is a band; determinism is a fact.

## ALMANAC Entry 5 — replacement (applied to ALMANAC.md with this report)

The single-configuration table is replaced by the sweep band: per-scale
median + range tables for all three backends, the load-contention condition
(load 19.7→31.3, 4 cores) stated in the entry, the C=16 HARNESS-LIMIT note,
and the cross-era digest note (P3 changed journal record contents; the
current 100k head digest is `6ba45e094235b654`). The variance caveat is kept
and strengthened with the measured spreads (up to 6.4× at 1k actors,
1.3–1.9× at 100k).
