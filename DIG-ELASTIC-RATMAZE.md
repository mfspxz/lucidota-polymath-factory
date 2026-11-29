# DIG — Elastic Ontology (DOC-027) + Rat Maze (DOC-035)

Wave 2, workflow 3. Recovery dig from primary text, not the register gloss.
Compiled 2026-11-29. Method: FTS5 set-based queries over the Hypertimeline
snapshot (`~/workspace/drive-archive-embed/work/state-2026-11-18.sqlite`,
read-only), chunk-window reconstruction by (source_id, line_start), and
workspace greps. Coverage statement: the snapshot's chunk corpus + the
local workspace as of this dig. A not-found below is a statement about
that coverage, verdict UNKNOWN — never a fact about the estate entire.

Register glosses under test (capability map, historical lead index):

- **DOC-027** — "INDY_READS elastic ontology / autonomous memory decay —
  Cluster incoming concepts with streaming split heuristics and retain or
  decay tentative memory."
- **DOC-035** — "Rat Maze / Serpentina self-righting — Use graph
  co-occurrence and adversarial abduction to investigate hypotheses;
  detect stalled workers and retry/dead-letter them."

Anchor source for almost everything recovered: the Diogenes monorepo
dump, present twice in the corpus as duplicate mirrors —
`added-remote-repos-diogenes.md` (Drive source id
`1IXSymv7y2AvGiEQfYCYTR_NihE58ge6G`) and
`added-remote-migrations-diogenes.md` (id
`1p7VODRcjQllEX3fyFeW3u3Akp0JX-GPF`). Line numbers below are the first
mirror's. Chunk sha256 values are the DB's own content hashes.

---

## 1. DOC-027 — Elastic Ontology

### 1.1 Evidence found

**E1. The compressor is a real Rust binary with a defined interface.**
`scripts/indy_siphon_extractor.py` (chunk id
`3c17f3218548af02c68d393ba0b876804dc307f23219b6a2afb5074e8b605079`,
sha256 `bc3e874411f153a0fcee5dbb9c167db29b88c0950000139bc5705d1c3275de69`,
line 255142 ff.) — header verbatim: "INDY_READS → MALKOVICH SIPHON
bridge. Takes Indy_READs book chunks (500-token cleaned text) and feeds
them through the ElasticOntologyCompressor." The binary is
`01_REPOS/lucidota_resonance/target/release/lucidota_elastic_shape`,
invoked with `--artifact-uuid`, `--source`, `--min-dims`, `--max-dims`,
`--entropy-hint`, `--threshold`, and `--signal TOKEN=VALUE` pairs; it
returns JSON: `shape_vector`, `residual_vector`, `fidelity`,
`collision`, `dimensions`, `active_resonances`. Indy provenance in the
gloss: **PROVEN** — 1,128 book chunks were the stated input set.

**E2. The persistence schema makes the adaptivity explicit.**
`[REDACTED-TOKEN]` (line 130656 ff.; chunk
sha256 `0297484a802998fd4f6802baa023697c6cb31c0c3f2858fe82d89970096ad11a`):
table `lucidota_runtime.elastic_shape_receipt` stores per-artifact
`dimensions`, `entropy_hint`, `fidelity`, `residual_mass`,
`residual_vector`, `collision`, `active_resonances`; a companion table
`lucidota_runtime.shape_residuals` stores **`suggested_dimensions`**
alongside the dimensions actually used. Header comment, verbatim:
"Runtime-only elastic shape receipts and residuals. UUID stays identity;
shape signature stays routing/context only. This is intentionally NOT
canon truth."

**E3. The pipeline position: path signature → sheaf gate → elastic
compression.** `scripts/rigid_topology_pipeline.py`,
`phase1_geometric_ingestion` docstring (lines 322979–323071; chunk
sha256 `eb39b2491069928449bae91decebcc84a8a7cc0e3d1c9c1160cd6aec0912badb`):
"Path Signature → Sheaf Cohomology → Elastic Ontology Compressor…
elastic_shape: Compress validated tensors to shape vectors." Step 1c is
commented "Elastic Ontology Compression" in code. Extract of this window
saved during the dig: sha256
`cd3140c4e5f642f70ba2084ee54516df7a316767968ae469a3b1f1938d9b3df5`.

**E4. The semantics are geometric, and loss is measured, not hidden.**
`scripts/jepa_reconstruction_loop.py`'s RECONSTRUCT_PROMPT (line 256216
ff.): "Below is the geometric JSON shadow of a text passage — its
shape_vector, fidelity, and active_resonances after being compressed
through an Elastic Ontology Compressor. The original text was destroyed.
You must hallucinate it back from the geometry alone." The loop scores
reconstructions against the original (Jaccard overlap) — the system
treats the shape vector as a lossy geometric summary whose information
loss is a first-class, quantified output (`fidelity`, `residual_mass`,
`residual_vector`).

**E5. The decay half of the gloss lives in a different module.**
`ALGOS/pheromone.py` (line 159584; chunk sha256
`cfe7a7c7e98f3bd1d30f7570c3b11e72f61cd8b0af11fb8c4a476a0d3ded1863`):
"Darwinian surface pheromone worker… records surface
usage/promote/decay signals in [REDACTED-TOKEN]" Signal
kinds: generated / used / promoted / forked / decayed / archived /
operator_selected. Decay is literal exponential half-life:
`decayed = value × 0.5^(hours / half_life_hours)`, default half-life
604800 s (7 days), applied by a decay worker that writes back the
decayed value. It "never mutates canonical graph/state."

### 1.2 Recoverable semantics

An "elastic ontology" in the recovered text is **not a concept graph**.
It is an adaptive-dimensionality compressor:

1. Input = weighted signals (token/frequency pairs from a text chunk, or
   tensor features from a path signature).
2. Output = a fixed-length `shape_vector` in a dimension chosen between
   `--min-dims` and `--max-dims`, guided by `--entropy-hint` and a
   `--threshold` (0.05–0.1 in call sites).
3. Every compression emits a receipt: the dimension used, a `fidelity`
   score, the `residual_vector`/`residual_mass` (what didn't fit), a
   `collision` flag (two artifacts mapping to the same signature), and
   `active_resonances` (which named patterns the shape excites).
4. When representation fails (collision / high residual), the residuals
   ledger records `suggested_dimensions` — the resolution the artifact
   *should* have received. Resolution is therefore **error-driven**: the
   system's own loss measurements say where more dimensions are owed.
5. The shape is explicitly a routing/context handle, never identity and
   never truth: "UUID stays identity; shape signature stays
   routing/context only."

Two deflations the record forces:

- **The elasticity was pinned off at both recovered production call
  sites.** The Indy siphon and the rigid-topology pipeline both invoke
  the binary with `--min-dims 64 --max-dims 64` (fixed). Only the
  standalone emitter (`scripts/luci_elastic_shape_emit.py`, line 273158
  ff.) exposes the full 2–128 range. The adaptive mechanism exists in
  the interface and the schema; its exercise in anger is **not
  evidenced**.
- **The compressor's internals are not recovered.** No Rust source for
  `lucidota_elastic_shape` / the `lucidota_resonance` crate appears in
  the searched corpus (FTS for its type/function names returns no
  source). How dimensions are selected, what a "resonance" is
  mathematically, and how the shape vector is computed remain **UNKNOWN**
  — interface, schema, callers, and downstream consumers only.
- **"Cluster incoming concepts with streaming split heuristics" is not
  in the recovered text.** No clustering, no concept nodes, no split
  rule over a graph. The gloss's clustering language is the register
  author's abstraction, not a recovered mechanism. Likewise "retain or
  decay tentative memory" describes pheromone's surface-signal
  lifecycle (E5), a separate module the gloss fused into DOC-027.

### 1.3 Verdicts — DOC-027

| Claim | Verdict |
|---|---|
| An Elastic Ontology Compressor existed and ran on Indy Reads material | **PROVEN** (E1, E3, E4) |
| Representation resolution adapts, driven by fidelity/collision/residual, with `suggested_dimensions` recorded | **PROVEN as designed** in interface + schema (E2); **UNKNOWN as exercised** (call sites pin dims) |
| It clusters incoming concepts / splits a concept graph | **UNSUPPORTED** by recovered text — no such mechanism found |
| Autonomous memory decay is part of it | **MISATTRIBUTED** — decay is pheromone's half-life lifecycle (E5), a distinct module |
| Compressor algorithm internals recoverable | **UNKNOWN** — Rust source absent from searched corpus |

## 2. Bearing on H3 (hierarchical graphs)

H3, as the sheaf red team framed it: hierarchical graphs improve
computational efficiency through abstraction — test arm = Louvain
quotient graph (coarsen by community, solve on the quotient, refine on
the original).

**Does the elastic ontology anticipate Louvain-style
coarsening/refinement? No — and yes, at a different level. Both halves
from the text:**

- **Mechanism: NO.** Louvain coarsening partitions *graph nodes* into
  communities, aggregates communities into supernodes, and iterates on
  the quotient graph; refinement projects a solution back down. The
  elastic ontology has no graph, no partition, no aggregation, no
  quotient, no projection. Its objects are per-artifact vectors; its
  "resolution" is the dimension of a continuous embedding, chosen per
  artifact, independently. Nothing in E1–E4 maps one onto the other,
  and importing Louvain vocabulary onto it would repeat the register
  gloss's error.
- **Control law: YES — and this is the genuinely transferable idea.**
  The elastic design embodies a principle H3's experiment currently
  lacks: **resolution change is driven by a measured local quality
  signal, and the cost of being wrong is ledgered.** Fidelity /
  collision / residual_mass are computed per unit; `suggested_dimensions`
  records, per unit, the resolution the quality signal demands;
  receipts make every resolution decision auditable. Translated to the
  hierarchical-graph arm: coarsen where a measured signal (e.g.
  quotient-vs-flat answer divergence, per-community residual) says the
  abstraction is faithful; refine exactly the regions whose residual is
  high; record per-region residuals the way `shape_residuals` records
  `suggested_dimensions`. That turns H3's single global bet ("hierarchy
  pays / doesn't pay at 79k nodes" — red team's prediction: fails) into
  an adaptive, per-region policy with a built-in falsifier: if residuals
  don't predict where refinement helps, the control law is dead even if
  flat hierarchy is.
- **The sheaf gate is the same pattern one level up** (E3): local
  patches are checked for global consistency *before* compression, and
  incoherent patches are shunted to a residual stream rather than
  trained on. Consistency-gated admission + residual ledger is the shape of the
  one recovered pipeline for "abstraction with an audit trail."

## 3. DOC-035 — Rat Maze / Serpentina

### 3.1 Evidence found

**R1. Serpentina's full source is recovered — and it is not a
hypothesis engine.** `[REDACTED-TOKEN]` (chunk
id `ca245f7ead5898c02d80bab26096546f73afc6ac6fc4bdcc5c390a54d7f19d8c`,
sha256 `08e9388d91af36006012d7128ad532e3bc9a18a5cf9c8419157e5f05bc51125a`,
line 161142), complete at ~40 lines. Docstring verbatim: "Chelydra
serpentina self-righting morphology primitive. Biology origin: shell
shape and body mass influence flip time. LUCIDOTA use: recovery scoring
for toppled workflows: long/flat/high-mass states need stronger
assistance; compact/spherical states self-recover faster." The entire
mechanism: `sphericity_index`, `flatness_index`,
`righting_time_index = mass^(1/3) · exp(0.35 · flatness) / neck_lever`,
and `recovery_priority` = that index normalised to 0..1 as a
"scheduler rescue/rollback assistance" score. No graph. No hypotheses.
No search. The TICKLETRUNK catalogue entry (line 106898; chunk sha256
`82b523f502fcfdd54c7ac3c09308aab8014814b9c1f48aed5f74d20da8d00c12`)
agrees word-for-word. The gloss's second half ("detect stalled workers
and retry/dead-letter") is a loose paraphrase of this recovery-scoring
role — the module itself only *scores*; any retry/dead-letter behaviour
belongs to whatever scheduler consumed the score, not recovered here.

**R2. The abduction half is real — as doctrine, in RFC-180.**
`00_PROJECT_BRAIN/RFCS/RFC-180-ABBA63.md` (chunk id
`ce6a2aed41720737df96ed5fb815ed2f58b296d0d408d4590a212840ea268ccd`,
sha256 `bc0084f7fdff1c0d62c46d3adc00fc4057fbd17b99be7032f459b38754e630ed`,
line 33844), recovered in full. "ABBA63 / Abductive-Not-Credulous
Heuristics… high-abduction, high-honesty, low-ego,
low-unlabeled-certainty." Its contract: generate multiple hypotheses,
label confidence and evidence state, seek contradictions, preserve
hunches without promoting them. Its stack is a hygiene pipeline — hunch
capture → evidence demand ("what would support, contradict, or falsify
the hunch") → decision-hygiene scan (`ALGOS/decision_hygiene.py`,
deterministic feature scoring) → regret/EV ranking
(`ALGOS/regret_engine.py`) → reversibility bias → receipt. Its stated
correctness property: "keep abductive imagination labeled and action
selection inspectable." It carries explicit falsifiers (§8) — for the
RFC itself.

**R3. A surrounding "abductive" family exists** (catalogue, line
106898 ff.): `scripts/abductive_db_os_gate.py`,
`abductive_next_move_engine.py` ("rank next safe moves from abductive
DB OS board state"), `bytewax_abductive_blender.py` ("abductive
hypothesis blender" over event flows), ABSURD abductive ledgers/gates.
These are plumbing around the RFC-180 stance — hypothesis *bookkeeping*
over boards and queues. Their sources were catalogued, not read in
full; graded as leads, not semantics.

**R4. The name "Rat Maze" is unattested in the recovered text.** FTS
over the snapshot: `"Rat Maze"` = 0 hits; `maze` = 21 hits, all
metaphorical ("no new maze, just the next container") or unrelated.
No file, module, or document named Rat Maze was found in the searched
corpus or the workspace. The name survives only in the register gloss
itself.

### 3.2 Does Rat Maze specify anything SME-like?

**No. Verdict: DISPROVEN for the recovered corpus** (with the standing
coverage caveat — a not-found is about the searched corpus; but here
the *named referent itself*, Serpentina, is fully recovered and
contains none of it, which is stronger than absence).

SME (per REDTEAM-SHEAF) requires: two hand-encoded structured
representations (predicate descriptions of a base and a target), a
systematicity-weighted **relational** matching that computes
correspondences between them, and candidate inferences projected from
base to target. None of the recovered material contains any of the
four:

- Serpentina (R1): a scalar morphology score. No representations, no
  matching, no correspondences, no inference projection.
- RFC-180 (R2): a discipline for *handling* hypotheses once formed —
  label them, demand falsifiers, rank actions by regret. It specifies
  no representation language for hypotheses, no similarity or mapping
  computation between domains, and no transfer mechanism. Its one
  graph-adjacent line routes HUNCH/HYPOTHESIS/CLAIM/EVIDENCE as
  distinct *ontology types* (GO) — typing, not matching.
- The abductive family (R3): ranks "next safe moves" from board state
  — action selection again, not structural mapping.

The gloss's "graph co-occurrence" phrase has **no recovered source at
all**: no module in the searched corpus computes hypothesis
investigation from graph co-occurrence. (Co-occurrence machinery exists
elsewhere in the estate's graph work, but nothing ties it to Rat Maze,
Serpentina, or abduction in any recovered text.)

So DOC-035 as written is a **register fusion**: two real, unrelated
artifacts — a turtle-morphology recovery scorer and an
abductive-hygiene doctrine — compressed into one entry, plus a name
("Rat Maze") and a mechanism ("graph co-occurrence") that the recovered
record does not attest. This is the same failure shape the sheaf red
team found in the sheaf paste: vocabulary assembled from real parts
into a capability none of the parts specifies.

### 3.3 Verdicts — DOC-035

| Claim | Verdict |
|---|---|
| Serpentina self-righting exists | **PROVEN** — full source recovered (R1) |
| It scores recovery of stalled/toppled workflows | **PROVEN** as its stated purpose; scheduler consumption **UNKNOWN** |
| Adversarial abduction is an estate doctrine | **PROVEN** — RFC-180 ABBA63, full text (R2) |
| Rat Maze is a distinct attested system | **UNSUPPORTED** — name unattested outside the gloss (R4) |
| It investigates hypotheses via graph co-occurrence | **UNSUPPORTED** — no recovered source |
| Anything SME-like is specified | **DISPROVEN** for the recovered corpus — no representations, matching, correspondences, or inference projection anywhere in R1–R3 |

## 4. Bearing on the sheaf band (both concepts)

Recovered *in the same window* as Serpentina, verbatim and complete in
structure: **`ALGOS/sheaf_cohomology.py`** — a correct cellular-sheaf
implementation (Hansen & Ghrist 2019 and Curry 2014 cited in its
docstring): stalks `F(v) = R^dim_v`, restriction maps per incidence,
coboundary δ: C⁰→C¹, `consistency_residual()`, `global_inconsistency()`
= ||δs||², `inconsistent_edges()` ranked by residual norm, sheaf
Laplacian L = δᵀδ whose nullspace is the globally consistent sections.

Three consequences for the band:

1. **The estate already owns the H1 machinery.** The sheaf-H1
   experiment (running) does not need to build or port a sheaf engine;
   a working one exists in ALGOS, in Python. (Rust-or-gtfo applies to
   deliverables; as a reference oracle for the Rust arm, this is
   exactly the retained-oracle pattern.) Its restriction maps are, as
   the red team predicted, **hand-supplied by the caller**
   (`set_restriction(edge, src_map, dst_map)`) — the primary source
   confirms the structural critique: the sheaf checks consistency of
   given translations; nothing in it discovers them. In the one
   recovered production use (E3), the restriction maps are identity
   matrices and the "sheaf gate" degenerates to comparing two halves
   of one vector — sheaf machinery at its most trivial instantiation.
2. **Elastic ontology + sheaf were one pipeline, not two ideas** (E3):
   path signature → sheaf consistency gate → elastic compression →
   residual ledger. The June estate's actual composition is
   *consistency-gated lossy abstraction with receipts* — which is H1's
   hypothesis (consistency across local representations) in trivial
   instantiation (identity restriction maps over two halves of one
   tensor): the local representations were two halves of a
   single tensor, so the consistency being checked was nearly free.
   H1's real test remains the one already designed: overlapping views
   that were *independently produced*, where restriction maps must do
   genuine work.
3. **For H2, the dig hardens the red team's verdict.** The estate's
   own history contains the same pattern as the paste: impressive
   relational vocabulary ("Rat Maze", "graph co-occurrence",
   "adversarial abduction") resolving under recovery into (a) a scalar
   scoring function and (b) a labeling discipline. Neither is a mapping
   engine. If structural analogy is ever built here, it starts from
   zero — RFC-180 contributes only its *epistemic hygiene* (hunches
   stay labeled, falsifiers demanded in advance), which is worth
   keeping as the acceptance discipline for any H2 arm, not as the arm.

## 5. One-paragraph synthesis

DOC-027 recovers to a real, running, *geometric* system — adaptive-
dimensionality compression of Indy Reads text with fidelity/residual
receipts and an error-driven `suggested_dimensions` ledger — whose
transferable element to H3 is not coarsening but its **control law**:
measure the loss of every abstraction, per unit, and let that
measurement drive where resolution increases. DOC-035 recovers to a
fusion that dissolves: Serpentina is a 40-line workflow-recovery
scorer, ABBA63 is a hypothesis-hygiene doctrine, "Rat Maze" and its
graph-co-occurrence mechanism are unattested, and **nothing SME-like
exists in the recovered record**. The register gloss is a lead
generator, not evidence — both entries prove it, in opposite
directions: one undersold a real system, the other oversold two small
ones into a system that never was.
