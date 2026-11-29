# PRIOR-ART-VERIFY — existence + claim-accuracy grading of PRIOR-ART-PASTE-2026-11-29.md

Method: web search + page fetches (browser.search / browser.open), 2026-11-29.
Grades: **PROVEN** (exists, claims as stated) · **NARROWED** (exists, claims need
qualification) · **DISPROVEN** (as cited, does not hold) · **UNKNOWN**.
Scope note: these are literature/repository existence checks, NOT source-code audits.

---

## 1. DONTO — highest stakes

**Verdict: PROVEN as a real system; NARROWED on the citation details.**

- **Exists.** donto.org is live. The systems paper was fetched in full:
  "donto: A Bitemporal, Paraconsistent, Evidence-First Knowledge Substrate for the
  Age of Generative Abundance," **Thomas Davis**, at
  https://donto.org/pdfs/donto-paper-2026-06-03.pdf (fetched 2026-11-29).
- **Statement count — PROVEN, number slightly off in the paste.** The paper reports
  **39,570,770 live statements** over 989,550 distinct predicates, "all counts
  measured on 2026-06-03" (abstract). The paste's "39.3M" is close but not the
  paper's figure. The homepage now claims 47.5M+ (crawled copy) — the number is a
  moving, author-maintained counter.
- **Paraconsistent — PROVEN.** "Incompatible claims coexist as legal state, related
  by a typed argument graph, with identity treated as a reversible hypothesis
  rather than a destructive merge" (abstract; §I.C "Paraconsistent hold").
- **Evidence-first / evidence-bound claims — PROVEN.** "Every claim is anchored to
  a source span"; provenance is "a write-time invariant" (§I.C); homepage invariant
  I1 "No claim without evidence."
- **Bitemporal — PROVEN.** Every statement is a quad extended with valid-time and
  transaction-time; append-only, "no source is ever silently overwritten" (§I.C).
- **Rust + PostgreSQL — PROVEN.** Paper §I.E: "a Postgres 16 substrate, a Rust HTTP
  service, a Temporal-backed durable extraction engine, and pgvector/fastembed,"
  deployed on a single 4-vCPU/16 GB host. Homepage: "22 Rust crates, 67 API routes,
  127 SQL migrations."
- **Predicate alignment — PROVEN.** The paper's principal technical contribution:
  an embedding fabric + three-signal scheduled alignment engine (lexical, semantic,
  LLM adjudication) supplying the deferred-join key (§I.D–E, §IV).
- **Policy-controlled reasoning — NARROWED.** The paper's own use of "policy" is
  narrow (alignment-union policy; tiered embedding policy). Policy/governance as a
  first-class control surface is real but lives on the site, not in the paper:
  homepage invariants I2 ("No restricted source without policy"), I6 ("Governance
  propagates"), and DontoQL's `POLICY ALLOWS` clause. The claim holds for the
  system as presented on donto.org; it overstates the paper alone.
- **Lean 4 verification layer — NARROWED.** The fetched systems paper contains NO
  Lean content (full-text search: the only "Lean" hit is inside "clean"). The Lean
  claim is attested elsewhere in the author's own materials: homepage "23 Lean 4
  modules"; the author's JSON Resume profile (jsonresume.org/@thomasdavis) —
  "62 Lean 4 theorems proving core invariants, plus signed and reproducible
  knowledge releases." So a Lean 4 component exists per the author; it is not part
  of the cited systems paper, and no theorem was independently checked here.
- **"Epistemic operating system for agents" — UNKNOWN as Donto's own wording.**
  That exact phrase was not found in the paper or on the homepage. Donto's own
  positioning is "knowledge substrate" / "evidence-first knowledge system for AI
  agents" (author's resume) with an MCP memory server for agents (homepage §09).
  The "epistemic OS" label appears to be the paste author's gloss (the phrase is
  used verbatim by unrelated projects). Treat as characterization, not quotation.
- **Date / URL as cited — DISPROVEN-as-cited.** The paste cites a "May 2026 systems
  paper" at donto.org/reports/donto-paper-2026-05-28. The actual paper PDF is
  dated by its measurement day, 2026-06-03, at /pdfs/donto-paper-2026-06-03.pdf.
  Direct fetches of the paste's three report/docs URLs
  (donto.org/reports/donto-paper-2026-05-28, donto.org/reports/donto-epistemic-os-2026-06-10,
  donto.org/docs) each failed after 3 attempts with HTTP 502 from the fetch
  service — recorded as fetch evidence only; it does not prove those paths don't
  exist on the origin, but as cited they could not be retrieved, and the paper
  that does exist sits at a different path and date.
- **Public repo — YES.** github.com/thomasdavis/donto exists and is active
  (commits visible in search index, e.g. "feat: add public API server +
  architecture report" referencing crates/donto-client invariant tests; a sibling
  public repo thomasdavis/donto-embed-worker also exists).
- **Who is behind it:** Thomas Davis (thomasalwyndavis@gmail.com) — founder of
  JSON Resume, co-founder of cdnjs (per his public resume). A single named
  individual, not an institution or company. A second donto.org document is
  bylined "Claude (Opus 4.8) — autonomous research run, 18 June 2026," i.e. part of
  the project's public output is explicitly AI-authored reporting on itself.
- **Performance numbers author-reported only — YES.** All counts and benchmark
  figures (39.57M statements, alignment recall 99.7% vs 66.4%, LongMemEval
  numbers on the homepage) come from the author / the project's own site and
  papers. No independent reproduction was found in this check.

**Straight answer: YES — Donto is a real contemporary competitor in the same
design space (evidence-first, paraconsistent, bitemporal, agent-facing, Rust) and
it has public source. It should be audited in source before any novelty claim
about the Lucidota/Mneme combination is leaned on. Its scale and performance
claims are currently single-source (the author) and should be carried as
author-reported, exactly as the paste itself conceded.**

## 2. Propagators Chirho

**Verdict: PROVEN.**

- Exists as a real Rust crate: `propagators_chirho` on docs.rs
  (https://docs.rs/propagators-chirho/latest/propagators_chirho/), described as "A
  Rust implementation of propagator networks for constraint propagation and
  bidirectional computation," based on Radul & Sussman, *The Art of the
  Propagator* (MIT CSAIL TR, 2009). Project site:
  https://propagators-chirho.lovejesus.software/
- **Truth maintenance included — PROVEN from its own docs:** a documented
  "Truth Maintenance" section (BeliefChirho / WorldviewChirho with premises,
  assume/retract), feature list "Truth Maintenance System (TMS): Track beliefs and
  their justifications," "Worldviews: Hypothetical reasoning with
  fork/assume/retract," plus a `tms-full` cargo feature. It is a small
  single-author ecosystem (the "Chirho" suffix family, by the loveJesus /
  Love Jesus author), not a mainstream library — existence proven, adoption
  minimal.

## 3. Opinion Dynamics on Discourse Sheaves (2021)

**Verdict: PROVEN, exact.**

- Jakob Hansen & Robert Ghrist, "Opinion Dynamics on Discourse Sheaves," *SIAM
  Journal on Applied Mathematics* (2021), DOI 10.1137/20M1341088; arXiv:2005.12798
  (submitted 26 May 2020). University of Pennsylvania.
  (https://arxiv.org/abs/2005.12798; phys.org coverage 2021-10-06 confirms venue.)
- Content matches the paste's gloss: local (private) opinion spaces per vertex,
  discourse spaces per edge, restriction/communication mappings between them, a
  sheaf Laplacian driving diffusion of both opinions and communications, with
  disagreement (including "learning to lie") as a first-class phenomenon. The
  Hansen/Ghrist lineage suspected in the task is correct.

## 4. Semantic Units (2024)

**Verdict: PROVEN with a gloss NARROWED.**

- Lars Vogt, Tobias Kuhn & Robert Hoehndorf, "Semantic units: organizing
  knowledge graphs into semantically meaningful units of representation,"
  *Journal of Biomedical Semantics* (2024) 15:7, DOI 10.1186/s13326-024-00310-5.
  (https://link.springer.com/article/10.1186/s13326-024-00310-5)
- What it is: a knowledge graph is partitioned into identifiable subgraphs
  ("statement units" = smallest semantically meaningful propositions; "compound
  units" = collections), each unit represented by its own resource, supporting
  statements-about-statements and multiple frames of reference.
- The paste's gloss "knowledge graphs containing distinct contextual assertions"
  is directionally right but loose: the paper's unit is the *semantically
  meaningful proposition/subgraph*, with frames of reference as one use — it is
  not primarily a context/assertion-container formalism. Grade the one-liner as a
  fair compression, not a precise definition.

## 5. Distributed First-Order Logic (2015 preprint)

**Verdict: PROVEN.**

- Chiara Ghidini & Luciano Serafini, "Distributed First Order Logic,"
  arXiv:1507.07755, v1 submitted 28 Jul 2015; journal version *Artificial
  Intelligence* 253:1–39 (2017). (https://arxiv.org/abs/1507.07755)
- Matches the gloss: heterogeneous domains held as local first-order theories in
  interconnected modules, interconnections specified by bridge rules ("special
  inference rules") — the same Trento lineage as Multi-Context Systems.
  Narrowing note: DFOL itself was introduced roughly a decade before the 2015
  preprint; 2015 is the date of this systematizing preprint, not of the idea.

## 6. Managed Multi-Context Systems citations

**All three citations check out — PROVEN.**

- **IJCAI 2011, proceedings/2011/138 — PROVEN.** The URL is exactly "Managed
  Multi-Context Systems," Gerhard Brewka, Thomas Eiter, Michael Fink, Antonius
  Weinzierl, IJCAI 2011: 786–791, DOI 10.5591/978-1-57735-516-8/IJCAI11-138
  (https://ijcai.org/proceedings/2011/138). Abstract confirms the paste's claim:
  original bridge rules "can only add information"; mMCS generalizes to "arbitrary
  operations on context knowledge bases… e.g., deletion or revision operators,"
  with inconsistency management treated in the paper. This is the "practically
  Wreck for beliefs" anchor and it is real.
- **JAIR DOI 10.1613/jair.5416 — PROVEN.** Thomas Eiter & Antonius Weinzierl,
  "Preference-Based Inconsistency Management in Multi-Context Systems," *JAIR*
  60 (2017): 347–424. Title, authors, year, and subject (selecting preferred
  repairs/diagnoses among competing ones) all match the paste.
- **CEUR Vol-738, Eiter et al. — PROVEN.** CEUR-WS Vol-738 (Proc. 2nd Workshop on
  Logic-based Interpretation of Context, Vancouver, May 16, 2011), paper 5,
  pp. 23–35: Thomas Eiter, Michael Fink, Giovambattista Ianni, Peter Schüller,
  "Towards a Policy Language for Managing Inconsistency in Multi-Context
  Systems" — the IMPL policy language paper (http://ceur-ws.org/Vol-738).
- **MCS-IE — PROVEN.** "MCS-IE: Multi-Context Systems Inconsistency Explainer,"
  TU Wien KBS group documentation (http://www.kr.tuwien.ac.at/systems/mcsie/documentation.html):
  a working dlvhex plugin computing equilibria, diagnoses, and inconsistency
  explanations per Eiter et al. (KR 2010).
- **MCS origin year in the paste's table ("1995") — NARROWED.** The literature
  consistently dates MCS to Giunchiglia & Serafini 1994 ("Multilanguage
  hierarchical logics," *Artificial Intelligence* 65(1):29–70, 1994), with Local
  Model Semantics in Ghidini & Giunchiglia 2001. "1995" is off by a year against
  the standard citation; the framework and the bridge-rule gloss are correct.

## 7. Bigraphical Reactive Systems / UCAM-CL-TR-614

**Verdict: NARROWED on the report's identity and date; the framework claims PROVEN.**

- UCAM-CL-TR-614 is Robin Milner, **"Pure bigraphs," January 2005**, 66 pages
  (https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-614.html) — not a 2001
  document. 2001 is the year of Milner's CONCUR 2001 paper "Bigraphical reactive
  systems" (LNCS 2154, p. 16), which is the correct anchor for the paste's
  "introduced by Robin Milner in 2001." The paste conflates the two: framework
  2001 PROVEN, the cited tech report is 2005.
- Substance — PROVEN from the report's own abstract: bigraphs are graphs "whose
  nodes may be nested, representing locality, independently of the edges
  connecting them," equipped with reaction rules forming a bigraphical reactive
  system — i.e. place graph (containment) + link graph (connectivity),
  dynamically restructured by reaction rules, exactly as the paste describes.
- **Bigraphs with Sharing — PROVEN.** Michele Sevegnani & Muffy Calder,
  "Bigraphs with sharing," *Theoretical Computer Science* 577 (2015): 43–73 —
  place graph generalized from forest to DAG so locations can overlap/intersect,
  as claimed.

## 8. Spot-checks (one line each, all PROVEN)

- **Doyle 1979** — Jon Doyle, "A Truth Maintenance System," *Artificial
  Intelligence* 12(3):231–272, 1979 (JTMS; dependency-directed backtracking,
  single context). PROVEN.
- **de Kleer 1986** — Johan de Kleer, "An Assumption-based TMS," *Artificial
  Intelligence* 28:127–162, 1986 (ATMS; many contexts as assumption-set labels +
  nogoods, no retraction of derivations). The paste's "substantial portion of
  your sloppy-graph idea, published in 1986" is a fair reading. PROVEN.
- **Belnap–Dunn 1977** — four-valued logic (true / false / both / neither) with
  an information ordering in which accumulating evidence can yield contradiction
  ("both") distinct from absence ("neither"), without explosion. Standard,
  well-attested (SEP, "Belnap–Dunn logic"). The paste's ternary-public /
  four-valued-underneath suggestion is a legitimate application of it. PROVEN.
- **Differential Dataflow** — real Rust incremental computation framework (Timely
  Dataflow ecosystem, Frank McSherry et al.); incremental, recursive, parallel —
  as claimed. PROVEN.
- **TerminusDB** — real open-source document/graph database with git-like
  branching, immutable history, diff and merge over knowledge graphs — as
  claimed. PROVEN.
- **Automerge** — real Rust CRDT library preserving concurrent conflicting
  values with merge semantics — as claimed. PROVEN.
- (Not separately re-verified in this pass: OpenCog AtomSpace and MIT
  Propagators / Radul & Sussman — both are canonical, widely attested systems;
  carried as PROVEN-by-standing-attestation, flagged honestly as not re-fetched
  in this run. AtomSpace COG networking claim not individually checked —
  UNKNOWN-in-this-pass for that sub-claim only.)

## 9. VerSum (2014) — operator-supplied addition

**Verdict: PROVEN, all three claimed mechanisms verbatim from the paper.**

- Jelle van den Hooff, M. Frans Kaashoek, Nickolai Zeldovich, "VerSum: Verifiable
  Computations over Large Public Logs," *Proc. 21st ACM CCS*, Scottsdale, Nov
  2014, pp. 1304–1316, DOI 10.1145/2660267.2660327. PDF at
  https://people.csail.mit.edu/nickolai/papers/vandenhooff-versum.pdf (MIT CSAIL;
  dblp CCS 2014 listing agrees).
- **Authenticated computation histories — PROVEN.** "Recording the evaluation
  trace of the functional program in a carefully designed computation history to
  help clients determine which server made a mistake," plus SeqHash, "a new
  authenticated data structure for sequences… to construct summaries of
  computation histories."
- **Incremental recomputation — PROVEN.** The paper's stated contribution is "low
  server-side overhead for both incremental re-computation and conflict
  resolution," via functional-program representation enabling memoization.
- **Conflict resolution — PROVEN.** Refereed delegation of computation: clients
  compare multiple servers' outputs and, "when servers disagree, VerSum uses an
  efficient conflict resolution protocol to determine which server(s) made a
  mistake" (assumes ≥1 honest server). Implemented prototype: ~2,800 lines of Go,
  run against the Bitcoin blockchain.

## 10. Microsoft CCF — operator-supplied addition

**Verdict: PROVEN; characterization accurate.**

- Repo exists as cited: **github.com/microsoft/CCF** — Confidential Consortium
  Framework, open source, actively released (Wikipedia infobox: stable release
  7.0.22, 22 Oct 2026; website microsoft.github.io/CCF). Origin paper: Russinovich
  et al., "CCF: A Framework for Building Confidential Verifiable Replicated
  Services," Microsoft Research, April 2019.
- **Governed execution — PROVEN.** "Transparent, programmable governance where
  the power of the consortium members is tunable and their activity is similarly
  recorded in the ledger for full auditability" (2019 paper); a network
  constitution governs participants, configuration, and code (Microsoft Research
  blog).
- **Cryptographically verifiable transaction receipts — PROVEN.** Microsoft's own
  description: users can "obtain universally verifiable transaction receipts,
  which can verify the consistency of the service and prove the execution of
  transactions to other users"; the managed derivative (Azure Confidential
  Ledger) issues per-transaction receipts verifiable offline against the ledger's
  published identity.
- **Deterministic commits — PROVEN as a stated design property.** CCF's
  six-point foundation lists "Performance: Database-like throughput, low latency,
  deterministic commits" (via Wikipedia's summary of the framework docs). Note
  the honest scope: "deterministic" here names commit latency/finality behaviour
  of the replicated ledger, not deterministic execution semantics in the
  graphapp sense — the paste's one-liner is accurate but the word is doing
  different work than in a deterministic-execution engine.
- Context the paste omitted: CCF's trust model rests on TEEs (Intel SGX) and a
  permissioned consortium — it is a governed replicated ledger framework, not a
  knowledge/epistemic system. As prior art it anchors the receipts + governance
  corner of the combination, which is how the paste used it.

---

## Summary table

| # | Claim | Verdict |
|---|---|---|
| 1 | Donto exists, paper, 39.3M statements | PROVEN as a system; NARROWED (paper says 39,570,770, dated 2026-06-03) |
| 1a | Donto: Rust + PostgreSQL, paraconsistent, evidence-bound, bitemporal, predicate alignment | PROVEN (paper text) |
| 1b | Donto: policy-controlled reasoning | NARROWED (site-level, thin in the paper) |
| 1c | Donto: Lean 4 verification layer | NARROWED (author-attested: 23 modules / 62 theorems; absent from the cited paper) |
| 1d | Donto: "epistemic operating system for agents" | UNKNOWN as Donto's own wording (gloss, not quotation) |
| 1e | Donto cited URLs / "May 2026" date | DISPROVEN-as-cited (paper is 2026-06-03 at a different path; cited paths unfetchable, HTTP 502 ×3) |
| 1f | Donto public repo; author-reported numbers | Repo PROVEN (github.com/thomasdavis/donto); numbers author-reported only |
| 2 | Propagators Chirho (Rust + TMS) | PROVEN |
| 3 | Opinion Dynamics on Discourse Sheaves (2021) | PROVEN (Hansen & Ghrist, SIAM J. Appl. Math., DOI 10.1137/20M1341088) |
| 4 | Semantic Units (2024) | PROVEN; gloss NARROWED (Vogt, Kuhn & Hoehndorf, J. Biomed. Semantics 15:7) |
| 5 | Distributed First-Order Logic (2015 preprint) | PROVEN (Ghidini & Serafini, arXiv:1507.07755) |
| 6 | Managed MCS: IJCAI11-138 / JAIR 5416 / CEUR-738 / MCS-IE | PROVEN (all four) |
| 6a | MCS dated 1995 | NARROWED (standard citation is 1994) |
| 7 | Bigraphs / TR-614 | Framework PROVEN; NARROWED (TR-614 is "Pure bigraphs," Jan 2005; 2001 = CONCUR paper) |
| 7a | Bigraphs with Sharing | PROVEN (Sevegnani & Calder, TCS 577, 2015) |
| 8 | Doyle 1979 / de Kleer 1986 / Belnap–Dunn 1977 / Differential Dataflow / TerminusDB / Automerge | PROVEN (spot-check) |
| 9 | VerSum (CCS 2014) + all three mechanisms | PROVEN |
| 10 | Microsoft CCF + governed execution + verifiable receipts + deterministic commits | PROVEN (with the determinism scope note) |

**Bottom line for the parent:** the paste's literature is real. Of ~20 checkable
claims, none of the load-bearing ones failed: every named system and paper
exists and says substantially what the paste says. The failures are at the
citation surface, concentrated on Donto: wrong paper date, wrong URL paths,
a statement count rounded the wrong way (39.3M vs 39.57M), a Lean layer that
lives outside the cited paper, and an "epistemic operating system" label that
is the paste's gloss rather than Donto's own words. The one competitor-grade
finding stands: Donto is real, contemporary, public-source, and in the same
design space — audit it in source; carry its numbers as author-reported.

---

## Errata — appended 2026-11-29 (deslop audit, hog-4 findings A1–A4)

The original text above is unchanged. The following grades in §1 and the
bottom line are corrected here, on the evidence of DONTO-AUDIT.md (§0, §6),
which checked directly what this report took from a search index:

1. **Repo grade (§1, "Public repo — YES"; summary row "Repo PROVEN") —
   CORRECTED.** The only evidence offered was a search index: no direct
   fetch, no API status, no HEAD sha. DONTO-AUDIT's direct checks found
   GitHub API 404 on repo and commits, web fetch 404, the repo absent from
   the author's full 231-repo public list, and no Wayback snapshot.
   Repository accessibility is DISPROVEN at audit date (2026-11-29).
   Historical openness remains UNKNOWN. Corrected grade: a repo named
   thomasdavis/donto appears in search-index results with recent-looking
   commit titles; existence and public accessibility were not established
   by this report.
2. **"Straight answer" (§1) — CORRECTED in its premise.** "It has public
   source" repeats correction 1 and is withdrawn. "Competitor" is a market
   relation that was not measured; what was verified is a published paper
   describing a system in the same design space. Deployment and scale are
   author-reported and unverified.
3. **Statement count (§1, "PROVEN") — CORRECTED.** What was proven is that
   the paper reports the number. Corrected grade: REPORTED — the paper
   states 39,570,770 live statements (measured 2026-06-03, per the
   author). Not independently reproducible (DONTO-AUDIT §6).
4. **Bottom line ("every named system and paper exists"; "Donto is real,
   contemporary, public-source") — CORRECTED.** Every named *paper*
   exists and says substantially what the paste says. For Donto, only a
   paper and a website were established; the system, its 22 crates, its
   deployment, its policy layer, and its Lean layer are author-attested
   only, and "public-source" is withdrawn per correction 1.
