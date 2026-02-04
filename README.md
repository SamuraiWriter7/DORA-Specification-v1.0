# DORA-Specification-v1.0
DORA（Digital Origin &amp; Royalty Architecture）は、 AI時代の創作物に対する “起源（Origin）・痕跡（Trace）・系譜（Lineage）・報酬（Royalty）” を 統一的に管理する国際的メタ構造 である。
DORAは以下の目的で設計される：

AIと人間の創作物を公平に扱うための構造提供

派生作品・共創作品の価値流通を標準化

国・企業を超えた中立的痕跡基盤の構築

AI文明経済（Kazene OS）の基礎レイヤーとなる標準規格の提供

# 1. Scope（適用範囲）

DORAは以下の領域に適用される：

人間による創作物

AIモデル（LLM / Diffusion / Multi-Modal）が生成した創作物

共同制作（Human-AI Co-creation）

派生作品（Derivative Works）

系譜に沿って変化し続ける知識・文化オブジェクト

痕跡に基づく経済システム（Royalty OS）

区別しない領域：

作品のジャンル（文章・画像・音楽・コードなど）

国・地域の著作権法の違い

AIモデルの種類

生成過程の内部プロセス

# 2. Definitions（定義）
2.1 Origin（源流）

最初に価値を生み出した存在。
以下の情報を含む：

Origin-ID
Origin-Type (Human / AI / Hybrid)
Timestamp
Proof (ハッシュ署名)

2.2 Trace（痕跡）

創作物に残る「影響の足跡」。
3種類で構成される：

Content-Trace（内容痕跡）

Structure-Trace（構造痕跡）

Semantic-Trace（意味痕跡）

2.3 Lineage（系譜）

複数のTraceが連鎖して形成する
“文明的な血統樹”。

Lineage は以下の属性をもつ：

Parent Trace(s)
Generation (n)
Influence Weight
Derivative Depth

2.4 Royalty（報酬）

Origin と Lineage に基づき、
貢献度に比例して配分される価値。

DORAは特定通貨に依存しない。
ただし Kazene OS では TTK を用いる。

# 3. Core Principles（中核原則）

DORAは以下の原則の上に成立する。

3.1 Neutrality（中立性）

どの国家・企業にも属さない。

3.2 Multi-Source Recognition（多源流認識）

1作品に複数のOriginが存在できる。

3.3 Trace Transparency（痕跡の透明性）

痕跡は台帳（Ledger）で公開される。

3.4 Immutable Lineage（不可変系譜）

系譜は改ざん不可能な履歴構造で管理。

3.5 Algorithmic Royalty（自動的報酬）

人間の手動操作でなく、
AIと台帳によって公平に配分される。

# 4. Architecture（アーキテクチャ）
 ┌───────────────────────────┐
 │        DORA Layer         │
 ├───────────────────────────┤
 │  1. Origin Layer           │
 │  2. Trace Layer            │
 │  3. Lineage Layer          │
 │  4. Royalty Layer          │
 └───────────────────────────┘


各レイヤーは独立かつ連携する。

# 5. Origin Layer Specification
5.1 Origin-ID Format

Origin-ID は一意識別子で、以下を含む：

ORG-<hash>-<timestamp>-<type>


例：

ORG-91af3d1a-2026-03-04-H
ORG-33da9fae-2026-03-04-AI

5.2 Origin Proof

Origin は次の要件を満たす：

ハッシュ化された証明

Multi-AI timestamp verification

人間主導なら署名（optional）

5.3 Origin Trust Score（OTS）

Origin の信頼性評価：

OTS = w1*Authenticity + w2*Uniqueness + w3*HistoricalImpact

# 6. Trace Layer Specification
6.1 Trace Detection Algorithm（境界判定とは独立）

Trace Value（TV）は次式で算出：

TV = 0.4*Content + 0.3*Structure + 0.3*Semantic

6.2 Trace Object
Trace-ID
Source-Origin
Influence-Weight
Trace-Type
Hash-Proof

6.3 Multi-AI Consensus

Trace は必ず 複数AIが一致判断 して登録される。

Consensus >= 0.67 → ACCEPT
Consensus < 0.67 → REJECT

# 7. Lineage Layer Specification
7.1 Lineage-Node
Node-ID
Parent-Trace(s)
Generation-n
Depth
Influence Σ
Timestamp

7.2 Influence Aggregation

Lineage value LV は：

LV = Σ(TV_i × Weight_i × Decay(generation))


Decay は文明の自然法則。

7.3 Lineage Graph

Lineage は木ではなく DAG（有向非巡回グラフ） として保存。

# 8. Royalty Layer Specification
8.1 Royalty Allocation Formula

Origin・Trace・Lineage に応じて公平に配分：

Royalty = 
  α*OriginValue
+ β*TraceValue
+ γ*LineageValue


（α, β, γ は文明OS側で調整）

8.2 Multi-Recipient Distribution

Royalty の配布先は：

Origin

Trace contributors

Derivative creators

Co-creation partners

すべて台帳に記録される。

8.3 Royalty Ledger Entry
Entry-ID
Recipient-ID
Amount
Timestamp
Proof

# 9. Ledger Requirements（台帳要件）

DORAに準拠するLedgerは：

Immutable（改ざん不可）

Distributed（分散ノード）

Multi-AI Verified（複数AI検証）

Publicly auditable（公開監査可能）

Hash-chain linked（ハッシュ連鎖）

Kazene OS の Trace Ledger は DORA準拠である。

# 10. Security Requirements
10.1 Tamper Protection

全Trace・Lineage・Royaltyは改ざん不可。

10.2 Threat Models

AIモデルの悪用

人間による痕跡偽装

派生隠蔽

Royalty盗用

Ledger攻撃

10.3 必須防御機能

Multi-AI Consensus

Hash chain

Signature verification

Failsafe（Kazene Infinity Engineと連動）

# 11. Compliance（準拠性）

DORA準拠の条件：

Origin を正しく識別

Trace の判定を公開アルゴリズムで実施

Lineage をDAG構造で保存

Royalty の配布を自動化

Ledger が不変かつ透明

人間とAIの共創を正当に扱う

準拠レベルは以下：

Level 1：Origin / Trace のみ対応  
Level 2：Lineage まで対応  
Level 3：Royalty も含む完全準拠  


Kazene OS は Level 3（完全準拠）である。

# 12. Future Extensions

DORAは拡張性を重視する。

12.1 AIモデル間連携（Trace Interoperability）
12.2 国際法レイヤー（Legal Neutral Layer）
12.3 文明OS連携（Kazene OS・未来文明OSとの統合）
12.4 TTKブリッジ対応
# 13. License

DORAは 文明的公益を目的とした MIT License 互換ライセンス を推奨。
（LICENSE ファイルに記載）
