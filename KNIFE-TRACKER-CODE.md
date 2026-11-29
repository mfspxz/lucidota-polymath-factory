# KNIFE-TRACKER-CODE — ResponseTracker code recovery + grading; Subtle Knife OUTCOME audit

Follow-up to DIG-KNIFE-TRACKER.md §3 next steps · 2026-11-29
Method: deterministic Drive downloads by id → full read of every recovered byte → claim-by-claim
grading against the design record (DIG §2.2) → test suite executed as-is, nothing fixed.

---

## 1. RECOVERY RECEIPT

Saved to `~/workspace/polymath-factory/knife-tracker-recovery/` (manifest: `MANIFEST.tsv` there).

| File | Drive id | Bytes (expected → actual) | sha256 |
|---|---|---|---|
| `response_tracker.py` | `1aBwrSetlIS693K1SM9n2Z1T0_ifF4Bl0` | 21,850 → 21,850 | `446409625924f9bb1ae48b319c2456a87e924bc98ab7901376c7868707597e89` |
| `test_response_tracker.py` | `1hA3HR7iIrtbu2RG8JjfAhkjC9emPGrnJ` | 13,934 → 13,934 | `f624677f8bc3f982875e8a7634df04e688668417a0943ac56742f00a1861aee6` |
| `SUBTLE_KNIFE_LOG.md` (largest copy) | `1R_K7TBhySxwvVfW-LCsJlGYmQC7rNE1C` | 16,173 → 16,173 | `27d47125a0ad165d68e68f0ead2210370363df891a2c2dee80b974ad534e2bbc` |

All three byte-exact against the dig's inventoried sizes. (A second 16,173 B log copy,
`1Ryv-27-hO_8Is2vTQU0XnM0t1_uQPLsg`, exists per the dig; not downloaded.)

**NOT-DOWNLOADED** — inventoried in the Mar 14 code archive manifest (DIG §2.1) but **no Drive
file id is recorded in the dig report**, and this mission did not search Drive broadly:
`media_response_tracker.py` (1,292 B), its 140 B `.json` state file, `councillor_response_tracker.py`
(4,080 B), `bcfsa_response_analysis.py` (1,771 B), `bcfsa_response_log.py` (1,659 B).

Read in full: response_tracker.py 575 lines · test_response_tracker.py 295 lines ·
SUBTLE_KNIFE_LOG.md 106 lines.

---

## 2. CODE vs SEMANTICS — claim-by-claim

Design record = DIG-KNIFE-TRACKER.md §2.2 (SESSION_LOG_20260315 + 2026-03-15 architecture review).

| # | Design claim | Verdict | Evidence in the recovered code |
|---|---|---|---|
| 1 | Module path `lucidota_core/investigation/response_tracker.py` | **PROVEN** | The file's own header (line 3) declares exactly this path; the test file imports it by that path. |
| 2 | Passive base: continuously observe the target's public footprint; compare against stored baseline; write an observation | **PROVEN** | `record_observation()` — docstring: "Called whenever a TINSEL scraper runs. Compares current digest/content against the stored baseline. Writes an observation." It fetches the first prior observation as baseline, classifies the delta, and INSERTs into `target_response_log`. |
| 3 | Active trigger: an action (filing/letter) arms active watching for the response window | **PARTIAL** | An active mode exists — `get_active_watch_entities(db, deadline_threshold_days=20)` returns priority-queue entities, and recent stealth deletions escalate to active regardless of deadline. But the trigger is a **hardcoded known-deadline table** (`_KNOWN`: South Seas / 1309910 / Rakhra → 2026-03-30; Hutchinson → 2026-04-10), not arming by filing events; nothing opens a per-action response window. |
| 4 | Evasion signal: deleting a Wayback snapshot or changing a LinkedIn title within 48 h → high probability of MEDIA_AVOIDANCE or FINANCIAL_PRESSURE | **PARTIAL** | The 48 h mechanism is implemented: content changed with `delay_days <= 2.0` → `evasion`, conf 0.60, "48h window = reactive evasion signal" (probe-verified, §4). Evasion is also derived from removed licensing terms + content shrinkage and from OrgBook dissolution (conf 0.95). **But the profile labels MEDIA_AVOIDANCE / FINANCIAL_PRESSURE occur nowhere in the code** (grep: 0 matches) — output vocabulary is the five `RESPONSE_TYPES` only. |
| 5 | Silence (no changes, no response) → high probability of OBSTRUCTIONIST or LEGAL_DEFENSE | **PROVEN as specified, with a structural defect** | Unchanged content at ≥14 days → `silence`, conf 0.75, explanation "Consistent with OBSTRUCTIONIST or LEGAL_DEFENSE profile" (probe-verified). Defect: `legal_defense` and `counter_attack` are members of `RESPONSE_TYPES` and are counted by `get_response_features`, but **`classify_response` has no return path that produces either** (grep-verified) — two of the five "Response DNA" types are unreachable from the classifier. |
| 6 | Stealth-deletion flag: a named entity (e.g. "1309910 BC LTD") disappearing from a target's bio = Direct Feedback Loop confirming the probe hit a nerve | **PARTIAL** | The flag exists and fires on the length rule: baseline ≥ 200 chars → now gone or < 50 chars ⇒ `stealth_deletion=True`, classified `evasion` conf 0.90 (probe-verified). **The identifier-disappearance half is not implemented**: the module docstring claims it ("or if key entity identifiers (entity name, licence number) disappear from content"), but `classify_response` contains no identifier check — removed terms feed the evasion branch, never the stealth flag. "1309910" appears only in the `_KNOWN` deadline table, not in stealth logic. |
| 7 | Data model: `response_events` table | **ABSENT** | `response_events` occurs **0 times** in both recovered files (grep-verified). Nothing reads or writes it. |
| 8 | Data model: `target_response_log` table | **PROVEN** | All persistence goes through `target_response_log` with the full column set: response_id, entity_id, filing_id, probe_type, probe_ts, baseline_digest, observed_digest, delay_days, response_type, stealth_deletion, confidence, raw_delta, explanation. `get_response_history` / `get_response_features` read it back. |
| 9 | Pipeline step 7 TRACK: `filing_tracker → response_events → ResponseTracker (closes loop)`; observations re-enter as features that retrain the recommenders | **PARTIAL** | `filing_tracker` linkage PROVEN — `delay_days` is computed from `filing_tracker.submitted_at`. The `response_events` link is ABSENT (#7). Loop-closing PROVEN at the interface level: `get_response_features()` emits the XGBoost feature vector (per-type counts, stealth count, delay min/mean, evasion_rate, first/last response type) exactly as designed; the retrain-on-bootstrap step itself lives outside this module. |
| 10 | Baseline semantics: digest of content before filing, compared on later probes | **PROVEN, with an admitted limitation** | SHA-256 digests stored per observation; first observation for an entity+probe_type becomes the permanent baseline (never updated). Limitation, admitted in the code's own comment: only digests persist, so on later probes where the caller supplies no baseline content, classification degrades to digest comparison — any change is classified `evasion` conf 0.45, "Full content needed for precise classification." |

**Net:** the recovered module is a real, working implementation of the design's core — passive
baseline/delta observation, the five-type taxonomy, the stealth flag, the feature vector — with
three material gaps against the design record: **`response_events` was never built into it, the
active trigger is a hardcoded deadline table rather than action-armed windows, and the stealth
flag's identifier-disappearance half (plus the MEDIA_AVOIDANCE/FINANCIAL_PRESSURE labels) exists
only in prose.** The DIG §2.3 verdict "implementation behaviour UNKNOWN" is now superseded:
behaviour is recovered and graded above.

---

## 3. THE DECISIVE CHECK — was the Knife log's OUTCOME column ever filled?

Source: the recovered largest copy of `SUBTLE_KNIFE_LOG.md` (16,173 B, sha256 above), read in full.
Entry format per protocol: `DATE | TIER | CUT TYPE | DESCRIPTION | OUTCOME`.

**Count: 16 real entries — OUTCOME filled 16 / 16, empty 0 / 16.**
(5 entries in the ACTIVE CUTS LOG table, 2026-03-01 → 2026-03-30; 11 further entries as
single-row tables, 2026-03-30 → 2026-04-14. Tier history and the Session-040 detail block are
not entries and are excluded from the count.)

Shape of real entries (OUTCOME column quoted, shortened only where marked):

- `2026-03-01 | T2 | ZOMBIE FLAG | claudesidian-mcp connection test — blocked 6+ sessions…`
  → OUTCOME: **"Flagged ZOMBIE in TASKS.md"**
- `2026-03-30 | T2 | FALSE CONFIDENCE | Jeff Brocklebank labeled "brother" to Sage in dossier —
  original source said "likely relation: brother or father." Hardened inference into fact…`
  → OUTCOME: **"Downgraded all to INFERRED. Evidence package corrected."**
- `2026-04-07 | T2 | REPEAT MCP BUG — RUSSIL REPLY SENT WITHOUT REVIEW | Used reply with
  draft:true to draft a reply… It sent. AGAIN…`
  → OUTCOME: **"Ponyboy said it's fine. Logged anyway. Third time = unforgivable."**

**Verdict, two layers:**

1. **The Seal closed — PROVEN.** This was not a cut-list with an empty outcome column. Every one
   of the 16 decisions logged between 2026-03-01 and 2026-04-14 carries an outcome: a flag
   planted, a correction applied, a send blocked, an audit produced, the operator's reaction
   recorded. The March loop's accountability half demonstrably ran for ~6 weeks.
2. **But the outcomes are dispositions, not measurements.** Every OUTCOME is a contemporaneous
   resolution recorded by the agent at seal time — what was done about the cut, then — not a
   later, independently measured response from the world, and no entry records a deferred
   verification. Nothing in the log references ResponseTracker, `response_events`, or any
   measured follow-up. So the hinge the dig identified (DIG §1.4/§2.4: the OUTCOME column is
   where ResponseTracker was supposed to plug in) was filled by hand, by the same agent, at
   seal time — **the Tracker half of the loop has no footprint in this artefact, and the two
   halves were never joined in anything recovered here.**

Also observed: from 2026-03-30 on, the log's centre of gravity shifts from task cuts to
failure/incident self-reports (FALSE CONFIDENCE, BOOT VIOLATION, OPSEC FAILURE, SYSTEMIC
METHODOLOGY FAILURE, hallucination-class errors) — the Seal functioned in practice as an
accountability/incident log, which is a broader use than the protocol's cut taxonomy describes.

---

## 4. TEST FILE — executed as-is, nothing fixed

`test_response_tracker.py` (295 lines, 27 tests: 10 classify/record unit tests, 17 DB-fixture
tests) was run read-only in place with the estate's pytest venv
(`~/workspace/.pytest-venv/bin/python -m pytest`, Python 3.12.3). Verbatim result:

```
10 failed, 17 errors in 1.00s
```

Every failure and error has the same single root cause:

```
ModuleNotFoundError: No module named 'lucidota_core'
```

- The 10 unit tests fail at the import inside each test body
  (`from lucidota_core.investigation.response_tracker import classify_response`).
- The 17 DB tests error in the fixture, which imports `lucidota_core.store.db_backend` and
  `lucidota_core.store.schema` — the `lucidota_core` package (store backend + schema) is **not
  in the recovery set and not present on this machine**, so the recovered module is never even
  reached by its own suite. **0 passed — and 0 assertion failures: the suite's verdict on the
  code itself is UNRUNNABLE in this environment, not negative.**

Supplementary probe (grading only; the artifact was not modified): the recovered module imports
standalone on pure stdlib (its header promises "no external dependencies at import time" — true)
and its classifier behaves exactly as written:

```
stealth:    ('evasion', 0.9, True,  'STEALTH DELETION: content was 300 chars, now 0 chars…')
silence20d: ('silence', 0.75, False, 'No content change observed 20 days after filing. Consistent with OBSTRUCTIONIST or LEGAL_DEFENSE profile.')
fast48h:    ('evasion', 0.6, False, 'Content changed within 1.5 days of filing (48h window = reactive evasion signal).')
dissolution:('evasion', 0.95, False, 'OrgBook entity shows dissolution/inactive status after filing…')
```

One era-lock worth recording: `test_deadline_entities_included` seeds a South Seas entity and
expects `get_active_watch_entities(threshold=400)` to return it — but the function skips overdue
deadlines (`days_left < 0: continue`), and the hardcoded deadline is 2026-03-30. **That test
cannot pass on any run after 2026-03-30 even with the full package present** — the suite is
locked to its operational window.

---

## 5. DID THE CODE EVER RUN LIVE?

Evidence inside the recovered files themselves:

**Written against live targets in a live window — PROVEN.**
- `_KNOWN` hardcodes the operator's real, active matters: DP-2025-00665 (South Seas /
  1309910 / Rakhra, deadline **2026-03-30**) and "RTB Dispute #910237063 hearing"
  (Hutchinson, **2026-04-10**). These are the same case identifiers the Knife log protects
  (City of Vancouver DP-2025-00665 correspondence; BCFSA Hutchinson matters in the KEPT list).
- The module header: active mode "Used for Rakhra / March-30 window." The evasion keyword list
  is tuned with target names (`south seas`, `propertysage`, `selmak`, `oakwyn`, `sunwise`),
  not generic vocabulary. Header constraints ("FREE_MODE safe", "ASCII-safe for Windows
  cp1252") are written for a specific runtime.
- The test file seeds a real target ("South Seas Development Ltd.") and real director names
  ("Directors: Gurpreet Rakhra").

**Actual execution — UNKNOWN from the files in hand.**
- No run artefacts exist in the recovered set: no populated database, no observation rows, no
  run logs, no output files. The only dates in the code are the operational deadlines; probe
  timestamps are generated at runtime. Nothing in either file records that `record_observation`
  was ever called outside a test.
- The one execution-adjacent artefact in the family — the media sibling's 140 B `.json` state
  file in the Mar 14 archive manifest — was **not downloaded** (no Drive id in the dig report)
  and would in any case evidence the sibling, not this module.

**Verdict:** a production-shaped module aimed at named live targets with real deadlines —
not a toy or a sketch — but whether it ever executed against them remains UNKNOWN, exactly
where DIG §2.3 left it. The files prove intent and readiness; they contain no trace of a run.

---

## 6. BOTTOM LINE

| Question | Answer |
|---|---|
| Does the code implement the recovered design? | **Mostly PROVEN** — passive base, taxonomy, stealth flag, target_response_log, feature vector all present and probe-verified. Three gaps: `response_events` ABSENT, active trigger PARTIAL (hardcoded deadlines, not action-armed), identifier-stealth + profile labels ABSENT (prose only). Two of five response types unreachable from the classifier. |
| Was the Knife log's OUTCOME column filled in real entries? | **YES — 16/16 filled, 0 empty**, 2026-03-01 → 2026-04-14. The Seal recorded decisions *with* outcomes. The outcomes are contemporaneous dispositions, not measured responses — the Tracker half never joined the log. |
| Does the test file run? | **NO — 10 failed, 17 errors, 0 passed**, all `ModuleNotFoundError: lucidota_core` (package not recovered / not on this machine). No assertion ever executed. The module itself imports and classifies correctly standalone. One test is era-locked past 2026-03-30 regardless. |
| Did the code ever run live? | **UNKNOWN.** Hardcoded real targets + real deadlines prove it was written for the live March-30 window; no run artefact exists in the recovered files. |

No code was changed anywhere in this mission. Recovery + grading only.
