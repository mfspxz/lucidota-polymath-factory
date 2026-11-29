# POLYMATH FACTORY — programme charter (Zack, 2026-11-29)

Operator order (verbatim): "Keep in POLYMATH factory dogfoodjng all of
this to all hell and back endless rounds. And try to make any and all
code youre reviewing... tighter, ideally 10% the loc without losing
capabilities. And of course pure rust and deterministic l... if you
can :) and always record results. Be a science girl"

## Mission

Take the estate source-code selection (ESTATE-SELECTION-PASTE-2026-11-29.md
— an external review's ranking of the estate's strongest implementations)
and run endless dogfooding rounds over it in the Polymath factory:

1. **Dogfood** — actually run each component on real estate work, not
   its own demos.
2. **Compress** — make the code tighter, ideally toward 10% of its
   current LOC, with **zero capability loss** as the hard gate (the
   10% is the aspiration; the gate is the science).

Operator refinement (2026-11-29 02:47 CST, governs where it conflicts
with the above): "preserve good implementations, eliminate actual
defects, and stop treating LOC reduction as inherently valuable."
Compression is warranted only where code is genuinely dead,
duplicated, or over-abstracted — measured waste, not a percentage
target. A dense, correct, single-purpose module (ORL1 is the proven
example) yields defect fixes, not shrinkage, and that is a successful
round. Working test oracles (including JavaScript suites) are retained
as reference oracles until a Rust port demonstrates behavioural
equivalence — Rust-only never means discarding a proven oracle early.
3. **Pure Rust, deterministic** — JavaScript pieces are ported, not
   preserved; same inputs → same outputs, proven.
4. **Record everything** — every round lands a results file here plus
   a ledger receipt. Negative results are first-class assets.

## The reduce protocol (per component, per round)

```text
BASELINE   locate source; count LOC (state the counter); run the full
           existing test suite under systemd; record verbatim results
CAPTURE    record the behaviour surface: public API, test expectations,
           known-answer outputs on fixed inputs (the capability set
           that must survive)
DOGFOOD    run the component on a real estate workload; record what
           breaks, what's dead, what's duplicated
COMPRESS   smallest changes that remove code: delete dead paths,
           collapse duplication, drop needless abstraction; JS → Rust
           where the component is JS
VERIFY     full original suite + differential runs vs baseline
           outputs on the fixed inputs; capability loss = round FAILED,
           recorded as a negative result, change reverted
RECEIPT    round file: LOC before/after, tests before/after,
           differential verdict, what was removed and why it was safe
```

## Standing rules

- No destructive git ops; preserve code as found before compressing
  (the baseline tree is the evidence).
- Builds/tests under systemd only (agent-ancestry exec fault).
- A compression that cannot prove capability preservation does not land.
- Rounds are endless: a finished round releases the next component or
  the next pass over the same component (PROJECT 2501 cycle).

## Round queue (from the selection)

1. Organeyes (graph computation) + Organeyes Oneshot
2. ORL1 receipt log + EffectStateLog
3. Exchange torture suite (JS → Rust port candidate)
4. Dispatch Fabric scope verifier
5. Organelle Equivalence
6. SITG
7. Ingest ETL
8. Free Stack router (JS → Rust port candidate)
9. Clarify Gate
10. Proof Ledger canonicalization
11. Claim Reconciler

Cross-reference: Organeyes is also a candidate implementation arm for
the kernel-bench graph programme (~/workspace/kernel-bench/PLAN.md).

## Standing invariant — writer/reader recoverability (operator, 2026-11-29)
"Anything a writer accepts must be recoverable by its reader, and recovery must never silently destroy valid evidence." Extracted from the ORL1 defect class across four systems (ORL1: lost execution history; Dispatch Fabric: potential duplicate external actions; Python ledger: unreadable historical record; Proof Ledger: chain that accepts writes but refuses reads). Every append/recovery pair in the estate is audited against this invariant; defect-class remediation, not per-repository debugging.

## Unifying primitive (operator, 2026-11-29 03:35 CST): RECEIPTED ADAPTIVE COMPUTATION

Preserve evidence. Measure disagreement. Measure loss. Allocate resources.
Verify improvement. Receipt everything.

Convergence principle across Elastic Ontology, sheaf cohomology, Serpentina,
ABBA63, Wreck, GraphApp, ORL1, Donto: measure what an abstraction loses,
preserve the discrepancy, and spend additional compute where that
discrepancy justifies it. The components are composable organelles, not
overlapping grand architectures.

## Registered experiment: RESOLUTION DEBT

Utility of refining region i: U_i = (E_i^before - E_i^after) / C_i.
Question: does the existing residual predict U_i BEFORE refinement occurs?
Residual predicts -> residual-driven allocation is principled.
Residual does not predict -> residual-driven allocation is FALSIFIED.
Protocol: RESOLUTION-DEBT-PROTOCOL.md (design first, pre-registered,
no run before the protocol lands).

## Open holes (operator-named, 2026-11-29)
1. Elastic Ontology: compressor internals unrecovered; adaptive execution unverified.
2. GraphApp: externally trusted anchoring unresolved (JournalAnchor exists;
   custody is host-layer — the anchor must live somewhere the writer cannot
   rewrite; proof-ledger signed anchor receipts are the named candidate fix).
3. Donto: source inaccessible; definitive implementation comparisons impossible.

## Estate-wide primitive (operator, 2026-11-29 03:37 CST): TYPED EPISTEMIC AUTHORITY

Adopted from Donto's alignment governance factoring, extended by the
operator from three flags to five typed permissions:

| Permission | Governs |
|---|---|
| Query expansion | What may help find information |
| Export | What may leave its originating context |
| Logical inference | What may participate in deriving conclusions |
| Execution | What may authorize an actual state change |
| Canonical promotion | What may become accepted estate knowledge |

Non-escalation law: retrieval relevance must NEVER silently become inference
authority; inference authority must NEVER silently become execution
authority. Promotion and execution each require their own grant. The
primitive is estate-wide (governor/worker, ternary truth, Proof Ledger,
organelle contracts), not a Mneme feature. Spec: EPISTEMIC-AUTHORITY.md.

## Research direction (operator, 2026-11-29): THE COMPOSITION, NOT THE MECHANISMS

The university investigates the intersection: paraconsistent knowledge
representation x deterministic replayable execution x capability-scoped
epistemic authority x residual-driven computational allocation x
independently reproducible verification x composable independently
executable organelles. Individual-mechanism novelty is not the claim;
novelty in the composition and its experimentally demonstrated properties
is the open, testable proposition.

---

## OPERATION BABEL — CONTINUOUS ADVERSARIAL REPRESENTATION TESTING (Zack, 2026-11-29 03:47 CST)

Full text: ~/workspace/polymath-factory/OPERATION-BABEL-PASTE-2026-11-29.md. Doctrine: do not merely obscure the ontology — systematically destabilize its PRESENTATION while preserving its mathematical meaning, and learn which conclusions survive representation changes and which are artifacts of presentation. Twelve transformations (symbol permutation, node relocation, serialization shuffle, isomorphism, zoom in/out, context rotation, equivalent logical rewrites, irrelevant subgraph injection, controlled information removal, contradictory evidence injection, cross-domain relabelling). Reversible transforms demand T^-1(F(T(G))) = F(G); lossy transforms are scored by abstraction error; evidence mutations are scored by whether conclusions change APPROPRIATELY. The engine is Rust (mutations, validation, batching, comparison, receipts) — LLMs are subjects under test, never the loop's orchestrator. Every failure becomes a permanent regression fixture.

**The coupling (the operator's point):** BABEL's failure distribution feeds the resolution-debt mechanism as a second allocation signal — REPRESENTATION INSTABILITY. Regions with high representation sensitivity receive more scrutiny, resolution and verification; stable regions receive less compute. This connects BABEL, H3, Elastic Ontology, sheaf consistency and Proof Ledger into one experimental feedback loop. Two explicit research gates, in the operator's words: agreement alone does not prove correctness, and the predictive value of instability remains UNTESTED. The resolution-debt protocol is amended accordingly: three candidate predictors of refinement utility — residual, instability, both — each falsifiable independently.

Relation to the glyph question (same hour): cross-domain relabelling and symbol permutation are exactly the transforms that measure how much a conclusion depends on word labels — BABEL is the instrument that will grade the Kanji/ID representation proposal empirically, per region, instead of by argument.

---

## LOWLAND (Zack, 2026-11-29 03:51 CST; canonical text ~/workspace/polymath-factory/LOWLAND.md)

Highland discovers. Lowland enforces. Validated research findings become boring infrastructure: deterministic, typed, lightweight Rust functions, automatically invoked at every applicable boundary, no LLM deciding whether validation is necessary, no bypass paths, fail closed, preserve evidence, emit receipts. Unvalidated research stays outside the enforcement path. Eight functions in the registry: check_resolution, check_representation_invariance, validate_claim, validate_tail, validate_record, decode_key, check_consistency, score_recovery_priority. Eligibility at adoption: validate_tail / validate_record / decode_key / score_recovery_priority enforcement-eligible (proven tonight); validate_claim pending its fix lane; the three check_* functions research-gated behind their own validation. LOWLAND-1 builds the eligible four as a canonical crate; migration of in-place implementations is a separate later step.

**No gods, no emperors (Zack, 2026-11-29 03:53 CST):** the estate's test and verification rules themselves are red-teamed — a rule that is slop is slop regardless of who signed it. REDTEAM-TEST-RULES lane dispatched; verdicts are proposals, kills are the operator's.
