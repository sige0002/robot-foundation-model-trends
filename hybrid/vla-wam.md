<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# Hybrid / vla-wam

[← hybrid](README.md) · [CSV master](../papers.csv)

62 records · Published date 降順（同日 ID 降順）

### DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models

- ID: `HYBRID-0297`
- Published: 2026-12-31
- Authors: Junyu Zhang; Mingtong Zhang; Runpei Dong; Xialin He; Edison Zhu; Yuchen Zhou; Saurabh Gupta; C. Karen Liu; Dhruv Shah; Huan Zhang; Jiayuan Mao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.51192) · [PDF](https://arxiv.org/pdf/2612.51192) · [Project](https://projects.thelabone.org/dreamone/)
- Tags: video-dreaming, test-time-adaptation, self-reward, WAM
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

統合WAMが未見指示の未来動画を生成し、映像理解で選別した成功候補動画だけを実行時微調整に使う。

**主な貢献**

追加行動実演や物理interactionを要求せず動画のみの学習で未知課題制御を改善する。simとFrankaで検証、映像成功判定は物理結果と別。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 著者公式projectページ確認。 未確認の実装・重み・実装ライセンスはunknown。 公式projectの https://github.com/jyzhang1208/DreamOne はREADME・assetsのみ、code公開準備中。実装・重み未確認。 独立追試なし。

### ICLDuo: Dual-System Robotic In-Context Learning via Human-to-Robot Video Translation

- ID: `HYBRID-0289`
- Published: 2026-12-30
- Authors: Ziyu Wei; Ziqin Wang; Liyao Wang; Yulu Gao; Bo Wang; Zhigang Li; Si Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48670) · [PDF](https://arxiv.org/pdf/2612.48670)
- Tags: ICLDuo, human-video, reference-video, dual-system
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人のデモ動画を現在のロボット場面に整合した参照動画へ翻訳し、別の実行器が参照と現観測から未来画像・動作chunkを共同予測する。

**主な貢献**

人・ロボット対動画とロボット行動付き動画を分けて訓練。未見RoboTwin7タスク60.05%、最強比較+13.10pp、実機3タスクでも比較評価。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Do Successful World Model Rollouts Survive Action Replay? A Paired Analysis of Vision-Language-Action Policies in LIBERO

- ID: `HYBRID-0284`
- Published: 2026-12-29
- Authors: Bojun Long; Zonghao Yan; Xuanlu Zhao; Zhonghao Sun; Hanbo Ma; Liuhaichen Yang; Ningwei Bai; Zezhi Tang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47436) · [PDF](https://arxiv.org/pdf/2612.47436)
- Tags: WoVR, action-replay, visual-reward, LIBERO, counterfactual
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

世界モデルの画像を観測するVLAが生成した行動列を同じ初期状態のシミュレータで再生し、画像評価の成功と実行可能性を分離する。

**主な貢献**

WoVRで選択された4500列のうち視覚評価成功3207件中865件（27.0%）が再生失敗。その865初期状態から実観測feedbackを用いた同方策の成功71.3%。固定列の妥当性と閉ループ能力は異なる。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。 HTML表1を確認。視覚判定成功例中の条件付き再生失敗率。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Selection Regret: Validating Automatic Evaluators for Robot Policies

- ID: `HYBRID-0283`
- Published: 2026-12-29
- Authors: Dongda Li; Senem Velipasalar
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47170) · [PDF](https://arxiv.org/pdf/2612.47170) · [Code](https://github.com/dongdongbh/selection-regret)
- Tags: selection-regret, evaluation, policy-selection, uncertainty
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

方策評価器の順位相関ではなく、実際に選ぶ方策と人間基準の最良方策との性能差・不確実性を報告する。

**主な貢献**

ArmnetBenchで相関+0.52と+0.43でも選択損失0対12.5成功率ポイント。RoboArena5,106 episodeで外部カメラ条件の正相関評価器は最良または僅差2位。評価器一般への保証ではない。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 HTML https://arxiv.org/html/2612.47170 の関連評価・表または本文を確認。 公式Gitツリーに実装を確認、MIT実装ライセンス（https://github.com/dongdongbh/selection-regret/blob/HEAD/LICENSE）。 src/、scripts/、評価データ等。外部評価器重みとは別。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### TCR-ARM: Tactile Context Representation and Action Refinement for Contact-Rich Robotic Manipulation

- ID: `HYBRID-0279`
- Published: 2026-12-29
- Authors: Shilin Zhu; Xincheng Yang; Haonan Jiang; Hang Sheng; Jingyi Wu; Boyan Li; Qingdong Xu; Chengpeng Quan; Zhengxue Cheng; Daolin Ma
- Venue: ICLR 2027（arXiv記載）
- Links: [Paper](https://arxiv.org/abs/2612.46047) · [PDF](https://arxiv.org/pdf/2612.46047)
- Tags: TCR-ARM, tactile, contact-context, adaptive-refinement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

共有触覚encoderから、未来潜在予測とVLMの持続コンテキスト、手先画像tokenへの条件付き局所修正を分ける。

**主な貢献**

触覚なし・コンテキストのみ・全触覚の訓練経路を切替。1,500時間事前学習＋各100デモで実機6接触課題70.3%、最強比較より15.9ポイント高い。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### From VLA to WAM: Rethinking Hardware Architecture Design for Embodied AI

- ID: `HYBRID-0275`
- Published: 2026-12-27
- Authors: Zeyu Guo; He Zhu; Yihang Fu; Yilai Chen; Hao Lou; Zihan Liu; Anbang Wu; Han Zhao; Tianrui Ma; Yuhui Hao; Yiming Gan; Yinhe Han; Quan Chen; Jingwen Leng; Yu Feng; Minyi Guo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.43411) · [PDF](https://arxiv.org/pdf/2612.43411)
- Tags: edge, hardware-characterization, memory-bandwidth, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

Jetson AGX OrinとThorで6種のVLA、9種のWAMの推論を計測し、主要演算のメモリ転送制約を解析する。

**主な貢献**

時間相関を利用した計算削減がメモリ転送量を増やす懸念を示し、3D積層ハードウェアの設計方向を論じる。提案チップの実装実証ではない。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 HTML https://arxiv.org/html/2612.43411v1 Fig.1–5の推論方式・測定対象と段階/演算子ごとの計測を確認。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### DexTacMimic: Toward Long-Horizon Dexterous Manipulation via Touch World Modeling

- ID: `HYBRID-0273`
- Published: 2026-12-27
- Authors: Yibiao Hu; Haoyu Zhao; Xudong Wang; Weiguang Zhao; Xun Xu; Ziyi Ye; Hong Han; Zuxuan Wu; Shuicheng Yan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.43260) · [PDF](https://arxiv.org/pdf/2612.43260) · [Project](https://hybdxxw.github.io/DexTacMimic/)
- Tags: tactile, contact-history, dexterous, slip
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

手掌・指先の法線力とせん断力で動作を逐次修正し、触覚世界モデルの階層表現で把持の安定性と次の部分目標を推定する。

**主な貢献**

DexMimicGen6タスクの摩擦変化・遮蔽を含む評価で55.0%対再帰BC51.9%。合成遮蔽学習時64.7%対59.7%。実機一般化は未確認。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。 公式project到達確認。 公式Codeリンク先はprojectサイトのHTML/画像のみ、学習実装の確認には至らずunknown。 未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### DexWAR: Reliable Dexterous Manipulation via World Model-Guided Action Refinement

- ID: `HYBRID-0270`
- Published: 2026-12-25
- Authors: Changhong He; Xuetao Xing; Zhibo Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41909) · [PDF](https://arxiv.org/pdf/2612.41909)
- Tags: torque, dexterous-manipulation, action-refinement, failure-aware
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

手先の接触状態を画像だけで識別しづらい問題に対し、VLAの候補動作に対する将来の視覚特徴とトルクを同時予測する。

**主な貢献**

共通の開始状態から成功・失敗した軌跡で評価器を学習し、その勾配で行動列のみを更新。実機産業組立の平均41.5%（基礎方策比14.5ポイント増）、産業DexJoCo2シミュレーションは今後の報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### WAM Beats VLA on Most Tasks in a Controlled Comparison

- ID: `HYBRID-0267`
- Published: 2026-12-24
- Authors: Ying Wu; Boxuan Dong; Heshuai Li; Xuanchen Liu; Yuanhao Guo; Junyi Hu; Weijia Wu; Zhenxiong Tan; Weihao Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41454) · [PDF](https://arxiv.org/pdf/2612.41454) · [Code](https://github.com/iPPLab/WAM-vs-VLA)
- Tags: controlled-comparison, Q-VLA, W-WAM, future-video-supervision, Fast-WAM
- Model size: Qwen3-VL-8B; Wan2.2-TI2V-5B + frozen UMT5-XXL 5.7B; 638M action expert
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

同設計の638Mフロー動作専門器をQwen3-VLとWan動画基盤に組み合わせてデータ・学習日程を揃える比較。標準W-WAMは動画予測を訓練時だけ利用する。

**主な貢献**

114タスクでW-WAM 62勝・20同点、摂動下の差拡大を報告。動画教師の除去と将来tokenへの推論時参照を別比較。バックボーン事前学習を完全に一致させた比較ではない。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公式JAX学習・評価コードMIT: https://github.com/iPPLab/WAM-vs-VLA/blob/main/LICENSE 。HFでQ-VLA/W-WAMのOrbax manifestおよびparams dataファイルの存在確認: https://huggingface.co/ipplab/WAM-vs-VLA 。モデルカードlicense欄未確認、基盤モデル条件別。 HTML表1・4–6・11・S24: 標準LIBERO 97.30 vs96.25、Plus71.05 vs64.62、Pro43.55 vs34.47。実機4タスク各25試行78/100 vs72/100、外部π0.5は93/100。背景摂動39.41 vs79.37と逆転。1.5倍data Plusでは動画共学習なし73.04、標準87.17、Joint90.31、offline 32動作平均83.25→399.91ms。

### Hi-H2H: Human Motion Mid-Training for Data-Efficient Humanoid Learning

- ID: `HYBRID-0265`
- Published: 2026-12-24 · Updated: 2026-12-29
- Authors: Ming Yang; Lulu Tang; Zhaowei Lu; Xin Deng; Hao Ji; Jingming Wu; Siyu Chen; Xinrun Xu; Yibo Peng; Ziluo Ding; Zhiyuan Xu; Jian Tang; Tiejun Huang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40758) · [PDF](https://arxiv.org/pdf/2612.40758)
- Tags: Hi-H2H, human-motion, mid-training, humanoid, wearable
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人間の一人称映像・全身・手動作を同期取得し、事前学習と実機後学習の間に対象タスクの人間データで中間学習する。

**主な貢献**

人姿勢、ロボット関節目標、シミュレータ追跡を比較。5長期タスクでGR00T84%、FasterWAM76%、実ロボット教示時間最大66.7%削減と報告。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 2026-12-30再確認: v2（2026-12-29）の正式書誌・版履歴・要旨確認。 改訂要旨の数値と手法は既存記述と整合。コード・重みは未確認。

### GRAM: Geometric Relational Action Model for Robotic Manipulation

- ID: `HYBRID-0263`
- Published: 2026-12-24
- Authors: Yingji Zhong; Xiaoji Zheng; Xiaoyang Guo; Xiaoyu Yue; Jiawang Bai; Jiacheng Wei; Yixiao Ge; Dan Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40603) · [PDF](https://arxiv.org/pdf/2612.40603) · [Project](https://xpeng-robotics.github.io/gram/)
- Tags: GRAM, geometric-relations, inverse-dynamics, spatial-generalization, RoboCasa-Geom
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

将来画像へのショートカット依存を抑えるため、操作対象間の幾何特徴を個別に表現し、それらの関係から動作候補を生成するモデル。

**主な貢献**

横位置・奥行き・高さを統制するRoboCasa-Geomを設け、組合せ・外挿の空間汎化と実機での幾何推論を評価。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。一次資料リンク先の公式projectを確認。 公式projectのCode欄は無効で実装未確認、重み・ライセンス未確認。

### O2RFlow: Object-to-Robot Flow for Embodiment-Agnostic One-Shot Imitation from Human Video

- ID: `HYBRID-0260`
- Published: 2026-12-23
- Authors: Pavan Mantripragada; Tszyu Mickey Lin; Sehaj Singh; Cornelia Fermüller; Yiannis Aloimonos
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39984) · [PDF](https://arxiv.org/pdf/2612.39984) · [Project](https://O2RFlow.github.io)
- Tags: O2RFlow, object-flow, human-video, cross-embodiment, one-shot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

単一人間動画の物体の動きを新しいシーンに転写し、その物体変化を生むロボット表面の移動を予測する模倣法。

**主な貢献**

手と物体が常に剛体的に動く仮定を緩め、身体固有の関節動作ではなく表面flowを用いる。学習データにないロボットで剛体・関節・変形物体を評価。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。一次資料リンク先の公式projectを確認。 公式projectのCode欄が無効。公開実体未確認、重み・実装ライセンス未確認。

### Intuit-WAM: A World Action Model with Intuition as the First Step of Imagination

- ID: `HYBRID-0259`
- Published: 2026-12-23 · Updated: 2026-12-31
- Authors: Haoyi Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39582) · [PDF](https://arxiv.org/pdf/2612.39582)
- Tags: Intuit-WAM, mixture-of-experts, adaptive-compute, uncertainty
- Model size: 0.08B excluding text encoder (per-suite or unified)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

最初のdenoise stepの経験平均を物体相対の直観記憶として使い、観測と予測の不一致から視点の重み・物体frameを更新して、必要な場合だけ後続想像を実行する。

**主な貢献**

v2表1：LIBERO-Plus変化1518課題で98.1%対9公開WAM67.9–94.8%、RTX4090判断median30ms。1モデル全40課題は97.2%/32ms、LIBERO-PRO移動物体75.7%は別条件。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿・v2改訂日・正式タイトル・要旨及びHTML表1などを確認（2027-01-01）。v2でタイトルと手法・数値を大幅改訂、v1の数値は置換。表1比較は同じ1518変化課題を著者実行、全10030件とは区別。公開実装・重み・実装ライセンス未確認。

### Ego2Dex: Learning Dexterous Manipulation through Shared Human-Robot Hand Latents

- ID: `HYBRID-0258`
- Published: 2026-12-23
- Authors: Qingyu Fan; Yong Wang; Lei Zhou; Jinkun Hao; Tianyu Wang; Yanhong Zeng; Kecheng Zheng; Xing Zhu; Yujun Shen; Zuxuan Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39252) · [PDF](https://arxiv.org/pdf/2612.39252) · [Code](https://github.com/robbyant-research/Ego2Dex) · [Project](https://robbyant-research.github.io/Ego2Dex/)
- Tags: Ego2Dex, human-robot-latent, dexterous-hand, action-decoding
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unavailable / open-source

**概要（日本語）**

人手姿勢と各ロボットハンドの関節配置を自己再構成・対応教師で共有潜在へ写像し、手首相対動作と手潜在を未来画像潜在と共同予測する。

**主な貢献**

身体固有デコーダと人手枝により複数の巧緻ハンドを結ぶ。シミュレーションベンチマークと実機操作で評価。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。一次資料が案内する公式projectの到達確認。 公式src/ego2dex、独自コードApache-2.0: https://github.com/robbyant-research/Ego2Dex/blob/main/LICENSE 。READMEは専用重み未公開と明記。外部基盤重みと区別。

### ReCycle: Training Visuomotor Diffusion Policies on Unlabeled Data with Cycle-Consistency

- ID: `HYBRID-0256`
- Published: 2026-12-23
- Authors: Aniket Roy; Yichi Zhang; Van Thanh Le; Sriram Narayanan; Rajnish Gupta; Ziyu Jiang; Yu-Kai Huang; Zaid Tasneem; Manmohan Chandraker
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38769) · [PDF](https://arxiv.org/pdf/2612.38769)
- Tags: ReCycle, action-free-video, cycle-consistency, latent-action
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

共同分布の方策・順動力学・逆動力学を結ぶ潜在動作一貫性を利用し、動作ラベルのない動画を方策学習へ取り込む。

**主な貢献**

未見身体の実現不能遷移と教師勾配の競合に対しスロット混合・段階学習・再重み付けを導入。推論変更なしで複数モデルを比較。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Predicting What Matters: Calibrated Action Risk for Accepting Latent Forecasts in Dynamic Robot Manipulation

- ID: `HYBRID-0255`
- Published: 2026-12-23
- Authors: Rafael Miguel Andrade Costa; Isidora Paz Valenzuela Mella; Arnav Prithvi Chatterjee; Beatriz Leonor Figueiredo Matos; Jason Scott; Lukas Matthias Reinhardt; Mariana Isabel Cifuentes Robledo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38688) · [PDF](https://arxiv.org/pdf/2612.38688)
- Tags: action-risk, latent-forecast, dynamic-manipulation, calibration
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

潜在未来予測を採用する基準をトークン一律の分散から、固定VLAの動作誤差予測に変える。許容リスクを超えれば予測を打ち切る。

**主な貢献**

OpenVLAの12シミュレーション動的設定で同じ期限・上限の分散基準より6.8ポイント高い成功、静止場面では0.6ポイント低下。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML 手法・実験節確認。高動作誤差分類AUROC0.71→0.79。誤差とタスク成功は別指標、6.8ppのpaired95%区間3.2〜10.4。同じ政策・将来予測器を使用。

### HIVE: History-Initialized Visuomotor Evolution with a Compact Visual Bottleneck for Robotic Manipulation

- ID: `HYBRID-0253`
- Published: 2026-12-23
- Authors: Boyang Cai; Shihang Weng; Qiwei Liang; Zhengtu Liang; Xiangyu Chen; Wenjie Zhang; Yu Yan; Jiawei Li; Xinping Huang; Renjing Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38369) · [PDF](https://arxiv.org/pdf/2612.38369)
- Tags: HIVE, flow-matching, ACVB, history-initialization
- Model size: ACVB 28.5M
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

過去の動作と視覚結果から初期値を作り、未来動作と視覚潜在を共同生成する。DINOv3パッチを操作中心の少数トークンへ圧縮。

**主な貢献**

RoboTwin 18タスクで6ステップ版は動作単独版より12.06ポイント高く、同条件の10ステップノイズ初期化版比でチャンク推論遅延56.3%削減と報告。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML §4.2–5.7確認。ACVB 28.5Mは圧縮器で方策全体ではない。著者8動作チャンクの遅延比較、RoboTwinと実機条件は別。

### Exo-UMI: An In-the-Wild Robot Teaching System with Exoskeleton Tracking and the Action-Conditioned Tactile Expert

- ID: `HYBRID-0250`
- Published: 2026-12-23
- Authors: Pengyu An; Yancong Wei; Yu Zhang; Sicheng Liu; Kangkang Dong; Houde Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38187) · [PDF](https://arxiv.org/pdf/2612.38187)
- Tags: Exo-UMI, tactile, demonstration, action-conditioned-touch
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

外骨格位置計測と薄型触覚センサを備えた可搬教示器を用い、視覚・動作・接触を同時に収集する。

**主な貢献**

触覚なし計画から期待接触を予測し、実測との差で未送信動作を有界修正。30cm範囲の平均位置誤差3.6mm、実験の軟質積み重ね65%から90%。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML §III–Vと図4: stage2ではVLM/action expert凍結、実測触覚を先読み入力に混ぜず、差を残差補正へ入力。力学の直接計測とは区別。

### PipeKV: Low-Latency Inference for Flow-Matching Robot Policies via Progressive KV Refresh

- ID: `HYBRID-0246`
- Published: 2026-12-22
- Authors: Di Wu; Xiaohui Wang; Rongtian Shen; Lihao Shang; Zhiwei Feng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.37657) · [PDF](https://arxiv.org/pdf/2612.37657) · [Project](https://wu-didi.github.io/PipeKV/)
- Tags: PipeKV, flow-matching, KV-cache, latency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

古い観測のKVで行動生成を先に開始し、新観測のKVを段階的に反映することで知覚と生成を並行化する。

**主な貢献**

混合KVを訓練で再現しπ0.5でLIBERO96.45%・時間27.9%減、Fast-WAMでRoboTwin2.0成功91.06%・26.6%減、実機動的条件も評価。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公式projectの到達を確認。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Scaling Reinforcement Learning in World Models for Generalist Embodied Agents

- ID: `HYBRID-0245`
- Published: 2026-12-21 · Updated: 2026-12-28
- Authors: Zhilong Zhang; Yihao Sun; Longfei Li; Hao Luo; Da Peng; Yucheng Wang; Guanghao Li; Juncheng Mu; Heyuan Yao; Yang Yu; Ceyuan Yang; Qian Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.35592) · [PDF](https://arxiv.org/pdf/2612.35592)
- Tags: Omni, world-model-RL, task-construction, PPO
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人間の一人称動画・UMI・実機軌跡から多視点の行動条件付き世界モデルを適応し、既存動画からタスク候補を生成・検証する。

**主な貢献**

世界モデル内の並列ロールアウトでVLAをPPO更新する。著者は1024タスク・16384初期シーンへの拡張で未見実機228タスクの成功率41.58→70.70%と報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 2026-12-24再確認: v2要旨はv1と一致。著者の228実機タスク結果は維持、本文詳細の変更は未評価。 2026-12-29再確認: v3改訂履歴・要旨確認。実機228未見タスク41.58→70.70%の記載は維持、本文差分未検証。

### Boosting Compositional Generalization in VLAs with World Understanding from JEPA

- ID: `HYBRID-0241`
- Published: 2026-12-21
- Authors: Miao Jin; Xin Zhou; Zhaoyang Shi; Xinzhu Dong; Wuxuan Gong; Chen Wei; Xiaobo Liu; Guoping Du; Jitong Huo; Pengbo Wang; Weiran Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.33834) · [PDF](https://arxiv.org/pdf/2612.33834)
- Tags: JEPA, compositional-generalization, action-expert
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画事前学習JEPAの状態特徴を凍結π0.5の行動専門部へ接続する。

**主な貢献**

RoboCasa365では単一スキルに対する改善と組合せへの改善は一致せず、JEPAの直接action expert条件付けで組合せ成功が基準比約4倍。シミュレーション評価。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### NaviWAM: Coupled World-Action Prediction for Embodied Navigation

- ID: `HYBRID-0238`
- Published: 2026-12-18
- Authors: Lu Yue; Jiahang Liu; Siyuan Li; Pengju Tian; Qi Su; Zirui Zhou; Tianyu Xu; Minghan Li; Wenbo Cui; Zhiyong Wang; Ruochen Xu; Feitian Zhang; Zhizheng Zhang; He Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30565) · [PDF](https://arxiv.org/pdf/2612.30565)
- Tags: navigation, next-frame-features, unlabeled-video
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

長い画像履歴と言語を使う移動軌道モデルを、次フレーム特徴予測と共同学習する。

**主な貢献**

軌道ラベルのない動画からも学習し、推論時には動画を生成しない。RxR-CEのSR/SPL 63.6/52.5は動画追加後の条件。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### DexPrism: Decoupling Demonstration Futures into Latent Anticipation and Flow Correction for Dexterous VLAs

- ID: `HYBRID-0236`
- Published: 2026-12-18
- Authors: Zhibo Zhang; Dongming Han; Changhong He; Jiahao Xie; Si Liu; Huaxia Xia; Xuetao Xing
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29869) · [PDF](https://arxiv.org/pdf/2612.29869)
- Tags: dexterity, V-JEPA-2, privileged-distillation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

デモの将来特徴・物体状態を教師信号に使い、OpenPI π0.5を多指操作に適応させる。

**主な貢献**

未来を見た場合のフロー速度差を残差アダプタへ蒸留。実行時には未来特徴・予測器・特権状態が不要。DexJoCo 11課題の物体ランダム化で52.0→62.6%はシミュレーション。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### Real-Time VLAs with World Model Foresight

- ID: `HYBRID-0216`
- Published: 2026-12-10 · Updated: 2026-12-11
- Authors: Kangye Ji; Lei Bai; Huanan Liu; Ye Li; Hanyun Cui; Liuyang Song; Chenglei Wu; Hongbo Zhang; Yuan Meng; Zhi Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17132) · [PDF](https://arxiv.org/pdf/2612.17132) · [Code](https://github.com/ky-ji/WM4VLA) · [Project](https://wm4vla.github.io/)
- Tags: WM4VLA, asynchronous-inference, horizon-conditioning, observation-freshness
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

実行中の残りコマンドから次の行動列を開始する時点の観測を予測し、それをVLAの入力にする。

**主な貢献**

予測時間の長さを条件として中間フレームを省き、観測時刻と行動開始時刻のずれを抑える。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv書誌・版履歴確認。本文§4–6確認。RTX 4090で31.3 msは世界予測経路の測定で、VLA全体や実機応答ではない。動くコンベヤ上のピックも評価。Meta-Worldの世界モデルと方策ファイル一覧を確認: https://huggingface.co/Kerwin0001/WM4VLA 。重みの条件はコードと別、未実行。 実装Apache-2.0: https://github.com/ky-ji/WM4VLA/blob/main/LICENSE 。 12/12公式プロジェクトを確認。モデルリポジトリの12/12更新は論文リンク追加で、追加重みではない。 12/14にarXiv v2の改訂日を確認。v1/v2でタイトル・著者・要旨に変更なし。比較した本文段落では冒頭の所属・リンク表記のみ変更。

### Genius-Holo: Unified Robot Learning with Semantic World Prediction

- ID: `HYBRID-0211`
- Published: 2026-12-09
- Authors: Jianyu Wang; Qian Ye; Xinlin Wang; Siran Xianyu; Zhen Wang; Lu Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.15208) · [PDF](https://arxiv.org/pdf/2612.15208)
- Tags: semantic-world-prediction, temporal-autoencoder, mixture-of-transformers, video-action
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

時間整合な再構成と視覚意味特徴を一緒に学ぶ潜在を導入し、理解・世界予測・行動生成を統合する。

**主な貢献**

理解側で言語と観測の条件をまとめ、生成側で未来映像と行動を個別または同時に予測。LIBERO、RoboTwin、実機で検証。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML手法を確認。リンクが崩れた書誌抽出文字列はURLとして採用しない。

### WorldBind: Binding Intent and Consequence for Vision-Language-Action Policies

- ID: `HYBRID-0200`
- Published: 2026-12-07
- Authors: Wang, Lurui; Cheng, Yongkang; Xu, Can
- Venue: arXiv（著者記載：WACV 2027 Applications Track採択）
- Links: [Paper](https://arxiv.org/abs/2612.10297) · [PDF](https://arxiv.org/pdf/2612.10297)
- Tags: semantic-plan, latent-consequence, motion-prior, control
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLMの意味的な計画と、真の将来観測で監督された状態変化の潜在表現を、動作生成の内部で組み合わせる。

**主な貢献**

将来画像の追加レンダリングを実行時の前提にせず、予測される結果を動作設計に結び付ける。LIBEROとUR5eの描画で評価。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実行可能な学習済み重みは未確認。

### Bridge-WAM: Bridging Predictive World Modeling and One-Step Vision-Language-Action Control

- ID: `HYBRID-0199`
- Published: 2026-12-07
- Authors: Zhang, Yan; Dong, Zhiqiang; Xu, Rongjian; Li, Kun; Wu, Guoqiang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.10340) · [PDF](https://arxiv.org/pdf/2612.10340)
- Tags: meanflow, one-step-control, predictive-supervision, LoRA
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

適応時は入力観測を共有する画像側と行動側で、将来潜在特徴と行動を学ぶ。将来情報は行動側に直接入れず、推論時は画像予測枝を外す。

**主な貢献**

MeanFlowの区間速度で1回の動作生成を可能にする。著者のRTX 3090上のLIBERO比較では、LoRA版π0.5の10ステップと比較して174.471 ms対526.721 ms（中央値）。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実行可能な学習済み重みは未確認。

### AnyWM: One World Model Reads Any VLA's Trajectory to Anticipate Hidden Motion

- ID: `HYBRID-0196`
- Published: 2026-12-07
- Authors: Chang, Chongkei; Deng, Zhidong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.11135) · [PDF](https://arxiv.org/pdf/2612.11135)
- Tags: occlusion, trajectory-intent, reactive-control, conveyor
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

遮蔽中も動く対象に対し、既存VLAの出力軌道とシーン観測を受けた別の世界モデルが、出現先に間に合うよう動作を生成し直す。

**主な貢献**

内部特徴ではなく出力軌道を共通インターフェースにする。33タスクのPeekabooで6種のVLAを比較し、実機ではコンベヤ上の荷物の選別を評価。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実行可能な学習済み重みは未確認。

### Ψ₀.₁: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation

- ID: `HYBRID-0195`
- Published: 2026-12-03
- Authors: Jing, Hongyi; Wang, Jionghao; Wei, Songlin; Yuan, Weiduo; Heng, Liang; Lin, Haoyi; Fu, Yunwan; Kim, Junsoo; Park, Andrew; Liu, Xiawei; Xu, Muchen; Li, Xin; Wang, Wenping; Huang, Di; Wang, Yue
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06431) · [PDF](https://arxiv.org/pdf/2612.06431)
- Tags: Psi-0.1, future-image-conditioning, whole-body, loco-manipulation, human-assistance
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

時間条件付き世界モデルが生成した未来画像を目標として、VLAから全身の行動を生成する。実機の長時間操作と異なる物体・背景への転移を評価した。

**主な貢献**

現在観測と未来画像の間を埋める可変長行動チャンクを学習し、全身制御器に連続供給する。付録Jのステージ進捗と介助なしのタスク完了は別の指標。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。本文と付録J。既存の機体用データのリンクは専用重みの公開根拠ではない。公開実装・専用重み・実装ライセンス未確認。

### The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences

- ID: `HYBRID-0191`
- Published: 2026-12-03
- Authors: Tuan Van Vo; Anamika J H; Ian Reid
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05956) · [PDF](https://arxiv.org/pdf/2612.05956) · [Project](https://vovantuan1999a.github.io/vicol-project/)
- Tags: ViCoL, view-invariance, consequence-critic, camera-shift
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動条件付き動画モデルが予測する複数カメラの結果を集約し、状態と行動から結果を判定するクリティックを訓練する。

**主な貢献**

見た目ではなく行動の帰結の一致を方策の学習に用いる。推論時に動画生成とクリティックは動かさない。RoboCasaとカメラ変化を与えた実機等で評価。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。 公開実装・重み・実装ライセンスは未確認。

### Next-WAM: Any-to-any World Action Model for Robotic Manipulation

- ID: `HYBRID-0185`
- Published: 2026-12-03
- Authors: Dongming Wu; Xilin He; Yijia Fan; Hangjian Ye; Jiaxu Wang; Ryan Ji; Shuo Jiang; Runwei Guan; Peiwen Sun; Fei Zhou; Chuang Yu; Mingxing Wen; Xiangyu Yue
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05971) · [PDF](https://arxiv.org/pdf/2612.05971)
- Tags: Next-WAM, mixture-of-transformers, subtask-reasoning, future-image-masking
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚履歴からサブタスクの言語指示、未来観測、連続行動チャンクを生成する。理解・生成・行動に独立パラメータを持つ専門器を用いる。

**主な貢献**

行動側から未来画像潜在への注意をマスクし、未来予測を学習に利用しながら、行動推論時の画像生成を省く。LIBERO系のシミュレーションと実機操作を評価した。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXivのv1投稿履歴・要旨・HTML本文の§3–4を確認。v1に実装・重みを公開予定と記載。公開物とライセンスは未確認。

### Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation

- ID: `HYBRID-0181`
- Published: 2026-12-01
- Authors: Hao, Shuyang; Liu, Shuaijun; Zhang, Chenglong; You, Feiyang; Su, Ningxin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.01845) · [PDF](https://arxiv.org/pdf/2612.01845)
- Tags: skill-conditioned, geometry, world-tokens
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

予想する高レベルのスキルに応じて、複雑な操作に必要な局所の物理変化を予測する。予測した潜在状態を連続制御に渡す。

**主な貢献**

スキル条件付きの潜在ボトルネックを、多段の運動追跡と局所3Dレンダリングの教師で制約する。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### ReCal-VLA: Sample-Efficient VLA Reinforcement Learning via Replay-Calibrated World-Model Mixing

- ID: `HYBRID-0177`
- Published: 2026-11-30
- Authors: Xiaowen Chang; Haoming Xu; Yiqi Deng; Yaqing Xu; Xiurui Guo; Wenchao Xue; Jiafeng Xu; Hao Dong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.41252) · [PDF](https://arxiv.org/pdf/2611.41252) · [Code](https://github.com/zhaChang2/ReCal-VLA) · [Project](https://zhachang2.github.io/ReCal-VLA-page/)
- Tags: grpo, world-model-rl, replay-calibration, sample-efficiency
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

実環境と学習済み世界モデルからのロールアウトを併用してVLAを後学習し、モデル誤差への過適応を抑える。

**主な貢献**

保存済み実環境行動を世界モデルで再生し、両者のGRPO advantage間の回帰から、モデル側の勾配重みと次段階の環境サンプリング率を別に決める。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML手法、実装ツリーとREADMEのApache-2.0を確認。パッチ対象は元のライセンスに従う。学習済み重みは未確認。

### DINO-WAM: What Matters for Compact World-Action Learning in Visual Feature Space

- ID: `HYBRID-0176`
- Published: 2026-11-30
- Authors: Davood Soleymanzadeh; Zuoxu Wang; Zhiyuan Zhang; Zhiwen Fan; Yu She; Xiao Liang; Minghui Zheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.41489) · [PDF](https://arxiv.org/pdf/2611.41489) · [Project](https://davoodsz.github.io/DINO-WAM.github.io/)
- Tags: compact-wam, dino, flow-matching, future-feature-supervision
- Model size: 0.4B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

小型の操作方策で事前学習済み視覚特徴を予測対象に使い、特徴・視点・時間密度・行動との結合を比較した。

**主な貢献**

構造化注意マスクで未来予測を補助課題にし、近未来を密に絶対特徴で監督する構成を評価。著者の実機解体比較は行動のみ68.3%に対し79.2%。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML実験・実機条件および公式プロジェクトを確認。配布リンクはcoming soon。

### X-World: Transferring Video Priors to Cross-Embodiment Robot Control

- ID: `HYBRID-0168`
- Published: 2026-11-25
- Authors: Chun Gu; Xiaofei Wei; Yiming Chen; Juntong Zhang; Li Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33914) · [PDF](https://arxiv.org/pdf/2611.33914) · [Project](https://logosintelligencelab.github.io/X-World/)
- Tags: video-priors, flow-matching, action-chunk, cross-embodiment
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人とロボットの動画で事前適応した動画モデルを使い、言語で指定された操作の行動チャンクを生成する。

**主な貢献**

動画モデルの隠れ状態をQ-Formerで圧縮し、身体別の状態・行動投影を備えた共有flow-matchingヘッドに渡す。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §3.1–3.4 を確認。著者サイトは別副題の同著者版。公式GitHubはサイトと原稿および素材整形スクリプトで、方策実装・重みの公開を確認できず。

### Aegis-VLA: Reliability-Gated Action Refinement via a Trajectory World Model for Dynamic Object Manipulation

- ID: `HYBRID-0165`
- Published: 2026-11-25
- Authors: Lennox Wei; Jiaqi Yao; Shixin Sun; Yuanzheng Zhang; Jianhua Han; Meng Tian; Shaohui Liu; Wangmeng Zuo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33993) · [PDF](https://arxiv.org/pdf/2611.33993)
- Tags: Aegis-VLA, trajectory-world-model, reliability-gate, dynamic-manipulation
- Model size: 2.45M additional trainable parameters
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

対象が動き続ける操作で、未来の軌道からVLA行動の補正を提案し、必要な箇所だけ適用する。

**主な貢献**

履歴のみと元行動条件付きの手先予測の差から補正を作り、不確実性や接近度を使うゲートが棄却した場合は元行動を保持する。

**確認記録**

- Checked: 2026-11-27 · Review: verified
- arXiv書誌・公式PDFリンク・HTML §III–IV。DOMシミュレーションで著者再現DynamicVLAと比較。約2.45Mは追加学習パラメータ。

### JEPA-ICL: Progress-Aligned Latent Plans for In-Context Robotic Manipulation

- ID: `HYBRID-0170`
- Published: 2026-11-23
- Authors: Tingjun Dai; Jianxiang He; Mingfei Han; Qihao Yu; Longtao Jiang; Changlin Li; Minghao Jin; Zhihui Li; Xiaojun Chang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.30516) · [PDF](https://arxiv.org/pdf/2611.30516)
- Tags: JEPA, in-context, progress-alignment, latent-planning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

サブタスク完了までの状態列をJEPA特徴空間で予測し、進行状況に合う実演の区間を探して操作に利用する。

**主な貢献**

同じ潜在計画を行動生成と実演の進捗照合に使い、実演から得た文脈を計画・行動を出す共有方策の学習へ返す。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §3.2–3.4 を確認。公開実装、重み、実装ライセンスは未確認。

### CauSyncVLA: Causal Latent World Modeling for Asynchronous Robot Control

- ID: `HYBRID-0155`
- Published: 2026-11-19 · Updated: 2026-11-19
- Authors: Xu Pan; Chubin Zhang; Xingrui Yu; Runmin Lan; Zihao Wang; Wenkai Guo; Bofang Jia; Bo An; Ziwei Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.25667) · [PDF](https://arxiv.org/pdf/2611.25667)
- Tags: asynchronous-control, KV-cache, action-chunk, latent-dynamics
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

遅れて届く画像と、その間に実行した状態・行動履歴から、現在の視覚KV表現を推定する。推定表現を使い実行途中の行動列を更新する。

**主な貢献**

凍結した行動エキスパートの出力を教師にして制御に有用な潜在予測を学び、未実行部分を1ステップで補正する。LIBERO-10で同期10ステップの91.2%に対し93.8%。5.04倍はモデルの再計画処理量で、物理動作速度ではない。

**確認記録**

- Checked: 2026-11-20 · Review: verified
- arXiv v1書誌・§§3,4.5–4.6を確認。公式実装・重み・実装ライセンス未確認。

### Z-sight: Unifying Vision-Language-Action and Latent World Modeling

- ID: `HYBRID-0152`
- Published: 2026-11-18
- Authors: Junjie Ye; Yiqi Zhao; Muchen Xu; Celina Shiyu Wang; Hao Dong; Ruohai Ge; Rong Xue; Benjamin J Kolligs; Aditya Dutt; Sasanka Nagavalli; Nassim A. Samad; Gaurav S. Sukhatme; Jyotirmoy V. Deshmukh; Yue Wang; Yuliang Guo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.24940) · [Project](https://junjieye.com/Z-sight/)
- Tags: latent-foresight, joint-denoising, EMA-teacher, humanoid
- Model size: 3.18B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLMが現在の知覚に使う視覚トークン空間で未来を予測する。未来予測器と連続行動予測器が、推論時に空間トークンと行動チャンクを協調してノイズ除去する。

**主な貢献**

視覚エンコーダの指数移動平均を未来教師にし、未来損失のVLMへの勾配を遮断する。重み固定の推論介入で、行動方策が未来予測の内容と宣言された不確実性に依存することを調べた。

**確認記録**

- Checked: 2026-11-19 · Review: verified
- arXiv v1初稿2026-11-18。論文HTMLの方法・未来介入・推論計測と公式projectを確認。G1は6タスク各10試行で73.3%、109.5msはRTX 4090における30ステップチャンクのプロセス内中央値でありエッジ・総制御遅延ではない。公式projectのコードリンク https://github.com/Jay-Ye/Z-sight は確認時404。コード・重み・実装ライセンスはunknown。

### DRILL: Training World Models to Improve Policies, Not Predict Pixels

- ID: `HYBRID-0149`
- Published: 2026-10-22
- Authors: Zhaolu Kang; Tailong Luo; Lei Wei; Guangyuan Dong; Sihan Liu; Yingjie He; Siheng Wang; Shuaibo Li; Rongchao Zhang; Zhen Tian; Richeng Xuan; Zhichao Hu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.30814) · [PDF](https://arxiv.org/pdf/2610.30814)
- Tags: world-model, policy-utility, reinforcement-learning, GRPO, bilevel-optimization, meta-gradient
- Model size: 方策π0-3B / OpenVLA-7B；既定Ctrl-World 1.2B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLAの想像ロールアウトによる強化学習で、画素予測精度ではなく更新後方策の報酬を高めるよう世界モデルを訓練するDRILL。訪問頻度・優位性・確信度で誤差を重み付けする軽量版VWIと、内部GRPO更新を通じて微分するIMGを比較する。

**主な貢献**

π0-3Bの5シミュレーション環境・5 seedで、IMGはWMPOより平均成功率13.1ポイント、RLVR-Worldより7.9ポイント高い一方、1-step画素MSEは17%悪化と報告する。OpenVLA-7Bでも追加検証。IMGの外側更新には毎回30 simulator rolloutを使い、実機結果はなく、追加計算・メモリ負担がある。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- 2026-10-22 v1。https://arxiv.org/html/2610.30814v1 のSections 5–6およびAppendix Eを確認。見出し比較はπ0-3B・5環境平均で、全数値はsimulation-only。NeurIPS 2026とのarXiv commentのみで採録は独立確認せずvenueはarXiv。Appendix Eのコード/重みはwill be releasedで、現時点の公開実装・適用ライセンス・checkpoint配布URLは未確認。PDFはabsの実hrefのみ検証し未取得。

### UniWALM: Unified World Action Language Model for Embodied Robot Control

- ID: `HYBRID-0145`
- Published: 2026-10-20
- Authors: Rahul Sajnani; Diego Romeres; Mingyuan Zhang; Kai Gao; Carl Qi; Baichuan Huang; Srinath Sridhar; Dylan Randle; Lillian J. Ratliff; Jose Barreiros; Manikantan Nambi; Jeroen Vanbaar
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.28626) · [Project](https://rahulsajnani.github.io/projects/uniwalm/)
- Tags: UniWALM, joint-video-action-language, discrete-language-diffusion, textual-memory, flow-matching-correction, no-video-at-inference
- Model size: Wan2.2 backbone + 1B action DiT + 0.5B language DiT; total unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画・行動・言語を共有attentionの三専門家で共同学習し、次のsubtaskと文章記憶を行動と同期生成するUniWALM。生成文を次stepへ再入力し、外部plannerなしで進捗を保持する。

**主な貢献**

言語を固定条件だけでなく予測対象とし、行動の摂動から復帰するFlow Matching with Correctionを導入。RMBench記憶依存subsetで同backbone FastWAMの13.3%に対し34.5%を報告する。

**確認記録**

- Checked: 2026-10-21 · Review: verified
- 初稿・題名・著者・版履歴をarXiv absで確認（v1=2026-10-20、改訂なし）。https://arxiv.org/html/2610.28626v1 の§3/4、Appendix Cと公式projectを選読。推論時は未来video生成を停止し、言語・行動のみ生成する。RMBenchのvisual memoryは初期anchor1枚で、実機Find-the-Itemは文章記憶のみ。boundary誤検出・誤subtask・把持精度・言語生成の追加遅延が残る。大規模異種データ共同学習は未検証。projectはICRA2027 under reviewで採択とはしない。公式project/題名検索で専用実装・重み・実装licenseは確認できず各unknown。論文licenseを実装へ転用しない。PDF未取得。 2026-10-08〜21の選択増分調査（基礎文献は分類補完の例外）。独立した実行・数値再現なし。

### Vision-Language-Delta-Action: Learning Compact Deltas as Actionable Transition Interfaces for Robotic Manipulation

- ID: `HYBRID-0144`
- Published: 2026-10-19
- Authors: Lingsen Zhang; Wei Li; Jie He; Henghua Zhang; Kai Mo; Shiyong Li; Yanpeng Wang; Rui Shao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.25874) · [PDF](https://arxiv.org/pdf/2610.25874) · [Code](https://github.com/baidu-baige/LoongForge/tree/master/cookbook/loongforge-vlda) · [Project](https://baidu-baige.github.io/LoongForge/projects/vlda.html)
- Tags: VLDA, latent-transition, V-JEPA-2, flow-matching, long-horizon-manipulation, robustness
- Model size: unknown
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

未来画像全体ではなく、タスクに必要な状態変化を表す潜在Deltaを予測し、VLAの行動生成へ接続する。局所変化の選別と大域的な未来整合性を併用し、Deltaを行動空間へ整合させてdenoisingを導く。

**主な貢献**

V-JEPA 2由来の遷移表現と行動生成を結ぶ明示的インターフェース。論文報告ではLIBERO 98.5%、zero-shot LIBERO-Plus 84.5%。実機4タスク・各機体各25試行/taskで、最終checkpoint平均成功率はGALAXEA R1 Lite 73%、AgileX Cobot Magic（付録表ではALOHA）72%。

**確認記録**

- Checked: 2026-10-20 · Review: verified
- arXiv v1初稿2026-10-19を確認。読解深度structured skim、確認範囲: HTML方法§4–5、評価§6、付録A.2–A.3とD.5を構造的に確認。公式projectと公式GitHubでcookbookの学習/evalスクリプトを確認。実装Apache-2.0: https://github.com/baidu-baige/LoongForge/blob/master/LICENSE 。Stage2 LIBERO重み: https://huggingface.co/LoongForge/LoongForge-VLDA-LIBERO （model.safetensors提供をmodel cardで確認、重みの明示的ライセンスは未確認）。HF表示7Bは紙面の部分モデル規模と集計範囲が不明なため総規模はunknown。RoboTwinの62.9%は選定10難タスクであり全50タスク平均ではない。

### What Matters for World Modeling in Vision-Language-Action Models?

- ID: `HYBRID-0143`
- Published: 2026-10-14
- Authors: Qisen Ma; Yixiang Chen; Yuan Xu; Peiyan Li; Jiabing Yang; Kai Wang; Jianhua Yang; Jianlou Si; Jun Huang; Jing Liu; Nianfeng Liu; Yan Huang; Liang Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.19825) · [PDF](https://arxiv.org/pdf/2610.19825) · [Project](https://dylanmqs.github.io/WM-in-VLAs/)
- Tags: world-model-integration-study, implicit-future-alignment, explicit-future-query, MoT-future-expert, external-world-predictor, representation-paradigm-interaction, OOD, few-shot
- Model size: Qwen testbed deployment: 2.608B baseline/Align/Query, 2.952B MoT, 2.994B External; pi0.5 also evaluated
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLAへの世界予測の統合法4種と表現6種を共通学習枠組みで比較する実証研究。Qwen3-VL-2B系とπ0.5を使い、ID/OOD・長期・動的・少数実演・実機で、未来教師と方策構造の組合せを調べる。

**主な貢献**

意味的2D表現の横断的有効性と、表現順位が統合法で反転することを示す。実機4課題・各40試行でaction-only平均45.0%に対し各統合法56.3–73.8%。普遍的な最良構造はなく、backbone比較は規模・encoder・action headも交絡するためpretraining単独の因果効果とはしない。

**確認記録**

- Checked: 2026-10-19 · Review: verified
- 2026-10-06〜19の選択増分調査。本文前にcanonical arXiv/version/DOI alias・正規化/近似題名を既存355件と照合し一致なし。初稿10-14・著者・v1のみの履歴はarXiv absで確認。方法§3、評価§4、計算規模A.6、追加検証B.1/B.5、実機C.6を精読: https://arxiv.org/html/2610.19825v1 。world modelingの範囲は実演軌跡下のtask-conditioned未来表現予測で、一般的な反実仮想simulatorの検証ではない。公式projectはdemoと研究説明のみ、code/weightsリンクは確認できず、実装licenseと重みmetadataはunknown。論文CC BY 4.0から実装licenseを推定しない。 実行・数値再現なし。

### ObjDream: Guiding Vision-Language-Action Models with Object-Level Understanding and Future State Prediction

- ID: `HYBRID-0141`
- Published: 2026-10-14
- Authors: Huailiang Ma; Yuxuan Li; Ziyi Zhao; Xinkai Wang; Mingyu Li; Xinyu Guo; Lifeng Zhu; Aiguo Song; Cewu Lu; Jianhua Sun
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.20223) · [PDF](https://arxiv.org/pdf/2610.20223) · [Project](https://huailiangma.github.io/objdream/)
- Tags: ObjDream, object-centric, object-slots, identity-guided-attention, action-conditioned-dynamics, auxiliary-future-supervision, flow-matching, LIBERO-Plus
- Model size: Qwen3-VL-4B backbone; total unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

物体の持続的な同一性と時間変化する状態を分離したスロットをVLMへ挿入し、同一性に基づく注意制御で操作対象を捉える。行動条件付きの将来物体状態予測を補助学習に使い、flow-matchingで行動列を生成する。推論時の将来状態予測は不要。

**主な貢献**

物体スロット・物体間関係・将来状態の教師信号をVLAへ接続する。画像全体の再構成を伴わない物体レベルの動力学学習を用い、配置や背景等の変化への頑健性を評価する。

**確認記録**

- Checked: 2026-10-16 · Review: verified
- arXiv absの書誌・履歴を確認（v1: 2026-10-14、改訂なし）。HTML §§3–4で物体状態予測は学習時のみ、VLM backboneはQwen3-VL-4B、初期の物体句抽出はQwen3-VL-8Bと確認: https://arxiv.org/html/2610.20223v1 。総パラメータ数は未確認。LIBERO/Plus、RoboTwin 2.0の固定8タスク、実機4タスクで評価し、視点・ロボット初期状態の変化には課題が残る。公式projectがリンクする https://github.com/HuailiangMa/ObjDream はCode coming soon、READMEも実装未公開を明記。紹介用repoを公開実装と扱わずcode\_urlは空欄。重み提供と実装ライセンスは未確認。VLAと行動条件付き物体動力学の結合としてhybrid/vla-wam。確認範囲は初稿2026-10-02〜10-15の選定候補、確認日はJST。

### WAVE-0: Bridging VLA Policies and WAMs with Lightweight Latent Future Prediction

- ID: `HYBRID-0139`
- Published: 2026-10-13
- Authors: Haomin Wang; Anqiong Ji; Ke Wang; Zhongshan Liu; Ru Ying; Ran Zheng; Zhipeng Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.18568) · [PDF](https://arxiv.org/pdf/2610.18568) · [Code](https://github.com/AutoLab-SAI-SJTU/WAVE-0)
- Tags: latent-world-model, future-conditioning, counterfactual-ranking, robot-manipulation, pi0.5
- Model size: 257M (latent world model)
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

事前学習済みVLAに軽量な潜在世界モデルを追加する。257Mパラメータのモデルが潜在行動計画から将来表現を予測し、その表現で動作エキスパートを条件付ける。画像再構成や大規模動画事前学習に依存しない。

**主な貢献**

実ロボット動作に基づく潜在ダイナミクスを反事実ランキングで学習し、予測された将来表現をVLAの動作生成へ直接入力する二段階学習。RoboTwin 2.0、LIBERO、実機操作の評価結果を著者が報告。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- arXiv v1・要旨・PDFリンク: https://arxiv.org/abs/2610.18568 。公式repoにsrc/lerobotと学習/評価スクリプトを確認: https://github.com/AutoLab-SAI-SJTU/WAVE-0 。repoのLICENSEはApache-2.0。READMEに本研究の重みの配布先を確認できずweights=unknown。READMEのHugging Faceリンクは基盤pi0.5/データセットでWAVE-0重みではない。projectページ https://hmwang2002.github.io/release/wave0/ は閲覧エラーのためproject\_url空欄。後日重みとproject URLを再確認。

### ForkCast: Predictive Recovery for Vision-Language-Action Policies via Counterfactual Futures

- ID: `HYBRID-0138`
- Published: 2026-10-13
- Authors: Chenru Wen; Huajian Zeng; Haokai Ding; Jian Kang; Anqing Duan; Dawei Zhou; Dezhen Song; Xingxing Zuo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.18650) · [PDF](https://arxiv.org/pdf/2610.18650)
- Tags: counterfactual-futures, world-model, VLA-recovery, latent-prediction, robot-manipulation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

固定したVLA方策の続行、視点変更、軌道再計画の三候補について、候補条件付き世界モデルが共通時点の潜在的な将来状態を予測する。予測されたタスク進捗を比べ、介入の要否と種類を選ぶ。

**主な貢献**

VLA本体を更新せず、通常続行を含む反事実的な将来予測を同一進捗指標で比較する回復機構。物体滑り・遮蔽を注入したRoboTwin 2.0の5課題で、固定pi0.5のプール成功率13.3%から30.0%へ改善と著者報告。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- arXiv v1・本文の方法/実験・PDFリンク: https://arxiv.org/abs/2610.18650 ; https://arxiv.org/html/2610.18650v1 。要旨にcode will be releasedとあるが公式実装URLを確認できず現時点で未公開。重みとライセンスはunknown。評価は限定されたシミュレーション課題と適応後の実機候補ロールアウトで、未学習の一般安全性は主張しない。後日コード公開を再確認。

### DR-VLA: Learning Human-Like Quadruped Navigation from Egocentric Web Videos via Domain-Invariant Scene Representations

- ID: `HYBRID-0137`
- Published: 2026-10-13
- Authors: Jun Tian; Yingjie Niu; Ruo Chen; Hongyi Lin; Chao Li
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18373) · [PDF](https://arxiv.org/pdf/2610.18373)
- Tags: DR-VLA, quadruped-navigation, EgoLynx, human-video, cross-embodiment, world-model, flow-matching
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

一人称Web動画から四足ロボットへのナビゲーション知識移転を狙い、意味・幾何・関係を表すDISRを介して視覚言語理解、潜在世界予測、flow-matching行動専門家を組み合わせる。EgoLynx-Webで行動ラベルなし事前学習を行い、遠隔操作のEgoLynx-Robotで軌跡予測を学習する。

**主な貢献**

人間動画からの将来シーン表現予測とロボット固有の軌跡生成を分離し、EgoLynx-Robot保留テストではQNS 0.884対比較対象最高0.843を報告。QNSは非反応的リプレイによる擬似閉ループ指標。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- arXiv v1公開2026-10-13 UTC、改訂なし。arXiv要旨・HTMLのタスク定式化、DISR/専門家構成、EgoLynx評価表、QNS定義を確認。QNS約4.9%改善は保留データの擬似閉ループ比較であり、実世界閉ループ成功率ではない。NAVSIM結果はWeb事前学習なしの別訓練。著者公式code/project/重み/実装ライセンスは特定できずunknown。https://arxiv.org/abs/2610.18373 ; https://arxiv.org/html/2610.18373v1

### PLaW-VLA: Predictive Latent World Modeling for Vision-Language-Action Policies

- ID: `HYBRID-0130`
- Published: 2026-10-08
- Authors: Yu Liu; Hetian Guo; Tianlv Huang; Ziyi Cai; Wudi Chen; Hantang Wang; Qiutong Liu; Yingzhi Peng; Wei Han; Peijun Tang; Jianan Wang; Zipei Fan; Zhiyuan Zha; Xuan Song
- Venue: CoRL 2026
- Links: [Paper](https://arxiv.org/abs/2610.12285)
- Tags: predictive-latents, v-jepa-2, causal-attention, long-horizon, video-pretraining
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

π0.5系VLAへ、V-JEPA 2表現空間で将来状態を予測する軽量world expertを結合するPLaW-VLA。履歴・タスク意味・予測潜在状態を構造化causal attentionで行動生成へ接続する。

**主な貢献**

LIBERO平均97.4%、標準LIBEROからzero-shot評価するLIBERO-Plusのtask-weighted成功72.7%。RoboTwin Hard Horizon IIIは67.4%→79.2%で、長期実行の予測文脈を評価した。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.12285 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.12285v1 。§3.2–3.3/4.1–4.3、Tables1–4選読。LIBEROは40課題・各50 rollout・3評価seed、RoboTwinは50課題のhorizon別集計。実機指標は正規化task progressで成功率と混ぜない。72.7%と再構成空間70.93%の差1.77ppは予測空間ablation。コード/重み/実装ライセンスは未確認。要旨の1/19 latencyはハードウェア/工程の追加確認なしに一般化しない。 PDF未取得。

### Rewiring Semantics, Dynamics, and Control: A Simple yet Effective Action-Centric Tri-Stream Transformer

- ID: `HYBRID-0128`
- Published: 2026-10-08
- Authors: Shuang Luo; Yilun Kong; Yunpeng Qing; Yihang Jiao; Zhi Hou; Shunyu Liu; Xiaogang Wang; Dacheng Tao
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.11416)
- Tags: tri-stream-transformer, action-centric-attention, cosmos, joint-dynamics-control
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

π0.5の視覚言語streamとCosmos由来の動画world streamを独立に保ち、行動expertの層ごとのqueryだけが両方を読むACT³。意味と予測dynamicsを行動streamで統合する。

**主な貢献**

行動損失で両context backboneまで更新し、将来予測の補助学習を併用する。相互にcontextを読み合う設計との比較で、action-centricな情報経路と制御の効果を検査した。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.11416 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.11416v1 。§1/3.1–3.3選読。予測潜在contextは学習・推論で同じ生成工程を使い、実演の将来は補助予測教師に限定。VLMとWMを単に同名で併記した分類ではなく実際のVLA/WM結合を確認。評価全表・公開実装・重み・実装ライセンスは未確認で、総合性能順位や汎用速度向上を断定しない。 PDF未取得。

### Juno: Taming Predictive Latents for Vision-Language-Action Models

- ID: `HYBRID-0126`
- Published: 2026-10-07
- Authors: Yuchen Zhu; Chenyi Xu; Yulin Zhang; Gang Xu; Wentao Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09940) · [Code](https://github.com/ZhuYuChenNO1/Juno) · [Project](https://juno-policy.github.io/)
- Tags: JEPA, predictive-latents, world-model, test-time-adaptation, failure-data
- Model size: unknown
- Open-source: unknown
- Code / weights / license: available / unavailable / unknown

**概要（日本語）**

行動条件付きJEPAを、VLAの表現学習・未来状態の教師・配備後の動力学適応で共用する。局所運動をCLS状態へ移す損失と分離した予測枝を使い、失敗を含む遷移で世界モデルを先に適応させてから成功した実行で方策を再整合する。

**主な貢献**

世界モデルの誤較正と方策誤りを分ける二段階適応。SimplerEnv60.9→68.5%、追加rolloutによるoffline TTT後72.7%。実機の凍結方策は背景・高さ・物体変化で70〜75%；別のnoise/lighting条件のoffline TTT後は65%/70%。

**確認記録**

- Checked: 2026-10-08 · Review: needs-review
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.09940v1 （3.2〜3.4手法、4.1〜4.5比較・実機、Appendix C.3/D適応手順）。限界: 実機は右PiPER腕の物体をボウルへ入れる課題で各条件20試行。TTTは実行中の即時更新ではなく、追加40ロールアウト等を収集したオフラインプロトコル。 公式repoはBridge/Fractal方策学習のみ公開と明記し、JEPA訓練・RoboCasa・TTTコードとcheckpoint releaseはTODO。 https://github.com/ZhuYuChenNO1/Juno/blob/main/LICENSE はMIT標題ながらrebaseとupstream commit維持の追加文を含み、標準OSI MITと同一か未確定。具体的追補: 追加条項の位置付け・適用範囲を確認し、full-paper手法と公開実装の差を再確認。実装ライセンスunknown、open\_source=unknown。

### SUAVE: Unified Video-Action Models via Masked Diffusion

- ID: `HYBRID-0133`
- Published: 2026-10-02
- Authors: Rhythm Syed; Jean Mercat; Sedrick Keh; Kushal Arora; Paarth Shah; Aykut Onol; Mengchao Zhang; Tony Dear
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.04009)
- Tags: SUAVE, shared-discrete-vocabulary, masked-diffusion, video-action, action-free-human-video, prefix-kv-cache
- Model size: MMaDA-8B backbone; extended action vocabulary
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

言語・動画・行動を共有語彙の離散token列として学ぶ統一モデル。推論時のmask位置で動画世界モデル・方策・動画行動の同時生成を切り替え、行動ラベルのない人間動画も未来映像の損失だけで共同学習する。

**主な貢献**

MMaDAを拡張し、block-causal attentionと同一出力headで未来画像と行動chunkを生成。実機方策はvideo-action modeを使用し、RTX5090・4denoising stepで1秒分の5行動と2視点subgoalを1030msで生成、閉ループ実行は約2.5actions/sと報告。

**確認記録**

- Checked: 2026-10-11 · Review: needs-review
- v1日付/著者をabsで確認。https://arxiv.org/html/2610.04009v1 §III–IV-Aと実機評価protocolを選読。各variantは単一training seedで、実機3task・各24初期配置をnominal/shiftで検査。Task Scoreは10構成項目の平均でbinary成功率と混同しない。1030msはchunk生成時間、2.5actions/sは実運用値であり5Hzを達成した意味ではない。本文の公式releaseリンクと題名/著者code検索ではSUAVE専用実装・重み・licenseを確定できずunknown。MMaDAの公開状態を継承しない。追補は専用releaseと利用条項。PDF未取得。

### World-Calibrated Proposal-to-Action Flow for Vision-Language-Action Models

- ID: `HYBRID-0119`
- Published: 2026-10-01
- Authors: Jie He; Wei Li; Junwen Tong; Rui Shao; Wei-Shi Zheng; Liqiang Nie
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.02323) · [Code](https://github.com/JiuTian-VL/ProAct) · [Project](https://github.com/JiuTian-VL/ProAct-page)
- Tags: ProAct, motion-proposal, prospective-latents, world-calibration, anisotropic-flow-source, pi0.5
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

直近動作をProposal Expertでscene-awareな仮説へ変換し、World Expertが所望の未来latentと仮説との適合を予測する。その適合からproposal中心の異方的生成源の大きさと低rank形状を調整し、Action Expertがflow refinementで行動chunkを生成する。

**主な貢献**

LIBERO平均98.4%でπ0.5より1.5ポイント、RoboTwin 2.0の50課題・hard条件で60.3%と31.7ポイント改善。実機6課題各25試行でも改善し、LIBEROでモデル推論latencyを121.26から89.98msへ削減した。誤proposalの反実仮想結果を直接学習しているわけではない。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。https://arxiv.org/abs/2610.02323 のv1は2026-10-01 18:00:11 UTC、改訂なし。 https://arxiv.org/html/2610.02323v1 §2–3、App.C/Fを確認。LIBERO各suite500、RoboTwin各task100 rollout、実機GALAXEA/AgileX計6課題各25trial。World Expertはfactual expert未来で監督され、代替/誤動作の結果とdesired futureを直接比較しない。固定chunk horizonも制約。latencyはA800/RTX5090上のモデル推論で全robot周期ではない。論文project https://github.com/JiuTian-VL/ProAct-page のindexから公式実装を確認。 https://github.com/JiuTian-VL/ProAct/blob/main/src/openpi/models\_pytorch/proact\_pytorch.py と https://github.com/JiuTian-VL/ProAct/blob/main/LICENSE のApache-2.0を確認。GemmaとV-JEPA基盤は別条件、READMEのpi05初期化を調整済みProAct重みと混同しない。専用重みは未確認。Pages URLは取得失敗のため検証済みproject repoを採用。PDF未取得。

### UniWAM: Unified World-Action Model

- ID: `HYBRID-0112`
- Published: 2026-10-01
- Authors: Jiayi Chen; Wenxuan Song; Jingbo Wang; Shuai Zhou; Xicheng Gong; Zehua Fan; Ziyang Zhou; Junwu E; Haodong Yan; Fuhao Li; Qize Yu; Xu Huang; Pengwei Wang; Wen Chen; Shunbo Zhou; Haoang Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.02054) · [Code](https://github.com/UniWAM/UniWAM) · [Project](https://uniwam.github.io/)
- Tags: UniWAM, physical-language-supervision, mixture-of-transformers, human-robot-co-training, history-conditioned-flow
- Model size: 8B (official README); Qwen3-VL-2B + Wan2.2-TI2V-5B + action predictor
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

VLM物理reasoner・動画世界生成器・行動予測器を共同attentionで統合する。VQA・人間動画・ロボットデータに相補的な教師信号を割り当て、未来画像noiseと行動履歴初期化で後学習を補助する。

**主な貢献**

LIBEROとRoboTwinのID/OOD評価に加え、実機の言語追従と完了成功を分けて測る。4実機課題の平均成功67.5%、指示追従82.5%を報告。長期課題の進捗5.0/6は完了成功率ではなく、学習済み課題・条件下の結果である。

**確認記録**

- Checked: 2026-10-04 · Review: verified
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2610.02054v1 の3–5節・Appendix Gを確認。公式repoにmodel/train/inference実装、Apache-2.0 LICENSEとMotus由来NOTICEを確認: https://github.com/UniWAM/UniWAM/blob/main/LICENSE 。READMEはBridge/DROID/Fractalと実機inferenceをrelease対象外と明記。READMEが専用base/robotwin checkpointを示す https://www.modelscope.cn/collections/Kosmos524/UniWAM は取得テキストが空でファイルと重みライセンスを独立確認できずweights=unknown。backboneの重みから推定しない。PDF未取得。

### ATI-VLA: Action-Centric Predictive Vision-Language-Action Models via Actionable Alignment Then Adaptive Injection

- ID: `HYBRID-0111`
- Published: 2026-10-01
- Authors: Yijie Zhu; Rui Shao; Jie He; Wei Li; Bo Zhao; Yelin Wang; Xiaochen Yuan; Tao Tan; Miao Zhang; Xiaojiang Peng; Zitong Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.01741) · [Project](https://jiutian-vl.github.io/ATI-VLA-page/)
- Tags: predictive-VLA, shared-codebook, actionable-alignment, adaptive-injection, bimanual
- Model size: OpenVLA-7B backbone; total parameters unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測と行動を共有離散コードブックへ揃えて将来を予測し、その潜在表現をVLAの行動デコーダへ適応的に注入する二段階学習。整合モジュールを凍結後、行動目的だけで方策と軽量側路を最適化する。

**主な貢献**

予測表現のモダリティ差と共同最適化の競合を分けて扱う。LIBERO、RoboTwin 2.0と二種類の実機による五つの長期課題で評価し、予測潜在を使うVLA+WAMの例として整理する。

**確認記録**

- Checked: 2026-10-02 · Review: verified
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2610.01741v1 の2節・3.1–3.2節・付録A.1を確認。NeurIPS 2026採択は著者/公式projectの記載で、主催者確認はしていないためvenue=arXiv。projectのCodeリンクはproject内に戻り、研究実装・重み・実装ライセンスを確認できずunknown。hybrid/vla-wamは予測潜在と行動方策の結合による編集上の分類で、独立汎用世界モデルの公開を意味しない。PDF未取得。

### V-JEPA Policy: Building Effective World-Action Models on Predictive Visual Latents

- ID: `WAM-0034`
- Published: 2026-09-29 · Updated: 2026-09-29
- Authors: Yang Zhang; Jiangyuan Zhao; Chenyou Fan; Jiayu Hu; Xiu Yuan; Chenjia Bai; Xiu Li
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2609.37250v1) · [PDF](https://arxiv.org/pdf/2609.37250v1) · [Code](https://github.com/breez3young/VJEPA-Policy)
- Tags: Language-conditioned, Latent Prediction, Flow Matching, Robot Policy, V-JEPA Policy
- Model size: 0.9B total; 0.6B trainable
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

固定V-JEPA 2.1の潜在空間で、指示に応じた未来予測とロボット行動生成を結び付ける研究。動画の生成器全体を継承せず、予測表現を方策の基盤として使う。

**主な貢献**

将来潜在を予測するネットワークの文脈キー・値をflow-matching行動expertへ渡し、両者を下流の一段階で共同学習する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/breez3young/VJEPA-Policy. Repository contains source only; no policy checkpoint distribution independently verified. Upstream encoders and assets have their own terms.

### WorldGuide: Learning Success-Failure Boundaries in Latent World Models for Vision-Language-Action Policies

- ID: `HYBRID-0121`
- Published: 2026-09-28
- Authors: Lin Liu; Lu Zhang; Ziying Song; Wu Yang; Yuzheng Zhuang; Yunzhi Zhuge; Shuai Tao; Wulong Liu; Huchuan Lu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.34206)
- Tags: WorldGuide, training-only-world-model, failure-rich-pretraining, matched-contrastive-learning, differentiable-reward, LIBERO
- Model size: 配備VLA 4B; 学習時world predictor 0.5B
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

成功・失敗の両軌跡でlatent dynamicsを事前学習し、同一課題の進捗を揃えた類似segmentをcontrastive学習で分離する。凍結した予測器を微分可能な報酬としてVLAの視覚/行動部を更新し、配備時は予測器を捨ててVLA単体を動かす。

**主な貢献**

LIBERO-100で96.8%、LIBERO全体98.4%、SimplerEnv Google Robotで72.0%を報告。ARX LIFT2の狭許容度3課題各20試行ではπ0.5の11.7%から18.3%へ改善したが、成功率は依然低く失敗後の同じ動作の反復が残る。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。https://arxiv.org/abs/2609.34206 のv1は2026-09-28 03:13:43 UTC、改訂なし。 https://arxiv.org/html/2609.34206v1 §3–4、App.A/B/Cを確認。学習時のVLA/WAM結合としてhybrid/vla-wamで、推論時rollout/agentはない。table1は配備4B＋学習時predictor0.5B、225ms/chunkはWebSocket配備経路。基盤/実行周波数の異なるWAM比較の2.2–19.9倍をWM除去だけの因果効果としない。SimplerEnv72.0%はGoogle平均でWidowX64.8%。実機300demo、3課題各20trialで11/60成功、評価interleaved。失敗時刻はQwen推定に手動sample検証。2026-10-06再確認の現要旨は「Code will be publicly available.」と将来公開を明記（abs最終文／HTML abstract）。著者による公開保留の一次記述に基づきcode\_status=unavailableとした。正式題名/著者検索でも公式配布先は未確認。実装ライセンス・専用重みは公開保留から推測せずunknown。PDF未取得。

### SLIP-VLA: Single-Step Latent Imagination for Policy Learning in Vision-Language-Action Models

- ID: `HYBRID-0105`
- Published: 2026-09-27
- Authors: Tianfu Li; Haoxuan Xu; Wenbo Chen; Haitian Li; Changchuan Yang; Xinhu Zheng; Jun Ma; Yuan Liu; Lujia Wang; Haoang Li
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.33575) · [Project](https://haoxuanxu1024.github.io/SLIP_VLA/)
- Tags: latent-imagination, single-step, future-prediction, manipulation
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

1回のノイズ除去で将来の潜在表現を生成し、幾何・意味・行動の整合性を学習してVLAの操作方策に供給する。シミュレーションと実機で将来予測の有効性を評価した。

**主な貢献**

多段の動画生成を用いず、知覚教師・順動力学・逆動力学で制御に有用な潜在未来を整形。未来想像は12msだが、公式ページの全体推論時間は181ms。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv submission history: v1 only. Official project https://haoxuanxu1024.github.io/SLIP\_VLA/ links https://github.com/HaoxuanXU1024/SLIP\_VLA; repository contains website assets and explicitly says code will be released soon, so it is not counted as a released research implementation. Implementation license and weights unverified. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### Towards VLA-Dreamer: Refining VLA Behavior Using World Models

- ID: `HYBRID-0107`
- Published: 2026-09-25
- Authors: Parsa Mastouri Kashani; Jan-Gerrit Habekost; Stefan Wermter
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.31313)
- Tags: concept-paper, latent-world-model, planning, sample-efficiency
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLAの視覚埋め込み空間で行動条件付き世界モデルを学習し、データ効率改善や短期計画に利用する構想論文。視覚埋め込みが未来予測と制御に十分かを検証する研究計画を述べる。

**主な貢献**

画素再構成ではなくVLAの視覚埋め込みを予測対象にするVLA-Dreamer構想。提案・仮説であり、実証済み性能改善として扱わない。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. Primary HTML https://arxiv.org/html/2609.31313v1 explicitly describes a concept/proposed architecture, not a completed empirical system. No official project, implementation/license, or weights verified. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### CereVLA: Cerebellum-Inspired Consequence-Aware Residual Governance for Efficient Vision-Language-Action Execution

- ID: `HYBRID-0109`
- Published: 2026-09-23
- Authors: Shuai Zeng; Yuxuan Liang; Hangmiao Hu; Fobao Zhou; Zixiang Wang; Wenxi Hong; Hang Zhao
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.27468)
- Tags: residual-control, consequence-model, governor, frozen-vla
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLAの行動チャンクを軽量な残差で補正し、予測される結果が不利な補正を抑制するCereVLA。再帰状態空間モデルと履歴分類器で短期・区間単位の結果を評価する。

**主な貢献**

残差生成を参照行動との一致だけで評価せず、予測結果に基づく実行ガバナーを導入。SO-101で成功率57.5%から90%への改善を報告。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. Primary HTML https://arxiv.org/html/2609.27468v1 checked for project/code/release evidence; no author-owned release verified. Hybrid vla-wam classification reflects predictive consequence modeling coupled to VLA control, not a separately released general world model. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### Think Like a World Model, Act Like a VLA: Distilling World-Model Representations into Compact Robot Policies

- ID: `HYBRID-0103`
- Published: 2026-09-21 · Updated: 2026-09-22
- Authors: Trung Dao; Sankalp Yamsani; Jaden Park; Joohyung Kim; Yong Jae Lee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.24682) · [Code](https://github.com/trungdt880/THAW-VLA) · [Project](https://thaw-vla.trung-dt.com/)
- Tags: THAW-VLA, representation-distillation, compact-policy, world-model-teacher, flow-matching
- Model size: 0.8B student; 4B variants
- Open-source: unknown
- Code / weights / license: available / available / unknown

**概要（日本語）**

凍結世界モデルの内部特徴を事前計算し、小型VLAの画像特徴へ蒸留する。推論時には教師と投影器を使わず、行動方策の構造を維持したまま表現学習を補助する。

**主な貢献**

行動模倣損失に特徴整合損失を加え、教師の行動表現への依存を避ける。LIBERO・RoboCasaと実機で同一学生の非蒸留対照を検証する。

**確認記録**

- Checked: 2026-10-04 · Review: needs-review
- 初稿2026-09-21、v2改訂2026-09-22をarXivで確認。HTML本文III節と評価条件を確認。公式projectがリンクする実装とHF LIBERO/RoboCasa-GR1のfinal\_model.ptを再確認。両モデルカードはMITを宣言する: https://huggingface.co/termanteus/THAW-VLA-Qwen3.5-0.8B-LIBERO ; https://huggingface.co/termanteus/THAW-VLA-Qwen3.5-0.8B-Robocasa-GR1 。カード更新は2026-09-29で今回差分期間の新規releaseではない。実装 https://github.com/trungdt880/THAW-VLA/blob/main/LICENSE はMIT表記に追加のupstream commit保持条項を含むためopen\_source/license\_status=unknownを維持し、重みのMIT宣言と混同しない。次回は実装LICENSEの明確化/変更を確認する。Oct3–4 UTCの新GitHub commit/releaseなし。

### Dynin-Robotics: Omnimodal Unified Diffusion Vision-Language-Action Model

- ID: `HYBRID-0102`
- Published: 2026-09-11 · Updated: 2026-09-11
- Authors: Hoeun Lee; Jaeik Kim; Jusang Oh; Jinhyeok Kim; Geon Choi; Hyeonggeun Kim; Jaeyoung Do
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.13053) · [PDF](https://arxiv.org/pdf/2609.13053) · [Code](https://github.com/AIDASLab/Dynin-Robotics) · [Project](https://dynin.ai/robotics/)
- Tags: Dynin-Robotics, masked-diffusion, world-action-model, goal-state-prediction, candidate-reranking
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

言語・観測・目標・行動を共通の離散トークン列として学ぶomnimodal masked-diffusionモデル。条件と予測領域を変え、方策、次状態、終端目標、指示再構成を共同学習し、目標生成や未来予測を動作生成・候補選択へ使う。

**主な貢献**

共有trajectory modelの複数条件付き予測を、目標誘導・行動と次状態の共同denoising・候補再ランキングに再構成。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公式repoはREADME/assetsのみ、公式model cardもCode and model will be released soon。MIT badgeはあるが実装・重み未公開なのでopen\_sourceはunknown。https://huggingface.co/snu-aidas/Dynin-Robotics

### LaWAM: Latent World Action Models for Efficient Dynamics-Aware Robot Policies

- ID: `WAM-0035`
- Published: 2026-06-14 · Updated: 2026-10-25
- Authors: Jialei Chen; Kai Wang; Kang Chen; Shuaihang Chen; Feng Gao; Wenhao Tang; Zhiyuan Li; Weilin Liu; Zhuyu Yao; Boxun Li; Yuanbo Xu; Chao Yu
- Venue: CoRL 2026
- Links: [Paper](https://arxiv.org/abs/2606.15768v2) · [PDF](https://arxiv.org/pdf/2606.15768v2) · [Code](https://github.com/RLinf/LaWAM) · [Project](https://rlinf.github.io/LaWAM/)
- Tags: Language-conditioned, Latent Subgoal, Latent Action, Robot Policy, LaWAM
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

未来の画像を生成する代わりに、潜在的な視覚サブゴールを方策へ渡すLaWAMを提案。世界モデルによる先読みを、低遅延の言語条件付きロボット操作へ取り込む。

**主な貢献**

視覚基盤の潜在空間で行動表現を学び、その順方向デコーダを未来特徴の予測器へ転用して行動生成に条件付ける。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv履歴で初稿2026-06-14とv2 2026-10-25、v2コメントと公式サイトでCoRL採択を確認。公式コードはMIT、DINOv3には別条件。著者チェックポイント一覧: https://huggingface.co/collections/jialei02/lawam-checkpoints 。
