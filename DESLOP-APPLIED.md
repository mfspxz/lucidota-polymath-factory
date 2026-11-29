# DESLOP-APPLIED — sustained hog verdicts applied to the corpus

Date: 2026-11-29. Inputs: DESLOP-HOG-1.md … DESLOP-HOG-4.md (read in full).
Method: every RENAME/DEFLATE verdict applied as a minimal in-place edit;
each edit was match-verified (exact occurrence count) before writing.
KEEP verdicts were not touched. Signed files were not edited (see §3).

Totals: 93 verified edits across batches 1–4 (tables below), plus the
WRECK-MERGE-DESIGN pass (§2, 17 targeted edits + counted global renames),
plus one append-only errata block in PRIOR-ART-VERIFY.md (§2.1).

## 1. Changes — batches 1–4 (kernel-bench, factory reports, hog-3 files, luci2ota-audit, testwire)

| # | File | Hog | Before → After (truncated to 110 chars each) |
|---|---|---|---|
| 1 | kernel-bench/RUSTGRAPH-RE.md | H1-F1 RUSTGRAPH-RE Purpose | **Purpose:** Build brief for a semantically equivalent implementation. An engineer → **Purpose:** Build brief for an implementation of the documented semantics. Where the artifacts are silent, th |
| 2 | kernel-bench/RUSTGRAPH-RE.md | H1-F2 RUSTGRAPH-RE deepest consequence | the deepest consequence of the tick design: **synchrony collapses the   HLC to a counter.** → a direct consequence of the tick design: **synchrony reduces the   HLC to (tick, logical, actor).** |
| 3 | kernel-bench/RUSTGRAPH-RE.md | H1-F3 RUSTGRAPH-RE pseudocode heading | ### 3.3 Thread mapping — the pseudocode lies by simplification → ### 3.3 Thread mapping — the pseudocode simplifies the thread mapping |
| 4 | kernel-bench/RUSTGRAPH-RE.md | H1-F4 RUSTGRAPH-RE four-phase | The marketing name "four-phase" therefore = Drain, Process, Emit, Commit    as *logical* phases with only **tw → The four phases are logical phases with only two grid    barriers, both in Commit (Drain, Process, Emit, Commi |
| 5 | kernel-bench/VERIFY-B.md | H1-F12 VERIFY-B GPU-accelerated | **106 GPU-accelerated kernels across 14 domain-specific crates**, built on RingKernel. → **106 kernels across 14 domain-specific crates**, built on RingKernel. 'GPU-accelerated' is the author's label |
| 6 | kernel-bench/INDEX.md | H1-F13 INDEX VERIFY-A line | VERIFY-A.md — RingKernel/FMAG/HVM2 claims vs repos: all PROVEN exact → VERIFY-A.md — RingKernel/FMAG/HVM2 claims vs repos: file counts exact; remaining claims graded per claim |
| 7 | kernel-bench/PLAN.md | H1-F14 PLAN strongest evidence | Three independent implementations agreeing is the strongest correctness evidence available short of a publishe → Three independent implementations agreeing is strong correctness evidence short of a published vector. |
| 8 | kernel-bench/PLAN.md | H1-F15 PLAN semantic-ish arm | (the semantic-ish arm, 21,083 → (the link-predicate arm, 21,083 |
| 9 | kernel-bench/SOURCE-AUDIT.md | H1-F17 SOURCE-AUDIT sprawl | enterprise platform wearing a GPU-kernel core; none of the GPU claims depend on most of it. → ringkernel-core is 58k lines; the GPU mechanism (queues, HLC, mapped buffers, CUDA kernels) is a small part of |
| 10 | kernel-bench/graphapp/BUILD-REPORT.md | H1-F5 BUILD-REPORT equivalence header | deliverable is *semantic equivalence to the spec*, measured honestly on this box. → deliverable is an implementation of the spec's stated semantics, checked against the fixtures in §2, measured  |
| 11 | kernel-bench/graphapp/BUILD-REPORT.md | H1-F6 BUILD-REPORT header counts | crate (~1,420 lines of source, 435 lines of tests, **zero external dependencies**). → crate (~1,420 lines of source, 435 lines of tests at build time, 2026-11-29; **zero external dependencies**).  |
| 12 | kernel-bench/graphapp/BUILD-REPORT.md | H1-F6b BUILD-REPORT status line | **Status: all 12 tests pass; bench runs clean; journal digests identical → **Status (at build time): all 12 tests pass; bench runs clean; journal digests identical |
| 13 | kernel-bench/graphapp/BUILD-REPORT.md | H1-F7 BUILD-REPORT trivially safe | anywhere in the substrate, which is what makes partitioning trivially safe (§1.5). → anywhere in the substrate, which is what makes the in-process range chunking of §1.5 straightforward. Cross-pr |
| 14 | kernel-bench/graphapp/BUILD-REPORT.md | H1-F9 BUILD-REPORT Replay | * **Replay:** a run is replayed by re-executing it; the journal of the   replay must equal the journal of the  → * **Re-execution check:** a run is re-executed from its inputs; the new journal must equal the original, diges |
| 15 | kernel-bench/graphapp/BUILD-REPORT.md | H1-F8 BUILD-REPORT ParallelBackend proper | * `ParallelBackend` (backend #1) — scoped threads over contiguous   partitions; the CPU reference implementati → * `ParallelBackend` (backend #1) — scoped threads over contiguous   partitions. |
| 16 | kernel-bench/graphapp/src/lib.rs | H1-F10+F11 lib.rs header | accounting, HLC causal ordering, and a hash-chained per-tick //! journal that makes every run replayable and a → accounting, an HLC whose physical component is the tick index //! under the barrier (spec §8; full per-message |
| 17 | polymath-factory/ROUND-ORL1-1.md | H2-5 ORL1-1 fsync heading | ### (a) Per-record fsync limits throughput — **PROVEN** (structure); magnitude UNKNOWN → ### (a) One sync_all per appended record — present in source. Effect on throughput: UNMEASURED |
| 18 | polymath-factory/ROUND-ORL1-1.md | H2-5 ORL1-1 fsync conclusion | So the structural claim — one fsync per appended record, throughput therefore bounded by fsync latency — is PR → So the structural fact — one `write_all` + `sync_all` per appended record — is PROVEN from source. Whether fsy |
| 19 | polymath-factory/ROUND-ORL1-2.md | H2-6 ORL1-2 fsync aside | boundary tests each take >60 s under fsync-per-record on this box — themselves a data point for the throughput → boundary tests each took >60 s on this box; the time was not broken down by phase, so no cause is assigned). |
| 20 | polymath-factory/VERIFY-ORL1-R2.md | H2-14 VERIFY title | # VERIFY-ORL1-R2 — Independent verification of commit c39dd48 (ORL1 Round 2) → # VERIFY-ORL1-R2 — Second-lane verification of commit c39dd48 (ORL1 Round 2) (scratch copy, mutation-tested) |
| 21 | polymath-factory/VERIFY-ORL1-R2.md | H2-14 VERIFY no-defects scope | with the fix in place. Every boundary probe behaved as designed. No defects found. → with the fix in place. Every boundary probe behaved as designed. No defects found within the two mutations and |
| 22 | polymath-factory/CLASS-TRUST-ANCHOR.md | H2-1 CLASS title | # CLASS: SELF-ASSERTED TRUST ANCHOR — defect-class sweep (Wave 2, workflow 18) → # Two verifier defects — artifact-supplied verification key; empty-evidence pass. 3 instances audited: 2 with  |
| 23 | polymath-factory/CLASS-TRUST-ANCHOR.md | H2-13 CLASS ref-impl heading | ## Reference implementations already in the estate (tonight's systems) → ## Implementations already in the estate following the three clauses (tonight's systems) |
| 24 | polymath-factory/CLASS-TRUST-ANCHOR.md | H2-13 CLASS ref-impl body | hand-written canonical literals, never writer-minted — the F-INT-01   common-mode trap designed against. This  → hand-written canonical literals, never writer-minted — the F-INT-01   common-mode trap designed against. An im |
| 25 | polymath-factory/CLASS-TRUST-ANCHOR.md | H2-1 CLASS bottom line | The class is real: two of three cited instances are present verbatim in local source, and the third is present → Two verifier defects — verification key taken from the artifact itself, and empty evidence accepted as a pass. |
| 26 | polymath-factory/PROPAGATE-PATTERNS-1.md | H2-3 PROPAGATE title/header | # PROPAGATE-PATTERNS-1 — ORL1 correction patterns across the estate  Patterns (proven in `organelle-host/src/r → # PROPAGATE-PATTERNS-1 — Two checks from the ORL1 fixes, applied to 12 append/recovery sites  Checks (from the |
| 27 | polymath-factory/PROPAGATE-PATTERNS-1.md | H2-4 PROPAGATE exemplary | APPLIES-CLEAN — exemplary \| → APPLIES-CLEAN \| |
| 28 | polymath-factory/PROPAGATE-PATTERNS-1.md | H2-4 PROPAGATE estate's best | **P2 at this site is APPLIES-CLEAN — the estate's best implementation.** → **P2 at this site is APPLIES-CLEAN — the strongest P2 implementation among the sites where P2 applied (4 of 12 |
| 29 | polymath-factory/PROPAGATE-PATTERNS-1.md | H2-4 PROPAGATE textbook P2 | `RawAppender::open_inner` (:373–394) is textbook P2 — an unreadable → `RawAppender::open_inner` (:373–394) satisfies P2 as defined above — an unreadable |
| 30 | polymath-factory/PROPAGATE-PATTERNS-1.md | H2-2 PROPAGATE bottom line / class | The ORL1 defect was not an ORL1 quirk — it was a *class*, and the class had exactly one more live instance, in → The same defect existed in one other file among the 12 sites audited: dispatch-fabric's `DurableEffectLog`, th |
| 31 | polymath-factory/CENSUS.md | H2-7/H4-C1 CENSUS Organeyes (conflict: hog-4 form applied) | - Organeyes **164/164** tests → 164 `#[test]` fns counted locally, and git   HEAD `51cbe63` is exactly the com → - Organeyes: paste claims 164/164 passing; census counts 164 `#[test]`   fns and the cited HEAD `51cbe63` matc |
| 32 | polymath-factory/CENSUS.md | H2-7 CENSUS Oneshot/Clarify | - Organeyes Oneshot **37/37** → 37 counted. ✔ - Clarify Gate **20/20** → 20 counted. ✔ → - Organeyes Oneshot: paste claims 37/37; 37 `#[test]` fns counted   locally; pass/fail not run in this census. |
| 33 | polymath-factory/CENSUS.md | H4-C2 CENSUS not-a-contradiction | those numbers stand as the paste's audit claims, unverified by this   census's counting method. Not a contradi → The paste's 36/36 (Exchange) and 44/44 (Free Stack) numbers could   not be reproduced by any counting method a |
| 34 | polymath-factory/CENSUS.md | H4-C3 CENSUS Organeyes layers | "four-layer graph engine" description. Zero external test files; → "four-layer graph engine" description; whether the modules form    four layers was not checked. Zero external  |
| 35 | polymath-factory/CENSUS.md | H4-C3 CENSUS Oneshot low-resource | 2. **Organeyes Oneshot** — 8 code files, self-contained; the low-resource    sibling as described. → 2. **Organeyes Oneshot** — 8 code files, no workspace deps beyond its    own crate; resource use not measured. |
| 36 | polymath-factory/CENSUS.md | H4-C3 CENSUS Indy Reads LOC weight | diarization pipeline is in the Rust tree per LOC weight. → most code bytes are Rust; the diarization pipeline's location was     not traced. |
| 37 | polymath-factory/ROUND-ORGANEYES-1.md | H2-8 ORGANEYES title | # ROUND 1 — Organeyes + Organeyes Oneshot (BASELINE + CAPTURE + DOGFOOD) → # ROUND 1 — Organeyes + Organeyes Oneshot (BASELINE + CAPTURE — dogfood results are not in this file) |
| 38 | polymath-factory/ROUND-ORGANEYES-1.md | H2-9 ORGANEYES four-layer engine | \| Four-layer engine \| **PROVEN** \| → \| Four `Layer` variants \| **PROVEN** \| |
| 39 | polymath-factory/GRAPHAPP-HARDEN.md | H2-11 HARDEN title | # GRAPHAPP HARDENING — red-team findings P1–P5 fixed, P6 equivalence verified → # GRAPHAPP HARDENING — red-team findings P1–P5 addressed (P2c and two contract hazards open — see Findings NOT |
| 40 | polymath-factory/GRAPHAPP-HARDEN.md | H2-10 HARDEN P4 fix line | **Fix — the smallest mechanism that makes conservation unconditional:** → **Fix — escrow + drop-return: the shipped Ledger conserves exactly with drops active (tests), provided the cla |
| 41 | polymath-factory/GRAPHAPP-HARDEN.md | H2-10 HARDEN P4 doc line | double-entry identity is checked at that settle point. The class   doc now states the invariant in its uncondi → double-entry identity is checked at that settle point. The class   doc now states the invariant in this form ( |
| 42 | polymath-factory/SPIKE-SELFCORRECT.md | H3-D08 SPIKE title | # SPIKE — Self-Correcting Knowledge Graph (WAVE2-7) → # SPIKE — version-gated cone recompute on the graphapp substrate (host-injected corrections; WAK-shaped invali |
| 43 | polymath-factory/SPIKE-SELFCORRECT.md | H3-D04 SPIKE citizens | 5. **Corrections are host events, not graph citizens.** The → 5. **Corrections are host-injected events; the journal records state changes, not the corrections themselves.* |
| 44 | polymath-factory/DIG-LUCI-TRIO.md | H3-D09 heirs 1 | - **Partial functional heirs (different names, real code):** → - **Partial functional analogues (different names, real code):** |
| 45 | polymath-factory/DIG-LUCI-TRIO.md | H3-D09 heirs 2+3 | - **Partial functional heirs:** → - **Partial functional analogues:** |
| 46 | polymath-factory/DIG-LUCI-TRIO.md | H3-D10 missing compiler | luci-abi is the    missing compiler between the manifest (which exists) and the skill /    WIT / schema / test → luci-abi is a    manifest-to-projection generator that does not exist yet (today's    projections are separate |
| 47 | polymath-factory/DIG-LUCI-TRIO.md | H3-D10/W1 composition writes itself | The composition    writes itself: speculative DAG = a graphapp run whose emissions are    held at Commit; appr → A future build could combine three existing    pieces — graphapp's next-tick delivery, the host membrane's     |
| 48 | polymath-factory/DIG-LUCI-TRIO.md | H3-D10 interface story 1 | design sketch for the interface story, not a recoverable implementation. → design sketch — an interface gap list, not a recoverable implementation. |
| 49 | polymath-factory/DIG-LUCI-TRIO.md | H3-W5 DIG bottom line | - Load-bearing? As implementations, no — there is nothing to load. As   the estate's interface story, yes: the → - Load-bearing as implementations: no — there is no code under any   of the three names. The dig's usable outp |
| 50 | polymath-factory/DIG-ELASTIC-RATMAZE.md | H3-D11 recurring shape | Consistency-gated admission + residual ledger is the   estate's recurring shape for "abstraction with an audit → Consistency-gated admission + residual ledger is the shape of the   one recovered pipeline for "abstraction wi |
| 51 | polymath-factory/DIG-ELASTIC-RATMAZE.md | H3-D11 embryonic | hypothesis (consistency across local representations) in embryonic,    degenerate form: the local representati → hypothesis (consistency across local representations) in trivial    instantiation (identity restriction maps o |
| 52 | polymath-factory/DIG-ELASTIC-RATMAZE.md | H3-D11 transferable gift | transferable gift to H3 is not coarsening but its **control law**: → transferable element to H3 is not coarsening but its **control law**: |
| 53 | polymath-factory/ALMANAC.md | H3-D13 ALMANAC preamble | *Stood up 2026-11-29 by operator order. This is the programme's memory: what was actually run, what it did, an → *Stood up 2026-11-29 by operator order. Standing reference of measured runs: what was executed, on what datase |
| 54 | polymath-factory/ALMANAC.md | H3-D13 ALMANAC brochure line | 5. **Failure modes are part of the entry.** A tuner who only knows the    happy path has a brochure, not an al → 5. **Failure modes are part of the entry.** |
| 55 | polymath-factory/ALMANAC.md | H3-D12 ALMANAC replayable proof | **Reach for it when:** you need graph execution whose result is a *replayable proof*, not a sample: same input → **Reach for it when:** you need executions that replay to identical journal digests across backends and thread |
| 56 | polymath-factory/ALMANAC-QUEUE.md | H3-D01/02/03 ALMANAC-QUEUE capsules item | - **Cut / seam / opinion capsules** — QUEUED — design in `WRECK-MERGE-DESIGN.md` Part 3 (cut as merge's dual;  → - **Cut / boundary / opinion components** — QUEUED — design in `WRECK-MERGE-DESIGN.md` Part 3 (cut as merge's  |
| 57 | polymath-factory/ALMANAC-QUEUE.md | H3-D14 ALMANAC-QUEUE favourite | select smallest/fastest under one semantics (the factory's favourite combination; PageRank instance done, gene → select smallest/fastest under one semantics (assistant's pick; one instance run — PageRank instance done, gene |
| 58 | polymath-factory/WAVE-2.md | H3-D16 WAVE-2 title | # WAVE 2 — the last load-up, executed (2026-11-29, Zack's order) → # WAVE 2 — workflow slate (2026-11-29) |
| 59 | testwire/README.md | H2-16 testwire README config language | in, one composed run out, one receipt format. No framework, no plugins, no config language — a runner and an a → in, one composed run out, one receipt format. Configuration is one JSON manifest; no plugin system — a runner  |
| 60 | testwire/RESULTS-2026-11-29.md | H2-17 testwire RESULTS confirmation | systemd ancestry** — direct experimental confirmation that the   exec fault is ancestry-bound (they SIGSEGV/EP → systemd ancestry** — consistent with the ancestry-bound account of   the exec fault; the underlying mechanism  |
| 61 | luci2ota-audit/RATING.md | H4-B1 RATING verdict line | The best-structured single-shot implementation of the Lucidota architecture yet produced in one artifact — rea → A single-artifact implementation of the Lucidota architecture with working cryptography, fail-closed defaults, |
| 62 | luci2ota-audit/RATING.md | H4-B3 RATING textbook HLC | HLC tick/observe textbook; → HLC tick/observe follow the standard algorithm's shape; two defects found later: observe() accepts unbounded f |
| 63 | luci2ota-audit/RATING.md | H4-B2 RATING score core | \| Core kernel (core) \| 8.5/10 \| → \| Core kernel (core) \| IMPLEMENTED; tests read as adversarial and specific — unexecuted in this audit \| |
| 64 | luci2ota-audit/RATING.md | H4-B2 RATING score runtime | \| Runtime engine (runtime) \| 8/10 \| → \| Runtime engine (runtime) \| IMPLEMENTED \| |
| 65 | luci2ota-audit/RATING.md | H4-B2 RATING score layer3 | \| Security layer (layer3) \| 8/10 \| → \| Security layer (layer3) \| IMPLEMENTED \| |
| 66 | luci2ota-audit/RATING.md | H4-B2 RATING score layer2 | \| Ontology/memory (layer2) \| 5/10 \| → \| Ontology/memory (layer2) \| IMPLEMENTED; content defect (F1) \| |
| 67 | luci2ota-audit/RATING.md | H4-B2 RATING score layer4 | \| DocForge (layer4) \| 8/10 \| → \| DocForge (layer4) \| IMPLEMENTED \| |
| 68 | luci2ota-audit/RATING.md | H4-B2 RATING score forge | \| Forge (forge) \| 6/10 \| → \| Forge (forge) \| IMPLEMENTED; scaffolding gap (F4) \| |
| 69 | luci2ota-audit/RATING.md | H4-B2 RATING score bin | \| Binary (bin) \| 5.5/10 \| → \| Binary (bin) \| IMPLEMENTED; composition defects (F2, F5, F6) \| |
| 70 | luci2ota-audit/RATING.md | H4-B2 RATING score tests | \| Tests \| 8/10 \| → \| Tests \| Exist; unexecuted in this audit \| |
| 71 | luci2ota-audit/RATING.md | H4-B2 RATING score docs | \| Docs/README honesty \| 6/10 \| → \| Docs/README honesty \| Read; claims overstated (F4, F6) \| |
| 72 | luci2ota-audit/RATING.md | H4-B2 RATING overall | **Overall: 7/10 — IMPLEMENTED, approaching TEST-VERIFIED.** On the estate → **Overall: IMPLEMENTED on the estate ladder — TEST-VERIFIED is not claimed (tests unexecuted in this audit).** |
| 73 | luci2ota-audit/RATING.md | H4-B2 RATING scorecard header | \| Area \| Score \| Basis \| → \| Area \| State \| Basis \| |
| 74 | polymath-factory/DONTO-AUDIT.md | H4-A5 DONTO title | # DONTO-AUDIT — source audit of the verified contemporary competitor → # DONTO-AUDIT — paper-and-site audit of Donto (substrate source inaccessible at audit date) |
| 75 | polymath-factory/DONTO-AUDIT.md | H4-A6 DONTO §4 grade | **Grade: PROVEN as the paper's implemented, measured contribution at the recall level [PAPER + peripheral CODE → **Grade: DESCRIBED AND REPORTED-MEASURED in [PAPER]; implementation NOT-IN-SOURCE. Recall figures are the auth |
| 76 | polymath-factory/DONTO-AUDIT.md | H4-A8 DONTO E3 estate side | \| E3 \| **Governed merge selection as shipped code** — a deterministic merge authority that decides claims (A → \| E3 \| **Governed merge selection exists as shipped code in Wreck's own domain (wreck-governor)**; no equiva |
| 77 | polymath-factory/DONTO-AUDIT.md | H4-A8 DONTO E3 structurally cannot | The estate can take a position Donto structurally cannot: a merge that happened, was decided, and can be audit → Donto declines write-side merges by design (Property 3); whether governed write-side merging is better is a po |
| 78 | polymath-factory/DONTO-AUDIT.md | H4-A7 DONTO net read | honest novelty statement after this audit: the estate's unclaimed ground is not "evidence-first paraconsistent → difference observed between these two systems: Donto's paper describes evidence-anchored, bitemporal storage t |
| 79 | polymath-factory/DONTO-AUDIT.md | H4-A9 DONTO largest | raise. Closes asymmetry D1, the estate's largest. (Paper Def. 4, Prop. 1.) → raise. Addresses D1; ranked first in this list, not measured against the other gaps. (Paper Def. 4, Prop. 1.) |
| 80 | polymath-factory/DONTO-AUDIT.md | H4-A9 DONTO design jewel | inference). The single most transferable design jewel in the paper — → inference). Ranked first here because it is small, self-contained, and applies to reconciliation output the es |
| 81 | luci2ota-audit/competition/DIFF-3WAY.md | H4-B5 DIFF disease heading | ## 2. Disease table — shared failure classes, proven instances → ## 2. Shared failure classes — proven instances |
| 82 | luci2ota-audit/competition/DIFF-3WAY.md | H4-B8 DIFF code economy | lines (IH). Luci2ota's core primitives audit at 8.5/10 in both    independent audits (FC ratings convergence). → lines (IH). Luci2ota's core primitives were the strongest part in    both audits. Smaller code is cheaper to r |
| 83 | luci2ota-audit/competition/DIFF-3WAY.md | H4-B2 DIFF architecture row | \| **Overall (architecture, if realized)** \| 8.5 \| 8.5 \| **9.5** — the thesis both audits scored highest; i → \| **Overall (architecture, if realized)** \| Not scored \| Not scored \| Not scored: unrealized designs don't |
| 84 | luci2ota-audit/competition/DIFF-3WAY.md | H4-B5/B6/B7 DIFF reading of table | **Reading of the table.** AIagentOS and Intendant are within noise of each other overall and win on opposite s → **Reading of the table.** AIagentOS (8.0) and Intendant (7.9) score effectively tied under this report's judge |
| 85 | luci2ota-audit/competition/SMOKE-PLAN.md | H4-B10 SMOKE P1 heading | ## P1 — Differentiation plays (where both competitors are proven weak) → ## P1 — Proposed differences, with the competitor evidence for each |
| 86 | luci2ota-audit/competition/SMOKE-PLAN.md | H4-B9 SMOKE thesis strongest | Luci2ota's path to beating both is not more architecture — the thesis (evidence-first, ternary, one canonical  → Luci2ota's path to beating both is not more architecture — its design states properties (evidence-first, terna |
| 87 | luci2ota-audit/competition/SMOKE-PLAN.md | H4-B9 SMOKE closing line | and then prove the result on identical workloads. Do that, and Luci2ota is the only one of the three whose cla → and then prove the result on identical workloads. Whether the result withstands red-teaming is what the fix-an |
| 88 | luci2ota-audit/competition/INT-HARVEST.md | H4-B11 INT-HARVEST formula | Score = (weighted findings closed × confidence) / integration cost (cost 1 = days, 5 = a programme). "Findings → Ranking is by judgement: (e) first because it is small (days) and closes M5 directly; (b) next; (a) closes the |
| 89 | luci2ota-audit/competition/INT-HARVEST.md | H4-B11 INT-HARVEST absolute yield | Read the table with its dual: by **absolute yield** the order inverts at the top — (a) closes the most structu → By findings closed, the order inverts at the top — (a) closes the most structural findings; (e) is the smalles |
| 90 | luci2ota-audit/VERIFIER.md | H4-B12 VERIFIER acceptance heading | ## Acceptance by construction — every test, and why it must pass → ## Expected test outcomes (not run in this lane) — every test, and the outcome the spec predicts |
| 91 | luci2ota-audit/FIX-RUNTIME.md | H4-B13 FIX-RUNTIME verified by construction | Acceptance was verified by construction: every probe and every one of the runtime's 12 own tests was hand-trac → Checked by hand-trace only — not compiled or run in this lane; execution is main chat's systemd step: every pr |
| 92 | luci2ota-audit/FIX-M5.md | H4-B13 FIX-M5 verified by construction | Status: IMPLEMENTED in the audit copy, verified by construction (hand-traced against every probe and test that → Status: IMPLEMENTED in the audit copy. Checked by hand-trace only — not compiled or run in this lane; executio |
| 93 | luci2ota-audit/REDTEAM-ROUND2.md | H4-B14 REDTEAM-ROUND2 thesis | Defences verified and pinned: 8 across all five targets. The pattern of this round matches round 1's thesis at → Defences verified and pinned: 8 across all five targets. This round's findings, grouped: validation coverage ( |

## 2. Changes — WRECK-MERGE-DESIGN.md pass (hog-3)

Targeted edits (each match-verified, count 1):

| Hog | Before → After |
|---|---|
| D3-04 | "A seam is not metadata about the graph — it is a journal citizen of the same standing as a decision record." → "BoundaryRecord is a journal record type, written on every cut and completed on every rejoin, like DecisionRecord." |
| D3-05 + task 2(a) | "**A seam with a real Δ is a BOTH awaiting governance**: two contexts hold evidence-backed, incompatible values…" → "**If the two sides' boundary values differ at rejoin, the BoundaryRecord is marked Finding and neither side's value is modified. Whether the difference is a contradiction (Belnap–Dunn BOTH) is decided only after the context-equivalence check in Addendum 1; differing time, scope, or abstraction level records CONTEXT-DIVERGENT instead.**" (per WRECK-MERGE-ADDENDUM-1: context equivalence first; Δ alone is never automatically Both) |
| D3-06 | "The Subtle Knife corpus is exactly the stack of superseded incumbents." → "The proposal/decision log is exactly the stack of superseded incumbents." |
| D3-06 | "Subtle Knife corpus is proposals + decisions, kept whole" → "proposal/decision log is proposals + decisions, kept whole" |
| D3-06 | "T6 REJECTION-CORPUS" → "T6 REJECTION-LOG-COMPLETE"; "(The Subtle Knife property, tested as a property.)" → "(Log completeness, tested as a property.)" |
| D3-07 | "…falls out of the journal for free." → "correction history would be recorded once proposals and decisions are journal event kinds (scoped in §2.6); the spike does not have them (its limit #5)." |
| D3-09 | "its partial heirs are" → "its partial functional analogues are" |
| D3-15 | "This is the border crossing; it is not sloppy." → "This check is exact." |
| D3-15 | "stays as the referee" → "stays as the differential oracle" |
| D3-02 | "**The capsule** (cf. the rediscovered luci-cell…)" → "**The detached subgraph export** (cf. …)"; struct `Capsule {` → `Component {` |
| D3-01 | "T12 SLOPPY-BOUND. A sloppy recompute…" → "T12 APPROX-BOUND. An approximate-tier recompute…"; "(sloppy is approximate, never nondeterministic)" → "(it is approximate, never nondeterministic)" |
| D3-01 | §4 decision 5: "**Sloppy placement.** May a capsule ever run sloppily *in place*" → "**Approximate-tier placement.** May a component ever run in the approximate tier *in place*" |
| — | "Sloppiness is a property of capsules" (§3.5 item 4) → "Approximation is a property of components"; "(the seam's `at_cut` boundary)" → "(its `at_cut` boundary values)" |

Counted global renames in the same file (hog-3 D3-01/02/03; residual count after pass: 0 for sloppy/Sloppy/capsule/Capsule/seam/Seam/"Subtle Knife corpus"):

| Term | Replacement | Occurrences |
|---|---|---|
| SeamRecord | BoundaryRecord | 8 |
| SEAMS (headings/title) | BOUNDARIES | 2 |
| seams | boundaries | 3 |
| Seam / seam | Boundary / boundary | 1 / 10 |
| capsules / capsule (incl. capsule_id → component_id) | components / component | 4 / 26 |
| sloppy tier | approximate tier | 6 |
| sloppy policy | approximate-tier policy | 3 |
| Sloppy recompute; sloppy outputs cap; No sloppy recompute; Every sloppy output; A sloppy result; the sloppy bounds; the sloppy origin; A sloppy component output | approximate-tier forms | 1 each |

Resulting headings now read: "# PART 3 — CUT, BOUNDARIES, OPINIONS (the approximate tier)", "## 3.2 BOUNDARIES as first-class journal objects", "## 3.4 The approximate tier's semantics".

Also in this batch: ALMANAC-QUEUE item "Cut / seam / opinion capsules" → "Cut / boundary / opinion components" (hog-3 D3-01/02/03), and SPIKE-SELFCORRECT limit 5 deflated per D3-04 (batch table, rows 42–43).

### 2.1 Append-only errata — PRIOR-ART-VERIFY.md (task rule 2(d); hog-4 A1–A4)

Original text NOT rewritten. A dated errata block (2026-11-29) was appended correcting, on DONTO-AUDIT's direct-check evidence: (1) the §1 repo grade — accessibility DISPROVEN at audit date, historical openness UNKNOWN, original evidence was search-index-only; (2) the "straight answer" premise "it has public source" — withdrawn; "competitor" unmeasured; (3) the 39,570,770 statement count — PROVEN → REPORTED (author-reported only, not independently reproducible); (4) the bottom line — "every named *paper* exists"; Donto's system/deployment/policy/Lean layers are author-attested only.

### 2.2 Correctness fixes riding along (task rule 2)

- (a) WRECK-MERGE §3.3 seam=BOTH — rewritten per Addendum 1 (see §2 table, D3-05 row).
- (b) ROUND-ORL1-2 fsync aside — replaced with the operator's correction: ">60 s on this box; the time was not broken down by phase, so no cause is assigned" (batch row 19; the ROUND-ORL1-1 §2(a) heading and conclusion were deflated the same way, hog-2 #5).
- (c) GRAPHAPP-HARDEN title — narrowed to "P1–P5 addressed (P2c and two contract hazards open — see Findings NOT closed), P6 verified at zero drops" (batch row 39); §P4's "unconditional" deflated to the `on_dropped` contract in the same pass (rows 40–41), so the headline's scope now matches the residue section: P2c and the P4/P4b probe results remain CONFIRMED-by-design.
- (d) Donto chain — errata block, §2.1 above. DONTO-AUDIT's own title/§4/§8.2/§8.3/§9 were corrected in place (batch rows 74–80).

### 2.3 Task rule 3 — the "class" deflations

- CLASS-TRUST-ANCHOR.md title → "Two verifier defects — artifact-supplied verification key; empty-evidence pass. 3 instances audited: 2 with both, 1 with one"; bottom line replaced with the two-defect description and the audit bound ("No other estate verifiers were audited for either defect"); §Reference-implementations heading and crown deflated (batch rows 22–25). The body's instance lists are unchanged.
- PROPAGATE-PATTERNS-1.md bottom line: "it was a *class*…" → "The same defect existed in one other file among the 12 sites audited: dispatch-fabric's `DurableEffectLog`, the production original that ORL1's `EffectStateLog` mirrors (2 instances among 12 sites audited)" (batch row 30).

## 3. Verdicts NOT applied, with reasons

| Verdict | Reason |
|---|---|
| Hog-2 #15 — REDTEAM-WAVE2 §4 "cleanest work of the night" DEFLATE; §1.5 "scaffolding wearing a proof" RENAME; §Mandate line | BLOCKED-SIGNED: `REDTEAM-WAVE2.md.sig` sidecar signature exists; rule 4 forbids editing signed files. |
| Hog-1 F16 — DIFF-PAGERANK opening line RENAME | BLOCKED-SIGNED: `DIFF-PAGERANK.md.sig` exists. |
| Hog-4 B2 (FINDINGS-CONSOLIDATED part) and B4 — "Ratings convergence" heading + text; "(9.5)"/"(8.5)" in the consolidated register | BLOCKED-SIGNED: `FINDINGS-CONSOLIDATED.md.sig` exists. (B2 was applied to RATING.md and DIFF-3WAY.md, which are unsigned.) |
| Hog-3 D3-17 — SHEAF-H1-PROTOCOL heading + kill-criterion wording | NOT APPLIED — frozen pre-registration: the protocol's sha256 is recorded in SHEAF-H1-RESULTS.md; editing the text would invalidate the recorded hash that makes the protocol a pre-registration. Treated as signature-equivalent. The two phrases are minor (the hog itself graded the file the cleanest in the set). |
| Hog-2 #7 vs Hog-4 C1 — CENSUS Organeyes cross-check line (CONFLICT) | Both hogs sustained DEFLATE with different replacement text. The more deflating verdict wins: hog-4's form applied ("paste claims 164/164 passing; census counts 164 #[test] fns… Pass/fail not established by counting"), with hog-2's "(run later: ROUND-ORGANEYES-1)" pointer retained. Hog-2's form was applied to the Oneshot and Clarify Gate lines, which hog-4 did not separately rewrite. |
| Hog-4 B2 — DIFF-3WAY per-dimension score cells (8.5, 7.5, 9.2, …) | PARTIAL: the counterfactual "architecture, if realized" row and the §3 "8.5/10" citation were deflated; the per-dimension judgement decimals remain. Reason: hog-4's own B6 replacement retains the implementation overall scores (8.0/7.9), so the hog's demand was not consistently "remove all decimals"; removing every cell would restructure the table beyond a minimal edit. Flagged for an operator decision if full removal is wanted. |
| Hog-4 B11 — INT-HARVEST table Score column (1.43, 1.14, …) | PARTIAL: the formula and the "absolute yield / rounding error" text were replaced with the hog's judgement framing, which now explicitly labels the retained numbers as the author's estimates, not measurements. The cells themselves were not deleted (minimal-edit rule). |
| Hog-1 F6 vs task rule 1 (BUILD-REPORT counts) | RESOLVED, no conflict: header now carries the build-time counts dated as such AND the recomputed current counts (4,075 source lines, 2,296 test lines, 45 test functions, measured from the tree 2026-11-29). The stale "**Status: all 12 tests pass**" line was likewise dated "at build time". |
| "Acceptance by construction" headings in FIX-CUSTODY-FOLLOWON.md, FIX-F11.md, FIX-S2.md; "verified by construction" in FIX-IDENTITY.md | NOT APPLIED — not in the sustained verdicts. Hog-4 named only VERIFIER.md (B12), FIX-RUNTIME.md and FIX-M5.md (B13). FIX-F11's heading already carries the honest parenthetical "(not executed — systemd verification is main chat's)". Listed here so the residue is visible, not silently skipped. |
| "self-asserted-trust" phrasing in DONTO-AUDIT §E4 and EPISTEMIC-AUTHORITY.md | NOT APPLIED — outside hog scope and task rule 3's named locations (CLASS-TRUST-ANCHOR title/heading, PROPAGATE bottom line). In DONTO-AUDIT it is a descriptive reference to the sweep, not the class claim. Residue noted. |
| WRECK-MERGE-ADDENDUM-1 retains "seam"/"seam Δ" terminology | NOT APPLIED — the addendum is the operator-refinement document; hog-3's rename scope was WRECK-MERGE-DESIGN. The design and its addendum now use different words for the boundary record (BoundaryRecord vs "seam"); flagged as a known terminology residue for the operator, not silently harmonized. |
| Hog-3 KEEP condition — add "(downstream reachable set)" gloss at ALMANAC Entry 3's first use of "cone" | NOT APPLIED — the verdict is KEEP, and rule 1 says KEEP verdicts are not touched. Noted for the almanac's next scheduled edit. |

## 4. THE PREVENTION RULES (proposals for the factory charter — not applied to PROGRAMME.md)

Distilled from all four hogs. Each is stated so a report can be checked against it mechanically.

1. **Headline ≤ body.** No title, heading, verdict line, or bottom line may assert more than the weakest section under it. If a section carries a residue, an exception, or an open item, the headline carries it too (or a pointer to it). Check: read only the headlines of a draft; then read only the residues; the two must not contradict.
2. **"Class" only with its instance list attached.** The word *class* (or *pattern*, *systemic*) may be used only when the instances are enumerated in the same section, with the count, the sites audited as denominator, and no shared copying/provenance explanation among the instances. Two occurrences in an original and its mirror are a repeated defect, not a class.
3. **A syscall's presence is a structural fact; its share of wall-clock is a measurement.** Source inspection proves `sync_all` is called once per record. It never proves fsync "limits throughput". Causal performance claims require phase timing (serialization, allocation, hashing, writing, synchronization, recovery timed independently) or the label UNMEASURED.
4. **A verdict line carries the evidence tier of the work beneath it.** A summary sentence must state, in itself, whether its evidence is source-read, executed, mutation-tested, author-reported, or search-index-only. A grade may never be stronger in the summary table than in the body (hedges may not be stripped by synthesis: body hedge → table grade → bottom-line fact is the exact failure chain of the Donto repo error).
5. **Equivalence claims name the fixtures where equivalence was measured.** "Equivalent", "identical", "the same" are permitted only with the fixture set, tolerance, and conditions named in the same sentence or section. Equivalence to a partly unknown system (proprietary, unrecovered, inaccessible) may not be claimed at all; the permitted form is "implements the documented semantics; on points the artifacts cannot determine, the choice is flagged as ours".
6. **Scores are judgements unless a rubric is attached.** Decimal scores require a published rubric, weights, and scorer identity in the same document; otherwise report the ladder state and the evidence for it. Unrealized designs get no numbers. Differences between judgement scores carry no statistical language ("within noise", "converges") unless variance was actually measured.
7. **"Verified" requires execution.** Reading, hand-tracing, and counting test functions are not verification and may not borrow its vocabulary ("verified by construction", "acceptance", "164/164"). The permitted labels: *read and hand-traced, not executed*; *counted, not run*; *executed, N passed*. A count of `#[test]` functions is a count of functions.
8. **One object, one name — and the literature's name wins.** Before coining a term, check the cited literature and the same document for an existing name (interface/boundary, open bigraph component). A design document must let unbuilt things sound unbuilt: no present-tense narration of unbuilt behaviour, no "for free", no proper names for log subsets. The operator's coinages outrank the assistant's; an assistant rename of an operator term is itself a defect.
9. **Direct check before existence claims.** Existence, accessibility, and activity of an external artifact (repo, service, dataset) require a direct fetch/API check recorded in the report — never a search index, never a snippet. If only an index was checked, the grade is UNKNOWN with the method named.
10. **Corrections are append-only errata on signed or frozen records.** When a later audit disproves an earlier report that is signed, hash-frozen, or already relayed, the correction is appended as a dated errata block (or a separate ERRATA file) naming the original grade and the new evidence; the original text is not silently rewritten. (Applied in this pass to PRIOR-ART-VERIFY.md; precedent: REDTEAM-WAVE2-ERRATA.md.)
