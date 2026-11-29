# SHEAF H1 — FROZEN PROTOCOL

Experiment: H1 — sheaves improve consistency across local knowledge
representations (design: ~/workspace/polymath-factory/REDTEAM-SHEAF.md §2.3;
this protocol freezes the operationalization before any arm is executed).
No arm (sheaf, graph-matching, vector, sensitivity) may be run before
this file exists and its sha256 is recorded in SHEAF-H1-RESULTS.md.
Pre-protocol activity was limited to aggregate data reconnaissance
(GROUP BY counts only); every such number is disclosed in the results
file. No arm output of any kind was produced before this freeze.

## 0. Claim bound (hard-tail closure, in this protocol's own words)

Verdicts apply ONLY to the resolved stratum: conversation/file entities
whose content identity is attested by a content sha256 carried in at
least one knowledge-graph representation (582 entities, 1,139
representations). The unresolved mass of the knowledge graph — the
overwhelming majority of its 78,817 nodes, where the hard
entity-resolution cases live — is EXCLUDED, because no ground truth
exists for it. Nothing in this experiment is claimed about that mass.

## 1. Ground truth and its independence (circularity risk a)

- Entity identity label: two representations are the SAME entity iff
  their properties carry the identical content `sha256` (the hash of
  the underlying source file's bytes, computed by the ingest pipelines
  at parse time). 557 sha256 values × exactly 2 representations;
  25 sha256 values × 1 representation (singletons, included).
- Independence argument: the label is a function of the source file's
  BYTES. Every arm input (below) is a metadata attribute (title, file
  name, dates, conversation UUID, message counts, chunk embeddings).
  No arm input computes, contains, or is derived from the content hash;
  metadata-identical representations with different content (and
  content-identical representations with divergent metadata) both
  occur in this corpus, so the label is not a function of the inputs.
  Storage provenance is shared (the hash sits in the same properties
  JSON as the metadata — that is how the extract finds it), but the
  information the arms receive excludes the label field itself (§2).
  A07's cross-store census (~/workspace/bedrock-ii/team-a/A07/
  consistency.md) independently verified the store state this
  experiment reads.
- CONFLICT label (criterion 3 only): an entity is CONFLICTING iff
  asserted_count ≠ structural_count, where asserted_count is the
  `messages` value carried by the entity's representation that has one
  (exactly one rep carries it, by construction of the parse views;
  entities where zero or both reps carry it are excluded from the
  criterion-3 set and counted), and structural_count is the number of
  message-type knowledge-graph nodes whose properties.conversation_id
  equals the id of the entity's conversation-type representation
  (entities without exactly one conversation-type rep are excluded
  from the criterion-3 set and counted). Both counts are properties of
  the representations' own views (asserted by one parse view, realized
  in the other's attached message set); neither uses the sha256 label.

## 2. Answer-key exclusions (circularity risk b)

- `source_id` is EXCLUDED from every arm's inputs. It is used only
  inside extraction SQL joins (to attach chunk embeddings and source
  rows) and never reaches the harness.
- `sha256` is the label source ONLY. Excluded from every arm's inputs.
- (source_id, type) multiplicity is NOT used as ground truth anywhere
  in this experiment. Measured reason: GROUP BY (source_id, type) over
  the knowledge graph yields 547 multi-node groups / 16,621 "extra"
  nodes, but 546 of the 547 groups are type='message' nodes sharing a
  container source file — distinct messages of one conversation, not
  duplicate representations of one entity (verified by direct row
  inspection: e.g. source 0bba6ed4… holds 3 message nodes whose
  record_pointers are disjoint line ranges, matching its conversation
  node's declared message count of 3). The kernel-bench PLAN's merge
  reading of that figure would merge distinct messages. The duplicate-
  representation phenomenon the design intends exists in this DB keyed
  by content sha256 (§1) and is what this experiment tests.
- `type` and `provider` are VIEW IDENTITY only: the sheaf arm uses
  them to select which restriction map applies to a representation;
  the baselines may use them the same way (to know which fields a view
  carries). They are EXCLUDED from all scoring features in all arms
  (no arm may score a pair using type/provider equality or difference).

## 3. Views and the shared field set (baseline parity, risk d)

Three overlapping local views over each entity, all in-estate:
- View A (ChatGPT parse): document-type representation, provider
  'chatgpt' — carries title, file, created, updated,
  chatgpt_conversation_id, asserted message/user-turn counts.
- View B (Claude parse): conversation-type representation, provider
  'claude' — carries title, file, created, updated,
  claude_conversation_id, branch_model; its realized message set is
  attached as message nodes (structural count).
- View C (Drive/source index): document-type representation without a
  provider (Drive metadata: url, title, mime_type, size, timestamps),
  and the sources-table row for the entity's file.
Views pair up per entity as (A,B), (A,C), or same-view strata pairs;
the pairing composition is reported from the extract, not assumed.

SHARED FIELD SET — arms A and B receive exactly these fields per
representation, and no others: title, file, created, updated,
uuid (= coalesce(chatgpt_conversation_id, claude_conversation_id)),
asserted_count (the rep's own `messages` value, if it carries one),
structural_count (defined in §1, attached to the conversation-type
rep; other reps carry "absent"). Arm C (vector retrieval) is defined
by the design as embedding similarity; its input is the mean of the
flagship model's (nemotron-3.5-embed-1b) chunk embeddings over the
representation's source file — a different modality by design, stated
here so the parity boundary is explicit: A and B have strict field
parity; C is the design's own embedding arm.

## 4. Candidate set and tasks

- Candidate pairs: ALL unordered pairs of the 1,139 representations
  (648,091 pairs). No blocking (blocking would import designer choices
  into the candidate set; the full set is computable).
- Task 1 (kill criterion 1): SAME-entity detection. Score every
  candidate pair; flag SAME at each arm's frozen threshold; report
  precision / recall / F1 against the §1 label.
- Task 2 (kill criterion 3): inconsistency localization. Eval set =
  SAME-entity pairs whose entity has a defined CONFLICT label (§1).
  Each arm ranks pairs by its inconsistency score; report AUC
  (Mann–Whitney) of CONFLICTING vs CONSISTENT pairs.

## 5. Arm A — cellular sheaf (frozen specification)

Base graph: the candidate graph (vertices = representations,
edges = candidate pairs). Stalks: every vertex and every edge carries
the shared coordinate space S of dimension 37:
- coords 0..31: title token hash bag-of-words — tokens = lowercase
  alphanumeric splits of title; each token hashed with FNV-1a 64-bit,
  bucket = hash mod 32, +1.0 per token; the 32-vector is L2-normalized
  (empty title → zero vector, present).
- coord 32: created date as (days since 2020-01-01)/365.25.
- coord 33: updated date likewise.
- coord 34: uuid coordinate: (FNV-1a-64(uuid) >> 11) / 2^53 ∈ [0,1).
- coord 35: count coordinate: log1p(count)/log1p(600), where count is
  the rep's asserted_count if it carries one, else its
  structural_count if defined, else ABSENT.
- coord 36: file coordinate: (FNV-1a-64(file) >> 11) / 2^53 ∈ [0,1).
A coordinate is PRESENT at a vertex iff the underlying field exists
for that representation (dates parse as YYYY-MM-DD; uuid/count/file
present iff the field exists). Restriction maps: for each incidence,
the restriction is the identity on coordinates present at that vertex
(coordinates are already expressed in shared terms — the views were
projected onto the shared field set of §3 at stalk construction; this
projection IS the restriction-map protocol, and it is fully specified
here without any reference to labels). Edge difference for coordinate
k uses only edges whose both endpoints have k present.

Consistency computation (sheaf Laplacian, Hansen–Ghrist L = δᵀδ):
solve for the nearest globally consistent assignment x minimizing
  Σ_edges Σ_k present-at-both (x_u,k − x_v,k)²  +  μ Σ_v Σ_k present (x_v,k − a_v,k)²
with μ = 1.0 frozen, a = observed stalk data. Per-coordinate
conjugate-gradient solve of (L_k + μ M_k) x = μ M_k a_k, tolerance
1e-10 relative residual, max 2,000 iterations. Per-edge residual
energy e(u,v) = Σ_k present-at-both (x_u,k − x_v,k)².
- Task 1: SAME score = −e(u,v); flag SAME iff e(u,v) ≤ τ_E = 0.02 (frozen).
- Task 2: inconsistency score = e(u,v).
Implementation: if the `harness_space` GraphSheaf crate proves usable
(fetchable AND its API supports masked diagonal restriction maps and
the Laplacian solve above), use it; otherwise implement the sheaf
Laplacian directly in the harness crate. The choice and its grounds
are recorded in the results file.

## 6. Arm B — ordinary graph matching (frozen specification)

Disagreement d(u,v) = number of fields in {title, file, created,
updated, uuid} that are present at both representations with unequal
values (exact string equality; dates compared as strings).
- Task 1: flag SAME iff d(u,v) = 0 (frozen).
- Task 2: inconsistency score = d(u,v).

## 7. Arm B+ — sensitivity arm (pre-registered, not a kill arm)

Task 2 only: inconsistency score = |asserted_count − structural_count|
of the pair's entity (0 if undefined → excluded pairs stay excluded).
Pre-registered interpretation: if AUC(B+) ≈ AUC(A) on Task 2, any
sheaf localization advantage over Arm B is attributable to the count
feature's availability, NOT to sheaf consistency machinery, and the
results file must say so in those terms.

## 8. Arm C — vector retrieval (frozen specification)

Representation vector = arithmetic mean of the flagship model's chunk
embedding vectors over the representation's source file (via
chunk_embedding_map rep chunks where the map is the estate's canonical
assignment; direct embeddings rows otherwise — the extract records
which). Pair score = cosine similarity.
- Task 1: flag SAME iff cosine ≥ 0.999 (frozen).
- Task 2: inconsistency score = −cosine.
Coverage rule: pairs where either representation lacks a vector are
UNSCORED by C. C's metrics are reported on its covered subset, and
arms A and B are additionally rescored on that identical subset for
the head-to-head; full-set A/B numbers remain primary for criterion 1
unless C is the better baseline on the covered subset, in which case
criterion 1 is applied on the covered subset with A and B rescored —
stated here so the comparison set cannot be chosen post hoc.

## 9. Metrics (all arms, identical conditions)

Accuracy: precision, recall, F1 (Task 1); AUC (Task 2). Latency: wall
seconds of the arm's scoring run (harness process, extract loading
excluded and reported separately). Memory: peak RSS (VmHWM) of the
arm's harness process. Computational cost: CPU-seconds (utime+stime,
from /proc/self/stat) of the arm's harness process. Same machine, same
extract files, same candidate set.

## 10. Kill criteria (verbatim from REDTEAM-SHEAF.md §2.3)

1. Sheaf arm fails to beat the better baseline by ≥5 F1 points at
   ≤2× the baseline's computational cost → H1 DEAD for this estate.
2. Circularity kill: if the restriction maps cannot be fully
   specified without consulting the ground-truth reconciliation
   labels, the experiment is VOID and H1 is recorded as untestable
   as posed. (This protocol is the specification; §5 was written
   from the field set of §3 alone. The results file records whether
   any specification step required label access — none did.)
3. If per-edge sheaf energy does not localize known inconsistencies
   better than baseline per-pair scores (AUC comparison), the H¹
   selling point is DEAD even if global detection ties — reported
   separately from the criterion-1 verdict.

## 11. Execution discipline

Extraction is bulk set-based SQL only (joins / GROUP BY / set ops),
each statement's EXPLAIN QUERY PLAN recorded; no per-row fetch loops.
All computation in the Rust harness. Builds and runs under systemd
(runner script exporting HOME and the cargo PATH; unit sheaf-h1).
Any deviation from this protocol discovered during execution is
recorded in the results file as a deviation, never silently absorbed.
