# RED TEAM — WAVE 2: attacks on tonight's new work

**Mandate (WAVE2-21):** attack (1) graphapp's determinism / conservation /
journal claims, (2) the ORL1 round-2 fixes (commit `c39dd48`), (3) the
sheaf-H1 protocol for circularity. Verdicts are **CONFIRMED** (attack lands,
failing case shown), **REPELLED** (defence holds, evidence shown), or
**UNTESTED** (with why). Politeness was treated as a failure mode; every
CONFIRMED below was either executed or reduced to a byte-level construction
against the shipped code.

**Method / environment:** source read in full for all three targets.
Executable probes were written as a separate crate
(`~/workspace/polymath-factory/redteam-probes/`, path-dep on graphapp, the
target tree untouched) and run under systemd
(`redteam-probes` / `redteam-probes2` units; log
`redteam-probes/last-run.log`). ORL1's module is crate-private
(`mod receipt_log;` — only `ReceiptAnchor`/`RecoveryOutcome` are
re-exported), so its extra boundary cases were decided by byte-level code
reading against the executed evidence of the round-2 suite (107 passed /
0 failed, including the fix's own four regression tests).

---

## 1. graphapp (`~/workspace/kernel-bench/graphapp`)

### 1.1 Determinism across backends / thread counts — **REPELLED** (with two conditions, §1.4)

I could not make the journals diverge. Executed attacks, all with mailbox
overflow *active* (the shipped determinism test and the 100k bench both run
at zero drops):

- **P5 — FanIn, C=4, 66 drops:** sequential journal **equals** parallel-4
  journal. REPELLED.
- **P6 — star PageRank (hub in-degree 15), C=4, 231 drops:** sequential
  journal **equals** parallel-4 journal. REPELLED.
- **P7 — Ledger with a legal between-tick `generating` flip:** sequential
  journal **equals** parallel-4 journal. REPELLED.

The structural reason is real: delivery is a single canonical sender-order
flush in the engine, `process_range` is shared verbatim, and the journal
fold runs in actor-index order on the leader. Scheduling genuinely cannot
leak into semantics in the shipped code.

### 1.2 The journal does not commit to the full state — **CONFIRMED** (P1)

"Identical journal ⇒ identical run" is false for the shipped classes. The
journal commits only to each class's hand-written 64-bit `state_fold`, and
every shipped fold omits state fields:

- **P1a CONFIRMED:** Ledger `state_fold` is identical for an endowed state,
  the same state with `violation = true`, and the same state with
  `hlc_last = 999` (all fold to `0x9b8a75eb6bcb399b`). A backend bug — or a
  future class edit — that corrupts the double-entry violation flag or the
  HLC stamp is **invisible to the determinism gate and to tamper
  verification**.
- **P1b CONFIRMED:** PageRank `state_fold` ignores `deg_out`
  (`fold(deg_out=2) == fold(deg_out=9)`). The journal therefore does not
  commit to the topology the ranks were computed over.
- **P1c CONFIRMED:** Counter `state_fold` ignores `last` and `forwarded`
  (`fold(last=5,fwd=1) == fold(last=99,fwd=3)`) — and `forwarded` is the
  field that drives *future* emissions, so two runs can share a journal
  prefix while being on divergent trajectories (the divergence only
  surfaces in the fold when `count`/`sum` later move).

The substrate offers no default fold, no coverage check, and no warning:
fold completeness is an unenforced per-class honour system, and all three
shipped classes fail it. The honest claim is "identical journals are
*necessary* evidence of identical runs over the folded projection of
state" — not the report's unqualified "journal digests identical across
backends" as a determinism proof.

### 1.3 Journal tamper coverage — **CONFIRMED** (P2): the chain detects naive edits only

`verify_chain` recomputes an **unkeyed** SHA-256 chain over public fields
with public functions. Executed:

- **P2a CONFIRMED — wholesale forgery:** a 3-record journal fabricated from
  nothing (ticks 5, 6, 7; `processed = 999_999`; `dropped = 12_345`)
  verifies as `Ok(7)`. `verify_chain` also never checks that ticks start
  at 1 or increment by 1, nor that `hlc_physical == tick`.
- **P2b CONFIRMED — tail truncation is undetectable:** a genuine 10-record
  journal truncated to 7 verifies as `Ok(7)`, indistinguishable from a
  genuine 7-tick run. There is no head commitment, length commitment, or
  external anchor. (The suite itself asserts prefix validity as the
  rollback feature — but nothing anywhere distinguishes "run ended at 7"
  from "records 8–10 were deleted".)
- **P2c CONFIRMED — mid-chain rewrite:** record 4's `processed` altered,
  downstream `prev_digest`/`state_digest`/`digest` recomputed with the
  crate's own public functions → `verify_chain` returns `Ok(10)`.

What the chain *does* detect (repelled sub-attacks, from the shipped
suite): single-field edits without recomputation, state-fold edits,
record swaps. So the journal is an **accidental-corruption detector and a
replay-consistency oracle — not a tamper-evident log against any actor
who can run SHA-256**, i.e. anyone. If the journal is ever cited as audit
evidence (the Ledger/AccNet lineage invites exactly that use), it needs a
keyed MAC or an externally anchored head digest. As a determinism gate
between two runs of the same binary it is fine; the BUILD-REPORT's §1.4
language ("detects any tampering with a recorded field") overclaims and
should be narrowed.

### 1.4 Two conditions the determinism claim silently depends on

- **The `Backend` trait is an unenforced contract.** Nothing requires a
  backend to call `process_range`; `run_phase` can do anything.
  "Identical observable semantics is a structural property" holds for the
  two shipped backends because they share code — it is a convention for
  every future backend, policed only by the differential tests someone
  remembers to run. UNTESTED for any third backend (none exists yet).
- **The Ledger `generating` AtomicBool is a host-timing input read inside
  `on_commit`.** The docs require flips "between ticks, never during one"
  — a discipline nothing enforces. A mid-phase flip is seen by different
  actors at different points, and under the parallel backend the partition
  boundary differs from sequential: journals *would* diverge, and even
  sequential-vs-sequential would be wall-clock nondeterministic.
  CONFIRMED as a contract hazard by construction; a demonstrating probe
  is UNTESTED because the failure is inherently racy. The determinism
  guarantee should be stated as conditional on this discipline.

### 1.5 HLC — determinism REPELLED, semantics **CONFIRMED** hollow

The engine calls `hlcs[i].update()` once per message with a **fabricated
constant stamp** `(tick−1, 0, node 0)` — never with a sender's actual
stamp (generic messages carry none; only Ledger's class-level `hlc: u32`
does, and the engine never reads it). Consequences, all deterministic
(hence REPELLED as a divergence attack): the update's only effect is to
advance the logical counter in proportion to messages processed, and
`hlc_logical` at commit equals the actor's per-tick message count. The
HLC's dominance postcondition is unit-tested for the struct in isolation
and **never exercised with real stamps by the engine**: as built, the HLC
carries no causal information beyond `(tick, per-tick count)`. It is
scaffolding wearing a proof. (BUILD-REPORT deviation #4 discloses the
collapsed stamps; it does not disclose that the receive rule's output is
a message count.)

### 1.6 Conservation — the shipped test is weaker than it looks; the pattern is **CONFIRMED** broken under overflow

- **P4 CONFIRMED (pattern level):** FanIn — Ledger's exact debit-at-
  emission pattern with fan-in targets, C=4: **66 drops, final total
  15,300 vs 16,000 endowed** (660 destroyed by drops + 40 in flight).
  A debited-but-dropped transfer vanishes: it is in no balance and in no
  mailbox. The `classes.rs` comment claims "Σ balances ≡ N × ENDOWMENT
  exactly whenever mailboxes are empty" — **false as stated**; the
  identity needs a zero-drops conjunct the comment omits.
- **Why the shipped Ledger test can't see this:** its generator emits
  ≤1 transfer per actor per tick to uniform-random targets and every
  mailbox drains fully each tick, so per-tick fan-in is binomial with
  mean ≈ 2/3 at any n — overflow at C=64 is unreachable *by workload
  shape*, not merely by the test's parameters. The drop path of the
  conservation property is simply never exercised for Ledger (the
  suite's overflow test uses the Flood class instead).
- **P4b CONFIRMED:** `inject()` is an unauthenticated mint for this
  class. With generation disabled, one injected
  `Transfer{amount: 5_000}` was credited to actor 0 with **no debit
  anywhere**: final total exactly **25,000 vs 20,000 endowed**. Host
  injection "uses the identical delivery path and accounting" — for a
  ledger domain, that accounting is precisely the hole. Any future host
  driver that injects transfers (top-ups, corrections) silently breaks
  the conservation the class advertises.
- **The per-actor identity check is near-vacuous:** `violation` trips
  only if `balance != total_in − total_out`, but both hooks update both
  sides in the same statements — the identity is maintained by
  construction and can realistically fail only on i64 overflow
  (unreachable at amounts ≤ 50). "Zero violations" asserts a tautology.
- **No per-account oracle:** the test checks the *sum*, `processed ==
  delivered`, and `n_tx` totals. A systematic wrong-recipient bug
  conserves the sum and passes every assertion; `Transfer.from` is never
  validated by the receiver and `hlc_last` is write-only. Misdirection
  is outside the test's field of view.

### 1.7 Drop accounting gap — **CONFIRMED** (P3): the journal under-reports drops

The journal record's `dropped` counts only the drops of that tick's
post-phase `deliver_all` (a delta taken inside `tick()`). Drops from the
two other delivery paths are counted in `dropped_total` and on headers
but appear in **no journal record**:

- **P3a CONFIRMED:** 10 injections into a C=4 mailbox → 6 drops;
  `dropped_total() == 6`, journal dropped sum == **0**.
- **P3b CONFIRMED:** a class whose `on_init` emits 10 messages into a
  C=4 mailbox → 6 drops at construction, before the journal exists;
  after 2 ticks `dropped_total() == 6`, journal dropped sum == **0**.

So Σ journal `dropped` ≠ `dropped_total` for any run with injection or
init overflow, and a journal-only audit (the stated purpose of the
chain) certifies "zero drops" for runs that dropped messages. The
shipped overflow test checks the header counter and `dropped_total` —
never the journal sum — so the gap is outside its view too.

### 1.8 Bench differential claim — UNTESTED

The bench's "journal hash sequences identical at 100,000 actors (53
ticks)" was not re-executed here; P5–P7 establish the same property at
small scale *with* overflow active, which the bench's zero-drop run does
not. The property is credible; the 100k figure itself is taken on the
report's word.

---

## 2. ORL1 round 2 (organelles commit `c39dd48`)

The two fixes were read line-by-line with the recovery paths they must
mirror. The fix's own executed evidence stands (107/107 under systemd,
including the four new regression tests). My additional boundary attacks:

### 2.1 Torn-tail rule (fix c) — **REPELLED** on every boundary I could construct

The rule is `torn_tail = offset >= bytes.len() && !line.ends_with(b"\n")`
over `split_inclusive(|b| *b == b'\n')`. Since segments include their
delimiter, `offset == bytes.len()` holds exactly for the final segment,
so the predicate is precisely "final segment lacking its newline".

- **Final line newline-terminated but truncated mid-record** (the
  mission's case): ends with `\n` → not torn → **Err, file unmodified**,
  for both the invalid-UTF-8 variant and the invalid-JSON variant (the
  JSON path at :289 uses the identical predicate). This shape cannot
  arise from this writer's crash anyway — `append_record` writes
  `line + "\n"` in a single `write_all`, so any torn prefix lacks the
  final `\n` — but against corruption/foreign writers it fails closed.
  REPELLED.
- **Multi-byte UTF-8 split across the tear:** a tear landing between the
  bytes of one codepoint yields a final segment that is invalid UTF-8
  with no trailing `\n` → torn → truncate to `good_end`, valid prefix
  recovers. A split codepoint *mid-file* cannot occur (splitting is on
  `\n` bytes only; `\n` is never a continuation byte). REPELLED.
- **Complete final line with invalid UTF-8** (newline present): Err.
  **Two bad tail segments:** the first is non-final or newline-
  terminated → Err. **Empty file / lone `"\n"`:** clean. **Semantic
  replay errors** (reserve-after-proven, confirm-never-reserved,
  unknown op) return Err *before* any `set_len`, so a refused open
  never modifies the file even when a torn tail follows the bad record —
  the operator's acceptance criterion holds on those paths too.
  REPELLED.
- **Noted, not a defect (O-D):** a crash between the last JSON byte and
  the `\n` byte of the same `write_all` leaves a newline-less final
  line that *parses* — it is accepted as a complete record. For
  reserve/confirm semantics this is the safe direction (the record is
  present at recovery even though the caller never saw `Ok`, forcing
  reconciliation instead of a blind re-send).

### 2.2 Append cap (fix b) — **REPELLED** in-crate; one absence noted

- **Bypass hunt:** `ReceiptLog` has exactly one record write path,
  `append` (capped, checked on the exact serialized bytes before any
  buffer is built — no TOCTOU surface, `&mut self`). Both host call
  sites (`lib.rs:583`, the adoption path at `lib.rs:719`) go through
  it. `scan_and_repair` only truncates. `write_anchor` (`lib.rs:791`)
  writes a different artifact (anchor JSON, tmp+rename+fsync), not
  records. **No path writes an ORL1 record without the cap.** REPELLED.
- **Boundary parity:** append rejects `len > MAX`; recovery rejects
  `len > MAX`; exactly-at-cap appends and reloads (executed in the
  fix's own tests). REPELLED.
- **CONFIRMED (absence, low severity):** `EffectStateLog::append_record`
  has **no cap at all**, and its `open` enforces none either — so there
  is no append/open asymmetry and defect (b) is not reborn. But the
  `key` is caller-supplied and unbounded: a 100 MB key writes a 100 MB
  line, and `open` already does `read_to_end` on the whole file. An
  uncapped writer paired with a whole-file reader is a resource
  footnote, not a correctness hole. Recorded so the "cap" story isn't
  overgeneralised to the effect log.
- **UNTESTED (with why):** the torn-tail assumptions are calibrated to
  *this* crate's writer. The actual production writer of the effect
  file, `fabric-dispatch::idem::DurableEffectLog`, is **not in this
  repository** (only referenced in comments), so its write shape
  (single `write_all` including `\n`? chunked?) could not be inspected.
  If it ever writes the newline separately *before* the body or in
  multiple chunks, the reader's crash model changes. Cross-crate
  writer/reader shape parity is asserted in comments, verified nowhere.

### 2.3 Adjacent: binary-log recovery (not a round-2 target, checked for regressions)

`scan_and_repair` still fails closed on bad magic, `len == 0`,
`len > MAX`, unparseable complete records, id mismatch, chain breaks,
and non-monotonic seq; torn magic/length/body truncate as Repaired.
A fully-written garbage `len ≤ MAX` followed by `len` bytes that parse
as a receipt with a recomputed id would pass — but that requires
SHA-256 preimage work, not a crash shape. REPELLED.

---

## 3. Sheaf-H1 protocol — circularity hunt

### 3.1 The running experiment's frozen protocol — **UNTESTED** (not on disk)

As of this run there is **no sheaf-H1 experiment directory or protocol
file anywhere under `~/workspace`** (searched to depth 4 for
`*sheaf*` / `*h1*`; the only hit is `REDTEAM-SHEAF.md` itself). The
experiment lane was dispatched at ~08:50Z; whatever protocol it froze
is not yet written to a visible location, so the live protocol cannot
be audited. **Process finding in itself:** a "frozen" protocol that
isn't a file on disk before the run starts cannot be proven later to
have preceded the results. The lane should be required to land the
protocol as a timestamped, hashed file *before* any arm runs.

### 3.2 The design in `REDTEAM-SHEAF.md` §2.3 — right shape, three residual circularity vectors **CONFIRMED** at design level

The design's own kill criterion 2 (experiment void if restriction maps
can't be specified without consulting ground-truth labels) is the
correct guard, and the frozen-written-protocol requirement is the
correct shape. Attacking one level up:

1. **Ground-truth provenance is shared with the views.** The ground
   truth (A01/A07: 547 duplicate groups, 16,621 extra nodes) was
   produced by reconciliation *over this same estate's sources*. The
   three test views (Mneme KG / Organeyes / Drive-index) are views of
   that same corpus. The design never states that the ground truth was
   produced independently of the three views — if any view fed the
   reconciliation, "agreement with ground truth" partly measures
   agreement with the pipeline's own prior decisions, for all arms.
   The comparison stays fair; the absolute accuracy claims inflate.
2. **The ground truth's *definition* leaks into the restriction maps.**
   Duplicates are *defined* as same-`(source_id, type)`. The design's
   example restriction maps are "field-level projections onto shared
   attributes". If the projected field set includes `source_id`/`type`
   — the obvious fields to pick, chosen by an experimenter who knows
   how the labels were defined — the sheaf is handed the answer key
   without anyone "consulting the labels", and kill criterion 2 does
   not trip. The protocol must freeze the field set with an explicit
   statement of whether the ground-truth-defining fields are in it,
   and if they are, H1's surviving claim shrinks to "sheaf machinery
   over the reconciler's own key", which the graph-matching baseline
   must then also receive.
3. **Entity-set selection bias.** The design restricts the entity set
   to where "reconciliation ground truth exists" — i.e. entities the
   reconciler already resolved. The hard tail (entities it couldn't
   resolve, where inconsistency detection would actually earn its
   keep) is excluded by construction. All arms face the same set, so
   the *comparison* is honest; any headline accuracy number will not
   generalise to the unresolved tail, and the report should be barred
   from quoting it as if it does.
4. **Baseline information parity is unspecified.** "Identical
   conditions" is defined as same data / hardware / task, but not as
   same *information*: if the sheaf arm's restriction maps encode
   richer field transforms than the baselines' attribute-agreement
   function, the sheaf wins on inputs, not on machinery. The frozen
   protocol must pin the baselines' feature access to the same fields
   the restriction maps use.

**H1 design verdict:** not the naive circle (maps-from-labels is
explicitly guarded), but a definitional circle is wide open: the
experiment as designed can "confirm" H1 by measuring the sheaf's
agreement with a ground truth that shares its sources, its defining
key, and its resolved-only population. All four points are fixable in
the protocol document — which is precisely why §3.1 matters: the fixes
must land in a frozen file before the run, not in a post-hoc methods
section.

---

## 4. Summary

| # | Attack | Verdict |
|---|---|---|
| 1.1 | Journal divergence across backends/thread counts, overflow active (P5/P6/P7) | **REPELLED** |
| 1.2 | Journal fold omits state (violation, hlc_last, deg_out, last/forwarded) (P1) | **CONFIRMED** |
| 1.3 | Journal forgery / tail truncation / mid-chain rewrite (P2) | **CONFIRMED** |
| 1.4 | Backend trait unenforced; Ledger `generating` flip discipline unenforced | **CONFIRMED** (hazard) / probe UNTESTED (racy) |
| 1.5 | HLC receive rule exercised only with fabricated stamps; logical ≡ msg count | **CONFIRMED** (semantics gap) |
| 1.6 | Debit-at-emission + drop destroys money (P4); inject mints (P4b); shipped conservation test can't reach overflow; per-actor identity near-vacuous | **CONFIRMED** |
| 1.7 | Journal under-reports drops: injection + construction drops in no record (P3) | **CONFIRMED** |
| 1.8 | Bench 100k differential | UNTESTED (not re-executed) |
| 2.1 | ORL1 torn-tail boundaries: newline-terminated truncation, split codepoint, complete bad final line, semantic-error paths | **REPELLED** |
| 2.2 | ORL1 cap bypass in-crate | **REPELLED** |
| 2.2b | EffectStateLog has no cap anywhere (resource footnote) | **CONFIRMED** (low) |
| 2.2c | Dispatch-side writer shape parity | UNTESTED (writer not in repo) |
| 3.1 | Sheaf-H1 live frozen protocol | UNTESTED (not on disk) |
| 3.2 | Sheaf-H1 design circularity: shared provenance, definition leak, selection bias, baseline parity | **CONFIRMED** (design level) |

**Bottom line:** graphapp's core determinism survives a real swing —
that part is genuinely well built. What does not survive is the
*evidentiary* story around it: the journal proves less than the report
says (partial folds, unkeyed chain, missing drops), and the Ledger's
conservation claim is unconditional in prose and conditional in fact.
ORL1 round 2 is the cleanest work of the night: both fixes held on
every boundary constructed. The sheaf experiment's danger is not where
its own red team pointed (labels) but one level up (definitions and
provenance) — and its frozen protocol needs to exist as a file before
it can be trusted to have been frozen.

## ERRATA — 2026-11-29 (append-only; original text and signature unchanged; operator-directed)

Appended under the deslop audit (DESLOP-HOG-2, finding #15). The phrases
below remain in the original text above; for any future citation, the
corrected statements here supersede them. (The separate operator-review
errata, REDTEAM-WAVE2-ERRATA.md, covers two reasoning errors in this
report — the journal-forgery framing and the overflow-probability
claim. This block covers the deslop items only.)

1. §4, verbatim: "ORL1 round 2 is the cleanest work of the night: both
   fixes held on every boundary constructed."
   Corrected: "ORL1 round 2: both fixes held on every boundary
   constructed in §2." The ranking is withdrawn: "cleanest of the
   night" ranks against a comparison set of three attack targets, two
   of which were chosen because they were new and suspect; the evidence
   clause after the colon is the whole finding.
2. §1.5, verbatim: "It is scaffolding wearing a proof."
   Corrected (the plain statement the preceding sentences already
   make): the HLC receive rule was never exercised with real stamps by
   the engine; `hlc_logical` at commit equals the actor's per-tick
   message count, so as built the HLC carries no causal information
   beyond (tick, per-tick count).
3. §Mandate, verbatim: "Politeness was treated as a failure mode."
   Withdrawn as self-dramatizing; it carries no factual content.
