# CodeMemory

**An experimental architecture for structured, evidence-aware, temporal, and multimodal AI memory and reasoning.**

CodeMemory explores ways for AI systems to store information as more than isolated text passages or vector-search results. The project combines structured memory, relationships, evidence provenance, temporal assertions, belief revision, query planning, and multimodal observations.

> **Project status:** Research prototype. The public repository is being established incrementally. The active prototype has been developed and tested in Kaggle notebooks; the complete implementation has not yet been published here.

## Why CodeMemory?

Many retrieval-augmented systems focus on finding passages that resemble a query. CodeMemory investigates a different and complementary direction: representing knowledge explicitly, tracking where claims came from, reasoning across linked memories, and preserving how observations relate over time.

The goal is not to claim that CodeMemory is already better than RAG or existing memory systems. The goal is to build, test, and publish mechanisms that can be independently inspected and compared.

## Current architecture

The prototype has been developed through the following capability layers:

| Layer | Capability |
|---|---|
| V1 | Structured memory foundation |
| V2.1 | Graph traversal and relationship exploration |
| V2.2 | Feature clustering |
| V2.3 | Hierarchical memory index |
| V2.4 | Incremental indexes |
| V2.5 | Unified retrieval |
| V2.6 | Cross-memory reasoning |
| V2.7 | Evidence provenance |
| V2.8 | Bitemporal assertions and event records |
| V2.9 | Belief revision |
| V3.0 | Query planning |
| V3.1 | Multi-hop proof paths |
| V3.2 | Three-valued hypotheses |
| V3.3 | Procedural memory |
| V3.4 | Multimodal asset and segment storage |
| V3.5 | Adapter-based media ingestion jobs |
| V3.6 | Media quality assessment, activity detection, timeline alignment, and cross-modal event indexing |

These labels describe prototype development milestones, not claims that every component is production-ready.

## V3.6.4: verified multimodal timeline benchmark

The latest completed media benchmark indexed observations from a short video and its extracted soundtrack.

| Measurement | Result |
|---|---:|
| Event windows | 11 |
| Sampled video-frame observations | 10 |
| VAD activity-region observations in the event index | 11 |
| Localized transcription observations in the event index | 11 |
| **Total event-observation records** | **32** |
| Independently transcribed VAD regions | 3 |
| Localized Whisper transcript segments | 3 |
| SQLite integrity check | `ok` |

**Important counting detail:** the 11 VAD observations and 11 localized transcription observations are timeline links across event windows. They refer to three underlying VAD regions and three localized Whisper segments; they are not 11 independent audio detections or 11 separate Whisper inference runs.

The event index associates visual frames, speech-like activity regions, and localized transcription segments with overlapping time windows. This establishes temporal co-indexing. It does **not** establish that the audio semantically describes the visible scene.

The benchmark repair preserved the existing core memory tables and their verified row counts:

| Protected table | Rows |
|---|---:|
| `memories` | 1,000,000 |
| `cm_attributes_v14` | 3,000,000 |
| `cm_feature_clusters_v22` | 15,359 |
| `cm_cluster_members_v22` | 3,000,000 |
| `cm_hierarchy_nodes_v23` | 15,391 |
| `cm_hierarchy_edges_v23` | 15,383 |

These are development-database measurements. The database itself is **not** included in this repository.

## Known limitations

The project publishes failures and uncertainty as part of its engineering record:

- In the video benchmark, the BLIP caption model generated repeated and unsupported scene descriptions. Ten sampled frames produced only three unique captions. Captions are therefore treated as model outputs requiring verification, not ground truth.
- In the long standalone-audio benchmark, Whisper's timestamped output covered only part of the approximately 182-second file and showed repetition pathologies in some chunks. The extraction is not considered a complete or verified transcript.
- Voice activity detection identifies speech-like acoustic regions; it does not prove that speech is present or that a transcript is correct.
- At the V3.6.4 benchmark snapshot, media embedding vectors and verified semantic entity/evidence/claim links had not yet been populated. Temporal overlap must not be described as semantic alignment.
- The reported prototype results are not yet a controlled comparison against a RAG baseline.

## Development environment

The recent benchmark work used:

- Kaggle notebooks
- NVIDIA Tesla T4 GPU
- PyTorch 2.11.0+cu130
- Transformers 5.20.2
- SQLite
- Whisper Base for speech recognition
- BLIP image captioning
- Silero VAD for speech-activity region detection

Exact dependency requirements and reproducible setup instructions will be added when the cleaned implementation is published.

## Repository contents

At this initial documentation release, this repository contains the public project overview, architecture notes, roadmap, changelog, and repository safety rules. The active Kaggle implementation has not yet been copied into the public repository.

## Feedback and collaboration

Technical feedback is welcome, especially:

- Architecture critiques and alternative designs
- Reproducibility and benchmark methodology
- False-positive, false-negative, and uncertainty handling
- Database integrity and migration safety
- Comparisons with graph memory, RAG, and other memory architectures

Please include evidence, a minimal reproduction, expected behavior, and actual behavior when reporting a technical issue.

## Data and security

The development database, private records, credentials, API keys, Kaggle secrets, raw benchmark media, and unlicensed model/data artifacts are intentionally excluded. Do not upload sensitive information or material you do not have permission to redistribute.

## License

No license has been selected yet. Until a license is added, the repository's contents remain subject to applicable default copyright rules; public visibility alone does not grant permission to reuse, modify, or redistribute the work.
