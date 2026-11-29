# TYPED EPISTEMIC AUTHORITY — estate-wide primitive, spec

Status: SPECIFIED (design only, no code). Operator adoption:
`~/workspace/polymath-factory/PROGRAMME.md:112–129` (2026-11-29 03:37 CST).
Origin: Donto's alignment-governance factoring — born-candidate review
status plus three independent safety flags (query-expansion / export /
logical-inference) — graded and harvested in
`~/workspace/polymath-factory/DONTO-AUDIT.md:174`, `:319–323` (harvest
item 2, "the single most transferable design jewel in the paper").
Extended by the operator from three flags to five typed permissions,
adding Execution and Canonical promotion, under the non-escalation law:

> "Retrieval relevance must never silently become inference authority,
> and inference authority must never silently become execution
> authority." Promotion and execution each require their own grant.
> (PROGRAMME.md:125–128)

Donto's own governance-inheritance idea (I6, "derived claims inherit the
most restrictive policy") is recorded at DONTO-AUDIT.md:211, :219 as the
most interesting governance idea in that system and the one with the
least substance behind it. §1.3 below takes it seriously and gives it a
mechanism.

---

## 1. The type model

### 1.1 The five permission classes

| Class | Governs | Cheap/expensive error |
|---|---|---|
| `QueryExpansion` | What may help *find* information (a corpus, a term set, an embedding neighbourhood may be used to widen a search) | Cheap — a bad expansion wastes a search |
| `Export` | What may *leave* its originating context (to another capsule, another person, another system, a public surface) | Expensive — egress cannot be unsent |
| `LogicalInference` | What may *participate in deriving conclusions* (serve as a premise, an evidence input, a derivation basis) | Medium — a bad premise poisons a cone of conclusions |
| `Execution` | What may *authorize an actual state change* (an effect in the world: a send, a write, a spend, a merge applied to a live system) | Expensive — effects are the double-send class |
| `CanonicalPromotion` | What may *become accepted estate knowledge* (written to a canonical store, a label, a verdict, a standing record) | Expensive — canonical stores are what every later retrieval trusts |

The classes are **capabilities over knowledge**, not truth values and
not severity levels. A grant says *what this material may be used for*,
never *whether it is true* (§5).

### 1.2 A grant is a record, not a flag

Donto's three flags are booleans on an alignment. The estate version is
a typed, receipted record — because a boolean cannot carry scope,
expiry, or provenance, and unscoped authority is the defect this
primitive exists to kill.

```
Grant {
  grant_id:        sha256 of the canonical encoding of the fields below
                   (estate stable-id rule: sha256, never a salted hash)
  subject:         who/what holds the grant — actor id, organelle id,
                   capsule id, or the operator
  permission_class: QueryExpansion | Export | LogicalInference
                   | Execution | CanonicalPromotion
  object_scope:    the material covered — a context, a corpus, a
                   proposition set, a target node/subtree
  context:         context identity per WRECK-MERGE-ADDENDUM-1.md —
                   (time window, scope, abstraction level). A grant in
                   one context asserts nothing in another.
  issuer:          the granting authority for that class (see §1.4)
  issued_at:       tick / timestamp
  expiry:          tick / timestamp, or a revocation epoch
  conditions:      caller-supplied policy data references (§5.1) —
                   never literals baked into an evaluator
  receipt:         provenance of the issuance — a Proof Ledger wsign
                   signature or a journal digest anchoring the event
                   (§3.5), so the grant chain is replayable by a reader
                   who never saw the issuance
}
```

Grants are **non-transferable**. Delegation is a new grant, issued and
receipted as its own event; there is no "pass the flag" operation.
Revocation is an event with an epoch, evaluated as-of (§4.3, test
EA-T4), in the shape of the luci2ota-verifier's `claim_status(id,
as_of)` with revocation epochs (competition wave, Nov 29).

**Born-candidate default.** New material enters the estate with the
empty grant set — storage only. This is Donto's born-`candidate`
review status (DONTO-AUDIT.md:174) generalized from alignments to all
knowledge. The first grant material typically earns is
`QueryExpansion` (error is cheap); each further class is earned by its
own review, never by accumulation of the cheaper ones.

### 1.3 Structure: independent axes, a powerset lattice, one composition rule

**Decision: the five classes are independent axes. The only lattice is
the powerset lattice over grant sets, and the implication graph between
distinct classes is empty.**

Formally: for a fixed (subject, object_scope, context), a holding is a
subset S ⊆ {QE, EX, LI, EC, CP}. Holdings are ordered by inclusion —
that is a Boolean lattice, and it is the only lattice in the design.
Crucially, membership is granted class by class: `LI ∈ S` is never a
consequence of `QE ∈ S`, and no class is defined as a superset of
another. The non-escalation law is exactly the statement that **the
implication graph between distinct classes has no edges**.

Why not a chain (QE < LI < EC, say)? Three of the pairs refuse any
defensible order:

- **Export vs LogicalInference are incomparable.** Material can be
  exportable but not inference-usable: the terminal-audit logs are
  exported raw and unfiltered to the operator's Drive under a standing
  order that simultaneously *excludes* inference by the collector —
  deterministic collection, no LLM inference, no filtering
  (operator order, 2026-11-28; PROGRAMME-adjacent standing record).
  Export-without-inference is not an edge case; it is a load-bearing
  estate behaviour. Conversely, material can be inference-usable but
  not exportable: Meghan Moug's records may sit in the corpus, but the
  operator's standing judgment (2026-11-28) bars them from pattern
  extraction for another person — cross-person comparison uses
  synthetic/public controls only. Inference inside a context,
  export out of it: separate questions, separate grants.
- **Export vs QueryExpansion are incomparable.** A public web source
  may expand a query (its terms may steer a search) without anything
  it returns becoming exportable *as estate knowledge*; and sealed
  internal material may be exportable to the operator while its terms
  must never widen a query into another context (query terms leak
  content — expansion is itself a disclosure channel).
- **CanonicalPromotion vs Execution are incomparable.** A merge
  governor may be granted Execution over a scratch capsule and no
  promotion rights anywhere; a verifier may hold promotion rights
  over a receipts store and no execution rights at all. Neither
  contains the other.

Why not a pure antichain with no structure at all? Because derivation
needs one composition rule, and it is Donto's I6 made mechanical:

**Meet-inheritance.** An artifact derived from inputs I₁…Iₙ has an
*effective* grant set of ⋂ grant-set(Iₖ) (intersected per class, and
only ever evaluated inside a single context). Derivation can only
lose permissions, never gain them. A conclusion derived from
export-restricted evidence is export-restricted, whatever its own
review status — automatically, not by reviewer vigilance. Any
*widening* of a derived artifact's holding is not inheritance at all;
it is a fresh grant (in practice: a `CanonicalPromotion` or
`Execution` grant) issued by that class's authority and receipted.

This is what makes non-escalation structural rather than procedural:
tonight's corpus shows procedural enforcement failing repeatedly
(§2.2); a meet rule cannot be forgotten by a code path, because the
derived artifact's holding is *computed* from its inputs, not asserted
by its producer.

### 1.4 Issuers

Each class has its own granting authority; no authority issues outside
its class.

| Class | Issuer (estate mapping) |
|---|---|
| `QueryExpansion` | The retrieval context's owner (e.g. the Mneme context owner); low ceremony |
| `Export` | The originating context's owner — for another person's material, that person class of decision is the operator's alone |
| `LogicalInference` | The deriving system's governor (merge governor for graphapp; the host for an organelle derivation) |
| `Execution` | The host membrane / operator — the existing approve-before-effect authority (§3.4) |
| `CanonicalPromotion` | The canonical store's verifier (Proof-Ledger-anchored; §3.5) |

---

## 2. The transition map

### 2.1 The four gated transitions

Every silent escalation in the corpus is an unguarded crossing of one
of these four boundaries. Each crossing names its gate:

| # | Transition | Gate | What the gate checks |
|---|---|---|---|
| T-QE | Material → used to widen a search | `QueryExpansion` grant on the material, for the searching context | The material's terms/embeddings may steer retrieval *here* |
| T-LI | Retrieval hit → premise of a derivation | `LogicalInference` grant on the hit, for the deriving context | The hit may be reasoned *from*, not merely *found* |
| T-EC | Derivation / decision → effect in the world | `Execution` grant, issued by the membrane/operator authority | This specific state change is authorized |
| T-CP | Conclusion / effect result → canonical knowledge | `CanonicalPromotion` grant **plus** the evidence precondition (§2.3) | This may be written where later work will trust it |
| T-EX | Knowledge → another context | `Export` grant on the material, for the destination context | This may leave, *to there* |

Notes on the two crossings the operator named explicitly:

- **T-LI is the retrieval/inference boundary.** A search result is
  evidence of *findability* — string match, embedding proximity,
  index presence. None of those is a derivation licence. The gate is
  where a hit's provenance, evidence state, and scope are checked
  before a conclusion may rest on it.
- **T-EC is the inference/execution boundary.** A governor may derive
  that an effect *should* happen with full inference authority and
  still hold no execution authority. The estate already enforces this
  shape in exactly one place (the host membrane, §3.4); the primitive
  generalizes it.

### 2.2 Real instances — silent escalations in tonight's corpus

Each instance is graded from the file cited; these are the failure
shapes the gates exist to make impossible, not hypothetical.

**Instance 1 — T-QE/T-LI: a search-index sighting relayed as fact
(retrieval → asserted knowledge).** The prior-art verify lane graded
Donto's repo "public" from a search-index sighting; the claim was
relayed onward as established. The source audit disproved it: GitHub
API and web fetches return 404, the repo is absent from the author's
231-repo list, no Wayback snapshot exists — "verify lane's sighting
was search-index only" (`DONTO-AUDIT.md:16–19`, verdict table
`DONTO-AUDIT.md:375`, corrections `:379`). A retrieval artifact
(findability in an index) silently acquired the authority of a
verified fact. Under this primitive: index presence carries at most
`QueryExpansion`; the assertion "the repo is public" is a derivation
requiring `LogicalInference`-grade checking against the source, and
its promotion into a report requires T-CP.

**Instance 2 — T-LI + T-CP: absence of evidence promoted to PROVEN.**
luci2ota finding F7: `verify_all` returns PROVEN with
`verified_boxes: 0` on an empty log
(`~/workspace/luci2ota-audit/FINDINGS-CONSOLIDATED.md:56`) — a direct
violation of SOUL §6 (no verification path may report success on
empty input). The verifier held de-facto promotion authority (its
verdict is what downstream work trusts) and exercised it over an
empty evidence set. Same shape, second system: REP-20 open-ontology,
where the empty-chain error is converted into `tier(true, …)`
annotated "(unproven, still portable)" (`bundle.rs:218`), so a
zero-receipt self-signed bundle receives `overall: true`
(`~/workspace/polymath-factory/CLASS-TRUST-ANCHOR.md:47`, `:68`,
summary `:115`). In both, the missing gate is T-CP's evidence
precondition (§2.3): no positive canonical verdict over an empty
evidence set, and the trust anchor pinned *outside* the artifact —
the self-asserted-trust sweep's shared fix shape
(CLASS-TRUST-ANCHOR.md:144).

**Instance 3 — T-CP: an inference rule wrote canonical labels.**
The Facebook provenance backfill applied an operator-anchor
*inference* rule to assign authorship, and its output was written
into the Hypertimeline's source records as attribution — mislabelling
Zack's own 2026-03-23 export tree as Meghan Moug's. The split was
later proven from the export's own profile files, and the standing
record carries the correction as still owed: "the provenance
backfill's operator-anchor rule mislabelled this tree's Hypertimeline
sources as Moug — a correction owed at next touch" (`~/MEMORY.md`,
Facebook provenance correction entry, 2026-11-28). A heuristic
derivation (inference, contested at best) crossed into a canonical
store with no promotion gate, and every later retrieval over those
sources inherited the wrong attribution. Under this primitive the
backfill's output is born-candidate: inference output, promotable
only with its evidence state (here: Both/contested, once the profile
files surfaced) carried into the store — never laundered into a
clean label.

**Instance 4 — T-LI: a library's ranking lined up as the reference
oracle.** The kernel programme's differential design initially placed
petgraph 0.8.3 in the reference-arm role for PageRank. Executed
differentially, petgraph's `page_rank` proved to be *not textbook
PageRank on any dataset*: its inner sum gives every non-predecessor a
rank-weighted teleport instead of the uniform term, then renormalizes
(karate top-10 only 8/10 against the from-definition reference, on a
graph with no dangling nodes; attribution proven by a bit-exact
transcribed clone) — `~/workspace/polymath-factory/DIFF-PAGERANK.md:51`,
`:61–62`. Had the differential not been run, three correct
implementations would have been graded against a wrong fixed point:
a retrieved artifact silently holding inference authority over the
whole benchmark. What caught it was a *procedure* (independent
from-definition reference + differential execution), not a structure.
The primitive makes the structure: a library result enters a
benchmark as born-candidate material; the reference-arm role is a
`LogicalInference` grant it earns by differential agreement, not a
seat it occupies by reputation. (rustkernel-graph's transposed
PageRank, same report, is the identical shape.)

**Instance 5 — T-EX (the positive control).** The two export cases
the estate got right tonight are instructive precisely because the
grant was explicit: the terminal-audit delivery exports raw logs
under a written operator order that *names* the export and forbids
inference/filtering by the collector; and Moug's records were barred
from cross-person pattern extraction by an explicit operator judgment
(2026-11-28). In both, the permission was *stated as data by the
issuing authority* — which is all this primitive asks, everywhere.

### 2.3 The promotion evidence precondition

`CanonicalPromotion` is the only class with a precondition beyond the
grant itself, inherited from the self-asserted-trust class fix
(CLASS-TRUST-ANCHOR.md) and SOUL §6:

1. The evidence set behind the promoted proposition is **non-empty**.
2. The trust anchor (key, history head, grant chain) is pinned
   **outside** the artifact being promoted.
3. The proposition's four-valued evidence state is **carried, not
   upgraded** (§5.2): promotion of Both-state content writes
   Both-state canonical content. Canonical ≠ True-only.

A promotion that fails any leg is refused, and the refusal is
receipted like any other decision (§4).

---

## 3. Where each permission is checked in the existing estate

Graded from source/design files, not aspiration. Scale: EXISTS
(mechanism in code, exercised) / PARTIAL (mechanism exists in one
domain or as convention, not as a typed check on the material) /
ABSENT (the capability exists; no permission check of any kind).

### 3.1 QueryExpansion — Mneme retrieval

**Grade: ABSENT (retrieval exists; the gate does not).**

Retrieval machinery is real: the Hypertimeline store
(`~/workspace/drive-archive-embed/work/state-2026-11-18.sqlite`) with
FTS5 fulltext and embedding tables (chunks / embeddings /
chunk_embedding_map), and set-based FTS querying was exercised
tonight by the workflow-mining lane. But the **Mneme retrieval
router** — the component that would decide *which* retrieval mode a
query gets (cached frequency baseline / graph traversal / vector
retrieval / lexical, per concept class) — is recorded in standing
memory as **CANDIDATE ONLY**: proposed, never built. There is
therefore no component anywhere that asks "may this corpus widen
this query?" Donto's asymmetry table makes the same point from the
other side: the estate has no query surface with governance clauses
at all (DONTO-AUDIT.md:277, asymmetry D4). Material tonight was used
to expand searches (FTS signal terms, embedding neighbours) purely
by operator/lane discretion. The check is absent; the *need* for it
is what Instance 1 (§2.2) demonstrates.

### 3.2 Export — egress surfaces

**Grade: PARTIAL — real gates at two engineered surfaces, no typed
grant on the data itself anywhere.**

- **Host membrane egress approval: EXISTS** for organelle traffic.
  `~/workspace/organelles/crates/organelle-host/src/policy.rs:4–12`:
  the host is the membrane; every effect routes through `HostRef`
  (`approve_write_path` / `approve_egress`); no approved roots
  configured = deny everything (`policy.rs:159`: "write denied: no
  approved write roots configured (default deny)").
- **Egress gate for untrusted principals: EXISTS** in the luci2ota
  tree after FIX-F11: `DefaultDenyPolicy::validate()` now rejects
  `allow_network_egress = true` for `DelegatedAgent |
  UntrustedOrigin` principals, closing a gap where open egress
  "bypasses the scoped-lease model as completely as raw credentials
  do" (`~/workspace/luci2ota-audit/FIX-F11.md`; change at
  `crates/luci2ota-layer3/src/lib.rs:112–122`).
- **But** the estate's bulk egress — Drive uploads, message sends,
  the terminal-audit delivery — is governed by operator
  authorization rules about *the action*, never by an export scope
  carried by *the data*. Nothing on a record says "exportable to the
  operator only" or "never exportable"; the Moug extraction bar
  (Instance 5) lives in instructions, not in the material. The gate
  checks who is sending, not what the material permits.

### 3.3 LogicalInference — graphapp selfcorrect + merge governor

**Grade: ABSENT in the knowledge domain; a PARTIAL analogue exists in
Wreck's code-change domain.**

- **graphapp selfcorrect: no permission concept.** In
  `~/workspace/kernel-bench/graphapp/src/selfcorrect.rs`, evidence
  actors hold observations changeable only by host-injected `Correct`
  supersession, and conclusion actors derive from whatever their
  dependency cache holds. The invalidation condition is purely
  version-based: if a dependency reported, it may be reasoned from.
  Nothing distinguishes "this evidence may be found" from "this
  evidence may ground conclusions" — every retrieved/held value has
  full inference authority by construction.
- **Merge governor (design): conflict gates, no permission gate.**
  The `MergeProposal` type (`WRECK-MERGE-DESIGN.md` §2.1) carries
  proposer, kind, target, payload, `base_version`, `supersedes`,
  `evidence_refs`, `depends_on` — and **no permission field**. Its
  `select()` gates on contention, supersession, dependency cycles,
  and policy preference (§2.5–2.6); the preference list's "authority"
  entry is *proposer precedence*, not an epistemic licence. §4 of
  this spec is the designed remedy.
- **Wreck governor (code): the closest existing analogue.** Wreck's
  `decide()` runs evidence and scope gates (EVIDENCE-01, SCOPE-01)
  before classification, inside
  `~/workspace/wreck/wreck-governor/src/lib.rs` (recovered in
  WRECK-MERGE-DESIGN.md §1.1.2) — a proposal to change *code* must
  prove its evidence and its declared scope before it may be
  reasoned about as a merge. That is a T-LI-shaped gate, in the code
  domain only, checking the *proposal* rather than typing the
  *material*. (Its worker's production path is unwired —
  WRECK-MERGE-DESIGN.md §1.4 — so even there: mechanism exists,
  deployment partial.)

### 3.4 Execution — Wreck governor + host membrane

**Grade: EXISTS — the strongest of the five, and the model the others
copy.**

- **Host membrane: EXISTS.** Approve-before-effect, fail-closed,
  receipted: "Pre-effect approval — REAL, as a membrane, not
  speculation" (`~/workspace/polymath-factory/DIG-LUCI-TRIO.md:97`);
  the hold-at-commit analysis (DIG-LUCI-TRIO.md:165) identifies the
  commit point as where approval already sits. ORL1's
  `EffectStateLog` (reserve/confirm outcome-unknown semantics,
  `~/workspace/organelles/crates/organelle-host/src/receipt_log.rs`)
  is the persistence half: an effect's authority and its outcome are
  separately recorded, so an authorized-but-unconfirmed effect is
  never silently treated as done.
- **Wreck governor: EXISTS as decide/apply separation.**
  `decide()` is pure and never applies; application is a separate
  step over the sealed decision (WRECK-MERGE-DESIGN.md §1.1.1). A
  derived decision holds no application authority until the apply
  step consumes it — T-EC enforced architecturally, in the code
  domain.
- The gap is scope, not shape: this authority is exercised over
  *organelle effects and code merges*. A conclusion in the knowledge
  graph that wants to trigger an effect has no equivalent gate
  (§3.3) — which is precisely the inference→execution crossing the
  operator's law names.

### 3.5 CanonicalPromotion — Proof Ledger + anchors

**Grade: PARTIAL — receipt machinery EXISTS; the promotion gate does
not.**

- **Receipt machinery: EXISTS.** Proof Ledger's `guarded_append`
  (`~/workspace/proof-ledger/rs/src/wsign.rs:180`: flock +
  newline check + guarded append, mirrored from the Python
  reference) makes canonical writes append-only and signed; ORL1's
  `ReceiptAnchor`
  (`~/workspace/organelles/crates/organelle-host/src/receipt_log.rs:76`)
  pins a log's head outside the log; graphapp's hardened journal
  adopted the same shape (`JournalAnchor` + `verify_against_anchor`,
  `~/workspace/polymath-factory/GRAPHAPP-HARDEN.md:52–56`). The
  estate can prove *what was written and in what order*.
- **The gate: ABSENT.** Nothing checks, at the moment of a canonical
  write, whether the writer holds promotion authority over this
  material, whether the evidence set is non-empty, or whether the
  anchor is external. Instance 3 (§2.2) is the proof by
  counterexample: a backfill wrote attribution labels into canonical
  Hypertimeline sources with no gate of any kind, and the error is
  still in the store awaiting correction. Instance 2 shows two
  verifiers emitting canonical-grade verdicts over empty evidence.
  The self-asserted-trust sweep specified the fix shape (pin the
  anchor outside the artifact; non-empty evidence as a precondition
  of any positive verdict — CLASS-TRUST-ANCHOR.md) and the CLASS-FIX
  lane implements it repo-by-repo; as an estate-wide *promotion
  permission* it does not yet exist.

### 3.6 Summary

| Class | Check site | Grade |
|---|---|---|
| QueryExpansion | Mneme retrieval router | ABSENT (router itself candidate-only) |
| Export | Host membrane `approve_egress`; luci2ota F11 gate | PARTIAL (action-checked, data untyped) |
| LogicalInference | graphapp selfcorrect; merge governor | ABSENT (Wreck code-domain analogue PARTIAL) |
| Execution | Host membrane; Wreck decide/apply; ORL1 effect log | EXISTS |
| CanonicalPromotion | Proof Ledger wsign; ReceiptAnchor / JournalAnchor | PARTIAL (receipts exist, gate absent) |

The pattern is the night's pattern: the estate built the *effect*
end of the pipeline with real gates and left the *knowledge* end on
convention. This primitive is the knowledge end catching up.

---

## 4. The smallest implementation slice (design only)

**Permission-typed merge proposals in the graphapp merge governor.**
Designed against `WRECK-MERGE-DESIGN.md` §2 (objects, selection,
T1–T7) and `GRAPHAPP-HARDEN.md` (fold completeness + JournalAnchor —
the P1 hard dependency the design named is FIXED, so selection now
runs over state the journal fully commits to). The merge slice
itself is being built concurrently by another lane; this section
designs the permission layer to drop into it. **No graphapp code is
touched by this spec.**

### 4.1 Changes to the objects (§2.1 of the design)

1. **`MergeProposal` gains two fields:**
   - `permission_class` — the class the proposal's *application*
     exercises, declared by the proposer:
     `CorrectEvidence` → `LogicalInference` (it changes the basis
     other conclusions derive from); `SetConclusion` →
     `LogicalInference`; `EditDependencies` → `LogicalInference`;
     `PromoteOpinion` → `CanonicalPromotion`. A future effect-bearing
     kind declares `Execution`. (A proposal never declares
     `QueryExpansion` or `Export` — those gates live at retrieval
     and egress, not at merge; the merge governor is not their check
     site, and pretending otherwise would blur the map in §3.)
   - `grant_ref` — the `grant_id` (§1.2) of the grant under which the
     proposer claims that class over the target's context.
2. **Grants are journal citizens.** `GrantIssued` and `GrantRevoked`
   are journal event kinds, folded into tick records exactly like
   proposals and decisions. The live grant set at any tick is a pure
   function of the journal prefix — which keeps selection a
   deterministic function of journal-visible inputs, the design's
   §2.3 requirement, with no new machinery: grants join the same
   determinism discipline as everything else the governor reads.
3. **`DecisionRecord` gains `grant_checked`** — the `grant_ref` the
   gate evaluated, and on refusal, the rule id (below). The decision
   chain thereby records the *grant chain*: a reader of the journal
   alone can replay not just what was decided but under what
   authority (extending the design's T6 rejection-corpus property to
   permissions).

### 4.2 The gate

`select()` gains one gate, evaluated **first**, before classification
(mirroring Wreck's gate order, where EVIDENCE-01 precedes classify):

> **PERMISSION-01.** For each proposal, resolve `grant_ref` against
> the live grant set as of this tick's committed snapshot. Refuse —
> `Reject{rule: PERMISSION-01}` — if any of: no such grant; the
> grant's class ≠ the proposal's declared `permission_class`; the
> grant's subject ≠ the proposer; the grant's context is not
> equivalent to the target's context (Addendum-1 equivalence — a
> grant in another time window / scope / abstraction level is a
> grant for a different proposition); the grant is expired or
> revoked as of this tick.

Refusals are decisions, journaled with the same permanence as
acceptances. A refused proposal may be resubmitted under a real
grant; the refusal stays in the corpus (the Subtle Knife property —
rejections are data, §2.6 T6).

Meet-inheritance (§1.3) needs no governor code in this slice: a
selected `SetConclusion`'s conclusion inherits the meet of its
inputs' holdings *by the §1.3 rule*, and any later `PromoteOpinion`
over it is checked against the conclusion's effective holding — a
promotion proposal whose target's effective set lacks the required
scope fails PERMISSION-01 like any other ungranted class.

### 4.3 Acceptance tests — named in advance

Extending the design's T1–T7 numbering (those tests stand unchanged;
these are the permission layer's):

- **EA-T1 UNGRANTED-CLASS-REFUSED.** A `CorrectEvidence` proposal
  with no `grant_ref`, and a second with a `grant_ref` naming a
  `QueryExpansion`-only grant: both decided
  `Reject{PERMISSION-01}`; neither applies; the journal contains
  both proposals, both refusals, and the checked grant ids.
- **EA-T2 GRANT-CHAIN-REPLAYABLE.** After a run mixing grants,
  revocations, acceptances, and refusals, a reader given only the
  journal reconstructs, for every decision, the exact grant (or
  absence) it was checked against. No out-of-band state consulted.
- **EA-T3 MEET-INHERITANCE.** Evidence E₁ (holding {LI}) and E₂
  (holding {LI, CP-eligible scope}) feed a conclusion C. A
  `PromoteOpinion` proposal over C is refused (C's effective holding
  is the meet — E₁'s restriction binds), while the same proposal
  over a conclusion fed only by E₂-class inputs is evaluated on its
  merits. The refusal names the binding input.
- **EA-T4 REVOCATION-EPOCH.** A grant issued at tick N, exercised
  successfully at N+1, revoked at N+2: a proposal submitted at N+3
  under the same `grant_ref` is refused; the N+1 decision stands
  (revocation is prospective; history is not rewritten — the
  as-of rule).
- **EA-T5 NO-SILENT-WIDENING.** A proposal declaring
  `LogicalInference` whose payload would, on application, trigger
  an effect (the harness wires a conclusion to a counted effect
  sink): selection refuses or application halts at the commit gate
  with the widening named — a declared inference class never
  produces an execution, silently or otherwise.
- **EA-T6 DETERMINISM-UNDER-GRANTS.** The design's T3 permutation
  harness re-run with grant issuance interleaved: the selection
  sequence, refusal set, and journal digest sequence are identical
  across arrival permutations and across sequential / parallel-4
  backends. (Grant checks read only journal-visible state; if this
  test can fail, the gate has a hidden input and the design is
  wrong, not the test.)
- **EA-T7 CONTEXT-EQUIVALENCE.** A grant issued for context
  (time window W₁, scope S, abstraction A) presented for a target
  in (W₂, S, A): refused under PERMISSION-01 with the context
  mismatch named — the Addendum-1 rule that a different context is a
  different proposition, enforced at the authority layer as well as
  the truth layer.

### 4.4 What the slice deliberately excludes

Part 3 of the design (cut / seams / opinions as first-class state),
federated governors (§4 decision 8 of the design), keyed MACs for
the journal (GRAPHAPP-HARDEN.md's open P2c residual), and any change
to retrieval or egress — those gates belong to their own check sites
(§3.1, §3.2) and their own slices. The slice proves the *pattern* —
typed declaration, journal-visible grants, gate-first selection,
receipted refusal — in the one governor that already journals its
decisions.

---

## 5. Relation to existing policy machinery and the evidence model

### 5.1 Grants are policy data, never hardcoded

SOUL §12 (STITCH / policy-as-data): the twelve policy families are
caller-supplied policy data evaluated by the existing policy
organelles; **evaluators evaluate, they do not legislate** —
thresholds and rules come from callers, never hardcoded presets. The
known defect that doctrine already carries — ref-epistemic-gate's
hardcoded 0.67/0.33 thresholds (fix queued under operator decisions
G1–G4) — is the cautionary instance: a threshold baked into an
evaluator became invisible legislation.

This primitive conforms by construction:

- A **grant is data**: a record (§1.2) issued into the journal /
  policy store by an issuer, carrying its conditions as references
  to caller-supplied policy. PERMISSION-01 (§4.2) evaluates the
  record; it contains no class-specific literals beyond the class
  names themselves, no scope defaults, no expiry defaults.
- **Which classes a context requires, which issuers may grant them,
  and what conditions attach are policy**, supplied per composition
  (per STITCH: policies are composition inputs). One composition may
  run the knowledge graph with promotion gated and execution absent
  entirely; another may grant a scratch capsule standing execution
  authority. The primitive types the *questions*; policy supplies
  the *answers*.
- The meet-inheritance rule (§1.3) is the single non-negotiable
  structural law, and it is not a policy threshold — it is the
  definition of derivation under this primitive, the same way
  snapshot isolation is the definition of the tick loop rather than
  a setting on it. Everything else is data.

### 5.2 Permission scope ⊥ evidence state — two independent axes

The four-valued evidence model (WRECK-MERGE-ADDENDUM-1.md): a
proposition's internal state is Neither / True-only / False-only /
Both, projecting onto the public ternary verdict (UNKNOWN / PROVEN /
DISPROVEN / UNKNOWN-contested), with the two UNKNOWNs kept
distinguishable. **That axis answers: what do we have reason to
believe? The permission axis answers: what may this material be used
for, by whom, in which context?** They are independent, and the
independence is load-bearing in both directions:

- **High evidence, low permission.** A proposition can be True-only
  (PROVEN) and still barred from export or from another context's
  derivations — Moug's records are the standing example: their
  contents are what they are, and the export/inference bar stands
  regardless of how well-evidenced any single claim in them is.
  Truth does not mint authority.
- **High permission, low evidence.** A hypothesis in Neither state
  can legitimately hold `QueryExpansion` (its terms may widen a
  search — that is what hypotheses are *for*) and even
  `LogicalInference` inside a sloppy-tier capsule whose opinions are
  confidence-capped (WRECK-MERGE-DESIGN.md §3.4), while holding no
  promotion or execution authority anywhere. Weak evidence does not
  confiscate usefulness.

**Conflating the axes is a defect, and tonight's corpus shows both
directions of the failure.** Deriving permission *from* evidence
state is Instance 2's shape: F7 and REP-20 are what happens when a
verdict function is allowed to mint canonical authority — the
evidence axis (empty set) should have *blocked* the promotion axis,
and instead the promotion happened *because the two were the same
code path*. Deriving evidence *from* permission is the mirror
failure: material from a high-authority source (an operator-anchor
rule, a respected library) treated as better-evidenced than it is —
Instances 3 and 4. In both directions, one axis silently did the
other's job, and no record exists of the crossing because there was
no crossing *event* — just a value flowing downhill.

Keeping the axes separate makes every crossing an event: a grant
issued, a gate evaluated, a refusal receipted. That is the whole
primitive, stated once more in the programme's own terms
(PROGRAMME.md, receipted adaptive computation): preserve evidence,
measure disagreement, allocate authority explicitly, receipt the
allocation.

---

## 6. Open items carried, not decided here

1. **Grant storage outside graphapp.** §4 makes grants journal
   citizens inside one governor. The estate-wide form (a policy-store
   projection other check sites — retrieval, egress — can read) is a
   composition question for STITCH, deliberately not answered by the
   smallest slice.
2. **The Mneme retrieval router is candidate-only** (§3.1). The
   QueryExpansion gate has no check site until the router exists;
   building it is a separate, already-named piece of work.
3. **Design §4 decisions still open** (repair preference, NeedsRebase
   default, cycle policy, Blocked expiry, sloppy placement, seam
   epsilon, unpromoted-opinion citation, federated governors —
   WRECK-MERGE-DESIGN.md §4). EA-T3/EA-T7 interact with decisions 6–7
   (epsilon, citation); the slice's tests are written to pass under
   either ruling, with the ruling recorded as policy data.
4. **Promotion precondition enforcement in existing stores**
   (§2.3) lands repo-by-repo via the CLASS-FIX pattern; this spec
   names the precondition, it does not retrofit the stores.

*Spec ends. Sources cited inline; every estate claim carries a file
pointer. No code was written or modified.*
