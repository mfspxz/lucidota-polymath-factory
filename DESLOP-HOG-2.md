# DESLOP-HOG-2 — naming & inflation audit, Polymath Factory round reports + testwire

Scope audited: CENSUS.md, ROUND-ORL1-1.md, ROUND-ORL1-2.md, ROUND-ORGANEYES-1.md,
PROPAGATE-PATTERNS-1.md, CLASS-TRUST-ANCHOR.md, REDTEAM-WAVE2.md, VERIFY-ORL1-R2.md,
GRAPHAPP-HARDEN.md, and ~/workspace/testwire/ (README.md, RESULTS-2026-11-29.md,
manifest.json, results/*/summary.md + receipts).
CLASS-FIX-1.md does not exist — only classfix-*.log files are on disk, so the class-fix
lane's claims could not be audited; a lane with logs but no report is noted, not graded.

Method: every flagged term was checked against the artifact it names (source lines,
test counts, instance counts) as cited inside the reports themselves. Operator's own
words (the writer/reader invariant sentence, his acceptance criteria, his verdicts)
were not targeted. Verdicts: RENAME (plain term exists), DEFLATE (claim shrinks to its
evidence), KEEP (name earns its scope — reason given).

Headline: the reports' bodies are mostly careful — hedges, bounds, and UNKNOWNs are
usually present. The slop concentrates in **titles, headings, class names, and bottom
lines**: the sentence most likely to be quoted is routinely one size larger than the
evidence under it.

---

## Findings

### 1. CLASS-TRUST-ANCHOR.md — the class name itself
- **Verbatim:** title "CLASS: SELF-ASSERTED TRUST ANCHOR — defect-class sweep"; §Bottom line: "The class is real: two of three cited instances are present verbatim in local source, and the third is present in its empty-evidence half…"
- **Why slop:** a "class" asserting a systemic pattern, from **n=3 instances that were
  pre-selected because the capability map had already flagged them** — selection on the
  dependent variable. Worse, the "class" bundles two distinct defects — (A) key read
  from the artifact, (B) empty-evidence pass — which co-occur in only 2 of the 3
  instances; REP-21 has (B) only, and only for one field. Two defects that sometimes
  travel together are not one class.
- **Verdict: DEFLATE.** Replacement name: "Two verifier defects — artifact-supplied
  verification key; empty-evidence pass. 3 instances audited: 2 with both, 1 with one."

### 2. PROPAGATE-PATTERNS-1.md — "class" from two instances
- **Verbatim (§Bottom line):** "The ORL1 defect was not an ORL1 quirk — it was a
  *class*, and the class had exactly one more live instance…"
- **Why slop:** the report's own score line says 12 sites audited, 3 defects found.
  The specific UTF-8 defect (P2) had exactly **2 instances in total** (ORL1 +
  dispatch-fabric). Two occurrences of the same bug in a mirror and its original is a
  repeated defect with an obvious copying explanation — it does not need, and has not
  earned, the word "class," which implies a pattern independent of provenance.
- **Verdict: DEFLATE.** Replacement: "the same defect, in the production original the
  mirror was copied from (2 instances among 12 sites audited)."

### 3. PROPAGATE-PATTERNS-1.md — "patterns," "propagation"
- **Verbatim:** title "PROPAGATE-PATTERNS-1 — ORL1 correction patterns across the
  estate"; header "Patterns (proven in `organelle-host/src/receipt_log.rs`, commit
  `c39dd48`)."
- **Why slop:** P1 and P2 are two checks extracted from **one** fix in **one** file.
  Calling them "proven patterns" at the top of the very report that goes looking for
  their second instance inverts the order of evidence; "propagation across the estate"
  describes a 12-site audit of append/recovery pairs, not the estate (the estate has
  ~74 repos per the capability map).
- **Verdict: RENAME.** Replacement: "Two checks from the ORL1 fixes, applied to 12
  append/recovery sites."

### 4. PROPAGATE-PATTERNS-1.md — superlatives in the clean/defect sections
- **Verbatim:** matrix row "APPLIES-CLEAN — exemplary"; §Defect 3 "P2 at this site is
  APPLIES-CLEAN — the estate's best implementation"; §Clean sites "is textbook P2";
  §Bottom line "in the worst possible place."
- **Why slop:** "the estate's best" is a ranking over the sites where P2 applied at
  all — roughly 4 of the 12 (the rest were NOT-APPLICABLE); "textbook" cites a
  textbook that was never opened; "exemplary" and "worst possible place" are
  applause/alarm words doing no evidentiary work. The underlying facts (proof-ledger's
  `repair()` receipts its own amputation; mneme-raw satisfies the rule as defined) are
  strong enough unadorned.
- **Verdict: DEFLATE ×3, RENAME ×1.** Replacements: "the strongest P2 implementation
  among the sites where P2 applied (4 of 12)"; "satisfies P2 as defined above"; delete
  "exemplary"; "in the production original the mirror was copied from."

### 5. ROUND-ORL1-1.md §2(a) — a performance claim graded PROVEN with no measurement
- **Verbatim:** "### (a) Per-record fsync limits throughput — **PROVEN** (structure);
  magnitude UNKNOWN" … "So the structural claim — one fsync per appended record,
  throughput therefore bounded by fsync latency — is PROVEN from source."
- **Why slop:** what the source proves is that `append` calls `sync_all` once per
  record (receipt_log.rs:142–156). "Limits throughput" is a causal claim about where
  time goes; the same section admits no benchmark exists and none was run.
  Serialization, allocation, and hashing were never timed. The heading asserts the
  conclusion the missing bench was supposed to test. (The operator made exactly this
  correction the same night; the report predates it and was never amended.)
- **Verdict: DEFLATE.** Replacement heading: "(a) One sync_all per appended record —
  present in source. Effect on throughput: UNMEASURED."

### 6. ROUND-ORL1-2.md — the fsync attribution, again, as an aside
- **Verbatim:** "(the two 64 MiB boundary tests each take >60 s under fsync-per-record
  on this box — themselves a data point for the throughput lane)."
- **Why slop:** ">60 s" is the only measured quantity; "under fsync-per-record"
  assigns the cause with zero phase timing. A 64 MiB test also serializes, allocates,
  hashes, and writes 64 MiB. An unmeasured causal aside in a verification report is
  how a guess becomes a cited fact one lane later.
- **Verdict: DEFLATE.** Replacement: "(each took >60 s on this box; the time was not
  broken down by phase, so no cause is assigned)."

### 7. CENSUS.md — pass ratios manufactured from function counts
- **Verbatim (§Paste cross-checks):** "Organeyes **164/164** tests → 164 `#[test]`
  fns counted locally ✔" (same shape for Oneshot 37/37, Clarify Gate 20/20).
- **Why slop:** the census states its own method two pages earlier: "Nothing was
  built or modified." A count of `#[test]` attributes is a count of test *functions*,
  not of passes; writing it as "164/164" borrows the shape of an executed result.
  (ROUND-ORGANEYES-1 later ran them for real — 164 passed — which makes the census
  line retroactively true and still, at the time it was written, unearned.)
- **Verdict: DEFLATE.** Replacement: "164 `#[test]` fns counted locally; pass/fail
  not run in this census (run later: ROUND-ORGANEYES-1)."

### 8. ROUND-ORGANEYES-1.md — title promises a phase the file doesn't contain
- **Verbatim:** title "ROUND 1 — Organeyes + Organeyes Oneshot (BASELINE + CAPTURE +
  DOGFOOD)".
- **Why slop:** the file on disk (7,781 bytes) contains §1 census, §2 baseline,
  §3–§4 capture — and ends mid-sentence in §4.1 ("`out_edges`/`in_edges` are **linear
  scans**:"). There is no dogfood section. A title is a claim about the artifact;
  this one claims a completed third phase that is not in the artifact.
- **Verdict: DEFLATE.** Replacement title: "(BASELINE + CAPTURE — dogfood results are
  not in this file)."

### 9. ROUND-ORGANEYES-1.md §2 — "Four-layer engine"
- **Verbatim:** verdicts table: "Four-layer engine | **PROVEN** | `Layer` = Human /
  Technical / Jurisdictional / Market (model.rs)."
- **Why slop:** the evidence proves a four-variant `Layer` enum. "Engine" is the
  paste's grander word for a bin crate (no lib.rs — the report's own §4 headline)
  whose store is a HashMap + Vec with hand-rolled analytics. Four layers: proven.
  Engine: asserted.
- **Verdict: DEFLATE.** Replacement: "Four `Layer` variants — PROVEN."
- **Counter-check (KEEP):** §3's "panopticon JSONL" looks like a coinage but is the
  crate's own term (`store.to_panopticon()`, "panopticon-schema JSONL" in main.rs).
  Project naming, not assistant naming. **KEEP.**

### 10. GRAPHAPP-HARDEN.md §P4 — "unconditional" conservation
- **Verbatim:** "Fix — the smallest mechanism that makes conservation
  **unconditional**" and "The class doc now states the invariant in its unconditional
  form."
- **Why slop:** the same report (§P4, probe before/after) states the red team's P4/P4b
  probes still print CONFIRMED — classes that don't implement the new `on_dropped`
  callback still destroy value on drops. Conservation is unconditional *inside a
  contract a class must opt into*; the word as used papers over the opt-in. "Smallest
  mechanism" is also an unargued minimality claim (no alternatives were sized).
- **Verdict: DEFLATE.** Replacement: "escrow + drop-return: the shipped Ledger
  conserves exactly with drops active (tests), provided the class implements
  `on_dropped`; classes that don't still lose the dropped amount."

### 11. GRAPHAPP-HARDEN.md — title vs residue
- **Verbatim:** title "GRAPHAPP HARDENING — red-team findings P1–P5 fixed, P6
  equivalence verified."
- **Why slop:** the body's own "Findings NOT closed at this layer" section lists P2c
  still CONFIRMED (by design), the Backend-trait and `generating`-flip hazards still
  open, and P4/P4b probes still CONFIRMED. The body is honest; the title — the part
  that gets quoted — is not. Same disease as Finding 8.
- **Verdict: DEFLATE.** Replacement title: "…P1–P5 addressed (P2c and two contract
  hazards open — see Findings NOT closed), P6 verified at zero drops."

### 12. GRAPHAPP-HARDEN.md §P1 — "defect class," used correctly (contrast case)
- **Verbatim:** "SelfCorrect (scope extension — same defect class, found during the
  fix…)."
- **Why KEEP:** here the word is earned: the instances (4 classes) are enumerated in
  the same section, share one mechanism (a `state_fold` omitting state fields), and
  live in one crate. This is the standard Findings 1–2 fail: same word, but with the
  instance list attached and no independence-from-provenance problem (nobody copied
  SelfCorrect's fold from Ledger's; the omission recurred independently).
- **Verdict: KEEP — with the rule it implies: "class" is permitted only when the
  instances are enumerated alongside and don't share a copying explanation.**

### 13. CLASS-TRUST-ANCHOR.md §Reference implementations — a one-night crate, crowned
- **Verbatim:** "## Reference implementations already in the estate (tonight's
  systems)" … "This is halves (A) and (B) both closed, as a working crate."
- **Why slop:** luci2ota-verifier was written the same night as the sweep. "Reference
  implementation" is a status earned by surviving independent use and audit; at
  writing time its conformance rested on its own author's vectors (the report does
  disclose the vectors were hand-built literals — the disclosure is good, the crown
  is not). "Both closed" grades the author's homework in the same document that
  defines the test.
- **Verdict: DEFLATE.** Replacement: "An implementation written tonight following the
  three clauses (luci2ota-verifier: pinned registry, separate aggregates, empty log ⇒
  Unknown). Not independently audited at time of writing."

### 14. VERIFY-ORL1-R2.md — unscoped "No defects found"; "Independent"
- **Verbatim:** "**Overall verdict: VERIFIED.** Both round-2 fixes are real…
  Every boundary probe behaved as designed. No defects found."
- **Why slop:** the actual scope is 2 single-fix mutations + 5 boundary probes
  against one file — strong evidence *for those checks*. "No defects found" without
  its scope reads as a property of the commit. Likewise the title's "Independent
  verification": the independence is procedural (separate lane, pristine scratch
  copy, canonical tree untouched — all real, all disclosed) — it is not an
  independent organisation or toolchain, and the word shouldn't travel further than
  the procedure.
- **Verdict: DEFLATE ×2.** Replacements: "No defects found within the two mutations
  and five probes run." / "Second-lane verification (scratch copy, mutation-tested)."

### 15. REDTEAM-WAVE2.md — superlative in the bottom line
- **Verbatim (§4):** "ORL1 round 2 is the cleanest work of the night: both fixes held
  on every boundary constructed."
- **Why slop:** "cleanest of the night" ranks against a comparison set of three
  attack targets, two of which were chosen *because* they were new and suspect. The
  evidence clause after the colon is the whole finding; the ranking before it is
  applause. (Also self-referential: the night grading the night.)
- **Verdict: DEFLATE.** Replacement: "ORL1 round 2: both fixes held on every boundary
  constructed in §2."
- **Minor, same file:** §1.5 "It is scaffolding wearing a proof" — metaphor where the
  preceding sentences already state the fact plainly (receive rule never exercised
  with real stamps; `hlc_logical` ≡ per-tick message count). RENAME to that sentence.
  §Mandate "Politeness was treated as a failure mode" — self-dramatizing; harmless,
  delete-worthy.
- **KEEP, same file:** §1.2 "fold completeness is an unenforced per-class honour
  system" — a metaphor, but a *deflating* one: it names an absence of enforcement
  rather than inflating a presence. KEEP.

### 16. testwire README.md — "no config language" vs its own manifest format
- **Verbatim:** "One Rust verification harness for the estate's test units: a manifest
  in, one composed run out, one receipt format. No framework, no plugins, no config
  language — a runner and an aggregator." Followed, same file, by "## Manifest
  format" documenting a JSON schema with per-suite fields, defaults, and semantics.
- **Why slop:** a documented JSON manifest with field semantics *is* a configuration
  format; the slogan denies the artifact two sections later describes. Small, but
  it's the project's first paragraph describing itself falsely.
- **Verdict: DEFLATE.** Replacement: "Configuration is one JSON manifest; no plugin
  system."

### 17. testwire RESULTS-2026-11-29.md — mechanism "confirmed" that is elsewhere UNKNOWN
- **Verbatim:** "all five fault-sensitive binaries **executed and passed under
  systemd ancestry** — direct experimental confirmation that the exec fault is
  ancestry-bound."
- **Why slop:** the runs show the binaries pass under systemd ancestry and (from
  prior records) die under agent ancestry. That supports the ancestry account; it
  does not "directly confirm" ancestry as the mechanism — ancestry drags environment,
  env vars, and cgroup context with it, and the estate's own finding file grades the
  mechanism UNKNOWN. The word "confirmation" spends evidence the experiment didn't
  collect.
- **Verdict: DEFLATE.** Replacement: "consistent with the ancestry-bound account of
  the exec fault; the underlying mechanism remains unknown."
- **KEEP, same file:** "Total executed tests: **415 passed, 0 failed**" — arithmetic
  checks against the per-suite rows (76+107+209+23 = 415) and receipts are on disk.
  **KEEP.** And README's "fault canary": "canary" is standard industry vocabulary for
  a sentinel suite, defined operationally in its own section — not a fresh coinage.
  **KEEP.**

### 18. CENSUS.md / ROUND-ORL1-1.md — words that earn their keep (for the record)
- "Every named component was found locally. No NOT-FOUND entries." — bounded to the
  17 named components, method stated. **KEEP.**
- ROUND-ORL1-1 §2(b)/(c) PROVEN grades: single-file source claims with line numbers,
  quoted code, and the asymmetry shown — the grade matches the evidence exactly.
  **KEEP.** This is what (a) should have looked like (Finding 5).

---

## The 5 worst inflated sentences, with honest rewrites

**1. PROPAGATE-PATTERNS-1.md, §Bottom line**
> "The ORL1 defect was not an ORL1 quirk — it was a *class*, and the class had
> exactly one more live instance, in the worst possible place: the production
> effect log the mirror was copied from."
Rewrite: "The same UTF-8 defect existed in one other file among the 12 sites
audited: dispatch-fabric's `DurableEffectLog`, the production original that ORL1's
`EffectStateLog` mirrors. It is fixed and committed (`a47b5bf`). The two remaining
defects are in ledger.py and proof-ledger's append pre-scan; both are proposals,
not landings."

**2. CLASS-TRUST-ANCHOR.md, title + §Bottom line**
> "CLASS: SELF-ASSERTED TRUST ANCHOR" … "The class is real: two of three cited
> instances are present verbatim in local source, and the third is present in its
> empty-evidence half while its history half has already been fixed (or was
> mis-audited)."
Rewrite: "Two verifier defects — verification key taken from the artifact itself,
and empty evidence accepted as a pass. Of the three instances the capability map
cited, two have both defects and one has the empty-evidence defect for a single
field. No other estate verifiers were audited for either defect."

**3. GRAPHAPP-HARDEN.md, §P4**
> "Fix — the smallest mechanism that makes conservation unconditional."
Rewrite: "Fix — an escrow field plus a drop-return callback. The shipped Ledger
now conserves exactly in tests with drops active, provided the class implements
`on_dropped`. Classes that don't — including the red team's probe class — still
lose the dropped amount, and their probes still print CONFIRMED."

**4. ROUND-ORL1-1.md, §2 heading + conclusion**
> "(a) Per-record fsync limits throughput — **PROVEN** (structure)… throughput
> therefore bounded by fsync latency — is PROVEN from source."
Rewrite: "(a) `append` performs one `write_all` + `sync_all` per record
(receipt_log.rs:142–156) — present in source. Whether fsync dominates append
latency was not measured; no benchmark exists and none was run this round."

**5. testwire RESULTS-2026-11-29.md, §Run 2 notes**
> "all five fault-sensitive binaries (mneme_conflict, mneme_observer, pair_suite,
> blind_acceptance, spine_integration) **executed and passed under systemd
> ancestry** — direct experimental confirmation that the exec fault is
> ancestry-bound."
Rewrite: "All five binaries executed and passed under systemd ancestry. Combined
with their recorded SIGSEGV/EPERM deaths under agent ancestry, this supports the
ancestry-bound account of the exec fault; the mechanism itself remains unknown."

---

## Pattern across the findings (the hog's summary)

Three recurring moves, in order of frequency:

1. **The title/bottom-line is one size larger than the body.** GRAPHAPP-HARDEN,
   ROUND-ORGANEYES-1, PROPAGATE-PATTERNS-1, CLASS-TRUST-ANCHOR: in every case the
   body discloses the bound (residues open, instances counted, probes scoped) and
   the headline drops it. Fix is mechanical: no title or bottom line may assert
   more than the weakest section under it.
2. **"Class" as a promotion, not a description.** Used loosely it means "I found
   this twice and it felt systemic." The one earned use (GRAPHAPP-HARDEN §P1)
   enumerates its instances in place. Rule from Finding 12: the word is permitted
   only with its instance list attached and no shared copying explanation.
3. **Causal performance claims graded as structural facts.** fsync "limits
   throughput" (PROVEN, unmeasured), 64 MiB tests slow "under fsync-per-record"
   (cause unisolated). Presence of a syscall in source is a fact; its share of
   wall-clock is a measurement. The reports know this — ROUND-ORL1-1 marks the
   magnitude UNKNOWN in the same breath — and assert the causal form anyway.

What is *not* slop, and shouldn't be deflated by association: the ORL1 fix reports'
line-level PROVEN grades, the red team's CONFIRMED/REPELLED discipline (its
overreach is rhetorical garnish, not verdict inflation), VERIFY-ORL1-R2's mutation
method, and testwire's kept-on-disk record of its own defective first run. The
estate's evidence habits are good. Its naming habits are one size too grand.
