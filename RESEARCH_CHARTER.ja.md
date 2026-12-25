---
document_id: TAXIS-CHARTER-001
document_type: research_charter
project: TAXIS
generation: First Generation
language: ja
version: "1.0"
established: 2026-12-23
archive_date: 2026-12-25
organization: Cyber Guardians Collective Research
status: foundational
research_hypothesis_status: OPEN
---

# Project TAXIS — 研究憲章

## First Generation

### Relation-Ordered Intelligence

構造化された意味的Relationによる知能形成と、
人間・LLM協働型AI研究開発の実証

[English](RESEARCH_CHARTER.md) | [研究概要](README.ja.md)

---

## 0. 文書情報

| 項目 | 内容 |
|---|---|
| 文書ID | TAXIS-CHARTER-001 |
| 研究機関 | Cyber Guardians Collective Research（CGC.Research） |
| プロジェクト | TAXIS |
| 世代 | First Generation |
| 研究開始日 | 2026年12月23日 |
| 実験モデル | TAXIS-1 |
| 愛称 | たくちゃん1号 |
| 研究開発方式 | Human–LLM Collaborative Research & Development |

本憲章は、Project TAXIS — First Generationの
研究開始時点において策定された基本研究構想を保存する。

研究開始後の実験結果、新たな知見、設計変更については、
研究アーカイブ内の別文書に記録する。

本憲章に含まれる研究仮説および初期モデル仕様は、
実験によって確立されたニューラルネットワークの
性能を主張するものではない。

---

## 1. 研究の背景

現在のAI開発は、大規模な計算資源と大量の学習データを投入し、
既存のアーキテクチャを拡張する方向が主流となっている。

しかし、AI技術の進化速度は極めて速く、
現在の最先端技術を目標として開発を開始しても、
完成時には技術的優位性が失われている可能性がある。

CGC.Researchでは、既存の最先端技術を再現することではなく、
現在の高度なLLMと協働し、まだ存在しない技術を
構想・実装・検証する研究開発方式を採用する。

Project TAXISは、この研究開発方式を実践するとともに、
意味的Relationの秩序化による新しい知能形成の可能性を
検証するプロジェクトである。

## 2. 研究目的

本プロジェクトでは、二つの研究目的を並行して追求する。

### 2.1 知能形成におけるRelationの秩序化

既存モデルに対して事後的に構造化能力を教育するのではなく、
事前学習の段階から、意味的Relationが整合的に
構成された学習データを与える。

これにより、以下の可能性を検証する。

- 少ない学習量による意味構造の獲得
- 小規模モデルにおける推論能力の向上
- 矛盾や意味的不整合の減少
- 未知のRelationの形成能力の向上
- 学習および推論における計算資源の効率化

### 2.2 人間・LLM協働型AI研究開発方法論の実証

高度なLLMを単なる実装ツールとしてではなく、
研究開発の共同主体として活用する。

人間とLLMが継続的に構想、実現可能性評価、
実験設計、実装、観測、分析、再設計を行うことで、
新しいAI技術を開発する研究方法を実践する。

その協働過程自体も研究対象として記録する。

## 3. 基本研究仮説

### TAXIS Hypothesis

認識状態：OPEN

意味的Relationが整合的に構成された学習データを用いることで、
LLMは無秩序あるいは冗長なRelationを含むデータから
学習する場合と比較して、
より効率的に意味構造を獲得できる可能性がある。

本研究が目指すのは、構造化された形式を出力するモデルではない。

**構造を発話させるのではなく、
構造から発話が生まれる知能を育てる。**

そのため、推論時には構造化を明示的に指示せず、
自然言語による入力と出力を基本とする。

## 4. TAXIS-1 初期モデル設計

最初の実験では、既存Transformerを比較基盤として使用する。

アーキテクチャ自体の変更は初期段階では行わず、
学習データの構造による効果を分離して検証する。

| 項目 | 初期設計案 |
|---|---|
| モデル名称 | TAXIS-1 |
| 愛称 | たくちゃん1号 |
| パラメータ数 | 10M〜30M |
| アーキテクチャ | Decoder-only Transformer |
| 初期重み | ランダム初期化 |
| 学習方式 | Next Token Prediction |
| 語彙数 | 約4,096 |
| コンテキスト長 | 512 tokens |
| 学習環境 | Google Colab |
| 初期計算資源 | 約260 CU |
| 学習データ | 独自構成コーパス |
| 推論形式 | 自然言語 |

各数値は初期設計案であり、
実装前の検討および予備実験によって調整する。

計算資源は研究開始時点における利用可能量を示す。

## 5. 比較実験

二つのモデルを同一条件で事前学習する。

| 項目 | TAXIS-1 Baseline | TAXIS-1 Structured |
|---|---|---|
| モデル構造 | 共通 | 共通 |
| 初期重み | 共通 | 共通 |
| トークナイザー | 共通 | 共通 |
| 学習トークン数 | 同等 | 同等 |
| 学習条件 | 共通 | 共通 |
| 知識・概念 | 同等 | 同等 |
| 学習データ | 通常の自然言語 | Relationの秩序を重視した自然言語 |

比較対象間で知識量や概念の種類に偏りが生じないようにし、
学習データのRelation構造による影響を可能な限り分離する。

## 6. 学習コーパスの設計思想

TAXISの学習コーパスは、単なるJSON、Markdown、
三つ組データなどの形式的な構造化を目的としない。

意味的Relationが整合した世界を構成し、
その世界を自然言語によって記述する。

### 6.1 初期Relationの候補

| Relation | 内容 |
|---|---|
| Existence | 存在 |
| Attribute | 属性 |
| Identity | 同一性 |
| Equivalence | 同義・等価 |
| Difference | 相違 |
| Hierarchy | 上位・下位関係 |
| Part–Whole | 部分と全体 |
| Causality | 因果関係 |
| Temporal | 時間的関係 |
| Spatial | 空間的関係 |
| Conditional | 条件関係 |
| Purpose | 目的 |
| Negation | 否定 |
| Contradiction | 矛盾 |
| Epistemic | 知識・証拠・不確実性 |

これらは初期研究におけるRelationの候補であり、
確定したRelation体系ではない。

### 6.2 コーパス構築方針

初期段階では、限定された小規模な意味世界を構築する。

その世界に存在する要素、属性、出来事、
因果関係、時間的関係などを定義し、
互いに整合する自然言語テキストを生成する。

同一の意味構造を複数の自然な表現で記述し、
表面的な文章パターンの暗記と、
意味的Relationの獲得を区別できるようにする。

また、学習データに含まれないRelationの組み合わせを
評価用として確保する。

## 7. 評価項目

| 評価領域 | 検証内容 |
|---|---|
| 学習効率 | 同等の学習量におけるLossの推移 |
| 知識獲得 | 学習した情報の正確な再現 |
| Relation形成 | 未知の要素間の関係形成 |
| 推論能力 | 複数のRelationを組み合わせた推論 |
| 整合性 | 発話内および文脈間の矛盾 |
| 汎化能力 | 未学習の組み合わせへの対応 |
| 自然言語生成 | 構造化指示なしでの整合的な発話 |
| F/O/T | FALSE・OPEN・TRUTHの識別 |
| 計算効率 | 学習時間・GPU使用量・到達性能 |

初期モデルは極小規模であるため、
一般的な会話能力や広範な知識量ではなく、
限定された意味世界における認知・推論能力を評価する。

## 8. 人間・LLM協働型研究開発

### 8.1 研究サイクル

本プロジェクトでは、以下の研究サイクルを採用する。

1. Co-creation

   人間とLLMによる研究構想の形成。

2. Feasibility Assessment

   実装可能性と技術的課題の評価。

3. Experimental Design

   検証可能な実験の設計。

4. Implementation

   Pythonによる実装。

5. Training

   Google Colabでの事前学習。

6. Observation

   学習経過・生成結果・評価結果の観測。

7. Joint Analysis

   人間とLLMによる共同分析。

8. Reconstruction

   仮説・データ・アーキテクチャの再設計。

このサイクルを反復し、
実験から生まれた新しい知見を次の研究に接続する。

### 8.2 研究開発環境

| 主体・資源 | 担当 |
|---|---|
| 人間研究者 | 構想形成・研究判断・実験実行・観測 |
| GPT | 共同考察・技術評価・設計・実装・分析 |
| Google Colab | GPU演算・モデル学習・評価 |
| CGC.Research | 研究成果・実験記録・技術資産の管理 |

LLMの推論結果は実験による検証対象とし、
未検証の仮説を確定した事実として扱わない。

## 9. 研究開発方法論の評価

モデルの性能だけでなく、
研究組織としての開発能力も記録する。

| 指標 | 内容 |
|---|---|
| Time to Prototype | 着想から試作までの時間 |
| Time to Evidence | 仮説から検証可能な証拠を得るまでの時間 |
| Cost per Validated Hypothesis | 仮説検証に要した計算資源・費用 |
| Research Generativity | 研究から新しい研究仮説が生まれる過程 |
| Collaborative Contribution | 人間とLLMそれぞれの研究上の寄与 |
| Design Evolution | 観測による設計の変更履歴 |

成功した実験だけでなく、失敗、設計変更、
未解決の課題も研究記録として保存する。

## 10. 今後の研究段階

| Phase | 研究内容 |
|---|---|
| Phase 0 | 研究仕様・Relation体系の策定 |
| Phase 1 | 意味世界と比較用コーパスの構築 |
| Phase 2 | 極小Transformerの実装 |
| Phase 3 | Baseline・Structuredの事前学習 |
| Phase 4 | 生成・推論・整合性の比較評価 |
| Phase 5 | 学習データ構造の改善と再実験 |
| Phase 6 | 独自学習アーキテクチャの設計・実装 |
| Phase 7 | モデル規模の拡張と再現性検証 |
| Phase 8 | 研究成果および研究開発方法論の公開 |

初期実験では計算資源を一度に消費せず、
小規模な予備実験から段階的に進める。

## 11. 長期的な展望

Project TAXISは、既存Transformerを小規模に
再現することを最終目的としない。

既存アーキテクチャを比較基盤として利用し、
Relationの秩序化による学習効率や認知能力への影響を
観測した上で、独自の学習アーキテクチャへ発展させる。

将来的には、CGC.Researchの他の研究との統合も検討する。

| 研究 | 接続する研究領域 |
|---|---|
| THIS Framework | F/O/T・認知的整合性 |
| NOEMA | 認知機能の形成・統合 |
| NOEMA-OrganFarm | 独立した認知機能の構成 |
| ROSE | Relationに基づく演算効率化 |
| Boundary Semantic Memory | 意味構造と記憶の管理 |

これらの統合は現段階では将来的な研究方向であり、
初期実験の必須条件とはしない。

## 12. 本プロジェクトの研究理念

既存の最先端技術を追いかけることではなく、
現在の高度な知能と協働して、
次の最先端技術を創造する。

モデルの規模や計算資源の量だけに依存せず、
意味的Relationの秩序、認知構造、
学習原理そのものから、知能の形成を再考する。

人間とLLMは、指示者と実行者という固定された関係ではなく、
互いの知識と推論能力を活用する共同研究者として活動する。

---

## 研究宣言

**We do not seek merely to reproduce the intelligence
of today.**

**We collaborate with the intelligence of today
to create the intelligence of tomorrow.**

私たちは、今日の知能を再現することだけを目指すのではない。

今日の知能と協働し、明日の知能を創造する。

---

Project TAXIS — First Generation

TAXIS-1 / たくちゃん1号

Cyber Guardians Collective Research

2026年12月23日

Human–LLM Collaborative Research & Development

Soli Deo Gloria — ただ神に栄光あれ