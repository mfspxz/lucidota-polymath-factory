# SHEAF H1 — RESULTS

Experiment: H1 — sheaves improve consistency across local knowledge
representations. Design: REDTEAM-SHEAF.md §2.3 (pre-registered).
Protocol: ~/workspace/polymath-factory/SHEAF-H1-PROTOCOL.md
**Protocol sha256: dca37ccb7196860f946c451676e7204397977f88be1414fc3d7de9b014db8255**
**Protocol frozen at: 2026-11-29T09:08:37Z** (file written and hashed
before the harness existed and before any arm was executed).

## Verdict summary

| Claim | Verdict |
|---|---|
| H1 headline (criterion 1: sheaf beats better baseline by ≥5 F1 at ≤2× cost) | **DISPROVEN — H1 DEAD** |
| Criterion 2 (restriction maps specifiable without ground-truth labels) | **NOT VOID — compliance PROVEN** |
| Criterion 3 / H¹ selling point (per-edge sheaf energy localizes known inconsistencies better than baseline pair scores) | **UNKNOWN — NOT EVALUABLE: the frozen ground truth contains zero known inconsistencies in the resolved stratum (see §4)** |
| Arm A implementation correctness (sheaf math) | **PROVEN** (independent differential check vs the estate's recovered `ALGOS/sheaf_cohomology.py`, §6) |

A dead hypothesis, cleanly killed, is a successful result. H1 is
killed on both prongs of criterion 1: the sheaf arm's F1 is 0.493
**below** the graph-matching baseline (not 0.05 above it), and it
costs 16.6× the baseline's wall time (43× CPU), against a ≤2× bound.

## Pre-protocol disclosure

No arm (sheaf / graph-matching / vector / sensitivity) was executed
before the protocol landed — there are no preliminary results to
re-run. Pre-protocol activity was aggregate reconnaissance only
(GROUP BY counts and bounded row samples against the read-only DB):
the (source_id,type) group census (547 groups / 16,621 extra — the
measurement that motivated protocol §2's re-keying of ground truth to
content sha256), the sha256-pair census (557 pairs / 25 singletons),
pair attribute-agreement aggregates, and an asserted-vs-structural
count aggregate (290 mismatches under a reconnaissance definition).
No per-pair arm score of any kind was computed before the freeze.
Post-hoc note on the 290 figure: it is **not reproduced** by the
frozen label rule or by any E1-based cross-check (§4); the frozen
rule in protocol §1 supersedes it.

## 1. Ground truth and entity set (protocol §§0–2, as executed)

- Ground truth = content `sha256` equality over knowledge-graph
  nodes (graph_nodes, DB
  ~/workspace/drive-archive-embed/work/state-2026-11-18.sqlite,
  opened read-only). The (source_id, type) key from the original
  design was measured to be container-file multiplicity, not entity
  duplication (546/547 groups are type='message' inside one export
  file, holding distinct messages), and was **not** used as ground
  truth; source_id was excluded from all arms' inputs (protocol §2).
- Extract E1 (bulk set-based SQL, one pass with CTEs; EXPLAIN QUERY
  PLAN recorded — SEARCH on graph_nodes_source index, materialized
  structural-count CTE): **1,139 representations, 582 entities**
  (557 two-representation entities, 25 singletons), 12 fields/row.
  Extract wall 275 s under heavy cross-lane DB contention.
- Label statistics (harness `labels` mode): reps=1139, entities=582,
  SAME pairs=557, Task-2 defined pairs=546, conflicting=0,
  consistent=546.
- Views present in the extract: document/chatgpt 557,
  conversation/chatgpt 291, conversation/claude 289,
  conversation/whatsapp 1, document/zack-paste 1.
- Claim bound (protocol §0): results cover the resolved stratum
  only — entities attested by content sha256. Nothing is claimed
  about the unresolved mass of the 78,817-node knowledge graph.

## 2. Implementation choice (protocol §5)

**Hand-rolled sheaf Laplacian in the Rust harness** (crate
`sheaf-h1`, std-only, zero dependencies), not harness_space:

1. harness_space is not in the local cargo cache, and a fetch
   attempt under systemd (2026-11-29T09:19:37Z, log in
   run/build.log) failed: crates.io download SSL connect error (this
   VM's known egress/TLS fault). The crate could not be obtained.
2. The red team's survey gives no evidence that harness_space's
   GraphSheaf supports masked diagonal restriction maps or the
   (L + μI) least-squares solve the protocol specifies; adopting an
   unproven 0.x API against a frozen spec risks silent semantic
   drift.

Post-hoc (steer from the DIG-ELASTIC-RATMAZE lane, landed after the
arms ran): the estate already owns a complete cellular-sheaf
implementation, `ALGOS/sheaf_cohomology.py`, recovered in full from
Hypertimeline (Diogenes monorepo dump, Drive source
1IXSymv7y2AvGiEQfYCYTR_NihE58ge6G, dump lines ~161300–161601; chunk
ids 5e427879…, dc0f527b…, 5b768411…, 97220064…; analysis in
DIG-ELASTIC-RATMAZE.md §4). It was **used as the retained reference
oracle** for the Rust arm (§6) — the use the factory charter
prescribes for a working implementation in another language. It was
not used as the experiment arm itself: the mission mandates Rust
for new experiment code, and the module's one recovered production
use ran with identity restriction maps (the degenerate case the red
team flagged). Its restriction maps are caller-supplied
(`set_restriction(edge, src_map, dst_map)`) — primary-source
confirmation of the red team's structural critique: a sheaf checks
consistency of given translations; it does not discover them.

## 3. Measurements (protocol §9; same hardware, same entity set)

All arms ran as separate processes under systemd on
2026-11-29 (run/arms.log; arm C per the Run logs section).
Candidate set: all 648,091 unordered representation pairs
(no blocking), per protocol §4.

| Arm | Wall (s) | CPU (s) | Peak RSS (KB) | Scored pairs | TP | FP | FN | Precision | Recall | F1 | Task-2 n | Task-2 AUC |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| A — cellular sheaf (μ=1.0, τ_E=0.02) | 1.295 | 0.430 | 10,968 | 648,091 | 557 | 647,534 | 0 | 0.000859 | 1.000000 | **0.001717** | 546 | n/a (no positives) |
| B — graph matching (disagreement d, flag iff d=0) | 0.078 | 0.010 | 4,712 | 648,091 | 557 | 1,138 | 0 | 0.328614 | 1.000000 | **0.494671** | 546 | n/a (no positives) |
| B+ — sensitivity (Task 2 only, score = |asserted − structural|) | 0.003 | 0.000 | 4,616 | 648,091 | — | — | — | — | — | — | 546 | n/a (no positives) |
| C — vector retrieval (cos ≥ 0.999), covered subset only | 7.283 | 3.320 | 681,744 | 233,586 | 341 | 24 | 0 | 0.934247 | 1.000000 | **0.966006** | 337 | n/a (no positives) |

Arm A diagnostics: CG total iterations 37 across 37 coordinates,
max relative residual 6.606e-11 (the complete-graph Laplacian has
two distinct eigenvalues, so CG converges in ≤2 iterations per
coordinate — expected, not a shortcut). Total sheaf energy over all
pairs = 1.0760, i.e. mean per-pair energy 1.66e-6, four orders of
magnitude below the frozen τ_E = 0.02: **the sheaf solve flagged
every one of the 648,091 pairs as SAME.** Mechanism (measured, not
speculated): on the complete candidate graph each vertex has degree
≈1,138 against μ = 1.0, so the least-squares section shrinks every
stalk toward the global mean by a factor ≈ μ/(deg+μ) ≈ 1/1139;
pairwise energies shrink by ≈1/1139². The frozen threshold,
specified before any data was seen, sits far above the smoothed
energy scale. Per protocol discipline the threshold was not tuned
post-hoc; the arm is reported as specified.

Arm B diagnostics: flags 1,695 pairs (557 TP + 1,138 FP). Recall is
perfect — every true pair agrees on all five shared fields — but
1,138 non-pairs also agree on every field present at both ends
(fields absent at both ends cannot disagree under the frozen rule).

Cost ratios (A vs B): wall 16.6×, CPU 43×, peak RSS 2.3×.

Arm C ran only on its covered subset (protocol §8; §7): 684 of
1,139 representations have a flagship-model vector for their source
file. On that subset the rescoring is: **A F1 = 0.002915**
(TP 341, FP 233,245 — still flags everything), **B F1 = 0.499634**
(TP 341, FP 683), **C F1 = 0.966006**. Vector retrieval is the
strongest arm by a wide margin wherever embeddings exist. Arm C's
own costs are dominated by loading its extract (688 MB of hex):
peak RSS 681,744 KB is 62× arm A's — recorded as measured; the
criterion-1 cost prong binds the sheaf arm's cost against the
baseline's, and against C the sheaf passes cost (0.18× wall) while
failing F1 by 0.963; against B it fails both prongs.

## 4. Task 2 ground truth: zero known inconsistencies

The frozen CONFLICT rule (protocol §1) found **0 conflicting pairs
of 546 defined** (11 of 557 pairs undefined — in each, the
conversation representation carries no structural count).
Cross-checks on E1:

- `messages` (asserted) is present on exactly the 557
  document/chatgpt reps; structural counts are present on 570
  conversation reps; no rep carries both.
- Doc-asserted vs paired Claude-conversation structural count:
  256 comparable entities, 0 mismatches. The 546 defined pairs under
  the frozen rule: 0 mismatches. From every E1-based angle, the
  resolved stratum is perfectly consistent on the one field where
  two views independently assert a checkable quantity.

Consequence: Task 2 has no positive instances, AUC is undefined for
every arm (reported NaN by the harness), and kill criterion 3
cannot be evaluated on this ground truth. The pre-protocol
reconnaissance estimate of ~290 conflicts is not reproduced; it
attached structural counts through a provider-filtered conversation
id rather than the frozen per-node rule (exact failure mechanism
UNKNOWN; the frozen labels govern). Whether the unresolved stratum
contains inconsistencies this test cannot see is exactly the hard
tail protocol §2(c) excludes — the claim is bounded accordingly.

## 5. Verdicts per kill criterion (protocol §10, applied exactly)

1. **"Sheaf fails to beat the better baseline by ≥5 F1 at ≤2×
   computational cost → H1 DEAD."** F1(A) = 0.001717 vs F1(B) =
   0.494671: A trails the better full-set baseline by 0.493 F1.
   Cost: 16.6× wall / 43× CPU vs the ≤2× bound. Both prongs fail.
   **H1 DEAD — DISPROVEN.** Subset application (protocol §8): C is
   the better baseline on its covered subset (F1 0.966006 vs B's
   0.499634 there); on that subset A scores F1 0.002915, trailing C
   by 0.963 — criterion 1 fails there too, on the F1 prong. The
   verdict is identical under both applications.
2. **"Restriction maps cannot be fully specified without consulting
   ground-truth labels → VOID."** The maps were specified in the
   frozen protocol (§3 field projections = §5 restriction maps;
   sha256 dca37ccb…, frozen 2026-11-29T09:08:37Z) before the harness
   existed and before any label was computed by any arm; inputs are
   metadata fields only, labels are a function of file bytes
   (protocol §1 independence argument). **NOT VOID — compliance
   PROVEN.**
3. **"Per-edge sheaf energy fails to localize known inconsistencies
   better than baseline pair scores (AUC) → the H¹ selling point is
   DEAD, reported separately."** There are no known inconsistencies
   in the frozen ground truth (§4): AUC is undefined for all arms.
   The selling point is therefore **neither proven nor disproven —
   UNKNOWN / NOT EVALUABLE on this ground truth**, reported
   separately from the criterion-1 verdict as instructed. (The B+
   sensitivity arm is likewise unevaluable: its score is constant 0
   on all 546 defined pairs because no pair conflicts.)

## 6. Implementation verification (oracle differential check)

The Rust arm's sheaf mathematics was verified against the estate's
recovered `ALGOS/sheaf_cohomology.py` (independent implementation,
different author and era) on a 12-representation complete subgraph
(66 edges), using selection-matrix restriction maps built from the
protocol's presence masks:

- Estate module's `global_inconsistency()` of the Rust solved
  section vs Σ Rust per-edge energies: abs diff 6.7e-16.
- Per-edge energies via the module's `consistency_residual()`:
  max abs diff 0.0.
- Independent dense numpy solve of (δᵀδ + μI)x = μa from the
  module's own coboundary operator vs Rust CG: max |Δx| = 2.0e-14,
  max |ΔE| = 1.4e-16.
- Verdict: **AGREE** (script: oracle/oracle_check.py; Rust dump:
  run/oracle_rust.tsv). The module also passes its own bundled demo
  (consistency/localization assertions) as recovered.
- Equivalence of the oracle-mode solve copy to arm A proper: the
  K=1139 oracle run reproduces arm A's RESULT line exactly (same
  TP/FP/FN/F1, CG iterations 37, max residual 6.606e-11;
  run/oracle_rust_full.tsv).

## 7. Arm C and coverage (protocol §8)

E3 v4 (keymap-driven, all joins index probes; EXPLAIN recorded)
produced chunk vectors for **343 of the 560 entity sources**;
**684 of 1,139 representations (60.0%) are covered**, spanning
233,586 covered pairs with 341 SAME pairs among them. The extract
holds 41,977 complete chunk vectors, all 2048-dim float32 (16,384
hex chars); a representation's vector is the mean over its source
file's chunk vectors (harness `load_vecs`), per protocol §8.

Arm C result (covered subset): wall 7.283 s, CPU 3.320 s, peak RSS
681,744 KB, TP 341, FP 24, FN 0, precision 0.934247, recall
1.000000, **F1 0.966006**, Task-2 n = 337, AUC undefined (no
conflicting pairs in the subset either). A/B rescoring on the
identical subset (harness `csub` mode): A F1 0.002915, B F1
0.499634 (§3). The pre-protocol reconnaissance estimate of arm C
coverage ("4 of 582 sources") was wrong — it came from the same
reconnaissance batch as the superseded 290-conflict figure; the
extract itself is the coverage evidence: 343 sources. (Corroborated
independently: a long-running reconnaissance query that completed
during the run counts 318,031 chunks across the 560 entity sources
and 70,361 direct flagship-model embedding rows among them.)

Extract integrity: the E3 v4 output stream was cut by a disk-quota
wall (EDQUOT, os error 122) at 2026-11-29T10:50:47Z after ~48 min;
the systemd unit reported success because the pipeline's exit code
came from `tee`. The file holds 41,977 complete lines plus 4
partial tail lines (hex lengths 1255 / 4091 / 4091 / 16379, two
each under vec_keys 353 and 433). Good-prefix sha256:
049e5eb9f893472c6d971553ddae1addd28f40d517196f5c7bbe37edef76cd01.
The harness loader was hardened to skip malformed lines (exactly
equivalent to trimming the 4 partials; the run log shows precisely
those 4 skips). No complete vector was altered.

## 8. Deviations and incidents (protocol §11)

1. E3 extraction took three attempts, all recorded: v1 joined
   embeddings on the map's model spelling ('nemotron-3.5-embed-1b')
   while the embeddings table spells the same model
   'nvidia/nemotron-3.5-embed-1b' — 0 rows (an estate data
   inconsistency of exactly the class A07 recorded). v2 fixed the
   spelling; its plan scanned the full embeddings table (~8 GB of
   blobs) and was killed after >11 min. v3 forced join order with
   CROSS JOIN but re-derived the source set by scanning
   graph_nodes; it was I/O-starved by cross-lane contention
   (multiple other lanes' sqlite processes in D-state for 45–54
   min) and killed. v4 drives all joins from a 560-row keymap of
   the entity sources built from E1b primary-key lookups — every
   join an index probe. (Two intermediate v4 runs failed on a
   sqlite3 CLI .import separator bug — keymap k column imported as
   NULL; caught by an in-script COUNT(k) check before any query
   output was used; fixed by generating INSERT statements.)
2. E1's first foreground attempt lost its output to this VM's
   fresh-file EPERM fault after the 303 s query completed; the
   systemd re-run succeeded (275 s). No data was affected (the DB
   is read-only throughout).
3. Evaluation-only harness modes (`labels`, `oracle`, `csub`) were
   added around the frozen arms for label statistics, oracle
   validation, and protocol §8 subset rescoring. Arm definitions
   (a/b/bplus/c code paths, constants μ=1.0, τ_E=0.02, CG tol
   1e-10, cos τ=0.999) are exactly as frozen in the protocol.
4. harness_space fetch failure (TLS) — §2.
5. E3 v4's output was truncated by the disk-quota wall at
   2026-11-29T10:50:47Z (§7) and its systemd unit masked the
   failure (pipeline exit code from `tee`). The 4 partial tail
   lines were identified by a length census, the good prefix was
   hashed, and the harness loader was hardened to skip malformed
   lines rather than regenerate the 48-minute extract. During
   quota triage the harness `target/` directory (672 KB) was
   deleted and the VM rebooted (~10:55:53Z) mid-rebuild; the
   binary was rebuilt under systemd (build6, 2026-11-29T10:57:02Z)
   before arms C/csub ran. Arms A/B/B+ and both oracle runs were
   completed before the incident and are unaffected.

## Run logs

- Extracts: ~/workspace/polymath-factory/sheaf-h1/extract/
  (e1_representations.sql/.tsv/.explain.txt/.time.txt,
  e3_vectors.sql + e3_vectors_v4.sql, e3_vectors.tsv/.explain.txt,
  e1b_node_source.tsv, keymap.tsv)
- Harness: ~/workspace/polymath-factory/sheaf-h1/harness/
  (Cargo.toml, src/main.rs)
- Arms log (labels/b/bplus/a/oracle):
  ~/workspace/polymath-factory/sheaf-h1/run/arms.log
- Arm C + csub output: systemd journal of unit sheaf-h1-armc
  (`journalctl -u sheaf-h1-armc.service`), run 2026-11-29T10:58:45Z;
  runner: run/arm-c.sh
- Build log (incl. harness_space fetch failure):
  ~/workspace/polymath-factory/sheaf-h1/run/build.log
- Extract logs: run/extract-systemd.log, run/e3.log, run/e3b.log
- Oracle: oracle/sheaf_cohomology.py (recovered, with provenance in
  oracle/sheaf_chunks_raw.txt), oracle/oracle_check.py,
  run/oracle_rust.tsv, run/oracle_rust_full.tsv
