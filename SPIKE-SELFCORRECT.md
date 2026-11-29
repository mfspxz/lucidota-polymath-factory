# SPIKE — version-gated cone recompute on the graphapp substrate (host-injected corrections; WAK-shaped invalidation conditions) (WAVE2-7)

**Status: built, tested, measured.** A minimal working demonstration of
the WAK primitive from `REDISCOVERED-IDEAS-PASTE-2026-11-29.md` §2 —
conclusions carry dependencies + invalidation conditions; an evidence
correction invalidates exactly the dependent conclusions; only the
affected region recomputes — running as a fourth domain on the
graphapp substrate (`~/workspace/kernel-bench/graphapp`, unmodified
engine/backends/journal).

Note on sources: the dig lanes' `DIG-WAK.md` does not exist yet
(checked `~/workspace/polymath-factory` and the full workspace), so
terminology is aligned to the paste itself — *evidence, conclusion,
dependency, invalidation condition, correction* — and this spike does
not block on the dig.

## Code

| File | What |
|---|---|
| `graphapp/src/selfcorrect.rs` | The domain: `SelfCorrect` actor class, `ScGraph` topology, scenario builder, layer-order oracle, measurement driver (~600 lines incl. docs) |
| `graphapp/src/bin/sc_spike.rs` | Measurement binary (`sc-spike`) — prints the table below |
| `graphapp/tests/selfcorrect_tests.rs` | 4 acceptance tests |
| `graphapp/run/run-sc.sh` | systemd runner (`--unit=scg-spike`); full log at `graphapp/run/last-sc-run.log` |

Zero new dependencies (the crate remains std-only). Substrate changes:
none — the domain uses only the public `ActorClass` / `Engine` /
`inject` surface. `lib.rs` gained a module declaration and re-exports;
`Cargo.toml` gained the `sc-spike` bin.

## Design — semantics stated precisely

**Actors.** One actor per graph node, two kinds. *Evidence nodes*
hold an immutable observation value; it changes only when the host
injects a `Correct` message — an explicit external correction event
(a supersession, never an in-place edit by the machinery).
*Conclusion nodes* hold a value derived from a fixed dependency set
(evidence or other conclusions; the graph is a DAG, layered) by a
pure integer function (`conclude`: an order-sensitive splitmix fold
over dependency values, mod 1009).

**What an invalidation condition IS in this implementation.** Each
conclusion records two version vectors:

- `cache[d]` — the last `(value, version)` each dependency `d` has
  reported to it, delivered by `Update` messages;
- `used[d]` — the dependency versions its current value was computed
  from.

A node's **version is a content version: it increments only when the
node's value actually changes.** The invalidation condition of a
conclusion is the conjunction, over its dependency set, of
`cache[d].version == used[d]`. The conclusion is valid iff the
condition holds; it recomputes at its commit phase iff every
dependency has reported at least once and the condition fails.

Consequences, by construction:

- **Invalidation is semantic, not structural.** A conclusion goes
  stale precisely when some transitive input's *value* changed since
  it computed — not when a neighbour merely recomputed.
- **Propagation halts where values stop changing.** A node that
  recomputes to its previous value bumps no version and announces
  nothing; its dependents' conditions still hold and they never
  recompute.
- **Propagation is tick-paced.** Under snapshot isolation a
  correction descends one dependency layer per tick.
- **Evidence is never rewritten by the graph.** Only the host
  corrects evidence, and only by supersession event.

## Measurements

Seeded scenario (seed 2501): 200 evidence nodes + 8 layers × 160
conclusions = **1,280 conclusion nodes** (1,480 actors), 3
dependencies per conclusion (previous layer / previous two layers /
any earlier layer — cones overlap, skip connections exist). One
correction injected at quiescence: evidence node 141 (the
median-cone evidence node; 401 conclusions downstream), value
5556 → 5563. Mailbox capacity 16; zero drops (impossible by
construction: ≤3 updates per actor per tick).

| Measurement | Result |
|---|---|
| Build to fixed point | 9 ticks; **1,280 recompute events — each conclusion computed exactly once** |
| **(1) Nodes recomputed after correction** | **401 of 1,280 conclusions (31.3%)**; 603 recompute events |
| Recomputes outside the target's cone | **0** — locality is exact, not approximate |
| Settle time | 10 ticks (8 layers + correction + quiescence tick) |
| **(2) Differential vs from-scratch recompute** | **0 mismatches** — post-correction values equal the independent layer-order oracle over corrected evidence, at every one of the 1,480 nodes |
| **(3) Journal determinism** | Sequential vs parallel-4 backends: **identical journal digest sequences, identical final values, identical recompute counts**; final digest `3ed35f715b99daaf…` |
| Full test suite | 22/22 pass (3 unit + 6 dangling + 9 spec + 4 new), `TEST_RC=0` under systemd |

Acceptance tests (`tests/selfcorrect_tests.rs`): the scenario test
above; backend determinism; a no-op correction (same value)
recomputes exactly nothing; a hand-built 5-node graph with disjoint
cones, where correcting evidence A recomputes its direct dependent
exactly once, leaves the disjoint branch's counters untouched, and
lands on the oracle.

## Honest limits — what this does *not* capture

1. **Value-stability pruning measured ~zero on this scenario.** All
   401 cone nodes recomputed: with an avalanche fold, a changed
   input reproduces the same conclusion value with probability
   ≈ 1/1009, so almost every cone node had a genuinely changed
   dependency. The savings demonstrated come from **cone locality**
   (31.3% of the graph), not from the halt-where-values-stabilise
   rule. That rule is implemented and unit-exercised (no-op
   correction test), but a workload with coarser-grained conclusions
   (thresholds, categories, booleans) is where it would pay; this
   spike's fine-grained integer conclusions barely benefit.
2. **Wavefront recomputation.** 603 events for 401 nodes (1.50
   events/node): a node whose dependencies sit in different layers
   can go stale, recompute on a partial wave, then go stale again
   when the rest of the wave arrives. The final value is still the
   oracle's (the DAG fixed point is unique), but a
   level-synchronous or dirty-count-gated schedule would recompute
   each affected node exactly once. The substrate's per-tick commit
   for every actor makes the simple version correct and the optimal
   version a scheduling refinement.
3. **Invalidation conditions are version-equality only.** WAK as
   described carries *conditions* — predicates under which a
   conclusion stops being valid (a source's licence expires, a
   threshold is crossed, a dependency's *kind* changes). Here the
   only condition is "a dependency's value changed." Richer
   conditions would live in the conclusion's state as data and be
   evaluated in `on_commit`; the substrate does not obstruct that,
   but nothing here demonstrates it.
4. **No cycles.** The dependency graph is a DAG by construction.
   Cyclic conclusion graphs (mutual dependence) have no unique
   fixed point in general and would need a different semantics
   (iteration to a least fixed point over a lattice, or SCC
   condensation). Not attempted.
5. **Corrections are host-injected events; the journal records state changes, not the corrections themselves.** The
   correction history — what was superseded, when, by whom, the
   Subtle Knife's "original mistakes, corrections and corrected
   masters" — is not modelled. The journal records that state
   changed per tick but is an audit chain, not a correction ledger;
   the superseded evidence value is gone from actor state once
   corrected (the scenario driver knows it; the graph does not).
6. **No actions, no outcomes.** The paste's loop continues
   Action → Outcome → Correction (ResponseTracker). This spike is
   the subgraph Observation → Inference → Correction → Recompute
   only; nothing here acts on the world or measures the change an
   action caused.
7. **Static topology.** Dependencies are fixed at construction
   (the substrate's mutation model); elastic splitting of concepts
   (DOC-027) and dependency discovery are out of scope.
