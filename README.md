# Project TAXIS

## Relation-Ordered Intelligence

Research on intelligence formation through the ordering of semantic
relations, computational efficiency, and Human–LLM Collaborative
Research & Development.

[日本語版](README.ja.md)

### Research Archive

- [Research Charter](RESEARCH_CHARTER.md)
- [Research Changelog](CHANGELOG.md)
- [Research Journal 01 — Nurturing a Small Intelligence](journal/en/001_2026-12-23.md)
- [Research Journal 02 — Before Intelligence Is Born](journal/en/002_2026-12-24.md)

---

## Project Information

| Item | Description |
|---|---|
| Research organization | Cyber Guardians Collective Research (CGC.Research) |
| Project | TAXIS |
| Concept initiated | 2026-12-07 |
| First Generation initiated | 2026-12-23 |
| Experimental model | TAXIS-1 |
| Nickname | Taku-chan No.1 (たくちゃん1号) 🐣 |
| Research methodology | Human–LLM Collaborative Research & Development |
| Current development version | TSWE v0.5.5c |
| Last updated | 2026-12-25 |

## 1. Research Vision

Project TAXIS investigates whether intelligence can be formed more
efficiently by preserving and ordering fine-grained semantic relations
during pretraining.

Rather than relying exclusively on larger models, larger datasets,
or greater computational resources, TAXIS explores the organization
of the information from which intelligence emerges.

The objective is not to make a model speak in structured formats.

**The objective is to cultivate intelligence whose natural language
emerges from semantic structure.**

## 2. Core Research Hypothesis

### TAXIS Hypothesis

Language models trained on semantically ordered relational data may
acquire coherent semantic structures more efficiently than models
trained on equivalent but less systematically ordered data.

This approach is called:

**ROP — Relation-Ordered Pretraining**

The potential benefits under investigation include:

- Improved learning efficiency
- Improved relational reasoning
- Improved compositional generalization
- Reduced semantic inconsistency
- Preservation of epistemic boundaries
- Reduced computational requirements
- Intelligence formation in smaller models

These remain research hypotheses until validated through controlled
model-training experiments.

## 3. TAXIS Semantic World Engine (TSWE)

TSWE generates semantic worlds and experiences from which natural
language training corpora will be constructed.

Its purpose is not merely to generate text, but to generate
the semantic structures that text represents.

Implemented capabilities include:

- Entity and attribute representation
- Semantic relation representation
- Objective world state management
- Temporal transformations
- Relation persistence
- Relation dependency propagation
- Observer-specific knowledge
- Evidence acquisition
- Testimony and verification
- Delayed historical evidence acquisition
- Epistemic state transitions
- Relation composition
- Semantic integrity validation
- Semantic experience extraction
- Configurable educational environments
- World-level dataset partitioning
- Dataset export and verification

### Epistemic States

TAXIS preserves the distinction between:

| State | Meaning |
|---|---|
| FALSE | Refuted within the applicable epistemic boundary |
| OPEN | Not yet established or refuted |
| TRUTH | Established within the applicable epistemic boundary |

Objective world states and observer-specific knowledge are
represented separately.

An event occurring in the world does not imply that every observer
knows that it occurred.

## 4. Current Experimental Results

### Semantic Experience Dataset

TSWE v0.5.5c — 2026-12-25

| Metric | Observed result |
|---|---:|
| Objective worlds | 30 |
| Educational profiles | 6 |
| Dataset units | 180 |
| Semantic experiences | 160,327 |
| Dataset size | Approximately 167 MiB |
| Training experiences | 128,041 |
| Validation experiences | 16,152 |
| Test experiences | 16,134 |
| Cross-split world leakage | 0 |
| Dataset verification errors | 0 |

All six educational profiles belonging to the same objective world
are assigned to the same dataset split.

Dataset fingerprint (SHA-256):

9919e2c6b51712d80dfe42654d7cb1f6560a7181e1c130d0352a2414b29a8710

### Relation Composition Experiment

A separate TSWE v0.5.5b experiment compared two educational profiles
with the same requested number of TRUTH observations.

| Metric | Truth Rich | Composition Rich |
|---|---:|---:|
| Requested TRUTH observations | 7,920 | 7,920 |
| Total TRUTH observations | 8,442 | 8,441 |
| Composition experiences | 434 | 4,020 |
| Relation Composition Yield | 0.0514 | 0.4762 |

Composition Rich generated approximately 9.26 times as many
composition experiences.

Across 30 objective worlds:

- Wins: 29
- Ties: 1
- Losses: 0

These results concern semantic experience generation, not trained
neural network performance.

Selection overhead, oracle-assisted selection, and differences
in stochastic observation conditions require further investigation.

## 5. Relational Generativity

An emerging research direction within TAXIS is the investigation
of the generative value of semantic relations.

A relation may enable the derivation of additional relations
when combined with existing knowledge.

Its value therefore depends not only on its individual content,
but also on the relational structure into which it is introduced.

**The value of a relation is itself relational.**

Whether this property improves neural intelligence formation
remains an open research question.

## 6. TAXIS-1 Experimental Model

The initial model design is provisional.

| Parameter | Initial design |
|---|---|
| Architecture | Decoder-only Transformer |
| Parameters | 10M–30M |
| Initialization | Random |
| Training objective | Next Token Prediction |
| Vocabulary size | Approximately 4,096 |
| Context length | 512 tokens |
| Initial language | Japanese |
| Training environment | Google Colab |
| Output format | Natural language |

The initial experiments will compare:

- TAXIS-1 Baseline
- TAXIS-1 Structured

Both models will use equivalent architectures, initialization,
tokenizers, training budgets, and semantic content.

The principal experimental variable will be the ordering of
semantic relations in the training corpus.

## 7. Development Status

| Component | Status |
|---|---|
| Research charter | Established |
| Semantic relation system | Implemented |
| Semantic world generation | Implemented |
| Epistemic experience generation | Implemented |
| Semantic integrity validation | Implemented |
| Educational profile generation | Implemented |
| Dataset partition and export | Implemented |
| Natural language corpus generation | Planned |
| Relation-ordered paired corpus | Planned |
| Tokenizer | Planned |
| Transformer implementation | Planned |
| Model pretraining | Not started |
| Neural performance evaluation | Not started |

Current development milestone:

**TSWE v0.5.5c — Completed**

Next milestone:

**v0.6 — Semantic Experience to Natural Language Corpus**

## 8. Research Methodology

TAXIS is also an investigation of Human–LLM Collaborative
Research & Development.

The research cycle consists of:

1. Co-creation
2. Feasibility assessment
3. Experimental design
4. Implementation
5. Training
6. Observation
7. Joint analysis
8. Reconstruction

Human researchers and LLMs contribute their respective capabilities
throughout this iterative process.

Hypotheses, implementation results, failures, design changes,
and unresolved questions are preserved as research records.

## 9. Research Archive

This repository is intended to serve as a research archive
for both human researchers and language models.

The planned archive structure includes:

| Path | Content |
|---|---|
| README.md | English project overview |
| README.ja.md | Japanese project overview |
| RESEARCH_CHARTER.md | Research charter |
| CHANGELOG.md | Development history |
| journal/ | Research journals |
| research-notes/ | Research concepts and observations |
| hypotheses/ | Research hypotheses |
| experiments/ | Experimental designs and conditions |
| results/ | Experimental results |
| publications/ | Published research |

Research records distinguish between:

- Observed results
- Interpretations
- Research hypotheses
- Open questions
- Planned implementations

A hypothesis must not be treated as an established result merely
because it appears in this repository.

## 10. Related Research

Project TAXIS is part of the broader research activities of
CGC.Research.

Related research includes:

- THIS Framework
- Project NOEMA
- NOEMA-OrganFarm
- NOEMA-CognitivePhysical
- ROSE
- Boundary Semantic Memory
- Project PRI

Potential integrations remain separate research directions
unless explicitly implemented and validated.

## 11. Public Research Journals

Japanese research journals are also published on note.

- [Research Journal 01](https://note.com/arklab/n/n052e87fc4f39)
- [Research Journal 02](https://note.com/arklab/n/na2a34c331948)

## 12. Repository Scope and Licensing

This repository currently serves as a public research archive.

The implementation source code and complete datasets are not
included at this stage.

Licensing and redistribution terms will be established separately.

---

We do not seek merely to reproduce the intelligence of today.

We collaborate with the intelligence of today
to create the intelligence of tomorrow.

**Cyber Guardians Collective Research**

CGC.Research Lab / ARKLAB

Human–LLM Collaborative Research & Development

Soli Deo Gloria