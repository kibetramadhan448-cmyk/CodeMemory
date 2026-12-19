# CodeMemory Roadmap

This roadmap records research and engineering priorities. It is not a promise that every item is already implemented.

## Completed prototype milestones

- [x] Structured memory foundation and attribute storage
- [x] Graph traversal, feature clustering, and hierarchical indexing
- [x] Unified retrieval and cross-memory reasoning
- [x] Evidence provenance and temporal assertions
- [x] Belief revision and query planning
- [x] Multi-hop proof paths and three-valued hypotheses
- [x] Procedural memory
- [x] Persistent multimodal asset and segment storage
- [x] Adapter-based ingestion jobs
- [x] Media quality and timeline assessments
- [x] Speech-activity detection and temporal alignment
- [x] Cross-modal event windows and persistent event-observation indexing (V3.6.4)

## Near-term priorities

### 1. Publish reproducible source code
- Extract stable modules from development notebooks.
- Separate schema migrations, storage, retrieval, reasoning, and adapters.
- Add installation instructions and pinned dependency files.
- Provide a small synthetic dataset and deterministic test fixtures.

### 2. Improve evidence and perception quality
- Track model/version provenance for every derived observation.
- Improve duplicate, repetition, and timestamp anomaly detection.
- Separate heuristic quality flags from calibrated confidence.
- Add explicit human-review states for uncertain observations.

### 3. Build semantic cross-modal reasoning
- Add controlled embedding generation and storage.
- Link observations to entities and claims with traceable methods.
- Detect and represent agreement, contradiction, and insufficient evidence.
- Keep temporal co-occurrence distinct from semantic support.

### 4. Strengthen temporal and causal reasoning
- Represent event ordering and temporal constraints explicitly.
- Distinguish correlation, sequence, and causation.
- Preserve uncertainty when event boundaries or timestamps are incomplete.
- Build tests for conflicting timelines and changing assertions.

### 5. Establish rigorous evaluation
- Create synthetic and permission-cleared benchmark datasets.
- Compare against transparent retrieval and graph-memory baselines.
- Measure retrieval precision/recall, proof validity, temporal alignment, contradiction handling, latency, and resource use.
- Publish failures and reproducible results alongside successful tests.

## Longer-term research directions

- Memory consolidation and abstraction across related experiences
- Explicit counterfactual and hypothesis evaluation
- Model disagreement and source reliability analysis
- Continual updates with traceable belief revision
- Efficient incremental indexing at larger memory scales
- Robust multimodal event understanding

## Release principles

1. Do not claim a capability is complete until it has a reproducible test.
2. Do not publish private databases, credentials, or unlicensed media.
3. Preserve existing data through migrations and integrity checks.
4. Distinguish observations, inferences, hypotheses, and verified claims.
5. Prefer measurable improvements over version-number inflation.
