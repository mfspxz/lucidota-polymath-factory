# RESOLUTION DEBT — FROZEN PROTOCOL

Experiment: does an existing residual predict the utility of refinement
BEFORE refinement occurs? Utility of refining region i:

    U_i = (E_i^before − E_i^after) / C_i

E = measured task error, C = refinement cost. If residuals predict U,
residual-driven allocation of compute is principled. If they do not,
residual-driven allocation is falsified — here, in advance, by numbers
chosen now. This protocol freezes the operationalization before any
arm is executed. No region, residual, error, or utility value may be
produced before this file exists and its sha256 is recorded in
RESOLUTION-DEBT-RESULTS.md. Pre-protocol activity was limited to
aggregate data reconnaissance (counts and existence checks only);
every such number is disclosed where it is used (§1, §9).

sha256: d8f1d4852eb24e892a68df76a067644b73f10b8aa3c03aa58cc3e1297bbdc46e
(Verify: replace the digest on the line above with the literal token
__SHA256_PENDING__ and recompute sha256 of the file; it must match.)

Design lineage: the falsifier that DIG-ELASTIC-RATMAZE.md §2 attached
to the Elastic Ontology control law ("if residuals don't predict where
refinement helps, the control law is dead"), generalized to the
estate's own sheaf machinery. Protocol standard: SHEAF-H1-PROTOCOL.md
— this protocol reuses its extract, its sheaf construction, and its
ground truth verbatim wherever they overlap, so the two experiments
compose. Circularity discipline: REDTEAM-SHEAF.md (ground truth must
not share provenance with the views; baselines get information
parity).

## 0. Claim bound (hard-tail closure)

Verdicts apply ONLY to the resolved stratum defined in §1: the
conversation/file entities whose content identity is attested by a
content sha256 (582 entities, 1,139 representations). The unresolved
mass of the knowledge graph — the overwhelming majority of its 78,817
nodes, where the hard entity-resolution cases live — is EXCLUDED,
because no independent ground truth exists for it. Nothing in this
experiment is claimed about that mass, and nothing in a pass licenses
residual-driven allocation over it.

## 1. Ground truth, the PLAN figures, and a validity note

- Entity identity label (per H1-PROTOCOL §1): two representations are
  the SAME entity iff their properties carry the identical content
  `sha256` — a function of the source file's BYTES, computed by the
  ingest pipelines at parse time. No input to any predictor in this
  experiment (residual, size, cheap disagreement) computes, contains,
  or is derived from that hash; §2 enforces the exclusion.
- The estate-scale statement of the same problem is the kernel-bench
  PLAN's exact known answer (~/workspace/kernel-bench/PLAN.md §4,
  target 1): 547 duplicate (source_id, type) groups in the knowledge
  graph, 16,621 extra nodes, 17,168 nodes in non-singleton components,
  merged canonical node count 78,817 − 16,621 = **62,196**.
- VALIDITY NOTE (pre-registered, not discovered later): H1-PROTOCOL
  §2 measured that 546 of those 547 groups are type='message' nodes
  sharing a container source file — distinct messages of one
  conversation, not duplicate representations of one entity. The
  (source_id, type) grouping is therefore NOT used as per-region
  ground truth anywhere in this experiment. Its sole roles here:
  (a) framing — it is the estate's own statement that the
  reconciliation problem is real and sized; (b) an extract-integrity
  GATE: the run's connected-components pass over (source_id, type)
  must reproduce 547 / 17,168 / 62,196 exactly, or the extract is
  wrong, the run is VOID, and the extract is fixed — the protocol is
  not edited to fit a wrong extract.

## 2. Answer-key exclusions

- `sha256` is the label source ONLY. Excluded from the residual
  construction, the cheap state, the refinement procedure, and every
  predictor.
- `source_id` is EXCLUDED from all of the same. It may appear only
  inside extraction SQL joins.
- `type` and `provider` are VIEW IDENTITY only (which view a
  representation belongs to), per H1-PROTOCOL §2. They are never
  scoring features. Region eligibility (§3) may use view identity —
  knowing a region spans two views is not label information.

## 3. Regions — defined BEFORE any residual is computed

Regions are a frozen, label-free, residual-free partition of the
1,139 representations of the resolved stratum:

1. Blocking graph G0 over the representations. Edge (u, v) iff at
   least one of these metadata keys agrees, where agreement requires
   the field PRESENT and NON-EMPTY at both endpoints:
   - normalized title (lowercase, whitespace runs collapsed, trimmed);
   - file basename;
   - uuid (= coalesce(chatgpt_conversation_id, claude_conversation_id),
     per H1-PROTOCOL §3).
   Keys come from the H1 §3 shared field set only. No sheaf quantity,
   no disagreement score, and no label participates in G0.
2. Regions = connected components of G0 satisfying ALL of:
   - ≥ 3 representations;
   - ≥ 6 candidate pairs (candidate pairs = ALL unordered pairs within
     the component — no blocking inside a region, per H1 §4);
   - ≥ 2 distinct view signatures (type, provider) — a region must
     span views, or there is no cross-representation inconsistency
     for a residual to measure;
   - ≤ 120 representations (oversized components are excluded and
     counted, not split: any split rule would be a designer choice
     made after seeing structure).
3. ALL eligible components are regions. No sampling, no selection.
4. FREEZE: the region manifest (component membership, canonical
   sorted representation ids) is computed, its sha256 recorded in
   the results file, and only then may any residual (§4) or error
   (§5) be computed. The manifest hash must exist before the first
   residual value does; the results file records both timestamps.
5. MINIMUM YIELD: if the rule yields < 30 eligible regions, ARM A is
   BLOCKED-STRUCTURE — reported as such, with the component size
   distribution attached. The rule is NOT adjusted to reach 30.
   (Power note: at n = 30, Spearman ρ = 0.50 is detectable at the
   §7 thresholds; the minimum-yield case can still pass or fail
   decisively, which is why the floor sits there.)

## 4. The residual (the predictor under test)

Per region, build the cellular sheaf of H1-PROTOCOL §5 over the
region's candidate graph — identical stalks (37-coordinate shared
space), identical restriction maps (identity on present coordinates;
the §3 projection onto the shared field set IS the restriction-map
protocol), μ = 1.0, conjugate-gradient tolerance 1e-10 relative
residual, max 2,000 iterations. Per-edge residual energy e(u, v)
exactly as in H1 §5 (energy of the nearest globally consistent
assignment, per edge).

- residual_i (PRIMARY) = mean of e(u, v) over the region's candidate
  pairs. (Mean, not total: total energy grows mechanically with pair
  count, and §7 exists to keep size honest — the primary predictor
  starts size-normalized, and the controls verify that is not enough
  to fake the result.)
- Recorded secondaries: total Σe(u, v), max e(u, v). Neither may be
  promoted to primary after the fact.
- ORACLE CHECK: the estate's own `ALGOS/sheaf_cohomology.py`
  (recovered in full; DIG-ELASTIC-RATMAZE.md §4) is the retained
  reference oracle for the coboundary arithmetic: for every region,
  the harness's ||δa||² on the OBSERVED section a (pure coboundary
  arithmetic, no solve) must equal the Python module's
  `global_inconsistency()` on the same graph and section to within
  floating-point tolerance (relative 1e-9). Disagreement beyond
  tolerance is an implementation finding: the run pauses, the
  discrepancy is recorded, and no result is reported until it is
  resolved. (The Python module is an oracle, not a deliverable —
  retained-oracle pattern, JS-oracle precedent.)

## 5. Error: cheap state, refinement, E_before, E_after

Errors are pairwise merge-decision error rates against the §1 labels,
within each region: E = (FP + FN) / (candidate pairs), where a pair
is predicted SAME or DIFFERENT and the label says which is true.

- CHEAP STATE (E_before): the H1-PROTOCOL §6 graph-matching rule —
  disagreement d(u, v) = number of fields in {title, file, created,
  updated, uuid} present at both endpoints with unequal values;
  predict SAME iff d(u, v) = 0. This is the estate's cheap incumbent
  reconciliation: view-limited, no full records read.
- REFINEMENT (E_after): exhaustive full-record re-resolution of the
  region. For every candidate pair, read the COMPLETE records — full
  properties JSON, the sources-table row, and the attached
  message-node set — and decide by this frozen rule:
  predict SAME iff (1) normalized full-field disagreement = 0 over
  all property keys present in either representation, EXCLUDING
  {sha256, source_id} (§2) and the frozen view-identity key list
  {chatgpt_conversation_id, claude_conversation_id, branch_model}
  (enumerated from the view schemas in H1 §3, not from labels), AND
  (2) where both representations carry a count (asserted or
  structural, per H1 §1), the counts are equal.
  "Exact" here means exhaustive and full-information — every pair,
  every record — not label-peeking: the rule never sees the label
  fields, so E_after > 0 is possible and informative.
- DEGENERACY CLAUSE (stated now, not discovered in the writeup): if
  E_after = 0 in ≥ 90% of regions, utility degenerates to
  E_before / C and the claim under test reads, exactly: "the residual
  predicts the cheap state's error per unit refinement cost." The
  §7 thresholds apply unchanged under that reading, and the results
  file must state which reading the numbers support.

## 6. Utility and cost accounting

- U_i = (E_before_i − E_after_i) / C_i. Regions with E_before_i = 0
  are INCLUDED (U_i ≤ 0: refinement there can only waste or harm —
  real signal, no exclusion).
- C_i (PRIMARY) = records touched by refinement of region i, counted
  by harness counters, never estimated: representations read +
  message-node records read + source rows read.
- C_i (SECONDARY) = wall seconds and CPU-seconds (utime + stime) of
  refinement of region i, reported separately, never mixed into the
  primary U (this box's 1.5 shared CPUs make wall time a noisy cost
  measure; H1 §9 conventions apply). A secondary U computed on
  CPU-seconds is reported alongside, descriptively.
- Extraction cost (building the views/extract) is common to all
  regions and excluded — stated here so it cannot be relitigated.
- Residual computation cost is NOT charged to refinement: the
  residual is the allocator's input and the design question is
  whether it predicts, given that it exists. A descriptive variant
  charging each region its residual-computation CPU is reported in
  the results file; it carries no verdict.

## 7. Statistic, thresholds, null, confound controls — all frozen

- PRIMARY STATISTIC: Spearman ρ between residual_i (primary, §4) and
  U_i (primary, §6) across all eligible regions.
- SUCCESS (residual-driven allocation is principled, for this task):
  ALL of —
  (a) ρ ≥ 0.50;
  (b) stratified permutation p ≤ 0.01 (null below);
  (c) partial Spearman ρ(residual, U | log reps, log pairs) ≥ 0.35
      (confound control 1);
  (d) ρ_residual ≥ ρ_best-cheap-predictor + 0.15 (confound control 3).
- FALSIFICATION (residual-driven allocation is falsified, for this
  task): ρ ≤ 0.20 OR stratified permutation p > 0.05.
- SIZE-ARTIFACT VERDICT: raw ρ ≥ 0.50 but partial ρ ≤ 0.10 → the
  residual is a proxy for region size. This is a falsification of
  the residual claim specifically (see §8), reported under that
  name, not as a near-miss.
- Anything else: INCONCLUSIVE (ternary UNKNOWN). Recorded as such.
  No re-thresholding, no residual redefinition, no region re-ruling,
  no second statistic promoted. One shot.
- NULL: stratified permutation — residuals permuted across regions
  WITHIN region-size terciles (terciles of representation count),
  10,000 permutations, one-sided p = fraction of permuted ρ ≥
  observed ρ. The null preserves the size structure of the data, so
  a purely size-driven correlation cannot reach significance
  against it.
- CONFOUND CONTROLS (the size problem, addressed four ways):
  1. Partial Spearman controlling log(representations) and
     log(candidate pairs) — threshold (c) above. This is the direct
     separation of "residual predicts utility" from "big regions
     have more of everything": whatever correlation survives
     partialling out size is not size.
  2. The stratified null above — significance itself is computed
     against size-preserving permutations.
  3. Cheap-predictor margin: two label-free predictors available at
     exactly the time the residual is (information parity, the
     allocation analogue of REDTEAM-SHEAF's baseline parity):
     (i) region size (candidate-pair count); (ii) mean cheap-state
     disagreement d̄ over the region's pairs — a non-sheaf
     inconsistency measure costing nothing like a sheaf solve.
     Threshold (d) requires the sheaf residual to beat the better
     of them by ≥ 0.15 in ρ. If d̄ predicts as well as the residual,
     allocation by cheap disagreement may still be worth having —
     but the SHEAF-residual claim is falsified, and the results
     file must say so in those terms (the H1 §7 sensitivity-arm
     precedent: attribute the effect to the feature, not the
     machinery, when the feature explains it).
  4. Size-stratified report: ρ computed within each size tercile,
     reported descriptively. If ρ flips sign in ≥ 2 of 3 strata,
     the headline is flagged as stratum-driven regardless of the
     pooled verdict.

## 8. Abandonment

- If FALSIFICATION or SIZE-ARTIFACT obtains, residual-driven
  allocation is abandoned ENTIRELY as an estate policy — not tuned,
  not re-residualed, not re-thresholded, not re-cut into friendlier
  regions within this programme. The negative result is the
  deliverable (estate doctrine: negative results are first-class
  assets; cf. the discovery programme's negative-results register,
  where this outcome would be filed).
- The abandonment reaches the H3 transfer: DIG-ELASTIC-RATMAZE §2's
  adaptive H3 variant (refine regions whose residual is high)
  inherits this verdict. A falsification here kills residual-driven
  refinement in both places; a success licenses running it there —
  as a new pre-registered experiment, not as a corollary.
- A pass is scoped by §0: it licenses residual-driven allocation
  over strata with independent ground truth, and says nothing about
  the unresolved mass.

## 9. ARM B — elastic-ontology shape: BLOCKED-DATA

Arm B would test the same hypothesis in the Elastic Ontology's own
terms: unit = artifact; residual = recorded `residual_mass` (with
`fidelity` secondary); refinement = re-compression at the recorded
`suggested_dimensions`; E = task error of the shape representation
before/after, measured by the estate's own reconstruction scoring
(the JEPA reconstruction loop's Jaccard overlap against the original,
DIG-ELASTIC-RATMAZE §1.1 E4); C = refinement cost in records touched
+ wall/CPU, reported separately as in §6.

IT DOES NOT RUN. Pre-protocol data check (2026-11-29, set-based
queries over the Hypertimeline snapshot
~/workspace/drive-archive-embed/work/state-2026-11-18.sqlite and a
workspace file census; disclosed here per this protocol's recon
rule):

- FOUND: the DDL for `lucidota_runtime.elastic_shape_receipt` and
  `lucidota_runtime.shape_residuals` (DIG E2); views over
  `lucidota_canon.elastic_shape_latest`; the parameterized writer
  code (INSERT with %(…)s placeholders — code that WRITES receipts
  at runtime); schema-owner manifest rows describing the views.
- NOT FOUND: any populated row of either table. No INSERT with
  literal values into either table, no COPY data for them, no
  CSV/JSON export, no saved compressor JSON output, and no live
  `lucidota_runtime` database anywhere in the estate. The receipts
  lived in a runtime PostgreSQL that is not part of the recovered
  estate; only schema, views, and writer code survive, inside the
  Diogenes dump (sources 1IXSymv7y2AvGiEQfYCYTR_NihE58ge6G and its
  mirror 1p7VODRcjQllEX3fyFeW3u3Akp0JX-GPF).
- THE MISSING ARTIFACT, named exactly: **a populated copy of
  `lucidota_runtime.elastic_shape_receipt` joined to
  `lucidota_runtime.shape_residuals`** — per-artifact fidelity /
  residual_mass / residual_vector / suggested_dimensions values for
  the 1,128 Indy Reads artifacts the compressor ran over.
- Regeneration is equally blocked: the compressor binary
  `lucidota_elastic_shape` (crate `lucidota_resonance`) — source
  and binary — is unrecovered (DIG §1.2), so the receipts cannot be
  recomputed either. No substitute dataset is used. A schema is not
  data, and a writer is not its rows.
- UNBLOCK CONDITION (either): (a) recovery of a populated dump or
  export of the two tables (e.g. from a Drive backup of the runtime
  database); or (b) recovery of the `lucidota_resonance` source or
  binary plus the 1,128 Indy inputs — in which case the receipts
  are a NEW, regenerated dataset, labelled as such, never presented
  as the original receipts. If unblocked, Arm B gets its own frozen
  addendum to this protocol (region/unit definitions, thresholds
  mirrored from §7) BEFORE any value is computed.

## 10. Execution discipline

- Extraction is bulk set-based SQL only (joins / GROUP BY / set
  ops), each statement's EXPLAIN QUERY PLAN recorded; no per-row
  fetch loops (estate computational-competence doctrine).
- All computation in the Rust harness; builds and runs under systemd
  (runner script exporting HOME and the cargo PATH), per the
  ancestry-isolation rule.
- Sequencing with H1: this protocol reuses H1-PROTOCOL's extract and
  sheaf construction verbatim. Whichever experiment runs second
  imports the first's extract hash and records it; the two results
  files cross-reference. If the H1 harness exists, it is used; if
  not, §4 is built from H1 §5's frozen specification alone.
- Any deviation from this protocol discovered during execution is
  recorded in RESOLUTION-DEBT-RESULTS.md as a deviation, never
  silently absorbed. The protocol is not edited after the region
  manifest hash exists; corrections arrive as results-file
  deviations or not at all.

## Amendment 1 — Representation instability as a second candidate predictor (Operation BABEL)

Added 2026-11-29, from the operator's Operation BABEL directive
(~/workspace/polymath-factory/OPERATION-BABEL-PASTE-2026-11-29.md).
Timing, stated for the record: this amendment lands BEFORE any value
exists — no region manifest has been computed, no residual, error, or
utility has been produced, nothing has run. It is therefore part of
the freeze in substance, not a post-hoc edit; the header sha256 is
re-issued over the amended file under the same convention (the
pre-amendment body hash was
a2f3784a91e3b47b090443086fe63692e23ffc61905a95403d664269a7f22c4f,
superseded, recorded here for provenance).

### A1.1 The second predictor

BABEL continuously measures which regions of a representation produce
conclusions that fail under meaning-preserving transformations
(permutation, serialization shuffle, graph isomorphism, relabelling,
node relocation — the reversible subset of BABEL's battery). Its
failure distribution is a per-region INSTABILITY score. BABEL's
proposal, adopted here as a hypothesis and nothing more: feed that
distribution into the resolution-debt mechanism as an allocation
signal — regions whose conclusions are representation-sensitive get
more scrutiny; stable regions get less compute.

- instability_i ∈ [0, 1]: supplied by BABEL fixtures over the SAME
  frozen region manifest as §3 (identical regions, identical
  membership — a score over any other partition is a different
  experiment). Fixture contract: the score is the fraction of
  conclusions that fail to survive the battery, where the conclusions
  are the §5 cheap state's pairwise merge decisions over the region's
  candidate pairs, regenerated from meaning-preservingly transformed
  records; the battery (transformation families, instances, seeds) is
  frozen by BABEL's own fixture protocol before scores are delivered,
  and the fixture records the battery version and the conclusion set
  it used. Lossy transformations (zoom out, controlled information
  removal) and evidence mutations (contradictory evidence injection,
  irrelevant subgraph injection) are EXCLUDED from this score:
  conclusions SHOULD change under changed information, so flips under
  them are not representation failures (BABEL's own mathematics makes
  the same distinction — lossy transforms measure abstraction error;
  mutations test appropriate change).
- THE OPERATOR'S GATES, carried verbatim in spirit: **agreement alone
  does not prove correctness** — instability is a fragility measure,
  not an error measure; a conclusion can be stable under every
  transformation and still false against §1's labels, and a fragile
  conclusion can be true. **The predictive value of instability is
  UNTESTED.** That is the arm's status entering this experiment;
  nothing in BABEL's design, and nothing in this amendment, presumes
  the scores predict anything.

### A1.2 Three predictors, one rulebook

The experiment tests THREE candidate predictors of U_i (§6):

- **R** — residual alone (residual_i, §4);
- **I** — instability alone (instability_i, A1.1);
- **B** — both: B_i = rank(R_i) + rank(I_i) across regions (rank-sum
  composite, average ranks for ties; frozen here — no weighting may
  be tuned after values exist).

Each predictor receives the FULL §7 treatment, identically: Spearman
ρ against U_i; the size-stratified permutation null (same terciles,
10,000 permutations); the partial-ρ size controls with the same
≥ 0.35 bar; the cheap-predictor margin (≥ +0.15 over the better of
region size and mean cheap disagreement d̄); the §7 success,
falsification, and size-artifact thresholds UNCHANGED, applied per
predictor. One addition for B only: B must also beat the better of
ρ_R and ρ_I by ≥ 0.10 — a combination that cannot beat its best
ingredient has not earned a two-signal allocator.

Multiplicity discipline: verdicts are per-predictor and the result of
the experiment is the TRIPLE of verdicts. No best-of-three headline
is permitted; no pooled claim is made. The correlation ρ(R, I) is
reported descriptively, and if ρ(R, I) ≥ 0.90 the results file must
flag that the two signals are near-duplicates on this stratum, so
divergent verdicts between them read as threshold noise rather than
as two independent findings.

Zero-variance clause: if instability_i is constant (in particular
identically 0 — a real possibility, since Arm A's conclusion
producers are deterministic machinery that may present no
presentation-sensitive surface for BABEL to measure), Spearman ρ is
undefined and the I and B arms are UNTESTABLE on this stratum —
recorded as such, NOT as a falsification of instability. BABEL's
primary subjects are reasoners whose conclusions are
presentation-sensitive; a null surface here says nothing about them.

### A1.3 What divergent outcomes mean (stated in advance)

- **I passes, R falsified** → the allocation signal is
  representational fragility, not inconsistency energy: what predicts
  refinement payoff is that a region's conclusions do not survive
  re-presentation — the error lives in how the region is represented,
  not in how much its views disagree. Consequences: §8's abandonment
  of residual-driven allocation applies IN FULL (I's success does not
  rescue R); the sheaf residual keeps its H1 role as a consistency
  measurement and loses the allocation claim; instability-driven
  allocation becomes a candidate policy that requires its OWN
  pre-registered adoption experiment — this result licenses the
  hypothesis, scoped to §0's stratum, and does not install the
  policy.
- **R passes, I falsified** → the allocation signal is cross-view
  inconsistency, and representation fragility (as BABEL fixtures
  measure it over these conclusion producers) carries no allocation
  information on this stratum. BABEL's fixtures remain permanent
  regression assets for representation quality; instability earns no
  term in the allocator, and none may be added on intuition.
- **R and I both pass, B fails its A1.2 margin** → the signals are
  redundant for allocation: adopt the cheaper-to-compute single
  signal (the cost comparison is reported descriptively in the
  results file); the combination claim is falsified.
- **B passes while neither R nor I does** → interaction only:
  allocation requires both signals jointly. This is the ONLY outcome
  that licenses a two-signal allocator.
- **Neither passes** → §8 extends: residual-driven AND
  instability-driven allocation are both abandoned for this stratum,
  and the double negative is filed beside the single one.

### A1.4 Dependency and the unavailable case

This protocol does NOT assume BABEL scores exist at experiment time.
The dependency is exact: per-region instability scores from BABEL
fixtures over the §3 region manifest, delivered with the fixture's
battery version and conclusion-set record.

- If the scores are unavailable when the experiment runs: the I and
  B arms are marked **BLOCKED-DATA**, with the missing artifact named
  in the results file ("BABEL per-region instability scores over
  region manifest <sha256>"), and Arm A proceeds on R alone,
  reported as a single-predictor experiment with the block recorded.
  No locally improvised instability score may be substituted — the
  no-substitution rule of §9 applies here identically.
- If the scores arrive later: the I and B arms run as a second stage
  under this amendment UNCHANGED (thresholds already frozen here, so
  late arrival cannot contaminate them), with one blindness rule —
  the scores must be delivered and their sha256 recorded BEFORE
  refinement (E_after) is computed for any region in that stage, so
  the fixture cannot have seen the utilities it is asked to predict.

*Design only. No experiment was run in the making of this protocol;
the only computation performed was the disclosed aggregate recon of
§1 and §9.*
