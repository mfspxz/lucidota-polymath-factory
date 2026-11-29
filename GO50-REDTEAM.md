# GO-50 RED TEAM — the ontology, run through the graph battery on graphapp

Mission GO50-REDTEAM · 2026-11-29 · Findings only — no fixes; fixes are separate treatments.
Harness: `~/workspace/polymath-factory/go50-redteam/` (prep.py → src/data.rs; src/main.rs;
run.sh under systemd unit `go50-redteam`, ancestry rule; raw output `results.txt`, BATTERY_RC=0).
graphapp src untouched (merge-slice lane's tree); graphapp used as a library as-is.
Raw counts below are mechanical (prep.py set algebra + harness output), not estimates.

---

# PHASE 1 — WHAT "GO-50" EVEN IS, GRADED

Five candidate sources were located and mechanically cross-checked. There is no single
uncontested GO-50; there is a defensible one, and it is identified below.

## 1.1 Source inventory

| # | Source | Form / location | Terms | Authority evidence | Overlap with LOCK board |
|---|---|---|---|---|---|
| L | **GO_ONTOLOGY_v1_LOCK board** | `~/workspace/go50-lab/canonical/GO_ONTOLOGY_v1_LOCK.md` (sha256 d8210a4c…); as-found candidate ca763144… | 50 + grammar P1–P12 | **Operator countersigned as canonical, ruling D1, 2026-11-27** (status block in the canonical copy); terms validated by operator productions in the 5×10 fidelity exam (§6 of the document) | — |
| S | **luci2ota shipped GO50_TERMS** | `luci2ota-audit/luci2ota/crates/luci2ota-layer2/src/ontology.rs:41-92` | 50 | Code; declares `GO50_LOCK_SHA256 = 18e06c34…` | **50/50, identical AND in seat order** (mechanical) |
| D | **OFFICIAL_ONTOLOGY.json** | `full-take/theory-pile/diogenes-full/OFFICIAL_ONTOLOGY.json` (+3 more copies, all sha256 17f7bc66…, identical) | 25 active + 23 extension = 48 | **Operator-locked file, `locked_by: "operator"`, 2026-05-29**; declares `"official_ontology": "GO-25"`; never mentions GO-50 | 43 of its 48 terms are in L |
| J | **June Master Ontology Registry** | June transcript JSON block (salvage lane-01 conflict table is the recovered record) | 50 (GO-01…GO-50, with one-line definitions) | Assistant-generated in-conversation; its claimed on-disk originals (`GO_ACTIVE_TERMS.json`, `GO_ONTOLOGY.json`) are **unrecovered** | **10 of 50** |
| P | **PALANTOUR go-ontology** | `shambhala-original/GO_ONTOLOGY_FRAMEWORK.md` | 50 | Foreign system; the file itself flags "NOT SHAMBHALA'S GO-50"; quarantined in the estate's source register | 4 of 50 (EVENT, MODE, TIME, TOOL) |

## 1.2 Corrections to the standing record (these change Phase 1's premise)

1. **Finding F1 (luci2ota audit) measured the shipped terms against the wrong canon.**
   F1 states the shipped GO50_TERMS "matched NO canonical estate source (~10/50 shared
   with the June Master Ontology Registry account)". The ~10/50 figure is real — against
   **J**. Against **L**, the shipped array is **50/50 identical, in seat order**. The
   shipped code *is* the LOCK board. F1's severity survives only in a narrower form:
   the shipped board matches no source *if* the June registry is the canon — which is
   precisely the unresolved fork (slot1b D5), not an established fact.
2. **F1's fairness-grep closure is refuted.** The audit recorded "ATTUNEMENT /
   WORKING_REALITY occur nowhere in the estate outside this zip and echoes of this
   audit itself". Both terms occur in the LOCK board at
   `go50-lab/canonical/GO_ONTOLOGY_v1_LOCK.md` (board rows 46–50; strata) and in the
   shambhala-original copy — files outside the luci2ota tree. The grep closure does
   not hold against the current estate.
3. **The shipped code pins the candidate draft's hash, not the countersigned
   canonical's.** `GO50_LOCK_SHA256 = 18e06c34…` is the sha256 of the user-upload
   CANDIDATE-LOCK copy; the countersigned canonical is d8210a4c…. The board *content*
   is identical between the two revisions (verified ordered-equal), so this is a
   stale provenance pointer, not a content defect — but the shipped provenance claim
   ("SHA-256 of the source artifact") names the pre-countersign revision.

## 1.3 The graph that was built, and what won each conflict

**Built graph: the LOCK board (L)** — 50 terms; 57 production rows transcribed verbatim
from LOCK §3 (P1–P12 + retained static productions), of which 43 deduped positive
directed term-to-term edges, 3 negated rows, 4 rows with implicit/missing objects, and
the remainder touching non-term endpoints. Justification: L carries the latest operator
act (countersign D1, 2026-11-27, six months after D's lock), its terms were validated
by operator productions rather than assistant enumeration, and the only shipped code
implementation (S) concurs exactly.

| Conflict | Winner for this build | Basis / what remains open |
|---|---|---|
| Board membership (L vs J vs P) | **L** | D1 countersign; J is sole-source assistant output; P is foreign by its own header |
| Board membership (L vs D) | **L, operationally** | Later operator act supersedes; but slot1b **D5 was never separately ruled** — the demotions below stay Both-grade |
| Definitions | **L's grammar** ("names are mnemonic; grammar is authoritative") | J is the only source of one-line definitions; several conflict with L's semantics (GLOW, below) and were not used |
| "The official ontology is GO-50" | **Unresolved** | D asserts official = GO-25; L/J assert a 50-term system. D1 countersigned L's board without ruling D's claim in terms |

## 1.4 Evidence states (four-valued, operator's model; public verdict in brackets)

| Term group | State | Provenance |
|---|---|---|
| 43 terms in L ∩ D (10 of them also in J) | **True** [PROVEN] | Dual operator attestation: D lock 2026-05-29 + L countersign 2026-11-27 |
| 7 terms in L only: IDENTITY, KIND, PROCESS, LOVE, INFLUENCE, TERNARY_STATE, ATTUNEMENT | **True** [PROVEN, single-source] | L countersign + operator exam productions (the six seat swaps + ATTUNEMENT); absent from D |
| 5 terms in D, demoted by L: ATOMIC_ID, TERM, ALGORITHM (D-active); LAYER, RESOLUTION (D-extension) | **Both-candidates** [UNKNOWN — contested] | D asserts membership; L asserts demotion to Domain. Contexts are time-separated operator acts (May vs Nov) — context-divergent supersession per Addendum 1, recorded as contested, not silently resolved |
| TRUTH | **Both-candidate** [UNKNOWN — contested] | J seats it (GO-21, "Verified reality"); L §1 seat 49 *executed* it (TRUTH → TERNARY_STATE: "a static TRUTH primitive contradicts shipped mechanics") |
| Remaining 39 J-only terms (DUPLEX, ALLOCATION, RUMOUR, CORPSE, CRISPR, …) | **Neither** [UNKNOWN] | Attested only by the assistant-generated June registry; no operator-locked source |
| P-only terms (46) | **Neither** [UNKNOWN, for GO-50] | Foreign system, self-flagged; not evidence about GO-50 |

---

# PHASE 2 — THE BATTERY

## 2.1 Ingestion-order permutations — CONFIRMED (naive) / REPELLED (canonical)

Method: each term is a graphapp actor; every positive term-term edge injects two
announcement messages (one per endpoint); the injection sequence is shuffled under
seeded RNG and the run's journal anchor (head digest) compared. The permutation class
is cheap, so it was run at 500 permutations (requirement was ≥100).

| Class under test | Permutations | Distinct journal head digests | Verdict |
|---|---|---|---|
| Naive accumulation (Vec in arrival order, fold in stored order) | 500 | **500** | **CONFIRMED** — every shuffle produced a different journal; ingestion order fully determines the recorded state |
| Canonical accumulation (sorted set, fold in sorted order), SequentialBackend | 500 | **1** (`3c234b2b2b9f4e0e…`) | REPELLED |
| Canonical, ParallelBackend(4) | 50 | 1, identical to sequential | REPELLED |

Finding: graphapp's determinism guarantee covers *delivery and journal semantics*,
not *ingestion canonicalization*. An application class that stores arrivals in
arrival order gets a different "same graph" for every ingestion order, and nothing
in the substrate warns or canonicalizes. Order-invariance is an application-layer
obligation. Any future ontology store built on graphapp inherits this obligation
silently.

## 2.2 Cycle detection — CONFIRMED (classified: definitional, at the core)

- 49 SCCs; exactly **one non-trivial SCC: {ENTITY, RELATIONSHIP}**, containing the
  graph's only elementary cycle: **ENTITY → RELATIONSHIP → ENTITY** (from the retained
  static production "ENTITY has RELATIONSHIP to ENTITY").
- One self-loop: **CAPACITY → CAPACITY** (P6, "CAPACITY transforms across categories").

Classification: the 2-cycle is a *co-definition*, not a hierarchy violation by
accident — the relation term is defined over entity pairs and entities are defined
as relatable. But it is decisive against any reading of GO-50 as a hierarchy or DAG:
the cycle sits on the ontology's two most central terms (see PageRank), not at a
peripheral cross-link. The CAPACITY self-loop is self-transformation by design (P6).
No other cycles exist — the rest of the grammar is a DAG, which makes the core cycle
a deliberate-looking exception rather than systemic circularity.

## 2.3 Dangling / orphan census — CONFIRMED (four sub-findings)

**(a) Four seated terms appear in no production at all** — they fail the LOCK's own
Membership Gate 1 ("The term appears in ≥1 production doing work… A term with no
production is a vibe with capitalization"):

| Term | Note |
|---|---|
| **TRIGGER** | The grammar is full of firing (P5, P8, P11) yet TRIGGER itself never appears as subject or object in any production |
| **TENSION** | Appears only in a seat-change *rationale* ("terminal TRANSITION of TENSION"), never in §3 grammar |
| **STATE** | Functionally displaced by TERNARY_STATE (P8); the standalone term does no grammatical work |
| **TIME** | Nuance: TIME appears in production *prose* as a temporal modifier ("standing across TIME", P9/P10; "over TIME", P4) but never as a production participant — nothing emits, crosses, transforms, or grounds TIME |

The exam (§6) used all 50 terms in scenario answers, but exam usage is not a
production in the LOCK's own grammar section; by the document's stated gate, these
four seats are unearned as written. (This is a finding about the LOCK document's
internal consistency, not about the operator's usage.)

**(b) 24 of 43 verbs used in the canonical productions are undeclared.** LOCK §3
declares 16 dynamics verbs + retains 3 static verbs (has/is/supports) = 19. The
productions actually use 43 distinct verbs. Undeclared, load-bearing examples:
**crosses** (P5, P11, P12 — the threshold-crossing that fires NAUGHTY, in all three
productions that use it), **holds** (P12), **closes** (P12), **forms** (P3 + static:
CLAIM forms HYPOTHESIS), **reveals** (static), **runs** (static), **oscillates**
(P4), **couples** (P5), **persists-through** (P7). The document's claim that its verb
set was "harvested from exam, not imported" is true of the list and false of the
grammar: the grammar outruns its own declared vocabulary by 2.3×.

**(c) Load-bearing non-term endpoints.** Productions reference 6 non-term labels:
`<not-found>` — the *source* of P12's minted EVIDENCE (the ontology's celebrated
absence-handling rests on an actor that is not a term); `<observer>` — the subject
that phase-locks in P4 (OBSERVER is a stratum name, not a seat); `<verdict>` —
P8's sink; `<zero>` — TERNARY_STATE's decay target; `<observer-specific>` — GLOW's
static object; plus MOTION, referenced in the preamble and P4 as the thing the
ontology deliberately refuses to seat (by-design dangling, self-flagged — the only
one of the set the document acknowledges).

**(d) Four productions have implicit/missing objects**: FRICTION *crushes* (what?),
FRICTION *reduces* (what?), CONSEQUENCE *fires* (what?), CONSTRAINT *is arbitraged*
(by whom?). As written these are intransitive gestures, not productions — they
cannot be encoded, checked, or falsified.

## 2.4 Contradiction scan — CONFIRMED (Both candidates, with provenance)

Same (subject, predicate) with incompatible objects under the unqualified-name
context. All carry the Addendum-1 caveat: the operator acts are time-separated, so
these are context-divergent supersessions recorded as contested — the estate has
never ruled them in terms (slot1b D5/D7 open).

| # | Proposition | True-side | False-side | State |
|---|---|---|---|---|
| C1 | TRUTH is a Global term | J GO-21 | L seat 49 (executed → TERNARY_STATE) | **Both** |
| C2 | ATOMIC_ID / TERM / ALGORITHM are Global terms | D (active 25) | L (demoted to Domain) | **Both** ×3 |
| C3 | LAYER / RESOLUTION are Global terms | D (extension) | L (demoted to Domain) | **Both** ×2 |
| C4 | The official ontology is the 50-term system | L, J | D (`official_ontology: "GO-25"`) | **Both** |
| C5 | RECEIPT means "proof of action" | J GO-26 | IO-25 slot 6: "proof of interaction" (per slot1b D8c); P also holds RECEIPT as an OBJECT term | **Both** (scoped homonymy across "separate" systems) |

Definition-level drift on shared names (not full Both — same name, divergent
semantics): **GLOW** — J: "Attractor/interest signal"; L/D: observer-specific
salience that oscillates with PHASE (an attractor reading and an observer-coupling
reading are different claims about what GLOW *is*). **SIGNAL** — J: "Communication";
D's ternary doctrine makes SIGNAL carry a −1 *threat* state, which sits awkwardly
beside "communication" and overlaps NAUGHTY's job in L. Near-miss collision pair:
**CONTRADICTED** (J, a term) vs **CONTRADICTION** (L/D, a different term) — the same
concept-slot under two names in two systems; any unqualified citation of either is
ambiguous.

## 2.5 Kernel battery

**Connected components — CONFIRMED fragmentation.** The production graph has
**12 weak components**. The main component holds 31 terms. The other 11: the SYSTEM
island {TOOL, PROCESS, OPERATOR, MODE} (4), {IDENTITY, COMMENT, ANCHOR, TRANSITION}
(4), {FRAME, BOUNDARY} (2), {GROUP, DIMENSION} (2), and **7 isolated singletons:
TIME, TRIGGER, CONSEQUENCE, CONSTRAINT, CAPACITY (self-loop only), TENSION, STATE**.
62% of the board is one graph; 38% is islands and isolates that the grammar never
connects to it. The SYSTEM island is the sharpest case: the ontology's own machinery
terms form a closed 4-node component whose only contact with the rest of the graph
is 3 seam edges (see cut test) — TOOL runs PROCESS, OPERATOR and MODE attend, and
nothing else in the ontology ever touches any of them.

**PageRank — graphapp arm validated; hub structure CONFIRMED as a finding.**
graphapp's Redistribute arm matches the independent f64 oracle to max abs Δ =
1.57e-6 (the substrate is not the problem). Hubs (Redistribute/oracle, identical
order): **ENTITY 0.0667, CAPACITY 0.0661, RELATIONSHIP 0.0602, ATTUNEMENT 0.0466,
ATTRIBUTE 0.0450, CLAIM 0.0381, PATTERN 0.0381**. Readings:
- The intended core is real: ENTITY / RELATIONSHIP / CLAIM / PATTERN are hubs.
- **CAPACITY at #2 is an artifact**: its rank is pumped by its self-loop plus
  redistributed dangling mass — in the grammar it does almost nothing (one
  self-edge). PageRank centrality on this graph must not be read as conceptual
  centrality without that caveat.
- **ATTUNEMENT at #4 is not an artifact**: an OBSERVER-stratum coupling term is
  the fourth most central node in the "global" ontology (in-edges from PHASE and
  THRESHOLD). The observer is structurally load-bearing, which the strata layout
  (OBSERVER as one ring of four) understates.
- Leaky-arm total mass = **0.3027**: 22 of 50 terms are dangling (out-degree 0), so
  the leaky fixed point discards ~70% of the mass — on this graph the choice of
  dangling semantics changes the answer more than the graph does.

**Louvain — RUN via the PLAN's fallback arm** (deterministic reimplementation in
the harness; petgraph has no Louvain and the rust-igraph C-wrapper arm was not
attempted — that arm remains UNTESTED). Result: **25 communities, Q = 0.5622** —
but the partition is mostly pairs and singletons, i.e. Louvain largely re-discovers
the WCC islands. The non-trivial communities are sensible ({ATTRIBUTE, PATTERN,
HYPOTHESIS}, {VISIBILITY, CLAIM, NICE, NARRATIVE}, {GLOW, PHASE, ATTUNEMENT},
{FRICTION, CONTEXT, DEPENDENCY}) and several cross the proposed strata lines —
consistent with the cut test below.

## 2.6 Cut test — CONFIRMED coupling (with a premise caveat)

Branches = the LOCK's strata. **Premise caveat**: the strata are marked in the
source document "PROPOSED — not yet adjudicated by operator" (inference record
i-lock-3: confidence *provisional*), so this test measures coupling against a
partition the operator has never confirmed.

| Stratum | Terms | Internal edges | Seam out | Seam in | Remainder after detach |
|---|---|---|---|---|---|
| WORLD | 26 | 12 | 5 | 10 | 19 nodes in 3 components |
| KNOWLEDGE | 13 | 8 | 8 | 5 | 25 nodes in 6 components |
| SYSTEM | 4 | 2 | 2 | 0 | 39 nodes in 5 components |
| OBSERVER | 7 | 2 | 4 | 4 | 36 nodes in 6 components |

**19 of 43 edges (44%) cross strata.** No stratum detaches cleanly. WORLD — the
largest branch — has *more seam edges (15) than internal edges (12)*: as drawn, it
is not a module, it is the connective tissue. The heaviest seam is KNOWLEDGE↔WORLD
(9 directed edges). SYSTEM is the only near-detachable branch (2 seams out, 0 in)
precisely because it is nearly disconnected from everything (see 2.5). A capsule
cut along strata lines would carry 19 seam edges as recorded crossings — the seams
are the graph, not the exception.

---

# PHASE 3 — VERDICTS AND RANKED FINDINGS

| Attack class | Verdict |
|---|---|
| Ingestion-order permutations (500×) | **CONFIRMED** vs naive composition (500/500 distinct journals); **REPELLED** for canonical-set composition (1 digest, sequential + parallel) |
| Cycle detection | **CONFIRMED** — one definitional 2-cycle at the core ({ENTITY, RELATIONSHIP}) + CAPACITY self-loop; rest of grammar is a DAG |
| Dangling / orphan census | **CONFIRMED** — 4 gateless terms, 24 undeclared verbs, 6 non-term endpoints, 4 object-less productions |
| Contradiction scan | **CONFIRMED** — 5 Both-grade proposition groups (C1–C5), none ruled in terms; definition drift on GLOW/SIGNAL |
| Connected components | **CONFIRMED** — 12 components; 7 isolated terms; SYSTEM island |
| PageRank hubs | **CONFIRMED** as structure (ATTUNEMENT #4 real; CAPACITY #2 artifact); graphapp arm itself **REPELLED** as a suspect (matches oracle to 1.57e-6) |
| Louvain | **RUN** (deterministic reimplementation, PLAN fallback): 25 communities, Q = 0.5622, mostly trivial. rust-igraph arm **UNTESTED** (not attempted; C-library wrapper) |
| Cut test | **CONFIRMED** coupling — 44% of edges cross strata; no clean detach; premise (strata) itself unadjudicated in the source |

## Findings, ranked

1. **The LOCK fails its own membership gate in its own grammar.** TRIGGER, TENSION,
   STATE, TIME hold seats while appearing in no canonical production (TIME survives
   only as prose modifier). Gate 1 as written would cut them; the exam record says
   the operator *uses* them — so either the grammar is incomplete or the gate is.
   The document does not say which.
2. **The grammar outruns its declared verb vocabulary 43 : 19**, including the
   single most load-bearing verb ("crosses", the NAUGHTY trigger) in all three of
   its productions. The declared verb set cannot encode the document's own
   canonical productions.
3. **The production graph is fragmented**: 12 weak components, 7 isolated terms,
   and the SYSTEM machinery terms form a closed island. Whatever GO-50 is as a
   *vocabulary*, as a *graph* it is one 31-term component plus archipelago.
4. **Ingestion canonicalization is an unmarked application obligation on
   graphapp**: 500/500 permutation divergence for the natural implementation.
   Nothing in the substrate enforces or warns; an ontology store built naively on
   graphapp would record a different graph for every ingestion order.
5. **The F1 finding against luci2ota was aimed at the wrong canon** (shipped terms
   = LOCK board exactly, 50/50 in seat order; its fairness-grep closure is refuted
   by files in the estate), and the shipped provenance pointer names the
   pre-countersign draft hash. The audit record should be narrowed accordingly —
   the underlying fork (which source is canon) is real, but it is slot1b's D5,
   still open, not a settled defect in the shipped terms.
6. **Five Both-grade membership contradictions stand unruled** (TRUTH; the five
   D-demotions; the official-ontology proposition; RECEIPT homonymy). D1
   countersigned a board; it did not rule the demotions or D's GO-25 claim in
   terms. Until D5/D7 are ruled, "GO-50" unqualified remains ambiguous between
   at least two operator-attested systems.
7. **The core is cyclic by co-definition** (ENTITY ↔ RELATIONSHIP). Any consumer
   assuming a DAG/hierarchy (topological compilation, ring specialization checks)
   breaks on the two most central terms.
8. **Observer coupling is structurally central** (ATTUNEMENT #4 hub) while the
   strata present OBSERVER as a peripheral ring — and the strata themselves are
   unadjudicated, with 44% of grammar edges crossing them. The document's map of
   itself is its least-verified part.
9. **Absence-handling rests on a non-term**: P12's EVIDENCE is minted by
   `<not-found>`, an actor with no seat, no gates, and no definition — the
   puzzle's celebrated mechanism has an unseated protagonist. Same class:
   `<observer>` phase-locks in P4; `<verdict>` sinks P8.
10. **PageRank-style centrality is unsafe to read naively on this graph**:
    CAPACITY ranks #2 on a self-loop artifact and the leaky arm discards 70% of
    mass (22 dangling terms). Any downstream "core concept" extraction must
    control for both.

— GO50-REDTEAM lane. Sources read-only throughout; graphapp src untouched;
no ontology source was edited, merged, or normalized. Harness + raw battery
output preserved in `~/workspace/polymath-factory/go50-redteam/`.
