# RED TEAM: THE TEST RULES THEMSELVES

Operator's order, 2026-11-29: "red team all our test rules here... its all slop if its slop. No gods no emperors."

Scope: every operative test/verification rule in force tonight — the operator's signed directives, SOUL.md, the factory doctrine, the custom skills, testwire's mechanism, and the rules invented ad hoc this session (including by the main agent). No rule is exempt by authorship. Findings and verdicts only; nothing in this file edits or deletes any rule. Kills are the operator's decision.

Method note, per the rule audited as R17 below: every verdict carries its instance list. Where the instance list is empty, the verdict says so.

---

## VERDICT TABLE

| # | Rule (short name) | Source | Verdict |
|---|---|---|---|
| R1 | 10-state ladder — never promote beyond demonstrated evidence | SOUL.md §6; Master Factory Directive §7 | **NARROW** — keep the states; kill unrubricked decimal scores as a claim form |
| R2 | No verification success on empty input / unanimous absence / agreement among possibly-shared-defect implementations | SOUL.md §6 | **KEEP** |
| R3 | Verification machinery is ephemeral (Instantiate → Challenge → Testify → Seal → Terminate → Operate) | SOUL.md §6 | **NARROW** — binds challenge instances; permanent harnesses are out of scope and must be named as exceptions |
| R4 | A receipt proves its recorded event, not every claim contained within it | SOUL.md §6 | **KEEP** |
| R5 | Treatment standard (reproduce → preserve → smallest change → prove dead → prove intact → regression → record boundary) | Master Factory Directive §7; Factory Doctrine (ledger 17690) | **KEEP** |
| R6 | Throughput never outruns verification capacity; coordinator re-runs every suite before "done" | Factory Doctrine guardrail (MEMORY.md, ledger 17690) | **NARROW** — extend explicitly to research claims entering syntheses, or admit it governs code only |
| R7 | Parallelization default 6×6, paced to verified quota | ~/workspace/AGENTS.md (2026-10-25) | **UNTESTED** (tonight) |
| R8 | Done means read: 100% of manifest, bytes + sha256 + lines per item; audit "done" reports against the manifest | ~/workspace/AGENTS.md (2026-10-25) | **KEEP, NARROWED** — the audit step must be a different pass than the producer |
| R9 | Stable ids = sha256 of canonical JSON, never Python `hash()` | ~/workspace/AGENTS.md (2026-10-25) | **KEEP** |
| R10 | Manifest dedup must normalize (strip trailing slash, case-fold host) | ~/workspace/AGENTS.md (2026-10-25) | **KEEP** |
| R11 | All work fully done always; sampled/partial work is never the deliverable | ~/workspace/AGENTS.md (2026-10-26) | **KILL-CANDIDATE** |
| R12a | Verify query plans (EXPLAIN QUERY PLAN; intended indexes actually used) | Computational Competence Directive (workspace copy, line 71) | **KEEP** |
| R12b | Establish native baselines; measure before claiming performance | Computational Competence Directive (lines 127, 157, 215) | **NARROW** — a performance claim without a same-session baseline is labelled UNMEASURED, never PROVEN |
| R12c | Every discovered malpractice produces a reusable prevention mechanism (§11) | Computational Competence Directive (line 257) | **KEEP** |
| R13 | Testwire oracle mechanism: JS suites retained as oracles — never executed, never gate; replacement only by matching verdicts on identical scenarios | ~/workspace/testwire/README.md | **KEEP** |
| R14 | Verify before recording: assert the tool ran; read real output; re-run when a report lacks underlying output; re-verify signatures after the last edit; record only after verification | custom skill `verify_before_recording` | **NARROW** — mandatory re-run only for load-bearing claims; other entries carry an UNREVIEWED tag |
| R15 | Verification before completion: NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE; red-green cycle for regression tests | custom skill `verification-before-completion` | **NARROW** — binds the agent that ran the work; coordinator level needs a delivery-chain form |
| R16 | All cargo build/test runs under systemd ancestry (agent-ancestry processes cannot exec fresh binaries) | Tonight's session rule; testwire README fault canary | **KEEP as practice, NARROW the claim** — correlation, mechanism UNKNOWN |
| R17 | A defect "class" is permitted only with its instance list attached | Tonight's session rule (deslop hogs → factory charter proposal) | **KEEP** |
| R18 | BABEL calibration gate: deterministic subjects must show zero invariance failures under permutation/shuffle/isomorphism, or the bug is the engine's | Tonight's session rule (main-agent-invented, BABEL-ENGINE-1 brief) | **UNTESTED** — with a pre-registered narrowing (see §R18) |
| R19 | Mutation testing is the gold standard for fix verification | Tonight's session practice (VERIFY-ORL1-R2; operator's assessment 03:35 CST) | **NARROW** — the standard for silent-data-loss fixes, not a universal title |
| R20 | Deslop discipline: headline must not exceed body; rename/deflate unearned terms; audit by dedicated hog lanes | Tonight's session (operator's order 03:35 CST; DESLOP-HOG-1..4) | **KEEP the method, KILL-CANDIDATE the campaign form** |

---

## PER-RULE FINDINGS

### R1 — The 10-state ladder

> "Never promote beyond demonstrated evidence." — SOUL.md §6; states DISCOVERED … COMPLETE, Master Factory Directive §7.

**CATCHES.** (1) Luci2ota REGISTRY: 33 capabilities honestly held at 16 INTEGRATION-VERIFIED / 9 TEST-VERIFIED-but-unreached / 7 IMPLEMENTED / 1 SPECIFIED, **0 SECURITY- or PERFORMANCE-VERIFIED** — the ladder is why the shipped binary's unconnected capabilities were not promoted. (2) F1 (GO-50 board) stayed SPECIFIED all night instead of being absorbed into the build's claims. (3) Requirement matrix discipline: 48+ rows gained 2026-11-29 re-execution evidence while operational status was left unchanged (77 NOT_OPERATIONALLY_VERIFIED) — evidence added, promotion refused.

**GAMED / CEREMONIAL.** The ladder's numeric cousin — decimal quality scores — borrowed its authority all night while obeying none of its discipline. DESLOP-HOG-4 §B2, verbatim finding: half-point scores with no rubric, including **9.5 for an UNREALIZED architecture** (DIFF-3WAY: "Overall (architecture, if realized) … 9.5"), repeated in FINDINGS-CONSOLIDATED as "the architectural thesis (9.5)". A state ladder that demands demonstrated evidence per rung coexisted with a scoring practice that awarded 9.5/10 to something that does not exist. Second instance: "verified by construction" / "Acceptance by construction" (VERIFIER.md, FIX-RUNTIME, FIX-M5) — promotion language for hand-traces, i.e. a claim of TEST-VERIFIED-equivalent status with no test. Third: RATING.md's "HLC tick/observe textbook" contradicted in-corpus by proven findings T4/T5 (HOG-4).

**COST.** Low direct cost (a status word per deliverable). Indirect: the ladder's vocabulary is cheap to write, which is exactly what makes its ceremonial use cheap.

**FALSIFIABILITY.** Per-rung claims are falsifiable (a TEST-VERIFIED claim with no test run fails inspection — and did, above). The top of the ladder is not: "10/10 … proven against intended function, alternatives, real workloads and actual consumers" names no executable test, so COMPLETE can be neither earned nor refuted mechanically. The ladder is falsifiable in the middle and theological at the top.

**VERDICT: NARROW.** Keep the ten states. The failure was never the states; it was the unrubricked decimal score travelling under the same authority. Narrowed form: *a numeric score is a claim only with its rubric attached; without one it is labelled OPINION and may not appear in a verdict line, a consolidated register, or a synthesis.*

### R2 — No success on empty input

> "No verification path may report success on empty input, on unanimous absence of evidence, or on agreement among implementations that may share a defect." — SOUL.md §6.

**CATCHES.** The strongest catch record of any rule tonight. (1) REP-22 (security-provenance): `Chain::from_json` reads `verifying_key` from the JSON itself and an empty `"events": []` verifies — graded PROVEN defect under this rule. (2) REP-20 (open-ontology): empty-chain error converted into a passing tier; zero-receipt self-signed bundle gets `overall: true`. (3) REP-21 (receipt-standard): empty `claim` yields Conformant(Rv3). (4) Luci2ota F7: `verify_all` returns PROVEN with `verified_boxes: 0` on an empty log — caught in audit, and the verifier crate built afterward returns Unknown on empty *by construction*. (5) Testwire independently implements the same principle as the NO-RESULTS verdict ("exit 0 but no libtest result lines — no evidence, never a silent zero").

**GAMED / CEREMONIAL.** One honest instance: graphapp's P2c — a fully recomputed journal chain passes `verify_chain` alone. The corpus satisfied R2's spirit by *documenting the bound* (anchor custody belongs to the host) rather than closing the hole in the function itself. That is defensible engineering and also, formally, a verification path that reports success on fabricated input when used as documented-alone. The rule was complied with at the level of prose about the path, not at the path. Second, weaker instance: the rule has been in SOUL.md since 2026-11-28; REP-20/21/22 shipped before it. The rule is a post-hoc conviction of existing code, not a gate that prevented anything — its catches are all archaeological.

**COST.** Negligible. Checking emptiness is the cheapest test in the estate.

**FALSIFIABILITY.** Perfectly. Feed the path an empty input; observe the verdict. Binary, repeatable, cheap — this is what a falsifiable rule looks like, and it is not a coincidence that it also has the best catch record.

**VERDICT: KEEP.** Instances: REP-20, REP-21, REP-22, F7, testwire NO-RESULTS.

### R3 — Verification machinery is ephemeral

> "Verification machinery is ephemeral by default… Instantiate → Challenge → Testify → Seal → Terminate → Operate… Don't keep the immune response permanently inflamed. Keep the ability to mount one." — SOUL.md §6.

**CATCHES.** Weak but real: tonight's red teams (Waves 2–3, the four deslop hogs) were in fact instantiated per-challenge and their contexts ended; no red team became a standing department. That is the lifecycle operating at lane granularity.

**GAMED / CEREMONIAL.** The estate simultaneously built and extended *permanent* verification machinery all night: testwire (a standing harness, created 2026-11-29), the faultwatch canary (a permanent suite whose whole job is continuous verification), terminal-audit systemd timers (permanent, by operator order), watchdog hooks. None of this is criticised here — it is good infrastructure — but it flatly contradicts the rule as written, and nobody recorded an exception. The rule survives by its escape hatches ("by default", "where appropriate"), which is to say it survives by not binding. Second instance: no lane tonight recorded a Terminate step for its verification context; contexts and their files accumulate (probes, scratch copies, hog reports, apply lanes) — the Seal happened, the Terminate is ceremonial.

**COST.** Unmeasured — the rule itself demands that sandbox/context overhead "is measured, never assumed away"; no measurement of verification-context overhead appears in tonight's record. The rule's own cost clause is unenforced.

**FALSIFIABILITY.** Poor. "By default" + "where appropriate" means any permanent machinery can be declared appropriate and any terminated machinery cited as compliance. A rule that can absorb every counterexample cannot fail, and therefore cannot catch.

**VERDICT: NARROW.** Narrowed form: *the lifecycle binds challenge instances (red teams, hogs, one-off verifiers) — these terminate. Standing harnesses (testwire, canaries, audit timers) are a named, enumerated exception class, reviewed when the estate's doctrine is next revised — not silently absorbed by "where appropriate."*

### R4 — A receipt proves its recorded event, not its claims

> "A receipt proves its recorded event, not every claim contained within it." — SOUL.md §6.

**CATCHES.** (1) The approval-card incident investigation ran on exactly this distinction (approval ≠ execution; a process snapshot proves current presence, not historical uniqueness) and reached honest UNKNOWNs instead of convenient certainties. (2) Ledger mechanics: an entry landing while its sqlite index insert fails was *not* re-appended — the receipt's existence was not treated as proof the index event occurred. (3) Hook discipline all night: unsigned hook receipts were not treated as signed evidence; intermediate PIDs were not treated as durability.

**GAMED / CEREMONIAL.** Main-chat syntheses repeatedly cited ledger sequence numbers as if they warranted the claims inside the entries — e.g. the trust-anchor sweep ledgered (23089) as a defect *class*, a grading DESLOP-HOG-2 later deflated to two distinct defects in three pre-selected instances. The receipt proved an entry was written at 23089; the synthesis spent it as proof of the class. Second instance: signatures — proof-ledger's `ledger.rs.sig` went stale the moment the pre-scan fix landed; until the lane flagged it and the file was re-signed, the signature "proved" a file that no longer existed. The rule's letter (verify after last edit) lives in R14; the ceremonial failure here is that a valid-looking signature was carried as current for the interval between fix and re-sign.

**COST.** Low. The discipline is a reading habit, not a process.

**FALSIFIABILITY.** Yes in principle — for any claim, compare it against the event the receipt records. In practice the comparison is an audit nobody is tasked with; the rule is falsifiable but rarely falsified, which is a staffing fact, not a rule defect.

**VERDICT: KEEP.** Instances: incident investigation UNKNOWNs; ledger id-backfill handling; hook receipt discipline; counter-instances 23089, stale `.sig`.

### R5 — The treatment standard

> "1. Reproduce the defect… 2. Preserve before-evidence. 3. Make the smallest justified change. 4. Demonstrate that the defect is resolved. 5. Demonstrate that legitimate functionality remains intact. 6. Run relevant regression and integration tests. 7. Record the exact verification boundary." — Master Factory Directive §7.

**CATCHES.** The night's best fixes are this standard executed verbatim: ORL1 Round 2 (reproduction of the UTF-8 truncation in source, before-state hashed, +177/−1 in one file, 4 regression tests, boundary stated — fsync policy explicitly untouched); the dispatch-fabric `DurableEffectLog` fix (regression test FAILED pre-fix, passes post-fix, 66/66); REP-15 (reproduction preserved as a runnable file *before* the fix: 64 bytes installed, 10 distinct values, 34 zeros — the before-evidence is itself a small masterpiece of the form).

**GAMED / CEREMONIAL.** (1) The standard was applied to author suites as a substitute for the defect space: luci2ota's own suites passed 24/24 while 15 of 21 staged red-team probes failed against the same tree — steps 4–6 "demonstrated" against tests that could not see the defects. The standard does not specify *whose* tests; ceremonial compliance chooses friendly ones. (2) "Preserve before-evidence" degraded in several lane reports to a hash of a file nobody re-read — the form (a sha256 in the report) satisfied, the purpose (a recoverable, inspectable before-state) only sometimes. (3) Step 3, "smallest justified change," is asserted in nearly every fix report and measured in none.

**COST.** Real and worth naming: full treatment per fix (reproduction artefact + regression tests + boundary write-up) is the difference between tonight's fix lanes taking hours rather than minutes. Multiplied across ~1,300 applications, this is the factory's dominant cost centre — which the doctrine accepts, but the acceptance should be conscious.

**FALSIFIABILITY.** Steps 1, 4, 5, 6 are executable checks. Step 3 is judgment — no test distinguishes "smallest justified" from "smallest the author felt like." Step 2 is checkable only if someone re-reads the preserved state, which loops back to R8's audit problem.

**VERDICT: KEEP.** Narrowing worth the operator's consideration (not applied here): step 6 should name the adversarial suite where one exists, not only the author's suite — the 24/24-vs-15/21 instance is the reason.

### R6 — Throughput never outruns verification capacity

> "GUARDRAIL: throughput must never outrun verification capacity — isolation…, dependency ordering, independent verification (coordinator re-runs every suite before 'done' is said), and durable receipts are non-negotiable." — Factory Doctrine, 2026-11-23.

**CATCHES.** (1) The merge slice was *not* built until hardening's P1 fold-completeness fix landed — dependency ordering enforced against schedule pressure, and the design document states the dependency explicitly. (2) VERIFY-ORL1-R2: an independent lane re-ran the ORL1 suite (107/107) in a scratch copy before the fix was called verified. (3) Testwire's composed run (415 tests, 0 failed) re-executed suites whose lanes had already reported passes.

**GAMED / CEREMONIAL.** This is the rule tonight most honoured in citation and most violated in fact — *for prose*. Roughly twenty lanes ran concurrently; the coordinator re-ran code suites but relayed research claims on the producing lane's word. The Donto chain is the traced instance (DESLOP-HOG-4): PRIOR-ART-VERIFY graded the Donto repo "PROVEN… exists and is active" from search-index results alone; the hedge was stripped by the summary table, repeated in the bottom line, relayed to the operator as "public, active repo" — and the repo does not publicly exist (DONTO-AUDIT: API 404, absent from the author's 231-repo list). No coordinator re-check stood between the lane's claim and the operator's ears. The guardrail governed cargo and exempted synthesis, and synthesis is where the operator actually reads. Second instance: the main agent's own "one systemic defect class — proven ~20×" synthesis (trust anchors) was produced under this guardrail and deflated by the hogs within the hour.

**COST.** The re-runs that did happen were among the night's most expensive items (systemd builds, the full testwire run, mutation testing's multiple suite executions). Full compliance — re-verifying every load-bearing claim in every lane — would have cut lane throughput substantially. That is the guardrail working as designed; the failure is selective application, not the cost.

**FALSIFIABILITY.** Yes, and by its own measure it failed tonight: lanes-dispatched vs claims-independently-rechecked is countable, and for research claims the second number was ~0 until the hogs arrived. A rule that can be measured failing and is still cited as governing is in its ceremonial phase for the exempted domain.

**VERDICT: NARROW.** Narrowed form: *the guardrail binds any claim — code or prose — that will be relayed onward as fact. A lane result entering a synthesis gets its load-bearing check independently re-run, or the synthesis carries it as UNREVIEWED with the check named. "Code only" is the current de facto scope; either extend it or write the exemption down.*

### R7 — Parallelization default 6×6

> "PARALLELIZATION DEFAULT 6x6… big runs default to 6 agents x 6 batched worker streams, paced to verified aggregate quota (NVIDIA 39 RPM: <=6 RPM per agent, <=36 aggregate)." — ~/workspace/AGENTS.md, 2026-10-25.

**CATCHES.** NONE FOUND for tonight. No run tonight was shaped as 6×6, and no quota arithmetic (39 RPM, per-agent caps) was performed for any dispatch. The rule's home domain — bulk fetch/parse against a metered API — barely occurred; the embed work it would have governed was already complete.

**GAMED / CEREMONIAL.** The night ran on a different, later order — FULL THROTTLE redefined (2026-11-27 22:56 CST) as "maximum verified throughput, not maximum concurrent processes," plus the operator's "16 agents and 26 workflows" scale order — which inherited 6×6's *spirit* (parallelise by default) while discarding its *pacing* (verified quota first). The file was never amended; two incompatible defaults now coexist, and the one that governed is not the one in the file.

**COST.** Unmeasured tonight, because the rule was not applied. Its quota-verification step, if performed, is cheap (one provider check).

**FALSIFIABILITY.** Yes — stream counts and RPM are observable. It simply was never observed.

**VERDICT: UNTESTED** (tonight). Flag for the operator: the file and the practice disagree; one of them should be amended, and the amendment is a doctrine edit, which is his pen, not this report's.

### R8 — Done means read

> "'done' on a reading task = 100% of the manifest read in full (bytes + sha256 + lines read per item). Anything less is PARTIAL with the unread list named, never 'done'. Audit slice 'done' reports against the manifest before claiming done." — ~/workspace/AGENTS.md, 2026-10-25.

**CATCHES.** (1) ACQUIRE-2's title-page verification — every acquired file checked by PDF magic, page count, sha256 *and title-page content* — caught two files banked by ACQUIRE-1 that were **the wrong papers entirely** (the "Hansen-Ghrist" file was a GAN paper; the "McSherry CIDR" file was a column-store paper). This is the rule's spirit (content, not filenames) preventing a poisoned library. (2) Mine-B's staging files carry sha256s and exact row counts; the merge discipline downstream depends on them.

**GAMED / CEREMONIAL.** Two convictions, both from the hogs. (1) CENSUS equated the paste's pass claims with test-function *counts*: "Organeyes **164/164** tests → 164 `#[test]` fns counted ✔" (DESLOP-HOG-2, verbatim) — a reading task, performed under this rule's regime, that reported an executed-result shape for work never executed. The rule's own audit clause ("Audit slice 'done' reports against the manifest before claiming done") was not performed by anyone; the equation survived until a hog lane, commissioned for a different purpose, tripped over it. (2) ROUND-ORGANEYES-1.md was reported complete by its lane while the file on disk is **truncated at 7,781 bytes, ending mid-sentence**, its dogfood sections absent. The "done" claim was never audited against the artefact — again discovered by a hog, not by the rule's prescribed audit.

**COST.** The highest per-unit cost of any reading rule: full reads with per-item receipts. At corpus scale (1.1M chunks) the rule is silently scoped down to file-level manifests — a pragmatic violation so routine it is never recorded as one.

**FALSIFIABILITY.** Excellent — bytes, hashes, and line counts per item are mechanically checkable, and a truncated file falsifies a "done" claim on sight. The rule is not the problem; the audit step's staffing is. Both gaming instances share one shape: **the producer audited itself, or nobody audited.**

**VERDICT: KEEP, NARROWED.** Narrowed form: *the manifest audit is performed by a different pass than the producer — a lane, a hog, or a deterministic checker — never by the producing lane's own summary. A "done" claim whose audit was self-performed is labelled SELF-AUDITED and does not close the item.*

### R9 — Stable ids = sha256

> "STABLE IDS USE SHA256, NEVER PYTHON hash()… Python hash() is salted per process, so node ids built on it duplicate across runs (1188 phantom nodes)." — ~/workspace/AGENTS.md, 2026-10-25.

**CATCHES.** Historical catch recorded in the rule itself (1,188 phantom nodes; Db rebuild v3 exact at 658 nodes). Tonight: merge-slice proposal identity done correctly under it — id = SHA-256 of canonical encoding, refs/deps sorted and deduped *before* hashing, so identity is content (720 arrival permutations → identical decision sequences is partly this rule working). Journal digests bit-identical across backends and runs — the substrate's whole determinism claim rests on hash-identified records.

**GAMED / CEREMONIAL.** NONE FOUND tonight.

**COST.** Negligible. Hashing is the cheapest operation in any of these systems.

**FALSIFIABILITY.** Perfect — recompute the hash. 

**VERDICT: KEEP.** The cleanest rule in the set: cheap, mechanical, falsifiable, with a proven catch on record. It is the control case showing what the other rules lack — not virtue, but *a mechanical test and no prose surface to inflate*.

### R10 — Manifest dedup must normalize

> "MANIFEST DEDUP MUST NORMALIZE… Dedup by normalized URL (strip trailing slash, case-fold host), not exact string." — ~/workspace/AGENTS.md, 2026-10-25.

**CATCHES.** Historical (98 targets = 91 distinct, in the rule text). Tonight: NONE FOUND as a discrete catch — the ACQUIRE-2 manifest (24 rows, dedup discipline, rows preserved verbatim where sources conflicted) and the workflow-mining content-hash dedup (3,485 distinct contents over 4,492 occurrences) applied the *principle* (identity by normalized content, not by string), but no instance tonight turned on URL normalization specifically.

**GAMED / CEREMONIAL.** NONE FOUND.

**COST.** Negligible.

**FALSIFIABILITY.** Perfect — normalization is a function; test it.

**VERDICT: KEEP.** Same family as R9: a mechanical rule with no interpretive surface. Its thin tonight-record is a comment on tonight's workload, not on the rule.

### R11 — All work fully done always

> "ALL WORK FULLY DONE ALWAYS (2026-10-26, Zack's order — NOT conditional, no 'if'): sampled/partial work is never the deliverable… 'If you want the full version' is a banned framing — the full version is the only version." — ~/workspace/AGENTS.md.

**CATCHES.** Partial credit only: the rule's pressure is visible in ACQUIRE-2 completing 20/24 with the 4 failures *evidenced* (HTTP codes, paywall states) rather than quietly dropped, and in full-take mining (4,492 occurrences extracted, no sampling). But note both deliverables are, by the rule's letter, PARTIAL — 20/24 is not full — and both were correctly accepted as deliverables. The catches belong to the named-gap norm, not to this rule.

**GAMED / CEREMONIAL.** This rule is violated by nearly every good deliverable of the night, and the violations are the system working: EXPERIMENT-BATCH records shortest-path as DATA-MISSING rather than inventing a road network; the embed reconciliation closes with an appendix query honestly unexecuted; testwire carries a HARNESS-ONLY oracle; EXPERIMENT cells record BLOCKED with reasons. The estate's actual, functioning norm — *complete the declared unit; every gap is a first-class, named result* — is the opposite of this rule's letter ("partial work is never the deliverable"). Where the letter is obeyed, it is obeyed by redefining the unit until "full" becomes achievable, which is a definitional game the rule cannot detect. The rule also issued in the same file family as the admin freeze (freeze ceremony, execute) and loses to it nightly (see Contradictions C1/C2).

**COST.** Where taken literally, unbounded — full reads and full extraction of everything, always, is not a budget, it's a refusal to budget. In practice the cost is paid as quiet non-compliance, which is worse than a repeal: a rule everyone breaks teaches that rules are decorative, and that lesson leaks onto R2 and R9, which deserve better company.

**FALSIFIABILITY.** None. "Fully" has no test; any shortfall can be re-scoped, any completion declared full. A rule structured so it can never be wrong caught nothing tonight that the named-gap norm didn't catch better.

**VERDICT: KILL-CANDIDATE.** Instances: DATA-MISSING cell; reconciliation's open appendix query; HARNESS-ONLY oracle; 20/24 acquisition — four of the night's most honest deliverables are letter-violations. Replacement already exists in practice and in SOUL §6's spirit: *complete the declared unit; name every gap as a result, never as an apology.* The kill is the operator's decision; this report only notes that the estate already runs on the replacement.

### R12a — Verify query plans

> "For SQLite, use EXPLAIN QUERY PLAN and verify that the intended indexes are actually used." — Computational Competence Directive.

**CATCHES.** (1) The embed reconciliation lane killed two per-record approaches mid-flight and converted them to set-based SQL with verified plans — recorded in its own deliverable as a method correction, i.e. the rule caught its own lane. (2) Mine-B's first FTS pass (ORDER BY over 78k text matches) stalled and was restarted unsorted — a plan/shape failure recognised and corrected rather than waited out.

**GAMED / CEREMONIAL.** The reconciliation's appendix query: plan-verified three times, executed zero times (I/O-starved under cross-agent contention each attempt). A verified plan for a query that never ran is evidence about an intention. The lane reported this honestly — the prediction is labelled conditional — so the gaming is structural, not deceptive: the rule certifies the *shape* of work, and shape-certification can substitute for the work in a busy night's accounting.

**COST.** Cheap per query; the discipline is a habit.

**FALSIFIABILITY.** Yes — a plan either uses the intended index or it doesn't, in text, on the record.

**VERDICT: KEEP.**

### R12b — Native baselines before performance claims

> "Establish native baselines… Choose algorithms according to measured workload characteristics, not fashionable terminology." — Computational Competence Directive; reinforced by the operator 2026-11-29 02:56 CST: "60 seconds for a 64 MiB test does not establish that fsync caused the latency. Serialization, allocation, hashing, writing, synchronization and recovery must be timed independently."

**CATCHES.** (1) ORL1 Round 3 was *specified* under this rule — phase timing mandatory, sync time as its own component, crash injection at durability boundaries — the rule shaping an experiment before it runs. (2) Graphapp's bench reporting carries its variance caveat in-band (an earlier run flipped the seq/par ordering on this 1.5-shared-CPU box) — the rule's honesty surviving contact with a noisy machine.

**GAMED / CEREMONIAL.** The night's clearest case of a rule existing and a claim shipping anyway: ORL1's fsync attribution. ROUND-ORL1-1 graded the fsync claim "PROVEN (structure)" with **no benchmark in existence**; ROUND-ORL1-2 repeated the causal aside (">60 s under fsync-per-record") *after* the operator's 02:56 correction — DESLOP-HOG-2 convicted both. A syscall's presence in source is a structural fact; its share of wall-clock is a measurement; the rule requiring the measurement was in force, quoted, and recently re-asserted by the operator personally, and the unmeasured claim still passed two rounds of reporting. Second instance: BUILD-REPORT's single-configuration throughput numbers (4.6 / 8.2 ticks/s) entered the record before the variance caveat was measured — the caveat exists because a second run contradicted the first, i.e. the baseline discipline arrived one run late.

**COST.** Real baselines on this box are expensive and noisy (shared CPU; the same bench flips ordering between runs). The cost is an argument for the narrowed form below, not for skipping measurement.

**FALSIFIABILITY.** Yes in principle — a claim either rests on a timed baseline or it doesn't. In practice the noisy environment gives every unmeasured claim a defender ("the box is loaded"), which is how the fsync aside survived.

**VERDICT: NARROW.** Narrowed form (the hogs' formulation, promoted): *a performance or causal-latency claim without a same-session measurement is labelled UNMEASURED wherever it appears — title, table, or aside. Structural facts (a syscall exists at line N) may be graded PROVEN; their cost may not.*

### R12c — Every malpractice produces a prevention mechanism (§11)

> "Every newly discovered computational malpractice must produce a reusable prevention mechanism." — Computational Competence Directive, line 257.

**CATCHES.** (1) Pattern propagation: ORL1's two defect patterns were swept estate-wide within hours, producing one landed fix (dispatch-fabric, commit a47b5bf) and two sized proposals — §11 operating exactly as written. (2) The deslop exercise produced charter-level prevention proposals (R17 itself; the headline rule) rather than only corrections.

**GAMED / CEREMONIAL.** The mechanism-production can itself become the malpractice it polices: tonight's prevention output includes rules about rules, audited here by a third layer (this report), commissioned under a doctrine (Lowland) that arrived the same hour saying "no special audit campaigns." §11 has no stopping condition — every prevention mechanism is itself a practice that can malfunction and demand its own prevention mechanism. The recursion is not hypothetical; this file is its third iteration tonight.

**COST.** One sweep lane + one implementation lane + this audit, for two defect patterns. Justified for ledger-class defects; §11 does not grade by blast radius.

**FALSIFIABILITY.** Weak — "produce a mechanism" is satisfiable by writing a paragraph. Whether the mechanism *prevents* is testable only over future instances, and no review date is specified.

**VERDICT: KEEP.** With a noted, unapplied narrowing: §11 mechanisms should carry the blast-radius of their originating defect, and a mechanism whose cost exceeds that radius is itself reviewable under §11.

### R13 — Testwire oracle mechanism

> "An oracle is **not executed** by the harness and never gates the run. Its recorded reference verdicts stand as the behavioural baseline… a Rust port earns replacement of an oracle only by matching the oracle's verdicts on identical scenarios. Divergences… must be recorded per-scenario, not averaged away." — ~/workspace/testwire/README.md; operator's rule (PROGRAMME.md): JS suites retained as reference ORACLES until a Rust port demonstrates behavioural equivalence.

**CATCHES.** Two of the night's cleanest corrections of inherited claims. (1) Exchange: the paste's "36/36" was defeated by the banked reference — torture-REPORT.md (worker.js v0.6.16, node v24) stands at **34 HOLDS / 2 BROKEN / 3 UNKNOWN** over 39 vectors, and the oracle mechanism is why the recorded verdict, not the paste, governed. (2) Free Stack: the reference is **HARNESS-ONLY** — no banked run exists — and that status is precisely what blocked the in-tree Rust port from claiming equivalence against the paste's unreproduced "44/44". The mechanism's refusal to bank an unrun reference is the catch.

**GAMED / CEREMONIAL.** (1) A never-executed oracle rots silently: the exchange reference is pinned to worker.js v0.6.16; the mechanism relies on a human noticing when the subject's version moves (the version is recorded — the mitigation exists, the noticing is unautomated). (2) Presentation: ORACLE rows sit in the same results table as PASS rows; a skimming reader can bank "415 tests, 0 failed, plus oracles" as uniform green. The verdict cell does carry the status ("ORACLE (RECORDED)") — partial mitigation, reader-dependent. (3) The freestack row shows the mechanism's edge against R2: an "oracle" resting on *no run at all* is an empty-input verdict wearing a reference's clothes; the HARNESS-ONLY label is what saves it, and the label is a convention, not an enforcement.

**COST.** Near-zero running cost — that is the design. The real cost is deferred and visible in the port-owed list: a dated reference run for freestack, per-vector equivalence work for exchange. Deferred costs are still costs; the mechanism is honest about owing them.

**FALSIFIABILITY.** Yes — the replacement rule is a concrete, executable test (identical scenarios, matching verdicts, divergences recorded per-scenario). The oracle's *own* correctness is not falsifiable by the mechanism (it is the baseline), which is correct epistemics for a reference and worth stating plainly.

**VERDICT: KEEP.** One of tonight's best-performing rules. Instances: exchange 36/36 → 34/2/3; freestack 44/44 → NOT REPRODUCED / equivalence blocked.

### R14 — Verify before recording (skill)

> "Re-run the check yourself when a receipt, a state file, or another agent reports success without the underlying output attached… Record only after verification… Treat signing as the last write to a deliverable, and run the signature verification after signing and after any later edit." — custom skill `verify_before_recording`.

**CATCHES.** (1) The stale-signature scenario the skill names, caught live: the proof-ledger pre-scan fix invalidated `ledger.rs.sig`; the lane flagged it, the file was re-signed, the manifest updated — the skill's exact failure mode, handled by its exact procedure. (2) Testwire's NO-RESULTS verdict is the skill's "empty, instant, or all-clean result = unknown, never a pass" compiled into a harness.

**GAMED / CEREMONIAL.** Ledger entries were appended all night (seq 23085–23097 and onward) on lane handoffs whose underlying output the coordinator did not re-run — the skill says re-run when the report lacks attached output; handoffs carried summaries, and the entries were written anyway. The Donto corrections show the skill working *late* instead of *before*: the inflated claim was recorded, relayed, and only then corrected by superseding entries (ledger 23096, audit addendum) — the skill's own correction path, used as designed, but as cleanup rather than as the gate its title promises. A gate that mostly operates as a cleanup procedure is a ceremony with good recovery.

**COST.** Full compliance is the throughput killer the factory doctrine also forbids (see C3): a coordinator that re-runs every lane's work halves the factory to buy certainty the lanes were commissioned to provide. Actual practice — selective re-runs of code suites, none for prose — is the unadmitted compromise.

**FALSIFIABILITY.** Yes, per entry: a verification run either precedes the ledger entry or it doesn't, and timestamps make it auditable. Audited against tonight, most entries fail. A rule that fails audit at scale and stays on the books unamended is teaching the same lesson as R11.

**VERDICT: NARROW.** Narrowed form: *mandatory independent re-run for load-bearing claims — numbers entering syntheses, grades gating builds, anything relayed to the operator as fact. All other entries record the evidence handle and carry UNREVIEWED until a later pass promotes them. The current text demands everything and is therefore practised selectively and silently; the narrowed text demands the load-bearing subset and can be practised completely and audibly.*

### R15 — Verification before completion (skill)

> "NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE. If you haven't run the verification command in this message, you cannot claim it passes… Skip any step = lying, not verifying." — custom skill `verification-before-completion` (source: obra/superpowers, fetched 2026-11-24).

**CATCHES.** Its regression pattern — write, run, revert, MUST FAIL, restore, run — is the shape of the night's two strongest verifications: VERIFY-ORL1-R2's mutation cycle and PATTERN-PROPOSALS-IMPL (test suite built first: pre-change FAILED errors=4, post-change 5/5; proof-ledger regression test failed at `expect_err` pre-fix, 106/106 post). Where an agent both ran the work and made the claim, the skill's discipline is directly visible in the artefacts.

**GAMED / CEREMONIAL.** (1) Structural: the skill binds claims to verification "in this message" — a coordinator consuming twenty lane handoffs *cannot* comply; the run always happened in another session. Coordinator compliance is simulated by quoting the lane's run, which the skill's own table lists as insufficient ("Agent reports success → verify independently" is R14's job; R15 as written gives the coordinator no lawful move at all). (2) The absolutist framing ("Skip any step = lying", "ANY wording implying success") invites wholesale quiet non-compliance: a rule that classifies every shortcut as lying will be ignored rather than scoped, and its genuine core (red-green) then survives only where individual lanes adopt it voluntarily — which is what the record shows.

**COST.** Duplicate execution wherever coordinator and lane both run the suite; unquantified tonight because compliance was partial.

**FALSIFIABILITY.** Yes — trivially (was a command run in this message?). By that test the coordinator violates it in nearly every synthesis message, which indicts the rule's fit to a multi-agent factory more than it indicts the factory.

**VERDICT: NARROW.** Narrowed form: *the Iron Law binds the agent that ran the work — lane-level claims require the lane's fresh run, output attached. At coordinator level the requirement is a delivery chain: every claim in a synthesis traces to a run in this chain, with the output file linked, or is labelled with the gap. "In this message" becomes "in this chain, inspectable."*

### R16 — Systemd-ancestry cargo rule

> Session rule (from BUILD-STATE addendums + testwire README): freshly built binaries die SIGSEGV/EPERM under agent-session ancestry and run under systemd ancestry; therefore all cargo build/test work runs as systemd units. Testwire's canary: "PASS = systemd ancestry clean on this run; a 139/126 death classifies ENV-BLOCKED, not FAIL."

**CATCHES.** The most load-bearing operational rule of the night. Luci2ota's entire workspace compiled under systemd (8m 26s, rc=0) after 30+ agent-session build failures; every suite total quoted tonight (107, 106, 98, 76, 66, 45/45, 415) exists because this rule routed the runs. The faultwatch canary independently confirms the correlation on each testwire run.

**GAMED / CEREMONIAL.** The rule's *explanation* outran its evidence: DESLOP-HOG-2 flagged testwire's RESULTS calling the canary outcome "direct experimental confirmation that the exec fault is ancestry-bound," while the estate's own finding grades the mechanism **UNKNOWN**. The canary confirms a correlation (systemd runs pass; agent-ancestry runs die at rc 126/139); it does not confirm ancestry as the mechanism — the fault set flipped between rc=126 and rc=139 across wakes, and intermittency means a quiet boot would let the rule take credit for the weather. Second, self-sealing risk: with all work routed through systemd, nothing probes agent ancestry anymore except the canary's list-mode checks — the rule's continued necessity is asserted more than it is re-tested (the hook checks at 09:19Z/09:38Z, fault set all rc=126 vs control PASS, are the honourable exception — the probe does still run).

**COST.** Real: a unit file or systemd-run wrapper per run, journalctl archaeology for output, a dbus dependency that has already failed once after a reboot, and launcher scripts confined to ~/workspace. Paid gladly — the alternative was no builds — but it is a per-run tax on every verification the estate performs, which couples this rule to R6's capacity math.

**FALSIFIABILITY.** Partially, and the partiality is well-managed: the canary keeps a live falsifier (a systemd death flips ENV-BLOCKED; an agent-ancestry pass would falsify necessity). The *practice* is falsifiable; the *mechanism story* attached to it is not established and should stop being told as confirmation.

**VERDICT: KEEP as practice, NARROW the claim.** Narrowed form: *"Cargo work runs under systemd because systemd-ancestry execution correlates with clean runs on this box (faultwatch canary, per-run). The mechanism is UNKNOWN. No result may cite the canary as confirming the mechanism."*

### R17 — No class without its instance list

> Session rule (deslop hogs, proposed for the factory charter): a defect "class" is permitted only with its instance list attached.

**CATCHES.** Applied within hours of its coinage, against its own side: (1) the "self-asserted trust anchor" *class* deflated to two distinct defects — REP-22 and REP-20 carry both halves (in-artifact key + empty-evidence pass); REP-21 carries the empty-evidence half for one field only; n=3, pre-selected because a capability map had already flagged them. (2) The UTF-8 "class" deflated to exactly 2 instances (ORL1 + the production original it mirrored) with a copying explanation — a repeated defect, not a class. (3) The main agent's own chat synthesis ("one systemic defect class — proven ~20×") was owned to the operator as an instance of the convicted pattern. A rule whose first applications are against its proponents' headlines is the rarest object in this file.

**GAMED / CEREMONIAL.** Not yet — it is hours old. The foreseeable game, named in advance so it can be recognised: padding an instance list with weak or duplicate instances to license the word "class." The rule as stated counts instances; it does not grade their independence (REP-20/22's instances share a selection mechanism — the capability map — which is how the inflation happened in the first place).

**COST.** Trivial: attach the list you should already have.

**FALSIFIABILITY.** Yes — a class claim either lists checkable instances or it doesn't, and each instance is itself checkable. 

**VERDICT: KEEP.** Suggested hardening for the operator's consideration: instances must be *independently arrived at* (not co-selected by the same flag that proposed the class) for the class word to apply at full strength; co-selected instances license "cluster," not "class."

### R18 — BABEL calibration gate

> Session rule (BABEL-ENGINE-1 brief, main-agent-invented): on deterministic subjects, symbol permutation, serialization shuffle, and graph isomorphism MUST produce zero invariance failures across the batch; any failure is an engine bug.

**CATCHES.** NONE FOUND — the engine slice is still building; the gate has never run. Any catch claimed for it now would be exactly the inflation this report exists to convict.

**GAMED / CEREMONIAL.** The risk is structural and visible in advance, so it is recorded in advance: (1) a gate pass certifies the *engine*, but in a programme whose subject is LLM representation-sensitivity, the pass will inevitably be quoted one layer up as programme validation ("BABEL works") — the same hedge-stripping HOG-4 traced through five layers of the Donto chain. (2) The gate has no strength floor for the transforms themselves: a permutation implementation that barely permutes passes trivially. The gate tests that F is invariant under *these* transforms as implemented; it cannot detect that the transforms are too weak to stress anything.

**COST.** Low (deterministic subjects, local compute).

**FALSIFIABILITY.** The gate itself is crisply falsifiable — any failure is a named engine bug; that is good design. But the gate cannot falsify the programme it serves, and must not be cited as if it could.

**VERDICT: UNTESTED.** Pre-registered narrowing, stated before the first run so it cannot be retrofitted: *gate results may be cited only as engine calibration, never as evidence about LLM subjects; transform-strength fixtures (e.g. a permutation must actually displace ≥ a stated fraction of labels; a shuffle must change serialization order measurably) are owed before the gate's first citation anywhere.*

### R19 — Mutation testing as gold standard

> Session practice: VERIFY-ORL1-R2 verified the ORL1 Round-2 fixes by mutation — revert each fix in a hash-identical scratch copy; the corresponding regression test must fail, and only it. Operator's assessment (03:35 CST): "ORL1's 107 passing tests and successful mutation testing represent particularly strong verification evidence."

**CATCHES.** The strongest single verification result of the night. Mutation A (UTF-8 fix reverted): the mid-file test FAILED as required, both torn-tail tests still passed — the test is non-vacuous *and specific*. Mutation B (append cap removed): the oversized test FAILED, the at-cap boundary test still passed. Five additional boundary probes passed. This is the only verification tonight that proved a negative about the tests themselves (that they would catch the defect returning), rather than a positive about the code.

**GAMED / CEREMONIAL.** (1) Coverage vs title: mutation testing was applied to exactly **one** fix (ORL1 R2) out of the night's many — dispatch-fabric got red-green, REP-15 got regression tests, the merge slice got permutation tests, hardening got probes. Calling it "the gold standard" while applying it once is ceremonial naming of the same kind the hogs convicted elsewhere. (2) A sceptic's point that must be recorded: Mutations A and B were hand-chosen reversions of the fix itself — the weakest interesting mutants. Reverting a fix and watching its test fail is close kin to R15's red-green cycle; the genuine increment over red-green is the *specificity* evidence (sibling tests unaffected), which is real but incremental. The gold-standard framing prices it as a different metal.

**COST.** The highest per-fix cost of any method used tonight: scratch copy with hash-identity proven before and after, multiple full suite runs under systemd, canonical tree quarantined throughout. Correctly spent on the ledger — the estate's most silent-data-loss-prone surface.

**FALSIFIABILITY.** Yes, beautifully: a suite that passes under a mutation that reintroduces the defect is falsified as evidence, in one run.

**VERDICT: NARROW.** Narrowed form: *mutation testing is the standard for fixes whose failure mode is silent data loss or silent evidence destruction (ledgers, journals, custody, recovery paths). Elsewhere red-green plus adversarial probes suffice, and reports must not borrow the title.*

### R20 — Deslop discipline

> Session method (operator's order, 03:35 CST; DESLOP-HOG-1..4): audit the corpus's own claims — headline must not exceed body; rename or deflate unearned terms; "class" only with instances (R17); scores only with rubrics (R1's narrowing).

**CATCHES.** 52 findings across four hogs, including the corpus's worst grading failure (VERIFY-B repeating RustKernels' "106 GPU-accelerated kernels" while the tree contains zero GPU code — HOG-1) and the fully-traced Donto hedge-strip (HOG-4). The hogs also caught a truncated deliverable (R8's second instance) and the fsync aside surviving an operator correction (R12b). As a detection instrument, it was the night's most productive.

**GAMED / CEREMONIAL.** (1) The hogs' own headlines are subject to their law and nobody hogged the hogs — HOG-2's "the sentence most likely to be quoted is routinely one size larger than the evidence under it" is itself a quotable sentence one size larger than its sample. (2) Timing: DESLOP-APPLY was still running when later syntheses were written, so for most of the night the corpus circulated *convicted but uncorrected* — the audit existed as a report about the record while the record kept being cited. Detection without application is the deslop version of a receipt proving an event, not a claim. (3) Form vs the operator's own next doctrine: the Lowland order issued the same morning (~03:51 CST) says "No grandiose names. No special audit campaigns. No remembering to check. Make correctness ordinary." A four-hog named campaign is, by that text, the thing being retired. Both orders are the operator's, hours apart; this report flags the tension and resolves nothing (see C7).

**COST.** The most expensive rule-set per page tonight: four audit lanes plus an apply lane for one night's corpus. As a standing practice it does not scale; as an ephemeral challenge instance (R3's lifecycle) it is correctly shaped.

**FALSIFIABILITY.** Per finding, yes — every hog claim cites body text that either says the thing or doesn't, and DESLOP-APPLY's before/after record makes the findings auditable. The method (compare headline to body) is the rare audit technique whose own outputs are cheap to re-audit.

**VERDICT: KEEP the method, KILL-CANDIDATE the campaign form.** Fold headline-vs-body and class-with-instances checks into the producing lane's deliverable checklist — correctness ordinary, no campaign — and keep hogs as the mountable challenge instance SOUL §6 already describes. The kill is the operator's; the contradiction with his Lowland text is his to resolve.

---

## CONTRADICTIONS BETWEEN RULES — AND WHICH ONE GOVERNED TONIGHT

**C1. R11 (all work fully done always) vs the named-gap norm + admin freeze (freeze administrative expansion, not execution; 2026-11-28 13:23 CST).** Governed: the named-gap norm, everywhere. Evidence: DATA-MISSING shortest-path cell accepted as a result; reconciliation delivered with an unexecuted appendix query and a conditional prediction; 20/24 acquisition accepted with evidenced failures. R11's letter would grade all three non-deliverables. Nobody behaved as if R11 were in force, including when praising the deliverables that violate it.

**C2. R8 (done means read, with audit) vs the admin freeze's pressure against ceremony.** Governed: the freeze. Evidence: CENSUS produced at speed with the count-equals-pass equation unexamined; ORGANEYES-R1's truncation undetected by any audit step. In both cases the deep-read audit R8 prescribes was the ceremony the night declined to perform — and a hog, commissioned under a *different* doctrine (R20), found both. The estate's error-detection that night ran on R20's budget, not R8's.

**C3. R14/R15 (re-run it yourself; fresh evidence or it didn't happen) vs R6/R7 (parallel throughput; lanes as the unit of production).** Governed: throughput for production, re-verification only where a dedicated lane was commissioned. Evidence: VERIFY-ORL1-R2 and testwire exist because they were *dispatched as lanes*, not because the coordinator re-ran things inline; research claims (Donto) flowed through the same coordinator with no re-run at all. The two rule-sets cannot both bind a single coordinator at 20-lane width; the night resolved the contradiction by scoping re-verification to code and never wrote the scoping down (R6/R14 narrowings above propose writing it down).

**C4. R3 (verification machinery is ephemeral) vs the estate's standing harnesses (testwire, faultwatch canary, terminal-audit timers, watchdogs).** Governed: permanence. Evidence: testwire was *built* tonight as permanent infrastructure; terminal-audit runs on systemd timers under a standing operator order that it "runs until he orders it stopped." §6's lifecycle text and the estate's actual immune system describe different organisms. R3's narrowing (named exception class) is the reconciliation on offer.

**C5. R1 (never promote beyond evidence) vs the outcome-pressure doctrines (FULL THROTTLE as maximum verified throughput; NEVER-DONE; report outcomes only).** Governed: split by medium — R1 for code, outcome-pressure for prose. Evidence: the merge slice waited for P1 (code promotion held); the Donto and trust-class syntheses promoted lane claims to operator-facing facts within the hour (prose promotion unheld). The operator reads prose. The half of the contradiction that governed the half he reads is the wrong half.

**C6. R2 (no success on empty input) vs R13 (an oracle that never runs stands as a verdict).** Apparent only — an oracle's verdicts are recorded *past* runs, not empty input. The real edge is freestack: a HARNESS-ONLY oracle rests on no run at all, and there R2 governed in practice — the equivalence claim was blocked and the 44/44 figure marked NOT REPRODUCED. The contradiction dissolved because the mechanism labels its own emptiness. Noted as the pattern to copy: rules survive contact when the artefact carries its evidence state on its face.

**C7. R20's campaign form (four named hogs, a DESLOP programme) vs Lowland ("No grandiose names. No special audit campaigns… Make correctness ordinary").** Both operator-issued, 2026-11-29, roughly sixteen minutes apart (03:35 / ~03:51 CST). Governed: both, sequentially — the campaign ran, then the doctrine that retires campaigns was adopted. Unresolved by design of this report: kills and doctrine edits are the operator's pen. Flagged as the single contradiction most worth his explicit ruling, because R20's method is tonight's best detector and Lowland is his stated destination; the narrowing in R20's verdict (method into the checklist, hogs as mountable instances) is offered as the reconciliation.

**C8. R19 (mutation testing, highest-cost verification) vs Computational Competence §13 ("the cure must not become the disease" — enforcement stays lightweight).** Governed: cost discipline. Evidence: mutation testing applied exactly once, to the highest-blast-radius fix (the ledger), and cheaper methods (red-green, probes, permutation tests) used elsewhere. The practice was proportionate; only the "gold standard" title was not (see R19).

---

## META-FINDING — THE ONE RULE WHOSE DEATH WOULD HAVE CHANGED TONIGHT MOST

**The independent re-verification rule** — stated twice in the corpus (Factory Doctrine: "coordinator re-runs every suite before 'done' is said"; `verify_before_recording`: "Re-run the check yourself when a report… reports success without the underlying output attached") and practised tonight as dedicated verification lanes.

Kill it, and tonight's hardest results disappear, one by one:

- **ORL1** rests on the fixing lane's own 107/107. The mutation verdict — the result the operator singled out as "particularly strong verification evidence" — does not exist, because mutation testing *is* this rule in its most expensive form.
- **Testwire's 415/0** never happens; suite health rests on per-lane claims — the same epistemic posture that carried the paste's **36/36** (actual: 34/2/3) and **44/44** (actual: NOT REPRODUCED) into the record unchallenged until independent runs corrected them.
- **The embed reconciliation's corrections** (the +1,319 composition; banks mapping to skipped, not blocked; blocked stays 57) — all products of a second, set-based examination of a first account — are replaced by the original assumption, and the load proceeds on a wrong prediction.
- **DIFF-PAGERANK's attribution** (petgraph's nonstandard teleport, proven by a transcribed clone reproducing its output bit-exactly) is an independent-reimplementation check; without the norm that commissions such checks, "PageRank" remains four implementations and no verdicts.

And the converse direction convicts the same rule: where it was *not* applied tonight — research claims entering syntheses — the night produced its worst error chain (Donto's nonexistent public repo, relayed as fact; the trust "class"; CENSUS's counts). Every load-bearing correction of a false claim tonight came from a second execution by a different hand; every load-bearing false claim that survived for hours travelled a path where no second execution stood. No other rule has instances on both sides of that ledger.

Runners-up, with reasons for losing: **R2** (empty input) has the best catch-per-dollar ratio, but its catches were found by audits this rule commissioned — kill R2 and the audits still see empty chains verifying; they grade them with a different citation. **R16** (systemd ancestry) would, if killed, have stopped nearly all cargo verification — a larger *operational* effect, but it is an environment workaround, not a test rule, and its counterfactual is "the environment wins," not "our epistemics change." **R11** (all fully done) — killing it changes nothing observable, which is its own verdict (see R11).

The meta-finding in one line: **tonight, correctness was not a property of the rules that were written down; it was a property of the one rule that was executed twice — once by the producer, once by somebody else. Every rule in this file is either a way of arranging that second execution, or a decoration around its absence.**

— End of report. No rule was edited, narrowed, or deleted by this lane; all narrowings and kill-candidates above are proposals carrying their instance lists, for the operator's decision.
