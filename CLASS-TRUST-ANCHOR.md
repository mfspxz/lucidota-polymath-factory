# Two verifier defects — artifact-supplied verification key; empty-evidence pass. 3 instances audited: 2 with both, 1 with one (Wave 2, workflow 18)

Date: 2026-11-29. Scope: verify REP-20 / REP-21 / REP-22 from the estate
capability map against LOCAL source; define the class; size the shared fix.
No code was changed in this round. Local source governs; the external
Polaris audits are the claims under test, not the truth.

## The class, in one sentence

A verifier commits this defect when the trust anchor it checks against —
the key, the history, or the claim — is read from the artifact under
verification itself, or the evidence set it requires can be empty, so the
verdict proves only self-consistency and never provenance.

Two halves, independently present or absent per instance:
(A) **Anchor circularity** — the verifying key is supplied by the artifact.
(B) **Empty-evidence pass** — zero records / zero receipts / an empty claim
    can satisfy the verdict.

## Instance verdicts

### REP-22 — security-provenance (`Chain::from_json`) — PROVEN (A + B)

Local tree `~/workspace/security/provenance`, HEAD `cd20860` — the exact
commit the capability map pinned. The audit and the local source are the
same revision.

- `Chain::from_json` (src/lib.rs:228) reads the `verifying_key` field out
  of the JSON being loaded (src/lib.rs:231), constructs the `VerifyingKey`
  from those bytes (src/lib.rs:237), deserializes the events from the same
  payload, then calls `c.verify()` (src/lib.rs:251).
- `verify()` / `check_signature` (src/lib.rs:196–216) check every event
  signature against `self.verifying` — the self-supplied key. No public
  entry point accepts an externally pinned key; `verify()` takes no key
  parameter at all.
- Attack: mint a fresh Ed25519 keypair, fabricate any event history, sign
  it, embed the new public key as `verifying_key` → `from_json` returns
  `Ok`. The signatures prove the history is consistent with *some* key,
  not with *the* provenance authority's key.
- Half (B): `verify()` iterates the event list, so `"events": []` verifies
  trivially — an empty chain is a valid chain.
- Honest bound: a JSON-loaded chain is verify-only (`record()` fails
  closed with `ReadOnly`, src/lib.rs:110–112, 157), so the forgery is a
  fabricated *history*, not an extension of a genuine one. That bounds
  the blast radius; it does not fix the anchor.

### REP-20 — open-ontology (bundle verification) — PROVEN (A + B)

Local tree `~/workspace/open-ontology`, HEAD `3682e70` (the map pinned the
GitHub HEAD `6ad518b4`; the local tree is the same codebase with
estate-migration commits on top — the code below is what is on disk).

- (A) The design is stated in the module doc itself: a bundle is carried
  "under a single Ed25519 signature whose public key rides in the bundle"
  (src/bundle.rs:4). Tier T1 of `verify_bundle` (src/bundle.rs:143–158)
  extracts `signer_pubkey` from the bundle (src/bundle.rs:145–148) and
  verifies `bundle_sig` against that embedded key (src/bundle.rs:153–156).
  The function's only key parameter, `seal_key` (src/bundle.rs:122), is
  the HMAC key for the separate per-receipt authority tier — it plays no
  role in T1. There is no caller-supplied Ed25519 anchor anywhere in the
  API. Anyone can mint a keypair, fabricate an ontology and receipts,
  sign, and receive "Ed25519 signature valid."
- (B) Two compounding facts. `verify_chain_integrity(&[])` returns `Ok`
  (src/receipts.rs:50–137: the loop body never runs and the function
  falls through to `Ok(())`), so T2 passes reporting "0 receipt(s)".
  And T3 explicitly converts the empty-chain error into a pass:
  `Err(Error::Bundle(m)) if m.contains("empty receipt chain") =>
  tier(true, m)` (src/bundle.rs:218), annotated "(unproven, still
  portable)". Since `overall` is the conjunction of the tiers
  (src/bundle.rs:238), a bundle with **zero receipts**, a self-signed
  key, and a well-formed ontology verifies `overall: true`.
- Honest bound: the behaviour is disclosed in the code's own wording —
  this is a deliberate "portability" stance, not a hidden bug. The defect
  is in the verdict shape: the tier named *authenticity* proves only
  self-consistency, and `overall: true` does not distinguish "authentic
  and proven" from "self-consistent and unproven."

### REP-21 — receipt-standard (RV-AI checker) — DIVERGENT on history, PROVEN on the empty claim

Local tree `~/workspace/receipt-standard`, HEAD `7165602` (checker code
from `a8a29fd`; the map pinned the GitHub HEAD `251e2485`).

- "Unchecked history": **NOT PRESENT in local source.** `check_bundle`
  verifies *every* envelope against the caller-supplied authority key
  via `envelope::verify_with(key, e)` (src/checker.rs:158–168) and
  checks full chain linkage (`prev_hash` → previous `seal`) across all
  envelopes, pushing `CHAIN_BREAK` on mismatch (src/checker.rs:171–181).
  Every envelope's RV record additionally receives the RV1-bar checks
  (src/checker.rs:205). Either the audited revision differed or the
  audit overstated; at local HEAD, history is checked.
  Note the anchor here is already the correct pattern: the authority key
  is a *parameter* (`check_bundle(key: &[u8], bundle)`,
  src/checker.rs:117), never read from the bundle, and a zero-envelope
  bundle is NonConformant (src/checker.rs:137–141).
- "Empty claim passes RV3": **PROVEN, in a narrower mechanism than the
  audit's phrasing.** In `check_rv_record`, a missing or empty `claim`
  string produces only a *detail* — `details.push(here("claim statement
  missing or empty"))` (src/checker.rs:313–315) — and pushes **no
  reason**. `satisfied_level` (src/checker.rs:262–287) derives the
  verdict purely from reasons, and the RV3 blocker set contains only
  `RV_FALSIFICATION_MISSING`. So a head record with `claim: ""`, a
  pinned model identity, valid input/output hashes, tool-pinned verify
  steps, and a non-empty falsification-attempts array is judged
  `Verdict::Conformant(Rv3)`. The standard lists `claim` as a required
  field (STANDARD.md:74), yet its content is gated at no level — and
  falsification attempts recorded against an empty claim are evidence
  about nothing. Everything else in the record is genuinely checked;
  the claim field specifically is advisory-only.

### Scoreboard

| Instance | (A) anchor circularity | (B) empty-evidence pass | Verdict |
|---|---|---|---|
| REP-22 security-provenance | PROVEN (lib.rs:231, 237, 251) | PROVEN (empty events verify) | **PROVEN** |
| REP-20 open-ontology | PROVEN (bundle.rs:4, 145–156) | PROVEN (receipts.rs fall-through; bundle.rs:218) | **PROVEN** |
| REP-21 receipt-standard | NOT PRESENT (key is a parameter, checker.rs:117) | PROVEN for the claim field only (checker.rs:313–315) | **DIVERGENT / partial** |

## The shared fix shape (Operation Boring Computer Science §22 — remediate the class)

One pattern, applied per repo; no new framework, no shared crate required:

1. **Pin the anchor outside the artifact.** Every verification entry
   point takes the expected key (or anchor digest) as a caller-supplied
   parameter or from a pinned registry. An artifact-embedded key may be
   *compared* against the pin; it is never *used as* the pin. Mismatch
   fails closed. (Receipt-standard's envelope layer already does exactly
   this — the pattern exists inside the estate.)
2. **Non-empty evidence is a precondition of any positive verdict.**
   Zero events, zero receipts, or an empty claim yields UNPROVEN /
   NonConformant — never a pass, never a "portable" pass. This is the
   SOUL §6 rule: no verification path reports success on empty input.
3. **Keep the aggregates separate in the verdict.** Authenticity
   (pinned-key), integrity (self-consistency), and provenance (non-empty
   bound history) are reported as distinct results; no single `overall:
   true` may silently merge a failed-or-absent leg into a pass.

### Sized per repo (estimates from the code as read; fixes are future rounds)

- **security-provenance** — add a pinned-key load path
  (`from_json` compares the embedded key against a caller-supplied
  expected hex and errors on mismatch; or `verify_with(&VerifyingKey)`)
  plus an empty-events rejection in `from_json`. ~25–40 LOC + tests.
- **open-ontology** — `verify_bundle` gains an optional expected-signer
  pin checked before T1's result is trusted; delete the `tier(true, …)`
  empty-chain conversion (bundle.rs:218) so zero receipts fail T2/T3.
  ~20–35 LOC + tests.
- **receipt-standard** — promote the existing empty-claim detail to a
  reason (an RV1 blocker, e.g. `RV_CLAIM_MISSING`) in `check_rv_record`.
  ~5–10 LOC + one regression test. The history half needs no fix locally.

## Implementations already in the estate following the three clauses (tonight's systems)

- **luci2ota-verifier** (`~/workspace/luci2ota-audit/luci2ota/crates/
  luci2ota-verifier`) — built this session as the independent verifier:
  zero first-party dependencies, keys come from a pinned registry the
  artifact does not control, the three aggregates (authenticity /
  envelope verdict / payload verdict) are kept separate, and the fold's
  whole-log verdict is **empty log ⇒ Unknown by construction**
  (src/fold.rs:191). Its conformance vectors were built from
  hand-written canonical literals, never writer-minted — the F-INT-01
  common-mode trap designed against. An implementation written tonight
  following the three clauses (pinned registry, separate aggregates,
  empty log ⇒ Unknown). Not independently audited at time of writing.
- **ORL1 ReceiptAnchor** (`~/workspace/organelles/crates/organelle-host/
  src/receipt_log.rs:64–76`) — the anchor pattern stated in its own doc:
  an out-of-band (seq, head-id) checkpoint to be stored "somewhere the
  host operator does NOT control — the anchor is only as trustworthy as
  its store's independence from the host," with its detection bound
  (no post-anchor tail-truncation detection) documented as honestly as
  the mechanism. The anchor lives outside the artifact; the artifact is
  checked against it.

## Bottom line

Two verifier defects — verification key taken from the artifact itself,
and empty evidence accepted as a pass. Of the three instances the
capability map cited, two have both defects and one has the
empty-evidence defect for a single field. No other estate verifiers
were audited for either defect. The total
remediation across all three repos is on the order of 50–85 LOC plus
tests — small because the correct pattern already exists twice inside
the estate (receipt-standard's own envelope layer, and tonight's
verifier crate). The class fix is a convention with three clauses, not
a subsystem: pin outside the artifact, empty is never a pass, and never
merge the aggregates.
