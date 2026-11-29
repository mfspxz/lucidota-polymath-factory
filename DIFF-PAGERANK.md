# DIFF-PAGERANK — WAVE2-9: FMAG×HVM2 differential lane, PageRank

The factory's favourite combination made real: independently defined
semantics, multiple execution representations, equivalence proven (or
disproven) by differential execution. One reference implementation,
written from the mathematical definition, against every PageRank the
estate and its candidates actually ship.

## Method

- **Reference (`ref`)** — written for this lane directly from the
  definition: power iteration, `x'[v] = (1-d)/N + d * ( sum_{u->v}
  x[u]/outdeg(u) + dangling_mass/N )`, damping 0.85, f64, in-CSR built
  from raw edge lists, iterated to max-change < 1e-13. Standard
  semantics **with** dangling-mass redistribution. It shares no code
  with any arm under test.
- **Diagnostic oracles** (same independent code, semantics switches):
  `std-leaky` (standard direction, dangling mass leaks) and `gather`
  (the `A*D^-1` iteration: a node sums `x[w]/outdeg(w)` over the nodes
  it points *to*). Arms are attributed to a semantics by matching
  numbers, not by reading comments.
- **Arms**: graphapp's PageRank actor class (f32, tick = one power
  iteration, zero dropped messages asserted), petgraph 0.8.3
  `algo::page_rank` (f64), rustkernel-graph (attempted; see below).
- All arms received byte-identical edge lists per dataset. Builds and
  runs under systemd (units `diff-pr`, `diff-pr-report`); fresh
  binaries cannot exec from agent ancestry on this box.

Harness: `~/workspace/polymath-factory/diff-pagerank/`
(`src/lib.rs` = datasets + reference + oracles, `src/main.rs` = arms +
comparison, `rk/` = rustkernel arm crate, `out/*.csv` = every arm's
full rank vector, `run.log` / `run-report.log` = raw output).

## Datasets

| dataset | n | directed edges | dangling | notes |
|---|---|---|---|---|
| karate | 34 | 156 (78 undirected, symmetrized) | 0 | Zachary club; symmetric ⇒ transposition-invisible by construction |
| lm11 | 11 | 17 | 1 (node 0) | The 11-node web the kernel PLAN designates LANGVILLE (Langville & Meyer); edge list verbatim from graphapp's spec fixture (A=0..K=10) |
| synth10k | 10,000 | 40,000 | 168 | SplitMix64 seed 2501, uniform draws, deduped, no self-loops |

Settings: ref tol 1e-13 (75 / 176 / 32 iterations used); graphapp
200 / 300 / 200 ticks; petgraph 300 / 300 / 100 iterations.

## Semantics table — what each implementation actually computes

| implementation | direction | dangling nodes | teleport term | mass behaviour | verdict basis |
|---|---|---|---|---|---|
| **ref** (this lane) | standard (`A^T D^-1`) | redistributed uniformly | uniform `(1-d)/N` | Σ = 1 exactly | definition |
| **graphapp** | standard | **leaks** — documented §9 deviation of the RustGraph spec, preserved deliberately | uniform | Σ = 0.84334 (lm11), 0.91719 (synth) | matches `std-leaky` oracle to 1.0e-7 (lm11) / 6.1e-11 (synth) |
| **petgraph 0.8.3** | standard | redistributed (`d*x/N` branch) | **nonstandard**: every non-predecessor w contributes `(1-d)*x[w]/N` — rank-weighted, not uniform | renormalized to Σ = 1 each iteration, masking the distortion | bit-exact match (max delta **0.0**) with a transcribed clone of its own iteration, both small graphs |
| **rustkernel-graph** | **gather (`A D^-1`) — the transposed ranking** | leaks (dangling columns skipped by the `out_degree > 0` guard) | uniform | Σ = 1.1935 predicted on lm11 — mass not conserved | source-proven (below); **not executed** — build blocked |

## Pairwise results

### karate (no dangling nodes; all standard variants coincide)

| pair | max abs Δ | mean abs Δ | top-10 overlap |
|---|---|---|---|
| ref vs graphapp | 8.48e-9 | 2.08e-9 | 10/10 |
| ref vs petgraph | 1.29e-3 | 3.53e-4 | **8/10** |
| graphapp vs petgraph | 1.29e-3 | 3.53e-4 | 8/10 |

ref top-10: [33, 0, 32, 2, 1, 31, 3, 23, 8, 13] — node 33 first,
node 0 second, as published.

### lm11 (one dangling node — the discriminating set)

| pair | max abs Δ | mean abs Δ | top-10 overlap |
|---|---|---|---|
| ref vs graphapp | 6.02e-2 | 1.42e-2 | 10/10 |
| ref vs petgraph | 3.29e-3 | 9.15e-4 | 10/10 |
| graphapp vs petgraph | 6.20e-2 | 1.42e-2 | 10/10 |
| ref vs gather oracle (= predicted ref vs rustkernel) | **2.93e-1** | 1.20e-1 | 9/10 |

Attribution (max abs Δ of arm vs oracle variant): graphapp vs
std-leaky **1.03e-7**; petgraph vs its transcribed clone **0.0**.

### synth10k (168 dangling nodes)

| pair | max abs Δ | mean abs Δ | top-10 overlap |
|---|---|---|---|
| ref vs graphapp | 4.16e-5 | 8.28e-6 | 10/10 |
| ref vs petgraph | 1.61e-6 | 1.43e-7 | 10/10 |
| graphapp vs petgraph | 4.31e-5 | 8.28e-6 | 10/10 |
| ref vs gather oracle (= predicted ref vs rustkernel) | 4.39e-4 | 6.06e-5 | **0/10** |

Attribution: graphapp vs std-leaky **6.14e-11**. Wall time on this
box: graphapp 2.11 s (200 ticks), ref ~instant (32 f64 iterations),
petgraph **123.7 s** (100 iterations — its dense O(V²·deg) scan costs
~117× graphapp per iteration).

## Verdicts

1. **graphapp — CORRECT for the semantics it claims, and the claim is
   leaky.** Where no dangling nodes exist it agrees with the textbook
   fixed point to 8.5e-9 in f32. Where they exist, the entire
   disagreement is the dangling leak, matching the leaky oracle to
   1e-7 or better on both discriminating sets. This is the RustGraph
   paper's §9 deviation, inherited deliberately and now *measured*:
   on synth10k the leak discards 8.28% of all rank mass (Σ = 0.91719).
   If Mneme's PageRank consumer wants textbook ranks, the fix is one
   term in `on_commit` (redistribute `dangling_mass/N`), and this
   harness is the regression gate for it.
2. **petgraph 0.8.3 `page_rank` — NOT textbook PageRank, on any
   dataset.** Its inner sum hands every non-predecessor a
   rank-weighted teleport `(1-d)*x[w]/N` in place of the uniform
   `(1-d)/N`, then renormalizes — a different fixed point that no
   standard variant matches (karate: 1.29e-3 and two of the top 10
   wrong, on a graph with no dangling nodes and no transposition
   ambiguity). Attribution is proven, not inferred: a line-by-line
   transcription of its iteration reproduces its output **bit-exactly
   (max Δ = 0.0)** on both small graphs. The distortion washes out on
   large sparse random graphs (1.6e-6 on synth10k) but is largest
   exactly on the small curated graphs where a published answer
   exists. Plus the performance finding: ~117× graphapp's
   per-iteration cost at 10k nodes. Do not use it as the programme's
   reference arm; the PLAN's three-implementation agreement gate would
   have failed on it and blamed the other two.
3. **rustkernel-graph — transposition CONFIRMED at source, QUANTIFIED
   by proxy, NOT EXECUTED.** Source: `CsrGraph::neighbors(i)` returns
   out-neighbours (CSR rows keyed by source, types.rs:37–61), and
   `iterate_step` (centrality.rs:131–145) sums
   `prev[neighbour]/out_degree(neighbour)` over them — the `A*D^-1`
   gather iteration, i.e. a node is ranked by the importance of the
   nodes it points to. Its own convergence test cannot see this: a
   4-node cycle has in = out per node, and on karate all variants
   coincide to 0.0 for the same symmetry reason. Predicted execution
   numbers (gather oracle, same code path transcribed): vs ref,
   max Δ 2.93e-1 on lm11 with Σ = 1.1935 (mass created, not
   conserved), and a top-10 sharing **zero** nodes with the correct
   top-10 on synth10k. Confirmation test, when the crate builds: its
   output must match the gather oracle to <1e-6 and Σ(lm11) ≈ 1.1935.
   **Build status**: does not build in this environment — its
   registry dependency `ringkernel-core 0.4.2` is absent from the
   local cargo cache, crates.io is unreachable from this box (TLS
   proxy failure), and the only local copy (RustCompute tree) is the
   incompatible 1.1.0 line. Recorded in `run.log`; the arm crate is
   kept at `diff-pagerank/rk/` and joins the comparison automatically
   via CSV the first time it builds anywhere.

## The pattern, one line

Four implementations of "PageRank", three different fixed points —
and only differential execution against an independently written
reference separates them, because each one is internally consistent,
well-tested by its own tests, and wrong (or specialised) in a way its
own test suite is structurally blind to.

## ERRATA — 2026-11-29 (append-only; original text and signature unchanged; operator-directed)

Appended under the deslop audit (DESLOP-HOG-1, finding F16). The phrase
below remains in the original text above; for any future citation, the
corrected statement here supersedes it.

1. Opening line, verbatim: "The factory's favourite combination made
   real: independently defined semantics, multiple execution
   representations, equivalence proven (or disproven) by differential
   execution."
   Corrected — the report's own second sentence is the opening:
   "One reference implementation, written from the mathematical
   definition, against every PageRank the estate and its candidates
   actually ship." ("Favourite" and "made real" are flourish with no
   referent and no measurement; the remainder of the original sentence
   is accurate, and the body's grades stand as written.)
