# VERIFY-ORL1-R2 — Second-lane verification of commit c39dd48 (ORL1 Round 2) (scratch copy, mutation-tested)

**Overall verdict: VERIFIED.** Both round-2 fixes are real, and both regression
tests are non-vacuous: each test fails when its fix alone is reverted, and passes
with the fix in place. Every boundary probe behaved as designed. No defects found within the two mutations and five probes run.

## Method / environment

- Target: `~/workspace/organelles` @ `c39dd48` ("ORL1-2: fail closed on mid-file
  invalid UTF-8; enforce MAX_RECORD_BYTES at append"), crate `organelle-host`,
  `src/receipt_log.rs`.
- All work was done in a scratch copy at
  `~/workspace/polymath-factory/work-verify/organelles-verify/`; the canonical
  tree was never mutated. Scratch `receipt_log.rs` before and after all phases:
  sha256 `8a05666379a10551ccb3785d93db79ab5b175244cc5c5937b848d70a5f892d6e`,
  byte-identical to the canonical file (verified at setup and again at teardown;
  canonical file's sha256 is unchanged).
- HARD RULE FOLLOWED: no test binary was ever executed from agent ancestry.
  Every cargo run went through systemd (`systemd-run --unit=<unit> --collect
  --wait /bin/bash ~/workspace/polymath-factory/work-verify/run-verify.sh <log>
  test -p organelle-host --offline …`); the runner exports `HOME=/home/hatch`
  and `PATH="$HOME/.cargo/bin:$PATH"`. dbus was already active on this boot.
  Logs: `work-verify/p1-full-suite.log`, `p2-probes.log`, `p3-mutation-a.log`,
  `p4-mutation-b.log`.

## Phase 1 — Full suite, unmutated code (unit `orl1-verify-p1`)

Command: `cargo test -p organelle-host --offline`

```
test result: ok. 79 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 112.81s
test result: ok. 0 passed; 0 failed; …
test result: ok. 6 passed; 0 failed; …
test result: ok. 7 passed; 0 failed; …
test result: ok. 5 passed; 0 failed; …
test result: ok. 10 passed; 0 failed; …
CARGO_RC=0
```

Total **107 passed / 0 failed** — exactly the expected count (103 baseline + 4
round-2 regression tests). The two 64 MiB boundary tests each ran >60 s, as in
round 2. **Verdict: VERIFIED.**

## Phase 3 — MUTATION A: fix (c) reverted alone (unit `orl1-verify-p3`)

Setup: in the scratch copy only, the `EffectStateLog::open` invalid-UTF-8 arm
was restored to the pre-fix behaviour `Err(_) => break` (scan stops at the bad
line; file is then truncated to `good_end`). Everything else pristine.
Command: `cargo test -p organelle-host --offline effect_state_tests -- --nocapture`

```
thread 'receipt_log::effect_state_tests::mid_file_invalid_utf8_refuses_recovery_without_modifying_file' (58822) panicked at crates/organelle-host/src/receipt_log.rs:730:9:
assertion failed: EffectStateLog::open(&path).is_err()
test receipt_log::effect_state_tests::mid_file_invalid_utf8_refuses_recovery_without_modifying_file ... FAILED
test receipt_log::effect_state_tests::crash_recovery_reconciles_instead_of_repeating ... ok
test receipt_log::effect_state_tests::reads_dispatch_schema_records ... ok
test receipt_log::effect_state_tests::torn_tail_truncated_on_reopen ... ok
test receipt_log::effect_state_tests::torn_tail_invalid_utf8_still_recovers_valid_prefix ... ok
test result: FAILED. 4 passed; 1 failed; 0 ignored; 0 measured; 74 filtered out
CARGO_RC=101
```

The target test **fails** with the fix reverted (under the old behaviour `open`
succeeds and silently truncates), and the failure is surgical: both torn-tail
tests still pass, proving the mutation restored exactly the pre-fix behaviour
and the regression test is sensitive to fix (c) specifically.
**Verdict: VERIFIED — test is non-vacuous.**

## Phase 4 — MUTATION B: fix (b) reverted alone (unit `orl1-verify-p4`)

Setup: in the scratch copy only, the `body.len() > MAX_RECORD_BYTES` check in
`ReceiptLog::append` was removed. Everything else pristine.
Command: `cargo test -p organelle-host --offline receipt_log_tests -- --nocapture`

```
thread 'receipt_log::receipt_log_tests::oversized_append_rejected_before_writing' (61731) panicked at crates/organelle-host/src/receipt_log.rs:831:36:
called `Result::unwrap_err()` on an `Ok` value: ()
test receipt_log::receipt_log_tests::oversized_append_rejected_before_writing ... FAILED
test receipt_log::receipt_log_tests::append_at_exact_cap_boundary_accepted_and_reloads ... ok
test result: FAILED. 1 passed; 1 failed; 0 ignored; 0 measured; 77 filtered out; finished in 153.81s
CARGO_RC=101
```

The target test **fails** with the cap removed — `append` returned `Ok` after
writing the 64 MiB+1 record — while the at-cap boundary test still passes,
proving the mutation is surgical and the regression test is sensitive to
fix (b) specifically. **Verdict: VERIFIED — test is non-vacuous.**

## Phase 2 — Boundary probes on unmutated code (unit `orl1-verify-p2`)

Five probe tests were appended to the scratch copy's `receipt_log.rs` (test-only
module `verify_probes`; production code untouched, removed again afterwards).
Command: `cargo test -p organelle-host --offline verify_probes -- --nocapture`.
Result: **5 passed; 0 failed.**

1. **JSON-path truncated final line** (EffectStateLog: valid reserve line +
   `{"op":"reserve","key":"probe:tor` with no trailing newline) →
   **torn-tail recovery**: open succeeds, the valid prefix's state is loaded,
   and the file is truncated to exactly the valid prefix bytes.
   `test …probe_effect_json_truncated_final_line_recovers ... ok`
2. **ReceiptLog torn body** (one valid appended record, then raw bytes: magic +
   length header for 512 + only 100 body bytes) → **torn-tail recovery** on the
   binary path: verbatim probe output
   `PROBE orl1 torn body outcome: Repaired { count: 1, dropped_tail_bytes: 112 }`.
3. **Corrupt line newline-terminated at EOF** (valid line + `this is not json\n`)
   → **fail-closed, confirmed by execution**: verbatim probe output
   `PROBE corrupt-eof open is_err: true`, and the file is byte-identical after
   the refused open. A newline-terminated bad final line is corruption, not a
   torn tail.
4. **Multi-byte UTF-8 codepoint split across a torn tail** (valid line + partial
   line ending in a lone `0xC3`, no newline) → **recovers**: valid prefix loads,
   tail truncated. Invalid-UTF-8-by-truncation is correctly classified as a
   crash artifact, not corruption.
5. **EffectStateLog at-cap / cap+1 via `append_record`** — OBSERVATION, as
   briefed (round 2 capped only `ReceiptLog::append`). Crafted valid reserve
   lines of exactly 67,108,864 bytes (cap) and 67,108,865 bytes (cap+1):
   ```
   PROBE append_record at-cap write result: Ok(())
   PROBE append_record cap+1 write result: Ok(())
   PROBE append_record reopen: at-cap state present: true; cap+1 state present: true
   ```
   `EffectStateLog` has **no size cap on either side** — `append_record` writes
   uncapped and `open` reads uncapped — so writer and reader are symmetric and
   nothing corrupts: both records round-trip cleanly. This is not the pre-fix
   ReceiptLog asymmetry (writer uncapped / reader capped); it is an uncapped
   path by design. Reported as an observation, not a defect. (If an operator
   ever wants a bound on effect-state record size, it would need to be added
   to both `append_record` and `open` together.)

## Bottom line

| Check | Result |
|---|---|
| Full suite, unmutated (107 expected) | 107 passed / 0 failed — VERIFIED |
| Mutation A (fix c reverted) → mid-file UTF-8 test | FAILS as required — VERIFIED, non-vacuous |
| Mutation B (fix b reverted) → oversized-append test | FAILS as required — VERIFIED, non-vacuous |
| Probe: truncated JSON final line (EffectStateLog) | Torn-tail recovery — as designed |
| Probe: torn ORL1 body (ReceiptLog) | Repaired{count:1, dropped:112} — as designed |
| Probe: corrupt newline-terminated line at EOF | Refuses, file unmodified — as designed |
| Probe: split multi-byte codepoint at torn tail | Recovers valid prefix — as designed |
| Probe: EffectStateLog append_record at cap / cap+1 | Both write + reload; no cap on that path — observation only |

Commit c39dd48's two fixes and their four regression tests hold up under
independent mutation testing. Scratch tree restored to pristine
(sha256 `8a056663…`); canonical tree untouched.
