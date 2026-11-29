# REDTEAM-WAVE3 — fresh attacks on tonight's fixes and new surface

**Scope:** graphapp hardening (P1–P6), the merge slice, the ledger.py
torn-tail fix, the proof-ledger pre-scan fix, the REP-15 key decoder.
Wave-2 probes were NOT re-run; every probe below is new. Findings
only — no fixes were made. Probes preserved in
`redteam-probes-wave3/` (Rust probe crate, `ledger_probes.py`,
`key_fuzz.mjs`; raw output in `redteam-probes-wave3/logs/`). Cargo ran
under systemd (`wave3-cargo4`, `CARGO_RC=0`, all probe tests executed;
the probe tests assert the attacks, so a "passed" probe test means
the attack landed as printed).

## Verdict table

| Probe | Target | Verdict |
|---|---|---|
| A1 fold pair-collisions (Ledger, Counter, PageRank) | hardening P1 | **CONFIRMED** |
| A2 fold random-fuzz control (200k paired mutations) | hardening P1 | REPELLED (0 collisions — the A1 defect is constructibility, not luck) |
| A3 anchor battery: naive edit / truncation / recomputed rewrite / forged extension / fabricated start / cross-anchor / empty | hardening P2 | REPELLED on every attack inside the documented bound (see §Bound) |
| A3b `dropped` monotonicity rewrite | hardening P3 | CONFIRMED (minor, bound-adjacent — see §Bound) |
| A4 Ledger conservation under C=1 overflow, both backends (95 drops) | hardening P4/P3 | REPELLED (Σ = 160,000 exact, escrow 0, 0 violations, journal = engine totals, processed = delivered) |
| A4 refund-loop class (on_dropped → resend), both backends | hardening P4 | REPELLED (refunded == dropped_total == 45 exactly, both backends) |
| A4 self-message (Counter n=1) + burst injection accounting | engine | REPELLED (all counters agree) |
| B1 terminal-verdict resubmission (rejected proposal decided twice) | merge slice | **CONFIRMED** |
| B2 contention-loser resubmission → **Accepted** next round | merge slice | **CONFIRMED** |
| B3 NeedsRebase onto=head+1 with a no-op winner → rebased proposal terminally Rejected | merge slice | **CONFIRMED** |
| B4 loser's ContextDivergent notes silently dropped | merge slice | **CONFIRMED** |
| B5 proposal dependency cycle / self-dependency | merge slice | REPELLED as constructed (unconstructible under content-hash ids) — consequence **CONFIRMED**: phantom-dependency Blocked limbo |
| B6 dependent of a terminally rejected proposal | merge slice | **CONFIRMED** (permanent Blocked; consequence of open operator decision §4 #4, now measured) |
| B7 joint same-round cycle + self-loop edit | merge cycle gate | REPELLED (second edit rejected, cycle named; self-loop rejected, cycle [2, 2]) |
| B7b pre-existing cycle in the snapshot, unrelated edit | merge cycle gate | **CONFIRMED** (edit Accepted; the snapshot's 0↔1 cycle is never reported) |
| B8 duplicate delivery; same correction at two base_versions | merge slice | REPELLED (1 event / 1 decision; stale and current pins decided independently) |
| B9 merge-journal truncation at an event boundary | merge journal | **CONFIRMED** (parses cleanly, tail decisions silently gone; no anchor API shipped for this journal) |
| B9b merge-journal reorder without recompute | merge journal | REPELLED (refused) |
| B10 value write + dep edit, same target, same round | merge contention | **CONFIRMED** behaviour (both Accepted; the cross-kind pair never contends) |
| C1 multi-byte codepoint split at the tail boundary | ledger.py fix | **CONFIRMED** |
| C2 CRLF endings | ledger.py fix | REPELLED |
| C3 whitespace-only tail: append refuses, `verify` says HEALTHY | ledger.py fix | **CONFIRMED** |
| C4a scalar tail `123` / C4b array tail `[1,2]` | ledger.py fix | **CONFIRMED** (entombed by the writer; every later `read` crashes) |
| C4c junk-object tail `{"foo": 1}` / C6b plausible fieldless tail | ledger.py fix | **CONFIRMED** (permanent missing-seq line consuming a sequence number) |
| C5 tail identical to a valid earlier record | ledger.py fix | REPELLED (record preserved as designed; consequence: the duplicated line double-uses its seq — verify flags 2 discontinuities) |
| C6 control: unterminated non-JSON object tail | ledger.py fix | REPELLED (refused, exit 4, named offset) |
| D1 pre-scan failure shapes ×16 (non-object ×5, schema wrong/missing/typed ×9, invalid JSON ×2) | proof-ledger fix | REPELLED on all 16 (Corrupt{line: 2}, file byte-identical, read_strict agrees) |
| D2 hashless tail `{"schema":1}` / numeric-hash tail `{"schema":1,"hash":123}` | proof-ledger fix | **CONFIRMED** |
| E REP-15 grammar fuzz ×25 (0x prefix, whitespace, trailing newline, unicode digits, String object, non-Uint8 views, BigInt/Symbol, 300-byte and 2M-char hex) | REP-15 fix | REPELLED on every coercion case (nothing installed on any rejection) |
| E-min minimum key length | REP-15 fix | CONFIRMED (minor: a grammatical 1-byte key installs; no minimum length in the JS layer or the documented 1–256 WASM bound) |

No probe is UNTESTED; everything in the mission ran.

---

## The separating line

**The fix is wrong** (a claim made by tonight's work is falsified by
execution): A1, B1, B2, B3, B4, C1, C3, C4a/C4b, C4c/C6b, D2.

**The documented bound is the bound** (the attack succeeds only
where the documentation already says it can, or is refused exactly
where it promises): the whole A3 battery — a recomputed rewrite
passes `verify_chain` alone (that is P2c, restated in the hardening
report as the correct terminal state for an unkeyed chain) and is
caught by the anchor (`HeadMismatch`); a forged extension and a
truncation are likewise chain-alone-invisible and anchor-caught
(`LengthMismatch`); B9b. A3b sits on this side of the line with a
footnote: `verify_chain` does not enforce `dropped` monotonicity,
but monotonicity can only be violated by the recomputing adversary
the bound already excludes — the invariant is true of engine output,
it is simply not among the invariants `verify_chain` checks, and its
own docs do not claim it is. B9 (truncation) is the one straddle:
the behaviour is exactly the merge journal's stated unkeyed bound,
but the mitigation the engine journal received — a shipped
`JournalAnchor` + `verify_against_anchor` — was never ported to the
merge journal, whose docs name an out-of-band anchor over
`head_digest` that every caller must hand-roll.

---

## (a) graphapp hardening

### A1 — fold completeness is not fold soundness · CONFIRMED

The P1 fix made every field *influence* the fold, and the shipped
regression tests mutate each field in isolation. But
`mix(a, b) = splitmix64(a ^ (b + φ))` with splitmix64 a bijection:
for any `a'` there is a `b' = (a ^ (b+φ) ^ a') − φ` with
`mix(a', b') = mix(a, b)`. Any two fields sharing a mix node can be
mutated as a compensating pair in O(1), leaving the fold — and
therefore the journal's `state_fold`, `state_digest`, and every
downstream digest — bit-identical.

Constructed and executed for all three shipped classes:

- **Ledger:** balance 9,500 → 9,501 with escrow 500 → 499: states
  differ, `state_fold` equal.
- **Counter:** (count, sum) compensated pair: fold equal.
- **PageRank:** (rank, pending) compensated via the low-bit mask
  (mask = 3, rank bits `3dcccccd` → `3dccccce`): fold equal.

The random-fuzz control (A2) found 0 collisions in 200,000 random
paired mutations — this is not a birthday-bound weakness, it is
algebraic. **What breaks:** the journal commits to a 64-bit fold
that cannot distinguish states differing in *money-bearing field
pairs* (balance vs escrow is exactly the pair P4 introduced). The
classes.rs comment "a corruption of any of them moves the journal"
is falsified for paired corruption. **Evidence lost:** two runs
whose states differ only by a compensated pair produce identical
journals — "identical journal ⇒ identical run" fails
constructively, not just probabilistically. The hardening report's
own claim was completeness (every field folded); the estate has
been reading it as commitment. It is a checksum with good coverage,
not a state commitment.

### A3 — the anchor bound is exactly the real bound · REPELLED

All seven inside-bound attacks failed as documented (naive edit →
`Err(5)`; fabricated tick-5 start → `Err(0)`; truncation, rewrite,
extension, cross-run anchor, empty journal → the typed
`AnchorError` promised). This is the hardening round's cleanest
result and Wave 3 could not move it.

### A4 — drop accounting held under every pattern thrown · REPELLED

Ledger at C=1 with 95 real drops conserved exactly on both backends
(Σ balances 160,000, escrow settled to 0, no violations,
`processed == delivered`, journal's last `dropped` ==
`dropped_total`). A purpose-built refund-loop class — every dropped
message re-sent exactly once from `on_dropped` — split no counters:
refunded == dropped == 45 on sequential *and* parallel-4. Self-
messaging and burst injection accounting agree across
`dropped_total`, per-header counters, and the journal. P3/P4 are
what the hardening report says they are.

## (b) merge slice

### B1 + B2 — selection has no memory across rounds · CONFIRMED

The governor tracks pending / in-flight / applied. It does not
track *decided*. Two consequences, both executed:

- **B1:** a terminally Rejected proposal (PromoteOpinion,
  kind-not-admitted) resubmitted verbatim re-enters pending and is
  decided again — the journal ends with 2 `ProposalReceived` events
  and 2 `DecisionSealed` records for one content id. "Terminal" is a
  property of a round, not of a proposal.
- **B2 (the sharper one):** a contention loser that received
  `NeedsRebase{onto: 4}` was resubmitted *verbatim* the next round —
  and **Accepted**. Its rival, the round-1 winner, sat in-flight
  (selected, not yet applied), and contention groups form only among
  the current round's pending candidates, so the resubmitted loser
  was the sole candidate for its (target, context) group, its pin
  still matched the unmoved head, and it landed. **What breaks:**
  governed selection itself. A correction that lost a governed
  contention needs no rebase, no new evidence, and no authority —
  only a driver that retries, which is the most ordinary driver
  behaviour there is (T6 exists precisely to retrieve the losing
  corpus). The journal honestly records both the loss and the later
  acceptance; the gate is amnesiac, not the record. Any claim that
  the preference order decides what lands is false across a round
  boundary.

### B3 — the NeedsRebase prediction is wrong, and obeying it is terminal · CONFIRMED

Winner payload equals the current value (a no-op correction — the
substrate bumps content version iff the value changes, selfcorrect's
own rule). Loser receives `NeedsRebase{onto: head+1 = 4}`. Faithful
application leaves the version at 3. The driver obeys the
invitation, rebases onto 4, resubmits — and is terminally Rejected:
`base_version 4 is ahead of the target's head version 3`
(base-version-ahead). MERGE-SLICE-1 §5 states this case "simply
re-evaluates against the unchanged head and no-ops"; by execution it
does neither — it pins the predicted version and dies on the
ahead-of-head rule the same module enforces. **Evidence lost:** the
losing correction itself, killed by the governor's own arithmetic,
in exactly the case (a no-op or value-preserving winner) the
prediction cannot see.

### B4 — the losing corpus records divergence asymmetrically · CONFIRMED

Three candidates: A and B contend (same target, same context), C
diverges (same target, different scope). A's Accept carries its
`ContextDivergent{C}` note; C's Accept carries both of its notes;
**B's losing decision carries only `TargetContention`** — its
`ContextDivergent{C}` note was computed (B was in the candidate set
when notes were built) and then dropped when the loser decision was
constructed with a fresh conflict list. Addendum 1's "recorded,
never silently merged" holds for winners and fails for the side of
the corpus the Subtle Knife exists to preserve.

### B5 + B6 — Blocked is a limbo with three indistinguishable populations · CONFIRMED (consequence)

The cycle attack itself fails beautifully: mutual and self
dependency are *unconstructible* under content-hash ids (the probe
demonstrates the id mismatch — a "cycle" collapses into a chain
ending at an unsubmitted id). But the governor's response to the
collapse is the finding: proposals depending on (i) a phantom id,
(ii) a terminally rejected proposal (B6: dependent still pending
after 5 rounds, 0 further decisions, latest verdict still the
round-1 `Blocked`), or (iii) a genuinely pending proposal are in
**identical states, forever** — one `Blocked` record, then silence
(the re-seal suppression means the journal never speaks again).
Nothing distinguishes "waiting" from "can never land". This is the
measured consequence of design §4 #4 (Blocked expiry) still being an
open operator decision; Wave 3 prices it: any proposal whose
dependency dies is itself dead, and the corpus does not say so.

### B7 — the cycle gate is exactly as local as its comment, and one step beyond it is open · MIXED

Same-round joint cycles are caught the way the code intends: the
second edit is rejected with the cycle named (`[0, 1, 0]` shape);
a self-loop is rejected with cycle `[2, 2]`. **REPELLED.** But the
gate checks only cycles *through the edited node*, on the stated
assumption that the pre-edit graph is a DAG. Fed a snapshot that
already contains a cycle (0↔1) — constructible by any driver, since
`GraphSnapshot` is a public struct with public fields and
`from_sc_graph` is not its only source — an unrelated edit is
Accepted and the existing cycle is never reported by any verdict.
The governor will happily select merges over a cyclic topology
while its cycle gate stands armed. **CONFIRMED**, severity bounded
by who builds snapshots today (the engine path is DAG-safe; the
public-type path is not).

### B9 — merge-journal truncation is silent, and this journal has no anchor API · CONFIRMED (tooling gap)

Truncating the byte form at an event boundary parses cleanly:
6 events → 5, 3 decisions → 2, no error, and `losing_corpus()`
simply returns less. Reorder without recompute is refused
(REPELLED). The module docs state the unkeyed bound and name an
out-of-band anchor over `head_digest` — but unlike the engine
journal (which shipped `JournalAnchor` + `verify_against_anchor` +
tests in the hardening round), the merge journal ships no anchor
type and no verify function, so the stated mitigation is a
hand-roll every caller must invent. The corpus that records what
the governor refused is the one artifact in the slice whose tail
can be removed without a trace.

### B10 — cross-kind pairs never contend · CONFIRMED behaviour

A `CorrectEvidence` and an `EditDependencies` on the same target in
the same round are both Accepted: contention groups key value
writes by (target, context) and structural edits by target, and the
cross product is never examined. The dep edit changes the cone the
correction's recompute traverses; which lands first at the next
tick is driver order, not a governed decision. Whether this is a
defect is a design question the design does not address — the
behaviour is recorded here so the silence is at least on the
record.

### B8 — controls · REPELLED

Duplicate delivery is a true no-op (1 event, 1 decision); the same
correction at two base_versions is decided independently (stale pin
→ `NeedsRebase{onto: head}`, current pin → Accept). Content
identity works exactly as claimed.

## (c) ledger.py — the fix is syntax-deep

The fix's writer check is `json.loads(tail.decode("utf-8"))` —
*parseability*, not *recordhood*. Every result below follows from
that one fact, plus one ordering accident:

### C1 — the canonical torn tail crashes the writer before the fix's own check runs · CONFIRMED

A tail torn mid-codepoint (a crash inside a multi-byte UTF-8
character — the canonical torn write for any non-ASCII content) does
not reach the parse check at all. `append_locked` first counts lines
by iterating the file in **text mode** (`seq = sum(1 for _ in f)`,
ledger.py:114), which decodes the torn line and raises an unhandled
`UnicodeDecodeError` — full traceback, exit 1, naming neither the
ledger file nor any byte offset ("position 0" is the position
inside the decoded chunk). The designed path — `LedgerError` naming
file + offset, exit 4, no traceback — is unreachable for this tear
shape, although the identical bytes in a *mid-file* line are handled
correctly by the binary-mode reader. Nothing is written (the crash
precedes the write, so the failure is closed by ordering luck, not
by design), but the diagnostic contract the fix was built around —
the whole point of PATTERN-PROPOSALS-IMPL item 1 — fails on the
most realistic tear in the catalogue.

### C4a/C4b — entombment, reopened for parseable non-records · CONFIRMED

Tails `123` and `[1,2]` parse as JSON, so the writer terminates
them and appends (exit 0). The entombed line is not an object, and
`iter_entries` yields it unchecked — every subsequent
`ledger.py read` (and search, and id-backfill) dies with
`AttributeError: 'int' object has no attribute 'get'` and a
traceback. This is precisely the defect the fix eliminated for
*unparseable* tails — a permanent poisoned line that crashes every
later full read — admitted through the schema gap: the writer's
notion of a complete record is "any JSON value", the reader's is
"an object with fields", and the fix only closed the writer/reader
gap for bytes that fail to parse.

### C4c/C6b — fieldless objects are entombed as permanent chain noise · CONFIRMED

`{"foo": 1}` and a plausible-looking `{"summary": …, "detail": …}`
(no seq/id/ts) are likewise terminated and appended. No crash —
instead the line permanently consumes a sequence number it does not
carry: `verify` reports `1 missing seq, 1 seq discontinuity` on
every run from then on, exit 0. The chain's continuity signal now
cries wolf forever over one entombed non-record, and there is no
receipted way to remove it (append-only).

### C3 — the prescribed diagnostic loop reports HEALTHY on an unappendable file · CONFIRMED

A whitespace-only tail: append refuses (exit 4, correctly, file
byte-identical) and its error message instructs the operator to run
`ledger.py verify`. Verify scans the tail as an empty line, reports
`0 unparseable`, and concludes **HEALTHY** (exit 0) — about a file
no append will ever succeed on again until the three bytes are
removed by hand. The two halves of the fix disagree about what
damage is: the writer treats a non-parsing tail as a stop; the
scanner treats the same bytes as nothing.

### C2/C5/C6 — controls · REPELLED

CRLF files append, read, and verify cleanly. An unterminated
non-JSON tail is refused with the named offset (exit 4). A tail
byte-identical to a valid earlier record is preserved and
terminated as designed (C5) — with the recorded consequence that
the duplicated line double-uses its seq and `verify` flags 2
discontinuities forever; preservation is the doctrine, but the seq
accounting is line-count-based, so a duplicated *line* is
indistinguishable from a duplicated *record*.

## (d) proof-ledger pre-scan — schema symmetry achieved, chain symmetry not

### D1 — all sixteen failure shapes refused, file untouched · REPELLED

Non-objects (`[1,2]`, `123`, `"x"`, `null`, `true`), wrong schema
(`2`, `0`, `-1`), typed schema (`"1"`, `1.0`, `1.5`, `null`,
missing, u64-max), and invalid JSON (`{invalid`, truncated object):
append returns `Corrupt{line: 2}` for every one, the file is
byte-identical after every refusal, and `read_strict` agrees line
for line. The fix does exactly what PATTERN-PROPOSALS-IMPL claimed.
(One cosmetic note: every non-integer schema reports
`unsupported schema: None`, because `as_i64()` collapses them — the
refusal is right, the message is lossy.)

### D2 — a schema-valid record without a string hash is invisible to the chain · CONFIRMED

The pre-scan enforces `parse_line` (object + schema:1). It does not
enforce the presence of the fields the chain is made of. A tail
record `{"schema":1,"kind":"ghost"}` — no `hash` — passes the
pre-scan; the prev-tracking loop finds no hash on it and silently
keeps the *seed* record's hash; the appended record's `prev_hash`
is the seed's hash, linking **past** the ghost. A numeric-hash tail
(`"hash":123`) behaves identically (`as_str()` → None). Result: a
file that `read_strict` accepts in full (3 records), in which one
record has no hash and no successor points to it — a chain seam the
writer itself created, which any downstream chain verification
flags as a break. The writer/reader invariant the fix restored
holds at the parse layer and fails at the chain layer: append can
still extend a chain its own verifier would refuse to certify.
Control case: a tail *with* a string hash links correctly
(`prev_hash` = that hash, `cafe0123`).

## (e) REP-15 decoder — the grammar held everywhere

Twenty-five fuzz cases beyond the shipped eleven: `0x` prefix,
leading/trailing/internal whitespace and newlines (including the
trailing-newline `$`-anchor question — rejected), fullwidth and
Arabic-Indic digits, `String` objects, `Int32Array`/`Uint16Array`/
`DataView`, BigInt, Symbol, empty byte shapes, grammatical hex at
256 bytes (accepted, exactly at bound) and 300 bytes / 2M chars
(refused). **Nothing was installed on any rejection, anywhere.**
REPELLED across the board — the strict-hex choice earns its keep.

Two observations, neither a coercion:

- **E-min:** there is no minimum key length anywhere in the path —
  a grammatical 1-byte key (`"ab"`) installs. The declared contract
  (REP15-FIX) is 1–256 bytes at the WASM layer, so this is policy,
  not defect; but a fix whose entire purpose is fail-closed key
  shape leaves the weakest shape of all — a key with 8 bits of
  entropy — fully grammatical. Only the operator can supply it,
  which is precisely when a floor would matter.
- The empty/oversize refusals are enforced by the **WASM layer**
  (`wreck_init_key failed: -1`), not the JS grammar layer: the JS
  side happily decodes a 1 MB key (190 ms, linear) and hands it
  down. With the real host this fails closed; the JS layer's own
  contract, read alone, has no length bound and an opaque error
  when the bound fires.

---

## Severity summary (estate terms)

| Finding | What breaks | Evidence at risk |
|---|---|---|
| A1 | The journal as a state commitment | Runs differing in balance/escrow pairs are journal-indistinguishable |
| B2 | Governed selection across rounds | A rejected-by-contention correction lands by retry; the preference order decides nothing durable |
| B1 | Terminal verdicts | The decision chain can hold two terminal decisions for one proposal |
| B3 | Losing corrections with no-op winners | The correction is destroyed by the governor's own rebase arithmetic |
| C1 | The ledger writer's diagnostic contract | Appends crash with a traceback on the canonical non-ASCII tear; no file/offset named |
| C4a/b | The ledger as a readable record | One entombed scalar/array line crashes every later full read |
| D2 | Proof-ledger chain integrity | The writer creates seams its own chain verification rejects |
| B4 | The losing corpus | One side of every loser-involved divergence is missing |
| B9 | The merge corpus | Tail decisions removable without a trace; mitigation unshipped |
| B5/B6 | Pending-set semantics | Dead dependencies indistinguishable from live ones, forever |
| B7b | The cycle gate's premise | Cyclic snapshots enter selection unreported via the public-type path |
| C3 | The repair loop | `verify` certifies HEALTHY a file that can never be appended to |
| C4c/C6b | Chain continuity signal | Permanent false discontinuities from entombed non-records |
| B10 | Same-round cross-kind interaction | Ungoverned by any contention rule; recorded for the design |
| A3b | — (bound footnote) | Monotonicity true of output, unverified by the checker |
| E-min | Key-shape policy floor | 1-byte authority keys are grammatical |

**Bottom line:** the anchor work (P2) and the drop/conservation work
(P3/P4) survived a harder wave intact, and the REP-15 decoder and
the proof-ledger pre-scan refused everything in their stated
envelopes. The failures concentrate where tonight's claims were
stated one level stronger than the mechanism: a fold that covers
every field but commits to nothing, a governor whose verdicts bind
for exactly one round, a rebase prediction that cannot see a no-op,
and a ledger writer whose definition of "record" is "parses". The
bound, where a bound was honestly stated, was the bound.
