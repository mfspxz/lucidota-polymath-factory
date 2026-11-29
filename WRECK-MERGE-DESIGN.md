# WRECK-MERGE — Wreck's merge-selection semantics, recovered; a merge layer for the self-correcting graph; CUT / boundaries / opinions

**Mission.** The operator's correction: *"we don't recompute the graph; we
use Wreck and we select merges."* The graphapp spike
(`SPIKE-SELFCORRECT.md`) demonstrated pull-recompute inside the affected
cone, differentially tested against a from-scratch oracle. The estate's
production pattern is different: candidate changes arrive as proposals,
a governor **selects** merges, and the graph updates by applying the
selected merges. Part 1 recovers what Wreck actually does, from local
source. Part 2 designs the merge-selection layer for graphapp's
selfcorrect domain. Part 3 (operator extension) designs CUT as the dual
of MERGE, boundaries as first-class journal objects, and opinions as the
state of the approximate tier. No code in this lane.

**Grading.** PROVEN = read in local source at the cited file:line, or a
recorded artefact whose contents were inspected. UNKNOWN = the local
record does not establish it. Where a claim rests on a stored log or a
commit message rather than a run I performed, it is graded PROVEN
(recorded) and flagged as not re-executed by this lane.

---

# PART 1 — DIG WRECK

## 1.0 Which tree, and which commit

- The operative local tree is `~/workspace/wreck` — a Cargo workspace
  (`wreck-protocol`, `wreck-graph`, `wreck-governor`, `wreck-canon`,
  `wreck-adapters`, `wreck-wasm`, `wreck-organelles`, `wreck-demo`) plus
  the JS Cloudflare worker in `wreck-worker/`. Git origin is
  `mfspxz/lucidota-wreck`; local HEAD is `98efa69` ("as-found
  preservation — working-tree state at PIPE wave start"), 39 commits,
  root `679bc73`. **PROVEN** (`git log`, this lane).
- The capability map (repo #23) pins `65e8fc3a`. **That commit is not in
  the local history** — `git merge-base --is-ancestor` fails with "Not a
  valid commit name", and the local history is a 39-commit lineage whose
  root is a fresh "protocol + graph + governor" commit. The exact
  relationship between the pinned tree and local HEAD is **UNKNOWN**
  (plausibly a re-created history from the treatment wave; not
  established locally). Everything below is graded against **local
  HEAD**, which is the only source that can govern a design.
- Sibling trees (`park-send-wreck`, `saas-wreck`, `foremerge-vs-wreck`)
  are different projects / comparison artefacts, not Wreck copies.
  **PROVEN** by listing.

## 1.1 The governor — what it actually does

Source: `wreck-governor/src/lib.rs` (1,493 lines). Its own header states
the design (lib.rs:1–9):

> Pipeline (no silent transitions; every step is a recorded state
> change): PROPOSED → OBSERVED → CHECKED → PROVEN → ELIGIBLE → MERGED,
> with REJECTED terminal. "The governor decides by evidence + graph +
> policy, never by vibes. Every verdict becomes a sealed DecisionRecord
> chained to its parent."

### 1.1.1 Structure: decide / apply separation

- `Governor::decide` (lib.rs:271) is **pure decision logic — no merge**.
  It returns `DecideOutcome::AcceptPending { draft }` or
  `DecideOutcome::Decided(sealed record)`. The doc comment states this
  is the function that compiles to WASM for the worker. **PROVEN.**
- `Governor::evaluate` (lib.rs:225) = decide → execute the merge through
  a substrate port (`MergePort` trait, lib.rs:19–22: `merge(&ChangeClaim)
  -> Result<Sha, String>`) → `complete_merge` seals the draft **with the
  merge outcome inside the payload** (`with_merge` re-hashes before
  sealing; the seal-then-mutate shape is made impossible by a stale-hash
  guard). A merge failure becomes a **Reject with rule `MERGE-FAILED`**,
  inheriting the decide-time provenance. **PROVEN.**
- Sealing is a **hash chain**: each `DecisionRecord` names its parent
  seal; `seal()` refuses any draft whose `parent_decision` ≠ current
  chain head — "no forks, no replays" (lib.rs:116–121, the M3 fix).
  Every sealed record is **verified under the governor's own key before
  it is returned** — fail-closed, accepted merges included
  (lib.rs:126–128). **PROVEN.**

### 1.1.2 The gates, in order (all inside `decide`)

1. **Terminal check.** A change already in a terminal status is an
   error, not a decision (lib.rs:280–285).
2. **Evidence gate — rule `EVIDENCE-01`** (`check_evidence`,
   lib.rs:145–173). Scope must be non-empty; every claim must have
   evidence linked to it (by the `"<claim-id>:"` reference convention or
   an unattached item); every evidence item must pin a non-empty digest.
   Failure → sealed Reject.
3. **Scope attestation — rule `SCOPE-01`** (`check_scope_attestation`,
   lib.rs:177–201). Every file the *measured* diff touched must appear
   in the agent's *declared* scope. "The governor measures, the agent
   declares, and the two must agree." (No declared files = no
   attestation to check; the measured diff rules.)
4. **Dependency gate.** Every dependency declared in the change's view
   must already be in the `merged` set, else a `Dependency` conflict is
   recorded (lib.rs:347–356).
5. **Pairwise conflict classification** against every other in-flight
   view, via `wreck_graph::classify` (§1.2), plus a **policy self-check**
   (§1.1.3).
6. **Verdict precedence** (lib.rs:~400–487) — the selection rule proper:
   - any **Policy** conflict → **Reject** (rule = the violated rule's
     detail);
   - else any **Textual or Semantic** conflict → **Reject**, rule
     `CONFLICT`, with all conflicts sealed into the record;
   - else any **Dependency** conflict → **Blocked { by }**: the claim is
     advanced to PROVEN, the blocked decision is sealed, and the claim
     is **not terminal** — it re-enters `decide` cleanly once its
     dependencies merge ("Resumable: a Blocked claim sitting at PROVEN
     re-enters cleanly", lib.rs:222);
   - else → advance to ELIGIBLE, **Accept** pending the substrate merge.

### 1.1.3 Selection criteria, conflict rule, ordering — stated plainly

- **There is no scoring, ranking, or priority among competing claims.**
  The governor is a sequential gatekeeper, not a batch optimiser. Two
  claims that conflict cannot both win: whichever is *decided first*
  merges; the later one is rejected with the conflict sealed into its
  record. "Selection" in Wreck = **submission order + gates**, serialised
  by the seal chain (each decision extends exactly one head, so the
  decision order is a total order by construction). **PROVEN** by the
  absence of any priority input in `decide`'s signature
  (`change, view, in_flight, merged, ts`) and the verdict logic above.
- **The conflict rule is asymmetric by kind**: policy and hard
  (textual/semantic) conflicts are *terminal rejections*; dependency
  conflicts are *deferrals*. A rejected claim is never reconsidered by
  the governor — reconsideration means a new claim.
- **Policy is caller-supplied data.** `Governor::new(policy: Policy,
  key, actor)` takes a `wreck_graph::Policy { rules: Vec<PolicyRule> }`;
  a `PolicyRule` is `{ id, forbidden_contract, reason, file_patterns }`
  (wreck-graph/src/lib.rs:111–140). The governor hardcodes no rules; an
  accepted decision records `PolicyResult { pass: true, rule:
  "default-allow" }` when no rule fires. This is the estate's
  policy-as-data doctrine, already implemented here. **PROVEN.**
- **Provenance is recorded at read time, only for inputs actually
  consumed** (lib.rs:287–345 and the classification loop): the claim's
  content hash, each evidence item's pinned digest, each consumed view's
  content hash plus its fetch-layer blob entries (consumed verbatim —
  the governor never synthesises blob provenance), and each policy
  rule's content hash. An early reject's provenance honestly lacks the
  inputs it never reached. Every verdict — accept, block, reject —
  carries this provenance into its sealed record. **PROVEN.**

### 1.1.4 Determinism devices already present

- Conflicts are **sorted and deduplicated** on `(kind, with_change,
  detail)` before any verdict reads them (lib.rs:380–394), so the
  verdict does not depend on in-flight iteration order.
- `classify` is documented "Deterministic; order-independent"
  (wreck-graph/src/lib.rs:142–143).
- All governor inputs are content-hashed into the decision's provenance,
  so a decision is reproducible — and auditable — from its record.
- The one non-deterministic input is `ts`, a caller-supplied timestamp
  string sealed into the receipt. It does not influence the verdict.
  **PROVEN** (no branch in `decide` reads `ts` except passing it to
  `seal`).

## 1.2 The classifier — `wreck_graph::classify`

Source: `wreck-graph/src/lib.rs:144–224`. Given two `ChangeView`s, the
merged set, and policy, it returns `Vec<ConflictRef>` (empty =
compatible). Four checks, in order:

1. **Policy (self-conflict).** Only the *subject's* contracts/files are
   checked — never attribute the other change's violation to this one
   (a real past bug, noted in the comment). A rule fires if the contract
   is **declared** in the view's contracts **or measured**: any file in
   the diff matching the rule's `file_patterns` implies the contract
   (lib.rs:158–174).
2. **Dependency (symmetric).** Either side declares a dependency on the
   other and the other is not merged (lib.rs:178–186). (The governor
   additionally checks the subject's dependencies against the whole
   merged set, §1.1.2 gate 4.)
3. **Textual.** Overlapping line ranges (`FileChange::overlaps`) in the
   same file across the two diffs (lib.rs:189–199).
4. **Semantic.** A shared invariant string, or a shared symbol with no
   textual conflict already recorded for that pair (lib.rs:204–224).

A `ChangeView` is the *measured* change: files with added/removed line
ranges, symbols, invariants, contracts, dependencies, and
`blob_provenance` emitted by whichever layer read the blobs.
**PROVEN.**

## 1.3 The protocol types

Source: `wreck-protocol/src/lib.rs` (831 lines).

- `ChangeClaim` (lib.rs:136–148): `{ change_id, agent_id, task_id,
  base: Sha, head: Sha, intent, scope: Vec<ScopeItem>, claims:
  Vec<Claim>, evidence: Vec<Evidence>, dependencies: Vec<String>,
  status }`. The proposal is a *claim about a change*, with base/head
  pins — the governor never sees an unpinned diff.
- `Verdict` (lib.rs:240–245): `Accept | Reject { reason, rule } |
  NeedsRebase { onto } | Blocked { by }`. **`NeedsRebase` is defined but
  never emitted** — grep finds no use in `wreck-governor/src` or
  `wreck-wasm/src`. It is a designed-but-unbuilt verdict. **PROVEN.**
- `ChangeStatus` (lib.rs:83–91) is the pipeline of §1.1; transitions are
  validated (`transition` errors on illegal movement; the governor's
  `advance_to` walks the forward chain step by step).
- `DecisionRecord` seals into a proof-ledger envelope
  (`pl::envelope::verify_chain_with` is exercised in the governor's
  tests) — Wreck's decision chain and the estate ledger are the same
  shape: parent-linked, hash-sealed, verifiable under a pinned key.

## 1.4 The worker — what it does, and what it doesn't

Source: `wreck-worker/src/worker.js` (632 lines; tests 801 lines).
It is the Cloudflare Queue consumer that feeds the governor:

1. **Ingest.** Queue messages are artifact push events; `fetch` exposes
   only `/v1/health` (everything else 404). Bodies are capped before
   touching (event 16 KiB, blobs 32 MiB, WASM input 1 MiB —
   reject-never-truncate). Poison messages (bad shape, oversize) are
   acked, never retried; other failures retry, made safe by an
   idempotency gate (KV dedup key written **only after** successful
   processing + an in-isolate claim gate; `idempotency.js`,
   `lease.js` implements a fencing-token single-writer merge lease —
   generation-checked acquire/renew/release — as the M5 residual fix).
2. **Measure.** `buildView` walks both trees (before/after commits),
   compares blob hashes, computes line ranges locally (`diffRanges`),
   and emits one blob-provenance entry per blob actually read
   (worker.js:340–367). The claim is extracted from a `Wreck-Claim:
   <json>` commit trailer; **absent a trailer, the governor still runs
   on the measured diff with zero declared semantics** (worker.js:~265).
   Pushes to the `baseline` repo are skipped (they are the governor's
   own merges).
3. **Decide (100% Rust, via WASM).** `wreck_decide` in `wreck-wasm`
   wraps `Governor::decide`; the authority key is installed once into
   WASM-static memory (`wreck_init_key`) and never crosses the boundary
   again. On Accept-pending, the worker re-checks the merged set
   immediately before merging (double-merge impossible despite the
   advisory KV gate), merges via the Artifacts port (single-writer onto
   baseline main), then `wreck_complete` seals with the merge outcome.
   `expected_parent_seal` is passed as **null — the WASM core
   self-attests the chain head; the code itself flags this as a
   documented gap** (worker.js:~295).
4. **What is NOT wired (the "…AND_WORKER" half of the disposition).**
   The three state sources the governor consumes are **fail-closed H2
   stubs that throw** (worker.js:582–599): `inFlightViews` ("refusing to
   decide without in-flight state"), `mergedIds` (same for the merged
   set), `activePolicy` (same for policy). `recordDecision` and
   `notifyAgent` are **empty TODO bodies** (worker.js:622–628). So the
   production worker, as it stands, **cannot decide a real event** — it
   throws and the message retries. The decided path exists and is
   unit-tested only through injected dependencies. **PROVEN.**

## 1.5 REP-15 — the `Uint8Array.set(str)` entropy collapse: status

- The capability map records REP-15 as **reproduced live** at the pinned
  commit: "wreck-worker Uint8Array.set(str) entropy collapse".
- The vulnerable site at local HEAD is `initAuthorityKey`
  (worker.js:138–152): `const raw = env.GOVERNOR_KEY;` — commented
  "Uint8Array secret bytes" — then
  `new Uint8Array(w.memory.buffer, ptr, raw.length).set(raw)` installs
  it as the governor's signing key in WASM memory.
- The mechanism: Cloudflare secrets are **strings**. `TypedArray.set`
  with a string argument treats it as array-like and coerces each
  character through `ToNumber`: ASCII digits become 0–9, **every other
  character becomes NaN → 0**. A hex or base64 key string therefore
  collapses to a byte string over the alphabet {0..9} with most
  positions 0 — a handful of bits of entropy where 256 were assumed,
  in the *authority* key that seals every decision.
- **Status in local source: PRESENT and UNPATCHED. PROVEN** by
  inspection: grep finds exactly two `GOVERNOR_KEY` references in the
  entire worker tree (the read at :139 and the binding list in a
  comment at :156); there is **no decoding step anywhere** (no hex/base64
  decode, no `TextEncoder` applied to the key — the two `TextEncoder`
  uses are for WASM call input and blob hashing), and **no test
  references `GOVERNOR_KEY` or `initAuthorityKey` with a string** — the
  test suite's WASM mocks never exercise the real secret shape, which is
  how the defect survived a green suite.
- One honest bound: whether the *deployed* secret was in fact set as a
  string is **UNKNOWN** from local source (no wrangler secret
  configuration in tree). The code is one mis-set secret away from the
  collapse, asserts the safe shape only in a comment, and enforces
  nothing. A fix is small (decode explicitly, assert byte length, fail
  closed on a string input) — but it is not in this tree.

## 1.6 RT-A2-001 — the partial patch: what is patched, what is not

- The finding (SPREE-REDTEAM-A2.md:15, "PROVEN → HARDENED"): a change
  could bypass a contract policy rule simply by **omitting the contract
  from its declared scope** — the governor checked declarations, not the
  diff.
- **Patched (PROVEN in local source):** contracts are now also
  *measured*. `PolicyRule.file_patterns` exists for exactly this
  (wreck-graph/src/lib.rs:111–122, with the red-team rationale in the
  doc comment), `classify` §1 fires on declared **or** measured, and the
  governor's policy self-check repeats the measurement
  (wreck-governor/src/lib.rs, policy loop: "measure contracts from the
  diff, not just agent declarations"). The scope-attestation gate
  (SCOPE-01) is the sibling half: hidden *files* are caught the same
  way, by measurement.
- **Not patched / why the map calls it partial** (AUDIT-APPLICATION.md:
  9, 13 — the estate's own audit application, PROVEN as a document):
  - The hardening evidence is **instance-only**: one failing-then-passing
    test (`redteam_contract_bypass::contract_policy_bypass_proven`); no
    dedicated re-attack wave since 2026-10-09.
  - `file_patterns` is a **heuristic, not a proof of contract impact**
    (the canon doc says so in as many words): it catches an agent
    touching files under the listed patterns while omitting the
    contract. It misses contract violations via files outside the
    patterns, behavioural coupling with no shared file, and violations
    with no diff at all (config/env/runtime). An **empty pattern list
    silently degrades the rule to declaration-only**. Coverage beyond
    the listed patterns is UNKNOWN, never assumed.
- Sibling finding worth carrying into Part 2: **RT-A2-002, evidence
  digest forgery — PROVEN, design limitation** (SPREE-REDTEAM-A2.md:41).
  The governor requires evidence digests to be non-empty; it cannot
  verify that a digest names real content, because the digest arrives
  as an agent-supplied string. Wreck's evidence gate checks *shape*, not
  *truth*. (Part 2 removes this limitation by construction — §2.5.)

## 1.7 Test state

- Stored run, `hidden_files/wreck-test.log` (dated 2026-11-27): **123
  passed, 0 failed** summed over its `test result: ok` lines.
  In-source `#[test]` counts: governor 19, graph 11, protocol 12,
  canon 3. **PROVEN (recorded)** — this lane did not re-run the suites.
- Worker JS: commit `ec6b1d2` records "diffRanges implemented in
  worker.js (+6 tests, 87/87)". **PROVEN (recorded)**, same caveat.
- Demo (recorded, commit `395d153`): a 50-agent scale harness sealed
  47 accepts / 3 planted rejects at 8.8 decisions/sec.
- The gap §1.5 names is the standing lesson: **the suite is green over
  the paths it exercises, and the authority-key path was never one of
  them.** Test state ≠ the H2 stubs of §1.4 being wired: they are not.

---

---

# PART 2 — THE MERGE-SELECTION LAYER FOR THE SELFCORRECT DOMAIN

## 2.0 The composition in one paragraph

The spike's pull-recompute and Wreck's merge-selection are not rivals;
they operate at different layers, and the design keeps both, each where
it is correct. **The governor decides which changes land. Recompute is
the application semantics of a landed change inside its cone.** A
correction to evidence is a *merge proposal*; the governor selects among
proposals; a selected correction applies, and its consequences propagate
by exactly the spike's cone recompute (content versions, invalidation
conditions, halt where values stop changing). What changes from the
spike: corrections stop being raw host injections racing each other, and
become governed, journal-recorded, conflict-checked proposals — and
correction history would be recorded once proposals and decisions are
journal event kinds (scoped in §2.6); the spike does not have them
(its limit #5).

## 2.1 Objects

**MergeProposal** — the `ChangeClaim` analogue, reshaped for a value
graph (all fields journal-visible; the proposal's id is the sha256 of
its canonical encoding, per the estate's stable-id rule):

| Field | Wreck source | Meaning here |
|---|---|---|
| `proposal_id` | `change_id` | content hash of the proposal |
| `proposer` | `agent_id` | actor id, host process, or component id |
| `kind` | — | `CorrectEvidence` · `SetConclusion` · `EditDependencies` · `PromoteOpinion` (Part 3) |
| `target` | (scope) | the node the proposal writes |
| `payload` | (claims) | new value, or new dependency set, with the proposer's stated derivation |
| `base_version` | `base: Sha` | the target's content version the proposal was written against — the pin |
| `supersedes` | — | optional: the proposal this one replaces (a correction of a correction) |
| `evidence_refs` | `evidence` | digests the proposal rests on — journal digests where the evidence is journal-internal (§2.5) |
| `depends_on` | `dependencies` | proposals that must be applied before this one |

**DecisionRecord** — Wreck's, unchanged in shape: verdict
(`Accept | Reject{reason, rule} | Blocked{by} | NeedsRebase{onto}` —
including the verdict Wreck defines but never emits, §2.4), the
conflicts found, the policy result, provenance recorded at read time,
and a parent link to the previous decision. In graphapp the decision
chain lives **inside the journal**: each tick's record folds the
decisions sealed at its commit, so the journal digest commits to the
decision sequence, and the hardening lane's head anchor commits to the
whole chain.

**Application.** Selection happens at the commit phase of tick N over
the committed snapshot. A selected merge applies as ordinary message
delivery at tick N+1 (a `Correct` to an evidence actor, a dependency
edit to a conclusion actor), preserving snapshot isolation — nothing
about the substrate's tick semantics changes. Application is
*confirmed* by the journal: the tick N+1 record shows the target's
version move, or the merge is recorded `MERGE-FAILED` (§2.5, misfit 4).

## 2.2 (a) Where merge-selection replaces pull-recompute — and where it doesn't

**Merge-selection governs:**

1. **Conflicting corrections to the same node.** Two `CorrectEvidence`
   proposals for one evidence node, written against the same
   `base_version`, with different payloads. Pull-recompute has *no*
   answer here: as raw injections they race, and last-writer-wins by
   arrival order is backend-dependent — the exact nondeterminism the
   substrate exists to exclude. The governor serialises: one is
   selected; the other is rejected (`TargetContention`, naming the
   winner) or rebased (§2.4). This is the normal case in production —
   two sources disagreeing about one fact — and it is the case the
   spike could not express.
2. **Competing conclusions.** Two proposers deriving different values
   for the same conclusion node from the same evidence (different
   derivation functions, different models). There is no recompute to
   run — the disagreement is about *which derivation is canonical*.
   Selection is by declared policy (§2.4); the loser is not deleted —
   in the approximate tier it survives as an opinion (Part 3).
3. **Structural change.** Any edit to the dependency graph itself —
   a conclusion gaining or losing a dependency, an elastic-ontology
   split (DOC-027) — is a merge proposal, never a recompute.
   Recompute presupposes the topology it runs over.
4. **Cyclic dependencies.** The spike's limit #4: a cyclic conclusion
   graph has no unique fixed point, so pull-recompute is *undefined*,
   not merely expensive. Governance is the only layer that can act:
   a cycle-forming `EditDependencies` proposal is checked against
   policy — rejected outright, or admitted only if the cycle's nodes
   carry a declared lattice semantics (join operation + iteration
   bound) under which iteration to a least fixed point is a
   *policy-sanctioned application semantics*, chosen in the proposal
   and recorded in its decision. The governor never lets a cycle in
   silently.

**Pull-recompute remains correct:**

5. **Single-source DAG cones** — the spike's measured case. One
   selected correction, one derivation function per node, a DAG:
   the fixed point is unique, cone locality is exact (401 of 1,280,
   zero outside the cone), and recompute *is* how the selected merge
   applies. Adding governance *inside* the cone would buy nothing:
   there is nothing to select — each node's next value is a function,
   not a candidacy.
6. **As the differential oracle.** The spike's acceptance pattern —
   regional result ≡ from-scratch result — remains the test harness
   for the merge path (test T4, §2.6). Recompute retires from the
   production path for contested changes and stays as the differential oracle.

## 2.3 (b) The governor's inputs, and why selection stays deterministic

**Inputs** — exactly four, all journal-visible:

1. the **pending proposal set**, as recorded in the journal (each
   proposal content-hashed at receipt);
2. the **graph state at the selecting tick's commit**: every node's
   value, content version, and dependency set;
3. the **applied-merge set** (which proposals have landed — the
   `merged` set, read off the journal);
4. the **policy data**: selection rules and the repair preference
   (§2.4), content-hashed and pinned for the run.

**Determinism argument.** Selection is a pure function of those four
inputs, made order-independent by three devices, two of them Wreck's:

- **Canonical evaluation order.** Pending proposals are evaluated in
  the total order `(base_version, proposal_id)` — never in arrival
  order, never in mailbox order. Arrival order is a transport fact;
  it differs across backends and must not reach the verdict.
- **Sorted, deduplicated conflicts** before any verdict reads them
  (Wreck, lib.rs:380–394).
- **No wall clock in any branch.** Timestamps may be sealed into
  receipt metadata (Wreck's `ts` discipline) but no verdict may read
  one. The only clock is the journal's tick sequence.

Because selection runs over the **committed snapshot** — not over live
actor state — the sequential and parallel backends select identically,
which is what keeps the journal-hash determinism the spike measured
(identical digest sequences across backends) intact: the decision
sequence folds into the tick digests, and the digests already match.

**One hard dependency, stated plainly:** input 2 is only
journal-committed if the journal's state fold actually commits to the
whole state. The Wave-2 red team proved the shipped folds omit fields
(REDTEAM-WAVE2, P1 — e.g. PageRank's fold ignores `deg_out`; the
journal did not commit to the topology). **The merge layer must not be
built until the hardening lane's fold-completeness fix lands**;
otherwise the governor would be deciding over state the journal cannot
prove, and "selection is a function of journal-visible inputs" would
be prose, not a property.

## 2.4 The formal precedent: Managed Multi-Context Systems, and where Wreck diverges

*(Precedent layer per `PRIOR-ART-PASTE-2026-11-29.md` §3 — citations
operator-supplied, verification pending in a parallel lane; the mapping
below is this lane's, argued from the recovered source, and stands or
falls on the source, not on the citations.)*

Managed MCS (Brewka/Eiter lineage; IJCAI 2011) is the governor's formal
ancestor, and the vocabulary maps cleanly:

| Managed MCS | Wreck / this design |
|---|---|
| Context (a local knowledge base with its own logic) | A proposer's local view; in Part 3, a component |
| Bridge rule (imports knowledge into a context, under conditions, from other contexts) | A merge proposal: a *one-shot, asserted* bridge firing — "under these conditions (base_version, evidence), import this value into this target" |
| Management function (operations that add / delete / revise a context's knowledge to restore consistency) | The governor's operations: apply (add), reject (refuse the import), block (defer), rebase (revise the proposal) |
| Inconsistency management policy (incl. preference-based repair selection, JAIR 2017) | The selection rule: which competing repair — admit the newcomer, keep the incumbent, defer — is chosen |

Read in that vocabulary, **Wreck's recovered selection rule is a
repair-selection policy — a deliberately minimal one**:

- Its preference order is **lexicographic and implicit**: policy
  violations outrank everything (no repair is attempted — the import
  is refused outright); hard conflicts repair by *rejecting the
  newcomer* (the incumbent context is never revised); dependency
  conflicts repair by *deferral*. Ties between two admissible
  newcomers are broken by **arrival order** — incumbency and
  first-come are the whole preference relation.
- That is a legitimate point in the JAIR design space — roughly,
  a *conservative, incumbent-preferring* policy — and for code merges
  it is arguably the right default: the baseline is real, the proposal
  is hypothetical.

**Where Wreck diverges from the MCS literature — and what this design
takes from each side:**

1. **MCS repairs can revise either side; Wreck never revises the
   incumbent.** In MCS, restoring consistency may retract or revise
   knowledge already in a context. Wreck's merged baseline is
   untouchable: the newcomer always pays. *This design keeps Wreck's
   asymmetry for the canonical graph* (it is what makes the journal a
   history rather than a negotiation) — with one exception: a
   `CorrectEvidence` proposal is precisely a claim that the incumbent
   is *wrong*, and when it is selected, the incumbent value is
   superseded — but supersession is itself a new merge, recorded,
   never an edit of the past record. The proposal/decision log is
   exactly the stack of superseded incumbents.
2. **MCS preference policies are declared; Wreck's is hardcoded in
   gate order.** Wreck's `Policy` is data, but the *precedence among
   verdicts* lives in `decide()`'s control flow. The JAIR move — and
   this design's — is to make the repair preference **policy data**:
   a ranked preference list (e.g. prefer the proposal whose proposer
   holds the higher authority scope; then the one with more verified
   evidence; then the earlier `base_version`; arrival order only as
   the final tie-break), hashed and pinned with the rest of the
   policy input (§2.3, input 4). Changing the preference changes the
   winner *without changing code* — and the decision record states
   which preference fired. (Acceptance test T7, §2.6.)
3. **MCS bridge rules are standing; Wreck claims are one-shot.** An
   MCS system re-evaluates its bridge rules whenever a context
   changes. Wreck evaluates a claim once, at submission. This design
   keeps one-shot proposals (standing rules would reintroduce
   exactly the un-governed propagation the operator's correction
   removes) — with `Blocked` as the bridge: a deferred proposal is
   re-evaluated when its dependencies land, which is the one place a
   standing re-evaluation is safe because its trigger set is explicit.
4. **What Wreck has that MCS lacks**, and this design keeps:
   provenance recorded at read time for every consumed input,
   hash-chained fail-closed decision records, and measurement over
   declaration (the governor measures the change; it does not trust
   the claim's account of itself). MCS semantics is logical —
   equilibria of belief sets; Wreck's is operational and evidentiary.
   The design's claim is the composition: MCS's policy vocabulary
   over Wreck's evidentiary machinery.

## 2.5 (c) The mapping, and the misfits — plainly

**Maps directly:** proposal ↔ `ChangeClaim` (proposer ↔ `agent_id`;
`base_version` ↔ the `base` pin; `depends_on` ↔ `dependencies`);
verdicts ↔ `Verdict`, including `Blocked`-at-PROVEN resumability
(a blocked proposal re-enters when its dependencies apply — Wreck's
cleanest idea, kept verbatim); the gate order (evidence → attestation
→ dependency → conflict → policy); provenance at read time; the seal
chain (as journal-anchored decision records); the decide/apply split
(select at commit, apply next tick — Wreck's `decide`/`MergePort`
split, with the actor system as the port).

**Misfits:**

1. **Wreck's conflict taxonomy does not transfer.** Textual conflicts
   (overlapping line ranges) have no analogue in a value graph.
   Semantic conflicts (shared invariant, shared symbol) map only
   loosely — two conclusions *reading* the same evidence is normal,
   not a conflict. The taxonomy here is rebuilt around target and
   version: `TargetContention` (same target, same base_version,
   different payload), `SupersessionRace` (two proposals each claiming
   to supersede the same third), `DependencyCycle` (a structural
   proposal closing a cycle), `PolicyViolation` (kept, as the only
   terminal-by-kind class). Anyone porting `classify` wholesale would
   import a taxonomy for a different substance.
2. **Wreck's hard-conflict rejection is terminal; here that loses
   corrections.** A rejected code claim can be rewritten and
   resubmitted by its agent. A rejected *correction* may be the only
   record that a fact was ever disputed. Two mitigations, both in the
   design: rejections are journal records (nothing is lost — the
   proposal/decision log is proposals + decisions, kept whole), and the
   default disposition for a *losing* correction is `NeedsRebase`
   (re-propose against the new head version) rather than terminal
   `Reject`, reserving `Reject` for policy violations and malformed
   proposals. Wreck defines `NeedsRebase` and never uses it; this
   design is where it earns its keep. (Whether it is the *default* is
   an operator decision — §4.)
3. **RT-A2-002 disappears for journal-internal evidence — and only
   there.** Wreck cannot verify an evidence digest because it arrives
   as an agent-supplied string naming content the governor never sees.
   Here, an evidence ref can name a *journal digest*, and the governor
   verifies it against the journal it already trusts — shape-checking
   becomes truth-checking, by construction. External evidence (a
   document, a measurement, a Drive object) inherits RT-A2-002
   unchanged: the governor can require the ref to pin a digest, and
   cannot require the digest to be honest. The design states which
   class each ref belongs to, in the proposal.
4. **Wreck assumes application cannot fail.** One substrate, one merge
   port, and `complete_merge` seals a success the port returned. In
   graphapp, application is message delivery, and delivery can drop
   (mailbox overflow — the red team's P3/P4: drops the journal
   under-reported, and a debit-at-emit ledger losing money to them).
   So selection ≠ application: a selected merge whose application
   drops is a first-class outcome (`MERGE-FAILED`, Wreck's own rule
   name, promoted from an edge case to a designed state), the
   proposal returns to pending, and the failure is journal-recorded.
   This, too, waits on the hardening lane (complete drop accounting).
5. **Wreck has one governor and one key.** Federated governance —
   components each running their own governor, Part 3 — has no Wreck
   precedent in the recovered source. Out of scope for the first
   slice; named here so nobody designs as if it were solved.

## 2.6 (d) The smallest implementation slice, with acceptance tests named in advance

**Slice.** In the selfcorrect domain only: add `MergeProposal` +
a pure `select()` implementing §2.3 over the spike's scenario harness;
route the scenario's correction through a proposal instead of a raw
injection; journal the proposal and its decision. No Part 3, no
structural proposals, no preference data beyond a two-entry list
(authority, then base_version). Roughly: one new type, one pure
function, one journal event kind, the spike's driver re-pointed.

**Acceptance tests — named now, before code:**

- **T1 CONFLICT-SELECT.** Two `CorrectEvidence` proposals for the same
  evidence node, same base_version, different payloads, one tick:
  exactly one is selected; the other is decided `NeedsRebase` (or
  `Reject` per the §4 default) with a `TargetContention` conflict
  naming the winner. The journal contains both proposals and both
  decisions.
- **T2 SUPERSEDES-CHAIN.** Proposal B declares `supersedes: A` while A
  is still pending: A is decided as superseded (never applied); B is
  evaluated against the state A *would have* left untouched — i.e.
  against the current head — and its decision states so.
- **T3 SELECTION-DETERMINISM.** A fixed set of ≥6 proposals (with
  contentions and a dependency chain) submitted in every arrival
  permutation the harness enumerates, on sequential and parallel-4
  backends: the *selection sequence* (which proposals, which verdicts,
  in canonical order) and the journal digest sequence are identical
  in every run.
- **T4 ORACLE-EQUIVALENCE.** The spike's scenario (200 evidence,
  1,280 conclusions, the median-cone correction) run through the
  merge path: post-settle values equal the from-scratch layer-order
  oracle at all 1,480 nodes — the spike's differential test, re-run
  with governance in the loop, proving governance did not change the
  mathematics of the uncontested case.
- **T5 CYCLE-BLOCK.** `EditDependencies` proposals forming a cycle:
  all are decided `Blocked` or `Reject` per policy, none applies, the
  engine keeps ticking (no deadlock, no panic), and the cycle is
  named in each decision's conflicts.
- **T6 REJECTION-LOG-COMPLETE.** After T1+T5, the full record of every
  losing proposal — proposal bytes, evidence refs, decision, reason —
  is retrievable from the journal alone, by a reader that never saw
  the run. (Log completeness, tested as a property.)
- **T7 PREFERENCE-IS-DATA.** T1 re-run with the policy's preference
  list reordered (evidence-count before authority): the *other*
  proposal wins, with no code change, and the winning decision names
  the preference entry that fired.

---

---

# PART 3 — CUT, BOUNDARIES, OPINIONS (the approximate tier)

*Operator's framing: cut graphs off of graphs at will; a "close
counts" tier whose recompute is approximate, holding **opinions**
(values committed to, with confidence) and **boundaries** (the boundaries
where cut/recomputed regions meet untouched ones, where disagreement
can live visibly).*

## 3.1 CUT as the dual of MERGE — the bigraph reading

Milner's bigraphs (paste §4; UCAM-CL-TR-614) separate the two
structures a graphapp graph actually has:

- the **place graph** — containment: which component contains which
  actors (today: one flat root containing everything);
- the **link graph** — connectivity: dependency and message edges,
  independent of containment.

That separation is exactly what makes CUT well-defined. **CUT takes a
place node (a node set made into a place) and severs its external
links.** The severed links are not deleted information — they become
the component's **interface** (in bigraph terms, its outer names: the
ports through which it may later be reconnected). **MERGE is the
inverse operation — bigraph composition**: place the component back
under a parent, reconnect interface links to their counterparts. Cut
and rejoin are inverse *up to the boundary record* (§3.2): the algebra
guarantees the shapes fit; only the values may have drifted, and the
drift is the boundary's whole subject. (Bigraphs *with Sharing* — regions
overlapping rather than nesting — is the known extension if components
must one day share actors. Not in the slice; places nest, for now.)

**The detached subgraph export** (cf. the rediscovered **luci-cell**, WORK-037 — graded
by DIG-LUCI-TRIO as **NAME-ONLY**: one sentence survives, "durable
isolated workspace actors with CAS namespaces"; its partial functional analogues are
luci2ota's CAS port, `ref-file-cas`, and graphapp's actors, which have
isolation without durability. What follows is therefore *our design
under luci-cell's name and intent*, not a recovered spec — stated
plainly so nobody cites it as archaeology):

```
Component {
  actors:        serialized actor states + dependency sets (the place's contents)
  journal_head:  (tick, digest, anchor) of the parent journal at the cut
  interface:     [ (inside_node, outside_node, edge_kind) ]  -- every severed link
  boundary:      for each interface edge: the inside node's (value, version)
                 and the outside node's (value, version) at cut time
  policy_hash:   the approximate-tier policy (§3.4) the component runs under
}
```

A component **runs independently**: it is a graphapp engine instance
whose boundary nodes take input only through the interface, delivered
by its host the way evidence corrections are delivered — nothing
reaches inside except through a named port. It keeps its own journal,
chained from the exported head, so a component's history is a *branch* of
the parent's: same genesis discipline, divergent ticks. It may run
exactly (the Part 2 semantics) or sloppily (§3.4) — that is a policy
field in the component, not a different kind of object.

## 3.2 BOUNDARIES as first-class journal objects

Every cut writes a **BoundaryRecord** into the parent journal; every
rejoin completes it. BoundaryRecord is a journal record type, written
on every cut and completed on every rejoin, like DecisionRecord.

```
BoundaryRecord {
  boundary_id, cut_tick, component_id,
  crossing_edges:  the interface, verbatim,
  at_cut:          boundary (value, version) pairs, both sides,
  rejoined_tick:   Option<tick>,
  delta:           per crossing edge: inside (value, version) vs
                   outside (value, version) at rejoin,
  disposition:     Open | Glued | Finding
}
```

The rejoin rule is the operator's, verbatim in effect:

- **Δ ≈ 0 glues silently.** For a crossing edge, Δ = 0 means the two
  sides' boundary values *and* content versions agree. The boundary's
  disposition becomes `Glued`; the component's interior merges by the
  Part 2 path (its journal branch is recorded; its interior state is
  adopted). "Silently" means no finding is raised — the BoundaryRecord
  itself is still written, in full. There is no path where a rejoin
  leaves no record.
- **A real Δ is a recorded finding, never averaged away.** If any
  crossing edge disagrees, the disposition is `Finding`, and *neither
  side's value is modified by the rejoin*. The disagreement enters
  governance as a pair of merge proposals (each side's boundary value
  proposed into the other, each carrying the BoundaryRecord as evidence),
  decided by the Part 2 governor under the declared preference. Until
  a proposal is selected, both values stand, in their own graphs,
  with the boundary between them stating the Δ. Averaging, blending,
  last-writer-wins — all are designed out: the boundary is where
  disagreement *lives*, visibly, for as long as it takes governance
  to resolve it.
- **"≈" is exactness in disguise, and is treated as such:** for the
  canonical graph, Δ = 0 means *equal values and equal versions* —
  bit-exact. A domain that wants a numeric epsilon declares it in
  policy, per edge kind, and the BoundaryRecord states the epsilon it was
  judged under. (Whether any epsilon is ever acceptable is an operator
  decision — §4.)

## 3.3 OPINIONS as node state — four-valued underneath

In the approximate tier, a node's state is not a value. It is an **opinion**:

```
Opinion {
  value:       the value the node commits to,
  confidence:  Confidence,               -- Oneshot's enum, below
  evidence:    { supporting: [refs], refuting: [refs] },
  provenance:  [SourceRef] + journal refs + the approximate bounds used (§3.4)
}
```

**The confidence shape is Organeyes Oneshot's, cited not reinvented:**
`Confidence` is a six-level enum — `Confirmed, Likely, Plausible,
Speculative, Disputed, Unverified` — with a numeric rank (5..0)
(`organeyes-oneshot/src/model.rs:89–107`), carried on edges alongside
`sources: Vec<SourceRef>` where `SourceRef { kind: String, reference:
String }` (`model.rs:209–237`). This design carries the same pair on
*node state*: a committed value, a graded confidence, and the sources
it rests on.

**The evidence state underneath is Belnap–Dunn four-valued** (paste
§6). Per node, the pair (supporting evidence, refuting evidence)
yields four states: **NEITHER** (no evidence either way), **TRUE**
(support only), **FALSE** (refutation only), **BOTH** (evidence on
both sides). The public verdicts stay **ternary** — PROVEN /
DISPROVEN / UNKNOWN — by projection: TRUE-with-`Confirmed` projects
to PROVEN, FALSE-with-`Confirmed` to DISPROVEN, and everything else
to UNKNOWN. But the projection is lossy *on purpose and on the
record*: NEITHER and BOTH both project to UNKNOWN while being
opposite situations — one is an absence, the other is a conflict —
and the four-valued state, not the projection, is what the journal
stores and what governance reads. **If the two sides' boundary
values differ at rejoin, the BoundaryRecord is marked Finding and
neither side's value is modified. Whether the difference is a
contradiction (Belnap–Dunn BOTH) is decided only after the
context-equivalence check in Addendum 1; differing time, scope, or
abstraction level records CONTEXT-DIVERGENT instead.**

## 3.4 The approximate tier's semantics — ATMS contexts, bounded recompute

**A component's opinions are an ATMS context** (de Kleer 1986; paste
§§1–2). The ATMS maintains incompatible beliefs simultaneously, each
under a set of *assumptions*, without retracting any of them; a datum's
label records the assumption-sets under which it holds. That is
precisely a component: its opinions hold **under the component's
assumptions** — its cut-time state (its `at_cut` boundary values), its
local corrections, its approximate-tier policy. Two components cut from the same
parent can hold incompatible opinions about the same node, both
internally consistent, neither retracted — and the parent graph is
untouched by both. What this design takes from the ATMS: the
*discipline* — opinions are always relative to a named assumption set,
and a contradiction *inside* one context (a node's evidence going BOTH
within a component) is a local finding (the ATMS's *nogood*), recorded,
not a system failure. What it does **not** take, stated plainly: full
label maintenance. ATMS environments are sets of assumption sets and
can blow up combinatorially; here, an opinion's provenance is a *flat
ref list* (cut id, local correction ids, source refs) — enough to
audit and to govern, not a complete environment lattice.

**Approximate-tier recompute is bounded by policy, and its outputs are opinions,
not verdicts.** The approximate-tier policy is data, pinned in the component:

- `max_ticks` per recompute wave (stop mid-cone if the bound hits);
- cone truncation: depth cap, or frontier sampling, past a stated size;
- stale tolerance: a cached dependency version within *k* of head is
  treated as current;
- **confidence ceiling: approximate-tier outputs cap at `Likely`.** No approximate-tier
  recompute can mint `Confirmed`, however clean it looks — certainty
  is only ever issued by the exact path.

Every approximate-tier output carries the bounds it was produced under in its
provenance (ticks actually used, tolerance applied, whether the cone
was truncated). An approximate-tier result is never vague about *where* it might
be wrong: the bound that was hit is part of the opinion.

**Promotion is the only way back.** A component opinion crosses into
the canonical graph as a `PromoteOpinion` merge proposal (Part 2),
with the boundary record and the opinion's provenance as its evidence.
If selected, the value is applied — and then the **exact** cone
recompute runs. The promoted value's confidence becomes `Confirmed`
only if the exact recompute agrees with the opinion; if it disagrees,
the promotion is recorded as failed with the Δ as its reason (and the
disagreement itself becomes a boundary finding against the component).
Opinions never promote silently, and a canonical conclusion may not
cite an opinion as evidence except through a completed promotion.

## 3.5 Where exactness is still mandatory

The approximate tier is a licence to be approximate *inside* a component.
It changes nothing about the load-bearing exact paths:

1. **The governor's selection inputs** (Part 2, §2.3): exact,
   journal-committed, unsampled. A governor that selects on
   approximate inputs produces approximate governance, which is to
   say none.
2. **The boundary check at rejoin into the canonical graph:** boundary
   values and versions compared exactly (or under a declared,
   recorded epsilon — §3.2); Δ computed exactly, in full, for every
   crossing edge. This check is exact.
3. **The journal itself** — chain, anchors, drop accounting — in both
   parent and component.
4. **Evidence in the canonical graph:** corrections land only via
   selected merges, and their cones recompute exactly. Approximation is
   a property of components, never of the canonical graph in place
   (§4, decision 5).

## 3.6 Part 3 acceptance tests — named in advance

- **T8 CUT-DETACH.** Cut a cone from the spike's graph into a component:
  the component runs standalone (its journal verifies from the exported
  head; its boundary inputs arrive only via the interface), and the
  parent graph ticks on, unaffected, with the BoundaryRecord open in its
  journal.
- **T9 SEAM-GLUE.** A component cut and rejoined with no divergence on
  either side: every crossing edge's Δ = 0, disposition `Glued`, the
  full BoundaryRecord present in the journal, no finding raised.
- **T10 SEAM-FINDING.** Diverge one boundary node inside the component
  (a local correction) while the parent corrects the same node the
  other way: at rejoin, that edge's Δ is real, the disposition is
  `Finding`, **both values survive unmodified**, and the resolving
  proposals exist in the journal naming the BoundaryRecord as evidence.
- **T11 OPINION-NO-PROMOTE.** An approximate-tier component output presented to the
  canonical graph *without* a `PromoteOpinion` proposal is refused by
  construction (type-level: canonical state cannot hold an `Opinion`);
  with a proposal, promotion + exact recompute either confirms it
  (confidence `Confirmed`, provenance showing the approximate-tier origin) or
  fails it with the Δ recorded.
- **T12 APPROX-BOUND.** An approximate-tier recompute whose cone exceeds
  `max_ticks`: it stops at the bound, reports partial opinions with
  the bound and truncation in their provenance, confidence ≤ `Likely`
  everywhere — and the same component, inputs, and policy produce
  *identical* opinions on sequential and parallel backends (it is
  approximate, never nondeterministic).

---

# 4. OPEN DECISIONS FOR THE OPERATOR

Design choices made by this lane are stated in the body, where they
were made. The following are **not** design choices — they are the
operator's, listed separately as instructed:

1. **Repair preference.** Wreck's rule as recovered (incumbent wins,
   arrival order breaks ties) as the standing default — or the
   declared JAIR-style preference list of §2.4 (authority, then
   evidence, then base_version) from day one? The design supports
   both; T7 tests that the preference is data either way.
2. **Losing corrections.** Default disposition: `NeedsRebase`
   (this lane's recommendation, §2.5 misfit 2) or Wreck's terminal
   `Reject`?
3. **Cycles.** Reject cycle-forming structural proposals outright, or
   admit policy-declared lattice SCCs (§2.2 item 4)?
4. **Blocked expiry.** Do `Blocked` proposals expire after a stated
   number of ticks, or wait forever (Wreck waits forever)?
5. **Approximate-tier placement.** May a component ever run in the approximate tier *in place*
   in the canonical graph, or only on a cut copy? (This lane's
   design assumes copy-only; §3.5 item 4.)
6. **Boundary epsilon.** Δ = 0 bit-exact for every domain, or may a
   domain declare a numeric epsilon in policy (§3.2)?
7. **Opinion citation.** May a canonical conclusion cite an
   *unpromoted* opinion as (refuting/supporting) evidence in its
   four-valued state, or only via completed promotion (§3.4)?
8. **Federated governors.** When components rejoin across *different*
   parent graphs (not this slice): one governor of record per boundary,
   or a negotiation protocol? Named now so the BoundaryRecord's shape
   doesn't paint it into a corner later.

---

*Sources: local source at `~/workspace/wreck` HEAD `98efa69` (Part 1);
`SPIKE-SELFCORRECT.md` and the graphapp hardening dependency
(REDTEAM-WAVE2 P1/P3/P4) for Part 2's substrate claims;
`organeyes-oneshot/src/model.rs` for the confidence shape;
DIG-LUCI-TRIO for luci-cell's graded status; prior-art framing per
`PRIOR-ART-PASTE-2026-11-29.md` (operator-supplied, citations under
verification in a parallel lane; the paste's Donto claims are treated
as unestablished throughout and relied on nowhere).*
