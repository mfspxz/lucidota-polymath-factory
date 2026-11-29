# MERGE-SLICE-1 — the merge-selection slice, implemented and tested

**Implements:** `WRECK-MERGE-DESIGN.md` Part 2 §2.6 (the smallest
slice), with `WRECK-MERGE-ADDENDUM-1.md` (contextual identity) folded
in. **Substrate dependency:** GRAPHAPP-HARDEN P1 (fold completeness)
was already landed, as the design's §2.3 hard dependency required —
the governor's snapshot input is journal-committed state, not prose.

**Code:** `~/workspace/kernel-bench/graphapp/src/merge.rs` (1,872
lines, new module, zero new dependencies) +
`tests/merge_tests.rs` (720 lines). `src/lib.rs` gained the module
and re-exports; nothing else in the crate was modified.

## What was built

- **`MergeProposal`** (§2.1) — proposer, kind (`CorrectEvidence` ·
  `SetConclusion` · `EditDependencies` · `PromoteOpinion`), target,
  payload (new value / new dependency set), `base_version` pin,
  `supersedes`, evidence refs (each tagged `JournalInternal` or
  `External`, per misfit 3), `depends_on`. The id is the SHA-256 of
  the canonical encoding of all other fields; evidence refs and
  dependencies are sorted/deduped before hashing, so identity is
  content, not listing order.
- **`PropositionContext`** (Addendum 1) — time window, scope,
  abstraction level. The proposition key is `(subject, predicate,
  context)`: value-writes contend only under *equivalent* contexts.
- **`Governor::select()`** — one selection round at a tick's commit
  over a committed `GraphSnapshot`, the applied set, the engine
  journal's digest set (journal-internal evidence is *verified*
  against it), and the pinned policy. Canonical evaluation order
  `(base_version, proposal_id)`; conflicts sorted + deduplicated
  before sealing; no wall clock anywhere. Gate order: supersession
  (incl. supersession races) → dependency (`Blocked`, non-terminal,
  re-evaluated when deps land) → kind/payload well-formedness →
  evidence → version pin → contention (preference) → cycle.
- **Conflict taxonomy** (§2.5, rebuilt for a value graph):
  `TargetContention` (names the winner) · `SupersessionRace` ·
  `DependencyCycle` (names the cycle path) · `PolicyViolation` ·
  `ContextDivergent` (addendum note — recorded, not a contention).
- **`MergeJournal`** — the Subtle Knife corpus as a structure:
  hash-chained events (`ProposalReceived` with full proposal bytes,
  `DecisionSealed`, `MergeApplied`, `MergeFailed`), parent-linked
  decision records, a canonical byte form, and a verifying reader
  (`from_bytes` refuses a corrupted corpus rather than partially
  reading it). `losing_corpus()` returns every non-accepted proposal
  with its decision, from the journal alone.
- **Application** — a selected `CorrectEvidence` applies as the
  spike's own `ScMsg::Correct` delivery at the next tick (snapshot
  isolation untouched); the driver confirms via `mark_applied` /
  `mark_failed` (MERGE-FAILED returns the proposal to pending,
  misfit 4). Pull-recompute is unchanged inside the cone — selection
  wraps it, never replaces it.

## Working defaults — POLICY DATA, operator decisions still open

Both are fields of `GovernorPolicy`, content-hashed, carried on
every decision record, and flippable with no code change (proven by
T7 and by T5's policy flip). Neither is settled:

- **§4 #1 — repair preference:** working default
  `[Authority, EvidenceCount, BaseVersion]`, final tie-break =
  canonical proposal-id order. **Still the operator's decision.**
- **§4 #2 — losing corrections:** working default
  `LoserDisposition::NeedsRebase` (the design's recommendation).
  **Still the operator's decision.**

## Test results (verbatim, systemd unit `graphapp-merge4`, `TEST_RC=0`)

Full crate suite: **45 passed / 0 failed** — the pre-existing 36
(lib 3, dangling 6, hardening 14, spec 9, selfcorrect 4) all still
green, plus the 9 new merge tests:

```
test t1_conflict_select ... ok
test t2_supersedes_chain ... ok
test t3_selection_determinism ... ok
test t4_oracle_equivalence ... ok
test t5_cycle_block ... ok
test t6_rejection_corpus ... ok
test t7_preference_is_data ... ok
test t8_merge_failed_returns_to_pending ... ok
test t9_context_divergent_proposals_both_land ... ok
```

T1–T7 are the design's seven, by their §2.6 names. Notes on three:

- **T3** enumerates all 720 arrival permutations of a 6-proposal set
  (contentions, a supersession, a dependency chain, a structural
  edit, a context-divergent pair) and asserts an identical decision
  sequence *and decision-chain digests*; the engine-level half runs
  the T1 contention on sequential and parallel-4 backends in both
  submission orders and asserts identical engine journal digest
  sequences, with the authority winner landing in all four runs.
- **T4** runs the spike's full scenario (200 evidence, 1,280
  conclusions) through the merge path — the correction rests on the
  engine journal's head digest as journal-internal evidence,
  verified by the governor — and asserts 0 oracle mismatches at all
  1,480 nodes, 0 recomputes outside the cone, 0 drops, on both
  backends, with identical journal digests.
- **T6** retrieves the corpus from journal *bytes* via a fresh
  reader: both losers' proposal bytes round-trip exactly, verdicts,
  conflicts, and the policy digest are all on the record; the winner
  is absent from the losing corpus.
- **T8/T9** are beyond the design's seven: MERGE-FAILED → pending →
  re-selected (misfit 4), and context-divergent proposals both
  landing with the divergence recorded on both decisions
  (Addendum 1).

## Where the design did not survive contact with the code — plainly

1. **Journal placement (§2.1).** The design puts the decision chain
   *inside* the engine journal, folded into tick records. The engine
   `JournalRecord` is a fixed-shape, domain-neutral record shared by
   every class; the slice instead gives the governor its own
   hash-chained merge journal with parent-linked decisions. The
   design's *property* (selection is a function of journal-visible
   inputs; the decision sequence is digest-committed) holds and is
   tested; the literal placement does not. A related honest split:
   `ProposalReceived` events preserve true arrival order as
   provenance — the merge journal's head therefore differs across
   arrival permutations, while the decision chain and the engine
   journal (the sequences T3 names) are permutation-identical.
   Selection provably never reads arrival order.
2. **Dependency timing (§2.5).** A dependency selected in the same
   round unblocks its dependents only at the *next* round —
   selection rounds are the unit of dependency, because contention
   resolves after the dependency gate in canonical order. Also,
   in-flight proposals (selected, application unconfirmed) satisfy
   dependencies — an extension beyond Wreck's applied-only gate,
   made so a confirmed-in-order driver doesn't stall chains by a
   round per link.
3. **`EditDependencies` application (§2.1).** Topology is *class
   data* in this substrate (`ScGraph` inside the handler); there is
   no engine seam to mutate it. An applied dep edit therefore
   updates the governor's topology overlay — the view that
   snapshots, cycle checks, and later selections run over — but not
   the engine's live recompute topology. The governor's record is
   complete; no acceptance test depends on engine-side application
   (T5's cycle edits never apply). Wiring it in awaits a substrate
   topology-mutation seam.
4. **`SetConclusion` application.** Selection and contention treat
   it fully, but no substrate message can set a conclusion
   (conclusions are derived, never set), so `application_message`
   returns `None` for it. It awaits a conclusion-override message
   kind — future substrate work, not governor work.
5. **`NeedsRebase.onto` is a prediction.** For contention losers it
   is head+1, assuming the winner's payload changes the value (the
   substrate bumps content version iff the value changes). If it
   doesn't, the rebased proposal re-evaluates against the unchanged
   head and no-ops. Stated in the code where computed.
6. **Two judgment calls the design doesn't name.** A pin *ahead* of
   the head is `Reject`/`base-version-ahead` (it claims a state
   that doesn't exist); a cycle verdict under `CyclePolicy::Block`
   is `Blocked { by: [] }` — blocked by the topology, not by a
   proposal, a small extension of Wreck's `Blocked` shape.
7. **Context equivalence is identity** in this slice — the
   conservative relation (it never calls two different contexts
   equivalent). Window-overlap / scope-nesting equivalence is policy
   territory the addendum leaves open.
8. **Arrival order as final tie-break (§2.4's example list)** was
   resolved toward §2.3, which forbids arrival reaching a verdict:
   the final tie-break is canonical proposal-id order — still
   deterministic data, never a transport fact.

## Out of scope, untouched

Part 3 (cut/seams/opinions as machinery — the addendum's seam
classification is implemented only insofar as proposal contention
needed it), federated governors, keyed MAC for either journal.
