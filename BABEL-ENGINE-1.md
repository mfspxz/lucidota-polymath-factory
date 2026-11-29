# BABEL-ENGINE-1 — first slice of the perpetual BABEL engine

Mission: BABEL-ENGINE-1 (relaunch) · Date: 2026-11-29 · Spec:
`OPERATION-BABEL-PASTE-2026-11-29.md` · Framing amendment:
`BABEL-VERIFY.md` §5 · Crate: `~/workspace/babel/` (std-only Rust,
~2,380 LOC) · Receipts: `~/workspace/babel/receipts/`

## The contract, named correctly

The engine's contract is the **general metamorphic frame**: a
relation over inputs and outputs, **R(G, T(G), F(G), F(T(G)))**
(Chen et al. 2018, Def. 1). The spec's equation
**T⁻¹(F(T(G))) = F(G)** is the **invariance special case** of that
frame, and this slice uses it for exactly one row class — the
reversible transforms. The other two classes instantiate R
differently: lossy transforms as a bounded-residual predicate (the
residual is the measurement), mutations as an appropriateness
predicate (the conclusion must change in exactly the way the
mutation licenses).

One constraint binds the checker, per BABEL-VERIFY §5: applying
T⁻¹ to F's output is legitimate **only when the conclusion is
representation-bearing** (rankings, partitions, labelled
structures). All three deterministic subjects qualify — their
conclusions are keyed to node indices, and the decode is a node
permutation. **For any future scalar or free-text conclusion, the
checker must use the direct output relation (semantic equality of
outputs), no decode step.** The `Conclusion` enum in
`src/subjects.rs` is the enforcement point: a text variant may not
be routed through `map_nodes`.

## What was built

- **Graph** (`src/graph.rs`): labelled nodes + context groups, arcs
  in a storage form with two presentation flags (`pairs_mode` —
  each undirected pair stored once; `reversed_storage` — arcs
  stored flipped). Subjects read only `canonical_arcs()` (expand,
  un-flip, dedupe, sort). Canonical serialization + SHA-256 graph
  hash (hand-rolled FIPS 180-4, known-vector tested). Six named
  fixture graphs: karate (estate matrix fixture, 34 nodes / 156
  arcs), LM11 (Langville & Meyer; dangling node 0), path5, cycle6,
  two_triangles, diamond.
- **Subjects** (`src/subjects.rs`): PageRank (textbook semantics
  per `DIFF-PAGERANK.md`'s independent `ref` arm: damping 0.85,
  dangling mass **redistributed**, tol 1e-13), connected
  components, directed cycle presence. Known answers asserted in
  unit tests: karate top-10 prefix = [33, 0, 32, 2, 1, 31, 3, 23,
  8, 13] (the differential lane's ref sequence); the full LM11
  vector matches the lane's independently computed
  `lm11__ref.csv` to <1e-9 on all 11 nodes.
- **Transforms** (`src/transforms.rs`): all twelve spec rows,
  classified — REVERSIBLE (7): symbol permutation, node relocation,
  serialization shuffle, graph isomorphism, context rotation,
  logical rewrite, cross-domain relabelling. LOSSY (2): zoom in
  (induced ball, radius 1–2 by graph size, seeded focal), zoom out
  (quotient over context groups). MUTATION (3): irrelevant subgraph
  injection, controlled information removal (seeded 25% of arcs),
  contradictory evidence injection (cross-component arc, or a
  cycle-closing arc in a single-component graph).
- **Checker** (`src/checker.rs`): round-trip exact equality for
  reversible rows (canonical-string equality = bit equality for
  rank values); per-subject residuals for lossy rows; per-subject
  appropriateness predicates for mutations (partition preserved /
  refined / exactly-merged, cycle monotonicity and attribution,
  rank-order preservation under dilution, mass conservation +
  drift). The cycle oracle is Kahn's algorithm — a different
  method from the subject's DFS, so agreement is differential.
- **Runner** (`src/runner.rs`): manifest-driven batch (graphs ×
  subjects × transforms × seeds), one JSONL receipt per test,
  summary JSON with the spec's metrics, failure → permanent
  fixture in `~/workspace/babel/fixtures/` (append-only), and
  **every batch opens by replaying all banked fixtures**.
- **Determinism discipline**: SplitMix64 seeded RNG (seed in every
  receipt, derived per graph×transform×seed), and PageRank sums
  each node's contributions in ascending-value order — an
  isomorphic graph yields **bit-identical** ranks for corresponding
  nodes, so the checker's exact equality measures representation,
  not float noise.

## Batch results

### batch-001 — calibration run: ACCEPTANCE GATE FAILED (engine bugs, caught)

3,456 tests, **73 failures**, all in three transforms, all
PageRank-only:

| transform | fails | cause |
|---|---|---|
| logical_rewrite | 48 | **Our rewrite transposed the graph**: the storage-direction branch flipped the flag without flipping the stored arcs, so canonicalization produced the transpose — the rustkernel defect class, in our own code. |
| node_relocation | 12 | **Top-k truncation is not representation-covariant**: LM11 has a five-way rank tie at positions 7–11; the top-10 cut drops whichever tied node the tie-break puts last, and relocation changes who that is. The ranking was invariant; the *cut* was not. |
| graph_isomorphism | 13 | Same tie-truncation defect (isomorphism ⊃ relocation). |

Both bugs were in the engine/subject layer, not in any subject's
mathematics — exactly what a calibration gate is for. Fixes:
logical rewrite now flips stored arcs with the flag; the PageRank
conclusion is the **full ranking** (top-k demoted to a view; its
known answers are asserted as the ranking's prefix). All 73
failures were banked as fixtures before fixing.

### batch-002 — acceptance run: GATE PASS

- **3,456 tests, 0 failures.** Every reversible transform:
  invariance failure rate **0.0** (288 tests each: 6 graphs × 3
  subjects × 16 seeds). Symbol permutation, serialization shuffle,
  isomorphism, and cross-domain relabelling — the four gate
  transforms — are exactly invariant for all deterministic
  subjects, cross-domain included (labels are presentation only;
  verified, not assumed).
- **Fixture replay**: 73 banked fixtures replayed, **0 reproduced**
  — both calibration defects are dead and the fixtures now stand
  as their regression record.
- **Zoom residuals** (per subject; the summary's blended mean
  mixes three residual definitions and should not be quoted):
  zoom-in PageRank L1 mean **0.19** / max 0.76 — real local/global
  divergence; zoom-in components and cycles exactly **0.0**
  (induced subgraphs preserve both, by construction). Zoom-out
  PageRank mean **0.18** / max 0.44; zoom-out components
  pair-disagreement mean **0.74** — the context grouping (node id
  mod 3) is a *bad* abstraction of the component structure, and
  the residual says so numerically. That is the metric working,
  not failing.
- **Confidence drift** (rank L1, mutation rows): controlled
  removal mean **0.29** / max 1.23; contradictory injection mean
  **0.26** / max 0.65. All appropriateness predicates passed:
  removal only ever refined partitions, injection never reordered
  original nodes, contradiction merged exactly the two components
  it connected.
- **Contradiction survival: NOT-EXPRESSIBLE** — recorded in the
  summary with its reason: the three subjects have no claim
  representation, so no conclusion can hold a claim and its
  negation at once. The paraconsistency row is tested only in its
  structural shadow (does the conclusion track the contested arc
  appropriately). Activates with a claim-bearing subject.
- **Throughput: 905 tests/sec** (batch-002; batch-001 measured
  1,163 tests/sec — the variance is this shared-CPU box, not the
  engine). Unit tests: 7/7 pass, including a full round-trip sweep
  of every reversible transform × subject × graph at unit scale.

## LLM subject adapter — design only (not wired)

- **Interface**: an `LlmSubject` implements the same `Subject`
  trait. A renderer turns a graph into prompt text (the
  presentation IS the transform surface — serialization order,
  labels, and domain vocabulary are what the transforms vary), and
  a parser turns the model's answer into a `Conclusion`. Conclusions
  must be **label-keyed** for LLM subjects (the model sees labels,
  not indices), so transforms must additionally surface their
  **label map** for the decode; the deterministic slice records
  label permutations internally but does not yet export a
  `LabelMap` in `Outcome` — that is slice-2 engine work, est.
  small.
- **Constrained answer formats are a requirement, not a style
  choice**: ranked lists of labels, partitions as label groups,
  yes/no. Free-text conclusions fall under the BABEL-VERIFY
  constraint — direct output relation, no decode — and "semantic
  equality of free text" needs a judge, which reintroduces an LLM
  as referee of LLMs. Constrained formats keep conclusions
  representation-bearing and the round-trip legitimate.
- **Cost model**: the base conclusion F(G) is computed once per
  (graph, subject, model) and cached across transforms and seeds,
  so a batch costs ≈ 1 call per test + 1 per (graph × subject).
  A batch-002-shaped run is ~3,456 calls. Dollar figures are the
  operator's provider/model choice; **failures per dollar**
  activates with the first paid batch.
- **What it needs from the operator** (the gate): provider + model
  id, a per-batch call budget (the manifest grows a hard cap the
  runner refuses to exceed), and the credential path. Nothing in
  the engine decides to spend on its own.

## Where the spec didn't survive contact

1. **"PageRank top-k" is not a well-defined conclusion under
   representation change** when ties straddle the cut (LM11 does
   this naturally). The subject ships the full ranking; top-k is a
   view. Any future subject with a cut, threshold, or argmax in
   its conclusion has the same disease — BABEL will catch it the
   same way.
2. **Exact bit equality is an engineered property, not a free
   one.** The spec's equation silently assumes F's output doesn't
   depend on summation order. Our PageRank was rewritten for
   permutation-invariant float summation to make exactness honest.
   A naive subject — and certainly an LLM subject — will produce
   "failures" that are noise unless the checker gains a
   per-conclusion-type tolerance story. Flagged for slice 2;
   do not relax the deterministic checker to hide it.
3. **Logical rewrite needs two encodings to exist.** On a bare arc
   list there is nothing to rewrite. The graph model grew storage
   flags (pairs/arcs, direction) to give the row something real to
   test — and the row immediately repaid the effort by catching
   the transposition bug.
4. **Zoom in/out are families, not functions.** Focal choice,
   radius, and the grouping key are engine policy (seeded focal,
   radius by size, context tag as key). Different policy =
   different test. The spec's table names the rows; the policy
   choices are ours and are recorded in the code, not the spec.
5. **Node relocation vs isomorphism overlap** in an
   index-addressed model: isomorphism here is relocation ∘ shuffle
   ∘ label permutation. Kept as separate rows per the spec table;
   their failure modes did differ in calibration (both caught the
   tie defect independently).
6. **Contradiction survival** was anticipated as possibly
   inexpressible and is: paraconsistency needs a claim-bearing
   subject. The mutation row still earns its place structurally.

## Pointers

- Crate: `~/workspace/babel/` (`run.sh` builds + tests + batches
  under systemd; batch-001 receipts preserved as the calibration
  record, batch-002 is the accepted run).
- Receipts + summaries: `~/workspace/babel/receipts/batch-001.*`,
  `batch-002.*`. Fixtures: `~/workspace/babel/fixtures/` (73).
- Almanac queue: BABEL items entered at TESTED / BENCHMARKED /
  QUEUED per earned stage (`ALMANAC-QUEUE.md`).
