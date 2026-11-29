# LOWLAND REGISTRY — the eight enforcement functions

Doctrine: LOWLAND.md (operator, 2026-11-29). Highland discovers;
Lowland enforces. A function enters the enforcement path only when
its research is validated; unvalidated research stays outside it.
Standing rules for every row: automatically invoked at every
applicable boundary · deterministic, typed, lightweight Rust · no
LLM deciding whether validation is necessary · no bypass paths ·
fail closed, preserve evidence, emit receipts · expensive checks run
incrementally or through workers.

Statuses: **ENFORCEMENT-ELIGIBLE** (validated + built in canonical
form) · **PENDING-FIX** (defect proven, fix not yet landed) ·
**RESEARCH-GATED** (research not yet validated — outside the
enforcement path by the doctrine's own rule).

| # | Function | Research finding | Status | Evidence | Invocation boundary |
|---|----------|------------------|--------|----------|---------------------|
| 1 | `check_resolution()` | Resolution debt — residual/instability predict refinement utility | **RESEARCH-GATED** | RESOLUTION-DEBT-PROTOCOL.md (pre-registered; predictive value UNTESTED) | Would gate: refinement/allocation decisions in graph regions. Not invoked anywhere until the protocol's experiment validates a predictor. |
| 2 | `check_representation_invariance()` | BABEL — conclusions must survive meaning-preserving representation transforms | **RESEARCH-GATED** | OPERATION-BABEL-PASTE-2026-11-29.md; BABEL-VERIFY.md; engine slice in build (deterministic subjects only; no validated failure distribution yet) | Would gate: conclusion acceptance from transformed/relabelled representations. Not invoked anywhere until BABEL produces validated per-region instability scores. |
| 3 | `validate_claim()` | Evidence inflation — a verifier whose trust anchor rides inside the artifact, or whose required evidence set can be empty, verifies nothing | **ENFORCEMENT-ELIGIBLE** — built, `lowland::claim` | CLASS-TRUST-ANCHOR.md (REP-22, REP-20 PROVEN both halves; REP-21 PROVEN on the empty-claim half); remediation CLASS-FIX-1.md (commits ca57174 security-provenance, 2de9bda open-ontology, 2ea6f1b receipt-standard; suites 18/36/14, all green) | Every claim-verification path, before any verdict is consumed: anchor supplied by the CALLER and the artifact's embedded anchor only compared against it; non-empty evidence as a precondition of any positive verdict; empty/missing claim unsatisfiable at any level (RV_CLAIM_MISSING shape); claim / anchor / evidence / signature aggregates reported separately. No self-consistency mode exists in this function. |
| 4 | `validate_tail()` | Torn ledger tails — only a partial final line is a crash artifact; anything else malformed is corruption | **ENFORCEMENT-ELIGIBLE** — built, `lowland::tail` | ORL1 fix c39dd48 (ROUND-ORL1-2.md); dispatch-fabric fix a47b5bf (PROPAGATE-PATTERNS-1 DEFECT 1); ledger.py repair (PATTERN-PROPOSALS-IMPL); boundary + mutation verification VERIFY-ORL1-R2.md | Every append-only log open / recovery scan, BEFORE any truncation or repair decision. Never mutates the input; a Corrupt verdict names line + byte offset for the repair receipt. |
| 5 | `validate_record()` | Schema asymmetry — writer accepts what its own strict reader refuses (proof-ledger append pre-scan) | **ENFORCEMENT-ELIGIBLE** — built, `lowland::record` | PROPAGATE-PATTERNS-1 DEFECT 3 (defect shapes `[1,2]`, `{"schema":2,…}`); fix landed via pre-scan reusing `parse_line` (PATTERN-PROPOSALS-IMPL: regression failed pre-fix, 106/106 post) | Every record-append path, before the write: over the record about to be written and over any existing tail the append builds upon. |
| 6 | `decode_key()` | Secret coercion — `Uint8Array.set(string)` collapsed a 256-bit authority key to 10 distinct byte values | **ENFORCEMENT-ELIGIBLE** — built, `lowland::key` | REP15-FIX.md (reproduction preserved; wreck commit d003e52; JS suite 87 → 98 with 11 regression tests) | Secret loading at process/worker init, before the key is installed anywhere. On error the caller refuses to start — no coerced or default fallback. Deploy note: whether the live GOVERNOR_KEY secret is a hex string is the operator's dashboard check (REP15-FIX §5). |
| 7 | `check_consistency()` | Sheaf consistency — local representations must agree on overlaps (‖δs‖²) | **RESEARCH-GATED** | SHEAF-H1-PROTOCOL.md (sha d0bbc5a2…); SHEAF-H1-RESULTS.md; recovered reference oracle ALGOS/sheaf_cohomology.py (DIG-ELASTIC-RATMAZE §4) | Would gate: acceptance of merged/stitched local representations. Not invoked anywhere until H1's results validate the check as an enforcement predicate (restriction maps are caller-supplied — the check verifies consistency of GIVEN translations, discovers none). |
| 8 | `score_recovery_priority()` | Serpentina — self-righting morphology: high-mass/flat states need stronger rescue assistance | **ENFORCEMENT-ELIGIBLE** — built, `lowland::recovery` (index recovered exactly; 0..1 normalization is OUR choice, flagged in code and in LOWLAND-1.md) | DIG-ELASTIC-RATMAZE §3.1 (full source recovered, chunk sha256 08e9388d…): `righting_time_index = mass^(1/3) · exp(0.35·flatness) / neck_lever`, priority = index normalised to 0..1 | The scheduler's rescue/rollback decision for a toppled/stalled workflow state. The function only scores; retry/dead-letter behaviour belongs to the consuming scheduler (per the recovered docstring). |

## Notes

- Rows 3, 4, 5, 6, 8 are the LOWLAND-1 build (~/workspace/lowland/,
  std-only, 31 tests, all passing — LOWLAND-1.md). The crate is the
  canonical form for NEW composition; the proven in-place
  implementations (ORL1, dispatch-fabric, ledger.py, proof-ledger,
  wreck-worker, security-provenance, open-ontology, receipt-standard)
  are untouched. Migration is a later, separate step.
- Row 3 was promoted only when CLASS-FIX-1 landed with its
  verification recorded (three commits, three green suites), and it
  entered as a `lowland::claim` module with the three audited attack
  shapes as regression fixtures — not as a registry-only promotion.
- Rows 1, 2, 7 leave RESEARCH-GATED only on their experiments'
  pre-registered verdicts — never on elapsed time, enthusiasm, or a
  second researcher's agreement (the doctrine's gates, and BABEL's:
  agreement alone does not prove correctness).
