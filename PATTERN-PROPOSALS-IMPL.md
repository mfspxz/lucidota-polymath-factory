# PATTERN-PROPOSALS-IMPL — the two sized proposals from PROPAGATE-PATTERNS-1, landed

Implements DEFECT 2 (~/ledger/ledger.py, P1+P2) and DEFECT 3
(proof-ledger ledger.rs, P1) from
[CLASS-TRUST-ANCHOR.md](CLASS-TRUST-ANCHOR.md)'s companion sweep,
[PROPAGATE-PATTERNS-1.md](PROPAGATE-PATTERNS-1.md). Treatment
standard per item: before-evidence preserved + hashed, test first,
smallest change, defect proven dead, legitimate behaviour proven
intact. Evidence bundle: `pattern-proposals-evidence/` (before-copies,
hashes, diffs, test logs).

---

## ITEM 1 — ~/ledger/ledger.py: torn-tail entombment

### Before-evidence

- `ledger.py` before: sha256
  `8f0d396bc6e2b62211fc4f10c6b97579c288f2083338bf729988320ec3cb26d3`
  (preserved at `pattern-proposals-evidence/ledger.py.before`).
- Real ledger data file before: `ledger-0001.jsonl` sha256
  `0634446516d6a21c35ddb4c724c6daa3c68fea0d55bf87f9b3e97b2d6bdfae44`,
  23,091 lines. (After-hash below differs by exactly one line —
  23,092 — a live append by the running system during this lane;
  `verify` and the test suite never open the real file for writing:
  tests run against scratch dirs, verify opens `rb` only.)
- Defect (from the propagation lane, re-confirmed by the new tests):
  `append_locked` terminated an unterminated tail with `"\n"` without
  parse-checking it, entombing a crash-torn partial record as a
  permanent unparseable line; `iter_entries` then crashed every full
  read with a bare `JSONDecodeError` traceback naming neither file
  nor line.

### Test suite first — `~/ledger/test_ledger.py` (new, stdlib only)

Five tests, all against scratch `LEDGER_DIR`s. Pre-change run
(`test-ledger-pre-change.log`): **FAILED (errors=4)** — the four
new-behaviour tests error (no `LedgerError`, no `cmd_verify`, writer
entombs silently); the one unchanged-behaviour test
(torn-tail-parseable terminates and appends continue) **passed**, as
required. Post-change run (`test-ledger-post-change.log`): **OK —
5 passed**:

- `test_torn_tail_unparseable_refuses_and_preserves_file` — writer
  raises `LedgerError` naming file + byte offset; file byte-identical.
- `test_torn_tail_parseable_terminates_and_appends_continue` — the
  documented glued-lines case behaves exactly as before.
- `test_reader_diagnostic_names_file_line_and_offset` — reader raises
  `LedgerError` with file, `line 2`, and the exact byte offset.
- `test_verify_healthy_log` — verify exits 0, reports HEALTHY.
- `test_verify_reports_entombed_bad_line_without_modifying` — verify
  exits nonzero, names line 2 + byte offset, file hash unchanged.

CLI smoke (scratch HOME) confirms the same end-to-end: append over a
torn tail exits **4** with the diagnostic on stderr (no traceback);
`verify` exits **5** on the damaged fixture.

### The change (diff: `pattern-proposals-evidence/ledger.py.diff`, +~150/−15)

1. **Writer** (`append_locked`): before terminating an unterminated
   tail, extract it (`_unterminated_tail`, backward pread scan) and
   parse-check it. Parses → terminate as today. Does not parse →
   raise `LedgerError` naming the file and the tail's byte offset;
   nothing is written, the torn bytes stay byte-preserved for a
   receipted lossless repair. No silent repair, no amputation — per
   the LOSSLESS REPAIRS authorization, the append path stops loudly
   instead of healing blindly.
2. **Reader** (`iter_entries`): reads binary, tracks line numbers and
   byte offsets; an unparseable line raises `LedgerError` —
   `"<path>: line N at byte offset M: unparseable JSON (...)"`.
   `main()` converts `LedgerError` to a one-line stderr diagnostic +
   exit 4 (no traceback) for both the write path and all readers.
3. **`verify` subcommand** (new): read-only whole-ledger scan
   (`scan_ledger_file`) reporting, per file: entries, lines,
   unparseable lines (each with line number + byte offset), missing
   seq count, seq discontinuities among seq-bearing entries, id
   mismatches vs `canonical_id`, unterminated-tail flag. Exit 0 when
   every line parses, 5 on parse damage. Modifies nothing.

### Real-ledger verify (read-only, verbatim)

```
ledger-0001.jsonl: 23092 entries, 23092 lines, 0 unparseable, 255 missing seq, 226 seq discontinuities, 6890 id mismatches
  chain line 164: seq 164 follows 157
  chain line 167: seq 167 follows 165
  chain line 242: seq 242 follows 240
  chain line 255: seq 255 follows 253
  chain line 619: seq 614 follows 618
  chain line 622: seq 622 follows 616
  chain line 665: seq 652 follows 664
  chain line 666: seq 666 follows 652
  chain line 668: seq 617 follows 667
  chain line 669: seq 669 follows 617
  chain ... and 216 more
verify: HEALTHY — every line parses; chain observations above; nothing modified
```
Exit 0. **No parse damage exists in the real ledger** — no entombed
line, nothing to repair, and per instructions none was attempted.
The chain observations (255 entries without seq, 226 seq
discontinuities, 6,890 stored ids that do not recompute under the
current `canonical_id`) are pre-v2 historical drift, reported as
state, not treated as damage.

### Commit

None — `~/ledger` is not a git repository. The change is receipted
by the preserved before-copy + sha256 pair: before
`8f0d396b…` → after
`5e565ff1748aaff3aa950c6bb511752ab194e4cdaa48fc2c5675a7852947f586`
(`ledger.py`); test suite sha256
`746ca07a69a1b3bdad9151f9d5cb109e8f4e83d2df8a932941a0f212d73794e9`.

---

## ITEM 2 — proof-ledger `ledger.rs`: append pre-scan asymmetry (P1)

### Before-evidence

- `rs/src/ledger.rs` before: sha256
  `bd1cd266a8b401da9194a678d89a1476650dc8d5501be2d6fa57f94dd4e105ec`;
  `rs/tests/durability.rs` before: sha256
  `212f6f88ac2222b390566a3969285cf0c01025350a6b2f5084e27f51c61c4ecd`
  (preserved in `pattern-proposals-evidence/`).
- Defect: `append`'s pre-scan accepted any line that parsed as JSON,
  while `read_strict`/`parse_line` require a JSON **object** with
  **schema:1** — so append would extend (and chain onto the `hash`
  of) a tail its own strict reader refuses.

### Regression test first — `append_refuses_to_extend_schema_violating_tail`

Added to `rs/tests/durability.rs`, in the file's existing style
(`LEDGER_LOCK` + `fresh_ledger`). Two scenarios: tail object with
`schema` bumped to 2, and a `[1,2]` non-object tail; each asserts
append returns `LedgerError::Corrupt { line: 2, .. }` and the file
stays byte-identical. Assertions run after the lock guard drops, so
a failure can never poison the shared `LEDGER_LOCK` (the first
pre-change run demonstrated exactly that cascade — 13/13 failed,
12 by poison — before the test was restructured; that log is kept
as `pl-durability-pre-change.log`).

Pre-change run (systemd unit `pl-scan-fix`,
`pl-durability-pre-change2.log`): **12 passed / 1 failed** — all
pre-existing durability tests green; the new test fails at
`expect_err` with `append must refuse a schema-violating tail: ()`,
i.e. append returned `Ok` on the corrupted tail. Defect reproduced
by execution.

### The fix (diff: `pattern-proposals-evidence/ledger.rs.diff`)

The pre-scan now calls the existing `parse_line` and maps its error
to `LedgerError::Corrupt { line: count, .. }` — writer and reader
enforce one invariant, stated once. +6/−3 lines in `append`; no
other production code touched.

### Post-change verification (full crate suite, systemd `pl-scan-fix`)

`pl-full-post-change.log`, **TEST_RC=0 — 106 passed / 0 failed**
across every target: lib unittests 62, cli_flags 3, **durability 13
(12 pre-existing + the new regression test)**, envelope_vectors 4,
projection 5, projection_incremental 13, rt_spree 4,
wsign_guard_stress 2, main 0. Defect dead; legitimate behaviour
intact.

### Commit

None possible here either: the proof-ledger repo's `.gitignore`
(line 7) ignores the entire `rs/` tree — the Rust sources are not
tracked by that repo, so there is nothing to commit into without
force-adding against the repo's own ignore policy, which this lane
did not do. Receipted by hash pair instead: `ledger.rs` before
`bd1cd266…` → after
`e1d8619b16f8d6224a4ddae49476cbd32241a83ac55f054ccdb199670ff925cb`;
`durability.rs` before `212f6f88…` → after
`b4ab24254b3cbd0a3e40262350ae5f2c4cf8d4a96b0db8e864fa38730bf7a1a9`.
Note for the operator: `rs/src/ledger.rs.sig` is a provenance
signature over the pre-change source and is now stale; re-signing
belongs to the repo's own wsign process and was not done here.

---

## Bottom line

Both sized proposals are landed and proven. The canonical ledger's
writer can no longer entomb a torn record — it stops, names the
file and byte offset, and leaves the bytes for a receipted repair;
its readers diagnose instead of tracebacking; and `ledger.py
verify` gives the estate a read-only parse/chain scan whose first
real run found **zero parse damage** in the live ledger. The proof
ledger's writer now enforces exactly the invariant its strict
reader enforces, with a regression test that failed before the fix
and passes after, inside a fully green 106-test suite.

