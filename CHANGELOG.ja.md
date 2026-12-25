---
document_id: TAXIS-CHANGELOG-001
document_type: research_changelog
project: TAXIS
generation: First Generation
language: ja
created: 2026-12-25
last_updated: 2026-12-25
current_version: "0.5.5c"
organization: Cyber Guardians Collective Research
status: active
---

# Project TAXIS — 研究開発履歴

## First Generation

[English](CHANGELOG.md) |
[研究概要](README.ja.md) |
[研究憲章](RESEARCH_CHARTER.ja.md)

---

## 0. 本文書の目的

本CHANGELOGは、Project TAXISの開発履歴と、
研究知識の発展過程を保存する文書である。

ソフトウェアの実装履歴だけでなく、
人間とLLMの共同研究から生まれた観測結果、
研究仮説、新しい研究概念を記録する。

各開発段階は、以下の項目によって記録する。

- Implementation：実装
- Validation：検証
- Observation：観測
- Emergence：創発
- Open Issues：未解決事項

実装の成功は、研究仮説の成立を意味しない。

観測された事実、観測結果に対する解釈、
未検証の研究仮説は、それぞれ区別して扱う。

本書のバージョン番号は、主として
TAXIS Semantic World Engine（TSWE）の
開発バージョンを示すものであり、
学習済みニューラルモデルのバージョンではない。

---

## 1. 現在の開発状況

| 項目 | 状態 |
|---|---|
| 実験モデル | TAXIS-1 |
| 愛称 | たくちゃん1号 |
| 現在のエンジンバージョン | v0.5.5c |
| 意味世界生成 | 現段階の仕様を完了 |
| 意味的経験生成 | 現段階の仕様を完了 |
| データセット出力 | 完了 |
| 自然言語コーパス生成 | 計画段階 |
| Transformer本体 | 未実装 |
| モデル事前学習 | 未開始 |
| GPU学習消費 | 0 |
| 保存済み意味的経験 | 160,327件 |

現在の開発段階では、
意味的原本データの生成工程が完了している。

ニューラルモデルの学習効率および推論効率に
関する研究仮説は、まだ実験的に検証されていない。

---

## [Unreleased] — v0.6系列

### 意味的経験から自然言語コーパスへ

状態：PLANNED（計画段階）

| Version | 開発予定 |
|---|---|
| v0.6.0 | Semantic Source Loader & Reference Resolver |
| v0.6.1 | Natural Japanese Generation |
| v0.6.2 | Semantic Preservation Validator |
| v0.6.3 | Relation Ordering Engine |
| v0.6.4 | Paired Corpus Generation |
| v0.6.5 | Corpus Integrity & Distribution Audit |
| v0.6.6 | Training Corpus Export |

### 研究目的

- 意味的原本に含まれる参照情報の解決
- Entityの同一性とRelationの意味の保持
- 意味的経験から自然な日本語を生成
- 認識境界と時間境界の保持
- 証言と確定知識の区別
- 変化したRelationと保存されたRelationの保持
- 意味的に同等な比較用コーパスの構築
- Relationの秩序を実験変数として分離

### 関連研究概念

Research Note 030：

Semantic Invariance under Linguistic Transformation
（SILT）

言語変換における意味構造の不変性。

自然言語によって表現された意味構造は、
原本となる意味構造と等価であることを目指す。

認識状態：OPEN

今後の実装および検証対象とする。

---

## [v0.5.5c] — データセット分割・出力・検証

### Implementation

- 決定論的な客観世界単位のデータ分割
- 学習・検証・評価用データの生成
- 意味的経験のJSONL出力
- データセットマニフェストの生成
- SHA-256によるフィンガープリント生成
- データ分割間の世界漏洩検出
- データセット整合性検証
- 検証完了後に出力を確定する処理

### Validation

- 新規単体試験：33/33 PASS
- 実データ接続試験：PASS
- 大規模データセット出力試験：PASS
- 既存回帰試験：10/10系列 PASS
- 回帰試験項目：293/293 PASS
- 新規試験と回帰試験の合計：326/326 PASS

### Observation

意味的原本データセットの生成結果：

| 測定項目 | 結果 |
|---|---:|
| 客観世界 | 30 |
| 教育環境 | 6種類 |
| データセット単位 | 180 |
| 意味的経験 | 160,327件 |
| データ容量 | 約167 MiB |
| 分割間の世界漏洩 | 0件 |
| データセット検証エラー | 0件 |

データセット分割：

| 分割 | 世界数 | 単位数 | 経験数 |
|---|---:|---:|---:|
| Training | 24 | 144 | 128,041 |
| Validation | 3 | 18 | 16,152 |
| Test | 3 | 18 | 16,134 |
| 合計 | 30 | 180 | 160,327 |

生成条件：

- Master seed：42
- Partition seed：20261225

データセットフィンガープリント：

9919e2c6b51712d80dfe42654d7cb1f6560a7181e1c130d0352a2414b29a8710

意味的原本データセットの生成は、
GPUによるモデル学習を行わず、
CPU環境で実施した。

### Emergence

Research Note 028：

Semantic Experience as Source Data（SESD）

意味的経験の原本データ化。

意味的経験は、その後の言語表現から
独立して保存できる。

Research Note 029：

Semantic Experience Reusability（SER）

意味的経験の再利用可能性。

共通の意味的原本から、
異なる言語表現、教育順序、
実験条件を構成できる可能性がある。

### Open Issues

- 自然言語生成に必要な意味参照の解決
- Entityの名称とEvidence文脈の復元
- 異なる世界間の意味的類似性の検出
- 言語変換に対する独立した検証
- 統制された比較用学習コーパスの構築

データセット検証は、実装された検証項目に
おける整合性を確認するものであり、
あらゆる意味的不整合やデータ漏洩の不存在を
保証するものではない。

---

## [v0.5.5b] — Relation合成を考慮した教育環境

### Implementation

- Relation合成機会の評価
- 追加Relationによる合成増加量の評価
- 合成可能性を考慮した観測対象の選択
- 教育環境プロファイル
- 決定論的な世界の一括生成
- 教育環境別の統計集計

以下の六種類の教育環境を実装した。

- Natural
- Balanced
- Truth Rich
- False Rich
- Open Rich
- Composition Rich

### Validation

- 新規試験：35/35 PASS
- 既存回帰試験：9/9系列 PASS
- 一括生成ストレス試験：PASS
- 整合性検証通過：180/180単位
- Evidence漏洩検出：0件

### Observation

一括生成ストレス試験：

- 客観世界：30
- 教育環境単位：180
- 意味的経験：200,708件

この実験は、v0.5.5cで出力したデータセットとは
異なる生成条件で実施したものである。

Relation合成比較実験：

| 測定項目 | Truth Rich | Composition Rich |
|---|---:|---:|
| TRUTH観測要求数 | 7,920 | 7,920 |
| TRUTH観測総数 | 8,442 | 8,441 |
| Relation合成経験数 | 434 | 4,020 |
| Relation Composition Yield | 0.0514 | 0.4762 |

Composition Richでは、
約9.26倍のRelation合成経験が生成された。

30世界における比較：

- 勝利：29世界
- 同点：1世界
- 敗北：0世界

### Emergence

Research Note 026：

Relation Composition Yield（RCY）

TRUTH観測数に対するRelation合成経験数を
評価する指標。

Relation Selection Efficiency Hypothesis（RSEH）

Relation選択効率仮説。

限られた観測量から生成可能な知識量は、
観測するRelationの選択方法によって
変化する可能性がある。

Research Note 027：

Relational Generativity（RG）

Relationの生成性。

あるRelationが持つ生成的価値は、
そのRelationが導入される既存の
Relation構造に依存する。

**Relationの価値そのものがRelationalである。**

### Open Issues

- ニューラルモデルにおける学習効果は未検証
- Relation選択処理自体の追加演算コスト
- 通常の認知主体には取得できない
  客観世界情報を利用した選択
- 乱数の共有による認識・観測条件の差
- 観測選択と認識生成に用いる乱数の独立化

---

## [v0.5.5a] — 認識経験の分布制御

### Implementation

- TRUTH・FALSE・OPENの観測候補生成
- 認識状態別の観測数設定
- 認識経験のバランス制御
- 証言の遅延検証シナリオ
- 認識経験分布の統計取得

### Validation

- 新規試験：33/33 PASS
- 既存回帰試験：8/8系列 PASS

### Emergence

Research Note 024：

Epistemic Experience Distribution（EED）

認識経験分布。

TRUTH・FALSE・OPENの経験分布を、
教育環境の設計変数として扱う。

Research Note 025：

Epistemic Distribution–Compositionality
Hypothesis（EDCH）

認識経験分布とRelation合成可能性は、
独立した教育設計変数となる可能性がある。

### Open Issues

- 最適な認識経験分布は未確定
- 客観世界における未定義状態と
  認知主体の未知状態の区別
- 人工的な証言検証シナリオの影響
- ニューラルモデルにおける学習効果

---

## [v0.5.4c] — 意味的経験の抽出

### Implementation

- 客観世界視点の経験抽出
- 認知主体視点の経験抽出
- Relationの変化経験
- Relationの保存経験
- Relationの波及経験
- 観測・行為・目撃経験
- 証言・検証経験
- Evidenceの遅延取得経験
- 認識状態の遷移経験
- Relation合成経験
- 認識境界経験
- 経験フィンガープリント
- 日本語による監査用表現

### Validation

- 新規試験：37/37 PASS
- 既存回帰試験：7/7系列 PASS

### Emergence

Research Note 022：

Semantic Experience Density（SED）

意味的経験密度。

一つの世界イベントから、
複数の異なる意味的経験が生成され得る。

Research Note 023：

Relation Persistence Learning Hypothesis（RPLH）

Relation保存学習仮説。

変化したRelationだけでなく、
変化しなかったRelationも学習することで、
意味構造の選択的な再構成が
可能になるのではないか。

### Open Issues

- 経験数と情報価値は同一ではない
- 意味的冗長性と経験多様性の評価
- ニューラルモデルにおける選択的再構成
- 演算ランタイムへの応用可能性
- 監査用表現から学習コーパスへの発展

---

## [v0.5.4b] — 統合意味整合性検証

### Implementation

- 統合意味整合性検証
- 客観世界の整合性検証
- 時間整合性検証
- 認識境界検証
- Evidence由来情報の検証
- 証言の整合性検証
- 導出Relationの検証
- 構造整合性検証
- コーパス整合性ゲート

ゲート状態：

- ACCEPTED：受理
- REJECTED：拒否
- DEFERRED：保留

### Validation

- 新規試験：35/35 PASS
- 整合性破損の検出試験を実施

### Emergence

Research Note 020：

Relational Integrity Discrimination（RID）

Relation整合性の識別。

**命題の真偽と、その命題を保持する構造の
整合性は、別の評価軸である。**

Research Note 021：

Relational Integrity Propagation（RIP）

Relation整合性の波及。

局所的な整合性破損が、
複数の下流の整合性破損を生じさせる場合がある。

### Open Issues

- 検証可能範囲は実装済み規則に依存する
- 参照インデックスと由来情報の追加検証
- 処理の原子性
- より包括的な破損検出

---

## [v0.5.4a] — 認識に基づくRelation合成

### Implementation

- 認知主体ごとのRelation合成
- Evidenceに基づく空間Relationの導出
- 多段階Relation推論
- 導出経路と前提Relationの追跡
- Evidence由来情報の保持
- 評価用の客観世界との比較
- 日本語による導出過程の表現

### Validation

- 新規試験：31/31 PASS

### Emergence

Research Note 017：

Relation-based Knowledge Expansion
Hypothesis（RKEH）

Relationに基づく知識拡張仮説。

観測によって取得したRelationから、
合成によって新たな知識を導出できる。

Research Note 018：

Relational Bridging Value（RBV）

Relationの架橋価値。

新たに取得した一つのRelationが、
分離していたRelation構造を接続し、
複数の新しいRelationの導出を
可能にする場合がある。

Research Note 019：

Relational Anomaly Learning（RAL）

Relation異常学習。

Relation構造に対する制御された摂動を、
異常認識のための学習材料として
利用できる可能性がある。

### Open Issues

- 合成可能範囲は実装済み規則に限定される
- 客観世界側の評価器も関連する導出規則を使用
- 独立した推論評価が必要
- Relation摂動を用いた学習は未実装
- 物理世界におけるEvidence取得への応用

---

## [v0.5.3c] — 証言と歴史的Evidence

### Implementation

- 認知主体間の証言伝達
- 肯定および否定の主張
- 証言が行われた事実の記録
- 証言の検証
- 相反する証言の検出
- 歴史的記録の生成
- 過去のEvidenceの遅延取得
- コミュニケーション経験の生成

証言の検証状態：

- CONFIRMED：確認済み
- REFUTED：反証済み
- UNVERIFIED：未検証

### Validation

- 新規試験：35/35 PASS

### Emergence

Research Note 015：

Evidence-Grounded Claim Discrimination
Learning（ECDL）

Evidenceに基づく主張識別学習。

ある主張が行われたという事実と、
その主張内容が真であることは異なる。

Research Note 016：

Epistemic State Transition Learning（ESTL）

認識状態遷移学習。

Evidenceの取得によって、
OPENの認識状態がTRUTHまたはFALSEへ
遷移する場合がある。

### Open Issues

- 現在の歴史的記録は信頼された
  合成世界の記録機構を使用している
- 信頼性が不確かな歴史的Evidenceへの対応
- 証言生成の多様性
- 処理のトランザクション整合性

---

## [v0.5.3b] — 行為認識と目撃者

### Implementation

- 自身が行った行為の認識
- 目撃者ごとのイベント認識
- 認識者と非認識者の分離
- イベントに関連するEvidenceの由来情報
- 認知主体ごとの知識取得範囲
- 認識環境の設定と生成

### Validation

- 新規試験：31/31 PASS

### Emergence

Research Note 013：

Task-Relevant Epistemic Coverage（TREC）

タスク関連認識充足度。

知識の充足度は、タスクの要求する
Relationとの関係において評価する必要がある。

Research Note 014：

Selective Cognitive Economy Hypothesis（SCEH）

選択的認知効率仮説。

必要なRelationを選択的に取得・保存・波及
させることで、認知効率を向上できる
可能性がある。

### Open Issues

- タスク依存の認識充足度評価
- 選択的認知効率の実証
- イベント認識と全結果の認識の区別

---

## [v0.5.3a] — 認知主体と認識境界

### Implementation

- 独立した認知主体の知識状態
- 命題の観測
- Entityおよび容器の観測
- Evidenceの取得
- 認知主体ごとの認識照会
- 客観的事実と取得済み知識の分離

### Validation

- 新規試験：26/26 PASS

### Emergence

Research Note 011：

Epistemic Boundary Learning（EBL）

認識境界学習。

知識は、それを取得した認知主体および
Evidenceとの関係を保持する必要がある。

Research Note 012：

Epistemic Boundary Discrimination
Learning（EBDL）

認識境界識別学習。

依存関係の境界、観測の境界、
認識の境界は異なる意味構造である。

### Open Issues

- 反復観測によるEvidenceの集約
- 観測機構の多様化
- 客観世界の未定義状態と
  認知主体の未知状態の区別

---

## [v0.5.2] — Relation依存関係の波及

### Implementation

- 空間依存関係の分析
- 間接的包含Relationの導出
- 間接的支持Relationの導出
- イベント生成
- 直接的および波及的なRelation変化
- 保存されたRelationの追跡
- 決定論的なタイムライン識別

### Validation

- 新規試験：27/27 PASS
- 一括タイムライン生成試験：PASS

### Observation

一括生成実験：

| 測定項目 | 結果 |
|---|---:|
| 固有タイムライン | 100 |
| 客観世界イベント | 2,000 |
| 世界スナップショット | 2,100 |
| 波及的Entity更新 | 916 |
| 追加された導出Relation | 1,543 |
| 消失した導出Relation | 1,512 |

### Emergence

Relation Dependency Propagation（RDP）

Relation依存関係の波及。

一つのRelationの変化が、
依存するRelation構造を通じて波及する。

Selective Relation Propagation Learning（SRPL）

選択的Relation波及学習。

Relation変化によって影響を受ける領域と、
影響を受けない領域を学習することで、
選択的な意味構造再構成が
可能になるのではないか。

### Open Issues

- 空間Relation以外への拡張
- 長期的なRelation保存率の測定
- コーディングなど他領域への転移
- 演算効率化効果の検証

---

## [v0.5.1] — 決定論的意味世界生成

### Implementation

- Entityプロトタイプカタログ
- 日本語および英語のEntity名称
- 設定可能な意味世界生成
- Seedによる再現可能な生成
- 属性および空間Relation生成
- 入れ子構造の容器生成
- 世界構造の正規表現
- 世界フィンガープリント

### Validation

- 新規試験：22/22 PASS

### Open Issues

- 意味領域の拡張
- EntityとRelationの多様性
- 自然言語表現の多様化
- 異なる世界間の構造的類似性評価

---

## [v0.5.0] — 客観的意味世界

### Implementation

- 客観世界の状態管理
- Entityおよび属性の登録
- 直接的空間Relation
- 世界スナップショット
- 物体の移動
- 属性の変化
- 変化したRelationと保存されたRelationの追跡
- 客観世界のF/O/T照会

### Validation

- 新規試験：19/19 PASS

### Research Significance

客観世界の状態と、
認知主体ごとの認識状態を分離した。

これにより、独立した事実文を生成するのではなく、
意味世界の内部で経験を生成するための
基盤が成立した。

### Open Issues

- 初期物理世界以外の意味領域への拡張
- より複雑なイベント
- 属性とRelationの制約拡張

---

## [v0.4.1] — 意味整合性基盤

### Implementation

- 意味整合性検証
- 直接的矛盾の検出
- 同一性の整合性検証
- 時間Relationの循環検出
- 厳密な分類階層の循環検出
- 確定した不整合と未解決の不整合の区別

### Validation

- 単体試験：PASS
- 既存回帰試験：PASS

### Open Issues

- 条件間の両立可能性
- 検証状態の更新と古い状態の取り扱い
- 包括的な同一性置換
- 後続の客観世界システムとの統合

---

## [v0.4] — Relation合成

### Implementation

- Relationの性質の定義
- 推移律および対称律
- 逆Relation
- 規則に基づくRelation合成
- 導出過程の追跡
- 推論深度と探索量の制限

### Validation

- 単体試験：PASS

### Open Issues

- 境界を完全に考慮したRelation合成
- より包括的な矛盾検出
- 探索制限下における推論の完全性

---

## [v0.3] — 二重時間構造

### Implementation

- 世界時間と認識時間の分離
- 既知・未知・無境界の時間境界
- 認知主体ごとの認識記録
- Evidence取得時刻
- 過去の認識状態の照会
- 認識記録の改訂

### Validation

- 単体試験：PASS

### Research Significance

世界で出来事が発生した時刻と、
認知主体がその出来事について
知識を取得した時刻は、
独立して表現する必要がある。

### Open Issues

- 未知境界を含む時間区間の重複判定
- 認識改訂時の部分的時間区間の保存
- 等価な命題間の参照解決

---

## [v0.2] — 時間的意味世界

### Implementation

- 時間的世界状態
- 世界変化イベント
- 認識変化イベント
- Relation状態の遷移
- 過去のRelationの保存
- トランザクションによるイベント適用

### Validation

- 単体試験：PASS

### Research Significance

意味世界は、Relationの存在だけでなく、
その変化と保存を表現する必要がある。

---

## [v0.1] — 意味的Relation基盤

### Implementation

- Entityの表現
- Relationの表現
- 意味述語
- 認識状態
- Relationの極性
- 意味境界
- Evidenceの表現
- 帰属情報
- 矛盾検出
- 日本語による意味表現

### Validation

- 単体試験：PASS

### Research Significance

TAXIS Semantic World Engineの
最初の意味的Relation基盤が成立した。

---

## [2026-12-23] — First Generation研究開始

Project TAXIS — First Generationが発足した。

研究憲章において、以下の研究方針を定めた。

- Relation-Ordered Pretraining
- BaselineとStructuredの統制比較実験
- 10M〜30Mパラメータの初期Transformer設計案
- ランダム初期化
- 自然言語による発話
- 人間・LLM協働型研究開発

実験モデル名称：

TAXIS-1

愛称：

たくちゃん1号

---

## [2026-12-07] — Project TAXIS研究構想

Project TAXISの初期研究構想が発足した。

研究方向：

Relation-Ordered Intelligence

Relationの秩序化によって、
知能形成の効率化と必要計算資源の削減が
可能になるかを探究する。

---

## 研究記録の保存方針

本文書は、実装の到達点と、
それに関連して発展した研究知識を記録する。

詳細な実験条件、Research Note、
検証記録は別文書として保存する。

研究仮説は、適用される評価境界内で
十分な実験的Evidenceが得られるまで、
OPENとして扱う。

後続研究によって解釈が変化した場合も、
過去の観測記録を黙って書き換えない。

訂正および新しい解釈は、
後続の研究発展として記録する。

---

Cyber Guardians Collective Research

CGC.Research Lab / ARKLAB

Human–LLM Collaborative Research & Development

Soli Deo Gloria — ただ神に栄光あれ