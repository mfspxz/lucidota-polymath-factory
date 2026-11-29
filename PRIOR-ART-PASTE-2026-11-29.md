# Prior-art paste — operator, 2026-11-29 (verbatim)

"It absolutely exists. Parts of it go back nearly 50 years. And there are several remarkably close implementations."

## 1. Closest theoretical predecessors

| Research | Year | Overlap |
|---|---|---|
| Truth Maintenance Systems — Jon Doyle | 1979 | Dependency-driven belief correction and invalidation |
| Assumption-Based TMS — Johan de Kleer | 1986 | Multiple incompatible belief contexts maintained simultaneously |
| Multi-Context Systems | 1995 | Independent reasoning contexts connected by bridge rules |
| Distributed First-Order Logic | 2015 preprint | Heterogeneous local theories connected by explicit inference mappings |
| Opinion Dynamics on Discourse Sheaves | 2021 | Local opinions, communication mappings and disagreement dynamics |
| Semantic Units | 2024 | Knowledge graphs containing distinct contextual assertions |

De Kleer's ATMS explicitly maintains incompatible information and explores multiple potential solutions simultaneously without constantly retracting beliefs — a substantial portion of the sloppy-graph idea, published in 1986.

## 2. Donto (donto.org)

May 2026 systems paper: evidence-first, paraconsistent graph store, reported 39.3M statements. Rust and PostgreSQL. Contradictory assertions retained rather than overwritten. Evidence-bound claims. Bitemporal history. Policy-controlled reasoning. Predicate alignment across heterogeneous domains. Lean 4 formal verification layer. Positioned as an epistemic operating system for agents. Performance/deployment claims author-reported, not independently reproduced.
Links: donto.org · donto.org/reports/donto-paper-2026-05-28 · donto.org/docs · donto.org/reports/donto-epistemic-os-2026-06-10

## 3. Managed Multi-Context Systems

IJCAI 2011 (ijcai.org/proceedings/2011/138): independent knowledge contexts, bridge rules, management functions able to add/delete/revise knowledge. Subsequent research on competing repairs and selection policies: inconsistency management policy language (CEUR Vol-738, Eiter et al. 2011); preference-based inconsistency management (JAIR 2017, doi 10.1613/JAIR.5416); MCS-IE inconsistency explainer (TU Wien).

## 4. Bigraphical Reactive Systems (Milner, 2001)

Place graph (nested containment/locality) + link graph (connectivity independent of containment); reaction rules restructure dynamically; Bigraphs with Sharing supports overlapping regions. UCAM-CL-TR-614. Relevant to fractal Cute City, portable organelles, computational capsules.

## 5. Code

OpenCog AtomSpace (hierarchical hypergraphs, copy-on-write overlays, executable graph structures) · MIT Propagators (cells accumulating/merging partial information) · Propagators Chirho (Rust propagators with truth maintenance) · Differential Dataflow (incremental recursive parallel computation in Rust) · TerminusDB (branchable KG, immutable history, diffs/merges) · Automerge (Rust CRDT, concurrent conflicting values preserved) · AtomSpace COG (networked distributed AtomSpaces).

## 6. Belnap–Dunn four-valued logic (1977)

Information ordering: accumulating evidence can produce contradiction rather than forcing a single truth value; distinguishes missing evidence from conflicting evidence without contradictions invalidating the whole system. Public verdict can remain ternary while the underlying evidence state preserves all four possibilities.

## Closest matches, ranked (operator's table)

1. Donto ↔ Lucidota/Mneme · 2. Managed MCS ↔ Wreck · 3. Propagator Networks ↔ WAK/Graphapp · 4. Bigraphical Reactive Systems ↔ Fractal Cute City · 5. OpenCog AtomSpace ↔ Organeyes/graph capsules · 6. Differential Dataflow ↔ incremental graph execution.

Operator's closing: the individual ideas are overwhelmingly established prior art; the exact combination (portable computational capsules, governed epistemic merges, sheaf compatibility, deterministic execution, externally verifiable receipts) remains an open comparison question. Literature and repository findings, not yet source-code audits.
