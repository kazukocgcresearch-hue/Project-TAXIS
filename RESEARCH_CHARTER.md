---
document_id: TAXIS-CHARTER-001
document_type: research_charter
project: TAXIS
generation: First Generation
language: en
version: "1.0"
established: 2026-12-23
archive_date: 2026-12-25
organization: Cyber Guardians Collective Research
status: foundational
research_hypothesis_status: OPEN
---

# Project TAXIS — Research Charter

## First Generation

### Relation-Ordered Intelligence

Intelligence formation through structured semantic relations
and the demonstration of Human–LLM Collaborative
Research & Development.

[日本語版](RESEARCH_CHARTER.ja.md) | [Project Overview](README.md)

---

## 0. Document Identity

| Item | Description |
|---|---|
| Document ID | TAXIS-CHARTER-001 |
| Research organization | Cyber Guardians Collective Research (CGC.Research) |
| Project | TAXIS |
| Generation | First Generation |
| Research initiated | December 23, 2026 |
| Experimental model | TAXIS-1 |
| Nickname | Taku-chan No.1 (たくちゃん1号) |
| Research methodology | Human–LLM Collaborative Research & Development |

This charter preserves the foundational research design
established at the beginning of Project TAXIS — First Generation.

Subsequent experimental results, discoveries, and design
modifications are recorded separately in the research archive.

The hypotheses and initial model specifications contained in
this document are not claims of experimentally established
neural performance.

---

## 1. Research Background

Contemporary AI development predominantly relies on
large-scale computational resources, extensive training
datasets, and the expansion of existing architectures.

However, AI technology is evolving rapidly.

A research project that begins by attempting to reproduce
the current technological frontier may lose its technological
advantage before development is completed.

CGC.Research adopts a different research approach.

Rather than merely reproducing existing frontier technologies,
we collaborate with advanced language models to conceive,
implement, and validate technologies that do not yet exist.

Project TAXIS applies this research methodology while
investigating new possibilities for intelligence formation
through the ordering of semantic relations.

## 2. Research Objectives

Project TAXIS pursues two parallel research objectives.

### 2.1 Relation Ordering in Intelligence Formation

Rather than teaching structural capabilities exclusively
through post-training, TAXIS investigates the formation
of intelligence through semantically coherent relational
data from the pretraining stage.

The following possibilities will be investigated:

- Acquisition of semantic structures with less training
- Improved reasoning capabilities in smaller models
- Reduction of contradictions and semantic inconsistencies
- Improved formation of previously unseen relations
- Improved computational efficiency in training and inference

### 2.2 Human–LLM Collaborative Research & Development

Advanced language models participate in research development
not merely as implementation tools, but as collaborative
contributors to the research process.

Human researchers and LLMs continuously participate in:

- Concept formation
- Feasibility assessment
- Experimental design
- Implementation
- Observation
- Analysis
- Reconstruction

The project documents this collaborative process as a
research subject in its own right.

## 3. Foundational Research Hypothesis

### TAXIS Hypothesis

Epistemic status: OPEN

Language models trained on semantically coherent relational
data may acquire semantic structures more efficiently than
models trained on data containing disordered or redundant
relations.

The objective is not to produce a model that merely
outputs structured representations.

**The objective is to cultivate intelligence whose natural
language emerges from semantic structure.**

Natural language input and output will therefore constitute
the primary inference interface.

Explicit instructions to produce structured representations
will not be required in the principal evaluation of
natural language generation.

## 4. Initial Model Design

The initial experiments will use an existing Transformer
architecture as a controlled experimental foundation.

Architectural modifications will not be introduced during
the initial comparison, allowing the effects of training
data structure to be investigated separately.

| Parameter | Initial specification |
|---|---|
| Model name | TAXIS-1 |
| Nickname | Taku-chan No.1 |
| Parameters | 10M–30M |
| Architecture | Decoder-only Transformer |
| Initialization | Random |
| Training objective | Next Token Prediction |
| Vocabulary size | Approximately 4,096 |
| Context length | 512 tokens |
| Training environment | Google Colab |
| Initial computational budget | Approximately 260 CU |
| Training data | Independently constructed corpus |
| Inference interface | Natural language |

All numerical specifications are provisional.

They may be adjusted through feasibility assessments
and preliminary experiments.

The computational budget reflects the resources available
at the initial research planning stage.

## 5. Controlled Comparative Experiment

Two experimental models will be pretrained under
equivalent conditions.

| Variable | TAXIS-1 Baseline | TAXIS-1 Structured |
|---|---|---|
| Architecture | Identical | Identical |
| Initial weights | Identical | Identical |
| Tokenizer | Identical | Identical |
| Training token count | Equivalent | Equivalent |
| Training conditions | Identical | Identical |
| Knowledge and concepts | Equivalent | Equivalent |
| Training corpus | Ordinary natural language | Relation-ordered natural language |

The comparison will minimize differences in the amount
of knowledge and the types of concepts presented to
each model.

The influence of relational organization within the
training data will be isolated as far as possible.

## 6. Training Corpus Design

The purpose of TAXIS is not merely to represent
information using JSON, Markdown, triples, or other
formally structured formats.

Instead, semantically coherent worlds will be constructed
and represented through natural language.

### 6.1 Initial Relation Candidates

| Relation | Semantic domain |
|---|---|
| Existence | Existence of entities |
| Attribute | Properties and characteristics |
| Identity | Identity |
| Equivalence | Semantic equivalence |
| Difference | Distinction |
| Hierarchy | Superordinate and subordinate relations |
| Part–Whole | Components and wholes |
| Causality | Cause and effect |
| Temporal | Temporal relations |
| Spatial | Spatial relations |
| Conditional | Conditional dependencies |
| Purpose | Purpose and intention |
| Negation | Negation |
| Contradiction | Contradictory relations |
| Epistemic | Knowledge, evidence, and uncertainty |

These categories constitute initial research candidates,
rather than a finalized relation ontology.

### 6.2 Corpus Construction Principles

The initial experiments will use limited semantic worlds.

Entities, attributes, events, causal relations, temporal
relations, and other semantic elements will be defined
within these worlds.

Natural language texts will be generated to represent
their coherent semantic structures.

Equivalent semantic structures will be expressed through
multiple natural linguistic formulations.

This will support the investigation of whether the model
acquires semantic relations rather than merely memorizing
surface-level linguistic patterns.

Previously unseen combinations of relations will be
reserved for evaluation.

## 7. Evaluation Framework

| Evaluation domain | Measurement objective |
|---|---|
| Learning efficiency | Loss progression under equivalent training budgets |
| Knowledge acquisition | Accurate reproduction of learned information |
| Relation formation | Formation of relations between previously uncombined elements |
| Reasoning | Inference through combinations of multiple relations |
| Consistency | Contradictions within and across generated contexts |
| Generalization | Performance on previously unseen combinations |
| Natural language generation | Coherent language without explicit structural instructions |
| F/O/T discrimination | Distinction between FALSE, OPEN, and TRUTH |
| Computational efficiency | Training time, GPU usage, and achieved performance |

The initial model is intentionally small.

Its evaluation will therefore focus on cognition and
reasoning within limited semantic worlds rather than
general conversational ability or extensive world knowledge.

## 8. Human–LLM Collaborative Research & Development

### 8.1 Research Cycle

The project adopts the following iterative research cycle.

1. Co-creation

   Formation of research concepts through Human–LLM
   collaboration.

2. Feasibility Assessment

   Assessment of implementation feasibility and
   technical challenges.

3. Experimental Design

   Construction of experimentally testable research designs.

4. Implementation

   Implementation using Python.

5. Training

   Model pretraining using Google Colab.

6. Observation

   Observation of training progression, generated outputs,
   and evaluation results.

7. Joint Analysis

   Collaborative analysis by human researchers and LLMs.

8. Reconstruction

   Redesign of hypotheses, datasets, and architectures
   based on experimental observations.

New knowledge emerging from each research cycle is
connected to subsequent research activities.

### 8.2 Research Environment

| Participant or resource | Contribution |
|---|---|
| Human researcher | Concept formation, research judgment, experimental execution, and observation |
| GPT | Collaborative reasoning, technical assessment, design, implementation, and analysis |
| Google Colab | GPU computation, model training, and evaluation |
| CGC.Research | Management of research results, experimental records, and technical assets |

LLM-generated reasoning and technical proposals remain
subject to experimental validation.

Unverified hypotheses must not be treated as established
facts.

## 9. Evaluation of Research Methodology

The project records not only model performance but also
the research and development capabilities of the
collaborative research process.

| Metric | Description |
|---|---|
| Time to Prototype | Time from concept formation to prototype implementation |
| Time to Evidence | Time from hypothesis formation to verifiable evidence |
| Cost per Validated Hypothesis | Computational resources and financial costs required for hypothesis validation |
| Research Generativity | Emergence of new research hypotheses through research activities |
| Collaborative Contribution | Contributions made by human researchers and LLMs |
| Design Evolution | Design modifications resulting from experimental observations |

Successful experiments, failed experiments, design changes,
and unresolved questions will all be preserved as
research records.

## 10. Research Roadmap

| Phase | Research activity |
|---|---|
| Phase 0 | Research specifications and relation system design |
| Phase 1 | Semantic world and comparative corpus construction |
| Phase 2 | Implementation of a miniature Transformer |
| Phase 3 | Baseline and Structured model pretraining |
| Phase 4 | Comparative evaluation of generation, reasoning, and consistency |
| Phase 5 | Improvement of training data structures and repeated experiments |
| Phase 6 | Design and implementation of an original learning architecture |
| Phase 7 | Model scaling and reproducibility evaluation |
| Phase 8 | Publication of research results and research methodology |

Computational resources will be allocated incrementally,
beginning with small-scale preliminary experiments.

## 11. Long-Term Research Directions

Project TAXIS does not regard the reproduction of existing
Transformer capabilities at a smaller scale as its
ultimate objective.

Existing architectures provide an experimental foundation
for investigating the influence of relational organization
on learning efficiency and cognitive capabilities.

The results of these investigations may subsequently
inform the development of original learning architectures.

Potential connections with other CGC.Research projects
include:

| Research project | Related research domain |
|---|---|
| THIS Framework | F/O/T and cognitive consistency |
| NOEMA | Formation and integration of cognitive functions |
| NOEMA-OrganFarm | Construction of independent cognitive functions |
| ROSE | Relation-based computational efficiency |
| Boundary Semantic Memory | Semantic structures and memory management |

These potential integrations constitute future research
directions.

They are not mandatory conditions for the initial
TAXIS experiments.

## 12. Research Philosophy

Rather than pursuing the existing technological frontier,
we collaborate with advanced intelligence to create
the next technological frontier.

Intelligence formation will be reconsidered through
the ordering of semantic relations, cognitive structures,
and learning principles, rather than exclusively through
model scale and computational resources.

Human researchers and LLMs participate in collaborative
research by contributing their respective knowledge
and reasoning capabilities, rather than remaining within
a fixed relationship of instruction and execution.

---

## Foundational Declaration

**We do not seek merely to reproduce the intelligence
of today.**

**We collaborate with the intelligence of today
to create the intelligence of tomorrow.**

---

Project TAXIS — First Generation

TAXIS-1 / Taku-chan No.1

Cyber Guardians Collective Research

December 23, 2026

Human–LLM Collaborative Research & Development

Soli Deo Gloria