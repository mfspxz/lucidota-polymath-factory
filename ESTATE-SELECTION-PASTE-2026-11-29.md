# Estate source-code selection: the best of the best

(External review pasted by Zack, 2026-11-29 02:38 CST. Preserved verbatim
as the Polymath Factory programme's input. Links carried utm_source=
chatgpt.com in the original.)

Worked for 52s

I've cross-referenced the Polaris source inspections, build results,
historical capability map and directly accessible GitHub source files.

The strongest code is not necessarily your biggest or most ambitious
project. Several of your best implementations are buried inside
otherwise defective systems.

## 1. The strongest implementations

| Rank | Implementation | Audit evidence | Selection |
| ---- | -------------- | -------------- | --------- |
| 1 | Organeyes | 164/164 standalone tests | Graph computation |
| 2 | Exchange torture suite | 36/36 adversarial tests | Concurrency verification |
| 3 | Organelle receipt log | Durable append and crash recovery | Event persistence |
| 4 | Dispatch Fabric scope verifier | Filesystem and Git reconciliation | Agent accountability |
| 5 | Organeyes Oneshot | 37/37 standalone tests | Lightweight graph analytics |
| 6 | Organelle Equivalence | Cross-transport adversarial tests | Interface consistency |
| 7 | SITG | Standalone build, six tests | Transactional persistence |
| 8 | Ingest ETL | 8/8 standalone tests | Data ingestion |
| 9 | Free Stack router | 44/44 tests | Inference allocation |
| 10 | Clarify Gate | 20/20 standalone tests | Fast/slow classification |
| 11 | Proof Ledger canonicalization | Specific serialization defect corrected | Deterministic hashing |
| 12 | Claim Reconciler | Preserved adversarial counterexamples | Evidence reconciliation |

Rankings prioritize useful, independently testable capabilities rather
than LOC or raw test counts.

## 2. The particularly good pieces of code

### 01 · Organeyes

Rust · Four-layer graph engine · Commit 51cbe63

Best candidate for the deterministic cognitive substrate.

Graph traversal and structural computation without waking an LLM.
Standalone compilation, no external dependencies reported, 164 passing
tests.

Its smaller Oneshot sibling is particularly relevant to low-resource
deployments.

Repository: https://github.com/mfspxz/lucidota-organeyes

Evidence: Polaris private-estate audit. Direct source access currently
blocked.

### 02 · ORL1 receipt log

Rust · Direct source inspection

One of the most useful existing components for System 01.

It implements length-prefixed records, content-addressed receipts,
durable writes, torn-tail recovery, chain verification and externally
stored checkpoints.

The same module contains an effect-state log distinguishing UNKNOWN
external actions from PROVEN completion. That is precisely the
distinction needed to avoid blindly repeating uncertain operations.

Residual issues: Per-record fsync can limit throughput; the append
method does not enforce the declared recovery-side size limit. The
effect-state reader can truncate on invalid UTF-8 without first
establishing that corruption is confined to the final record.

Source: https://github.com/mfspxz/lucidota-organelles/blob/57cf62be/crates/organelle-host/src/receipt_log.rs

### 03 · Exchange concurrency testing

JavaScript · SQLite · Direct source inspection

The tests import the real Worker rather than merely testing a
simplified reproduction.

They examine concurrent lease acquisition, duplicate completion,
expired claims, interrupted execution, disabled workers and accounting
invariants.

Particularly valuable: they inspect actual database state, receipt
counts and accounting rows instead of trusting returned success
messages.

Additional weakness I identified: The D1 shim executes batch
statements sequentially without wrapping them in a transaction. That
limits what its results establish about production D1 transactional
behaviour. One race regression predicate also does not require proof
that the intended interleaving actually occurred.

Concurrency tests: https://github.com/mfspxz/lucidota-exchange/blob/43283e1b/tests/torture-complete.mjs
SQLite shim: https://github.com/mfspxz/lucidota-exchange/blob/43283e1b/tests/d1-shim.mjs

### 04 · Dispatch Fabric scope verifier

Rust · Direct source inspection

This is one of your most valuable agent-governance components.

It compares three distinct observations:

* Uncommitted filesystem changes.
* Changes committed since the original baseline.
* A raw filesystem snapshot independent of Git's ignore rules.

That prevents ordinary Git status from being treated as the sole
representation of what an agent changed.

Additional weaknesses: Entire files are loaded into memory during
hashing. The path parser also contains byte-indexed UTF-8 slicing
that can panic on non-ASCII filenames.

The larger driver has the previously documented check-after-act defect.

Source: https://github.com/mfspxz/lucidota-dispatch-fabric/blob/e36791d8/crates/fabric-workspace/src/scope.rs

### 05 · Organelle Equivalence

Rust · Direct source inspection

Tests whether native, Unix socket, MCP and REST interfaces enforce
equivalent authorization rules and produce consistent verdicts.

Native / Unix / MCP / REST — equivalent authorization and receipt
semantics.

This matters enormously for your independently composable organelles.
Changing transport must not silently change security or execution
semantics.

Source: https://github.com/mfspxz/lucidota-organelles/blob/57cf62be/crates/organelle-equivalence/src/hostile.rs

### 06 · Free Stack

JavaScript · Direct source inspection

Contains real implementation work around provider selection, request
deadlines, quotas, model cascading, circuit breakers, admission
control, caching, hedging and failover.

This is the closest existing component to the inference side of your
adaptive resource governor.

However, it has known authorization ordering and circuit-breaker
defects. Its distributed accounting is explicitly approximate.

Source: https://github.com/mfspxz/lucidota-free-stack/blob/032a46ab/workers/ai-router.js

## 3. Best components for System 01

| Required capability | Preferred existing candidate | Disposition |
| ------------------- | -------------------------- | ----------- |
| Atomic evidence capture | ORL1 + existing RawStore | Combine after durability verification |
| Original storage | CAS / RawStore | Recover and benchmark |
| Working database | SITG | Strong candidate |
| Ingest and ETL | Ingest ETL | Strong candidate |
| Associative retrieval | Organeyes | Strong candidate |
| Lightweight graph computations | Organeyes Oneshot | Strong candidate |
| Structural retrieval | IX | Requires comparative testing |
| Fast/slow routing | Clarify Gate | Correct routing predicate |
| Resource allocation | Exchange | Preserve state machine and tests |
| Inference routing | Free Stack | Correct failure accounting |
| Workflow execution | Flows | Partial |
| External effect reconciliation | EffectStateLog | Preserve semantics; correct recovery |
| Cross-interface consistency | Organelle Equivalence | Preserve |
| Speaker diarization | Indy Reads | Recover actual pipeline |
| Speaker identification | No proven implementation | UNKNOWN |
| Contextual preparation | Organeyes + Briefing Gen | Composition unverified |
| Multiplexing | No proven unified implementation | UNKNOWN |

## 4. The strongest architectural assets

| Existing pattern | Where it lives |
| ---------------- | -------------- |
| Durable event persistence | ORL1 |
| External effect reservation and reconciliation | EffectStateLog |
| Transactional claim lifecycle | Exchange |
| Independent filesystem verification | Dispatch Fabric |
| Cross-transport equivalence | Organelles |
| Deterministic graph computation | Organeyes |
| Transactional idempotency | SITG |
| Coverage-accounted ingestion | Ingest ETL |
| Explicit negative experimental results | Dogfood |
| Preservation of unresolved counterexamples | Claim Reconciler |
| Model cascading | Free Stack |
| Deterministic clarification | Clarify Gate |

## 5. What I would not select wholesale

| System | Reason |
| ------ | ------ |
| Early Mneme | Fabricated verification and unfinished implementation |
| Diogenes monolith | Excessive duplication and unreliable experimental code |
| Shambhala | Extensive success-returning placeholders |
| Security-12 | Repeated trust-boundary defects and dependency problems |
| Wreck | Incomplete execution paths |
| LiteBox fork | Compilation and containment defects |
| Canon | Self-asserted signing authority |
| ManualForge | Broken interactive MCP implementation |
| LaneCtl | Missing source in audited repository |

That does not mean deleting them. It means selecting individual useful
functions instead of inheriting entire defective architectures.

## 6. Where the strongest pieces fit

Universal Intake → ORL1 / RawStore → SITG / Working Projection →
Ingest ETL → Organeyes / IX → Clarify Gate → Flows / Direct Retrieval →
Exchange → Free Stack; Flows → Effect Reconciliation; outputs →
Multiplexed Output → back to ORL1/RawStore. Organelle Equivalence
verifies Clarify Gate; Dispatch Scope Verifier verifies Flows.
(Mermaid flowchart in the original paste.)

The strongest recurring theme in your estate is deterministic
verification, graph computation, durable state and adversarial
execution testing. Those capabilities are substantially better
established than your higher-level cognitive and conversational
architecture.

## Access limitations

I directly retrieved selected public source files at their audited
commits. Private repository requests for Organeyes, SITG, Ingest ETL
and Clarify Gate returned HTTP 404 through the connected GitHub
account, so their assessments remain grounded in the supplied Polaris
audit rather than fresh source inspection.

This is a prioritized salvage inventory, not yet a complete
line-by-line re-audit of all 74 repositories.
