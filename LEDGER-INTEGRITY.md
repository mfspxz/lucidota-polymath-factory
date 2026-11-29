# LEDGER-INTEGRITY — what the 6,890 id mismatches actually are

Characterization only. Zero writes to the ledger or its code. Analysis was
read-only against a byte snapshot of `~/ledger/ledger-0001.jsonl`
(23,100 entries at snapshot time; the `verify` run that prompted this lane
saw 23,092 and reported 255 missing seq / 226 discontinuities / 6,890 id
mismatches — every one of those three numbers is reproduced exactly by the
taxonomy below). All counting was set-based: streaming passes with counters
and a sqlite sidecar read, no per-record inference.

## How `id` is computed today (from `~/ledger/ledger.py` source)

`canonical_id(entry)` = sha256 hex of the canonical JSON (keys sorted,
separators `(",", ":")`, `ensure_ascii=True`) of **every field except
`ts`, `seq`, `id`** — a denylist, so any extra field a writer adds becomes
part of identity. The v2 writer (`append_locked`) **always recomputes** the
id at write time; a writer-supplied `id` is never trusted. The v1 writer
(`ledger.py.v1-bak`, pre-2026-10-11) wrote **no id at all**.

`verify`'s mismatch test is `e.get("id") != canonical_id(e)` — so an entry
with **no stored id counts as a mismatch**. That single fact explains 95%
of the headline number.

## 1. ID mismatches — taxonomy (6,890 of 23,100 entries)

| Class | Count | What it is |
|---|---:|---|
| **id absent** | **6,525** | No `id` field stored. Identity exists only as recomputation. |
| **id present, non-canonical** | **365** | A stored id that is not the canonical id of this entry — nor of *any* entry in the file. |
| id matches recomputation | 16,210 | The healthy population. |

### 1a. id absent (6,525) — the pre-v2 legacy block, plus hook bypasses

- **seq ≤ 6,384: 6,349 entries.** The v1 era. The v2 upgrade note
  (`~/ledger/LEDGER-UPGRADE-v2.md`, 2026-10-11) states the policy verbatim:
  *"Existing 6,384 entries were NOT rewritten. Their IDs live in the
  sidecar `id-index.sqlite`."* Absence here is a **documented design
  state**, not damage. (The 6,349 vs 6,384 delta is boundary noise: some
  pre-v2 entries carry no int seq and fall in the next band.)
- **No int seq: 138 entries** (all eras) — appended by writers that set
  neither id nor seq (raw appends, neither v1 nor v2 code path).
- **seq > 7,000: 38 entries**, seq range 15,540–22,938, ts to 2026-11-27.
  Actors: `hook:nim-claimant` (20), `hook:eventd-watchdog` (7),
  `never-done-memory-hook` (3), `never-done-hook` (2), others (6). Hook
  writers appending directly to the file, bypassing `ledger.py`.

Per-1000-seq mismatch density confirms the era shape: buckets seq
0–5,999 are 100% mismatch (all id-absent), the 6,000s bucket drops to
38.4% (the v2 transition), buckets 7,000–13,999 are ~0%, and later
buckets carry only the sparse foreign-id population below.

### 1b. id present, non-canonical (365) — foreign ids from bypass writers

Because the v2 writer always recomputes, **no entry in this class passed
through the current `ledger.py` write path**. Each shape is a writer that
minted its own `id` and appended directly:

| Shape | Count | Seq range | Population (markers) |
|---|---:|---|---|
| UUID (36-char) | 190 | 14,752–18,022 | `type=observation`; `hook:nim-claimant` 175, `hook:eventd-watchdog` 11 |
| sha256-length hex (64) | 119 | 6,384–23,064 | mixed hooks (`eventd-watchdog` 21, `nim-claimant` 19) + others; derivation **not reproduced** (below) |
| 32-char hex | 39 | 14,655–22,985 | `hook:nim-claimant` 30, others 9; not md5 of the canonical blob or summary, not truncated sha256 |
| 47-char | 7 | 16,898–16,937 | `hook:nim-claimant` observations |
| short strings (10–33 chars) | 9 | 6,049–6,053 + scattered | a 5-entry `close-shit-campaign` claim batch at the v2 boundary (seq 6,049–6,053); 2 `muse` incident entries; 1 backup-queue hook entry |
| empty string | 1 | 17,148 | `hook:nim-claimant` |

Derivation testing on the 119 sha256-length ids — all negative:
canonical variants (including/excluding `ts`, `seq`, `access`; default
separators; `ensure_ascii=False`; unsorted keys), sha256 of the raw line,
sha256 of the previous line (a chain hypothesis), md5 forms, summary /
detail hashes, and a full single-field-deletion sweep (canonical of the
entry minus each field in turn). **Verdict: an alternate or early
canonicalization, or another implementation's hash (several bypass
writers are JS-side); not reproducible from the current Python scheme.**
This does not strand the entries: their content identity is recoverable
by recomputation like every other entry's.

**What the 6,890 means, deflated:** stored `id` is a reliable identity
handle for only 16,210 of 23,100 entries (70%). For 6,525 entries there
is no stored handle (a documented legacy state for ~6.35k of them); for
365 entries the stored handle is a foreign key from a bypass writer and
must not be trusted as content identity. Content identity itself is
intact for **all** entries — it is a pure function of the content, and
the sidecar index is keyed by recomputation (§3).

## 2. Seq gaps — three different things wearing one name

`verify`'s "255 missing seq" and "226 discontinuities" conflate distinct
phenomena. Separated:

**(a) Entries lacking an int seq: 255** — 252 with no `seq` field at all
plus 3 with a non-int seq: seq `"amendment-4-direction"` (line 996, a
writer bug), seq explicitly `null` (line 14,531), seq `"18450"` as a
string (line 18,450). These are the raw-append population of §1a.

**(b) Missing seq numbers: 276** in [1, 23,100], in 207 ranges.
Distribution by band: <2,000: 32 · 2,000–13,999: 7 · 14,000–16,999: 118 ·
≥17,000: 119. **237 of 276 holes are in the hook era (seq ≥ 14,000)** —
the same bypass writers: `ledger.py` assigns seq = line count at append,
so every foreign line (own seq, duplicate seq, or none) opens a hole in
the number space. The sparse early holes come from the backfill blocks
in (d).

**(c) Duplicate seq values: 21** values appearing exactly twice:
614–617, 652, 710, 1141 (early era), 15552, 15554, 16280, 16441, 16513,
16519, 16657, 18484 (hook era), 23036, and **22636, 22667, 22754, 22756,
22798 — the torn-line cluster**: `ledger.py`'s own repair comment names
lines 22666/22753/22755/22797 as lines that held two records each; when
glued lines were split, line numbers shifted but assigned seqs did not,
minting duplicates exactly at the repair sites.

**(d) Out-of-order transitions: 19** of the 226 discontinuities are
backward jumps, concentrated at seq 157–1,142: e.g. 618→614, 664→652,
667→617, 748→710. Blocks of entries carrying lower seqs appended after
higher ones — bulk imports/backfills written with a foreign seq counter,
interleaved into the main sequence.

Consistency check: 22,845 entries carry an int seq over 22,824 distinct
values (21 duplicates), max seq 23,100, 276 numbers missing —
22,824 + 276 = 23,100. The remaining 226 discontinuities are exactly the
file-order transitions these four phenomena produce. Nothing here
requires lost entries: every hole is accounted for by a seq-less,
foreign-seq, or duplicate-seq line. (Loss cannot be *proven* impossible
for the pre-v2 era — there is no independent manifest — but no hole is
unexplained.)

A related observation: 2,592 int-seq entries have seq ≠ line number
(2,381 of them id-matching). Seq was a write-time line count; later
line-splitting repairs and foreign appends permanently decoupled the two
numberings. Seq is an ordering hint with known defects, not a position.

## 3. Chain — there isn't one

**The ledger format carries no hash chain.** A full field census of
23,100 entries finds no `prev`, `prev_hash`, or `hash` field at ledger
level. The `id` is a standalone content hash: it excludes `ts`/`seq` and
references no other entry, so it is **not** a chain link, and the id
mismatches in §1 break no chain — there is none to break. The nearest
lookalike, `chain_head` (1,942 entries), is a factory work-chain status
field inside entry *content* (values like `"UNSEALED"`, actor
`factory-remediator`) — bookkeeping about jobs, not ledger linkage.

Consequences, stated plainly:

- Ordering/integrity evidence for the ledger is exactly: file order,
  seq (defective per §2), and per-entry content recomputation. A
  rewritten historical line whose content still parses would be
  detectable **only** where a stored canonical id survives to contradict
  it (16,210 entries) — for the 6,525 id-absent entries, silent content
  alteration is undetectable from the file alone. The dated backups
  (`ledger-0001.jsonl.bak-2026-11-21`, `-1436`, `-preswap`) are the only
  cross-check for that population.
- What `verify` prints as "chain observations" is seq continuity only.
  The word *chain* in its output overstates the mechanism (see §4).
- The sidecar `id-index.sqlite` is keyed by **recomputed** canonical ids
  (the backfill recomputes; it does not trust stored ids): 23,217 rows /
  20,299 distinct ids against 20,329 distinct canonical ids in the file.
  75 canonical ids are missing from the index (recent appends not yet
  backfilled and/or the known index-insert-failure era — entries landed
  while their index inserts failed), and 45 index ids match no canonical
  id in the current file (residue of pre-repair line contents). The
  index is therefore *nearly* complete identity coverage, independently
  of the stored-id mess — but not exactly complete, and the gap is the
  same order as the historical insert failures.

## 4. Verify vocabulary fix — patch DESIGN (not landed in this lane)

The defect: one aggregate verdict, `HEALTHY`, gated only on parse
success, printed *above* counts that contradict it. Parse validity is
not integrity. Corrected design for `cmd_verify` / `scan_ledger_file`:

**Three verdicts, independently computed, no aggregate unless all pass:**

```
ledger-0001.jsonl
  PARSE:            PASS — 23,100/23,100 lines parse as JSON objects; 0 unparseable; tail terminated
  SEQUENCE:         FAIL — 22,845 int-seq entries; 255 without int seq (252 absent, 3 non-int);
                    21 duplicate seq values; 276 numbers missing in [1, 23100];
                    19 out-of-order transitions; 226 non-unit transitions total
  ID-CONSISTENCY:   FAIL — 16,210 canonical / 6,525 absent (6,349 pre-v2 legacy, documented;
                    176 later raw appends) / 365 foreign (stored id not the content hash;
                    largest shape: 190 UUIDs, hook writers)
  HASH-CHAIN:       ABSENT — the format carries no hash chain; ordering evidence is
                    file order + seq only (disclosure, not a verdict)
verify: NOT HEALTHY — PARSE pass, SEQUENCE fail, ID-CONSISTENCY fail; nothing modified
```

Rules of the design:

1. **Vocabulary**: the SEQUENCE verdict replaces "chain observations";
   the word *chain* may not appear as a verdict name until a hash chain
   exists in the format. ID-CONSISTENCY splits absent vs foreign —
   absent is a documented legacy state (reported, weighted separately),
   foreign is the anomaly.
2. **Aggregation**: `HEALTHY` prints only when PARSE, SEQUENCE, and
   ID-CONSISTENCY all pass. Otherwise the summary names each verdict.
   Exit codes: 0 = all pass; 5 = any fail (parse damage keeps its
   current meaning inside PARSE).
3. **Counts, not adjectives**: every verdict carries its component
   counts in the fixed shapes above, so a future regression is a diff,
   not an argument.
4. **Legacy weighting**: the pre-v2 id-absent block (seq ≤ 6,384) is
   reported as `legacy-absent (documented)` inside ID-CONSISTENCY and
   does not by itself fail the verdict **if** the operator ratifies that
   weighting; absent/foreign ids *after* the v2 boundary fail it. This
   weighting is a policy choice — it is flagged here for the operator,
   not smuggled into the code.
5. Landing path (separate lane, operator approval first): the patch
   touches only `scan_ledger_file` + `cmd_verify` output and exit-code
   logic — no writer changes, no ledger writes — and lands under the
   lossless rules with `test_ledger.py` extended by one fixture per
   verdict (a clean mini-ledger must reach HEALTHY; the current real
   ledger must produce exactly the FAIL shapes above).

## Method note

Snapshot: `cp` of the live file (28,301,386 B, 23,100 lines), analyzed
offline; the live ledger kept appending throughout and was never opened
for writing. Every count above is from the snapshot; the three headline
numbers from the earlier live `verify` run (255 / 226 / 6,890) reproduce
exactly at snapshot scale. Derivation attempts for foreign ids are
enumerated in §1b; unlisted derivations were not tried and the
sha256-length class is graded **unreproduced**, not attributed.
