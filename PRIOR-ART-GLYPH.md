# PRIOR-ART-GLYPH — word labels vs glyphs vs numbers as canonical ontology representation

*Mission PRIOR-ART-GLYPH, 2026-11-29. Operator's question: what is the prior
art for replacing word-labels as the canonical representation of ontology
concepts with (a) logographic glyphs (example: Kanji) and/or (b) numeric /
vector identifiers, specifically to prevent LLM semantic drift — models
paraphrasing, conflating, and degrading word meanings — while keeping the
representation human-legible?*

*Grading: PROVEN / NARROWED / DISPROVEN / UNKNOWN, per claim. Precedent is
graded per layer of the operator's stack — number (machine identity) /
glyph (compact human+LLM-legible canonical form) / word labels
(per-language views, never canonical) — plus the idea layer and the
formal-notation layer where those are what the precedent actually covers.
Sources are primary where fetched; blog-grade and vendor sources are
named as such and never banked.*

---

## 1. Leibniz — characteristica universalis + calculus ratiocinator

**Claim:** Leibniz proposed a universal symbolic writing in which signs
stand for ideas, not words, so that reasoning becomes calculation and
disputes end with "let us calculate."

**Verdict: PROVEN as the founding statement of the idea layer. DISPROVEN
as a built system.**

Leibniz explicitly modelled the *characteristica* on Chinese characters
and Egyptian hieroglyphs — "real characteristics": signs representing
ideas directly, readable in any language because they are not tied to any
language's words. The paired *calculus ratiocinator* was to make
inference mechanical, so meaning could not drift in transit between
minds. This is the operator's motivation stated in the 1670s–1700s,
almost verbatim.

The limits are equally clear: the system was **never built**. What
survives is fragmentary, programmatic, and was unpublished in his
lifetime. Three centuries of successors (§2) inherited the ambition, not
a working artifact. Precedent value: the *idea* layer only — proof the
problem was seen early, zero proof the glyph route solves it.

## 2. Frege's Begriffsschrift (1879); Peirce's existential graphs (1896)

**Claim:** formal diagrammatic/tree notations can carry logic without
natural-language words.

**Verdict: PROVEN for the formal-notation layer. NARROWED — as a lesson
in adoption failure, not success.**

Frege's *Begriffsschrift* rendered first-order logic in a two-dimensional
tree notation designed so that nothing could enter a proof except through
the notation — drift-proof by construction. **Nobody adopted the
notation.** Modern logical notation descends through Peano and Peirce's
algebraic line, not Frege's glyphs; the content survived, the script
died.

Peirce's existential graphs are the stronger case: a fully diagrammatic
logic, provably precise and expressive, developed independently of word
tokens. Their afterlife is real but niche — John Sowa's conceptual graphs
carried the lineage into knowledge representation and ISO Common Logic.
Precedent: a non-word canonical notation for reasoning is *possible* and
was built twice; in both cases the ecosystem chose the word-adjacent
notation anyway. Any glyph layer must price in this adoption gravity.

## 3. Blissymbols (Blissymbolics)

**Claim:** a logographic semantic writing system, inspired by Chinese
characters, can serve as a universal language.

**Verdict: DISPROVEN as a universal language. NARROWED to a niche AAC
success — and the strongest single counter-precedent to the glyph layer.**

Charles Bliss, in Shanghai, took Chinese characters as proof that ideas
could be written directly (he misread the script as purely ideographic —
characters in fact carry phonetic components; see §10). His
*Semantography* (1949) proposed a few hundred combinable symbols as a
world auxiliary language. It failed as one: decades of promotion,
thousands of letters, no uptake as a general writing system.

From 1971 it found a real use: augmentative and alternative communication
(AAC) for non-speaking children, first at the Ontario Crippled Children's
Centre. There it works — but comparative AAC research concludes
Blissymbols are the **least transparent and most difficult to learn** of
the major symbol systems in use: the symbols' meanings are largely
arbitrary to a new learner and must be taught, exactly like words. The
glyph did not remove the learning problem; it relocated it.

Governance friction compounds the lesson: Bliss sued the AAC community
over unauthorized deviations from his system. A canonical glyph set has
an owner problem words don't — somebody's committee decides what the
glyph means, and users fork anyway.

## 4. Isotype (Neurath, 1925–36)

**Claim:** standardized pictograms give cross-language legibility.

**Verdict: NARROWED — by its inventor. Precedent for iconic annotation,
not for a canonical concept script.**

Otto Neurath's Isotype (International System of Typographic Picture
Education) standardized pictorial statistics so quantities could be read
across languages. Neurath himself was precise about its ceiling: a
"language-like technique," a **helping language** that always travels
with verbal accompaniment — never a full language and never a replacement
for words. Isotype's actual legacy is the pictogram signage layer
(transport, safety, infographics): glyphs as a *view* over data whose
canonical form lives elsewhere. That is the label layer's shape, not the
identity layer's.

## 5. Wikidata QIDs, OBO Foundry IDs, SNOMED CT — the number layer in production

**Claim:** production knowledge systems already run with the number as
canonical identity and word labels as per-language annotations.

**Verdict: PROVEN — the strongest precedent in this entire survey, for
the number layer specifically.**

**Wikidata.** Items are identified by Q-numbers (Q42, Q303…). The number
is canonical *by design*, explicitly to avoid favouring any natural
language. Labels are per-language, and **need not be unique**: two
different items can both be labelled "Elvis Presley" (Q303 vs Q610926);
human disambiguation is done by the QID + label + description
combination, never by the label alone. Label drift is handled by making
labels cheap, editable views over an identity that does not move.

**OBO Foundry.** Foundry Principle FP-003 states the separation as law:
"The identifier uniquely and persistently identifies a definition… **it
is NOT the name and it is NOT an identifier for the name**." GO:0008150's
identity is the IRI `…/GO_0008150`; `rdfs:label "biological_process"` and
its synonyms are annotations on it. Drift protocol (Ashburner & Lewis,
the GO design paper, confirmed in current practice): if a term's label
changes but its meaning does not, the ID is untouched; **if the meaning
changes, the old ID is retired — marked obsolete, never deleted, never
reused — and the new concept gets a new ID**, even if the words are
identical. Live instance, 2026: GO:0030369 ("ICAM-3 receptor activity")
obsoleted with machine-readable `replaced_by: GO:0004888`, axioms
stripped, rationale recorded
(https://github.com/geneontology/go-ontology/pull/32157; obsoletion
mechanics reviewed in
https://pmc.ncbi.nlm.nih.gov/articles/PMC3995153/).

**SNOMED CT.** Concepts carry unique **nonsemantic** numeric SCTIDs
(6–18 digits with a check digit): the number encodes nothing about
meaning, is never reused, and retired concepts persist as inactive.
Words live in a separate Descriptions layer — one Fully Specified Name,
a preferred term, and synonyms, all swappable per language via refsets.
The standing implementation rule in the SNOMED ecosystem: **always store
SCTIDs, not terms — terms change, SCTIDs are permanent.**

This is the operator's number layer, running at clinical and planetary
scale for decades. What it does *not* provide: any glyph. Every one of
these systems renders the concept to humans as words (see §12).

## 6. WordNet synsets

**Claim:** concepts numeric, words as lemmas pointing at them.

**Verdict: PROVEN as architecture; NARROWED on the durability of the
specific numbers.**

WordNet's unit is the synset (a concept); words are lemmas that point at
synsets, and one word points at many synsets — the word/concept
many-to-many is the whole design. Synsets were keyed by 8-digit byte
offsets into the data files. The caveat matters: **byte offsets are
version-fragile** — they shift between WordNet releases, so the field's
durable cross-lingual key became the Inter-Lingual Index (ILI) ID in Open
Multilingual Wordnet, layered over the offsets precisely because the raw
numbers weren't stable enough to be canonical. Second caveat: the
human-facing synset name (`car.n.01`) is derived from a lemma — words
leak back into the identifier at the exact point humans touch it. Lesson
for the number layer: canonical numbers must be *assigned for permanence*
(Wikidata/SNOMED discipline), not inherited from a storage layout.

## 7. Cyc — the deliberate counter-design

**Claim (as precedent):** a major ontology replaced words with concept
constants.

**Verdict: DISPROVEN as stated — Cyc is evidence for the opposite
choice, honestly recorded.**

CycL constants are **meaningful English-derived names**: `#$BillClinton`,
`#$Tree-ThePlant`, governed by strict naming conventions and uniqueness
rules, across ~1.5M terms built over four decades. Cyc's designers had
the opaque-ID option available the whole time and rejected it: legible
names were worth more, for authoring and debugging, than drift
protection, because inside Cyc the *constant* is the identity and its
English shape is just a disciplined mnemonic. Cyc proves a large ontology
can keep word-shaped identifiers and control drift by convention and
uniqueness instead. Any claim that scale forces opaque IDs is disproven
by Cyc's existence; the counterweight is that Cyc's convention discipline
is itself a permanent human cost.

## 8. Knowledge-graph embeddings (TransE and successors)

**Claim:** entities can be replaced by vectors for machine reasoning.

**Verdict: PROVEN for a different layer than the operator's — vectors as
reasoning substrate, DISPROVEN as identity or legible canonical form.**

In TransE-style embeddings the entity *is* a point in ℝⁿ; relations are
translations. Gains are real: similarity, link prediction, completion —
computation over meaning-geometry that symbolic IDs cannot do. The
losses are structural, not training artifacts:

- TransE provably cannot represent symmetric relations except by
  collapsing them to identity, cannot represent transitive relations
  except trivially, and collapses 1-to-many relations (all tails forced
  to the same point). Successors (TransH/R/D, RotatE, ComplEx) each buy
  back some relation classes at some cost — the taxonomy of what a given
  geometry cannot say is the literature's core content.
- Embeddings are **transductive**: an unseen entity has no vector until
  retraining or an inductive extension.
- A vector is **not human-legible** and not stable identity: retrain and
  every coordinate moves. Nothing in the embedding literature proposes
  vectors as the *canonical name* of a concept; they are a derived,
  disposable projection of a symbolic graph whose nodes still carry IDs
  and labels.

Precedent value: if a layer of the stack wants machine reasoning over
concepts, vectors are the proven tool — as a *projection*, downstream of
identity, never as identity itself.

## 9. UNL and AMR — interlinguas that kept the words

**Claim (as precedent):** interlingua representations replaced words
with language-neutral concept tokens.

**Verdict: DISPROVEN for glyphs/numbers; NARROWED to "words +
disambiguation apparatus."**

**UNL** (Universal Networking Language, UN University, 1990s): its
Universal Words are **English headwords plus restriction lists** —
`drink(icl>liquor)` — i.e., the canonical token is a word, fenced in by
explicit semantic restrictions. The interlingua's answer to drift was not
to abandon words but to bind each word-token to a disambiguated sense.

**AMR** (Abstract Meaning Representation): concepts are English words
plus PropBank sense numbers (`bear-02`). AMR's own literature is blunt:
it was "explicitly devised for English and **must not be considered an
interlingua**." Even a project free to choose any representation chose
words + sense indices. The sense number is the germ of the operator's
idea — identity pinned by an index, not the word — but AMR pins it *to*
the word rather than replacing it.

## 10. Kanji / Chinese characters and LLMs — the evidence, graded hard

This is the layer the operator's proposal actually turns on, so the
evidence is separated by quality.

**10a. Per-character information density. PROVEN, with a scope limit.**
A hanzi character typically carries a morpheme; text in characters is
visually and token-wise denser than an English translation *per
character*. This is a property of the writing system and is not in
dispute. It does not by itself say anything about LLM behaviour.

**10b. Token density in LLMs is a tokenizer property, not a script
property. PROVEN.** Petrov et al. (NeurIPS 2023), measuring on
FLORES-200 across many languages and tokenizers, found token "premiums"
up to ~15× for the same content depending on language *and tokenizer*;
Ahia et al. (2023) found the same cost asymmetry independently. A script
gets cheap tokens only if the tokenizer was built to give it them.
Blog-grade spot checks agree directionally (Chinese text at 1.06–1.55×
English token counts on o200k_base, ~2× on cl100k_base; Chinese-optimized
tokenizers reach ~parity) but are six-prompt-pair anecdotes, not studies,
and are graded as such. Claims circulating that specific models "use 40%
fewer tokens for Chinese chain-of-thought" trace to low-quality blogs:
**UNKNOWN, do not bank.**

**10c. Shared characters transfer across languages — and drift anyway.
The drift-prevention claim is DISPROVEN historically.** The Sino-xenic
vocabularies (Chinese characters borrowed into Japanese, Korean,
Vietnamese) are a natural experiment running for over a millennium: the
*same glyphs*, shared across languages — and their meanings diverged.
手紙 = "letter" in Japanese, "toilet paper" in Chinese. 愛人 = "spouse"
in Chinese, "lover/mistress" in Japanese. 大丈夫 = "a real man" in
Chinese, "it's fine / all right" in Japanese. 汽車 = "steam train" in
Japanese, "car" in Chinese. Glyph-sharing demonstrably did **not** pin
meaning. Modern ML evidence cuts the same way with a nuance: Kallini et
al., "False Friends Are Not Foes," trained bilingual models under
controlled vocabulary-overlap settings and found overlap — *including
false-friend overlap* — improves cross-lingual transfer and embedding
alignment versus disjoint vocabularies
(https://arxiv.org/html/2509.18750v2). Shared forms help models *relate*
concepts across languages; they do not keep the concepts from drifting
apart, in history or in embedding space.

**10d. Script equalization helps transfer — and the winning shared form
is alphabetic, not logographic. PROVEN (one controlled study), awkward
for the glyph hypothesis.** Zhang et al. (EMNLP 2026), "One Form to
Transfer Them All," pretrained multilingual models from scratch on
native orthography vs IPA vs romanization across three scales: romanized
pretraining gave the strongest cross-lingual transfer, widening with
scale (https://arxiv.org/html/2608.25904). A single canonical surface
form is a real effect — but the form that won is a phonetic alphabetic
transcription, the opposite design direction from logographs.

**10e. Ambiguity inside Kanji itself. PROVEN — glyphs are not
self-disambiguating.** Most kanji carry ≥2 readings (on'yomi from
successive waves of Chinese borrowing, kun'yomi native), many carry
several: 生 has roughly a dozen readings; 日 is read five different ways
inside one ordinary sentence. A kanji's pronunciation — and often which
sense is live — is fixed by context, exactly the property the glyph layer
was supposed to remove. Add polysemy (one glyph, many related senses)
and the Sino-xenic false friends of §10c, and the historical record is:
logographs are a *compression* of meaning, not a *fixing* of it.

**10f. Do logographic tokens reduce LLM concept conflation? UNKNOWN.**
No measured study was found — in any venue, at any quality level — that
tests whether presenting ontology concepts as glyphs (or glyph+ID)
reduces LLM conflation/paraphrase drift versus word labels. The adjacent
measured literature is about *names vs no names*, and it points both
ways:

- **Names trigger parametric recall (the drift mechanism is real).**
  Entity-Anonymized Context Prompts (EACP): replacing entity names with
  placeholders raised context-faithful answers on a knowledge-conflict
  benchmark from 32.5% to 74.8% — surface forms pull memorized facts
  over provided context
  (https://lemma-public-asset.analemma.ai/online/fars/live/live_live_20260213/idea_9e1d02d3-c5a2-4801-b3b6-31cc5fda3c3a/main.pdf).
  **Grade: NARROWED** — the paper carries its own warning that it was
  produced by an automated research system; treat as a strong hint, not
  a banked result. Convergent signal: in anonymization studies, models
  *improve* on TruthfulQA when entity names are stripped (the names were
  the trap), reported in the anonymization literature surveyed below.
- **Opaque IDs cost LLMs capability.** A controlled graph-serialization
  study (19,044 responses, Llama-3.2-3B / Qwen2.5-3B) found human-readable
  identifiers beat numeric abstractions for context retention and QA
  accuracy — "optimal LLM reasoning requires a balance between structural
  rigidity and readability"
  (https://www.mdpi.com/2076-3417/16/19/9919). ARoG (AAAI 2026) exists
  precisely because replacing KG entities with semantically meaningless
  machine IDs breaks LLM retrieval — an abstraction layer has to rebuild
  the semantic bridge the names provided
  (https://en.papernotes.org/AAAI2026/llm_safety/privacy-protected_retrieval-augmented_generation_for_knowledge_graph_question_an/).
  A five-model × eleven-benchmark anonymization study (secondary summary
  surveyed; primary text not fetched) reports the stronger the model, the
  *larger* the anonymization penalty, with catastrophic drops on
  retrieval-grounded tasks: **NARROWED** pending primary verification.
- **Format alone shifts meaning.** EMNLP 2025 Findings, "When Format
  Changes Meaning": minor formatting changes produce semantic
  inconsistency in model outputs including GPT-4o — form and meaning are
  entangled in embedding space. PROVEN as a phenomenon; it supports the
  operator's premise that surface form is load-bearing, while saying
  nothing about which surface form is best.

**Net for §10:** the problem (word forms drift in LLM processing) has
measured support. The specific remedy (glyphs conflate less) has **no
measured support at all** — and the nearest measured results (10d, 10f)
lean against both pure numbers and, weakly, against logographs as the
transfer-optimal form. This is precisely the gap the queued benchmark
(§13) is designed to close.

## 11. Semantic Web / ontology engineering — the standards-level statement

**Claim:** the label/identity separation is settled standards practice.

**Verdict: PROVEN.**

In OWL/RDF, an entity's identity is its IRI. `rdfs:label` and the other
annotation properties are defined to have **no effect on the logical
semantics** — for reasoning purposes they are treated as not present.
Reasoners ignore labels entirely; entailments cannot change because a
label did. Tooling has converged on the same posture: Protégé now
defaults to minting UUID-based IRIs for new entities, with the
human-readable label carried as an annotation the editor *displays* in
place of the IRI. The stack the operator describes — opaque canonical
identity, words as views — is not a proposal in this world; it is the
water supply. What the Semantic Web never standardized is any glyph
layer between the IRI and the label: the human-facing rendering is, in
every mainstream tool, a word.

---

## 12. Verdict — does an established equivalent of the operator's stack exist?

The stack: **number = machine identity / Kanji-style glyph = compact
human+LLM-legible canonical form / word labels = per-language views,
never canonical.**

Layer by layer:

| Layer | Precedent | Grade |
|---|---|---|
| Number as canonical identity | Wikidata, OBO FP-003, SNOMED CT, WordNet/ILI, OWL IRIs | **PROVEN**, production, decades |
| Word labels as per-language views, never identity | OWL annotation semantics; Wikidata label model; SNOMED Descriptions | **PROVEN**, standards-level |
| Vectors for machine reasoning over concepts | TransE lineage | **PROVEN as projection**; DISPROVEN as identity |
| Glyph as canonical concept form | Leibniz (unbuilt), Bliss (niche + least-transparent), Isotype (helping language only) | **No production precedent; deployed attempts narrowed or failed** |
| Glyph reduces LLM conflation | — | **UNKNOWN** (no study exists) |
| The three-layer composition as a whole | — | **No established equivalent found** |

**Composition verdict: UNKNOWN — the composition appears open.** Every
layer except the glyph has an established, production-grade precedent,
and the number+label separation is as close to settled as anything in
knowledge representation gets. But no system found — historical,
standards, or production — runs the operator's middle layer: a
logographic glyph as the canonical *human-and-LLM-facing* form of a
concept, with numbers underneath and words demoted to views. The
composition's novelty is therefore genuinely unclaimed territory, which
under the estate's standing rule means: novelty **UNKNOWN** until
measured, not PROVEN by absence of a find (the searches above were broad
but a not-found is a statement about the searched corpus).

The honest shape of the bet: the glyph layer is the weak leg. Its
historical record is three failures-to-generalize (Leibniz unbuilt,
Bliss niche, Isotype auxiliary), its linguistic record shows glyphs
drifting and multiplying readings like words do, and the one controlled
LLM-era study of canonical surface forms picked romanization. Its
supporting evidence is real but thinner: per-character information
density (10a), the measured fact that surface form is load-bearing for
LLM behaviour (10f), and the unmeasured intuition that a glyph chosen
*per concept* — one concept, one glyph, no homophones, no inflection —
dodges the specific failure modes (polysemy, reading multiplicity,
false friends) that natural logography accumulated over millennia.
Natural kanji were never designed as a controlled ontology script; a
*designed* glyph set is a different artifact from the one history
graded. That distinction is the strongest available defence of the
layer — and it is, today, an argument, not a measurement.

## 13. Strongest counter-evidence, collected

1. **Glyph systems' adoption record is 0-for-3 at general scale**
   (Leibniz never built; Bliss failed as world language and sued its
   adopters; Isotype's inventor capped it at "helping language").
   Frege adds a fourth: even a *correct* non-word notation lost to a
   word-adjacent one. Notation ecosystems are won on learnability and
   network effects, and glyphs start behind on both.
2. **Glyphs drift.** Sino-xenic false friends (手紙, 愛人, 大丈夫, 汽車)
   are a millennium-long controlled demonstration that sharing glyphs
   does not pin semantics across communities. Drift is a property of
   *use*, not of alphabet vs logograph.
3. **Glyphs are ambiguous from inside.** Multiple readings per kanji
   (生 ≈ 12; 日 ×5 in one sentence) mean the glyph alone underdetermines
   even its sound, let alone a unique concept — context does the work,
   as with words.
4. **Numeric-ID systems still run on words at every human interface.**
   GO editors author by name; Protégé displays labels over IRIs;
   Wikidata humans search and cite by label+description; WordNet's
   human key is a lemma (`car.n.01`); Cyc chose meaningful names at
   1.5M-term scale on purpose. The number layer wins storage and
   identity; it has never won the authoring surface. A glyph layer is,
   in effect, a bid to finally win that surface — against this record.
5. **For LLMs specifically, stripping semantics costs capability.**
   Readable identifiers beat numeric ones in controlled KG-QA
   (MDPI study, §10f); meaningless MIDs break retrieval (ARoG);
   anonymization penalties grow with model strength. The drift the
   operator wants to kill and the capability he wants to keep flow
   through the same channel — the model's semantic priors on surface
   forms. EACP/TruthfulQA results show the priors also cause the
   failure. Both are measured; the trade-off curve between them is not.
6. **Bliss's learnability result generalizes uncomfortably:** symbols
   whose meaning isn't guessable must be memorized one by one — at
   ontology scale (10⁴–10⁶ concepts) a designed glyph set asks humans
   for a memorization load no natural script demands, because natural
   scripts cheat with phonetics. Kanji readers manage it via years of
   schooling and radical/phonetic decomposition; a new glyph ontology
   would need the same scaffolding or accept a small fluent population.

## 14. The experiment this survey cannot substitute for

No source found tests the operator's actual claim. The benchmark is
queued in `ALMANAC-QUEUE.md`: same ontology, three representations
(word labels / numeric IDs / glyph+ID), measured LLM conflation rate —
conflated concepts, paraphrase drift across turns, cross-lingual
consistency — plus the capability cost (QA accuracy) so the trade-off in
counter-evidence §5 is measured on the same runs, not traded as vibes.

---

*Sources: primary/fetched — OBO Foundry FP-003 and GO obsoletion practice
(GO PR #32157; GO evolution review, PMC3995153; Ashburner & Lewis GO
design paper); Wikidata data model documentation; SNOMED CT
specifications and implementation guidance; Petrov et al., NeurIPS 2023
(token premiums, FLORES-200); Ahia et al. 2023; Kallini et al., "False
Friends Are Not Foes" (arXiv HTML); Zhang et al., EMNLP 2026, "One Form
to Transfer Them All" (arXiv HTML); EMNLP 2025 Findings, "When Format
Changes Meaning"; MDPI Applied Sciences graph-serialization study;
ARoG, AAAI 2026 (via paper note, arXiv 2508.08785); EACP preprint
(auto-generated-research warning carried in §10f); AMR and UNL primary
descriptions; Blissymbolics AAC comparative literature; Neurath Isotype
writings; Leibniz characteristica scholarship; Sowa, conceptual graphs /
ISO Common Logic. Blog-grade tokenizer spot checks were used only as
directional colour in §10b and graded as such. No claim in this file
rests on a source weaker than its grade.*
