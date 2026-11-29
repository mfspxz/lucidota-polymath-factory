# DONTO-AUDIT — paper-and-site audit of Donto (substrate source inaccessible at audit date)

Date: 2026-11-29. Evidence base: `PRIOR-ART-VERIFY.md` (existence/claims pass).
Method: the AIagentOS/Intendant standard — pin artifacts by hash, grade every
claim against source as PROVEN / NARROWED / DISPROVEN / NOT-IN-SOURCE, and let
the DIFF carry the weight. Grades below distinguish three evidence tiers
throughout: **[CODE]** inspected source · **[PAPER]** the systems paper's own
text · **[SITE]** donto.org public surfaces. A claim graded on [PAPER] alone
is a claim about what the paper says, not about running code.

---

## 0. The repo problem — headline finding

The audit was briefed against `github.com/thomasdavis/donto`. **That repo is
not publicly accessible on 2026-11-29:**

- GitHub API `GET /repos/thomasdavis/donto` → 404; `GET /repos/thomasdavis/donto/commits/HEAD` → 404.
- Web fetch of `https://github.com/thomasdavis/donto` → HTTP 404.
- `git ls-remote https://github.com/thomasdavis/donto.git` → auth challenge
  (GitHub's response for private-or-nonexistent).
- The author's full public repo list (231 repos, 3 API pages) contains exactly
  one donto repo: `thomasdavis/donto-embed-worker`. No `donto`.
- No Wayback Machine snapshot of the repo page exists.
- The systems paper itself cites **no repository URL** for donto (its only
  GitHub reference is to pgvector, ref [15]).

The verify lane saw the repo "active (commits visible in search index)" hours
earlier the same day. Search indexes lag; the repo may have gone private,
been renamed, or been deleted in between. Either way, the consequence is the
same and it is itself the audit's first result: **Donto's substrate source —
22 claimed Rust crates, 127 claimed SQL migrations, 80 claimed invariant
suites, 23 claimed Lean 4 modules — cannot be inspected by a third party
today.** Every mechanism grade below therefore rests on the paper's text,
the live site's claims, and the one public code artifact that exists.
Donto's openness is currently unverifiable, and its numbers remain
single-source (the author), exactly as the verify pass conceded.

### Artifacts pinned

| Artifact | Pin |
|---|---|
| Systems paper PDF (donto.org/pdfs/donto-paper-2026-06-03.pdf) | 417,915 B · sha256 `78f4718b5fd0cf08ff3526077760a7a949208e3e7e57eb91f5b942b7eca7b3db` |
| thomasdavis/donto-embed-worker @ main | HEAD `770a1104ceaf0e48d4b7785fb393818c4f07d5f3` (2026-06-10) · tarball sha256 `69f4de263e1394f9eb38e2b0ff8ccf62d809331a055e760dc2ddb27f01315abd` |
| donto.org homepage | crawler copy dated 2026-10-14 (45 days stale at audit time; counters are that crawl's) |
| Substrate repo | **inaccessible** (see above) |

Local copies: `~/workspace/donto-src/` (paper + embed-worker only).

### Licence

**No licence is readable anywhere.** The substrate repo is inaccessible; the
embed-worker repo has **no LICENSE file** (GitHub licence endpoint → 404),
so it is all-rights-reserved by default. Consequence for the harvest list in
§9: every mechanism is to be **re-implemented from the paper** (the paper is
a published specification; its designs are harvestable as ideas), and **no
Donto code — including the 67-line embed-worker — is copied**.

---

## 1. Paraconsistent hold — contradictions coexist; identity as reversible hypothesis; typed argument graph

**Grade: NARROWED** — fully specified in [PAPER]; mechanism unverifiable in
code; exercised at demonstration scale by the author's own numbers.

What the paper specifies (§II-D/E, §V-B):

- Polarity π (+ assert / − deny) and maturity µ are packed into a `smallint
  flags` column on `donto_statement`; a claim and its denial may both be live
  (Property 4).
- The argument graph (support / rebut / undercut / qualify) and the identity
  layer (edges, proposals, clusters) are **separate tables**; identity is
  never a row merge (Property 3), only a query-time expansion.
- One worked production example (Table VII): casualty counts 11 vs "over 100"
  held live under one subject, joined by an explicit `countDiscrepancyWith`
  claim.

The narrowing, from the paper's own tables (I, V, VI): **2,433 argument edges
and 122 identity edges over 39,570,770 statements** — the contradiction layer
is ~0.006% populated, and the paper says so itself ("currently lightly
exercised", §II-E; "genuinely under-exercised and its accuracy correspondingly
unmeasured", §VIII-A). The mechanism is real as a design and demonstrated on
at least one real contradiction; as a working discipline over the corpus it
is, by the author's account, mostly dormant — starved, he argues, by the
lexical join key the embedding fabric now replaces.

In code: **NOT-IN-SOURCE.** No substrate code is accessible in which the
argument-graph write path, the polarity handling, or the identity clustering
can be inspected.

## 2. Evidence-first write-time invariant — enforced at write, or conventional?

**Grade: NARROWED** — the invariant is weaker than its slogan, its corpus
coverage is 2.22%, and its enforcement mechanism is never specified.

Three findings, all [PAPER]:

1. **The invariant is disjunctive.** Property 1 (§II-E): every statement
   either carries ≥1 evidence link **or** is explicitly marked
   hypothesis-only with confidence < 0.95. The homepage's I1 says the same
   ("…or an explicit hypothesis flag — the single write-time gate"). So the
   enforced claim is not "every claim anchored" but "no *high-confidence*
   claim unanchored."
2. **Coverage is 2.22%.** 1,886,580 evidence links anchor 877,648 distinct
   live statements of 39,570,770 (Tables I/V; §V-C). The paper attributes
   this to "historical bulk imports that predate strict enforcement of
   invariant I1" — i.e., enforcement is claimed to be strict *now*, over a
   corpus that mostly predates it. What fraction of the remaining 97.78%
   carries the hypothesis flag (vs. being simply unanchored) is never stated.
3. **No enforcement mechanism is described.** Where the paper has a real
   database constraint it names it (the object XOR is "enforced physically
   by a check constraint", §II-A; btree_gist exclusion for ranges, §V-A).
   For I1 there is no named constraint, trigger, or API check — and §V-B
   states the neighbouring invariant I3 is "realized procedurally rather
   than declaratively," which is the paper's own phrase for *code
   convention, not database guarantee*. The reasonable reading is that I1
   lives in the dontosrv write path the same way: enforced by the service,
   bypassable by anyone with DB access, unverifiable without the source.

**Unanchored-write test: NOT RUN.** The substrate suite is inaccessible, and
the only public write surface is the author's live production API
(memories.apexpots.com) — writing probe claims into a third party's
production knowledge base was not attempted and should not be without his
consent. The honest answer to "what happens on an unanchored write" is:
the paper promises rejection-or-hypothesis-flagging; no accessible artifact
lets a third party observe it.

## 3. Bitemporal quads — storage shape in the Postgres schema

**Grade: PROVEN as specified [PAPER]; NARROWED on enforcement.**

The schema is described at falsifiable detail (§II-A/B, §V-B):

- One row of `donto_statement` per statement: `statement_id uuid`, `subject
  text`, `predicate text` (freely minted), `object_iri text` XOR
  `object_lit jsonb` (CHECK constraint `(object_iri IS NOT NULL) <>
  (object_lit IS NOT NULL)`), `context text`, `tx_time tstzrange`,
  `valid_time daterange`, `flags smallint` (polarity, maturity, hypothesis),
  `content_hash bytea` (idempotent ingest key).
- Live ≡ `upper(tx_time) IS NULL`; that predicate is "the spine of the
  system," pushed byte-for-byte into partial indices and materialized views.
- Evidence chain as separate relations: `donto_evidence_link`, `donto_span`,
  document/revision chain to SHA-256 content-addressed blobs (pgcrypto, then
  offloaded to object storage).
- Scale shape: 34 GB total for the statement relation; full seq scan ≈ 34 s.

The narrowing is again the paper's own: I3 (never DELETE) is "realized
procedurally rather than declaratively" — retraction/supersession close
`tx_time` by service code; nothing at the database layer prevents a DELETE.
Append-only is a property of dontosrv's behaviour, not of the store. And the
127 migrations that would let anyone check the DDL are behind the
inaccessible repo: the schema above is the paper's *description* of the
schema, graded as such.

## 4. Predicate alignment — embedding fabric + three-signal engine

**Grade: DESCRIBED AND REPORTED-MEASURED in [PAPER]; implementation
NOT-IN-SOURCE. Recall figures are the author's, from a silver-label
study with self-flagged selection bias; NARROWED on completeness and
precision.**

This is the most substantively documented claim in the paper (§IV):

- **Fabric**: one bge-small-en-v1.5 (384-dim) vector per join-relevant
  object, stored in pgvector 0.8.2 columns (e.g.
  `donto_predicate_embedding(iri, embedding vector(384), model, updated_at)`),
  HNSW under `vector_cosine_ops` (index DDL printed in §V-C), model column
  permitting incremental re-embedding.
- **Engine**: scheduled loop (Algorithm 1) — cursor over changed symbols →
  embed → lexical neighbourhood (pg_trgm ≥ τlex 0.30) ∪ semantic
  neighbourhood (HNSW top-k ≥ τsem 0.60) → LLM adjudication **only on
  borderline pairs**, assigning a typed relation {exact_equivalent,
  inverse_equivalent, sub_property_of, close_match, decomposition,
  not_equivalent}; negatives recorded so pairs are never re-proposed.
- **Governance on every alignment**: `review_status` born `candidate`, plus
  three independent flags — `safe_for_query_expansion`, `safe_for_export`,
  `safe_for_logical_inference` — the factoring that lets recall be liberal
  and inference strict.
- **Closure**: materialized into `donto_predicate_closure` with propagated
  confidence and a `swap_direction` flag (odd number of inverse edges on the
  path), so expansion rewrites subject/object roles correctly; rebuilt, not
  mutated, each cycle. 95 cycle runs logged 2026-04-30 → 2026-06-03.
- **Measurement**: silver-label study, Table IV — semantic candidate
  generation recalls 99.7% of 9,541 accepted alignments vs 66.4% lexical;
  33.6% semantic-only. The paper flags the selection bias itself (labels
  produced by a lexically-dominated engine ⇒ 66.4% is an upper bound).

Narrowings, all author-admitted: the predicate fabric was **262,896 of
989,550 predicates (26.6%)** backfilled at measurement; of 18,475 accepted
alignments, **18,080 are close_match** and only 292 exact_equivalent — the
closure is broad and shallow; **alignment precision against a gold standard
is unmeasured** (§VIII-A: "the single most important piece of missing
evidence"); LLM adjudication throughput/cost/drift uncharacterized (§VIII-B).

Peripheral [CODE] corroboration from the one public repo: the embed-worker
(67-line Python, HEAD `770a1104…`) confirms the fabric's operating periphery
— BAAI/bge-small-en-v1.5 at 384-dim, lease targets `memory_chunk` /
`predicate` / `entity`, server-side disjoint leasing — matching the paper's
model and tiering. It contains no alignment, closure, or adjudication code.

## 5. Policy layer — DontoQL POLICY ALLOWS, invariants I2/I6

**Grade: NARROWED** (confirming the verify pass, now from the paper's full
text).

- In the paper, "policy" appears exactly three times, none of them
  governance: the candidate-generation **union policy** (§IV-A) and the
  **tiered embedding policy** (§IV-B, §VI-D). There is no POLICY ALLOWS, no
  I2, no I6, no restricted-source handling anywhere in the systems paper.
- The policy surface exists [SITE]: homepage invariants I2 ("No restricted
  source without policy — unknown policy defaults to restricted-pending-
  review") and I6 ("Governance propagates — derived claims inherit the most
  restrictive policy of their sources"), and DontoQL's `POLICY ALLOWS
  read_content` clause in the worked example query (homepage §05, crawl
  2026-10-14).
- Enforcement location: **NOT-IN-SOURCE.** Whether POLICY ALLOWS is a
  planner-level filter in dontosrv, a row-level-security policy in
  Postgres, or a site mock-up cannot be determined from any public artifact.

I6 is, on paper, the most interesting governance idea in the whole system
(most-restrictive-policy inheritance across derivation) — and it is the one
with the least public substance behind it.

## 6. The 39,570,770 statement figure

**Grade: author-reported only — NOT REPRODUCIBLE from any public artifact.**

- Provenance [PAPER]: "counts were obtained by direct aggregation over
  donto_statement and its companion tables on 2026-06-03" (§VI) against the
  author's private live deployment. No benchmark code, query set, data
  export, or reproduction package exists in any accessible artifact (the
  embed-worker repo contains none; there is no other public repo).
- The paper is candid about the soft spots: the ~4.1M distinct-subject
  figure "is the one headline figure not re-verifiable in interactive time"
  (Table I footnote); the homepage counter has since moved to 47.5M+
  (2026-10-14 crawl) and the author's resume to "42M+" — a moving,
  author-maintained number with no pinned snapshot a third party can check.
- Internal consistency of the paper's arithmetic does hold (Tables I/V/VI
  agree with each other; 736,670/989,550 = 74.4%; 877,648/39,570,770 =
  2.22%). The figure is coherent; it is simply single-source. Carry it as
  author-reported, never as a benchmark.

## 7. Test suite

**Grade: NOT-IN-SOURCE; DB-backed execution additionally BLOCKED-ENV on
this box.**

- Claimed [SITE]: "80 dedicated invariant test suites in CI," 22 Rust
  crates, 67 API routes, 127 SQL migrations, 23 Lean 4 modules (homepage
  §§03/10). None of it is inspectable: no CI configuration, no test file,
  no crate is publicly reachable.
- Counted in the only public repo (embed-worker): **0 tests** (4 files:
  worker.py, entrypoint.sh, Dockerfile, README).
- Environment check on this box: **no PostgreSQL is installed** (no `psql`,
  `postgres`, `pg_ctl`, or `/usr/lib/postgresql`) — so even if the substrate
  source reappears, its suite cannot run here until Postgres 16 + pgvector +
  pg_trgm + btree_gist are provisioned. Recorded as BLOCKED-ENV with that
  exact requirement; no runs were faked or approximated.
- The Lean 4 layer (23 modules / "62 theorems" per the author's resume)
  remains, as the verify pass graded it, author-attested only; nothing in
  the paper or any public artifact lets a third party check a single proof.

---

## 8. THE DIFF — Donto vs the estate

Every asymmetry carries a source pointer on both sides. "Estate" = Mneme /
Hypertimeline, graphapp, Wreck, proof-ledger as they exist locally today;
design-stage estate items are labelled as such rather than dressed as code.

### 8.1 What Donto has that the estate lacks

| # | Asymmetry | Donto side | Estate side |
|---|---|---|---|
| D1 | **Evidence anchoring as a write-time invariant with a full evidence-chain schema** — fact → evidence link → span (surface text + char offsets) → document revision → SHA-256 content-addressed blob; the only escape is an explicit hypothesis flag with a confidence cap (< 0.95). | Paper Def. 4, Property 1 (§II-C/E); relations named in §V-B/C. (Enforcement procedural + coverage 2.22% — §2 above.) | Mneme has the tables but not the gate: `assertions` and `assertion_evidence` exist in the Hypertimeline schema, but nothing requires ≥1 evidence row per assertion — the FK runs evidence→assertion and the assertion row is complete without one (schema in `state-2026-11-18.sqlite`: `assertions`, `assertion_evidence` DDL). No write-path check found in the memory-system crates. Anchoring is estate *convention*, Donto's stated *invariant*. |
| D2 | **Bitemporal as a storage primitive** — valid-time and transaction-time as native range columns on every statement, with a single live predicate (`upper(tx_time) IS NULL`) pushed into partial indices and views. | Paper §II-B, §V-B (column table; "the spine of the system"). | Estate time is metadata, not storage shape: Hypertimeline keeps `timestamps` + `timestamp_assertions` as separate link tables; graph edges carry no valid/tx ranges; graphapp's journal is tick-ordered (one time axis). No estate store can answer as-of-τ natively. |
| D3 | **Predicate alignment as a shipped, measured engine** — three-signal candidate generation + typed adjudication + materialized closure with direction flags, run on a schedule against a ~1M-predicate vocabulary, with a published recall study. | Paper §IV (Algorithm 1, Tables III–IV, closure §IV-D). | The estate's reconciliation is exact-key: connected components over duplicate `(source_id, type)` groups (547 groups / 16,621 extra nodes — kernel-bench PLAN). Embeddings exist in Mneme over *chunks*, but there is no alignment closure over *predicates*, no typed relation set, no adjudication stage. The estate dedups content; it does not align vocabulary. |
| D4 | **A query surface with governance and identity as first-class clauses** — DontoQL: `POLICY ALLOWS`, `IDENTITY_LENS` (strict/cluster/transitive per query), `PREDICATES EXPAND`, `ORDER_BY contradiction_pressure`. | Homepage §05 incl. worked query (crawl 2026-10-14). Enforcement NOT-IN-SOURCE (§5). | No equivalent: estate querying is SQL + per-tool ad-hoc code. Identity lenses and contradiction-ordered retrieval have no estate counterpart at any layer. |

### 8.2 What the estate has that Donto lacks

| # | Asymmetry | Estate side | Donto side |
|---|---|---|---|
| E1 | **Deterministic execution with a verifiable journal** — a tick substrate whose journal is a SHA-256 hash chain (`prev_digest` → `digest`), independently re-verifiable (`verify_chain`), with bit-identical digests across sequential and parallel backends, measured. | graphapp `src/journal.rs:39,121` (JournalRecord, verify_chain), `src/engine.rs` tick loop; determinism measured in the build report incl. under overflow probes (red-team P5–P7 repelled). | Donto has no deterministic-execution claim anywhere: its one semantic signal that reads usage — LLM adjudication — is called out in its own §VIII-B as "the only non-deterministic signal," with drift across model versions an open concern. Its alignments are therefore not reproducible by construction. |
| E2 | **A four-valued evidence state under ternary public verdicts** — Neither (no evidence) vs Both (conflicting evidence) kept distinct underneath, with the discipline that a seam Δ is not automatically a contradiction (different times/scopes/abstractions must be ruled out first). | Design-stage, labelled honestly: `WRECK-MERGE-DESIGN.md` §3.3 (four-valued underneath, journal records the four-valued state) + `WRECK-MERGE-ADDENDUM-1.md` (operator's table; contextual-identity rule). Shipped ternary substrate beneath it: Mneme `assertions.state` CHECK (proven/claimed/unknown/disproven). | Donto's state model packs polarity + maturity + hypothesis into one flags column (paper §V-B); contradiction is represented *relationally*, by argument edges — 2,433 of them over 39.5M statements (§1). There is no per-proposition Neither/Both distinction: an unexamined claim and a contested claim are not separated in its state space. |
| E3 | **Governed merge selection exists as shipped code in Wreck's own domain (wreck-governor)**; no equivalent authority exists yet for Mneme entity merges — that is the WRECK-MERGE design, unbuilt. | `~/workspace/wreck/wreck-governor/src/lib.rs:1` ("the deterministic merge authority"), `:17-26` (merge port, decision outcomes); wreck-graph/wreck-protocol alongside. | Donto has no merge authority *by design*: identity is query-time-only and no write-side operation ever collapses two entities (Property 3). This is a philosophical divergence, not an oversight — Donto defers all resolution to reads, forever; Wreck governs resolution at write time. Donto declines write-side merges by design (Property 3); whether governed write-side merging is better is a position, not a measured result. |
| E4 | **Cryptographically signed receipts** — deliverables and ledger entries carry Ed25519 signatures verifiable against a pinned public key; verification does not trust the artifact's own say-so. | proof-ledger `rs/src/wsign.rs:1,26` (mandatory Ed25519 work-signing, ed25519-dalek); signed artifacts throughout the factory's output (.sig files beside reports). | Donto's integrity story is content addressing (SHA-256 blobs, paper §II-C) and I10 "reproducible releases" as named query + manifests [SITE]. No signatures appear anywhere in the paper: nothing in Donto lets a third party verify *who* asserted a release or that a manifest is the author's — the self-asserted-trust shape the estate's trust-anchor sweep (CLASS-TRUST-ANCHOR.md) exists to kill. |
| E5 | **Independent differential verification as method** — claims settled by executing independent implementations against each other and against from-the-math references, with negative results kept. | DIFF-PAGERANK.md: four PageRank implementations, three distinct fixed points, found only by differential execution; REDTEAM-WAVE2 + errata. | Donto's evidence is single-implementation and single-author throughout: its recall study's silver labels are "the engine's own accepted alignments" (paper §VI-E admits the bias), its latency figures are n=1 on the co-resident box, and no external reproduction exists (§6). |

### 8.3 Net read

Donto is ahead on the **knowledge-store** axis: evidence-chain schema,
bitemporal storage, and a predicate-alignment engine are designed, and by
its paper's internal evidence deployed, at a level the estate has not
built. The estate is ahead on the **execution-and-proof** axis:
determinism, governed merging, signed receipts, and differential
verification have no Donto counterparts — several by Donto's explicit
design choice (never merge, adjudicate with an LLM). The systems are not
substitutes; they are strong on opposite halves of the combination. The
difference observed between these two systems: Donto's paper
describes evidence-anchored, bitemporal storage the estate has not
built; the estate has deterministic execution with a verifiable
journal, signed receipts, and differential testing that Donto's
public materials do not show. Whether that combination is novel
against the wider literature is not established by this audit.
Separately: none of Donto's quantitative claims can currently be
checked by a third party.

---

## 9. Harvest list — ranked, re-implement-from-paper only

Licence position (§0): no Donto licence is readable; the only public code
is unlicensed. **Nothing below is copied.** Each item is a mechanism
specified in the published paper, to be re-implemented in estate code —
the same rule applied to HVM4.

1. **Evidence-chain + write-time anchoring invariant for Mneme assertions.**
   Span (text + char offsets) → revision → SHA-256 blob chain, with the
   hypothesis-flag + confidence-cap as the only unanchored escape, and a
   coverage metric reported like Donto's 2.22% — honestly, as a number to
   raise. Addresses D1; ranked first in this list, not measured against the other gaps. (Paper Def. 4, Prop. 1.)
2. **Alignment governance factoring: born-candidate review status + three
   independent safety flags** (query-expansion / export / logical-
   inference). Ranked first here because it is small, self-contained, and applies to reconciliation output the estate already produces — a judgement, not a measurement —
   it is exactly the estate's "liberal where error is cheap, strict where
   it is expensive" instinct, factored into data. Applies to entity
   reconciliation output and any future predicate alignment. (Paper
   Def. 5, §III-D, §IV-D.)
3. **Closure materialization with `swap_direction`** for any alignment/
   equivalence work: precompute the transitive closure with per-member
   relation + propagated confidence + inverse-parity, rebuild-don't-mutate.
   (Paper §IV-D.)
4. **Bitemporal columns on assertions/edges** — two range columns + the
   `upper IS NULL` live convention + as-of views. Cheap in SQLite; buys
   D2 and makes the identity graph's contested claims time-addressable.
   (Paper §II-B, §V-B.)
5. **Tiered embedding policy** — embed join surfaces (predicates,
   entities) fully and continuously; statements opt-in per active context.
   Matches the estate's embedding economics (NIM routing) and Donto's
   disk arithmetic (≈1.5 KB/vector ⇒ statements are the tier you cannot
   afford whole). (Paper §IV-B, Table VIII.)
6. **Contradiction-pressure / paraconsistency-density rollups** as
   maintained aggregates per context — a standing "where is this graph
   contested" metric for the identity graph and Organeyes. (Paper §V-D;
   homepage `ORDER_BY contradiction_pressure`.)

**Explicitly not harvested:**

- **LLM adjudication as the relation-typing authority.** Non-deterministic,
  precision-unmeasured even by its author (§VIII-A/B), and on the read path
  of every aligned query. It violates the estate's determinism doctrine;
  if adjudication is ever adopted, it belongs in a governed, receipted,
  replayable form Donto does not have.
- **The emit-free untyped write path wholesale.** Donto accepts anything
  and organizes later; the estate's standing invariant — anything a writer
  accepts must be recoverable by its reader, and recovery must never
  silently destroy valid evidence — cuts the other way. The anchoring
  invariant (item 1) is the part worth taking; the absence of write-time
  structure is not.
- **Procedural-only append-only.** If the estate adopts bitemporality
  (item 4), the no-delete property should be enforced declaratively
  (triggers/constraints), not by service convention — Donto's §V-B
  admission is the cautionary text.

---

## Appendix — claim grade summary

| Claim | Grade | Basis |
|---|---|---|
| 1. Paraconsistent hold + argument graph + identity-as-hypothesis | NARROWED | [PAPER] fully specified; 2,433 + 122 edges over 39.57M statements (author's tables); code NOT-IN-SOURCE |
| 2. Evidence-first write-time invariant | NARROWED | [PAPER] disjunctive invariant (anchor OR hypothesis < 0.95); 2.22% anchored; enforcement mechanism unspecified; unanchored write NOT RUN (no suite; live API not probed) |
| 3. Bitemporal quads in Postgres schema | PROVEN as specified / NARROWED on enforcement | [PAPER] §V-B column-level detail; I3 procedural not declarative (author's words); DDL NOT-IN-SOURCE |
| 4. Predicate alignment (fabric + three-signal engine) | PROVEN (recall level) / NARROWED (completeness, precision) | [PAPER] §IV + Algorithm 1 + Table IV; fabric 26.6% backfilled; precision unmeasured; periphery corroborated by [CODE] embed-worker |
| 5. Policy layer (POLICY ALLOWS, I2/I6) | NARROWED | Absent from [PAPER] (3 unrelated "policy" hits); present [SITE] only; enforcement NOT-IN-SOURCE |
| 6. 39,570,770 statements | Author-reported only | [PAPER] direct aggregation on private deployment; no reproducible artifact; internally consistent arithmetic |
| 7. Test suite | NOT-IN-SOURCE + BLOCKED-ENV | [SITE] claims 80 suites; public repos contain 0 tests; no PostgreSQL on this box (exact requirement: PG16 + pgvector + pg_trgm + btree_gist) |
| Repo openness ("public source") | DISPROVEN at audit date | API/web 404, absent from author's 231-repo list, no Wayback snapshot; verify lane's sighting was search-index only |

## Operator corrections (2026-11-29 03:37 CST — supersede the phrasings above where they differ)

1. Repository accessibility is DISPROVEN at audit time. Historical openness
   remains UNKNOWN — the repo may have been public earlier; only its present
   inaccessibility is established.
2. The 0.006% figure is argument-edge DENSITY relative to statement count,
   not statement coverage. It must not be read as "0.006% of statements are
   covered by the argument layer."
3. Procedural enforcement is explicitly admitted by the author for the
   NO-DELETE invariant. Enforcement of the EVIDENCE invariant (I1) is
   UNSPECIFIED — not proven procedural, not proven declarative.
