# GRAPHAPP HARDENING — red-team findings P1–P5 addressed (P2c and two contract hazards open — see Findings NOT closed), P6 verified at zero drops

**Target:** `~/workspace/kernel-bench/graphapp` · **Source of findings:**
`REDTEAM-WAVE2.md` §1 + executable probes in `redteam-probes/`.
**Preservation note:** the graphapp tree is not a git repository (no
repo at or above it), so "preserve as found" was satisfied by
in-place minimal edits only — no file was deleted or restructured,
and every change is enumerated below. Probes were re-run after the
fixes (`redteam-probes` unit, log in `graphapp/run/harden-run.log`).

**Suite totals (final run, systemd unit `graphapp-harden3`,
`run/harden-run2.log`):** lib unit tests 3 · dangling_tests 6 ·
hardening_tests 14 · selfcorrect_tests 4 · spec_tests 9 —
**36 passed / 0 failed, TEST_RC=0**. Bench: journal hash sequences
identical across sequential / parallel-1 / parallel-4 at 100,000
actors (54 ticks compared), BENCH_RC=0. The bench's final digest
changed (`06596d65…` → `6ba45e09…`) — expected: the genesis record
and the complete folds change the chain's contents, not its
cross-backend identity.

---

## P1 — Fold completeness · FIXED

**Fix:** every shipped class's `state_fold` now folds every field of
its state.
- Ledger (`classes.rs`): balance, **escrow** (new, see P4),
  total_in, total_out, n_tx, **hlc_last**, **violation**.
- PageRank: rank, pending, **deg_out**.
- Counter: count, sum, **last**, **forwarded**.
- SelfCorrect (scope extension — same defect class, found during the
  fix; the red team had not covered this newer class): value,
  version, the full dependency **cache**, the **used**-version
  vector, computed, **announced**, recomputes.

**Regression tests:** one fold-completeness test per class
(`p1_*_fold_covers_every_field`): each field is mutated in isolation
and the fold must change. 4 tests.

**Probe before/after:** P1a/P1b/P1c printed CONFIRMED with identical
folds (e.g. Ledger `0x9b8a75eb…` for all three states) → after:
**REPELLED**, all folds distinct (e.g. endowed `0x7221626e…`,
violation `0x5d77847e…`, hlc_last=999 `0x9e7d0d5d…`).

## P2 — Journal commitment · FIXED (to the unkeyed bound, stated honestly)

**Fixes (`journal.rs`, `engine.rs`):**
1. **Strict tick sequence:** `verify_chain` now rejects any record
   whose `tick` is not exactly its index (genesis = tick 0, then
   1..=n consecutive) and any record with `hlc_physical != tick`.
   The probe's fabricated ticks-5/6/7 chain is rejected at index 0.
2. **Head commitment:** new `JournalAnchor` (record count +
   head `digest` + head `state_digest`) with
   `verify_against_anchor` in ORL1's ReceiptAnchor style, returning
   a typed `AnchorError` (`Chain(i)` / `Empty` / `LengthMismatch` /
   `HeadMismatch`). `JournalAnchor::of` an empty journal is `None` —
   an anchor check can never vacuously pass.
3. **Honest bound:** `journal.rs` docs and BUILD-REPORT §1.4
   corrected — "detects any tampering" is replaced by: naive-edit
   detection + structural invariants from the chain alone;
   completeness/authenticity only relative to a pinned anchor; an
   unkeyed chain cannot do more, and the report now says so.

**Regression tests:** `p2_fabricated_chain_rejected_by_tick_sequence`,
`p2_anchor_catches_truncation_and_rewrite` (truncation →
`LengthMismatch{anchored: 11, found: 8}`; recomputed rewrite →
`HeadMismatch`; foreign anchor rejected).

**Probe before/after:** P2a CONFIRMED → **REPELLED**
(`verify_chain -> Err(0)`). P2b: the probe's own slice arithmetic
shifted with the genesis record and it now prints REPELLED;
substantively, a truncated prefix still verifies *alone* (that is
the crash-recovery property) and is caught *against the anchor* —
proven by the crate test, not by the probe. **P2c remains CONFIRMED
against `verify_chain` alone, by design of the honest bound:** a
recomputed rewrite verifies unkeyed; it is the anchor check that
rejects it (crate test proves `HeadMismatch`). This is the finding's
correct terminal state for an unkeyed chain — closing it further
would require a keyed MAC, which is a substrate-design decision, not
a hardening fix.

## P3 — Drop accounting · FIXED

**Fix (`engine.rs`):** the journal opens with a **genesis (tick-0)
record** carrying the construction drops, and every record's
`dropped` field is now **cumulative** through the end of its tick
(per-tick delta = difference of consecutive records). A journal-only
audit reproduces `dropped_total` exactly from the last record.
Existing spec tests were re-indexed for the genesis record and one
assertion corrected to the cumulative semantics (tick-1 record in
the injection scenario = 12 = 6 injection + 6 emission drops, now
also asserted equal to `dropped_total` at that point).

**Regression tests:** `p3_journal_accounts_for_injection_drops`
(probe P3a scenario), `p3_journal_accounts_for_construction_drops`
(P3b scenario: genesis record carries the 6), `p3_journal_last_
record_always_reproduces_dropped_total`.

**Probe before/after:** P3a CONFIRMED (journal sum 0 vs total 6) →
**REPELLED** (sum 6). P3b CONFIRMED → **REPELLED** (cumulative sum
18 = 6 genesis + 6 + 6 across the probe's records — the cumulative
semantics, stated in the record's docs).

## P4 — Ledger semantics · FIXED (escrow + drop-return contract)

**Fix — escrow + drop-return: the shipped Ledger conserves exactly
with drops active (tests), provided the class implements
`on_dropped`; classes that don't still lose the dropped amount:**
- **Engine:** `deliver_all` records each dropped message against its
  sender; at the start of the sender's next phase, `process_range`
  hands the *messages themselves* back via the new
  `ActorClass::on_dropped` callback (drop order preserved). Returning
  the message, not a count, is what makes refunds exact — amounts
  differ per transfer and drops are an arbitrary subsequence of an
  emission.
- **Ledger (`classes.rs`):** senders debit `balance` into a new
  **`escrow`** field at emission. `on_dropped` refunds escrow →
  balance. `on_commit` first settles: the un-refunded escrow
  remainder was delivered and moves to `total_out`; the
  double-entry identity is checked at that settle point. The class
  doc now states the invariant in this form (it holds for classes
  implementing the `on_dropped` contract):
  Σ(balance + escrow) + in-mailbox value ≡ N × ENDOWMENT + injected
  value at every instant; Σ balances ≡ that exactly at quiescence.
- **Injection:** `Engine::inject` is documented as a **host
  privilege** (a mint for value classes) and every injection is
  counted (`injected_total()`); the conservation oracle accounts for
  injected value explicitly instead of discovering it as a
  discrepancy.

**Regression tests:** `p4_ledger_conserves_with_drops_active`
(shipped Ledger at C=1 — the fan-in collision shape the old suite
could never reach: drops > 0 occur, then exact conservation at
quiescence with escrow settled to 0, no violations, processed ==
delivered); `p4_fanin_pattern_conserves_under_overflow` (the probe's
FanIn scenario rebuilt on the escrow contract: full 16,000 of 16,000
survives, vs the broken pattern's 15,300); `p4_injection_is_counted_
host_privilege` (total == endowment + injected, `injected_total ==
1`).

**Probe before/after — read carefully:** probes P4 and P4b still
print **CONFIRMED**, and that is the honest result. P4's probe class
is the red team's own minimal replica of the *old pattern* — it
implements no `on_dropped`, so it still destroys value; the fix
lives in the shipped Ledger + the engine contract, and the
equivalent scenarios against the shipped class pass (above). P4b's
mechanism is unchanged *by design*: injection still credits — it is
now a documented, counted privilege, and the finding (silent minting
breaking the advertised conservation) is closed by the accounting,
not by removing the host's ability to inject. The probes as written
assert the old expectations; the crate tests assert the new
contract.

## P5 — HLC receive rule · FIXED (real stamps wired + exercised)

**Fix (`engine.rs`, `backend.rs`):** new optional
`ActorClass::stamp_of(&msg) -> Option<Hlc>` (default `None`).
`process_range` applies the HLC receive rule with the sender's real
stamp when the class supplies one, falling back to the collapsed
`(tick-1, 0, 0)` stamp otherwise. The `process_range` doc states
both paths.

**Regression test:** `p5_receive_rule_with_real_stamp_advances_
logical_past_count` — one injected message stamped
`(physical 1, logical 99, node 7)` is processed in tick 1: the
receiver's HLC merges the stamp (logical → 100) and ticks (→ 101),
so `header.hlc_logical == 101` and the journal's tick-1
`hlc_logical == 101` while `processed == 1` — the logical component
is provably not a per-tick message count when real stamps flow.
The unstamped actor shows the plain collapse (0), pinning the
difference to the stamp path.

**Probe before/after:** the red team filed P5 as a semantics gap
(§1.5, no executable probe — determinism sub-attack REPELLED). The
gap is closed for classes that carry stamps; classes whose messages
carry none still run on collapsed stamps, which the docs now scope
as such.

## P6 — Leaky-normalize equivalence · VERIFIED at zero drops, degradation bounded

Operator's claim: under uniform teleportation + uniform dangling
redistribution, normalized(leaky) == redistributed at convergence.
Test: `p6_leaky_normalized_equals_redistributed_at_zero_drops`,
dangling-heavy fixture (N=120, 50% dangling), 500 ticks, damping
0.85, measured values from the run:

| Configuration | Drops | max abs Δ (normalized leaky vs redistributed) |
|---|---|---|
| Base graph, C=256 (zero-drop) | 0 | **3.121e-8** (leaky sum 0.294255 — genuinely leaky) |
| Hot graph (hub in-degree 60), C=256 (zero-drop) | 0 | **9.102e-8** |
| Hot graph, C=4 (with drops) | 28,557 | **9.994e-2** |

**Conclusion, as ordered:** the equivalence **holds at zero drops**
to f32 precision (~1e-7, six orders inside the 1e-3 gate), on both
graph shapes. Therefore the Redistribute variant's
O(N)-messages-per-dangling-node cost is **unnecessary whenever only
the normalized distribution is consumed** — leaky + one
normalization pass produces the same ranking vector. The estate
default question (GRAPHAPP-FIXTURES.md) thereby reduces to: *does
any consumer need unnormalized mass?* (Absolute rank mass, mass-
leak as a signal, or per-tick Σrank accounting would be such
consumers; ranking, top-k, clustering inputs are not.) Under drops
the equivalence collapses (Δ ≈ 0.1, ~6 orders of magnitude worse):
leaky+normalize is **not** a safe substitute on any lossy delivery
path — the substitution is licensed only where delivery is lossless
or drops are accounted and bounded.

---

## Diff summary

No git exists for this tree; sizes are net line deltas of the
edited regions, by file:

| File | Change |
|---|---|
| `src/journal.rs` | +~110 lines: tick/hlc invariants in `verify_chain`, `JournalAnchor` + `AnchorError` + `verify_against_anchor`, honest-bound docs, cumulative-`dropped` docs |
| `src/engine.rs` | +~85 lines: genesis record, `drop_returns` plumbing, cumulative dropped, `inject` privilege docs + `injected_total`, trait hooks `on_dropped` / `stamp_of` |
| `src/backend.rs` | +~25 lines: `PhaseWork.drop_returns`, drop-return step + real-stamp receive in `process_range`, parallel zip |
| `src/classes.rs` | +~70 / −~15: complete folds (×3), Ledger escrow field + settle/refund contract + docs |
| `src/selfcorrect.rs` | +~18: complete `ScState` fold |
| `src/lib.rs` | +2: anchor exports |
| `tests/hardening_tests.rs` | new, 669 lines: 14 tests (P1 ×4, P2 ×2, P3 ×3, P4 ×3, P5 ×1, P6 ×1) |
| `tests/spec_tests.rs` | ~15 lines re-indexed/corrected for genesis + cumulative semantics |
| `BUILD-REPORT.md` | §1.4 tamper bound corrected; §1.3 injection privilege note |

## Findings NOT closed at this layer

- **P2c (recomputed-rewrite forgery)** — cannot be closed by an
  unkeyed chain; the anchor is the fix, and anchoring discipline
  (where the anchor lives, who pins it) belongs to the host/
  deployment layer, exactly as with ORL1's ReceiptAnchor.
- **§1.4 of the red team (Backend trait unenforced; Ledger
  `generating` flip discipline)** — outside this mission's P1–P5
  scope; both remain as documented contract hazards. The
  differential tests are the only police either has.
- **Probe P4/P4b verdicts** — remain CONFIRMED against the probes'
  own constructions, for the reasons stated in the P4 section; the
  shipped-class equivalents pass as standing tests.
