# LOWLAND — validated research becomes boring infrastructure
(operator doctrine, 2026-11-29 03:51 CST — his words govern; this file records them)

Highland discovers. Lowland enforces.

| Research finding   | Lowland function                  |
| ------------------ | --------------------------------- |
| Resolution debt    | check_resolution()                |
| BABEL              | check_representation_invariance() |
| Evidence inflation | validate_claim()                  |
| Torn ledger tails  | validate_tail()                   |
| Schema asymmetry   | validate_record()                 |
| Secret coercion    | decode_key()                      |
| Sheaf consistency  | check_consistency()               |
| Serpentina         | score_recovery_priority()         |

## Standing rules

* Automatically invoked at every applicable boundary.
* Deterministic, typed, lightweight Rust functions.
* No LLM deciding whether validation is necessary.
* No bypass paths.
* Fail closed. Preserve evidence. Emit receipts.
* Expensive checks run incrementally or through workers.
* Unvalidated research stays outside the enforcement path.

No grandiose names. No special audit campaigns. No remembering to check.

Make correctness ordinary.

## Eligibility at adoption (main's application of the doctrine's own last rule)

ENFORCEMENT-ELIGIBLE NOW (finding proven by execution tonight): validate_tail (ORL1 c39dd48, dispatch-fabric a47b5bf, ledger.py — mutation-tested), validate_record (proof-ledger pre-scan fix, regression-tested), decode_key (REP-15 fix d003e52, 87→98 tests), score_recovery_priority (Serpentina formula recovered in full; arithmetic, no inference).
validate_claim PROMOTED to enforcement-eligible 2026-11-29 ~04:00 CST: CLASS-FIX-1 landed (ca57174 / 2de9bda / 2ea6f1b) and LOWLAND-1 built it as the crate's fifth function (31/31 tests).
RESEARCH-GATED (registry entries only until their research validates): check_resolution (protocol stage), check_representation_invariance (BABEL engine slice 1 building), check_consistency (sheaf-H1 running).
