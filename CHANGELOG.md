---
document_id: TAXIS-CHANGELOG-001
document_type: research_changelog
project: TAXIS
generation: First Generation
language: en
created: 2026-12-25
last_updated: 2026-12-25
current_version: "0.5.5c"
organization: Cyber Guardians Collective Research
status: active
---

# Project TAXIS — Research Changelog

## First Generation

[日本語版](CHANGELOG.ja.md) |
[Project Overview](README.md) |
[Research Charter](RESEARCH_CHARTER.md)

---

## 0. Purpose of This Document

This changelog preserves the development history of
Project TAXIS and the evolution of its research knowledge.

It records not only software implementations, but also
the observations, hypotheses, and research concepts
emerging from Human–LLM collaboration.

Each development milestone is documented through
the following categories:

- Implementation
- Validation
- Observation
- Emergence
- Open Issues

Implementation success does not establish the validity
of a research hypothesis.

Observed results, interpretations, and unverified
hypotheses are treated as distinct epistemic categories.

The version numbers recorded here refer primarily to
the development of the TAXIS Semantic World Engine
(TSWE), rather than trained neural model versions.

---

## 1. Current Development Status

| Item | Status |
|---|---|
| Experimental model | TAXIS-1 |
| Nickname | Taku-chan No.1 |
| Current engine version | v0.5.5c |
| Semantic world generation | Completed for the current scope |
| Semantic experience generation | Completed for the current scope |
| Dataset export | Completed |
| Natural language corpus generation | Planned |
| Transformer implementation | Not started |
| Model pretraining | Not started |
| GPU training consumption | 0 |
| Saved semantic experiences | 160,327 |

The current milestone completes the semantic source
data generation stage.

No neural learning efficiency or inference efficiency
claims have yet been experimentally established.

---

## [Unreleased] — v0.6 Series

### Semantic Experience to Natural Language Corpus

Status: PLANNED

| Version | Planned development |
|---|---|
| v0.6.0 | Semantic Source Loader & Reference Resolver |
| v0.6.1 | Natural Japanese Generation |
| v0.6.2 | Semantic Preservation Validator |
| v0.6.3 | Relation Ordering Engine |
| v0.6.4 | Paired Corpus Generation |
| v0.6.5 | Corpus Integrity & Distribution Audit |
| v0.6.6 | Training Corpus Export |

### Research Objectives

- Resolve semantic source references.
- Preserve entity identity and relational meaning.
- Generate natural Japanese from semantic experiences.
- Preserve epistemic and temporal boundaries.
- Distinguish testimony from established knowledge.
- Preserve changed and unchanged relations.
- Construct semantically equivalent comparative corpora.
- Isolate relational ordering as an experimental variable.

### Associated Research Concept

Research Note 030:

Semantic Invariance under Linguistic Transformation
(SILT).

The semantic structure represented by natural language
should remain equivalent to its source structure.

Status: OPEN as a research and validation objective.

---

## [v0.5.5c] — Dataset Partition, Export and Verification

### Implementation

- Deterministic world-level dataset partitioning.
- Training, validation, and test split generation.
- JSONL semantic experience export.
- Dataset manifest generation.
- SHA-256 dataset and file fingerprinting.
- Cross-split world leakage detection.
- Dataset integrity verification.
- Staged export with verification before publication.

### Validation

- Dataset export tests: 33/33 passed.
- Real-data smoke test: passed.
- Full dataset export test: passed.
- Existing regression suites: 10/10 passed.
- Regression test items: 293/293 passed.
- Total new and regression test items: 326/326 passed.

### Observation

Full semantic source dataset:

| Metric | Result |
|---|---:|
| Objective worlds | 30 |
| Educational profiles | 6 |
| Dataset units | 180 |
| Semantic experiences | 160,327 |
| Dataset size | Approximately 167 MiB |
| Cross-split world leakage | 0 |
| Verification errors | 0 |

Dataset partition:

| Split | Worlds | Units | Experiences |
|---|---:|---:|---:|
| Training | 24 | 144 | 128,041 |
| Validation | 3 | 18 | 16,152 |
| Test | 3 | 18 | 16,134 |
| Total | 30 | 180 | 160,327 |

Generation configuration:

- Master seed: 42
- Partition seed: 20261225

Dataset fingerprint:

9919e2c6b51712d80dfe42654d7cb1f6560a7181e1c130d0352a2414b29a8710

The semantic experience dataset was generated using
CPU computation without GPU model training.

### Emergence

Research Note 028:

Semantic Experience as Source Data (SESD).

Semantic experiences can be preserved independently
of their eventual linguistic representations.

Research Note 029:

Semantic Experience Reusability (SER).

A common semantic source may support multiple
linguistic representations, educational arrangements,
and experimental configurations.

### Open Issues

- Semantic reference resolution for linguistic generation.
- Reconstruction of entity labels and evidence context.
- Detection of semantic similarity across distinct worlds.
- Independent validation of linguistic transformations.
- Construction of controlled comparative training corpora.

The dataset verifier establishes integrity under its
implemented checks. It does not establish universal
semantic correctness or the absence of all possible
forms of data leakage.

---

## [v0.5.5b] — Composition-Aware Educational Environments

### Implementation

- Composition opportunity scoring.
- Marginal relational gain estimation.
- Composition-aware observation selection.
- Configurable educational profiles.
- Deterministic batch world generation.
- Profile-level statistical aggregation.

Six educational profiles were implemented:

- Natural
- Balanced
- Truth Rich
- False Rich
- Open Rich
- Composition Rich

### Validation

- New tests: 35/35 passed.
- Existing regression suites: 9/9 passed.
- Batch generation stress test: passed.
- Accepted dataset units: 180/180.
- Detected evidence leakage: 0.

### Observation

A batch stress experiment generated:

- 30 objective worlds.
- 180 educational world units.
- 200,708 semantic experiences.

This experiment used a separate generation
configuration from the v0.5.5c exported dataset.

Composition experiment:

| Metric | Truth Rich | Composition Rich |
|---|---:|---:|
| Requested TRUTH observations | 7,920 | 7,920 |
| Total TRUTH observations | 8,442 | 8,441 |
| Composition experiences | 434 | 4,020 |
| Relation Composition Yield | 0.0514 | 0.4762 |

Composition Rich produced approximately 9.26 times
as many composition experiences.

World-level comparison:

- Wins: 29
- Ties: 1
- Losses: 0

### Emergence

Research Note 026:

Relation Composition Yield (RCY).

A metric relating generated composition experiences
to acquired TRUTH observations.

Relation Selection Efficiency Hypothesis (RSEH).

The selection of relations may influence the amount
of derivable knowledge obtained from a limited
observation budget.

Research Note 027:

Relational Generativity (RG).

The generative value of a relation depends on the
existing relational structure into which it is introduced.

**The value of a relation is itself relational.**

### Open Issues

- Neural learning benefits remain unverified.
- Observation selection has additional computational cost.
- The current selection process uses objective-world
  information unavailable to ordinary observers.
- Random-number coupling may introduce differences
  in awareness and observation conditions.
- Selection and awareness randomness should be
  independently controlled in subsequent experiments.

---

## [v0.5.5a] — Epistemic Experience Balancing

### Implementation

- TRUTH, FALSE, and OPEN observation candidate generation.
- Configurable epistemic sampling quotas.
- Balanced observation acquisition.
- Delayed testimony verification scenarios.
- Epistemic distribution statistics.

### Validation

- New tests: 33/33 passed.
- Existing regression suites: 8/8 passed.

### Emergence

Research Note 024:

Epistemic Experience Distribution (EED).

The distribution of TRUTH, FALSE, and OPEN experiences
can be treated as an educational design variable.

Research Note 025:

Epistemic Distribution–Compositionality Hypothesis (EDCH).

Epistemic experience distribution and opportunities
for relational composition may represent distinct
educational variables.

### Open Issues

- Optimal epistemic experience distributions are unknown.
- Objective-world undefined states must be distinguished
  from observer-specific ignorance.
- The effects of artificial verification scenarios
  require further evaluation.
- Neural learning effects remain untested.

---

## [v0.5.4c] — Semantic Experience Extraction

### Implementation

- World-perspective experience extraction.
- Observer-perspective experience extraction.
- Transformation and persistence experiences.
- Relation propagation experiences.
- Observation, action, and witness experiences.
- Testimony and verification experiences.
- Delayed evidence acquisition experiences.
- Epistemic state transition experiences.
- Relation composition experiences.
- Epistemic boundary experiences.
- Experience fingerprinting.
- Japanese audit rendering.

### Validation

- New tests: 37/37 passed.
- Existing regression suites: 7/7 passed.

### Emergence

Research Note 022:

Semantic Experience Density (SED).

A world event may produce multiple distinct
semantic experiences.

Research Note 023:

Relation Persistence Learning Hypothesis (RPLH).

Learning both changed and preserved relations may
support selective reconstruction of semantic structures.

### Open Issues

- Experience count is not equivalent to information value.
- Semantic redundancy and experience diversity require
  independent measurement.
- Selective reconstruction benefits in neural models
  and computational runtimes remain unverified.
- Audit rendering is not yet a training corpus generator.

---

## [v0.5.4b] — Unified Semantic Integrity

### Implementation

- Unified semantic integrity validation.
- Objective-world integrity checks.
- Temporal consistency checks.
- Epistemic boundary checks.
- Evidence provenance checks.
- Testimony integrity checks.
- Derivation validation.
- Structural consistency checks.
- Corpus integrity gate.

Corpus gate states:

- ACCEPTED
- REJECTED
- DEFERRED

### Validation

- New tests: 35/35 passed.
- Integrity perturbation detection tested.

### Emergence

Research Note 020:

Relational Integrity Discrimination (RID).

Propositional truth and the integrity of the structure
holding that proposition are distinct evaluation axes.

Research Note 021:

Relational Integrity Propagation (RIP).

A local integrity violation may produce multiple
downstream integrity violations.

### Open Issues

- Integrity validation remains bounded by implemented rules.
- Additional reference-index and provenance checks
  are required.
- Atomicity and comprehensive corruption detection
  require further investigation.

---

## [v0.5.4a] — Epistemic Relation Composition

### Implementation

- Observer-specific relational composition.
- Evidence-grounded spatial derivation.
- Multi-hop relational inference.
- Derivation path and premise tracking.
- Evidence provenance preservation.
- Objective-world comparison for evaluation.
- Japanese derivation rendering.

### Validation

- New tests: 31/31 passed.

### Emergence

Research Note 017:

Relation-based Knowledge Expansion Hypothesis (RKEH).

Observed relations may enable the derivation of
additional knowledge through composition.

Research Note 018:

Relational Bridging Value (RBV).

A newly acquired relation may connect previously
disconnected relational structures and enable
multiple additional derivations.

Research Note 019:

Relational Anomaly Learning (RAL).

Controlled perturbations of relational structures
may provide training material for anomaly recognition.

### Open Issues

- Composition is currently limited to implemented rules.
- The objective evaluation oracle uses related
  derivation rules.
- Independent reasoning benchmarks are required.
- Relation perturbation training has not been implemented.
- Transfer to physical evidence acquisition remains
  a research hypothesis.

---

## [v0.5.3c] — Testimony and Historical Evidence

### Implementation

- Testimony transmission between observers.
- Positive and negative claims.
- Testimony occurrence tracking.
- Testimony verification.
- Conflicting testimony detection.
- Historical record capture.
- Delayed historical evidence acquisition.
- Communication experience generation.

Verification states:

- CONFIRMED
- REFUTED
- UNVERIFIED

### Validation

- New tests: 35/35 passed.

### Emergence

Research Note 015:

Evidence-Grounded Claim Discrimination Learning (ECDL).

The occurrence of a claim and the truth of its
propositional content must remain distinct.

Research Note 016:

Epistemic State Transition Learning (ESTL).

Evidence acquisition may transform an OPEN
epistemic state into TRUTH or FALSE.

### Open Issues

- Historical records currently use a trusted
  synthetic-world mechanism.
- Unreliable historical evidence requires future study.
- Testimony generation requires greater diversity.
- Transactional integrity requires additional work.

---

## [v0.5.3b] — Action Awareness and Witnesses

### Implementation

- Awareness of self-performed actions.
- Witness-specific event awareness.
- Awareness and non-awareness separation.
- Event-linked evidence provenance.
- Observer-specific epistemic coverage.
- Configurable awareness generation.

### Validation

- New tests: 31/31 passed.

### Emergence

Research Note 013:

Task-Relevant Epistemic Coverage (TREC).

Knowledge coverage should be evaluated relative
to the requirements of a task.

Research Note 014:

Selective Cognitive Economy Hypothesis (SCEH).

Selective acquisition, preservation, and propagation
of relevant relations may improve cognitive efficiency.

### Open Issues

- Task-dependent coverage requires dedicated benchmarks.
- Selective cognitive efficiency remains unverified.
- Event awareness does not imply complete knowledge
  of all event consequences.

---

## [v0.5.3a] — Observer and Epistemic Boundaries

### Implementation

- Independent observer knowledge states.
- Proposition inspection.
- Entity and container inspection.
- Evidence acquisition.
- Observer-specific epistemic queries.
- Separation of objective truth from acquired knowledge.

### Validation

- New tests: 26/26 passed.

### Emergence

Research Note 011:

Epistemic Boundary Learning (EBL).

Knowledge must remain associated with the observer
and evidence through which it was acquired.

Research Note 012:

Epistemic Boundary Discrimination Learning (EBDL).

Dependency, observation, and epistemic boundaries
represent distinct semantic structures.

### Open Issues

- Evidence aggregation for repeated observations.
- More diverse observation mechanisms.
- Distinction between undefined objective states
  and observer-specific uncertainty.

---

## [v0.5.2] — Relation Dependency Propagation

### Implementation

- Spatial dependency analysis.
- Indirect containment derivation.
- Indirect support derivation.
- Event generation.
- Direct and propagated relation changes.
- Preserved relation tracking.
- Deterministic timeline fingerprinting.

### Validation

- New tests: 27/27 passed.
- Batch timeline generation: passed.

### Observation

A batch experiment generated:

| Metric | Result |
|---|---:|
| Unique timelines | 100 |
| Objective events | 2,000 |
| World snapshots | 2,100 |
| Propagated entity updates | 916 |
| Added derived relations | 1,543 |
| Removed derived relations | 1,512 |

### Emergence

Relation Dependency Propagation (RDP).

Changes to one relation may propagate through
dependent relational structures.

Selective Relation Propagation Learning (SRPL).

Learning the affected and unaffected regions of
a relational transformation may support selective
semantic reconstruction.

### Open Issues

- Generalization beyond spatial relations.
- Measurement of long-term relation persistence.
- Transfer to coding and other semantic domains.
- Computational benefits remain unverified.

---

## [v0.5.1] — Deterministic Semantic World Generation

### Implementation

- Entity prototype catalog.
- Japanese and English entity labels.
- Configurable world generation.
- Seed-controlled generation.
- Attribute and spatial relation generation.
- Nested container generation.
- Canonical world representation.
- World fingerprinting.

### Validation

- New tests: 22/22 passed.

### Open Issues

- Expansion of semantic domains.
- Diversity of generated entities and relations.
- Natural linguistic variation.
- Evaluation of structural similarity between worlds.

---

## [v0.5.0] — Objective Semantic World

### Implementation

- Objective-world state management.
- Entity and attribute registration.
- Direct spatial relations.
- World snapshots.
- Object movement.
- Attribute transformation.
- Changed and preserved relation tracking.
- Objective-world F/O/T queries.

### Validation

- New tests: 19/19 passed.

### Research Significance

Objective-world state was separated from
observer-specific epistemic state.

This established the foundation for generating
experiences within a semantic world rather than
generating isolated factual sentences.

### Open Issues

- Expansion beyond the initial physical-world domain.
- More complex event types.
- Additional attribute and relation constraints.

---

## [v0.4.1] — Semantic Integrity Foundation

### Implementation

- Semantic integrity validation.
- Direct contradiction detection.
- Identity consistency checks.
- Temporal cycle detection.
- Strict taxonomy cycle detection.
- Confirmed and unresolved integrity issues.

### Validation

- Unit tests: passed.
- Existing regression tests: passed.

### Open Issues

- Conditional compatibility.
- Validation lifecycle and stale-state handling.
- Comprehensive identity substitution.
- Integration with subsequent objective-world systems.

---

## [v0.4] — Relation Composition

### Implementation

- Relation signatures.
- Transitive and symmetric relation rules.
- Inverse relations.
- Rule-based relation composition.
- Derivation traces.
- Inference depth and search limits.

### Validation

- Unit tests: passed.

### Open Issues

- Complete boundary-aware composition.
- More comprehensive conflict detection.
- Inference completeness under search limits.

---

## [v0.3] — Dual Temporal Representation

### Implementation

- Separation of world time and knowledge time.
- Known, unknown, and unbounded temporal boundaries.
- Observer-specific epistemic records.
- Evidence acquisition time.
- Historical epistemic queries.
- Epistemic record revision.

### Validation

- Unit tests: passed.

### Research Significance

The time at which an event occurs and the time at
which an observer acquires knowledge of that event
must be represented independently.

### Open Issues

- Temporal interval overlap with unknown boundaries.
- Partial interval preservation during revision.
- Equivalent proposition resolution.

---

## [v0.2] — Temporal Semantic World

### Implementation

- Temporal world state.
- World-change events.
- Epistemic-change events.
- Relation state transitions.
- Historical relation preservation.
- Transactional event application.

### Validation

- Unit tests: passed.

### Research Significance

A semantic world must represent not only relations,
but also their transformations and persistence.

---

## [v0.1] — Semantic Relation Foundation

### Implementation

- Entity representation.
- Relation representation.
- Semantic predicates.
- Epistemic states.
- Relation polarity.
- Semantic boundaries.
- Evidence representation.
- Attribution.
- Contradiction detection.
- Japanese semantic rendering.

### Validation

- Unit tests: passed.

### Research Significance

The semantic relation system established the initial
foundation of the TAXIS Semantic World Engine.

---

## [2026-12-23] — First Generation Initiated

Project TAXIS — First Generation was established.

The initial research charter defined:

- Relation-Ordered Pretraining.
- Controlled Baseline and Structured model comparison.
- A provisional 10M–30M parameter Transformer.
- Random initialization.
- Natural language generation.
- Human–LLM Collaborative Research & Development.

The experimental model was named TAXIS-1.

Nickname: Taku-chan No.1.

---

## [2026-12-07] — Project Concept

The initial Project TAXIS concept was established.

Research direction:

Relation-Ordered Intelligence.

The project investigates whether relational ordering
can improve intelligence formation and reduce
computational requirements.

---

## Research Archive Policy

This document records implementation milestones
and their associated research developments.

Detailed experimental conditions, research notes,
and validation records will be maintained separately.

Research hypotheses remain OPEN until sufficient
experimental evidence establishes their validity
within the relevant evaluation boundary.

Historical observations will not be silently rewritten
when subsequent research changes their interpretation.

Corrections and revised interpretations will be
recorded as subsequent research developments.

---

Cyber Guardians Collective Research

CGC.Research Lab / ARKLAB

Human–LLM Collaborative Research & Development

Soli Deo Gloria