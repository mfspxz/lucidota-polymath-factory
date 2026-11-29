# CLASS FIX 2 — closing the CLASS-FIX-1 residue: the self-consistency path's remaining callers

Date: 2026-11-29. Predecessor: `CLASS-FIX-1.md` (REP-20/21/22), which
added `Chain::from_json_pinned` to security-provenance and flagged the
residue this round closes: "`security/sec-organelles` uses
`Chain::from_json`, `security/redteam` asserts on it; their call
signatures are unchanged and their inputs are non-empty chains, but
they were not rebuilt in this round."

Treatment standard as before: baselines measured under systemd (never
assumed), smallest correct change, regression tests, full suite green,
selective per-repo commits, no destructive git ops.

## Scoreboard

| Crate | Before (measured) | After | Commit |
|---|---|---|---|
| security-provenance | 18 passed / 0 failed | **18 passed / 0 failed** | `16e159e` |
| security/sec-organelles | 11 passed / 0 failed | **13 passed / 0 failed** | `6835c05` |
| security/redteam | 50 passed / 0 failed (17 lib + 17 wave-2 + 16 wave-4) | **50 passed / 0 failed** | `8c65c33` |
| **security workspace (13 crates)** | — | **build rc=0; test 216 passed / 0 failed** | — |

Runners/logs: `run-classfix2.sh`, `classfix2-baseline.log`,
`classfix2-after.log`, `classfix2-wsbuild.log`, `classfix2-wstest.log`
in `~/workspace/polymath-factory/`. All cargo work ran under systemd
(`classfix2-*` units), offline against the local cache. The provenance
baseline (18/0) reconciles exactly with CLASS-FIX-1's after-count.

## 1. security/sec-organelles — MIGRATED

**The site.** One production call site: the verify organelle's
`verify_provenance` op (`src/lib.rs`, `verify_handle`), contract input
`chain_json` only, output a bare `{"valid": bool}` computed as
`Chain::from_json(&chain_json).is_ok()`. This was the live form of the
REP-22 defect, exposed as a service: any caller could fabricate a
history under its own key, embed that key in the JSON, and receive
`valid: true` from an op whose contract reads "check a
provenance-chain JSON".

**Pin source.** None exists at the site today — the op takes no key
input, and there is no constant or config in the crate that could
serve (the organelle is deliberately stateless: "no key material ever
persists inside the organelle"). The only trustworthy source is the
**caller at invocation time**: whoever asks for a provenance verdict
must state which authority's key they expect. The migration therefore
extends the contract rather than inventing a key.

**The change** (`src/lib.rs` +50/−5 incl. tests; static manifest
updated to match):

- `expected_key_hex` is now a **required** contract input for
  `verify_provenance`, and the handler uses `from_json_pinned`
  exclusively. There is no unpinned verdict: a call without the pin is
  rejected at the contract boundary before any verdict exists.
  - Why required rather than optional-with-a-label (the open-ontology
    shape from CLASS-FIX-1): that fix could keep an honest
    self-consistency *tier* because `verify_bundle` returns a
    multi-tier report whose headline (`overall`) was made to require
    the provenance tier. This op returns a single boolean — the bit
    *is* the headline — so an optional pin would leave the bypass in
    place with a footnote. (The crate's `contract()` helper also only
    expresses required inputs; a required pin is the shape the
    machinery supports honestly.)
  - Contract description now states the semantics in the manifest
    itself: "the pin is required — a chain's embedded key anchors
    nothing, so there is no unpinned verdict."
- Regression tests (2 new, 1 updated):
  - `verify_provenance_rejects_forged_chain_under_genuine_pin` — a
    fully self-consistent attacker history fails under the genuine
    authority's pin; it passes under the attacker's own pin, which is
    asserted deliberately: the verdict is only ever about the caller's
    anchor.
  - `verify_provenance_wrong_pin_and_missing_pin_fail_closed` — the
    genuine chain under a wrong pin returns `valid: false`; a call
    with no pin errors instead of producing a verdict.
  - `verify_provenance_chain` updated to pass the pin (the test holds
    the chain, so the pin source is the test itself).
  - `static_manifests_validate_and_match_rust` passing proves
    `organelles/verify.manifest.json` and the Rust manifest still
    agree byte-for-value after the contract change.

**API change**: breaking, intended — out-of-tree callers of
`verify_provenance` that do not supply `expected_key_hex` now get a
rejection instead of a verdict. In-tree, the crate's own tests were
the only callers.

## 2. security/redteam — MIGRATED

**The sites.** Seven assertions in two attack tests, all probing
`Chain::from_json`'s tamper rejection: lib.rs A10
(`a10_provenance_history_rewrite_detected`, 3 assertions) and
`tests/reattack_wave2.rs` `w2_a10_provenance_forgery_mutated`
(3 assertions + 1 positive control). No other `from_json` use exists
in the crate (wave-4 does not touch provenance loading).

**Pin source.** Present and ideal: each test constructs the genuine
chain itself and therefore holds its verifying key out-of-band —
exactly the operator's position relative to a provenance authority.
Migration needed no invented material.

**The change** (`src/lib.rs` +9/−4, `tests/reattack_wave2.rs` +9/−6):
every assertion now runs through
`from_json_pinned(&json, &c.verifying_key_hex())`. All original
attack variants still hold — actor rewrite, artifact_id rewrite,
forged append with a made-up prev_hash, signature-byte flip, event
reorder — and the key-substitution variant now fails earlier and more
precisely, as `KeyMismatch` before any event is trusted. Controls
verify under their pin. Test counts unchanged (50/0): the migration
strengthened the assertions without adding or removing tests.
Verdict strings updated to name the pinned path.

Note: redteam no longer exercises the unpinned path at all. That
path's behaviour (including its documented acceptance of a fully
re-signed forgery) remains covered where it belongs — in provenance's
own regression tests, which assert the pinned/unpinned distinction
directly.

## 3. Deprecation of `Chain::from_json` — MADE

**Assessment.** After the two migrations, the only remaining callers
of `from_json` anywhere are provenance's own unit tests. A sweep of
the whole workspace tree (`Chain::from_json` in `*.rs`, excluding
`target/`) found **zero users outside the security workspace**, and
within it only the two crates migrated above. No crate in the
workspace sets `deny(warnings)`.

**The edit** (provenance `src/lib.rs`, +2): `#[deprecated(note =
"self-consistency only: … use from_json_pinned with a caller-supplied
pin")]` on `from_json`, and `#[allow(deprecated)]` on provenance's
test module — the tests exercise the self-consistency path and the
pinned/unpinned distinction deliberately, and the allow says so.

**Gate, as briefed**: the edit stands only because the whole security
workspace was rebuilt and retested under systemd with it in place —
`cargo build --workspace` rc=0, `cargo test --workspace` **216 passed
/ 0 failed**, and **zero deprecation warnings** anywhere in either log
(the only warnings are pre-existing dead-code/unused-import warnings
in `auditor`, `ipc`, and `vault`, untouched by this round). Had the
build broken, the deprecation would have been reported as a
recommendation instead of landed.

**Not done, deliberately**: `from_json` is deprecated, not removed.
Removal is a breaking API change for any out-of-tree consumer, and
the self-consistency check retains a legitimate use (proving a
history is internally coherent under *some* key, as one tier among
several — the luci2ota-verifier aggregate shape). What the flagged
residue actually required — no in-estate production or test path
treating its `Ok` as a provenance verdict — is now true, and the
deprecation makes any future unpinned caller announce itself in
build warnings.

## Residue after this round

- The self-consistency path still *exists* (deprecated). Any new
  caller will surface as a build warning naming this file's note.
- Out-of-tree consumers of the `verify_provenance` op and of
  `provenance` itself are outside this sweep's evidence; the estate
  sweep found none on this box.
