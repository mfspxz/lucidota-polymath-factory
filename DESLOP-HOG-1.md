# DESLOP-HOG-1 — kernel-bench corpus audit

Scope read in full: INDEX.md, PROGRAMME.md, PLAN.md, VERIFY-A.md, VERIFY-B.md,
GRAPH-AS-APP.md, SOURCE-AUDIT.md, RUSTGRAPH-RE.md, graphapp/BUILD-REPORT.md,
graphapp/src/lib.rs (the crate's own doc header), plus GRAPHAPP-FIXTURES.md and
DIFF-PAGERANK.md from polymath-factory. Artifact measured: graphapp is now
4,075 lines of Rust source (merge.rs 1,872 + selfcorrect.rs 591 landed after
the build report was written) with 6 test files; at build-report time it was
~1,420 lines / 12 tests.

General verdict: this corpus is *less* sloppy than average — SOURCE-AUDIT and
RUSTGRAPH-RE already deflate the source projects' own marketing, and the
fixtures/diff reports are number-first. The slop that remains concentrates in
three places: (1) the word **"equivalence"** doing work no measurement did,
(2) the journal described as stronger than the same corpus proves it is,
(3) stale self-measurements in BUILD-REPORT's header that no longer describe
the crate. Findings below.

---

## Findings

### RUSTGRAPH-RE.md

**F1 — Purpose (line 5).** Verbatim: *"Build brief for a semantically
equivalent implementation."*
Why slop: equivalence to a proprietary system cannot be established from
artifacts; the same document lists 14 unknowns (§14) including journal
format, overflow behaviour, and header layout. You cannot be semantically
equivalent to a system whose semantics are partly UNKNOWN.
Verdict: **DEFLATE** → "Build brief for an implementation of the documented
semantics. Where the artifacts are silent, the choice is flagged as ours."

**F2 — §8.** Verbatim: *"it is the deepest consequence of the tick design:
**synchrony collapses the HLC to a counter.**"*
Why slop: "deepest" is an unranked superlative doing rhetoric, not analysis;
the underlying claim is tagged INFERRED and is fine without the crown.
Verdict: **DEFLATE** → "a direct consequence of the tick design: synchrony
reduces the HLC to (tick, logical, actor)."

**F3 — §3.3 heading.** Verbatim: *"The pseudocode lies by simplification"*
Why slop: "lies" imputes intent to a schematic; the section's own content
shows a simplification forced by cooperative-launch limits.
Verdict: **RENAME** → "The pseudocode simplifies the thread mapping."

**F4 — §4.2.2.** Verbatim: *"The marketing name 'four-phase' therefore =
Drain, Process, Emit, Commit as logical phases…"*
Why slop: "marketing name" is editorializing; Drain/Process/Emit/Commit are
the paper's own phase names for real code regions — only the barrier count
(2, both in Commit) is the finding.
Verdict: **DEFLATE** → "The four phases are logical phases with only two grid
barriers, both in Commit."

### graphapp/BUILD-REPORT.md

**F5 — Header.** Verbatim: *"The deliverable is **semantic equivalence to
the spec**, measured honestly on this box."*
Why slop: the "spec" is our own reconstruction (F1); what was measured is
conformance on the acceptance fixtures (karate, wiki11, ledger conservation,
determinism across backends). "Semantic equivalence" claims the whole
semantic space; the tests cover the fixtures named in §2 and nothing else.
Verdict: **DEFLATE** → "The deliverable is an implementation of the spec's
stated semantics, checked against the fixtures in §2."

**F6 — Header.** Verbatim: *"a CPU-first, std-only Rust crate (~1,420 lines
of source, 435 lines of tests…)"* and *"Status: all 12 tests pass"*.
Why slop: stale self-measurement presented as current fact. The crate is now
4,075 source lines across 10 modules (merge.rs alone is 1,872) with 36+
tests after hardening. A report whose opening numbers understate the artifact
by ~3× is a wrong measurement, whatever direction it errs in.
Verdict: **DEFLATE** → drop the counts from the header, or restamp the report
with the date and counts it actually describes ("at 2026-11-29 08:52: ~1,420
lines, 12 tests").

**F7 — §1.1.** Verbatim: *"there is no pointer graph anywhere in the
substrate, which is what makes partitioning trivially safe (§1.5)."*
Why slop: "trivially safe" claims a property of partitioning that was never
exercised — §4.8 admits multi-GPU partitioning is "not built"; §1.5's
"partitioning" is in-process contiguous chunking for scoped threads. Index
addressing makes chunking *simple*; nothing distributed was tested.
Verdict: **DEFLATE** → "…which is what makes the in-process range chunking
in §1.5 straightforward. Cross-process/GPU partitioning is not built (§4.8)."

**F8 — §1.8.** Verbatim: *"`ParallelBackend` (backend #1) — scoped threads
over contiguous partitions; the CPU reference implementation proper."*
Why slop: "proper" is grandeur, and it collides with §1.8's own naming two
paragraphs earlier — SequentialBackend is "the differential reference." Two
different backends cannot both be *the* reference; the corpus uses one term
for two roles.
Verdict: **RENAME** → "ParallelBackend — scoped threads over contiguous
partitions." (SequentialBackend keeps "differential reference"; that is the
operator's term and the role it actually plays.)

**F9 — §1.4.** Verbatim: *"**Replay:** a run is replayed by re-executing it;
the journal of the replay must equal the journal of the original, digest for
digest."*
Why slop: re-execution is not replay. The journal cannot reconstruct or
drive a run — §1.4 itself states two paragraphs later that "actor state
cannot be reconstructed from it." Calling re-execution "replay" credits the
journal with a recovery role the same section disclaims.
Verdict: **RENAME** → "**Re-execution check:** a run is re-executed from its
inputs; the new journal must equal the original, digest for digest."

### graphapp/src/lib.rs (crate doc header — ships with the code)

**F10 — lib.rs:11.** Verbatim: *"a hash-chained per-tick journal that makes
every run replayable and auditable."*
Why slop: two unmeasured properties in one clause. "Replayable" — see F9;
the journal is a comparison artifact, not a replay log. "Auditable" — the
chain is unkeyed; per BUILD-REPORT §1.4's own corrected bound, verify_chain
alone does not detect a recomputed rewrite or tail truncation without an
externally pinned anchor. The doc header states the pre-hardening claim the
build report already retracted.
Verdict: **DEFLATE** → "a hash-chained per-tick journal; re-executing a run
must reproduce its journal digest-for-digest, and a caller-pinned anchor
detects truncation or recomputed rewrites."

**F11 — lib.rs:10.** Verbatim: *"HLC causal ordering"* (listed as a
substrate feature).
Why slop: as shipped at build time, message stamps were collapsed to
`(tick−1, ·, ·)` (BUILD-REPORT §4.4) and the receive rule was not exercised
with real stamps — the red team later confirmed exactly this gap (P5). The
header advertises the full mechanism; the build implemented the barrier
degenerate case.
Verdict: **DEFLATE** → "an HLC whose physical component is the tick index
under the barrier (spec §8); full per-message stamps are an API variant,
not the shipped path."

### VERIFY-B.md / INDEX.md (cross-file inflation)

**F12 — VERIFY-B.md:84.** Verbatim: *"Function: 'Domain-specific compute
kernels' | **PROVEN — and understated** | README/docs.rs: **106
GPU-accelerated kernels across 14 domain-specific crates**, built on
RingKernel."*
Why slop: the verdict grades the function claim PROVEN while reproducing
"GPU-accelerated" unchallenged — and SOURCE-AUDIT.md §2 proves from the same
tree that there is **zero `unsafe` and no GPU code at all** in RustKernels
("nothing in this repo touches a GPU"). 106 kernels exist; "GPU-accelerated"
is the author's label, contradicted inside this corpus.
Verdict: **DEFLATE** → "106 kernels across 14 domain crates — PROVEN as a
count. 'GPU-accelerated' is the author's label: no GPU code exists in the
tree (SOURCE-AUDIT §2)."

**F13 — INDEX.md.** Verbatim: *"VERIFY-A.md — RingKernel/FMAG/HVM2 claims vs
repos: all PROVEN exact"*
Why slop: only the *file counts* are exact. VERIFY-A itself carries graded
verdicts and caveats (HVM2's MIPS figures are "their numbers"; RingKernel's
wgpu/Metal is scaffold by admission). "All PROVEN exact" promotes every
claim in the file to the strongest grade the file gives any of them.
Verdict: **DEFLATE** → "VERIFY-A.md — RingKernel/FMAG/HVM2 claims vs repos:
file counts exact; remaining claims graded per claim."

### PLAN.md

**F14 — §3.** Verbatim: *"Three independent implementations agreeing is the
strongest correctness evidence available short of a published vector."*
Why slop: unranked superlative, and DIFF-PAGERANK later showed the failure
mode it misses — three implementations can share a convention, and one of
the three named families (petgraph) turned out to compute a different fixed
point entirely. Agreement is evidence; "strongest available" is a claim
about all evidence, unmeasured.
Verdict: **DEFLATE** → "Three independent implementations agreeing is strong
correctness evidence short of a published vector."

**F15 — §4.** Verbatim: *"{lexical_link + contains + contains_link} (the
semantic-ish arm, 21,083 edges)"*
Why slop: "semantic-ish" is a hedged coinage for a predicate filter; the
predicates are named in the same sentence, so the nickname adds nothing but
vagueness.
Verdict: **RENAME** → "(the link-predicate arm, 21,083 edges)".

### DIFF-PAGERANK.md

**F16 — Opening line.** Verbatim: *"The factory's favourite combination made
real: independently defined semantics, multiple execution representations,
equivalence proven (or disproven) by differential execution."*
Why slop: "favourite" and "made real" are pure flourish — no referent, no
measurement. (The rest of the sentence is accurate, and the report's body is
the most disciplined in the corpus.)
Verdict: **RENAME** → "One reference implementation, written from the
mathematical definition, against every PageRank the estate and its
candidates actually ship." (The report's own second sentence — use it as
the first.)

### SOURCE-AUDIT.md

**F17 — §1, Sprawl.** Verbatim: *"This is an enterprise platform wearing a
GPU-kernel core; none of the GPU claims depend on most of it."*
Why slop: metaphor where the plain statement is stronger and already in the
same paragraph — a 58k-line core containing S3 storage, auth, alerting, and
a 3,338-line observability module around a queue/HLC/kernel centre.
Verdict: **DEFLATE** → "ringkernel-core is 58k lines; the GPU mechanism
(queues, HLC, mapped buffers, CUDA kernels) is a small part of it. The rest
is cloud storage, auth, alerting, and observability that no GPU claim
depends on."

---

## Terms audited and KEPT (not slop)

- **"substrate"** — the paper's own word (its title: *A GPU Dataflow
  Substrate…*), used with attribution throughout. KEEP.
- **"reference implementation"** for the CPU build — the operator's own
  framing (his 02:41 CST directive: the CPU build IS the reference
  implementation for future backends), and the differential tests give it
  operational content. KEEP (but see F8: one reference, not two).
- **"Graph as App", "living networks", Drain→Process→Emit→Commit,
  "Thm 5.1"** — Ivertowski's title, terms, and phase names, quoted as his.
  KEEP.
- **"one tick ≡ one damped power iteration… an identity rather than an
  approximation"** (BUILD-REPORT §1.2) — this one survives: snapshot
  isolation plus the commit rule make it exact by construction for the
  PageRank class, and the karate/wiki11 fixtures measure the consequence.
  KEEP.
- **"the pseudocode lies by simplification"** was the only RUSTGRAPH-RE
  rhetoric flagged; the document's PROVEN/INFERRED/SPECULATIVE/UNKNOWN
  tagging is the anti-slop mechanism of the corpus and the audit found no
  instance of a PROVEN tag on an unmeasured claim inside it. KEEP the
  tagging discipline.
- **GRAPHAPP-FIXTURES.md** — no findings. Every claim carries its fixture,
  tolerance, and the cost of the variant ("O(N) messages per dangling vertex
  per tick… That is the price"). This is the register the rest should be
  written in.

---

## The 5 worst inflated sentences in the corpus

**1. RUSTGRAPH-RE.md, Purpose.**
> "Build brief for a semantically equivalent implementation. An engineer
> should be able to implement the substrate from this document alone."

Honest rewrite: "Build brief for an implementation of the semantics the
artifacts document. Fourteen points the artifacts cannot determine are
listed in §14; on those, this document states a choice and flags it as
ours." — Equivalence to a closed system with an unknown journal format,
unknown overflow behaviour, and an unknown 64-byte header layout is not a
claim any reconstruction gets to make.

**2. BUILD-REPORT.md, header.**
> "The deliverable is *semantic equivalence to the spec*, measured honestly
> on this box."

Honest rewrite: "The deliverable is an implementation of the spec's stated
semantics. What was measured: the §2 fixtures pass, and journal digests are
identical across backends and thread counts." — The spec is our own
reconstruction of a proprietary system; "equivalence" to it is equivalence
to our own document, which is circular as a headline.

**3. graphapp/src/lib.rs.**
> "…a hash-chained per-tick journal that makes every run replayable and
> auditable."

Honest rewrite: "…a hash-chained per-tick journal. Re-executing a run from
its inputs must reproduce the journal exactly; the journal cannot
reconstruct actor state, and detecting a recomputed rewrite requires a
caller-pinned anchor." — Both halves of the original are contradicted by
the build report's own §1.4.

**4. BUILD-REPORT.md §1.1.**
> "Addressing is index arithmetic throughout; there is no pointer graph
> anywhere in the substrate, which is what makes partitioning trivially
> safe (§1.5)."

Honest rewrite: "Addressing is index arithmetic throughout; there is no
pointer graph in the substrate, which makes the in-process range chunking
of §1.5 straightforward. No cross-process or multi-GPU partitioning is
implemented." — "Trivially safe" grades an unbuilt feature.

**5. VERIFY-B.md.**
> "Function: 'Domain-specific compute kernels' — PROVEN — and understated…
> 106 GPU-accelerated kernels across 14 domain-specific crates, built on
> RingKernel."

Honest rewrite: "Function: domain-specific compute kernels — 106 kernels
across 14 domain crates, counted in the tree. 'GPU-accelerated' is the
author's description; the tree contains no GPU code (SOURCE-AUDIT §2), so
the kernels as shipped execute on CPU." — A PROVEN verdict stamped on a
phrase the same corpus disproves is the single worst grading failure in
kernel-bench.

---

*Method note: no source files were edited. Counts cited (4,075 source
lines; 36+ tests) were measured from the tree at audit time and include
the merge/selfcorrect modules that landed after BUILD-REPORT was written —
which is itself finding F6.*
