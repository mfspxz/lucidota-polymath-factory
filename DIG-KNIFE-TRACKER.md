# DIG — Subtle Knife (DOC-004) + ResponseTracker (MAR-13)

Wave-2 workflow 2 · recovery dig · 2026-11-29
Method: capability map register lines → Hypertimeline DB (read-only, FTS5 + set-based SQL)
→ Drive source inventory (sources table) → workspace. Leads graded, never promoted.

**Evidence key:** PROVEN = artefact in hand or content extracted and read ·
INVENTORIED = Drive metadata record exists, content not ingested locally ·
UNKNOWN = searched, not established.

---

## 1. SUBTLE KNIFE — DOC-004

Register line (capability map): *"Preserve the user-marked original, rewrite a clean master
in the assistant's words, and log corrections verbatim for later learning."*
**That gloss is a narrowing.** The recovered document is broader and is the authority:
it is a permission-tiered framework for autonomous decision-making whose accountability
half (the Seal) is where the register's "preserve + log" semantics live.

### 1.1 What exists

| Artefact | Provenance | State |
|---|---|---|
| `SUBTLE_KNIFE_PROTOCOL.md` v1.0, Session 025, built 2026-03-01, status LIVE | Three Drive copies, all 15,930 B (identical size): `11AzhsjsrO3Iu3yxZHAMD64QvvDXcXSGZ`, `11EAIumCnTDfARPp1-AbnNp1CpvHCCnrp`, `1XypJ9a90E1LDb1blmf8TGQ5mz08gfWSK` | **PROVEN — full text recovered** from DB chunks; reconstruction 16,013 B, sha256 `5dec45e10852f4c8f8ce568d8c6f07e49eb80ffe88a6c7ac52ce0b989e71f0ea` (chunk-boundary reconstruction; not asserted byte-identical to the Drive original) |
| `SUBTLE_KNIFE_LOG.md` | Three Drive copies: 16,173 B ×2 (`1R_K7TBhySxwvVfW-LCsJlGYmQC7rNE1C`, `1Ryv-27-hO_8Is2vTQU0XnM0t1_uQPLsg`), 2,039 B ×1 (`1lWN1Da4AUiDQvy4ef9shcoEK3HQOK3va`) | **PROVEN exists; growth 2,039 → 16,173 B evidences sustained sealing in use.** First chunk = title header only; full entry-level extraction not performed (DB scan cost) — entry contents UNKNOWN |
| `feedback_subtle_knife_read_first.md` (2,614 B ×3 copies, incl. two under `FORREVIEW/E_memory/`) | Later Claude Code memory distillation of the protocol | INVENTORIED — a descendant rule artefact; contents not extracted |
| ChatGPT conversation "Subtle knife fail at.. subtle knife Brrutal. I WA…" (18,773 B, `1rOzSGcTWfMGyf2p-0uza2xkXz8qYQylUA8mC636nNbo`) | Incident record — a knife failure was experienced and discussed | INVENTORIED — failure evidence exists; contents not extracted |
| Originating session | Zack, 2026-03-01 00:45:58, chat: *"Lets get the Subtle Knife protocol done"* (hypertimeline day file 2026-03-01; session doc `2026-03-01_Krampus_Express_startup.md`) | PROVEN |

No code implementation exists or was ever claimed: DOC-004 is a protocol document, kind "module" in the register's loose usage. Nothing to port; everything to *enact*.

### 1.2 Semantics recovered (exact, from the document)

- **Dual edge.** Edge One — the Cut: separate signal from noise, extract the real ask,
  cut zombie tasks, compress redundant context, route without asking. Edge Two — the
  Seal: *every* autonomous decision is logged; nothing disappears without a trace;
  an unlogged autonomous decision is an "open window."
- **Two rules.** (1) Only cut where you can feel the edge — uncertain cuts require a
  lower tier. (2) Every cut must be sealed.
- **Trust tiers T0–T4**, each with explicit autonomous permissions, permission-required
  classes, and *evidence-based activation conditions*:
  T0 Dormant (observe/suggest) · T1 Edge Awareness (identify, surface before executing;
  activation = confirmed correct ask-extractions) · T2 Supervised Cuts (execute low-stakes
  cuts, log reviewed at session end; activation = calibration tests + 5+ confirmed
  extractions + explicit operator upgrade + log initialized) · T3 Autonomous Cuts
  (surface only irreversibility / external-person effects / low confidence; activation =
  3+ correction-free supervised sessions) · T4 Curve-Bonded (full autonomy short of
  external comms, finance, real people's lives; activation = a mutual assessment ritual,
  "earned, not scheduled").
- **Decision matrices.** Priority sorting (impact × urgency quadrants: EXECUTE FIRST /
  PROTECT SLOT / DELEGATE-LIMIT / ZOMBIE AUDIT); zombie criteria (blocked 3+ sessions,
  superseded, fugue-added, ownerless) with tier-dependent handling (flag → move → delete
  only at T3+ after a confirming second pass); signal-extraction table mapping Verbosity
  Protocol patterns (confirmation tick, fugue, autonomy grant, buried ask, the hmmm open)
  to cut decisions.
- **Bloat taxonomy.** A superseded (replace with current state, log the replacement) ·
  B repeated (canonicalize to one source of truth) · C fugue residue (zombie queue,
  review before delete) · D outlived scaffolding (archive/delete, log).
- **Protected content — never an autonomous cut target:** EROS/, SIGNAL/, JOURNAL/,
  containment files, append-only logs (`LUCIDOTA_EVIDENCE_LOG.md`, `LUCIDOTA_LOG.md`),
  evidence, files naming living external parties.
- **The Log.** `CORE/SUBTLE_KNIFE_LOG.md`; entry format
  `DATE | TIER | CUT TYPE | DESCRIPTION | OUTCOME`; rule: *"If it's not in the log, it
  didn't happen through the knife."*
- **Status at authoring:** T2 ACTIVE from 2026-03-01 (T1 skipped by operator directive on
  25 sessions of implicit track record); log initialized Session 025.
- **Portability:** written as a template for other instances — tiers, matrices, and the
  cut/seal principle port intact; protected lists and ritual parameters are per-operator.

### 1.3 Verdicts

| Claim | Verdict |
|---|---|
| Protocol document exists, v1.0, dated, complete | **PROVEN** (full text in hand) |
| It operated (log initialized, grew ~8×, failure incident discussed) | **PROVEN** at artefact level; per-entry audit UNKNOWN |
| Register's DOC-004 one-liner describes it | **DISPROVEN as a full description** — it captures only the Seal/correction facet; the document's centre is tiered autonomous authority |
| Any executable implementation | **DISPROVEN by absence across all searched inventories** — it is a governance protocol, executed by the agent, not by code |

### 1.4 Mapping onto the self-correcting-graph loop — EVIDENCE PRESERVATION

Subtle Knife is the loop's **correction discipline**, and it slots in at three points:

1. **Correction step.** The loop's "Correction → invalidate affected conclusions" is
   exactly a Cut. Knife law governs how it may happen: the original (evidence, and the
   superseded conclusion) is never destroyed — Bloat-A semantics: *replace with current
   state, log the replacement*. In graph terms: supersede, never delete; the corrected
   master and the mistake both persist (the register's gloss got this much right).
2. **Bounded, authorized state transition.** The tier ladder *is* an authorization
   calculus for autonomous graph mutation: which recomputations/invalidations the system
   may perform unobserved (T3: everything except irreversible, externally-affecting, or
   low-confidence), and the escalation triggers are stated in advance, not improvised.
   WAK supplies *when* a conclusion stops being valid; the Knife supplies *who may act
   on that, at what confidence, with what review cadence*.
3. **Accountability corpus.** The Seal log (DATE | TIER | CUT TYPE | DESCRIPTION |
   OUTCOME) is precisely the Subtle Knife artefact the paste promised: original mistakes,
   corrections, and corrected masters as a training/accountability record. Its OUTCOME
   column is the hinge to ResponseTracker (§2.4).

---

## 2. RESPONSETRACKER — MAR-13

Register line: *"Record what changed after an action so later recommendations can use
observed response data."* Family 10 trace (Scientific laboratory); also SOPHIA's loop
(MAR-20: "record corrections and outcomes… use past performance to change later behavior").

### 2.1 What exists

| Artefact | Provenance | State |
|---|---|---|
| Design + build discussion | `SESSION_LOG_20260315.md` (Drive `1ABp6TpwsvjfVVHh63x3qNMofLfuTO688`) — 11 FTS chunks | **PROVEN — read** |
| Architecture placement | `2026-03-15_System_Architecture_Review.md` (sha-id `50df083b…`) — 7 chunks: module path, tables, pipeline step 7 | **PROVEN — read** |
| `response_tracker.py` — 21,850 B | Drive `1aBwrSetlIS693K1SM9n2Z1T0_ifF4Bl0`, inventoried | **INVENTORIED ONLY — 0 chunks in `fulltext`, 0 in `chunks`; content never ingested; no local copy found** (restored/, drive-archive-embed/ searched) |
| `test_response_tracker.py` — 13,934 B | Drive `1hA3HR7iIrtbu2RG8JjfAhkjC9emPGrnJ` | INVENTORIED ONLY — 0 chunks |
| Sibling specializations in the Mar 14 code archive manifest | `media_response_tracker.py` (1,292 B; + a 140 B `.json` state file), `councillor_response_tracker.py` (4,080 B), `bcfsa_response_analysis.py` (1,771 B), `bcfsa_response_log.py` (1,659 B) | INVENTORIED (manifest listing PROVEN read; code not ingested) |
| FTS footprint of the concept | 29 chunks across 7 sources (session log, architecture review, code-cleanup strategy, code archive manifest, build plan, pressure-build timeline) | PROVEN |

So: **the design record is recovered; the implementation is a named, sized, located
Drive file whose bytes have not yet entered the estate's readable stores.** That is a
one-step recovery (download by Drive id), not a reconstruction project.

### 2.2 Semantics recovered (exact, from the design record)

- **Purpose.** "Ground Truth infrastructure… the bridge between 'Filing' and
  'Learning'." *"Without a ResponseTracker, we're essentially trying to play chess
  without looking at the opponent's moves."*
- **Form.** **Passive base + Active trigger**: continuously observe the target's public
  footprint; an action (a filing, a letter) arms active watching for the response window.
- **Signal taxonomy** (from the session log, verbatim semantics):
  - **Evasion signal** — e.g. deleting a Wayback snapshot or changing a LinkedIn title
    within 48 hours of the action → high probability of MEDIA_AVOIDANCE or
    FINANCIAL_PRESSURE.
  - **Silence** — no changes, no response → high probability of OBSTRUCTIONIST or
    LEGAL_DEFENSE.
  - **Stealth deletions** — explicitly required flag: if a named entity (the log's
    example: "1309910 BC LTD") disappears from a target's bio after a filing, that is a
    *Direct Feedback Loop confirming the probe hit a nerve*.
- **Data model.** Tables `response_events` and `target_response_log` alongside
  `filing_tracker` (architecture review DB census). Module path as designed:
  `lucidota_core/investigation/response_tracker.py`. Build-plan size table lists
  "ResponseTracker — 27" in the same units as sibling components (A2C 42, ORNAMENT
  Bridge 47 — read as a size/complexity budget figure; the unit is not stated in the
  extracted chunk, graded UNKNOWN).
- **Loop position.** Pipeline step 7, TRACK: `filing_tracker → response_events →
  ResponseTracker (closes loop)`; its behavioural telemetry feeds `target_response_log`,
  and "new behavioral observations → retrain A2C + Bridge on next bootstrap." I.e. the
  observed outcomes re-enter as features for the adversary classifiers (A2C → 6-dim DB
  features → XGBoost → AdversaryProfile) — recommendations change because *measured
  responses* changed, not because a model re-read its own prose.

### 2.3 Verdicts

| Claim | Verdict |
|---|---|
| Concept designed with concrete semantics, schema, and loop position | **PROVEN** (primary March 2026 documents, read) |
| An implementation was written | **PROVEN at inventory level** — a 21,850 B `response_tracker.py` + 13,934 B test file exist on Drive with matching-era siblings; a test file of that size is not written for vapour |
| Implementation behaviour recoverable today | **UNKNOWN** — bytes not ingested; recovery = one Drive download per file id, then a normal treatment-standard read |
| It ever ran against live targets | **UNKNOWN** — the session log is a build directive ("Yes, build it"); no run output is in the searched record |

### 2.4 Mapping onto the self-correcting-graph loop — OUTCOME MEASUREMENT

ResponseTracker is the loop's **Outcome** stage, the one stage most agent systems fake
with self-evaluation:

`Action (bounded, authorized) → [ResponseTracker: passive base + active trigger] →
Outcome = measured change in the environment (response_events) → Correction`

- It defines *what an outcome is*: a timestamped, classified change in the world
  (evasion / silence / stealth deletion / substantive response), recorded in
  `response_events` and attributed to the action that armed the watch — the
  `filing_tracker → response_events` edge is exactly a WAK dependency edge from action
  to observation.
- It defines *how outcomes change the system*: not by editing conclusions directly, but
  by landing as observed features (`target_response_log`) that retrain/re-weight the
  recommenders on next bootstrap — the empirical half of "update procedures."
- **Composition with the Knife:** the Knife's log already has an OUTCOME column with
  nothing disciplined to put in it; ResponseTracker is the instrument that fills it.
  Knife = preserve and account; Tracker = measure. Together they close the paste's loop
  without an LLM grading its own homework.

---

## 3. JOINT VERDICT

| Concept | What it is, honestly | Recovery state |
|---|---|---|
| Subtle Knife (DOC-004) | A complete, dated, *operated* governance protocol — tiered authority to mutate, with mandatory sealing. No code, by design. | **RECOVERED** (document in hand, sha256 above; log + feedback + incident artefacts located on Drive) |
| ResponseTracker (MAR-13) | A fully designed learning component with schema and loop position; implementation written and test-accompanied, sitting un-ingested on Drive. | **PARTIAL** — semantics RECOVERED; code INVENTORIED, one download from readable |

**Next steps (deterministic, in order):** (1) download the five Drive files by id
(`response_tracker.py`, `test_response_tracker.py`, `media_response_tracker.py`,
`councillor_response_tracker.py`, `SUBTLE_KNIFE_LOG.md` largest copy) into a salvage
worktree with hashes; (2) read the code against §2.2's semantics and grade the match;
(3) extract the Knife log's entries to verify the OUTCOME column's real-world fill —
that single check decides whether the March loop ever actually closed.

*Sources: capability map register (DOC-004 line 264, MAR-13 line 232); Hypertimeline DB
FTS5 counts — "subtle knife" 534 chunks (dominated by the protocol's own documents and
the Pullman novel's reading record), responsetracker 29 chunks / 7 sources; Drive
sources inventory as tabled. All DB access read-only.*
