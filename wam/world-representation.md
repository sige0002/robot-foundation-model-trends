<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# WAM · World / Action Models / world-representation

[← wam](README.md) · [CSV master](../papers.csv)

90 records · Published date 降順（同日 ID 降順）

### From Sparse Physical Labels to Dense Latent Distance Geometry: Calibrating JEPA with Internal Relation Sources

- ID: `WAM-0457`
- Published: 2026-12-31
- Authors: Long Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50135) · [PDF](https://arxiv.org/pdf/2612.50135)
- Tags: JEPA, metric-learning, physical-distance, few-labels
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結JEPA距離を少数の物理距離ラベルから校正する。非線形teacherの擬似距離を大域線形Mahalanobis残差へ蒸留する。

**主な貢献**

PushTの1/2/5%ラベルで距離Spearman0.8098/0.8292/0.8408（10seed）。rankと物理距離の一致を別に測定し、CEM計画は別評価。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 著者リンク https://github.com/alueas42-oss/jepa-relation-geometry は取得不可。数値は10 seedと3 backbone別検討。表7 CEMは固定student seedで別評価。 独立追試なし。

### One Objective Is Not Enough: Benchmarking Complementary Learning Objectives for Robust World Models

- ID: `WAM-0454`
- Published: 2026-12-31
- Authors: Shubh Garg; Divyansh Pandey; Kapil Wanaskar; Aman Chadha; Vinija Jain; Gaytri Jena; Amit Sheth
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49893) · [PDF](https://arxiv.org/pdf/2612.49893)
- Tags: nuisance, identifiability, interaction-contrast, JEPA
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

環境の物理変化と照明・視点変化を区別できる表現を、予測に加え相互作用対比目的で学習する。

**主な貢献**

9311対の6評価set。revisit AUC0.54→0.77、暗所0.54。通常照明でDINOv3との差は有意でない。仮定付き同定命題を提示。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 HTMLの要旨・評価関連抜粋を確認。DINOv3通常照明との差は有意でなく、物理変化同定の保証は仮定と被覆範囲内。 独立追試なし。

### Spiking Encoder-Only Active Inference: Dynamic Control through Neuromorphic Joint-Embedding Learning

- ID: `WAM-0452`
- Published: 2026-12-30
- Authors: Viet Dung Nguyen; Alexander Ororbia
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49355) · [PDF](https://arxiv.org/pdf/2612.49355)
- Tags: SNN, active-inference, JEPA, neuromorphic, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

スパイク列で潜在状態を学習するencoder-only active inferenceを構成し、情報獲得と選好を用いた制御を検討する。

**主な貢献**

センサ再構築decoderを必須とせず、surrogate gradientでスパイク回路を訓練。MuJoCoの制御課題による検証で実チップ省電力は未確認。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### COMB:A Factorized Object-Centric World Model, and What Its Structure Buys a Policy

- ID: `WAM-0447`
- Published: 2026-12-30
- Authors: Stefano Ferraro; Akihiro Nakano; Tal Daniel; Masahiro Suzuki; Yutaka Matsuo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48739) · [PDF](https://arxiv.org/pdf/2612.48739)
- Tags: COMB, object-centric, factorization, linear-readout, model-based-RL
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

対象単位の潜在をさらに位置・見た目等の明示属性に分解し、想像rolloutで方策を学習するモデルベースRL。

**主な貢献**

世界モデル凍結後に情報を失わない可逆変換で属性を混ぜる実験。位置・色組合せの未見条件で固定budgetのreturnが31–37%低下する比較例、線形scrambleに明確な低下なし。表現の情報量と読出しやすさを区別。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。 HTML表6–9等を確認。可逆変換で情報量を維持する比較であり潜在ランク崩壊や一般的直交回転の悪影響を示すものではない。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Prediction Error Is Not Change: What Teaches a World Model to Notice That the World Changed

- ID: `WAM-0446`
- Published: 2026-12-30
- Authors: Shubh Garg; Divyansh Pandey; Kapil Wanaskar; Aman Chadha; Vinija Jain; Gaytri Jena; Amit Sheth
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48619) · [PDF](https://arxiv.org/pdf/2612.48619)
- Tags: interaction-contrast, JEPA, change-detection, nuisance-invariance
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

世界モデルの予測誤差が物体移動と照明・埃など無関係な変動を区別しない問題に、操作前後の変化領域に基づく対照学習を導入する。

**主な貢献**

変化patchを離し、非変化・外乱patchを近づける。未見sim住居の再訪AUC0.537→0.769、単視点だけでは判定できないbalanced条件0.519→0.635、同じペアの教師付き0.643。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。 HTML式2・再訪/paired test表を確認。対照領域の抽出方式・ベースラインの設定依存。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### S$^2$-JEPA: Self-Indexed Slots for Reconstruction-Free Structured World Models

- ID: `WAM-0445`
- Published: 2026-12-30
- Authors: Zeqiang Zhang; Zhao Yang; Julian Zeitler; Fabian Wurzberger; Maximilian Otte; Xinrui Zu; Jacob Eeuwe Kooi; Lincen Yang; Shujian Yu; Daniel Alexander Braun
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48468) · [PDF](https://arxiv.org/pdf/2612.48468)
- Tags: S2-JEPA, LeWM, ordered-slots, SIGReg, MPC
- Model size: 3.42M
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

各フレームを順序付きの位置・特徴slotとして独立に符号化し、同じ番号のslotを予測することで追跡器や復号器を用いずに対象の対応を学習する。

**主な貢献**

3.42M（予測器2.75M）。LeWM4タスク平均83.5%対再学習82.6%、PushTは82.6対92.0%。PushT slot別SIGReg82.6%、pool版13.3%、なし3.2%（3 seed×500）。同色対象のidentityは弱い。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。 HTML表1・C.1〜C.2・B.1.1確認。個別slotの同色等identity失敗も記載。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Predictive Energy-Based Attractors for Open-Ended Streaming Visual Memory

- ID: `WAM-0439`
- Published: 2026-12-30
- Authors: Qing Su; Jiaxin Yuan; Shihao Ji
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47753) · [PDF](https://arxiv.org/pdf/2612.47753)
- Tags: PEBA, streaming-memory, scene-register, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

単眼映像を既知の場所に対応する複数の記憶レジスタへ逐次蓄積し、未説明の観測に対して新規レジスタを生成する。

**主な貢献**

Noisy-OR予測エネルギーと文脈key・外観valueの分離を使用。室内・一人称・道路映像における再訪認識、追跡、3D整合性を評価。実機方策ではない。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### JEPA's Last Exam: Benchmarking Decision-Relevant Distinctions in World Models

- ID: `WAM-0432`
- Published: 2026-12-29
- Authors: Zhewen He; Junyi Hu; Jiazhao Liang; Haomian Huang; Yi Fang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45727) · [PDF](https://arxiv.org/pdf/2612.45727) · [Code](https://github.com/openhe-hub/jepa-le) · [Project](https://openhe-hub.github.io/jepa-le/)
- Tags: JLE, JEPA, paired-evidence, decision-diagnostics
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

同一候補から反対の回答が必要な対応ペアにより、状態・履歴・行動・再利用・目標・リスクの6区別を世界モデルが保持し使えるか調べる。

**主な貢献**

36 checkpoint。Table4 PushT物体目標LeWM実endpoint100%、予測86.7%、regret0.39。TwoRoomでは実100%、予測0%、途中観測から74.6%。下流成績を単一精度で説明できない。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 HTML https://arxiv.org/html/2612.45727 の関連評価・表または本文を確認。 公式project到達確認。 公式Gitツリーに実装を確認、MIT実装ライセンス（https://github.com/openhe-hub/jepa-le/blob/HEAD/LICENSE）。 評価・scorer・inference wrapper。データは別条件（CC BY 4.0、外部素材は個別）。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### On JEPA Isotropy

- ID: `WAM-0431`
- Published: 2026-12-29
- Authors: Thomas Y.L. Lin; Han Liu; Jerry Yao-Chieh Hu
- Venue: NeurIPS 2026（arXiv記載）
- Links: [Paper](https://arxiv.org/abs/2612.47036) · [PDF](https://arxiv.org/pdf/2612.47036) · [Code](https://github.com/thermau5/on-jepa-isotropy)
- Tags: JEPA, predictive-isotropy, rank, supporting-foundation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

線形JEPAのランク制約付き回帰と経験リスク最小化を分析し、encoderの等方性と予測スペクトルの等方性を区別する。

**主な貢献**

仮定下で最適性に効くのは平坦な予測スペクトルと示し正則化を提案。Table1 CIFAR10 latent risk0.538（なし）→0.477（予測正則化）、10 seed。ロボット・LaWAMの崩壊の解消は未検証。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 HTML https://arxiv.org/html/2612.47036 の関連評価・表または本文を確認。 公式Gitツリーに実装を確認、MIT実装ライセンス（https://github.com/thermau5/on-jepa-isotropy/blob/HEAD/LICENSE）。 experiments/、models/、Lean形式証明を含む。 §3–4の線形・ランク制約での過剰リスク上界、予測の共分散spectrumと可逆gaugeを区別。Table1 10 seedの実画像予測、実機・行動潜在VAEでの確認なし。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### MixWorld: Sim-and-Real Co-Training for Robotic World Models

- ID: `WAM-0428`
- Published: 2026-12-29 · Updated: 2026-12-31
- Authors: Lei Huang; Abhay Deshpande; Samuel M. Bateman; Edison Zhu; Muhammad Zubair Irshad; Sergey Zakharov; Zhengbo Zou; Dhruv Shah
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47093) · [PDF](https://arxiv.org/pdf/2612.47093)
- Tags: MixWorld, sim-real, off-nominal, policy-evaluation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実世界軌跡と、失敗把持・物体間接触・視点変化を含むシミュレータ軌跡を同時学習する行動条件付き世界モデル。

**主な貢献**

3実データ評価で生成品質改善、方策評価Spearman0.196→0.475、Best-of-N4課題で平均成功16.7ポイント向上。感度と実機成功は別評価。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。 2027-01-01: arXiv v2の書誌・要旨・改訂日2026-12-31を確認。 v2 HTML取得不可、要旨上の主要結果変更なし。

### Knowing Without Expecting: V-JEPA 2 Encodes What Agents Believe but Does Not Predict With It

- ID: `WAM-0422`
- Published: 2026-12-28
- Authors: Yigui Feng; Junhan Sun; Mingzhe Liu; Yaojie Shen; Zhengxian Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.44217) · [PDF](https://arxiv.org/pdf/2612.44217)
- Tags: V-JEPA, predictor, linear-probe, belief, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

映像の主体の信念をエンコーダから線形復号できても、予測器が期待する未来に反映されるとは限らないことを調べる。

**主な貢献**

信念の異なる最小対で潜在予測の変化を測り、予測器のみの追加学習や活性置換も評価。人の心的状態を完全にモデル化した結果ではない。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### World Models Beyond Native Encoders: Guiding Perception and Task Readouts with Frozen Dynamics

- ID: `WAM-0421`
- Published: 2026-12-26
- Authors: Kaixiang Shu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.42651) · [PDF](https://arxiv.org/pdf/2612.42651)
- Tags: frozen-dynamics, encoder-alignment, readout, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

固定DINO-WMを異なる視覚エンコーダや目標量と組み合わせるため、共通画像対から潜在整合写像を推定する。

**主な貢献**

PushTの3,072閉ループ開始で予測に基づく位置読出し校正は平均誤差15.06→12.49px。別の要因実験では知覚変更と読出し再校正に相互作用があるが、両方変更の総合改善は未確立。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### DSSF: Robust Latent State Construction for JEPA-Based Visual Planning

- ID: `WAM-0420`
- Published: 2026-12-25
- Authors: Hongda Zhang; Yi Liu; Siao Liu; Ziqing Zhou; Chen Yuning; Linqiang Hu; Chun Ouyang; Zhongxue Gan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.42044) · [PDF](https://arxiv.org/pdf/2612.42044)
- Tags: JEPA, visual-distractors, prototype, sparsity
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚特徴の訓練分布における支持と、行動条件付き遷移に対する関連性を別々に判定して潜在状態を作る。

**主な貢献**

プロトタイプで分布外の局所特徴を除き、残りを疎に選択。連続制御タスクの未見妨害物・異なる外観系列で計画の頑健性を評価。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs

- ID: `WAM-0392`
- Published: 2026-12-24
- Authors: Recep Kerem Çelik; Can Göloğlu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41268) · [PDF](https://arxiv.org/pdf/2612.41268) · [Code](https://github.com/cango91/beyond-full-rank)
- Tags: JEPA, SIGReg, Jacobian-volume, OOD, representation-collapse, supporting-foundation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

Gaussian化した潜在ヘッドが高rank・低共分散誤差でもJacobian log-volumeを使う異常検知の順位が反転する場合を画像実験と理論で調べる。

**主な貢献**

ビュー不変性がデータの高密度領域でJacobianを平坦化し得ること、ランダム射影sketchの異方性での上方偏りを分析。表現分布と局所微分特性、下流評価を別検証すべきと示す。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公式実験・検証スクリプト、Lean4証明、結果表はMIT: https://github.com/cango91/beyond-full-rank/blob/main/LICENSE 。論文は別の権利条件、専用学習重み未確認。 HTML §2–3,表2,12: 32D head rank&gt;98%、共分散誤差≤0.31でもOOD AUROC下限0.02（画像分類、ロボット実験でない）。1D理論のSIGRegとKLは論文設定内の比較でVAE KL一般を崩壊防止と断定不可。

### SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation

- ID: `WAM-0385`
- Published: 2026-12-24
- Authors: Wenzhi He; Yang Li
- Venue: AAAI 2027 (accepted, arXiv)
- Links: [Paper](https://arxiv.org/abs/2612.40948) · [PDF](https://arxiv.org/pdf/2612.40948) · [Project](https://vpx-ecnu.github.io/SplatWorlds-web)
- Tags: SplatWorlds, Gaussian-splatting, visual-diversity, sim-to-real, world-model
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

静的な3DGS環境外観と動的相互作用を分離し、物理相互作用seedを一度取得して異なる環境へオフライン再構成するロボットデータ生成法。

**主な貢献**

1,116種環境を構築。未知環境でπ0.5平均82.7%対比較72.4%、限定実データ併用で実機72.2→91.1%と報告。再構成コストと全データ生成費用を区別。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。採択会議はarXivの著者コメントに基づく。一次資料リンク先の公式projectを確認。 公式projectではCodeおよびDatasetsが未公開と明記。専用重み・実装ライセンス未確認。 要旨: 環境静的外観と動的相互作用を分離して3DGS描画を再構成する。1,116環境、未知環境82.7% vs72.4%、実データ併用72.2→91.1%。H20の3.2sは限界再構成費用、初期環境生成や動力学データ収集とは区別。

### RoboGeo: Benchmarking Camera-Geometry Robustness in Multi-Camera BEV Perception

- ID: `WAM-0378`
- Published: 2026-12-23
- Authors: Jeongtae Kim; Giyong Moon; Chanyoung Lee; Soonmin Hwang
- Venue: WACV 2027 (accepted)
- Links: [Paper](https://arxiv.org/abs/2612.38470) · [PDF](https://arxiv.org/pdf/2612.38470) · [Code](https://github.com/shdragron/RoboGeo) · [Project](https://robogeo2027.github.io/)
- Tags: RoboGeo, camera-geometry, BEV, viewpoint-robustness, benchmark
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

カメラ外部パラメータだけの摂動と、実際に視点を変えた画像の摂動を分離するCARLAベンチマーク。車両間のカメラ構成移行も扱う。

**主な貢献**

同じシーンの再描画で画像と外部パラメータを整合させ、視点変更による認識性能変化を診断する。移動体BEV向け基礎評価でありアームの校正法ではない。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。一次資料が案内する公式projectの到達確認。 公式ベンチマークコードApache-2.0: https://github.com/shdragron/RoboGeo/blob/main/LICENSE 。HF 4モデル×3車両pthの公開確認、重みCC BY-NC-SA-4.0: https://huggingface.co/shdragron/RoboGeo-checkpoints 。一部依存物非商用。 公式project・書誌・要旨の範囲。BEV向けシミュレーション診断で、逆に未知外部パラメータを同定する手法とは区別。

### MV-JEPA: A World Model for Planning across Observation Conditions

- ID: `WAM-0373`
- Published: 2026-12-23 · Updated: 2026-12-31
- Authors: Kaibo Xiang; Qingfeng Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39254) · [PDF](https://arxiv.org/pdf/2612.39254) · [Code](https://github.com/Qingfeng-Liu/MV-JEPA)
- Tags: MV-JEPA, cross-view-prediction, camera-invariance, goal-planning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

同期した複数視点の各観測から次の物理状態の全視点潜在を予測し、観測条件の違いに依存しにくい表現を学ぶ。

**主な貢献**

3シミュレーション環境で視点・背景不一致時LeWM 1.2%、単純複数視点学習0.6%、提案28.6%。実ロボットやカメラ校正なしの幾何保証ではない。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。 公式code/overlayと再現手順を確認。上流H-JEPAのMITライセンスは追加実装全体に自動適用しない。READMEは専用重みがリポジトリ外と記載、公開実体未確認。 HTML表2–3: 各視点条件50episode、3seed×3環境×2容量。MV-JEPA対Aug +28pp、18/18改善。ただしCube D192は1.7%、改善は一致学習条件内の評価で未知カメラ校正と異なる。 2027-01-01: arXiv v2の書誌・要旨・改訂日2026-12-31を確認。 v2 HTMLと公式repo再確認。READMEによると原稿改訂もコード・設定・episode結果は同一。専用checkpointは外部、提供実体未確認。上流MITは別。

### Beyond Representation Collapse: How Action Learning Reshapes JEPA Features for Robot Manipulation

- ID: `WAM-0372`
- Published: 2026-12-23
- Authors: Kunyi Tang; Shupei Gong; Haojie Zhang; Jing Wang; Shuailong Mou; Jun Wu; Qiuguo Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39328) · [PDF](https://arxiv.org/pdf/2612.39328) · [Project](https://oionus.github.io/brc)
- Tags: BRC, LeWM, SIGReg, representation-collapse, action-learning
- Model size: 17M base policy
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボット実演で事前学習した小型LeWMを制御方策へ適応し、潜在のガウス整合・有効ランクと行動性能の関係を調べる。

**主な貢献**

SIGReg継続は整合を改善しても3学習試行で成功率低下。17M基礎方策のエンコーダ固定54.77%から全体学習86.82%（LIBERO40）。高ランクと制御性能は同義でない。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。一次資料が案内する公式projectの到達確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML表I–III/図3確認。BCのみ86.82±2.73、BC+SIGReg81.38±3.28、凍結54.77±4.08（3学習×3評価seed）。有効rankは凍結92.56/192、全微調整74.17、評価seed平均とは区別。固定カメラ・既知タスクIDで、LaWAM IDMの32D μの検証ではない。

### PAVE: Prompt-Aligned Video Exploration via Training-Free Inpainting-to-Video World Model

- ID: `WAM-0375`
- Published: 2026-12-22
- Authors: Cheng Yang; Chen Shi; Li Jiang
- Venue: AAAI 2027 (accepted)
- Links: [Paper](https://arxiv.org/abs/2612.37847) · [PDF](https://arxiv.org/pdf/2612.37847)
- Tags: PAVE, video-world-model, 3D-anchor, persistent-map
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

テキスト指示に沿って補完画像を仮想3Dアンカー化し、カメラ軌跡に再投影して固定動画世界モデルの生成を拘束する。

**主な貢献**

区間をまたぐ新規コンテンツを持続地図へ登録し、WorldScore-Staticと81生成ロールアウトで物体制御・保持と画質のトレードオフを評価。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### World Representation Policy: Predictive World Modeling for Scalable Robot Learning Beyond Visual Reconstruction

- ID: `WAM-0361`
- Published: 2026-12-22
- Authors: Nan Sun; Runze Suo; Yongkun Yang; Lishan Yang; Wenxuan Song; Qinlei Xie; Ryan Ruihan Gao; Yujia Zeng; Qiwei Li; Jiaxi Song; Kangchen Lv; Jun Guo; Long Qian; Wen Ye; Mengzhen Liu; Zhengshen Zhang; Xiaoshen Han; Jiahang Cao; Hengkai Tan; Qize Yu; Hang Lai; Heyun Wang; Jihong Zhu; Xuanhan Wang; Xinghang Li; Tao Kong; Jingkuan Song; David Hsu; Huaping Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36783) · [PDF](https://arxiv.org/pdf/2612.36783)
- Tags: WRP, egocentric-video, semantic-representation, geometric-representation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像再構成ではなく意味・時空間・幾何表現の予測を通じ、多種の行動経験を統合する世界行動モデル。

**主な貢献**

著者は人間一人称動画10000時間のみの事前学習が実機軌跡1000時間の事前学習に匹敵し併用で改善すると報告。公開予定であり配布未確認。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 公開HTMLを取得し、関連する手法・評価記述を照合。全比較の追試なし。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 著者はデータ・重み・コードの将来公開を記載。

### Minimally Intrusive Distribution Regularization for End-to-End Latent World Models

- ID: `WAM-0350`
- Published: 2026-12-20
- Authors: Zhongliang Yu; Xiqiao Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.32733) · [PDF](https://arxiv.org/pdf/2612.32733)
- Tags: MIGReg, JEPA, distribution-regularization, collapse
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

エンドツーエンド潜在世界モデルの分布正則化を直交部分空間へ分け、回転直交フレームで安定した勾配を得る。

**主な貢献**

追加学習パラメータなしで部分空間の制約と予測自由度を両立する設計。4視覚制御ベンチで計画・状態読み出し・シード間安定性を評価。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 公開HTMLを取得し、要旨と関連手法・評価記述を照合。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### SlotWorld: A Fast Object-Centric World Model for Robot Learning

- ID: `WAM-0349`
- Published: 2026-12-19
- Authors: Liangguang Zhou; Charles Cheng Ji; Tianxing Zhou; Lerrel Pinto; Nicklas Hansen; Irmak Guzey
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.32619) · [PDF](https://arxiv.org/pdf/2612.32619) · [Code](https://github.com/slotworld/slotworld) · [Project](https://slotworld.github.io/)
- Tags: SlotWorld, object-slots, latent-dynamics
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

少数の物体スロットと行動条件付きダイナミクスを共同学習して長期ロールアウトを行う世界モデル。

**主な貢献**

物体単位の小状態で生成速度を改善し、想像内エアホッケー方策学習29秒と動画世界モデル内15時間超の比較を報告。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv書誌・要旨・公式projectを確認。著者実装のREADME・ソースツリー・MIT LICENSE（https://github.com/slotworld/slotworld/blob/main/LICENSE）を確認。HF https://huggingface.co/SlotWorld/checkpoints のMIT記載と複数taskのworld/last.pthファイルを確認。公開データ・全比較実装・学習済み方策の公開とは区別。

### UniHand2Rob: Contact-Guided Cross-Morphology Latent Space for Unified Hand-to-Robot Dexterous Manipulation

- ID: `WAM-0335`
- Published: 2026-12-18
- Authors: Zixun Jiao; Tianqi Shen; Fuqing Duan; Ning An
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30212) · [PDF](https://arxiv.org/pdf/2612.30212)
- Tags: contact-evolution, cross-morphology, dexterous-retargeting
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人の手の物体操作を、形状の異なるロボットハンドの関節軌道に移す。

**主な貢献**

物体運動と接触の時間推移を共通潜在表現に置き、手の形状ごとに関節動作へ復号。6形状を学習し7番目への適応を検証。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### GeoFirst: Learning World-Consistent Geometry for Robust Robot Manipulation

- ID: `WAM-0333`
- Published: 2026-12-18
- Authors: Hongxiao Yu; Tianyi Yan; Zhenxin Zhu; Bing Wang; Guang Chen; Hangjun Ye; Lue Fan; Zhaoxiang Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29886) · [PDF](https://arxiv.org/pdf/2612.29886)
- Tags: metric-depth, cross-view, geometry
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画基盤モデルの主な将来教師をRGBからメートル尺度の深度へ替え、操作方策を学習する。

**主な貢献**

視点別の深度正規化、視点間での対比学習、深度を先に学ぶカリキュラムを組み合わせた。LIBERO-Plusの改善はシミュレーション。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### Why JEPA and LeJEPA Can Fail at Every Global Optimum: A Mathematical Impossibility Result for Predictive Representation Learning

- ID: `WAM-0309`
- Published: 2026-12-16
- Authors: Tianhao Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26987) · [PDF](https://arxiv.org/pdf/2612.26987) · [Code](https://github.com/jsmy-CTH/why-jepa-can-fail)
- Tags: JEPA, LeJEPA, SIGReg, counterexample, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

自己予測損失の最小化と、下流に必要な情報が潜在表現に残ることを区別した理論研究。

**主な貢献**

定常な合成過程で、入力から99%で予測できる対象を、対象とする損失の大域最適表現からは1%でしか予測できない反例を構成。LeWorldModel型の行動条件付き損失にも有限反例を示す。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の要旨・理論の該当箇所と著者GitHubのLean証明・数値チェックを確認。実機・LaWAMの崩壊を実証した結果ではない。実装LICENSEは確認できず、証明は実行していない。

### Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors

- ID: `WAM-0299`
- Published: 2026-12-15
- Authors: Carmen Wang; Xin Gao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24874) · [PDF](https://arxiv.org/pdf/2612.24874)
- Tags: AP-JEPA, PairSIGReg, LeWM, latent-identifiability, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

JEPAの密な予測器と等方的な正則化では潜在の回転が区別できないことに着目し、各座標を別々に予測する対角予測器と連続表現を正則化するPairSIGRegを提案する。

**主な貢献**

白色化・可逆等の仮定の下で部分空間の選択と座標間の混合抑制を分ける。LeWMでは予測器を置換せず学習に補助項を加え、目標画像計画のTwo-Roomで85%から100%、Cubeで72.7%から78.0%（表5、順に2・3学習シード）と報告。実機や既存の次元崩壊への効果は未確認。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴とPDFの関連箇所を確認。コード・重みは実行していない。 arXiv PDF §3・§5.3・表5と関連付録を確認（HTML未提供）。目標画像評価は各シード50エピソード。実装・重み・ライセンス未確認。

### WorldTriage: Typed Evidence Repair for Multimodal World Models

- ID: `WAM-0281`
- Published: 2026-12-11
- Authors: Yupeng Tang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18338) · [PDF](https://arxiv.org/pdf/2612.18338)
- Tags: supporting-foundation, multimodal-evidence, test-time-repair
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結したマルチモーダル世界モデルの入力に混じる局所ノイズと、信頼できる区間に続く意味的な矛盾を別々に補正する。主な評価は動画・音声データで、実機制御ではない。

**主な貢献**

障害タイプ別の補正器をルーティングし、アンカー不成立や低確信の場合は入力を変更しない。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。

### Learning Stable Visual Tokens for Predictive Robot Control

- ID: `WAM-0279`
- Published: 2026-12-11
- Authors: Heeseok Jung; Soo-Kyoung Sohn; Minjae Won; Kun Hoon Kim; Eun-Sol Kim
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18040) · [PDF](https://arxiv.org/pdf/2612.18040)
- Tags: supporting-foundation, stable-visual-tokens, contrastive-tokenizer
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

フレーム再構成だけを目的に学んだ量子化表現では、時間的に近い観測でも視覚トークンが揺れることを調べた。予測制御を含む三つの評価で比較した。

**主な貢献**

復元損失に潜在モード間を分離する対照学習を加え、自己回帰動画予測に渡す量子化トークンを安定化する。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。

### Mitigating Feature Suppression in JEPA through Temporal Discrimination and Difficulty Prediction

- ID: `WAM-0265`
- Published: 2026-12-10
- Authors: Adarsh Kappiyath; Xiatian Zhu; Lu Yin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16728) · [PDF](https://arxiv.org/pdf/2612.16728)
- Tags: LeWM, JEPA, feature-suppression, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

潜在予測が表しにくい特徴を捨てる問題に対して、動画の時間的な近さと、予測誤差の大きさを自己教師信号にして補う。

**主な貢献**

Temporal DiscriminationとCAREを導入し、LeWMのロボット状態読み出しやDINOv2の属性プローブで表現の保持を評価した。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–4確認。BridgeData V2の平均NMSEはMotionJEPA比で線形4%、MLP18%低下。潜在次元崩壊や閉ループ方策成功の検証とは別。

### Exploring Visual Representations for World-Action Models

- ID: `WAM-0256`
- Published: 2026-12-08 · Updated: 2026-12-09
- Authors: Jiacheng Dong; Lin-Zhuo Chen; Fangyi Xu; Jiayi Zhang; Yongkun Wen; Kecheng Zheng; Yinghao Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.12528) · [PDF](https://arxiv.org/pdf/2612.12528) · [Code](https://github.com/robbyant-research/VR4WAM) · [Project](https://robbyant-research.github.io/VR4WAM)
- Tags: visual-representation, feature-forcing, V-JEPA, Wan-VAE, RoboTwin
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

WAMの予測状態を複数の事前学習済み視覚表現で比較し、一方の状態から他方を補助予測して行動生成に条件付ける。

**主な貢献**

RoboTwin外観変動で、単一V-JEPA 20.5%、同表現の補助予測31.1%、Wan VAE補助33.0%。事前学習後の同ベンチは67.1%対67.0%。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v2の表6・9。MIT実装を確認。Hugging Faceに事前学習・ベンチ別safetensors掲載：https://huggingface.co/Robbyant-Research/VR4WAM

### StateWAM: Persistent World State for World Action Models

- ID: `WAM-0254`
- Published: 2026-12-06
- Authors: Zhao, Guiyu; Guo, Longteng; Fu, Jun; Cao, Bin; Mei, Yanghong; Zhu, Junyou; Zhao, Rui; Liu, Jing
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.11841) · [PDF](https://arxiv.org/pdf/2612.11841)
- Tags: persistent-state, voxel-memory, recollection, occlusion
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

複数視点と過去の特徴を3Dボクセルへ統合し、可視性に基づいて古い情報を更新する。身体状態にひも付く履歴スナップショットも映像と行動の生成に与える。

**主な貢献**

空間状態の更新と時間履歴の保持を分け、訓練時のみ現在・未来の複数視点潜在を使って状態表現を監督。RoboTwin・RMBench・実機長期操作を別に評価。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実装・専用チェックポイントの公開は未確認。

### OmniDiMM: Bridging 1D, 2D, and 3D with Any-to-Any Multimodal Modeling

- ID: `WAM-0274`
- Published: 2026-12-05
- Authors: Jason Toskov; Oriol Barbany; Rishubh Singh; Jinya Sakurai; Efe Tarhan; Oğuzhan Fatih Kar; Roman Bachmann; Amir Zadeh; Jesse Allardice; Chuan Li; Carme Torras; Afshin Dehghan; Amir Zamir
- Venue: NeurIPS 2026
- Links: [Paper](https://arxiv.org/abs/2612.09231) · [PDF](https://arxiv.org/pdf/2612.09231) · [Code](https://github.com/EPFL-VILAB/omnidimm) · [Project](https://omnidimm.epfl.ch/)
- Tags: supporting-foundation, multimodal, 3d-tokenization, multi-view, grasp-transfer
- Model size: 1B
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

画像、テキスト、形状など異なる次元の表現を同じモデルで扱う基盤モデル。多視点画像からの把持予測や物体姿勢推定への転用も評価する。

**主な貢献**

3D表現を離散トークンにし、異種モダリティをマスク予測で共同学習する。把持では画像特徴を学習済みの拡散ヘッドに接続し、推論時の物理誘導の効果を比較した。

**確認記録**

- Checked: 2026-12-13 · Review: verified
- arXiv v1書誌・初稿日を確認。本文§6と付録G.3表10。6方向擾乱への把持成功はIsaacGymで標準サンプリング3.6%、物理誘導83.3%。実機検証ではない。実装Apache-2.0: https://github.com/EPFL-VILAB/omnidimm/blob/main/LICENSE 。基盤重みファイルの公開を確認: https://huggingface.co/EPFL-VILAB/OmniDiMM-model/tree/main 。把持ヘッドは別、重み未実行。

### A Simple World Action Model

- ID: `WAM-0232`
- Published: 2026-12-04
- Authors: Li, Haodong; Liu, Shaoteng; Huang, Wei; Wang, Tianyu; Ge, Chongjian; Yang, Shuai; Liu, Chenzhi; Wang, Zanyi; Chen, Xi; Qi, Xiaojuan; Chen, Yukang; Lin, Zhe; Chandraker, Manmohan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.07966) · [PDF](https://arxiv.org/pdf/2612.07966) · [Code](https://github.com/adobe-research/ASimpleWAM) · [Project](https://haodong2000.github.io/FAR/)
- Tags: FAR, frozen-visual-features, direct-regression, conveyor, edge-inference
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / available / non-open-source

**概要（日本語）**

凍結した視覚基盤モデルに行動回帰ヘッドを付け、学習対象と同じタスクで次の行動チャンクを生成する。LIBERO、RoboTwin 2.0と実機コンベヤ把持で評価した。

**主な貢献**

下流の映像生成・未来の想像・反復デノイズを使わず、L1回帰と1回の推論で行動を出す。新規タスクへの汎化ではなく既知タスクでの比較。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の手法・評価節を確認。H100の推論比較は入出力を除外。公式実装のAdobe Research Licenseは非商用研究限定: https://github.com/adobe-research/ASimpleWAM/blob/main/LICENSE 。モデルカードはApache-2.0を表示し、LIBERO・RoboTwin 2.0用の公開チェックポイント14件をファイル一覧で別確認: https://huggingface.co/haodongli/FAR/tree/main 。コードと重みの条件を区別。重み未取得・未実行。

### Cosmos as a Few-Shot Robot Learner

- ID: `WAM-0230`
- Published: 2026-12-03
- Authors: Chen, Zhuoyang; Cao, Jiahang; Guo, Hanzhong; Zheng, Qihao; Song, Chunfeng; Luo, Ping; Luo, Andrew F.
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05803) · [PDF](https://arxiv.org/pdf/2612.05803) · [Code](https://github.com/janChen0310/cosmos_few_shot)
- Tags: Cosmos3, few-shot, frozen-backbone, feature-readout, behavior-cloning
- Model size: 16B (frozen backbone)
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

凍結したCosmos3-Nanoから取り出した特徴に小さな行動模倣ヘッドを学習する。MetaWorld、Franka Kitchen、Adroitの計10タスクで、タスク当たり5・10・25実演を比較する。

**主な貢献**

世界モデルから制御に転用する特徴の取得層、デノイズ段階、機体状態入力を切り分ける。状態なしでは早いデノイズ段の生成特徴が後段より良く、選んだ特徴は5実演でR3Mに競合したが、実演が増える条件では劣った。

**確認記録**

- Checked: 2026-12-06 · Review: verified
- arXiv v1の初稿日・書誌・要旨と本文の手法・評価節を確認。公式実装を確認。関連Hugging Faceは実演・特徴・結果用のデータセット https://huggingface.co/datasets/JanChen001/cosmos\_few\_shot 。同研究の学習済み行動ヘッドは未確認。 実装ライセンス: MIT: https://github.com/janChen0310/cosmos\_few\_shot/blob/main/LICENSE。

### GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance

- ID: `WAM-0224`
- Published: 2026-12-03
- Authors: Bin Han; Zhexin Zhang; Zhixin Wu; Yangyang Xu; Jun Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.04926) · [PDF](https://arxiv.org/pdf/2612.04926)
- Tags: GRIPWorld, action-conditioned-video, depth-guidance, interaction-region
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動条件付きロボット動画生成で、深度枝が予測窓ごとに一度だけ生成する幾何特徴をRGB側のデノイズに渡す。

**主な貢献**

将来深度と相互作用領域の補助教師を学習時に利用し、推論で完全な深度列を別途サンプリングせず操作部位の情報を強調。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。HTML本文の深度枝とROI補助損失およびRoboTwin 2.0アブレーションを確認。 公開実装・重み・実装ライセンスは未確認。

### GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation

- ID: `WAM-0209`
- Published: 2026-12-01
- Authors: Zhao, Chengzhi; Duan, Hongbo; Weng, Yueyang; Zhang, Xiaopeng; Mu, Yongjin; Qian, Bin; Li, Yanjie
- Venue: CoRL 2026
- Links: [Paper](https://arxiv.org/abs/2612.01342) · [PDF](https://arxiv.org/pdf/2612.01342) · [Project](https://xyz1206.github.io/GSWAM/)
- Tags: 3DGS, spatial-anchors, flow-matching
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

3D Gaussian Splattingで表した場面とロボット行動を、共通の3D座標系でモデル化する。模擬・実機操作で行動と未来場面予測を評価する。

**主な貢献**

3Dアンカー上で場面と行動を結合しつつ、二つの生成モダリティに別々のフロー時刻を与える。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。CoRL 2026の会議名はarXivコメント。

### Elucidating the Design Space of End-to-end Latent Representation Learning in World Action Models

- ID: `WAM-0201`
- Published: 2026-11-30
- Authors: Junming Zhao; Shi Sheng; Jiacheng You; Chenxi Li; Bowen Hu; Chengbo Yuan; Yingdong Hu; Weirui Ye; Yang Gao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.41351) · [PDF](https://arxiv.org/pdf/2611.41351) · [Project](https://e2ewam.github.io/)
- Tags: e2ewam, slow-feature-shortcut, spectral-loss, patch-masking
- Model size: 1.6B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

WAMの視覚潜在表現を方策・未来予測と同時学習する。全体の分散が残っていても、動画内の動きが弱まる近道を実験で切り分けた。

**主な貢献**

静的パッチの除外と時間スペクトル損失を組み合わせ、時間変化を維持する。規模を拡大した実験では同じ事前学習条件の固定特徴方式と比較。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML §3.3–4および公式サイト確認。公開実装・重み未確認。

### GOLeWM: Learning Object-Centric World Models with Joint Global and Slot Prediction

- ID: `WAM-0200`
- Published: 2026-11-30 · Updated: 2026-12-18
- Authors: Adriano Donninelli; Emanuele Panizon
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.41536) · [PDF](https://arxiv.org/pdf/2611.41536) · [Code](https://github.com/JunkyByte/GOLeWM)
- Tags: jepa, slot-attention, sigreg, object-centric-planning
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

画素再構成や事前学習を使わずに物体スロットと行動条件付きダイナミクスを学習し、4つの視覚制御環境で評価する。

**主な貢献**

共有エンコーダに全体のSIGReg付き予測とスロット予測を置き、後者では経験分散で誤差を正規化する。計画ではゴール画像のスロットとの距離を使う。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v2要旨に4視覚制御環境平均93.2%と更新。著者GitHubに学習・評価実装とMITのLICENSE（https://github.com/JunkyByte/GOLeWM/blob/main/LICENSE ）、公式Hugging Faceにタスク・シード別の公開 .ptとモデルカードMITを確認: https://huggingface.co/JunkyByte/GOLeWM 。

### LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control

- ID: `WAM-0198`
- Published: 2026-11-30
- Authors: Shu Han; Bohan Li; Shuaiwei Wang; Gen Li; Hangyu Li; Yu Dong; Ji Wu; Hao Zhao; Xiaopeng Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.41903) · [PDF](https://arxiv.org/pdf/2611.41903)
- Tags: 4d-world-model, camera-conditioning, looped-transformer, pointmap
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

カメラとロボット動作を条件にRGB映像と3D点マップを予測する。視点の異なるRoboTwin設定で予測と方策へのデータ拡張を評価した。

**主な貢献**

カメラ光線場と動作場を同じ画素格子にそろえ、重みを再利用する二流の拡散Transformerで推論の反復深さを調節する。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML手法を確認。本文の他研究リンクは本研究の配布ではない。

### M-WAM: Motion-Centric World Action Model

- ID: `WAM-0191`
- Published: 2026-11-27 · Updated: 2026-12-17
- Authors: Guangyang Wu; Dingyi Zhao; Xiaohong Liu; Xiufeng Song; Qi Li; Qiuhong Shen; Guangzhao Li; Yueming Lyu; Guangtao Zhai; Xinchao Wang
- Venue: ICLR 2027 (arXiv comment)
- Links: [Paper](https://arxiv.org/abs/2611.37674) · [PDF](https://arxiv.org/pdf/2611.37674) · [Code](https://github.com/WURO-AI/M-WAM) · [Project](https://wuro-ai.github.io/M-WAM/)
- Tags: M-WAM, 3D-motion, dense-supervision, no-future-decode
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

将来のRGB画像ではなく、現在画素に対応した3次元点の軌跡を教師信号として方策を学習する。RoboTwin、LIBERO-Plusと実機操作で比較した。

**主な貢献**

フレームごとのシミュレータ幾何から必要な3次元軌跡を学習時に構成し、全フレーム対の前計算を不要にする。実行時は軌跡をデコードしない。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v4の公式プロジェクトがリンクするWURO-AI版にmwam・学習スクリプト、Apache-2.0のLICENSEを確認: https://github.com/WURO-AI/M-WAM/blob/main/LICENSE 。旧登録先のMITと混同しない。公式Hugging Faceのモデル欄は確認時READMEとリプレイ動画のみ。別掲のLIBERO/RoboTwinはデータで、学習済み方策重みは未確認。

### Can Visual World Models See Force?

- ID: `WAM-0188`
- Published: 2026-11-25
- Authors: Felix Tristram; Benjamin D. Killeen; Nassir Navab
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34422) · [PDF](https://arxiv.org/pdf/2611.34422)
- Tags: force-probe, contact, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同期した映像と力計測を使い、凍結した画像・動画・世界モデル・方策表現から接触の有無や力の量を読み出せるか調べる。

**主な貢献**

接触時点、時間変化、力の大きさの推定を分離した比較により、接触を検出しやすいことと力の量を復元できることが別だと示した。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §3、§4.3 を確認。公開実装、重み、実装ライセンスは未確認。

### WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics

- ID: `WAM-0178`
- Published: 2026-11-25
- Authors: Ziyuan Chu; Mingzhi Zheng; Kaiyue Zhang; Jinan Zhang; Linchao Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34130) · [PDF](https://arxiv.org/pdf/2611.34130) · [Code](https://github.com/chuziyuan139/WorldPhy)
- Tags: WorldPhy, evaluation, physical-plausibility, supporting-foundation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

初期画像と指示を受け取る生成動画型の世界モデルを、ロボット操作特有の物理的制約から評価する。

**主な貢献**

300タスクと人手評価を基に物理面6項目と指示追従を採点するWorldPhyRewardを学び、13モデルを比較した。方策学習手法ではない。

**確認記録**

- Checked: 2026-11-27 · Review: verified
- arXiv書誌・公式PDFリンク・HTML §3–4と公式GitHubの評価スクリプト。実装Apache-2.0: https://github.com/chuziyuan139/WorldPhy/blob/main/LICENSE 。著者リンク先 https://huggingface.co/pandabear139/WorldPhyReward の非ゲート重み4分割と別のApache-2.0 LICENSEを確認、重み未取得。

### Learning World Models through Contrastive Identification of Actions

- ID: `WAM-0176`
- Published: 2026-11-24 · Updated: 2026-11-25
- Authors: Hayeong Lee; Youngjun Suh; Byung-Jun Lee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.32776) · [PDF](https://arxiv.org/pdf/2611.32776)
- Tags: CIA, JEPA, inverse-dynamics, contrastive-learning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚世界モデルに、過去の履歴から起こり得る複数の行動の中で、実際の行動を識別する補助学習を加える。

**主な貢献**

履歴条件付きの負例を使い、条件付き平均だけを学ぶ二乗回帰では区別できない行動情報も学習信号にする。

**確認記録**

- Checked: 2026-11-27 · Review: verified
- arXiv書誌・公式PDFリンク・HTML v1・v2提出履歴、v2 §4–5。コードと一部データは公開予定。

### Foresight Forcing: Learning Spatial Foresight for Robotic Manipulation

- ID: `WAM-0168`
- Published: 2026-11-23
- Authors: Mishuo Han; Zhixuan Liang; Zhaoyuan Wan; Wendi Chen; Jiarui Chen; Xinkai Wang; Yue Ma; Yu Zhou; Junting Chen; Yao Mu; Jun Lv; Chuan Wen; Cewu Lu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.30963) · [PDF](https://arxiv.org/pdf/2611.30963) · [Code](https://github.com/anson2333/ForesightForcing) · [Project](https://anson2333.github.io/foresight-forcing/)
- Tags: Foresight-Forcing, 3D-features, latent-foresight, VGGT, manipulation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

事前学習済みの3D特徴の時刻差を教師に、操作に関係する空間遷移の表現を学ぶWAM。

**主な貢献**

将来変化を表すクエリを動作予測に結びつけ、実行時に未来観測も3D教師も不要とする。RoboTwin2.0 Fullと実機6タスクは異なる評価設定。

**確認記録**

- Checked: 2026-11-25 · Review: verified
- arXiv書誌・HTML §§3–4と公式コード・カードを確認。コードMIT、第三者ファイル例外: https://github.com/anson2333/ForesightForcing/blob/main/LICENSE 。公式カードがLIBERO、RoboTwin Full/C2Rの配布を明記: https://huggingface.co/anson233/foresight-forcing 。重み未取得、上流モデルと重み再配布条件は別確認。

### Phoenix: Learning Scene Structure Representations for Generalizable World-Action Models

- ID: `WAM-0151`
- Published: 2026-11-18
- Authors: Yupeng Zheng; Chaoyue Li; Linbo Wang; Xiang Li; Yuhang Zheng; Xiaotong Su; Songen Gu; Yichen Zhang; Zebin Xing; Shuai Tian; Jingxiang Guo; Jing Li; Zhiyong Zhao; Zhongpu Xia; Qichao Zhang; Haoran Li; Shuicheng Yan; Dongbin Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.24938) · [Code](https://github.com/Anyverse-Dynamics/Phoenix-MWA) · [Project](https://openphoenix-team.github.io/Phoenix-pages/)
- Tags: scene-structure, dual-teacher-distillation, causal-VAE, appearance-latents, joint-prediction
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

DINOv3ベースの特徴に幾何と時空間の教師知識を蒸留し、因果的なVAEで空間配置を残しつつ時間・チャネルを圧縮する。場面構造の潜在、補完的な外観潜在、行動を一緒に予測する。

**主な貢献**

外観だけを再現するVAEと異なり、幾何・時空間の情報を別の生成潜在として操作学習に渡す。約3.9万時間は表現学習用の全体で、WAM事前学習はそのうちロボット実演を利用する。

**確認記録**

- Checked: 2026-11-19 · Review: verified
- arXiv v1初稿2026-11-18。論文HTMLの方式・事前学習データ・評価条件を選択確認。LIBERO-Plus・RoboTwin等の評価はベンチマーク別の事後学習後。公式リポジトリで事前学習実装を確認。独自実装はMIT https://github.com/Anyverse-Dynamics/Phoenix-MWA/blob/main/LICENSE 、同梱コードは個別条件。公式の事前学習重み https://huggingface.co/AnyverseDynamics/Phoenix-Pretrain/blob/main/pretrain\_256013.pt およびEncoder/CS-VAEのファイルページを確認。重みの利用条件は未確認で、コードのMITと別。

### From Video Frames to Robot Meta-Frames: A Unified Latent Interface for World Action Models

- ID: `WAM-0154`
- Published: 2026-11-10 · Updated: 2026-11-10
- Authors: Guoqiang Liang; Yiqi Lin; Yanzhe Chen; Kevin Yuchen Ma; Mike Zheng Shou
- Venue: CoRL 2026
- Links: [Paper](https://arxiv.org/abs/2611.14365) · [PDF](https://arxiv.org/pdf/2611.14365) · [Code](https://github.com/showlab/MetaWAM)
- Tags: frequency-packing, inverse-DCT, video-diffusion, value-prediction
- Model size: 2B (Cosmos-Predict2 backbone)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

行動・固有受容・価値などを異なる周波数帯に割り当て、逆DCTで一つの潜在フレームにまとめる。既存の動画拡散デノイザで方策・未来状態・価値を扱う。

**主な貢献**

信号ごとのフレームを別々に用意せず、非重複の周波数スロットとマスクで複数のロボット信号を読み分ける。RoboCasaの著者評価で成功率68.9%、フレーム分割型のCosmos Policy系比較に対し推論時間39%短縮。

**確認記録**

- Checked: 2026-11-20 · Review: verified
- arXiv v1書誌と§§3–4を確認。会議表記・実装Apache-2.0は公式GitHub。RoboCasa・LIBERO・実機用重みは別条件（NVIDIA Base Model License）: https://huggingface.co/Ethanliang99/MetaWAM-RoboCasa-Predict2-2B 。

### Inside-JEPA: From Prediction to Relational Grounding in Latent World Models

- ID: `WAM-0146`
- Published: 2026-10-22
- Authors: Hossein Resani; Javen Qinfeng Shi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.31194) · [PDF](https://arxiv.org/pdf/2610.31194)
- Tags: Inside-JEPA, relational-latent, inverse-dynamics, action-supervision, 2D-box-relations, RH20T, representation-diagnostics
- Model size: 912,632 trainable parameters in five-relation setting with frozen ResNet-18; main 13-relation setting total unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

JEPAの状態内に物体対ごとの関係channelを置き、その変化から行動を復元する逆動力学損失で意味を与える。関係labelを使わない表現学習を、予測のみ・別の入力を読む逆動力学・label-free損失と同一構造で比較する。

**主な貢献**

RH20Tの未見課題でmatched関係AUROCを予測のみから0.081改善。人間動画の65行動候補からの1段選択は教師付きreadoutでtop-5 42.5%対24.4%。これは閉ループの実機成功率ではなく、接地対象も2D boxから定義した関係に限られる。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- 2026-10-10〜23の選択増分調査。本文前に既存392件へcanonical arXiv・DOI aliasと正規化/近似題名をvalidate\_csv.py --candidateで照合し一致なし。arXiv absで全著者・v1初稿10-22 12:43:03 UTC・改訂なしを確認。読解範囲 https://arxiv.org/html/2610.31194v1 §3–6、Appendix A/B/F。RH20Tは112/34 train/held-out taskで98,395/25,104 frame pairs、所与boxに依存する。関係label不要はencoder学習の話で、行動labelは必要、計画readoutは関係教師で校正する。left\_ofは接地せず、単一channelと関係が一対一に対応するとも限らない。abs/HTMLと正式題名・著者の限定検索で専用公式code・weights・実装licenseは未確認のためunknown。論文CC-BYを実装へ流用しない。absの実PDF hrefを抽出・絶対URL化し、本体は取得せず。実行・数値再現なし。

### How Representational Priors Shape Generalization in World Action Models

- ID: `WAM-0148`
- Published: 2026-10-21
- Authors: Junha Chun; Youngjoon Jeong; Taesup Kim
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.29168) · [PDF](https://arxiv.org/pdf/2610.29168)
- Tags: nuisance-orthogonality, nuisance-suppression, representational-geometry, backbone-selection, visual-robustness, LIBERO-Plus, diagnostic-study
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

WAM学習前のbackboneが持つ視覚表現の幾何と、学習後の外観変化への頑健性を調べる。行動を変えない視覚摂動の特徴変位が、分布内参照部分空間からどれだけ直交するかをnuisance orthogonalityで測る。

**主な貢献**

LIBERO-Plusの40 clean観測と1,200摂動観測で9つのbackbone条件を診断し、直交性と方策頑健性の関連を報告。ImageWAMとFastWAMの学習前後を比べ、頑健な表現でnuisanceの相対的抑制が強いことも示す。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- 2026-10-10〜23の選択増分調査。本文前に既存392件へcanonical arXiv・DOI aliasと正規化/近似題名をvalidate\_csv.py --candidateで照合し一致なし。arXiv absで全著者・v1初稿10-21 03:59:35 UTC・改訂なしを確認。読解範囲 https://arxiv.org/html/2610.29168v1 §3–6とAppendix A.1。camera/background/light/sensor noiseを対象にし、方策評価は計5,418軌跡。観察研究であり、直交性や事前学習目的の因果効果は分離していない。言語・行動合成汎化と実機への一般化は範囲外。モデル選択の診断研究なので単一の総model sizeを付与しない。abs/HTMLと正式題名の限定検索で専用公式code・weights・実装licenseは未確認のためunknown。absの実PDF hrefを抽出・絶対URL化し、本体は取得せず。実行・数値再現なし。

### DepState-JEPA: Learning Depth-Grounded State Representation for Visual Perception and Manipulation

- ID: `WAM-0147`
- Published: 2026-10-21
- Authors: Xiujian Liang; Liuyuan Na; Zehao Du; Jiacheng Xu; Weixi Song; Mingyang Sun; Xingjun Ma; Cewu Lu; Jianhua Sun
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.29246) · [PDF](https://arxiv.org/pdf/2610.29246)
- Tags: DepState-JEPA, RGB-D, metric-3D-grounding, shared-private-latents, action-conditioned-JEPA, forward-kinematics, sim2real-MPC
- Model size: Two independently adapted V-JEPA 2.1 ViT-g/16 encoders; total unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

RGBとdepthをmetric 3Dへ接地し、共有状態DepStateと各modality固有の復号特徴へ分けるJEPA。行動条件付き遷移で共有状態を進め、初期の固有特徴を保ったまま未来特徴を読む。関節・TCP・物体運動の教師と順運動学整合も学ぶ。

**主な貢献**

RGB-D補完、条件付き予測、DMC/Meta-World、sim2real MPCを評価。実機の引出し開閉81.1±5.1%、cup pick-and-place 78.9±3.8%を報告（各課題3訓練seed×各30試行、±はseed間sample SD）。幾何・未来状態matchingのablationで予測と制御への寄与を調べる。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- 2026-10-10〜23の選択増分調査。本文前に既存392件へcanonical arXiv・DOI aliasと正規化/近似題名をvalidate\_csv.py --candidateで照合し一致なし。arXiv absで全著者・v1初稿10-21 05:51:06 UTC・改訂なしを確認。読解範囲 https://arxiv.org/html/2610.29246v1 §3–4、Appendix B.1–B.2/E.5/E.6.3/F。全体系比較は事前学習・容量を揃えた因果比較ではない。予測表は各stepの記録済みproprioceptionを条件とし、制御候補では予測値を使う。実機は固定外部RGB-D camera・機体別学習・対応する室内2課題。full-task成功はatomic試行の積でなく別に計測。60秒はrobot実行時間で推論/searchを除く。abs/HTMLと正式題名の限定検索で専用公式code・weights・実装licenseは未確認のためunknown。absの実PDF hrefを抽出・絶対URL化し、本体は取得せず。実行・数値再現なし。

### PICA-WAM: Visual Perturbation Invariance via Cross-Appearance Self-Alignment in World Action Models

- ID: `WAM-0133`
- Published: 2026-10-19
- Authors: Yude Zou; Yifei Yao; Guanbo Jiao; Jianming Ma; Guanjie Zheng; Xing Gao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.26813) · [Project](https://github.com/YudeZou/PICA-WAM-release)
- Tags: appearance-invariance, self-alignment, EMA-teacher, robustness, world-action-model, real-robot
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

外観だけを変えた観測から得るWAMの行動表現を、通常観測を読むEMA教師の深い層へ整列する。動画側には外観情報を残し、行動側だけに不変性を課す。教師とprojection headは推論時に除去する。

**主な貢献**

データ拡張だけでは課されない外観間の行動表現一致を自己教師損失にする。4種類のWAMを評価し、ARX-Lift2の8把持課題・各法160試行ではOpenWAM-αの33.1%に対し67.5%成功を報告。

**確認記録**

- Checked: 2026-10-20 · Review: verified
- arXiv v1初稿日・全著者、HTML §3/§4.1/§4.4/§4.5を確認: https://arxiv.org/html/2610.26813v1 。公式repositoryはREADME・図・CITATIONのみ。Open-source planがコード・checkpointを2026年11月公開予定と明記し、現時点の実装/重みはunavailable。実装ライセンス未提示のためopen\_source/ license\_statusはunknown。GitHubを実装公開と誤認しないようproject\_urlに収録。PDF取得は取得エラー、HTML本文を使用しpdf\_urlは空欄。

### Grid or Nodes? Probing Object Memory in World Models Under Partial Observability

- ID: `WAM-0121`
- Published: 2026-10-13
- Authors: Justin McMillen; Yasin Yilmaz
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18637) · [PDF](https://arxiv.org/pdf/2610.18637)
- Tags: object-memory, partial-observability, grid-memory, node-memory, probing, synthetic-environment, supporting-foundation, not-robot-control
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視野外の物体を保持する世界モデルの記憶を、FloWMの速度別特徴グリッドと物体ごとに位置・速度を保持するノードで比較する。グリッドからの読み出し器を変えるだけで検出率が変わることと、想定外の移動速度での追跡性能を検証する。

**主な貢献**

合成ブロック世界で、FloWMの視野外検出率は単一セルprobeで66.1%、畳み込みprobeで88.6%。oracle知覚付きKalmanノード追跡器は約14KBで90.8%と報告され、FloWMの状態約5.6MBと比較する。ただしノード側は真のマスク・位置・壁などを受ける非配備可能なoracle系であり、同等の視覚入力条件による実機優劣は示していない。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- https://arxiv.org/abs/2610.18637 v1 only, submitted 2026-10-13 UTC; https://arxiv.org/html/2610.18637v1 §§2-4/Table 1 directly supports setup, probe dependence, memory size, and oracle-input limitation. ArXiv HTML supplies PDF href; PDF web parser errored. No paper-specific code, weights or implementation license verified in paper/abstract and exact-title searches; statuses unknown. FloWM release mentioned is a different prior model, not this paper’s implementation.

### WorldOracle: Benchmarking Action-Conditioned World Models against Real-World Executions

- ID: `WAM-0118`
- Published: 2026-10-13
- Authors: Haoyi Duan; Liliang Chen; Nan Wang; Yang Zhang; Yuhang Lu; Xiaotong Chen; Wei-Cheng Tseng; Shenyuan Gao; Zhaoshuo Li; Jingyi Jin; Pooya Jannaty; Dhruv Shah; Yuke Zhu; Ming-Yu Liu; Maoqing Yao; Guanghui Ren
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18826) · [PDF](https://arxiv.org/pdf/2610.18826)
- Tags: benchmark, action-conditioned-world-model, real-world-execution, physical-consistency, multi-view, manipulation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

同じ初期観測と低レベル行動列を与えた世界モデルの予測動画を、対応する実世界の実行映像と照合するベンチマーク。物理状態の正しさ、相互作用の位置整合、重要領域の画質、複数視点間の行動整合を別々に測り、成功と失敗を含む長い操作エピソードで評価する。

**主な貢献**

果物把持・タオル掛け・注水・引き出し操作という異なる相互作用を含む対映像データと4軸評価を設計し、著者らが7種類の行動条件付き世界モデルの異なる失敗様式を比較。成功らしい動画でも現実と異なる物理結果を生成し得る点を明示する評価枠組みであり、新しい制御方策の成功率を示す研究ではない。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- https://arxiv.org/abs/2610.18826 v1 only, submitted 2026-10-13 UTC; https://arxiv.org/pdf/2610.18826 p1 abstract and pp26,33-34 verifies benchmark tasks and metrics. Paper promises future data/evaluation-code release and names https://github.com/AgibotTech/WorldOracle, but that URL returned 404 on 2026-10-15 JST; do not store as code\_url. No released dataset/checkpoint or implementation license verified. Recheck named repository/project in a later pass. PDF accessed through web reader, not saved locally.

### What Visual Representations Do World Action Models Need?

- ID: `WAM-0114`
- Published: 2026-10-09
- Authors: Kai Liu; Jiangran Lyu; Tingyu Deng; Yixin Zheng; Jingtian Wan; Wenbo Cui; Mi Yan; Yizhou Zhou; Haoran Li; Dongbin Zhao; Zhizheng Zhang; He Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.13024) · [PDF](https://arxiv.org/pdf/2610.13024) · [Project](https://kailiu18.github.io/R-2WAM.github.io/)
- Tags: R2-WAM, visual-representation, controlled-comparison, channel-wise-concatenation, future-feature-prediction, DINOv3, UniTok, V-JEPA2.1, RoboCasa, RoboTwin
- Model size: Wan2.2-initialized video expert + action expert; total parameter count unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画VAE表現を用いる共通WAMで、13種の視覚encoder、5種の特徴統合方式、特徴の組合せを制御比較する。汎用視覚表現とchannel-wise共同予測を中心に、DINOv3・UniTok・V-JEPA 2.1を合わせたR2-WAM recipeを検証する。

**主な貢献**

表現選択と統合方式の影響を分け、追加特徴は既存表現に対する補完情報で選ぶ設計指針を示す。RoboCasa GR1 Tabletop84.7%、RoboTwin2.0 92.8%で、対応VAE-only基準から各+5.9/+2.2 pointsを報告する。

**確認記録**

- Checked: 2026-10-13 · Review: verified
- abs履歴v1=2026-10-09 05:26:20 UTC、改訂なし。HTML §§3–5, Appendix Cを選読: https://arxiv.org/html/2610.13024v1 。PDF 24頁のfetchと公式projectを確認。主LIBERO比較でdata・観測・action horizon・optimizer/scheduleを固定。追加特徴の利得は組合せに依存し、常に増やせば改善するとは主張しない。Galbot G1の4実機taskは各model各task20試行で、掃除は完遂率でなくdebris collection rate。project/題名限定検索で公式実装・専用重み・実装licenseを確認できずunknown。

### MiniWAM: Learning Compact Future Targets for Efficient World-Action Modeling

- ID: `WAM-0099`
- Published: 2026-10-08
- Authors: Jie Chen; Ruofei Bai; Yuxin Cai; Yifeng Zhang; Chengyang He; Jun Li; Wei-Yun Yau; Guillaume Sartoretti
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12194) · [Project](https://j1dan.github.io/MiniWAM/)
- Tags: compact-predictive-target, inverse-dynamics, prism, efficient-training
- Model size: 0.25B policy parameters; frozen visual/text encoders excluded
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

現在・未来の視覚遷移からPRISMで圧縮した制御関連表現を学び、凍結後に行動とその未来表現を同時予測する。高次元の視覚backbone本来の特徴を直接予測する学習負担を削減する。

**主な貢献**

逆ダイナミクス監督と特徴再構成でコンパクトな未来targetを作る2段階学習。65倍少ないnative future tokenと最大8倍のworld-action学習高速化を報告し、3simulation benchmarkで評価。

**確認記録**

- Checked: 2026-10-09 · Review: needs-review
- v1初稿・著者・題名、HTML3節/4節/5節とprojectを確認: https://arxiv.org/html/2610.12194v1 。projectはcode/config/checkpointを2026年11月前に公開予定と明記し、提供リンクは未公開なのでcode/weightsは確認時点でunavailable、LICENSE/open\_sourceはunknown。0.25Bは凍結visual/text encoderを除いたpolicy規模。PRISMはdownstream設定別に学習し、Stage2で凍結される。実機/身体間共通事前学習は今後の課題。追補は予定release、実装LICENSE、checkpoint tree。

### DSReg: Provably Recovering Individual World Latents without Reconstruction

- ID: `WAM-0090`
- Published: 2026-10-07
- Authors: Yujia Zheng; David Klindt; Randall Balestriero; Bernhard Schölkopf
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09457) · [Code](https://github.com/kunwuz/dsreg) · [Project](https://dsreg.github.io/)
- Tags: jepa, identifiability, latent-disentanglement, supporting-foundation
- Model size: unknown
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

再構成器やラベルを使わないJEPAの混合潜在表現を、観測との依存関係が疎になる回転で個々の世界要因へ分離する基礎研究。既存の線形識別可能な表現へ後付けできる。

**主な貢献**

線形識別可能性・異なる依存footprint・Functional no-cancellationの条件下で、潜在変数を符号と順列の曖昧さまで回復することを証明。合成・描画データと疎な制御/予測probeで評価し、実機ロボットは未検証。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- arXiv v1初稿2026-10-07・著者・正式題名とHTML3節/4節/5節を確認。 https://arxiv.org/html/2610.09457v1 。公式projectから実装repoを確認し、dsreg/、synthetic実験、Lean形式化が公開。root一覧・README・pyprojectに新規実装のライセンス宣言なし。THIRD\_PARTY\_NOTICESのMITは特定のupstream由来実験ファイルにのみ適用し、全実装のOSIライセンスとは扱わない: https://github.com/kunwuz/dsreg/blob/main/THIRD\_PARTY\_NOTICES.md 。専用重み配布未確認。限界: Gaussian/線形識別可能性の前提、同一footprintを持つ要因の非識別性、推定Jacobianと近傍選択への依存、実機未評価。追補は実装LICENSEの明確化と実機評価。PDF未取得、正確なhref未抽出。

### What Should World Models Forget? Stratified Retention for Continual Adaptation

- ID: `WAM-0078`
- Published: 2026-10-02
- Authors: Nishit Anand; Ramani Duraiswami; Dinesh Manocha
- Venue: arXiv; NeurIPS 2026 Continual World Models Workshop (author-reported acceptance)
- Links: [Paper](https://arxiv.org/abs/2610.03713) · [PDF](https://arxiv.org/pdf/2610.03713)
- Tags: supporting-foundation, position-paper, no-experimental-validation, continual-world-models, stratified-retention, physical-invariants
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

継続適応するロボット世界モデルの表現設計を支える立場論文。物理・幾何・因果の不変知識と、室内配置・物体位置など環境変化で更新すべき事実を区別し、真であり続ける時間尺度で保持を階層化する。古い正解への成績低下だけでは、適切な更新と破局的忘却を区別できないと論じる。

**主な貢献**

不変条件の回帰テストと、変化した事実を反映するまでの改訂遅延を別々に報告するdifferential retentionを提案。ロボットの物理・因果表現を維持しつつ配置を更新する評価観点を与える。新モデル・学習アルゴリズム・実験結果は提示せず、時間尺度の推定や幾何・因果probeの実装は未解決。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。arXiv書誌・v1初稿日2026-10-02を確認、後続版なし。Workshop採択はarXivの著者コメントに基づき、会議公式採択一覧を独立確認したものではない。HTML https://arxiv.org/html/2610.03713v1 の§3、§5、§7を確認。身体モデル・物体永続性・行動効果・幾何一貫性を守りつつ環境配置を更新する論点がロボット世界表現に関連するため、supporting-foundation/position-paperとして収録。著者は実験結果のないposition paperと明記し、厳密なprobeが現時点で揃うのは物理の一部のみと限定。公式コード・重み・実装ライセンス・projectは未確認でunknown。論文のCC BYライセンスは実装ライセンスと区別。PDFリンクを確認、ダウンロードなし。

### AVL-JEPA: Preventing Causal Dynamics Information Collapse In Joint Embedding Predictive Architecture World Models

- ID: `WAM-0072`
- Published: 2026-10-02
- Authors: Yikang Qiao; Ling Zhang; Ziying Song; Duan Huang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.03587)
- Tags: jepa, action-anchor, visual-invariance, causal-dynamics, latent-planning
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

JEPAが視覚情報を保持しながら行動の物理的結果を捨てるcausal dynamics information collapseを検討する。実行動を復元する遷移帰属headでclean latentを固定し、そのheadと損失を維持したまま摂動観測の予測をcleanな遷移へ整合するAVLを提案する。

**主な貢献**

TwoRoom・PushT・OGBench Cube・Reacherでclean制御を保ち、視覚摂動時の成功率を改善。物理結果の順位相関、clean/noisy予測整合、遷移subspace除去の介入を併用し、計画に必要な行動効果を表現が保持する証拠を示した。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- identity照合一致なし。Oct5 announcement/v1初稿2026-10-02 16:56:15 UTC: https://arxiv.org/abs/2610.03587 、改訂なし。HTML §3/4/5選読: https://arxiv.org/html/2610.03587v1 。基盤LeWMのSIGRegへの依存を残しsimulationのみ、実機未評価。clean成功率は10seed平均/標準偏差、noise以外のbrightness/saturation移行も確認。reproducibility statementはcode will be released upon publicationと明記、code unavailable。公式重み提供先・実装license未確認でunknown、論文licenseは別。PDFファイル未保存。

### Token-World: World Modeling in Vision-Language Model Token Space for Robot Manipulation

- ID: `WAM-0068`
- Published: 2026-09-30 · Updated: 2026-10-05
- Authors: Chuyao Fu; Xiaowei Chi; Yuhan Rui; Yu-kai Wang; Zezhong Qian; Xiaojie Zhang; Yunfan Lou; Kevin Zhang; Kuangzhi Ge; Chak Wing Mak; Zhiyang Chen; Athena Zhuoming Zhong; Hongyang Chen; Haoran Li; Yike Guo; Sirui Han; Shanghang Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.00575) · [Project](https://chuyaofu.github.io/Token-World/)
- Tags: Token-World, VLM-token-state, S-VAE, policy-simulator, action-conditioned, supporting-evaluation
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

VLAが使うVLM画像tokenを空間配置を保って圧縮し、行動条件付きの未来token動力学を学ぶ。予測を方策表現へ戻すため、RGB生成・再encoderを介さず方策をシミュレートする。

**主な貢献**

同じQwen3-VL backboneを持つ3方策の評価で、参照成功率との相関0.794を報告。RoboTwin50課題とFranka6課題のデータ上で特徴・行動整合性を測り、実機方策成功の改善とは区別する。異なるbackboneへの汎化は未評価。

**確認記録**

- Checked: 2026-10-06 · Review: needs-review
- canonical arXiv照合で既存WAM-0068を確認しID/初稿日を維持。https://arxiv.org/abs/2610.00575 のv1は2026-09-30 18:45:32 UTC、v2は2026-10-05 03:46:29 UTC。HTML https://arxiv.org/html/2610.00575v2 のIII–V節を選読。S-VAEは108個のtoken配置を維持し2560→16channelへ圧縮、凍結codecと因子化時空間attention/GRUで動力学を学ぶ。既存の相関0.794と0.359秒/予測観測はv2でも維持。後者はbatch1のPPU-ZW810E、RGB比較50step対Token-World16stepで、decoder/再encoderを含むsimulation latency。3つのStarVLAは共通Qwen3-VL backbone、成功はrender rolloutの手動判定。公式 https://chuyaofu.github.io/Token-World/ のリンク先 https://github.com/ChuyaoFu/Token-World はmain READMEのみで実装準備中、code unavailable、重み/実装license unknown。absのHongyang Chenとv2本文/projectのHongyang Chengの綴り差が残るためabs表記とneeds-reviewを維持。ICRA2027は投稿中、venue=arXiv。PDF未取得。

### CF-JEPA: Improving Robustness of JEPA World Models via Controllability Factorization

- ID: `WAM-0056`
- Published: 2026-09-30
- Authors: Morgan Byrd; Robert Wright; Sehoon Ha
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.00727) · [Project](https://morganbyrd03.github.io/cf-jepa/)
- Tags: JEPA, controllability-factorization, distractor-robustness, latent-MPC
- Model size: ViT-Tiny encoder; total parameters unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

JEPAの潜在表現を制御可能・制御不能な部分へ分け、背景の外生的な動きと操作に必要な状態を分離する。前向き予測に逆動力学・敵対的な行動予測・SIGRegを組み合わせる。

**主な貢献**

目標画像へのMPCを制御可能な潜在部分だけで行い、四つの制御環境とManiSkill到達課題で視覚妨害への頑健性を評価。通常条件では一部課題の性能低下もあり、遮蔽や操作へ干渉する妨害への一般保証ではない。

**確認記録**

- Checked: 2026-10-02 · Review: needs-review
- arXiv v1初稿、HTML https://arxiv.org/html/2610.00727v1 のIII節・IV-A/B節、公式projectの評価を確認。III-Cはbeta=1でalphaを課題別調整、projectはalpha=1でbetaを調整と記載が逆なので係数は断定せずneeds-review。本文・project・著者名つき検索で公式研究実装・重み・ライセンス未確認。同名WDSLab/CF-JEPAは別の時系列論文なので採用しない。PDF未取得。

### Rethinking Representations for World-Action Modeling

- ID: `WAM-0069`
- Published: 2026-09-29
- Authors: Haoyi Jiang; Liu Liu; Xinjiang Wang; Zhihao Sun; Zequn Chen; Sen Wang; Xinjie Wang; Xia Chen; Jingfeng Yao; Weiheng Zhao; Shanglin Yuan; Zhizhong Su; Wei Sui; Wenyu Liu; Xinggang Wang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.38163) · [Code](https://github.com/hustvl/ReWAM)
- Tags: dino, latent-dynamics, representation-bottleneck, gradient-routing, bimanual
- Model size: 3.58B (world/action DiT branches)
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

DINO特徴を制御向けに較正し、時間表現ボトルネックを通して未来状態とロボット行動を共同学習するReWAM。表現の学習には行動損失だけを流し、世界予測損失による再構成志向との競合を抑える。

**主な貢献**

表現設計を統制比較し、画像再構成品質と制御能力が一致しないことを検証。生成動画の事前学習なしでRoboTwin 2.0のclean/randomとも93.6%。約600時間の実機事前学習後、RoboDojoは平均Score 12.29、SR 8.28%。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- 既存146件とのcanonical arXiv/DOI相当ID・正規化/類似タイトル照合は一致なし。書誌・v1履歴: https://arxiv.org/abs/2609.38163 (2026-09-29 17:59:22 UTC、改訂なし)。HTMLの方法、Experiments、App.A/B/Cを選読: https://arxiv.org/html/2609.38163v1 。世界損失はTRBでstop-gradient。実機はPiperの3課題各20試行。RoboDojoのOpen指示追従では上位手法に大きく劣り、事前学習データ構成差にも注意。公式 https://github.com/hustvl/ReWAM はREADMEのみでsource code/pretrained models coming soonと明記、両者unavailable。実装ライセンスは確認できずunknown。モデル規模約3.58Bは本文のworld/action DiT合計。論文ライセンスを実装に転用しない。PDFファイル未保存。

### Anisotropic Representations Improve Planning in JEPA World Models

- ID: `WAM-0055`
- Published: 2026-09-29
- Authors: Mingu Kang; Yoori Oh; Sookyung Kim; Joonseok Lee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.37441) · [Project](https://rkdrn79.github.io/AnisoWM-page/)
- Tags: AnisoWM, JEPA, LambdaReg, latent-geometry, planning-cost
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

潜在表現の等方的な正則化が、計画時の距離と実際の課題コストをずらし得ることを調べる。AnisoWMは分散の総量と異方性を制約しつつ、表現方向ごとの目標分散を学習する。

**主な貢献**

予測損失・予測器・Euclidean plannerを維持したまま、学習時のGaussian targetだけを変更。予測精度と計画に適した幾何の違いを理論と視覚制御実験で検証する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXivのv1初稿・著者、HTML本文3–4節・評価条件と公式projectを確認。理論の条件と四環境の比較を一般保証と区別。確認した一次資料では公式研究実装・重み・実装ライセンスの提供先を確認できずunknown。

### WM-VLM: Probing Internal World Models for Interleaved Visual-Textual Reasoning

- ID: `WAM-0075`
- Published: 2026-09-28
- Authors: Yuheng Zha; Yilei Wang; Qiyue Gao; Junrong Chen; Yujia Wu; Zhengfeng Lai; Zhengzhong Liu; Eric P. Xing
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.34826) · [PDF](https://arxiv.org/pdf/2609.34826) · [Code](https://github.com/yuh-zha/WM-VLM)
- Tags: supporting-foundation, internal-world-model, visual-textual-reasoning, mental-rotation, synthetic-spatial-reasoning, no-robot-evaluation
- Model size: 9.248B total (Qwen2.5-VL-7B-Instruct backbone; 0.959B generation branch)
- Open-source: unknown
- Code / weights / license: available / available / unknown

**概要（日本語）**

ロボティクスを支える空間表現・推論の基盤研究。Qwen2.5-VLに浅い生成分岐を加え、言語で記述した心的操作の結果を連続視覚トークンとして予測し、次の推論へ戻す。生成を先に学び、その後に生成状態を使う二段階学習を、合成2D/3D回転課題と迷路で検証した。ロボット制御は評価していない。

**主な貢献**

軽量Mixture-of-Transformersとflow matchingにより、内部世界モデルを交互の視覚・言語推論へ接続。Tetris-2D-IDはSFTの48.25%から87.50%へ39.25ポイント改善し、視覚トークンの除去・破壊で成績が低下した。制御された合成課題での結果であり、実機への転移は未検証。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。arXivの書誌・v1初稿日2026-09-28を確認、後続版なし。HTML https://arxiv.org/html/2609.34826v1 の§3、§4、Appendix C/Table 7-8を確認。VSP-Navは50.00%で、SFT43.17%を上回るがLatentUM52.00%を下回る。公式著者リポジトリは同一著者・論文IDを明記し実装を公開。GitHubのルートとREADMEに実装ライセンスの明記を確認できず、open\_source=unknown。著者リンクの重み https://huggingface.co/yzha/WM-VLM-Tetris-2D と https://huggingface.co/yzha/WM-VLM-Tetris-3D は公開・非gatedのAPIメタデータとsafetensorsファイル一覧を別途確認。両Hub model cardのlicenseはMIT、重みの宣言として記録しGitHub実装ライセンスとは区別。PDF URLはabsページのリンク先を確認、PDF・重みはダウンロードしていない。

### Adaptive Latent Capacity for World Models

- ID: `WAM-0012`
- Published: 2026-09-26 · Updated: 2026-12-23
- Authors: Idan Achituve; Lior Dikstein; Idit Diamant; Arnon Netzer; Hai Victor Habi
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2609.32921v1) · [PDF](https://arxiv.org/pdf/2609.32921v1) · [Project](https://arm-research.github.io/AAIR-ALeWM)
- Tags: JEPA, Adaptive Capacity, Compression, MixSIGReg, ALeWM
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

環境や目標に応じて必要な潜在容量を減らすALeWMを提案。予測に重要な情報を先頭の座標へ集め、画像目標への計画で固定幅モデルとの効率差を調べる。

**主な貢献**

短い潜在接頭辞から全幅の次状態を予測し、MixSIGRegで有効なガウス接頭辞と残りのゼロ座標の混合分布を正則化する。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified. 2026-12-24再確認: arXiv履歴v2=2026-10-06、v3=2026-12-23。v3要旨は公式project追記以外概ね同じ、projectはCode (soon) 表示。外部HFリンクはデータで専用重みでない。v3 HTML手法・実験関連箇所確認。

### Mask-supervised Object-centric Representation Learning with LeJEPA

- ID: `WAM-0031`
- Published: 2026-07-02 · Updated: 2026-12-24
- Authors: Jakob Geusen; Ender Konukoglu
- Venue: ICLR 2027 (accepted, arXiv)
- Links: [Paper](https://arxiv.org/abs/2607.02404) · [PDF](https://arxiv.org/pdf/2607.02404) · [Code](https://github.com/jkbg/objectlejepa)
- Tags: Foundation, Encoder, Object-centric, SAM Masks, LeJEPA
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

物体マスクによる異視点整合を学習し、1画像の複数物体を使って少量画像から表現を獲得する。主設定はCOCO GTマスク、SAM2分割も検証するため完全な教師なし物体発見とは区別。

**主な貢献**

意味空間は物体単位のLeJEPA/SIGRegで負例なしに整合させ、instance空間では同一カテゴリを含む共存物体と背景をcontrastiveに分離。copy-paste別文脈を追加viewとし、COCO256画像までの転移評価を報告。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified. 2026-12-25再確認: v3の正式タイトル・改訂日とICLR 2027採択（arXivコメント）を反映。COCO GTマスクを用いる主設定とSAM2事前分割の別設定を公式実装で確認。v3要旨とHTMLを確認し、初稿日・安定ID維持。 公式configs/srcの実体確認、専用重み未確認。 独自実装MIT確認: https://github.com/jkbg/objectlejepa/blob/main/LICENSE 。

### When Does LeJEPA Learn a World Model?

- ID: `WAM-0009`
- Published: 2026-05-25 · Updated: 2026-05-25
- Authors: David Klindt; Yann LeCun; Randall Balestriero
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2605.26379v1) · [PDF](https://arxiv.org/pdf/2605.26379v1)
- Tags: Theory, Identifiability, JEPA, Latent State
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

LeJEPAの表現が、非線形な観測の背後にある状態をいつ回復できるかを調べる理論研究。識別可能性の保証は、仮定を満たす潜在分布と遷移に限られる。

**主な貢献**

定常な加法ノイズ遷移のスペクトル構造を用い、ガウス潜在状態の線形・直交識別と近似条件を解析する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### OA-WAM: Object-Addressable World Action Model for Robust Robot Manipulation

- ID: `WAM-0156`
- Published: 2026-05-07 · Updated: 2026-11-15
- Authors: Yushan Liu; Peibo Sun; Shoujie Li; Yifan Xie; Lingfeng Zhang; Xintao Chao; Shiyuan Dong; Fang Chen; Xiao-Ping Zhang; Wenbo Ding
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2605.06481) · [PDF](https://arxiv.org/pdf/2605.06481v2)
- Tags: object-centric, object-identity, re-grounding, LIBERO-Plus
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視点・配置・ロボット初期状態が変わっても、言語で指示された同じ物体を追跡して操作する世界行動モデル。エピソード内で安定した物体キーと、時刻ごとに更新される物体状態を用いる。

**主な貢献**

物体を識別するキーと状態を分離し、予測と観測がずれた場合の再グラウンディングを導入。LIBERO-Plusの幾何3条件の平均は、対応する二視点設定で89.3%、固定キーを除いた物体スロット版で78.6%と報告。

**確認記録**

- Checked: 2026-11-21 · Review: verified
- v1 2026-05-07、v2 2026-11-15。https://arxiv.org/html/2605.06481v2 の方法・評価、表4を確認。引用値は二視点の対応比較。実装・重み・ライセンス・モデル規模は未確認。

### V-JEPA 2.1: Unlocking Dense Features in Video Self-Supervised Learning

- ID: `WAM-0008`
- Published: 2026-03-15 · Updated: 2026-06-11
- Authors: Lorenzo Mur-Labadia; Matthew Muckley; Amir Bar; Mido Assran; Koustuv Sinha; Mike Rabbat; Yann LeCun; Nicolas Ballas; Adrien Bardes
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2603.14482v3) · [PDF](https://arxiv.org/pdf/2603.14482v3) · [Code](https://github.com/facebookresearch/vjepa2)
- Tags: Foundation, Encoder, Video, Dense Features, V-JEPA
- Model size: 80M–2B encoder family
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

V-JEPAの動画表現を、全体認識に加えて局所的な空間・時間情報が使えるよう改善した研究。密な特徴を世界モデルやロボット知覚へ転用する視覚基盤として位置付けられる。

**主な貢献**

可視・マスク済み双方のトークンに予測損失を与え、中間層への自己教師あり監督と画像・動画を統合するトークナイザを組み合わせる。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: MIT with Apache-2.0 components; source: https://github.com/facebookresearch/vjepa2.

### Learning Invariant Visual Representations for Planning with Joint-Embedding Predictive World Models

- ID: `WAM-0018`
- Published: 2026-02-20 · Updated: 2026-02-20
- Authors: Leonardo F. Toso; Davit Shadunts; Yunyang Lu; Nihal Sharma; Donglin Zhan; Nam H. Nguyen; James Anderson
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2602.18639v1) · [PDF](https://arxiv.org/pdf/2602.18639v1)
- Tags: Bisimulation, Invariance, JEPA, DINO-Bisim
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

固定視覚特徴を使うJEPA世界モデルが背景変化に弱い問題を、追加の状態抽象化で改善する研究。簡単なナビゲーション課題で頑健性と潜在次元削減を評価する。

**主な貢献**

DINO-WM型の予測目的にbisimulationエンコーダを加え、似た遷移を持つ状態を近づけて遅い外乱の寄与を抑える。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### LeJEPA: Provable and Scalable Self-Supervised Learning Without the Heuristics

- ID: `WAM-0002`
- Published: 2025-11-11 · Updated: 2025-11-14
- Authors: Randall Balestriero; Yann LeCun
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2511.08544v3) · [PDF](https://arxiv.org/pdf/2511.08544v3) · [Code](https://github.com/galilai-group/lejepa)
- Tags: Foundation, Encoder, JEPA, Anti-collapse, SIGReg
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

JEPAの自己教師あり学習を、表現分布の設計から整理する基礎研究。画像の表現学習が中心であり、この手法単体が行動条件付きの世界モデルを構成するわけではない。

**主な貢献**

ランダム射影を使うSIGRegで潜在分布を等方ガウスへ近づけ、予測・整合損失と組み合わせた簡潔な学習目的を導く。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: CC-BY-NC 4.0; source: https://github.com/galilai-group/lejepa.

### Diffusion Transformers with Representation Autoencoders

- ID: `WAM-0023`
- Published: 2025-10-13 · Updated: 2025-10-13
- Authors: Boyang Zheng; Nanye Ma; Shengbang Tong; Saining Xie
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2510.11690v1) · [PDF](https://arxiv.org/pdf/2510.11690v1) · [Code](https://github.com/bytetriper/RAE) · [Project](https://rae-dit.github.io/)
- Tags: Foundation, Encoder, Image Generation, RAE, Diffusion
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

生成モデルの潜在空間を、再構成だけで学ぶVAEから意味的な視覚特徴へ置き換えるRAEを提案。画像生成用の表現設計であり、ロボット行動の世界モデルではない。

**主な貢献**

固定DINO・SigLIP・MAEなどの表現エンコーダに学習済みデコーダを組み合わせ、高次元潜在に対応した拡散Transformerを設計する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/bytetriper/RAE.

### DINOv3

- ID: `WAM-0020`
- Published: 2025-08-13 · Updated: 2025-08-13
- Authors: Oriane Siméoni; Huy V. Vo; Maximilian Seitzer; Federico Baldassarre; Maxime Oquab; Cijo Jose; Vasil Khalidov; Marc Szafraniec; Seungeun Yi; Michaël Ramamonjisoa; Francisco Massa; Daniel Haziza; Luca Wehrstedt; Jianyuan Wang; Timothée Darcet; Théo Moutakanni; Leonel Sentana; Claire Roberts; Andrea Vedaldi; Jamie Tolan; John Brandt; Camille Couprie; Julien Mairal; Hervé Jégou; Patrick Labatut; Piotr Bojanowski
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2508.10104v1) · [PDF](https://arxiv.org/pdf/2508.10104v1) · [Code](https://github.com/facebookresearch/dinov3)
- Tags: Foundation, Encoder, DINOv3, Dense Features, Gram Anchoring
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / available / non-open-source

**概要（日本語）**

長期の自己教師あり学習でも密な局所特徴を保つDINOv3を提案。幾何や物体の細部を使う世界モデルの視覚基盤として重要だが、単体では未来の行動結果を予測しない。

**主な貢献**

Gram anchoringで長時間学習中の密な特徴劣化を抑え、解像度・モデル規模・言語との整合に対する後処理を加える。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: DINOv3 custom license; source: https://github.com/facebookresearch/dinov3.

### Flow Matching Guide and Code

- ID: `WAM-0395`
- Published: 2024-12-09
- Authors: Yaron Lipman; Marton Havasi; Peter Holderrieth; Neta Shaul; Matt Le; Brian Karrer; Ricky T. Q. Chen; David Lopez-Paz; Heli Ben-Hamu; Itai Gat
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2412.06264) · [PDF](https://arxiv.org/pdf/2412.06264) · [Code](https://github.com/facebookresearch/flow_matching)
- Tags: supporting-foundation, flow-matching, generative-model, continuous-discrete, riemannian-flow
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

Flow Matchingの理論、時間経路の設計、各種拡張を体系化し、PyTorch実装と学習例を提供する。ロボットの生成方策・潜在未来予測で利用する設計の参照資料であり、ロボット実機検証ではない。

**主な貢献**

連続・離散・リーマン多様体上のFlow Matchingをまとめ、確率経路、損失、数値ソルバを組み替えられるライブラリを提供する。

**確認記録**

- Checked: 2026-12-27 · Review: verified
- arXiv v1の書誌と要旨、公式flow\_matching/path・solver・lossおよびexamplesを確認。実装CC BY-NC 4.0（商用制限）: https://github.com/facebookresearch/flow\_matching/blob/main/LICENSE 。学習済み重みの配布は未確認。

### Representation Alignment for Generation: Training Diffusion Transformers Is Easier Than You Think

- ID: `WAM-0022`
- Published: 2024-10-09 · Updated: 2025-06-18
- Authors: Sihyun Yu; Sangkyung Kwak; Huiwon Jang; Jongheon Jeong; Jonathan Huang; Jinwoo Shin; Saining Xie
- Venue: ICLR 2025
- Links: [Paper](https://arxiv.org/abs/2410.06940v4) · [PDF](https://arxiv.org/pdf/2410.06940v4) · [Code](https://github.com/sihyun-yu/REPA) · [Project](https://sihyun.me/REPA)
- Tags: Foundation, Encoder Alignment, Image Generation, Diffusion, REPA
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

拡散Transformerの学習を、既存の視覚表現を教師として使うことで効率化するREPAを提案。画像生成の研究であり、ロボットの計画性能は直接検証していない。

**主な貢献**

ノイズ付き画像を処理する生成ネットワークの中間特徴を、クリーン画像から得た固定エンコーダの特徴へ整合させる。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/sihyun-yu/REPA.

### Revisiting Feature Prediction for Learning Visual Representations from Video

- ID: `WAM-0007`
- Published: 2024-02-15 · Updated: 2024-02-15
- Authors: Adrien Bardes; Quentin Garrido; Jean Ponce; Xinlei Chen; Michael Rabbat; Yann LeCun; Mahmoud Assran; Nicolas Ballas
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2404.08471v1) · [PDF](https://arxiv.org/pdf/2404.08471v1) · [Code](https://github.com/facebookresearch/jepa)
- Tags: Foundation, Encoder, Video, JEPA, V-JEPA
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

観察動画の欠けた部分の特徴を予測し、動きと見た目の両方を捉えるV-JEPAを学習する研究。ロボット行動の介入結果を直接学ぶモデルとは区別が必要。

**主な貢献**

事前学習済み画像エンコーダ、言語、負例、画素再構成を使わず、動画の時空間特徴予測だけで表現を学ぶ。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: CC-BY-NC 4.0; source: https://github.com/facebookresearch/jepa.

### Object-Centric Learning for Real-World Videos by Predicting Temporal Feature Similarities

- ID: `WAM-0030`
- Published: 2023-06-07 · Updated: 2023-12-08
- Authors: Andrii Zadaianchuk; Maximilian Seitzer; Georg Martius
- Venue: NeurIPS 2023
- Links: [Paper](https://arxiv.org/abs/2306.04829v2) · [PDF](https://arxiv.org/pdf/2306.04829v2) · [Code](https://github.com/martius-lab/videosaur) · [Project](https://martius-lab.github.io/videosaur)
- Tags: Foundation, Encoder, Object-centric, Video, VideoSAUR
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

事前学習済み画像特徴から、実世界動画の物体を教師なしで分けて追うVideoSAURを提案。物体中心の動画表現が主題であり、ロボット行動への条件付けはない。

**主な貢献**

特徴再構成に時間的なパッチ類似度の予測損失を加え、動きの手掛かりを物体発見へ与える。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/martius-lab/videosaur.

### DINOv2: Learning Robust Visual Features without Supervision

- ID: `WAM-0019`
- Published: 2023-04-14 · Updated: 2024-02-02
- Authors: Maxime Oquab; Timothée Darcet; Théo Moutakanni; Huy Vo; Marc Szafraniec; Vasil Khalidov; Pierre Fernandez; Daniel Haziza; Francisco Massa; Alaaeldin El-Nouby; Mahmoud Assran; Nicolas Ballas; Wojciech Galuba; Russell Howes; Po-Yao Huang; Shang-Wen Li; Ishan Misra; Michael Rabbat; Vasu Sharma; Gabriel Synnaeve; Hu Xu; Hervé Jegou; Julien Mairal; Patrick Labatut; Armand Joulin; Piotr Bojanowski
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2304.07193v2) · [PDF](https://arxiv.org/pdf/2304.07193v2) · [Code](https://github.com/facebookresearch/dinov2)
- Tags: Foundation, Encoder, DINOv2, Dense Features
- Model size: 1B teacher; distilled encoder family
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

多様な画像から汎用的な全体・局所特徴を学ぶ視覚エンコーダ。世界モデルで固定パッチ表現を使う際の基盤だが、DINOv2単体は行動条件付きの遷移モデルではない。

**主な貢献**

自動データ選別と大規模な自己教師あり学習を組み合わせ、大きなViTから小型エンコーダ群へ特徴を蒸留する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: Apache-2.0 for original DINOv2 code and weights; later X-ray variant has separate terms; source: https://github.com/facebookresearch/dinov2.

### Where are we in the search for an Artificial Visual Cortex for Embodied Intelligence?

- ID: `WAM-0025`
- Published: 2023-03-31 · Updated: 2024-02-01
- Authors: Arjun Majumdar; Karmesh Yadav; Sergio Arnaud; Yecheng Jason Ma; Claire Chen; Sneha Silwal; Aryan Jain; Vincent-Pierre Berges; Pieter Abbeel; Jitendra Malik; Dhruv Batra; Yixin Lin; Oleksandr Maksymets; Aravind Rajeswaran; Franziska Meier
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2303.18240v2) · [PDF](https://arxiv.org/pdf/2303.18240v2) · [Code](https://github.com/facebookresearch/eai-vc) · [Project](https://eai-vc.github.io/)
- Tags: Foundation, Encoder, Benchmark, CortexBench, VC-1
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / available / non-open-source

**概要（日本語）**

身体性AI向けの視覚表現を、移動・操作など17課題のCortexBenchで系統的に比較する研究。VC-1を公開し、事前学習の規模だけでは全課題で最良にならないことを示す。

**主な貢献**

多源の自己中心動画とImageNetでMAE表現を学び、データ構成・モデル規模・下流への適応の効果を同じ評価基盤で分離する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and CC-BY-NC, with separately licensed components license checked at https://github.com/facebookresearch/eai-vc.

### Language-Driven Representation Learning for Robotics

- ID: `WAM-0027`
- Published: 2023-02-24 · Updated: 2023-02-24
- Authors: Siddharth Karamcheti; Suraj Nair; Annie S. Chen; Thomas Kollar; Chelsea Finn; Dorsa Sadigh; Percy Liang
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2302.12766v1) · [PDF](https://arxiv.org/pdf/2302.12766v1) · [Code](https://github.com/siddk/voltron-robotics)
- Tags: Foundation, Encoder, Language-conditioned, Voltron, Robot Manipulation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

低水準の形状と高水準の意味を両方扱うロボット向け視覚表現Voltronを提案。操作以外の把持や意図推定まで比較する、表現の汎用性を調べる研究。

**主な貢献**

言語条件付きの視覚再構成と、視覚に基づく言語生成のバランスを取り、五種類のロボット学習課題で評価する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/siddk/voltron-robotics.

### Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture

- ID: `WAM-0006`
- Published: 2023-01-19 · Updated: 2023-04-13
- Authors: Mahmoud Assran; Quentin Duval; Ishan Misra; Piotr Bojanowski; Pascal Vincent; Michael Rabbat; Yann LeCun; Nicolas Ballas
- Venue: CVPR 2023
- Links: [Paper](https://arxiv.org/abs/2301.08243v3) · [PDF](https://arxiv.org/pdf/2301.08243v3) · [Code](https://github.com/facebookresearch/ijepa)
- Tags: Foundation, Encoder, JEPA, Masked Prediction, I-JEPA
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

画像の一部から別領域の意味的な特徴を推定するI-JEPAを提案。画素の再構成をせずに視覚エンコーダを育てる設計であり、ロボットの行動遷移学習は対象外。

**主な貢献**

広い目標領域と空間的に分散した文脈を使うマスク設計により、画素ではなく潜在特徴の予測へ学習を集中させる。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: CC-BY-NC 4.0; source: https://github.com/facebookresearch/ijepa. arXiv comment lists ICCV, but the official repository identifies the original paper as CVPR; venue follows official repository.

### Flow Matching for Generative Modeling

- ID: `WAM-0394`
- Published: 2022-10-06 · Updated: 2023-02-08
- Authors: Yaron Lipman; Ricky T. Q. Chen; Heli Ben-Hamu; Maximilian Nickel; Matt Le
- Venue: ICLR 2023
- Links: [Paper](https://arxiv.org/abs/2210.02747) · [PDF](https://arxiv.org/pdf/2210.02747)
- Tags: supporting-foundation, flow-matching, continuous-normalizing-flow, generative-model, probability-path
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

条件付き確率経路に対応する速度場を回帰することで、連続正規化フローを学習する。ガウス経路や最適輸送型の条件付き補間を扱い、画像生成で評価した。VLA・WAMの生成型行動ヘッドや未来予測を支える基礎手法。

**主な貢献**

条件付き速度場と周辺速度場の関係、および条件付きFlow Matchingの学習勾配の等価性を示し、学習時にODE軌道を逐次求解しない方法を構成。通常の時間微分・連続の式に基づき、分数階時間微分への一般化は示していない。

**確認記録**

- Checked: 2026-12-27 · Review: verified
- arXiv v2 §2–4、付録A–B、ImageNet評価の範囲を確認。会議版 https://openreview.net/forum?id=PqvMRDCJT9t 。著者らの後続ライブラリ https://github.com/facebookresearch/flow\_matching は別のガイド論文に対応するため、原論文の再現コード・重み・実装ライセンスは未確認。

### Real-World Robot Learning with Masked Visual Pre-training

- ID: `WAM-0026`
- Published: 2022-10-06 · Updated: 2022-10-06
- Authors: Ilija Radosavovic; Tete Xiao; Stephen James; Pieter Abbeel; Jitendra Malik; Trevor Darrell
- Venue: CoRL 2022
- Links: [Paper](https://arxiv.org/abs/2210.03109v1) · [PDF](https://arxiv.org/pdf/2210.03109v1) · [Code](https://github.com/ir413/mvp) · [Project](https://tetexiao.com/projects/real-mvp)
- Tags: Foundation, Encoder, Human Video, Robot Manipulation, MVP
- Model size: 307M visual encoder
- Open-source: unknown
- Code / weights / license: available / available / unspecified

**概要（日本語）**

自然動画から学んだ固定視覚表現を、多様な実機ロボットの制御へ使うMVPの研究。人手ラベルに頼らない事前学習の有用性を調べるエンコーダ研究で、未来遷移モデルではない。

**主な貢献**

MAEで事前学習した視覚Transformerを固定し、学習可能な制御モジュールへ接続して画像データ量とモデル規模の効果を比較する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official project links ir413/mvp, whose README lists encoder downloads; no implementation license statement found in the checked repository page.

### VIP: Towards Universal Visual Reward and Representation via Value-Implicit Pre-Training

- ID: `WAM-0028`
- Published: 2022-09-30 · Updated: 2023-03-07
- Authors: Yecheng Jason Ma; Shagun Sodhani; Dinesh Jayaraman; Osbert Bastani; Vikash Kumar; Amy Zhang
- Venue: ICLR 2023
- Links: [Paper](https://arxiv.org/abs/2210.00030v2) · [PDF](https://arxiv.org/pdf/2210.00030v2) · [Code](https://github.com/facebookresearch/vip) · [Project](https://sites.google.com/view/vip-rl)
- Tags: Foundation, Encoder, Visual Reward, Human Video, VIP
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / available / non-open-source

**概要（日本語）**

人の動画から、画像目標への進み具合を距離として表すVIPを学ぶ研究。固定表現で密な視覚報酬を作る設計であり、行動条件付きの動力学モデルとは異なる。

**主な貢献**

行動ラベルを必要としない目標条件付き価値関数の双対目的を導き、時間的に滑らかな潜在距離を報酬として利用する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and CC-BY-NC 4.0 license checked at https://github.com/facebookresearch/vip.

### R3M: A Universal Visual Representation for Robot Manipulation

- ID: `WAM-0024`
- Published: 2022-03-23 · Updated: 2022-11-18
- Authors: Suraj Nair; Aravind Rajeswaran; Vikash Kumar; Chelsea Finn; Abhinav Gupta
- Venue: CoRL 2022
- Links: [Paper](https://arxiv.org/abs/2203.12601v3) · [PDF](https://arxiv.org/pdf/2203.12601v3) · [Code](https://github.com/facebookresearch/r3m)
- Tags: Foundation, Encoder, Human Video, Robot Manipulation, R3M
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

人の操作動画から、少数のロボット実演でも使えるR3Mの視覚表現を学ぶ研究。固定の知覚モジュールとして方策へ転用する方式で、行動条件付きの未来モデルは学ばない。

**主な貢献**

時間対照学習、動画と言語の整合、L1正則化による疎な表現を同時に学習する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/facebookresearch/r3m.

### Masked Visual Pre-training for Motor Control

- ID: `WAM-0125`
- Published: 2022-03-11
- Authors: Tete Xiao; Ilija Radosavovic; Trevor Darrell; Jitendra Malik
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2203.06173) · [PDF](https://arxiv.org/pdf/2203.06173) · [Code](https://github.com/ir413/mvp) · [Project](https://tetexiao.com/projects/mvp)
- Tags: supporting-foundation, visual-representation, MAE, MVP, PixMC, reinforcement-learning
- Model size: 22M ViT-S visual encoder
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

自然画像のマスク再構成で学んだ視覚表現を固定し、画像と自己受容情報から運動制御を学ぶ基礎研究。主評価はシミュレーションのPixMCで、未来の状態遷移を学ぶ世界モデルではなく支援的な視覚エンコーダとして位置づける。

**主な貢献**

事前学習したViTと課題別PPO制御器を分離し、8課題のPixMCで事前学習データと表現の効果を比較する。物体形状への拡張では各物体で制御器を再学習し、単眼の大きさ曖昧性も残る。

**確認記録**

- Checked: 2026-10-16 · Review: verified
- Historical supporting-foundation gap-fill, separately selected outside the recent window. arXiv abs history shows v1 only, first submitted 2022-03-11; selected HTML sections 2-5 and official project checked. Distinct identity from Real-World Robot Learning with Masked Visual Pre-training (WAM-0026, arXiv:2210.03109), although both share https://github.com/ir413/mvp. Official repository at 5746656229c815acb08a41b97064c79e10ffd399 contains actual PPO/BC/encoder code. Root tree and selected code show no verified complete-implementation license; asset licenses do not establish code rights. README/model\_zoo declare ViT-S HOI checkpoint and Box URL, but independent file read failed; weights and their license remain unknown, not unavailable. No weights or PDFs downloaded; no numerical reproduction claim.

### Masked Autoencoders Are Scalable Vision Learners

- ID: `WAM-0021`
- Published: 2021-11-11 · Updated: 2021-12-19
- Authors: Kaiming He; Xinlei Chen; Saining Xie; Yanghao Li; Piotr Dollár; Ross Girshick
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2111.06377v3) · [PDF](https://arxiv.org/pdf/2111.06377v3) · [Code](https://github.com/facebookresearch/mae)
- Tags: Foundation, Encoder, MAE, Masked Reconstruction
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / available / non-open-source

**概要（日本語）**

大部分を隠した画像を再構成するMAEを提案した視覚事前学習の基礎。再構成型の表現を潜在予測型と比較するための土台であり、行動条件付き世界モデルではない。

**主な貢献**

見えるパッチだけを重いエンコーダへ入れ、軽いデコーダで高率にマスクした画素を再構成する非対称構造を採用する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: CC-BY-NC 4.0; source: https://github.com/facebookresearch/mae.

### VICReg: Variance-Invariance-Covariance Regularization for Self-Supervised Learning

- ID: `WAM-0003`
- Published: 2021-05-11 · Updated: 2022-01-28
- Authors: Adrien Bardes; Jean Ponce; Yann LeCun
- Venue: ICLR 2022
- Links: [Paper](https://arxiv.org/abs/2105.04906v3) · [PDF](https://arxiv.org/pdf/2105.04906v3) · [Code](https://github.com/facebookresearch/vicreg)
- Tags: Foundation, Encoder, Anti-collapse, VICReg
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

異なる画像ビューを近い特徴へ写しつつ、定数表現への崩壊を防ぐ自己教師ありエンコーダの基礎。世界モデルの表現正則化を比較する土台であり、時間や行動の遷移は学ばない。

**主な貢献**

ビュー間の一致、各次元の分散下限、次元間共分散の抑制を別々の損失として明示する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: MIT; source: https://github.com/facebookresearch/vicreg.

### Barlow Twins: Self-Supervised Learning via Redundancy Reduction

- ID: `WAM-0004`
- Published: 2021-03-04 · Updated: 2021-06-14
- Authors: Jure Zbontar; Li Jing; Ishan Misra; Yann LeCun; Stéphane Deny
- Venue: ICML 2021
- Links: [Paper](https://arxiv.org/abs/2103.03230v3) · [PDF](https://arxiv.org/pdf/2103.03230v3) · [Code](https://github.com/facebookresearch/barlowtwins)
- Tags: Foundation, Encoder, Anti-collapse, Redundancy Reduction
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

同じ画像から作った二つのビューを用い、冗長性の少ない視覚特徴を学習する基礎手法。負例を必要としない表現学習の比較対象だが、行動による未来予測のモデルではない。

**主な貢献**

二つの出力の交差相関行列を単位行列へ近づけ、不変性と次元間の冗長性削減を同じ目的で扱う。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: MIT; source: https://github.com/facebookresearch/barlowtwins.

### Object-Centric Learning with Slot Attention

- ID: `WAM-0029`
- Published: 2020-06-26 · Updated: 2020-10-14
- Authors: Francesco Locatello; Dirk Weissenborn; Thomas Unterthiner; Aravindh Mahendran; Georg Heigold; Jakob Uszkoreit; Alexey Dosovitskiy; Thomas Kipf
- Venue: NeurIPS 2020
- Links: [Paper](https://arxiv.org/abs/2006.15055v2) · [PDF](https://arxiv.org/pdf/2006.15055v2) · [Code](https://github.com/google-research/google-research/tree/master/slot_attention)
- Tags: Foundation, Encoder, Object-centric, Slot Attention
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

画像特徴を複数の物体単位へまとめるSlot Attentionの基礎研究。構造化した世界表現の構成要素だが、単体では時間変化や行動結果をモデル化しない。

**主な貢献**

交換可能なスロットが反復的な競合注意を通じて別々の物体へ結び付く、入力集合に対応した表現モジュールを提案する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official reference implementation and checkpoint links checked. model.py has an Apache-2.0 header: https://github.com/google-research/google-research/blob/master/slot\_attention/model.py.

### Learning Invariant Representations for Reinforcement Learning without Reconstruction

- ID: `WAM-0015`
- Published: 2020-06-18 · Updated: 2021-04-07
- Authors: Amy Zhang; Rowan McAllister; Roberto Calandra; Yarin Gal; Sergey Levine
- Venue: ICLR 2021
- Links: [Paper](https://arxiv.org/abs/2006.10742v2) · [PDF](https://arxiv.org/pdf/2006.10742v2)
- Tags: Bisimulation, Reward-conditioned, Invariance, DBC
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

報酬と将来の挙動が似た状態を近づけ、背景の変動に強い制御表現を学ぶDBCを提案。画素再構成を使わない抽象化だが、どの情報を残すかは対象タスクの報酬に依存する。

**主な貢献**

報酬差と遷移分布の差から定義するbisimulation距離を、エンコーダの潜在距離へ対応付ける。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### Bootstrap your own latent: A new approach to self-supervised Learning

- ID: `WAM-0005`
- Published: 2020-06-13 · Updated: 2020-09-10
- Authors: Jean-Bastien Grill; Florian Strub; Florent Altché; Corentin Tallec; Pierre H. Richemond; Elena Buchatskaya; Carl Doersch; Bernardo Avila Pires; Zhaohan Daniel Guo; Mohammad Gheshlaghi Azar; Bilal Piot; Koray Kavukcuoglu; Rémi Munos; Michal Valko
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2006.07733v3) · [PDF](https://arxiv.org/pdf/2006.07733v3) · [Code](https://github.com/google-deepmind/deepmind-research/tree/master/byol)
- Tags: Foundation, Encoder, Anti-collapse, EMA, BYOL
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

負例を使わずに画像特徴を学ぶBYOLを提案した研究。オンライン側と目標側の非対称な更新は、後続の潜在予測学習の安定化を考える基礎になる。行動条件付き世界モデルではない。

**主な貢献**

オンライン予測器に別ビューの目標表現を予測させ、目標ネットワークをオンライン重みの移動平均で更新する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: Apache-2.0 code; weights CC-BY-NC 4.0; source: https://github.com/google-deepmind/deepmind-research/tree/master/byol.
