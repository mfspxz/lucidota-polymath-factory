# GRAPHAPP-FIXTURES — dangling-vertex acceptance fixtures (WAVE2-8)

Mission: pin graphapp's PageRank behaviour on zero-degree (dangling)
vertices, from the RustGraph article's pseudocode defects
(REDISCOVERED-IDEAS-PASTE-2026-11-29.md §5): the supplied pseudocode
divides by `deg_out` with no zero-degree handling and no
dangling-mass redistribution. These are defects/omissions in
schematic pseudocode, not established defects in the proprietary
implementation — here they become acceptance fixtures for our CPU
reference.

Crate: `~/workspace/kernel-bench/graphapp`. Run: systemd unit
`graphapp-fix` (runner `run/run-fixtures.sh`, log
`run/fixtures-run.log`). **TEST_RC=0 — 18/18 tests pass: all 12
pre-existing (3 lib + 9 spec) plus the 6 new fixtures below.**

## 1. The default (leaky) semantics, pinned

`PageRank::from_edges` keeps the spec §9 semantics as written: a
dangling vertex emits nothing; its mass leaks. Two hand-solved
closed-form fixed points now pin that behaviour exactly (d = 0.85,
300 ticks, tolerance 1e-5 against the engine's f32):

| Fixture | Graph | Expected fixed point | Result |
|---|---|---|---|
| `leaky_two_node_closed_form` | 0→1, node 1 dangling | rank = [0.075, 0.13875], total 0.21375 | ok |
| `leaky_chain3_closed_form` | 0→1→2, node 2 dangling | rank = [0.05, 0.0925, 0.128625], total 0.271125 | ok |

The chain fixture is additionally cross-checked against an
independent f64 leaky iteration written inside the test file (a
second implementation, not an engine call). The wiki11 leaky pin
from the original suite (`wiki11_pagerank_matches_reference`,
total < 0.999) still passes unchanged.

## 2. The redistributed variant, implemented and pinned

`DanglingMode` (new, `src/classes.rs`): `Leaky` (default) /
`Redistribute`, selected via
`PageRank::from_edges_with_dangling(n, edges, damping, mode)`.
Redistribute is the textbook semantics: a dangling vertex is treated
as linking to every vertex, so each tick it emits `rank / N` to all
N actors (fixed actor-index order — determinism preserved; both
modes are differentially journal-stable by construction, and the
pre-existing determinism suite still passes).

Cost, stated plainly: O(N) messages per dangling vertex per tick
instead of O(0). On the synthetic below that is 60 × 120 = 7,200
extra messages per tick. That is the price of textbook semantics on
an actor substrate with no global accumulator; a future backend
could compute dangling mass as a reduction instead, but only behind
the same observable semantics.

Pins (all ok):

| Fixture | Check |
|---|---|
| `redistributed_two_node_closed_form` | Same 2-node graph: rank = [0.350877…, 0.649123…] (hand-solved: rank0 = 0.5/1.425), total = 1.0 ± 1e-5 |
| `redistributed_wiki11_matches_reference_and_conserves_mass` | Engine vs independent f64 redistributed iteration < 1e-4 at all 11 nodes; total = 1.0 ± 1e-3; leaky total on the same graph strictly below by > 0.01 |

## 3. Divergence, measured (leaky vs redistributed)

Differential runs, 0 dropped messages in every run; each variant
also verified against its own independent f64 reference (< 1e-4), so
the divergence below is semantics, not bugs.

| Dataset | leaky total | redist total | max abs Δ | L1 | top-10 overlap |
|---|---|---|---|---|---|
| Karate (34 n, 156 directed edges, **0 dangling**) | 1.0 | 1.0 | **0.000e0** | 0.000e0 | 10/10 |
| Synthetic (120 n, 180 edges, **60 dangling = 50%**, 200 ticks) | **0.261681** | **1.000000** | **0.012615** | **0.738319** | 10/10 |

Readings:

- **No dangling vertices ⇒ no divergence, exactly.** On karate the
  two variants are bit-identical (Δ = 0.0, not merely small): the
  fork is inert until a dangling vertex exists.
- **At 50% dangling, the leaky semantics loses 73.8% of the mass**
  (total 0.262 vs 1.000) and shifts individual ranks by up to
  0.0126 (L1 0.738 over 120 nodes) — yet the top-10 *membership* is
  unchanged on this graph. The head of the ranking is robust to the
  choice; absolute rank values, total mass, and the tail are not.
- Any consumer using ranks as probabilities/scores (rather than
  pure ordering at the head) is materially affected by the choice
  on dangling-heavy graphs — and estate graphs (Mneme KG with
  dangling object edges) are exactly that shape.

## 4. ⚠️ OPERATOR DECISION — flagged, not taken

**The default remains `Leaky`** (spec §9 fidelity; this lane did not
change it). The data above supports either ruling:

- Keep Leaky as default: bit-faithful to the reconstructed spec;
  divergence is exactly zero on dangling-free graphs; consumers who
  need textbook semantics opt in per-run.
- Switch default to Redistribute: textbook PageRank; mass
  conservation is the property most consumers will assume; costs
  O(N) messages per dangling vertex per tick on this substrate.

Decision needed from the operator before any estate PageRank cell
(Mneme KG) treats either variant's output as canonical.

## 5. Phase-2 note — cooperative-kernel early-return hazard (no GPU code)

Recorded as an acceptance criterion for the future CUDA backend,
from the article's CUDA tick example (paste §5): the example returns
out-of-range threads *before* grid-wide synchronization. In a
cooperative kernel, `grid.sync()` requires every resident thread to
arrive; a thread that has returned cannot participate, so the
pattern is safe only if the launch is sized so no thread is ever
out of range — otherwise the sync deadlocks or is undefined. Rule
for phase 2: guards may wrap the *work*, never the sync calls, and
the launch configuration must be proven (not assumed) to make every
thread reach every grid sync. When the CUDA backend is built, its
differential fixtures must include a grid sized so the naive
early-return shape would trigger this — on the CPU reference the
hazard does not exist (the backend seam partitions ranges; there is
no grid sync).

## Files

- `src/classes.rs` — `DanglingMode`, `from_edges_with_dangling`,
  shared `emit_contributions` (production diff ≈ +55/−20 lines).
- `tests/dangling_tests.rs` — the 6 fixtures (348 lines), including
  both independent f64 references.
- `run/run-fixtures.sh` + `run/fixtures-run.log` — the systemd run
  of record (unit `graphapp-fix`, TEST_RC=0).

Environment note: `systemd-run` initially failed on this boot
because `dbus.service` was inactive post-reboot (no
`/run/dbus/system_bus_socket`); starting it restored the documented
launch path. The run itself used the standard pattern
(HOME + cargo PATH exported, no /tmp builds).
