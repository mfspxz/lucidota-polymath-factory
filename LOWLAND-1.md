# LOWLAND-1 — first slice of the enforcement layer

Date: 2026-11-29. Doctrine: LOWLAND.md (operator) — Highland
discovers, Lowland enforces; deterministic typed lightweight Rust,
invoked at every applicable boundary, no LLM deciding whether
validation is necessary, no bypass paths, fail closed, preserve
evidence, emit receipts. Unvalidated research stays outside the
enforcement path (registry: LOWLAND-REGISTRY.md).

**Built:** std-only Rust crate at `~/workspace/lowland/`
(1,138 lines at first run; +claim module 13,270 B at second run).
Five enforcement-eligible functions. No existing in-place
implementation was edited — ORL1, dispatch-fabric, ledger.py,
proof-ledger, wreck-worker, and the three CLASS-FIX-1 repos are
untouched; this crate is the canonical form for new composition and
migration is a later, separate step.

**Process note:** LOWLAND.md was not on disk when the build started
(read attempted, file absent). The doctrine was taken from the
operator's message as relayed in the brief (the eight-row table and
standing rules). If the filed LOWLAND.md differs from that text,
the registry should be reconciled against it.

## The five functions

### 1. `validate_tail(bytes, is_valid_line) -> TailVerdict` — `src/tail.rs`
The torn-tail rule as proven in ORL1 c39dd48, dispatch-fabric
a47b5bf, and the ledger.py repair: only a partial FINAL line
(failing, last, unterminated) is a crash artifact; a malformed line
anywhere else — including a complete newline-terminated bad final
line — is `Corrupt { line, byte_offset }`. Takes `&[u8]`, never
mutates. The `TornTail` verdict carries `valid_prefix_len` +
`dropped_tail_bytes`, mirroring ORL1's repair receipt shape.
Boundary: every append-only log open / recovery scan, before any
truncation decision.
Regression fixtures (8 tests): ORL1's mid-file invalid-UTF-8 case
verbatim (valid + `\xff\xfe` + valid → Corrupt at the bad line's
offset, input byte-identical after); ORL1's torn-tail case;
VERIFY-ORL1-R2's probes (terminated bad final line → Corrupt;
truncated JSON final line → TornTail; 112-byte dropped-tail count).

### 2. `validate_record(write_form, read_form)` + `strict_parse_record` — `src/record.rs`
Writer/reader symmetry from the proof-ledger pre-scan defect
(PROPAGATE-PATTERNS-1 DEFECT 3): the strict reader — shared by
writers and readers by construction, as the landed fix made the
pre-scan reuse `parse_line` — requires a JSON object with
`schema:1`. `validate_record` checks the round trip: both forms
pass the strict reader AND denote the same record (structural
equality, key order ignored), so a writer may not accept, emit, or
transform a record in any way the reader would refuse or read
differently. Boundary: every record-append path, before the write,
over the new record and any existing tail the append builds upon.
Regression fixtures (8 tests): the defect's exact shapes — `[1,2]`
→ NotAnObject; `{"schema":2,…}` → UnsupportedSchema (the
PATTERN-PROPOSALS-IMPL durability shapes) — plus missing schema,
string `"1"` schema, form mismatch, key-order equivalence.
A minimal std-only JSON parser (`src/json.rs`, fail-closed) supports
this module; no external crates anywhere in the crate.

### 3. `decode_key(KeyInput) -> Result<Vec<u8>, KeyError>` — `src/key.rs`
The REP-15 strict decoder (wreck d003e52): `Bytes` pass as-is;
`Text` is accepted ONLY as strict hex (even length, [0-9a-fA-F]);
everything else fails closed and returns nothing. Shapes the JS
original rejected at runtime (number, plain array, object, null)
are not representable in the typed API — the type is the first gate.
Length bounds 1..=256 bytes come from the wreck consumer contract
(REP15-FIX §4). Boundary: secret loading at init, before the key is
installed anywhere; on Err the caller refuses to start.
Regression fixtures (5 tests): the REP-15 reproduction input
verbatim — the 64-char hex string `9f86d081…b0f00a08` now decodes to
the exact intended 32 bytes (30 distinct values, 0 zeros, asserted);
uppercase hex; bytes as-is; garbage / non-hex (with index) /
odd-length / empty rejections; length bounds.

### 4. `score_recovery_priority(mass, flatness, neck_lever)` — `src/recovery.rs`
Serpentina's recovered primitive (DIG-ELASTIC-RATMAZE §3.1, full
source recovered): `righting_time_index = mass^(1/3) ·
exp(0.35·flatness) / neck_lever` is implemented exactly and exposed
as `righting_time_index`. Invalid measurements fail closed
(negative mass, non-positive lever, non-finite inputs).
Boundary: the scheduler's rescue/rollback decision for a
toppled/stalled workflow state; the function only scores, per the
recovered docstring.
**⚠ FLAGGED — our choice, not recovered:** the recovered text says
the index is "normalised to 0..1" but no normalization formula (nor
the source's `sphericity_index`/`flatness_index` helpers) survives
in the recovered material. The crate uses `index / (1 + index)` —
parameter-free, monotonic, [0,∞) → [0,1) — preserving the recovered
ordering (harder to right ⇒ higher priority ⇒ stronger assistance).
If the original normalization is ever recovered, this is a
one-line change behind the same API. 3 tests: formula anchor
points, boundedness + monotonicity in each factor, fail-closed
inputs.

### 5. `validate_claim(artifact, pinned_anchor, verify_signature) -> ClaimReport` — `src/claim.rs`
Added on amendment, after CLASS-FIX-1 landed (ca57174 / 2de9bda /
2ea6f1b). The fixed semantics composed: (1) the trust anchor is
supplied by the CALLER; an artifact-embedded anchor is compared
against the pin, never trusted (`AnchorMismatch` fails closed);
(2) an empty evidence set can never produce a positive verdict
(`EmptyEvidence`); (3) an empty or missing claim is unsatisfiable
at any level (`ClaimMissing`, the RV_CLAIM_MISSING blocker shape);
(4) aggregates stay separate — claim / anchor / evidence /
signature results are reported individually and `proven` requires
all four. Signature verification is a caller-supplied callback
(std-only crate, no cryptography) and is only ever invoked with
the PINNED anchor, so the artifact cannot re-anchor even the
signature aggregate. There is deliberately no self-consistency
mode. Boundary: every claim-verification path, before any verdict
is consumed.
Regression fixtures (5 tests) — the three audited attack shapes:
the self-signed empty bundle (REP-20/REP-22: self-consistent,
vacuously-true signature aggregate, still not proven — the test
asserts the vacuous truth explicitly so the trap stays visible);
the artifact-embedded key (REP-22: fabricated history under an
attacker key fails against the caller's pin, anchor AND signature
aggregates both fail; the same artifact against its own key is
asserted self-consistent-proven, keeping the distinction tested as
CLASS-FIX-1 did); `claim: ""` and missing claim (REP-21: every
other aggregate passes, the claim gate alone blocks). Plus a
genuine-claim positive control and missing-anchor / forged-
signature blockers.

## Test results (verbatim)

Under systemd (ancestry rule), `cargo test --release`, runner
`~/workspace/lowland/run-tests.sh`, full output banked in
`~/workspace/lowland/test-output.log`:

```
unit lowland-1 (first run, four functions):
    running 26 tests
    test result: ok. 26 passed; 0 failed; 0 ignored
    CARGO_RC=0

unit lowland-2 (amendment run, five functions):
    running 31 tests
    test result: ok. 31 passed; 0 failed; 0 ignored
    CARGO_RC=0
```

Per-module: tail 8 · record 8 · key 5 · recovery 3 · claim 5 ·
json 2 = 31.

## Design choices flagged as ours

1. **Serpentina normalization** — `index / (1 + index)`; the
   recovered text does not pin it (see §4 above). The only place in
   the crate where a formula is ours rather than recovered/proven.
2. **`validate_record`'s two-form round-trip shape** — the proven
   rule is writer-accepted ⊆ reader-accepted; the crate expresses
   it as write-form vs read-form strict-parse + structural
   equivalence (the composition form for new call sites).
   `strict_parse_record` is exported separately for the pre-scan
   use (validating an existing tail before extending it).
3. **`validate_tail`'s line-check callback** — the rule is
   content-agnostic in all three proven implementations (UTF-8 in
   one path, JSON in another); the callback keeps one canonical
   rule instead of three copies.
4. **`validate_claim`'s signature callback + `schema:1` constant**
   — the strict reader's required schema is the proof-ledger
   contract as recovered (`parse_line`: object + schema:1); a
   future schema bump is a new contract, not a silent relaxation.
   "Empty claim" is read as missing-or-zero-length, matching
   receipt-standard's fix (`claim: ""`); whitespace-only claims are
   not additionally rejected — not in the recovered semantics.
5. **Receipts** — the functions return typed verdicts and never
   mutate what they inspect; emitting the receipt stays with the
   caller at the boundary, as in the proven implementations
   (proof-ledger's in-band repair record is the model).

## Registry outcome

LOWLAND-REGISTRY.md: five rows ENFORCEMENT-ELIGIBLE (validate_claim,
validate_tail, validate_record, decode_key, score_recovery_priority),
three RESEARCH-GATED (check_resolution, check_representation_invariance,
check_consistency) — outside the enforcement path until their
pre-registered experiments validate them, per the doctrine.
