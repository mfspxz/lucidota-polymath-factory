# LEDGER-VCS — tonight's two unversioned fixes, put under version control

Closes the "Commits: none" gap recorded in
[PATTERN-PROPOSALS-IMPL.md](PATTERN-PROPOSALS-IMPL.md). Code only;
no data file's semantics were touched anywhere.

---

## Part 1 — ~/ledger: repo initialized, tooling committed

`~/ledger` had no git repo. It does now.

**Commit:** `e9f6e7d` — "ledger tooling: initial commit — code as of
the PATTERN-PROPOSALS-IMPL fixes (2026-11-29)" (branch `master`,
the git default on this box).

**Committed (5 files):**

| File | sha256 (as committed) |
|---|---|
| `ledger.py` | `5e565ff1748aaff3aa950c6bb511752ab194e4cdaa48fc2c5675a7852947f586` |
| `test_ledger.py` | `746ca07a69a1b3bdad9151f9d5cb109e8f4e83d2df8a932941a0f212d73794e9` |
| `.gitignore` | (new, below) |
| `LEDGER-RULES.md` | tool's own rule doc — judgment call, included |
| `LEDGER-UPGRADE-v2.md` | tool's own design doc — judgment call, included |

The commit message carries the provenance: before-copy
`8f0d396b…` → committed `5e565ff1…`, pointing at the impl report and
its evidence bundle.

**Excluded by `.gitignore` (data = append-only history, not
source):** `/ledger-*.jsonl`, `/ledger-*.jsonl.*` (covers the live
`ledger-0001.jsonl` and its `.bak-*` snapshots), `*.sqlite`
(`embeddings.sqlite`, `id-index.sqlite`), `/backups/`,
`__pycache__/`, `*.pyc`, `ledger.py.v1-bak`.

**Verified:** `git status --ignored` lists every data file above
as `!!` (ignored) and none was ever staged; `git status` is clean
after the commit; the live ledger kept appending throughout (its
mtime advanced during this lane) and git never opened it.

---

## Part 2 — proof-ledger: premise correction, then the commit

**The mission brief's premise was wrong, and its prescribed
mechanism was not applied.** The brief assumed `rs/` is unversioned
because the parent repo's `.gitignore` (line 7) ignores it. In
fact:

- **`rs/` is its own git repository** (`rs/.git`, branch `master`,
  origin `mfspxz/lucidota-proof-ledger-rs`). The parent ignores it
  *because* it is a nested repo — that ignore rule is correct and
  was **left untouched** (line 7 still reads `rs/`; no write of any
  kind was made in the parent repo).
- Both target files were **already tracked** in the rs repo. The
  pre-scan fix was sitting there as an *uncommitted working-tree
  modification* — that, not absence of version control, was the
  actual gap.
- Proof the uncommitted diff was exactly tonight's fix and nothing
  else: HEAD's `src/ledger.rs` hashes to `bd1cd266…` and HEAD's
  `tests/durability.rs` to `212f6f88…` — byte-identical to the impl
  report's preserved before-copies — and the diffstat is +6/−3 and
  +52, matching the report.

**Commit:** `d42e06f` in `~/workspace/proof-ledger/rs` (on top of
`c9538ae`) — "ledger: append pre-scan enforces the strict reader's
invariant (PATTERN-PROPOSALS-IMPL, 2026-11-29)". Exactly two files,
58 insertions / 3 deletions:

| File | before → after sha256 |
|---|---|
| `src/ledger.rs` | `bd1cd266…` → `e1d8619b16f8d6224a4ddae49476cbd32241a83ac55f054ccdb199670ff925cb` |
| `tests/durability.rs` | `212f6f88…` → `b4ab24254b3cbd0a3e40262350ae5f2c4cf8d4a96b0db8e864fa38730bf7a1a9` |

**Sweep risk — found and contained.** The rs working tree carried
seven *other* pre-existing modifications (`Cargo.lock`,
`Cargo.toml`, `probe-cjson-pin/Cargo.lock`, `src/canon.rs`,
`src/ledger.rs.sig`, `src/probe.rs`, `src/wsign.rs`). Explicit
pathspecs were used for add and commit; the staged set was
inspected before committing and contained exactly the two named
files. All seven remain modified-and-uncommitted, exactly as
found — including `src/ledger.rs.sig`, which is main's re-sign of
the fixed source: **not re-signed, not committed, not touched**,
per instructions. The parent repo's `signatures/manifest.jsonl`
was likewise untouched.

(Had the brief's mechanism been followed — un-ignore `rs/` in the
parent and commit there — the parent would have absorbed a nested
repository as a gitlink and swept the crate's entire untracked
surface with it. The rs repo was the right home all along.)

**Verified:** rs `git log` shows `d42e06f` at HEAD; `git status`
for the two committed paths is clean; committed file hashes still
match the impl report's after-hashes.

---

## Bottom line

Both fixes are now committed history: `e9f6e7d` (~/ledger, new
repo, tooling only, data provably ignored) and `d42e06f`
(proof-ledger/rs, the repo the code already lived in). Nothing
else rode along in either commit, no signature was touched, and
the one wrong assumption in the brief — that `rs/` was
unversioned — is corrected on this record: it was versioned but
uncommitted, which is a smaller and now-closed gap.
