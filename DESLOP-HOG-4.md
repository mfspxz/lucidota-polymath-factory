# DESLOP-HOG-4 — the audit corpus, audited

Scope: `~/workspace/luci2ota-audit/` (RATING, FINDINGS-CONSOLIDATED,
REDTEAM-ROUND2, VERIFIER, FIX-*, competition/*) and
`~/workspace/polymath-factory/` (PRIOR-ART-VERIFY, DONTO-AUDIT, CENSUS's
claims about the capability-map selection). Operator material and the
pastes themselves were not audited. Finding IDs and severity labels are
bookkeeping and were left alone. The target throughout is the assistant's
synthesis voice: verdicts, headlines, "net reads", ratings, ranked lists.

Verdict key: **RENAME** (metaphor/jargon where a plain term exists) ·
**DEFLATE** (claim grander than its own evidence) · **KEEP** (checked,
survives).

---

## A. The Donto chain — how one hedged sighting became a false fact

This is the worst slop in the corpus because it propagated: verify report
→ parent relay ("public, active repo") → an audit briefed against a repo
that does not publicly exist.

### A1. PRIOR-ART-VERIFY §1 — "Public repo — YES"

> "Public repo — YES. github.com/thomasdavis/donto exists and is active
> (commits visible in search index, e.g. "feat: add public API server +
> architecture report" referencing crates/donto-client invariant tests…)"

**Why slop (DEFLATE, and the enabling error).** The only evidence offered
is a *search index*. No direct fetch, no API status, no HEAD sha is
recorded — every other repo claim in the corpus is pinned by hash; this
one is pinned by a search snippet. The body even contains its own hedge
("commits visible in search index") and then states existence and
activity as present-tense fact anyway. The summary table (§Summary, row
1f) then upgrades it to "**Repo PROVEN** (github.com/thomasdavis/donto)",
stripping the hedge entirely, and the bottom line repeats "Donto is
real, contemporary, **public-source**". Each synthesis layer removed one
qualifier. DONTO-AUDIT §0 disproved the result the same day: GitHub API
404 on repo and commits, web fetch 404, the repo absent from the author's
full 231-repo public list, no Wayback snapshot, and the paper cites no
repo URL at all.

**Replacement:** "A repo named thomasdavis/donto appears in search-index
results with recent-looking commit titles. Not directly fetched or
API-checked in this pass — existence and public accessibility UNKNOWN."

### A2. PRIOR-ART-VERIFY §1 — the "straight answer"

> "Straight answer: YES — Donto is a real contemporary competitor in the
> same design space (evidence-first, paraconsistent, bitemporal,
> agent-facing, Rust) and it has public source. It should be audited in
> source before any novelty claim about the Lucidota/Mneme combination
> is leaned on."

**Why slop (DEFLATE).** Three unmeasured claims in one sentence.
"Competitor" is a market relation — no shared users, market, or adoption
were measured anywhere; what was verified is a *paper*. "Real" conflates
"a paper exists" with "a deployed system exists" — the paper is
author-written text, and the same report (§1) concedes "All counts and
benchmark figures come from the author… No independent reproduction was
found." "It has public source" is A1's error, repeated as the premise
for the recommendation that follows it ("audited in source" — impossible,
as the audit found).

**Replacement:** "Donto is a published paper describing a system in the
same design space (evidence-first, paraconsistent, bitemporal,
agent-facing, Rust + PostgreSQL). Deployment, scale, and source
availability are author-reported and unverified. Read the paper closely
before making novelty claims; a source audit depends on access we have
not confirmed."

### A3. PRIOR-ART-VERIFY §1 + summary — the statement count graded PROVEN

> "Statement count — PROVEN, number slightly off in the paste. The paper
> reports **39,570,770 live statements**…"

**Why slop (DEFLATE).** What was proven is that *the paper reports the
number*. The report's own §1 tail says the opposite of the grade: "All
counts and benchmark figures… come from the author / the project's own
site and papers. No independent reproduction was found in this check."
DONTO-AUDIT §6 grades the same figure correctly: "author-reported only —
NOT REPRODUCIBLE from any public artifact." A count cannot be both
PROVEN and author-reported-only in the same programme.

**Replacement:** "Statement count — REPORTED. The paper states
39,570,770 live statements (measured 2026-06-03, per the author). Not
independently reproducible."

### A4. PRIOR-ART-VERIFY — bottom line

> "the paste's literature is real. Of ~20 checkable claims, none of the
> load-bearing ones failed: every named system and paper exists and says
> substantially what the paste says."

**Why slop (DEFLATE).** "Every named system… exists" — for Donto, only a
paper and a website were established; the system, its 22 crates, and its
39.57M-statement deployment were not (A2/A3). Two Donto claims in the
same report *were* narrowed to site-only or author-attested (policy,
Lean 4), so "none of the load-bearing ones failed" depends on quietly
reclassifying those as non-load-bearing after grading them.

**Replacement:** "Every named paper exists and says substantially what
the paste says. System-level claims behind the papers vary: Donto's
deployment, policy layer, and Lean layer are author-attested only."

### A5. DONTO-AUDIT — title line

> "# DONTO-AUDIT — source audit of the verified contemporary competitor"

**Why slop (RENAME).** The file's own §0 headline finding is that there
is no accessible source to audit, and "competitor" was never verified
(A2). The title asserts the two things the body disproves or never
establishes.

**Replacement:** "# DONTO-AUDIT — paper-and-site audit of Donto
(substrate source inaccessible at audit date)"

### A6. DONTO-AUDIT §4 — a grade that breaks the file's own evidence rule

> "Grade: PROVEN as the paper's implemented, measured contribution at
> the recall level [PAPER + peripheral CODE corroboration]…"

**Why slop (DEFLATE).** The audit's own method header states: "A claim
graded on [PAPER] alone is a claim about what the paper says, not about
running code." "Implemented" is a claim about running code. The only
[CODE] evidence is the 67-line embed-worker, which the same section
concedes "contains no alignment, closure, or adjudication code" — it
corroborates the embedding periphery, not the alignment engine. The
recall numbers are the author's silver-label study, with the selection
bias the paper itself flags.

**Replacement:** "Grade: DESCRIBED AND REPORTED-MEASURED in [PAPER];
implementation NOT-IN-SOURCE. Recall figures are the author's, from a
silver-label study with self-flagged selection bias."

### A7. DONTO-AUDIT §8.3 — the "defensible novelty" net read

> "The honest novelty statement after this audit: the estate's
> unclaimed ground is not "evidence-first paraconsistent knowledge"
> (Donto holds it) but **that knowledge discipline running on
> deterministic, independently verifiable, merge-governed execution** —
> and Donto's unexamined flank is that none of its claims can currently
> be checked by anyone but its author."

**Why slop (DEFLATE).** "Unclaimed ground" and "Donto holds it" are
priority claims. Priority over what field? The search behind them is one
paste of prior art plus one competitor. Novelty against the literature
was explicitly left UNKNOWN elsewhere in the programme ("even the bolt
has predecessors"); this sentence spends it anyway. Second, the estate
side of the claimed ground is partly design-stage by the audit's own
labelling: E2 (four-valued state) is "Design-stage, labelled honestly",
and merge governance *for the knowledge store* is a design
(WRECK-MERGE-DESIGN), not shipped code — see A8. Third, "flank" is
military metaphor for "his claims are unverifiable", which the plain
version says better. The sentence is the report's most-quoted line and
its least supported one.

**Replacement:** "Difference observed between these two systems: Donto's
paper describes evidence-anchored, bitemporal storage the estate has
not built; the estate has deterministic execution with a verifiable
journal, signed receipts, and differential testing that Donto's public
materials do not show. Whether that combination is novel against the
wider literature is not established by this audit. Separately: none of
Donto's quantitative claims can currently be checked by a third party."

### A8. DONTO-AUDIT §8.2 E3 — merge authority, wrong domain

> "Governed merge selection as shipped code — a deterministic merge
> authority that decides claims (AcceptPending / Decided) and seals
> merges… The estate can take a position Donto structurally cannot: a
> merge that happened, was decided, and can be audited."

**Why slop (DEFLATE).** The estate-side pointer is
`wreck/wreck-governor/src/lib.rs` — Wreck's governor for *its* merge
domain (code/claim proposals in the Wreck system). No estate
knowledge-store merge authority exists; applying the governor to Mneme
entity merges is exactly the unbuilt WRECK-MERGE design. The row
compares Donto's knowledge store against a different estate subsystem
and banks the asymmetry. "Structurally cannot" also overreaches:
Donto's no-merge stance is a stated design choice (Property 3), not a
structural impossibility.

**Replacement:** "Governed merge selection exists as shipped code in
Wreck's own domain (wreck-governor). No equivalent authority exists yet
for Mneme entity merges — that is the WRECK-MERGE design, unbuilt.
Donto declines write-side merges by design (Property 3); whether
governed write-side merging is better is a position, not a measured
result."

### A9. DONTO-AUDIT §9 — "design jewel" and "largest"

> "Alignment governance factoring… The single most transferable design
> jewel in the paper"
> "Closes asymmetry D1, the estate's largest."

**Why slop (RENAME / DEFLATE).** "Jewel" is metaphor; "most
transferable" claims a property — ease of transfer — that was never
measured (nothing had been transferred when this was written; the
harvest is a plan). "The estate's largest" ranks D1 against D2–D4 with
no size measure stated.

**Replacement:** "Alignment governance factoring: born-candidate status
plus three independent safety flags. Ranked first here because it is
small, self-contained, and applies to reconciliation output the estate
already produces — a judgement, not a measurement." / "Addresses D1;
ranked first in this list, not measured against the other gaps."

---

## B. Luci2ota ratings and the three-way diff

### B1. RATING.md — verdict in one line

> "The best-structured single-shot implementation of the Lucidota
> architecture yet produced in one artifact — real cryptography, real
> fail-closed discipline, real adversarial tests — undermined by three
> substantive defects…"

**Why slop (DEFLATE).** "Best… yet produced" is a superlative over a
comparison set that is never named or scored — no other single-shot
implementation is rated in the corpus. "Real X, real Y, real Z" is
emphasis doing the work of evidence; the file-level evidence exists
further down and doesn't need the drumroll.

**Replacement:** "A single-artifact implementation of the Lucidota
architecture with working cryptography, fail-closed defaults, and an
adversarial test suite — and three substantive defects: its GO-50 board
matches no recoverable canonical source, the shipped binary bypasses
the runtime engine it ships, and its `verify` reports PROVEN on an
empty log."

### B2. RATING.md + FINDINGS-CONSOLIDATED + DIFF-3WAY — decimal scores and the 9.5 "thesis"

> Scorecard: "Core kernel (core) | 8.5/10", "Runtime engine | 8/10",
> "Overall: 7/10 — IMPLEMENTED, approaching TEST-VERIFIED."
> FINDINGS-CONSOLIDATED: "the architectural thesis (9.5) and core
> primitives (8.5) stand in both."
> DIFF-3WAY: "Overall (architecture, if realized) | 8.5 | 8.5 | **9.5**"

**Why slop (DEFLATE).** Half-point precision with no published rubric,
no weights, and no scorer variance — the numbers look measured and are
judgements. RATING.md itself states the tests were *unexecuted* in that
audit ("TEST-VERIFIED = tests exist and read as correct, unexecuted in
this audit"), so the scores rest on reading alone. Worst is the 9.5: a
score for an *unrealized* architecture — a counterfactual graded to a
half point. "Approaching TEST-VERIFIED" is not a rung on the estate's
own ten-state ladder; it borrows the ladder's authority while skipping
its test (execution).

**Replacement:** drop the decimals; report the ladder state and the
evidence for it. "Core: IMPLEMENTED, tests read as adversarial and
specific — unexecuted in this audit." For the counterfactual: "The
design, if the composition defects (F2/W2) were fixed, would address
the gaps that separate the implementation score from the competitors'.
Not scored: unrealized designs don't get numbers."

### B3. RATING.md — "textbook"

> "HLC tick/observe textbook"

**Why slop (DEFLATE, contradicted in-corpus).** "Textbook" borrows an
authority instead of stating the property. The consolidated register
then proves T4 ("HLC observe() accepts unbounded future timestamps
(clock poisoning) — PROVEN") and T5 ("System1Engine clock restarts at
ZERO on every init — PROVEN"). A clock that accepts unbounded future
timestamps is not the textbook algorithm; the rating's word survived
into the register's summary ("core primitives (8.5) stand in both")
without being revisited.

**Replacement:** "HLC tick/observe follow the standard algorithm's
shape; two defects found later: observe() accepts unbounded future
timestamps (T4), and the engine clock restarts at zero on init (T5)."

### B4. FINDINGS-CONSOLIDATED — "Ratings convergence"

> "Audit 1 overall 7.0 · Audit 2 overall 6.5 · Consolidated: **6.5/10**"

**Why slop (DEFLATE).** Two scores that differ by half a point, with the
consolidation simply adopting the lower one, is not convergence — and
Audit 2 was an operator-supplied external pass whose claims were
admitted after re-verification, not an independent scorer arriving at
the same number. The heading claims agreement the numbers don't show.

**Replacement:** heading "Score comparison"; text: "Audit 1 scored 7.0,
Audit 2 scored 6.5. This register adopts 6.5 because the
composition-layer findings (M1–M3, W2–W3, T3, T5) support the lower
runtime/provenance assessment. The two audits were not independent
scorers using a shared rubric."

### B5. DIFF-3WAY §2 — "Disease table" and "the cure"

> "## 2. Disease table — shared failure classes, proven instances"
> "The cure is known, demonstrated, and — per the harvest plan (IH) —
> partly importable under MIT."

**Why slop (RENAME / DEFLATE).** The subtitle already contains the plain
term: *shared failure classes*. "Disease/cure" adds a medical metaphor
and, worse, a prognosis: at the time of writing no cure had been applied
to Luci2ota — the harvest was a plan (INT-HARVEST: "This is the plan"),
and the fix waves came later. "Demonstrated" refers to AIagentOS's
self-documented history in its own repo (V #5), i.e. another project's
account of curing itself.

**Replacement:** "## 2. Shared failure classes — proven instances" /
"Fixes for this class exist in the competitors' current code (AIagentOS's
single acquiring gate; Intendant's mechanisms under MIT). None has been
applied to Luci2ota yet; INT-HARVEST is the plan for doing so."

### B6. DIFF-3WAY §4 — "within noise"

> "AIagentOS and Intendant are within noise of each other overall"

**Why slop (DEFLATE).** Noise was never measured: the scores are
judgement ratings (B2) with no variance, no repeated scoring, no error
bars. "Within noise" imports a statistical claim to excuse a 0.1 gap
(8.0 vs 7.9) that the table itself manufactured.

**Replacement:** "AIagentOS (8.0) and Intendant (7.9) score effectively
tied under this report's judgement ratings; the 0.1 difference carries
no significance."

### B7. DIFF-3WAY §4 — "the entire distance… is one defect class"

> "Luci2ota trails both as a running system and leads both as a design,
> and the entire distance between its two overall numbers is one defect
> class: capabilities that exist, pass their tests, and are never
> connected to the binary that ships."

**Why slop (DEFLATE, contradicted by the same file).** §3's own trails
list names six gaps: runtime enforcement, external agents (a whole
missing product surface — trait definitions only), operator experience,
durability engineering, independent verification, and
federation/distribution. Connecting the existing capabilities to the
binary closes the first and part of the fourth; it does not create four
agent adapters, a dashboard, a federation implementation, or an
independent verifier. One defect class is the *largest* contributor;
"entire" is false by the document's own evidence.

**Replacement:** "The largest single contributor to the gap between
Luci2ota's implementation and design scores is unconnected capability:
components that exist and pass tests but are never called by the shipped
binary (F2/W2). It is not the whole gap — external-agent adapters,
operator surfaces, federation, and independent verification are absent,
not merely unwired."

### B8. DIFF-3WAY §3 — code economy → auditability

> "Code economy. 6,081 lines of Rust total… Small is a genuine,
> measurable advantage — for auditability most of all: this entire
> three-way exercise was possible on luci2ota's side in days."

**Why slop (DEFLATE).** LOC is measured; auditability is not. No audit
time for the competitors is recorded to compare against — and both
competitors *were* source-audited in the same exercise over the same
days, which cuts against the implied contrast. "In days" is an unlogged
duration doing comparative work.

**Replacement:** "Code economy. 6,081 lines of Rust total, against
single AIagentOS kernel files of 1,072–4,926 lines and Intendant
subsystems of 36.8k–52.8k lines. Smaller code is cheaper to read in
full; whether it audits *faster* was not timed for any of the three."

### B9. SMOKE-PLAN — "Competitive thesis"

> "the thesis (evidence-first, ternary, one canonical implementation,
> deterministic composition) is already the strongest of the three on
> paper"
> "Do that, and Luci2ota is the only one of the three whose claims
> survive its own red team."

**Why slop (DEFLATE).** "Strongest on paper" grades a design against
two *running systems* using the author's own judgement scores (B2) —
and "on paper" quietly concedes the comparison isn't empirical while
keeping the superlative. The closing sentence is worse: at the time of
writing, Luci2ota's claims had *not* survived its red team — the
register held 51 findings, 15 of them runtime-PROVEN against the real
binary, including the binary bypassing its own engine. The sentence
presents a hoped-for end state ("do that, and…") in the grammar of a
conclusion.

**Replacement:** "Luci2ota's design states properties (evidence-first,
ternary verdicts, one canonical implementation, deterministic
composition) that neither competitor states as system-wide constraints.
That is a difference in stated design, not a measured advantage. The P0
sequence above exists because the current binary does not yet satisfy
its own design; whether the result withstands red-teaming is what the
fix-and-verify cycle will establish."

### B10. SMOKE-PLAN P1 heading — "proven weak"

> "## P1 — Differentiation plays (where both competitors are proven
> weak)"

**Why slop (RENAME / DEFLATE).** "Plays" is marketing vocabulary.
"Proven weak" flattens unlike things: some competitor defects are
proven in source (unsigned package path, snapshot deletion), others in
this section are *absences of features Luci2ota also lacks* or design
choices (configurable enforcement). A heading that pre-grades its own
contents discourages the checking the section needs.

**Replacement:** "## P1 — Proposed differences, with the competitor
evidence for each"

### B11. INT-HARVEST — pseudo-quantitative ranking

> "Score = (weighted findings closed × confidence) / integration cost"
> "| 1 | (e) Byte-bounded terminal streams… | 1.5 | 0.95 | 1 | **1.43** |"
> "by **absolute yield** the order inverts at the top — (a) closes the
> most structural findings, (e) is a rounding error of work."

**Why slop (DEFLATE).** The formula manufactures two-decimal rankings
(1.43 vs 1.14 vs 1.01) from inputs that are themselves judgements:
"confidence" 0.95/0.90/0.70 is asserted, not measured; "cost" mixes
units (1 = days, 5 = a programme); "weighted findings" counts a
half-close as 0.5 by fiat. The output precision exceeds the input
precision by orders of magnitude. And "(e) is a rounding error of work"
contradicts the table's own cost entry for (e): cost 1, i.e. *days* —
not a rounding error.

**Replacement:** keep the order, drop the arithmetic theatre: "Ranking
is by judgement: (e) first because it is small (days) and closes M5
directly; (b) next; (a) closes the most findings but costs the most.
Confidence and cost are estimates by the plan's author, not
measurements." Delete "rounding error of work" → "(e) is the smallest
item in the list."

### B12. VERIFIER.md — "Acceptance by construction"

> "## Acceptance by construction — every test, and why it must pass"
> (file header: "**Source only** — nothing was compiled or run")

**Why slop (DEFLATE).** A section titled "acceptance" for a crate its
own header says was never compiled or run. The body is a list of
*expected* outcomes with reasons — useful, and honestly derivable — but
"why it must pass" claims the conclusion before the execution that
alone can supply it. (Main chat's later systemd run did pass the suite;
that retroactively validates the expectations, not the title's logic at
the time of writing.)

**Replacement:** "## Expected test outcomes (not run in this lane) —
every test, and the outcome the spec predicts"

### B13. FIX-RUNTIME.md / FIX-M5.md — "verified by construction"

> FIX-RUNTIME: "Acceptance was verified by construction: every probe
> and every one of the runtime's 12 own tests was hand-traced against
> the new code" (header: "NOT compiled/tested here")
> FIX-M5: "verified by construction (hand-traced against every probe
> and test that touches the queue). Not compiled"

**Why slop (RENAME).** "Verified by construction" duplicates the plain
fact — *read and hand-traced, not executed* — in language that borrows
the estate's VERIFIED rungs. Both files do disclose "not compiled" in
the same breath, which is why this is a rename, not a deflation: the
honesty is present, the label fights it.

**Replacement:** "Checked by hand-trace only — not compiled or run in
this lane; execution is main chat's systemd step."

### B14. REDTEAM-ROUND2 — closing "thesis"

> "The pattern of this round matches round 1's thesis at smaller scale:
> the primitives are careful…; the gaps live in validation coverage
> (F1/F3), generated-content hygiene (F2), index-layer confidentiality
> (S2), and the operational surface (R1–R4)."

**Why slop (DEFLATE, minor).** "Matches round 1's thesis" is
pattern-confirmation language: a round that set out with a thesis and
reports matching it, without stating what result would have *not*
matched. The underlying finding list is specific and proven; the frame
adds nothing but agreement with ourselves.

**Replacement:** "This round's findings, grouped: validation coverage
(R2-F1/F3), generated-content handling (R2-F2), index-layer
confidentiality (R2-S2), operational surface (R2-R1–R4). No High or
Critical findings; the five targets' core escaping/canonicalisation
checks held under the staged probes."

---

## C. CENSUS — claims about the capability-map selection

### C1. Cross-checks — test counts read as pass counts

> "Organeyes **164/164** tests → 164 `#[test]` fns counted locally… ✔"
> "Organeyes Oneshot **37/37** → 37 counted. ✔"
> "Clarify Gate **20/20** → 20 counted. ✔"

**Why slop (DEFLATE).** The paste's "164/164" is a *pass* claim. The
census measured a *count of test functions* — a different quantity. The
"→ … ✔" format equates them: 164 functions existing does not establish
164 passing (a suite can fail to compile, or every test can fail). The
census's own method note says "Nothing was built or modified", i.e. no
test ran. (Later rounds did run these suites and the passes held — that
evidence belongs to those rounds, not to this cross-check.)

**Replacement:** "Organeyes: paste claims 164/164 passing; census
counts 164 `#[test]` fns and the cited HEAD matches. Pass/fail not
established by counting — requires a run."

### C2. Per-component note 4/Exchange cross-check — "Not a contradiction"

> "the paste's 36/36 Exchange and 44/44 Free Stack test numbers were
> NOT reproduced by counting… those numbers stand as the paste's audit
> claims, unverified by this census's counting method. Not a
> contradiction: different counters."

**Why slop (DEFLATE).** "Not a contradiction: different counters" is an
unearned reconciliation. No second counter is exhibited that *could*
produce 36/36 or 44/44 from these trees; the census found the Exchange
suite is scenario scripts without a countable test framework and Free
Stack has one JS test file. The honest state is *unresolved
discrepancy* — and the later testwire record resolved it against the
paste (Exchange torture record: 34 HOLDS / 2 BROKEN / 3 UNKNOWN,
superseding "36/36"; Free Stack: no banked reference run). The sentence
protected the paste's numbers from the census's own finding.

**Replacement:** "The paste's 36/36 (Exchange) and 44/44 (Free Stack)
numbers could not be reproduced by any counting method available here
and do not match the shape of the suites found. Status: UNRESOLVED —
treat the paste's numbers as unverified until a run produces them."

### C3. Per-component notes — unmeasured adjectives

> "2. **Organeyes Oneshot** — 8 code files, self-contained; the
> low-resource sibling as described."
> "1. **Organeyes** — 14 source modules…: consistent with the
> "four-layer graph engine" description."
> "11. **Indy Reads** — …diarization pipeline is in the Rust tree per
> LOC weight."

**Why slop (DEFLATE, minor).** "Low-resource" is a resource claim; no
memory, CPU, or runtime measurement appears in the census — the only
quantities measured are LOC and test-function counts. "Consistent with
the four-layer graph engine description" — a list of 14 module names
does not map onto four layers; nothing in the census checks layering.
"Per LOC weight" infers where a pipeline *lives functionally* from
where the bytes are.

**Replacement:** "Oneshot — 8 code files, no workspace deps beyond its
own crate; resource use not measured." / "Organeyes — 14 source
modules; whether they form four layers was not checked." / "Indy Reads
— most code bytes are Rust; the diarization pipeline's location was not
traced."

### C4. KEEP — the census's caveats section

The closing caveats (LOC counting method stated, git freshness UNKNOWN
where exec failed, "not built in place… says nothing about whether the
code builds") are exactly right and are the standard C1–C3 should have
met. **KEEP, no change.**

---

## D. Checked and kept (a hog that only finds slop is also lying)

- **SMOKE-PLAN §P2 honest caveat** — "neither competitor was compiled
  or run in our audits… Until this programme runs, all performance
  comparison is UNKNOWN, and the source-level ratings… are hypotheses
  this programme exists to test, not results." **KEEP.** This is the
  corpus's best synthesis sentence; B9's thesis section should have
  been written under its discipline.
- **DONTO-AUDIT §§1–7 claim grades** (below the net read) — every grade
  carries its evidence tier and its narrowing in the same paragraph,
  including author-admitted weaknesses. **KEEP.** The slop in that file
  is concentrated in the title, §4's one grade (A6), §8.2 E3, and §8.3 —
  i.e. exactly where the file stops grading and starts summarising.
- **PRIOR-ART-VERIFY's non-Donto items** — citation grades with DOIs,
  arXiv ids, and the two narrowings (MCS 1994 not 1995; TR-614 is 2005)
  stated against the paste. **KEEP.** The Donto failure was not method;
  it was one item where a search index was accepted in place of the
  direct check the method required.
- **FIX-UNIFY status line** — "unification completed in source; NOT
  compiled or executed by this lane." **KEEP.** The plain form B13
  should have used.
- **INT-VERIFY / COMP-VERIFY caveats** — both close by stating the
  verification was static and nothing was compiled or run. **KEEP the
  caveats**; their one-line colour ("unusually accurate", "most
  surprising claims are its most accurate ones") is rhetoric without a
  baseline — noted, not counted as findings.

---

## E. The five worst inflated sentences, rewritten

**1. PRIOR-ART-VERIFY §1 (caused a false fact to be relayed to the
operator):**
> "Straight answer: YES — Donto is a real contemporary competitor in
> the same design space… and it has public source."
Honest: "Donto is a published paper describing a system in the same
design space. Its deployment, scale, and source availability are
author-reported and, at this pass, unverified — the repo claim rests on
search-index results only."

**2. SMOKE-PLAN, Competitive thesis (closing line):**
> "Do that, and Luci2ota is the only one of the three whose claims
> survive its own red team."
Honest: "That sequence would make Luci2ota's shipped binary match its
stated design for the first time. Whether the result survives
red-teaming is unknown until the red team runs against it."

**3. DIFF-3WAY §4, Reading of the table:**
> "…the entire distance between its two overall numbers is one defect
> class: capabilities that exist, pass their tests, and are never
> connected to the binary that ships."
Honest: "The largest contributor to that distance is unconnected
capability (F2/W2). The rest is absence, not disconnection: no agent
adapters, no operator surfaces beyond a CLI, no federation, and no
independent verifier exist yet."

**4. RATING.md, Verdict in one line:**
> "The best-structured single-shot implementation of the Lucidota
> architecture yet produced in one artifact — real cryptography, real
> fail-closed discipline, real adversarial tests…"
Honest: "A single-artifact Lucidota implementation whose cryptography,
fail-closed defaults, and adversarial tests check out at file level —
with a GO-50 board that matches no canonical source, a binary that
bypasses its own runtime, and a verify that reports PROVEN on an empty
log. No comparison against other single-artifact attempts was made."

**5. DONTO-AUDIT §8.3, Net read:**
> "…the estate's unclaimed ground is not "evidence-first paraconsistent
> knowledge" (Donto holds it) but that knowledge discipline running on
> deterministic, independently verifiable, merge-governed execution —
> and Donto's unexamined flank is that none of its claims can currently
> be checked by anyone but its author."
Honest: "Between these two systems, the observed difference is:
evidence-anchored bitemporal storage described in Donto's paper and
not built in the estate; deterministic verifiable execution, signed
receipts, and differential testing present in the estate and not shown
in Donto's public materials. Novelty against the wider literature is
not established. Donto's quantitative claims cannot currently be
checked by a third party; the estate's can, and several were checked
tonight."

---

## F. Pattern summary (the hog's one generalisation, labelled as such)

The findings cluster in one place: **the graded, file-level work is
mostly clean; the inflation lives in the layer above it** — verdict
lines, net reads, score tables, and bottom lines, where each synthesis
step tends to drop one hedge from the evidence beneath it (A1 is the
pure case: body hedge → table "PROVEN" → bottom-line fact → parent
relay). Three recurring mechanisms: (1) judgement scores printed with
measurement precision (B2, B6, B11); (2) superlatives and priority
claims whose comparison set was never examined (B1, B8, B9, A7);
(3) verification vocabulary ("verified by construction", "acceptance",
"convergence", "textbook") applied to reading-and-tracing work (B3,
B4, B12, B13). The corpus already contains its own antidote, in
SMOKE-PLAN §P2's caveat and CENSUS's caveats section: state the
evidence tier in the summary sentence itself, and let no summary claim
a property its section did not measure.
