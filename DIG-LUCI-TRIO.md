# DIG — luci-abi (WORK-038) · luci-effect (WORK-036) · luci-cell (WORK-037)

Wave 2, workflow 4. Recovery dig, 2026-11-29. Method: set-based SQL only
against the Hypertimeline DB (FTS5 aggregates + single-scan aggregates —
no per-record processing), the full-home salvage inventory (1,572,620
files), targeted index greps. Coverage is stated per claim; a not-found
here is a statement about the searched corpora, never about Zack's life
or the unsearched Drive content.

## Verdict up front

**All three are NAME-ONLY — graded "proposed organelle" in the only
source that names them.** No code, no spec document, no repository, and
no file survives for any of the three under its own name. What survives
is (a) the one-line design intent for each, preserved verbatim in the
register, and (b) a set of *unrelated-name* implementations in today's
estate that each cover part of one trio member's job. The trio is a
design sketch — an interface gap list, not a recoverable implementation.
Anyone claiming to "restore luci-abi" would be inventing it.

## Provenance

| Source | What it holds | sha256 / id |
|---|---|---|
| Capability map (Polaris crosswalk + 201-record register) | The ONLY naming source. WORK-036/037/038, kind = "proposed organelle" each | file sha256 `f91c4587bff249ae35616ce37db57fd2bb07683fcca3d8c08b1f76f6d5f61904` |
| REDISCOVERED-IDEAS paste (Zack, 2026-11-29) | One-line glosses of the same three records | file sha256 `9d612a4466addfc391e597e0176be329e9f0f2261acba53bfd4599ea8c37ae36` |
| Ponyboy-Software-History-Register.json (the register the map cites) | **NOT FOUND locally — UNKNOWN.** Not in workspace, not in the salvage home inventory, not in the GitHub mirror staging. Its contents reach us only through the map's transcription. | — |

Register text, verbatim from the map:

- **WORK-038 luci-abi** — "One Rust manifest generates traits, WIT, JSON
  Schema, GBNF, API, ontology references, capability/test vectors."
- **WORK-036 luci-effect** — "ABSURD speculative action DAG, deferred
  effects, approve/reject/compensate/outcome-unknown."
- **WORK-037 luci-cell** — "Durable isolated workspace actor, capability
  bindings, CAS namespaces, WASI/Wasmtime generated code."
- (Sibling: WORK-035 luci-gate — "Scoped capability introduction,
  per-read observation authority and revocation receipts." Same grade:
  proposed, name-only. Included because it completes the quartet.)

## Negative evidence (what was searched, set-based)

| Corpus | Query | Result |
|---|---|---|
| Hypertimeline chunks via FTS5 (`fulltext`) | `MATCH '"luci-abi"'`, `'"luci-effect"'`, `'"luci-cell"'`, `'"luci-gate"'`, `'"luci abi"'`, `'"luci effect"'`, `'"luci cell"'`, `'"speculative action"'` | **0 chunks each.** Control: `MATCH 'luci'` = 8,439 chunks, `MATCH 'absurd'` = 2,430 — the index works; the trio names are absent from it. |
| Hypertimeline `graph_nodes` | single aggregate `count(*)` over id/properties for all three names | **0** |
| Hypertimeline `sources` | `name LIKE '%luci%'` aggregate | 468 sources (Lucidota/Luci generally); **none** named for abi/effect/cell |
| Salvage full-home inventory `home-files-2026-11-27.tsv` (1,572,620 files) | filename grep, all name variants incl. underscores | **0 files** |
| 74-repo Polaris crosswalk | repo list | No luci-abi/effect/cell/gate repo exists among the 74 |
| Workspace: June-estate verbatim transcripts, hypertimeline day files, idea-register `register.jsonl`, GitHub workspace-mirror staging, organelles tree | targeted greps | **0 hits** (only the two 2026-11-29 factory pastes mention them) |

Boundary: Drive *content* beyond the A01 filename inventory and the
Hypertimeline corpus was not searched in this dig. Grade is therefore
**name-only in every searched corpus**, with the register JSON itself
the one known unsearched carrier.

## Per item

### luci-abi (WORK-038) — NAME-ONLY (proposed)

- **Claim:** one Rust manifest → traits, WIT, JSON Schema, GBNF, API
  surface, ontology references, capability/test vectors.
- **Survives under its name:** the sentence above. Nothing else.
- **Partial functional analogues (different names, real code):**
  - `organelles/crates/organelle-manifest` — manifest schema v1: name,
    codon, contracts (ops + input schemas), authority (mutation class,
    valence, capability gates), transports, receipt policy; fail-closed
    `validate_manifest`. 918 LOC, sha256
    `8009fd98dbd0ecdbff344ec661958141f7191c691fc18633e8d96b76ee5a21ce`.
    A generated `organelles/manifest-json-schema.json` artifact exists —
    manifest → JSON Schema projection is real.
  - `organelles/crates/surface-mcp` — `generate_tools(&host)` (lib.rs:59)
    and `generate_tools_typed` (lib.rs:83) generate the MCP tool list
    data-driven from the host/dispatcher registry. 812 LOC, sha256
    `b04024f03f7b4e23a230bd7d92034a5999f663db5ca643e6a1a073e57243522b`.
  - `organelles/crates/organelle-typed` — 2,873 LOC typed-contract layer.
- **Missing vs the claim (the actual gap):** no WIT emitter, no GBNF
  emitter, no trait codegen, no ontology-reference generation, no
  test-vector generation, and no *single* compiler — today's projections
  (JSON Schema, MCP tools) are separate code paths over related but not
  identical sources (manifest vs host registry).

### luci-effect (WORK-036) — NAME-ONLY (proposed)

- **Claim:** speculative action DAGs over ABSURD; deferred effects;
  approve / reject / compensate / outcome-unknown lifecycle.
- **Survives under its name:** the sentence above. ABSURD itself is
  likewise a register lead (DOC-012, "execution spine migration"), not
  a recovered engine.
- **Partial functional analogues:**
  - **Outcome-unknown semantics — REAL, in ORL1.** organelle-host's
    `EffectStateLog` (in `receipt_log.rs`, audited in Polymath Round
    ORL1-1) implements reserve-before-effect / confirm-after with
    UNKNOWN-vs-PROVEN outcome states and first-digest-wins confirm —
    exactly WORK-036's "outcome-unknown" terminal state, as a durable
    log rather than a DAG executor.
  - **Pre-effect approval — REAL, as a membrane, not speculation.**
    `organelles/SIDE-EFFECT-POLICY.md`: organelles ask the host via
    `HostRef::approve_write_path` / `approve_egress` before any write or
    egress; fail-closed, default-deny, every refusal receipted. That is
    approve/reject *before* the effect — but there is no speculative
    execution, no DAG, and no compensation path.
  - **Deferred effect + atomic commit point — REAL, in graphapp.** The
    substrate's snapshot isolation defers every emission by one tick and
    the journal record is the tick's atomic point (torn tick = no
    record, never silently continued). Deferral and atomicity exist;
    speculation and compensation do not.
- **Missing vs the claim:** the speculative DAG itself, compensation
  (saga-style undo), and any approve/reject workflow over a *proposed*
  (not yet executed) action graph.

### luci-cell (WORK-037) — NAME-ONLY (proposed)

- **Claim:** durable isolated workspace actors; capability bindings;
  CAS namespaces; code generated for WASI/Wasmtime.
- **Survives under its name:** the sentence above.
- **Partial functional analogues:**
  - **CAS as a port — REAL in luci2ota.** `luci2ota-core/src/ports.rs`
    defines `put(&[u8]) -> ContentDigest` / `get(&ContentDigest)`
    (lines 46–49), sha256
    `b5bc6a54e0365c228343054be51d5604b23b6be1c2e83c52f5e6b6053175ffa2`;
    the shipped binary's store is an encrypted filesystem CAS
    (XChaCha20-Poly1305, AAD bound to the plaintext digest). One global
    namespace — no per-actor/per-cell namespaces.
  - **Tiny CAS — REAL in organelles.** `ref-file-cas` (248 LOC, census)
    content-addressed file storage behind the host membrane.
  - **Actors — REAL but not durable.** graphapp's actor classes are
    isolated by construction (own state, own mailbox, capability =
    what the class's handler can emit to), but in-memory only; its
    journal is explicitly an audit chain, NOT a state-recovery log
    (journal.rs header says so in as many words). Isolation without
    durability.
  - **Capability bindings — REAL in organelles.** Host-issued HMAC
    grants, audience-bound scoped grants, nested-call capability
    intersection (SIDE-EFFECT-POLICY §3).
- **Missing vs the claim:** durability for actors, per-cell CAS
  namespaces, and any WASI/Wasmtime component generation or execution
  (the LiteBox fork that might have carried isolation is a broken
  upstream fork per Polaris #3 — ARCHIVE_BROKEN_FORK).

## Composition relevance — why the trio still matters

1. **luci-abi vs the Admission Law.** The Organelle Admission Law
   (2026-11-28, sha256
   `31b5e81453fa660ce0380275da3b6fbed904d2def22365f5ff503e3ef3d9b929`)
   requires every organelle to ship ≥1 SEP-2640 Agent Skill inside
   surface-mcp, with "factual interface information generated from
   canonical manifests." That requirement *is* luci-abi's job restated
   as law — and it is currently unimplemented (no skills surface in
   surface-mcp; tools are generated, skills are not). luci-abi is a
   manifest-to-projection generator that does not exist yet (today's
   projections are separate code paths over related sources) between
   the manifest (which exists) and the skill / WIT / schema /
   test-vector projections (which mostly don't). If the
   estate builds one thing from this dig, it is this: extend the
   existing manifest + `generate_tools` machinery into the single-source
   generator WORK-038 described, rather than writing a new crate named
   luci-abi.
2. **luci-effect vs graphapp tick/commit.** Graphapp already has the
   two hard primitives luci-effect needs — deferred effects (next-tick
   delivery) and an atomic commit point (the journal record). What it
   lacks is luci-effect's *decision* layer: a proposed tick's effects
   inspected and approved/rejected before commit, and compensation when
   an external effect's outcome comes back UNKNOWN — the exact state
   ORL1's EffectStateLog already knows how to record. A future build could combine three existing
   pieces — graphapp's next-tick delivery, the host membrane's
   approve-before-effect check, and ORL1's effect-state log. None was
   designed for this use, and the junction (holding emissions at commit
   pending approval) does not exist.
3. **luci-cell vs luci2ota CAS + actor model.** Luci2ota has the CAS
   port and the lifecycle/evidence model but no actors; graphapp has
   actors but no durability and no CAS; organelles have capability
   bindings but neither. A "cell" is precisely the triple intersection:
   graphapp actor + luci2ota CAS namespace per actor + organelle grant
   bindings, with the journal gaining the state-recovery role it
   currently disclaims. Naming that intersection is the trio's real
   surviving value — as a composition target under STITCH, not as
   recovered code.

## Bottom line

- Grade per item: **luci-abi NAME-ONLY · luci-effect NAME-ONLY ·
  luci-cell NAME-ONLY** (all "proposed organelle" in the register).
- Provenance: two files, hashed above; the underlying register JSON is
  unlocated (UNKNOWN) — recovering *it* (Drive search by filename) is
  the single follow-up that could upgrade any of these grades.
- Load-bearing as implementations: no — there is no code under any
  of the three names. The dig's usable output is three gap lists and
  one build recommendation: extend the existing organelle-manifest +
  surface-mcp generation toward the projections WORK-038 lists,
  because the Admission Law requires generated skills that nothing
  currently generates.
