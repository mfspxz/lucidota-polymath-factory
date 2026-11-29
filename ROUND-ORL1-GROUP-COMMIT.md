# ROUND ORL1-GROUP-COMMIT — group commit landed in the shipped module

Component: ORL1 receipt log (`organelles/crates/organelle-host/src/receipt_log.rs`)
Date: 2026-11-29 · Lane: land the throughput recommendation
(`ROUND-ORL1-THROUGHPUT.md` §6) under the factory treatment standard.
**Commit: `641e58d`** (branch `pipe-wave/ci-repair`, on top of
`c39dd48`) — one file, +408/−10. New file sha256 `5ed74dc5…`.
⚠ `receipt_log.rs.sig` is now stale relative to the new source;
re-signing belongs to that repo's wsign process and was not done in
this lane (same flag as the pattern-proposals lane).

## 0. Two evidence-base corrections, stated before the result

1. **The bench's "byte-identical" claim is stale.** The throughput
   lane's scratch copy (`orl1-bench-work/…/receipt_log.rs`, sha256
   `0727ceb1…`, 699 lines) is the **pre-Round-2 baseline**; canonical
   at lane start was the Round-2 file (sha256 `8a056663…`, 875
   lines). Diff = exactly the Round-2 fixes (append cap check,
   EffectStateLog UTF-8 torn-tail rule, their tests). The throughput
   conclusions carry over: Round 2 did not change the append hot
   path beyond one pre-write length comparison. But the bench
   numbers were measured against the baseline file, not the current
   shipped one — recorded here so the ALMANAC entry's provenance is
   honest.
2. **First baseline run failed 1 test — a stale test binary, not a
   code defect.** `oversized_append_rejected_before_writing` failed
   with the panic at `receipt_log.rs:826:36`, a *comment line* in
   the current source; the failing statement sits 12 lines lower in
   the current file — exactly the height of the Round-2 cap-check
   block. The shared target dir held a test binary built from an
   intermediate Round-2 state (tests present, cap check absent).
   After `touch` (content unchanged, git clean) + rebuild, the test
   passes and the true baseline is **107 passed / 0 failed**
   (lib 79 + 0 + 6 + 7 + 5 + 10), TEST_RC=0 — the stated count,
   verified first-hand.

## 1. What landed

Opt-in group commit alongside the untouched per-record `append`
(default unchanged, behaviour unchanged — its body now routes
through two private helpers, `serialize_capped` + `write_frame`,
with byte-identical error strings):

- `ReceiptLog::append_batch(&[Receipt]) -> Result<BatchAck, String>`
  — one-shot form: submits the slice streaming, one sync, one ack.
- `ReceiptLog::begin_batch() -> PendingBatch` — streaming form:
  - `submit(&Receipt) -> Result<Submitted, String>` writes the
    frame unsynced. `Submitted { position }` is a marker type whose
    docs state it is **not** an acknowledgement — there is no API
    shape in which submission returns anything ack-shaped.
  - `commit() -> Result<BatchAck, String>` performs the single
    `sync_all` and only then constructs the ack. `BatchAck { count,
    head_id }` = the records the covering sync made durable.
  - Fail-closed throughout: the first failed submission poisons the
    batch (later submits and commit refuse); an empty batch refuses
    to commit (an ack covering nothing would be a vacuous truth); a
    failed sync returns `Err` and **no ack exists**.
  - The per-record MAX_RECORD_BYTES cap is enforced inside batches
    at submit time, before the failing record's frame is written —
    an oversized member can never make the log unloadable, and is
    itself never written (Round-2 writer/reader invariant preserved
    per record).
- **The acceptance invariant, by construction:** an ack is a value
  that can only be produced by `commit` after `sync_all` returns
  `Ok` over every frame the batch wrote — the same sync, over the
  same framing, that `append` performs per record. "Acked ⇒
  durable" is therefore identical to the shipped path; what batching
  changes is only *when* the sync happens, never what an ack means.
  Unacked submissions are visibly the caller's: dropping a
  `PendingBatch` uncommitted is the crash case, and its docs state
  the caller must reconcile against recovery rather than assume
  presence or absence.
- Size: ≈165 production lines (API + docs) + ≈243 test lines. The
  throughput report estimated +60–90 LOC for the production half;
  the overrun is the doc comments carrying the ack contract and the
  `Submitted` marker type — the honesty is in the types, per spec.

## 2. Tests (all under systemd, `cargo test -p organelle-host`)

Baseline (pre-change, clean rebuild): **107 passed / 0 failed**.
Final: **115 passed / 0 failed**, TEST_RC=0 — lib 87 (79 + 8 new),
other targets unchanged (0/6/7/5/10). New tests, all passing by name:

- `batch_group_sizes_commit_and_reload` — group sizes **1/16/64/
  256**: ack count + head id correct; reopening reloads exactly the
  submitted chain in order.
- `batch_streaming_submit_is_not_ack_until_commit` — positions
  increment via `Submitted`; the ack exists only after commit.
- `batch_crash_window_acked_prefix_intact_unacked_never_acked` —
  the API-level post-write/pre-ack window: batch 1 committed
  (acked), batch 2 submitted then dropped uncommitted with the log.
  After reopen: the acked 16 are an intact prefix (no acked record
  lost); anything beyond them is at most batch 2's submissions in
  order (present-but-unacked), and no `BatchAck` ever covered them.
- `batch_oversized_member_rejected_and_never_written` — oversized
  member inside `append_batch` errors naming MAX_RECORD_BYTES, is
  absent after recovery; the record after it was never submitted.
- `batch_failed_submit_poisons_batch` — after a failed submit,
  further submits and commit both refuse.
- `batch_at_cap_member_accepted_and_reloads` — an exactly-at-cap
  (64 MiB) member inside a batch is accepted and the group reloads
  clean (boundary parity with recovery's `len > MAX` rule).
- `batch_empty_commit_refused` — empty `append_batch`/commit err;
  the log is unharmed and keeps serving `append`.
- `batch_write_failure_produces_no_ack` — under `__test_break`
  (ENOSPC), every batch path errors and no ack is producible;
  nothing reaches the real file (recovery = Fresh).

## 3. Host plumbing assessment (no call sites migrated)

Every call site of the shipped `ReceiptLog::append` in
organelle-host (grep-verified; `bin/crash_probe.rs` calls only
`enable_receipt_log`, not `append`):

| Site | Verdict | Why |
|---|---|---|
| `src/lib.rs:583` — `Host::emit_receipt` | **MUST NOT adopt as-is** | This is the synchronous-truth site the throughput report warned about: append's `Ok` is the gate for returning the receipt id to the invoker and entering the receipt in the in-memory chain; failure panics (fail-closed poison). Batching defers the ack past the point where the caller has already proceeded on the id. Adoption requires a host-level redesign (submit at emission, finalize ids at batch ack) that changes `emit_receipt`'s contract and every consumer of the returned id — a separate, deliberate change, not a drop-in. |
| `src/lib.rs:719` — `enable_receipt_log` adoption loop | **COULD adopt, no semantics change** | Bulk write-out of the pre-existing in-memory chain at attach time. No caller waits on any individual append as a durability ack for a new action — those ids were issued earlier, without a log. The loop's contract is whole-chain-or-nothing: `Ok` ⇒ chain durable before attach; `Err` ⇒ not attached, fail-closed. `append_batch` preserves both halves (one commit ack covers the chain; on error no attach, and the partial-prefix-on-retry hazard is identical in kind to today's per-record loop, handled by the same disk/memory match check). This is also the natural first adopter: a startup bulk write is exactly the group-commit win. |

Adjacent, for completeness: `EffectStateLog::append_record`
(private, this file) is a different function — the JSONL
effect-state writer behind `reserve`/`confirm`. **Must not batch:**
a reserve must be durable *before* the external effect is
attempted and a confirm before it is reported done; deferring
either ack reopens the double-send window the file exists to
close.

## 4. ALMANAC

- Entry 6 filled from `ROUND-ORL1-THROUGHPUT.md` and flipped to
  MEASURED-HERE: 494 B real grid (19.6 → 3,506 rec/s, 17–179×),
  the collapse with record size (~5× at 64 KB, ~2.6× at 64 MB),
  durable rec/s per CPU-second ~2,222 → ~50,000 (**~25×**), ack p50
  unchanged at G≤64, crash injection 6/6, and the environment
  caveats (fsync=volatile overlay, load 21–43, ratios not
  absolutes). Landing of this API recorded in the entry.
- New Entry 7 (MEASURED-HERE, fix not yet designed): recovery is
  the large-log bottleneck — opening a 1 GiB log costs **39–48 s**
  (full read + parse + re-hash, ~25 MB/s) on every host start.

## 5. Verification boundary

IMPLEMENTED + TEST-VERIFIED (115/115 under systemd, commit
`641e58d`). Not integration-verified: no host call site uses the
batch API yet (deliberately — §3 is the adoption map, and the
`emit_receipt` redesign is a separate decision). The OS-level
crash-injection evidence for the semantics remains the throughput
lane's 6/6 (§5 of its report); this lane added the API-level
crash-window test, not a second injection pass.
