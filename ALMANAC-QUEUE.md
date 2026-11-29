# ALMANAC QUEUE — every algorithm / concept / paper through the pipeline

*Stood up 2026-11-29 alongside ALMANAC.md. Pipeline stages:
QUEUED → IMPLEMENTED → TESTED → REDTEAMED → BENCHMARKED → DOGFOODED →
ALMANAC. An item advances only on executed evidence; the pointer names
the report that proves the current stage, or the missing stage that
unblocks the next one. One line per item.*

## ALMANAC (measured, in the book)

- **PageRank — four-arm differential** — ALMANAC (Entries 1–2) — `DIFF-PAGERANK.md`, `GRAPHAPP-FIXTURES.md`; full sweep remains a separate item below.
- **Cone recompute (self-correcting graph)** — ALMANAC (Entry 3) — `SPIKE-SELFCORRECT.md`; missing for full pipeline credit: dogfood on estate KG extract.

## DOGFOODED

- **Writer/reader invariant patterns (P1 torn-tail discrimination, P2 writer/reader symmetry)** — DOGFOODED — `PROPAGATE-PATTERNS-1.md`: 12 estate sites audited, production instance fixed in dispatch-fabric `DurableEffectLog` (commit a47b5bf); missing: ledger.py + proof-ledger proposals (implementation lane running).

## TESTED

- **Louvain community detection** — TESTED — `EXPERIMENT-BATCH-1.md` §4.4 (2026-11-29): karate γ=1 gate PROVEN for rust-igraph (seed 2501 Q = 0.418803; weighted 0.417290; seed-0 local optimum 0.395217 — order sensitivity measured, NMI 0.894673); scirs2 arm fails the karate gate and is nondeterministic at eucore scale; EUCORE cross-implementation NMI gate DISPROVEN (Δ = 0.0836 > 0.05); estate KG cell Q = 0.988811 / 1,452 communities; rust-igraph disqualified at scale by its quadratic-ish graph constructor (kernel 0.083 s vs 237 s build); missing: RMAT/BA cells, EUCORE γ sweep, a linear-constructor arm.
- **Connected components (weak UF / weak DFS / Kosaraju / Tarjan)** — TESTED — `EXPERIMENT-BATCH-1.md` §4.1 (2026-11-29): all gates PROVEN; estate exact answer reproduced by two implementations — 547 non-singleton components, 17,168 covered nodes, merged count 62,196; missing: RMAT-2501 scale cell + Graph500 comparison for BENCHMARKED.
- **Cycle detection (boolean / toposort-witness / SCC census)** — TESTED — `EXPERIMENT-BATCH-1.md` §4.2 (2026-11-29): planted fixtures 100% detection with witnesses, zero false positives; KG parent hierarchy PROVEN a forest (30,264 edges, 0 cycles); missing: Johnson enumeration arm.
- **Topological sort** — TESTED — `EXPERIMENT-BATCH-1.md` §4.3 (2026-11-29): 3 input orders, all outputs valid linear extensions under an independent checker, canonical order input-order-invariant, cyclic input rejected with witness; missing: heap arms of the PLAN §7 matrix.
- **Sheaf H3 — hierarchical graphs for efficiency** — TESTED — `EXPERIMENT-BATCH-1.md` §5 (2026-11-29): pre-registered criteria applied as written — criterion 1 (latency) FAIL, 0.89× vs the ≥2× bar, prediction "H3 fails at ~79k nodes" CONFIRMED, latency claim DISPROVEN at estate scale; criterion 2 (memory) PASS, 82.4% saving, structurally caveated; paths + vector arms NOT-EXPRESSIBLE on the verified KG (0/1,000 directed pairs reachable; no node embeddings); missing: a connected-graph estate workload if one ever exists.
- **Sheaf H1 — consistency across local representations** — TESTED — `SHEAF-H1-PROTOCOL.md` (frozen, sha d0bbc5a2…) + `SHEAF-H1-RESULTS.md`; missing: independent red team of the run + benchmark vs baselines under identical conditions.
- **Leaky-normalize PageRank equivalence** — TESTED on closed-form fixtures (ALMANAC Entry 2) — missing: at-scale zero-drop run + with-drops degradation bound (with graphapp hardening lane).

## TESTED — BABEL slice 1 (OPERATION-BABEL-PASTE-2026-11-29.md)

- **BABEL engine (deterministic subjects)** — TESTED — `BABEL-ENGINE-1.md`: batch-002, 3,456 tests, 0 failures, acceptance gate PASS; batch-001 calibration caught two engine bugs (rewrite transposition, top-k tie truncation), 73 fixtures banked and now non-reproducing; missing: REDTEAMED + LLM subjects (operator budget gate).
- **Invariance failure rate (per transform)** — TESTED — batch-002: 0.0 on all seven reversible transforms across 3 deterministic subjects × 6 graphs × 16 seeds; missing: first nonzero measurement (an LLM subject).
- **Zoom residual** — TESTED — batch-002, per subject: zoom-in PageRank L1 mean 0.19 / max 0.76 (components & cycles exactly 0 on induced subgraphs); zoom-out PageRank mean 0.18, components pair-disagreement mean 0.74 against the arbitrary context grouping; missing: a semantically meaningful grouping key.
- **Confidence drift** — TESTED — batch-002 mutation receipts: removal drift (rank L1) mean 0.29 / max 1.23; contradiction drift mean 0.26 / max 0.65; missing: calibration curve vs removal fraction.
- **BABEL tests per second** — BENCHMARKED — 905 tests/s (batch-002) on this shared-CPU box, 1,163 tests/s in the batch-001 run — variance is the box, not the engine; deterministic subjects only.

## IMPLEMENTED

- **Group commit (ORL1 throughput)** — IMPLEMENTED — bench lane running the operator's Round 3 matrix (record sizes {128 B…64 MB} × group sizes {1…1,024}, phase timing, crash injection); missing: BENCHMARKED — results fill ALMANAC Entry 6.
- **Trust-anchor class fix (REP-20/21/22)** — IMPLEMENTED — `CLASS-TRUST-ANCHOR.md` (class sized ~50–85 LOC); missing: verification pass over the landed fixes.
- **Graphapp hardening (fold completeness, journal anchor, drop accounting, Ledger conservation, HLC exercise)** — IMPLEMENTED — probes in `REDTEAM-WAVE2.md`; missing: REDTEAMED re-probe flipping each CONFIRMED probe.
- **Exchange Rust port vs JS torture oracle** — IMPLEMENTED — `ROUND-EXCHANGE-1.md`; missing: oracle-equivalence run on identical scenarios (oracle standing reference: 34 HOLDS / 2 BROKEN / 3 UNKNOWN).

## QUEUED — kernel-bench battery (PLAN.md)

- **PageRank full sweep** — QUEUED — `~/workspace/kernel-bench/PLAN.md` §3 (54 cells/dataset: damping × tolerance × directed × 3 implementations); missing: sweep build (queued on INVENTORY) + oxgraph-algo / rustworkx-core arms.
- **Shortest path (Dijkstra / bidirectional / A* euclidean / A* zero / BFS / Bellman-Ford oracle)** — QUEUED — PLAN §8; estate cell blocked: no road-network dataset (DATA-MISSING until an OSM/ArcGIS extract lands); re-recorded as BLOCKED with the exact reason in EXPERIMENT-BATCH-1 (2026-11-29, §4.5).

## QUEUED — prior-art complex (PRIOR-ART-PASTE-2026-11-29.md)

- **Truth Maintenance Systems (Doyle 1979)** — QUEUED — full TMS semantics beyond the cone-recompute spike; missing: acquisition (PRIOR-ART-ACQUIRE lane) + implementation slice.
- **Assumption-Based TMS (de Kleer 1986)** — QUEUED — incompatible contexts held simultaneously (sloppy tier's semantics); missing: acquisition + design slice.
- **Multi-Context Systems — bridge rules (1995)** — QUEUED — design mapping in `WRECK-MERGE-DESIGN.md`; missing: implementation.
- **Managed MCS — merge/repair governance (2011)** — QUEUED — Wreck governor's formal ancestor; missing: implementation against Wreck's recovered selection rule.
- **Preference-based inconsistency management (JAIR 2017)** — QUEUED — repair-selection policy as data; missing: acquisition + implementation.
- **Distributed First-Order Logic (2015)** — QUEUED — missing: citation verification (PRIOR-ART-VERIFY lane) before any build.
- **Opinion dynamics on discourse sheaves (2021)** — QUEUED — local opinions + restriction maps; missing: acquisition + a bounded implementation slice.
- **Semantic Units (2024)** — QUEUED — contextual assertions in KGs; missing: acquisition + verification.
- **Donto mechanisms (paraconsistent store, bitemporal, predicate alignment)** — QUEUED — missing FIRST: citation verification (PRIOR-ART-VERIFY) — if real, source audit before any implementation.
- **Bigraphical Reactive Systems (Milner 2001)** — QUEUED — place + link graphs as the capsule algebra; design input to `WRECK-MERGE-DESIGN.md` Part 3; missing: implementation slice.
- **Propagator networks (Radul & Sussman)** — QUEUED — cells accumulating/merging partial information; missing: acquisition + Rust slice.
- **Propagators Chirho (Rust)** — QUEUED — missing FIRST: existence verification (PRIOR-ART-VERIFY lane).
- **Differential Dataflow** — QUEUED — incremental recursive computation, Rust; missing: acquisition (repo + CIDR paper) + a head-to-head against graphapp cone recompute.
- **TerminusDB merge model** — QUEUED — branch/diff/merge for KGs; missing: acquisition + mechanism extraction.
- **Automerge (Rust CRDT)** — QUEUED — conflicting values preserved; missing: acquisition + seam/merge slice.
- **OpenCog AtomSpace** — QUEUED — hypergraph overlays; missing: acquisition + mechanism extraction.
- **Belnap–Dunn four-valued evidence states** — QUEUED — operator ruling landed 2026-11-29 (Neither/Both split under the ternary verdict; a seam Δ is a Both only under equivalent conditions — contextual identity required); missing: implementation in the verdict/evidence layer.
- **VerSum (2014)** — QUEUED — authenticated computation histories, incremental recomputation, conflict resolution; missing: acquisition (operator-supplied PDF link) + verification.
- **Microsoft CCF** — QUEUED — deterministic commits, governed execution, verifiable receipts; missing: acquisition (public repo) + mechanism extraction.
- **Term-confusion benchmark (word labels vs glyph+ID)** — QUEUED — same ontology in three representations (word labels / numeric IDs / glyph+ID), measured LLM conflation rate + QA-accuracy cost on identical runs; motivated by `PRIOR-ART-GLYPH.md` (no published study tests the glyph claim); missing: benchmark build + pre-registered conflation metric.
- **Sheaf H2 — structural analogy / transferable patterns** — QUEUED — gated: matcher decision (Rust SME port vs declared substitute) + planted-analogy benchmark first (`REDTEAM-SHEAF.md` kill criteria pre-registered).

## QUEUED — factory's own patterns & designs

- **Merge selection (Wreck governor)** — QUEUED — design landed `WRECK-MERGE-DESIGN.md`; missing: implementation + differential acceptance (selected-merge result ≡ oracle).
- **Cut / boundary / opinion components** — QUEUED — design in `WRECK-MERGE-DESIGN.md` Part 3 (cut as merge's dual; boundaries as journal objects with Δ; opinions = value + confidence + provenance); missing: implementation.
- **Active-set scheduling (graphapp)** — QUEUED — converts cone locality into wall-clock (operator review, 2026-11-29); missing: backend implementation proving journal contents unchanged.
- **FMAG×HVM2 multiple-representation differential** — QUEUED — compile equivalent operations into several execution representations, select smallest/fastest under one semantics (assistant's pick; one instance run — PageRank instance done, general form open); missing: second operation family beyond PageRank.
- **Semantic leakage (BABEL, LLM subjects)** — QUEUED — cross-domain relabelling / symbol permutation failure rates for label-reading subjects; the metric exists in the engine, the subjects do not; gated: operator's provider/model/budget decision (`BABEL-ENGINE-1.md` adapter design).
- **Contradiction survival (BABEL)** — QUEUED — NOT-EXPRESSIBLE with claim-free subjects (batch-002 summary records the reason verbatim); missing: a claim-bearing subject whose conclusions can hold a claim and its negation.
- **Failure interaction (BABEL transform chains)** — QUEUED — fixtures already store transform CHAINS; the slice-1 runner applies one transform per test; missing: chain application + combined-effect measurement.
- **Failures per dollar (BABEL)** — QUEUED — $0/test on deterministic subjects; activates with the first paid LLM subject batch.

---

**Stage tally (2026-11-29, at stand-up): 40 items — ALMANAC 2 ·
DOGFOODED 1 · TESTED 2 · IMPLEMENTED 4 · QUEUED 31.** *(+1 QUEUED
2026-11-29: term-confusion benchmark, `PRIOR-ART-GLYPH.md`.)*
*(BABEL slice 1, 2026-11-29: +5 TESTED, +1 BENCHMARKED,
+4 QUEUED — `BABEL-ENGINE-1.md`.)*
REDTEAMED and BENCHMARKED currently hold no item outright: red-team
passes exist inside the ALMANAC entries' evidence (graphapp probes,
ORL1 boundaries), and the first full benchmark cells land with the
group-commit sweep and the kernel-bench Wave 4 battery.
*(EXPERIMENT-BATCH-1, 2026-11-29: the Wave 4 battery ran — Louvain /
connected components / cycle detection / topological sort / Sheaf H3
moved QUEUED → TESTED above; shortest path remains QUEUED with its
estate cell DATA-MISSING. ALMANAC Entries 8–12 carry the numbers.)*
