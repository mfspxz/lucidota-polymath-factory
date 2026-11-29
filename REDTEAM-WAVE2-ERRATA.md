# REDTEAM-WAVE2 — Errata (operator review, 2026-11-29)

Original report: REDTEAM-WAVE2.md, sha256 747e5a0d… (signed; this errata is a
separate file — the original is not modified).

Two reasoning errors in the red team's own report, identified by the operator.
"Even the adversarial verifier needs adversarial verification."

## Erratum 1 — ORL1 / journal forgery framing

The report's forgery discussion implied that recomputing a receipt's content
hash bears on the SHA-256 preimage problem. It does not. Recomputing a hash
chain over rewritten content is trivially cheap; collision/preimage resistance
is irrelevant to whole-history replacement. What prevents undetected history
replacement is an **independently pinned anchor** — a commitment held outside
the artifact under verification. (The class-fix design already rests on pinned
anchors; the error is in the red team's prose, not in the fix shape. The same
bound applies to graphapp's journal: see GRAPHAPP-HARDEN P2, anchor-verified
completeness.)

## Erratum 2 — Ledger overflow probability

The report stated the shipped Ledger test's workload makes overflow
"unreachable" / that the test "can never see it." Overstated. Binomially
distributed fan-in with mean ≈ 2/3 per tick makes overflow **extremely
improbable under the tested parameters, not mathematically impossible** — the
tail is nonzero. The finding stands (the test is an ineffective overflow
oracle); the probability claim is corrected to the weaker, true statement.

## Also recorded from the same review (not errata — confirmations)

- Spike framing: the self-correcting graph result demonstrates computational
  locality (603 incremental events vs 1,280 full; 68.7% of conclusions
  untouched), NOT wall-clock acceleration — the engine still visits all actors
  each tick. Turning locality into wall-clock requires active-set scheduling.
- PageRank: under uniform teleportation and uniform dangling redistribution,
  normalizing the converged leaky vector recovers the standard PageRank
  distribution (exact arithmetic, lossless delivery). Already exhibited by the
  fixtures report's 2-node closed forms (0.075/0.21375 = 0.350877). At-scale
  verification dispatched to the graphapp hardening lane (test P6).
