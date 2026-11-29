# ROUND ORL1-1 — baseline + audit (NO code changes)

Component: ORL1 receipt log + EffectStateLog (selection §02)
Date: 2026-11-29 · Round type: BASELINE + CAPTURE + AUDIT per PROGRAMME.md
reduce protocol. No source was modified this round.

## 0. Source location and provenance

- Canonical local source: `~/workspace/organelles/crates/organelle-host/src/receipt_log.rs`
  (found via the SALVAGE home inventory
  `~/workspace/operation-salvage/inventory/home-files-2026-11-27.tsv`;
  the repo is the local `lucidota-organelles` tree).
- Local git HEAD: `a249171` ("LEAN SOVEREIGN Phase 2: workspace packaging
  pass"). Working tree clean for this file. File sha256:
  `0727ceb1be571a9a99d6dda15251c6a9725a969ebc7d992d71196496005a1b8b`,
  27,578 bytes — byte-size identical to the copies vendored across the
  estate (indy-reads, krampus-chimney, restored/, lucidota-boot snapshot).
- **Divergence vs the selection's cited commit `57cf62be`: UNKNOWN.**
  That commit object is not present in the local repo
  (`git cat-file -t 57cf62be` fails), so a diff against the audited
  commit cannot be produced locally. All verdicts below are against the
  local source at `a249171`. (An older 13,244-byte version of the file
  exists in `contract-bootstrap/` and `repomix-github-2026-11-20/`
  archives; the 27,578-byte version is the current estate-wide one.)
- Note: `ESTATE-SELECTION-PASTE-2026-11-29.md` was not present in
  `~/workspace/polymath-factory/` at round start (only PROGRAMME.md).
  §02's claims were taken from the operator's pasted selection text in
  the commissioning conversation, which quotes the same three residual
  issues audited here.

## 1. BASELINE

### LOC (counting method stated)

Method: `wc -l` for raw lines; "code lines" = awk count excluding blank
lines and lines whose only content is a `//` comment (doc comments
included in that exclusion).

| Unit | Raw lines | Notes |
|---|---|---|
| `receipt_log.rs` (whole file) | **699** | 537 code lines by the awk method above |
| ReceiptLog proper (record format, `ReceiptLog`, `ReceiptAnchor`, `scan_and_repair`, helpers) | lines 1–157 + 423–595 | ~331 raw lines |
| EffectStateLog block (`HostEffectState`, record schema, `EffectStateLog` + impl) | lines 158–421 | **264 raw lines** (~213 code lines in 174–421) |
| In-file tests (`mod effect_state_tests`) | lines 596–699 | 104 raw lines, 3 tests |

There are no in-file tests for `ReceiptLog` itself; its behaviour is
covered from `organelle-host`'s lib/integration tests (see below).

### Existing tests (systemd run, verbatim result)

Runner: `~/workspace/polymath-factory/run-orl1-r1.sh`
(`HOME`/`PATH` exported, `CARGO_TARGET_DIR` pointed outside the source
tree), unit `orl1-r1`, log `~/workspace/polymath-factory/orl1-r1-test.log`.

`cargo test -p organelle-host` → **TEST_RC=0**:

```
running 75 tests   → test result: ok. 75 passed; 0 failed
running 6 tests    → test result: ok. 6 passed; 0 failed
running 7 tests    → test result: ok. 7 passed; 0 failed
running 5 tests    → test result: ok. 5 passed; 0 failed
running 10 tests   → test result: ok. 10 passed; 0 failed
(plus two 0-test targets)
```

**Total: 103 passed / 0 failed.** Effect-state module tests, 3/3:

- `receipt_log::effect_state_tests::crash_recovery_reconciles_instead_of_repeating` — ok
- `receipt_log::effect_state_tests::reads_dispatch_schema_records` — ok
- `receipt_log::effect_state_tests::torn_tail_truncated_on_reopen` — ok

Receipt-chain coverage in the same run includes
`tests::receipt_chain_verifies`, `tests::receipt_ids_are_content_addresses`,
`tests::receipt_binding_immutable_and_tamper_evident` — all ok.

## 2. AUDIT — the paste's three residual issues

### (a) One sync_all per appended record — present in source. Effect on throughput: UNMEASURED

`ReceiptLog::append` (`receipt_log.rs:142-156`) does exactly one
`write_all` followed by `sync_all()` per receipt (sync at line 152);
the receipt id is only durable/returned after that fsync (documented
contract, lines 11-15). `EffectStateLog::append_record` (lines 343-353)
does the same per record (sync at line 348). There is no batch,
group-commit, or deferred-sync API anywhere in the module — the only
other `sync_all` calls are the post-truncate syncs (lines 331, 585).
So the structural fact — one `write_all` + `sync_all` per appended
record — is PROVEN from source. Whether fsync dominates append
latency was not measured. How much
it costs in receipts/sec on estate hardware is **UNKNOWN**: no
benchmark exists in the repo and none was run this round (baseline
round; a bench is a Round-2 candidate, §4).

### (b) Append does not enforce the declared recovery-side size limit — **PROVEN**

- Declared cap: `MAX_RECORD_BYTES = 64 * 1024 * 1024` (line 40),
  commented "Sanity cap on one record: anything larger is corruption,
  not a receipt."
- Recovery enforces it: `scan_and_repair` rejects
  `len == 0 || len > MAX_RECORD_BYTES` as corruption and fails closed
  (line 482).
- Append does not: `ReceiptLog::append` (lines 142-156) serializes the
  receipt and writes `body.len()` as the length prefix with **no check
  against `MAX_RECORD_BYTES`** (nor against 0). An oversized receipt
  would be appended and fsync'd successfully, and the log would then
  be **refused at next open** — append and recovery disagree about
  what is writable. Exactly the asymmetry the paste claims. PROVEN.

### (c) Effect-state reader truncates on invalid UTF-8 without confining corruption to the final record — **PROVEN**

In `EffectStateLog::open` (lines 243-249):

```rust
let text = match std::str::from_utf8(line) {
    Ok(t) => t.trim_end_matches(['\n', '\r']),
    Err(_) => break, // torn non-UTF8 tail: truncate below
};
```

The `break` fires for **any** line that is not valid UTF-8 — first,
middle, or last. After the loop, `if good_end < bytes.len()` truncates
the file to `good_end` (lines ~328-334). So a single invalid-UTF-8
line mid-file silently discards that line **and every valid record
after it**, and physically truncates the file — without ever checking
whether the bad line is the final line.

Contrast the JSON-parse path directly below it (lines 253-266), which
does it correctly: it computes
`torn_tail = offset >= bytes.len() && !line.ends_with(b"\n")`
(line 256) and returns a fail-closed corruption error for any
unparseable record that is not a torn final line. The UTF-8 path has
no equivalent guard. Secondary observation: even for the final line,
the UTF-8 path truncates a *complete* (newline-terminated) bad line
that the JSON path would have treated as corruption. PROVEN, exactly
as the paste states.

## 3. CAPTURE — behaviour surface (the capability set that must survive)

### ReceiptLog (ORL1)

- **Record format** (lines 9-10, 145-148): `magic[4]="ORL1" |
  body_len: u64 LE | body[body_len]` where body is the JSON `Receipt`.
  `LOG_FORMAT_VERSION = 1` (line 37, currently only referenced to stay
  load-bearing).
- **Chain verification on recovery** (`scan_and_repair`, lines 424-595):
  per record — magic must equal `ORL1`; length must be in
  `1..=MAX_RECORD_BYTES`; body must parse as `Receipt`;
  `r.compute_id() == r.id` (content-addressed sha256 id, no hand-rolled
  crypto in this module); `r.prev` must equal the previous record's id
  (first record's prev must be `"GENESIS"`); `seq` strictly increasing.
  Any complete-but-invalid record = corruption → `Err`, host refuses to
  attach (fail closed).
- **Crash semantics**: EOF mid-magic, mid-length, or mid-body = torn
  tail → file truncated to the last good record boundary (with fsync),
  outcome `RecoveryOutcome::Repaired { count, dropped_tail_bytes }`.
  Clean EOF → `Loaded { count }`; empty file → `Fresh`.
- **Durability contract**: fsync completes *before* `append` returns
  Ok; a returned receipt id is durable against process crash.
- **Test hook**: `__test_break()` swaps the handle to `/dev/full` so
  tests can prove fail-closed behaviour on ENOSPC.
- **Checkpoint scheme**: `ReceiptAnchor { format: u8, seq, head_id,
  count, ts }` (lines 76-87), a JSON file stored *outside* host control.
  Host-side API in `lib.rs`: `export_anchor` (lib.rs:774),
  `write_anchor` (lib.rs:792), `verify_against_anchor` (lib.rs:830) —
  checks the live chain still contains the exact (seq, head_id) pair.
  Honest bound (module docs, lines 66-74): detects rewind/rewrite at or
  before the anchor; does **not** detect tail truncation after the
  anchor, prefix-sharing forks, or anything about later receipts.
  `ReceiptAnchor::load` reads an anchor back (line 90).

### EffectStateLog (host-side view; writer of record is
`fabric-dispatch::idem::DurableEffectLog` — same file, same schema)

- **Format**: append-only JSONL. Record schema read-side:
  `op` / `key` / `reserved_ms` / `receipt.result_digest` /
  `provider_id`; extra fields (effect kind, task id, attempt, full
  receipt object) ignored on read (proven by
  `reads_dispatch_schema_records` test).
- **States**: `HostEffectState::Unknown { reserved_ms }` (reserved,
  outcome unknown — reconcile, never blindly re-execute) and
  `Proven { result_digest, provider_id }` (confirmed; conflicting
  digest refused). This UNKNOWN-vs-PROVEN split is the module's reason
  to exist: a receipt only exists *after* an effect completes, and the
  reserve marker covers the gap so a crash cannot invite a duplicate
  external send.
- **Transitions**: `reserve` — new key: fsync'd append first, in-memory
  state only after the append succeeds (append failure ⇒ no
  reservation, caller must not send); re-reserve of UNKNOWN = no-op
  returning existing state; reserve of PROVEN returns the proven state
  (do not re-execute). `confirm` — unreserved key = Err; conflicting
  digest over PROVEN = Err ("first digest wins"); same digest =
  idempotent no-op; UNKNOWN → PROVEN via fsync'd append.
- **Replay validation on open**: reserve-after-proven → Err;
  confirm-for-never-reserved → Err; conflicting confirm → Err;
  confirm without receipt → Err; unknown `op` → Err; unparseable
  complete record → Err (fail closed). Torn final line (partial JSON,
  no trailing newline) → truncated, mirroring ReceiptLog.
- **Status in-crate**: the whole effect-state API is
  `#[allow(dead_code)]` — "no in-crate caller yet. Kept deliberately"
  (lines 188-190). It is a mirror of the dispatch-side protocol, not a
  second store.

## 4. Candidates for a fix + tighten round (NO edits made)

Estimates are rough LOC deltas against the 699-line file; the gate for
any of them landing is the full §1 suite + differential behaviour
checks per PROGRAMME.md.

1. **Fix (c) — UTF-8 guard parity** (~+6 lines): give the UTF-8 branch
   the same `torn_tail` test the JSON branch has (line 256); non-final
   invalid UTF-8 → fail-closed `Err` naming the byte offset. Small,
   surgical, removes a silent data-loss path.
2. **Fix (b) — append-side size check** (~+4 lines): in
   `ReceiptLog::append`, reject `body.len() == 0 ||
   body.len() as u64 > MAX_RECORD_BYTES` before writing, with an error
   naming the cap. Restores append/recovery symmetry.
3. **Throughput option for (a) — explicit sync policy** (~+25-40
   lines): add an opt-in `append_batch(&[Receipt])` (one `write_all`,
   one `sync_all`) and/or a `SyncPolicy` on open (PerRecord default =
   current semantics; GroupCommit for callers that can tolerate it).
   The per-record default must stay the default — the durability
   contract in the module docs depends on it. Before any of this,
   **measure**: a small append bench (records/sec at fsync-per-record
   on this host) is needed to turn (a)'s UNKNOWN magnitude into a
   number (~30 lines of bench code, run under systemd).
4. **Tighten candidates** (capability-neutral, verify-gated):
   - The three torn-tail branches in `scan_and_repair` (magic / length
     / body EOF) repeat the same truncate-and-return block (~15 lines
     × 3); a single helper could cut ~25 lines. Risk: the branches
     differ in what has been read; only land if the differential suite
     stays green.
   - `LOG_FORMAT_VERSION` is dead weight carried by a
     `let _ = LOG_FORMAT_VERSION;` (line ~121) — either write it into
     the format or drop the constant (~-3 lines). Dropping changes no
     behaviour; writing it in is a format change and out of scope for a
     tighten round.
   - Effect-state `open` reads the whole file into memory
     (`read_to_end`) — fine at current scale; a streaming reader is a
     rewrite, not a tightening. Noted, not proposed.

None of these gets the file near 10% of 699 lines, and per the
programme charter that is expected: the 10% is the aspiration, zero
capability loss is the gate. This module is already dense,
single-purpose Rust; the honest Round-2 yield is correctness fixes
(1)-(2) plus small deduplication (4), not radical compression.

## 5. Round verdict

- Baseline: **recorded** (LOC + 103/103 tests green under systemd).
- Audit: paste claims (a) **PROVEN** structurally (magnitude UNKNOWN),
  (b) **PROVEN**, (c) **PROVEN** — all three residual issues are real
  in the local source at `a249171`.
- Behaviour surface: **captured** (§3).
- Code changes: **none** (per mission).
- Next round (ORL1-2): fixes (1) + (2) with regression tests for
  mid-file invalid UTF-8 and oversized append; append-throughput bench
  to price (a) before touching sync policy.
