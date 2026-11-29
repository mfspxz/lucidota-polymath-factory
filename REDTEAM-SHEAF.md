# RED TEAM — Sheaves / Structure-Mapping / "Structural Associative Memory"

Target: `~/workspace/SHEAF-STRUCTURAL-MEMORY-PASTE-2026-11-29.md` (external review pasted by Zack, 2026-11-29).
Mandate: be brutal and specific. Zack has been burned by sophisticated-sounding, unfalsifiable programmes before.

**Operator structure (binding): the proposal is THREE separate hypotheses, never one bundled claim.**

- **H1 — SHEAVES** improve consistency across local knowledge representations.
- **H2 — STRUCTURAL ANALOGY** improves discovery of transferable patterns across unrelated domains.
- **H3 — HIERARCHICAL GRAPHS** improve computational efficiency through abstraction.

One can fail while the others succeed. Verdicts are kept separate end to end. The paste's umbrella term "structural associative memory" inherits the *worst* of the three verdicts until each survives its own experiment — it is not a fourth, free claim.

Graph rewriting, the paste's fourth mechanism, gets its own verdict in §6 but is not one of the three hypotheses; in the paste it serves H2's "apply and test" step.

---

## 1. Fact-check: the paste's load-bearing claims

### 1.1 Karpathy USACiv — numbers PROVEN as reported, relevance DISPROVEN

| Paste claim | Verdict | Evidence |
|---|---|---|
| Project is USACiv, karpathy.ai/usaciv | PROVEN | Site live; title "usaciv — the United States as a strategy game" (fetched 2026-11-29) |
| Published November 26 | PROVEN | Karpathy shared it Nov 26, 2026; multiple independent outlets date the post Nov 26 (FourWeekMBA, mlllm.io, atlasnote.ai 2026-11-27 daily) |
| 31 public datasets | PROVEN (as reported) | "31 data sources" per Karpathy's own post, relayed identically by htx.com, aistify.com, FourWeekMBA, mlllm.io. Sources: Census, BEA, BLS, EIA, NOAA, USGS, DoD, NPS, FAA, FEMA, CDC |
| 25 km hexagonal grid | PROVEN | Same sources, unanimous |
| 19 analytical lenses | PROVEN | "19 lenses / 19 data perspectives" in all reports |
| 524 metropolitan areas | PROVEN | "City View for 524 metro areas" in all reports |

Caveats that matter:

1. **Every number originates from Karpathy's own post.** No outlet independently audited the source catalog. Karpathy himself notes Claude "skipped a few states and territories." The figures are consistent, not verified.
2. **USACiv is evidence for the opposite architecture.** Its entire method is forcing 31 heterogeneous datasets onto *one common representation* (a shared hex grid, common keys, game-yield semantics). The paste's opening paragraph praises sheaves precisely for *not* requiring local systems "to become the same system." USACiv is an existence proof for ETL with a good join key. It supports none of H1/H2/H3. The paste uses it fairly as a foil ("You're contemplating something more abstract"), but a reader should be clear: the only demonstrated capability anywhere in this paste is Karpathy's, and it is the rival approach.

### 1.2 Gentner SME and MAC/FAC — real, correctly named, correctly described in outline

- **Structure-mapping theory**: Gentner (1983), *Cognitive Science* 7:155–170. Analogy = mapping between structured relational representations, governed by **systematicity**: deep, higher-order relational structure counts; surface attribute matches are discounted. Hold this definition — §5 uses it against the paste's own analogy table.
- **SME (Structure-Mapping Engine)**: Falkenhainer, Forbus & Gentner (1989), *Artificial Intelligence* 41:1–63. Takes **two** structured descriptions (predicate-calculus statements over an ontology), computes up to three mappings: entity/statement correspondences, a numerical **structural evaluation score**, and **candidate inferences** (projections from base to target). Greedy merge, polynomial time (Forbus et al. 2017, SME v4 complexity supplement, QRG).
- **MAC/FAC** ("Many Are Called / Few Are Chosen"): Forbus, Gentner & Law (1995). Two-stage retrieval over a case library. **MAC stage: a dot product over content vectors — vectors of predicate-frequency counts.** FAC stage: SME re-ranks the survivors. Read that again: the retrieval half of the canonical "structural" memory system *is vector retrieval*, over hand-built predicate histograms. The paste's framing — "structural associative memory, *rather than merely* semantic associative memory" — is a false dichotomy. The reference implementation of the idea is a vector retriever with a structural re-ranker bolted on. That is not a criticism of MAC/FAC; it is a criticism of the paste's rhetoric.
- **What SME does not do**: it does not extract structure from raw data, text, or graphs. Inputs must already be encoded as structured descriptions in a shared predicate vocabulary. Every published validation is cognitive-psychology modeling (human reminding patterns, dozens of curated examples — solar system ↔ atom, heat ↔ water flow). There is no engineering benchmark, no precision/recall on any real corpus, anywhere, in 40 years of literature.
- **Implementations / maintenance**: SME v4 source + corpus is downloadable from Northwestern's QRG (qrg.northwestern.edu/software/sme4) — **Common Lisp**, expects Allegro CL or another CL implementation. Case Mapper (QRG's GUI wrapping SME + MAC/FAC) is in beta; its installer page was refreshed 10/26/2026, so "maintained" is defensible in the weakest sense: a research group still ships it. A GitHub mirror of SME4 exists (slburson/SME4, 5 stars). Licensing on the original distribution: research/educational use, redistribution requires notifying the authors. **No Rust implementation exists. No maintained implementation in any production language exists.** Harvesting SME means porting a Lisp research codebase or reimplementing the published algorithm.

### 1.3 "Sheaf" — the real mathematical object vs the paste's usage

The real object (cellular sheaves, the computable fragment of sheaf theory):

- A **base space**: here, a graph or cell complex whose vertices/edges are the "local pieces."
- A **stalk** on each vertex and edge: a vector space (or set) of local data.
- A **restriction map** for each vertex–edge incidence: a linear map translating a vertex's local data into the edge's terms.
- A **global section**: an assignment of data to all vertices that is *consistent* — restriction maps agree on every edge.
- **H⁰** = the space of consistent global assignments. **H¹** = the obstruction space: a computable certificate that no consistent global assignment exists, and where the inconsistency lives. The **sheaf Laplacian** (Hansen & Ghrist, "Toward a Spectral Theory of Cellular Sheaves," 2019; arXiv 1808.01513) turns consistency into spectral linear algebra; Robinson's applied-sheaf programme and the persistent-sheaf-Laplacian literature (Wei & Wei, *Foundations of Data Science* 7(2), 2025) confirm this is live, rigorous mathematics with data-fusion applications.

**Verdict on the paste's usage: vocabulary-level, not yet the object.** The paste says sheaves "establish compatibility between local representations." Directionally true. But it never names a base space, a stalk, or a single restriction map — and that omission is not a detail. **The restriction maps are the entire content of a sheaf.** A restriction map *is* a cross-representation translation, written by hand, in advance. A sheaf can *check* whether a set of given translations is mutually consistent (and localize the failure, which is genuinely valuable). It cannot *discover* the translations. The paste half-concedes this ("Sheaves alone don't discover analogies") and then keeps the word "sheaf" in the headline anyway. Until someone writes down stalks and restriction maps for two actual estate representations, every use of "sheaf" in this programme is a metaphor wearing the word.

Note also: this is the **second sheaf paste in two days**. `~/workspace/DISCOURSE-SHEAVES-2026-11-28.md` (2026-11-28) already proposed discourse sheaves for the estate, named candidate Rust projects ("Sheaf Coherence RS," "Sheaf Cohomology"), and was filed with its own header: "candidate mathematics, UNVERIFIED… Investigation dispatched." That investigation's verdict is not in evidence. Two pastes converging on sheaves is a pattern about the pastes' sources, not about the mathematics.

### 1.4 Smaller claims

- "Nested graphs: represent systems within systems" — true and trivial; hierarchical/quotient graphs are undergraduate material and production tooling (see H3).
- "Graph rewriting: apply and test transferable transformations" — graph rewriting is real (DPO/SPO algebraic graph transformation; §6), but in the paste's pipeline it runs *after* a mapping exists. It presupposes the output of the unsolved step.
- The recurring pattern "Resource scarcity → competition → bottleneck → cascading failure → adaptation" — a 5-node labeled path. See §5.2 for why finding it proves nothing as specified.

---

## 2. H1 — Sheaves improve consistency across local knowledge representations

### 2.1 What would have to be true

You must supply: (a) a set of local representations of *overlapping* facts; (b) a base graph whose edges are overlaps; (c) stalks (what data lives at each representation); (d) restriction maps (how representation A's data translates into the shared terms of overlap AB). Then H⁰/H¹ and the sheaf Laplacian give you: a consistency verdict, a localization of inconsistency to specific edges, and a nearest consistent reconciliation (projection onto ker L). Items (a) and (b) exist in this estate. Items (c) and (d) are design work nobody has done, and (d) is where all the difficulty — and all the cheating risk — lives.

### 2.2 Implementation reality

- **Python**: PySheaf (real, from the applied-sheaf community) — the fastest route to a spike.
- **Rust**: thin. `harness_space` (docs.rs) implements `GraphSheaf` — cellular sheaves over undirected graphs with an actual `glue()` — a real starting point, small and unproven. `cova` claims sheaf theory + homology (AGPL-3.0 — license is a real constraint for estate code; small, young). `uor-foundation` advertises "sheaf cohomology" amid fringe ontology packaging; treat as unvetted. Nothing in Rust computes sheaf cohomology at knowledge-graph scale in production anywhere we could find.
- **Estate**: zero sheaf code. The Nov 28 discourse-sheaf paste's named Rust candidates remain UNVERIFIED.
- The core computation (assemble coboundary matrix δ, compute ker δᵀδ, localize energy per edge) is plain sparse linear algebra — buildable in Rust in days *once the sheaf is specified*. The specification is the project; the linear algebra is not.

### 2.3 The experiment (smallest that can kill or support H1)

**Data**: estate representations with *verified* ground truth about agreement — this estate unusually has some. A01/A07 reconciliation established 547 duplicate (source_id, type) groups and 16,621 extra nodes in the knowledge graph (78,817 verified nodes), i.e., known cases where local representations of the same entity agree or conflict. Build three overlapping local views (e.g., Mneme KG view, Organeyes view, Drive-index view) over a bounded entity set (≤5,000 entities) where reconciliation ground truth exists.

**Method under test**: cellular sheaf over the overlap graph; restriction maps specified by a *written protocol fixed before seeing outcome labels* (e.g., maps = field-level projections onto shared attributes). Outputs: per-edge inconsistency energy (sheaf Laplacian), global consistency verdict, nearest-consistent reconciliation.

**Baselines (both, identical conditions — same data, same hardware budget, same task)**:
- *Ordinary graph matching*: entity-resolution matching on the overlap graph (attribute agreement scoring, thresholded).
- *Vector retrieval*: embedding similarity over entity descriptions (the estate's existing embedding pipeline), thresholded.

**Task**: detect and localize the known-inconsistent representation pairs.

**Metrics (all four, all arms)**: accuracy (precision/recall/F1 against verified reconciliation ground truth), latency (wall, per full run), memory (peak RSS), computational cost (CPU-seconds; report alongside wall under the box's 1.5 shared CPU).

**Kill criteria (stated in advance)**:
1. Sheaf arm fails to beat the *better* baseline by ≥5 F1 points at ≤2× the baseline's computational cost → **H1 dead** for this estate. (Consistency machinery that costs more and detects no better than attribute matching is a vocabulary, not a capability.)
2. **Circularity kill**: if the restriction maps cannot be fully specified without consulting the ground-truth reconciliation labels, the experiment is void and H1 is recorded as *untestable as posed* — the sheaf would be encoding the answer, not computing it.
3. If per-edge sheaf energy does not localize known inconsistencies better than baseline per-pair scores (AUC comparison), the specific selling point of sheaves (H¹ localization) is dead even if global detection ties.

**What it takes to complete this design**: (i) the bounded three-view extract with ground-truth labels joined — days of data work, all in-estate; (ii) the restriction-map protocol document, written and frozen before any run; (iii) a spike implementation — PySheaf for the spike, `harness_space` or hand-rolled sparse δ in Rust for the recorded run; (iv) pre-registration of the margins above. Nothing here needs new mathematics.

### 2.4 H1 verdict

**REAL-BUT-IMMATURE.** The mathematics is real, computable, and — uniquely among the three hypotheses — aimed at a problem this estate provably has (multi-view inconsistency with ground truth to test against). The paste's use of the word is metaphorical *today*, and the entire risk sits in restriction-map specification, which the paste does not mention. H1 is the only hypothesis of the three with a cheap, decisive, in-estate experiment. It should be run first, and it should be expected to possibly die.

---

## 3. H2 — Structural analogy improves discovery of transferable patterns across unrelated domains

### 3.1 What would have to be true

Three sub-claims, all load-bearing: (a) domains can be encoded into structured relational descriptions *without* the encoder smuggling in the analogy; (b) a structural matcher finds correspondences between encodings of genuinely unrelated domains that cheaper methods miss; (c) the correspondences support *transfer* — candidate inferences that check out in the target domain. The paste asserts the conclusion of all three and evidences none.

### 3.2 Implementation reality

- **SME**: Lisp research code (§1.2). Porting the greedy-merge matcher to Rust from the 1989 paper + v4 complexity supplement is feasible (the algorithm is published in detail) — estimate weeks, not days, including the structural-evaluation scoring. Nobody has done it.
- **The encoding bottleneck is unsolved and is the real project.** SME descriptions in the literature are hand-authored, tens to low hundreds of statements. The Mneme knowledge graph has ~78,817 nodes / ~119k verified edges with a *code-and-inventory* type system (documents, functions, messages — per the Nov 27 audit it is an inventory/code graph, not a life graph). Turning any slice of it into SME descriptions requires a predicate vocabulary and an extraction mapping. If a human writes the vocabulary by looking at both domains, the human found the analogy. If an LLM encodes each domain, the LLM's encoding choices determine what SME can find, and SME becomes a scorer of the LLM's homework. This is not a surmountable-by-enthusiasm problem; it is the reason analogical retrieval has been a cognitive-science topic for 40 years and an engineering topic for zero years.
- **MAC/FAC's own literature undercuts the pitch**: the model's central psychological finding is that human retrieval is dominated by surface similarity and structural remindings are *rare* — MAC/FAC exists to explain why pure structural retrieval almost never happens. Citing it as the engine of a structural memory product requires engaging with that, and the paste doesn't.
- **Graph matching as the working substitute**: subgraph isomorphism (VF2), graph edit distance approximations, and seeded graph matching are mature, implemented (NetworkX, igraph; petgraph has VF2-class matching in Rust), and honest about what they compute. Any H2 experiment will, in practice, be run with these — which collapses H2's claim to "systematicity-weighted graph matching beats plain graph matching and vector retrieval at cross-domain pattern discovery," a narrower and actually testable claim. The report recommends restating H2 that way before spending anything.

### 3.3 The experiment (smallest that can kill or support H2)

**Planted-analogy benchmark (decisive, cheap, do this first).** Generate two synthetic graphs from *different* surface vocabularies (domain A labels: reservoir/flow/valve…; domain B labels: budget/queue/server…) into which the *same* relational structure — including at least one higher-order relation (a causal chain whose links are themselves relations, per systematicity) — is planted with renamed labels and surface noise (extra nodes/edges, attribute decoys designed to bait vector retrieval). Ground truth = the planted correspondence. Repeat over ≥30 seeds.

**Arms (identical conditions)**:
- *Structural*: SME-style matching (Rust port of greedy merge, or systematicity-weighted graph matching — the substitution must be declared in the pre-registration).
- *Ordinary graph matching*: VF2 / GED-approximation on the same labeled graphs.
- *Vector retrieval*: embed node/pattern descriptions (existing estate embeddings), match by cosine, no structural re-ranking. (Also run MAC/FAC-style vector+structural as a fourth arm if cheap — it is the literature's actual proposal.)

**Task**: recover the planted cross-domain correspondence.

**Metrics (all four, all arms)**: accuracy (correspondence precision/recall; recall@k for retrieval arms), latency, memory (peak RSS), computational cost (CPU-seconds).

**Real-data arm (only if the synthetic arm survives)**: Mneme KG slice vs one foreign-domain graph with independent structure (e.g., a power-grid cascade graph — IEEE/ ACTIVSg synthetic feeders publishable as graphs), labels assigned by a *fixed, domain-independent protocol* (predicate vocabulary frozen in advance, applied by script to each domain separately; no step may look at both domains at once). Discovered mappings adjudicated blind against **label-permuted null mappings** — the estate's own doctrine (POLYMATH Six Rules: null models as the gate; the discovery programme already watched a temporal-holdout claim die at p=1.0 and an "operator cluster" turn out to be a platform string).

**Kill criteria (stated in advance)**:
1. On planted analogies, the structural arm fails to beat vector retrieval's recall@k by ≥10 points at ≤10× cost → **H2 dead** as an engineering claim (whatever it is as psychology).
2. On planted analogies, the structural arm fails to beat ordinary graph matching at all → the "analogy" framing is dead even if matching works; what remains is graph matching, which the estate can buy off the shelf.
3. **Null-model kill (real-data arm)**: if label-permuted controls score within noise of the true labeling, the method is measuring graph size/density/degree distribution, not structure → **H2 dead**, and every "discovered analogy" produced without this control is retroactively suspect.
4. **Encoder kill**: if no encoding protocol can be written that doesn't require joint inspection of both domains, H2 is untestable as posed and must be recorded as such — the discovery is happening in the encoder, not the matcher.

**What it takes to complete this design**: (i) the synthetic planted-analogy generator + pre-registered pattern (higher-order, not a 5-node path — see §5.2); (ii) a declared structural matcher (Rust SME port or systematicity-weighted matcher — the port is the largest single work item in this entire report); (iii) the frozen predicate-vocabulary/encoding protocol; (iv) blind adjudication procedure for the real-data arm. Without (ii) and (iii) the design is incomplete and any "discovery" produced is anecdote.

### 3.4 H2 verdict

**REAL-BUT-IMMATURE** as a research programme; **METAPHOR-ONLY as stated in the paste.** The paste's version — draw the table, name the chain, invoke Gentner — contains no encoding protocol, no matcher, no null model, and its one concrete example fails Gentner's own criteria (§5). The underlying machinery exists (in Lisp, at toy scale, validated against human psychology rather than task performance). H2 is the hypothesis most likely to generate impressive, unfalsifiable output and must be gated behind the planted-analogy benchmark before any estate data is touched.

---

## 4. H3 — Hierarchical graphs improve computational efficiency through abstraction

### 4.1 What would have to be true

That running estate workloads on a coarsened/quotient representation (with refinement back to the base graph) beats running them flat, at acceptable accuracy loss. This is the only hypothesis of the three that is *already standard practice somewhere*: multilevel graph partitioning (METIS and descendants), hierarchical routing, and — pointedly — **Louvain community detection itself is a hierarchical coarsening algorithm**. The estate's kernel-bench programme already contains the machinery (Louvain → quotient graph is two lines of the plan away).

### 4.2 Implementation reality

- Mature everywhere: METIS/KaHIP (C), igraph/NetworkX multilevel methods, petgraph for the flat side. Rust-side coarsening is a small amount of code on top of a Louvain implementation the programme already plans to source.
- The catch is **scale**. Hierarchy pays when flat algorithms hurt: ~10⁷+ edges, repeated queries amortizing coarsening cost, or memory-bound flat representations. The estate knowledge graph is ~79k nodes / ~119k verified edges. Flat PageRank on that is a rounding error (the kernel-bench plan budgets roadNet-PA at 1.5M edges as a *warm-up* standard set). At estate scale, coarsening overhead will very plausibly exceed any saving — abstraction is not free; you pay it in construction, in refinement, and in approximation error you must then bound.

### 4.3 The experiment (smallest that can kill or support H3)

**Workload**: a fixed query battery on the Mneme knowledge graph (78,817 nodes): PageRank to fixed tolerance, 1,000 sampled shortest paths, reachability set — the same battery the kernel-bench plan already defines for Wave 4, reused verbatim.

**Arms (identical conditions)**:
- *Hierarchical*: Louvain quotient graph → solve on quotient → refine/prolongate to base graph.
- *Ordinary graph matching baseline (flat exact)*: the same kernels, flat, from the kernel-bench programme (petgraph arm). (For H3, "ordinary graph matching" in the operator's template is read as the ordinary flat-graph method — the non-hierarchical incumbent.)
- *Vector retrieval baseline*: approximate answers from embeddings (ANN neighbours as approximate reachability/clustering answers), the incumbent "cheap approximate" method.

**Metrics (all four, all arms)**: accuracy (error vs flat exact answers: PageRank L1 error, path-length error distribution), latency (including coarsening construction, amortized and unamortized — both reported), memory (peak RSS, including the quotient + mapping tables), computational cost (CPU-seconds).

**Kill criteria (stated in advance)**:
1. Hierarchical arm delivers <2× latency improvement at ≤1% accuracy error on the battery, unamortized → **H3 dead at estate scale** (may remain true at larger scales; the claim as made for Lucidota is what dies).
2. Memory saving <30% vs flat (quotient + maps counted) → the "bounded consumption" selling point is dead.
3. Pre-registered prediction (this red team's, on the record): at 79k nodes, H3 **fails** kill criterion 1. If it passes, that is genuinely informative and worth money. If it fails, nobody is allowed to re-run it at friendlier tolerances and call it a pass.

**What it takes to complete this design**: almost nothing new — the kernel-bench Wave 4 battery, a Louvain implementation, and a quotient/refine wrapper. This experiment is *nearly free* once the kernel programme runs, which is exactly why it should be attached to it rather than stood up as its own programme.

### 4.4 H3 verdict

**REAL-AND-BUILDABLE** — the only one of the three that is — with the explicit rider that "buildable" ≠ "will win." The general claim "abstraction improves efficiency" is false without scale and workload qualifiers; at current estate graph sizes the honest expectation is that H3 loses, and the experiment is worth running precisely because it is cheap and its negative result would be a permanent, citable asset against future hierarchy pitches.

---

## 5. The attack, concentrated

### 5.1 The analogy table proves nothing, and Gentner says so

Roads ↔ water currents ↔ communication channels; buildings ↔ coral colonies ↔ service modules. This is a **noun table**: entity-to-entity rows, chosen by a human who already believed the conclusion. Structure-mapping theory — the paste's own cited authority — explicitly discounts exactly this: mere-appearance / attribute matches are the *lowest* grade of similarity; analogy lives in **relations, and relations between relations** (what carries the water, what constrains the flow, what fails when a channel is cut, and whether those *causal structures* align). The paste's table contains zero relations. Scored by SME, it would rate as superficial similarity — the kind MAC/FAC's literature says dominates human reminding precisely because it is cheap and usually wrong. An analogy table is a hypothesis-generation *prompt for a human*, and presenting it in a table with three aligned columns manufactures an impression of discovered structure from pure layout.

### 5.2 The 5-node chain is a labeling trick

"Resource scarcity → competition → bottleneck → cascading failure → adaptation" will be "found" in any sufficiently large graph in any domain, because (a) a 5-node path motif with permissive labels matches almost everywhere, and (b) the labels are assigned by someone (or some LLM) who knows what they're looking for. The analogy is inserted at annotation time and then "discovered" at query time. The only defences are the ones built into the H2 experiment design: frozen cross-domain-blind labeling protocol, higher-order patterns (paths of bare nodes are not higher-order), planted ground truth, and label-permutation nulls. Any version of this programme that skips those is a machine for generating confident cross-domain stories — sophisticated bullshit with a graph accent, in the exact shape of failures this estate has already paid for (cf. the discovery programme's instrument-class recurrence and its dead temporal holdout).

### 5.3 The sheaf word is doing unearned work

In the paste, "sheaf" functions as a prestige synonym for "compatible local views." The mathematical object earns its prestige from restriction maps and obstruction computation — neither of which appears. Worse, the sheaf framing can *hide* the hard problem: saying "sheaves establish compatibility between local representations" makes it sound as though compatibility is something the framework provides, when in fact the framework *consumes* compatibility definitions (the restriction maps) as input. Every hour budgeted to "the sheaf layer" before the restriction-map protocol exists is an hour spent on the linear algebra that was never the bottleneck.

### 5.4 Where the whole band breaks, in one paragraph

The pipeline as pasted is: nested graphs (easy, exists) → sheaves (checks consistency of translations you must supply) → structure mapping (matches encodings you must supply) → graph rewriting (transforms via mappings you must supply). **Every arrow after the first consumes, as input, the exact artifact the programme claims to produce**: cross-domain correspondences. The discovery step — the only step that would make this more than bookkeeping — is assigned to SME, whose input requirements (hand-encoded structured descriptions in a shared vocabulary) relocate the discovery into an unexamined encoding step performed by a human or an LLM. That is the break. It doesn't make H1 or H3 false; it makes the *composite* claim — "structural associative memory" as a capability — currently unsupported by its own architecture diagram.

### 5.5 Cost honesty

The paste arrives with zero numbers: no scale targets, no latency budgets, no accuracy bars, no comparison to the two incumbent methods (graph matching, vector retrieval) the estate already runs. A research direction that cannot say what it must beat, by how much, at what cost, is not yet a programme. §2–§4 supply those bars; the bars are deliberately set where a real capability would clear them and a vocabulary would not.

---

## 6. Graph rewriting — verdict on the fourth mechanism

**REAL-BUT-IMMATURE (for this use).** Algebraic graph transformation (DPO/SPO, adhesive categories) is rigorous, decades-old mathematics with mature tooling — AGG and GROOVE (Java), ReGraph (Python), Henshin (EMF/Java). In Rust, what exists is a *different* thing wearing a similar name: `egg`/`egglog` do equality saturation over **term** e-graphs (expressions, not arbitrary typed graphs); `term-rewriting-rs` does first-order term rewriting. No mature Rust DPO graph-transformation library was found. More fundamentally: in this proposal, rewriting is the *application* step for mappings produced elsewhere. "Apply and test transferable transformations" is only meaningful once a mapping is trusted, and testing a transformation's effect in a target domain requires a simulator or ground truth in that domain — yet another unbudgeted input. Do not fund rewriting work until H2 produces a mapping worth applying.

---

## 7. What this is not: relation to existing estate work

### 7.1 vs the graph-kernel programme (~/workspace/kernel-bench/PLAN.md)

The kernel programme delivers six concrete kernels (PageRank, Louvain, connected components, cycle detection, topological sort, shortest path) gated on published known answers, across full config sweeps, with estate data in Wave 4. It makes no cross-domain claims and needs none. Overlaps with this proposal: (a) H3's experiment *is* a kernel-programme workload plus a quotient wrapper — attach it there, don't duplicate it; (b) Louvain communities are the obvious coarsening for H3; (c) the kernel programme's discipline (known-answer gates before estate data, ternary verdicts, null outcomes recorded as results) is exactly the discipline §2–§4 import. Nothing in the sheaf/analogy band accelerates, replaces, or is blocked by the kernel programme, except H3 which should be folded into it.

### 7.2 vs Organeyes

Organeyes (in-estate, Rust, ~9,200 lines) is a deterministic organization-mapping system: sourced facts only, four fixed layers (human/technical/jurisdictional/market), exact-match semantics, parse errors never coerced. A grep of its tree finds no sheaf, analogy, or structure-mapping machinery, and its layers are a closed domain schema, not cross-domain representations awaiting gluing. It neither implements nor approximates any of H1–H3. What it *does* provide: (a) one of the local views for the H1 experiment; (b) an epistemic standard the analogy band should be held to — Organeyes asserts only sourced facts and refuses to coerce unknown values; an analogy engine that emits unsourced correspondences with a numerical score would be a step *down* from the estate's existing discipline, and its outputs should be required to carry provenance (which matcher, which encoding protocol version, which null-model result) before anything downstream consumes them.

### 7.3 vs semantic retrieval already in the estate

The estate already runs vector retrieval over ~1.04M embedded chunks. H2's pitch ("rather than merely semantic") must therefore beat a *deployed, measured* incumbent, not a strawman — hence vector retrieval as a mandatory baseline arm in both H1 and H2 designs, on the estate's own embeddings.

---

## 8. Verdict summary (kept separate, per the operator's structure)

| Hypothesis | Verdict | One-line basis |
|---|---|---|
| **H1 — Sheaves improve consistency across local representations** | **REAL-BUT-IMMATURE** | Real, computable mathematics (cellular sheaves, H⁰/H¹, sheaf Laplacian); paste's usage is vocabulary-level until stalks + restriction maps are specified; thin Rust ecosystem; uniquely, this estate has ground truth to test it against. Run the §2.3 experiment first. |
| **H2 — Structural analogy improves discovery of transferable patterns** | **REAL-BUT-IMMATURE as research; METAPHOR-ONLY as stated in the paste** | SME/MAC-FAC are real (Lisp, toy scale, psychology-validated only); the encoding bottleneck relocates the discovery into an unexamined step; the paste's own example fails Gentner's systematicity criterion; MAC is itself vector retrieval. Gate behind the planted-analogy benchmark (§3.3) or do not fund. |
| **H3 — Hierarchical graphs improve efficiency through abstraction** | **REAL-AND-BUILDABLE** | Standard, mature, nearly free to test on kernel-programme infrastructure — with a pre-registered prediction from this red team that it *fails* at current estate scale (~79k nodes). A recorded negative is a valuable outcome. |
| Graph rewriting (supporting mechanism, not a hypothesis) | **REAL-BUT-IMMATURE** | Rigorous math, mature non-Rust tools, Rust has only term-level e-graphs; presupposes H2's output. Fund last, if at all. |
| "Structural associative memory" (umbrella claim) | **METAPHOR-ONLY today** | The paste itself concedes "a research direction, not yet a demonstrated capability." It graduates only when H1 or H2 survives its experiment. |

**Recommended order of operations**: H1 experiment (cheap, decisive, in-estate ground truth) → H3 experiment (nearly free on kernel-programme rails; expect a useful negative) → H2 only via the planted-analogy benchmark, with the Rust SME port treated as the major cost it is, and only if someone first writes the blind encoding protocol. Anything else is building the lasagna from the top layer down.

---

## Sources

- Karpathy USACiv reports: htx.com news (usaciv: 31 sources, 25 km hex, 19 perspectives, 524 metro areas); aistify.com (Nov 26 share, 31 sources, 19 lenses, 524 metro areas, MIT code); fourweekmba.com (Karpathy's post quoted: "31 real data sources… all reconciled onto one 25 km hex grid," "19 lenses," "524 metro areas"); mlllm.io (published Nov 26, 2026; notes non-reproducibility and missing states); atlasnote.ai 2026-11-27 daily. Site fetched directly: karpathy.ai/usaciv (title only; JS app).
- Gentner (1983) structure-mapping theory; Falkenhainer, Forbus & Gentner (1989) SME, *Artificial Intelligence* 41:1–63 (QRG PDF); Forbus, Gentner & Law, MAC/FAC technical report (QRG / archive.org): MAC = content-vector dot product, FAC = SME; Forbus et al., "Building Analogy Systems: Some Lessons Learned" (QRG, ACS 2018): SME greedy merge, polynomial time, candidate inferences; SME v4 + complexity supplement + Case Mapper pages, QRG Northwestern (qrg.northwestern.edu/software) — Lisp source downloadable, Case Mapper installers refreshed 10/26/2026; CMU AI Repository SME listing (research-use license terms).
- Hansen & Ghrist, "Toward a Spectral Theory of Cellular Sheaves" (2019; arXiv 1808.01513) and "Opinion Dynamics on Discourse Sheaves" (arXiv 2005.12798) — via amoeb.ai "The Seams, Part 2" reading guide; Wei & Wei, "Persistent Sheaf Laplacians," *Foundations of Data Science* 7(2), 2025 (par.nsf.gov) — sheaves as data-fusion machinery, cellular sheaves; Widman (2026), sheaf-theoretic consistency measures for multi-agent AI (sheaf.one / Zenodo) — an example of the mathematics applied literally (H⁰/H¹, sheaf Laplacian L = δᵀδ) with reported negatives.
- Rust ecosystem: docs.rs `harness_space` sheaf.rs (GraphSheaf, cellular sheaves on graphs, `glue()`); lib.rs `cova` (sheaf theory claim, AGPL-3.0); crates.io `uor-foundation` (sheaf cohomology claim, unvetted); docs.rs `egg` (e-graph equality saturation — term rewriting); goodgithub term-rewriting survey (egg, egglog, slotted-egraphs, term-rewriting-rs); Arsac et al., adhesive-category graph rewriting in Rocq (CPP 2026, HAL) and Behr & Sobociński on DPO rule algebras (arXiv 1807.00785) for graph-rewriting maturity outside Rust.
- Estate: ~/workspace/SHEAF-STRUCTURAL-MEMORY-PASTE-2026-11-29.md (target); ~/workspace/DISCOURSE-SHEAVES-2026-11-28.md (prior sheaf paste, self-labelled UNVERIFIED); ~/workspace/kernel-bench/PLAN.md (kernel programme, Wave 4 estate battery, dataset ceilings); ~/workspace/organeyes/README.md + src census (9,213 lines, four-layer sourced-fact org graph; no sheaf/analogy code found by grep); hypertimeline figures (78,817 knowledge-graph nodes; 547 duplicate groups / 16,621 extra nodes) from the parent context and PLAN.md §4 reporting.
