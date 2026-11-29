# WRECK-MERGE — Addendum 1 (operator refinement, 2026-11-29)

Applies to WRECK-MERGE-DESIGN.md Part 3 (§3.2 seams, §3.3 opinions). The design
was completed minutes before this refinement arrived; this addendum governs
where the two differ.

## Contextual identity precedes truth evaluation

A nonzero seam Δ is NOT automatically a contradiction. **Both** (contested)
requires incompatible evidence about the *same proposition* under *equivalent
conditions*. Two capsules may describe different times, scopes, or abstraction
levels — that is context difference, not contradiction.

Therefore:

1. Every proposition/opinion carries a **context identity** — at minimum:
   time window, scope, abstraction level. The proposition key is
   `(subject, predicate, context)`.
2. Seam classification is two-step:
   - **Context equivalence check.** Contexts differ → the seam records
     CONTEXT-DIVERGENT. No evidence state changes.
   - **Truth evaluation.** Only under equivalent contexts do incompatible
     values produce Both.
3. "Contextual identity is just as important as truth evaluation" (operator).

## Evidence states and public verdicts (operator's table)

| Evidence state | Public verdict | Internal interpretation |
|---|---|---|
| Neither | UNKNOWN | Insufficient evidence |
| True only | PROVEN | Supported |
| False only | DISPROVEN | Refuted |
| Both | UNKNOWN | Contested |

The two UNKNOWNs (insufficient vs contested) must remain distinguishable
internally everywhere the state is stored or journaled — the public ternary
verdict never erases the distinction.
