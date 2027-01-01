<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# Agent / code

[← agent](README.md) · [CSV master](../papers.csv)

57 records · Published date 降順（同日 ID 降順）

### Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents

- ID: `AGENT-0358`
- Published: 2026-12-31
- Authors: Qingxiang Zhu; Junjie Lu; Chuheng Zhang; Yaowei Zheng; Chonghan Liu; Ge Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.51095) · [PDF](https://arxiv.org/pdf/2612.51095)
- Tags: spatial-noise, visual-feedback, robustness, coding-agent
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

コード生成型RUAでdepth/カメラ変換に由来する目標位置の欠落・系統偏差に対する耐性をsim比較する。

**主な貢献**

短い増分移動と視覚再観測による修正を説明候補として挙げる。ロボット実機校正の不要性や因果的改善は未証明。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### LFO-BTG: A Symbolic Connection Approach for Decoupling Probabilistic VLM Planning and Execution via First-Principles Skills and Typed Behavior Trees

- ID: `AGENT-0355`
- Published: 2026-12-31
- Authors: Yoshihiro Sato; Sunhwi Kang; Katsushi Ikeuchi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50728) · [PDF](https://arxiv.org/pdf/2612.50728) · [Code](https://github.com/katsushi-ikeuchi/LFO-BTG)
- Tags: behavior-tree, skill-library, contact-state, typed-DAG
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / available / unspecified

**概要（日本語）**

VLMの確率的計画から型付きDAGを生成し、既存GaP runtimeとLfO接触状態・把持理論に基づく技能で実行する。

**主な貢献**

人の実演なしのbottle transfer、pick-handover-insertの技能構成。動画を使った自己修正3 subgraph 2–3 turnと元GaP27 API callsの比較。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 公式実装とREADMEが示すSAC把持policy重みmodels/active\_size.zipをgit treeで確認。全体ライセンス明記未発見。上流GaP・技能モデル条項は別。 独立追試なし。

### What Can a Robot Teach Itself in Simulation Between Real-World Trials?

- ID: `AGENT-0349`
- Published: 2026-12-31
- Authors: Jie Lu; Wei Bai
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49850) · [PDF](https://arxiv.org/pdf/2612.49850)
- Tags: physical-RSI, simulation, curriculum, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

通常課題に合格した組立controllerに対し、LLMがsimで新しい不安定構造を生成・診断しコードを更新する。

**主な貢献**

6独立runの凍結プログラムが初見崩壊リスク構造15/24、元・preset/random条件0/28。実機の2改訂プログラム7/12対元0/6。物理試験間のsim改善。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 HTML表: starting/preset/random計28 at-risk試行、agent生成カリキュラム24試行。full vs rule removedは16/18 vs0/18のsim比較。実機は2プログラムのみ。 独立追試なし。

### Can Large Language Models Directly Construct Neural Robot Policies?

- ID: `AGENT-0325`
- Published: 2026-12-28
- Authors: Qian Ye; Xinlin Wang; Jianyu Wang; Zhen Wang; Lu Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45610) · [PDF](https://arxiv.org/pdf/2612.45610)
- Tags: LAW, weight-space-programming, SNN
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

LLMがニューラル方策の構造と重みを明示的規則で直接生成し、閉ループ軌跡で修正する。

**主な貢献**

勾配学習なしの単一固定方策でLIBERO40課題の最良ANN91.60%、SNN94.25%。推論LLM不要だが視点・指示の変化では性能低下。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents

- ID: `AGENT-0324`
- Published: 2026-12-28
- Authors: Chongyu Fan; Gaowen Liu; Ramana Rao Kompella; Sijia Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45377) · [PDF](https://arxiv.org/pdf/2612.45377)
- Tags: compact-VLM, code-as-action, pointing, speculative-decoding
- Model size: 2B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

2B VLMが画素位置や3Dオフセットを引数にするコードを生成し、9個のハーネスプリミティブを通じてロボットを操作する。

**主な貢献**

シミュレーションからコード訓練データを生成し、量子化と定型コードの投機復号で1 turn推論1.17→0.22秒。物理Franka3タスク成功84.4%は著者報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### Manicraft: Agentic Manipulation of Articulated Objects

- ID: `AGENT-0317`
- Published: 2026-12-24
- Authors: Fernando Julio Cendra; Shangzhe Wu; Gül Varol
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41040) · [PDF](https://arxiv.org/pdf/2612.41040) · [Project](https://manicraft-agent.github.io)
- Tags: Manicraft, articulated-objects, synthetic-data, contact, agentic-coding
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

関節付き物体の幾何から接触候補・手の役割・テンプレートを選択し、LLMが実行可能プログラムを生成して物理シミュレーションの接触・関節進捗で修正する。

**主な貢献**

240カテゴリ7,914物体に23,316操作エピソードを構成し、事前学習による手物体動作生成を比較。実機教示や製造品質保証とは別。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。一次資料リンク先の公式projectを確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies

- ID: `AGENT-0314`
- Published: 2026-12-24
- Authors: Sooyoung Kim; Nicolas Dickenmann; Sai Haneesh Allu; Daniel Wu; Jack Xu; Ankit Goyal
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41434) · [PDF](https://arxiv.org/pdf/2612.41434)
- Tags: ProDigi, dexterous, self-generated-tools, calibration, planning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

タスクを見る前に一度だけロボットモデル、カメラ校正、動作検査を使って知覚・計画・把持コードを生成し、実行時に57関節の短期運動を繰り返し決める。

**主な貢献**

シミュレーションRoboLab-Dexで110/120（採点補正113/120）、実機5タスク15試行12成功。準備段階・可動腰部を除去して比較。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公式GitHub https://github.com/Proception-AI/pro-digi はCode coming soonと明記、実装・重み・実装ライセンス未公開/未確認。 HTML評価表: RoboLab-Dexと元のRoboLab-120のロボット身体が異なる。採点補正は原成功と区別。実機は5タスク各3試行。

### COLD: Correcting Open-Loop Dexterous Trajectories from Reinforcement Learning with LLMs and Human Feedback

- ID: `AGENT-0310`
- Published: 2026-12-24
- Authors: Xing Liu; Jun Wan; Haochen Liu; Zhenyu Zou; Yunlong Dong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41132) · [PDF](https://arxiv.org/pdf/2612.41132)
- Tags: COLD, sim-to-real, human-feedback, trajectory-correction, dexterous-assembly
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

シミュレーションRLの開ループ軌道を物理ロボットで再生し、人による短い失敗説明と映像・点群・関節記録をLLMが解析して軌道を修正する。

**主な貢献**

16DoF手と7DoF腕の脚部組立で7編集・40実機実行を経て52秒の全工程を達成。人の介入あり、再学習不要だが一回の修正だけでの汎化とは異なる。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### LoopRUA: A Self-Improving Robot-Use Agent: the Winning Solution to PhyRC 2027 Phase 1

- ID: `AGENT-0307`
- Published: 2026-12-24 · Updated: 2026-12-29
- Authors: Jiaming Wang; Harold Soh
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40549) · [PDF](https://arxiv.org/pdf/2612.40549) · [Project](https://jiaming.im/looprua/)
- Tags: LoopRUA, recursive-self-improvement, dual-mobile-manipulation, deformable, human-supervision
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

2移動マニピュレータによる着衣タスクのプログラムを、固定重みのcoding agentが人の監督下で仮説・シミュレーション試験・検証・記憶更新を反復して改善する。

**主な貢献**

PhyRC 2027 Phase 1の未見配置で全50点を取得し、0.39点/秒と報告。シミュレーション競技・人の監督を伴う改善であって完全自律実機学習ではない。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 2026-12-30再確認: v2（2026-12-29）の正式書誌・版履歴・要旨確認。 公式project到達確認。

### Open-Ended Capability Expansion for Robots with General-Purpose Agents

- ID: `AGENT-0303`
- Published: 2026-12-24
- Authors: Xingrong Diao; Hui Cheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40243) · [PDF](https://arxiv.org/pdf/2612.40243)
- Tags: OCE, capability-expansion, open-source-reuse, general-purpose-agent, program-retention
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

汎用エージェントが与えられたロボット・目標に対して既存ソフトの利用、コード開発、専用モデル学習などを選び、得られた解を再利用可能な手順として保持する。

**主な貢献**

固定技能の汎化と異なり未知能力を獲得する過程を評価。3ロボットのシミュレーション開発27セッション中24で動く解を得たと報告。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML表I–VII: 開発セッションの成功と凍結プログラムでのheld-out実行を区別。事前コード・学習済み公開方策の取得を許す設定、実機無検証。

### VSAP: Visual Servoing as Policies -- Agentic Design for Real-Time Manipulation

- ID: `AGENT-0292`
- Published: 2026-12-22
- Authors: Tianqi Zhu; Jiangtong Wang; Cong Li; Jianliang Mao; Jun Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36946) · [PDF](https://arxiv.org/pdf/2612.36946) · [Project](https://vsap-robot.github.io/)
- Tags: VSAP, visual-servoing, MPC, disturbance-observer
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

オフラインのエージェントが画像特徴、参照値、物理制約とフェーズ処理を宣言的な仕様へ編成し、実行中は固定MPCが視覚サーボを担う。

**主な貢献**

外乱オブザーバで目標運動・モデル誤差を扱う。人間のデモ1本から仕様を作成しLIBERO-Dynamicと実機の成立性を評価。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公式projectの到達を確認。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### LongRua-Mech: Agency Above, Accountability Below for Compositional Robot-Use Agents

- ID: `AGENT-0289`
- Published: 2026-12-22
- Authors: Dongping Liu; Wei Xiong; Chao Hua; Fei Huang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36158) · [PDF](https://arxiv.org/pdf/2612.36158) · [Code](https://github.com/LongShine-AI-Research/LongRua-Mech)
- Tags: LongRua-Mech, runtime-contract, physical-verification, contact-servo, RoboDojo
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

上位のコード方策による動作選択と下位ホストによる物理的な状態・証拠の管理を分離し、観測の鮮度や把持確認を追跡する。

**主な貢献**

観測allowlist、動作版付きcustody ledger、三値証拠と選択的release許可、25Hz接触サーボ。RoboDojo-Sim 4次元の1700エピソードを局所評価（単一seed、Open抜き、公式確認未了）。 公式リポジトリ掲載の局所値は等次元平均88.27%、プール87.18%。既定安全ガードoffの結果。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 公開HTMLを取得し、関連する手法・評価記述を照合。全比較の追試なし。 著者リポジトリのREADME・ソースツリー・Apache-2.0 LICENSEを確認。SAM3は外部事前学習重み。評価は局所4軸で安全認証ではない。

### Hidden Solver Dependencies in LLM-Generated Manipulation Controllers

- ID: `AGENT-0285`
- Published: 2026-12-19 · Updated: 2026-12-30
- Authors: Zijian Yang; Jianqin Yin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.32182)
- Tags: IK, generated-controller, regression, withdrawn
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

【撤回】LLM生成の双腕制御プログラムにおける逆運動学ソルバー設定の依存を分析した旧稿。2026-12-30に評価実験の欠陥を理由として著者が撤回した。

**主な貢献**

撤回済みv1の定量結果は検証済み研究成果として扱わない。履歴を残すため既存IDを保持。

**確認記録**

- Checked: 2026-12-31 · Review: needs-review
- arXiv公開ページのCommentsと版履歴のwithdrawn表示で2026-12-30 v2の撤回を確認。理由は評価実験上の欠陥。旧v1の結果は無効な可能性があり数値を削除。現在のPDFリンクは撤回版のため登録しない。

### Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis

- ID: `AGENT-0284`
- Published: 2026-12-18
- Authors: Yifan Lin; Bowen Li; Ziyong Ma; Patrick Yin; Wenshan Wang; Sebastian Scherer
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.31359) · [PDF](https://arxiv.org/pdf/2612.31359)
- Tags: agentic-reset, humanoid, controller-state, sim-to-real
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

中間の接触状態から全身方策を学習するため、コードエージェントがシミュレーション内のリセットを合成する。

**主な貢献**

姿勢だけでなくアクチュエータ目標と制御器の履歴を復元し、荷重支持状態から探索を始める。物理機への移行評価と合成リセットを区別する。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### ManiCycle: Closing the Loop on Policy Self-Improvement with Weight Editing

- ID: `AGENT-0281`
- Published: 2026-12-18
- Authors: Guangqi Jiang; Guanxing Qu; Ningyue Wang; Mengyu Chen; Jia Jia; Huazhe Xu; Xueyan Zou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30834) · [PDF](https://arxiv.org/pdf/2612.30834) · [Code](https://github.com/ManiCycle/manicycle) · [Project](https://manicycle.github.io/)
- Tags: policy-repair, weight-editing, rollout-verification, reset
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

タスクと作業台の設定後、コードエージェントがデモ収集・初期学習・リセット・評価を反復する。

**主な貢献**

失敗から狙ったデモの追加学習か重み編集かを選び、閉ループで候補を比較。LIBERO 17課題と実機のコイン挿入等を評価し、初期設定も無人とはしていない。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 v1 §§III–V、公式プロジェクトと公開実装確認。READMEは実演・学習済み重み・作業台固有校正を含まないと明記。 Apache-2.0の公開コア実装とハード・シミュレーション例を確認。

### InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation

- ID: `AGENT-0276`
- Published: 2026-12-18
- Authors: Yufei Zhu; Runyi Yu; Yinhuai Wang; Xingyu Chen; Tao Huang; Mengyang Li; Yushi Du; Qifeng Chen; Ping Tan; Ruoli Dai; Yuexin Ma; Lei Han
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29980) · [PDF](https://arxiv.org/pdf/2612.29980)
- Tags: humanoid, data-synthesis, simulation, executable-checks
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

コーディングエージェントがシミュレーション上でヒューマノイドの移動・接触を伴うデータを合成する。

**主な貢献**

把持や全身追従を再利用可能なスキルとし、映像レビューを次の実行チェックに変換。70時間超はG1用の合成データで実機の無人運転時間ではない。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?

- ID: `AGENT-0272`
- Published: 2026-12-17
- Authors: Wenhui Huang; Tianyu Li; Yuman Gao; Daoyuan Zhu; Jianfei Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28344) · [PDF](https://arxiv.org/pdf/2612.28344) · [Project](https://oscarhuangwind.github.io/GrimoDex/)
- Tags: GrimoDex, code-as-policy, embodiment, tactile, dexterous-manipulation, Bench2Dex
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

機体・手の物理知識と触覚フィードバックでコード方策を探索・改善し、物体中心の把持や再利用できるスキルを蓄積する。評価時には生成済みプログラムのみを実行。

**主な貢献**

Bench2Dexの接触を含む双腕26タスク・12構成で平均成功率80.3%、総合スコア86.4を報告。ベンチマーク評価時にLLMを呼ばないが、開発時のコード探索は行う。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1の書誌・初稿日および本文Table 1と公式プロジェクトを確認。公開実機評価とは区別したシミュレーション結果。コード・重み・実装ライセンス未確認。

### Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments

- ID: `AGENT-0261`
- Published: 2026-12-16
- Authors: Jianfei Guo; Yufeng Jin; Weiran Liao; Qian Wang; Anrui Wang; Xiaogang Jia
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26639) · [PDF](https://arxiv.org/pdf/2612.26639)
- Tags: code-as-policies, statechart, real2sim2real, closed-loop, recovery
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

オフラインでコーディングエージェントが実機に合わせたデジタルツイン上で制御コードを調整し、現場では状態チャートとして実行する。実機の棚ピック＆プレースで15秒/サイクル相当、ツインでは19下位工程の配膳を例示。

**主な貢献**

原子的な動作スキルの局所補正と外側の視覚監視を分け、ズレの検出時は状態チャートの復旧分岐へ移る。実行・動作計画時に追加のLLM推論を要しない構成。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿日・書誌・本文を確認（https://arxiv.org/html/2612.26639v1）。論文の実機棚評価・ツイン評価を区別。240回/時は1回15秒相当であり、連続生産シフトの稼働率を示すものではない。実装・重み・実装ライセンス未確認。

### SCALPEL: a SCoped Action-Level Patching and Evaluation Loop for Robot Code Policies

- ID: `AGENT-0255`
- Published: 2026-12-15
- Authors: Yihua Ren; Zhuoyuan Yu; Jinghan Tan; Yuhang Zhang; Jianfei Yang; Lejia Sun
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.23648) · [PDF](https://arxiv.org/pdf/2612.23648) · [Code](https://github.com/Reyihua/SCALPEL)
- Tags: code-policy, localized-patching, regression-testing, self-improvement
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

失敗した動作関数だけを書き換え、パッチの適用条件を物理状態で限定するコード方策改善法。変更動作の出力が次の動作の入口条件を満たすか確認し、既成功例の一部をリスクに応じて再検査する。

**主な貢献**

方策の重みを固定したまま修正と検証の範囲を揃える。LIBERO・LIBERO-PRO・RoboDojoのシミュレーション9条件で反復時間が12.0〜58.1%短縮、成功率は8条件で増え、1条件で0.3ポイント低下した。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 実装 MIT: https://github.com/Reyihua/SCALPEL/blob/main/LICENSE 。 実装loop・examples・smoke\_test.pyを公式リポジトリ目録で確認。別途学習済み重みは未確認。

### AGCCD: Agentic Gripper and Controller Co-Design with Causal Failure Tracing

- ID: `AGENT-0257`
- Published: 2026-12-14
- Authors: Uksang Yoo; Anton Kourakin; Alvin Zhu; Kaiyuan Chen; Shuangyu Xie; Cael Magner; Ken Goldberg
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.23116) · [PDF](https://arxiv.org/pdf/2612.23116) · [Project](https://agentic-design.github.io/)
- Tags: hardware-codesign, gripper, causal-failure-tracing, simulation, physical-prototype
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

課題仕様・物体／環境モデル・成功条件から、単一アクチュエータの平行グリッパ向け機構と閉ループ制御コードをエージェントが共同設計する。シミュレーションの失敗を機構・制御に切り分けて修正する。

**主な貢献**

28種のパラメトリック機構・CAD部品・物理解析を使い、グリッパ指の動きや接触を同じ設計仕様に結びつける。予備的シミュレーションで6課題を達成、実機では水中からの物体取り出し機構を製作・実演した。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 公式プロジェクトに設計例と動作映像あり。サイトのソースと設計ハーネスの実装・重み・ライセンスは別。

### Auto-Insert: A Code-as-Policies Framework for Contact-Rich Manipulation

- ID: `AGENT-0250`
- Published: 2026-12-14
- Authors: Shouzhi Zhao; Haoqiang Fan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.22108) · [PDF](https://arxiv.org/pdf/2612.22108) · [Code](https://github.com/dexmal/Auto-Insert)
- Tags: Auto-Insert, calibrated-insertion, phase-diagnostics
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

コードエージェントによる挿入動作の開発に、事前校正した視覚・動作対応と段階ごとの検証を導入する。シミュレーションの対照比較と実機の例を報告した。

**主な貢献**

全工程の失敗から推測だけで制御を書き換える代わりに、校正済み信号と分離した工程で修正を検証する。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 実装 MIT: https://github.com/dexmal/Auto-Insert/blob/main/LICENSE 。 実行枠組みのコードを確認。実機２例はシミュレーションの対照成功率と区別。

### Agentic Controller Design from Quantitative and Natural-Language Feedback

- ID: `AGENT-0247`
- Published: 2026-12-14
- Authors: Davide Risi; Cristian Brugnara; Manas Mejari; Marco Forgione; Loris Roveda; Dario Piga
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.22550) · [PDF](https://arxiv.org/pdf/2612.22550) · [Code](https://github.com/my-rice/acta-agentic-control)
- Tags: ACTA, controller-tuning, human-feedback
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

自然言語で示された好みや定量コストをもとに、コードエージェントが制御設定の候補を作り、閉ループ評価を繰り返す。

**主な貢献**

実験履歴と人の評価を次の変更に使い、定量比較では合成時のばらつきを踏まえた受入規則を別に置く。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 実験コードの公開を確認。実装ライセンスは未確認。

### AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control

- ID: `AGENT-0249`
- Published: 2026-12-13
- Authors: Zixuan Liu; Mingkai Jia; Ziyue Zhu; Lizhi Bi; Rui Wang; Jinlin Wang; Qixin Zeng; Lin Shao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.20951) · [PDF](https://arxiv.org/pdf/2612.20951)
- Tags: AGenCode, code-policy, held-out-evaluation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

エージェントが試行結果を読み、観測から行動を求める閉ループ方策コードを反復修正する。完成したコードを固定して未見の課題インスタンスで評価した。

**主な貢献**

開発時の探索と展開時の方策実行を分離し、ニューラル方策を新たに学習せず技能コードを得る。実機検証は対象タスクの一部。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Sim-to-Real Policy Repair using Weight-Space Programming

- ID: `AGENT-0246`
- Published: 2026-12-11
- Authors: Minahil Raza; Yunsen Xing; Muhammed Gohar Javed; Joni Pajarinen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17806) · [PDF](https://arxiv.org/pdf/2612.17806) · [Project](https://jstranghoener.github.io/blog/robotic-weight-space-programming/)
- Tags: weight-space-programming, sim-to-real, diagnosis
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

訓練時と展開先の少数の軌跡ログをLLMに渡し、勾配更新を使わずに方策の重みを編集する。操作のシミュレーションとSpotの実機で調べた。

**主な貢献**

観測や作用の系統的なずれをログから仮説化し、局所的な重み変更として検証する。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 論文の成果ログは学習済み重みまたは実装公開の証拠とみなさない。

### CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks

- ID: `AGENT-0242`
- Published: 2026-12-11
- Authors: Kaichen He; Siyuan Cao; Zihao Wang; Yitao Liang; Zilong Zheng; Yiwu Zhong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18192) · [PDF](https://arxiv.org/pdf/2612.18192) · [Code](https://github.com/PKU-VaLuE-Lab/CoGrow)
- Tags: CoGrow, planner-controller-coevolution, bottleneck-learning
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

長期タスクを技能に分けるハーネスと、技能指示に従う方策を相互に更新する。Minecraft、Craftax、RoboCasaで評価した。

**主な貢献**

ボトルネックの技能をオンライン強化学習で改善し、停滞すればハーネス側の技能分割を変えて再学習する。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 実装LICENSEはMIT。 https://github.com/PKU-VaLuE-Lab/CoGrow/blob/main/LICENSE

### CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies

- ID: `AGENT-0238`
- Published: 2026-12-10 · Updated: 2026-12-11
- Authors: Jinhe Tang; Yuhao Wei; Ruixiao Dai; Yanan Zhou; Weiming Zhi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16912) · [PDF](https://arxiv.org/pdf/2612.16912) · [Code](https://github.com/123qwedsa123/CodeScaff) · [Project](https://123qwedsa123.github.io/CodeScaff/)
- Tags: scaffold, code-generation, teacher-student, reinforcement-learning, bimanual
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

エージェントが書いた操作プログラムをそのまま実機に使わず、強化学習の初期の手本にして、外乱やずれに対応できる視覚運動方策へ移す。

**主な貢献**

成功軌道の途中から教師を学習し、価値推定で手本を使う行動を選ぶ。生徒には自分が訪れた状態で教師の修正も与える。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv v1書誌・初稿日を確認。要旨と手法・シミュレーション／実機評価を確認。95.9%対21.9%は10タスクのシミュレーション内の教師と元プログラムで、実機生徒の成功率ではない。実機転移は6タスク。Apache-2.0実装: https://github.com/123qwedsa123/CodeScaff/blob/main/LICENSE 。重みは未確認。 12/14にarXiv v2の改訂日を確認。v1/v2でタイトル・著者・要旨に変更なし。比較した本文段落に差なし。

### PhysHow: Grounding Procedural Knowledge into Physical Experience

- ID: `AGENT-0237`
- Published: 2026-12-10
- Authors: Jieneng Chen; Ruihong Shen; Chengxin Qian; Evans Han; Haowen Zhou; Sean Wu; Joshua B. Tenenbaum; Zhanpeng He; James Zou; Jiajun Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17324) · [PDF](https://arxiv.org/pdf/2612.17324) · [Project](https://physhow.github.io/)
- Tags: procedural-knowledge, environment-synthesis, fail-to-pass, sim-to-real
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

文章の作業手順から、環境、成功条件、安全制約、物理的な状態遷移とエキスパート方策を生成し、検証したシミュレーションをロボットの練習に使う。

**主な貢献**

静止では失敗し、閉ループのエキスパートならサンプルした配置で成功する検査を組み合わせ、生成環境を修正する。評価方策と正解状態を読む検証器の入力を分離。

**確認記録**

- Checked: 2026-12-12 · Review: verified
- arXiv v1書誌・初稿日を確認。本文と公式プロジェクトを確認。実機の試験管挿入は少数試行。公式ページでコード公開予定と表示。重み・実装ライセンスは未確認。

### PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent

- ID: `AGENT-0235`
- Published: 2026-12-10
- Authors: Ruiyang Si; Guodong Lv; Jiayu Huang; Haoqing Wang; Xiaoyi Zhang; Kewei Zhang; Feixiang Ruan; Yintianrun Zhang; Yufan Deng; Yichen Liu; Xu Huang; Ye Huang; Yihao Zhang; Hao Chen; Shukai Gong; Duomin Wang; Haiwen Feng; Xiuyu Li; Zhen Dong; Daquan Zhou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17172) · [PDF](https://arxiv.org/pdf/2612.17172) · [Project](https://dagroup-pku.github.io/PyRUA-Lean/coder/)
- Tags: PyRUA-Coder, executable-code, tool-use, residual-contextual-reasoning
- Model size: 27B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実行コードにタスクの前提など必要な文脈だけを注釈として持たせ、汎用の視覚言語モデルにロボット操作を行わせる。

**主な貢献**

直接の手先操作と高レベル関数呼び出しにコード表現を共有し、大きな独立推論文を使う比較手法に対してトークンを削減。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§2–5と公式サイト確認。RoboTwin 2.0と未知の双腕実機での評価は別。約1秒は推論ターンで制御周期ではない。論文のリンク先Coderブランチは公開予告のみ。基盤VLMの重みを本モデルの重みと区別。

### Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use

- ID: `AGENT-0228`
- Published: 2026-12-09
- Authors: Xvyuan Liu; Honglin Zhang; Zhiheng Zheng; Zhaolu Wang; Zhuohang Li; Jingbo Xu; Yuwei Du; Jianjie Fang; Xin Zhang; Rongze Tang; Wentao Jiang; Zinuo Zhang; Changxi Wen; Xinchang Zhang; Zekai Chen; Lihong Wang; Liangwei Qin; Yiping Ma; Shuohang Zhang; Haisheng Su; Fengli Xu; Chen Gao; Wei Wu; Yong Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.15470) · [PDF](https://arxiv.org/pdf/2612.15470) · [Project](https://manifoldai-research.github.io/phycoder/)
- Tags: physical-coding, online-RL, robot-use-agent, LIBERO
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

現在のRGBと検証済みの実行フィードバックを状態として、VLMが6自由度の動作チャンクを出すロボットエージェントをオンライン強化学習する。

**主な貢献**

履歴を伸ばし続けず、状態に対応づけた報酬割当と自己再生を組み合わせる。デモなしのシミュレーション学習を報告。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML手法。公開モデルは本文リンク先に実ファイルを確認できず、実装とは別に未確認。

### AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing

- ID: `AGENT-0224`
- Published: 2026-12-08
- Authors: Chen, Jason; Nguyen, Toan; Wang, Yue; Seita, Daniel
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.12289) · [PDF](https://arxiv.org/pdf/2612.12289) · [Code](https://github.com/jasoon-chen/AgentMimic) · [Project](https://agentmimic.github.io/)
- Tags: weight-editing, cross-embodiment, humanoid, sim-to-real
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

4種の役割を担うLLMエージェントが、全身追従方策の内部を調べ、重みや接続を編集して別のヒューマノイドへ移す。シミュレーションの失敗を次の編集に使う。

**主な貢献**

G1向けSONIC・SuperMimicの既存重みを、勾配による再訓練なしにH2などへ移し、H2実機で例示する。汎用VLAの重み編集を実証した研究ではない。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公開実装はMIT（https://github.com/jasoon-chen/AgentMimic/blob/main/LICENSE）。 公開された専用チェックポイントは未確認。

### ToaSt: Touch as a State for Agentic Robot Manipulation

- ID: `AGENT-0219`
- Published: 2026-12-07
- Authors: Youm, Jaewon; Lee, Jimin; Shin, Jinwoo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.10533) · [PDF](https://arxiv.org/pdf/2612.10533)
- Tags: tactile-state, contact-reactivity, code-as-policies, closed-loop
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

触覚画像を学習済みの変換器でコンパクトな物理状態にし、視覚言語モデルにはテキストで、生成したプログラムには条件分岐できる状態変数として渡す。

**主な貢献**

実行中の接触反応をローカルなコードに任せることで、VLMに画像を送り直す回数を減らせるか評価。比較は触覚操作ベンチマークと継続進行するシミュレータ上。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実行可能な学習済み重みは未確認。

### R$^2$SI: Recursive Robot Self-Improvement for Generalizable Embodied Agents

- ID: `AGENT-0218`
- Published: 2026-12-07 · Updated: 2026-12-18
- Authors: Honglin Zhang; Xvyuan Liu; Zhaolu Wang; Wentao Jiang; Zhiheng Zheng; Yuwei Du; Chunjia Zhu; Zinuo Zhang; Changxi Wen; Shengyuan Wang; Xiaoqian Qi; Xin Jin; Zhaokun Yue; Haisheng Su; Wei Wu; Fengli Xu; Chen Gao; Yong Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.11024) · [PDF](https://arxiv.org/pdf/2612.11024) · [Code](https://github.com/OpenSenseNova/SenseNova-RoboRSI)
- Tags: recursive-improvement, tool-revision, execution-traces, held-out-tasks
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

ロボットの実行履歴を別のエージェントが読み、共有指示・Pythonツール・実行設定の改訂を提案し、開発タスクで比較する。推論モデルと下位方策の重みは固定する。

**主な貢献**

修正を共有ハーネスに残し、開発外の8課題で60%成功を報告。v2のRoboCasa365への移行結果は同じFranka Pandaインターフェースに合わせた10タスクで62→72%。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v2 §3–4とTable 4を確認。RoboCasa365 62→72%は同じFranka Pandaインターフェースに適応し、実演検索・方策呼出しを無効にした10課題でのシミュレーション。著者リンクのGitHubでApache-2.0実装とagents/robotsを確認。呼び出す外部方策重みと本ハーネスを区別。

### BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies

- ID: `AGENT-0214`
- Published: 2026-12-04 · Updated: 2026-12-23
- Authors: Zheng Sun; Ge Wang; Mingkai Jia; Ziyue Zhu; Rui Zhang; Qiang He; Zhiqi Xiao; Yi Zhong; Quanxing Pan; Ye Tian; Lin Shao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.07080) · [PDF](https://arxiv.org/pdf/2612.07080) · [Code](https://github.com/Embodion/BennuFork) · [Project](https://embodion.github.io/BennuFork/)
- Tags: BennuFork, development-time, paired-evaluation, RoboDojo, frozen-controller
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

停滞した操作タスクに複数の開発エージェントを割り当て、凍結した起点から異なる仮説を試す。採用した制御器は配備時にLLMやVLMを呼ばない。

**主な貢献**

シミュレーションの偶然による誤採用を減らすため、分岐の候補を事前設定した対応付き・交互実行のゲートで選ぶ。公開seed-2の自己評価と実機への転移例は別の検証。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の手法・評価節・制約を確認。公開seed-2は自己評価。公式リポジトリで実装を確認したが、プロジェクト全体のコードライセンスは未確認。READMEが案内する外部知覚資産は技能プログラムそのものと別。 2026-12-24再確認: v2要旨はv1と一致、正式著者順表記をarXiv本文の著者欄に合わせた。従来の実験結果を改訂の新規改善として扱わない。

### Cléo: From Robot-Use To Robot-Dev Agents

- ID: `AGENT-0213`
- Published: 2026-12-04
- Authors: Zhang, Junyi; Xiao, Wenli; Wang, Zihan; Ge, Jiaxin; Fu, Chuyao; Jiang, Haozhe; Zheng, Ken; Yin, Shaofeng; Li, Xiuyu; Abbeel, Pieter; Shi, Guanya; Darrell, Trevor; Kanazawa, Angjoo; Feng, Haiwen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.07934) · [PDF](https://arxiv.org/pdf/2612.07934)
- Tags: Cleo, robot-development-agent, simulation, policy-training, real-time
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

コードを書くエージェントが環境作成、データ生成、方策学習、再試行を担当し、配備時は学習済み方策が高頻度で動作する。反応制御や精密操作、複数アーム協調を例示した。

**主な貢献**

実行時に大きなモデルで逐次推論する代わりに、開発時に計算を使う。タスク別の人間の実演ゼロという設定は、人による仕様や開発資源が不要という意味ではない。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。公開実装・専用重み・実装ライセンスは未確認。

### Diagnosis-Guided Recovery from Curriculum Stalls in Agentic Robot Reinforcement Learning

- ID: `AGENT-0208`
- Published: 2026-12-03
- Authors: Hui Yang; Wei Sun; Licheng Zhong; Gim Hee Lee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05022) · [PDF](https://arxiv.org/pdf/2612.05022) · [Project](https://huiyang0613.github.io/CADRE-page/)
- Tags: CADRE, reward-repair, failure-diagnosis, curriculum, physical-milestones
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

強化学習カリキュラムの停滞を、固定された物理マイルストーンと修正可能な段階報酬に分離して診断する。

**主な貢献**

最初に進行が止まる段階を特定し、候補報酬を共通の学習状態・予算・成功条件のもとで試す。成功基準を変えずに局所修正を比較。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。HTML本文の診断と候補比較条件を確認。 公開実装・重み・実装ライセンスは未確認。

### Predictive Code Worlds: Write the World First, Then Predict It, for Robot Code Agents

- ID: `AGENT-0197`
- Published: 2026-11-27
- Authors: Ge Wang; Zhixin Mai; Zheng Sun; Mingkai Jia; Ziyue Zhu; Zhen Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.36808) · [PDF](https://arxiv.org/pdf/2611.36808)
- Tags: Predictive-Code-World, fault-injection, recovery, code-as-policy
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

コードを書くロボットAgentが、測定事実と進捗を管理するタスクモデルを先に実装する。シミュレーション上で外乱の検出と回復を評価した。

**主な貢献**

サブゴールごとの観測予測を開発時の故障注入で評価し、基準を満たした判定だけにロールバックを許す。実機での安全認証を意味しない。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 確認した論文・公式案内の範囲で実装・重み・実装ライセンス未確認。

### RegHarness: Regulating What Code-as-Policy Agents Keep from Steps to Skills

- ID: `AGENT-0188`
- Published: 2026-11-25
- Authors: Liu, Shengming; Gao, Yunyi; Wang, Xinyi; Sun, Jianyong; Wang, Shuai; Deng, Yi; Chenye, Li; Zhou, Mingcai; Goh, Sim Kuan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33739) · [PDF](https://arxiv.org/pdf/2611.33739)
- Tags: RegHarness, code-as-policy, offline-skill-refinement, verification
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

Code-as-Policyで実行中に採用する手順と、別試行へ持ち越すコード更新を別々に管理する。

**主な貢献**

試行内はリセット・再生を使い、検証器と監査役が承認した手順のみ確定する。試行間は失敗から作ったスキル修正を検証し明示的に有効化する。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 手法・要旨。158/180は著者のペア付きLIBERO-PRO条件で、実機成績ではない。公開実装・重み未確認。

### PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents

- ID: `AGENT-0195`
- Published: 2026-11-24
- Authors: Feixiang Ruan; Guodong Lv; Kewei Zhang; Wenbo Huang; Yintianrun Zhang; Qiang Wang; Ruiyang Si; Shunyu Yang; Shulong Jiang; Weicheng Duan; Rui Ni; Jianxin Bi; Lekai Wang; Yuze Fan; Haobo Li; Zeliang Fu; Jiankun Zhang; Duomin Wang; Enze Xie; Daquan Zhou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33144) · [PDF](https://arxiv.org/pdf/2611.33144) · [Project](https://vme0522.github.io/PyRUA-Dex/)
- Tags: programmatic-policy, dexterous, coding-agent, bimanual
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

人の実演なしに、コーディングエージェントが器用な両手操作のためのプログラム方策を作る。

**主な貢献**

並列探索で得た成功例をスキルライブラリと操作プログラムへ集約し、配置を変えた試行で方策を改良する二段構成を示した。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §3.2–3.5 を確認。公式 https://github.com/DAGroup-PKU/PyRUA-Lean/tree/dex はREADMEと素材のみ。ハーネスのコードは公開予定と明記。

### RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments

- ID: `AGENT-0194`
- Published: 2026-11-23
- Authors: Jinkun Liu; Yingze Wang; Situ Wang; Deyao Hong; Mingju Gao; Wenyi Li; Yizhe Chi; Youjie Zheng; Kaisen Yang; Xiangyang Wang; Bingxiang He; Yuxin Zuo; Boyuan Chen; Yue Chen; Cheng Qian; Tianxing Chen; Huichi Zhou; Huaxiu Yao; Hao Tang; Hao Zhou; Ya-Qin Zhang; Calvin Xiao; Tiga Altman; Huan-ang Gao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.31002) · [PDF](https://arxiv.org/pdf/2611.31002)
- Tags: RoboUniverse-10K, real-to-sim, robotics-harness, coding-agent, post-training
- Model size: 35B total; 3B active
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実映像に由来する10,807のリセット可能な物理環境を構築する。エージェントから特権状態と採点ロジックを隠すハーネスを使い、別に検証した500課題でコード生成型ロボットエージェントを評価する。

**主な貢献**

学習環境と未見評価を分け、環境で得た対話・実行軌跡を教師あり学習に使用。著者評価では同一基盤モデルのゼロショット成功率が0.8%から21.2%に上昇。

**確認記録**

- Checked: 2026-11-28 · Review: verified
- arXiv v1 §§2–4。環境・学習済みモデルの公開を論文は述べるが、固有配布先と重みファイル・ライセンスは独立に確認できず。HarborやRoboDeskは別の成果物。

### Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness

- ID: `AGENT-0183`
- Published: 2026-11-23
- Authors: Xiao-Ming Wu; Kang Liao; Yuexiao Ma; Taolin Zhang; Mingqian Zhou; Nuo Chen; Ziming Li; Yihang Luo; Rui Li; Zhonghua Wu; Tianyu Xie; Xiawu Zheng; Zhongang Cai; Zhi Hou; Chen Change Loy
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.31201) · [PDF](https://arxiv.org/pdf/2611.31201) · [Code](https://github.com/DravenALG/Embo-Harness) · [Project](https://dravenalg.github.io/projects/Embo-Harness/)
- Tags: Embo-Harness, frontier-model, harness, action-chunk, ablation
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

汎用エージェントをロボット方策として使う際の行動チャンク、計画、視覚入力、ツール構成を整理し、シミュレーションと実機で検討する。

**主な貢献**

同一ハーネスで実行構成を対照比較。20タスク各3試行の条件で非同期化は成功51.7%・12.5分、同期は58.3%・10.5分で、単純な先行推論の効果は限定的。

**確認記録**

- Checked: 2026-11-24 · Review: verified
- arXiv v1 手法・アブレーション。公式srcとライセンス確認。S-Lab License 1.0は非商用限定: https://github.com/DravenALG/Embo-Harness/blob/main/LICENSE 。学習済み重みの公開は未確認。

### On Agentic Manipulation Policies

- ID: `AGENT-0177`
- Published: 2026-11-06 · Updated: 2026-11-19
- Authors: Chen Chen; Omid Bagherieh; Naveen Nikamanth Appiah Balaji; Jesse T. Gonzalez; Negin Heravi; Fahad Islam; Xueting Li; Jean-Baptiste Regli; Kejia Ren; Petr Švec; David J. Yoon; Matthias Müller; Vladlen Koltun
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.09892) · [Code](https://github.com/apple-aiml-research/ml-amp) · [Project](https://apple-aiml-research.github.io/ml-amp/)
- Tags: agentic-manipulation, code-generation, closed-loop-control, persistent-memory, real-robot, zero-shot
- Model size: unknown
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

汎用モデルが実行中にPythonを生成し、RGB-D・点群・運動指令を扱う共通ハーネス越しにロボットを閉ループで操作する。基本のAMP1は課題専用の把持・配置スキルを備えず、動作を観測して再計画する。

**主な貢献**

RoboLab-120とCaP-Gym、実機で課題固有学習なしの操作を評価し、RoboDojoでは経験をエピソード間で残す記憶を検証。実機12課題で104/108成功はロボット制御器のエラー復旧SDK有効時。無効時は94/108で、復旧機能が成績の一部を説明する。

**確認記録**

- Checked: 2026-11-21 · Review: verified
- arXiv v1 2026-11-06、v3 2026-11-19。v3 HTML §2・補遺Table S1、公式プロジェクト、公式GitHub README/LICENSEを確認。公開コードはハーネスとシミュレーション評価。Apple独自条項は使用・改変・再配布を許諾するが、OSI承認としては未確認。依存ベンチマーク別条件、モデルAPI必要、固有の配布重み未確認。公式PDFリンクは取得上限超過のためPDF欄空欄。

### EmbodiedEvo: Self-Evolving Coding Agent For Physical Intelligence

- ID: `AGENT-0156`
- Published: 2026-10-13 · Updated: 2026-10-14
- Authors: Wenyi Li; Yizhe Chi; Youjie Zheng; Chunyu Liu; Xiaoqiu Wang; Mingju Gao; Zheng Jiang; Deyao Hong; Calvin Xiao; Kaisen Yang; Qinhuai Na
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.18867) · [PDF](https://arxiv.org/pdf/2610.18867) · [Code](https://github.com/Einsia/EmbodiedEvo) · [Project](https://lab.einsia.ai/embodiedevo/)
- Tags: coding-agent, skill-library, lessons, physical-feedback, RoboDojo
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

コーディングエージェントが観測と物理的フィードバックを受けてPython制御コードを修正する。単一Playground場面で獲得した再利用可能なSkillsとLessonsを固定し、別場面の新しいエージェントへ引き継ぐ。

**主な貢献**

探索時のコード実行・修正で獲得した手続きと教訓を、テスト場面へ読み取り専用で転送する枠組み。RoboDojo-Simで平均スコア44.48、成功率37.82%と著者報告。ただし細かな接触制御には課題が残る。

**確認記録**

- Checked: 2026-10-19 · Review: verified
- arXiv v1・本文: https://arxiv.org/abs/2610.18867 ; https://arxiv.org/html/2610.18867v1 。公式project: https://lab.einsia.ai/embodiedevo/ 。公式repoにorchestrator等の実装を確認: https://github.com/Einsia/EmbodiedEvo 。READMEはproject-wide license未選択と明記、同梱第三者レシピのApache-2.0を本実装へ転用不可。重みの公開は未確認。後日licenseと重みを再確認。 2026-10-19追記: arXivのv1 absと現行absの正規ID 2610.18867を照合し、旧題EmbodiedEvo: Self-improving Coding Agents for Physical Intelligenceから現題への変更とv2=2026-10-14を確認: https://arxiv.org/abs/2610.18867v1 ; https://arxiv.org/abs/2610.18867 。今回の追記は書誌・改訂履歴の確認のみで、v2本文の変更内容を再レビューしたものではない。既存の概要・貢献、初出日、安定IDは維持。公式READMEでは実装全体のlicense未選択を再確認。

### Fly-by-Code: Embodied Coding Agents for Aerial Manipulation with Active Visual and Physical Feedback

- ID: `AGENT-0153`
- Published: 2026-10-08
- Authors: Jaewoo Lee; Jeongyeon Seo; Sihyun Cho; Gyeongrak Choe; Yutong Wang; Bavin Saravanan; Jia-Bin Huang; Furong Huang; Sebastian Scherer; Guanya Shi; H. Jin Kim; Seungjae Lee; Dongjae Lee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12549) · [Project](https://fly-by-code.github.io/)
- Tags: embodied-coding, Active-Feedback, view-and-probe, aerial-manipulation, diagnostic-program, program-refinement, sim-to-real, completion-assessment
- Model size: Multiple coding-agent backbones; parameter counts unspecified
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

空中操作のcoding agentが、task実行後に不足する証拠を集める診断programを別途生成する。シミュレーションでViewが新しい視点、Probeが接触や搭載量の仮説を試し、得た証拠から完了判定と次のtask programを改訂する。

**主な貢献**

既存feedbackを読むだけの改訂に、実行可能な能動診断を追加する。6模擬課題・各条件60試行で成功31.7→75.0%、誤った完了宣言25→5。共有APIを介して、模擬環境で改訂したtask programの実機移行も示す。

**確認記録**

- Checked: 2026-10-13 · Review: verified
- abs履歴v1=2026-10-08 18:00:00 UTC、改訂なし。HTML §§3–4,6を選読: https://arxiv.org/html/2610.12549v1 。主実験は同じClaude Opus 5設定とAPIを使い、各task10試行、初回実行+最大10改訂。task scoreは診断前に固定し、次のtask実行前に環境をresetする。実機は2課題各5試行、完遂4/5と3/5でtask programのsource変更なし。View/Probeは模擬環境で行われ、実機で無制限なprobeを安全に行う保証ではない。原著projectのCode coming soonを確認しcode unavailable、公式repo URL・重み・実装licenseはunknown。PDF公式リンクのfetchはtool errorのためpdf\_url空欄。

### RoboRSI: Stable, efficient, and reusable robot self-evolution in complex real-world environments

- ID: `AGENT-0144`
- Published: 2026-10-08
- Authors: Zimo Wen; Yijin Chen; Yuxuan Cao; Wendi Chen; Yanwen Zou; Wenye Yu; Fuhang Kuang; Han Xue; Jun Lv; Chuan Wen; Cewu Lu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12424) · [Code](https://github.com/nssmd/RoboRSI) · [Project](https://lab.noematrix.ai/blog/2-roborsi/)
- Tags: recursive-self-improvement, skill-tree, multi-agent, mobile-manipulation, human-steering
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

タスクをcompound/atomic/base skillの木へ分解し、失敗を責任枝に戻して局所修正するロボット自己改善システム。Manager/Planner/Engineer/Reviewerが検証と再利用を管理する。

**主な貢献**

Top-Down Skill Refinementの入出力契約・変更範囲・検証済みskill公開を統合。実機清掃の104開発runと複数simulationで評価し、安定した系列を再利用コードへ固める。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- v1初稿・著者・題名、HTML3.2/3.3/4.1/4.2を確認: https://arxiv.org/html/2610.12424v1 。公式projectリンクのrepoにroborsi/scripts/tests実装、Apache-2.0全文確認: https://github.com/nssmd/RoboRSI/blob/main/LICENSE 。専用学習済み重み配布未確認。公開repoはLIBERO短期評価CLI/Web harnessであり全実機pipeline公開とは区別。実機は固定navigation mapの24時間開発case studyで、選択10runの図から単調改善を主張しない。人の安全監督/環境resetが残る。simulation比較は固定技能baselineとのserial自己改善能力の差。追補は広い実機一般化と配布scope。

### Embodied Turing Machines: Stateful Code for Robot Recursive Self-Improvement

- ID: `AGENT-0143`
- Published: 2026-10-08
- Authors: Kairui Hu; Siyuan Hu; Fangzhou Hong; Zhaoxi Chen; Ziwei Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12369)
- Tags: code-only-policy, explicit-state, recursive-self-improvement, robodojo, shared-skill-library
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像と固有受容から状態を明示的に測り、共有コードライブラリだけで判断するCode-Only-as-Policyを提案。coding agentが実行フィードバックからコードを改善し、実行時のVLM/VLA呼び出しを省く。

**主な貢献**

状態測定・回復ロジック・共有技能の拡張をコード上で扱う構成を分析。RoboDojoの42両腕simulation課題で70.24%成功を報告し、実行コストとオフライン開発コストを分ける。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- v1初稿・著者・題名、HTML3節/4節/5.2〜5.4を確認: https://arxiv.org/html/2610.12369v1 。全結果はsimulationで、公開camera設定・robot mesh・objectサイズへ依存。新課題ごとのコード開発/評価費用が必要で、未見Generalization layoutでは54.1%（standard77.3%）。研究実装・独自重み・LICENSEを本文リンクと題名/著者検索で確認できず各unknown。追補は公式code releaseと実機での状態測定/接触頑健性。

### Agentic RSR: Real-to-Sim-to-Real through Scene Reconstruction and Execution-Grounded Robot Policies

- ID: `AGENT-0140`
- Published: 2026-10-07
- Authors: Yihan Li; Yating Feng; Shengjiu Sun; Jianing Chen; Hao Ren; Bowen Yang; Weisheng Xu; Qiwei Wu; Hui Cheng; Renjing Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.10479)
- Tags: Agentic-RSR, real-to-sim-to-real, scene-reconstruction, programmatic-policy, execution-feedback, experience-memory, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

作業空間の動画と既知のロボット形状から、タスクに必要な接触を再現するシミュレーションを構築する。coding agentは真値利用、画像観測のみ、摂動付き条件へと段階的に方策コードを改良し、実行feedbackと経験記録を実機での再観測・回復へ引き継ぐ。

**主な貢献**

scene再構築と生成方策を同じ操作タスクで結び、実行可能性の検査、段階的な観測制約、実機への方策・経験移送を一つのagentic開発loopへ統合。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿2026-10-07、v1のみ。本文§3–5を選択読解: https://arxiv.org/html/2610.10479v1 。Piper/Franka計18タスク、主agentはGPT-6 Astra high。Sim成功10/18、実機成功8/18 (44.4%); 80%はsimulation成功タスクからのpaired transferで全実機成功率ではない。baselineのconversionは非pairedで比較は記述的。閉鎖model serviceのinterface/時点による未統制変動を限界として明記。MuJoCoは再構築・試験環境で学習WAMは提案しておらずAgent/code。要旨はcode/scene dataの今後公開を予告するが公式URLを確認できず、コード・重み・実装ライセンスはunknown。論文CC BY 4.0は実装ライセンスと区別。PDF未取得。

### PhysEvo: Astra Can Act, Let It

- ID: `AGENT-0136`
- Published: 2026-10-06
- Authors: Wenqing Tian; Zeyu Zhang; Zhaocheng Liu; Fengwei Liu; Qiang Liu; Liang Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.08995)
- Tags: PhysEvo, physical-recursive-self-improvement, harness-evolution, frozen-model, joint-control, skill-reuse, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同じ凍結multimodal modelを実行agentとmeta-agentの二つの役割で使い、ロボット軌跡から失敗を診断して操作ツール・skill・診断ツール自体を改良する。モデル重みの更新や別学習action policyなしに、検証済み変更を以後の行動と改善に再利用する。

**主な貢献**

実行feedbackを次の動作修正に留めず、関節姿勢の制御、証拠を保つ視点取得、後続改善で使える診断機能という二つの永続harnessの変更へ変換。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿2026-10-06、v1。本文§3–5、§6を選択読解: https://arxiv.org/html/2610.08995v1 。42 RoboDojoタスク、task固有deployment版を各5held-out layoutで固定評価; five-dimension等重みSR62.00%、task等重み58.57%を区別。実機PiPERの5タスク×5trialはskill改訂を継続する適応過程でSR84%、凍結ゼロショット転移の数字ではない。baselineは公開referenceで広い平均比較は厳密なmatched ablationではない; 関節tool比較は別の限定6episode。追加学習VLA/WAMを導入せずAgent/code。公式論文・検索で当該実装repository・license・重み配布を確認できずunknown。PDF未取得。

### ArtifactArena: Evaluating Models by What They Build in the Physical World

- ID: `AGENT-0132`
- Published: 2026-10-05
- Authors: Kushagra Tiwary; David Mayo; Nikhil Behari; Xiangzhou Sun; Abdulrahman Alabdulkareem; Isaac Galatzer-Levy; Boris Katz; Brian Cheung
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06511) · [Code](https://github.com/ArtifactArena/harness-public) · [Project](https://artifactarena.ai)
- Tags: ArtifactArena, hardware-software-co-design, code-generation, verifier-feedback, MuJoCo, simulation-only, benchmark
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

基盤モデルがMuJoCo用ロボット形状とPython制御器を同時生成し、競技内で動作する成果物を評価する。独立sampling、verifier・試合feedbackによる改良、自由な設計labの3方式を同じAPI呼出予算で比較し、成果物同士の対戦からEloを算出する。

**主な貢献**

固定の答えを採点する代わりに、物理制約・機能検査・対戦を用いてモデルのロボット設計コードを評価する継続拡張型testbed。より自由なagent loopが常に強い成果物を生むわけではないことも検証。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿2026-10-05、arXiv v1のみ。本文§2、§3.1、§3.5と公開harness READMEを選択読解: https://arxiv.org/html/2610.06511v1 。21モデル、各harness10 API呼出×3独立run。整合した予算はAPI呼出数のみでtoken数・wall time・計算量は同一とは限らない。VGHは15/21モデルで最高Elo、自由なDLHはtop-7成果物なし。MuJoCo内の設計・制御評価で実機能力ではない; bootstrap区間は候補内選抜の不確実性を含まず下限。公式SH/VGH実装MIT: https://github.com/ArtifactArena/harness-public/blob/main/LICENSE ; DLHもMIT: https://github.com/ArtifactArena/design-lab-harness/blob/main/LICENSE 。生成XML/制御コードはモデル重みではなくweights\_status=unknown。公式projectリンクは本文から確認したがweb取得は失敗。PDF・dataset未取得。

### OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies

- ID: `AGENT-0123`
- Published: 2026-10-01
- Authors: Zhaoyang Chu; Earl T. Barr; Claire Le Goues; Peter O'Hearn; Mark Harman; Federica Sarro; He Ye
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.02459) · [Code](https://github.com/terminalworld/OpenRUA)
- Tags: OpenRUA, ROS2, code-as-policy, workspace-memory, zero-shot, simulation
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

汎用コーディングエージェントにROS 2への端末アクセスと作業ディレクトリを与え、観測の保存・解析と制御コードの作成を自律的に行わせる。専用の技能ライブラリやロボット方策の追加学習を使わず、ファイルと実行結果を再参照して操作を修正する。

**主な貢献**

Claude CodeとOpus 5の組合せでCaP-Bench成功率99.0%、LIBERO-PRO 87.0%、未見RoboCasa365複合タスク28.1%を報告。結果はシミュレーション評価であり、思考中の物理時間停止を含むため実機での遅延・安全性・センサ雑音への頑健性を保証しない。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- 2026-09-22〜2026-10-05のRobot Agent/Hybrid増分調査。本文取得前にscripts/validate\_csv.py --candidateでrevisionなしarXiv ID、DOI表記、正規化/類似タイトルを比較し一致なし。書誌と初稿履歴を https://arxiv.org/abs/2610.02459 で確認: v1 2026-10-01 20:32:41 UTC、改訂なし。HTML https://arxiv.org/html/2610.02459v1 の§3、§4.1/4.2、§4.7、§5を選択読解。CaP-Benchは7タスク各100試行、LIBERO-PROは各10試行、RoboCasa365は50対象タスク各10試行。実機評価は未実施と§5に明記。公式リンク先のREADME、openrua/、tests/等の公開実装と https://github.com/terminalworld/OpenRUA/blob/main/LICENSE のApache-2.0文面を独立確認。学習済み専用重みの配布は未確認、基盤モデルのAPIは実装ライセンスとは別。PDFはリンク表示のみで取得せず、検証済みの完全URLを保持できなかったためpdf\_urlは空欄。 公開実装はconnectorのcontents一覧と https://github.com/terminalworld/OpenRUA/blob/main/openrua/artifacts.py の選択コード読解でも確認。

### Fewer Tokens, Better Action: GPT-6 Astra Robot Agents with 14% Higher Success Rate but 65% Fewer Tokens

- ID: `AGENT-0116`
- Published: 2026-10-01
- Authors: Ruiyang Si; Jianxin Bi; Shunyu Yang; Rui Ni; Wenbo Huang; Qiang Wang; Shulong Jiang; Duomin Wang; Xiuyu Li; Haiwen Feng; Zhen Dong; Daquan Zhou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.01939) · [Code](https://github.com/DAGroup-PKU/PyRUA-Lean) · [Project](https://dagroup-pku.github.io/PyRUA-Lean/)
- Tags: PyRUA-Lean, interactive-code, selective-observation, primitive-composition, VLA-tool
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

ロボットの古典的プリミティブと凍結VLAをPythonオブジェクトへ公開し、分岐・再試行を一つのセルで実行するPyRUA-Lean。エピソード内の変数を保持し、要求した画像や状態だけを計画モデルへ返す。

**主な貢献**

同一の凍結計画モデル・ロボットプリミティブ・呼出予算で700シミュレーション試行を比較し、成功率63.1%から71.7%を報告。入力トークン65%削減は両方式が成功した共通部分での比較で、エピソード間記憶は用いない。

**確認記録**

- Checked: 2026-10-02 · Review: verified
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2610.01939v1 の3節・4節の設定/費用/限界を確認。公式projectがリンクするsrc実装・README・NOTICEとroot Apache-2.0を独立確認: https://github.com/DAGroup-PKU/PyRUA-Lean/blob/main/LICENSE 。第三者RPent/VLA/知覚モデルは別配布であり専用学習済み重みの公開は未確認。主貢献は実行インターフェースなのでagent/codeとしVLAはtagに保持。PDF未取得。

### Make Code as Policy Great Again: Frontier Agents Write, Call, and Evolve Robot Tools

- ID: `AGENT-0121`
- Published: 2026-09-30 · Updated: 2026-12-25
- Authors: Shijia Ge; Alex Zhou; Jianshu Zeng; Yexing Wan; Di Wu; Zelin Zheng; Yazhe Wang; Zhiqi Jia; Xuan Shangguan; Jay Zhu; Yijun Liu; Lingyu He; Sihang Wu; Xiao He; Hongcheng Gao
- Venue: ICLR 2027（arXiv記載）
- Links: [Paper](https://arxiv.org/abs/2609.39018) · [PDF](https://arxiv.org/pdf/2609.39018) · [Code](https://github.com/HexaFuture/URAI) · [Project](https://hexafuture.github.io/URAI/)
- Tags: URAI, Code-as-Policy, tool-synthesis, feedback-driven-selection, persistent-tools, bimanual-manipulation
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

URAIは、ロボット用の再利用可能なツールを作成・検証するプログラミングエージェントと、観測からツールを選択・引数指定する実行エージェントを接続する。ツール内部の多段階運動はローカルで実行し、呼び出し間の判断はモデルに戻す。検証済みのコード改訂をエピソード間に保存し、基盤モデルの重みは変更しない。

**主な貢献**

RoboDojoの5タスク・4実行エージェント・各5seedの比較で、直接制御に対する集計成功率を18.0%から53.0%へ改善。同じツールを使う2エージェントの対照では、事前生成プログラムの24%に対し呼び出しごとのモデル判断が56%となり、ツール集合と判断タイミングを分けて評価した。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- 書誌と履歴: https://arxiv.org/abs/2609.39018 。v1は2026-09-30 05:23:25 UTC、改訂なし。方法・評価・限界: https://arxiv.org/html/2609.39018v1 の3節・4節・5節・付録C。シミュレーション評価時のツールと実行モデルは固定し、ツール作成と人間の指示に要する時間・tokenは未計測。実機はAgileX双腕の7タスクで、既報比較は別ハードウェア・異なる呼び出し計数規則を含むため、因果的な高速化率とは扱わない。abs/HTMLとタイトル・URAI・著者所属を用いた公開検索では公式コード・project・重みの提供先を確認できず、公開状況と実装ライセンスはunknown。論文のCC BY 4.0を実装ライセンスに流用しない。PDF URLはabsページのリンクのみ確認し、PDFを取得していない。 2026-12-29再確認: v2 arXivコメントICLR 2027採択と公式project・コードを確認。要旨では15追加タスク14/225→74/225、ツール作成token償却およそ400エピソードを追加。旧結果の比較条件を維持し、旧版の費用未計測記述は当時の確認範囲。 公式project到達確認。 公式Git公開ツリーのurai/とApache-2.0の実装ライセンス（https://github.com/HexaFuture/URAI/blob/HEAD/LICENSE）確認。第三者資産は別条件。

### SimEX: Simulation-Integrated Robotics AutoResearch

- ID: `AGENT-0114`
- Published: 2026-09-30
- Authors: Jiaheng Hu; Roberto Martin-Martin; Peter Stone; Rocky Duan; Zhenyu Jiang; Guanya Shi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.38982) · [Project](https://robo-simex.github.io/)
- Tags: SimEX, simulation-autoresearch, toolbox-synthesis, few-trial-adaptation, sim-to-real
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

coding agentがシミュレーションの探索・改善を通じて操作用toolboxを作り、少数の実機試行を再現してシミュレータとtoolboxを修正する。修正候補を実機へ戻す前に仮想実験で比較する。

**主な貢献**

開放的な技能探索と、実機証拠に基づく仮説生成・修正案のスクリーニングを二段階で接続。デモ不要の方法を限定した操作タスク群で検証する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv初稿・著者、HTML本文2.2–2.4節と3節、公式projectを確認。シミュレータ利用自体を学習世界モデルと同一視せずagent/codeに分類。実機5試行の適応条件と独立評価を区別。確認した一次資料に公式研究実装・重み・実装ライセンスの提供根拠なし。

### ASENA: Self-evolving Agents for Embodied Navigation

- ID: `AGENT-0113`
- Published: 2026-09-30
- Authors: An-Chieh Cheng; Isabella Liu; Edmund Bu; Johan Bjorck; Hongxu Yin; Zhengyi Luo; Jan Kautz; Linxi "Jim" Fan; Yuke Zhu; Sifei Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.39207) · [Project](https://asena-bot.github.io/)
- Tags: ASENA, navigation, persistent-experience, skill-library, VLA-tool, humanoid
- Model size: ASENA-VLN: 4B; coding-agent size unspecified
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

coding agentを知覚・実行・記録のロボットインターフェースにつなぎ、失敗修正と再利用可能なコード・経験の蓄積を行う。単眼の言語誘導ナビゲーション方策ASENA-VLNを任意ツールとして組み込む。

**主な貢献**

モデル重みを固定したまま実行証拠からプログラムと永続経験を更新する系を提示。反復する同一課題群での改善と、教師付き実機デモを分けて評価する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv初稿・著者、HTML本文3節・4.4節、公式projectを確認。主貢献はプログラム生成と永続経験のためagent/codeに分類し、任意のVLAツールはtagに保持。反復課題の改善は未知課題への一般化保証と区別。確認した公式ページでは研究実装・重み・実装ライセンスの提供先を確認できずunknown。

### Eureka: Human-Level Reward Design via Coding Large Language Models

- ID: `AGENT-0109`
- Published: 2023-10-19 · Updated: 2024-04-30
- Authors: Yecheng Jason Ma; William Liang; Guanzhi Wang; De-An Huang; Osbert Bastani; Dinesh Jayaraman; Yuke Zhu; Linxi Fan; Anima Anandkumar
- Venue: ICLR 2024
- Links: [Paper](https://arxiv.org/abs/2310.12931) · [PDF](https://arxiv.org/pdf/2310.12931) · [Code](https://github.com/eureka-research/Eureka) · [Project](https://eureka-research.github.io/)
- Tags: Eureka, reward-code-generation, evolutionary-search, reinforcement-learning, skill-acquisition
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

LLMで報酬コードを生成し、強化学習の訓練結果をもとに進化的に改善するEurekaを提案。タスク固有のテンプレートなしに多様なロボット形態のシミュレーションで報酬設計と器用なスキル獲得を評価した。

**主な貢献**

学習feedbackをLLMのin-context改善へ返し、報酬プログラムの探索で低レベルスキルを獲得。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公開コードMIT。LLM本体のパラメータ規模は非公開のためmodel\_size空欄。 Code license: MIT; https://github.com/eureka-research/Eureka/blob/main/LICENSE.

### VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models

- ID: `AGENT-0105`
- Published: 2023-07-12 · Updated: 2023-11-02
- Authors: Wenlong Huang; Chen Wang; Ruohan Zhang; Yunzhu Li; Jiajun Wu; Li Fei-Fei
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2307.05973) · [PDF](https://arxiv.org/pdf/2307.05973) · [Code](https://github.com/huangwl18/VoxPoser) · [Project](https://voxposer.github.io/)
- Tags: VoxPoser, 3D-value-map, VLM-grounding, closed-loop-motion-planning, contact-dynamics
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

LLMがコードを介してVLMの知覚結果を3D value mapへ合成し、自然言語のaffordanceと制約を観測空間にgroundingする。value map上のモデルベース計画で動作軌道を生成し、動的摂動や接触を含む操作を評価した。

**主な貢献**

言語による制約を実行可能な3D value mapとして合成し、事前定義スキルだけに依存しない軌道生成へ接続。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公開コードMIT。学習された一般的WAMの論文ではなく、言語・知覚・動作計画を組むAgentとして分類。 Code license: MIT; https://github.com/huangwl18/VoxPoser/blob/main/LICENSE.

### ProgPrompt: Generating Situated Robot Task Plans using Large Language Models

- ID: `AGENT-0106`
- Published: 2022-09-22 · Updated: 2022-09-22
- Authors: Ishika Singh; Valts Blukis; Arsalan Mousavian; Ankit Goyal; Danfei Xu; Jonathan Tremblay; Dieter Fox; Jesse Thomason; Animesh Garg
- Venue: ICRA 2023
- Links: [Paper](https://arxiv.org/abs/2209.11302) · [PDF](https://arxiv.org/pdf/2209.11302) · [Code](https://github.com/NVlabs/progprompt-vh) · [Project](https://progprompt.github.io/)
- Tags: ProgPrompt, programmatic-prompting, precondition-checking, recovery, situated-planning
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

利用可能な動作API、環境の物体、実行例をプログラム形式のpromptで与え、LLMが実行可能なタスク計画を生成する。assertionによる事前条件確認と回復動作を使い、VirtualHomeと実機卓上タスクを評価した。

**主な貢献**

環境・ロボット能力をpythonic promptへ構造化し、生成計画に実行前提の検査と回復処理を組み込む。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公開VirtualHome版コードのNVIDIA LICENSE §3.3は研究・評価用途の非商用限定。OSI open-sourceとは扱わない。https://github.com/NVlabs/progprompt-vh/blob/main/LICENSE

### Code as Policies: Language Model Programs for Embodied Control

- ID: `AGENT-0102`
- Published: 2022-09-16 · Updated: 2023-05-25
- Authors: Jacky Liang; Wenlong Huang; Fei Xia; Peng Xu; Karol Hausman; Brian Ichter; Pete Florence; Andy Zeng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2209.07753) · [PDF](https://arxiv.org/pdf/2209.07753) · [Code](https://github.com/google-research/google-research/tree/master/code_as_policies) · [Project](https://code-as-policies.github.io/)
- Tags: Code-as-Policies, program-synthesis, reactive-control, hierarchical-code-generation, robot-API
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

自然言語命令から、知覚結果を処理し制御APIを呼ぶロボット方策プログラムを生成する。ループ・条件分岐・外部ライブラリで空間幾何推論や反応的制御を記述し、未定義関数を再帰的に生成する階層化を検証した。

**主な貢献**

LLM生成コードを高レベル計画だけでなく、feedback loopや連続制御のパラメータ化を含む方策表現にする。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公式projectリンクの実装。Apache-2.0: https://github.com/google-research/google-research/blob/master/LICENSE
