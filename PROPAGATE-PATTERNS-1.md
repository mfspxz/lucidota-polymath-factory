# PROPAGATE-PATTERNS-1 — Two checks from the ORL1 fixes, applied to 12 append/recovery sites

Checks (from the fixes in `organelle-host/src/receipt_log.rs`, commit `c39dd48`):

- **P1 — Writer/reader invariant symmetry.** Every invariant recovery
  enforces must be enforced by the writer before writing. (ORL1
  instance: recovery rejected >64 MiB records that `append` happily
  wrote, making the log unloadable.)
- **P2 — Corruption-vs-torn-tail discrimination.** Recovery may
  truncate only a demonstrably partial final record; corruption
  anywhere else fails closed *without modifying the file*. (ORL1
  instance: a mid-file non-UTF-8 line silently discarded all later
  valid records.)

Method per site: writer + recovery code read side by side; verdict per
pattern; defects get a failing test or an executed reproduction, a
sized fix, and a landing only where the fix shape is identical to
ORL1's and the suite runs under systemd.

## Matrix

| Site | P1 | P2 |
|---|---|---|
| organelle-host ORL1 (reference) | fixed `c39dd48` | fixed `c39dd48` |
| **dispatch-fabric `DurableEffectLog`** | APPLIES-CLEAN | **DEFECT-PRESENT → FIXED `a47b5bf`** |
| **~/ledger/ledger.py** | **DEFECT-PRESENT** | **DEFECT-PRESENT** (proposal only) |
| **proof-ledger `ledger.rs`** (`pl`) | **DEFECT-PRESENT (minor)** (proposal only) | APPLIES-CLEAN |
| proof-ledger `wsign.rs` manifest | APPLIES-CLEAN | NOT-APPLICABLE |
| mneme-raw `RawStore` + `RawAppender` | APPLIES-CLEAN | APPLIES-CLEAN |
| claim-reconciler event store | APPLIES-CLEAN | NOT-APPLICABLE (fails closed; no recovery exists) |
| eventd outbox (`events.jsonl`) | NOT-APPLICABLE | NOT-APPLICABLE |
| terminal-audit `collector.py` | NOT-APPLICABLE | NOT-APPLICABLE |
| SITG store | NOT-APPLICABLE (SQLite) | NOT-APPLICABLE (SQLite) |
| luci2ota `SqliteStore` + `EncryptedFsCas` | NOT-APPLICABLE / clean by construction | NOT-APPLICABLE (atomic rename + AEAD) |
| graphapp journal | NOT-APPLICABLE (in-memory) | NOT-APPLICABLE (in-memory, by design) |
| ref-ledger-append (extra site) | NOT-APPLICABLE | NOT-APPLICABLE (+ observation) |

**Score: 12 sites audited · 3 defects found · 1 fixed and committed ·
2 sized proposals · the rest clean or honestly not-applicable.**

---

## DEFECT 1 — FIXED: fabric-dispatch `DurableEffectLog` (P2)

`~/workspace/dispatch-fabric/crates/fabric-dispatch/src/idem.rs`,
`DurableEffectLog::open` (pre-fix lines 394–400):

```rust
Err(_) => {
    // Non-UTF8 tail can only be a torn append: truncate.
    break;
}
```

The UTF-8 decode branch broke out of the replay loop
*unconditionally* — no check that the bad line was final or
unterminated. The truncation at the end of `open` then cut the file
at the last good line. **A non-UTF-8 line mid-file silently discarded
every valid record after it** — the exact ORL1 defect (c), living in
the production original of which ORL1's `EffectStateLog` is the
host-side mirror (idem.rs:331–334 documents the mirroring). The JSON
branch directly below (pre-fix :405–424) already applied the correct
torn-tail rule — the same intra-function asymmetry as ORL1 pre-fix.
Blast radius: this file is the *sole* effect-state truth for a
deployment; a mid-file bad byte would rewind confirmed effects to
UNKNOWN on reopen — the double-send class the log exists to prevent.

**Fix (identical shape to ORL1's):** the UTF-8 branch now computes
`is_torn_tail = offset >= bytes.len() && !line.ends_with(b"\n")`;
only then does it break (truncate). Otherwise it returns
`InvalidInput` naming the byte offset, before any `set_len` — the
file is untouched. Production diff ≈ +18/−2.

**Regression tests (ORL1's shape and names), in idem.rs tests:**

- `mid_file_invalid_utf8_refuses_recovery_without_modifying_file` —
  valid record, complete non-UTF-8 line, valid record: open errors
  AND file bytes byte-identical after the failed open.
  **Pre-fix: FAILED** (open succeeded and truncated).
  Post-fix: passes.
- `torn_tail_invalid_utf8_still_recovers_valid_prefix` — non-UTF-8
  final line without trailing newline still truncates to the valid
  prefix. Passed before and after.

**Verification:** full `cargo test -p fabric-dispatch` under systemd
(unit `idem-postfix`): **66 passed / 0 failed** (64 pre-existing + 2
new), TEST_RC=0. **Commit `a47b5bf`** on dispatch-fabric master,
selective staging (idem.rs only), +99/−2 total.

P1 at this site: APPLIES-CLEAN — no size/record invariant exists on
the reader side that the writer lacks; key constraints are enforced
by the shared types on both paths.

## DEFECT 2 — PROPOSAL: ~/ledger/ledger.py (P1 + P2, one root)

The canonical ledger has **no torn-tail discrimination anywhere**,
and its writer promotes a torn tail into permanent mid-file
corruption:

- Writer `append_locked` (ledger.py:106–113): if the file's last byte
  isn't `\n`, it writes `\n` — "healing" the tail — **without checking
  whether the tail line parses**. A crash-torn partial record is
  thereby terminated and entombed as a permanent unparseable line.
- Reader `iter_entries` (ledger.py:178–186): `json.loads(line)` with
  no error handling — one unparseable line crashes `read`, `search`,
  `id-backfill`, and `embed-backfill` with a raw traceback naming
  neither file nor line.

**Executed reproduction** (scratch `HOME=/tmp/ledger-repro`, real
ledger untouched): seed append → seq 1 OK. Plant torn tail (partial
JSON, no newline). Next `ledger.py` append → **succeeds, seq=3**,
torn line terminated in place. `ledger.py read --as owner` → prints
seq 1, then **crashes** (`json.decoder.JSONDecodeError`, ledger.py
line 160 via 186). One torn append permanently breaks every full
read until manual repair.

**Why no landing:** the fix shape is *not* ORL1's. This file is
append-only evidence under the standing lossless-repair directive —
amputation is a preserved+hashed+receipted operation, not something
the append path may do silently — and ledger.py has no test suite to
land against. **Sized proposal (~46 LOC):**

1. Writer (~10): before terminating an unterminated tail, try to
   parse it. Parses → terminate as today (the documented glued-lines
   case). Doesn't parse → it is a torn record: still preserve its
   bytes, but emit a loud stderr warning naming file + line, so the
   state is never silent.
2. Reader (~6): `iter_entries` raises a diagnostic naming file and
   line number instead of a bare traceback.
3. New `verify` subcommand (~30): set-based scan reporting every
   unparseable line with byte offset — the input a lossless-repair
   receipt needs.

## DEFECT 3 — PROPOSAL (minor): proof-ledger `ledger.rs` append pre-scan (P1)

`~/workspace/proof-ledger/rs/src/ledger.rs`. The strict reader
(`read_strict`, :52–80) and repair (`parse_line`, :207–215) both
enforce: every line is a JSON **object** with **schema:1**. The
writer's pre-scan (`append`, :130–142) enforces only "parses as
JSON" while re-reading the file to find the chain head — a line
holding `[1,2]` or `{"schema":2,…}` passes the scan (a `hash` field,
if present, even advances `prev_hash`), so `append` happily extends
a chain that `read_strict` refuses to read. The record append
*writes* is schema:1 by construction (:144); the asymmetry is in
what it builds upon.

**Reproduction recipe:** `PL_LEDGER=/tmp/x.jsonl`; append two
records via `pl`; edit line 1's `"schema":1` to `"schema":2`;
`pl append` again → succeeds; the strict read of the same file →
`Corrupt { line: 1, unsupported schema }`.

**Why no landing:** adjacent-but-different shape (pre-scan of
existing content, not the written record), and proof-ledger sources
are signature-carrying files (ledger.rs.sig / wsign.rs.sig exist) —
changes belong in that repo's own process. **Sized fix (~15 LOC):**
make append's pre-scan call the existing `parse_line` and map its
error to `LedgerError::Corrupt`; add one regression test (append
onto a schema-violating file must refuse).

**P2 at this site is APPLIES-CLEAN — the strongest P2
implementation among the sites where P2 applied (4 of 12).** `repair()` (:225–351) scans for the first bad
line, refuses unless it is the final line ("mid-file corruption:
refusing automatic repair"), chain-verifies the kept prefix *before*
truncating, truncates under lock + fsync, and appends an in-band
`repair` record carrying removed byte count + sha256 of the removed
bytes. It exceeds ORL1: the amputation itself is receipted.

## Clean sites — evidence

- **proof-ledger `wsign.rs`:** `guarded_append` (:180–248) validates
  the record (JSON, no trailing newline) *before* touching the file,
  flocks, single write + `sync_all`, read-back verify. No recovery
  path exists for the manifest; readers fail closed. P2
  NOT-APPLICABLE. (Its step-3 newline-termination of a torn tail is
  the same deliberate byte-preserving choice as ledger.py's — but
  manifest readers treat lines independently and fail per-record, so
  no silent-discard or crash cascade follows.)
- **mneme-raw** (`memory-system/crates/mneme-raw/src/lib.rs`):
  `RawAppender::open_inner` (:373–394) satisfies P2 as defined above — an unreadable
  line is accepted only as a torn tail (final, unterminated,
  checkpoint satisfied); anything else returns Err *before* any
  truncation (:412–421 truncates only the checkpoint excess / torn
  tail). `RawStore::open` (:178–193) fails closed on any unparseable
  line and never modifies the file. Writers validate
  (`NewRawRecord::validate`) and serialize only well-formed records.
  No size cap exists on either side — symmetric absence, not an
  asymmetry.
- **claim-reconciler** (`organelles/crates/claim-reconciler/src/lib.rs`):
  writer and reader share `read_store` (:333–360); `append_entry`
  (:362) runs the reader before writing, so the writer enforces
  everything the reader does by construction. No truncation/repair
  exists — corruption fails closed without modification, so P2 is
  NOT-APPLICABLE. Caveat (availability, not correctness): a torn
  tail bricks the store permanently; a `repair()` in proof-ledger's
  shape (~40 LOC) is the future fix, and amputation policy for an
  evidence store is an operator call.
- **eventd outbox:** the daemon only appends (`emit`, main.rs:376–411;
  serialized from a struct, valid by construction); consumers tail by
  offset and hold back only the trailing partial line (main.rs:591–599);
  nothing validates, truncates, or repairs `events.jsonl`. No
  append/recovery pair exists → both patterns NOT-APPLICABLE. (A
  complete-but-corrupt line is forwarded as text, never silently
  discarding later lines — the opposite failure shape from ORL1's.)
- **terminal-audit collector.py:** a reader of other processes'
  append-only logs (byte ranges + per-chunk sha256) and a writer of
  immutable, hash-chained, re-download-verified manifests. It never
  truncates or repairs sources — truncation/rotation is detected and
  flagged (TRUNCATED/ROTATED, :63–68). Its own checkpoint is written
  atomically (tmp + replace, :158–160); a corrupt checkpoint fails
  loud with the checkpoint NOT advanced. NOT-APPLICABLE both.
  Out-of-pattern observation: `scan` trusts a stored offset when
  size ≥ offset, so a same-inode truncate-and-regrow past the offset
  would be misread as appends — an offset-collector limitation,
  noted for the record, not P1/P2.
- **SITG** (`sitg/crates/sitg-core/src/store.rs`): SQLite store;
  writer/reader are SQL transactions (`begin/commit/fail_operation`,
  `verify_receipt_chain`). Torn-write recovery is SQLite's journal
  machinery. NOT-APPLICABLE both. (Audited the canonical
  `~/workspace/sitg`; the divergent staging copy remains a separate
  known issue.)
- **luci2ota** (`luci2ota-bin/src/store.rs`): `SqliteStore` = SQLite
  WAL + `synchronous=FULL` (:131–132) — NOT-APPLICABLE as SITG.
  `EncryptedFsCas::put` (:40–70) writes to a `.tmp` path and
  `fs::rename`s into place — atomic publish replaces torn-tail
  recovery; `get` fails closed on AEAD authentication (AAD = the
  plaintext digest), never modifies. P2 NOT-APPLICABLE, P1 clean by
  construction (content addressing). Observation: `put` does not
  fsync file or directory around the rename — a durability gap under
  OS crash, not a P1/P2 asymmetry.
- **graphapp journal** (`kernel-bench/graphapp/src/journal.rs`):
  in-memory by explicit design (module doc :20–24: "deliberately NOT
  a state-recovery log"). `verify_chain` returns the first bad index
  and the verified prefix; nothing persists, truncates, or repairs.
  NOT-APPLICABLE both — with a forward note: if the journal is ever
  persisted, both patterns become applicable and must be designed in
  at that point, with this file's matrix as the checklist.
- **ref-ledger-append** (extra site,
  `organelles/crates/ref-ledger-append/src/lib.rs:73–95`): write-only
  organelle; no reader/recovery in scope → NOT-APPLICABLE both.
  Observation: it appends without a tail-termination guard or fsync,
  so it would glue onto a torn tail left by another writer — the
  exact failure `guarded_append` step (3) exists to prevent.
  Sized proposal: ~12 LOC to mirror that guard.

## Bottom line

The same defect existed in one other file among the 12 sites audited:
dispatch-fabric's `DurableEffectLog`, the production original that
ORL1's `EffectStateLog` mirrors (2 instances among 12 sites audited).
It is fixed and committed (`a47b5bf`). The two
remaining defects are real but deliberately unlanded: both differ in
shape from ORL1's fix, and both sit on evidence stores whose repair
semantics are governed by stricter doctrine than a pattern lane may
override. Everything else in the estate already discriminates
correctly, fails closed, or — stated honestly — has no recovery
surface for the patterns to apply to.
