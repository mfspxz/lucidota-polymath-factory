# BABEL-VERIFY — prior-art grading for Operation BABEL's "Prior art confirms the direction" section

Mission: BABEL-VERIFY · Date: 2026-11-29 · Standard: PRIOR-ART-VERIFY (PROVEN / NARROWED / DISPROVEN / UNKNOWN, graded on fetched sources, not search snippets alone)
Source under test: `OPERATION-BABEL-PASTE-2026-11-29.md`, section "Prior art confirms the direction" (four citations) + the spec's core equation.

**Scoreboard: 2 PROVEN · 3 NARROWED · 0 DISPROVEN as cited in the paste · 0 UNKNOWN.** One venue error in the operator's source table (CheckList "IJCAI") is DISPROVEN below — the preserved paste itself names no venue for CheckList, so the correction attaches to the table, not the paste.

---

## 1. Metamorphic testing (1998 onward) — **PROVEN**

**Claim in the paste:** "Metamorphic testing (1998 onward): Testing relationships between transformed inputs and their outputs."

**What the fetched source shows.** The origin paper is:

> T. Y. Chen, S. C. Cheung, S. M. Yiu, "Metamorphic Testing: A New Approach for Generating Next Test Cases," Technical Report **HKUST-CS98-01**, Department of Computer Science, Hong Kong University of Science and Technology, **1998** (fetched in full via the arXiv reprint, arXiv:2002.12543; title page carries the HKUST-CS98-01 / 1998 imprint verbatim).

The 1998 report introduces the approach as deriving follow-up test cases from successful ones and checking them against the errors "usually associated" with the program, explicitly for use "in the absence of test oracles." The relational formalization the one-liner points at was codified later by the same school:

- Segura, Fraser, Sánchez, Ruiz-Cortés, "A Survey on Metamorphic Testing," *IEEE Transactions on Software Engineering* 42(9), 2016 — a metamorphic relation (MR) relates a series of inputs and their outputs across multiple executions.
- Chen, Kuo, Liu, Poon, Towey, Tse, Zhou, "Metamorphic Testing: A Review of Challenges and Opportunities," *ACM Computing Surveys* 51(1), 2018, Definition 1: an MR is "a necessary property of f over a sequence of two or more inputs … and their corresponding outputs," expressible as a relation R ⊆ Xⁿ × Yⁿ.

**Grading notes.** The one-line characterization — testing *relationships* between transformed inputs and their outputs rather than checking single outputs against an oracle — is a fair compression of the definition above. Two honest caveats, neither of which moves the grade: (a) the origin is a **technical report**, not a conference/journal paper, and the now-standard term "metamorphic relation" is the later literature's formalization of the 1998 idea; (b) the literature itself acknowledges pre-1998 antecedents for identity-relation checking (Blum, Luby & Rubinfeld 1993; Ammann & Knight's data diversity, 1988) — "1998 onward" is correct for metamorphic testing as a named technique, not for the underlying idea ex nihilo.

---

## 2. CheckList (2020) — **NARROWED** (paper, authors, year, method PROVEN; the source table's venue is DISPROVEN)

**Claim in the paste:** "CheckList (2020): Automated behavioural testing through invariance and directional perturbations." The operator's source table additionally listed the venue as **IJCAI**.

**What the fetched source shows.** The paper, fetched in full from the ACL Anthology:

> Marco Tulio Ribeiro, Tongshuang Wu, Carlos Guestrin, Sameer Singh, "Beyond Accuracy: Behavioral Testing of NLP Models with CheckList," **Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics (ACL 2020)**, pages 4902–4912, July 5–10, 2020. (ACL 2020 Best Paper Award.)

The venue is **ACL 2020, not IJCAI** — the source table's "IJCAI" is **DISPROVEN** by the paper's own proceedings imprint.

The method characterization is exact. §2.2 of the paper defines three test types — Minimum Functionality Tests (MFT), **Invariance tests (INV)**: "label-preserving perturbations to inputs [where we] expect the model prediction to remain the same," and **Directional Expectation tests (DIR)**: perturbations where "the label is expected to change in a certain way." "Behavioural testing through invariance and directional perturbations" is a fair one-liner, with one narrowing: it omits the third leg (MFTs) and the capability×test-type matrix that is the paper's organizing device. One connective fact worth more to BABEL than the citation itself: CheckList §2.2 states INV and DIR are "inspired by software metamorphic tests (Segura et al., 2016)" — citation 2 in the paste is a direct descendant of citation 1, so BABEL's lineage is a chain, not a list.

---

## 3. GraphDO (ACL 2025) — **PROVEN**, narrowed on what the name denotes

**Claim in the paste:** "GraphDO (ACL 2025): Directly demonstrates that graph description order affects LLM reasoning performance."

**What the fetched source shows.** The paper exists and was fetched in full from the ACL Anthology:

> Yuyao Ge, Shenghua Liu, Baolong Bi, Yiwei Wang, Lingrui Mei, Wenjie Feng, Lizhe Chen, Xueqi Cheng, "Can Graph Descriptive Order Affect Solving Graph Problems with LLMs?", **Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 6404–6420**, July 27 – August 1, 2025.

The narrowing: **"GraphDO" is not the paper's title.** The paper introduces it as the name of its artifact — "We introduced the GraphDO (Graph Description with Order), a novel dataset consisting of a set of graphs, corresponding prompts, and predefined description orders" — and the first author's project page likewise brands the work "GraphDO." Citing "GraphDO (ACL 2025)" is therefore legitimate shorthand for a real ACL 2025 paper, provided it is understood as the dataset/framework name, not a title.

The demonstration claim is PROVEN from the paper's own text. Abstract: "we present the first comprehensive analysis of how the order of graph descriptions impacts LLM performance," evaluating four description orders across six graph problems on six mainstream LLMs; finding (1): "ordered graph descriptions significantly improve LLMs' comprehension of graph structures." Contributions: "We are the first to demonstrate that the order of graph descriptions significantly affects the graph reasoning performance of LLMs." Headline figure (Figure 1): cycle detection accuracy 64.50% under random edge order vs 72.71% under BFS order; the abstract reports BFS order achieving "an average accuracy improvement of 12.73%" over random order on that task. This is exactly the phenomenon BABEL's serialization-shuffle and node-relocation rows propose to test continuously.

---

## 4. Permutation equivariance — **NARROWED** ("requirement" is the field's own word inside GNN architecture; it is not a universal law, and the paste's phrasing is half the statement)

**Claim in the paste:** "Permutation equivariance: Established mathematical requirement in graph learning."

**Canonical references (fetched).**

- Maron, Ben-Hamu, Shamir, Lipman, "Invariant and Equivariant Graph Networks," ICLR 2019 — characterizes all permutation invariant and equivariant linear layers for graph data (dimension 2 and 15 respectively for edge-valued graphs; Bell numbers in general). Framing in the paper: for a graph-level target "it is natural to ask that f is *order invariant*," i.e. f(PᵀAP) = f(A); for tensor-valued targets, that f is *order equivariant*, commuting with renumbering.
- Keriven & Peyré, "Universal Invariant and Equivariant Graph Neural Networks," NeurIPS 2019 — states the norm in its strongest published form: "Graph Neural Networks (GNN) come in many flavors, but **should always be either invariant** (permutation of the nodes of the input graph does not affect the output) **or equivariant** (permutation of the input permutes the output)"; and "since a graph is not changed by permutation of its nodes, GNNs must be either invariant to permutation … or equivariant to permutation."
- Morris et al., "Weisfeiler and Leman Go Neural: Higher-Order Graph Neural Networks," AAAI 2019, and Xu et al., "How Powerful are Graph Neural Networks?" (GIN), ICLR 2019 — the expressivity line: permutation-invariant aggregation is what ties GNN power to the Weisfeiler–Leman test.
- Bronstein, Bruna, Cohen, Veličković, "Geometric Deep Learning: Grids, Groups, Graphs, Geodesics, and Gauges," arXiv:2104.13478 (2021) — the blueprint reference: architectures are derived from the domain's symmetry group; for graphs the group is the permutation group, yielding f(PX, PAPᵀ) = f(X, A) for invariant graph functions and F(PX, PAPᵀ) = PF(X, A) for equivariant ones.

**Why NARROWED rather than PROVEN.**

1. **The paste names only half the requirement.** The established statement is a disjunction split by output type: *invariance* for graph-level outputs, *equivariance* for node/edge-level outputs. "Permutation equivariance" alone, read literally, is the node-level half.
2. **"Requirement" holds as an architectural norm for functions of the graph alone — with deliberate, published exceptions.** Attaching node identifiers, unique random features, or positional encodings intentionally breaks strict per-instance equivariance to buy expressivity beyond 1-WL (random-node-initialization results: equivariance recovered in distribution; PEARL, ICLR 2025, uses unique identifiers internally and restores equivariance by statistical pooling). These are engineered trade-offs against the requirement, not refutations of it — but they mean "requirement" should be read as *foundational design principle with the force of a requirement inside GNN architecture, knowingly relaxed at known cost*, not as a theorem about all graph-learning systems.
3. **Scope limit that matters for BABEL:** the requirement constrains *models whose input is the graph*. An LLM consuming a *serialization* of a graph is outside its jurisdiction — nothing in the architecture enforces it — which is precisely why GraphDO (§3) can measure order sensitivity at all. BABEL's use is sound: equivariance/invariance is the *normative standard* the subject under test is being measured against, not a property the subject is claimed to have.

---

## 5. The core equation — **NARROWED** (sound as the invariance special case with an explicit decode; not the standard general form of a metamorphic relation)

**The spec's framing:** for every reversible transformation, `T⁻¹(F(T(G))) ≟ F(G)`; if the decoded conclusion changes despite identical underlying information, record a representation failure. Lossy transformations measure abstraction error instead; deliberate evidence mutations test whether conclusions change appropriately.

**How the literature states it.** The standard form (Chen et al. 2018, Definition 1; Segura et al. 2016) is a **relation over tuples of inputs and outputs**, with no inverse anywhere:

> R(x₁, …, xₙ, f(x₁), …, f(xₙ)), R ⊆ Xⁿ × Yⁿ — a necessary property that must hold jointly over source and follow-up executions.

In the common two-execution presentation, an MR pairs an input transformation x′ = t(x) with an **output relation** R_out(f(x), f(x′)) that may be equality, inequality, monotonicity, or any necessary property — explicitly *not* always equality (Chen et al. 2018 note that not all MRs are equality relations; CheckList's DIR tests are directional MRs).

**Grading the spec's equation against that form.**

- **Where it matches:** for a *reversible presentation transformation* whose effect on a correct conclusion is itself a known transformation, the round-trip form is the equivariance identity rearranged. The geometric-deep-learning literature writes the requirement as F(T(G)) = T(F(G)) (equivariance) or F(T(G)) = F(G) (invariance, when T acts trivially on outputs). Applying T⁻¹ to both sides of the equivariant form yields exactly the spec's equation. As the emblem for the reversible rows of BABEL's table (symbol permutation, serialization shuffle, isomorphism, relabelling), it is correct.
- **Where it departs from the standard form — two points.**
  1. **T⁻¹ is applied to F's output, but T was defined on inputs/presentations.** The step is legitimate only when the output lives in a space T also acts on (e.g. the conclusion is itself a labelled graph, so a relabelling can be undone). For a free-text or scalar conclusion, there is no T⁻¹ on the output; the literature's form for that case is the direct relation R_out(F(G), F(T(G))) with R_out = semantic equality of conclusions — no decode step. The spec's equation silently assumes a decodable output representation; BABEL's implementation will need the relational form wherever conclusions aren't representation-bearing.
  2. **Equality is one MR among many.** Several rows of BABEL's own table are not invariance claims at all: controlled information removal and contradictory-evidence injection are *directional* relations (conclusions should weaken / both claims should survive — CheckList DIR is the template), and zoom-out is a lossy relation with a tolerated error, which has no T⁻¹ by construction. The spec's prose already handles both correctly ("measure abstraction error instead of demanding exact equality"; "test whether conclusions change appropriately") — i.e. the prose adopts the general relational form while the displayed equation shows only its best-behaved special case.
- **Verdict:** the equation is a valid and recognizable special case — the invariance/equivariance round-trip — not the standard statement of a metamorphic relation. Recommended citation practice for the spec: present `R(G, T(G), F(G), F(T(G)))` as the general frame (Chen et al. 2018), with `T⁻¹(F(T(G))) = F(G)` named as the reversible-case instance. Nothing in BABEL's design depends on the stronger reading; the metrics table (zoom residual, contradiction survival, confidence drift) already presupposes the relational form.

---

## Sources fetched (primary unless noted)

- Chen, Cheung & Yiu (1998), HKUST-CS98-01 — full text via arXiv:2002.12543.
- Chen et al. (2018), "Metamorphic Testing: A Review of Challenges and Opportunities," ACM Computing Surveys 51(1) — author preprint (HKU), Definition 1 and the MR formalism.
- Segura et al. (2016), "A Survey on Metamorphic Testing," IEEE TSE 42(9) — via the 2018 review's and CheckList's citations and secondary fetched summaries.
- Ribeiro, Wu, Guestrin & Singh (2020), "Beyond Accuracy: Behavioral Testing of NLP Models with CheckList," ACL 2020 — full text via ACL Anthology (2020.acl-main.442), proceedings imprint and §2.2 test-type definitions.
- Ge et al. (2025), "Can Graph Descriptive Order Affect Solving Graph Problems with LLMs?", ACL 2025 Long Papers, pp. 6404–6420 — full text via ACL Anthology (2025.acl-long.321), abstract, contributions, and the GraphDO dataset passage; first author's project page (geyuyao.com/graphdo) corroborating the GraphDO branding and headline numbers.
- Maron et al. (2019), "Invariant and Equivariant Graph Networks," ICLR 2019 — full text via ar5iv (arXiv:1812.09902).
- Keriven & Peyré (2019), "Universal Invariant and Equivariant Graph Neural Networks," NeurIPS 2019 — proceedings PDF, invariance/equivariance norm statement.
- Bronstein et al. (2021), "Geometric Deep Learning," arXiv:2104.13478 — via the Oxford GDL lecture materials and secondary fetched summaries (blueprint, graph invariance/equivariance formulas, GIN/WL references).
- Kanatsoulis et al. (2025), PEARL, ICLR 2025 — arXiv:2502.01122, on unique identifiers / random initialization vs equivariance (the exception case in §4).
