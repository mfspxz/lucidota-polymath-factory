# PRIOR-ART-SYNTHESIS — mechanisms, composition map, five permissions, errata

Mission: PRIOR-ART-SYNTHESIS (2026-11-29). Source library:
`~/workspace/polymath-factory/prior-art/` (MANIFEST.tsv: 24 rows, 20 ACQUIRED,
3 PAYWALLED, 1 FAILED). Grades for unacquired texts rest on
`~/workspace/polymath-factory/PRIOR-ART-VERIFY.md` and are marked as such.
Pointers are to the extracted `.txt` files in the library and use the section /
definition numbers printed in those texts.

## Coverage statement (house rule: name what was not read in full)

Read in full: de Kleer ATMS; IJCAI-2011 managed MCS; CEUR-738 IMPL;
McSherry CIDR 2013; Hansen & Ghrist; Semantic Units; Donto; VerSum;
TerminusDB explanation docs.
Read substantially, remainder PARTIAL as noted: de Kleer *Problem Solving
with the ATMS* (§§1–6.1; §§6.2–end + references unread); JAIR 2017
(§§1–5.1; preference-realization detail, complexity sections, appendices
unread); Milner TR-614 (Abstract, §§1–2, 5, 6.1–6.3; §§3–4, 7–14
contents-mapped only); Radul & Sussman (§§1–4, 6.1–7, App. A–C.3; §5 and
§6.1 head partial); Kleppmann CRDT-JSON (§§1–4.1; formal rules detail and
appendix proof partial); local-first essay (seven ideals + architecture
survey; closing technology sections partial); CCF VLDB 2023 (§§1–9;
§§4.3-tail/5.1-head and §8-tail partial); CCF TR 2019 (Abstract, §§I–III;
§§IV–X partial); CCF NSDI 2025 (§§1–6.1; §§6.2–8 partial).
Not inspected by design constraint: the two repo tarballs
(`differential-dataflow-repo.tar.gz`, `CCF-repo.tar.gz`) were never
extracted. Every repo-level claim below rests on the papers, not the code.
Unacquired (paywalled/failed — sections say so and stop): Doyle 1979;
Belnap 1977; Giunchiglia & Serafini (MCS origin paper); de Kleer
"Extending the ATMS".

---

## 1. MECHANISM EXTRACTION

One mechanism per work, stated as an implementable rule.

### 1.1 Doyle 1979, "A Truth Maintenance System" — TEXT UNACQUIRED

Everything in this subsection rests on an unacquired text. Basis:
PRIOR-ART-VERIFY.md §8 (spot-check grade PROVEN: JTMS; dependency-directed
backtracking; single context) and de Kleer's secondary account in an
acquired text (*Problem Solving with the ATMS*, §6, comparison to Doyle
[9]). No mechanism claim here is stronger than those two sources.

- **Mechanism (as graded/secondarily attested):** justification-based belief
  revision in a *single* current context. Nodes are IN or OUT according to
  their justifications; when a contradiction appears, dependency-directed
  backtracking revises the belief state by changing the assumptions the
  contradiction actually depends on, rather than chronological backtracking.
- **Rule form:** inputs = justifications + assumption set; operation = on
  contradiction, compute the supporting assumption set and flip the minimal
  responsible choice; invariant = the current context is consistent, and
  every IN node has a valid justification from IN antecedents.
- **Why it matters here:** it is the single-context ancestor. The estate's
  public ternary verdict with one canonical store is Doyle-shaped; the
  multi-context generalisation is de Kleer's (§1.2). Take the *contrast*,
  not the mechanism: anything Doyle does, the ATMS label machinery does
  without destructive revision.

### 1.2 de Kleer 1986, "An Assumption-Based TMS" (AIJ 28:127–162) — ACQUIRED

File: `dekleer-1986-atms/dekleer-1986-assumption-based-tms.txt`.

- **Mechanism: label maintenance.** Every datum (node) carries a *label*:
  the set of environments (sets of assumptions) under which it holds.
- **Rule:** inputs = a justification (antecedents → consequent). Operation =
  consequent's new label := union over all combinations of antecedent-label
  environments, then delete (a) any environment subsumed by another and
  (b) any environment containing a known nogood. Invariant, restored after
  every primitive operation: every label is **consistent, sound, complete,
  and minimal** (§4.3, §§4.6–4.7). Labels are insensitive to the order in
  which justifications are introduced (§4.6).
- **Supporting rules worth taking with it:** nogoods (the label ⊥ would
  have) are stored separately, minimal elements only (§4.4); context
  membership is a subset test against a label (§4.3); retraction is never
  destructive — conjoin a defeasibility assumption to the justification and
  retract by contradicting that assumption (§4.9); environments implement
  as bit-vectors with per-environment cached nogood checks (§6).

### 1.3 de Kleer 1986, "Problem Solving with the ATMS" (AIJ 28:197–224) — ACQUIRED

File: `dekleer-1986-atms/dekleer-1986-problem-solving-with-atms.txt`.

- **Mechanism: consumers.** A consumer is a fire-once procedure attached to
  nodes (or classes of nodes); when a node's label becomes nonempty in a
  new environment, the consumer runs and emits justifications. Consumers
  are compiled into the justification graph and never rerun on unchanged
  data (§3).
- **Rule:** inputs = antecedent nodes. Protocol restrictions (§3): a
  consumer may examine only its antecedents' data; the antecedents of every
  justification it emits are exactly the consumer's antecedents; it keeps no
  internal state. Invariant = exhaustivity is preserved iff antecedent
  discipline is exact — too few antecedents make labels too general, too
  many make them too specific, and either silently breaks completeness
  (§2.1). Constraint consumers (§5.1) add the anti-reflection rule: a
  constraint never retriggers on values justified only by itself.
- **Control rules:** work is focused by a *kernel environment* (§4.4),
  oneof disjunctions with dependency-directed choice (§4.2), and delayed
  justifications (§4.3) — control prunes search but never surrenders the
  ability to recover exhaustivity (§4, closing discussion).

### 1.4 Managed MCS — IJCAI 2011 (Brewka, Eiter, Fink, Weinzierl) — ACQUIRED

File: `managed-mcs/ijcai-2011-paper138.txt`.

- **Mechanism: the management function.** Bridge-rule heads become
  *operational statements*; a management function
  mng: 2^(F^OP) × KB → 2^(KB × ACC) \ {∅} (Def 3) maps the fired
  operational statements to arbitrary knowledge-base operations — add,
  revise, delete, view update, program update. Ordinary MCS is exactly
  the special case OP = {add} (Prop 1).
- **Rule:** inputs = fired bridge rules + target KB. Operation = apply the
  manager's chosen operations. Invariant available on request:
  *lc-preserving* managers revise with maximal consistent subsets of the
  incoming formulas, which guarantees local consistency of the target
  context after every application (Prop 2, §5.1).
- **Diagnosis/explanation shape:** inconsistency is analysed as pairs
  (D1, D2) — deactivate D1, force-add D2 — with matching explanation pairs
  (E1, E2) (§5.2). Prop 4: with totally coherent contexts, every minimal
  explanation contains a bridge-rule cycle; Corollary 1: acyclic + totally
  coherent ⇒ an equilibrium exists. Cycle-freedom is therefore a
  *sufficient deploy-time check* for guaranteed consistency restoration.
- **Logic suites (§4):** a context's semantics itself can be selected by
  bridge rules — including switching a context to a paraconsistent
  semantics exactly when it is inconsistent (mode rules).

### 1.5 IMPL policy language — CEUR Vol-738, 2011 (Eiter et al.) — ACQUIRED

File: `managed-mcs/eiter-etal-2011-ceur-vol738.txt`.

- **Mechanism: repair policy as rules over diagnoses.** Policies are
  ASP-like rules over reserved predicates (ruleHead, ruleBody±, diag,
  explNeed, explForbid) that derive *action atoms*; core actions are
  @delRule, @addRule, @guiSelectMod, @guiEditMod (§3.1).
- **Rule:** three-step semantics (§3.2, Defs 2–5): (1) compute policy
  answer sets → derived actions; (2) apply each action's (possibly
  nondeterministic, possibly user-mediated) effect; (3) materialise by
  componentwise union in which **addition takes precedence over
  removal**. Invariant = *no automatic repair happens except where a
  policy specifies it, and only to that extent* (§3, Example 5: a swapped
  birthdate is auto-repairable by policy; an allergy conflict must go to
  a human). Methodologies: reason-and-manage once, or iterate (§4).

### 1.6 Preference-based management — JAIR 60:347–424, 2017 (Eiter & Weinzierl) — ACQUIRED

File: `managed-mcs/eiter-weinzierl-2017-jair5416.txt`.

- **Mechanism: governed selection among diagnoses.** A *diagnosis*
  (Def 5) is a pair (D1, D2) — deactivate D1, add D2 condition-free —
  restoring an equilibrium; work with subset-minimal diagnoses (Def 6).
  Two independent governors sit on top: **filters** (Def 8), Boolean hard
  constraints that discard candidate diagnoses wholesale; and
  **preference orders** (Defs 9–10), reflexive-transitive relations from
  which the minimal most-preferred diagnoses are selected.
- **Protected bridge rules (Def 7):** rules in brP may appear in no
  diagnosis at all; Prop 1: protected-minimal diagnoses ⊆ minimal
  diagnoses, and protection does not raise worst-case complexity.
- **Meta-reasoning encoding (Def 12, Props 3–5):** filters and preferences
  are not external code — the MCS is rewritten with one additional
  *observer context* whose beliefs (removed r / uncond r) encode the
  diagnosis being applied; the original bridge rules are protected and
  rewritten to consult it. The observer sees only *that* rules were
  modified, never the contexts' contents — selection governance with
  information hiding preserved (§4, discussion after Example 10).

### 1.7 Milner, UCAM-CL-TR-614 "Pure bigraphs" (Jan 2005) — ACQUIRED

File: `milner-bigraphs/UCAM-CL-TR-614.txt`.

- **Mechanism: two independent structures over one node set.** A concrete
  pure bigraph is G = (V, E, ctrl, G_P, G_L) : I → J (Def 5.2), where the
  place graph G_P = (V, ctrl, prnt) : m → n is an acyclic parent map — a
  forest of nesting/locality (Def 6.1) — and the link graph
  G_L = (V, E, ctrl, link) : X → Y is a hypergraph of connectivity over
  the *same* V. The two projections are independent: either can change
  without constraining the other (Abstract; §1; §5, Fig 3 discussion).
- **Dynamics rule:** a bigraphical reactive system applies reaction rules
  (r, r′) inside *active* contexts only; labelled transitions are derived
  via relative pushouts (idem pushouts) in s-categories (§2), which is
  what makes bisimilarity a congruence (Abstract). Controls come from a
  signature assigning each control an arity and active/passive status
  (Def 5.1); passive nodes admit no reaction inside them.
- **Invariant:** composition is componentwise — compose place graphs and
  link graphs separately, then recombine (§5) — so locality reasoning
  and connectivity reasoning never interfere.

### 1.8 Radul & Sussman, MIT-CSAIL-TR-2009-002 — ACQUIRED

File: `radul-sussman-2009-propagator/radul-sussman-2009-art-of-the-propagator.txt`.

- **Mechanism: cells that merge partial information, values that carry
  their support.** A cell's content only ever grows by a domain merge
  (intervals merge by intersection, §3); a propagator fires when its
  input cells gain information and adds its deduction to output cells
  (§2). Deductions are *supported values* (v&s): a value paired with the
  set of premises it depends on (App. B; generic support-carrying
  arithmetic in App. C.3).
- **Worldview rule (§6.2):** a cell may hold many supported values at
  once. A query under a worldview (a believed-premise set) returns the
  *strongest consequence*: merge all supported values whose premises are
  all believed, preferring the most informative value with the weakest
  sufficient support. Subsumption prunes the store: a v&s is discarded
  when another implies its value with a subset of its support
  (tms-assimilate-one, §6.2). If the strongest consequence is a
  contradiction, its support set *is* the nogood, extracted for later
  processing (check-consistent!, §6.2) — and consequences are not
  propagated out of an inconsistent worldview.
- **Search rule (§6.3):** guessing propagators (binary-amb) manufacture
  premise pairs for choices; when both branches of a guess accumulate
  nogoods, pairwise union of the reasons performs a resolution step that
  learns a nogood mentioning neither guess premise. Contradictions are
  processed smallest-hypothetical-count first (process-contradictions).

### 1.9 McSherry et al., CIDR 2013 — differential dataflow — ACQUIRED (paper); repo NOT inspected

File: `mcsherry-differential-dataflow/mcsherry-etal-2013-differential-dataflow-cidr.txt`.
The repo tarball in the same directory was not extracted (standing
constraint); nothing below rests on repo code.

- **Mechanism: compute on differences over a partial order of versions,
  and never throw the differences away.** Collections are multisets;
  each version t has a difference δA_t; the collection is recoverable as
  A_t = Σ_{s≤t} δA_s (Eq 1). Differences are retained in an indexed
  trace; operators consume strictly prior differences to emit output
  differences (Eq 3, §4.1–4.3).
- **Order composition rule (§3.3):** independent partial orders compose —
  product order (input round × loop iteration) for nested fixed points,
  lexicographic order where priority matters (Examples 1–3; SCC needs
  the 4-dimensional composition). Fixed point = Ingress / Feedback /
  Egress over T × N (§4.2).
- **Consolidation rule (§3.4):** once a frontier passes a version — no
  future difference can arrive below it — differences under the frontier
  are consolidated into a checkpoint. Invariant: work is proportional to
  *changed keys only* (keyed independence, Eq 4, §4.3), and convergence
  is detected structurally: no outstanding differences ⇒ all loops are
  at fixed point (§4.4).

### 1.10 Hansen & Ghrist, discourse sheaves (arXiv:2005.12798; SIAM 2021) — ACQUIRED

File: `hansen-ghrist-discourse-sheaves/hansen-ghrist-2021-opinion-dynamics-discourse-sheaves-arxiv2005.12798.txt`.

- **Mechanism: discord as a computable quantity.** A cellular sheaf F
  assigns a stalk (vector space) to each vertex and edge and a
  restriction map F_{v⊲e} : F(v) → F(e) to each incidence (§2.1). The
  coboundary (δx)_e = F_{v⊲e}x_v − F_{u⊲e}x_u (Eq 2.3) measures
  expressed disagreement per edge; the sheaf Laplacian
  L_F = δᵀδ (Eq 2.5) aggregates it per vertex:
  (L_F x)_v = Σ F_{v⊲e}ᵀ(F_{v⊲e}x_v − F_{u⊲e}x_u) (Eq 2.7).
  Invariant (Hodge, Thm 2.2): ker L_F = H⁰(G; F) = the global sections —
  the assignments with zero discord everywhere.
- **Dynamics rules (use as measures, see §2 conflicts):** diffusion
  dx/dt = −αL_F x converges to the orthogonal projection of x(0) onto
  H⁰ (Thm 4.1). Pinning a subset U (stubborn vertices) yields the
  *harmonic extension* — the minimum-discord completion, existing
  always and unique iff H⁰(G, U; F) = 0 (Thm 5.1). Controllability and
  detectability of the whole system are decided by the same relative
  cohomology vanishing (Thms 6.1–6.2). Bounded confidence is an edge
  potential that zeroes an edge's pull once its discord exceeds a
  threshold D_e (Thm 11.1).

### 1.11 Vogt, Kuhn & Hoehndorf, Semantic Units (J Biomed Semantics 15:7, 2024) — ACQUIRED

File: `semantic-units-2024/vogt-kuhn-hoehndorf-2024-semantic-units.txt`.

- **Mechanism: partition the graph into proposition-sized, addressable
  units.** A *statement unit* is the smallest subgraph carrying one
  human-meaningful proposition; structuring a graph into statement
  units is a **partition of the data-graph layer — every triple belongs
  to exactly one statement unit** (Results, "Statement unit"). Each unit
  is represented in the graph by its own resource with a UPRI and an
  instance of a statement-unit class whose graph pattern is specified
  per class (SHACL/LinkML shapes).
- **Composition rules:** *compound units* collect statement/compound
  units under their own UPRI (hasAssociatedSemanticUnit); item units =
  all units sharing a subject; granularity-tree units follow partial
  orders; *context units* are split by isAbout statements, separating
  frames of reference / discursive vs ontological layers (Results;
  Discussion). Because units are classified, access restriction can be
  enforced by unit class over sensitive subgraphs (Discussion,
  "Managing restricted access to sensitive data").

### 1.12 Donto (Davis, paper dated 2026-06-03) — ACQUIRED

File: `donto/donto-paper-2026-06-03.txt`.

- **Mechanism 1 — the governed alignment (the harvestable core).** A
  predicate alignment is a bitemporal, append-only record
  a = ⟨p_src, p_tgt, r, conf, rs, flags, V, T⟩ (Def 5) with relation type
  r ∈ {exact_equivalent, inverse_equivalent, sub_property_of,
  close_match, decomposition, not_equivalent}, review status
  rs ∈ {candidate, accepted, rejected, superseded}, and **three
  independent safety flags: safe_for_query_expansion, safe_for_export,
  safe_for_logical_inference**. New alignments are born rs = candidate.
  Invariant: the three uses are granted independently — an alignment may
  widen recall long before it may license an export or a deduction
  (§III.D.b).
- **Mechanism 2 — closure materialisation.** Query-time expansion runs
  over a materialised transitive closure C(p) of equivalence-bearing
  alignments that are review-eligible and expansion-safe, respecting
  relation algebra: not_equivalent *blocks* a closure path; sub_property_of
  contributes only in the specialisation→generalisation direction; each
  closure row records a swap_direction flag for paths crossing an odd
  number of inverse edges. Closure and identity are **rebuilt from the
  alignment graph, never mutated in place** (§§III.D.a, IV.D–E).
- **Mechanism 3 — the statement discipline.** Statements are bitemporal,
  context-scoped, polarity-bearing quads (Def 1) anchored by an evidence
  chain statement → span → document revision → content-addressed blob
  (Def 4). Invariants: I1 — every statement is evidence-anchored or
  explicitly hypothesis-only with confidence < 0.95 (Property 1);
  I3 — no destructive overwrite: supersession closes the transaction-time
  upper bound, rows are never deleted (Property 2); identity is a
  reversible hypothesis edge, never a merge (Property 3); incompatible
  live statements coexist, related by typed argument edges
  (support/rebut/undercut/qualify) (Property 4). Over the fabric:
  **cluster, never collapse** — embedding proximity may propose and rank,
  never delete, overwrite, or canonicalise (§IV.F).
- **Engine rule (Algorithm 1, §IV.E):** a single scheduled, idempotent,
  cursor-resumable loop: embed changed symbols → lexical ∪ semantic
  candidate recall → adjudicate *borderline pairs only* → register or
  record negative → rebuild closure and identity. Known negatives are
  never re-adjudicated.

### 1.13 TerminusDB explanation docs — ACQUIRED (docs are the primary source; no canonical paper exists)

File: `terminusdb/terminusdb-explanation-docs.txt`.

- **Mechanism: state as a stack of immutable, content-addressed delta
  layers.** Every commit appends one delta layer; current state is the
  result of traversing the layer stack. Branch, clone, diff, merge, and
  time-travel are all operations over layer stacks, not over mutable
  state. Schema is validated on every write (closed-world, ACID
  commits); periodic delta rollup bounds read cost; succinct structures
  keep the working set in memory (~13 bytes/triple as documented).
- **Rule form:** inputs = a commit against a layer stack; operation =
  append delta layer, validate schema; invariant = no layer is ever
  modified after commit, so any historical state is reconstructible by
  prefix traversal.

### 1.14 Kleppmann & Beresford, CRDT-JSON (arXiv:1608.03960) + local-first essay (2019) — ACQUIRED

Files: `automerge/kleppmann-etal-crdt-json-arxiv1608.03960.txt`,
`automerge/kleppmann-etal-2019-local-first-essay.txt`.

- **Mechanism: convergence by construction, conflict preserved where no
  merge exists.** Operations carry unique IDs and are applied under
  causal delivery over an unreliable, reordering network (§1.2). The
  three design principles (§1.2): strong eventual consistency; no user
  input lost; permutation-invariance of sequential executions implies
  concurrent convergence. Where concurrent writes to a primitive leaf
  cannot be merged, the datatype does not pick a winner — it keeps a
  **multi-value register** returning all concurrent values (§3.1, Fig 1).
  Concurrent creations of the same map key with different types are kept
  in type-tagged namespaces (mapT / listT / regT) rather than forced
  into one (§3.1, Fig 5). Convergence is proved (§4.4 + appendix).
- **Known sharp edge (the paper states it):** preserving everything can
  resurrect structure a user deleted — a list item deleted on one
  replica reappears holding a concurrently-updated field (§3.1, Fig 6).
  Preservation is not free of semantic cost.
- **The essay's contribution is requirements, not mechanism:** the
  primary copy lives on the user's device; servers hold secondary
  copies; seven ideals (no spinners, multi-device, network optional,
  seamless collaboration, the Long Now, privacy by default, user
  ownership) grade every candidate architecture.

### 1.15 VerSum (van den Hooff, Kaashoek, Zeldovich, CCS 2014) — ACQUIRED

File: `versum/vandenhooff-etal-versum-ccs2014.txt`.

- **Mechanism: refereed delegation over computation histories.** The
  client trusts a result if **at least one of m servers is honest**
  (§2.2). Computations are pure functional programs; the verifiable
  state is the *computation history* — the sequence of call/return
  records, returns annotated with step counts (§4.1).
- **Step rule (DetermineNext, §4.2):** extend a history prefix by exactly
  one step, producing a small authenticated-data-structure proof by
  re-running only the innermost incomplete call with nested results
  already known. **History reuse (§4.3):** same function + same
  arguments ⇒ copy the cached history segment instead of recomputing.
- **Dispute rule (DetermineWrong, §6):** binary-search the SeqHash
  prefix roots of two disagreeing histories to their longest common
  prefix, then verify the next step with DetermineNext; a malformed or
  absent reply convicts that server. Theorem 6.4: the correct result is
  obtained in O(m log n) interactions. SeqHash (§5) is the enabling
  structure: a hash forest whose merge rounds are decided by hash-output
  bits, giving a shape independent of construction order, with
  lookup/concat/compare in O(κ log n).

### 1.16 CCF set — VLDB 2023, Technical Report 2019, NSDI 2025 — ACQUIRED

Files: `microsoft-ccf/howard-etal-ccf-vldb2023.txt`,
`microsoft-ccf/ccf-technical-report.txt`,
`microsoft-ccf/ccf-verification-nsdi2025.txt`.
(The repo tarball was not extracted; nothing below rests on repo code.)

- **Mechanism 1 — commit by signature coverage (VLDB §3.2).** The ledger
  is a Merkle tree extended to the right; the primary periodically
  appends a *signature transaction* containing the signed Merkle root of
  the whole prefix. **A transaction is committed only once a later
  signature transaction covering it has itself been replicated to a
  majority.** Commit is therefore a checkable property of the ledger,
  not a promise by a node.
- **Mechanism 2 — offline-verifiable receipts (VLDB §3.5).** A receipt =
  the service signature over a Merkle root + the Merkle proof path from
  the transaction leaf to that root (+ application-attached claims).
  Anyone can verify, offline, that a transaction was committed at a
  stated position — no node needs to be trusted or even online.
- **Mechanism 3 — governance as ledger data (VLDB §5.1; TR §§I, III).**
  The constitution is a programmable document stored on the ledger;
  proposals and signed ballots are ordinary transactions over public
  governance maps; reconfiguration (adding/removing nodes, code updates)
  completes in a single transaction (§§4.4, 6.3). Application logic is
  explicitly **not required to be deterministic** — it may execute
  multiple times, but its transaction is applied exactly once (§6.4).
- **Mechanism 4 — client-visible commit states (NSDI §2).** Transactions
  are COMMITTED, PENDING, or INVALID; pending transactions give
  fork-linearizability-style guarantees, with the Ancestor Commit
  property: if ⟨t.i⟩ is committed, every ⟨t.j⟩, j ≤ i, is committed
  (Property 2). Verification method: **smart casual verification** —
  a TLA+ specification of consensus and of the client consistency
  model, bound to the C++ implementation by *trace validation* running
  in CI (NSDI §§1.1, 4–6); six production-bound bugs were caught this
  way (§7).

---

## 2. THE COMPOSITION MAP

The estate's intersection (operator, 2026-11-29 03:37 CST): paraconsistent
knowledge × deterministic replayable execution × capability-scoped
epistemic authority × residual-driven allocation × reproducible
verification × composable organelles.

### 2.1 Where each mechanism lands

| Mechanism | Lands in | Role |
|---|---|---|
| ATMS labels + nogoods (§1.2) | Paraconsistent knowledge | The provenance core: every claim knows the assumption-sets under which it holds; contradiction is localised to nogoods instead of exploding |
| ATMS consumers (§1.3) | Composable organelles; deterministic execution | Fire-once, stateless, antecedent-exact inference steps — the shape an organelle's inference surface must have to stay replayable |
| MCS management function (§1.4) | Epistemic authority; paraconsistent knowledge | Cross-context repair as *operations*, with lc-preserving managers as the consistency-restoring variant |
| IMPL policies (§1.5) | Epistemic authority | Repair authority expressed as policy data; "no repair except where policy specifies" is the estate's policy-as-data doctrine in published form |
| JAIR filters / preferences / protected rules (§1.6) | Epistemic authority | The selection layer: hard exclusions, preference orders, untouchable rules — governance over *which* repair may apply |
| Bigraph place/link split (§1.7) | Composable organelles | Capsule structure: nesting (place) independent of connectivity (link); cutting a capsule changes place, not link semantics |
| Propagator supported values (§1.8) | Paraconsistent knowledge; residual-driven allocation | Per-value provenance without a central label store; strongest-consequence queries are worldview-relative reads |
| Differential differences (§1.9) | Deterministic replayable execution; residual-driven allocation | The incremental engine shape: retained differences + frontier consolidation = replay and incrementality in one structure |
| Sheaf Laplacian discord (§1.10) | Residual-driven allocation | The residual itself: per-vertex discord (Eq 2.7) is the measurable quantity allocation should chase; relative cohomology decides where pinning can work |
| Semantic Units (§1.11) | Composable organelles; epistemic authority | Proposition-granularity addressing (UPRI per unit) and class-based access scoping |
| Donto alignments + flags (§1.12) | Epistemic authority | The direct ancestor of the five permissions (§3) |
| Donto statement discipline (§1.12) | Paraconsistent knowledge | Bitemporal, polarity-bearing, evidence-anchored claims; identity as hypothesis |
| TerminusDB layers (§1.13) | Deterministic replayable execution | Append-only state reconstruction (but see redundancy, §2.4) |
| CRDT-JSON (§1.14) | Paraconsistent knowledge (sloppy tier) | Convergence without coordination at capsule boundaries; multi-value registers = preserved concurrent values |
| VerSum histories (§1.15) | Reproducible verification | Step-verifiable execution traces; dispute = binary search to first divergent step |
| CCF signature-commit + receipts (§1.16) | Reproducible verification; epistemic authority | Commit as a ledger-checkable property; receipts verifiable offline |
| CCF smart casual verification (§1.16) | Reproducible verification | Spec + trace validation in CI — verification that survives code evolution |
| CCF governance (§1.16) | Epistemic authority (partial) | Quorum ballots authorising reconfiguration — the corpus's nearest approach to an execution permission (§3) |

### 2.2 What composes

- **ATMS labels × differential differences.** Labels answer "under which
  assumptions does this hold"; differences answer "what changed since
  version t". A difference whose payload carries labels is incrementally
  maintainable *and* provenance-complete; consolidation below a frontier
  (§1.9) is safe exactly where labels below that frontier are stable.
- **Sheaf discord × residual-driven allocation × propagator supports.**
  (L_F x)_v is a number per vertex; supported values say *which premises*
  feed each vertex. Discord ranks where to spend refinement; supports say
  what to refine. This is the receipted-adaptive-computation loop
  (PROGRAMME.md) with a published measure and a published provenance
  structure.
- **MCS diagnosis (D1, D2) × JAIR filters/preferences × IMPL policies.**
  The three MCS papers are one stack: generate candidate repairs
  (IJCAI), discard forbidden ones (filters), rank the rest (preferences),
  execute only policy-authorised ones (IMPL). They were designed to
  compose and do.
- **Donto closure × MCS bridge rules.** A materialised alignment closure
  is a bridge-rule set with governance attached; reading MCS equilibrium
  theory over the closure tells you when query expansion can loop
  (Prop 4: minimal explanations need cycles) — acyclic alignment graphs
  are the deploy-time safety case (Corollary 1).
- **VerSum DetermineNext × graphapp journal.** A journaled tick execution
  *is* a computation history; DetermineNext/DetermineWrong give the
  protocol for two executors to find their first divergent tick without
  re-running everything. This is the estate's differential-testing
  practice, formalised.
- **Semantic Units × bigraph capsules.** A statement unit is a
  proposition-sized capsule: place graph inside, link graph across the
  boundary, UPRI as its face. Unit classes give the signature (Def 5.1)
  a vocabulary.
- **CCF receipts × everything.** Receipts are mechanism-agnostic: any
  estate operation that appends to a Merkle-committed log can issue
  them. They compose with all of the above because they constrain only
  the log, not the computation.

### 2.3 What conflicts (named tensions, with the resolution the estate must choose)

1. **ATMS label maintenance vs deterministic tick budgets.** Label
   update is union-over-combinations of antecedent labels with subsumption
   pruning (§1.2) — worst-case exponential in environment count, and its
   cost lands inside the step that must stay bounded for a tick loop
   (graphapp's Drain→Process→Emit→Commit). Unbounded labels break the
   tick budget; bounding labels breaks ATMS completeness. Resolution
   direction: label width is policy data (kernel environments, §1.3),
   and completeness is claimed only inside the declared bound — never
   silently.
2. **MCS bridge-rule firing vs journal determinism.** An MCS admits
   *sets* of equilibria; which one obtains is not determined by the
   rules. A journal replays one history. Feeding bridge-rule firing
   directly into a journaled executor makes replay nondeterministic.
   Resolution: equilibria/diagnoses are *proposals*; a governor selects
   (the Wreck pattern, §2.4); only the selection is journaled. JAIR's
   preference order is the selection rule's published form, supplied as
   policy data, not compiled in.
3. **Donto's LLM adjudication vs the determinism doctrine — excluded,
   and here is what replaces it.** The paper is candid that adjudication
   is "the slowest, most expensive, and only non-deterministic signal"
   (§VIII.B of the Donto paper) and sits on the read path of every
   aligned query. Under COMPUTERS FIRST it cannot be an authority.
   Replacement, assembled from the same paper minus the model: lexical +
   embedding candidate generation (both deterministic given a frozen
   encoder) propose; alignments are born candidate; promotion is a
   governor/operator act recorded as review status — adjudication
   becomes a *proposal source*, never a promotion authority. The
   three-signal shape survives; the third signal's authority does not.
4. **CRDT convergence vs deterministic replay.** CRDT merge is correct
   under arbitrary message order (§1.14) — which means the merged state
   does not determine a unique history. Canonical estate stores are
   journal-first: the history *is* the record. CRDT semantics are
   therefore admissible at capsule boundaries and in the sloppy tier
   (opinions merging across nodes) and inadmissible as the canonical
   write path. The Fig 6 resurrection case is the concrete cost when
   preservation outranks intent.
5. **Emit-free / defer-everything-to-query-time vs the writer/reader
   invariant.** Donto defers typing, alignment, identity, and joining to
   read time (§1.12). The estate invariant (PROGRAMME.md, 2026-11-29
   03:16 CST) is the converse pressure: anything a writer accepts must
   be recoverable by its reader. Deferred typing is safe only while
   every deferred decision remains reversible from stored evidence —
   true for alignments (rebuild-don't-mutate), false for anything the
   write path discards. Emit-free is admissible for the sloppy tier;
   canonical writes keep write-time anchoring (DONTO-AUDIT harvest 1).
6. **Sheaf diffusion as dynamics vs stored-value integrity.** Hansen &
   Ghrist §8 evolves the restriction maps themselves until expressed
   discord vanishes — agents "learn to lie": the seam changes so the
   values need not. As a *measure* L_F is exactly what residual-driven
   allocation needs; as *dynamics over canonical state* it rewrites the
   evidence to fit. Estate rule: diffusion may propose seam adjustments
   (recorded as seam Δ, per the CUT doctrine); it may never adjust
   stored values or maps in place.
7. **VerSum's refereed delegation vs a single-operator estate.** The
   trust rule "≥1 of m servers honest" presumes independent servers.
   The estate has one operator and many *executions*. The transferable
   part is the history/step machinery (§2.2); the delegation trust model
   does not transfer — the estate's analogue of a second server is an
   independent re-execution (differential run, mutation test), not a
   referee protocol.
8. **CCF quorum governance vs single-operator authority, and CCF's
   TEE root of trust.** CCF's guarantees rest on SGX attestation and a
   consortium; the estate has neither and needs neither. What transfers
   is the receipt construction and commit-by-signature-coverage (§1.16),
   both of which are operator-local. The constitution/ballot machinery
   is over-weight for one operator and is not harvested.
9. **MCS logic suites vs one canonical implementation.** Mode rules
   (§1.4, §4 of the IJCAI paper) let bridge rules switch a context's
   semantics at runtime. The composition doctrine (one capability, one
   canonical implementation) forbids silent semantic switching: a suite
   choice is admissible only as receipted policy data attached to the
   context, visible in every derivation it touches.
10. **TerminusDB rollup vs evidence preservation.** Delta rollup bounds
    read cost by compacting layers (§1.13); ORL1's lesson is that
    compaction is where torn/lossy writes hide. Rollup is admissible
    only if provably lossless against the writer/reader invariant;
    otherwise the layer stack grows and the cost is paid in storage,
    not in evidence.

### 2.4 What is redundant with something the estate already has

- **TerminusDB delta layers ≈ the estate's append-only logs.**
  Layer-stack state reconstruction is the estate's existing pattern:
  the ledger (`~/ledger/ledger.py`), the proof-ledger, and ORL1's
  append-only record log with recovery
  (`~/workspace/polymath-factory/ROUND-ORL1-2.md`). Harvest the
  branch/diff vocabulary, not a second store.
- **CCF receipts ≈ proof-ledger signed receipts.** The estate already
  signs deliverables (Ed25519) and keeps an append-only ledger; CCF
  §3.5's construction (signature over Merkle root + proof path) is the
  same family. The delta worth taking is the *offline-verifiable proof
  path* format, not a receipt system.
- **Propagator supported values vs ATMS labels — literature-internal
  redundancy.** Radul & Sussman §6 is a TMS living inside cells; its
  support sets are ATMS labels with a different query rule. The estate
  takes one provenance mechanism (labels, §1.2) and the propagator
  *scheduling* shape (consumers, §1.3) — not both provenance systems.
- **Sheaf discord measure ≈ the estate's recovered sheaf code.**
  `ALGOS/sheaf_cohomology.py` (recovered; see
  `~/workspace/polymath-factory/DIG-ELASTIC-RATMAZE.md`) already
  computes ||δs||²-style residuals over hand-supplied restriction maps.
  Hansen & Ghrist add dynamics and control theory on top of a measure
  the estate already has; they do not supply a new measure.
- **MCS diagnosis selection ≈ the Wreck governor.**
  `~/workspace/polymath-factory/WRECK-MERGE-DESIGN.md` already
  implements proposals → governor selection → apply-selected, with
  decide() pure and selection by submission order + gates. MCS/JAIR
  contribute the *formal shape* of a repair (D1, D2), protected rules,
  and preference orders as policy data — an upgrade to the governor's
  inputs, not a second selection engine.
- **Automerge multi-value registers ≈ sloppy-tier opinions.**
  PROGRAMME.md's sloppy tier already holds concurrent values +
  confidence without picking a winner. The CRDT paper contributes the
  convergence proof obligations and the type-tagged namespace trick
  for boundary sync — semantics the estate should adopt for capsule
  sync, not a new store.
- **Semantic Units' UPRI ≈ estate stable IDs.** Units are addressed by
  persistent resolvable identifiers; the estate rule is sha256 stable
  IDs (EPISTEMIC-AUTHORITY.md §1.2). The unit *partition invariant*
  (§1.11) is the new content; the addressing is not.
- **Donto closure materialisation ≈ ledger indexed projections.**
  SOUL §2: the ledger is canonical history, queried via indexed
  projections, never full replay. Donto's rebuild-don't-mutate closure
  (§1.12) is that rule applied to alignments — confirmation and a
  worked example (swap_direction), not a new mechanism class.

---

## 3. THE FIVE PERMISSIONS

Estate primitive: `~/workspace/polymath-factory/EPISTEMIC-AUTHORITY.md`
(adopted in PROGRAMME.md, 2026-11-29 03:37 CST) — QueryExpansion /
Export / LogicalInference / Execution / CanonicalPromotion, under the
non-escalation law: retrieval relevance must never silently become
inference authority, and inference authority must never silently become
execution authority. What the literature actually supplies, per class:

### QueryExpansion — HAS a direct literature mechanism
- **Donto, Def 5:** `safe_for_query_expansion` is a per-alignment,
  independently-settable flag gating exactly this: whether an alignment
  may widen read-time results. Born unset (rs = candidate); the paper's
  stated posture is "liberal where the cost of error is a few extra
  retrievable rows" (§III.D.b). This is the permission, published.
- Supporting: MCS bridge rules are expansion paths between contexts
  (§1.4) — they define *what may be reached*, though without a
  permission flag on the reaching.

### Export — HAS mechanisms, none typed as a knowledge permission
- **Donto, Def 5:** `safe_for_export` — the second flag; same record,
  independent grant. Direct, but boolean: no scope, expiry, or
  provenance (the gap EPISTEMIC-AUTHORITY.md §1.2 exists to close).
- **CCF map classes (VLDB §3.3, §6.1):** private maps are encrypted
  before leaving the TEE; public/governance maps are plaintext and
  auditable offline. This is an export boundary enforced by
  cryptography — a mechanism, at storage granularity rather than
  claim granularity.
- **Semantic Units (Discussion):** statement units containing sensitive
  information are identified *by class*, and access restrictions are
  enforced over those subgraphs — export control scoped by proposition
  class.

### LogicalInference — HAS a direct mechanism, plus inverse mechanisms
- **Donto, Def 5:** `safe_for_logical_inference` — the third flag, and
  the paper is explicit that the inference-safe set is *strictly more
  conservative* than the query-expansion set (§III.D.a). The
  non-escalation law is present in embryo: expansion-safety does not
  imply inference-safety.
- **JAIR protected bridge rules (Def 7)** are the inverse mechanism:
  material that inference-repair may never touch. **Filters (Def 8)**
  exclude whole classes of derivations from consideration. **ATMS
  nogoods** (§1.2) bound what may be *jointly* believed — a constraint
  on inference inputs, though enforced as consistency, not permission.
- **JAIR meta-reasoning encoding (Def 12):** the observer context is a
  mechanism for governing inference about inference — selection logic
  that sees modifications but not contents.

### Execution — NO literature mechanism in this corpus. Say so plainly.
No acquired text defines a typed permission by which *knowledge* is
granted or denied the authority to cause a state change. The nearest
neighbours are not the thing:
- **CCF governance ballots (VLDB §5.1)** authorise reconfiguration and
  code updates by quorum — but that is *multi-party authorisation of
  operations*, a vote about an action, not a capability carried by
  knowledge. It also presumes a consortium the estate does not have.
- **MCS management functions (§1.4)** *perform* state changes (that is
  what mng does), but the authority is the manager's by construction;
  nothing in the formalism grades which knowledge may trigger which
  operation. IMPL policies (§1.5) come closest in spirit — actions fire
  only where policy specifies — but the policy governs repairs, not a
  per-item execution capability.
Execution as a typed epistemic permission is estate-original design
space (EPISTEMIC-AUTHORITY.md). The corpus supplies the *shape* of the
neighbouring classes and nothing for this one.

### CanonicalPromotion — PARTIAL: promotion ladders exist; a typed promotion permission does not
- **Donto:** the maturity grade µ (hypothesis → candidate → asserted,
  §II.D of the Donto paper) and the alignment review status
  (candidate → accepted) are promotion ladders. But the paper reports
  the gate was not load-bearing in practice: a batch pass promoted
  18,475 of 18,500 alignments to accepted (§§III.D.c, IV.D). A ladder
  that everything climbs is a label, not a permission.
- **CCF commit rule (VLDB §3.2):** promotion to canonical *ledger*
  state is a real, checkable gate — majority replication + signature
  coverage. It is the corpus's strongest promotion mechanism, but it
  promotes *transactions*, not knowledge claims, and its authority is
  quorum, not evidence.
- **VerSum:** a result is promoted when the dispute protocol convicts
  every disagreeing server — promotion by survival of adversarial
  checking (§1.15). A mechanism, for computation results, under a
  multi-server assumption the estate doesn't hold (§2.3.7).
Verdict: CanonicalPromotion has partial mechanisms (ladders, commit
rules, dispute survival) but **no literature mechanism typed as a
permission on knowledge** — like Execution, the *class* is
estate-original; unlike Execution, it has real parts to assemble from
(Donto rs + CCF commit discipline + the Wreck governor's ELIGIBLE
gate, WRECK-MERGE-DESIGN.md).

### Summary

| Permission | Literature mechanism? | Source |
|---|---|---|
| QueryExpansion | Yes — direct | Donto Def 5 flag |
| Export | Yes — direct flag + two scoped mechanisms | Donto Def 5; CCF map classes; Semantic Units class-based restriction |
| LogicalInference | Yes — direct flag + inverse mechanisms | Donto Def 5; JAIR Defs 7–8, 12; ATMS nogoods |
| Execution | **No** | — (nearest: CCF ballots, MCS mng; neither is the thing) |
| CanonicalPromotion | Partial — ladders and commit rules, no typed permission | Donto µ / rs; CCF §3.2 commit; VerSum dispute survival |

The pattern is exact: the literature covers the three *epistemic* uses
Donto factored out, because Donto's problem was retrieval. The two
classes the operator added — Execution and CanonicalPromotion — are
the two the corpus does not solve. That is the open design space, and
it is open in the published record, not just in this library
(coverage-bounded: 20 acquired texts, §0).

---

## 4. ERRATA HARVEST

Corrections the acquired texts (and the audits of them) make to the
operator's original paste (PRIOR-ART-PASTE-2026-11-29.md), to
PRIOR-ART-VERIFY.md, or to tonight's reports. Known items 1–2 included
for completeness; the rest were found in this pass.

1. **MCS origin is 1994, not 1995.** Giunchiglia & Serafini,
   "Multilanguage Hierarchical Logics," AIJ 65(1):29–70, January 1994.
   (PRIOR-ART-VERIFY.md §6a; ACQUIRE-REPORT.md.) The G&S text itself is
   paywalled — the correction rests on the citation record.
2. **UCAM-CL-TR-614 is January 2005, "Pure bigraphs" — not 2001.**
   2001 is Milner's CONCUR paper introducing the framework; the cited
   tech report is 2005. (VERIFY §7; the report's own front matter.)
3. **Hansen & Ghrist dating.** arXiv:2005.12798 v1 is 26 May **2020**;
   the journal version (SIAM J. Appl. Math. 81(5)) is 2021. Citations
   saying simply "2021" name the journal year; the work circulated
   from 2020. (Paper text, p. 1.)
4. **Donto statement count: 39,570,770**, not "39.3M" (Donto paper,
   Table I; VERIFY §1). All Donto counts are point-in-time measurements
   of a live system dated 2026-06-03, and the paper says so (§VI).
5. **Donto paper date and URL.** The paper is dated **2026-06-03** at
   donto.org/pdfs/donto-paper-2026-06-03.pdf. The paste's
   "2026-05-28" path is wrong. (VERIFY §1e.)
6. **Donto's Lean 4 layer is not in the cited paper.** 23 modules / 62
   theorems are author-attested elsewhere; the paper contains no Lean
   layer. (VERIFY §1c.)
7. **"Epistemic operating system for agents" is the paste's gloss**,
   not Donto's wording — UNKNOWN as a quotation. (VERIFY §1d.)
8. **Donto evidence coverage is 2.22%, not "every claim anchored."**
   877,648 of 39,570,770 live statements carry ≥1 evidence link
   (Donto paper §II.C, Table I); 1,886,580 links ≈ 4.77% of statements
   (§V.C). I1 is a write-time invariant; the live corpus predates its
   strict enforcement (§V.C). Any summary stating anchoring as an
   achieved property of the corpus is wrong.
9. **Donto I3 enforcement is procedural, by the paper's own statement**
   (§V.B: realised "procedurally rather than declaratively"). This
   confirms operator correction 3 (2026-11-29 03:37 CST) in its exact
   form: procedural enforcement is explicitly admitted for the
   no-delete invariant; enforcement of the evidence invariant (I1)
   remains unspecified in the paper.
10. **The 0.006% figure is argument-edge density, not coverage**
    (operator correction 2, confirmed): 2,433 argument edges over
    39.57M statements (Tables I, VI). The argument and identity layers
    are, in the paper's own words, "lightly exercised" (§II.D).
11. **Donto paper-internal inconsistency: identity-edge count.**
    Table VI and §VI.B report **122** identity edges; §VIII.A says
    "∼102 identity edges". The paper disagrees with itself; cite 122
    (the tabulated measurement) and flag the other as a typo-class
    error in the source.
12. **Donto's born-candidate governance was bulk-overridden.** The
    design posture (born rs = candidate, promoted on review) is real
    (Def 5), but a batch promotion pass moved 18,475 of 18,500
    alignments to accepted, dominated by close_match (18,080 of
    18,500) (§§III.D.c, IV.D). Reports praising the candidate gate as
    Donto's operating state overstate it: it is the insertion state,
    not the population state.
13. **Donto's recall numbers are silver-label measurements with a
    stated bias.** Semantic 99.7% vs lexical 66.4% (Table IV) is
    measured against the engine's own accepted alignments, and the
    paper flags that the labelled set over-samples lexically-findable
    pairs, making 66.4% an *upper bound* on lexical recall (§IV.A).
    Table III's cosines are explicitly "illustrative" hand-chosen
    pairs. Cite with the caveats attached or not at all.
14. **VERIFY's "Donto repo PROVEN" is superseded.** PRIOR-ART-VERIFY.md
    §1f graded the public repo PROVEN (search-index sighting). The
    source audit (DONTO-AUDIT.md) found github.com/thomasdavis/donto
    returning 404 and absent from the author's repo list at audit
    time. Operator correction 1 stands: repository accessibility is
    DISPROVEN at audit time; historical openness is UNKNOWN.
15. **VerSum has no author "Beyer."** Authors are van den Hooff,
    Kaashoek, Zeldovich (paper title page; VERIFY §9). An earlier
    brief's author list erred (ACQUIRE-REPORT.md).
16. **Radul & Sussman dates and size.** The report is
    MIT-CSAIL-TR-2009-002, issued 26 Jan 2009; the paper itself is
    dated 13 Dec 2008; 52 pages. Citations to a short 2008 paper are
    wrong on both axes. (Report front matter; ACQUIRE-REPORT.md.)
17. **Semantic Units bibliographic record.** DOI
    10.1186/s13326-024-00310-5, J Biomed Semantics 15:7; received
    21 Dec 2022, accepted 14 May 2024, published 27 May 2024 (paper
    p. 16); a 2024 correction (15:10) fixes swapped author name order
    in the original. And the VERIFY narrowing stands: units are
    proposition-subgraphs; "frames of reference" are one use (context
    units), not the definition (VERIFY §4).
18. **CCF "deterministic" does not mean deterministic execution.**
    VLDB §6.4: application logic "is not required to be deterministic,
    it may be executed multiple times but its associated transaction
    is applied exactly once." The paste's "deterministic commits"
    names commit/finality behaviour (VERIFY §10 scope note). Any use
    of CCF as prior art for deterministic *execution* is a category
    error.
19. **DFOL is older than its 2015 preprint suggests.** Ghidini &
    Serafini, arXiv:1507.07755 (2015); journal AIJ 253:1–39 (2017);
    the underlying idea predates the preprint by roughly a decade
    (VERIFY §5). (DFOL text itself was not in the acquisition set;
    this rests on VERIFY.)
20. **The MCS set's centre of gravity is the management extension,
    not plain MCS.** Ordinary MCS is Prop 1's special case (OP =
    {add}) of the IJCAI 2011 managed framework — summaries that treat
    "MCS" and "managed MCS" as synonyms invert the containment.
21. **TerminusDB has no canonical paper.** The explanation docs are
    the primary source (ACQUIRE-REPORT.md). Any citation of a
    "TerminusDB paper" is fabricated by the citer.
22. **Acquisition provenance errata (corpus hygiene).** The first
    acquisition pass fetched the wrong arXiv paper for the sheaf item
    (2105.10189, a GAN paper) and the wrong CIDR paper (Jindal et al.,
    column stores); both were deleted and replaced (ACQUIRE-REPORT.md).
    The CMU Doyle file was a one-page title-page fragment of the 1978
    predecessor — the basis for item 1's FAILED status. These are
    recorded so no later lane cites the replaced files.
23. **de Kleer ATMS trilogy pagination.** "An Assumption-Based TMS"
    AIJ 28:127–162; "Extending the ATMS" AIJ 28:163–196 (PAYWALLED —
    absent from the author's own publications list); "Problem Solving
    with the ATMS" AIJ 28:197–224. Three consecutive papers in one
    volume; citations conflating them misattribute mechanisms
    (consumers are the second paper's, labels the first's).
24. **Automerge paper vs library.** The acquired paper (Kleppmann &
    Beresford, arXiv:1608.03960 v3, Aug 2017) defines the JSON CRDT's
    semantics; it is not documentation of the current Rust library,
    and the local-first essay (Ink & Switch, 2019) is a requirements
    essay, not a mechanism paper. VERIFY §8's one-line spot-check
    ("real Rust CRDT library") is true of the library and should not
    be read as a claim about the paper.

---

## 5. WHAT THE PROGRAMME TAKES (one line each)

Labels with the four-part invariant (§1.2) as the provenance core;
consumers' antecedent discipline (§1.3) as the organelle inference
contract; the MCS stack (§§1.4–1.6) as repair governance, with
preference orders as policy data; sheaf discord (§1.10) as the
allocation residual, dynamics excluded; Donto's governed alignment
record (§1.12) minus LLM adjudication authority; differential
differences (§1.9) as the incremental engine shape; VerSum step
verification (§1.15) over the graphapp journal; CCF receipt format
(§1.16) over the existing proof-ledger. Execution and
CanonicalPromotion (§3) are the estate's own design work — the
literature does not do them for us.
