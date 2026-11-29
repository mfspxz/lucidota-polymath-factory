# ROUND 1 — Organeyes + Organeyes Oneshot (BASELINE + CAPTURE — dogfood results are not in this file)

Date: 2026-11-29. Protocol: polymath-factory PROGRAMME.md, BASELINE + CAPTURE +
DOGFOOD steps only. **No code was changed this round.** All builds/tests ran
under systemd (agent-ancestry exec fault); the box rebooted once mid-run and
the test unit was relaunched against the surviving `target/`.

## 1. Source census

Copies found in the estate:

| Copy | Location | Identity |
|---|---|---|
| Bare mirror (CHOSEN) | `~/workspace/github-repo-copy/staging/mirrors/lucidota-organeyes.git` | HEAD `51cbe63574d7eb81a16773efa1a7df826dad4fdc` — **exactly the paste's commit 51cbe63** |
| Bare mirror, Oneshot (CHOSEN) | `…/mirrors/lucidota-organeyes-oneshot.git` | HEAD `251737ac091d3b8fe73fc453e3617bece0e20d2b` |
| Packed tars of both | `…/staging/packed/*.git.tar` | same mirrors, packed form |
| Backup bundles (2026-10-11) | `~/workspace/backups/20261011T033259Z/git/organeyes{,-oneshot}.bundle` | same era |
| `organeyes-machine.git` mirror | `…/staging/mirrors/` | different project (initial commit ad1de92), not this component |
| Wave receipts only | `~/workspace/full-send/waves/organeyes-w*` | work-order history, no source tree |

Working copies cloned (local, no network) to
`~/workspace/polymath-factory/work-r1/organeyes` and `…/organeyes-oneshot`.
`github_heads.json` independently records the same HEAD shas. The chosen
mirrors are the most complete copies and the only ones matching the audited
commit — that is why they are the baseline.

## 2. BASELINE

**LOC method:** `wc -l` over every `*.rs` file under `src/` (there are no
`.rs` files under `tests/` — all tests are inline `#[cfg(test)]` modules, so
totals include inline test code). Counted 2026-11-29 on the clones above.

| Crate | src LOC | Files | `#[test]` fns (static count) |
|---|---|---|---|
| Organeyes | **9,213** | 14 | 164 |
| Organeyes Oneshot | **3,196** | 8 | 37 |

Per-file (Organeyes): model.rs 1,855 · lanked.rs 1,765 · adversarial.rs 975 ·
main.rs 743 · finding_log.rs 737 · store.rs 593 · judge.rs 560 · board.rs 418 ·
analytics.rs 405 · query.rs 381 · verdict.rs 356 · digest.rs 239 ·
behavior.rs 126 · ingest.rs 60.

**Test runs** (runner: `work-r1/run/run-tests.sh`, unit `organeyes-r1`,
log: `work-r1/run/test-output.log`):

```
Organeyes:  running 164 tests — test result: ok. 164 passed; 0 failed; 0 ignored (0.05s)
Oneshot:    running 37 tests  — test result: ok. 37 passed; 0 failed; 0 ignored (0.02s)
```

### Verdicts on the selection paste's claims

| Claim | Verdict | Evidence |
|---|---|---|
| Organeyes 164/164 standalone tests | **PROVEN** | verbatim cargo output above; static `#[test]` count also 164 |
| Oneshot 37/37 standalone tests | **PROVEN** | verbatim cargo output above; static count also 37 |
| Commit 51cbe63 | **PROVEN** | mirror HEAD = 51cbe63574d7… |
| "No external dependencies" | **DISPROVEN as stated** | Cargo.toml: anyhow 1.0.104, clap 4.6.7, serde 1.0.229, serde_json 1.0.152, sha2 0.11.0 (Oneshot: same family + hex). What is true: **no graph/algorithm crates — every graph algorithm is hand-rolled on std** |
| Four `Layer` variants | **PROVEN** | `Layer` = Human / Technical / Jurisdictional / Market (model.rs) |
| Rust | **PROVEN** | edition 2024 (Oneshot: 2021) |

Test distribution (Organeyes, `#[test]` per file): model 46, adversarial 39,
finding_log 17, lanked 13, judge 10, store 7, verdict 7, analytics 6, query 6,
digest 4, behavior 4, board 3, ingest 2. Known-answer oracle on disk:
`tests/fixtures/known-answer.jsonl` + `known-answer.answers`, plus
`malformed.jsonl` and `hostile-labels.jsonl` fixtures.

## 3. CAPTURE — capability surface the tests pin down

**Domain model (closed vocabularies, validated at ingest, no coercion):**
6 node types (`person product company finding channel contact_point`, ids are
`type:slug`, canonicalized), 26 relations (`RELATIONS`, model.rs:145), 4
layers, 6-level confidence order (confirmed > likely > plausible > argued >
speculative > unverified). Edge identity is derived, never supplied:
`edge:<sha256>` of the (from, rel, to) triple; every edge requires a
non-empty `sources[]` of `SourceRef { report_path, claim_ref, retrieved_at }`.

**CLI (17 subcommands + Lanked plugin):** ingest, query (BFS
reachability/neighborhood), gaps, chains (leverage chains), brief, log
(hash-chained finding log: add/verify/list/export), layers, leverage
(betweenness), friction (cut vertices), path (shortest path), board (HTML
render + receipt), verify (digest/log/re-run chain), validate
(fail/warn severities), export-graph (panopticon JSONL, round-trips),
lanked (CRM plugin).

**Library-level surfaces:** deterministic analytics with content-addressed
outputs (digest.rs: graph SHA-256 + algorithm + code version on every
result) and per-claim verdicts (verdict.rs: ClaimVerdict over the evidence
under each number). The only non-deterministic surface is judge.rs — two
LLM judgment points behind a `Judge` trait, `NullJudge` default; behavior.rs
logs every judge call. Everything else is pure functions over the store:
same graph + same query = same answer.

## 4. CAPTURE — reusable primitives (comparison surface for graphapp)

**Liftability headline: neither crate has a `lib.rs`. Both are binary crates;
every primitive below is a module inside a bin crate and cannot be depended
on as a library today.** Lifting any of it means (a) extracting a lib target
or (b) copying module files. Module-level dependency notes say which is easy.

### 4.1 Graph representation

**Organeyes** (`src/store.rs:16`, `src/model.rs:432,779`):

```rust
pub struct GraphStore {
    pub nodes: HashMap<String, Node>,
    pub edges: Vec<Edge>,
    #[serde(skip)] out_adj: HashMap<String, Vec<usize>>, // from_id -> indices into edges
    #[serde(skip)] in_adj:  HashMap<String, Vec<usize>>, // to_id   -> indices into edges
}
pub struct Node { pub id: String, #[serde(rename="type")] pub node_type: NodeType,
                  pub label: String, pub layer: Layer,
                  pub attrs: HashMap<String, serde_json::Value> } // attrs serialize BTree-sorted
pub struct Edge { pub id: String, // derived: "edge:<sha256(from,rel,to)>"
                  pub from: String, pub to: String, pub rel: String, // String, gated vs 26-word vocab
                  pub sources: Vec<source::SourceRef>, pub attrs: HashMap<String, serde_json::Value> }
```

- Edge storage is a single `Vec<Edge>`; adjacency is **index-into-Vec**
  (`Vec<usize>` per node), rebuilt by `rebuild_index(&mut self)` after
  deserialization — adjacency is never serialized.
- Accessors return fresh Vecs of references:
  `pub fn node(&self, id: &str) -> Option<&Node>`,
  `pub fn out_edges(&self, id: &str) -> Vec<&Edge>`,
  `pub fn in_edges(&self, id: &str) -> Vec<&Edge>` — O(degree) per call.
- Ingest: `pub fn ingest(nodes_path: &Path, edges_path: &Path) -> Result<Self>`
  (file-based, validates everything at the boundary);
  `pub fn from_parts(nodes: Vec<Node>, edges: Vec<Edge>) -> Self` (test backdoor).
- Depends on: model.rs + anyhow + serde/serde_json. **Independently
  liftable as a module pair (model+store) with only those deps.**

**Oneshot** (`src/store.rs:5`, `src/model.rs:9,218,230`):

```rust
pub struct GraphStore { pub nodes: HashMap<NodeId, Node>, pub edges: Vec<Edge> } // NO adjacency index
pub struct NodeId(pub String); // newtype
pub struct Edge { pub id: String, pub from: NodeId, pub to: NodeId,
                  pub rel: Relationship,               // typed enum, not String
                  pub confidence: Confidence,          // first-class field (Organeyes: inside attrs)
                  pub sources: Vec<SourceRef> }
```

- `out_edges`/`in_edges` are **linear scans**: 
...[truncated 12286 chars]

---

## COMPLETION APPENDIX — sections 5–7 regenerated 2026-11-29 (truncation recovery)

The original write of this file was interrupted: at the start of this
completion session the file on disk measured 7,781 bytes / 144 lines,
sha256
`74c9d06241337c36d6b780b2669b9d2d92d2fc7963cb3ec0ca0e22ba9292e863`,
ending mid-sentence in §4.1. **Integrity note:** before this appendix was
appended, the pre-existing content was rewritten by a concurrent process
outside this session — the title line no longer matches the session-start
read and a literal read-elision marker (`...[truncated 12286 chars]`) is
baked into the text at the §4.1 break. No prefix of the current file
reproduces the original hash, and no second copy of the original bytes
was found (bounded search of polymath-factory / full-send / backups).
Sections 1–4.1 above are therefore as-found at append time, **not**
byte-exact against the original hash; the original hash is recorded here
so the loss is on the record. Sections 5–7 below were **regenerated from
fresh runs this session** (unit
`organeyes-regen`, script `work-r1/run/run-dogfood-regen.sh`, outputs in
`work-r1/dogfood/out2/`; the original run's `out/` artifacts were not
overwritten). Every number below is from these runs; where a number differs
from the originally reported one, both are stated and the difference is
left unresolved.

## 5. DOGFOOD — Organeyes vs the Mneme knowledge graph

Extract (inputs reused from the original round; `run/extract_mneme.py`,
deterministic; line counts re-verified by `wc -l` this session):
78,817 nodes; the DB holds 119,279 knowledge-graph edges, of which the
relabel kept 77,513 (24,003 dropped as dangling — exactly the known
object-dangling count — and the remainder dropped as duplicate
(from, rel, to) triples after relabelling). Raw-vocabulary sample:
2,000 nodes / 121 edges. Bounded core: 1,500 nodes / 824 edges.

### 5.1 Boundary test — raw vocabulary refused

```
$ organeyes ingest --nodes raw-nodes.jsonl --edges raw-edges.jsonl
Error: node line 1: unknown type 'document'
rc=1, wall 113 ms
```

PROVEN again, verbatim: Organeyes is a closed-domain org mapper (6 node
types, 26 relations, §3). The estate's actual graph vocabulary is rejected
at the first line. It cannot ingest Mneme data as-is, by design.

### 5.2 Ingest — the O(E²) merge, verified in source and re-measured

Source (work-r1 clone, `src/store.rs:146`): each incoming edge is merged by

```rust
if let Some(existing) = store.edges.iter_mut().find(|e| e.id == edge.id) {
```

a linear scan over every edge already stored, per incoming edge — O(E²)
overall. On the relabelled extract every triple is already unique, so the
scan never matches and always runs to the end of the Vec: worst case by
construction.

Scaling probe (full 78,817-node file, edge-file prefixes, this session):

| Edges ingested | Wall |
|---|---|
| 10,000 | 35.7 s |
| 20,000 | 49.2 s |
| 40,000 | 88.8 s |
| 77,513 (full) | **265.2 s** |

The marginal cost per added edge grows with the size of the store already
held (the 20k→40k increment costs ~2.9× the 10k→20k increment), which is
the signature of the per-edge scan; a large fixed floor (node parse +
DB serialize) sits underneath. Full ingest originally reported at
245.4 s; this session measured **265.2 s** (+8% — noted, not resolved;
shared-CPU box with other lanes active).

Output DB: 65,734,925 bytes in both runs. Raw sha256 differs between the
two runs, but the canonical content hash (JSON re-serialized with sorted
keys) is **identical** (`aabe3208b822b155e18d8448c023b7704d78f18fb5ee4a043626ee81d3164bbb`):
same graph, different HashMap serialization order. Ingest is
content-deterministic.

### 5.3 Layers — works, chatty, re-parses everything

`layers` completed in ~7–8 s wall (journal timestamps), which includes
re-parsing the full 65.7 MB JSON DB — every CLI invocation pays that
floor. Output: `human (0 nodes)`, `technical (78817 nodes)`, followed by
a listing of every node id (~78,817 lines).

### 5.4 Validate — TIMEOUT at 600 s

```
$ timeout 600 organeyes validate --db mneme.db.json
rc=124 (killed by timeout), wall 612.9 s, output file 0 bytes
```

**Result: TIMEOUT.** Source chain, verified: `main.rs:670` (Validate) →
`verdict::analytic_warnings` (`verdict.rs:157`) calls the full
`analytics::betweenness` (Brandes, O(V·E), `analytics.rs:54`) merely to
take the top 5 nodes for a warning. At V=78,817 / E=77,513 that is
~6.1×10⁹ BFS edge traversals for a top-5 list. Non-termination inside
any practical window is structural, not a hang.

### 5.5 The repo's own shipped DB no longer loads

```
$ organeyes layers --db organeyes/orgmap.db.json     (72 nodes, 88 edges)
Error: parsing db JSON
Caused by:
    missing field `layer` at line 12 column 7
rc=1, wall 135 ms
```

PROVEN again, verbatim: the shipped `orgmap.db.json` predates the `layer`
field on nodes and the current binary refuses it. Schema drift inside the
repo's own example data.

## 6. Compression candidates (re-derived, LOC counted fresh this session)

Fresh `wc -l` over both clones reproduces §2 exactly: Organeyes 9,213,
Oneshot 3,196, same per-file counts.

1. **Ingest scan fix (~10–15 LOC, largest measured effect).** Replace the
   `store.rs:146` linear `find` with a `HashMap<String, usize>` id→index
   map maintained beside the edge Vec: O(E²) → O(E). The §5.2 probe puts
   the scan's cost at roughly 265 s − (parse/serialize floor) for 77.5k
   edges; nothing else in the round is within an order of magnitude.
2. **Cross-crate dedup (~1,500–2,500 LOC, estimate with method).** Eight
   module pairs implement the same capabilities in both bins (model,
   store, finding_log, analytics, query, board, judge, main). The sum of
   the smaller side of each pair is 2,972 LOC — a hard upper bound. The
   shared public surface is small (analytics: `betweenness`,
   `shortest_path`; store: `new`/`node`/`out_edges`/`in_edges`;
   finding_log: `verify`) and the two domain models genuinely diverge
   (typed relation enum + first-class confidence vs string vocabulary +
   attrs; wire formats proven non-interchangeable in §4), so the
   realistic recovery is the range stated, via one shared lib crate —
   not the full bound.
3. **bin→lib restructure (enabler, ~0 LOC by itself).** Neither crate has
   a `lib.rs` (§4.1); extracting lib targets is what makes candidate 2 —
   and any graphapp composition — possible at all.
4. **lanked.rs (1,765 LOC).** A third, partial graph engine (CRM plugin)
   with its own slug/id validation; its `#[cfg(test)]` module starts at
   line 1,371 (~394 test lines). Dedup against model/store is plausible
   in the hundreds of LOC if Lanked is kept; not counted precisely here.
5. **adversarial.rs (975 LOC) — test weight only, stated precisely:** all
   but the 11-line doc header is a single `#[cfg(test)] mod tests`
   (39 tests). It is **not** in the shipped binary; it costs test-build
   time, not shipped size. Not a real compression candidate.

## 7. Verdict

Baseline and capture (§§1–4) stand as recorded. The dogfood verdict,
on this session's evidence:

- **Organeyes is a closed-domain org mapper, not a general graph
  engine.** The estate's real vocabulary is refused at the boundary
  (by design, §5.1); on relabelled estate-scale data it is correct and
  content-deterministic (§5.2) but pays an O(E²) ingest (265.2 s for
  77.5k edges), a ~7 s full-DB re-parse per invocation (§5.3), and a
  `validate` that cannot finish at this scale (§5.4, TIMEOUT 600 s).
  Its own shipped example DB does not load (§5.5).
- **Gate resolution (unchanged):** Organeyes is a domain that could ride
  the graphapp substrate, never a rival to it.
- **Compression priority:** the ~15-line ingest scan fix first (only
  measured pathological cost in the component), then lib extraction,
  then cross-crate dedup.
- **Differences from the originally reported figures:** ingest
  245.4 s → 265.2 s (this session); the merge scan sits at
  `store.rs:146` (originally cited as :147). All other originally
  reported dogfood behaviours reproduced verbatim.
