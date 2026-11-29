# ROUND-EXCHANGE-1 — baseline + capture (no fixes)

Component: Exchange (JS Worker + torture suites + Rust port)
Local primary: `~/workspace/exchange` — git branch `pipe/exc-155-177`,
HEAD `d90c8da` ("EFFICIENCY: capability_fit from cross-provider scoring
engine"). Worker under test: `worker.js` v0.7.3, 3,529 lines.
Date: 2026-11-29. Method: census counting method (newline count of code
files `.rs .js .mjs .cjs .ts .py .c .h`, `target/`/`node_modules/`/`.git`
pruned); JS suites run live against the real Worker via `tests/d1-shim.mjs`
(node v24.22.1); Rust suite attempted under systemd per charter.

---

## 1. Claim (b) — "the Rust port already contains 14,654 lines" — PROVEN (exact)

The port lives **in-repo** at `~/workspace/exchange/rs/` (Cargo workspace:
`exchange-core`, `exchange-worker`, `exchange-organelles`). Independent
recount under the census method:

| Slice | Files | Lines |
| --- | --- | --- |
| `exchange-core/src` | 13 | 7,481 |
| `exchange-core/tests` | 12 | 2,846 |
| `exchange-organelles/src` | 15 | 3,688 |
| `exchange-organelles/tests` | 4 | 413 |
| `exchange-worker/src` | 1 | 220 |
| **Pure `.rs` total** | **45** | **14,648** |
| Generated JS glue in `exchange-worker/build/` (`index.js` 2 + `worker/shim.mjs` 4) | 2 | 6 |
| **Census-method total** | **47** | **14,654** |

14,654 reproduces **exactly** — the figure counts the two generated JS
glue files alongside the Rust (the census's own note recorded the same
14,654 for `rs/`). Production Rust is 11,389 lines; test Rust is 3,259.
Test functions: 68 `#[test]` + 46 `#[tokio::test]` = **114**, matching the
census. The port includes line-level Rust ports of all four torture
suites (`torture_complete.rs`, `torture_envelope.rs`, `torture_prune.rs`,
`torture_seal.rs`) plus a 974-line `v07_parity.rs`.

**Baseline defect found while verifying:** the port **does not build on
this box**. HEAD commit `d90c8da` added a path dependency
`provider-scoring = { path = "../../../goals/cross-provider-scoring-engine/files/scoring-engine" }`
to `exchange-core/Cargo.toml`; that goal workspace does not exist in
`~/workspace/goals/` (only five goal workspaces are present), so Cargo
workspace resolution fails before any crate compiles — including the
dependency-free `exchange-organelles`. Verbatim error captured under
systemd (unit `exchange-r1`): "failed to read
`/home/hatch/workspace/goals/cross-provider-scoring-engine/files/scoring-engine/Cargo.toml`:
No such file or directory". The dep is woven through `govern.rs`
(`Weights`, `ProviderStats`, `score_providers`), so it cannot be stubbed
without contaminating the governor tests. Tree is also mid-flight:
`rs/Cargo.lock` modified, two test files untracked
(`epoch_lookup_once.rs`, `redteam2_regressions.rs`). **Rust suite
verdict as found in the repo: NOT RUNNABLE — recorded, not repaired
(this round).**

**Resolution of the missing crate (same round):** an estate-wide search
located `provider-scoring` v0.1.0, intact with the exact API `govern.rs`
consumes (`Weights`, `ProviderStats::from_observations`, `Observation`,
`State`, `RequestProfile`, `score_providers`; zero dependencies), at
`~/workspace/your_files/deleted-goal-files/cross-provider-scoring-engine/scoring-engine/`
— the goal workspace was deleted in the Nov 28 goals sweep and its
files preserved there. The repo itself was left untouched; instead a
scratch probe copy (`~/workspace/polymath-factory/work-r1/exchange-rs-probe/`,
only the two path strings in the copy's `exchange-core/Cargo.toml`
repointed — `pl` to its real home, `provider-scoring` to the recovered
crate) was built and tested under systemd (unit `exchange-probe`):

**Rust suite probe verdict: 112 passed / 0 failed / 2 ignored** across
`exchange-core` + `exchange-organelles` (the 2 ignored are the
live-credential tests in `creds_live.rs`, ignored by design).
112 + 2 = 114, exactly the census test-fn count. All four torture-suite
ports pass — including `s1_ttl_readmission_by_design` (§3). So the port
is behaviourally green the moment its path dependency is restored; the
repo-as-found remains unbuildable until a future round restores the
goal workspace or vendors/repoints the dep. `exchange-worker` (wasm
cdylib) was not host-tested.

---

## 2. Claim (a) — "torture suites pass 36/36" — PROVEN (reproduced today, as oracle)

The four JS scenario suites were run live against the current local
`worker.js` v0.7.3 (real Worker import, D1 shim, fresh DB per suite):

| Suite | Checks | Result |
| --- | --- | --- |
| `torture-complete.mjs` (274 lines) | 9 | 9 passed, 0 failed, exit 0 |
| `torture-envelope.mjs` (195 lines) | 10 | 10 passed, 0 failed, exit 0 |
| `torture-prune.mjs` (241 lines) | 12 | 12 passed, 0 failed, exit 0 |
| `torture-seal.mjs` (153 lines) | 5 | 5 passed, 0 failed, exit 0 |
| **Total** | **36** | **36 passed, 0 failed** |

**36/36 exactly.** This is the oracle reference verdict for the current
tree, recorded 2026-11-29. Suite size today: 863 lines of torture
scripts + 120 lines `d1-shim.mjs` = 983, matching the census.

Reconciliation with the older record: `tests/torture-REPORT.md`
(2026-10-11, worker v0.6.16) scored a *different, larger* vector set —
34 HOLDS / 2 BROKEN / 3 UNKNOWN over 39 vectors. Both BROKEN vectors of
that era are fixed and now asserted green: the sweep-interleaved
double-execution (C3 now keys the sweep on flip time: "sweep cannot
reset in-flight completion… exactly 1 receipt + 1 accounting row") and
the migrate() cold-start race (P7: "no 500s across fresh-isolate
bursts"). The 36/36 claim originates from the Polaris audit at GitHub
HEAD `43283e1b`; that commit object is **not present in the local repo**
(diverged line), so today's reproduction is against local v0.7.3, not
the audited tree — the number reproduces, the tree differs. Honest
limits carried by the suites themselves: the D1 shim executes batch
statements sequentially without a transaction wrapper, and seal S2
records "true D1 concurrency UNKNOWN" (shim-limited).

What the oracle actually asserts (capture, condensed): completion
idempotency under concurrency, sweep interleaving, crash recovery and
disabled-worker paths (C1–C8); envelope authenticity-first rejection,
cross-route replay 409, 5 MB linear-cost handling (F1–F7); prune quorum
integrity — distinct eligible witnesses, disabled voters, raced batches,
exactly one prune receipt (P1–P7); seal-registry flood fail-closure at
10k with bounded retention (S3/S3b) and cross-isolate replay arbitration
(S4). The suites inspect DB state (receipt counts, accounting rows),
not returned success messages — the property that makes them worth
keeping as oracles.

---

## 3. Claim (c) — REP-08 "61m infinite replay" — mechanism PROVEN in source; port INHERITS it (by design, test-asserted)

**Evidence boundary first:** the Polaris REP-08 primary report is not on
this box. An estate-wide search for "REP-08" returns exactly one file —
the capability map itself
(`~/workspace/user/files/LUCIDOTA-Estate-Capability-Map_9_rewm.md`,
lines 32/38/148). (The similarly named `~/workspace/deepmind-polaris/`
is a benchmark-dossier project, not the audit; a full grep there also
returns no REP-08.) The audited commit `43283e1b` is likewise absent
locally. What follows is the defect mechanism as proven from the local
source line that descends from the audited one.

**The defect.** Exchange receipt envelopes are replay-protected by a
seal registry: each envelope's seal (sha256 of its canonical form) is
recorded on first ingest; a repeat within the window is rejected 409.
But the registry is **windowed, not permanent**:

- `worker.js:242` — `const REPLAY_TTL_MS = 60 * 60 * 1000;` (1 hour),
  `REPLAY_MAX_SEEN = 10000`.
- `worker.js:214` — the design comment states the pre-fix behaviour
  plainly: *"A valid-but-replayed envelope was accepted indefinitely."*
  The wave-36 fix bounded acceptance to the TTL instead of eliminating
  replayability; the 2026-10-10 hardening made D1 `seal_registry` the
  cross-isolate arbiter (`checkReplayDb`, `worker.js:252-272`) with
  fail-closed 503s — inside the window, protection is strong.
- `worker.js:278-286` — `pruneSealRegistry` **deletes** seals older
  than the TTL (500 rows/cron run). After pruning, the identical
  envelope is a fresh ingest again. The comment concedes the scope:
  *"a replay older than the TTL is already outside the threat window
  the registry exists to close."*

So a captured valid envelope can be replayed once per TTL cycle,
forever: first re-admission at **minute 61** — the natural reading of
Polaris's "61m infinite replay" (the TTL constant is exactly 60
minutes; 61 is the first minute the replay succeeds). Within-window
replays are rejected; the defect is purely that protection **expires**.
(The alternate reading — a 61-minute live reproduction run — cannot be
distinguished without the primary report; the mechanism is identical
either way.) The design rationale is on record in `worker.js:219-224`:
the exchange's legitimate retry horizon is tens of minutes (30-min
cron), so 1h was chosen deliberately and PL's 24h window rejected.
REP-08's verdict stands as: **a deliberate window, graded as a defect
by the audit** — receipt envelopes are evidence, and evidence replay
after 61 minutes re-executes whatever the envelope attests (subject to
downstream claim-state idempotency, which the C-series vectors prove
for `/v1/complete` but which is per-route, not envelope-level).

**Does the Rust port inherit it? YES — identically, and test-asserted.**

- `rs/exchange-core/src/routes.rs:108-109` — the same constants,
  verbatim: `REPLAY_TTL_MS: i64 = 60 * 60 * 1000`, `REPLAY_MAX_SEEN: 10000`.
- `routes.rs:164-194` — `check_replay_db` is a line-level port: per-isolate
  in-memory fast path + D1 `seal_registry` atomic
  `INSERT … ON CONFLICT DO NOTHING` arbiter, same verdict strings.
- `rs/exchange-core/src/observe.rs:235-239` — `prune_seal_registry`,
  same DELETE, same 500-row cap, doc comment: "Bounded retention for
  the seal registry (1h replay TTL, 500 rows/run)".
- `rs/exchange-core/src/migrate.rs:186-187` — `seal_registry` table,
  same schema.
- `rs/exchange-core/tests/torture_seal.rs:78-107` — test
  `s1_ttl_readmission_by_design`: mints an envelope (200), replays it
  (409), backdates the seal row 2h, prunes, clears the isolate set, and
  **asserts the same envelope returns 200** — "TTL re-admission is by
  design (1h window). A seal older than the TTL can be re-admitted
  (the row was pruned)."
- The JS oracle asserts the same behaviour as correct:
  `tests/torture-seal.mjs:68-83`, check S1 — "TTL re-admission: seal
  accepted again after TTL+prune (documented 1h window, by design)" —
  which **passed** in today's 36/36 run.

**Capture consequence for the equivalence programme:** REP-08 is not a
porting bug; it is a *specification* property shared by the JS worker,
the JS oracle, the Rust port, and the Rust tests. Behavioural
equivalence between port and oracle on this vector is therefore
guaranteed — both encode re-admission as correct. Any future fix is a
**design change that must amend both oracles deliberately** (e.g.
permanent seal retention for completion-class envelopes, or an
envelope-level expiry distinct from the registry TTL), not a
defect patch one side can make unilaterally. Per the operator's rule,
the JS suites stay as reference oracles until a port demonstrates
equivalence — on this vector, equivalence is already achieved *on the
defective behaviour*, which is precisely what the oracle discipline
exists to make visible.

---

## 4. Baseline summary (for the next round)

| Item | State |
| --- | --- |
| JS worker | v0.7.3, `worker.js` 3,529 lines, local HEAD `d90c8da` |
| JS torture oracle | **36/36 PASS** (2026-11-29, live run, this round) |
| Prior oracle record | 34 HOLDS / 2 BROKEN / 3 UNKNOWN @ v0.6.16 (2026-10-11); both BROKEN since fixed + asserted |
| Rust port size | **14,654 lines census-method (14,648 pure .rs)** — claim PROVEN exact |
| Rust port tests | 114 test fns incl. ports of all 4 torture suites — repo as found **NOT RUNNABLE** (missing `provider-scoring` path dep breaks workspace resolution); crate recovered from `your_files/deleted-goal-files/` and a scratch-copy probe ran **112 passed / 0 failed / 2 ignored** |
| REP-08 | Windowed (60 min TTL) envelope-seal replay protection; re-admission at minute 61, unbounded across cycles. JS + Rust identical; asserted "by design" in both test suites |
| Audited tree `43283e1b` / REP-08 primary | NOT FOUND locally (evidence boundary, not a negative about the audit) |

No code was changed in this round. Scratch artifacts: systemd runner +
journal under unit `exchange-r1`; runner script at
`~/workspace/exchange/rs/run-r1-tests.sh`, log at
`~/workspace/exchange/rs/r1-cargo.log`.
