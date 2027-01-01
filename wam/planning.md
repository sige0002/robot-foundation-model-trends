<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# WAM · World / Action Models / planning

[← wam](README.md) · [CSV master](../papers.csv)

75 records · Published date 降順（同日 ID 降順）

### Where to Touch to Grasp a Partially Occluded Part: Touching Where the Grasp Success Probability Rises Most

- ID: `WAM-0459`
- Published: 2026-12-31
- Authors: Naoshi Nishihashi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50477) · [PDF](https://arxiv.org/pdf/2612.50477) · [Code](https://github.com/Nishina-N/Physics-Informed-Touch-Selection)
- Tags: active-touch, grasp, information-gain, occlusion
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / available / unspecified

**概要（日本語）**

見えない部品の把持可能箇所を候補形状集合から推定し、接触後の期待把持成功を最大化するprobe点を選ぶ。

**主な貢献**

MuJoCo G1の2部品各240配置を評価。低フランジの一接触後91.7%対形状不確かさ最大75.8%。接触結果の情報と把持判断の情報を区別。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 公式実装・学習済み成功予測器predictor.pkl（READMEとgit tree）を確認。実装・重みライセンス明記未発見。 独立追試なし。

### L$^2$WAM: Looped Latent World Action Models with Warm-Start Replanning for Manipulation

- ID: `WAM-0458`
- Published: 2026-12-31
- Authors: Jeong-Jung Kim; Dooyeol Koh; Changki Sung; Chang-Hyun Kim
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50474) · [PDF](https://arxiv.org/pdf/2612.50474)
- Tags: lightweight-WAM, warm-start, looped-transformer, latent-prediction
- Model size: 0.2B total; 53–54M policy
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結視覚特徴空間で未来を1回予測し、共有重みaction Transformerを反復する。残り軌跡を最新状態へ整合しflowをwarm-startする。

**主な貢献**

単腕LIBERO4 suite各設定2000rolloutで97.7%、desktop GPU推論14.3ms。0.46GB peak表記。制御周期全体の保証ではない。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 HTML表1: RTX5090、40課題×50初期状態=2000/設定。LaWAM参照98.6%は精度上回らず、14.3msはsingle-worker BF16推論。 独立追試なし。

### FR-Score: The Context-Dependent Decision Value of Prediction-Error Interactions in Visual World-Model Planning

- ID: `WAM-0453`
- Published: 2026-12-31
- Authors: Yiqian Liang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49636) · [PDF](https://arxiv.org/pdf/2612.49636)
- Tags: prediction-error, score-intervention, ranking, planning-regret
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

候補行動と他の得点項を固定し、共有誤差と候補固有誤差の相互作用だけに介入して世界モデルの選択価値を測る。

**主な貢献**

MetaWorldで順位・実際の選択コスト・有害な勝者変更を区別。予測誤差の大きさだけでなく方向や状態依存性が重要で、閉ループの改善は別途評価。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### Frozen Reflexes and Episodic Subgoals: Zero-Shot Hierarchical Control with a Compact JEPA

- ID: `WAM-0449`
- Published: 2026-12-30
- Authors: Olivier Sagit
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49238) · [PDF](https://arxiv.org/pdf/2612.49238) · [Code](https://github.com/osagit/OS-JEPA)
- Tags: JEPA, episodic-graph, reflex, MiniGrid, supporting-foundation
- Model size: 60,680 predictor+encoder; 7,760 active RGB encoder
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

空の部屋で潜在予測器と運動規則を学び、凍結規則とエピソードグラフから未見MiniGridタスクを制御する。

**主な貢献**

5seedで予測器を使わない実行が8非FourRooms課題100%。FourRooms RGB66.8%。予測器を追加しても改善しない安全な格子世界での検証。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 公式実装はCC BY-NC 4.0（LICENSE、商用制限）。学習済み重み未確認。 独立追試なし。

### SHSE: Short-Horizon Planning with Long-Horizon Guidance in Hierarchical World Models

- ID: `WAM-0436`
- Published: 2026-12-30
- Authors: Guojie Wang; Haitao Wang; Guowei Zou; Hejun Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47561) · [PDF](https://arxiv.org/pdf/2612.47561)
- Tags: SHSE, H-JEPA, MPC, hierarchical-planning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

上位目標を保持しつつ中間計画は次に実行する短い区間に絞り、長期予測の途中経路を固定しすぎないようにする。

**主な貢献**

凍結H-JEPAの一つの潜在macro-actionを上位射影の終点距離で最適化。Visual AntMaze/FourRoomで固定目標方式が著者再現baseline比+4.67/+4.00pp。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Auditing world models with limited controller access

- ID: `WAM-0433`
- Published: 2026-12-29
- Authors: Ayush Bhardwaj; Aditya Varna Iyer
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45978) · [PDF](https://arxiv.org/pdf/2612.45978)
- Tags: controller-access, world-model-audit, decision-regret, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

選択した行動と結果しか見えないログから、世界モデルの推奨行動の損失を統計的に同定できる条件を分析する。

**主な貢献**

連続初期状態に各1軌跡・無制約の動力学とfeedbackでは一様に有効な判定は不可能。限定された既知モデルの有限木では追加のcontroller比較で信頼下限の不足を縮小。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### When Actions Matter: Causal Affordances for Long-Horizon Credit Assignment in World Models

- ID: `WAM-0430`
- Published: 2026-12-29
- Authors: Pradeep Kr. Banerjee; Frank Röder; Nihat Ay
- Venue: NeurIPS 2026（arXiv記載）
- Links: [Paper](https://arxiv.org/abs/2612.46760) · [PDF](https://arxiv.org/pdf/2612.46760) · [Project](https://wham-rl.github.io/)
- Tags: WHAM, causal-credit, bottleneck, long-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

世界モデル内で遠い結果に効く意思決定状態を同定し、replay・imaginationを集中させて疎なbottleneck列で価値を伝播する。

**主な貢献**

Crafter68.9%、比較より9.6ポイント高い。階層criticの誤差境界を議論するがゲーム環境での結果でロボット実機ではない。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 公式project到達確認。 公式projectのコードはcoming soon、公開取得できず。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### Learning Which Experiences to Reuse in World Action Models

- ID: `WAM-0418`
- Published: 2026-12-28
- Authors: Wenzhan Li; Haomin Zuo; Zijie Zheng; Zijian Liang; Zhanhong Tan; Yujie Chen; Ruimao Zhang; Yulan Guo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45018) · [PDF](https://arxiv.org/pdf/2612.45018)
- Tags: experience-retrieval, history, effect-matching, WARM
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

履歴から次に必要な変化を予測し、過去の実演の効果と照合して候補を現在の場面に適応する。

**主な貢献**

履歴を保持し候補への依存をゲートで制御。LIBERO40タスク99.3%、RMBench9タスク86.6%、複数過去観測が必要な課題でMemoryWAM比5.8ポイント増。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### When Can Local Planning Replace Search in World Models?

- ID: `WAM-0413`
- Published: 2026-12-26
- Authors: Ashesh Kaji
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.42714) · [PDF](https://arxiv.org/pdf/2612.42714) · [Code](https://github.com/ashesh8500/local-planning-world-models)
- Tags: local-planning, Gauss-Newton, action-perturbation, CEM
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

潜在世界モデルの局所計画を、微小行動変更に対する予測の滑らかさと方向精度から検討する。

**主な貢献**

前向き計算のみのRay-GNをCEMと比較。単一盆地PushTでPALM再実装より5–12倍低い実行時間、複数盆地や押す前の非接触plateauでは大域探索・粗い初期候補が必要。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 HTML https://arxiv.org/html/2612.42714v1 選択本文と図表caption。単一盆地と多峰性、計算条件を区別。 公式Git公開ツリーのplanners/とMITの実装ライセンス（https://github.com/ashesh8500/local-planning-world-models/blob/HEAD/LICENSE）確認。第三者資産は別条件。 未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### Rank-JEPA: Relative Action Scoring with Latent Prediction Differences

- ID: `WAM-0412`
- Published: 2026-12-26
- Authors: Ling Chen; Junhao Chen; Zhen Tian
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.42507) · [PDF](https://arxiv.org/pdf/2612.42507)
- Tags: JEPA, action-ranking, relative-score
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

潜在予測の誤差と候補行動の優劣が一致しない問題に対し、同じ開始状態で方策提案からの動作・予測状態の差を評価する。

**主な貢献**

H-JEPAで順位が逆転した把持ペアを対象に77.8%対距離基準67.3%。Cube Hardは30 stepで90%だが50 stepでは提案方策95.3%がRank-JEPA90.7%を上回る。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### Spatial World Model: Spatially Structured Latent Dynamics and Planning

- ID: `WAM-0389`
- Published: 2026-12-24
- Authors: Chi-Yao Huang; Xiangrui Liu; Sangmin Jung; Aayush Atul Verma; Shlok Mohanty; Duo Lu; Yezhou Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41156) · [PDF](https://arxiv.org/pdf/2612.41156)
- Tags: Spatial-World-Model, orthogonal-directions, directional-ordering, latent-roadmap
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

潜在空間の方向を直交化し、状態遷移成分に対応して潜在遷移の射影を順序づける。学んだ方向で目標への変位を評価する探索法。

**主な貢献**

幾何構造を持つ潜在ロードマップ上で局所予測を長期計画へ合成。OGBench PointMazeの遠距離目標・長い実行区間で比較。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### LS-JEPA: Learning Long Short-Term Dynamics for Fast Latent Planning

- ID: `WAM-0388`
- Published: 2026-12-24
- Authors: Sihai Liu; Jiangliu Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40732) · [PDF](https://arxiv.org/pdf/2612.40732)
- Tags: LS-JEPA, latent-planning, forward-inverse-dynamics, long-short-term, replanning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

単ステップ未来予測と固定区間rollout、潜在始終点から単動作・動作列を復号する逆動力学を一緒に学ぶ。

**主な貢献**

目標動作列を直接復号し、新観測で1ステップ補正するTTR。4シミュレーション課題で平均98.92%、計画1判断11msと報告。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公式GitHub https://github.com/danmo497/LS-JEPA はREADME・assetsのみ確認。学習・推論コード/重み/実装ライセンスの実体は未確認。 HTML表1–5: 3seed×100試行/seed、25ステップ目標FD+ID TTR98.92、IDのみ96.25、FDのみ23.25。11msは潜在計画遅延、単pass6ms。50ステップ目標で25ステップtrain TTR70.58 vs50ステップtrain93.42。

### Decouple to Plan, Recouple to Control: Long Horizon Goal Reaching using a World Model

- ID: `WAM-0366`
- Published: 2026-12-22 · Updated: 2026-12-23
- Authors: Ciem Cornelissen; David Vander Mijnsbrugge; Pieter Simoens
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.37544) · [PDF](https://arxiv.org/pdf/2612.37544)
- Tags: diffusion-planner, reachable-subspace, long-horizon, MPC
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動なし観測列を学習した拡散パス生成器と凍結世界モデルによるMPCを接続し、遠い目標に向けて中間点を選ぶ。

**主な貢献**

複数経路の不一致と行動限界内の到達可能成分に基づく追従・先読み調整。4シミュレーション課題とIsaac Lab DROIDベンチマークで評価。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 2026-12-24再確認: v2要旨はv1と一致、第一著者2名の共著注記を確認。本文詳細の差異は未評価。

### When World Models Stall: Execution-Conditioned Planning in Latent Space

- ID: `WAM-0364`
- Published: 2026-12-22 · Updated: 2026-12-24
- Authors: Chen Lin; Hongwei Wang; Yiyang Tu; Jiacheng Zhou; Shuangkang Fang; Bin Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.37206) · [PDF](https://arxiv.org/pdf/2612.37206) · [Code](https://github.com/Celveen/ECP-JEPA) · [Project](https://ecp-jepa.github.io/)
- Tags: ECP, stall-detection, execution-history, latent-planning
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unavailable / open-source

**概要（日本語）**

世界モデルの目標距離だけでは同じ行動を再計画して停滞する場合に、実行済み潜在と未達成の身体状態を使い最適化コストを補正する。

**主な貢献**

学習パラメータ追加なし。PushObjの凍結ResNet WMで43.7→72.3%、AdaJEPA併用77.7%、PushT視覚シフト平均63.7%と報告（シミュレーション）。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 公開HTMLを取得し、関連する手法・評価記述を照合。全比較の追試なし。 公式projectの到達を確認。 公式実装MIT LICENSEを確認。READMEはモデル重み・データを同梱しないと明記。ECP自体は学習パラメータ追加なし、上流世界モデルとは区別。 2026-12-25再確認: v2版履歴・要旨とHTML関連手法・評価を確認。要旨と従来報告数値はv1と一致、本文拡張を追加の改善結果とは扱わない。

### Language-Reasoning JEPA: A Latent World Model for Planning over Language

- ID: `WAM-0423`
- Published: 2026-12-21 · Updated: 2026-12-29
- Authors: Filipe Laitenberger; Patrick Haller; Alan Akbik
- Venue: ICLR 2027（arXiv記載）
- Links: [Paper](https://arxiv.org/abs/2612.35332) · [PDF](https://arxiv.org/pdf/2612.35332) · [Code](https://github.com/Thiggel/lr-jepa)
- Tags: JEPA, language-reasoning, temporal-difference, supporting-foundation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

推論の導出手順を行動とみなし、次の文の潜在表現を予測し、TDで残り手数を推定するエネルギーを学習する。

**主な貢献**

演繹列と依存グラフ上の算術で候補手順を潜在空間で先読みする。言語上の世界モデルの基礎であり、ロボット操作評価ではない。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。 2026-12-30再確認: v2（2026-12-29）の正式書誌・版履歴・要旨確認。 上記unknownは旧版時点、今回以下を確認。 公式Gitツリーに実装を確認、MIT実装ライセンス（https://github.com/Thiggel/lr-jepa/blob/HEAD/LICENSE）。 lrjepa/、環境、学習・planner、比較実装を確認。 重み: https://huggingface.co/flaitenberger/lr-jepa（MIT、FSA/iGSM等の.ptのファイル一覧を独立確認）。 v2の主な追加はコード・checkpointリンクと実装詳細。ロボット重みではない。

### ChangeJEPA: Learning and Planning in the Space of Changes

- ID: `WAM-0352`
- Published: 2026-12-20 · Updated: 2026-12-29
- Authors: Liang Yao; Fan Liu; Hongbo Lu; Xiang Gu; Yijun Shen; Chuanyi Zhang; Pai Peng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.32781) · [PDF](https://arxiv.org/pdf/2612.32781) · [Code](https://github.com/1e12Leon/ChangeJEPA) · [Project](https://changejepa.github.io/)
- Tags: ChangeJEPA, geometric-change, compact-latents
- Model size: 6.546M total; 0.096M predictor
- Open-source: unknown
- Code / weights / license: available / available / unspecified

**概要（日本語）**

位置・角度・見かけの大きさの累積変化のみをRGB軌道から学習し、現在と目標の変化へ近い行動系列を選ぶ。

**主な貢献**

特定の幾何計画クラスで全未来状態と同じ順位を得る条件を示す。v2は予測2〜6スカラーと閉ループ修正で4 sim課題平均97.81±0.29%（旧90.61%）、10%データ95.69%。Table2 LeWM再現83.72→変化学習89.83→変化計画90.72→feedback97.81%。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 著者がコード公開予定と明記。案内のGitHubは取得できず、公開実装とは扱わない。 2026-12-30再確認: v2（2026-12-29）の正式書誌・版履歴・要旨確認。 上記は旧版確認の記録。現在は以下の公開状態を確認。 v2本文Table1–3確認、初回計画919.4→232.5ms（LeWM比較、encoder事前学習を更新数から除外）。Git公開ツリーにtrain/evaluate/変更予測・計画実装あり。ルートの自作実装ライセンス記載なし、同梱LeWMのMITは別。 公式project到達確認。 重み: https://huggingface.co/1e12Leon/ChangeJEPA（Apache-2.0表記、24予測器・encoderの.ptのファイル一覧を独立確認）。

### How World Models Misjudge Actions: A Case Study of LeWM

- ID: `WAM-0351`
- Published: 2026-12-20
- Authors: Yingjie Lei
- Venue: ICLR 2027 (accepted; arXiv)
- Links: [Paper](https://arxiv.org/abs/2612.32755) · [PDF](https://arxiv.org/pdf/2612.32755)
- Tags: LeWM, action-sensitivity, CEM, counterfactual
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

LeWMの候補行動評価を実行結果と対照し、入力の観測欠落、行動符号化、スコア、エリート平均の不一致を個別介入で調べる。

**主な貢献**

Cubeのランク10行動射影、TwoRoomの実行時クリップ、Reacher速度欠落、PushTスコアの交差項を特定。推論時3変更は50ステップ成功を改善、試した学習・構造変更の確実な改善は未確認。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 公開HTMLを取得し、要旨と関連手法・評価記述を照合。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 本文結論でCEM以外未検証、DINO-WM/JEPA-WMはスコア不一致のみ確認した点を区別。

### JEPath: a world model for first-person navigation

- ID: `WAM-0330`
- Published: 2026-12-17
- Authors: Lounes Meddahi; Elias Ramzi; Yuan Yin; Olivier Sigaud; Nicolas Thome
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29746) · [PDF](https://arxiv.org/pdf/2612.29746) · [Code](https://github.com/LounesMD/JEPath)
- Tags: JEPA, egocentric-navigation, ego-motion, partial-observability
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / available / non-open-source

**概要（日本語）**

一人称映像と入力行動から将来の視覚特徴と自己移動を予測するナビゲーション用モデル。

**主な貢献**

見た目が似た別地点を区別するため、絶対座標ではなく予測した相対移動を積分し、目標までの距離で候補経路を評価。PADoom、DMLab、ProcTHORはいずれも仮想評価。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公開実装の主要部MITだが、CEM/計画コストの一部はCC BY-NC 4.0に従うとREADMEが明記。配布全体をOSIライセンスとは扱わない。GitHub Releases v1.0にJEPathの .ptを確認: https://github.com/LounesMD/JEPath/releases/tag/v1.0 （重み条件未確認）。

### Post-training World Models for Control

- ID: `WAM-0327`
- Published: 2026-12-17
- Authors: Francesco Capuano; Tanish Baranwal; James Harvey; Alex Goldie; Uljad Berdica; Lucas Maes; Bidipta Sarkar; Mattie Fellows; Ingmar Posner; Joao F Henriques; Jakob N Foerster
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29520) · [PDF](https://arxiv.org/pdf/2612.29520)
- Tags: JEPA, post-training, zeroth-order-optimization
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

オフラインデータで学習したJEPAの潜在力学を、下流の計画成功を目標として追加調整する。

**主な貢献**

予測精度を改善する設計と、計画器での成功を直接最適化する設計を分けた。4シミュレーション環境で平均67→88%、計画予算を30分の1にした条件で28→55%と報告。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning

- ID: `WAM-0324`
- Published: 2026-12-17
- Authors: Yiwei Lyu; Stefano Ambrogio; Ziyun Li; Anxhelo Diko; Honglak Lee; Todd C. Hollon; Chiao Liu; Barbara De Salvo; Jieyu Lin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29441) · [PDF](https://arxiv.org/pdf/2612.29441)
- Tags: MEO-WM, multi-view, V-JEPA-AC, dynamic-view-weighting, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

複数カメラの未来特徴を共同予測し、その潜在誤差で目標画像への行動を選ぶ。視点ごとの寄与を動的に変えて、回り込む経路も計画する。

**主な貢献**

予測器のFLOPsを素朴な3視点V-JEPA-AC拡張の約6分の1に抑える。シミュレーションと実機で評価し、動的視点重み付けでは明示的な中間目標を与えずにU字型経路を扱う。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–5、表1–3。計算削減は予測器部分に限り、システム全体の6倍高速を意味しない。本文の外部評価リポジトリは本手法の公開実装と区別。公式実装、重み、実装ライセンスは未確認。

### SpikeWAM: Spiking World-Action Model for Efficient Closed-Loop Planning

- ID: `WAM-0319`
- Published: 2026-12-17
- Authors: Zinan Liu; Zhaolin Men; Chengbo Yan; Qiutian Li; Yawei Li; Cheston Tan; Lin Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28804) · [PDF](https://arxiv.org/pdf/2612.28804) · [Project](https://empactlab.github.io/SpikeWAM/)
- Tags: SpikeWAM, spiking-network, goal-conditioned, latent-rollout, modeled-energy
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

スパイキング逆モデルで行動列を提案し、再帰型の順モデルで各候補を潜在ロールアウトする。視覚エンコーダは観測間の変化を増分処理する。

**主な貢献**

候補を作り直す代わりに、未実行部分を固定予算の発火ベース探索で調整する。LeWMの4シミュレーション課題で95.8〜100%、想像遷移43.9分の1を報告。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–5、図1。581倍の省エネルギーは推計で、実ロボットやニューロモルフィック機器での実測ではない。公式リンクのGitHubはプロジェクトサイト用ファイルのみ確認し、学習・推論コード、重み、実装ライセンスは未確認。

### CoWM: Budget-Adaptive Latent Planning with Action-Coherent World Model

- ID: `WAM-0316`
- Published: 2026-12-17
- Authors: Xin Wen; Jiahua Ma; Wangxin Liu; Ruimao Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28519) · [PDF](https://arxiv.org/pdf/2612.28519)
- Tags: CoWM, budget-adaptive, JEPA, flow-matching, parallel-proposals
- Model size: 10.65M reported model
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同一DiT内で行動候補生成と、その行動を条件とする未来潜在予測を学ぶ。端末の計算予算に応じて直接出力、候補選択、勾配改善の三段階を使い分ける。

**主な貢献**

学習し直さず推論の計算量を調整。標準ベンチマークの候補選択で平均98.25%を報告し、4計算機でLeFlow比2.87〜9.23倍の意思決定速度。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–4。速度は著者の視覚制御ベンチマークの意思決定遅延で、実ロボットのエンドツーエンド周期ではない。コード・重み・実装ライセンスは未確認。

### Multiple Shooting for Gradient-Based Planning with World Models

- ID: `WAM-0312`
- Published: 2026-12-17
- Authors: Oumayma Bounou; Yann LeCun
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.27954) · [PDF](https://arxiv.org/pdf/2612.27954)
- Tags: PALM, multiple-shooting, augmented-Lagrangian, latent-planning, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

学習済み潜在世界モデルで、行動だけでなく中間潜在状態も変数にする軌道最適化。拡張ラグランジュ法で予測ダイナミクスとの整合を回復させる。

**主な貢献**

長いWall横断では82%、他の勾配ベース比較は最大31%。CEMは最終成功率で上回る場合があり、PushTでは各手法が近い。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–4、表1。最適化手法の基礎研究で、実機成功や無条件の高速化ではない。専用実装・重み・実装ライセンスは未確認。

### Sampling-based Model Predictive Control over Latent World Models for Interaction-Aware Planning

- ID: `WAM-0306`
- Published: 2026-12-16
- Authors: Andrei-Carlo Papuc; Diego Martinez-Baselga; Javier Alonso-Mora
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26579) · [PDF](https://arxiv.org/pdf/2612.26579)
- Tags: WM-MPPI, model-predictive-control, latent-dynamics, mobile-manipulation, contact
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

移動マニピュレータと箱の観測状態・行動履歴から潜在ダイナミクスを学び、予測した物理状態でサンプル型MPCのコストを評価する。到達の学習ログには偶発的な箱との接触が含まれる。

**主な貢献**

世界モデルを再学習せず、計画時の目標コストだけで到達・台車の離隔・箱押しを切り替えた。シミュレーションの各タスク100共通seedでIQLとTD3+BCを比較。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿・書誌と本文を確認。§V/図3を確認。入力は計測された機体構成・物体姿勢であり、RGBのみや実機は検証していない。公式実装・重み・実装ライセンス未確認。

### LARO: Look-Ahead and Roll-Out with a Dual-Mode World-Action Model for Visual Navigation

- ID: `WAM-0302`
- Published: 2026-12-16
- Authors: Zonghui Hua; Hao Su; Yuehao Huang; Jingke Wang; Xiaoman Wang; Yong Liu; Jiajun Lv
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26008) · [PDF](https://arxiv.org/pdf/2612.26008) · [Project](https://laronav.github.io/)
- Tags: LARO, image-goal-navigation, latent-rollout, inverse-dynamics, quadruped, Jetson
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

単一の潜在世界モデルを画像ゴールから候補軌道を作る段階と、ゴールを入力せず各候補の結果を予測する段階で使い分ける。予測結果はゴール画像と特徴空間で比較する。

**主な貢献**

画像を再生成せず候補をまとめて前方評価。実機四足の6シナリオ各10試行で52/60成功、NoMaD 41/60、GNM 19/60。同一低レベル制御で比較。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿・書誌と本文を確認。本文の四足閉ループ評価（Table IV）と公式ページを確認。10 HzはJetson Orin NX Super・TensorRT FP16でのデプロイ報告。公式コードはComing soon表示、重み・実装ライセンス未確認。

### CoFa-Plan: Compact Factorized World Models for Generative Visual Planning

- ID: `WAM-0295`
- Published: 2026-12-15
- Authors: Yilun Wu; Yunjian Zhang; Aobo Li; Mu-Jiang-Shan Wang; Mikael Gidlund; Hong-Yu An
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24422) · [PDF](https://arxiv.org/pdf/2612.24422)
- Tags: CoFa-Plan, factorized-state, correction-writeback, visual-planning
- Model size: 約6.6M（compact）
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

配置・関係・動力学を分けた世界状態を補正し、その補正を次の再帰状態に保持する視覚目標ベースの計画器。

**主な貢献**

各動作チャンクを直前チャンクの予測到達状態から復号。共有Reacher経路の比較で選択候補の成功70%から96%。約6.6Mはコンパクト構成で、Large設定の遅延とは別。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Drift-JEPA: Drift-Aware Joint-Embedding Predictive World Models for Long-Horizon Visual Planning

- ID: `WAM-0291`
- Published: 2026-12-14
- Authors: Menghao Yin; Jiaju Yin; Ke Zhang; Kangye Ji; Zhenhui Zhang; Taoguang Dai; Xiyue Dong; Renjing Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.22331) · [PDF](https://arxiv.org/pdf/2612.22331)
- Tags: Drift-JEPA, latent-rollout, recovery-training
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

長期ロールアウトで予測が自らのずれを次の入力にする問題を扱う。モデル固有のずれの蓄積例とリスク推定を用い、ずれた表現からの予測も学習する。

**主な貢献**

プランナーを変えず実行時モジュールも追加せず、自己条件付けの誤差を訓練側で取り込む。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Don't Shoot from One End: A Preplay Planner for Frozen JEPA World Models

- ID: `WAM-0284`
- Published: 2026-12-14
- Authors: Zihan Jin; Shawn Li; Yuehan Qin; Defu Cao; Yue Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.21260) · [PDF](https://arxiv.org/pdf/2612.21260)
- Tags: Preplay, JEPA, reachability, detour
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結JEPAの潜在空間で現在状態とゴールの両方を固定し、訓練軌跡をつないだ遷移グラフ上で迂回経路を探す。

**主な貢献**

逆動力学が提案した行動を凍結モデルで検証し、潜在距離の近さと実行可能な遷移を分ける。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Imagine Beyond, Plan the Next: Future-Context Planning with Latent World Models

- ID: `WAM-0278`
- Published: 2026-12-11
- Authors: Zichen Ai; Shaobo Yang; Yuhao Sun; Hongtong Li; Ziyang Ma; Jiatong Du; Shixian Wang; Bin Fang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18243) · [PDF](https://arxiv.org/pdf/2612.18243)
- Tags: FCP, latent-world-model, receding-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

少数の遠い未来の潜在状態を先に予測し、その文脈で直近のサブゴールを生成する。凍結世界モデルで局所軌道を評価し、実行後の観測で再計画する。

**主な貢献**

遠い未来を一気に行動へ展開せず、疎な未来文脈と局所的に実行可能な目標を別々に解く。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 論文の実装リンクは404、重みリンクは認証が必要で公開可否未確認。

### When Good Plans Rank Low: A Geometry-Guided Planner for Visual World Models

- ID: `WAM-0272`
- Published: 2026-12-10
- Authors: Dongquan Zheng; Haowen Shi; Tengfei Shao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16738) · [PDF](https://arxiv.org/pdf/2612.16738)
- Tags: visual-world-model, geometry, candidate-ranking, receding-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚世界モデルが障害物を越える候補と越えない候補を表現上は区別していても、既存の評価関数が失敗候補を優先する場合を分析する。

**主な貢献**

同じ候補行動を再生して予測と順位付けを分離。凍結モデルの位置に敏感な部分空間と見えている開口部を利用し、短区間ずつ再計画する。

**確認記録**

- Checked: 2026-12-12 · Review: verified
- arXiv v1書誌・初稿日を確認。要旨・結果の比較構成を確認。1,152の対試行・9タスク×モデル条件はナビゲーションのシミュレーションで、操作や実機への一般化は未確認。

### ExFlow: Learning Executable Control Plans through Rollout-Grounded Training across Diverse World Models

- ID: `WAM-0262`
- Published: 2026-12-10
- Authors: Jiaxiang Zhou; HaoRan Wang; Qiyuan Zhang; Xiao Liu; Yiqun Zhou; Fanqi Kong; Dehai Zhao; Ruoxiang Li; Ziming Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16079) · [PDF](https://arxiv.org/pdf/2612.16079)
- Tags: ExFlow, rollout-grounding, LeWM, flow-matching
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結した行動条件付き世界モデルの上で、実行可能な行動列の圧縮表現と、目標に沿う候補列を出す生成器を段階的に学ぶ。

**主な貢献**

候補を再帰ロールアウトで評価し、低い予算でも実行可能性と目標到達の両方を反映して提案を学習する。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–4確認。LeWMの5シミュレーション課題で平均成功98.37%。報告の高速化はバッチ償却済みオンライン推論時間で、実機応答時間ではない。

### Short Hops, Long Plans: Training-Free Long-Horizon Planning with JEPA World Models

- ID: `WAM-0239`
- Published: 2026-12-07
- Authors: Oved, Tal; Wolf, Lior
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.11606) · [PDF](https://arxiv.org/pdf/2612.11606) · [Code](https://github.com/TalOved1/Short_Hops_WM)
- Tags: JEPA, graph-search, long-horizon, short-horizon-MPC
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

長期目標への計画をオフライン軌道のグラフ探索に任せ、JEPAは選んだ中間点への短い動作区間だけを計画する。

**主な貢献**

短い探索では目標へ進みにくく、長い予測では誤差の悪用が起きることを分けて検証。HamJEPAのPushT・75ステップ設定で対照15%から63%（対応する200エピソード、3シード）。LeWMとSub-JEPAへの適用も報告。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公開実装はMIT（https://github.com/TalOved1/Short\_Hops\_WM/blob/main/LICENSE）。 実行可能な学習済み重みは未確認。

### Zero-Shot Control from Latent World Models via Compiled Transition Memory

- ID: `WAM-0242`
- Published: 2026-12-06
- Authors: Zhao, Yong; Sun, Wen; He, Jianhua; Dai, Yueyue; Wang, Qubeijian
- Venue: arXiv（著者記載：AAAI-27 Main Track採択）
- Links: [Paper](https://arxiv.org/abs/2612.09657) · [PDF](https://arxiv.org/pdf/2612.09657) · [Code](https://github.com/fndrkanlayte/jepa_cts)
- Tags: JEPA, empirical-MDP, offline-transitions, reachability
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

近い潜在状態をまとめ、データで実際に観測された行動付き遷移だけを辺とするグラフを事前に作る。新しい報酬ごとにこのグラフ上で価値反復する。

**主な貢献**

潜在空間で近いことと到達できることを分離。長期の潜在ロールアウトを省く一方で、到達可能性はオフラインデータでカバーされた範囲に制約される。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公式リポジトリに実装ファイルあり。実装ライセンスは確認できず、再配布可能とはみなさない。 実行可能な学習済み重みは未確認。

### World Model Predictive Safety Filtering

- ID: `WAM-0237`
- Published: 2026-12-04
- Authors: Bland, Madison; Lin, Albert; Bruno, Joseph; Bansal, Somil; Fisac, Jaime
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06735) · [PDF](https://arxiv.org/pdf/2612.06735)
- Tags: WMPSF, predictive-safety-filter, fallback, action-conditioned-rollout
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動条件付き世界モデルで提案行動後の展開を予測し、下流の危険を見積もって介入する。平面車両のシミュレーションと、瓶を廃棄するマニピュレータで評価した。

**主な貢献**

候補行動に複数の退避動作をつないだ予測ロールアウトを比較する。予測映像を点検できるが、実験結果はモデル誤差がある実機全般の安全保証ではない。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。公開実装・専用重み・実装ライセンスは未確認。

### Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models

- ID: `WAM-0234`
- Published: 2026-12-04
- Authors: Li, Jing; Song, Ziying
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.07779) · [PDF](https://arxiv.org/pdf/2612.07779)
- Tags: CALI, JEPA, inverse-dynamics, distraction, plan-ranking
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

JEPA世界モデルで、制御できない視覚的妨害が行動候補の順位を変える問題を調べる。PushTとTwo-Roomで既知・未見の妨害を評価した。

**主な貢献**

異なる妨害を受けた観測の予測表現を合わせるだけでなく、潜在変化から行動を当てる学習時の逆動力学損失を併用する。状態の線形デコードと、計画に使うコストの品質を別に測る。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。公開実装・専用重み・実装ライセンスは未確認。

### Continual Imitation Learning in World Action Models: Understanding Forgetting Across Modules

- ID: `WAM-0222`
- Published: 2026-12-03
- Authors: Tianqi Wang; Yang Chen; Jie Zhang; Li Shen; Dongjie Wang; Chuan Guo; Jingcai Guo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.04886) · [PDF](https://arxiv.org/pdf/2612.04886)
- Tags: WISES, continual-imitation, catastrophic-forgetting, skill-selection
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

逐次模倣学習で世界・行動モデルのどの部品が以前のタスクを忘れるかを調べ、旧データを再生しない適応法を提案した。

**主な貢献**

共有世界モデルを凍結し、文脈理解と行動生成にタスク別の拡張を加える。指示と観測で候補を絞り、予測変化とスキル固有の動態の一致で再選択する。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXivのv1投稿履歴・要旨・HTML本文の§4–6を確認。論文固有の実装・重み・実装ライセンスは未確認。

### ShiftWM-Bench: Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts

- ID: `WAM-0208`
- Published: 2026-12-01
- Authors: Ye, Xu-Jing; Wang, Yuan-Gen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.01237) · [PDF](https://arxiv.org/pdf/2612.01237)
- Tags: dynamics-shift, latent-planning, LeWM, benchmark
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

操作・ナビゲーション4タスクでエピソード途中に力学条件が変わるベンチマーク。凍結LeWMを使い、候補探索の改善と変化後の回復を切り分ける。

**主な貢献**

予測残差から応答仮説の分布を推定し、計画候補の配分と順位付けを変更する。接触摩擦の近似では悪化する条件も報告した。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### Reciprocal World Models: Mutual Refinement of Planning and Imagination

- ID: `WAM-0199`
- Published: 2026-11-30
- Authors: Yifei Dong; Fengyi Wu; Yetong Sha; Lingdong Kong; Wei Chow; Qi Dai; Jiachen Li; Karen Leung; Zhi-Qi Cheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.41827) · [PDF](https://arxiv.org/pdf/2611.41827) · [Code](https://github.com/F1y1113/RecWM)
- Tags: discrete-diffusion, reciprocal-decoding, egocentric-navigation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

推論・行動・将来観測をマスク付き離散拡散で生成し、想像中の観測に照らして行動決定を見直す。評価範囲はゲームと一人称ナビゲーション。

**主な貢献**

同じロールアウト段階で行動と観測の整合性を双方から再評価し、根拠の弱いトークンだけマスクし直す。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML手法と公式GitHubの学習・評価コードを確認。リポジトリ全体のライセンスは未確認。READMEの公開ベース重みはRecWM学習済み重みと区別。

### SAVE-WAM: Speculative Action Verification with Environment Feedback for Asynchronous World-Action Models

- ID: `WAM-0195`
- Published: 2026-11-26
- Authors: Ruiqi Xie; Tianchen Zhao; Yiran Shi; Feng Gao; Chao Yu; Qingmin Liao; Yu Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.36361) · [PDF](https://arxiv.org/pdf/2611.36361)
- Tags: SAVE-WAM, asynchronous-control, speculative-verification, replanning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

非同期に生成した行動を暫定案とみなし、実行途中の新しい観測で同期軌道との差を判定し、必要時に再計画する。シミュレーションと実機で評価した。

**主な貢献**

生成済みのチャンクに学習不要の事後検証を加え、推論と実行の重複を残しながら古い観測に由来するずれを抑える。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 確認した論文・公式案内の範囲で実装・重み・実装ライセンス未確認。

### CARE-WM: Same-Horizon Self-Conditioning with Constraint-Adaptive Regularization for Latent World Models

- ID: `WAM-0183`
- Published: 2026-11-25
- Authors: Yuchen Lin; Kai Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34054) · [PDF](https://arxiv.org/pdf/2611.34054)
- Tags: CARE-WM, LeWM, self-conditioning, SIGReg, latent-planning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

LeWMの構造とユークリッド距離に基づくプランナを保ち、予測潜在を再入力する学習と潜在の正則化強度を調整する仕組みを導入する。

**主な貢献**

同じ予測ホライズン内で自己予測への露出を増やし、SIGRegの強さを制約に沿って調整する。著者のシミュレーション5課題でLeWMより平均成功が高く、比較したLeWM系の学習予算は50エポック。

**確認記録**

- Checked: 2026-11-28 · Review: verified
- arXiv v1 §§4–5・Table 1。公式本文記載 https://github.com/KaidRommel/CARE-WM は確認時に公開アクセス404。実装・重み・ライセンスの公開実体は未確認。

### WhatIf: Counterfactual World Models over Action-Grounded Causal Graphs for Robotic Manipulation

- ID: `WAM-0182`
- Published: 2026-11-25
- Authors: Xu Yang; Kailai Sun; Qianchuan Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33745) · [PDF](https://arxiv.org/pdf/2611.33745)
- Tags: WhatIf, counterfactual-planning, causal-graph, paired-rollouts, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

物体と接触・制約を因子グラフで表現し、観測から推定した物理状態を共有したまま別の行動を仮想実行する世界モデルを提案する。

**主な貢献**

現行案と候補案を同一の潜在状況で比較し、性能差と悪化確率で候補を選ぶ理論枠組み。本文§4は実験設計で、比較成績や実機検証は提示されていない。

**確認記録**

- Checked: 2026-11-28 · Review: verified
- arXiv v1 §§3–4。介入動力学の同定には仮定がある。実装・重み・実装ライセンス未確認。理論・設計の支援的研究として登録。

### Co-World Model for Human-Video-to-Robot Transfer via Co-Constructed Shared Latent Dynamics

- ID: `WAM-0179`
- Published: 2026-11-25
- Authors: Xuetao Li; Xuan Jiang; Chen Liu; Zhongrui Rao; Yu Ling; Hui Wang; Sheng Liu; Miao Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34302) · [PDF](https://arxiv.org/pdf/2611.34302)
- Tags: CoWM, human-video, shared-dynamics, effect-alignment
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同期していない人・ロボットの対応デモから共通の物体関係と身体固有の特徴を学び、人のデモをロボットに移す。

**主な貢献**

身体の軌道でなく物体に対する予測効果で潜在行動を対応付け、デモの進行と実行可能な行動の範囲を逐次計画に組み込む。

**確認記録**

- Checked: 2026-11-27 · Review: verified
- arXiv書誌・公式PDFリンク・HTML §3–4。学習時は対応デモを使用。シミュレーションと実機2種類で評価。

### μMPC: Microsecond-Scale Nonlinear and World Model Control from Edge to GPU via Koopman-Linearized Precompilation

- ID: `WAM-0171`
- Published: 2026-11-25
- Authors: Nath, Devesh; Chou, Glen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34597) · [PDF](https://arxiv.org/pdf/2611.34597) · [Code](https://github.com/trustworthyrobotics/microMPC) · [Project](https://www.deveshnath.com/projects/micrompc/)
- Tags: Koopman, MPC, edge-control, quadratic-programming
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

学習したKoopman近似を使い、モデル予測制御のオンライン計算を小さな二次計画へ変換する。

**主な貢献**

持ち上げ状態の軌跡を事前計算した入力出力写像で消去し、最適化の変数を行動列だけにする。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 要旨・手法。デスクトップCPUの最短23 μs、Crazyflie上24 msは条件が異なるソルバー計測で、一般タスクの制御ループ遅延ではない。公式solver・LICENSE確認。 実装ライセンス: MIT (https://github.com/trustworthyrobotics/microMPC/blob/HEAD/LICENSE)。

### Long-Horizon Planning with Latent World Models via Graph Anchors

- ID: `WAM-0170`
- Published: 2026-11-25
- Authors: Sakib, Syed Nazmus; Chowdhury, Abdul Monaf; Li, Peizhen; Haque, Nafiul; Chakma, Chandak; Hasan, Md Mehedi; Cao, Zehong; Arman, Shifat E.
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34509) · [PDF](https://arxiv.org/pdf/2611.34509) · [Code](https://github.com/syed-nazmus-sakib/graph-anchors) · [Project](https://syed-nazmus-sakib.github.io/graph-anchors/)
- Tags: Graph-Anchors, latent-planning, LeWM, subgoals
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

潜在空間のゴール距離が長距離で進展方向を示さない場合や、接触時に物体の移動を適切に評価しない場合を調べる。

**主な貢献**

学習軌跡から疎なグラフを作り、記録された経路上の近い節点を順に目標とする。凍結世界モデルは再学習しない。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 要旨・実験。PointMazeとPush-Tは著者の遠距離目標設定。公式リポジトリのplannerとLICENSEを確認。既存LeWMチェックポイントを用いる方式で本手法固有の重みは未確認。 実装ライセンス: MIT (https://github.com/syed-nazmus-sakib/graph-anchors/blob/HEAD/LICENSE)。

### DexLatentWorld: 3D Cross-Embodiment Latent Action World Models for Zero-Shot Robotic Manipulation

- ID: `WAM-0184`
- Published: 2026-11-23
- Authors: Vinay Udit Mohan; Xuchuan Huang; Rolandos Alexandros Potamias
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.30907) · [PDF](https://arxiv.org/pdf/2611.30907) · [Code](https://github.com/VinayMohan0409/DexLatentWorld) · [Project](https://vinaymohan0409.github.io/DexLatentWorld/)
- Tags: latent-action, point-cloud, cross-embodiment, MPC
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unavailable / unknown

**概要（日本語）**

人の操作実演を複数の手形状へリターゲットして得た点群から、連続潜在行動で条件付けた3Dダイナミクスを学ぶ。

**主な貢献**

異なる身体の動きを対照学習で対応付け、粒子ベースの予測と潜在行動空間でのMPCを接続する。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §3.2–3.4 を確認。公式repoのsrcとscriptsを確認。READMEでは学習済みチェックポイントは別途公開予定。依存部分の個別ライセンスは実装全体に適用しない。

### Quantization for Action, Execution for Deployment: Joint Precision and Execution Selection for World Action Models

- ID: `WAM-0167`
- Published: 2026-11-23
- Authors: Tianqi Li; Xin He; Xue Geng; Le Zhang; Ming-Ming Cheng; Yun Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.30195) · [PDF](https://arxiv.org/pdf/2611.30195)
- Tags: PTQ4WAM, mixed-precision, post-training-quantization, deployment, LeWM
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

計画や行動生成を担うWAMに対し、タスク性能を維持しながらメモリと実行予算に合わせて学習後に展開構成を選ぶ。

**主な貢献**

精度配置と実行経路を共同選択する。4モデル系統・15負荷でタスク得点中央値はFP32比99.2%、固定GPUリプレイの中央値で2.36倍、ピーク割当メモリ71.5%減。

**確認記録**

- Checked: 2026-11-25 · Review: verified
- arXiv書誌・HTML §§3–4と比較条件を確認。FP32とのリプレイ比較で、実ロボットのエンドツーエンド速度ではない。論文時点ではコード公開予定、現物未確認。

### SOAR: Training-Free Rank-Consistent Rollout Compression for Latent World Model Planning

- ID: `WAM-0161`
- Published: 2026-11-20
- Authors: Anqi Li; Kai Liu; Linghe Kong; Yulun Zhang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.27639) · [PDF](https://arxiv.org/pdf/2611.27639) · [Project](https://github.com/starrywiki/SOAR)
- Tags: SOAR, latent-world-model, rollout-compression, candidate-ranking, training-free
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

サンプリング型計画の候補順位をほぼ維持する最小トークン予算を、決定ごとに少数候補から選ぶ。観測を読む最初のステップは圧縮せず、コンテキストをキャッシュする。

**主な貢献**

追加学習なしで凍結済み世界モデルのロールアウトを短縮。ナビゲーション・操作の7タスクで、著者は非圧縮並みの成功率で2.3倍、成功率の98%を保って2.5倍の高速化を報告。

**確認記録**

- Checked: 2026-11-24 · Review: verified
- arXiv v1、公式GitHubのルート一覧・README確認。説明と画像のみでコードは公開予定。現リポジトリのMIT表記は未公開実装のライセンスを確認する証拠ではない。第三者の基盤重みとは別。

### Seeing Through the Illusion: Test-Time Scaling for World Action Models

- ID: `WAM-0149`
- Published: 2026-11-02
- Authors: Cheikh Ahmed; Mahdi Mostajabdaveh; Milad Yazdani; Zirui Zhou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.03585)
- Tags: WISE, test-time-scaling, rollout-selection, inverse-dynamics
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

WISEは凍結したworld-action modelから複数の行動・未来予測を標本化し、行動の妥当性と時間的一貫性、逆動力学との整合、指示に対する進捗を評価して実行候補を選ぶ。

**主な貢献**

4候補の条件でRoboLabのCosmos 3 Edgeは6.0%から24.0%、LIBEROのDreamZeroは75.1%から78.3%の成功率を報告。追加推論費用が必要で、RoboLabは各方式50episodeのため小差の解釈に限界がある。

**確認記録**

- Checked: 2026-11-16 · Review: verified
- 2026-11-02〜2026-11-15の14日間を対象とする選択増分調査。VLA/native policy、WAM/test-time selection、agent/belief-space planning、hybrid/world-model-agentの分野別検索。網羅調査ではなく、前回2026-10-23以降の全期間を補完したものではない。本文取得前に既存410件とrevisionなしarXiv/DOI・NFKC/Greek正規化・類似タイトルを既存checkerで照合し候補一致なし。arXiv初稿11月2日、v1のみ。https://arxiv.org/html/2611.03585v1 の方式・結論・limitationsを確認。arXiv commentsはCoRL 2026 G2A workshop採択と記載。公式実装・重み・実装ライセンスの提供根拠を確認できず各unknown。PDF実体は未取得。

### Plausible Future, Wrong Choice: Steering World-Action Models toward Intended Future

- ID: `WAM-0136`
- Published: 2026-10-20
- Authors: Zhuohao Li; Jiawei He; Yuxuan Yan; Lang Zhou; Yinghao Li; Yanrui Li; Tianyu Zhang; Yi-Yang Song; Xirui Wu; Yi-Lin Wei; Fating Hong; Qing Zhang; Zhilin Zhao; Jingdong Wang; Wei-Shi Zheng
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.28431) · [Project](https://isee-laboratory.github.io/TaskWAM/)
- Tags: TaskWAM, stage-confusion, structured-task-state, mode-codebook, causal-state-tokens, residual-steering, StageBench
- Model size: FastWAM/Wan2.2-TI2V-5B or Cosmos Policy backbone; total unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

局所的に妥当な未来でも別task/段階へ逸れるstage confusionを扱うTaskWAM。指示の順序・時機・反復をMode Tokensに、実行済みactionと観測変化の因果履歴をState Tokensに整理する。

**主な貢献**

構造化task状態をattention/AdaLNと残差予測へ注入し、worldとaction生成を意図した次段階へ誘導。8task familyのStageBenchを整備し、FastWAM平均成功40.9%→69.4%を報告する。

**確認記録**

- Checked: 2026-10-21 · Review: verified
- 初稿・題名・著者・版履歴をarXiv absで確認（v1=2026-10-20、改訂なし）。https://arxiv.org/html/2610.28431v1 の§3/4/5、Appendix A/Bと公式projectを選読。ModeはT5指示にgroundし、Stateはaction/観測潜在/差分を集約するため、外部agent plannerとの接続ではない。StageBenchは重なる多段階軌道を意図的に構成した評価。4身体の実機評価は各task100–150実演で適応し、各variant10–20試行であり未学習身体へのzero-shot保証ではない。project/題名検索で公式公開実装・重み・LICENSEは確認できず各unknown。補足のimplementation記載だけで公開codeとは判定しない。PDF未取得。 2026-10-08〜21の選択増分調査（基礎文献は分類補完の例外）。独立した実行・数値再現なし。

### Vector-Quantized World Model: Latent Feedback Motion Planning for Robot Manipulation

- ID: `WAM-0134`
- Published: 2026-10-19 · Updated: 2026-10-20
- Authors: Xuezhou Xu; Chung-Pang Wang; Zhenzhen Li; Benjamin Riviere
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.25600) · [PDF](https://arxiv.org/pdf/2610.25600)
- Tags: vector-quantization, latent-planning, feedback-control, controller-reachability, Tower-of-Hanoi, offline-play
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

潜在世界モデル内のcontroller rolloutから初到達時間を推定し、低レベル制御で到達可能な状態を離散codebookへまとめる。離散遷移上の幅優先探索で長期経路を求め、連続視覚feedback controllerで順に実行する。

**主な貢献**

Euclidean距離でなくcontroller依存の到達時間で計画抽象を構成。実機4枚Tower of Hanoiは短いplayから15手解へ合成し、non-expert設定でtask progress100%を報告。実験はepisodeごと1回の計画で、頻繁な再計画の効果は未検証。

**確認記録**

- Checked: 2026-10-23 · Review: needs-review
- arXiv v1初稿日・全著者、HTML §IV/§V-B/§VIと公開PDFを確認: https://arxiv.org/html/2610.25600v1 。本文は実機指標をtask progressと記すため、要旨の100% success rateをそのまま完全成功率として拡張しない。実機は6初期目標組×各3試行。公式code/project/weightsへのリンクはarXiv・HTMLで見つからず、タイトル+著者+codeの公開検索でも公式提供先を確認できないため各statusはunknown。未公開と断定しない。 2026-10-23増分確認: 本文前のcanonical arXiv/DOI照合でWAM-0134と一致。canonical absとv1/v2 absで初稿2026-10-19 00:06:44 UTC・v2改訂2026-10-20 20:08:37 UTC、題名・全著者の同一性を確認。https://arxiv.org/html/2610.25600v1 と https://arxiv.org/html/2610.25600v2 のarticleテキスト差分と§IV/§V–VIを選読。v2は要旨のsimulation改善幅の下限を13.3→8.0ポイントへ修正し、V-JEPA 2-AC\*の94±6% task progressがH1の値であることと、各disk移動の6段階subgoalを明確化。新手法・追加実験結果とは確認していない。数式/表のMathML alttext 200要素は両版で一致するが図の変更は未検査。canonical/v2 abs要旨は依然13.3–85.3ポイントでv2 HTMLの8.0–85.3と不一致のためneeds-review。既存の保守的summary/contributionは維持。今回PDF本体未取得、code/weights/licenseの新たな公開を示す専用リンクもabs/HTMLに確認できずunknownを維持（外部release先の網羅的再調査ではない）。

### SkipWorld: Latent Skip Planning with Distilled World Models for Efficient Visual Navigation

- ID: `WAM-0122`
- Published: 2026-10-13
- Authors: Yifei Yang; Zehua Fan; Zike Yan; Zhongyu Li; Yan Wang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18135) · [PDF](https://arxiv.org/pdf/2610.18135)
- Tags: visual-navigation, latent-world-model, knowledge-distillation, coarse-to-fine-planning, efficient-inference
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚ナビゲーションで候補行動列の将来状態を潜在空間で予測する。自己予測を次の入力に使う閉ループ学習、長い時間間隔を飛ばす生徒モデルへの蒸留、候補を粗選別して強い自己回帰モデルで再評価する二段階計画を組み合わせる。

**主な貢献**

Latent AutoRollで訓練と推論の履歴ずれを減らし、SkipDistillで教師の将来潜在状態を長いstrideで近似する。著者らのRECON・HuRoN・SCAND・TartanDrive評価では、NWM比で平均ATE 4.2%、RPE 2.7%減、計画時間62.4%減と報告。HuRoNは公開上の制約により低解像度subsetでの条件付き比較。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- https://arxiv.org/abs/2610.18135 v1 only, submitted 2026-10-13 UTC; https://arxiv.org/html/2610.18135v1 §§3-4/Table 1 verifies method, reported comparison, and low-resolution HuRoN protocol. ArXiv HTML supplies PDF href; PDF web parser errored. No official paper-specific code, checkpoints or implementation license verified in paper/abstract and exact-title searches; statuses unknown. Metrics are author-reported, not independently reproduced.

### CAG-WAM: Causal Action-Gain World Action Models for Robot Manipulation

- ID: `WAM-0128`
- Published: 2026-10-10
- Authors: Peizheng Guo; Cheng Zhang; Xingyu Zhang; Changwen Zheng; Wenwen Qiang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.14720) · [PDF](https://arxiv.org/pdf/2610.14720)
- Tags: CAG-WAM, causal-action-gain, paired-future-prediction, GRPO, action-revision
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

WAMの未来評価に混在する行動由来の変化と環境由来の変化を構造的因果モデルで分析する。同じ観測から行動条件付き未来と環境のみの未来を予測し、評価差をcausal action gainとしてGRPO学習と推論時の行動修正に利用する。

**主な貢献**

予測未来の総合評価だけに頼らず、環境の自然な変化に対して候補行動がもたらす改善量を対になった未来の差分で評価する。

**確認記録**

- Checked: 2026-10-18 · Review: verified
- 2026-10-05〜2026-10-18の選択増分調査。本文前にcanonical arXiv・正規化/近似題名を既存351件と照合し一致なし。arXiv DOI/version aliasも別論文として扱わない。arXiv一次資料で題名・全著者・初稿日2026-10-10・v1のみの履歴・要旨・PDFリンクを確認。本文 https://arxiv.org/html/2610.14720v1 を選択確認。HTMLと題名検索では公式実装・重み・project・実装ライセンスを確認できずunknown。論文公開ライセンスを実装ライセンスとは扱わない。独立した実行再現なし。

### CASTER: Formalizing Zero-Shot Manipulation from Synthetic Videos as Constrained Optimization

- ID: `WAM-0115`
- Published: 2026-10-08
- Authors: Yinlong Dai; Homanga Bharadhwaj; Dylan P. Losey
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12567) · [Code](https://github.com/VT-Collab/CASTER) · [Project](https://collab.me.vt.edu/CASTER/)
- Tags: synthetic-video-guidance, constrained-optimization, digital-twin, task-feature-alignment, frozen-video-generator, zero-shot, multi-video, open-loop, real-robot
- Model size: Frozen HunyuanVideo-1.5 480P-I2V generator; system total unspecified
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

生成した人間のtask動画から物体軌道を得て、意味整合と物理実行可能性を満たすrobot軌道探索の初期値にする。複数動画に共通するtask重要特徴を合わせ、RGB-Dから作るdigital twin内でcollision・関節制約を課した最適化を行う。

**主な貢献**

動画からrobot動作への変換を制約付き最適化として統一し、初期動画が意味的な局所修正域に入る条件を整理する。12実機taskの平均成功76.6%は最良baseline42.5%から+34.1 pointsで、動画をそのまま再生する方式ではない。

**確認記録**

- Checked: 2026-10-13 · Review: verified
- abs履歴v1=2026-10-08 18:00:55 UTC、改訂なし。HTML §§IV–VIIを選読: https://arxiv.org/html/2610.12567v1 。一般動画generatorを推論時に使うplanning研究で、robot-specific joint WAM学習ではない。各task20動画を生成しsemantic検証後7動画でCEMを初期化、CASTERとMimicは各task21実機軌道試行。open-loop実行で、sim-real物理差がkettle/handle taskの失敗要因。projectが指す公式repoのsrc/caster/pipeline.py (https://github.com/VT-Collab/CASTER/blob/main/src/caster/pipeline.py) とLICENSE全文MITをGitHub APIで確認: https://github.com/VT-Collab/CASTER/blob/main/LICENSE 。依存modelの提供と専用checkpointを区別しweights\_status unknown。PDF公式リンクのfetchはtool errorのためpdf\_url空欄。

### LiteNWM: Efficient Latent World Models for Onboard Visual Navigation in the Wild

- ID: `WAM-0100`
- Published: 2026-10-08 · Updated: 2026-12-21
- Authors: Linkai Liu; Yuntian Zhang; Zhenshan Bing; Chen Chen; Lingjuan Lyu; Shangguang Wang; Mengwei Xu; Dongqi Cai
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12368)
- Tags: latent-world-model, visual-navigation, candidate-ranking, shared-encoding, multi-horizon
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結ナビゲーション方策の候補軌道を、共有画像符号化と並列多時点の潜在未来予測で比較する世界モデル。RGB動画再構成を省き、学習した相対scorerで軌道を選択する。

**主な貢献**

候補ごとの画像rolloutを共有符号化と非自己回帰の未来潜在予測へ置き換える。RECON/SCAND/SACSoNと別proposerへの転移を評価。Go2の3scene各10試行ではSR83.3%、NoMaD43.3%。

**確認記録**

- Checked: 2026-12-22 · Review: needs-review
- v1初稿・著者・題名、HTML III/IV-E,F/Vを確認: https://arxiv.org/html/2610.12368v1 。実装・重み・LICENSEは本文リンクとLiteNWM検索で未確認。限界: image-goalの3scene/30試行、RTX5090上の速度、manipulation転移未検証。速度値に不整合: 要旨/IV-EはNWM-S16.86×/NWM-XL128.00×、結論は18.39×/132.02×。その比率は貢献欄から除外。追補はTable IVのtiming境界/比率訂正と専用release。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 要旨では従来の主要手法・評価を確認。改訂箇所の全差分は未確認。

### Reliability-Aware Future Conditioning for Temporally Robust Robot Manipulation

- ID: `WAM-0095`
- Published: 2026-10-08
- Authors: Mohammad Khoshnazar; Mohammad Dehghani Tezerjani; Zhiyuan Gao; Deyuan Qu; Max Gandyra; Yanxiang Zhan; Mehreen Naeem; Andrew Melnik; Jeroen Schafer; Qing Yang; Michael Beetz
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.11956) · [Project](https://future-condition.github.io/)
- Tags: future-video-conditioning, temporal-misalignment, reliability-gating, residual-rl, supporting-method
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

一度生成した未来動画の時刻ずれを制御側で扱うRAFC。静的fallbackと近傍phase候補を凍結BCに通し、信頼度gateと有界residualで行動を混合する。

**主な貢献**

8 CALVIN課題のoff-grid shift平均で生成未来51.8%→RAFC73.7%、同じ候補の均等平均66.7%より7.0pp高い。自然な時刻差のFranka3課題各20trialは16/60→34/60成功。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.11956 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.11956v1 。§III-D/IVと https://future-condition.github.io/ を選読。GPT-4oのgoal grounding、robot-free digital-twin rollout、CogVideoX/VideoPainter系生成はtask開始時1回で、LLMは閉ループ低レベル行動を生成しない。BCはResNet18+TransformerでVLAとはしない。候補{-2,0,+2}に対し6非zero global shiftを評価、平均はzeroを除外。windowed GenFuture81.3%→54.8%とclipped69.8%→34.2%を混ぜない。codeは今後公開の記載でunavailable、重み/実装licenseはunknown。 PDF未取得。

### PlanWAM: Planning-Shaped Future Representations for End-to-End Autonomous Driving

- ID: `WAM-0093`
- Published: 2026-10-08
- Authors: Jinchang Xu; Hongda Yu; Fengwei Dong; Wenhui Huang; Xi Wei; Yongzhi Liu; Sunan Zhang; Jirao Wang; Chen Lv; Bingbing Li; Guodong Yin; Weichao Zhuang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.11382)
- Tags: autonomous-driving, planning-shaped-latent, privileged-posterior, hindsight-distillation, supporting-foundation
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

自動運転の未来潜在表現を、画像再構成の忠実度ではなくtrajectory planning目的で形づくる。未来を見たtraining-only posteriorから、履歴だけを使うpriorへ蒸留する。

**主な貢献**

Temporal Register Pyramidの履歴圧縮とHindsight-to-Foresight Distillationで、計画に役立つ未来情報をtrajectory生成/選択へ渡す。NAVSIM open-loopとHUGSIM zero-shot閉ループsimulationで評価。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- v1初稿・著者・題名、HTML3節/4節を確認: https://arxiv.org/html/2610.11382v1 。posteriorは訓練のみでGT futureを使い、推論priorはhistoryのみ。評価は自動運転benchmarkで、実車安全性やmanipulationへの転移実証ではない（評価範囲からの留保）。本文リンクとPlanWAM検索で公式実装・独自重み・LICENSEを確認できず各unknown。追補はreleaseと実車/ロボット転移の検証。

### Predicted Futures Are Not Enough: Learning Executable Goals for Robot Manipulation

- ID: `WAM-0083`
- Published: 2026-10-07
- Authors: Tzu-Yu Chuang; Ching-Hsiang Chang; Yi-Hsiu Lee; Yi-Ting Chen; Min Sun; YuanFu Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09309) · [Code](https://github.com/Claire0730/executable-goals) · [Project](https://claire0730.github.io/executable-goals/)
- Tags: Entity-Level-Goal-Readout, 3D-trace-world-model, SE3-goal, prediction-to-execution, pose-feedback, reproducibility-caveat
- Model size: Planner 677.6M incl. frozen encoders; executor 0.8M
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

3D trace world modelの表現から、物体中心の回転予測と観測depthに基づく位置readoutでSE(3)の終端目標を明示的に学習する。episode開始時に固定した目標を小型Pose-Native Executorへ渡し、pose feedbackで20Hzの閉ループ操作を行う。

**主な貢献**

未来予測から制御用目標への学習interfaceを分離し、目標誤差・操作・位置摂動を評価。論文報告は5task平均79.69%とFranka転移。ただし公式公開記録は比較間のexecutor差、追加処理、simulation由来pose feedbackを開示しており、純粋なreadout効果としては未確定。

**確認記録**

- Checked: 2026-10-08 · Review: needs-review
- 初稿: https://arxiv.org/abs/2610.09309 。HTML §§III–VIを精読: https://arxiv.org/html/2610.09309v1 。実装Apache-2.0: https://github.com/Claire0730/executable-goals/blob/main/LICENSE 。公式model card https://huggingface.co/Claire0730/executable-goals は縮小planner/student/teacher配布とApache-2.0を説明するが、public tree/APIおよびraw/resolve SHA256SUMSはいずれもread toolで取得できず、実配布ファイル・manifest・重み条件は独立確認できないためweights\_status=unknown。公開repoのevidence/01\_checkpoint\_registry.csvは元private-runのpath/size/hashであり、0.30GB releaseplannerの提供確認には使わない。追跡: public HF file一覧またはrelease SHA256SUMSで縮小plannerとstudent/teacherのfilename・size・SHA256を確認し、配布先の重みlicenseを別途照合する。公式 https://github.com/Claire0730/executable-goals/blob/main/docs/KNOWN\_ISSUES.md items15–19 とREPRODUCTION.mdを確認: Table IIに3executor、PickCube goal診断と実行は別bank/SAM2処理、psi token、simulator correspondence、1.27秒記録未配布。論文のshared-executor/追跡loop記述との不一致。追跡: 同一executor・同一readout/bank・非privileged pose条件の対照結果または著者訂正を照合。固定終端目標は軌道/contact制約やgoal更新を扱えない。PDF未取得・URL未検証のためpdf\_url空欄。

### EpicWorldModel: Exploration-driven Planning with Latent World Models

- ID: `WAM-0107`
- Published: 2026-10-05
- Authors: Bowen Feng; Julian Ost; May Mei; Anirudha Majumdar; Felix Heide
- Venue: NeurIPS 2026 (author-reported)
- Links: [Paper](https://arxiv.org/abs/2610.05996)
- Tags: stochastic-jepa, flow-matching, partial-observability, uncertainty-exploration, image-goal-cem
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

部分観測下で複数の未来があり得る状況を、flow matchingによる確率的JEPAで表現する。潜在予測の分散を探索の手掛かりにし、画像目標への接近と未知領域の探索をCEM計画で両立する。

**主な貢献**

決定論的潜在世界モデルへの不確実性導入と探索付き計画を統合。Visual PointMaze GiantでFMの成功率86.0%に対しLeWMは64.5%。高次元のAntMazeでは同等程度で、利益は環境に依存する。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- arXiv履歴v1=2026-10-05、改訂なし、commentsにNeurIPS2026採択。HTML §§3,4.1–4.6,5を選択読解: https://arxiv.org/html/2610.05996v1 。OGBench Visual PointMaze/AntMaze/Scene、Car Racing、LabMaze、RoboCasa NavigateKitchenの部分観測simulationで評価。画像goalは展開時にない特権情報を含む場合があり、言語goal未対応。探索係数/NFEの最適値は環境依存、自動調整は今後。HTML/absリンクと題名限定検索で公式code/専用weights/実装licenseは確認できずunknown、不存在は断定しない。PDFは取得していない。

### H-JEPA: End-to-End Learning of Hierarchical World Models for Visual Planning

- ID: `WAM-0106`
- Published: 2026-10-05
- Authors: Wancong Zhang; Basile Terver; Michael Rabbat; Yann LeCun; Randall Balestriero
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06805) · [Code](https://github.com/kevinghst/H-JEPA) · [Project](https://h-jepa.com/)
- Tags: hierarchical-jepa, multi-timescale, latent-subgoals, inverse-dynamics, offline-droid
- Model size: unknown
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

時間幅と潜在空間が異なる行動条件付きJEPAを階層化し、上位の未来予測を下位のサブゴールとして使う世界モデル。報酬や画像再構成なしで学び、多様なDROID動画では逆ダイナミクス損失で動作情報の消失を抑える。

**主な貢献**

時間分解と抽象的な目標距離の効果を分けて検証。Visual AntMazeでは3階層が平坦LeWMの18.0%に対し73.3%の成功率を示し、少ない計画計算量で改善した。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- arXiv履歴v1=2026-10-05、改訂なし。HTML §§2,3,4.1–4.3,6を選択読解: https://arxiv.org/html/2610.06805v1 。FourRoomDistractors/Visual AntMaze/Push-T/OGBench Cubeで評価、DROIDは実機成功率でなくoffline open-loop Fréchet trajectory fidelity。Push-Tは3階層以上で利用可能clipが減り性能低下、全環境で選択的抽象化が生じるとはしない。実装MIT全文: https://github.com/kevinghst/H-JEPA/blob/main/LICENSE 。独立した重みmodel cardとファイル一覧確認: https://huggingface.co/jepa-world-models/h-jepa/tree/main ; 84simulation+9DROID checkpoints、cardの重みlicenseはMIT。物理ロボット閉ループ検証は今後。PDF/重み/dataは取得していない。

### Keeping JEPA World Models Plannable When Little of the Frame Moves

- ID: `WAM-0077`
- Published: 2026-10-02
- Authors: Florian Strohm; Patrick Wagner; Jannik Schwab; Marco Huber
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.03137) · [PDF](https://arxiv.org/pdf/2610.03137)
- Tags: SLIM, JEPA, latent-planning, inverse-dynamics, action-sensitivity, language-goals, simulation
- Model size: ~18M trainable; 5.5M ViT-Tiny encoder; ~167K training-only inverse-dynamics head
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

小さな複数物体を押す合成2DベンチマークSLIMで、画面の行動応答が弱いとLeWMの潜在表現が物体・操作主体を捨て、計画に失敗する状況を診断。連続する符号化潜在と予測潜在へ共有逆動力学損失を加え、行動に必要な情報を保持する。修復後の潜在へ言語目標を写す小型ヘッドも評価した。

**主な貢献**

訓練時だけ使う逆動力学ヘッドにより、同一plannerでSLIM成功率を0.003から0.348±0.016へ改善。PushTの学習時の2倍の計画horizonでは0.53から0.83へ改善した。対照実験はencoderへの勾配の重要性を示す。一方、very-hard tierは両モデル0%、未知語彙を含む段階指示や大きなencoderへの計画転移には限界が残る。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。arXiv書誌とv1初稿日2026-10-02を確認、後続版なし。HTML https://arxiv.org/html/2610.03137v1 の§3-7、Table 1/4、Appendix C/J/Kを確認。3学習seedの平均±SEMで0.348±0.016、評価は合成2DとPushTで実機展開なし。action-sensitivityは経験的な必要条件で十分条件ではない。概要のscripted controllerが全tierを解く表現に対し、本文Table 1は既定budgetでvery-hard0.28、Appendix Eは60stepで1.00と区別する。§7のReproducibility statementはコードを将来公開予定（will be released）と明記するため、code\_status=unavailable。公開URLは空欄とし、重み・実装ライセンスは未確認でunknown。PDFリンクを確認、ダウンロードなし。

### Beyond Policy Alignment: Closing the Planning-Learning Loop for Robot Control with Learned World Models

- ID: `WAM-0054`
- Published: 2026-09-30
- Authors: Kowndinya Boyalakuntla; Yuhan Liu; Abdeslam Boularias
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.39751) · [Code](https://github.com/Kowndinya2000/pl-mpc) · [Project](https://pl-mpc-humanoid.github.io/)
- Tags: PL-MPC, TD-MPC, multi-step-TD, critic-uncertainty, actor-distillation, sim-to-real
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

世界モデルを用いるMPCの計画と学習のフィードバックを、価値学習・終端評価・方策蒸留の三つの接点で改善する。世界モデルとMPPIの構成自体は維持する。

**主な貢献**

実観測報酬を多く使うTD目標、critic不一致に応じた終端推定、高リターンの計画行動を重視する蒸留を統合。性能改善は課題・seed依存として報告される。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv初稿とHTML本文IV節・評価の課題依存性を確認。論文の公開予定表現より新しい公式projectリンクで実装を確認。root MIT: https://github.com/Kowndinya2000/pl-mpc/blob/main/LICENSE 。READMEは学習済み研究checkpointを同梱しないと明記するが、外部重み配布は未確認なのでweights\_status=unknown。第三者コード・SDKは別条項。

### Social-WM: Safety-Aware Latent World Models for Robot Social Navigation

- ID: `WAM-0053`
- Published: 2026-09-30
- Authors: Zhihao Zheng; Mooi Choo Chuah
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.40177)
- Tags: social-navigation, action-realizability, inverse-dynamics, safety-aware, latent-planning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人や障害物がいる環境で、名目上の指令と実際に実行できる動作の差を潜在世界モデルへ学習させる。候補動作の将来予測と逆動力学を組み合わせ、目標への進行と実行可能性を評価する。

**主な貢献**

指令後に実際に観測された未来と実現動作を教師とし、名目動作との不一致を実行前の安全関連信号に使う。安全性の一般保証ではなくシミュレーション評価。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv初稿・著者とHTML本文III節・評価を確認。ICRA 2027への投稿記載は採択と扱わずvenue=arXiv。確認した一次資料に公式実装・重み・実装ライセンスの根拠なし。PDF未取得。

### The Planning Limits of Latent World Models

- ID: `WAM-0052`
- Published: 2026-09-30
- Authors: Ali Alrasheed; Basim Azam; Naveed Akhtar
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.39235)
- Tags: planning-horizon, latent-world-model, VLA-action-selection, Meta-World, BridgeData-V2
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結した視覚表現上の行動条件付き世界モデルが、どの距離の目標まで計画に役立つかを調べる。Meta-Worldと実機由来のオフラインデータを使い、予測誤差と想像区間の短さを切り分ける。

**主な貢献**

実シミュレータによる完全予測との対照で、目標とロールアウト長の不一致を診断。近いサブゴールとVLA候補の選択を、学習済みモデルの利用方法として比較する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXivのv1初稿日・著者とHTML本文3、5–7節・付録Bを確認。BridgeData V2はオフライン分析であり実機閉ループ成功の主張と区別。実装・重み・ライセンスの公式提供根拠は未確認。PDF未取得。

### What Must a World Model Distinguish for Planning?

- ID: `WAM-0051`
- Published: 2026-09-26
- Authors: Rongzhe Wei; Hans Hao-Hsun Hsu; Peizhi Niu; Yifan Li; Pan Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.33030)
- Tags: planning-sufficiency, query-conditioned, decision-representation, robotics
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

世界モデルが計画に保持すべき情報を、目的、候補行動、探索段階に応じて整理する。衝突系、非線形動力学、ロボット計画で、予測の細かさと意思決定に必要な細かさを比較する。

**主な貢献**

機構・応答・意思決定の十分性を区別し、目的依存の候補生成と再利用可能な行動条件付き予測を分離する設計を提示。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXivのv1初稿日・著者・要旨とHTML本文3–4節、計画実験の該当節を確認。確認した一次資料に公式実装・重み提供先を見つけられず、公開状態と実装ライセンスはunknown。PDFは取得していない。

### Latent-WAM: Latent World Action Modeling for End-to-End Autonomous Driving

- ID: `WAM-0037`
- Published: 2026-03-25 · Updated: 2026-03-25
- Authors: Linbo Wang; Yupeng Zheng; Qiang Chen; Shiwei Li; Yichen Zhang; Zebin Xing; Qichao Zhang; Xiang Li; Deheng Qian; Pengxuan Yang; Yihang Dong; Ce Hao; Xiaoqing Ye; Junyu han; Yifeng Pan; Dongbin Zhao
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2603.24581v1) · [PDF](https://arxiv.org/pdf/2603.24581v1)
- Tags: Autonomous Driving, Geometry Distillation, Latent Dynamics, Latent-WAM
- Model size: 104M
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

複数カメラ画像を圧縮した世界表現と将来予測を、自動運転の軌跡計画へ使うLatent-WAMを提案。ロボット操作とは異なる運転領域で、限られた計算とデータを評価する。

**主な貢献**

幾何知識を蒸留する学習可能なシーンクエリと、視覚・運動履歴に条件付けた因果Transformerの潜在予測を組み合わせる。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### DINO-WM: World Models on Pre-trained Visual Features enable Zero-shot Planning

- ID: `WAM-0032`
- Published: 2024-11-07 · Updated: 2025-02-01
- Authors: Gaoyue Zhou; Hengkai Pan; Yann LeCun; Lerrel Pinto
- Venue: ICML 2025
- Links: [Paper](https://arxiv.org/abs/2411.04983v2) · [PDF](https://arxiv.org/pdf/2411.04983v2) · [Code](https://github.com/gaoyuezhou/dino_wm)
- Tags: JEPA, DINOv2, Image-goal Planning, Offline Learning, DINO-WM
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

オフラインの行動軌跡から視覚的な動力学を学び、初めての画像目標へ行動系列を最適化するDINO-WMを提案。報酬モデルや事前の方策を必要としない計画を評価する。

**主な貢献**

固定DINOv2の空間パッチ特徴を行動条件付きに予測し、候補系列の未来特徴と目標特徴の距離で探索する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: MIT; source: https://github.com/gaoyuezhou/dino\_wm.

### OGBench: Benchmarking Offline Goal-Conditioned RL

- ID: `WAM-0050`
- Published: 2024-10-26 · Updated: 2025-02-13
- Authors: Seohong Park; Kevin Frans; Benjamin Eysenbach; Sergey Levine
- Venue: ICLR 2025
- Links: [Paper](https://arxiv.org/abs/2410.20092v2) · [PDF](https://arxiv.org/pdf/2410.20092v2) · [Code](https://github.com/seohongpark/ogbench) · [Project](https://seohong.me/projects/ogbench)
- Tags: Benchmark, Offline RL, Goal-conditioned, Stitching, OGBench
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

報酬のないオフライン軌跡から、任意の目標へ行く能力を比較するOGBenchを提案。世界モデルや目標条件付き方策に必要な能力を、単一の成功率だけにまとめず測れる評価基盤。

**主な貢献**

環境とデータセットを設計して、軌跡のつなぎ合わせ、長期推論、高次元入力、確率性を個別に調べる標準実装と評価を提供する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/seohongpark/ogbench.

### TD-MPC2: Scalable, Robust World Models for Continuous Control

- ID: `WAM-0039`
- Published: 2023-10-25 · Updated: 2024-03-21
- Authors: Nicklas Hansen; Hao Su; Xiaolong Wang
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2310.16828v2) · [PDF](https://arxiv.org/pdf/2310.16828v2) · [Code](https://github.com/nicklashansen/tdmpc2) · [Project](https://tdmpc2.com)
- Tags: Model-based RL, Continuous Control, Scaling, TD-MPC2
- Model size: 1M–317M family; 5M default
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

画素の再構成をせずに制御用の潜在モデルを学ぶTD-MPCを、広い連続制御へ拡張した研究。共通の設定で多様な課題を扱い、モデルとデータの規模効果を調べる。

**主な貢献**

SimNormで潜在状態を小さな単体の集合へ正規化し、対数空間の報酬・価値回帰とQアンサンブルで学習を安定させ、方策事前分布を使うMPCへ接続する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/nicklashansen/tdmpc2. SimNorm and model-size family checked in https://arxiv.org/html/2310.16828v2.

### LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning

- ID: `WAM-0049`
- Published: 2023-06-05 · Updated: 2023-10-14
- Authors: Bo Liu; Yifeng Zhu; Chongkai Gao; Yihao Feng; Qiang Liu; Yuke Zhu; Peter Stone
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2306.03310v2) · [PDF](https://arxiv.org/pdf/2306.03310v2) · [Code](https://github.com/Lifelong-Robot-Learning/LIBERO) · [Project](https://libero-project.github.io/)
- Tags: Benchmark, Lifelong Learning, Language-conditioned, LIBERO
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

ロボット操作の継続学習で、物体・配置・目標などの知識移転を比べるLIBEROを提案。世界モデルそのものではなく、言語条件付き操作の評価基盤と実演データを提供する。

**主な貢献**

手続き的なタスク生成と四つの評価スイートを用意し、課題順序・事前学習・知覚表現が継続学習に与える影響を測る。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/Lifelong-Robot-Learning/LIBERO.

### Mastering Diverse Domains through World Models

- ID: `WAM-0041`
- Published: 2023-01-10 · Updated: 2024-04-17
- Authors: Danijar Hafner; Jurgis Pasukonis; Jimmy Ba; Timothy Lillicrap
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2301.04104v2) · [PDF](https://arxiv.org/pdf/2301.04104v2) · [Code](https://github.com/danijar/dreamerv3) · [Project](https://danijar.com/dreamerv3)
- Tags: Model-based RL, Imagination, Actor Critic, DreamerV3
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

世界モデル内で未来を想像して方策を学ぶDreamerV3を提案。ドメインごとの大幅な設定調整を減らし、画素と疎な報酬から多様な制御課題を学ぶことを狙う。

**主な貢献**

想像した潜在軌跡でactorとcriticを学習し、正規化・損失のバランス・値の変換で複数領域に共通する学習安定性を高める。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/danijar/dreamerv3.

### The Value Equivalence Principle for Model-Based Reinforcement Learning

- ID: `WAM-0043`
- Published: 2020-11-06 · Updated: 2020-11-06
- Authors: Christopher Grimm; André Barreto; Satinder Singh; David Silver
- Venue: NeurIPS 2020
- Links: [Paper](https://arxiv.org/abs/2011.03506v1) · [PDF](https://arxiv.org/pdf/2011.03506v1)
- Tags: Theory, Value Equivalence, Bellman Updates, Model-based RL
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

環境の遷移が違っても、特定の方策と価値関数に対して同じ計画ができるモデルを理論化した研究。表現やモデルへ何を残すべきかを、価値更新の等価性から考える。

**主な貢献**

対象とする関数と方策の集合でBellman更新が一致するvalue equivalenceを定義し、集合を増やしたときのモデルの識別範囲を解析する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model

- ID: `WAM-0042`
- Published: 2019-11-19 · Updated: 2020-02-21
- Authors: Julian Schrittwieser; Ioannis Antonoglou; Thomas Hubert; Karen Simonyan; Laurent Sifre; Simon Schmitt; Arthur Guez; Edward Lockhart; Demis Hassabis; Thore Graepel; Timothy Lillicrap; David Silver
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/1911.08265v2) · [PDF](https://arxiv.org/pdf/1911.08265v2)
- Tags: Model-based RL, Tree Search, Reward Value Policy, MuZero
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ゲーム規則や完全なシミュレータを与えず、学習したモデルと木探索で行動を選ぶMuZeroを提案。観測を忠実に再構成する代わりに、判断に必要な量を予測する。

**主な貢献**

反復可能な潜在動力学に報酬・方策・価値の予測を学習させ、そのモデルで探索を行う。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### Hierarchical Foresight: Self-Supervised Learning of Long-Horizon Tasks via Visual Subgoal Generation

- ID: `WAM-0047`
- Published: 2019-09-12 · Updated: 2019-09-12
- Authors: Suraj Nair; Chelsea Finn
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/1909.05829v1) · [PDF](https://arxiv.org/pdf/1909.05829v1) · [Project](https://sites.google.com/stanford.edu/hvf)
- Tags: Hierarchical Planning, Visual Subgoal, Video Prediction, HVF
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

遠い画像目標への計画を、途中の視覚サブゴールで分解するHierarchical Visual Foresightを提案。長期の動画予測誤差とサンプリング探索の負担を減らすことを狙う。

**主な貢献**

目標に条件付けて生成する中間画像を直接最適化し、動画予測に基づく短区間の計画を階層的に接続する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### Generalizable Robotic Insertion with World Models

- ID: `WAM-0061`
- Published: unknown / 未確認
- Authors: Nicklas Hansen; Iretiayo Akinola; Yijie Guo; Jie Xu; Bingjie Tang; Hao Su; Xiaolong Wang; Abhishek Gupta; Dieter Fox; Yashraj Narang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.28258)
- Tags: InsertionWM, TD-MPC2, contact-rich, depth-proprioception, zero-shot-assembly, earlier-workshop-version
- Model size: 5M learnable parameters
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

手首深度画像と固有感覚を融合した潜在世界モデルで挿入動作を計画するInsertionWM。TD-MPC2を基に、物体IDを入力せず複数組立形状から一般化するモデルベース強化学習を調べる。

**主な貢献**

90形状で学習し、同分布から保持した10形状のシミュレーションで平均56%のゼロショット成功を報告。視覚遮蔽とsim-to-realが限界であり、実機組立の実証や任意形状への保証ではない。

**確認記録**

- Checked: 2026-10-03 · Review: needs-review
- arXiv v1初稿は2026-09-23。HTML https://arxiv.org/html/2609.28258v1 のIII–V節、VI-A/B節、VII節を確認。著者の公開CV https://www.nicklashansen.com/files/cv.pdf は同題・同著者のRSS OOD workshop 2025版を記載し、一次OpenReview PDF検索 https://openreview.net/pdf?id=DR3n6IqGKI も題・著者が一致。最初の公開日の正確な年月日は未確認なのでpublishedは空欄、needs-review。OpenReview forumはブラウザ検証が必要で日付未取得。次回は公式workshop投稿履歴で初出日を解決し、このIDを維持する。IROS 2026はarXivコメント/著者ページのみのためvenue=arXiv。専用コード・重み・実装ライセンスは未確認、TD-MPC2本体から推定しない。PDF未取得。

### Hidden Failure Modes in Latent World-Model Planning from Offline Data

- ID: `WAM-0046`
- Published: unknown / 未確認
- Authors: Kanpat Vesessook; Kevin Yang
- Venue: ICML 2026 Workshop on Decision-Making from Offline Datasets to Online Adaptation
- Links: [Paper](https://openreview.net/forum?id=kS01rTyQ9s) · [PDF](https://portfolio-rho-flame-83.vercel.app/projects/assets/lewmro/paper.pdf) · [Code](https://github.com/24GUNV/LeWMRO) · [Project](https://portfolio-rho-flame-83.vercel.app/projects/lewmro)
- Tags: Offline Learning, Receding Horizon, Failure Analysis, Workshop, LeWMRO
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

オフライン学習した潜在世界モデルの失敗を、計画の評価時刻と実際の実行区間の不一致から分析する研究。迂回が必要な課題では、目標への距離だけで制御可能性を表せない点も調べる。

**主な貢献**

計画長Hと実行接頭辞Kを分離し、prefix・running costおよびwaypointと局所actuatorの対照実験で二種類の計画インターフェースの失敗を切り分ける。

**確認記録**

- Checked: 2026-10-01 · Review: needs-review
- Publication year 2026 verified from authors and official workshop reference; exact first-publication/submission date unverified because OpenReview requires browser verification and public API returned403. Checkpoints/datasets are not included in the official release. Implementation license checked: MIT; source: https://github.com/24GUNV/LeWMRO.
