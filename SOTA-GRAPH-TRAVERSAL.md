# SOTA GRAPH TRAVERSAL — published operation times, and what they may be compared against

*Collected 2026-11-29 from fetched primary sources (papers and the
official Graph500 list), not search snippets. Every figure carries its
source, year, hardware, and graph. All figures are LITERATURE-ONLY for
estate purposes: none was measured here.*

*Grading: **A** = primary source table fetched and read · **B** =
primary source fetched, figure from its text/abstract or a faithful
secondary table · **C** = reported claim, not fetched in full — treat
as a rumour with a name.*

---

## Table 1 — BFS

| System | Graph | Hardware | Metric as published | Year | Source / grade |
|---|---|---|---|---|---|
| Graph500 #1 — Fugaku (custom) | Kronecker scale 43 (2⁴³ vertices, edge factor 16) | 152,064 nodes, Fujitsu A64FX, 7,299,072 cores | **204,068 GTEPS** | 2024 (Nov list) | graph500.org official list · A |
| Graph500 #3 — EOS DGX SuperPOD (RAPIDS cuGraph) | Kronecker scale 38 | 416 nodes, NVIDIA DGX H100 | **39,085 GTEPS** | 2024 (Nov list) | graph500.org · A |
| Graph500 #19 — Tianhe-HNU (custom) — **best single node on the list** | Kronecker scale 26 (≈1.07B edges) | **1 node**, 64 cores, Intel Xeon E7-4850 v4 | **1,845 GTEPS** | 2024 (Nov list) | graph500.org · A |
| Graph500 — reported current record (NVIDIA/CoreWeave) | Graph500 BFS, 31st list | H100 GPU cluster (size not fetched) | **410,000 GTEPS claimed** | 2025 | Vendor announcement via trade press; not fetched in full · C |
| GAP reference impl. | Twitter (61.6M v, 1,468M directed entries) | 20-core Xeon E5-2698 v4, 40 threads (DGX Station) | **0.22 s** (≈6.7 GTEPS nominal) | 2021 (as re-run in LAGraph paper) | LAGraph, IPDPSW 2021, Table III · A |
| GAP reference impl. | Kron (134.2M v, 4,223M entries) | same | **0.31 s** | 2021 | LAGraph Table III · A |
| LAGraph + SuiteSparse:GraphBLAS | Twitter / Kron (as above) | same | **0.33 s / 0.52 s** | 2021 | LAGraph Table III · A |
| Galois (as measured by Aspen) | Twitter (41M v, 1.46B edges, symmetric) | 72-core Dell R930, 4×18-core Xeon E7-8867 v4, 144 threads | **0.461 s** | 2019 | Aspen, PLDI 2019 full version, Table 12 · A |
| Ligra | Twitter (41M v, 1.46B edges) | 40-core machine w/ hyperthreading (paper's Table 2 machine) | **0.321 s** (40-core time) | 2013 | Ligra, PPoPP 2013, Table 2 · A |
| Ligra | rMat27 (2²⁷ vertices) | same | **0.423 s** | 2013 | Ligra Table 2 · A |
| Gunrock (GPU) | kron_g500-logn21 (RMAT, 2²¹ v) | 1× NVIDIA Tesla K40c (host 2× Xeon E5-2637 v2) | **19.15 ms — 9,510 MTEPS** | 2016 | Gunrock, PPoPP 2016, Table 3 · A |
| Gunrock (GPU) | soc-orkut | same K40c | **47.23 ms — 4,503 MTEPS** | 2016 | Gunrock Table 3 · A |
| Gunrock (GPU) | roadnet-CA (1.97M v, 5.5M e) | same K40c | **31 ms — 178 MTEPS** (diameter-bound, not throughput-bound) | 2016 | Gunrock Table 3 · A |

*Graph500 TEPS note: the Graph500 metric divides the graph's nominal
edge count (16·2^scale) by wall time. Direction-optimizing BFS does
not physically visit every edge; TEPS is a normalized rate, not a
count of edge visits.*

## Table 2 — SSSP

| System | Graph | Hardware | Metric | Year | Source / grade |
|---|---|---|---|---|---|
| GAP (Δ-stepping) | Twitter / Kron (as above) | 20-core Xeon E5-2698 v4, 40 thr | **2.02 s / 4.91 s** | 2021 | LAGraph Table III · A |
| LAGraph + SS:GrB (Bellman-Ford form) | Twitter / Kron | same | **8.54 s / 17.37 s** | 2021 | LAGraph Table III · A |
| Ligra (Bellman-Ford) | Twitter | 40-core, as above | **2.66 s** | 2013 | Ligra Table 2 · A |
| Gunrock (near-far / Δ-stepping family) | kron_g500-logn21 | K40c | **222.7 ms — 818 MTEPS** | 2016 | Gunrock Table 3 · A |
| Gunrock | soc-orkut | K40c | **1,088 ms — 196 MTEPS** | 2016 | Gunrock Table 3 · A |
| igraph (single-thread C, via Python) | web-Google (876k v, 5.1M e), single-source | GCP n1-standard-16 (16 vCPU Haswell) | **0.41 s** | 2020 | timlrx graph-benchmarks v2 · B |

## Table 3 — PageRank

| System | Graph | Hardware | Metric | Year | Source / grade |
|---|---|---|---|---|---|
| Ligra | Twitter (1.46B e) | 40-core, as above | **2.91 s per iteration** | 2013 | Ligra Table 2 · A |
| Ligra | rMat27 | same | **6.13 s per iteration** | 2013 | Ligra Table 2 · A |
| Gunrock | kron_g500-logn21 | K40c | **176.2 ms per iteration** (paper normalizes PR times to 1 iteration) | 2016 | Gunrock Table 3 · A |
| Gunrock | soc-orkut | K40c | **176 ms per iteration** | 2016 | Gunrock Table 3 · A |
| GAP (to tolerance ΣΔ < 1e-4, full run) | Twitter / Kron | 20-core Xeon E5-2698 v4 | **15.16 s / 19.81 s total** | 2021 | LAGraph Table III · A |
| LAGraph + SS:GrB (full run) | Twitter / Kron | same | **17.21 s / 22.17 s total** | 2021 | LAGraph Table III · A |
| NetworKit | Pokec (1.6M v, 30.6M e), full run | GCP n1-standard-16 | **0.20 s** | 2020 | timlrx v2 · B |
| igraph | Pokec, full run | same GCP instance | **59.55 s** | 2020 | timlrx v2 · B |
| igraph | web-Google (5.1M e), full run | same | **2.42 s** (v2 run; 5.24 s in the 2019 v1 run) | 2020 | timlrx v2 · B |
| NetworKit | web-Google, full run | same | **0.10 s** | 2020 | timlrx v2 · B |

*Warning on the PageRank rows: "per iteration" and "full run to
tolerance" are different quantities and are labelled as such; the
timlrx full-run figures use each library's own default stopping rule,
which is part of why igraph and NetworKit differ by ~300× on Pokec —
that gap is mostly termination criteria and push/pull formulation,
not raw edge throughput.*

## Table 4 — Connected components

| System | Graph | Hardware | Metric | Year | Source / grade |
|---|---|---|---|---|---|
| GAP (Afforest/SV) | Twitter / Kron | 20-core Xeon E5-2698 v4 | **0.23 s / 0.53 s** | 2021 | LAGraph Table III · A |
| LAGraph + SS:GrB (FastSV) | Twitter / Kron | same | **1.47 s / 3.36 s** | 2021 | LAGraph Table III · A |
| Ligra | Twitter | 40-core | **3.86 s** | 2013 | Ligra Table 2 · A |
| Gunrock | soc-orkut / kron21 | K40c | **252.9 ms / 428.9 ms** | 2016 | Gunrock Table 3 · A |
| NetworKit | soc-LiveJournal (4.8M v, 69M e) | 2×8-core Xeon E5-2680, 32 threads | **5 s** (NetworkX: 42 s, same paper) | 2016 | NetworKit, arXiv:1403.3005 §7 · B |
| igraph | web-Google | GCP n1-standard-16 | **1.38 s** | 2020 | timlrx v2 · B |

## Table 5 — Triangle counting

| System | Graph | Hardware | Metric | Year | Source / grade |
|---|---|---|---|---|---|
| GAP | Twitter / Kron | 20-core Xeon E5-2698 v4 | **79.58 s / 374.08 s** | 2021 | LAGraph Table III · A |
| LAGraph + SS:GrB | Twitter / Kron | same | **239.58 s / 917.99 s** | 2021 | LAGraph Table III · A |
| SuiteSparse:GraphBLAS (parallel, earlier study) | graph500-scale25-ef16 et al. | 20-core Xeon E5-2698 (40 threads) | edge computation rates reported per graph (≈10–30 ×10⁶ edges/s class for TC in the paper's Table 2) | 2019 | Davis et al., HPEC/GrAPL GraphBLAS study · B |

*TC is the outlier kernel: its work is superlinear in degree, so
seconds — not TEPS — is the only honest unit, and graph identity
matters more than for any other row in this file.*

## Table 6 — Graph-database traversal latency (different sport — see discipline §4)

| System | Query | Dataset / conditions | Metric | Year | Source / grade |
|---|---|---|---|---|---|
| Neo4j 5.26 | 1-hop / 3-hop expansion, p50, net of transport floor | SNAP cit-HepTh (27,769 v, 352,768 e), local container capped at 256 MB RAM | **≈1.3 ms / ≈1.6 ms** | 2026 | Independent benchmark (dev.to, Yarramneedi) — methodology + raw floors published · B |
| Memgraph 2.22 | same | same | **1-hop below its own 0.45 ms transport floor / 3-hop ≈0.6 ms net** | 2026 | same · B |

---

## The discipline — what may be compared against graphapp, and what may not

**Our number, stated exactly** (ALMANAC Entry 5; BUILD-REPORT §3):
graphapp PageRank on a synthetic graph of **100,000 actors /
1,000,000 directed edges**, mailbox C=64, 50 ticks, zero drops, on
this VM (1.5 shared vCPUs, noisy neighbours):

| Config | Ticks/s | Msgs/s | Time per tick |
|---|---|---|---|
| Sequential | 4.6 | 4.63M | ≈217 ms |
| Parallel-1 | 6.0 | 5.95M | ≈167 ms |
| Parallel-4 | 8.2 | 8.19M | ≈122 ms |

with ±2× run-to-run variance on this box (an earlier run inverted
the backend ordering; journal digests stayed bit-identical).

### 1. What a tick is — and is not

A graphapp tick is one full bulk-synchronous round: **every** actor
drains its mailbox, runs its handler, emits; the engine then commits
and folds a hash-chained journal record. For the PageRank class, one
tick is exactly one Jacobi power iteration — every edge carries
exactly one message per tick. That is the *only* sense in which a
tick resembles a traversal step, and it holds only for dense
iterative kernels whose frontier is the whole graph.

A tick is **not**:
- a BFS level. BFS touches each edge once, from a frontier that is
  usually a small fraction of the graph, and direction-optimizing
  BFS deliberately avoids visiting most edges in the bottom-up phase.
  A tick visits all 1M edges *plus* all 100k actors, including
  actors with nothing to do.
- an SSSP relaxation round. Δ-stepping does data-dependent work per
  bucket; there is no fixed "round = iteration" identity.
- free of non-algorithm work. Each tick also pays mailbox bounds
  checks, drop accounting, HLC stamping, state folds, and a SHA-256
  journal link. No SOTA kernel in the tables pays any of that; those
  costs are the price of the substrate's determinism and audit
  properties, and they are inside our 217 ms.

### 2. Conversions that are REFUSED

- **msgs/s → TEPS.** Calling 4.63M msgs/s "4.63 MTEPS" and placing
  it next to Graph500's 204,068 GTEPS (or even the single-node
  1,845 GTEPS) would be a category error twice over: Graph500 TEPS
  is a *nominal* rate (graph edges ÷ time for a BFS that does not
  visit all edges), and our messages are per-edge *deliveries in a
  dense iteration*, not BFS traversals. The numbers share a unit
  shape and nothing else.
- **ticks/s → iterations/s across systems.** Ligra's 2.91 s is one
  PageRank iteration over 1.46 **billion** edges; our 217 ms is one
  iteration over 1 **million**. Dividing either by the other without
  normalizing graph, hardware, and per-edge work is numerology.
- **Per-core normalization.** Traversal kernels are memory-latency
  and bandwidth bound, not core bound. "They had 40 cores, we have
  1.5, so multiply by 27" assumes linear scaling that none of these
  systems exhibit (Ligra's own self-speedups are 20–40× on 40 cores
  for BFS/CC and its graph is 1,460× ours).
- **Full-run ↔ per-iteration.** GAP/LAGraph PR times are
  to-tolerance totals; Ligra/Gunrock PR times are single iterations;
  graphapp runs a fixed tick count. Any table that mixes them
  unlabelled is lying by layout. (Table 3 above labels them.)

### 3. The one comparison that survives — narrowly

For **PageRank only**, "edge-messages delivered per second" is a
real edge-processing rate, because the workload shape is identical:
one contribution traverses each directed edge per iteration. On that
narrow basis:

| | Graph | Edges | Per-iteration time | Edge rate | Hardware |
|---|---|---|---|---|---|
| graphapp seq | synthetic | 1.0M | ≈217 ms | **4.6M edges/s** | 1.5 shared vCPU, this VM |
| graphapp par-4 | synthetic | 1.0M | ≈122 ms | **8.2M edges/s** | same |
| Ligra | Twitter | 1,464M | 2.91 s | **≈503M edges/s** | 40-core server, 2013 |
| Gunrock | kron21 | not stated as an edge rate for PR in the fetched table | 176 ms | — (per-iteration time only; no PR MTEPS published in Table 3) | 1× K40c GPU, 2016 |

So on the single commensurable axis, the CPU reference substrate is
roughly **two orders of magnitude** below a 2013 40-core shared-memory
framework in raw edge rate — on hardware with ~27× fewer cores, at
1/1464 of the graph size (our whole graph fits in L3-class memory
footprints theirs cannot), while additionally journaling every tick.
That sentence is the strongest comparison the evidence supports, and
it is a statement about a *reference implementation's* overheads,
not about the actor model's ceiling — the substrate's own literature
anchor (RustGraph's H100 claims) is LITERATURE-ONLY and unverified
(ALMANAC Entry 5).

### 4. Graph-database rows are a different sport

Table 6 measures **single-query latency** (one expansion from one
node, through a query planner, a wire protocol, and a storage
engine) on a 353k-edge graph. Graphapp has no query path; the SOTA
kernels have no per-query latency worth reporting. These figures
contextualize what "traversal" costs when it is a *service*, and
must never be averaged into kernel throughput comparisons.

### 5. What a fair comparison WOULD require

1. **Same graph, byte-identical**: one named edge list (e.g.
   soc-LiveJournal or a GAP graph), same directedness, duplicates
   and self-loops handled identically, dangling-node semantics
   declared (ALMANAC Entry 2: this alone changes PageRank's answer,
   not just its speed).
2. **Same algorithm variant**: push vs pull PageRank; direction-
   optimizing vs top-down BFS; Δ-stepping vs Bellman-Ford SSSP.
   Variant differences in the tables above are worth 2–300×.
3. **Same stopping rule**: fixed iteration count *or* a stated
   tolerance, reported as per-iteration AND to-convergence,
   separately.
4. **Same precision and same correctness check** against an
   independent reference (the estate's DIFF-PAGERANK lesson: three
   of four "PageRank" implementations computed three different
   fixed points — a fast wrong answer is not a benchmark result).
5. **Hardware stated and held still**: dedicated cores or a pinned
   allocation, memory bandwidth named; no cross-hardware ratios
   without a same-hardware arm.
6. **Overheads itemized, not hidden**: if the substrate journals,
   bounds mailboxes, or folds state per round, that cost is reported
   as a line item — it is a chosen purchase (determinism, audit),
   and the honest claim is its price, not its absence.

Until a run satisfies 1–6, every graphapp-vs-SOTA sentence in estate
documents should read: **not yet commensurable — reference-substrate
overhead measurement only.**

---

*Sources fetched 2026-11-29: graph500.org November 2024 BFS list;
Shun & Blelloch, Ligra (PPoPP 2013) Table 2; Wang et al., Gunrock
(PPoPP 2016) Tables 2–3; Szárnyas et al., LAGraph (IPDPSW 2021)
Tables III–IV (GAP + LAGraph+SS:GrB on identical hardware); Dhulipala
et al., Aspen (PLDI 2019) Table 12 (Galois BFS); Staudt et al.,
NetworKit (arXiv:1403.3005); Lin, graph-benchmarks v2 (2020, GCP
n1-standard-16) for igraph/NetworKit library-scale rows; Yarramneedi
(2026) five-database 256 MB benchmark for Table 6.*
