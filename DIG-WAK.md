# DIG-WAK — ROOT-003 recovery dig (Wave 2, workflow 1)

**Question:** the capability map cites ROOT-003 — "WAK — workflows as knowledge,
dependencies and conditions that reverse conclusions." What actually exists?

**Verdict up front:** WAK exists as a **record-format specification with three
worked examples**, embedded as §8 of one canonical document. It is a precise,
small, genuinely well-formed design for invalidation-carrying claims. **No
implementation exists anywhere in the searched estate** — no code, no engine,
no second spec document. A register mention alone would have been a lead; this
dig found the primary text the register was summarizing, and the primary text
is a format, not a system.

---

## 1. What exists, with provenance and hashes

### 1.1 The primary artifact (one document, four copies, one §8)

`GO_ONTOLOGY_v1_LOCK.md`, §8 "WAK RECORDS (workflow-as-knowledge;
derive/infer boundary explicit)" — a code block defining five record forms
with three fully worked inference examples.

| Copy | Location / ID | SHA-256 |
|---|---|---|
| Countersigned canonical | `~/workspace/go50-lab/canonical/GO_ONTOLOGY_v1_LOCK.md` (§8 at line 233) | `d8210a4c569a069be2daf383ff6fcd88bcbf95d447199b2882660f79f07f84c1` |
| As-found candidate draft | `~/workspace/go50-lab/canonical/GO_ONTOLOGY_v1_LOCK.as-found-2026-11-27.md` (§8 at line 228) | `ca76314408bd94ca05a6e4e2ca132656645c6bd3db2b6e854840eb3d3eacbc27` |
| Drive copy (Hypertimeline source) | source `17HeaOfMQ8-hoCv5VIoqNugj3Z8LFfLNB`; §8 = chunk `3e14d3ac9a027aae…`, source lines 225–266 | chunk `22e3df4c332594847255d07ad20f02524864df00e813981d667ae5f88df78c5b` |
| shambhala-original tree copy | source `local:shambhala-original@ad1e19aa/GO_ONTOLOGY_v1_LOCK.md` | (per DB chunk scan, §8 present) |

Further identical mirrors of the same document sit in shambhala-derived
restore/ingest trees (restored/shambhala, shambhala-review2-17,
shambhala-ingest, mfspx-ingest-2026-11-27, bench-amem, cute-city-wiring) —
one document, widely mirrored; no variant §8 text was found in any of them.
Two ingest-pipeline JSONL files (drive-archive-embed backlog, shambhala-ingest
mneme) carry the lock's chunks in transit — they contain `reverses-if` but
zero occurrences of `ROOT-003`, i.e. pipeline copies, not register material.

**§8 is byte-identical between the as-found draft and the countersigned lock**
(diff over the extracted §8 sections: no differences). The WAK text was not
edited during ratification.

**Provenance (the document's own honesty note, §Status):** drafted by Muse in
a sandboxed container from the transcript of the **2026-07-12/13 "5×10 fidelity
exam" session**; countersigned as canonical by the operator 2026-11-27
(ruling D1). `canonical/SOURCE-REGISTER.md` (sha256 `413942f8064ee9a164…`)
registers the draft's provenance as "mFSpx/shambhala (private), bundle mirror"
and describes the file as containing "WAK records."

**The exam transcript itself is not archived beside the lock** — §9 of the
document leaves "Session transcript archived beside this file as the
validation receipt" unchecked, and no source matching the exam transcript was
found in the Hypertimeline sources index under exam/fidelity names. The
worked examples' evidence base is therefore referenced, not recovered.

### 1.2 The register entry (the lead that started this dig)

Capability map, historical lead index, line 358 (verbatim):

> | ROOT-003 | WAK workflow-as-knowledge inference/decision records |
> knowledge-provenance component | Context snapshots, derived objects,
> inference records with reverses-if clauses, dependencies and pending
> operator decisions. |

The map's family 02 trace also lists ROOT-003, and family 05 names WAK as a
historical candidate for workflow authoring/execution. The register JSON the
map cites as its source (`Ponyboy-Software-History-Register.json`) was **not
located** in the searched surfaces (hypertimeline-analysis-2026-11-27,
bedrock-ii, OPERATION-LOST-AND-FOUND, restored/, the DB sources index, the
salvage home-file inventory). The row text is proven; the register file
itself remains a lead.

### 1.3 Secondary analysis (the estate reasoning *about* WAK)

The go50-lab hypothesis packets treat the §8 records as live objects:

| File | SHA-256 | What it does with WAK |
|---|---|---|
| `go50-lab/hypotheses/A-05-DECAY-TWIN-SPLIT.md` | `4c329fca385af4d68…` | Rules the lock survives a decay model because "i-lock-1's reverses-if conditions are **event-triggered, not time-triggered**" |
| `go50-lab/hypotheses/A-15-SELF-REFERENCE.md` | `5a25b45f13db9f07d3…` | Adopts i-lock-1's posture as the lab's standing verdict form for completeness: "0, held open, **with named evidence that would move it**" |
| `go50-lab/hypotheses/A-21-THE-EXAM.md` | `acb24f74e4678d4b9…` | Confirms the exam instrument could not have produced more than "held, with named reverses-if" |
| `go50-lab/hypotheses/W2-POPPER-CROSS-CONSISTENCY.md` | `ae5bfc6543e0d90b4…` | Characterizes reverses-if precisely: "an **intended-future-interaction annotation** on the claim's anchor" |
| `go50-lab/semantics/W9-WHITEHEAD-PERSISTENCE.md` | `1daa30a646c8b3fec…` | Cites "§8 WAK records" among sources read in full for a persistence-semantics packet |

### 1.4 Negative results (searched, not found)

- **Corpus-wide chunk scan** (Hypertimeline DB, set-based `LIKE` over all
  chunks for `inference-record` / `context-snapshot` / `reverses-if`):
  exactly **2 sources** match — the Drive copy and the shambhala-original
  copy of the same one document. No other document in the ~1.1M-chunk corpus
  uses the WAK forms.
- **FTS token `wak`**: exactly 1 source (the same document). All other
  `reverses` FTS hits are investigative/legal prose (e.g. COLLUSION_GRAPH.md —
  a person reversing a tenancy status), verified by reading the chunks.
- **Code indexes**: `TOOL-INDEX.jsonl` and `ALGO-INDEX.md`
  (hypertimeline-analysis-2026-11-27) contain **zero** WAK mentions.
  `open-ontology/src` + `SPEC.md`: zero matches for reverses/inference-record.
- No file named for WAK exists in the sources index (only wakelock_plus
  folders, a wakeup note, and shambhala's unrelated `030_absurd_wake_plane.sql`).

---

## 2. The invalidation primitive, stated precisely

The carrier is the **`inference-record`** s-expression — one node type in a
five-form record family:

```
(context-snapshot  <id> :from (<evidence-source>…))              ; frozen evidence set
(derived-object    <id> :value <v> :from (<src>…) :method <m>)   ; mechanical fold — the "derive" side
(inference-record  <id> :judgment <claim>
                       :context (<snapshot/derived/inference ids>…)
                       :extreme-not-taken <rejected stronger claim + why>
                       :reverses-if <falsifying condition>
                       :confidence <:held|:provisional>
                       :depends-on (<record ids>…))              ; the "infer" side
(decision-record   <id> :motion <m> :options (…) :note <n>)      ; pending operator gate
```

**"The conditions under which this conclusion stops being valid" live in
exactly one place: the `:reverses-if` field of `inference-record`.** Its
three attested instances (§8, verbatim):

1. i-lock-1: *"a hostile human ontologist finds a judgment inexpressible in
   the 50, or LFM fine-tune on it fails to beat baseline routing"*
2. i-lock-2: *"operator re-seats any benched term with a production the 50
   cannot compose"*
3. i-lock-3: *"operator strikes or re-cuts the strata on review"*

Properties of the primitive, exactly as specified (and not one inch beyond):

- **It is a natural-language event predicate, not a machine-evaluable
  condition.** Every attested reverses-if names a future *event* — an
  observation someone makes or an action the operator takes. Nothing in the
  found material defines a syntax, an evaluator, or a trigger for it. W2's
  characterization is the honest one: an intended-future-interaction
  annotation. A-05 adds the one semantic ruling that exists: event-triggered,
  not time-triggered (no TTL/decay semantics).
- **Invalidation scope is carried by `:depends-on`**, an explicit edge list
  from an inference-record to the derived-objects and inference-records it
  rests on (i-lock-2 depends on i-lock-1; i-lock-1 on d-lock-1; i-lock-3 on
  nothing). Together with `:context`, this forms a DAG over claims and
  derivations — the structure a propagation algorithm *would* traverse. **No
  propagation algorithm, recompute rule, or state transition on reversal is
  defined anywhere in the found material.** When a reverses-if fires, the
  format says the claim is reversed; who notices, and what happens to
  dependents, is unspecified.
- **`:confidence` is a ternary-style posture** (`:held` / `:provisional`),
  and `:extreme-not-taken` records the stronger claim that was considered
  and rejected, with the reason — the claim carries its own rejected
  alternative as part of the record.
- **The derive/infer boundary is the format's spine:** `derived-object` is
  reserved for mechanical folds over evidence (`:method` named, e.g.
  "tally-fold over per-question ternary scores"); judgment may only enter
  through `inference-record`. Evidence enters only through
  `context-snapshot`'s frozen `:from` list.

**Name-vs-artifact gap, flagged:** the name promises *workflows*; the
artifact demonstrates the format exclusively on **knowledge claims about the
ontology board itself**. No worked example encodes a workflow with steps,
conditions on steps, or a procedure. As recovered, WAK is a claim-provenance
format, not yet a workflow format.

---

## 3. Graded claims

| Claim | Grade | Basis |
|---|---|---|
| ROOT-003 register entry exists as cited | **PROVEN** | Capability map line 358, verbatim above |
| WAK record format (5 forms, reverses-if, depends-on) exists as primary spec text | **PROVEN** | §8 of the countersigned lock, byte-identical in the as-found draft; 4 copies located |
| §8 was drafted from the 2026-07-12/13 exam session and countersigned 2026-11-27 | **PROVEN** (as the document's own attested provenance) | Lock Status block + SOURCE-REGISTER.md |
| The exam transcript is archived with the lock | **DISPROVEN** (as of the lock text) | §9 checklist item unchecked; no matching DB source found |
| A WAK implementation/engine exists | **UNSUPPORTED → treated as DISPROVEN for all searched surfaces** | Corpus-wide chunk scan (2 sources, both the same document); zero hits in both estate code indexes; zero in open-ontology |
| Invalidation *propagation* semantics were ever specified | **DISPROVEN** in the found material | §8 defines the annotation only; W2/A-05 confirm the annotation reading; no algorithm exists in any located text |
| The register JSON file itself is recovered | **UNKNOWN** | Row text proven; file not located in searched surfaces |
| WAK was used for actual workflows (not just ontology claims) | **UNKNOWN** | No attested instance beyond the three self-referential examples |

---

## 4. Salvage verdict — for the self-correcting-graph composition

**Directly reusable (take as-is):**

1. **The five-form record schema as the claim layer's data model.** It is
   small, complete for its purpose, and already ratified — it survived a
   countersign and a laboratory's adversarial packets without amendment.
   `inference-record` is exactly the composition's invalidation-carrying
   node at the representation level: judgment + frozen context + dependency
   edges + named falsifier + confidence posture + rejected alternative.
2. **The derive/infer boundary as an architectural rule.** Derived objects
   are mechanical folds with named methods; judgments are separate records
   that *reference* derivations. This maps 1:1 onto the composition's
   evidence → derived → conclusion layers and keeps LLM judgment out of the
   derivation path by construction.
3. **`:depends-on` as the affected-region structure.** The DAG the
   composition needs for "recompute only affected regions" is already the
   format's native shape; i-lock-2 → i-lock-1 → d-lock-1 is a working
   three-level example.
4. **`decision-record` as the operator-gate form** — pending motions with
   enumerated options, matching the estate's existing approval discipline.

**Must be built (the format deliberately does not contain it):**

1. **A machine-checkable subset of reverses-if.** As attested, the falsifier
   is prose adjudicated by whoever notices the event. The composition needs
   reverses-if conditions expressed over typed events on the evidence store
   (new evidence of class X, operator action Y, derived-object Z changed) —
   with prose retained as the human-readable rendering, not the mechanism.
2. **Propagation + recompute semantics.** What state a reversed claim's
   dependents enter (suspended? recomputed? flagged?), in what order, and
   what a reversal receipt looks like. None of this exists in WAK; it is the
   composition's real design work, and the graphapp substrate (dependency
   reachability over the actor graph) is where it would execute.
3. **A workflow-shaped example set.** Before claiming "workflows as
   knowledge," the format needs attested instances where the records encode
   a procedure — steps as derived/inference records with reverses-if on
   step outcomes. Currently zero exist.

**Bottom line:** WAK is the rarest kind of rediscovery — a small, ratified,
internally consistent *representation* whose missing half (evaluation and
propagation) is cleanly separable from the half that exists. Recover the
schema verbatim; build the machinery it always assumed someone else would
write. Do not cite WAK as a working system in any composition document —
cite it as a PROVEN format with an UNSUPPORTED implementation history.

---

*Method note: all corpus queries were set-based SQL against the read-only
Hypertimeline DB (FTS5 MATCH + one grouped LIKE scan over chunks); file
evidence is hash-pinned above. Coverage: Hypertimeline chunk corpus,
go50-lab, open-ontology, estate TOOL/ALGO indexes, salvage inventory,
bedrock-ii, Lost & Found, restored/. The full-workspace grep for
ROOT-003/reverses-if across all .md/.json/.jsonl files has since completed:
every hit is the lock document, its mirrors, the go50-lab packets, or this
programme's own pastes — no register JSON and no second WAK document exists
in the workspace under those extensions.*
