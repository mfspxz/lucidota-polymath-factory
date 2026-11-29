# CLASS FIX 1 — self-asserted-trust remediation (REP-20 / REP-21 / REP-22)

Date: 2026-11-29. Source audit: `CLASS-TRUST-ANCHOR.md`. Pattern applied
per repo, smallest correct change: pin the anchor outside the artifact,
empty evidence is never a positive verdict, aggregates stay separate
(the luci2ota-verifier / ORL1 ReceiptAnchor shape). Treatment standard:
preserve as found (all trees clean at audited HEADs) → fix → regression
tests → full suite green → selective commits. No destructive git ops.

## Scoreboard

| Repo | Before (HEAD) | After | Commit |
|---|---|---|---|
| security-provenance | 15 passed / 0 failed | **18 passed / 0 failed** | `ca57174` |
| open-ontology | 33 passed / 0 failed | **36 passed / 0 failed** | `2de9bda` |
| receipt-standard | 12 passed / 0 failed | **14 passed / 0 failed** | `2ea6f1b` |

Baselines were measured, not assumed: HEAD worktrees built and run
under systemd (`classfix-baseline2.log`, `classfix-baseline3.log`);
after-runs in `classfix-baseline.log` (unit `classfix-base`). Before
counts reconcile exactly with `#[test]` counts at HEAD (15 / 33 / 12).

## 1. security-provenance — REP-22 (anchor circularity + empty pass)

File: `src/lib.rs` only (+90/−4 incl. tests; production ≈ +35).

- **New `Chain::from_json_pinned(s, expected_key_hex)`** — the only load
  path whose `Ok` is a provenance verdict. The JSON's embedded
  `verifying_key` is *compared* against the caller-supplied pin;
  mismatch (or a malformed pin) fails closed with the new
  `ProvenanceError::KeyMismatch` before any event is trusted.
- **`Chain::from_json` retained but explicitly labelled
  SELF-CONSISTENCY ONLY** in its doc: the key comes out of the artifact,
  so success proves consistency with *some* embedded key, never
  provenance. `verify()`'s doc carries the same warning.
- **Empty chain rejected everywhere**: `verify()` returns the new
  `ProvenanceError::EmptyChain` on zero events, so `from_json`,
  `from_json_pinned`, and direct `verify()` on a fresh chain all refuse
  the trivial pass.
- Regression tests (3): `pinned_load_rejects_attacker_embedded_key`
  (fabricated history under an attacker key embedded in the JSON fails
  the pinned load with `KeyMismatch`, while the self-consistency path
  accepts it — the distinction is the test), `pinned_load_accepts_matching_key`,
  `empty_chain_never_verifies` (all three entry points).

**API changes**: additive — two new error variants (`KeyMismatch`,
  `EmptyChain`), one new constructor (`from_json_pinned`). Behavioural
  break: `verify()` / `from_json` on an empty chain now error instead
  of returning `Ok`. Downstream consumers exist in sibling crates
  (`security/sec-organelles` uses `Chain::from_json`, `security/redteam`
  asserts on it); their call signatures are unchanged and their inputs
  are non-empty chains, but they were not rebuilt in this round —
  flagged for the next sweep.

## 2. open-ontology — REP-20 (anchor circularity + empty pass)

Files: `src/bundle.rs`, `src/main.rs`, `tests/roundtrip.rs`
(+152/−21 incl. tests; production ≈ +50).

- **`verify_bundle(bundle, seal_key, signer_pin)`** — new third
  parameter. When a pin is supplied, the bundle's embedded
  `signer_pubkey` must equal it (compared as parsed key bytes) or T1
  fails terminally. When no pin is supplied, T1's detail is labelled
  "SELF-CONSISTENCY ONLY (no signer pin supplied)".
- **T3 conversion deleted**: the `tier(true, …)` "(unproven, still
  portable)" arm at bundle.rs:218 is gone — an empty receipt chain now
  *fails* ontology binding ("not proven").
- **New `provenance` tier on `VerifyReport`**, kept separate from
  authenticity: passes only when the signer matches the pin AND the
  receipt history is non-empty. `overall` now requires it, so a
  zero-receipt or unpinned bundle cannot reach `overall: true` while
  the portability/integrity tiers still report honestly on their own.
- CLI: `oo verify` gains `--signer-pin <hex>`; the report prints the
  provenance tier.
- Regression tests (3): `attacker_resigned_bundle_fails_pin` (attacker
  keypair, fabricated bundle over the same receipts: fails T1 against
  the real pin; unpinned it is self-consistent but provenance fails and
  overall is false), `unpinned_verify_is_self_consistency_only`,
  `zero_receipt_bundle_is_not_proven`. Existing tests updated only for
  the new signature — `round_trip_verify_passes` and the authority-tier
  tests now pass the genuine pin and assert the provenance tier.

**API changes**: `verify_bundle` signature (breaking, expected);
`VerifyReport` gains a field (breaking for exhaustive constructors);
CLI gains an optional flag (non-breaking).

## 3. receipt-standard — REP-21 (empty claim)

Files: `src/checker.rs` (+6/−1 production), `tests/checker_tests.rs` (+25).

- New reason **`RV_CLAIM_MISSING`**. In `check_rv_record`, a missing or
  empty `claim` now pushes that reason in addition to the existing
  detail, and the reason is in the **RV1 blocker set** of
  `satisfied_level` — so `claim: ""` can no longer be satisfied at any
  level, let alone RV3. (Claim is a required field, STANDARD.md §3.2;
  falsification attempts against an empty claim are evidence about
  nothing.)
- Regression tests (2): `empty_claim_is_not_conformant` (otherwise
  complete RV3 bundle with `claim: ""` → NonConformant carrying
  `RV_CLAIM_MISSING`), `missing_claim_is_not_conformant`. The complete
  bundle still passes (`valid_rv3_bundle_passes`, unchanged).
- The audit's "unchecked history" half was NOT PRESENT locally and
  needed no fix, as recorded in the class audit.

**API changes**: additive — one new public reason constant. Verdicts
for empty-claim bundles change by design.

## Method notes / environment

- All builds and tests ran under systemd (`classfix`, `classfix-base`
  units; runners in `~/workspace/polymath-factory/run-classfix.sh`,
  `run-baseline2.sh`, `run-baseline3.sh`). Nothing was ENV-BLOCKED.
- Cargo.lock churn produced by the builds in open-ontology and
  receipt-standard was restored before committing; commits contain
  only the fix files. All three trees are clean after commit.
- Baseline-worktree quirk, recorded for the next round: provenance
  builds as a member of the `security/` parent workspace, so its HEAD
  worktree needed an `[workspace]` detachment plus the workspace's
  Cargo.lock seeded in, and an offline build (the registry fetch hit
  the known egress TLS flake once; deps were already in the local
  cargo cache).
- One process note: an early baseline attempt was overtaken by edits
  landing mid-build and its numbers were discarded; the scoreboard
  above rests only on the isolated HEAD-worktree runs and the
  post-fix runs.
