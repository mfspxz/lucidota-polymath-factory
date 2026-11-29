# SIGNED-ERRATA — append-only errata on the three BLOCKED-SIGNED files

Date: 2026-11-29. Operator decision (2026-11-29): the three signed files
whose deslop verdicts were BLOCKED-SIGNED in DESLOP-APPLIED.md §3 receive
append-only dated errata — the PRIOR-ART-VERIFY pattern. Original text
untouched, signature sidecars untouched, nothing re-signed.

Method: for each file, one errata block headed "ERRATA — 2026-11-29
(append-only; original text and signature unchanged; operator-directed)"
was appended at end of file. Integrity proof: the pre-errata body is a
strict byte prefix of the post-errata file — `head -c <original size>`
of each appended file hashes to the original sha256 exactly (table
below).

## 1. REDTEAM-WAVE2.md (~/workspace/polymath-factory/)

Source verdict: DESLOP-HOG-2, finding #15 (DEFLATE / RENAME).

Phrases corrected (3):
- §4: "ORL1 round 2 is the cleanest work of the night: both fixes held
  on every boundary constructed." → superseded by "ORL1 round 2: both
  fixes held on every boundary constructed in §2." (ranking withdrawn;
  the comparison set was three targets, two chosen because suspect).
- §1.5: "It is scaffolding wearing a proof." → superseded by the plain
  statement: the HLC receive rule was never exercised with real stamps;
  `hlc_logical` at commit equals the per-tick message count.
- §Mandate: "Politeness was treated as a failure mode." → withdrawn as
  self-dramatizing, no factual content.

Errata appended: **1,435 bytes** (21,896 → 23,331).

## 2. DIFF-PAGERANK.md (~/workspace/polymath-factory/)

Note: DESLOP-APPLIED.md lists this file under kernel-bench; it lives in
polymath-factory. Its `.sig` sidecar is here with it.

Source verdict: DESLOP-HOG-1, finding F16 (RENAME).

Phrase corrected (1):
- Opening line: "The factory's favourite combination made real:
  independently defined semantics, multiple execution representations,
  equivalence proven (or disproven) by differential execution." →
  superseded by the report's own second sentence as the opening: "One
  reference implementation, written from the mathematical definition,
  against every PageRank the estate and its candidates actually ship."

Errata appended: **893 bytes** (8,327 → 9,220).

## 3. FINDINGS-CONSOLIDATED.md (~/workspace/luci2ota-audit/)

Source verdicts: DESLOP-HOG-4, findings B2 and B4 (DEFLATE).

Phrases corrected (2):
- (B4) Heading "Ratings convergence" + "Audit 1 overall 7.0 · Audit 2
  overall 6.5 · Consolidated: **6.5/10**" → superseded by heading
  "Score comparison" and the hog's text: the register adopts 6.5
  because the composition-layer findings support the lower assessment;
  the two audits were not independent scorers using a shared rubric.
- (B2) "the architectural thesis (9.5) and core primitives (8.5) stand
  in both." → superseded: the decimals are judgements without a
  rubric, weights, or scorer variance, resting on reading alone; the
  9.5 is withdrawn as a number (unrealized designs get no number, per
  DIFF-3WAY's corrected form); future citations use ladder states.

Errata appended: **1,683 bytes** (8,102 → 9,785).

## Signature status

| File | Original size | Original sha256 | Prefix hash after append | .sig sidecar | wsign verify before | wsign verify after |
|---|---|---|---|---|---|---|
| REDTEAM-WAVE2.md | 21,896 | 747e5a0d157f49466e… | matches original exactly | untouched (152 B) | OK | INVALID — see note |
| DIFF-PAGERANK.md | 8,327 | d3697cba79c68acc2b… | matches original exactly | untouched (152 B) | OK | INVALID — see note |
| FINDINGS-CONSOLIDATED.md | 8,102 | 74aa66a6ce7a4bd6239… | matches original exactly | untouched (152 B) | OK | INVALID — see note |

Note, stated plainly: the wsign signature covers the whole original
file, so any append — errata included — makes whole-file verification
fail. That is the inherent cost of the append-only pattern on a signed
file, and it was the operator's chosen trade (signatures untouched over
re-signing). The signature continues to attest the original body, and
that body is provably intact: each file's first N bytes hash to the
signed sha256 exactly. Anyone verifying should check the prefix hash
above, then read the errata as the superseding record.

Not in scope, unchanged: SHEAF-H1-PROTOCOL (hash-frozen
pre-registration, hog-3 D3-17) — it has no signature and its freeze is
its own hash record in SHEAF-H1-RESULTS.md; no errata was directed for
it in this mission.
