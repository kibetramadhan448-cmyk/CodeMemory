# CodeMemory Architecture

## 1. Design direction

CodeMemory is an experimental memory and reasoning architecture. It investigates explicit representations of memories, attributes, relationships, evidence, time, hypotheses, procedures, and multimodal observations.

The design is intended to complement rather than simply rename vector retrieval. Search and embeddings may be useful components, but they are not treated as the entire memory or reasoning architecture.

## 2. Knowledge and reasoning layers

### Structured memory and indexes

The foundation stores memories and structured attributes. Later layers add graph traversal, feature clusters, hierarchy, incremental indexes, and unified retrieval.

### Cross-memory reasoning

The V2.6 milestone introduced reasoning across multiple memories rather than treating each retrieved record independently.

### Evidence and temporal knowledge

The V2.7–V2.9 milestones introduced evidence provenance, bitemporal assertions and event records, and belief revision. These mechanisms are intended to make the origin and changing validity of information inspectable.

### Query and proof-oriented reasoning

The V3.0–V3.3 milestones introduced query planning, multi-hop proof paths, three-valued hypotheses, and procedural memory.

### Multimodal memory and ingestion

V3.4 introduced persistent media assets, extracted segments, optional vector storage, and links from media segments to other memory objects.

V3.5 introduced registered perception adapters and ingestion jobs. The ingestion worker persists adapter-produced observations while recording job state and processing events.

### Media quality and temporal event indexing

The V3.6 milestones add quality assessments, timeline assessments, speech-activity regions, alignment summaries, cross-media temporal links, event windows, and a persistent event-observation index.

## 3. V3.6.4 event-index data model

The event index associates observations with time windows. The benchmark included three observation categories:

1. `video_frame`: sampled video-frame observations.
2. `vad_activity_region`: speech-like activity regions detected by VAD.
3. `localized_audio_transcription`: Whisper segments transcribed from individual VAD regions.

A single observation may overlap multiple event windows. Consequently, the number of event-index records is not the same as the number of unique source observations.

For the benchmark:
- 10 sampled video frames were indexed.
- 3 VAD activity regions were detected.
- 3 localized Whisper segments were produced from those regions.
- The observations were associated with 11 event windows.
- The resulting event-observation index contained 32 records.

## 4. Evidence boundaries

CodeMemory distinguishes several levels of association:

- **Temporal overlap:** two observations occur during overlapping time intervals.
- **Source association:** observations are linked to the same source media or parent asset.
- **Entity association:** observations are linked to a shared entity using an explicit linking method and status.
- **Semantic agreement:** independently interpreted observations support compatible meanings.
- **Claim verification:** evidence is assessed against a particular claim under explicit rules.

Temporal overlap alone does not prove semantic agreement, causation, identity, or truth. Model-generated captions and transcripts remain observations with provenance and quality limitations.

## 5. Quality and uncertainty

Perception outputs can be incomplete, duplicated, or incorrect. The prototype therefore records quality flags and timeline coverage assessments rather than assuming that model output is ground truth.

Quality rules and heuristic scores are not calibrated probabilities unless a specific calibration procedure is documented and validated.

## 6. Integrity and evolution

The prototype has been developed additively. New indexes and feature tables are added without changing the protected core memory tables in the V3.6.4 benchmark. SQLite integrity checks and protected row-count audits are part of the development verification process.

Future public releases should include reproducible migrations, tests, schema documentation, and benchmark fixtures that do not contain private data.
