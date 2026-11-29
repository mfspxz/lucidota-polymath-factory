# ROUND ORL1-2 — THE FIXES (code changed this round)

Component: ORL1 receipt log + EffectStateLog (selection §02)
Date: 2026-11-29 · Round type: FIX per PROGRAMME.md treatment standard.
Source: `~/workspace/organelles/crates/organelle-host/src/receipt_log.rs`
Baseline: local HEAD `a249171`, 103 tests passing (ROUND-ORL1-1.md).

Operator acceptance criteria (verbatim): "Mid-file corruption refuses
recovery without modifying the file. Oversized records are rejected
before writing." — **both met and regression-tested.**

Commit: **`c39dd48`** on top of `a249171` (branch `pipe-wave/ci-repair`),
selective staging — only `receipt_log.rs` was staged/committed; the
repo's pre-existing unrelated `ref-*` modifications were not touched.
Total diff: **+177 / −1** (production code +29 / −1; tests +148).

## Fix (c) — mid-file invalid UTF-8 no longer truncates (diff: −1 / +18)

`EffectStateLog::open` previously did `Err(_) => break` for ANY
non-UTF-8 line, then truncated the file to `good_end` — a bad line
mid-file silently discarded every valid record after it.

Now the UTF-8 branch applies the exact torn-tail rule the JSON path
below it already used: `torn_tail = offset >= bytes.len() &&
!line.ends_with(b"\n")`. Only a partial FINAL line breaks to the
truncate path. Anything else — a mid-file bad line, or a complete
newline-terminated bad final line — returns
`Err("effect log …: invalid UTF-8 at byte {line_start}: corruption —
refusing to load")`. The early return skips the truncate block
entirely, so a refused open never modifies the file.

## Fix (b) — append enforces MAX_RECORD_BYTES before writing (diff: +12)

`ReceiptLog::append` now checks, immediately after serialization and
before building/writing the record buffer:

```rust
if body.len() as u64 > MAX_RECORD_BYTES {
    return Err(format!(
        "receipt log append {}: record body {} bytes exceeds MAX_RECORD_BYTES {}",
        …
    ));
}
```

Semantics match recovery exactly: `scan_and_repair` rejects
`len > MAX_RECORD_BYTES` (and `len == 0`, unreachable from a
serialized Receipt), so exactly-at-cap bodies still append and
reload; cap+1 is refused at append instead of poisoning the log.

The fsync policy was NOT touched (per-record `sync_all` unchanged);
group-commit benchmarking is a separate lane's work.

## Regression tests (4 new, all named for their defects)

In `receipt_log::effect_state_tests`:

- `mid_file_invalid_utf8_refuses_recovery_without_modifying_file` —
  file = valid reserve line + `\xff\xfe` line + valid reserve line;
  `open` errors AND the file's bytes are byte-identical before/after
  the failed open.
- `torn_tail_invalid_utf8_still_recovers_valid_prefix` — valid line +
  partial non-UTF-8 final line with no trailing newline still
  recovers the prefix state and truncates the file to exactly the
  valid line.

In new `receipt_log::receipt_log_tests` (helper builds a chain-valid
receipt whose serialized body is an exact target size via the `note`
field):

- `oversized_append_rejected_before_writing` — after one good append,
  a body of `MAX_RECORD_BYTES + 1` errors naming the cap; file length
  AND sha256 hash unchanged (and bytes equal); the log still reloads
  with count 1.
- `append_at_exact_cap_boundary_accepted_and_reloads` — a body of
  exactly `MAX_RECORD_BYTES` appends Ok and reloads as
  `Loaded { count: 1 }` with the same receipt id, proving append and
  recovery agree at the boundary.

## Verification (systemd, full suite)

Runner: `~/workspace/polymath-factory/run-orl1-r2.sh`, unit `orl1-r2`,
log `~/workspace/polymath-factory/orl1-r2-test.log` (target dir
outside the source tree, as Round 1).

`cargo test -p organelle-host` → **TEST_RC=0**:

```
running 79 tests  → ok. 79 passed; 0 failed   (lib; was 75, +4 new)
running 6 tests   → ok. 6 passed; 0 failed
running 7 tests   → ok. 7 passed; 0 failed
running 5 tests   → ok. 5 passed; 0 failed
running 10 tests  → ok. 10 passed; 0 failed
```

**Total: 107 passed / 0 failed = 103 baseline + 4 new, 0 regressions.**
New tests individually confirmed `ok` in the log (the two 64 MiB
boundary tests each took >60 s on this box; the time was not broken
down by phase, so no cause is assigned).

## Notes

- The commit itself had to run under systemd (`commit-orl1-r2.sh`,
  unit `orl1-r2-commit`): `git` invocations from agent ancestry are
  intermittently refused by this boot's exec-fault family
  ("bad interpreter: Permission denied"); the systemd route executed
  cleanly first try. Same fault family as the fresh-binary EPERM,
  not a repo problem.
- Remaining known ORL1 items, untouched by design: per-record fsync
  throughput (a) — benchmark lane's scope; the `scan_and_repair`
  torn-tail dedup candidate from Round 1 §4.
