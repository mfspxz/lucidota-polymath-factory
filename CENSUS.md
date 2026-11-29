# POLYMATH FACTORY — CENSUS (2026-11-29)

Local locations for every component named in the estate source-code
selection, so dogfooding rounds start from real paths.

**Method.** Filesystem search over `~/workspace` (top-level trees,
`github-repo-copy/staging`, `full-send/projects`), cross-checked against
`~/workspace/your_files/lucidota-source-MANIFEST-2026-11-20.json`.
LOC = newline count of code files only (`.rs .js .mjs .cjs .ts .py .c .h`),
walking with `target/`, `node_modules/`, `.git`, `__pycache__` pruned;
docs/config/SQL excluded. Test counts: Rust = `#[test]`/`#[tokio::test]`
attribute count; test files = files under `tests/` or test/torture-named.
Nothing was built or modified. Git HEADs were read where the (intermittent,
known-faulty) git exec worked, else from `.git/HEAD` branch refs only.

**Note on the selection paste:** `ESTATE-SELECTION-PASTE-2026-11-29.md`
was not present in `~/workspace/polymath-factory/` at census time (only
`PROGRAMME.md` was). This census worked from the selection text as
delivered in the parent transcript. The paste file should be landed
before Round 1 so rounds cite a local source.

## Census table

| # | Component | Local path | Lang | LOC (code) | Tests | Build state |
|---|---|---|---|---|---|---|
| 1 | Organeyes | `~/workspace/organeyes` | Rust | 9,213 rs (+153 py) | **164** `#[test]` fns, inline modules; 0 test files | Cargo workspace; no `target/` (not built in place); git HEAD `51cbe63` 2026-10-11 — matches the paste's cited commit |
| 2 | Organeyes Oneshot | `~/workspace/organeyes-oneshot` | Rust | 3,196 rs | **37** `#[test]` fns, inline | Cargo; no `target/`; git HEAD `251737a` 2026-10-11 |
| 3 | ORL1 receipt log | `~/workspace/organelles/crates/organelle-host/src/receipt_log.rs` | Rust | 699 lines (file) | within organelle-host: 103 `#[test]` fns, 4 test files | Host repo `~/workspace/organelles` (61,634 rs LOC, 702 test fns, 29 test files) HAS `target/`; git HEAD `a249171` 2026-11-28 |
| 4 | EffectStateLog | same file as #3 — `receipt_log.rs`: `HostEffectState` enum (line 181), `EffectStateLog` struct (line 220) | Rust | (in #3) | (in #3) | (in #3) |
| 5 | Exchange torture suite | `~/workspace/exchange/tests/` — `torture-complete.mjs` (274) + `torture-envelope.mjs` (195) + `torture-prune.mjs` (241) + `torture-seal.mjs` (153) + `d1-shim.mjs` (120) | JS (ESM) | suite 983 lines; repo total 40,606 (see note) | Scenario scripts driving the real Worker, not a test-framework suite; `tests/torture-REPORT.md` is the results record. Repo also: 114 Rust `#[test]` fns, 29 test files | No root Cargo/package.json at repo root; branch `pipe/exc-155-177` |
| 6 | Dispatch Fabric scope verifier | `~/workspace/dispatch-fabric/crates/fabric-workspace/src/scope.rs` | Rust | scope.rs 866 lines; crate 3,191 rs; repo 35,675 rs | crate 55 `#[test]` fns; repo 768 `#[test]` fns (inline; 0 test files) | Cargo workspace; no `target/`; branch `master`. Repo total includes `dogfood/` run workspaces |
| 7 | Organelle Equivalence | `~/workspace/organelles/crates/organelle-equivalence` | Rust | 3,433 rs | 10 `#[test]` fns; 5 test files (incl. `hostile.rs` per the paste) | Part of organelles workspace (see #3) |
| 8 | SITG | `~/workspace/sitg` | Rust | 2,449 rs | 7 `#[test]` fns; 2 test files | Cargo workspace (sitg-core/-claims/-disputes); no `target/`; branch `master`. Second copy: `github-repo-copy/staging/lucidota-sitg-github-head` — 1,583 rs, 6 test fns (older/smaller; treat `~/workspace/sitg` as primary) |
| 9 | Ingest ETL | `~/workspace/ingest-etl` | Rust | 51,039 rs (+787 py) | 648 `#[test]` fns; 7 test files | Cargo workspace (etl-epic/-harness/-extract/…); no `target/`; branch `etl-programme`. Sibling variant trees exist: `ingest-etl-chimney10x{,-e3,-e4,-e8,-e10}` |
| 10 | Free Stack router | `~/workspace/free-stack/workers/ai-router.js` | JS | ai-router.js 2,322 lines / 99,015 B; repo 17,535 total (6,171 js + 5,041 mjs + 5,920 rs + 403 py) | `workers/test-router.mjs` (1 test file); JS test-case count not framework-based | Wrangler worker (`wrangler.toml` present). **A Rust port already exists in-tree:** `workers/ai-router-rs/` (Cargo + own `target/`, 10 `#[test]` fns in repo count) — Round 8 starts from it, not from zero |
| 11 | Clarify Gate | `~/workspace/clarify-gate` | Rust | 816 rs | **20** `#[test]` fns, inline | Cargo; no `target/`; branch `master` |
| 12 | Proof Ledger canonicalization | `~/workspace/proof-ledger/rs/src/canon.rs` (+ audit/envelope/bundle/ledger.rs) | Rust | rs tree 9,455 rs; repo total 11,176 (incl. 1,721 py — the `pl` Python predecessor) | 105 `#[test]` fns; 7 test files in rs/ | rs/ HAS `target/`; branch `master`. Mirror copies in `github-repo-copy/staging/lucidota-proof-ledger{,-rs}-github-head` |
| 13 | Claim Reconciler | `~/workspace/organelles/crates/claim-reconciler` | Rust | 3,269 rs | 38 `#[test]` fns; 3 test files (`tests/adversarial.rs`, `r5_lane5_retest.rs`, `r6_lane6_legacy_exemption.rs`) | Part of organelles workspace (see #3) |
| 14 | RawStore / CAS | RawStore: `~/workspace/memory-system/crates/mneme-raw` (666 rs, 5 test fns). CAS: `~/workspace/organelles/crates/ref-file-cas` (248 rs, 4 test fns) | Rust | 666 / 248 | 5 / 4 `#[test]` fns | Both Cargo crates in their home workspaces; neither has its own `target/` |
| 15 | Flows | `~/workspace/lucidota-flows` | Rust | 3,497 rs | 21 `#[test]` fns | Cargo; no `target/`; branch `master` |
| 16 | Briefing Gen | `~/workspace/briefing-gen` | Rust | 1,564 rs (single code file) | 12 `#[test]` fns | Cargo; no `target/`; branch `master` |
| 17 | Indy Reads | `~/workspace/indy-reads` | Rust + JS/Py | 20,430 total (14,253 rs, 3,136 js, 1,970 mjs, 1,071 py) | 225 Rust `#[test]` fns; 7 test files | Cargo workspace; no `target/`; branch `pipe-wave/ci-repair`. Second copy: `full-send/projects/indy-reads` |

**Every named component was found locally.** No NOT-FOUND entries.
Secondary/archived copies also exist for several repos under
`~/workspace/apploop-wiring/` (`lucidota-exchange`, `freestack-server`,
`indy-reads`), `~/workspace/cutecity-git/lucidota/` and
`~/workspace/cutecity-recovery/git-archive/` (exchange, free-stack,
organelles) — noted so rounds don't mistake them for primaries.

## Paste cross-checks (selection claims vs local tree)

- Organeyes: paste claims 164/164 passing; census counts 164 `#[test]`
  fns and the cited HEAD `51cbe63` matches. Pass/fail not established
  by counting — requires a run (run later: ROUND-ORGANEYES-1).
- Organeyes Oneshot: paste claims 37/37; 37 `#[test]` fns counted
  locally; pass/fail not run in this census.
- Clarify Gate: paste claims 20/20; 20 `#[test]` fns counted locally;
  pass/fail not run in this census.
- ORL1 receipt log at `organelle-host/src/receipt_log.rs` ✔, and the
  paste's "same module contains an effect-state log" ✔ (EffectStateLog
  is in that file, with the UNKNOWN/PROVEN distinction in its doc comments).
- Dispatch Fabric `scope.rs` in `fabric-workspace` ✔ (866 lines).
- Exchange `tests/torture-complete.mjs` + `tests/d1-shim.mjs` ✔ at the
  repo the paste links (local `~/workspace/exchange`).
- Free Stack `workers/ai-router.js` ✔ at the linked path.
- Organelle Equivalence `hostile.rs` — crate present with 5 test files;
  the paste's 36/36 Exchange and 44/44 Free Stack test numbers were NOT
  reproduced by counting (Exchange torture suite is scenario scripts
  without a countable test() framework; Free Stack has 1 JS test file) —
  The paste's 36/36 (Exchange) and 44/44 (Free Stack) numbers could
  not be reproduced by any counting method available here and do not
  match the shape of the suites found. Status: UNRESOLVED — treat the
  paste's numbers as unverified until a run produces them.

## Per-component notes

1. **Organeyes** — 14 source modules in `src/` (analytics, behavior,
   board, digest, finding_log, ingest, judge, lanked, model, query,
   store, verdict + adversarial.rs + main.rs): consistent with the
   "four-layer graph engine" description; whether the modules form
   four layers was not checked. Zero external test files;
   the whole suite is inline `#[cfg(test)]`. Round 1 baseline must run
   under systemd per charter.
2. **Organeyes Oneshot** — 8 code files, no workspace deps beyond its
   own crate; resource use not measured.
3. **ORL1 + EffectStateLog** — one file, 699 lines, carries both
   components (receipt log + effect-state log). Round 2's compression
   target is this single file plus its host-crate call sites.
4. **Exchange** — repo LOC (40,606) is inflated for component purposes:
   `backups/` holds 7,174 LOC of deployed-worker copies and `rs/` 14,654
   is the Rust port tree. The paste's component is the JS Worker +
   `tests/` (1,991 LOC). Rounds should scope to `workers/`+`tests/`
   equivalents, not the repo total.
5. **Dispatch Fabric** — repo total includes `dogfood/` run workspaces;
   the verifier component is `crates/fabric-workspace` (3,191 LOC).
6. **SITG** — two local copies diverge (2,449 vs 1,583 LOC). Round 6
   baseline must first diff them and name the canonical tree; the
   staging copy is a GitHub-head snapshot, the workspace copy is larger.
7. **Ingest ETL** — the largest target (51k LOC) with five chimney10x
   sibling variants; dedup across variants is itself a Round 7 finding
   candidate. 648 test fns is the estate's second-biggest suite here.
8. **Free Stack** — ai-router.js is versioned by file copies
   (`.backup-*`, `.as-found-*`, `.sig` siblings) rather than only git;
   the in-tree `ai-router-rs` port changes Round 8 from "port" to
   "finish/verify the port".
9. **Proof Ledger** — Python `pl` (v0) and Rust `rs/` coexist; the
   canonicalization the paste credits is `rs/src/canon.rs`. The paste's
   "serialization defect corrected" lives in this tree.
10. **RawStore** — lives in the memory-system (Mneme) workspace as
    `mneme-raw`, NOT in the organelles repo; the System-01 table's
    "CAS / RawStore" pair splits across two repos (ref-file-cas +
    mneme-raw).
11. **Indy Reads** — mixed-language tree (Rust core + JS/Py around it);
    most code bytes are Rust; the diarization pipeline's location was
    not traced.

## Caveats

- LOC counts are newline counts of code-extension files with the stated
  pruning; other counters (tokei, cloc) will differ slightly.
- Git HEAD commit hashes were obtained for organeyes, organeyes-oneshot
  and organelles only; other repos' git exec hit the known intermittent
  EPERM fault family, so only branch names (from `.git/HEAD`) are
  recorded for them. Commit-level freshness for those trees is UNKNOWN
  from this census, not absent.
- "Not built in place" means no `target/` directory at census time;
  it says nothing about whether the code builds — that is Round 1's
  baseline step, under systemd.
