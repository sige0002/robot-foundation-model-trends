<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# WAM · World / Action Models / action-coupling

[← wam](README.md) · [CSV master](../papers.csv)

175 records · Published date 降順（同日 ID 降順）

### LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World Models

- ID: `WAM-0462`
- Published: 2026-12-31
- Authors: Ciem Cornelissen; Sam Leroux; Pieter Simoens
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.51122) · [PDF](https://arxiv.org/pdf/2612.51122)
- Tags: JEPA, latent-action, unlabeled-video, lightweight, change-target
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ラベルなし動画から離散変化codeを逆モデルで学び、潜在世界モデルを事前学習して少数の真の行動ラベルで接続する。

**主な貢献**

4benchmarkでラベル1% episode平均75%計画成功、全ラベルLeWM64–66%。背景写真固有のshortcutには可視差分の第二目的を導入。DINO-WM比計画70倍以上高速と報告。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 HTML表1: 1%ラベル LaFreeWM75.3%、LeWM66.0%、PushT53.4 vs16.6%。背景写真は表2、追加motion targetあり/なしで評価。RoboTwin実機やVAEの次元崩壊の実証ではない。 独立追試なし。

### Where Do World Action Models Read Language? Instructions Reach the Action Through Video Tokens

- ID: `WAM-0461`
- Published: 2026-12-31
- Authors: Jun Liu; Yixun Hu; Weihao Zeng; Zhenjiang Fan; Dajie Sun; Zhenglun Kong; Peiyan Dong; Wenbin Zhang; Geng Yuan; Hao Tang; Xue Lin; Yanzhi Wang; Dong Huang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.51037) · [PDF](https://arxiv.org/pdf/2612.51037)
- Tags: language-grounding, attention-intervention, video-token, WAM
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

公開WAMの言語条件を層・query種類別に遮断し、動画hidden stateを入れ替えて言語が行動へ伝わる経路を調べる。

**主な貢献**

Cosmos3 Nano RoboLab120課題で層7–13の言語を動画queryから隠すと11%、action queryだけ40%。他2モデルでも同種の経路。attention量と機能を区別。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 HTML query別遮断表: Nano35.4%既定、window2動画query11.2%、action query39.6%。FLUX3 40.0→25.8/40.8、Praxis1 45.0→9.6/43.8。対象モデルに限る。 独立追試なし。

### KineBridge-WAM: Bridging 3D Scene Geometry with Robot Actions via Kinematic 3D Velocity for Occlusion-Robust World Action Models

- ID: `WAM-0456`
- Published: 2026-12-31
- Authors: Chupeng Liu; Jialin Liu; Zijun Qiu; Yinchen Tian; Yantong Hao; Runkai Zhao; Weijian Xie; Donghui Shen; Zhichao Ye; Nan Wang; Weidong Cai; Guofeng Zhang; Haomin Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49933) · [PDF](https://arxiv.org/pdf/2612.49933)
- Tags: kinematics, 3D-velocity, occlusion, MoT
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画・depthと行動branch間に橋渡しqueryを置き、順運動学によるgripper表面点の3D速度で教師付けする。

**主な貢献**

LIBERO-Occの遮蔽条件、RoboTwin2平均92.73%と報告。実行時action-only推論。学習時のdepth・関節軌跡を実行時入力条件と混同しない。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 著者リンク https://github.com/ViTracing/research-kinebridge-wam は取得不可。コード・重み・ライセンス未確認。 独立追試なし。

### From Actions to Consequences: Consequence-Grounded Action Latents with Test-Time Alignment for Robot Policies

- ID: `WAM-0455`
- Published: 2026-12-31
- Authors: Chupeng Liu; Jialin Liu; Buqing Nie; Runkai Zhao; Yinchen Tian; Yicheng Zhu; Haoxiang Yang; Zihao Yuan; Weidong Cai; Guofeng Zhang; Haomin Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49918) · [PDF](https://arxiv.org/pdf/2612.49918)
- Tags: consequence, action-latent, test-time-adaptation, controller-mismatch
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

指令chunkの潜在に実現した手先運動・gripper状態の教師を与え、凍結方策の実行時に結果差から小型adapterを更新する。

**主な貢献**

意図結果と実現結果の乖離をlatentへ戻し、4 LIBERO suiteのランダムcontroller擾乱でFastWAM+16.0pt、π0.5+7.3pt。無擾乱・実機は別条件。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 HTML表と要旨: 擾乱下FastWAM +16.0pt、π0.5 +7.3pt。無擾乱ではFastWAM95.28→95.18%、π0.5 96.50→96.20%（CGAE+TTCA）。実機未確認。 独立追試なし。

### ASTER: Interaction Pretraining for Video World Simulator

- ID: `WAM-0451`
- Published: 2026-12-30
- Authors: Haoyang Li; Yu-Wei Chao; Zhaoshuo Li; Jinwei Gu; Tsung-Yi Lin; Ming-Yu Liu; Shuran Song; Kaichun Mo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49319) · [PDF](https://arxiv.org/pdf/2612.49319)
- Tags: video-world-simulator, 3D-motion, interaction-pretraining, cross-domain
- Model size: 8B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

駆動物体上の3D点運動とカメラ幾何を共通行動条件にし、13種類の人間・ロボット・simデータで動画世界モデルを学習。

**主な貢献**

作用主体の運動を指定し結果のみ予測する共通interface。平均動画予測誤差19.3%減、painting/cuttingの動画内接触73%対text条件17%。実行制御成功とは別。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control

- ID: `WAM-0450`
- Published: 2026-12-30
- Authors: Zuojin Tang; Yunchuan Peng; Jingzhou You; Zeyu Guo; Yechi Liu; Renwen Cui; Siyi Lang; Feifan Luo; Haisen He; Tiancai Jiao; Yifan Bai; Xizhou Bu; Bin Liu; De Ma; Zhengqin Lai; Xinpan Meng; Haoyun Liu; Zihao Liu; Songlin Dong; De Cheng; Zhijie Kang; Hanqi Zhang; Chunsen Huang; Gangcheng Zhang; Xinyuan Chang; Zhiheng Ma; Gang Pan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49308) · [PDF](https://arxiv.org/pdf/2612.49308)
- Tags: latent-action, cross-embodiment, video-pretraining, scaling
- Model size: 1B–14B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人間一人称映像・ロボット・シミュレーションの行動ラベルなし約21,968時間から2フレーム間の連続潜在行動を学ぶ。

**主な貢献**

固定潜在次元の1–14B系列について学習初期のスケーリングと後期の指標差を評価。凍結潜在行動のオフライン教師がWMの動作再現とVLA/WAMの制御を支援する。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 arXivがリンクする公式候補 https://github.com/primotion-ai/OpenLAM を確認試行したが取得不可。重み・実装ライセンス未確認。HTML取得不可のため要旨範囲。 独立追試なし。

### WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model

- ID: `WAM-0442`
- Published: 2026-12-30
- Authors: Guanjie Chen; Runjia Qian; Zile Wang; Kai Zou; Jiaxing Li; Fan Wu; Yuhan Zhou; Boyi Jiang; Yunyi Li; Yuzhong Wu; Fan Xie; Yaokun Li; Xingyu Lai; Jihai Zhang; Zidong Wang; Ping Liu; Jingqi Tong; Yurong Mou; Zexiang Liu; Fei Kang; Mengyin An; Jiancheng He; Hua Xue; Bolun Wang; Yu Cheng; Yang Liu; Yaohui Wang; Yangguang Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48085) · [PDF](https://arxiv.org/pdf/2612.48085) · [Project](https://guanjiechen118.github.io/WeaveWAM/)
- Tags: WeaveWAM, public-data, causal-video, goal-reuse, flow-matching
- Model size: ~31B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

公開の人・手持ち・ロボット動画を因果WAMへ統合し、生成した目標映像と行動条件付き世界予測を分離して必要時のみ映像目標を更新する。

**主な貢献**

約31B、6万時間超の一人称映像を選別し3D手・カメラ復元、後知恵を抑えたcaptionと観測手先軌道を利用。RoboTwin96.37%、RoboDojo裸28.53%・補助31.48%、RTX5090 W4A16実機2設定90/80%。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。公式プロジェクトの到達確認。 公開データで事前学習したこととWeaveWAMのコード・重みの公開は別。公式projectにモデル配布リンク未確認。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### A Modular and Auditable Policy-to-Controller Contract for Learned Residual Motion on Industry Robot

- ID: `WAM-0440`
- Published: 2026-12-30
- Authors: Yichen Jiang; Tian Lyu; Hong Cheng; Jinzheng Dai; Zhi Zeng; Qingwei Ji; Caiyan Qin; Alois Knoll; Fan Mo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47760) · [PDF](https://arxiv.org/pdf/2612.47760)
- Tags: ABBpy, industrial-robot, controller-contract, watchdog, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

学習済み残差動作方策と工業用コントローラの境界に観測フィールド、単位、座標、指令鮮度、実行所有権を定義する。

**主な貢献**

105シミュレーションでDreamerV3 RMSE3.284mm、PD2.585mm。ガード有/無で不正13件の検出13/0。既収録実機9件は非溶接cold-runで平均11.84Hz、25Hz契約未達。品質・安全認証の実証ではない。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。 HTML契約表と105回の比較表を確認。実機の非溶接既収録ログとsimの別評価を混同しない。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### IRL4IDM: Inverse Reinforcement Learning for Inverse Dynamics Model in Video Generative Robot Planner

- ID: `WAM-0438`
- Published: 2026-12-30
- Authors: Lei Huang; Zihan Zhu; Tong Ren; Zhengbo Zou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47745) · [PDF](https://arxiv.org/pdf/2612.47745)
- Tags: IRL4IDM, video-planning, inverse-dynamics, online-RL
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動ラベルのない動画から報酬を推定し、動画の未来目標を実際に実行できる逆動力学方策をオンラインRLで学習する。

**主な貢献**

時間整合した密報酬、動画からの擬似副目標、生成動画を使う追加学習で分布差に対応。Meta-World5・LIBERO4タスクの操作を評価。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### From In-Distribution to Out-of-Distribution: Rethinking Inference and RoPE in World-Action Models

- ID: `WAM-0429`
- Published: 2026-12-29
- Authors: Jiahao Li; Tinghe Ding; He Wang
- Venue: AAAI 2027（arXiv記載）
- Links: [Paper](https://arxiv.org/abs/2612.45950) · [PDF](https://arxiv.org/pdf/2612.45950)
- Tags: future-token, 3D-Action-RoPE, OOD
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測のみ・共同denoising・逆動力学の条件方式を比較し、将来tokenの参照遮断・ノイズ置換と行動側位置符号化を分析する。

**主な貢献**

予測未来への依存を評価し、映像グリッドと整合する3D Action RoPEでLIBERO最大99.0%、Plus70.6%、RoboTwin92.3%。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### ReCAST-WAM: Rethinking Conditioning and Supervision Targets for Robust World-Action Modeling

- ID: `WAM-0427`
- Published: 2026-12-29
- Authors: Shubin Chen; Zhiyuan Liu; Zhihao Zhan; Jianhao Lai; Guangrun Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46953) · [PDF](https://arxiv.org/pdf/2612.46953)
- Tags: ReCAST-WAM, causal-VAE, augmentation, robustness
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画像条件と未来教師を因果VAEで一括符号化すると現在画像の拡張が未来潜在へ混入する。現在だけ別符号化し未来教師を保つ。

**主な貢献**

RoboTwin50課題・各条件50 cleanデモでRandom成功OpenWAMα48.78→71.90%、Fast-WAM4.20→55.28%、InternW0Δ72.50→80.88%。実機Dual-Piper/Franka4課題各10試行も評価。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 HTML https://arxiv.org/html/2612.46953 の関連評価・表または本文を確認。 Table6 256本9-frameのWan2.2 VAEで最初の未来latentのL2相対変化最大20.99%、別符号化0%。Table1 OpenWAMα Clean88.44→86.08%と低下も記録。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### InstantWAM: Instant World Action Model via Asymmetric One-Step Decoding

- ID: `WAM-0426`
- Published: 2026-12-29
- Authors: Guiyi Wu; Siyuan Xu
- Venue: ICLR 2027（arXiv記載）
- Links: [Paper](https://arxiv.org/abs/2612.46840) · [PDF](https://arxiv.org/pdf/2612.46840)
- Tags: InstantWAM, temporal-reuse, one-step-decoding, attention
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

最初の計画のみ多段生成し、次のreplanでは前chunk未実行suffixをノイズ付きで引き継いで1回の評価で更新する。

**主な貢献**

FastWAMに対し平均NFE10→1.62、計画呼出590.6→185.2ms、episode計画6.814→2.755秒。RoboTwin91.27対91.83%、全体動作時間とは別。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 HTML https://arxiv.org/html/2612.46840 の関連評価・表または本文を確認。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### ED-WAM: Execution-Aware Adaptive Denoising for World Action Models

- ID: `WAM-0425`
- Published: 2026-12-29
- Authors: Hongbo Gao; Sifan Zhou; Ao Li; Yicheng Tang; Yumeng Ji; Zefan Feng; Yang Jianing; Chenyang Ma; Hanbin Zhao; Zhi Tao; Fengyu Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46225) · [PDF](https://arxiv.org/pdf/2612.46225) · [Project](https://dammongao.github.io/ed-wam/)
- Tags: ED-WAM, adaptive-denoising, execution-aware
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

Fast-WAMのdenoising途中で、次回観測までの実行予定区間の手先・グリッパ・動作段階の一致度を判定する。

**主な貢献**

段階別最低反復回数と履歴残差補正により全方策推論をLIBERO1.7倍、RoboTwin2.0 3.5倍高速化。同条件平均成功97.0→97.1%、91.4→91.4%。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 HTML https://arxiv.org/html/2612.46225 の関連評価・表または本文を確認。 公式project到達確認。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### Accelerating World Action Models at Test Time via Parallel Sampling

- ID: `WAM-0424`
- Published: 2026-12-29
- Authors: Yuanzhe Liu; Dongxing Mao; Weicheng Yu; Gen Li; Jianchong Chen; Jingyuan Zhu; Tianjiao Yu; Yanbang Li; Yuejiang Liu; Ismini Lourentzou; Mengdi Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46000) · [PDF](https://arxiv.org/pdf/2612.46000)
- Tags: DASH, parallel-sampling, inference, Picard
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画・行動の速度外挿で並列denoising候補を初期化し、Picard反復で同時に精緻化する。

**主な貢献**

最終行動の偏差への感度を校正し、誤差予算を満たす連続prefixだけ確定。RoboTwin2.0で1.89〜2.66倍、LIBERO-Plusで1.75〜2.04倍のwall-clock高速化。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 HTML https://arxiv.org/html/2612.46000 の関連評価・表または本文を確認。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### Inverse Forcing for World Action Modeling

- ID: `WAM-0417`
- Published: 2026-12-28
- Authors: Lihong Lin; Kaining Ying; Guanglu Wan; Jie Hu; Henghui Ding
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.44619) · [PDF](https://arxiv.org/pdf/2612.44619) · [Code](https://github.com/FudanCVL/Inverse-Forcing)
- Tags: inverse-forcing, reverse-dynamics, training-objective
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

通常の将来予測に加えて、自己予測または実軌跡由来の将来観測と行動を条件に現在の観測潜在を復元する。

**主な貢献**

直近未来をマスクし遠い未来と途中行動で現在をdenoise、逆側勾配を遮断。5種のWAMに適用し複数分布外評価で改善を報告。展開時追加計算なし、物理因果同定の保証ではない。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 HTML https://arxiv.org/html/2612.44619v1 本文Fig.1–4・Tables 1–3のcaption確認。近未来の潜在をマスク、逆損失の勾配遮断。 公式Git公開ツリーのinverse\_forcing/・wams/とApache-2.0の実装ライセンス（https://github.com/FudanCVL/Inverse-Forcing/blob/HEAD/LICENSE）確認。第三者資産は別条件。 公式重み: https://huggingface.co/FudanCVL/Inverse-Forcing のファイルFast-WAM/LIBERO/model.safetensorsとカードのライセンス表記CC BY-NC-SA 4.0（基盤モデルは別条件）を確認。 未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### Hi-AM: Efficient World-Action Modeling for Humanoid Loco-Manipulation

- ID: `WAM-0416`
- Published: 2026-12-28
- Authors: Zhaowei Lu; Ziluo Ding; Xin Deng; Ming Yang; Weicong Liang; Siyu Chen; Fengchen Du; Jingming Wu; Hao Ji; Dongping Li; Yibo Peng; Rongkun Sun; Lulu Tang; Zhiyuan Xu; Jian Tang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.44425) · [PDF](https://arxiv.org/pdf/2612.44425)
- Tags: compact-WAM, semantic-feature, improved-mean-flow, humanoid
- Model size: 0.9B active deployment
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結視覚特徴の未来予測と行動生成を小型モデルで行い、訓練専用の高次元速度ヘッドを展開時に取り除く。

**主な貢献**

0.9BのHi-AMはiMFで未来を一回、動作を2ステップ生成。LIBERO-Plus68.1%・RTX5090 eager70.4ms、追加事前学習で82.2%。実機二足タスク評価は別条件。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 HTML https://arxiv.org/html/2612.44425v1 Fig.1–3とTables 1–4のcaptionを確認。5090 eagerは機体制御込みではない。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence

- ID: `WAM-0415`
- Published: 2026-12-28 · Updated: 2026-12-30
- Authors: Genmo Team
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.44398) · [PDF](https://arxiv.org/pdf/2612.44398) · [Project](https://www.genmo.ai/blog/mochi2)
- Tags: next-frame, sparse-MoE, zero-shot, inverse-dynamics
- Model size: 45B sparse MoE
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

多数の人・ロボット身体を含む動画で因果的な次フレーム予測を学習し、指令軌跡のシミュレーションと内部特徴から動作復号を行うMochi 2。

**主な貢献**

特権条件を用いた自己蒸留で少ステップ化。MolmoSpacesでゼロショット59.6%、YAM/G1で70超の実機タスクの動作を報告（全タスク一律成功率ではない）。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。 公式project到達確認。 Genmo公式ブログはMochi 1の実装・重みリンクあり。Mochi 2とは区別。 未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。 12/31：v2 12/30改訂の要旨・公開HTMLとGenmo公式ブログを確認。Mochi 1へのリンクと区別し、Mochi 2コード・重みは引き続きunknown。全変更箇所未監査。

### AnchorWAM: Imagining Key Events for Faster and Reliable Robotic Manipulation

- ID: `WAM-0414`
- Published: 2026-12-26
- Authors: Jiaming Huang; Sicheng He; Sunlai Chen; Haoyi Jiang; Qi Lu; Yi Pan; Zhewen Zou; Qiuting Yu; Jun Zhang; Wenqi Zhang; Xuhong Zhang; Jie Zhang; Zeke Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.42918) · [PDF](https://arxiv.org/pdf/2612.42918)
- Tags: key-events, anchor, adaptive-tempo
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

把持・解放付近を通常速度で維持し、それ以外は学習目標の間隔を広げる。次の重要フレームの特徴を予測して行動生成に与える。

**主な貢献**

展開時に映像生成や教師エンコーダは不要。著者はLIBERO系等で成功エピソード当たりモデル呼び出し23.7–35.3%減、実機で40.1→26.3秒、成功75→90%と報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### Do We Really Need Video Pretraining for Learning Latent Actions?

- ID: `WAM-0419`
- Published: 2026-12-25
- Authors: Yuejia Li; Yiyang Gu; Xiao Luo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41733) · [PDF](https://arxiv.org/pdf/2612.41733)
- Tags: latent-action, state-motion-disentanglement, DINO, optical-flow
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

対のフレームを逆順でも符号化し、特徴差に方向性のある動き、順方向特徴に持続状態を担わせる。動きには光流と相対深度変化の教師を用いる。

**主な貢献**

12データセット平均線形probe R²のDINOv2-L対V-JEPA2差を90.2%縮小、状態・動作枝入れ替えと運動転移を検証。LaWAMの潜在崩壊を直接検証した結果ではない。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 HTML https://arxiv.org/html/2612.41733v1 選択本文Fig.2・Tables 1–4の記述・caption。平均R²は12データセット（Procgen除外）、各probe/適応3seed。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### Teaching World Action Models to Put the Future into Words

- ID: `WAM-0411`
- Published: 2026-12-25
- Authors: Chongkei Chang; Zhidong Deng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.42047) · [PDF](https://arxiv.org/pdf/2612.42047)
- Tags: text-future, semantic-dynamics, video-prediction
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

将来の視覚変化だけでなく、次に生じる物体操作の意味をテキストで予測するWAMを学習する。

**主な貢献**

RoboLab120タスクで未来テキストのみは未来予測なしに比べ8.2ポイント、動画とテキストの併用は動画単独より5.0ポイント高い成功率と報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### ORIGIN-0: Embracing Action-Centric Physical AI Pretraining

- ID: `WAM-0387`
- Published: 2026-12-24 · Updated: 2026-12-25
- Authors: Zikang Zhou; Chantong Wang; Hongxin Chen; Liang Zhong; Yangxin Wu; Ruixiang Sun; Yiming Wan; Bin Zhang; Yi Sun; Kai Liang; Ruoyu Chen; Hua Hu; Xingtai Gui; Chuangrong Chen; Jianming Li; Hao Sun; Haokun Wang; Linjunhao Xiao; Lu Zhang; Wei Zhang; Zhaoyuan Zou; Zichao Guo; Peiliang Li; Xiaozhi Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40796) · [PDF](https://arxiv.org/pdf/2612.40796)
- Tags: ORIGIN-0, RAW-learning, JEPA, World-Transformer, cross-domain
- Model size: 1.3B train; 1.1B rollout; 0.9B single-chunk inference
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

物理相互作用列の潜在次状態予測と動作の復号を一体化するRepresentation-Action-World学習を提案。空間時間・動作を扱うWorld Transformerを画素生成なしで事前学習する。

**主な貢献**

異種センサ・可変長可変次元動作を共通潜在で処理し、運転・操作・移動・人視点の28,000時間データで1Bモデルをスクラッチ学習と報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML §3–5表2–3: 物理動作再構築、潜在順方向、事前潜在行動予測の3損失。後二者の教師にstop-gradient。全学習1.3B、rollout1.1B、単チャンク0.9B、視覚観測のray埋込は既知校正を利用可能。一般的な崩壊防止保証ではない。 2026-12-29再確認: v2履歴・要旨確認。RAWと28,000h事前学習の記載は維持。旧versionの本文評価を新versionまで再現したわけではない。

### Motion World Models for Robot Control

- ID: `WAM-0386`
- Published: 2026-12-24
- Authors: Xiang Li; Yichi Zhang; Kanchana Ranasinghe; Ryan Burgert; Michael S. Ryoo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41448) · [PDF](https://arxiv.org/pdf/2612.41448) · [Code](https://github.com/LostXine/MWMs) · [Project](https://lostxine.github.io/MWMs/)
- Tags: Motion-World-Models, dense-motion, relative-depth, video-diffusion, action-expert
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

RGB観測と言語から将来RGB・画素移動・相対深度を共に学習するMotion Dreamerと、その内部特徴から動作チャンクを写像するTransformerを共同学習する。

**主な貢献**

複数ビューと動作・幾何情報を動画形式へタイル化し、RGBのみの世界モデルなどとのタスク成功比較を行う。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨と公式projectを確認。公式mwm学習・推論コードMIT: https://github.com/LostXine/MWMs/blob/main/LICENSE 。HF CALVIN専用3 safetensors、MIT表示: https://huggingface.co/variante/MWMs-CALVIN 。動画基盤モデルの条件は別。

### JASPER: Joint Action-State Prediction with Embedding Regularization

- ID: `WAM-0382`
- Published: 2026-12-24
- Authors: Akash Karnatak; Abhishek Parmar; Anurag Maurya
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40588) · [PDF](https://arxiv.org/pdf/2612.40588) · [Project](https://sentience.run/jasper)
- Tags: JASPER, joint-action-state, latent-prediction, collapse, stop-gradient, flow-matching
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

エンコーダ、行動非条件付きの将来潜在予測器、想像した状態を参照する方策を共同学習するWAM。フロー予測に伴う表現崩壊に対処する。

**主な貢献**

クリーン潜在の損失重み付けとノイズ入力側stop-gradientを提案。同一モデルで予測を隠す比較を含む40操作タスクにおいて、推論時将来参照の効果を検証。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。一次資料リンク先の公式projectを確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML表1・2・7・10: 40タスク平均36.1 vs Masked future35.1 vs LeWAM29.6、3学習seed。ToolHang開発runの192D有効rankはnaive4.0、stop-grad単独11.7、再重み単独8.8、両方13.7。全rank回復ではなく視覚表現でありLaWAM IDMのμとは別。表10は1モデルのopen-loop標準化動作MSE。

### Semi-Supervised Inverse Dynamics Models: Labeling Human Videos with Robot Actions

- ID: `WAM-0381`
- Published: 2026-12-24
- Authors: Junsung Park; Jaehwi Song; Byeongguk Jeon; Suchae Jeong; Sungdong Kim; Minjoon Seo; Hyungmok Son; Kimin Lee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40520) · [PDF](https://arxiv.org/pdf/2612.40520) · [Project](https://semi-supervised-idm.github.io/)
- Tags: semi-supervised-IDM, human-video, metric-action, pseudo-label, robot-data
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

ロボットデータのみで教師IDMを学習し、人動画へ擬似動作をラベル付けしてロボット行動との半教師あり学習で生徒IDMを改善する。

**主な貢献**

潜在行動ではなく身体間転移可能な計測座標系の動作を推定し、tracker計測との比較および実機再生・双腕方策で評価。1万時間の擬似ラベル付き動画の公開を著者が報告。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。一次資料リンク先の公式projectを確認。 論文要旨はデータ・コード提供と記すが、公式projectのDataset/Codeはsoon表示。公開実体未確認。 HTML表2,4,5: 500人動画の1秒変位/方向誤差、実機3タスク15 replay/条件、部分工程スコアを採用。方策事前学習約8000h、実機fine-tuning100demo/taskと別条件。

### VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB

- ID: `WAM-0380`
- Published: 2026-12-24
- Authors: Tianyi Yan; Zijun Wang; Dubing Chen; Jiasen Zheng; Xingtai Gui; Huan Zheng; Siyu Ren; FengJiao Chen; Xuezhi Cao; Cheng-zhong Xu; Jianbing Shen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40194) · [PDF](https://arxiv.org/pdf/2612.40194) · [Code](https://github.com/yanty123/voxwam) · [Project](https://yanty123.github.io/voxwam/)
- Tags: VoxWAM, 3D-occupancy, Eulerian-Lagrangian, multi-view, calibrated-RGB
- Model size: 0.8B policy; 0.2B 4D DiT core
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

校正済み複数RGBと自己状態から2cm格子の意味付き占有場を作り、ロボット掃引体積を条件に4Dの状態変化を学習する。

**主な貢献**

固定空間セルの占有変化と動く表面の3D変位を同時監督。占有VAE・時空間DiTを予測用に学習し、方策は将来場を展開せずに制御する構成。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。一次資料リンク先の公式projectを確認。 公式LIBERO推論コード、Apache-2.0: https://github.com/yanty123/voxwam/blob/main/LICENSE 。HFに5モジュールsafetensors、Apache-2.0: https://huggingface.co/yanty123/voxwam 。RoboTwinや全学習の再現性とは別。 HTML表1・4・5・S4: RGB方策LIBERO98.65%、Plus82.51%、RoboTwin92.8/92.3（sim）。表4のoracle field+測定深度による部品ablationはRGB展開と別条件。推論の外部深度推定器DA3を含む。

### SwiftRTC: Accelerating Real-Time Chunking in World Action Models Without Retraining

- ID: `WAM-0379`
- Published: 2026-12-23
- Authors: Jiaming Tan; Guodong Lv; Yixing Zhang; Xiangrui Wang; Daquan Zhou; Yuchao Yang; Yuqi Su
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39884) · [PDF](https://arxiv.org/pdf/2612.39884)
- Tags: SwiftRTC, real-time-chunking, asynchronous-inference, flow-matching, edge-latency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

既存WAMのリアルタイムチャンク接続を再学習せず高速化する。動作に依存しない文脈を分離し、動作queryに勾配計算を絞り、動画側の次ステップと動作更新を並行実行する。

**主な貢献**

著者比較でCUDA Graph最適化済みRTCを1.71〜2.40倍高速化。30Hzの実双腕コンベヤ把持で同じPhoenix-MWA重みを使い86.7%、naive async 53.3%、推論時RTC 13.3%。GPU条件やタスクを限定した比較。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML §実験: FP32のbitwise一致は決定論的参照試験400/500要求、BF16別測定。実機コンベヤ15試行/手法、同速度・指令制限・混合無効。

### Transductive Generative Modeling: Learning Robot Policies that can Extend to Unseen Conditions

- ID: `WAM-0368`
- Published: 2026-12-23
- Authors: Yating Lin; Necmiye Ozay; Yixin Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38386) · [PDF](https://arxiv.org/pdf/2612.38386)
- Tags: TGM, transduction, diffusion, out-of-support
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

学習範囲外の条件を既知条件と変位の組で表し、生成モデルの速度場・ノイズ除去関数に双線形補正を学習する。

**主な貢献**

適用可能な条件の構造仮定を明示し、接触操作では未来状態予測と逆動力学にも適用。実機を含む未見条件で比較。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Roll-JEPA: Compressing the World Without Losing Control

- ID: `WAM-0365`
- Published: 2026-12-22 · Updated: 2026-12-23
- Authors: Fan Yang; Yuting Su; Yuncheng You; Zesen Gan; Fugui Fan; Ningyuan Zhao; Xiaobo Wang; Peiguang Jing
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.37438) · [PDF](https://arxiv.org/pdf/2612.37438) · [Code](https://github.com/teee000/Roll-JEPA) · [Project](https://teee000.github.io/Roll-JEPA/)
- Tags: Roll-JEPA, latent-compression, action-supervision, edge-policy
- Model size: 20M (inference)
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

短い専門家行動列に条件付けた未来潜在予測と行動監督を同時学習し、不要な外観変動を抑えながら制御に必要な情報を保持する。

**主な貢献**

20M推論モデル。LIBERO40タスク96.7%、特徴共分散effective rank79%減、上位32/384 PCだけで120試行中113成功と報告。低ランクが直ちに崩壊とは限らない実例。 表9の4×4条件で元108/120→上位32PC113/120（差+4.17ポイント、95%区間−1.67〜10.00）。実機2課題は補助損失なし61/100対72/100。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 公開HTMLを取得し、関連する手法・評価記述を照合。全比較の追試なし。 LIBERO実装公開と他3環境の公開予定をREADMEで確認。ルートの実装ライセンス・訓練済み重みは確認できずunknown。 本文表9・11・12で圧縮保持・チャネル介入・readoutの区別を確認。単一PC崩壊を支持する結果ではない。 2026-12-24再確認: v2改訂コメントおよび要旨でRoboTwin 2.0の86.3/83.2%→86.3/83.7%訂正（元の数値訂正で新規実験効果とは扱わない）。公式project到達確認、v2 HTML関連表確認。

### JEPA Dots 2: Toward General Physical Intelligence

- ID: `WAM-0363`
- Published: 2026-12-22
- Authors: Xianhao Pan; Hanchao Li; Yunxin Liu; Jiankai Sun; Luhui Hu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36972) · [PDF](https://arxiv.org/pdf/2612.36972)
- Tags: JEPA-Dots-2, dual-latent, object-goal-query, cross-view
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

指示非依存の物理ダイナミクスと指示に応じた対象・目標queryを分け、複数カメラから関係する情報を取り出す。

**主な貢献**

潜在の部分空間正則化を実施。LIBERO5シーンおよび実機TR2で目標変更・落下後の再把持例を報告。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### CoRe-WAM: Condition-Aligned Distillation and Recurrent Action Refinement for Efficient World-Action Models

- ID: `WAM-0362`
- Published: 2026-12-22 · Updated: 2026-12-29
- Authors: Feiyang Fu; Jianrong Zhang; Hehe Fan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36925) · [PDF](https://arxiv.org/pdf/2612.36925) · [Code](https://github.com/feiyangfu/CoRe-WAM)
- Tags: CoRe-WAM, distribution-matching-distillation, recurrent-refinement, latency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

未来動画生成と行動生成を逐次行うWAMで、生徒の未来動画を教師側・生徒側の行動蒸留条件に共用し行動損失を動画生成へ伝える。

**主な貢献**

前chunkの行動潜在を再利用して少ステップ生成。RoboTwin2.0のPRO 6000で平均chunk推論5443.70→281.38ms（19.35倍）と報告。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 公開HTMLを取得し、関連する手法・評価記述を照合。全比較の追試なし。 公式リポジトリの訓練・推論・評価コードを確認。LICENSE.txtはFlash-WAMのdistillation等をCC BY-NC 4.0、wan\_vaをApache-2.0と明記するが、CoRe-WAM固有のコード名との対応不明のため実装全体のライセンスはunknown。HFリンクは教師・データであり専用生徒重みは未確認。 2026-12-30再確認: v2（2026-12-29）の正式書誌・版履歴・要旨確認。 公開Gitツリー再確認。LICENSE.txtのFlash-WAM/wan\_va記述とcorewam/の対応が不明な状態は継続。

### Mira-Action: Canonical Visual Action Maps for Robotic World Models

- ID: `WAM-0360`
- Published: 2026-12-22 · Updated: 2026-12-23
- Authors: Zeyuan He; Tianjia Liu; Yang-Tian Sun; Zehuan Huang; Rui Wang; Yan-Pei Cao; Li Jiang; Xiaojuan Qi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36781) · [PDF](https://arxiv.org/pdf/2612.36781) · [Project](https://vast-eden.ai/?p=mira-action)
- Tags: Mira-Action, canonical-coordinate-map, visual-action, cross-embodiment
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボット表面の基準姿勢における座標を画素ごとに格納するマップを動作表現とし、動画予測の条件または出力に用いる。

**主な貢献**

共通の視覚動作表現から形態固有の動作を学習デコーダまたは最適化で復元。RoboTwin2.0および実機の位置変化・視覚外乱で評価。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 2026-12-24再確認: v2で公式projectリンク追記、要旨の手法・結果は同等。公式サイト到達、動的Loading表示のため実装・重み未確認。

### HA-WAM: Hierarchical and Asymmetric Representation Supervision for V-JEPA World-Action Models

- ID: `WAM-0359`
- Published: 2026-12-22
- Authors: Xian Wu; Minghui Kung; Xuehang Yang; Liulong Ma
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36753) · [PDF](https://arxiv.org/pdf/2612.36753)
- Tags: HA-WAM, V-JEPA, DINO, VAE, camera-dropout
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ネイティブV-JEPA潜在WAMに対し、頭部カメラの浅層へVAE、手首カメラの中間層へDINOの教師信号を訓練時のみ付加する。

**主な貢献**

層・視点別の補助監督とカメラ欠落を組み合わせ、LIBERO-Plusで頑健性向上を報告。推論時には教師と補助headを削除。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 公開HTMLを取得し、関連する手法・評価記述を照合。全比較の追試なし。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### CPAR: Current-Anchored Future Prediction with Progressive Action Refinement for World Action Models

- ID: `WAM-0356`
- Published: 2026-12-21
- Authors: Qipeng Liu; Zeyu Yan; Qingbo Duan; Haojun Li; Wenzhao Lian
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.35237) · [PDF](https://arxiv.org/pdf/2612.35237)
- Tags: CPAR, single-step, action-refinement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

現在状態に時点に応じたノイズを加え未来を1ステップで予測し、疎な未来特徴を軽量行動デコーダへ段階注入する。

**主な貢献**

LIBERO98.1%、LIBERO-Plus78.2%、FastWAMとFastWAM-IDMに対してそれぞれ5倍超・9倍超の速度を報告。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### CLEAR: Combining Scene Changes and Action Trajectories for Robot Control

- ID: `WAM-0353`
- Published: 2026-12-20
- Authors: Jingxin Wang; Mingya Liu; Zhihao Xie; Junchao Huang; Feifan Huang; Shucheng Tu; Yan Xia; Li Jiang; Xinting Hu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.33052) · [PDF](https://arxiv.org/pdf/2612.33052)
- Tags: CLEAR, effect-space, ActionVAE
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

外見上の変化と同一変化を生む異なる姿勢・経路・把持タイミングを分け、効果潜在と行動軌跡潜在を学習する。

**主な貢献**

効果空間に幾何関係を課し、未来特徴から行動潜在とflow expertを条件付け。LIBERO99.1%、RoboTwin clean/randomized 93.86/90.92%、実機3タスク68.9%を報告。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Act by Drawing: Robot Actions as Pixels for World Action Models

- ID: `WAM-0347`
- Published: 2026-12-19
- Authors: Runzhong Huang; Jiayi Su; Xiaoqian Cheng; Mi Yan; Shengliang Deng; Xiaoguang Zhao; Zhizheng Zhang; He Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.32223) · [PDF](https://arxiv.org/pdf/2612.32223)
- Tags: action-panel, video-generation, pixel-action
- Model size: Wan2.2-5B backbone
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画画面内の正規化パネルに現時点の状態と未来の6自由度手先姿勢を描画し、生成画素から解析的に行動を復号する。

**主な貢献**

別行動トークンを必要としないWan2.2-5Bの共同動画目的。LIBERO-Plus 88.1%、Franka6実機タスク75.8%、Galbot3タスク58.3%と報告。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Ego-LAM: Learning Action-Grounded Latent Actions from Egocentric Human Videos for Robot Manipulation

- ID: `WAM-0346`
- Published: 2026-12-19
- Authors: Xiang Liu; Jun Lei; Liulong Ma; Shuyan Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.32128) · [PDF](https://arxiv.org/pdf/2612.32128)
- Tags: Ego-LAM, human-video, VQ-VAE
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボット・合成行動のVQ-VAEで実行可能なコードを学習し、映像側の潜在行動をそのコードへ直接整合する。

**主な貢献**

元CLAP方式比で映像から行動への再構成を人映像約12倍・ロボット約27倍改善と報告。VLA下流方策の検証は今後。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### AcrossWAM2.0: A Compact Adapter-Based Predictive Interface for Robot Policies

- ID: `WAM-0343`
- Published: 2026-12-19
- Authors: Yafei Zhang; Nan Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.31402) · [PDF](https://arxiv.org/pdf/2612.31402)
- Tags: AcrossWAM, feature-prediction, capacity-control
- Model size: 0.88–0.90B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結系VLMの表現を64×512の政策用コンテキストへ変換し、0.2秒・0.4秒先の特徴予測を任意に付加する。

**主な貢献**

LIBERO-10の3シードで非予測83.7%、直接87.7%、残差85.7%、容量対照83.7%。直接予測の差の区間は−7.0〜16.7ポイントで、予測誤差改善は制御改善の確証ではない。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 公開HTMLを取得し、要旨と関連手法・評価記述を照合。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs

- ID: `WAM-0340`
- Published: 2026-12-18
- Authors: Hua Hu; Zikang Zhou; Chengtai Cao; Peiliang Li; Xiaozhi Chen; Jianping Wang
- Venue: ICLR 2027 (arXiv comment)
- Links: [Paper](https://arxiv.org/abs/2612.30683) · [PDF](https://arxiv.org/pdf/2612.30683) · [Code](https://github.com/ZYT-AIM/PSF)
- Tags: sparse-attention, visual-routing, action-DiT
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

拡散型WAMの行動トークンが参照する視覚トークンを、層に応じて絞り込む。

**主な貢献**

層が進むにつれ候補を減らすスケジュールと学習ルータを組み合わせ、少ないデノイズ段数の操作と運転計画を評価。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 v1 §§2–4、本文リンク先の実装・LICENSEを確認。 公式GitHubに操作・運転の実装とMITのLICENSEを確認。

### Learning from Last-Mile Failures in Fine-Grained Robotic Manipulation

- ID: `WAM-0337`
- Published: 2026-12-18
- Authors: Yanzhe Chen; Zechen Bai; Zhijun Cao; Yiqi Lin; Guoqiang Liang; Kevin Yuchen Ma; Mike Zheng Shou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30370) · [PDF](https://arxiv.org/pdf/2612.30370) · [Project](https://showlab.github.io/CALM/)
- Tags: failure-data, last-mile-contact, contrastive-guidance
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

精密操作で成功軌道と途中まで同じ動きをする失敗を、破棄せずWAMの学習に使う。

**主な貢献**

軌跡末尾の成否対比を誘導に利用。6実機タスク平均で+12.8ポイントを報告する一方、途中から大きく外れた失敗が増える条件では改善が消えた。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 v1 §§3–5、Table 1、公式プロジェクト確認。+12.8ポイントは64.4→77.2%、95%区間\[3.4,21.9\]。ハードウェア全般の保証ではない。 公式コード・専用重み・実装ライセンスの公開は未確認。

### Dexterous In-Hand Reorientation via Proprioceptive World Action Model

- ID: `WAM-0334`
- Published: 2026-12-18
- Authors: Zitong Feng; Jiayi Chen; Jiangran Lyu; Li Yi; He Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30207) · [PDF](https://arxiv.org/pdf/2612.30207)
- Tags: proprioception, object-rotation, dexterity
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

手の固有感覚だけを入力に、多指手の運動と物体姿勢変化を予測しながら物体を回転させる。

**主な貢献**

外部カメラ・触覚を使わず、単一の目標条件付き方策で三つの回転軸に対応。22自由度Sharpa handでシミュレーションと実機を評価。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### Drift-WAM: Tailoring Video and Action Objectives for One-Step World-Action Models

- ID: `WAM-0332`
- Published: 2026-12-18
- Authors: Juil Koo; Jia-Wei Liu; Fu-Jen Chu; Shengyi Qian; Minhyuk Sung; Zhaoen Su
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29867) · [PDF](https://arxiv.org/pdf/2612.29867) · [Project](https://63days.github.io/drift-wam)
- Tags: one-step, future-alignment, drifting, inference-speed
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

単一パスの動画特徴を真の未来の特徴に合わせ、行動は多峰性を扱うdrifting損失で一段生成する。

**主な貢献**

多段教師を蒸留せず動画側と行動側に別の損失を設計。RoboTwin 2.0で92.6%、45.5 ms/チャンクは論文の測定条件下。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 v1 §§4–5、Table 1、公式プロジェクト確認。92.6%はClean93.5/Random91.8の平均、45.5 msは論文の推論測定で通信や実機制御周期ではない。 公式コード・専用重み・実装ライセンスの公開は未確認。

### STAGE-WAM: Hierarchical Generative Replay for Continual Robot Learning with World Action Models

- ID: `WAM-0328`
- Published: 2026-12-17
- Authors: Youssef Ghallab; Asif Hanif; Shreya Shukla; Liang Ma; Xiaodan Liang; Fakhri Karray; Ivan Laptev
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29539) · [PDF](https://arxiv.org/pdf/2612.29539) · [Code](https://github.com/Youssef-Ghallab/STAGE-WAM) · [Project](https://youssef-ghallab.github.io/STAGE-WAM)
- Tags: generative-replay, continual-learning, skill-stages
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / available / unknown

**概要（日本語）**

過去の操作を全軌跡として生成する代わりに、言語で指定した工程の途中から短い観測・動作列を再生する。

**主な貢献**

凍結モデルに対して行動が変化した工程を優先して再学習する。LIBERO-Longの既習課題の成功率8.9→70.4%は同予算の全軌跡リプレイ比較。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 学習・評価コードのツリーを確認。実装ライセンス未確認。公開LIBERO-Longのbase/CL1〜4 .pt: https://huggingface.co/YoussefGhallab/libero-long （モデル利用条件未確認）。

### WAMology: What Matters in World Action Modeling

- ID: `WAM-0323`
- Published: 2026-12-17
- Authors: Elie Aljalbout; Moritz Reuss; Alperen Degirmenci; Jenai Xuning Yang; Yashraj Narang; Fabio Ramos
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29375) · [PDF](https://arxiv.org/pdf/2612.29375)
- Tags: WAMology, ablation, video-supervision, DROID, observation-history
- Model size: 1.3B video backbone; separate frozen VLM
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画モデルの事前学習、予測損失、予測した未来を行動条件に使うことを切り分け、多数の比較実験で効果を調べる。

**主な貢献**

動画損失の除去はLIBEROでは影響が小さいが、DROIDで学習したRoboLab評価では38%から3%に低下。疎な観測履歴と凍結VLMを併用した構成はRoboLab-120で49.9%、MolmoSpacesで53.6%。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §4–6、表2・4・14。RoboLabとMolmoSpacesはシミュレーション。実機評価は別。本文はコードと学習済み重みの公開予定を記すが、入手先・実装ライセンスは未確認。

### Spec-WAM: Efficient World-Action Models with Feedback-Grounded Speculative Inference

- ID: `WAM-0320`
- Published: 2026-12-17
- Authors: Siyuan Yang; Ping He; Soheil Kolouri; Zhengzhong Tu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29141) · [PDF](https://arxiv.org/pdf/2612.29141)
- Tags: Spec-WAM, speculative-inference, feedback-latency, flow-matching, Franka
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

現在の動作中に次の映像・行動を仮生成し、実観測が来た時点で検証する既存WAM向け再学習不要の推論方式。棄却時は並行実行した回復経路を使う。

**主な貢献**

意思決定内でも将来のデノイズ状態を一括検証する。RoboTwin 2.0の未見指示でNext Forcingは146.68 ms・93.23%、比較のFaster-WAMは290.82 ms・92.52%。実機FR3でOpenWAMの平均遅延を従来の約1/1.78と報告。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–5と表2・5。主比較は回復用の2台目GPUを使用し、単一GPUの表は別条件。既存WAMの配布物と本手法の実装を区別し、公開実装・重み・実装ライセンスは未確認。

### GAF-WAM: Geometry-Aligned Features for Direct Geometric Conditioning within the Action Expert in World Action Models

- ID: `WAM-0315`
- Published: 2026-12-17
- Authors: Ying Chai; Chenghong Li; Yu Li; Rong Zhang; Yushuo Chen; Kaida Shi; Wei Min; Yebin Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28387) · [PDF](https://arxiv.org/pdf/2612.28387) · [Project](https://chaiying1.github.io/projects/GAF-WAM/)
- Tags: GAF-WAM, VGGT, geometry-conditioning, cross-attention, RoboTwin
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

現在の画像から凍結VGGTで抽出した幾何特徴と、予測動画特徴から変換した未来の幾何特徴を、行動生成に直接使う。

**主な貢献**

映像側の補助損失だけに頼らず、現在と未来の幾何を別々の交差注意で行動エキスパートへ渡す。LIBERO 99.15%、RoboTwin 2.0 92.37%を報告し、実機双腕でも別途評価。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–4と付録§11、公式サイト。リンク先GitHubは本確認時点でREADMEのみで、参照するコードは未確認。VGGT等の外部基盤重みは本手法の学習済み重みと別。実装ライセンスも未確認。

### Gae-WAM: Aligning Visual and Action Predictions through Geometric Action Effects

- ID: `WAM-0314`
- Published: 2026-12-17
- Authors: Zhirui Sun; Qin Wan; Xulong Bai; Chubin Zhang; Jianan Wang; Yansong Tang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28177) · [PDF](https://arxiv.org/pdf/2612.28177) · [Code](https://github.com/Sunzr25/gae_wam) · [Project](https://sunzr25.github.io/GaeWAM/)
- Tags: Gae-WAM, geometric-effects, cross-branch-consistency, viewpoint-perturbation, Astribot
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

映像予測と行動予測が、対象の画像内投影の変化と推定した世界座標系の変位という共通の幾何効果を学ぶ。

**主な貢献**

両枝に幾何参照と整合性損失を課す。Astribot S1の4実機課題各30回でImageWAMの62/120に対して68/120。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–4、表4、公式プロジェクトと著者GitHub。比較の改善は全条件一様ではない。公式コードアーカイブには重みが含まれないと明記。別配布先未確認。第三者コードは各ライセンスに従う。 実装ライセンス: MIT（著者追加部分）, https://github.com/Sunzr25/gae\_wam/blob/main/LICENSE。

### GoWAM: World Action Models with Subgoal Imagination

- ID: `WAM-0313`
- Published: 2026-12-17
- Authors: Jindi Lv; Junyi Bao; Chenxi Cheng; Peng Li; Guangqiang Wang; Yang Wang; Yun Ye; Xiaofeng Wang; Yuhao Zhou; Hongjie Wu; Chunlin Zhou; Jiancheng Lv; Guan Huang; Zheng Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28160) · [PDF](https://arxiv.org/pdf/2612.28160) · [Code](https://github.com/Go-WAM/GoWAM) · [Project](https://go-wam.github.io/)
- Tags: GoWAM, subgoal-imagination, self-distillation, video-supervision, RoboDojo
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

短期の観測未来だけでなくサブタスク終了時の映像も予測し、履歴を参照する教師から現在観測だけを使う生徒に蒸留する。

**主な貢献**

学習時のみサブゴールと履歴を使い、推論時は動画生成なしで行動を出す。RoboDojo平均スコア10.64・成功率7.25%、著者の別の実機3課題で全体90%を報告。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–4、表2・3・11。公式リポジトリと非ゲートのLIBERO-Plus/RoboDojo .ptを確認: https://huggingface.co/WhitemainJoey/GoWAM 。実機用チェックポイントと重みライセンスは未確認。 実装ライセンス: MIT（第三者部分を除く）, https://github.com/Go-WAM/GoWAM/blob/main/LICENSE。

### Cardea: Learning How Much Robot Policies Should Rely on Imagination

- ID: `WAM-0311`
- Published: 2026-12-16
- Authors: Xiuyu Yang; Haoyu Zhen; Yuncong Yang; Junyi Cao; Xueyang Yu; Chuang Gan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.27229) · [PDF](https://arxiv.org/pdf/2612.27229) · [Project](https://orangesodahub.github.io/Cardea/)
- Tags: Cardea, imagination-gate, adaptive-attention, RoboTwin, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動トークンが予測未来を参照する度合いを制御し、状態に応じて使い分ける。基盤の動画・行動モデルを凍結し、軽量なゲート方策をタスク成功で学ぶ。

**主な貢献**

予測未来自体は変えず、未来への注意だけを連続的に調節する。RoboTwin 2.0の難7タスクで63.8%、良い方の固定端点59.7%、3候補からタスク別に選ぶ固定ゲート61.3%。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿・書誌と本文を確認。Table 2の難7タスクはclean-to-clean・評価100場面/タスク、3 seed。公式GitHubはMIT表記の紹介用リポジトリ（https://github.com/UMass-Embodied-AGI/Cardea、ツリーに実装なし、公開リリースなし）。実装・重み・そのライセンスは未確認。

### You Only Denoise Once: L₁ Fine-Tuning for One-Step Action Prediction in World Action Models

- ID: `WAM-0310`
- Published: 2026-12-16
- Authors: Haodong Li; Shaoteng Liu; Wei Huang; Tianyu Wang; Chongjian Ge; Shuai Yang; Chenzhi Liu; Zanyi Wang; Xi Chen; Xiaojuan Qi; Yukang Chen; Zhe Lin; Manmohan Chandraker
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.27170) · [PDF](https://arxiv.org/pdf/2612.27170) · [Code](https://github.com/adobe-research/ASimpleWAM/tree/main/L1FT) · [Project](https://haodong2000.github.io/L1FT)
- Tags: L1FT, one-step-denoising, flow-matching, FastWAM, RoboTwin, LIBERO
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / available / non-open-source

**概要（日本語）**

反復してノイズを除く事前学習済みWAMを、実演行動チャンクに対する単段L1損失で再調整する。教師モデルからの蒸留は使わず、構造と既存の非行動損失を維持する。

**主な貢献**

FastWAM・ImageWAM・FasterWAMで比較し、RoboTwin 2.0の素の1段推論に比べ成功率を順に22.2・57.4・24.6ポイント改善。元の多段方策に対する速度比は同比較で約3.3〜4.3倍。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿・書誌と本文を確認。本文のLIBERO/RoboTwin評価・実機動的把持節を確認。公式L1FT実装のルートLICENSEはAdobe Research License（非商用研究限定）：https://github.com/adobe-research/ASimpleWAM/blob/main/LICENSE 。別途HF https://huggingface.co/haodongli/L1FT に2ベンチ各3種類のmodel.pt、カードにApache-2.0表記（取得・実行未検証）。

### WAIM: Scaling Cross-Embodiment Manipulation with World Action Image Models

- ID: `WAM-0307`
- Published: 2026-12-16
- Authors: Xuan Lv; Yuhang Huang; Junyan Xu; Yijie Tang; Zhiyuan Yu; Zhinan Yu; Shilong Zou; Jiazhao Zhang; Xinwang Liu; Wei Chen; Renjiao Yi; Chenyang Zhu; Ruizhen Hu; Kai Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26898) · [PDF](https://arxiv.org/pdf/2612.26898)
- Tags: WAIM, action-image, cross-embodiment, video-diffusion, RoboTwin, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

手先姿勢とグリッパー状態を機体間で共通の画像列に描画し、先のRGB観測とあわせて予測する。機体ごとの小さな行動デコーダが共有特徴から数値指令を生成する。

**主な貢献**

対象機体の行動付きデータ量を固定して他機体のデモを増やす比較と、対象機体にないタスクの転移評価を実施。実機2機種×3タスクで機体別学習のπ0.5を平均10.84ポイント上回った。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿・書誌と本文を確認。§4/Table 5：FrankaとAgiBot G2で各組20試行。約7,000時間はシミュレーションと実機の混合集合で、転移実験も対象機体の他タスク学習あり。本文リンクのAgiBotデータは本モデル重みではない。公式実装・重み・実装ライセンス未確認。

### CoLa-WAM: Learning Compact Task-Aware Latents for Real-Time World Action Models

- ID: `WAM-0305`
- Published: 2026-12-16
- Authors: Zhinan Yu; Yuhang Huang; Yijie Tang; Xuan Lv; Zhiyuan Yu; Junyan Xu; Zheng Qin; Jiazhao Zhang; Yongjun Wang; Renjiao Yi; Chenyang Zhu; Ruizhen Hu; Kai Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26488) · [PDF](https://arxiv.org/pdf/2612.26488)
- Tags: CoLa-WAM, compact-latent, DINOv3, Depth-Anything-3, one-step-denoising, LIBERO-Plus
- Model size: 0.5B (0.3B trainable + 0.2B frozen)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

DINOv3とDepth Anything 3の特徴を言語・ロボット状態で絞り込み、履歴も含めた潜在表現を作る。未来の特徴残差と行動を共同学習するが、実行時は未来残差の生成を省き、視覚コンテキストから行動チャンクを出す。

**主な貢献**

0.5B版はLIBERO 98.8%、追加学習なしのLIBERO-Plus 87.4%。RTX 4090 Dで事前コンパイル・言語埋め込みキャッシュ・1段デノイズの条件では平均16.5 ms/チャンク。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿・書誌と本文を確認。本文のDeployment・Tables 1,2,9確認。16.5 msはウォームアップ後・バッチ1・入出力CPUメモリ、ロボットの制御周波数ではない。公式実装・重み・実装ライセンス未確認。

### HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling

- ID: `WAM-0297`
- Published: 2026-12-15
- Authors: Xinjiang Wang; Xia Chen; Zhihao Sun; Taojun Ding; Wenhao Hu; Tingyang Xiao; Wei Feng; Yuhan Guo; Haoyi Jiang; Yu Zhong; Wenkang Hu; Jiawei Li; Yiwei Jin; Sicheng Yu; Mengao Zhao; Ziang Li; Chaodong Huang; Hongyu Xie; Xinjie Wang; Sen Wang; Mengchen Ma; Zihao Chen; Zhengmao Sun; Kun Wu; Haoran Wang; Jinchuan Zhang; Wei Xu; Ruigang Yang; Liu Liu; Zhizhong Su
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24933) · [PDF](https://arxiv.org/pdf/2612.24933) · [Project](https://horizonrobotics.github.io/HWM/)
- Tags: HWM-0, Horizon-Robotics, unified-world-model, heterogeneous-data, shared-task-space
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / available / unknown

**概要（日本語）**

人間の一人称映像、実機実演、シミュレーションを合わせた10万時間超から、身体的理解、視覚的未来と行動を学習する統合世界モデル。

**主な貢献**

共通タスク空間の運動と機体固有制御を扱い、未観測の教師信号にはマスクを用いる。5ベンチマークの個別後学習なしの共通重み評価と、適応を含む別の評価を区別する。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 重み: https://huggingface.co/collections/HorizonRobotics/hwm-6abd232fac57efd5e0b9b348 。 公式GitHub（https://github.com/HorizonRobotics/HWM）はREADMEと素材のみ確認、実装・実装ライセンス不明。公式HFでRoboTwin等の用途別公開重みファイルを確認。論文の共通チェックポイントや重みライセンスの公開は未確認。

### Grounding Dexterous World Action Models in Physical Representations

- ID: `WAM-0296`
- Published: 2026-12-15 · Updated: 2026-12-16
- Authors: Chaojian Shi; Xulan Qiu; Hangxu Liu; Kaipeng Fang; Xuekun Jiang; Jinghao Yan; Jiafei Cao; Zhaoyang Lyu; Jiarong Xu; Yunsong Zhou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24998) · [PDF](https://arxiv.org/pdf/2612.24998) · [Project](https://sage-physicalai.github.io/sage-dexman.github.io/)
- Tags: Sage-DexMan, dexterous-hand, 3D-point-flow, kinematics, physical-consistency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

多指ハンドによる操作で、将来映像と行動の間に手・物体の3D点フローと手の運動学的構造を持たせ、4種類の出力を共同予測する。

**主な貢献**

カメラ投影、局所3D運動、順運動学で隣り合う出力を結び、映像と関節指令の整合性を学習する。論文の22シミュレーション課題で53.2%、実機6課題各20試行で平均62.5%と報告。各最強比較法との差は+5.6、+16.7ポイント。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 手法§3・実験§4（実機表2）を確認。論文掲載のプロジェクトURLは確認時404、Codeリンクはプロジェクト親ページ。実装・重み・ライセンス未確認。 v2がプロジェクト・コードのリンクを訂正（科学的内容に変更なし）。訂正後は両ページに到達。公式 https://github.com/Sage-PhysicalAI/Sage-DexMan の公開計画では実装と学習済みチェックポイントは未公開、実装ライセンス未確認。

### Worlds Teach, Actions Execute: Decoupled World-to-Action Distillation for Robot Manipulation

- ID: `WAM-0293`
- Published: 2026-12-15
- Authors: Yajie Li; Bozhou Zhang; Chun Gu; Xiaofei Wei; Nan Song; Xiatian Zhu; Li Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.23828) · [PDF](https://arxiv.org/pdf/2612.23828) · [Project](https://logosintelligencelab.github.io/DAWN/)
- Tags: DAWN, distillation, training-only-world-model, video-dynamics
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画世界モデルを学習時だけ教師に使い、配備時は現在の観測と指示から動作を直接出す。

**主な貢献**

動作側と外観を受け持つ補助生成枝が教師特徴を共同再構成し、配備では教師も補助枝も除く。RTX 4090で常時世界モデルを動かす変種の148.5 msに対し79.6 ms。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 公式プロジェクトと実機動画を確認。実装・重み・実装ライセンスは未確認。

### WindowWorld0: The Interface Between Video Prediction and Robot Control

- ID: `WAM-0292`
- Published: 2026-12-14 · Updated: 2026-12-21
- Authors: Bingye Chen; Hao Dong; Hongfei Niu; Houlong Xiong; Naiting Zhong; Peisen Jia; Qian Zhu; Ran Cheng; Travis Davies; Wenqun Wang; Xiaoqi Li; Xinyi Xie; Xiuxiu Zhang; Yiyu Ren; Youchao Zhang; Youzhang He; Zechen Wang; Zhenqi Qiu; Ziyang Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.22650) · [PDF](https://arxiv.org/pdf/2612.22650)
- Tags: WindowWorld0, video-action, measured-trajectory
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視点ごとの未来動画潜在と32ステップの行動チャンクを共同生成する。足りない視点はパディングせず、手先行動は実測軌跡から現在姿勢に対する相対値を作る。

**主な貢献**

動画の疎な時間窓と状態・行動の高頻度系列を分け、動画追加の効果とインターフェースの効果を実機で比較した。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 要旨では従来の主要手法・評価を確認。改訂箇所の全差分は未確認。

### AuxGeoWAM: Auxiliary Geometry Denoising for World Action Models

- ID: `WAM-0289`
- Published: 2026-12-14
- Authors: ZhiYuan Feng; Zhenhua Liu; Yu Deng; Jianfeng Xiang; Sicheng Xu; Qixiu Li; Sen Ye; Chengbo Yuan; Zelong Lv; Lin Luo; Jiaolong Yang; Baining Guo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.21728) · [PDF](https://arxiv.org/pdf/2612.21728)
- Tags: AuxGeoWAM, geometric-supervision, training-only
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

現在と未来のXYZ点マップを復元する訓練用の補助枝を加える。シミュレーションでは深度真値を使い、推論では補助枝を取り除く。

**主な貢献**

幾何枝は視覚特徴を読むが方策へ幾何トークンを渡さない非対称注意により、勾配による幾何監督と実行時の入力依存を分けた。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Spotlight-WAM: Interaction Grounding for Few-Shot Robot Manipulation

- ID: `WAM-0288`
- Published: 2026-12-14
- Authors: Shin-Fang Chng; Hanwen Yang; Zirui Wang; Huangying Zhan; Yi Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.22905) · [PDF](https://arxiv.org/pdf/2612.22905) · [Project](https://gtk-lab-sw.github.io/SpotlightWAM/)
- Tags: Spotlight-WAM, interaction-grounding, few-shot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

指示とカメラから各段階の操作対象を推定・追跡し、その符号付き距離マップをWAMの入力と将来予測の教師に使う。

**主な貢献**

少数デモでどの対象にいつ作用するかを明示し、大規模事前学習と組み合わせて比較した。推論時も対象の推定を用いる。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### WAMU: Understanding How World Action Models Use Video Representations to Generalize

- ID: `WAM-0287`
- Published: 2026-12-14
- Authors: Lishan Yang; Ruibiao Zhu; King Hang Wong; Chang Dong; Xiulin Cui; Lingqiao Liu; Feras Dayoub
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.21654) · [PDF](https://arxiv.org/pdf/2612.21654)
- Tags: WAMU, video-action-coupling, OOD
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画・行動ストリームの結合方式や事前学習だけを変えた9種を比較し、動画表現から読み取れる情報と方策が実際に使う情報を分けて調べる。

**主な貢献**

同じ事後学習条件でも結合方式で分布外性能が変わることを確認。提案の注意分散指標は結合方式の各系列内での関連を示し、一般の性能保証ではない。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy

- ID: `WAM-0286`
- Published: 2026-12-14
- Authors: Jini Yang; Chenglin Cui; Seungryong Kim; Changjae Oh
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.22942) · [PDF](https://arxiv.org/pdf/2612.22942) · [Project](https://cvlab-kaist.github.io/TAM)
- Tags: Track-Action-Model, 3D-tracking, synthetic-to-real
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

RGB-D観測と言語指示から密な3D点軌跡を予測し、関連点の潜在表現から姿勢列とグリッパ指令を生成する。

**主な貢献**

事前学習済み動画拡散型点追跡器を操作に転用し、行動学習中も密な点軌跡の教師信号を維持する。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 リンク先GitHubはREADMEと素材のみ。実装・重み未確認。

### ScaleMore: Scaling Object Motion Representations for Robotic Manipulation

- ID: `WAM-0282`
- Published: 2026-12-14
- Authors: Shouwang Huang; Zihui Zhang; Jinxi Li; Hao Li; Yafei Yang; Peng Yun; Jianan Wang; Bo Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.22658) · [PDF](https://arxiv.org/pdf/2612.22658) · [Project](https://vlar-group.github.io/ScaleMore.html)
- Tags: ScaleMore, object-motion, video-pretraining
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

汎用3Dモデルで抽出した物体運動を多様な動画から事前学習し、動作と共同学習して操作方策に移す。

**主な貢献**

動画の画素をそのまま生成する代わりに、機体アラインメントを要しない物体中心の時空間運動表現を予測する。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 プロジェクトではコードは公開予定。

### Deletion Tuning for JEPA World Models: Subtractive Adaptation for Robot Control

- ID: `WAM-0285`
- Published: 2026-12-12
- Authors: Jonathan Gallagher
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.20225) · [PDF](https://arxiv.org/pdf/2612.20225)
- Tags: Deletion-Tuning, RoboJEPA, adaptation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

事前学習済みRoboJEPAの重み値を更新せず、MLPの上向き射影に要素ごとの二値マスクを学習し、見え方の変化に適応する。

**主な貢献**

追加の低ランク重みではなく既存重みの選択的な無効化で適応する。4Bで報告された約97–99%は全調整による改善量に対する比率で、成功率ではない。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Fast Inference, Better Generalization: Region-Aware Supervision for World Action Models

- ID: `WAM-0277`
- Published: 2026-12-11
- Authors: Xiaoyang Liu; Xi Ye; Mengfei Xia; Jun Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18449) · [PDF](https://arxiv.org/pdf/2612.18449)
- Tags: RAS-WAM, regional-supervision, Fast-WAM
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

タスクに関係する領域の動画予測損失を訓練時だけ重くする。LIBERO-PlusとRoboTwinの5タスクで、推論計算を増やさずに成功率が改善したと報告した。

**主な貢献**

領域内で正規化した動画速度損失の重みを変え、動画を生成しない推論でも行動表現に効くかを検証する。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。

### Action-Conditioned Video World Model as a Generalist Robotic Data Platform

- ID: `WAM-0275`
- Published: 2026-12-11
- Authors: Weiyang Jin; Haoyu Wu; Songchun Zhang; Jun-hao Zhuang; Yaowei Li; Zihan Su; Yuming Li; Haoran Li; Xinyu Lian; Xiaoxiao Ma; Sihan Xu; Shuai Liu; Haoyang Huang; Zeyue Xue; Nan Duan; Xihui Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18985) · [PDF](https://arxiv.org/pdf/2612.18985) · [Code](https://github.com/WayneJin0918/Echo-RoboWorld) · [Project](https://waynejin0918.github.io/echo-roboworld-page/)
- Tags: Echo-RoboWorld, synthetic-demonstration, command-provenance
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

両腕の手先指令を視点ごとに投影し、ロボット頭部カメラの未来動画を生成する。生成動画には元の指令と来歴を添え、成功ラベルは付けない。

**主な貢献**

同じ初期画像から指令を保持・反転する反事実テストと、実際に指令列を保持するデータ化を組み合わせた。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 実装LICENSEは権利留保。プロジェクトの重みリンクは制限付きで取得可否未確認。 https://github.com/WayneJin0918/Echo-RoboWorld/blob/main/LICENSE

### MIRACLE: A Benchmark for Robot Imitation from Actionless Demonstrations under Embodiment Shift

- ID: `WAM-0270`
- Published: 2026-12-10
- Authors: Ali Younes; Vignesh Prasad; Davide Tateo; Georgia Chalvatzaki
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16936) · [PDF](https://arxiv.org/pdf/2612.16936) · [Code](https://github.com/Alonso94/MIRACLE)
- Tags: imitation-from-observation, cross-embodiment, initial-state-shift, benchmark
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

行動ラベルのない同一デモを、制御インターフェースの違う機体で学ぶ模倣評価。タスク・機体・初期配置のずれを分け、Frankaへの移行も調べた。

**主な貢献**

同じ方策を初期配置のずれの強さ別に評価し、実機リセットと行動をシミュレータに再生して接触タスクの転移失敗を切り分ける。

**確認記録**

- Checked: 2026-12-12 · Review: verified
- arXiv v1書誌・初稿日を確認。§V・VII。実機600試行。比較は校正した点質量シミュレータからの転移であり、一般的な実機性能を示さない。MIRACLEの環境実装およびAlfa-dの学習実装は公開・MITを個別に確認: https://github.com/Alonso94/MIRACLE/blob/main/LICENSE および https://github.com/Alonso94/Alfa-d/blob/main/LICENSE 。学習済み重みは未確認。

### Generative Action Synthesis: Inferring Robot Actions from Kinematic Demonstrations

- ID: `WAM-0269`
- Published: 2026-12-10
- Authors: Elvis Hsieh; Wen-Han Hsieh; Zu Wang; Jiahe Pan; AndrÃ© GonÃ§alves Gomes; Xiaowen Qiu; Preston Culbertson; Zhenjia Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17334) · [PDF](https://arxiv.org/pdf/2612.17334) · [Project](https://generative-action-synthesis.github.io)
- Tags: GAS, kinematic-demonstration, action-relabeling, contact
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

手の観測関節角と実際の指令の差を、テレオペデータから学び、運動学だけを記録した実演に行動ラベルを補う。

**主な貢献**

視覚履歴・未来観測・手状態を使う条件付き生成で接触時の指令残差を推定し、状態コピーや固定オフセットと比較した。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–5と公式動画確認。未来フレームはオフライン再ラベル用で、展開時に未知の未来を入力する方策ではない。

### Diagnose Before You Distill: Few-Step World-Action Models Without Training

- ID: `WAM-0267`
- Published: 2026-12-10
- Authors: Zihan Su
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17052) · [PDF](https://arxiv.org/pdf/2612.17052)
- Tags: EasyWAM, few-step-inference, training-free, denoising-ablation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

WAMのデノイズ回数を減らし、蒸留前にどの条件付けや推論設定が1ステップ性能を落とすか調べる。

**主な貢献**

動画から行動への条件付け不整合、過大なガイダンス、純ノイズ端点での速度推定を切り分け、再学習なしの補正を検証。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–6確認。RoboTwin 2.0のランダム化条件で補正LingBot-VA 88.6%、元設定比推論10.3倍との報告。実機サーボ速度ではない。OpenMOSS/EasyWAMは比較対象の公開実装。論文の全補正を再現する著者実装は未確認。

### Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models

- ID: `WAM-0266`
- Published: 2026-12-10
- Authors: Jiayi Zhou; Zuntao Liu; Xiuying Wang; Sifeng Shang; Chenyu Lin; Kaiyang Zhou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16972) · [PDF](https://arxiv.org/pdf/2612.16972)
- Tags: MIRAI, latent-world-action, future-marginalization, minimum-bayes-risk
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動なし動画で潜在行動モデルと動画世界モデルを学習し、推論時は複数の想像した未来から行動を選ぶ。

**主な貢献**

単一の未来に依存せず、最小ベイズリスク復号によって複数未来を考慮した潜在行動を選択する。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–4確認。CALVIN ABC-Dで連続達成数3.73→4.34の比較。行動ラベル不要なのは事前学習であり全工程ではない。

### GeoAlign-WAM: A 4D World Action Model for Generalizable and Robust Robot Manipulation Using Video Foundation Prior

- ID: `WAM-0264`
- Published: 2026-12-10
- Authors: Zirui Li; Yujie Yan; Zhi Hou; Runjia Tan; Lei Yang; Yangang Ren; Ziwei Liu; Chen Lv
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16256) · [PDF](https://arxiv.org/pdf/2612.16256) · [Project](https://lzrbit.github.io/GeoAlign-WAM/)
- Tags: GeoAlign-WAM, pointmap, Cartesian-control, occlusion
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

基座座標系の画素整列3D点マップとRGBを動画事前モデルに与え、現在の観測から操作コマンドを生成する。

**主な貢献**

未来潜在から作る補助行動列を主行動列に対称損失で整合し、構造化注意により推論時は未来生成側を外せる。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§4–6・公式サイト確認。Fast WAM比はLIBERO-Occ +11.9ポイント、実機3課題平均+13.3ポイント。全ての摂動で改善するわけではない。

### Lend Me Your Hands: Exploring Egocentric-Only Pretraining of World Action Models

- ID: `WAM-0260`
- Published: 2026-12-09
- Authors: Kaiwen Song; Tenghui Wang; Kerui Ren; Yuping He; Jinkai Cui; Haoyu Guo; Chunhua Shen; Tao Lu; Junting Dong; Mulin Yu; Juyong Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.15069) · [PDF](https://arxiv.org/pdf/2612.15069) · [Project](https://kevin2000a.github.io/lend_me_your_hands/)
- Tags: egocentric-pretraining, human-demonstrations, action-representation, data-scaling
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人の一人称動画によるWAM事前学習について、行動座標系、動画のみの学習、外観やカメラ運動を比較する。

**主な貢献**

ロボット後学習を固定し、人動画17,500時間とロボット8,300時間を学習サンプル数を揃えて比較。改善幅を基準とした約90%で、絶対成功率90%ではない。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨とHTMLを確認。人のみは事前学習段階の条件で、ロボット後学習は別。

### DAGR-WAM: Delayed Action-Gradient Release for World Action Models

- ID: `WAM-0258`
- Published: 2026-12-09
- Authors: Enrique Sanchez; Brais Martinez; Isma Hadji; Georgios Tzimiropoulos
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.14879) · [PDF](https://arxiv.org/pdf/2612.14879)
- Tags: gradient-routing, video-backbone, joint-training, robustness
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画バックボーンと行動ヘッドの同時訓練で、学習初期のみ行動損失のバックボーンへの勾配を遮断する。

**主な貢献**

動画特徴を対象環境に先に適応させ、行動ヘッドは初期から訓練し、後で行動勾配を解放する。凍結後の微調整や勾配スケールと比較。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML手法を確認。潜在次元崩壊への直接対策ではない。

### PAD-WAM: Predict As Needed in World Action Model

- ID: `WAM-0257`
- Published: 2026-12-09
- Authors: Jun Sun; Hao Guo; Wanjun Cao; Jiaao Li; Yunfeng Wu; Ning Liu; Liang Dong; Liwei Xu; Juncheng Guo; Hongyin Zhang; Shangke Lyu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.14844) · [PDF](https://arxiv.org/pdf/2612.14844)
- Tags: adaptive-foresight, gating, action-distillation, efficient-inference
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

現在観測から、未来予測を使う経路と直接行動を生成する経路をチャンク単位で選ぶWAM。

**主な貢献**

報酬でゲートと直接経路を学習し、予測経路からも蒸留。LIBERO-Plusで成功73.7%、予測利用58.9%、常時予測比較で推論1.35倍。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML手法を確認。速度は論文内のFast-WAM-IDM比較で、エッジ機器一般の測定ではない。

### What Do Continual World Action Models Actually Forget?

- ID: `WAM-0249`
- Published: 2026-12-08
- Authors: Thengane, Vishal; Zhu, Bin; Wang, Xilu; Li, Yunpeng; Phung, Son Lam; Bouzerdoum, Abdesselam; Zhu, Xiatian; He, Shengfeng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.13298) · [PDF](https://arxiv.org/pdf/2612.13298)
- Tags: continual-learning, spark, inverse-dynamics, readout, generative-replay
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

継続学習したWAMの忘却を、元の行動ヘッドと予測未来から逆動力学で読み出した行動に分けて調べる。予測未来に残る情報の活用と、凍結した本体への接頭トークン追加を検証。

**主な貢献**

LIBEROの比較で元の行動誤差の増加が逆動力学経由より大きい。表現の消失と読み出しの不調を区別し、凍結表現上の模倣学習も対照にする。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 本文のReGen重みリンクは比較対象で、SPARK実装・重みの公開根拠とはしない。

### Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation

- ID: `WAM-0247`
- Published: 2026-12-08
- Authors: Liu, Moyang; Gao, Chen; Zheng, Yuhang; Zang, Yujie; Hu, Qingda; Zheng, Yupeng; Hong, Yizhou; Yang, Zhiwei; Yan, Shuicheng; Liu, Si; Ding, Wenchao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.13532) · [PDF](https://arxiv.org/pdf/2612.13532) · [Project](https://bl9cksheep.github.io/touch-in-the-loop/)
- Tags: touchcompass, touchatlas, tactile, multi-rate, contact-rich
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

105タスクの視覚・触覚・言語・行動データTouchAtlasと、触覚を予測と実行の両方に戻すTouchCompassを提案する。

**主な貢献**

低速の未来予測、高速の現在行動補正、中間の次チャンク調整を分ける。実機8タスク平均スコア73.75対最強比較50.75、追加事前学習後79.75（成功率ではない）。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公式コードページ https://github.com/bl9cksheep/touch-in-the-loop-code はREADMEのみで今後公開と明記。https://huggingface.co/bl9cksheep/TouchCompass のファイル一覧では重み未公開。TouchAtlasのデータ案内とは別。

### UniWAVE: Unifying World as Video for Embodied Intelligence

- ID: `WAM-0255`
- Published: 2026-12-07
- Authors: Yikun Miao; Hongrui Yin; Zhiming Liu; Teng Xi; Xiaoyi Pang; Quanxin Shou; Ziyu Wang; Bohai Gu; Haodong Wang; Guoxin Zhang; Pengfei Wan; Song Guo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.11656) · [PDF](https://arxiv.org/pdf/2612.11656) · [Project](https://joshmiao.github.io/UniWAVE/)
- Tags: action-video, orthographic-projection, inverse-dynamics, video-latents
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

手先位置・姿勢・グリッパ指令をロボット座標系の三面図に描き、動画生成モデルの表現へまとめる。

**主な貢献**

既知の指令の圧縮・復元試験で正投影CNNの位置誤差P95は3.938 mm、透視投影CNNは6.292 mm。実測軌道精度とは別。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の表S16・S18。803 msはA800で32指令生成、テキスト埋め込みキャッシュあり。公式ページの公開コード・重みは確認できず。

### Watching the Demo, or Ignoring It? Demonstration-Faithful In-Context Imitation for World Action Models

- ID: `WAM-0252`
- Published: 2026-12-07
- Authors: Zhao, Haoyu; Xie, Shanrui; Lin, Xingyao; Tang, Pin; Wang, Xudong; Zhang, Guibin; Jin, Yeying; Ye, Ziyi; Yan, Shuicheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.11911) · [PDF](https://arxiv.org/pdf/2612.11911) · [Code](https://github.com/gulucaptain/RoboKata) · [Project](https://gulucaptain.github.io/RoboKata/)
- Tags: robokata, in-context-imitation, demonstration-fidelity, counterfactual
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

示範動画の特徴を行動生成側から直接参照し、予測未来の特徴に対応するコマを選ぶ。対象・経路等を一要因ずつ変える反事実ペアで学ぶ。

**主な貢献**

最終成功と指定経由点を通る厳密成功を区別する。RoboKata-Benchで厳密成功51.2%→63.2%。この数値は実機の汎用性能ではない。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公開実装はMIT（https://github.com/gulucaptain/RoboKata/blob/main/LICENSE）。 公式の https://huggingface.co/gulucaptain/RoboKata で adapter.safetensors とApache-2.0のカード表示を確認。MIT実装とは別で、基盤重み全体ではない。

### FGA-WAM: Flexible Grounded Acceleration Across Autoregressive and Non-Autoregressive World Action Models through Joint Video-Action Signals

- ID: `WAM-0250`
- Published: 2026-12-07
- Authors: Kim, Jinhee; Han, Seokho; Wang, Dongwei; Zheng, Yuxi; Tang, Zijia; Liu, Yudong; Shao, Zishan; Fu, Yuzhe; Jeon, Kang Eun; Chen, Yiran; Ko, Jong Hwan; Yang, Huanrui
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.12151) · [PDF](https://arxiv.org/pdf/2612.12151)
- Tags: action-expert, cross-modal-fingerprint, block-skipping, inference
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

映像の文脈と行動状態の両方に基づき、前回と重複しやすい行動エキスパートのブロックを判定して省略する。自己回帰型と非自己回帰型のWAMを対象にする。

**主な貢献**

4種類のWAMで行動側ブロックの51.6〜60.2%を省略。LIBEROで密な推論との差1.6ポイント以内、最大1.45倍はチャンク単位の比較。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実装・専用チェックポイントの公開は未確認。

### SpikeWAM: Spike-Based World Action Model

- ID: `WAM-0246`
- Published: 2026-12-06
- Authors: Liu, Xiaoli; Zhang, Malu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.09558) · [PDF](https://arxiv.org/pdf/2612.09558)
- Tags: SNN, spiking-attention, latent-future, energy-estimate
- Model size: 0.32B（Meta-World評価構成）
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

スパイク型Transformerが連続の動作と将来の潜在特徴を学ぶ。フロー時刻に応じて膜電位保持と発火しきい値を調整する。

**主な貢献**

スパイク時間内の状態を連続値として読み出し、将来予測と制御を共有化。省エネルギーの数値は演算量等からの推定で、ニューロモーフィック実機での電力計測ではない。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実行可能な学習済み重みは未確認。

### TouchWAM: Unification Unlocks Scale for Tactile Dexterous World Action Models

- ID: `WAM-0243`
- Published: 2026-12-06
- Authors: Zhou, Jianyi; Li, Yunhao; Pei, Jiangbo; Hong, Feiyang; Sun, Maosheng; Tang, Kai; Qu, Junyu; Zhang, Daoxuan; Wei, Yujie; Cen, Yongjue; Wang, Xushi; Dai, Weisheng; Gao, Ziteng; Hu, Kaiyu; Guan, Weili; Yang, Shuo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.09653) · [PDF](https://arxiv.org/pdf/2612.09653) · [Code](https://github.com/PhanesAI/TouchWAM)
- Tags: tactile-world-action, egocentric-demonstrations, contact-reflex, cross-embodiment
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

異なる手・腕座標・触覚センサを共通表現にそろえ、計測器のない人間動画から推定した接触も学習に加える。映像・行動・触覚を予測する。

**主な貢献**

計測触覚と予測のずれで実行を補正し、必要時は早めに再計画する。動画から推定する触覚と実測触覚を区別し、公開チェックポイントも用途別に分かれる。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公開実装はApache-2.0（https://github.com/PhanesAI/TouchWAM/blob/main/LICENSE）。 公式HFの https://huggingface.co/PHANES-AI/TouchWAM-Pretrain と https://huggingface.co/PHANES-AI/TouchWAM-DexJoCo-VA で model.safetensors とApache-2.0のカード表示を確認。

### EdgeWAM: An Efficient One-Step World Action Model for Low-Cost Edge Device Manipulation

- ID: `WAM-0245`
- Published: 2026-12-05 · Updated: 2026-12-09
- Authors: Zhong, Dake; Wai, Choo Sin; Zhang, Jingye; Ding, Zirong; Song, Guorui; Wang, Guocun; Zhang, Luyuan; Chen, Kangjie; Yang, Minghao; Xiao, Siyao; Zhang, Yuhong; Liu, Zhifang; Wang, Haoqian
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.08581) · [PDF](https://arxiv.org/pdf/2612.08581)
- Tags: edge-inference, one-step-decoder, Jetson-Orin-NX, kinematics
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画モデルの浅い16ブロックから行動特徴を読み出し、学習時のみ点群マップの補助損失を使う。運動学を考慮したデコーダが一度で動作チャンクを出力する。

**主な貢献**

Orin NX 16GB・TensorRT FP16で32動作のチャンク推論122 ms、最大6.0 GB。言語は事前符号化。AgileX PiPERの実機3タスク各20回で評価。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv v2の著者・投稿履歴を確認。v1/v2のHTML本文テキストを比較し、手法・評価数値の変更は確認されず。実装と学習済み重みは未確認。

### RAPID-WAM: Rethinking the World-Action Interface for Compact Action Decoding

- ID: `WAM-0244`
- Published: 2026-12-05
- Authors: Ma, Xiaoheng; Lai, Yichen; Zhang, Jinhao; Wang, Hongrui; Zhang, Fan; Chung, Law Fu; Hu, Biying; Liu, Yuyao; Yang, Can
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.08628) · [PDF](https://arxiv.org/pdf/2612.08628)
- Tags: feature-intervention, selective-readout, compact-action-decoder, latency
- Model size: 15.68M（action-only行動側、readout込み。全モデルではない）
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画バックボーンの複数深度から、タスク条件付きクエリで行動に必要な情報を読み出し、小型の動作デコーダへ渡す。

**主な貢献**

Fast-WAMとのaction-only比較で、デコーダへ渡す世界条件の要素数を圧縮し、同一RTX 5880上の方策呼出しを384.61→84.81 msに短縮（画像取得は含まない）。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実行可能な学習済み重みは未確認。

### JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control

- ID: `WAM-0240`
- Published: 2026-12-04
- Authors: Meng, Yanxu; Yan, Yibin; Zhang, Ya; Xie, Weidi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.10944) · [PDF](https://arxiv.org/pdf/2612.10944) · [Code](https://github.com/Mengmouxu/JAM) · [Project](https://mengmouxu.github.io/Jam/)
- Tags: JEPA, latent-transition, compact-policy, closed-loop
- Model size: 0.09B (LIBERO Small); 0.37B (RoboTwin Base)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

多視点観測を時刻ごとに1状態トークンに圧縮し、遷移予測と動作生成を一つの因果予測器で学ぶ。言語指示に応じて閉ループで動作チャンクを出力する。

**主な貢献**

共有潜在空間を行動条件付き予測と直接制御の両方に利用。0.09B版でLIBERO 98.4%、0.37B版でRoboTwin 2.0を評価。実機エッジ遅延はこの数値からは分からない。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公開実装はMIT（https://github.com/Mengmouxu/JAM/blob/main/LICENSE）。 公式HFの https://huggingface.co/Mengmouxu/JAM-LIBERO-Small と https://huggingface.co/Mengmouxu/JAM-RoboTwin-Base で model.ckpt を確認。重みの条件はモデルカードと同梱のバックボーンライセンスを参照し、MIT実装とは区別。

### Φ-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation

- ID: `WAM-0236`
- Published: 2026-12-04 · Updated: 2026-12-18
- Authors: Shuaiyang Xie; Jingyi Zhang; Yuxi Wang; He Guan; Xiuze Xia; Mingren Jia; Junyu Dong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06836) · [PDF](https://arxiv.org/pdf/2612.06836) · [Code](https://github.com/xieshuaiyang02/Phi-WAM) · [Project](https://phi-wam.netlify.app/)
- Tags: Phi-WAM, latent-transition, control-relevant-futures, residual-gating
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

操作の制御に関係する変化だけを潜在空間で予測し、現在観測を主経路として操作を出す。LIBERO、LIBERO-Plus Longと実機を評価した。

**主な貢献**

VLMから得た遷移仕様で未来表現を条件付け、現在観測との整合性を学習した残差ゲートで予測の寄与を制限する。RGBの未来映像は再構成しない。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1/v2のHTML本文と履歴を比較。v2は本文に公式プロジェクトを追記、要旨は同一。公式GitHubにApache-2.0の学習・推論実装。公開 https://huggingface.co/shuaiyangX/Phi-WAM-LIBERO-Long に4つのsafetensors分割とaction decoderを確認。重みはLlama 2 Community Licenseで、論文のゼロショットLIBERO-Plus Long用とは異なる。

### MaD-WAM: Unified Masked Discrete World-Action Modeling

- ID: `WAM-0235`
- Published: 2026-12-04
- Authors: Yu, Heng; Zhang, Alan; Yuan, David D.; Zhang, Juze; Adeli, Ehsan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.07090) · [PDF](https://arxiv.org/pdf/2612.07090)
- Tags: MaD-WAM, discrete-tokens, masked-generation, asynchronous-control
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画と行動を離散トークンの単一系列として扱い、欠けている部分を補完する。LIBERO、目標を変えるPush-T、実機双腕操作を評価した。

**主な貢献**

可視トークンを変えるだけで動画と行動の同時生成、順・逆動力学を扱う。非同期実行時は実行確定済みの行動を固定し、残りだけ補完する。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。公開実装・専用重み・実装ライセンスは未確認。

### AOPSI: Assisted On-Policy Self-Improvement for World Action Models

- ID: `WAM-0233`
- Published: 2026-12-04
- Authors: Park, Jaden; Mei, Yiqun; Lee, Yong Jae; Pramanick, Shraman
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.07980) · [PDF](https://arxiv.org/pdf/2612.07980)
- Tags: AOPSI, on-policy, semantic-failure, scene-graph, RoboCasa
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

RoboCasaの複合作業で現行方策を実行し、失敗に合わせた補助の後に再試行する。得られた成功軌跡を加え、方策自身が訪れる状態を反復学習する。

**主な貢献**

シーンの物体関係や状態を述語で表し、模範軌跡のないタスクでも意味的な失敗を診断して補助を選ぶ。補助のある収集と独立した評価は区別する。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。論文にコード・データ・重みの公開予定。現時点の公開は未確認。

### CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation

- ID: `WAM-0231`
- Published: 2026-12-03
- Authors: Li, Qiwei; Guo, Jun; Gong, Xicheng; Sun, Nan; Li, Peiyan; Li, Xinghang; Kong, Tao; Mu, Yadong; Zhou, Jiahuan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05268) · [PDF](https://arxiv.org/pdf/2612.05268) · [Code](https://github.com/qiweili00/CrossWAM) · [Project](https://qiweili00.github.io/CrossWAM-Page/)
- Tags: CrossWAM, cross-embodiment, video-inpainting, closed-loop-refinement, RoboTwin
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

訓練時とは異なるロボットとカメラ配置に、対象機体の実演なしで操作を転移する。RoboTwin 2.0と二つの実機プラットフォームで評価した。

**主な貢献**

未来動画から元のアーム像を除去し、手先軌跡だけを描いて予測対象とする。実行後の観測と想像のずれから未実行の行動を修正し、近い未来を先にデノイズする。

**確認記録**

- Checked: 2026-12-06 · Review: verified
- arXiv v1の初稿日・書誌・要旨と本文の手法・評価節を確認。公式実装と公開モデル一覧のwam・refiner・pretrainの3ファイルを別確認。重みカードはCC-BY-NC-SA-4.0: https://huggingface.co/QiweiLi/CrossWAM/tree/main 。ファイル未取得・未実行。 実装ライセンス: Apache-2.0: https://github.com/qiweili00/CrossWAM/blob/main/LICENSE。

### SeeingTouch: Grounding Touch in Vision for Contact-Rich Manipulation

- ID: `WAM-0229`
- Published: 2026-12-03
- Authors: Zhang, Zhiyuan; Prince, Md Rakibul Islam; Pesetski, Katherine; Soleymanzadeh, Davood; Zhang, Bihao; Lei, Jiuzhou; Wang, Yicong; Yadav, Parth; Khera, Adyaa; Chan, Cyrus; Li, Beiwen; Liang, Xiao; Zheng, Minghui; She, Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06044) · [PDF](https://arxiv.org/pdf/2612.06044) · [Code](https://github.com/ZhangZhiyuanZhang/SeeingTouch) · [Project](https://seeingtouch.github.io/)
- Tags: SeeingTouch, tactile, physical-display, contact, training-only-world-model
- Model size: 14.9M (deployed policy)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

グリッパーに付けた小型RGB画面に共通形式の触覚を表示し、従来の視覚方策がカメラ経由で接触を読めるようにする。6種類の実機接触タスクと未学習の触覚センサーへの転移を評価した。

**主な貢献**

実演行動で条件付けた潜在世界モデルに未来の視覚特徴を予測させ、凍結した触覚VAEの表現と整合させる。追加学習モジュールは推論から外すが、触覚センサーと物理画面は残る。

**確認記録**

- Checked: 2026-12-06 · Review: verified
- arXiv v1の初稿日・書誌・要旨と本文の手法・評価節を確認。公式実装とHugging Faceの方策・触覚VAEファイル一覧を別々に確認。重みカードはCC-BY-4.0: https://huggingface.co/ZhiyuanZhangZhiyuan/SeeingTouch-Models/tree/main 。ファイル未取得・未実行。 実装ライセンス: Apache-2.0: https://github.com/ZhangZhiyuanZhang/SeeingTouch/blob/main/LICENSE。

### Beyond Joint Generation: Learning Visual--Action Consistency in World Action Models for Cross-Embodiment Navigation

- ID: `WAM-0225`
- Published: 2026-12-03
- Authors: Yingnan Guo; Jintao Kong; Zedong Chu; Minghua Luo; Zhicheng Liu; Yanfen Shen; Weihuang Chen; Yu Zhang; Xiaolong Wu; Mu Xu
- Venue: AAAI 2027
- Links: [Paper](https://arxiv.org/abs/2612.05977) · [PDF](https://arxiv.org/pdf/2612.05977)
- Tags: NaviX-WAM, visual-action-consistency, waypoint-generation, navigation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

映像と移動ウェイポイントを同じ拡散モデルで生成するナビゲーションWAM。生成した映像と行動が同一の遷移を表すように学習する。

**主な貢献**

視覚・行動の疎なアンカーで事前学習し、事後学習では生成動画から復元した自己運動と生成軌道を整合。異なる移動形態への適応は個別に実施。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。 公開実装・重み・実装ライセンスは未確認。

### Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models

- ID: `WAM-0223`
- Published: 2026-12-03
- Authors: Bofang Jia; Xinyang Song; Runxu He; Wei Xiao; Fengyin Ke; Haichao Liu; Qi Zhang; Bairan Zhang; Zhenyu Wu; Peizhi Tang; Minghui Lin; Shizhe Zhang; Jingsong Liang; Jingbo Gao; Yuquan Xue; Yudong Lin; Wanhua Li; Ziwei Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06153) · [PDF](https://arxiv.org/pdf/2612.06153) · [Code](https://github.com/BofangJia/SIP) · [Project](https://bofangjia.github.io/SIP/)
- Tags: SIP, post-training, inverse-dynamics, flow-matching
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

成功ロールアウトでモデル自身が予測した未来を学習標的に再利用し、その未来を行動へ変換する逆動力学エキスパートは固定する。

**主な貢献**

実観測への回帰と、固定エキスパートで実行できる未来への適合を区別。試行単位の二値成功で予測を選別し、世界モデルだけをフローマッチングで更新。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。公式プロジェクトとMITの学習・評価コードを確認。12/4にLIBERO-Plus既定ステップ予算を論文条件へ修正。ベース重みへの参照とSIP後学習済み重みの公開は別。 コードライセンスMIT: https://github.com/BofangJia/SIP/blob/main/LICENSE。

### FWC-WAM: Learning Action-Relevant Perception from Future World Changes

- ID: `WAM-0221`
- Published: 2026-12-03
- Authors: Xin Jin; Haisheng Su; Xin Zhang; Jingcheng Zhang; Zhenjie Yang; Wei Wu; Fei Hui
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05117) · [PDF](https://arxiv.org/pdf/2612.05117)
- Tags: FWC-WAM, future-change, visual-grounding, attention-supervision
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

未来の変化を、行動選択に必要な現在画像の領域を学ぶ補助信号に使う。推論時の行動計算には将来画像生成を追加しない。

**主な貢献**

動画潜在の変化から視点に応じた軟らかい空間教師を作り、行動から観測への注意を整合する。変化に裏づけられない高注意領域は負例として抑制する。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXivのv1投稿履歴・要旨・HTML本文のMethod・Experimentsを確認。論文固有の実装・重み・実装ライセンスは未確認。

### WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning

- ID: `WAM-0220`
- Published: 2026-12-03
- Authors: Zhihao Sun; Xinjiang Wang; Yujian Hu; Liu Liu; Yuhan Guo; Haoyi Jiang; Xia Chen; Taojun Ding; Zhizhong Su; Yu-Gang Jiang; Zuxuan Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06185) · [PDF](https://arxiv.org/pdf/2612.06185)
- Tags: WAX, cross-embodiment, end-effector, human-video, video-to-action
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人間とロボットのデータで共通の手先運動を学んだ後、機体固有の関節教師を加え、グリッパと多指ハンドの操作を扱う。

**主な貢献**

映像コンテキストで機体差を含む将来動態を条件づけ、未来特徴を映像側から行動側への有向注意で利用する。共有タスク空間と機体固有関節の教師信号を段階的に統合した。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXivのv1投稿履歴・要旨・HTML本文の§3–4を確認。著者が本文からリンクするWAXのサイトは確認時に404。実装、重み、実装ライセンスは未確認。

### SomaWAM: Learning How the Body Meets the World

- ID: `WAM-0219`
- Published: 2026-12-02
- Authors: Wang, Yinxi; Zhang, Yiming; Liu, Jiaming; Chen, Hao; Xi, Zeping; Xi, Zean; Shu, Yankai; Zhi, Peiyuan; Yang, Zihan; Gu, Chenyang; Chen, Sixiang; Tan, Huajie; Zhang, Shanghang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.04358) · [PDF](https://arxiv.org/pdf/2612.04358) · [Project](https://wang-yinxi.github.io/SomaWAM/)
- Tags: humanoid, loco-manipulation, torque, relation-code
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

将来映像と行動に加え、全身の複数視点の骨格マップと接触関係のコードを統合する。SIMPLEとUnitree G1の実機タスクで評価した。

**主な貢献**

骨格マップに関節トルクを色で表現し、身体部位と周囲の物体との関係や時間変化を構造化して行動生成に渡す。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### Praxis-1: From Video Pretraining to Robot Control

- ID: `WAM-0218`
- Published: 2026-12-02
- Authors: Gupta, Aarush; Germanidis, Anastasis; Chen, Andy; Pankratov, Anton; Filkey, Áron; Bellot-Gurlet, Baptiste; Wang, Cindy; Garry, Cole; Mendelevitch, Daniel; Rosenthal, Ethan; Savva, Georgy; Zhang, Hui; Couser, Jill; Yang, Jimei; Mozley, Kyra; Kabela, Lucas; Khalifi, Omar El; Fossey, Oscar; Pernías, Pablo; Gengo, Pedro; Esposito, Piero; Heijdens, Rik; Ayed, Tarek; Rossi, Thomas; Zhang, Wei; Tahi, Yassine; Tang, Ziyi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.04352) · [PDF](https://arxiv.org/pdf/2612.04352) · [Code](https://github.com/runwayml/praxis-1-oss) · [Project](https://runway.com/research/praxis-1-video-pretraining-to-robot-control)
- Tags: video-pretraining, mixture-of-experts, DROID, open-weights
- Model size: 27B video backbone
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

動画基盤モデルと小規模な行動エキスパートで未来映像と行動チャンクを並行予測する。DROIDの保持データでは真の未来と予測した未来を読む条件を比較した。

**主な貢献**

未来予測と行動読み出しの誤差を分け、保持データで前者が大きな誤差要因だと示した。実機向けの複数チェックポイントを提供。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。コードのLICENSEと実装を確認。Hugging Faceのrunwayml/praxis-1-base、praxis-1-droid、praxis-1-yam、praxis-1-so101にsafetensors収録。各モデルカードはApache-2.0、取得にはHugging Faceのアクセス手続きが必要（gated=auto）。

### UA-WAM: Unified Action Representation For World Action Model

- ID: `WAM-0216`
- Published: 2026-12-02
- Authors: Fang, Dong; Wu, Youjun; Huang, Feixuan; Gao, Yuxiang; Zhang, Rui; Wang, Yunlong; Zhong, Yuanxin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.03374) · [PDF](https://arxiv.org/pdf/2612.03374)
- Tags: dexterity, cross-embodiment, action-representation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

異なる多指ハンドと人の手のデータを共通表現で扱い、ロボット操作の世界・行動モデルを学習する。手姿勢の再構成と実機操作を別に評価した。

**主な貢献**

手の構造が異なっても共有空間で動作を表せるようにし、別機体のデータを学習に加えたときの効果を測る。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### To Imagine Is to Decide: Post-Training World-Action Models with Hierarchical Credit Assignment

- ID: `WAM-0214`
- Published: 2026-12-02
- Authors: Wang, Shengyuan; Zhang, Honglin; Xu, Fengli; Wu, Wei; Gao, Chen; Li, Yong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.03011) · [PDF](https://arxiv.org/pdf/2612.03011)
- Tags: post-training, credit-assignment, RoboTwin, rollout
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同じ履歴から生成した未来候補を対応する行動で実行し、その成否で世界側と行動側を事後学習する。RoboTwin 2.0で行動側だけの更新などと比較した。

**主な貢献**

未来生成と条件付き行動を二段の意思決定として分け、成功に結び付く未来を学びながら実際の行動結果との整合を保つ。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### SpeedWAM: Motion-Aware Adaptive Speed Control for Robot Manipulation

- ID: `WAM-0213`
- Published: 2026-12-01
- Authors: Guan, Zihan; Ni, Chaojun; Wang, Zhekai; Zhou, Xinyu; Wang, Xiaofeng; He, Zhenliang; Zhou, Shiji; Zhu, Zheng; Shan, Shiguang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.02078) · [PDF](https://arxiv.org/pdf/2612.02078) · [Project](https://speedwam.github.io/)
- Tags: speed-conditioning, execution-time, adaptive-control
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同じ実演から時間間隔を変えて行動と映像の教師を作り、一つのWAMが複数の速度候補を出せるよう学習する。RoboTwinと実機で評価した。

**主な貢献**

現在の状態と実行履歴を使って速度候補をチャンクごとに選ぶ。評価対象の加速はタスク完了時間であり、モデル推論の高速化とは別。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式デモとGitHubリンクは確認済みだが、実装の公開ファイルは未確認。

### LeanWAM: Lean Imagination for Efficient World Action Model Training

- ID: `WAM-0212`
- Published: 2026-12-01
- Authors: Yu, Ruonan; Hu, Junyi; Chen, Zigeng; Tan, Zhenxiong; Li, Heshuai; Yu, Weihao; Liu, Songhua; Wang, Xinchao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.02077) · [PDF](https://arxiv.org/pdf/2612.02077) · [Code](https://github.com/Lexie-YU/LeanWAM)
- Tags: training-efficiency, sparse-routing, video-supervision
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

未来フレームを予測する教師信号は維持しつつ、未来トークンを一部の層でだけ更新するWAM学習法。三つの行動・未来の結合方式で評価した。

**主な貢献**

共有バックボーン内で観測側と未来側の計算深度を非対称にする。凍結動画モデルを蒸留する別論文のLeanWAMとは異なる。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公開srcとLICENSE本文を確認（第三者ファイルは別）。Hugging Face https://huggingface.co/roseannelexie/LeanWAM/tree/main にLIBERO・RoboTwin 2.0向けの.ptが計6件。実ファイル未取得。WAM-0169とは別著者・別arXiv ID・別手法。

### World Action Models Are Strong Semi-Supervised Imitation Learners

- ID: `WAM-0211`
- Published: 2026-12-01
- Authors: Jiang, Jiachen; Mai, Zheda; Zhu, Huminhao; Yao, Yifei; Zhu, Zhihui
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.02020) · [PDF](https://arxiv.org/pdf/2612.02020)
- Tags: semi-supervised, imitation, video-only, data-collection
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

少数の行動付き実演と多数の動画のみの実演でWAMを事後学習する。二つのシミュレーションで、全実演に行動が付く条件や少数実演のみの条件と比較した。

**主な貢献**

行動疑似ラベルを付けずに動画のみの例を使い、未来予測と行動読み出しが異なるデータ量を必要とすることをプローブで調べた。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### DyWAM: World Action Models with Imagination Dynamics for Efficient Robotic Manipulation

- ID: `WAM-0210`
- Published: 2026-12-01
- Authors: Zheng, Haotian; Zhang, Evan; Chen, Haoyuan; Su, Yue; Tang, Weidong; Xu, Bin; Zhou, Pengfei; Wan, Zhenglin; Wang, Wei; Zhao, Wangbo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.01719) · [PDF](https://arxiv.org/pdf/2612.01719)
- Tags: adaptive-compute, denoising, token-routing
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

場面ごとに必要な想像計算量が違うという観察から、WAMの推論計算を動的に配分する。OpenWAM/LIBEROでFLOPsと行動チャンク遅延を別々に評価した。

**主な貢献**

デノイズステップ・世界と行動の分岐・世界トークンの3段階で、行動誤差と計算量を考慮する学習型ルータを設けた。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### BiWAM: A Lightweight Bimanual World-Action Model with Causal Interaction Modeling

- ID: `WAM-0207`
- Published: 2026-12-01
- Authors: Fu, Hongming; Yang, Yuqi; Zhou, Zhimu; Zhang, Junsen; Lin, Yixin; Zuo, Binhua; Zhao, Bo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.01138) · [PDF](https://arxiv.org/pdf/2612.01138)
- Tags: bimanual, causal-masking, intermediate-states, compact
- Model size: 0.44B / 0.84B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

片腕ごとの視覚状態を抽出し、両腕の動作候補から中間状態を予測する両腕WAM。RoboTwin 2.0で通常条件とランダム化条件を分けて評価する。

**主な貢献**

各中間予測を後続の行動位置からだけ参照させ、両腕の因果的な相互作用と行動を共同学習する。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### Contact-WAM: Unifying Geometry and Touch in World Action Models

- ID: `WAM-0206`
- Published: 2026-12-01
- Authors: Akbari, Arman; Zhang, Fan; Hazard, Christopher; Li, Haoming; Bhatt, Mahimana; Fei, Cheng; Ding, Yu; Zheng, Jian
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.01086) · [PDF](https://arxiv.org/pdf/2612.01086) · [Project](https://roboforce-ai.github.io/contact-wam/)
- Tags: tactile, geometry, contact-rich, ODE-decoder
- Model size: 10.5B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

未来の画像・3D幾何・意味特徴・触覚と行動をまとめて学習する接触操作モデル。触覚入力を任意とし、実機挿入で入力あり・なしも比較する。

**主な貢献**

共有Transformerに触覚専用エキスパートを加え、行動チャンクには単一順伝播のODEデコーダを採用した。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation

- ID: `WAM-0205`
- Published: 2026-12-01
- Authors: Zhao, Yuheng; Hu, Jianshu; Guan, Zhiyuan; Li, Shujia; Ban, Yutong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.00916) · [PDF](https://arxiv.org/pdf/2612.00916) · [Code](https://github.com/jiduster/DexLaWAM)
- Tags: dexterity, latent-futures, object-pose, bimanual
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

両手の器用操作で、将来の物体姿勢と手先との関係を学習時の教師に使う。推論時は明示的な物体姿勢入力なしで行動チャンクを出す。

**主な貢献**

予測した未来特徴を専用クエリで圧縮し、幾何教師で整えた相互作用トークンを行動エキスパートに供給する。

**確認記録**

- Checked: 2026-12-12 · Review: needs-review
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。論文記載のリポジトリに学習実装あり。実装ライセンス未確認。論文の重みリンクは公開ファイル一覧を確認できず、unknown。 12/12再確認: 論文掲載のGitHubは公開ページ・APIともに404、プロジェクトページ404、Hugging Face API 401。公開状態は確認不能。非公開化や削除の理由は未確認。

### Gravis: Embodied-Native Pretraining for Generalizable World Action Models

- ID: `WAM-0202`
- Published: 2026-11-30
- Authors: Shuhe Huang; Hengkai Tan; Gang Yue; Chendong Xiang; Zeyuan Wang; Xiaolong Liu; Rongxu Cui; Xiao Liu; Jiangfeng Liu; Zihao Sun; Chengwen Zhang; Ruowen Zhao; Jun Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.40617) · [PDF](https://arxiv.org/pdf/2611.40617)
- Tags: embodied-pretraining, cross-embodiment, multiview, video-pretraining
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

物理的連続性を重視して選んだ実動画から事前学習し、異なる人・ロボットの経験を使って実行可能な動作へ移す二段階モデル。

**主な貢献**

マルチビューを直接扱い、共通行動表現に機体条件を加えて、異構成データの空間・機体情報を維持したまま学習する。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML手法確認。公開コード・重みを未確認。

### CMC-WAM: Causal Mechanism Coupling for World Action Models

- ID: `WAM-0192`
- Published: 2026-11-27
- Authors: Yao Zhou; Fengge Wu; Changwen Zheng; Wenwen Qiang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.37450) · [PDF](https://arxiv.org/pdf/2611.37450)
- Tags: CMC-WAM, asymmetric-coupling, expert-routing, DiT
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動作生成と世界予測を扱う統合DiTの内部表現を、共有成分と役割固有成分に分ける。RoboCasaとLIBEROで比較し、双腕実機での操作も報告した。

**主な貢献**

別々のルータとエキスパートを設け、行動候補は世界予測の条件、未来状態は行動選択の手掛かりとして非対称に連結する。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 確認した論文・公式案内の範囲で実装・重み・実装ライセンス未確認。

### Parvulus: A 10M-Scale World Action Model for Robot Manipulation

- ID: `WAM-0190`
- Published: 2026-11-27
- Authors: Abdullah Ali Sivas; Peter Cho-Ho Lam; Zirui Zhou; Yong Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.37870) · [PDF](https://arxiv.org/pdf/2611.37870) · [Code](https://github.com/aasivas/Parvulus) · [Project](https://aasivas.github.io/Parvulus)
- Tags: Parvulus, compact-policy, auxiliary-prediction, LIBERO
- Model size: 9.9M (inference policy)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

ロボットの言語条件付き操作方策を、空間構造や動態を予測する補助デコーダと共同で学習する。LIBEROの操作タスクで評価した。

**主な貢献**

補助予測ヘッドで潜在表現を物理的に制約し、推論時には予測ヘッドを切り離して方策だけを動かす。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 著者GitHubにtrain.pyと実装ディレクトリ。公式モデルのsafetensors一覧: https://huggingface.co/aasivas/Parvulus/tree/main 。 実装コードはApache-2.0: https://github.com/aasivas/Parvulus/blob/main/LICENSE 。

### Looped-WAM: Efficient Robotic Manipulation via Looped World Action Modeling

- ID: `WAM-0196`
- Published: 2026-11-26
- Authors: Jingpeng Yang; Yikun Wang; Panjun Liu; Xinyao Zhuang; Weiye Xu; Jiajun Deng; Wengang Zhou; Houqiang Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.36219) · [PDF](https://arxiv.org/pdf/2611.36219) · [Code](https://github.com/Looped-WAM/Looped-WAM) · [Project](https://looped-wam.github.io/)
- Tags: Looped-WAM, looped-transformer, parameter-sharing, adaptive-depth
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

ブロックを反復適用する軽量WAMを構成し、LIBERO-Plus、RoboTwin 2.0および実機操作で反復深さと性能の関係を評価した。

**主な貢献**

反復間で重みを共有し、実行時に深さを調整する。推論計算とタスク完了までにロボットが実行した動作数を別々に評価する。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 著者GitHubにsrcと評価コード。READMEにはモデルカードのみとあるが、Hugging Faceの現行ファイル一覧にRoboTwin方策と動画バックボーンの.ptを確認: https://huggingface.co/flyflying/Looped-WAM/tree/main 。他の構成の網羅性は未確認。 実装コードはMIT: https://github.com/Looped-WAM/Looped-WAM/blob/main/LICENSE 。

### Dynamic Forcing: Learning Action-Grounded Sparse Dynamic Representations with Dense Future Guidance for World Action Models

- ID: `WAM-0187`
- Published: 2026-11-25
- Authors: Ziqiang Li; Shisheng Chen; Yunnan Wang; Wenyao Zhang; Zili Lin; Yuyang Zhang; Xudong Yang; Fangzhuo Jin; Chenyu Zhou; Wenjun Zeng; Xin Jin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33799) · [PDF](https://arxiv.org/pdf/2611.33799)
- Tags: sparse-dynamics, dense-supervision, CompactWAM
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

現在の観測を空間的文脈として残し、変化の予測を少数の潜在トークンに集約する。推論時に密な未来動画を生成しない。

**主な貢献**

行動教師に加え、学習時のみ密な未来分岐から行動への寄与と時間的な関係変化を教えるDynamic Forcingを導入した。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §3.1–3.4 を確認。公開実装、重み、実装ライセンスは未確認。

### CoTacWAM: Joint Modeling of Vision and Touch for Robotic Manipulation

- ID: `WAM-0177`
- Published: 2026-11-25
- Authors: Lei Jin; Yiding Ma; Zhuohang Li; Jiachen Liu; Zibo Zhu; Kairui Liu; Chen Gao; Wei Wu; Yong Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34117) · [PDF](https://arxiv.org/pdf/2611.34117)
- Tags: CoTacWAM, vision-touch, contact-rich, recovery
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

手首画像と触覚に共通する接触情報とそれぞれ固有の情報を表現し、頭部画像と組み合わせて操作する。

**主な貢献**

視触覚の対応学習と入力欠損を想定した予測方策を用いる。独立の検出器が失敗を確認した後に訂正動作を条件付ける。

**確認記録**

- Checked: 2026-11-27 · Review: verified
- arXiv書誌・公式PDFリンク・HTML §3–4。4実機タスクで通常・入力欠損・再試行を区別。実装と重み未確認。

### WAtcher: Watching Ahead for Safe Robotic Manipulation with Efficient World-Action Models

- ID: `WAM-0173`
- Published: 2026-11-25
- Authors: Shan, Ziyu; Ma, Xiao; Yu, Kangrui; Wang, Changjie; Wu, Gaoyuan; Yang, Zaijia; Zhang, Chuanrui; Li, Qirui; Zhang, Yanbo; Wang, Duomin; Wang, Ziwei
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34124) · [PDF](https://arxiv.org/pdf/2611.34124) · [Code](https://github.com/maxiaovivi/WAtcher) · [Project](https://zyshan0929.github.io/WAtcher/)
- Tags: WAtcher, risk-gate, failure-data, future-preview
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

候補行動の結果を素早く予測し、危険度が高いときに実行前に介入する世界行動モデルを提案する。

**主な貢献**

画像予測を2回のノイズ除去に抑え、候補チャンクを評価する分離可能なSafe-Guardを付ける。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 手法・評価、公式READMEとLICENSE。公開版はRoboTwinの開発ヘッドで、未来画像を入力せず停止する。論文の完全版の訓練コード・退避・危険データと区別。完全版重み未確認。 実装ライセンス: Apache-2.0 (https://github.com/maxiaovivi/WAtcher/blob/HEAD/LICENSE)。

### Learning Agent States for Latent Action Modeling

- ID: `WAM-0204`
- Published: 2026-11-24
- Authors: Shaoan Xie; Fan Feng; Peiyuan Zhu; Peter Spirtes; Kun Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.32017) · [PDF](https://arxiv.org/pdf/2611.32017) · [Code](https://github.com/Mid-Push/Agent-State-LAM)
- Tags: latent-action, agent-state, temporal-discrimination, supporting-foundation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

未ラベル動画から潜在行動を学ぶとき、背景や見た目に依存する手掛かりを減らし、変化する身体状態に焦点を合わせる。

**主な貢献**

位置を固定しない局所特徴照合で、近傍フレームに共通する背景・外観が時間識別の近道になりにくくし、その状態上で逆・順方向を学ぶ。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。公式実装Apache-2.0。HF https://huggingface.co/Shaoan/Agent-State-LAM/tree/39584dfe8d8bd894346dd29556a476e87c0285dc はApache-2.0表示、DCS4件と実動画6件の重みファイル一覧確認。重み未実行。

### iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction

- ID: `WAM-0186`
- Published: 2026-11-24
- Authors: Vansh Kapoor; Max Sobol Mark; Sreyas Venkataraman; Max Simchowitz; Aviral Kumar
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33141) · [PDF](https://arxiv.org/pdf/2611.33141)
- Tags: implicit-future, flow-inversion, efficient-policy
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

将来画像を逐次生成する代わりに、動画モデルの一回の評価で得られる中間特徴を行動方策に使う。

**主な貢献**

学習時の未来をflowの逆写像でノイズ潜在へ戻し、双方向のflow mapを用いて未来の識別に役立つ特徴を学習する。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §5.2–5.4 を確認。公開実装、重み、実装ライセンスは未確認。

### Relation Before Action: Explicit Relation Modeling for Latent Action Pretraining

- ID: `WAM-0175`
- Published: 2026-11-24
- Authors: Boning Zhang; Junyu Gao; Changsheng Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.32226) · [PDF](https://arxiv.org/pdf/2611.32226)
- Tags: RELACT, latent-action, relation-modeling
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画の観測対から要素間の時間変化を表す関係特徴を作り、そこから確率的な潜在行動を求める。

**主な貢献**

関係の記述と行動の圧縮を分け、潜在順モデルによる予測を通じて計画や下流方策に再利用できる表現を学ぶ。

**確認記録**

- Checked: 2026-11-27 · Review: verified
- arXiv書誌・公式PDFリンク・HTML §3–4。ナビゲーションと操作の実機評価を含む。

### LeanWAM: Learning Latent World Action Models from Frozen Video Models

- ID: `WAM-0169`
- Published: 2026-11-24
- Authors: Li, Shaolong; Fu, Hongze; Chai, Joyce; Dai, Yinpei
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.31740) · [PDF](https://arxiv.org/pdf/2611.31740) · [Project](https://shaolonl-16.github.io/leanwam/)
- Tags: video-distillation, latent-futures, compact-inference, RoboTwin
- Model size: 1.431B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結した動画生成モデルから、未来遷移と世界状態のコンパクトな表現を二段階でロボット方策へ移す。

**主な貢献**

教師の動画生成器は運用時に外し、未来クエリを介して現在特徴を更新する。画像生成の出力ヘッドを省いて行動チャンクを出力。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 手法・評価表。A100の単一入力・JAXでモデル応答25.1 ms、同重みPyTorch 63.1 ms。センサーから駆動までの遅延やエッジ実測ではない。著者GitHubはプロジェクトページで実装・重み未確認。

### VeriTouch: Verified Visuo-Tactile World Models that Improve Robot Policy Learning

- ID: `WAM-0185`
- Published: 2026-11-23
- Authors: Shuxun Wang; Xiaonan Jiang; Zhaoyu Wang; Ziyuan Chu; Xihang Yue; Pengfei Liu; Haodong Zhu; Shiqi Liu; Mingzhi Zheng; Liang Su; Linchao Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.30572) · [PDF](https://arxiv.org/pdf/2611.30572) · [Project](https://zjuscl.github.io/veritouch/)
- Tags: tactile, synthetic-demonstrations, verification
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

初期画像と言語から操作動画と触覚系列を生成し、検証を経た合成実演をロボット方策学習に使う。

**主な貢献**

動画モデルに触覚用の専門モジュールを組み合わせ、生成された接触の整合性や行動の妥当性を確認するデータ生成パイプラインを設計した。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §3.2 を確認。公式ページで実演例を確認。論文中の基盤モデルやシミュレータの参照先を本研究の実装と区別。

### World Models as Native Latent Action Models

- ID: `WAM-0180`
- Published: 2026-11-23
- Authors: Qinyue Li; Weijie Qiao; Qingyi Tao; Zerui Gong; Zhe Yang; Quanzhou Li; Taolin Zhang; Jinglin He; Zhonghua Wu; Chen Change Loy
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.30898) · [PDF](https://arxiv.org/pdf/2611.30898) · [Project](https://pawteam-eai.github.io/native-lam/)
- Tags: Native-LAM, PAWlicy, latent-action, video-diffusion, counterfactual-pairs
- Model size: PAWlicy 3.8B
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

事前学習済み動画拡散モデルを逆動力学と順動力学の両方に使い、人とロボットの動画から運動を表す潜在行動を抽出する。下流のPAWlicyは教師の潜在行動を予測して制御に使い、実行時に動画を生成しない。

**主な貢献**

開始フレームを共有する運動あり・静止の対を用いて、順モデルが潜在行動を無視する近道を抑える。Fig. 7は定性的な比較で、PAWlicyの93.6%はRoboTwin 2.0のドメインランダム化実演を含む学習条件。

**確認記録**

- Checked: 2026-11-28 · Review: verified
- arXiv v1 §§3–4・Fig. 7。公式プロジェクトと https://github.com/PAWTeam-EAI/native-lam を確認。リポジトリは論文・資料のみで実装はComing soon。公開ベースモデルと本研究の重みは別。

### VITA-WAM: Manifold-Aligned World-Action Modeling for Real-Time Robot Control

- ID: `WAM-0163`
- Published: 2026-11-23
- Authors: Boqi Zhao; Dechen Gao; Hanchu Zhou; Hang Wang; Junshan Zhang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.31195) · [PDF](https://arxiv.org/pdf/2611.31195)
- Tags: VITA-WAM, flow-matching, one-step, latency, action-chunk
- Model size: 6.06B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

世界・行動を予測する操作方策で、フローの始点と終点の表現を行動生成と同時に学習し、観測条件の取り込みを軽くする。

**主な貢献**

Flow Latent Alignmentにより蒸留なしの1 ODEステップを評価。著者の実機設定でRTX 4090・コンパイル後のチャンク推論中央値は55.67 msで、Fast-WAMの1ステップ62.32 ms、10ステップ116.65 msと比較。

**確認記録**

- Checked: 2026-11-24 · Review: verified
- arXiv v1 §3–5と表4。DoTは同表で55.28 ms。推論計測は機上動作や制御周期を示さない。公開実装・重み・ライセンスは未確認。

### EgoLAM: Learning Latent Actions from Hand and Head Motion

- ID: `WAM-0166`
- Published: 2026-11-20
- Authors: Ziyi Ding; Yiwei Wang; Zhongxing Wei; Xianxin Lai; Yechi Liu; Xiaodi Huang; Jinghua Hou; Xiaoquan Sun; Haijier Chen; Zhe Liu; Yinan Chen; Junqiao Zhao; Xiao-Ping Zhang; Jiayu Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.27290) · [PDF](https://arxiv.org/pdf/2611.27290) · [Code](https://github.com/Dzyy123/EgoLAM) · [Project](https://dzyy123.github.io/EgoLAM-Pages/)
- Tags: EgoLAM, latent-action, egocentric-video, inverse-dynamics, camera-motion
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

一人称動画の画像対から潜在行動を抽出し、手を動かした効果と頭部移動による見かけの変化を学習時に分けて扱う。

**主な貢献**

左右手の周辺特徴を集約して潜在行動を作り、共通座標の手首運動で監督。順モデル側に頭部運動を別入力し、抽出時はRGB画像対のみを用いる。

**確認記録**

- Checked: 2026-11-25 · Review: verified
- arXiv書誌・HTML方法・公式コードを確認。実装に第三者ライセンス通知あり、リポジトリ全体の明示ライセンスは確認できず。論文リンクの https://huggingface.co/dzyy123/EgoLAM は匿名401のため重み配布確認は保留。

### ReActWAM: Action-Consistent Caching for Efficient World-Action Models

- ID: `WAM-0165`
- Published: 2026-11-20
- Authors: Zhaochen Guo; Yunke Wang; Siyu Xu; Zijian Wang; Chenghao Xia; Chengbin Du; Shinan Liu; Chang Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.27372) · [PDF](https://arxiv.org/pdf/2611.27372)
- Tags: ReActWAM, inference-caching, action-consistency, diffusion
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

閉ループWAMで隣り合う行動チャンクの冗長性を利用し、現在の行動意図と整合する範囲で拡散計算を再利用する。

**主な貢献**

低コストの行動見積もりで再利用を判断し、キャッシュ補正と先頭ステップ省略を組み合わせる。FR3の平均実行時間は標準244.8秒から167.9秒、平均成功率はいずれも50.0%。

**確認記録**

- Checked: 2026-11-25 · Review: verified
- arXiv書誌・HTML方法と表4。実機値はタスク完了までの平均で単一推論時間ではない。有限試行で同じ観測成功率、同等性の証明ではない。公開実装・重み未確認。

### Don't Lose the Future: Latent-Aware 4-Bit Quantization of World Action Models

- ID: `WAM-0181`
- Published: 2026-11-19
- Authors: Yichen Guo; Yanlong Chen; Xinyue Zhang; Mohan Liu; Song Zhang; Yawei Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.25614) · [PDF](https://arxiv.org/pdf/2611.25614)
- Tags: LAQ, W4A4KV4, quantization, future-latents, Fast-WAM, Cosmos-Policy
- Model size: Fast-WAM 6B; Cosmos-Policy 2B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

将来予測を行動生成に使うWAMを低ビット化する。未来潜在の量子化誤差を、その潜在を読む行動側の感度と読み出し頻度で重み付けし、影響の大きいトークンを追加の4ビット計算で補う。

**主な貢献**

重み・活性・KVキャッシュを主に4ビット化し、一部入出力はBF16を保持。LIBERO-PlusのFast-WAMは76.4%対BF16の77.6%。A100上の観測から行動チャンクまでの計測は888 ms対1475 ms。

**確認記録**

- Checked: 2026-11-28 · Review: verified
- arXiv v1 §5・Tables 3/6。A100の値をエッジ実測と混同しない。2モデルは量子化対象。LAQ固有の公開実装・量子化重み・実装ライセンスは未確認。

### LoopedWAM: Looped World Action Models for Elastic Inference

- ID: `WAM-0159`
- Published: 2026-11-19
- Authors: Anh Dao; Xinxin Liu; Hang Yu; Jeffrey A Chan Santiago; Yuzhang Shang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.25595) · [PDF](https://arxiv.org/pdf/2611.25595) · [Code](https://github.com/anhdao69/LoopedWAM) · [Project](https://anhdao69.github.io/LoopedWAM/)
- Tags: weight-sharing, elastic-inference, distillation, inference-efficiency
- Model size: 0.58B policy parameters
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

動画と行動の各エキスパートでコアブロックを反復利用する小型WAM。動画特徴はクエリごとに一度、行動計算はサンプリングステップごとに実行されるため、深さを別々に調整する。

**主な貢献**

行動側の反復深さとサンプリング回数を変えられる単一チェックポイントを自己蒸留で学習。LIBEROではH100で96.0%・27.6 msまたは95.2%・24.7 msを論文で報告。実機ではAgileX PiPERの4タスク80試行で通常版71.3%。

**確認記録**

- Checked: 2026-11-23 · Review: verified
- arXiv v1・公式実装を確認。実装MIT: https://github.com/anhdao69/LoopedWAM/blob/main/LICENSE 。https://huggingface.co/anhdao69/LoopedWAM のApache-2.0表記と、3ベンチマークの通常版・可変版計6個のpolicy.ptの公開を別に確認。

### MAWAM: A Multi-Agent World-Action Model for Coordinated Manipulation

- ID: `WAM-0158`
- Published: 2026-11-18
- Authors: Xianzhe Fan; Chi-Pin Huang; Fu-En Yang; Jing Wang; Yecheng Wu; Yu-Cheng Chou; Johan Bjorck; Linxi "Jim" Fan; Jan Kautz; Yu-Chiang Frank Wang; Zhiding Yu; Hengshuang Zhao; Zhiqi Li
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.25105) · [PDF](https://arxiv.org/pdf/2611.25105) · [Project](https://research.nvidia.com/labs/lpr/mawam/)
- Tags: multi-robot, coordinated-manipulation, cross-agent-attention, joint-denoising
- Model size: 2.76B trainable modules
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

複数ロボットの将来視点と行動チャンクを一度に生成し、ロボットごとに独立した制御インターフェースを通じて同期実行する。

**主な貢献**

単体WAMを初期値とし、ロボット間注意で各機の行動と将来視点を結び付ける。Galaxea R1 Pro 2台の実機3課題・各30試行で平均成功率67.8%、同じ実演と視点を使うMA-VLAは48.9%、ロボット間注意なしは52.2%と報告。

**確認記録**

- Checked: 2026-11-22 · Review: verified
- v1のみ。https://arxiv.org/html/2611.25105v1 §3・表1を確認。学習対象のDiT 2.06Bと状態・行動モジュール0.70Bの合計を記載。凍結モジュールは含まない。公式プロジェクトで本研究の実装・重み・ライセンスは未確認。同名に近い別研究のコードを除外。

### WAM-Policy: World Action Models with On-Policy Distillation for Quadrupedal Loco-Manipulation

- ID: `WAM-0155`
- Published: 2026-11-18 · Updated: 2026-11-18
- Authors: Junlin Long; Xu Deng; Yiran Wang; Yue Yang; Yang Zhao; Zeyu Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.24011) · [PDF](https://arxiv.org/pdf/2611.24011) · [Code](https://github.com/AIGeeksGroup/WAM-Policy) · [Project](https://aigeeksgroup.github.io/WAM-Policy/)
- Tags: quadruped, loco-manipulation, on-policy-distillation, multi-teacher
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

操作用のLingBot-VAを四脚の移動操作へ移植し、生徒の生成軌跡上で動画と行動の生成を少ステップ化する。タスク別に強化学習した複数の教師も単一生徒に統合する。

**主な貢献**

QLM-Benchでは転移教師77.0%、少ステップ生徒76.7%でサンプリング14倍高速、専門教師統合後85.0%。実機Go2 Airは統合前の蒸留版を評価し、閉ループで0.66秒/チャンク。

**確認記録**

- Checked: 2026-11-20 · Review: verified
- arXiv v1書誌・本文の蒸留と評価を確認。コア実装Apache-2.0、deploy/とベンチマークはCC BY-NC 4.0。公開重みと配布条件は https://huggingface.co/AIGeeksGroup/WAM-Policy で別途確認。

### LaST1.0: A Unified Latent World-Action Model with Control-Centric SpatioTemporal Reasoning

- ID: `WAM-0153`
- Published: 2026-11-18 · Updated: 2026-11-18
- Authors: Hao Chen; Xuheng Zhang; Zhuangzhe Wu; Jiaming Liu; Shaobo Zhang; Jialin Gao; Zhonghao Yan; Di Wu; Sixiang Chen; Peng Jia; Chi-Wing Fu; Shanghang Zhang; Pheng-Ann Heng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.23974) · [PDF](https://arxiv.org/pdf/2611.23974)
- Tags: latent-future, wrist-camera, geometry, spatiotemporal-attention
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

未来の手首カメラから得る幾何特徴を予測目標とし、ロボットと物体の相対運動を重視する。操作方策と潜在未来予測を一つのモデルで学ぶ。

**主な貢献**

現在画像は軽量なパッチ埋め込みで入力し、時空間構造を持つ注意機構で視覚・言語・行動を結合する。描画可能な動画全体の再構成ではなく、操作に関わる未来表現へ監督を絞る。

**確認記録**

- Checked: 2026-11-20 · Review: verified
- arXiv v1書誌・§3と評価の概要を確認。幾何ターゲット用エンコーダと入力側のパッチ埋め込みを区別。公式実装・重み・実装ライセンス未確認。

### JEPA Dots: Dual-Latent World Model for Language-Guided Robot Control

- ID: `WAM-0152`
- Published: 2026-11-18
- Authors: Xianhao Pan; Chi Li; Hanchao Li; Yunxin Liu; Jiankai Sun; Luhui Hu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.24062)
- Tags: JEPA, language-conditioned-control, masked-attention, subspace-Gaussian-regularization, LIBERO
- Model size: 16.4M; 39.1M with frozen language encoder
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像から、言語を受けない運動・環境変化用の表現と、言語で変調するタスク用の表現を分ける。前者と既知の行動で未来潜在を予測し、行動生成にはタスク用の表現も与える。

**主な貢献**

同じ観測と行動に対して指示だけを変えても、世界予測が変わらないよう注意マスクで制約。指示の切替実験で、世界予測を保ちながら方策出力が変わることを検証した。

**確認記録**

- Checked: 2026-11-19 · Review: verified
- arXiv v1初稿2026-11-18。論文HTMLの方式・実験概要・パラメータ計上を確認。学習対象LIBERO 40タスクで84.9%、著者らのタスクID条件付き参照実験76.0%。他論文の公表値とは評価条件が異なるため直接比較せず、実機・同一ハードの遅延は未確認。コード・重み・実装ライセンスはunknown。

### ResWAM: Learning What Changes, Not What Stays, for World-Action Models

- ID: `WAM-0157`
- Published: 2026-11-14
- Authors: Chongyu Fan; Gaowen Liu; Ramana Rao Kompella; Jason Corso; Sijia Liu
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.19559) · [PDF](https://arxiv.org/pdf/2611.19559) · [Code](https://github.com/OPTML-Group/ResWAM) · [Project](https://chongyu-fan.netlify.app/posts/reswam/)
- Tags: visual-residual, DINOv3, flow-matching, RoboTwin, LIBERO-Plus
- Model size: 2.3B total; 0.5B dual-branch DiT
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

凍結したDINOv3の現在と未来の特徴差分を教師にして、視覚の変化とロボット行動チャンクを同じモデルで学習する。背景など、変化しない特徴の再現に学習が偏ることを抑える狙い。

**主な貢献**

行動と視覚の差分を予測する二枝DiTを条件付きフローマッチングで共同学習。RoboTwin 2.0の50課題で平均成功率93.8%、未来特徴全体の予測に置換すると90.9%、視覚差分枝を除くと89.9%と報告。

**確認記録**

- Checked: 2026-11-22 · Review: verified
- v1のみ。https://arxiv.org/html/2611.19559v1 §4・表2・図7を確認。RoboTwin 2.0は50課題・各条件100試行/課題（clean 93.6%、random 94.0%）。公式評価はp32e16、シミュレータbf44be5。実装MIT: https://github.com/OPTML-Group/ResWAM/blob/main/LICENSE 。LIBEROに加え、RoboTwin 2.0 https://huggingface.co/OPTML-Group/ResWAM-RoboTwin2/tree/1b5f499e0cab45beafba2ac1c43b5fba08451497 とRoboDojo https://huggingface.co/OPTML-Group/ResWAM-RoboDojo/tree/b334326cedd24a43dfeb0765210b77df41640eec のmodel.pt・正規化統計・設定を配布APIで確認。両配布カードはMIT表記。重み取得や独立再現は未実施。

### Open-HumanWAM: An Open Recipe for Scaling Human and Robot Experience for Embodied Foundation Models

- ID: `WAM-0150`
- Published: 2026-11-04 · Updated: 2026-11-10
- Authors: Juncheng Ma; et al.
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.06817) · [Code](https://github.com/DAGroup-PKU/HumanNet/tree/Open-HumanWAM) · [Project](https://dagroup-pku.github.io/open-humanwam/)
- Tags: Open-HumanWAM, HumanWAM, egocentric-pretraining, human-robot-data, visual-goal
- Model size: unknown
- Open-source: unknown
- Code / weights / license: available / available / unknown

**概要（日本語）**

50,000時間の人間一人称動画と手の動き・言語を利用してworld-action modelを事前学習し、ロボットへの転移を調べる。HumanWAM-Vanillaと、人間・robot混合学習および画像goal条件を持つHumanWAM-Goalを提示する。

**主な貢献**

人間データ時間だけでなくtask・sceneの多様性を分離して調べ、領域外転移との関係を分析。Goal版の画像条件による転移と、robot post-training後の評価をゼロショット評価から区別する。

**確認記録**

- Checked: 2026-11-16 · Review: verified
- 2026-11-02〜2026-11-15の14日間を対象とする選択増分調査。VLA/native policy、WAM/test-time selection、agent/belief-space planning、hybrid/world-model-agentの分野別検索。網羅調査ではなく、前回2026-10-23以降の全期間を補完したものではない。本文取得前に既存410件とrevisionなしarXiv/DOI・NFKC/Greek正規化・類似タイトルを既存checkerで照合し候補一致なし。初稿11月4日、v3改訂11月10日。旧題Open-HumanScaleと同一arXiv identityで別登録しない。https://arxiv.org/html/2611.06817v3 の結論と公式projectを確認。公式READMEとルート https://github.com/DAGroup-PKU/HumanNet/blob/Open-HumanWAM/Apache-2.0.txt はApache-2.0を提示する一方、humanwam\_goal/LICENSEはNVIDIA OpenMDW-1.1であり適用範囲・OSI承認状況を解決していないため実装license\_status/open\_sourceはunknown。Goal推論・評価・post-training実装を確認、Vanillaの一部reproductionは作業中と明記。公式 https://huggingface.co/DAGroup-PKU/HumanWAM-Goal-Base に公開safetensorsを確認したが重みのlicense metadataは未指定で実装licenseと別。READMEと論文では評価protocol/数値の差があるためここでは数値を混在させない。PDF実体は未取得。

### UniFlowWAM: A Unified World-Action Model with Visual Semantics and 4D Geometry

- ID: `WAM-0144`
- Published: 2026-10-22
- Authors: Jialin Tian; Zhuofan Li; Xinkai Wang; Bokai Lin; Chenyi Wang; Xinyu Zhan; Cewu Lu; Lixin Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.30991) · [PDF](https://arxiv.org/pdf/2610.30991) · [Project](https://kksham111.github.io/UniFlowWAM_ProjectPage/)
- Tags: scene-flow, 4D-geometry, multimodal-diffusion, role-conditioned-objectives, forward-inverse-dynamics
- Model size: Qwen3-VL-4B conditioning; LDA-initialized three-expert model, total unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

未来視覚特徴・3D scene flow・行動を対等な3モダリティとして共同学習するWorld-Action Model。各専門家のjoint attentionと10通りのtarget/condition/absent目的で方策と順逆動力学を統合し、直接方策の推論にはflow抽出を要しない。

**主な貢献**

RoboCasa-GR1の24課題を共有11評価seed・各課題/seed50episodeで比較し、平均56.38%対公開LDA52.11%。LIBERO学習からLIBERO-Plusへzero-shot87.7%（評価したcheckpoint中のbest）。実機は4課題を各50demoで別々に学習し各50試行、完遂成功率87.0%対π0.5の68.5%を報告。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- arXiv v1=2026-10-22、改訂なし。本文前のcanonical arXiv/DOI・正規化/近似題名照合は一致なし。https://arxiv.org/html/2610.30991v1 §§3–5選読。3D flowはTrack4Worldの擬似教師と凍結4D VAEで準備し、雑音・表現shift・約1200時間の限定的flow mid-trainingを明記。RoboCasa58.9%は11評価seedのbestで平均56.38%と区別。実機は固定開始条件を同一policy間で共有したtask別学習で、87.0%は完遂率、92.3は別の部分点process score。公式projectはCode coming soon、公開実装unavailable。重みと実装licenseは未確認unknown、基礎LDAの公開状態を転用しない。PDF href検証のみ、PDF/重み保存・独立再現なし。

### Self-Distilling Future Video Representations for World Action Models

- ID: `WAM-0145`
- Published: 2026-10-21
- Authors: Huiwon Jang; Suhyeok Jang; Hyeonmo Kang; Seungku Kim; Jinwoo Shin; Sihyun Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.30320) · [PDF](https://arxiv.org/pdf/2610.30320) · [Code](https://github.com/suhyeok-jang/FRED) · [Project](https://huiwon-jang.github.io/FRED/)
- Tags: FRED, future-representation, self-distillation, EMA-teacher, observation-history, single-video-step, human-robot-co-training
- Model size: Wan2.2-TI2V-5B / Wan2.1-I2V-14B video backbone + 16 / 24-layer action DiT; total unknown
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

動画モデルの1回のforwardから行動decoderへ渡す未来表現を改善するFRED。ノイズから得た表現を、未来観測を見るEMA教師へ自己蒸留し、過去4枚と現在画像で条件付ける。動画側は動画予測と蒸留で学び、行動損失の勾配は渡さない。

**主な貢献**

DROID学習後の未見環境で14B版のOOD平均scoreは52.1%（DreamZero 10.4%）。OpenArmの人間動画だけにある技能では50.0%（DiT4DiT 19.4%）。各課題12試行で部分点を認める評価であり、二値完遂率とは区別する。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- 2026-10-10〜23の選択増分調査。本文前に既存392件へcanonical arXiv・DOI aliasと正規化/近似題名をvalidate\_csv.py --candidateで照合し一致なし。arXiv absで全著者・v1初稿10-21 18:33:13 UTC・改訂なしを確認（Oct23掲載日と区別）。読解範囲 https://arxiv.org/html/2610.30320v1 §3–4、Appendix A/B/F/G。zero-shotは環境固有fine-tuneなし。人間転移は553 robot実演と1,187 human動画の同環境co-trainingで、対応付けは暗黙的。言語接地の制限が残る。公式repoの実装・学習経路、LICENSE Apache-2.0、NOTICEの外部コード条件をcommit 57ddd3d70c1f6066d65e06eaf81e5c5022b7906dで確認: https://github.com/suhyeok-jang/FRED/blob/57ddd3d70c1f6066d65e06eaf81e5c5022b7906d/LICENSE 。公式重み https://huggingface.co/FRED-AGI-LAB/fred-wan22-5b-droid revision 1d6fd1f363e38819273e6935389e97b993e547d0、5 safetensors shard計22,536,424,208 bytesとmodel card Apache-2.0を独立確認。14B-DROIDと5B-RoboCasaも実shard掲載確認。外部backbone等の条件は別。absの実PDF hrefを抽出・絶対URL化し、本体は取得せず。実行・数値再現なし。

### Training in Deployment: Human-in-the-loop Online Post-Training for Robot Manipulation

- ID: `WAM-0140`
- Published: 2026-10-21
- Authors: Chun Gu; Xiaofei Wei; Yiming Chen; Bozhou Zhang; Juntong Zhang; Xiatian Zhu; Li Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.29264) · [PDF](https://arxiv.org/pdf/2610.29264) · [Project](https://logosroboticsgroup.github.io/TIDE/)
- Tags: TIDE, online-post-training, human-in-the-loop, provenance-conditioning, video-action, world-action-policy, bimanual-manipulation
- Model size: 3B（本文のworld-action policy）
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

人間介入と方策実行の出所を区別するchunkで、動画世界backboneと行動expertを同じ配備session中に教師あり更新するTIDE。criticや報酬modelを学ばず、実行・記録・学習を非同期化しepisode境界で更新checkpointへ切り替える。

**主な貢献**

出所条件を動画・行動両系のflow時刻埋め込みへ加え、両方の実行経験を活用。実機4課題の各20自律rolloutでwarm-startと追加offlineデモを上回り、固定方策で収集後に学ぶ比較系とは同程度の最終性能で、更新を配備中に利用可能にした。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- arXiv absで全著者とv1初稿2026-10-21 06:15:00 UTC、改訂なしを確認。本文前に既存376件とcanonical arXiv/DOI alias・正規化/近似題名をvalidate\_csv.py --candidateで照合し一致なし。https://arxiv.org/html/2610.29264v1 §III–VIと公式projectを選択精読。未来動画と行動を共同予測・最適化するworld-action policyなのでwam/action-coupling。1双腕UR5e・4課題・1backboneのみ。人間が成功確認したepisodeだけを学習に保持しselection biasがあり、反復session間変動や長期保持は未評価。milestone部分点とbinary完了率を分離。介入率低下は自律性能や学習の因果効果そのものではない。1時間未満は8 H100による配備rollout開始から最終checkpoint利用可能までで、初期setup・最終評価を含まない。公式GitHub https://github.com/LogosRoboticsGroup/TIDE commit ee65dcc6e2d1b34e07a0c8b60fb3d06f1d161ffc の全recursive tree・READMEはproject用HTML/CSS/JS/画像/動画のみで方策訓練/推論実装なし。従ってcode unavailable、重み/実装license unknown。公式repoはproject-site sourceのみなのでcode\_urlは空欄とし、実装releaseと誤認させない。サイトCC-BY-SAは実装licenseに流用しない。PDF/重みdownload・実行再現なし。 arXiv absの生HTMLで実在するPDF相対href /pdf/2610.29264 を抽出し絶対URLへ解決。PDF本体は取得しない。

### Relational Geometry Forcing for World Action Models

- ID: `WAM-0139`
- Published: 2026-10-21
- Authors: Yuan Xu; Yixiang Chen; Qisen Ma; Jiabing Yang; Peiyan Li; Kai Wang; Jianhua Yang; Jianlou Si; Jun Huang; Jing Liu; Nianfeng Liu; Yan Huang; Liang Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.29282) · [PDF](https://arxiv.org/pdf/2610.29282)
- Tags: RGF-WAM, relational-alignment, 3D-geometric-prior, video-action-model, training-time-supervision
- Model size: Wan2.2-TI2V-5B backbone + 1B Action DiT; frozen VGGT-1B teacher (training only)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結3D基盤モデルの幾何知識を、特徴そのものの回帰ではなく特徴間の関係としてWAMへ転移する。フレーム内・視点間・行動時間方向の3つの整合損失を学習時だけ加え、推論時の幾何予測branchを追加しない。

**主な貢献**

点ごとの幾何特徴整合が行動学習を妨げる問題を関係整合で緩和。LIBERO、RoboTwin 2.0とFranka実機7設定で評価し、実機平均成功率はFast-WAMの57.14%に対し65.71%（各設定20試行）を報告した。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- arXiv absのv1履歴・全著者、HTML https://arxiv.org/html/2610.29282v1 §3–5・実験表・実装設定を確認。LIBERO平均98.65%、RoboTwin 2.0平均92.71%は著者報告。実機は各課題50実演でfine-tuneし4基本課題とBowl-to-Rackの3汎化条件を評価。pairwise cosine関係が中心で、絶対的なmetric scaleと接触構造は未検討。abs/HTMLに公式project・実装・重みの公開先を確認できず、それぞれunknown。

### CW-WAM: A Structured Contact-Wrench World Action Model for Force-Sensitive Manipulation

- ID: `WAM-0138`
- Published: 2026-10-21
- Authors: Houzhu Ding; Xinda Qi; Luqi Wang; Ming Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.30117) · [PDF](https://arxiv.org/pdf/2610.30117) · [Project](https://cw-wam-project.github.io/)
- Tags: CW-WAM, contact-wrench, force-sensitive-manipulation, paired-causal-attention, admittance-control, slow-fast-control
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

映像・動作・接触wrenchを共同予測するWAM。動作と力の履歴を対にして扱う注意機構と長期wrench記憶から同期した制御参照を生成し、予測力を20Hzのadmittance制御へ渡してモデル照会間の接触を調整する。

**主な貢献**

450実演・実機4課題で構造化した動作–wrench学習を評価。wrenchなしWAMに対して角柱挿入25%→70%、電源アダプタ挿入40%→95%。admittance追加は成功率を変えず、成功試行の力参照RMSEを角柱で4.8→2.7Nに低減した。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- arXiv absのv1履歴・全著者、HTML https://arxiv.org/html/2610.30117v1 §III–VIの手法・実験・discussion、公式projectを確認。各接触課題20試行、荷重ごと10試行。評価は実演分布内の4課題で、feedback gainとcompliant方向は手動設定。新物体・新課題への汎化は今後の課題。projectのCodeはリンクのない表示で、公開実装・重み・実装ライセンスは確認できずunknown。論文ライセンスとは区別。

### Complementary Future Token Pruning for World Action Models

- ID: `WAM-0124`
- Published: 2026-10-14
- Authors: Baekseung Kim; Junhoo Lee; Sohyeon Hong; Suhyun Jeon; Minkyu Kim; Seungyeon Kim; Donghoon Han; Nojun Kwak
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.19957) · [PDF](https://arxiv.org/pdf/2610.19957)
- Tags: CF-Prune, future-token-pruning, training-free, attention-entropy, inference-acceleration, joint-video-action, Cosmos3
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

事前学習済みWAMの未来フレームtokenを推論時だけ間引くCF-Prune。動画の見た目をすべて復元する代わりに、行動生成に必要な領域を残して計算量を減らす。

**主な貢献**

最初のdenoising passで指示attentionと行動attentionから相補的なtoken集合を選ぶ。視点間・行動時刻間のattention entropy差で精密操作phaseを検出し、その間はdense計算へ戻す。

**確認記録**

- Checked: 2026-10-16 · Review: verified
- arXiv absの履歴でv1初稿2026-10-14（後続改訂なし）、全著者、PDFリンクを確認。PDFはweb取得上限を超えたため、一次HTML v1の3–4節とAppendix A.1を読んで手法・設定を検証: https://arxiv.org/html/2610.19957v1 。評価はCosmos3系checkpointを用いたRoboLab、RoboCasa、Franka実機3課題。追加学習不要はpruning処理についてであり、RoboCasa/実機用base policyはfine-tuneされている。精密phase判定の閾値は評価環境別。abs/HTMLに公式project・実装・重みの公開先を確認できず、タイトル/CF-Pruneによる限定検索でも公式配布先未確認のためURL空欄・各statusはunknown。arXiv論文ライセンスを実装ライセンスと混同しない。

### Box-WAM: Box Trajectories as Compact State Representations for World Action Models

- ID: `WAM-0129`
- Published: 2026-10-13
- Authors: Qinxi Yu; Wenzhou Ding; Gloria X. Wang; Albert J. Zhai; Shenlong Wang
- Venue: CoRL 2026
- Links: [Paper](https://arxiv.org/abs/2610.17526) · [PDF](https://arxiv.org/pdf/2610.17526) · [Code](https://github.com/quincy-u/box-wam) · [Project](https://box-wam.github.io/)
- Tags: BoxWAM, object-centric-futures, oriented-bounding-box, rectified-flow, state-guided-attention, pi0.5-integration
- Model size: 3.35B (pi0.5 + BoxWAM, 27,500-demo setting); standalone unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

未来動画全体の代わりに、操作対象の3D有向boxの8頂点を画像平面へ投影した軌跡と行動を共同生成する。状態から行動への一方向attentionで物体の未来運動を方策へ渡し、単一課題モデルとπ0.5への追加を検証する。

**主な貢献**

2,500実演のRoboTwin多課題比較で、π0.5への追加によりclean成功52.6→61.5%、randomized成功26.9→34.0%、遅延55.3→57.7 msを報告。学習用box注釈は追跡・RGB-D・既知mesh等に依存し、強い遮蔽や変形物体への適用は未確立。

**確認記録**

- Checked: 2026-10-19 · Review: verified
- 2026-10-06〜19の選択増分調査。本文前にcanonical arXiv/version/DOI alias・正規化/近似題名を既存355件と照合し一致なし。初稿・著者・v1のみの履歴はarXiv abs、方法§3・評価§4・制約§6は https://arxiv.org/html/2610.17526v1 で確認。CoRL 2026はPDF headerと公式projectに明記。実装とMIT LICENSEを確認: https://github.com/quincy-u/box-wam/blob/main/LICENSE 。code release 2026-10-11、最新確認commit 7afa9c62884e7d23851034200628bc69cdd60731 (10-15)。READMEの重み候補 https://huggingface.co/quincyu/pi05\_robotwin\_obb\_eef と https://huggingface.co/quincyu/box-wam-standalone はAPIが双方401で実ファイルmetadataを確認できずweights=unknown。第三者noticeはπ0.5派生重みにGemma条項、別取得DINOv3重みに専用条項を明記し、実装MITと区別する。 実行・数値再現なし。 遅延はRTX Pro 6000 Blackwell・既定10 denoising stepの条件。

### Thinker-WM: A Unified World Model with Shared Multimodal Representations for Embodied Intelligence

- ID: `WAM-0126`
- Published: 2026-10-13 · Updated: 2026-10-14
- Authors: Thinker Team Ubtech; Peng Gao; Jichao Jiao; Chen Liao; Daqin Luo; Yiming Ma; Baiyu Pan; Hailin Shi; Jiyuan Wang; Xiangming Xu; Xiongwei Zhao
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18447) · [PDF](https://arxiv.org/pdf/2610.18447) · [Code](https://github.com/UBTECH-Robot/Thinker-WM) · [Project](https://thinkercosmos.ubtrobot.com/thinker-wm/)
- Tags: world-action-model, depth, flow-matching, multi-embodiment, language-conditioned
- Model size: unknown
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

RGB・深度・ロボット行動を共通の動的表現で生成する世界行動モデル。言語は凍結VLMによる条件として使い、同じ重みで未来予測と行動推論を切り替える。

**主な貢献**

モダリティ別の入出力と共有Transformerを組み合わせ、深度を補助損失だけでなく生成対象にする。共通の相対手先行動表現で異種ロボットを接続し、選択された生成評価とRoboTwinの単一タスクで幾何情報の効果を検証する。

**確認記録**

- Checked: 2026-10-17 · Review: needs-review
- arXiv history confirms v1 2026-10-13 and v2 2026-10-14; selected v2 architecture and evaluation sections read, not numerical reproduction. Official inference repository at 44cdb519d73c16bb63738e5dd66f84ede21dae12 contains main.py and model modules; root LICENSE is CC-BY-NC-SA-4.0 (noncommercial), not an open-source implementation license. README links https://huggingface.co/UBTECH-Robotics/Thinker-WM/tree/main but weight-file access failed; weights remain unknown. README retains a placeholder download command and inconsistent BibTeX eprint; paper identity follows arXiv, not that eprint. Total parameter count unverified. Project page rendered poorly; official repository cross-links it. No benchmark-wide superiority or unseen-task guarantee is asserted.

### UniW(A)M: A Unified Mixture-of-Experts Framework for World and World-Action Models

- ID: `WAM-0120`
- Published: 2026-10-13
- Authors: Jingbo Xu; Jianjie Fang; Zhuohang Li; Zihao Song; Zhaolu Wang; Xvyuan Liu; Xin Zhang; Haisheng Su; Yinzhou Tang; Chen Gao; Wei Wu; Yong Li
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18697) · [PDF](https://arxiv.org/pdf/2610.18697)
- Tags: mixture-of-experts, world-action-model, action-conditioned-world-model, adaptive-routing, diffusion-transformer, real-robot
- Model size: ~16.2B parameters for MoE (external encoders/VAE excluded)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動条件付き世界モデルと4種類の世界行動モデルを、動画・行動の可視性マスクで区別しながら、共有Transformerと能力別expertで共同学習する。配備時には凍結した基盤モデルの4つの行動生成インターフェースから、課題に応じて各実行チャンクで選ぶ。

**主な貢献**

共有ダイナミクス、能力整合トークンルーティング（CATR）、チャンク単位の選択器PAIRを組み合わせる。著者らの3実機課題では最良のインターフェースで平均成功率88.3%（比較対象の最良76.7%）を報告し、世界予測との共同学習が各行動インターフェースに寄与するアブレーションを示す。インターフェース間の比較はすべて同一計算量条件とは限らない。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- https://arxiv.org/abs/2610.18697 v1 only, submitted 2026-10-13 UTC; “under review at ICLR 2027” is not acceptance. https://arxiv.org/html/2610.18697v1 §§3-5 and App. G.4 verify five interfaces, PAIR, reported real-robot results and approximate 16.2B MoE parameter count excluding external encoders/VAE; not a parameter-matched dense baseline. ArXiv HTML supplies PDF href; PDF web parser errored. No official paper-specific implementation, weights or implementation license verified in arXiv HTML/abstract and exact-title searches; statuses unknown, not unavailable. Recheck release later.

### GreenWAM: A World Foundation Model for Robotics

- ID: `WAM-0119`
- Published: 2026-10-13
- Authors: Gennady Sidorov; Valerii Kornilov; Denis Grankin; Polina Fedotova; Aleksey Postnikov
- Venue: Technical report / arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18774) · [PDF](https://arxiv.org/pdf/2610.18774) · [Code](https://github.com/greenvla/GreenWAM) · [Project](https://greenvla.github.io/GreenWAM/)
- Tags: world-foundation-model, cross-embodiment, shared-action-space, video-action-model, humanoid, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / available / unknown

**概要（日本語）**

20種類のロボット群の関節動作を共通の解剖学的行動空間に写し、視覚予測・行動条件付き世界予測・世界行動生成を共同学習する基盤モデル。Cosmos 3 Edgeを適応し、世界モデルとしての予測と、行動専門家を分離した方策への転用を検証する。

**主な貢献**

ロボットごとに別の行動投影パラメータを持たせない共通表現と、動画生成器から分岐する行動expertを提示。著者らはWorldArena 1.0、RoboTwin 2.0、LIBERO、CALVIN、および実機ヒューマノイドで評価。ただし課題幾何の変化に敏感で、実機検証は1種のヒューマノイドの梱包課題に限られる。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- https://arxiv.org/abs/2610.18774 v1 only, submitted 2026-10-13 UTC; https://arxiv.org/pdf/2610.18774 §§4-8 supports recipe, evaluations and limitations. Official project links https://github.com/greenvla/GreenWAM with public evaluator/source tree; repo README says training recipes/data and robotics-stage base checkpoint are not released. https://huggingface.co/SberRoboticsCenter/GreenWAM/tree/main/robotwin directly lists two .safetensors files; other task folders listed. Code/weights declared OpenMDW-1.1 in repo/HF card. OpenMDW-1.1 was submitted for OSI approval in 2026-08 (https://lists.opensource.org/pipermail/license-review\_lists.opensource.org/2026-August/006125.html), but OSI-approved implementation status not verified; under schema open\_source stays unknown, not true. PDF URL opened. No independent benchmark reproduction.

### ForceWAM: Decoupling Future and Response Learning from Demo and Play Data for Contact-Rich Manipulation

- ID: `WAM-0117`
- Published: 2026-10-13
- Authors: Zijun Xu; Wendi Chen; Xinkai Wang; Jiachen Zou; Hongjin Chen; Hairuo Liu; Bokai Lin; Shihao Ma; Ke Ma; Zhiwei Zhang; Zhuohao Yan; Ke Wu; Haoming Song; Xueqi Li; Chuan Wen; Jieru Zhao; Wenchao Ding; Cewu Lu; Lixin Yang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18852) · [PDF](https://arxiv.org/pdf/2610.18852) · [Project](https://force-wam.github.io/)
- Tags: world-action-model, force-feedback, inverse-dynamics, play-data, contact-rich-manipulation, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

成功実演から手首画像と6軸の力・トルクの将来系列を予測する世界モデルと、実演・目的なしのplayデータから行動を学ぶ逆動力学モデルを分ける。実行時には予測した視覚・力の将来を目標に、最新の力覚を使って行動を逐次補正する。

**主な貢献**

課題の望ましい接触結果と局所的な行動―力応答を別のデータ源から学習する構成を提案。著者らの実機4条件（各20試行）で成功率85–95%を報告し、playデータ追加で課題のみのモデルより15–45ポイント上昇。ただしこの結果は特定4条件での比較。

**確認記録**

- Checked: 2026-10-15 · Review: needs-review
- https://arxiv.org/abs/2610.18852 v1 only, submitted 2026-10-13 UTC; https://arxiv.org/html/2610.18852v1 §§3-4 and Table 1 verify model factorization, play ablation, four real-robot conditions and 20 trials per condition. Official https://force-wam.github.io/ says “Code coming soon” and contains no code-release link, despite arXiv abstract saying code available; no implementation/checkpoint file or implementation license verified. Recheck project for release. The PDF href is supplied by arXiv; web PDF parser errored, HTML full text was read instead. Paper CC BY is not an implementation license.

### LoopWAM: Closed-Loop Generalist Policy Improvement from Deployment Rollouts

- ID: `WAM-0116`
- Published: 2026-10-13
- Authors: Wenxuan Guo; Yingping Liang; Zhaoguo Wang; Ziyuan Li; Angyuan Ma; Zhenyu Wu; Chengkun Wang; Bingyao Yu; Ze Chen; Borui Zhang; Xiuwei Xu; Meng Zhang; Erjin Zhou; Jiwen Lu
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18873) · [PDF](https://arxiv.org/pdf/2610.18873) · [Code](https://github.com/loop-wam/LoopWAM) · [Project](https://loop-wam.github.io/)
- Tags: world-action-model, closed-loop-learning, deployment-rollouts, mixed-quality-data, video-action-generation, real-robot
- Model size: Wan2.2-TI2V-5B video backbone; total model size unverified
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

実演と配備後の成功・不十分・失敗ロールアウトを合わせ、動画と行動を並列に生成する世界行動モデル。ロールアウトの質に応じて行動模倣を弱めつつ、結果動画による世界モデルの学習は全品質で維持し、収集・再学習・再配備を繰り返す。

**主な貢献**

動画・行動の双方向注意、データ源別のノイズ付与、品質条件付けと品質加重の行動損失を統合。著者らのRoboChallenge Table30-V2実機評価では3回の配備・再学習で成功率23.67%から43.33%へ上昇。RoboTwin 2.0とRoboCasa365の報告値はそれぞれ94.5%と49.5%で、後者2件はシミュレーション評価。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- https://arxiv.org/abs/2610.18873 v1 only, submitted 2026-10-13 UTC; https://arxiv.org/html/2610.18873v1 §§3-4 verifies method, setup and author-reported results. Official https://loop-wam.github.io/ links public https://github.com/loop-wam/LoopWAM with training/evaluation source files. Repo root has no observed LICENSE; implementation OSI license unverified (paper CC license is separate). Repo README claims checkpoints; https://huggingface.co/datasets/loop-wam/loopwam/tree/main lists checkpoint-named folders but nested checkpoint files could not be opened, so weights\_status remains unknown; recheck exact .pt files. arXiv PDF link was opened. No independent reproduction of benchmark metrics.

### RAP-WAM: Learning World-Action Models through Predictive Rehearsal and Action Perturbations

- ID: `WAM-0130`
- Published: 2026-10-12 · Updated: 2026-10-15
- Authors: Yuanpeng He; Ceyao Zhang; Fangjing Li; Kefei Zhu; Lijian Li; Yueheng Li; Tianjia He; Wenpin Jiao; Zhi Jin; Yaodong Yang; Yuanpei Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.16443) · [PDF](https://arxiv.org/pdf/2610.16443v2) · [Code](https://github.com/heyuanpengpku/RAP-WAM) · [Project](https://rapwam.github.io/)
- Tags: RAP-WAM, predictive-rehearsal, action-response-credit, future-supervised-queries, coupled-action-projection, agent-guided-post-training, task-policy-selection
- Model size: Wan2.2-TI2V-5B backbone; total unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

動画事前学習backboneで未来観測と行動を学び、生成観測で次区間を練習しつつ実演の正解を維持する。行動摂動への予測応答・誤差・過去の誤差priorから時空間の教師重みを作り、未来教師queryとCAPで行動へ接続する。

**主な貢献**

42 RoboDojo課題で固定base成功12.85%、agent精緻化と課題別checkpoint選択を含む系15.62%を報告。15実機課題の89.00%は課題macro平均で試行数・不確実性は未提示。応答重みの因果的有効性や独立testでのpolicy選択は未確立。

**確認記録**

- Checked: 2026-10-19 · Review: verified
- 2026-10-06〜19の選択増分調査。本文前にcanonical arXiv/version/DOI alias・正規化/近似題名を既存355件と照合し一致なし。初稿10-12、v2改訂10-15はarXiv abs。方法§3、評価§4、Appendix A/Hを確認: https://arxiv.org/html/2610.16443v2 。PDF linkはarXivが12,648,248 bytesを返したが取得上限超過、HTMLを精読。公式MIT実装を10-18公開、確認commit cd32fba405b26f8c3e4ee29120ffc7432a126f47: https://github.com/heyuanpengpku/RAP-WAM/blob/main/LICENSE 。公開範囲はbase学習と28D実機training workflowで、robot制御・sim評価・agent介入・課題別policy保持・学習済みtask checkpointを含まない: https://github.com/heyuanpengpku/RAP-WAM/blob/main/docs/REPRODUCIBILITY.md 。公開recipeは論文のbatch/split/cache/選択法と差があり再現実証ではない。task重みの実metadata未確認、外部Wan重みを代用せずunknown。 実行・数値再現なし。 RoboDojoの12.85/15.62%は5能力群の平均を等重み平均した値で、全episodeのpooled成功率ではない。

### Grounded-Dreamer: Robot Learning from World Model Synthetic Data with Physical Grounding

- ID: `WAM-0142`
- Published: 2026-10-09
- Authors: Feng Jiang; Shu Chen; Yuanfei Wang; Yuan Li; Zhenhao Shen; Jiaqi Liang; Yang Chen; Lei Wei; Chen Xie; Ruihai Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.13164) · [PDF](https://arxiv.org/pdf/2610.13164) · [Project](https://fffstrong.github.io/Grounded-Dreamer/)
- Tags: Grounded-Dreamer, synthetic-robot-data, inverse-dynamics, simulation-replay, physical-grounding, VLA-training
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

少数の実画像から操作対象・カメラをシミュレーションへ再構成し、物理的に有効な軌跡で動画モデルと逆動力学モデルを調整する。生成動画から復元した行動をシミュレーションで再実行し、成功軌跡だけをロボット方策の合成学習データとして用いる。

**主な貢献**

interaction-aware maskingと物理replay検証で、teleoperation実演なしの合成データを構成。Franka実機7課題でDiffusion Policyとπ0.5を評価し、π0.5のボタン押しは合成50軌跡と実演50軌跡の双方で75%（各20試行）を報告した。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- arXiv absのv1履歴・全著者、HTML https://arxiv.org/html/2610.13164v1 §3–4、データ条件・mask/replay ablation・scalingを確認。合成のみと少数実演co-trainingは別条件。7課題中ボタン以外では合成のみが実演のみを必ずしも上回らず、2課題のscalingは約150軌跡で飽和傾向。実画像由来の再構成・task記述・物理simulatorを要し、全工程が実データ不要ではない。公式projectにCode Coming soonと明記されるためcode\_status=unavailable。重み・実装ライセンスは未確認。

### LeapBot-JAC: Joint Action Chains for World Action Models

- ID: `WAM-0113`
- Published: 2026-10-09
- Authors: Chenhao Zhu; Baibing Liu; Pei Liu; Rui Yang; Lang Zhang; Mingyue Feng; Yaonong Wang; Jun Ma
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12886) · [Code](https://github.com/LeapWM/leapbot-jac)
- Tags: LeapBot-JAC, joint-action-chains, fixed-token-budget, physical-time-alignment, directed-attention, FastWAM, LeapBot-WA, LIBERO-Plus
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unspecified

**概要（日本語）**

固定の行動token予算を疎な未来参照chainと密な実行chainへ分け、同じaction expertで物理時間を揃えて共同denoisingする。実行側が参照側を読む有向attentionを加え、実行chainのprefixだけをロボットへ送る。

**主な貢献**

WAMの世界予測処理とparameter/token数を維持し、予測行動に参照・実行の役割を付ける。FastWAMとLeapBot-WAに組み込み、特にzero-shot摂動下の頑健性を検証。

**確認記録**

- Checked: 2026-10-12 · Review: verified
- arXiv初稿v1=2026-10-09 02:21:19 UTC、改訂なし。一次HTMLの公式codeリンクを検証。公開repoの唯一のmain branch/treeは13-byte READMEのみで実装・LICENSEなし: https://github.com/LeapWM/leapbot-jac 。重みの公開を独立確認できずunknown。LIBEROは両host98.3%、LIBERO-PlusはFastWAM53.5→70.4%、LeapBot-WA73.1→77.3%。同一学習seedの比較で、98.3%の再掲は独立再現実験ではない。疎な参照はsemantic subgoalではなく予測control、strideとsupervision等の効果分離に限界。実機2課題各model200試行。PDFリンクはarXiv absで確認したがfetchがcache missのためpdf\_url空欄。https://arxiv.org/html/2610.12886v1

### Forward Dynamics Models

- ID: `WAM-0112`
- Published: 2026-10-09
- Authors: Zipei Ma; Junzhe Jiang; Jiahui Zhang; Juntong Zhang; Chun Gu; Bozhou Zhang; Jiankang Deng; Xiatian Zhu; Li Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.13117) · [Code](https://github.com/LogosRoboticsGroup/FDM) · [Project](https://logosroboticsgroup.github.io/FDM/)
- Tags: FDM, action-to-future, asymmetric-attention, future-supervision, action-only-inference, VLM, VGM, LIBERO, RoboTwin
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unavailable / unknown

**概要（日本語）**

行動featureを入力に未来状態を予測し、その損失を行動featureへ逆伝播させるaction-to-future学習。非対称attentionで予測未来から行動への依存を遮断し、π0.5系とWan2.2系の両方で、推論時は未来生成を省く。

**主な貢献**

未来を行動条件にする向きを反転し、観測された結果を方策の訓練信号として活用。future headの誤差伝播を構造的に避けるaction-only推論を、VLM/VGMの双方へ実装。

**確認記録**

- Checked: 2026-10-12 · Review: verified
- arXiv初稿v1=2026-10-09 07:12:16 UTC、改訂なし。一次HTML・公式project・Pi05\_causal.py/WanMoT\_causal.pyの実装を確認。LICENSEはMIT見出しだがupstream commit履歴維持の追加条件があり、標準MIT/OSI扱いを未確定としてunknown: https://github.com/LogosRoboticsGroup/FDM/blob/FDM/LICENSE 。公式READMEはtrained FDM checkpointの公開download link未提供と明記: https://github.com/LogosRoboticsGroup/FDM 。LIBERO平均はVLM版99.4%、VGM版98.1%。実機は双腕ARX-X5の5課題各20試行、平均96%/83%、VGM推論253.45ms/chunk対FastWAM-Joint446.55ms。sim学習seed42、公開configと論文runの差に注意。PDFリンクはarXiv absで確認したがfetchがcache missのためpdf\_url空欄。https://arxiv.org/html/2610.13117v1

### SmolWAM: A Latent World-Action Model for Robotic Manipulation on Edge Devices

- ID: `WAM-0111`
- Published: 2026-10-09 · Updated: 2026-11-07
- Authors: Timi Owolabi; Hikmah Olawore; Frances Adelakun; Ayotomiwa Oyewumi
- Venue: NeurIPS 2026 Workshop on Robot Learning with World Models
- Links: [Paper](https://arxiv.org/abs/2610.13740) · [PDF](https://arxiv.org/pdf/2610.13740v2) · [Code](https://github.com/iitimii/SmolWAM) · [Project](https://smolwam.vercel.app/)
- Tags: SmolWAM, Cosmos-Policy, distillation, model-compression, single-step-flow, latent-future, LIBERO, edge-inference
- Model size: 0.88B network; excludes 54M VAE encoder and BERT-base
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

Cosmos Policyの動画拡散trunkを剪定・蒸留し、単画像潜在、attention sinkを保つ言語キャッシュ、状態条件付きqueryから16ステップの行動と両カメラの未来潜在を1回のforwardで予測する軽量WAM。

**主な貢献**

剪定とトークン圧縮で1回推論を実現。v2で、将来潜在などの世界予測側の教師信号を外した場合の対照実験と、単ステップ教師・複数GPUとの効率比較を追加した。

**確認記録**

- Checked: 2026-11-19 · Review: verified
- arXiv v1=2026-10-09、v2=2026-11-07。https://arxiv.org/html/2610.13740v2 の評価・効率分析を確認。LIBERO 400エピソードで95.5%、世界側の教師信号なし89.3%。単一評価シードで、未来画像損失だけの効果を分離した比較ではない。テキストキャッシュ・batch 1の16行動チャンクでA100 57ms、L4 83ms、T4 188ms。単ステップ・単フレーム教師は各126/243/552ms。Jetsonや実機は未評価。実装Apache-2.0 https://github.com/iitimii/SmolWAM/blob/main/LICENSE 。公式重み https://huggingface.co/timiiowolabi/SmolWAM/tree/main はNVIDIA One-Way Noncommercial Licenseで別条件。2026-11-06〜2026-11-19 UTCの選択差分調査。arXiv cs.ROのrecent・月別一覧と分野別検索（VLA適応、WAM/潜在予測、Agent実行監視、Hybrid）、採用候補の公式実装・重みを確認。全件・全改訂を網羅せず。

### LeWAM: A JEPA World Action Model with Diffusion-Steering-Based MPC

- ID: `WAM-0101`
- Published: 2026-10-08
- Authors: Shashank Hegde; Alexander Popov; Elie Aljalbout; Nikolai Smolyanskiy
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12407)
- Tags: jepa, bidirectional-dynamics, diffusion-steering, mpc, decoder-free
- Model size: 41.0M trainable parameters
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

デコーダなしのJEPA潜在表現と共有Transformerで、順/逆時間ダイナミクス、逆ダイナミクス、方策の4モードを同時学習する。計画では生の行動でなく方策の拡散ノイズ空間を探索する。

**主な貢献**

4モード学習で制御に有用な潜在表現を得ることと、ノイズ空間MPCで世界モデルの誤差を突く行動を減らすことを分けて検証。41.0M学習パラメータで同規模方策と閉ループ性能を比較。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- v1初稿・著者・題名、HTML3〜5節/6節/Appendix C,Dを確認: https://arxiv.org/html/2610.12407v1 。評価はPushT/robomimicのシミュレーション。計画が遅く、推論時のgoalを必要とし、実世界データ/実機への適用は今後の課題。本文リンクとLeWAM/著者を限定した検索で公式実装・独自重み・実装LICENSE未確認。各unknownで不存在とは断定しない。追補はreleaseと実機/速度評価。

### Unifying Policy Learning and State Prediction through Spatial Language Modeling

- ID: `WAM-0098`
- Published: 2026-10-08
- Authors: Minye Wu; Zehao Wang; Tinne Tuytelaars
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.12172)
- Tags: spatial-language-modeling, supporting-method, from-scratch, push-t, state-prediction
- Model size: 462M
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

場面輪郭、目標、行動座標、将来状態を共通の離散空間語彙で表し、一つの自己回帰Transformerで行動と状態遷移を学習する。raw画像VLAではなく、幾何入力を使うPush-Tの支援的world/action手法。

**主な貢献**

実機20episodeで成功0.80、episode最大coverage平均0.95。共同行動/状態学習とrandom-play事前学習の効果を分けて評価し、与えた行動列に沿う将来場面も予測した。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.12172 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.12172v1 。§4/5、Table2選読。462M Qwen2構造をfrom scratch学習し、実機入力は較正済AprilTagと既知T字形状。40成功デモと20random-playを使い、比較方策はデモのみ。成功はcoverage≥0.95を300step以内に達成、coverage指標と成功率を区別。方策ごとの履歴/実行chunk差もあるため純粋な同一入力比較ではない。3D・他物体・raw sensor一般化は未検証。コード/重み/実装ライセンス未確認。 PDF未取得。

### UNITAS: A 3D-Native World Action Model for Embodied Manipulation

- ID: `WAM-0097`
- Published: 2026-10-08
- Authors: Ruixiang Wang; Yongyi Su; Wenlve Zhou; Bo Yue; Hengyan Liu; Dekun Lu; Yuxin Tian; Yihan Fang; Zerui Wu; Xing Hu; Jietao Chen; Yong Guo; Ziyan He; Junbin Yuan; Guiliang Liu; Xiaofen Xing; Kui Jia
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12099) · [Code](https://github.com/DexForce/UNITAS) · [Project](https://unitas-wam.github.io/)
- Tags: 3d-native, metric-world-frame, scene-flow, action-flow, cross-embodiment
- Model size: 1.7B
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

観測、手/グリッパの3D点軌道、scene flowを同じmetric世界座標で表す3D-native WAM。身体や視点に依存しにくいmotion interfaceで、直接行動生成と行動条件付きscene予測を統合する。

**主な貢献**

world-aligned3D位置埋め込みとphysical-time trajectory tokenで行動/scene動態を結合。RoboTwinの点軌道予測とLIBERO/実機操作を評価し、RoboTwin Moving ADEは0.427cm（PointWorld0.656cm）。

**確認記録**

- Checked: 2026-10-15 · Review: needs-review
- arXiv v1初稿・著者・題名を維持: https://arxiv.org/abs/2610.12099 (2026-10-08、2026-10-15時点でv2なし)。HTML§3/4.4/5/6は2026-10-09に選読: https://arxiv.org/html/2610.12099v1 。scene-flow定量評価はsimulator groundtruthを用い、video baselineの3D化は初期GT depth校正を用いる。長期相互作用/広い実機deploymentは今後の課題。2026-10-13公式release commit https://github.com/DexForce/UNITAS/commit/8c480eed6bfa06461313360045512ae7c62a06a8 のinference/evaluation実装、model、scene-flow処理、およびroot LICENSE Apache-2.0を確認済み。2026-10-15追補: 公式GitHub README https://github.com/DexForce/UNITAS のcheckpointリンク先HF https://huggingface.co/RobbinWang123/Unitas/tree/main に7個の実ファイル(.pt; RoboTwin/LIBERO/VLABench各scratch/finetunedとscene\_flow、各約6.96GB)を独立確認しweights\_status=availableへ更新。個別ファイル https://huggingface.co/RobbinWang123/Unitas/blob/main/unitas\_robotwin\_scratch.pt と https://huggingface.co/RobbinWang123/Unitas/blob/main/unitas\_scene\_flow.pt にXet pointer size/SHA256とdownload linkがある。model repoのMIT表示はcheckpoint配布情報であり、GitHub実装のApache-2.0とは別。公式project https://unitas-wam.github.io/ の論文identity/公式codeリンクを確認したためproject\_url追加。同projectのCheckpoint Coming soonはHF実ファイルと不整合で更新遅れと思われるが、動作/論文性能再現は未検証。training code/datasetは未公開、Florence-2-largeとsimulator資産は別途必要。needs-review: training code/datasetの正式公開、checkpoint条件の詳細と再現範囲、projectの表記整合を次回確認。PDF/weights/data未download、GPU再現なし。

### HWAM: Humanoid World Action Model With Joint State--Action Generation

- ID: `WAM-0096`
- Published: 2026-10-08 · Updated: 2026-10-12
- Authors: Yan Yang; Jikun Rong; Minzhao Zhu; Zheyi Zhao; Qirui Hu; Zihan Lan; Weixin Mao; Yinhao Li; Zhen Fu; Hua Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12026) · [Project](https://hwam.vercel.app/)
- Tags: humanoid, joint-state-action-generation, execution-gap, forward-inverse-dynamics, whole-body
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

高水準の運動参照と低水準制御後に実現する身体状態のずれを扱う人型World Action Model。行動と時間整列した実行後の固有受容状態を共同生成し、Policy/FDM/IDMの3経路で身体動作と視覚未来を結ぶ。推論時は未来動画を生成せず、行動だけを制御器へ渡す。

**主な貢献**

実行後状態を行動と同じdenoise対象にした設計を検証。OLIのCandy Pickingは84/119成功（70.6%、Fast-WAM52/120）で、共同状態targetの効果が視覚学習recipeに依存することをablationで示す。ALOHA衣服折りも課題別学習で評価する。

**確認記録**

- Checked: 2026-10-22 · Review: needs-review
- arXiv履歴（初稿2026-10-08、v2改訂2026-10-12）、v2 HTML §§3–5/Appendix C–Dを選読: https://arxiv.org/html/2610.12026v2 。取得できたv1/v2 HTML本文の比較では版表示以外のテキスト差を確認できず、原TeX/PDF差分は未監査。Candy PickingのHWAM 95% Wilson区間は61.9–78.0%、訓練seed分散ではない。Plush-Toyの状態共同targetはVGM/Policy下60.0→45.5%、FDM/IDM/Policy下55.0→73.3%で単独効果とは断定しない。未来video診断12episodeの予測軌道条件ではPSNR優位なし。ALOHAは640demoで課題別学習し、86.0は部分点付き0–100 scoreで成功率でもOLIからのzero-shot転移でもない。OLIも3課題のtask別学習で身体間一般化保証ではない。公式 https://hwam.vercel.app/ は依然Code/Dataset Coming soonで、本文のavailable記述と整合せずneeds-review。実装unavailable、重み/実装license unknownを維持。独立再現・PDF保存なし。

### Cross-Embodiment Robot Foundation World Models with Latent Actions

- ID: `WAM-0091`
- Published: 2026-10-07
- Authors: Huang Huang; Sriram Yenamandra; Arjun Majumdar; Elie Aljalbout; Tushar Nagarajan; Tsung-Yen Yang; Akshara Rai; Michael Rabbat; Li Fei-Fei; Jiajun Wu; Tingfan Wu; Franziska Meier
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.10846) · [Project](https://lacwm.github.io/)
- Tags: latent-actions, cross-embodiment, inverse-forward-dynamics, motion-decoder, vla-proposal-ranking
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人と複数robotの連続画像から共通の潜在行動を学び、その行動で視覚世界モデルを条件づけるLAC-WM。未知身体の明示actionは新しいprojectorで事前学習済みlatentへ写像する。

**主な貢献**

IDM/FDMにmotion decoderとcross-augmentationを加え、身体ごとに分断したexplicit action表現との転移差を検証。5未見LIBEROvariant/125試行のVLA候補rankingでSR92.0%対EAC-WM82.4%。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- v1初稿・著者・題名、HTML3節/6節/7節とprojectを確認: https://arxiv.org/html/2610.10846v1 。新身体にはprojector/モデルfine-tuningを行いzero-shot対応としない。事前学習にmotion labelを用い、label-free video学習は将来方向。dexterous絶対成功率は低く実機hardware検証は今後の課題。projectのCodeはbuttonのみで提供先未確認、実装・独自重み・LICENSE各unknown。追補はreleaseと実機評価。

### RealtimeWAM: How Fast Can I Run My World Action Model?

- ID: `WAM-0085`
- Published: 2026-10-07
- Authors: Huanan Liu; Ye Li; Kangye Ji; Xiaoyu Chen; Hanyun Cui; Yutian Shen; Yuan Meng; Chenglei Wu; Jingyan Jiang; Bo Li; Zhi Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.10079) · [Project](https://anonymous.4open.science/w/realtimewam/)
- Tags: RealtimeWAM-training-free, dependency-aware-parallelism, token-reuse, motion-adaptive-refinement, inference-acceleration
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

WAMの観測処理と予測を層単位で重ね、視覚的に安定したtokenとTransformer残差を再利用する訓練不要の推論方式。予測された移動量に応じて追加計算を配分し、FastWAMとOpenWAMのシミュレーションおよび5つの実機操作で遅延と成功率を評価した。

**主な貢献**

並列実行とhardware-awareな計算再利用を協調させる。著者の改造48GiB RTX 4090測定で平均24.09/63.09 ms、native比8.90/10.67倍高速化。速度向上は複数最適化の合算で、sensor取得・通信・robot実行等を含まない。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿・書誌: https://arxiv.org/abs/2610.10079 。HTML §§3–4、Appendix C.1/E.1–E.2を精読: https://arxiv.org/html/2610.10079v1 。公式projectは動画・結果を掲載するが実装/重み/実装ライセンスは確認できずunknown。2つのWAM backbone、5実機課題の範囲。motion gateはXYZ変位でrotation/gripperを使わず、10F予測との一致は真の行動正しさの保証ではない。2610.06617もRealtimeWAMを名乗るが、著者・arXiv・方式が異なる独立論文。PDFは未取得、URL欄は未検証のため空欄。

### ΔWAM: Distilling Action Tangent Fields into World Action Models

- ID: `WAM-0084`
- Published: 2026-10-07
- Authors: Ke Wu; Hanwen Huang; Bo Gu; Kaizhao Zhang; Xiangting Meng; Yupeng Zheng; Zijun Xu; Jieru Zhao; Wenchao Ding
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09734)
- Tags: DeltaWAM, action-tangent-fields, Residual-VAE, counterfactual-action-probes, robustness, single-pass-world-conditioning
- Model size: Wan VideoDiT 5B; ActionDiT size unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測からの残差として未来VAE latentを保持し、action-conditioned world modelへの局所行動摂動からAction Tangent Fieldsを抽出する。その方向の予測誤差を追加重み付けし、実デモの未来を学習するWAMへ行動依存性を蒸留する。推論は単一world passと行動flow生成を組み合わせる。

**主な貢献**

静的外観を捨てず、局所的な行動変化に応答する予測方向へ教師信号を集中。著者評価でLIBERO-Plus pooled成功87.8%。RoboTwin 2.0-Plusのcamera摂動19.1%が弱点で、局所近傍外の観測変化への限界が残る。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 書誌・初稿: https://arxiv.org/abs/2610.09734 。HTML §§3–4.4、Conclusionを精読: https://arxiv.org/html/2610.09734v1 。§3でWan VideoDiT-5Bを確認。論文・arXivに公式code/project/weightsリンクは確認できず、個別の実装ライセンスもunknown。制約: embodiment別ACWMへの依存、局所Taylor近似、camera/大きいlayout変化に弱い。実機は2platform/5task、task別訓練、各task-condition 3試行のprogress scoreで成功率と区別。HTMLが参照する一部appendixは表示されず未精読。PDFは未取得、URL欄は未検証のため空欄。

### RIWANav: Recursive World-Action Models with Self-Improvement for Urban Navigation

- ID: `WAM-0089`
- Published: 2026-10-06
- Authors: Jing Xie; Shouwei Ruan; Yubin Wang; Yuxiang Zhang; Haitao Yang; Songchang Jin; Dianxi Shi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.08640)
- Tags: urban-navigation, recursive-self-improvement, grpo, cosmos, offline-training
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

都市ナビゲーション方策と行動条件付き動画世界モデルを交互に後学習する。想像された結果をGRPOの比較報酬に使い、改善した方策から専門家と整合する行動・動画対を選んで世界モデルを更新する。

**主な貢献**

行動の新規性と予測誤差で優先づけるgrounded self-curriculumにより、固定世界モデルとの比較を行う。UrbanNav test-unseenの3seed平均SRは88.25±0.43%、GRPO-WMは80.31±0.94%。実機試験は定量benchmarkと分けた定性的実証。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- arXiv v1初稿2026-10-06・著者・正式題名、HTML III手法/IV-A,C,D,E,Fを確認: https://arxiv.org/html/2610.08640v1 。今回初めて読み取り成功した retained lead。実装・独自重み・実装LICENSEの公式提供は本文リンクとRIWANav/著者を限定した検索で未確認。既存CosmosやUrbanNavの公開とは区別。限界: 固定offline dataset、記録expertに近い行動だけに未来動画を対応づけられ反実仮想探索が制限、4H200学習と大動画モデルの計算/メモリ負担、実機は定性的で都市/身体間一般化は未評価。専用releaseと広範な実機定量評価を追補。PDF未取得、正確なhref未抽出。

### AutodidactWAM: Cross-Modal Self-Distillation from Generated Video to Robot Actions

- ID: `WAM-0081`
- Published: 2026-10-06
- Authors: Sergei Kurchev; Iaroslav Kolomiets; Miguel Altamirano Cabrera; Artem Lykov; Dzmitry Tsetserukou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.08119)
- Tags: AutodidactWAM, cross-modal-self-distillation, generated-video, RoboHaMeR, inverse-kinematics, Flow-DPO, dexterous-humanoid
- Model size: Cosmos 3 Nano ~15.8B; 16.9M trainable adaptation parameters
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

embodiment適応済みCosmos 3の生成動画から、凍結hand-pose推定とIKで行動教師を復元し、同じ生成のnative行動と組にしてaction関連層を追加学習する。動画をteacher-forcingし、SFT・Flow-DPO・Cartesian軌道anchorを比較。自己蒸留段階では新しいtask別teleoperationを集めない。

**主な貢献**

生成動画と行動のずれを行動側の自己蒸留で部分修正。著者G1評価ではDPO+SFT+DTWがOreo/未見pink物体でfull-task 20/30%、plain DPOは0%。動画由来教師の直接実行より成功率が低く、preference accuracy 1.0は実機能力を保証しない。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 書誌・初稿: https://arxiv.org/abs/2610.08119 。HTML §§III、V–VIIIを精読: https://arxiv.org/html/2610.08119v1 。arXiv/本文の公式code・project・weights配布先は未確認、実装licenseもunknown。論文license CC BY-NC-NDと実装を混同しない。制約: 1embodiment/3objects、20試行/condition、Oreoのみ自己蒸留、extractor biasと生成artifact。先行G1 LoRA適応corpusは§V-Aで約90%Oreoと記載され、新規デモなしは自己蒸留段階に限る。matching video-side成功スコア未実施。104–137秒/chunkのregeneration latencyでreal-time性能とは区別。PDF未取得・URL未検証のためpdf\_url空欄。

### OpenWAM: An Open Framework for Composable World-Action Models

- ID: `WAM-0080`
- Published: 2026-10-06
- Authors: Heng Yu; David D. Yuan; Juze Zhang; Changan Chen; Yao Feng; Michelle Baldonado; Steve Cousins; Li Fei-Fei; Jiajun Wu; Ehsan Adeli
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.07922) · [PDF](https://arxiv.org/pdf/2610.07922) · [Code](https://github.com/OpenWAM/OpenWAM) · [Project](https://openwam.stanford.edu/)
- Tags: OpenWAM-Stanford, causal-robot-video, configurable-MoT, generation-order, local-context-dynamics, counterfactual-transitions, component-composition
- Model size: Wan2.2 5B video backbone; action expert size unknown
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

共通の因果的ロボット動画backboneとMoTで、joint・video先行・action先行・decoupled生成を比較するframework。独立した局所contextのinverse/forward dynamicsも学習し、同一初期状態からsimulationで分岐させた反実仮想transitionを、予測器交換と行動条件付き未来識別に使う。

**主な貢献**

backboneと訓練interfaceを揃えたinteraction比較、および局所dynamicsの再利用を検証。著者評価でcounterfactual混合IDMは4target平均84.0%。target動画予測器は適応済みであり全model zero-shot転移とは区別。公開重みは動画事前学習部分。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 書誌・初稿: https://arxiv.org/abs/2610.07922 。HTML §§3–5を精読: https://arxiv.org/html/2610.07922v1 。初preprintは2026-10-06、code/projectの2026-06-04 releaseとは別（論文header明記）。実装AGPL-3.0-only: https://github.com/OpenWAM/OpenWAM/blob/main/LICENSE 。動画重みmodel\_state.pt一覧確認: https://huggingface.co/OpenWAM-Stanford/OpenWAM-Pretraining/tree/main ; 重みlicense表示なしでunknown、policy checkpoints/dataはREADMEで準備中。制約: dynamics再利用は主にsimulation/4targets、target動画model適応あり、短horizon FDM、単一multi-objective checkpointの全mode性能未確立。別研究OpenWAM (2609.07398, Wang et al.)と同名だが独立した著者/ID（§2.2/ref79）。PDF URLは公式README引用で確認、PDF自体未取得。

### KineWorld: Action-Induced Transport Fields for Embodied World Modeling

- ID: `WAM-0110`
- Published: 2026-10-05
- Authors: Ziying Song; Yuchen Liu; Zhuoran Xu; Ziyang Liu; Jian Jin; Jiangtao Su; Haibao Yu; Lei Yang; Yuanpei Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06349) · [PDF](https://arxiv.org/pdf/2610.06349) · [Code](https://github.com/modaxiansheng/KineWorld) · [Project](https://modaxiansheng.github.io/KineWorld/)
- Tags: KineWorld, kinematic-transport, action-conditioned-video, flow-matching, RoboTwin-2.0, Wan2.2, reproduction-gap
- Model size: 5.001B active denoiser; VAE/text encoder/optional action expert excluded (paper A.6)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

初期画像・言語・候補行動から未来RGBを生成する世界モデル。KTLがロボットのみのレンダリングとRAFTからカメラ整列transportを作り、TAWDがその領域へ未来RGBの学習損失を配分する。RoboTwin 2.0のALOHA–AgileX双腕データで動画予測を評価した。

**主な貢献**

行動由来の運動情報を生成条件だけでなく学習時の空間的監督配分に利用する。uniformとtransport-focused分布を混合し総token重みを保持するTAWDは、推論時の追加パラメータやdenoising stepを要しない。

**確認記録**

- Checked: 2026-10-12 · Review: needs-review
- arXiv v1 2026-10-05の書誌とSec.4–5、Appendix A.3/A.5–A.10を選読。EWMScore-PとTWB-Scoreは別プロトコルの動画集約指標で、実機closed-loop成功率ではない。retained profileと50-update matched continuationを区別。transportはロボット支持領域に限定し物体運動・接触を直接表現せず、FPSはoffline transport準備を除く。公式公開READMEはuniform future-RGB学習でTAWD未提供と明記し、論文再現は未確立: https://github.com/modaxiansheng/KineWorld/blob/main/README.md 。LICENSE全文Apache-2.0とNOTICEをGitHub APIで確認: https://github.com/modaxiansheng/KineWorld/blob/main/LICENSE 。公式HF https://huggingface.co/pumpkin601/KineWorld のmodel cardと公開READMEがstep-500 release、固定revision・SHA256とApache-2.0を宣言することを確認。2026-10-12に固定revision 37e8f86c6c3cf45cde743162bf9b6de583cf1b73の公式HF tree APIを再確認し、step-500.safetensors（13,113,498,528 bytes、LFS SHA256 86294739c54073c836a0dcb3f9114c6cf2bf83d1a8698423b71698e5f88460a3）とaction\_norm\_stats.npzの公開file metadataを確認したためweights\_status=available。https://huggingface.co/pumpkin601/KineWorld/tree/37e8f86c6c3cf45cde743162bf9b6de583cf1b73 。論文結果再現なし、外部Wan等は別条件。重み未download/実行。公開実装と論文の差をneeds-reviewとして保持。

### RealtimeWAM: One-Step Asynchronous World Action Models

- ID: `WAM-0079`
- Published: 2026-10-05
- Authors: Chengtao Lv; Jinyang Du; Shuyi Feng; Yang Yong; Shiqiao Gu; Shunzi Yang; Ruihao Gong; Shen Ren; Tianwei Zhang; Wenya Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06617) · [Code](https://github.com/ModelTC/LightX2V/tree/main/examples/realtimewam)
- Tags: RealtimeWAM-one-step, teacher-anchored-consistency-distillation, cross-expert-wavefront-pipelining, MoT, inference-acceleration
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

MoT型WAMの行動expertを、局所consistency lossにteacherの多段rollout終端を加えるTACDで1stepへ蒸留する。動画KVをblock単位で共有するCEWPでexpert間待機を減らし、Fast-WAM/Faster-WAMの成功率と推論時間を比較した。

**主な貢献**

teacher終端の固定基準とblock-wise並列実行を組み合わせるpost-training高速化。著者H100測定で12.2/16.1 ms、native比24.55/13.56倍。CUDA Graph・kernel最適化込みで、VAEを含みtext encodingは除外。実機foldingは定性的例。

**確認記録**

- Checked: 2026-10-08 · Review: needs-review
- 書誌・初稿: https://arxiv.org/abs/2610.06617 。HTML §§4–5、Appendix E/F.5–F.6を精読: https://arxiv.org/html/2610.06617v1 。公式READMEにinference/evaluation codeとcheckpoint提供、training code未公開を確認。実装Apache-2.0: https://github.com/ModelTC/LightX2V/blob/main/LICENSE 。checkpoint先 https://huggingface.co/lightx2v/RealtimeWAM はread toolで取得できず、実ファイル・重み条件を独立確認できないためweights unknown。具体的追跡: HF files/model cardを確認しlicense/重みの提供範囲を更新。MoTの独立したvideo KV前提、H100中心のkernel、他GPUのgain差。2610.10079とは著者・ID・手法が異なるので別論文として保持。PDFは未取得、URL欄は未検証のため空欄。

### PointWAM: 3D World Action Modeling for Dexterous Robotic Manipulation

- ID: `WAM-0074`
- Published: 2026-10-02
- Authors: Chunghyun Park; Beomjun Kim; Seungcheol Park; Heeseung Kwon; Yashu Shukla; Seunghoon Sim; Jinwoo Shin; Minsu Cho
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.02840) · [Project](https://chrockey.github.io/PointWAM/)
- Tags: 3d-point-trajectory, dexterous-manipulation, human-video-pretraining, retargeting, scene-hand-factorization
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

場面と手を同じ時空間座標系の3D点軌跡として分離・共同予測し、予測した手の運動をロボット動作へretargetするWAM。物体やkeypointを課題ごとに指定せず、人とロボットに共通する軌跡表現を通じて人動画から事前学習できる。

**主な貢献**

人動画1.15Mepisodeの事前学習でDexJoCo平均成功率を12.1%から69.0%へ改善。場面軌跡の教師信号は手のみの予測より10.9ポイントを追加し、10課題で最強比較方策を11.7ポイント上回る。精密把持simulationとOpenArm実機2課題も評価。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- identity照合一致なし。v1初稿2026-10-02 05:31:01 UTC: https://arxiv.org/abs/2610.02840 、改訂なし。HTML §3/4/5選読: https://arxiv.org/html/2610.02840v1 、公式projectのmethodも照合。DexJoCoは元11課題のうちデモ再生42/100失敗のunlock iPadを除外し10課題、各3seed×50episode。実機2課題各24試行、OOD物体は一部PnP試行。点間隔以下の文字やdepthに映らない透明物体を捉えにくい。公式 https://chrockey.github.io/PointWAM/ はCode soon、code unavailable。公開重み・実装license未確認unknown。PDFファイル未保存。

### XGenAct: Geometry-Enhanced World Action Models through Cross-Task Generation

- ID: `WAM-0073`
- Published: 2026-10-02
- Authors: Tingting Du; Ziyao Wang; Guoheng Sun; Ang Li
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.03516)
- Tags: geometry, video-diffusion, depth, surface-normal, functional-segmentation, deterministic-codec
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

RGB、ロボット行動、metric depth、surface normal、機能役割segmentationを決定的codecでRGB動画へ変換し、同じ凍結VAE・動画diffusion Transformer・出力head・目的関数を共有するWAM。学習時に知覚空間と条件付けplanを変え、未来予測と行動をcross-taskに学ぶ。

**主な貢献**

保持したRLBench5課題の閉loop比較で52%成功（最強比較方策26%）を報告。構造化知覚の学習がRGBのみより制御を改善し、生成RGBを後処理する凍結expertと比べてdepth・segmentationの直接生成精度を高めた。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- identity照合一致なし。v1初稿2026-10-02 16:10:53 UTC: https://arxiv.org/abs/2610.03516 、改訂なし。HTML §3/4/5選読: https://arxiv.org/html/2610.03516v1 。外部比較は5課題各20試行、MolmoActはzero-shotで他手法とは学習条件が異なる。学習源はRLBench/ManiSkill3、検証はRLBench simulation。知覚menuはtask依存で追加modalityが単調に改善しない。将来知覚評価は各生成動作が達したsimulator状態を基準とし、動作乖離による除外規則あり。abs/HTML/手法名code検索で公式実装・重み・project・実装license未確認unknown。PDFファイル未保存。

### ActiveWAM: Evidence-Aware Active Vision for World-Action Models

- ID: `WAM-0066`
- Published: 2026-10-01
- Authors: Renjun Wu; Luzhou Ge; Xuesong Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.01698) · [Project](https://icr-lab.github.io/ActiveWAM/)
- Tags: ActiveWAM, active-vision, pan-tilt, bimanual, training-time-inversion, view-aware-history
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unspecified

**概要（日本語）**

有限履歴の手掛かりを保持する学習と、新しい視点を得る頭部・双腕制御を統合する。動画priorの履歴inversionは訓練だけに使い、実行時は生の観測履歴から行動を生成する。

**主な貢献**

RoboTwin-AVの50課題で観測と操作を共同評価し、複合分布変化で53.3%成功を報告。実機の3料理課題・各20試行は全段階成功50.0%で、第一段階66.7%と区別する。段階切替は事前指定で、連続料理全体の自律性を保証しない。

**確認記録**

- Checked: 2026-10-04 · Review: verified
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2610.01698v1 の3節・4.1/4.2/4.4/4.5節を確認。操作失敗・早期終了・視野外・hardwareの失敗分類は因果分析ではない。公式 https://github.com/Soraruholic/Active-WAM はREADME/assetsのみ、訓練・評価コードとcheckpointsはTODO、ライセンスは初回releaseで指定予定。公開 https://github.com/Soraruholic/RoboTwin-AV の収集・評価実装をActiveWAM方策公開と混同しない。PDF未取得。

### SkeleWAM: Skeleton World-Action Modeling for Efficient Robotic Manipulation

- ID: `WAM-0065`
- Published: 2026-10-01
- Authors: Juyi Sheng; Hua Wang; Mengyuan Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.02120) · [Project](https://skelewam-project.github.io/)
- Tags: SkeleWAM, sparse-3D-skeleton, RGB-D, auxiliary-future-prediction, medoid-action-consensus
- Model size: 57.1M observation-based; 51.4M privileged sim-state variant
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

RGB-Dと固有感覚から関節・物体中心・接触点の疎な3D骨格を構成し、行動と未来骨格を共同学習する。推論時は未来分岐を省き、MACで複数行動候補の代表軌道を選ぶ。

**主な貢献**

観測入力のLIBERO-Plusで85.9%成功、57.1M規模を報告。特権sim-state版を区別し、配置変化では66.6%に留まる。実機ARX R5の5課題・各20試行では平均89%で、任意の配置への保証ではない。

**確認記録**

- Checked: 2026-10-04 · Review: verified
- arXiv v1初稿日・著者、HTML https://arxiv.org/html/2610.02120v1 の3節・4節を確認。公式projectはデモと結果を掲載するが、研究実装・重み・実装ライセンスの提供先は未確認。論文ライセンスを実装へ転用しない。PDF未取得。

### Completion Aware Guidance for World Action Models

- ID: `WAM-0058`
- Published: 2026-10-01
- Authors: Seungyeon Kim; Junhoo Lee; Baekseung Kim; Minkyu Kim; Nojun Kwak
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.01559)
- Tags: completion-guidance, training-free, cross-attention, short-horizon, sampling
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

短い映像・行動チャンクが把持解除などの完了遷移を先送りする失敗を分析し、関連する指示トークンの条件づけをサンプリング中に強めるCompletion Aware Guidanceを提案する。

**主な貢献**

クロスアテンションから得たトークン関連度でキー・値へ有界な介入を行う追加学習不要の方法。Fast-WAMの非飽和9課題で平均成功64.4%から70.0%、DreamZeroの3シミュレーション課題で69%から75%を報告する。

**確認記録**

- Checked: 2026-10-02 · Review: verified
- arXiv v1初稿・著者・arXiv DOI、HTML https://arxiv.org/html/2610.01559v1 の3–4節と限界を確認。RoboTwinは成功率90%未満の選択9課題であり全ベンチマーク平均ではない。ワークショップ名は本文記載のみなのでvenue=arXiv。公式実装・重み・実装ライセンスは本文リンクとタイトル検索で未確認。論文CC BYはコード公開の証拠ではない。PDF未取得。

### CtrlWAM: Controllable World Action Models with Aligned Intent and Foresight

- ID: `WAM-0057`
- Published: 2026-10-01
- Authors: Chensheng Peng; Wenhao Ding; Ran Tian; Zewei Zhou; Jef Packer; Maximilian Igl; Peter Karkus; Yan Wang; Masayoshi Tomizuka; Boris Ivanovic; Marco Pavone; Yuxiao Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.00859) · [Project](https://ctrl-wam.github.io/)
- Tags: joint-video-action, aligned-noising, counterfactual-control, multi-agent, driving, bimanual
- Model size: Cosmos 3-Nano 16B backbone
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

摂動を加えた行動をシミュレータで実行し、その結果の映像と組にして世界行動モデルを学習する。映像と行動のノイズ時刻をずらし、周辺エージェントの将来を予測または指定できる入力へ拡張する。

**主な貢献**

行動意図と予測映像の物理的な対応を学習中から揃える方法を提示。運転の軌跡整合性とRoboTwin由来1000エピソードの映像品質・制御可能性を評価し、生成映像の改善を実機閉ループ成功率と混同しない。

**確認記録**

- Checked: 2026-10-02 · Review: verified
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2610.00859v1 の3節・4.1–4.4節・付録Dを確認。公式projectのCode (under review)は https://github.com/anonymous/ctrlwam にリンクするが確認時404。実装公開・専用重み・実装ライセンスは未確認なのでunknown、code\_urlは空欄。multi-agentは場面内の行動ストリームでありLLM Agentとの結合と推測しない。PDF未取得。

### Magic-W0: A Structured World-Action Foundation Model for Physical Intelligence

- ID: `WAM-0070`
- Published: 2026-09-30 · Updated: 2026-10-03
- Authors: Xuhua Chen; Zhenhan Yin; Yuan Zhang; Lingfeng Zhang; He Zheng; Tong Mu; Shun Zuo; Dian Zhou; Di Wu; Xuan Zhou; Shaojie Wan; Rongtian Shen; Qiulong Xu; Yiduo Li; Yinglong Wang; Yanqian Wang; Kun Wang; Tao Zhang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.39870) · [Code](https://github.com/MagiclabRobotics/Magic-W0) · [Project](https://embodied.magiclab.top/works/wam/magic-w0/index.html)
- Tags: 3d-geometry, structured-transition, cross-embodiment, flow-matching, future-semantics
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unavailable / open-source

**概要（日本語）**

現在の3D形状、行動が生む3D運動、将来のタスク意味をStructured World Transitionとして表現する基盤WAM。世界表現と連続行動の専門ストリームを複数層の共同attentionで双方向に結合し、人の一人称動画・UMI・実機・simulationを横断して事前学習する。

**主な貢献**

構造化された世界状態遷移と制御を共同学習し、行動置換・接続maskで予測が行動条件に依存することを調べた。v2本文ではRoboDojo-Sim平均Score 36.75/SR 30.36%、LIBERO 99.1%。5実機課題各100試行で94.6%（比較π0.5は91.8%）。

**確認記録**

- Checked: 2026-10-08 · Review: needs-review
- canonical arXiv照合で既存WAM-0070を確認しID/初稿日を維持。https://arxiv.org/abs/2609.39870 のv1は2026-09-30 14:49:55 UTC、v2は2026-10-03 14:49:17 UTC、追加改訂なし。既存のv2 HTML https://arxiv.org/html/2609.39870v2 §3/5.2/6/7選読結果とTable 1のRoboDojo Score 36.75/SR 30.36%を維持。42課題・公式完走軌跡の集計でScoreとSRは別指標。abs要旨の27.10との差が残るためneeds-review、次回は改訂で整合するか確認。2026-10-08確認の同日付commit https://github.com/MagiclabRobotics/Magic-W0/commit/870051074695b5d22736223b01dda1d2e6607c5a のREADME、src/magic\_w0/modeling.py、configs/resources.json、docs/robodojo.mdを確認し、実装を伴うinference runtimeとRoboDojo adapterの公開をcode availableへ更新。READMEの更新欄はOct5だが確認したcommit日時はOct8、commit日時を初回公開日時とは同一視しない。学習/finetuning recipesは後日提供で、完全な学習再現releaseではない。同commitのLICENSEで独自実装MIT、NOTICEでrotation helperのApache-2.0と外部依存の別条件を確認しopen\_source=true。公式重みリンクは https://huggingface.co/XuhuaX/Magic-W0 にredirectしmodel cardはweights not yet available、FilesはREADME/.gitattributesのみ、weights unavailableを維持。HubのMIT表示はcheckpoint公開の証拠にしない。ローカル互換policy checkpointが必要なため公開codeだけで論文性能を再現できるとはしない。巧緻手/触力覚と追加演算の既存限界を保持。PDF/重み未取得。

### One from Infinity: Actualizing Futures from Pretrained World Models into Robot Actions

- ID: `WAM-0060`
- Published: 2026-09-29 · Updated: 2026-12-25
- Authors: Bang Du; Yichen Xie; Shuqi Zhao; Yuxin Chen; Menglin Wu; Masayoshi Tomizuka
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.36413) · [Code](https://github.com/7mare/RoboActualizer) · [Project](https://zhao-sq.github.io/RoboActualizer/)
- Tags: RoboActualizer, frozen-V-JEPA, latent-action-MoT, flow-matching, cached-features
- Model size: 60M trainable actualizer; frozen V-JEPA 2.1 300M encoder
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

凍結V-JEPA 2.1の動画表現を利用し、二つの軽量DiTが指示に沿った将来潜在と行動チャンクを共同予測するRoboActualizer。キャッシュ済み特徴でヘッドを学習し、展開時はエンコーダを一回だけ実行する。

**主な貢献**

60M学習パラメータの方策でLIBERO・LIBERO-Plus、選択RoboTwin課題と二実機の五課題を評価。表現事前学習の費用は別で、論文の比較は全RoboTwin課題を含まず、単なる画像表現と動画予測表現のアブレーションも行う。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv v1/v2の日付を区別。HTML https://arxiv.org/html/2609.36413v2 の3節、4.1–4.2節、4.5.2–4.5.3節と5節を確認。本文には採択後のcode release予定が残るが、公式project経由の現在のrepoにはsrcと学習/評価実装がある。root MITを確認: https://github.com/7mare/RoboActualizer/blob/main/LICENSE 。第三者コードは元条項。専用重みを https://huggingface.co/db12312607/RoboActualizer のmodel card、MIT表示、libero\_dits/step\_173580.ptのファイル一覧で独立確認。公開repoの拡張評価設定を論文の評価範囲に混ぜない。PDF未取得。 2026-12-29再確認: v5要旨でRoboActualizerのactualization概念を明示、60Mは学習部分、単GPU peak32GB、39msと報告。実行時間の測定条件・本文差分は未再検証。

### Efficient World Action Model Inference with Adaptive Intermediate States

- ID: `WAM-0063`
- Published: 2026-09-28
- Authors: Zhinnan Liu; Haozhi Han; Ruge Zhang; Teng Ma; Tao Ma; Zheng Liu; Yifeng Chen; Yunquan Zhang; Ting Cao; Yunxin Liu; Kun Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.34608)
- Tags: WAMachine, supporting-inference, state-reuse, trajectory-remapping, observation-rebinding, residual-rescaling
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

再計画、拡散ステップ、Transformer層の三段階でWAM推論状態を保持・補正する学習不要のWAMachine。予測観測で先行計算し、実観測との整合性検査が失敗すると再初期化や全層計算へ戻る。

**主な貢献**

三WAMの同一checkpointでシミュレーションを比較し、観測から行動準備までの遅延を1.47–3.05倍高速化。GPU計算時間と制御ループに見える遅延を別々に測り、大標本での成功率低下も併記する。

**確認記録**

- Checked: 2026-10-03 · Review: verified
- arXiv v1初稿・著者・arXiv DOIを確認。HTML https://arxiv.org/html/2609.34608v1 の3節の状態再利用、4.1–4.3節の設定/表、5節/倫理声明の該当箇所を確認。時間比較は各モデル固定200episode、成功率はCosmos Policy/Fast-WAM-IDM各6000 LIBERO、Motus 2000 RoboTwin試行。A100 80GB使用、MotusのWAMachineは追加rendering GPUを使う。全てsimulationで実機安全検証は別。新規方策ではなくWAM推論の支援研究。専用実装・重み・実装ライセンスは本文リンクと題名検索で未確認。PDF未取得。

### InternW0-Δ: A World Action Model Bridging Predictive Dynamics and Actions with 20K+ Hours of Open Data

- ID: `WAM-0062`
- Published: 2026-09-25
- Authors: Xingyu Miao; Zizun Li; Baole Fang; Kaiwen Song; Tenghui Wang; et al.
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.31394) · [Project](https://internrobotics.github.io/InternW0-Delta/)
- Tags: world-action-MoT, Causal-Imprint, 4D-distillation, sparse-memory, heterogeneous-pretraining
- Model size: Wan2.2-TI2V-5B video backbone; total parameters unknown
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

動画専門家と行動専門家を有向注意で結び、凍結VLMの場面意味と4D教師の幾何・運動情報を学習へ取り込むWAM。Causal Imprintは将来映像を訓練時の教師として使い、推論時の未来映像ロールアウトを省く。

**主な貢献**

ロボット・UMI・人の一人称データを共通状態行動形式へ揃えた20K時間超の事前学習を報告。複数シミュレーションと四実機で評価し、事前学習あり/なしの実機比較は二課題各20試行で行う。

**確認記録**

- Checked: 2026-10-03 · Review: verified
- arXiv v1初稿・著者・arXiv DOIを確認。著者48名のうち先頭5名＋et al.を明示。HTML https://arxiv.org/html/2609.31394v1 の3.1/3.3–3.6節、7.3節、8節の限界と公式projectを確認。Source codeとModel checkpointsはForthcomingと明記され、確認時unavailable、実装ライセンスunknown。将来のopen source予定をopen\_source=trueやデータの現公開証拠と扱わない。Agent支援は限定的な補正実験であり汎用Agent統合の保証ではない。PDF未取得。

### I Act Therefore I Am: When Is JEPA's Action-Conditioning Enough to Learn Causal Mechanisms?

- ID: `WAM-0011`
- Published: 2026-09-25 · Updated: 2026-09-25
- Authors: Yuhang Liu; Zhuo Huang; Javen Qinfeng Shi
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2609.31161v1) · [PDF](https://arxiv.org/pdf/2609.31161v1)
- Tags: Theory, Causal Representation, Action Conditioning, A-JEPA
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動条件を加えたJEPAが、単に未来を当てるだけでなく潜在的な因果状態を回復できる条件を調べる研究。介入の多様さが因果機構の学習にどう効くかを検証する。

**主な貢献**

遷移尤度と状態情報を保つエントロピー目的から識別条件を導き、行動で変調するガウス加法ノイズモデルとしてA-JEPAを具体化する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### An Action Is Worth One Patch: Unified World-Action Modeling with PatchWAM

- ID: `WAM-0064`
- Published: 2026-09-22
- Authors: Tianheng Wang; Zhou Xie; Heng Jia; Jianhua Xu; Tong Zhang; Kaicheng Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.25961)
- Tags: PatchWAM, Action-as-Patch, shared-transformer, joint-denoising, parameter-free-codec
- Model size: FLUX.2 klein 4B Base backbone; total parameters unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動成分を繰返し・ゼロ埋めで画像パッチと同次元へ変換する固定codecを用い、未来画像と行動を一つのTransformerで共同denoiseするPatchWAM。専用行動専門家や学習可能な行動codecを追加しない。

**主な貢献**

データと最適化を揃えた間引きRoboTwin学習で二専門家構成との比較を実施。追加データを使う別条件でRoboTwin平均96.12%、LIBERO-Plus91.8%を報告し、条件差・独立seed不足・実機未評価を明示する。

**確認記録**

- Checked: 2026-10-03 · Review: verified
- arXiv v1初稿・著者・arXiv DOIを確認。HTML https://arxiv.org/html/2609.25961v1 の3.1–3.2節、4.2節と6–7節を確認。20step推論の時間は二専門家対照の1.87倍、評価用10stepは未計時。未来予測が行動選択を改善する因果機序や全ての専用head不要は未実証。主結果のデータ増強とmatched comparisonを混ぜない。専用実装・重み・実装ライセンスは本文リンク/題名検索で未確認、基礎FLUXやImageWAMの提供状態を転用しない。PDF未取得。

### Reconstructing Is Not Acting: Action-Centric Latent Dynamics Modeling

- ID: `WAM-0325`
- Published: 2026-09-14
- Authors: Dingjie Fu; Dianxing Shi; Yangyang Xu; Jun Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.15189) · [PDF](https://arxiv.org/pdf/2609.15189) · [Code](https://github.com/DingjieFu/ACT-LAM)
- Tags: ACT-LAM, latent-action, inverse-dynamics, forward-dynamics, visual-planning, VP2
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

連続する画像から潜在行動を抽出する逆動力学モデルと、それを使って将来の状態を予測する順動力学モデルを設計。映像をうまく再構成できるかと、予測に行動情報が使われるかを別々に評価した。

**主な貢献**

行動クエリによる抽出と行動トークンによる予測を組み合わせ、逆モデル固定下で潜在行動列を定数に置換して予測の依存度を測る。下流適応後のVP²シミュレーション6課題で、シミュレータ基準の正規化集約値はDiLA 41.44対49.04（4シード）。6課題中1課題は低下。

**確認記録**

- Checked: 2026-12-20 · Review: verified
- arXiv v1の書誌、§3–4・表5・付録B.8を確認。定数置換は潜在変数への依存度を測るが、物理動作と外乱の識別を単独では証明しない。公式GitHubの12/20公開コミット4e8be93に学習・評価実装を確認。リポジトリの実装ライセンスはApache-2.0。学習済み重みの公開確認・コード実行・実機評価は行っていない。

### Dueling World Models: Advantage-Style Action Channels for Common-Mode Distractor Rejection

- ID: `WAM-0326`
- Published: 2026-08-07
- Authors: Jiazhuo Li; Yiming Fei; Zhiruo Zhou; Heikichi Hayashi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2608.06706) · [PDF](https://arxiv.org/pdf/2608.06706)
- Tags: supporting-foundation, latent-dynamics, action-mean-centering, common-mode-distractors, simulation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同じ状態から複数の行動を取った場合の潜在状態変化を予測し、各予測から行動候補全体の平均を引く。どの行動にも共通する加法成分を除き、行動を変えると何が変わるかを調べる世界モデルの基礎研究。

**主な貢献**

学習済みの順動力学モデルにも予測出力の中心化だけを適用できる。合成データ・FourRooms・模擬連続制御・Atariで表現を評価したが、行動に連動する外乱は分離できない。制御上の改善の報告は格子世界の分解方式に限られ、中心化単独の効果ではない。

**確認記録**

- Checked: 2026-12-20 · Review: verified
- arXiv v1の書誌・§3–5を確認。相殺の条件は状態を固定した候補行動間で共有される加法成分。学習済み予測器に存在しない行動情報を復元できるという保証ではない。実ロボットでの実証や公式実装・重み・実装ライセンスは確認できず。

### On the Identifiability of Controlled World Models

- ID: `WAM-0010`
- Published: 2026-07-24 · Updated: 2026-07-27
- Authors: Xiangteng Zhang; Yang Guan; Bo Zhang; Hongyang Li; Ya-Qin Zhang; Shengbo Eben Li
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2607.22430v2) · [PDF](https://arxiv.org/pdf/2607.22430v2)
- Tags: Theory, Identifiability, Action Conditioning, Counterfactual Prediction
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測から状態を識別する問題と、候補行動の効果を識別する問題を分けた理論研究。行動条件付きJEPAが反実仮想の予測に使えるためのデータ条件を明らかにする。

**主な貢献**

表現側のスペクトル分離と、状態を条件にした行動の非退化な変動を組み合わせた識別条件および誤差限界を示す。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### WSA₁: a 3D-Centric World-Spatial-Action Model for Generalizable Robot Control

- ID: `WAM-0127`
- Published: 2026-07-04 · Updated: 2026-10-13
- Authors: Jiahao Jiang; Jianing Zhang; Xuanhan Wang; Duo Peng; Ruidong Chen; Zhenhan Yin; Sen Wang; Zhaoshu Yu; Pengpeng Zeng; Xiaofeng Cao; Jingkuan Song; Heng Tao Shen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2607.03941) · [PDF](https://arxiv.org/pdf/2607.03941) · [Code](https://github.com/zaleni/WSA)
- Tags: WSA1, 3D-world-model, bidirectional-dynamics, mixture-of-transformers
- Model size: 3B / 6B (paper-reported)
- Open-source: unknown
- Code / weights / license: available / available / unknown

**概要（日本語）**

行動条件付き3D潜在状態予測、3Dに接地した将来視覚表現、3D逆動力学による行動生成を共同学習するWorld-Spatial-Actionモデル。実機1,000時間を含む計6,000時間のデモで事前学習し、シミュレーション・実機・未学習機体への転移を評価した。

**主な貢献**

共有3D表現と双方向attentionを介し、行動が世界を変える順動力学と、目標世界から行動を得る逆動力学を3専門器のMoTで統合する。

**確認記録**

- Checked: 2026-10-17 · Review: needs-review
- arXiv v2の書誌・履歴、本文 https://arxiv.org/html/2607.03941v2 3.2–3.4、4.1–4.2を選択確認。初稿2026-07-04、改訂2026-10-13。本文前にcanonical arXivと正規化/近似題名を既存347件と照合し一致なし、version/DOI aliasも同一性なしを再確認。公式repoにsrc/lerobot・launch・evaluationを確認。GitHub APIでcode HEAD 32211e42399bddb48382585639f79ea749f253f2、license APIは404。公式重み https://huggingface.co/zaleni/WSA-Base/tree/8760ce6703076a6ec8f0bdeda808e6fb9797804c のmodel.safetensorsは6,608,313,224 bytes、LFS hash付き実file metadataを確認。モデルcardのlicense欄なし、実装/重みの明示ライセンス未確認で論文CC BY-NC-NDとは区別。needs-review: 許諾範囲とrepo BibTeXの著者相違を再確認、著者はarXiv一覧を採用。重みdownloadや実行再現は未実施。

### V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning

- ID: `WAM-0033`
- Published: 2025-06-11 · Updated: 2025-06-11
- Authors: Mido Assran; Adrien Bardes; David Fan; Quentin Garrido; Russell Howes; Mojtaba Komeili; Matthew Muckley; Ammar Rizvi; Claire Roberts; Koustuv Sinha; Artem Zholus; Sergio Arnaud; Abha Gejji; Ada Martin; Francois Robert Hogan; Daniel Dugas; Piotr Bojanowski; Vasil Khalidov; Patrick Labatut; Francisco Massa; Marc Szafraniec; Kapil Krishnakumar; Yong Li; Xiaodong Ma; Sarath Chandar; Franziska Meier; Yann LeCun; Michael Rabbat; Nicolas Ballas
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2506.09985v1) · [PDF](https://arxiv.org/pdf/2506.09985v1) · [Code](https://github.com/facebookresearch/vjepa2) · [Project](https://ai.meta.com/research/vjepa/)
- Tags: JEPA, Video Pretraining, Action Conditioning, Robot Planning, V-JEPA 2
- Model size: 300M–1B video encoder family
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

大規模な観察動画から学んだV-JEPA 2を、少量のロボット軌跡で行動条件付き世界モデルへ拡張する研究。画像目標の計画により、新しい実機環境での操作を検証する。

**主な貢献**

行動なしの動画JEPA事前学習の後にV-JEPA 2-ACを学習し、潜在空間で候補行動を予測・比較する二段階構成を取る。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: MIT with Apache-2.0 components; source: https://github.com/facebookresearch/vjepa2. arXiv splits Mojtaba Komeili into two author records; corrected to the single name verified in the official V-JEPA 2 repository README.

### Learning Action-based Representations Using Invariance

- ID: `WAM-0017`
- Published: 2024-03-25 · Updated: 2024-06-24
- Authors: Max Rudolph; Caleb Chuck; Kevin Black; Misha Lvovsky; Scott Niekum; Amy Zhang
- Venue: Reinforcement Learning Conference 2024
- Links: [Paper](https://arxiv.org/abs/2403.16369v3) · [PDF](https://arxiv.org/pdf/2403.16369v3)
- Tags: Action Bisimulation, Reward-free, Controllability, Long Horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

報酬を使わず、複数段先の行動に関係する状態差を表現へ残す研究。直前だけでなく、遠くの壁など後で制御へ影響する情報を捉えることを狙う。

**主な貢献**

単一ステップの逆動力学に再帰的な不変性制約を加えたaction-bisimulationにより、長期の制御可能性を距離として学ぶ。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### Mastering Atari with Discrete World Models

- ID: `WAM-0105`
- Published: 2020-10-05 · Updated: 2022-02-12
- Authors: Danijar Hafner; Timothy Lillicrap; Mohammad Norouzi; Jimmy Ba
- Venue: ICLR 2021
- Links: [Paper](https://arxiv.org/abs/2010.02193) · [PDF](https://arxiv.org/pdf/2010.02193) · [Code](https://github.com/danijar/dreamerv2) · [Project](https://danijar.com/project/dreamerv2/)
- Tags: DreamerV2, supporting-foundation, categorical-latents, KL-balancing, RSSM, latent-imagination, Atari, simulated-humanoid
- Model size: 20M world model (actor/critic excluded)
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

Dreamerの世界モデルを離散潜在状態とKL balancingで改良し、想像内でactor-criticを訓練するDreamerV2。55のAtariゲームの単一タスク学習で性能を評価し、画像入力のシミュレーションhumanoid制御にも適用した。

**主な貢献**

離散RSSMとKL balancingの効果を分解し、別訓練の世界モデル内で学習する方策をsticky-action Atariへ拡張。人間基準の集約scoreと世界記録基準の集約を区別する。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- arXiv v1 2020-10-05/v4 2022-02-12、ICLR2021出版原稿を確認: https://openreview.net/pdf?id=0oabwyZbOu 。v4 HTML §§2–3/Discussionの関連部分を選読: https://arxiv.org/html/2010.02193v4 。Atari55ゲームは各ゲーム別agent、sticky actions・action repeat4・200M環境steps（repeat4で50M agent inputs、200Mの独立control decisionではない）。Table1 gamer-normalized median2.15で、全ゲームで人間超えという意味ではない。20Mは世界モデルのみ。実機ロボット評価ではない。公式project→公開TF2実装、MIT全文 https://github.com/danijar/dreamerv2/blob/main/LICENSE を確認。repoのscores JSONは学習曲線で重みではない。checkpoint公開を確認できずweights unknown、ダウンロード/実行なし。

### Dream to Control: Learning Behaviors by Latent Imagination

- ID: `WAM-0104`
- Published: 2019-12-03 · Updated: 2020-03-17
- Authors: Danijar Hafner; Timothy Lillicrap; Jimmy Ba; Mohammad Norouzi
- Venue: ICLR 2020 (author/project-reported)
- Links: [Paper](https://arxiv.org/abs/1912.01603) · [PDF](https://arxiv.org/pdf/1912.01603) · [Code](https://github.com/danijar/dreamer) · [Project](https://danijar.com/project/dreamer/)
- Tags: Dreamer, supporting-foundation, RSSM, latent-imagination, actor-critic, analytic-gradients, visual-control
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

経験から学ぶ潜在動力学モデル内でactorとvalueを訓練し、想像軌跡の価値勾配を行動生成へ逆伝播するDreamer。画像入力のDeepMind Control Suite 20タスクで、長期報酬を考慮した方策学習とデータ効率を検証した。

**主な貢献**

潜在想像の短いrolloutをvalue推定で長期報酬へ接続し、微分可能な世界モデルを通したactor-critic学習を実現。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- arXiv v1 2019-12-03/v3 2020-03-17を確認。v3 HTML §§2–4/6–7を選読: https://arxiv.org/html/1912.01603v3 。20シミュレーション制御タスク、固定action-repeat 2での結果で実機評価ではない。5M環境steps後の平均score 823とD4PGの100M steps後786は訓練予算が異なる比較。公式projectはICLR2020 oralと記載、出版者proceedingsは別途未確認。著者がprojectからリンクする簡略TF2実装とMIT全文を確認: https://github.com/danijar/dreamer/blob/master/LICENSE 。READMEは元のTF1実装を別リンクするため、論文実験とTF2再実装の厳密な同一性は保証しない。公開重みは選択したproject/READMEで確認できずunknown。

### Being-M0.7: A Latent World-Action Model for Humanoid Robots

- ID: `WAM-0108`
- Published: unknown / 未確認
- Authors: Junpeng Yue; Boyuan Li; Yuxuan Wang; Zepeng Wang; Yuhui Fu; Feiyang Xie; Yu Zhang; Jing Zhang; Xianqi Zhang; Weibo Li; Xiaofei Zheng; Yuming Fang; Jiangxing Wang; Zongqing Lu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.11283) · [Project](https://research.beingbeyond.com/being-m07)
- Tags: Being-M0.7, latent-world-action-model, humanoid, loco-manipulation, human-video-motion, future-conditioned-action-expert
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人間中心の動画のみ・動作のみ・動画と動作のペアを混合し、潜在視覚状態と全身動作の未来を学ぶ人型ロボット向けWAM。ロボット中間学習で予測事前分布を適応させ、凍結した未来表現と現在画像・自己受容情報をgate付きcross-attentionで接続するaction expertを後学習する。

**主な貢献**

対応のない人間動画・動作も利用できるvisual-motion priorと、未来文脈を使う全身command生成を接続。SIMPLEの6課題×3難度・計180試行では128/180で比較対象中最高の合計成功率。Unitree G1の3実機課題・計15試行では13/15でGR00T-N1.6と同率であり、一般的な優越性は主張しない。

**確認記録**

- Checked: 2026-10-10 · Review: needs-review
- arXiv v1は2026-10-08。公式projectは2026-07-14表記で同名Technical Reportと10名の著者を掲載し、arXivは14名・中間学習を明示。初稿同一性と最初の公開日を確定できずpublishedは空欄。https://arxiv.org/html/2610.11283v1 の§3、§4 Tables1–3、Appendix7.1–7.2を選択確認。10,000時間超はfilter前のraw corpus。code・weights・実装licenseは未確認。PDF未取得。
