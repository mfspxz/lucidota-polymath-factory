# DESLOP HOG 3 — design/programme layer: assistant-coined names & inflated claims

Scope: PROGRAMME.md, WAVE-2.md, WRECK-MERGE-DESIGN.md,
WRECK-MERGE-ADDENDUM-1.md, ALMANAC.md, ALMANAC-QUEUE.md,
SHEAF-H1-PROTOCOL.md, SPIKE-SELFCORRECT.md, DIG-LUCI-TRIO.md,
DIG-ELASTIC-RATMAZE.md. The operator's coinages (Tuner's Almanac, the
rediscovered register names, "close counts") and literature terms
(Belnap–Dunn, ATMS, bigraph vocabulary) are excluded as targets, per
brief. Report only; no source file edited.

**Headline:** Part 1 of WRECK-MERGE-DESIGN (the archaeology) is clean —
source-cited, self-deflating, grades recorded evidence as recorded.
The slop concentrates exactly where the evidence stops: **Part 3 and
the two DIG files' synthesis sections**, where unbuilt designs acquire
a full fantasy vocabulary — capsule, seam, sloppy tier, Subtle Knife
corpus — that reads as shipped capability. One design sentence
(§3.3, seam = BOTH) is not merely inflated but **contradicted by the
operator's own Addendum 1**, and nobody went back to fix the body.

---

## Findings

### D3-01 — "sloppy tier" (WRECK-MERGE-DESIGN Part 3 title, §3.4, §3.5; ALMANAC-QUEUE "Cut / seam / opinion capsules")

Verbatim: `# PART 3 — CUT, SEAMS, OPINIONS (the sloppy tier)` ·
`## 3.4 The sloppy tier's semantics — ATMS contexts, bounded recompute` ·
`The sloppy policy is data, pinned in the capsule`.

Why slop: the worst naming act in the set, because it **replaced the
operator's own coinage**. The design's Part 3 preamble quotes his
framing: a *"close counts" tier*. The assistant then renamed his term
to "sloppy" throughout (~15 uses). Worse, the word is backwards: the
design specifies bounded approximation with the bounds recorded in
every output's provenance and a hard confidence ceiling — the opposite
of sloppiness. "Sloppy" describes carelessness; the mechanism is
*declared, bounded error*.

Verdict: **RENAME** → **approximate tier** (plain term). If a flavour
word is wanted, the operator's "close-counts tier" outranks ours —
restore his.

### D3-02 — "capsule" / `Capsule` (WRECK-MERGE-DESIGN §3.1, struct block; ~20 uses in Part 3)

Verbatim: `**The capsule** (cf. the rediscovered **luci-cell**, WORK-037…)` ·
`Capsule { actors: …, journal_head: …, interface: […], boundary: …, policy_hash: … }`.

Why slop: rubric (d) — the literature already names this object. A cut
place with its severed links retained as outer names **is** a bigraph
with an interface (an open bigraph); the design itself says so in the
same section ("in bigraph terms, its outer names"). Having cited the
real term, it keeps the sci-fi noun. "Capsule" also imports guarantees
the spec doesn't make: sealed, self-contained, sterile — while §3.1
itself contemplates capsules *sharing* actors (Bigraphs with Sharing).
The metaphor promises hermetic isolation the algebra explicitly
doesn't.

Verdict: **RENAME** → **detached subgraph export** in prose; where the
bigraph reading is in force, **open component (place + interface)**.
Short noun where one is unavoidable: "component".

### D3-03 — "seam" / `SeamRecord` (WRECK-MERGE-DESIGN §3.2; title line 1)

Verbatim: `# WRECK-MERGE — …; CUT / seams / opinions` ·
`Every cut writes a **SeamRecord** into the parent journal`.

Why slop: two names for one object inside a single document. §3.1
calls the severed-link set the capsule's **interface** (the bigraph
term, correct); §3.2 renames the record of that same boundary a
"Seam". A seam is a tailoring metaphor (where two fabrics join); the
plain and literature terms — boundary, interface — were already in the
author's hand one section earlier. Dual naming is the classic slop
tell: each new noun makes the design look like it has more machinery
than it does.

Verdict: **RENAME** → **BoundaryRecord** (fields unchanged: cut
boundary values + rejoin deltas + disposition). "Interface" for the
edge set, per §3.1 and bigraph usage.

### D3-04 — "journal citizen" (WRECK-MERGE-DESIGN §3.2; SPIKE-SELFCORRECT limit 5)

Verbatim: `A seam is not metadata about the graph — it is a
journal citizen of the same standing as a decision record.` ·
SPIKE: `**Corrections are host events, not graph citizens.**`

Why slop: personification doing status work. Records don't have
citizenship or standing; the sentence inflates "we will write this
record type into the journal" into a constitutional claim — for a
record type in an unbuilt design. The SPIKE use is the same decoration
in negative form.

Verdict: **DEFLATE** → "SeamRecord is a journal record type, written
on every cut and completed on every rejoin, like DecisionRecord."
SPIKE: "corrections are host-injected events; the journal records
state changes, not the corrections themselves" (which is what the
spike's own next sentence already says, plainly).

### D3-05 — "A seam with a real Δ is a BOTH awaiting governance" (WRECK-MERGE-DESIGN §3.3) — INFLATED *AND SUPERSEDED*

Verbatim: `**A seam with a real Δ is a BOTH awaiting governance**: two
contexts hold evidence-backed, incompatible values for what the link
graph says is one boundary; the seam record is the BOTH made visible`.

Why slop: rubric (b)+(c), plus an internal contradiction the factory
never reconciled. WRECK-MERGE-ADDENDUM-1 (operator refinement, same
night) states the opposite: "A nonzero seam Δ is NOT automatically a
contradiction. **Both** (contested) requires incompatible evidence
about the *same proposition* under *equivalent conditions*." The body
text still asserts the pre-refinement claim, in bold. A boundary-value
mismatch between different times/scopes/abstraction levels is
context-divergence, not a Belnap–Dunn BOTH; calling it one manufactures
contradictions the evidence model was explicitly designed not to
manufacture.

Verdict: **DEFLATE + CORRECT** → "If boundary values differ at rejoin,
the BoundaryRecord is marked Finding and neither value is modified.
Whether the difference is a contradiction (BOTH) is decided only after
the context-equivalence check (Addendum 1)."

### D3-06 — "the Subtle Knife corpus" / "the Subtle Knife property" (WRECK-MERGE-DESIGN §2.4, §2.5 misfit 2, test T6)

Verbatim: `The Subtle Knife corpus is exactly the stack of superseded
incumbents.` · `the Subtle Knife corpus is proposals + decisions, kept
whole` · `(The Subtle Knife property, tested as a property.)`

Why slop: DOC-004 "Subtle Knife" is the operator's register name and
not a target. But baptising an *unbuilt journal subset* with it is
assistant synthesis: a byproduct (proposals + decisions in a log) gets
a fantasy proper name, and then a *test property* gets named after the
knife. T6 tests log completeness — a plain, checkable property that
needs no mythology. Three uses, each making a log file sound like an
artifact class.

Verdict: **RENAME** → "proposal/decision log"; T6 →
**T6 REJECTION-LOG-COMPLETE**. The register name stays in the register.

### D3-07 — "falls out of the journal for free" (WRECK-MERGE-DESIGN §2.0)

Verbatim: `and the correction history the spike listed as missing
(its limit #5) falls out of the journal for free.`

Why slop: rubric (b)+(c). Nothing falls out and nothing is free:
§2.6 scopes the actual work (one new type, one pure function, one new
journal event kind, driver re-pointed). In a design document, "for
free" is where the unbuilt parts hide.

Verdict: **DEFLATE** → "correction history would be recorded once
proposals and decisions are journal event kinds (scoped in §2.6); the
spike does not have them."

### D3-08 — "Self-Correcting Knowledge Graph" (SPIKE-SELFCORRECT title + status line)

Verbatim: `# SPIKE — Self-Correcting Knowledge Graph (WAVE2-7)` ·
`**Status: built, tested, measured.** A minimal working demonstration
of the WAK primitive…`

Why slop: two unearned words. **"Self-"**: corrections are
host-injected `Correct` messages; the graph corrects nothing itself —
the file's own limit 5 says so. **"Knowledge"**: the artifact is a
synthetic DAG of integer folds mod 1009 over seeded random values.
There is no knowledge in it, no semantics, no representation of
anything. The honest name is the mechanism: version-gated recompute
over a dependency DAG. The measured results (401/1,280, 0 outside the
cone, oracle-equal) are real and need no costume.

Verdict: **DEFLATE** → title: "SPIKE — version-gated cone recompute
on the graphapp substrate (host-injected corrections; WAK-shaped
invalidation conditions)".

### D3-09 — "Partial functional heirs" (DIG-LUCI-TRIO §Per item ×3; echoed WRECK-MERGE-DESIGN §3.1)

Verbatim: `- **Partial functional heirs (different names, real code):**` (×3) ·
verdict paragraph: `a set of *unrelated-name* implementations in
today's estate that each cover part of one trio member's job`.

Why slop: the file contradicts itself. "Heir" asserts descent —
lineage from the named design to the code. The dig's own verdict says
the implementations are *unrelated-name* and establishes only
functional overlap; no descent was shown or could be (the trio is
name-only). "Heirs" smuggles a genealogy into a coverage statement,
and WRECK-MERGE §3.1 then inherits the word ("its partial heirs are
luci2ota's CAS port…").

Verdict: **RENAME** → **partial functional analogues** (all four uses).

### D3-10 — "the missing compiler" / "interface story" (DIG-LUCI-TRIO §Composition relevance 1, verdict, bottom line)

Verbatim: `luci-abi is the missing compiler between the manifest
(which exists) and the skill / WIT / schema / test-vector projections` ·
`The trio is a design sketch for the interface story` ·
`As the estate's interface story, yes`.

Why slop: rubric (b). No compiler exists, none was specced; what
exists is a manifest schema and two generator functions. "The missing
compiler" makes an absence sound like a identified component awaiting
assembly. "Interface story" is narrative vocabulary for what the file
itself states better elsewhere: a gap list.

Verdict: **DEFLATE** → "a manifest-to-projection generator that does
not exist yet (today's projections are separate code paths over
related sources — the file's own §luci-abi finding)". Drop "interface
story"; say "interface gap list".

### D3-11 — "the estate's recurring shape" / "embryonic" (DIG-ELASTIC-RATMAZE §2, §4.2)

Verbatim: `Consistency-gated admission + residual ledger is the
estate's recurring shape for "abstraction with an audit trail."` ·
`H1's hypothesis … in embryonic, degenerate form`.

Why slop: rubric (c). "Recurring" is a frequency claim supported by
exactly one recovered pipeline (E3). One instance is an instance.
"Embryonic" is a growth metaphor implying the degenerate case is an
early stage of the real thing — nothing shows development in that
direction; the same file has the precise phrase already: "sheaf
machinery at its most trivial instantiation". Use the precise one.
(Minor, same file §5: "whose transferable gift to H3" — a control law
is not a gift; "transferable element" suffices.)

Verdict: **DEFLATE** → "the shape of the one recovered pipeline:
consistency-gated admission + residual ledger"; "in trivial
instantiation (identity restriction maps over two halves of one
tensor)".

### D3-12 — "replayable proof" (ALMANAC Entry 4)

Verbatim: `**Reach for it when:** you need graph execution whose
result is a *replayable proof*, not a sample: same inputs ⇒ same
journal digests, sequential or parallel, even under mailbox overflow.`

Why slop: rubric (c), self-refuting within the same entry. Entry 4's
own failure-mode list states the journal chain is **unkeyed**
(fabrication and rewrite-with-recomputed-digests pass `verify_chain`)
and the state folds are **incomplete** (fields omitted per class). A
recomputable unkeyed digest chain proves two runs agree with each
other; it proves nothing to a third party without a pinned anchor.
"Proof" is the one word this programme's evidence discipline exists
to ration.

Verdict: **DEFLATE** → "a replayable record: same inputs ⇒ same
journal digests across backends. Authenticity requires a pinned
anchor held outside the artifact (see failure modes)."

### D3-13 — "This is the programme's memory" (ALMANAC preamble)

Verbatim: `*Stood up 2026-11-29 by operator order. This is the
programme's memory: what was actually run, what it did, and what its
knobs do — measured.*` · `A tuner who only knows the happy path has a
brochure, not an almanac.`

Why slop: mild but real. Six seeded entries in a results log is not a
programme's memory; the sentence grades the book by its aspiration.
The brochure line is rhetoric decorating a rules header whose rules
1–4 are otherwise admirably plain. (The file's *rules* are the
anti-slop standard for the whole set — entries only from measured
runs, literature never as numbers. The preamble should live up to
them.)

Verdict: **DEFLATE** → "Standing reference of measured runs: what was
executed, on what dataset, with what result." Cut the brochure line
or move it to a colophon.

### D3-14 — "the factory's favourite combination" (ALMANAC-QUEUE, FMAG×HVM2 item)

Verbatim: `compile equivalent operations into several execution
representations, select smallest/fastest under one semantics (the
factory's favourite combination; PageRank instance done, general form
open)`.

Why slop: rubric (c). A preference is asserted for a collective ("the
factory") with no measurement and no decision record — one PageRank
instance does not make a favourite. This is vibes in a queue whose
own header promises "an item advances only on executed evidence".

Verdict: **DEFLATE** → delete the parenthetical, or attribute it
honestly: "(assistant's pick; one instance run)".

### D3-15 — "This is the border crossing; it is not sloppy." (WRECK-MERGE-DESIGN §3.5 item 2)

Why slop: pure decoration — a customs metaphor stapled to an
exactness requirement, and it leans on the D3-01 coinage besides.
The requirement (boundary values compared exactly at rejoin) is
important enough to state without costume.

Verdict: **DEFLATE** → "This check is exact." (Also §2.2 item 6:
recompute "stays as the referee" — personification, minor; →
"stays as the differential oracle", the term the same paragraph
already uses.)

### D3-16 — WAVE-2 title: "the last load-up"

Verbatim: `# WAVE 2 — the last load-up, executed (2026-11-29, Zack's order)`.

Why slop: minor. "Load-up" is locker-room filler in the slate of
record for 26 workflows; nothing in the file explains what was loaded
or why it is last. The body of WAVE-2 is otherwise disciplined
(baseline → preregistered criteria → ternary verdict is stated as
method, and items are honestly marked queued vs dispatched).

Verdict: **DEFLATE** → "WAVE 2 — workflow slate (2026-11-29)".

### D3-17 — SHEAF-H1-PROTOCOL: two small stains on the control case

Verbatim: `## 0. Claim bound (hard-tail closure, in this protocol's
own words)` · kill criterion 3: `the H¹ selling point is DEAD`.

Why slop: minor. "Hard-tail" is undefined jargon where the section's
own content is plain (the resolved stratum is in; the unresolved mass
is out, and why). "Selling point" is marketing vocabulary inside a
kill criterion. The protocol is otherwise the cleanest document in
the set — frozen thresholds, answer-key exclusions, circularity
named and closed, claim bound stated before results. Cited here so
the hog's standard is visible: this file is what the others should
read like.

Verdict: **DEFLATE** → "Claim bound (excluded-stratum statement)";
"the H¹ localisation claim is DEAD".

---

## KEEP — with reasons (the hog is calibrated, not hungry)

- **"cone"** (SPIKE, WRECK-MERGE §2.2, ALMANAC Entry 3). KEEP.
  Defined operationally on first use (downstream reachable set under
  dependency edges), measured exactly (401 of 1,280; 0 recomputes
  outside), and it is the term of art in incremental-computation/TMS
  usage for an affected region. The metaphor does work: it names a
  *shape* (everything downstream of a point) that "affected region"
  leaves vague. One condition: ALMANAC Entry 3 uses it bare — add the
  plain gloss "(downstream reachable set)" at first use there.
- **"opinion" / `Opinion`** (WRECK-MERGE §3.3). KEEP. This is the
  literature's term (opinion dynamics on discourse sheaves; Hansen &
  Ghrist's local opinions) and the confidence shape is *cited* from
  Organeyes Oneshot (`model.rs:89–107`), not reinvented — the one
  Part 3 naming decision that follows rubric (d) correctly.
- **"context identity" / CONTEXT-DIVERGENT** (ADDENDUM-1). KEEP.
  Plain, defined by an explicit key tuple `(subject, predicate,
  context)` and a two-step rule. New label, but it names a distinction
  that did not previously exist in the design and cannot be said
  shorter.
- **"governor", "merge proposal", "repair preference"** (WRECK-MERGE
  Parts 1–2). KEEP. "Governor" is Wreck's own source term
  (`wreck-governor`); "repair preference/selection" is the Managed
  MCS / JAIR vocabulary, mapped explicitly in §2.4 rather than
  coined over.
- **PROGRAMME.md as a whole.** No finding. Its load-bearing phrases
  ("dogfood", "reduce protocol", the writer/reader invariant) are
  either the operator's words or industry terms, and the 02:47
  refinement is recorded verbatim with its governing scope stated.
  The charter deflates its own founding aspiration in writing —
  the opposite of slop.

---

## The 5 worst inflated sentences — quoted, rewritten

**W1. DIG-LUCI-TRIO, §Composition relevance 2.**
> "The composition writes itself: speculative DAG = a graphapp run
> whose emissions are held at Commit; approval = the host membrane's
> existing approve-before-effect; outcome-unknown = ORL1
> effect-state. Three existing pieces, one missing junction (the
> hold-at-commit gate)."

Three "=" signs assert equivalences between systems never connected,
built, or tested — and the sentence then admits the central piece
doesn't exist. Compositions that write themselves don't need
junctions built.
**Honest rewrite:** "A future build could combine three existing
pieces — graphapp's next-tick delivery, the host membrane's
approve-before-effect check, and ORL1's effect-state log. None was
designed for this use, and the junction (holding emissions at commit
pending approval) does not exist."

**W2. WRECK-MERGE-DESIGN §3.3.**
> "**A seam with a real Δ is a BOTH awaiting governance**: two
> contexts hold evidence-backed, incompatible values for what the
> link graph says is one boundary; the seam record is the BOTH made
> visible, and a Part 2 selection is its resolution."

Contradicted by Addendum 1 the same night (Δ ≠ BOTH without
context equivalence); "made visible" and "awaiting governance" dress
a value mismatch as a metaphysical event.
**Honest rewrite:** "If the two sides' boundary values differ at
rejoin, the BoundaryRecord is marked Finding and neither side's value
is modified. Whether the difference is a contradiction (Belnap–Dunn
BOTH) is decided only after the context-equivalence check in
Addendum 1; differing time, scope, or abstraction level records
CONTEXT-DIVERGENT instead."

**W3. ALMANAC, Entry 4.**
> "**Reach for it when:** you need graph execution whose result is a
> *replayable proof*, not a sample: same inputs ⇒ same journal
> digests, sequential or parallel, even under mailbox overflow."

Refuted by the same entry's failure modes (unkeyed chain, incomplete
folds). Digest equality between two of your own runs is not a proof
to anyone else.
**Honest rewrite:** "Reach for it when: you need executions that
replay to identical journal digests across backends and thread
counts, including under mailbox overflow. The journal is an unkeyed
hash chain: it shows two runs agree; authenticity needs a pinned
anchor held outside the artifact (failure modes, below)."

**W4. WRECK-MERGE-DESIGN §2.0.**
> "What changes from the spike: corrections stop being raw host
> injections racing each other, and become governed, journal-recorded,
> conflict-checked proposals — and the correction history the spike
> listed as missing (its limit #5) falls out of the journal for
> free."

A design paragraph narrating unbuilt behaviour in the present tense
("become governed, journal-recorded, conflict-checked"), topped with
"for free".
**Honest rewrite:** "Under this design, corrections would stop being
raw host injections and would instead be proposals the governor
selects among, with proposals and decisions recorded as journal event
kinds. That would also record the correction history the spike lists
as missing (limit #5). None of this is built; §2.6 scopes the
smallest slice."

**W5. DIG-LUCI-TRIO, Bottom line.**
> "Load-bearing? As implementations, no — there is nothing to load.
> As the estate's interface story, yes: the Admission Law already
> mandates luci-abi's output, graphapp's commit point is already
> luci-effect's junction, and luci-cell names the actor+CAS+binding
> composition that three separate subsystems each hold one leg of."

"Nothing to load" — then a "yes" balanced on the word "story", two
"already"s doing evidentiary work, and a one-line register entry
credited with "naming" a composition. A gap list is a gap list.
**Honest rewrite:** "Load-bearing as implementations: no — there is
no code under any of the three names. The dig's usable output is
three gap lists and one build recommendation: extend the existing
organelle-manifest + surface-mcp generation toward the projections
WORK-038 lists, because the Admission Law requires generated skills
that nothing currently generates."

---

## Pattern, in one paragraph

The slop is not random: it appears precisely at the boundary where
recovered/measured material ends and design begins, and its function
is to make that boundary invisible — unbuilt machinery gets proper
names (Capsule, SeamRecord, Subtle Knife corpus), present-tense
narration ("become governed", "falls out"), and status metaphors
(citizen, border crossing, proof) so a design document reads with the
authority of the source-graded archaeology in its own Part 1. The
fix is mechanical and already demonstrated inside the set:
SHEAF-H1-PROTOCOL and WRECK-MERGE Part 1 name things after the
literature or the source, state claim bounds before results, and let
unbuilt things sound unbuilt. Apply that register to Part 3 and the
DIG syntheses and most of this report evaporates.
