<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# VLA · Vision–Language–Action / action-system1

[← vla](README.md) · [CSV master](../papers.csv)

91 records · Published date 降順（同日 ID 降順）

### Serving {\\pi}0.5 on One Intel Arc Pro B70: Accuracy, Latency and Moving Scenes

- ID: `VLA-0449`
- Published: 2026-12-31
- Authors: Marcin Spoczynski; Selvakumar Panneer; Alexander Heinecke
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50598) · [PDF](https://arxiv.org/pdf/2612.50598) · [Code](https://github.com/codestrongestx/vla-lag-bench)
- Tags: edge, Intel-GPU, quantization, action-normalization, latency
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

π0.5のIntel Arc Pro B70実行をSYCL最適化と混合量子化で比較し、動的sceneでは公開GGUFの行動正規化統計の違いを調べる。

**主な貢献**

10 denoiseのbatch1合成request p50 BF16 52.8ms、hybrid24.0ms。LIBERO2000で98.1%。動的試験480対の統計補正+15pt。異なるGPU測定protocol、電力はrated power proxy。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 関連公式評価実装vla-lag-benchのCC BY-NC 4.0（LICENSE）。本文記載の変換済み重み・全B70 serving設定の公開実体は未確認、外部モデルは別ライセンス。 HTML表I/III/V/VI。B70合成requestと別stack RTX5090参考値のprotocol差あり。電力proxyで実電力量測定ではない。公開GGUF正規化範囲幅は訓練時の0.46–0.84倍。 独立追試なし。

### A Budget-Adaptive Deployment Framework for On-Device Vision-Language-Action Models with Mixed Precision

- ID: `VLA-0445`
- Published: 2026-12-31
- Authors: Seongjin Yun; Seungtae Hong; Jeong-Si Kim
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49644) · [PDF](https://arxiv.org/pdf/2612.49644)
- Tags: edge, mixed-precision, quantization, Jetson
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動誤差への層ごとの一次寄与に基づいてbitを配分し、メモリ予算変化にも一定レイテンシで対応する実行系を組む。

**主な貢献**

LIBERO-Plusで3モデル平均3bit時の成功低下4ポイントと報告。固定module単位配分のモデル間差とJetson AGX Orinの実行時間を評価。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### Ora: Real-Time, Long-Context Robot Intelligence

- ID: `VLA-0443`
- Published: 2026-12-30
- Authors: Haoru Xue; Tonghe Zhang; Douglas Chen; Wenli Xiao; Chaoyi Pan; Ziqi Pang; Toru Lin; Sumedh Sontakke; Max Fu; Ken Goldberg; Pieter Abbeel; Rocky Duan; Peter Chen; Max Simchowitz; Shankar Sastry; Guanya Shi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49210) · [PDF](https://arxiv.org/pdf/2612.49210) · [Code](https://github.com/amazon-far/Ora) · [Project](https://ora-omni.github.io/)
- Tags: discrete-action, OMNI, long-context, real-time, RL
- Model size: 9B
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

Oraは推論言語と離散行動を同じ自己回帰系列に入れ、別の拡散行動expertを用いずに画像・動画・言語の履歴から動作を生成する。

**主な貢献**

5 FSQ tokenで30Hzの5step双腕chunkを符号化し、6Hzで推論/行動を切替。RoboCurve RoboDojo-RC Tier1実機53.5% score、32s、別指標のXDOF Ember-0はsubtask達成44.7%。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 著者公式projectページ確認。 公式実装 Apache-2.0（LICENSE）。HF https://huggingface.co/Amazon-FAR/Ora-BF16 のApache-2.0カードと公開model.safetensorsを確認。 独立追試なし。

### PiVLA: Physical-Interaction-aware Vision-Language-Action Policy for Force-Sensitive Manipulation

- ID: `VLA-0442`
- Published: 2026-12-30
- Authors: Hongyu Lan; Chengxiao Dong; Alessio Caporali; Lei Zhang; Xingbang Tang; Qian Chen; Lisha Huang; Fabio Tosi; Stefano Mattoccia; Jianwei Zhang; Gianluca Palli; Claudio Melchiorri; Matteo Poggi; Ziren Gong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49205) · [PDF](https://arxiv.org/pdf/2612.49205) · [Project](https://pivla-robot.github.io/)
- Tags: force, contact, safe-grasp, flow-matching
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚・言語・接触を合わせた物理相互作用tokenを安全な接触分布で教師付けし、flow matching行動生成を直接条件付けする。

**主な貢献**

外観が同じで安全把持力が異なる箱と6品種の傷みやすい農作物を実機評価。接触後に隠れた荷重を区別する。安全性の一般保証ではない。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 著者公式projectページ確認。 未確認の実装・重み・実装ライセンスはunknown。 著者の公式projectを確認。要旨は採択後のcode公開予定と記載、現時点で実体未確認。 独立追試なし。

### AnthroVLA: Towards Human-Like Whole-Body Intelligence

- ID: `VLA-0441`
- Published: 2026-12-30
- Authors: Xuchuan Chen; Zekun Qi; Yintianrun Zhang; Ruixi Yu; Dairu Liu; Luyang Niu; Yuxuan Wan; Weiheng Liu; Zekai Li; Chenghuai Lin; Yingsheng Zhang; Zhuo Cao; He Wang; Li Yi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49157) · [PDF](https://arxiv.org/pdf/2612.49157) · [Project](https://galaxygeneralrobotics.github.io/anthrovla/)
- Tags: AnthroVLA, whole-body, anchored-RTC, human-video
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

上位方策で手首・足首の姿勢を生成し、下位全身trackerが体全体を連続的に動かす。移動する身体座標系でchunkを接続する。

**主な貢献**

約5万時間一人称動画・4000時間超人体運動から各層を事前学習。Unitree G1四タスクで各ロボット200、人1000デモ、平均成功82.5%。A-RTCでは予測時の座標系を維持してchunk境界を平滑化。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。公式プロジェクトの到達確認。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Dobot Robotics: Lean Vision-Language Flow Matching for Whole-Body Humanoid Loco-Manipulation

- ID: `VLA-0435`
- Published: 2026-12-30
- Authors: Jingsheng Shi; Yakun Shi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47654) · [PDF](https://arxiv.org/pdf/2612.47654)
- Tags: Dobot-Robotics, humanoid, flow-matching, training-only-JEPA
- Model size: 4.84B total; 629.9M trainable
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

一般VLMを起点にHumanoidDojoのデモで頭部RGBから全身制御を学習し、追加のロボット事前学習なしで動作方策を構成する。

**主な貢献**

14層action DiTと訓練時Roll-JEPA・進行予測、chunk実行方式。Main-40の800試行で進行38.34%、完全成功23.25%（186/800）。実機ではなく公式シミュレーションプロトコル。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### DuoFrame: Steering Vision-Language-Action Models Towards Robust Spatial Grounding

- ID: `VLA-0428`
- Published: 2026-12-29
- Authors: Yanyan Zhang; Xinpeng Li; Wang Yang; Chaoda Song; Shouren Wang; Mohsen Hariri; Debargha Ganguly; Kai Ye; Vipin Chaudhary; Yu Yin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46521) · [PDF](https://arxiv.org/pdf/2612.46521)
- Tags: DuoFrame, spatial-grounding, frozen-VLA, action-fusion
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボット座標系の対象位置関係から大域移動方向を決める枝と、元画像を使う固定VLAの精密操作枝を行動レベルで融合する。

**主な貢献**

視点変化・遮蔽下の再学習不要な補正。複数simで最大42.24ポイント、実機で平均44.44ポイント元方策より高いと報告。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### Resume, Don't Restart: Replanning without Progress Regression in Action-Chunked Robot Policies

- ID: `VLA-0427`
- Published: 2026-12-29
- Authors: Weijue Bu; Jingfeng Zhang; Jilong Wang; Qiheng Lyu; Xingjun Ma
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46317) · [PDF](https://arxiv.org/pdf/2612.46317)
- Tags: ChunkResume, action-chunking, progress-regression, latency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測が指令状態に遅れると、新chunkが既に発行した軌道を再出力する現象を分析する。

**主な貢献**

前後chunkの時系列対応から現指令に合う位置を探索して再開。7双腕sim課題でACT・π0・π0.5を評価、実機π0.5でも再実行を低減。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 HTML https://arxiv.org/html/2612.46317 の関連評価・表または本文を確認。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### On Relational Contact Grounding for Visual Robotic Manipulation from Play

- ID: `VLA-0426`
- Published: 2026-12-29
- Authors: Adam T. Müller; Nicolaj C. Stache; Robby T. Tan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46151) · [PDF](https://arxiv.org/pdf/2612.46151)
- Tags: contact-grounding, play-data, waypoints, object-order
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

非構造化playからFKで3D接触位置を抽出し、画像からその位置を推定して生成軌跡の端点を拘束する。

**主な貢献**

OGBench Cubeで接触位置と順序を使い84〜88%（比較38〜40.7%）。Sceneの75.3〜84%はoracle位置・yaw・順序あり。接触拘束で単純モデルとの差が縮小。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### Where and When to Steer: Training-Free Dual-Space Guidance for Vision-Language-Action Policies

- ID: `VLA-0423`
- Published: 2026-12-29
- Authors: Tong Wang; Qiang Wang; Fangyi Jiang; Donghai Shi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45862) · [PDF](https://arxiv.org/pdf/2612.45862)
- Tags: counterfactual-guidance, language-grounding, training-free
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

指示の有無で初期denoising速度を比較し、言語感度が低ければ短い視覚・速度ガイダンス、そうでなければ速度のみを選ぶ。

**主な貢献**

LIBERO-CFの指示忠実成功率で全horizon CAGより11.6/10.0ポイント高く、VLM呼出23.4/29.0%削減。持上げ検出以降は元方策へ戻す。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### ACA: Adaptive Action Chunking for Efficient Vision-Language-Action Asynchronous Inference

- ID: `VLA-0419`
- Published: 2026-12-28
- Authors: Sifan Zhou; Ao Li; Hongbo Gao; Yicheng Tang; Yumeng Ji; Zefan Feng; Jianing Yang; Chenyang Ma; Hanbin Zhao; Zhi Tao; Fengyu Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.44403) · [PDF](https://arxiv.org/pdf/2612.44403)
- Tags: adaptive-chunking, asynchronous, latency, flow-matching
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

チャンクの後半をどこまで実行するかを一回のフロー復号途中の変化から決め、最近の推論遅延から次回開始時点を調整する。

**主な貢献**

リスク予算と非対称タイミング費用を組み合わせ、既存方策を再学習しない。実機でπ0.5比1.66倍end-to-end高速化と平均成功6ポイント増と報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### Real-Time Action Chunking for Relative-Action Robot Policies

- ID: `VLA-0418`
- Published: 2026-12-28
- Authors: Anlan Yu; Zaishu Chen; Shanshan Wang; Zhiqing Hong; Peili Song; Haotian Wang; Desheng Zhang; Tian He; Yi Ding; Daqing Zhang
- Venue: ICLR 2027（arXiv記載）
- Links: [Paper](https://arxiv.org/abs/2612.44153) · [PDF](https://arxiv.org/pdf/2612.44153)
- Tags: relative-action, real-time-chunking, tracking-error, robot-free
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

相対座標の行動チャンクは、更新時の基準姿勢の変化や追従ずれによって同じ数値でも絶対目標が一致しない。

**主な貢献**

前チャンクの重なり区間を実現姿勢基準に再表現し、追従誤差条件を学習するRRTC。実演の時間ずらしで擬似誤差を生成し、実機・シミュレーションで評価。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### TrajScale-VLA: Trajectory Aligned Scale Autoregressive Action Generation for Vision-Language-Action Models

- ID: `VLA-0416`
- Published: 2026-12-25
- Authors: Feihong Zhang; Yinuo Wang; Shiqi Liu; Zeyu He; Maanping Shao; Guojian Zhan; Zuxing Lu; Jiang Wu; Letian Tao; Tianyi Zhang; Tianze Zhu; Jingliang Duan; Yao Lyu; Shengbo Eben Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.42222) · [PDF](https://arxiv.org/pdf/2612.42222)
- Tags: hierarchical-tokenization, autoregressive, trajectory-refinement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動を粗い軌跡から細部へ段階的に復元するトークン表現を、異なる時間解像度の教師軌跡で訓練する。

**主な貢献**

尺度間を逐次、尺度内を並列に生成。LIBERO98.4%、RoboCasa-GR1 59.8%、実機USB挿入では既存比較法よりID13.3/OOD26.7ポイント向上と報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### YanLing: Contact-Centric Humanoid Skill Learning from Language and Human Demonstrations

- ID: `VLA-0412`
- Published: 2026-12-24
- Authors: Minghua Liu; Bingqing Zhao; Han Yu; Yuchen Huang; Yifan Wang; LingTak Chung; Jintao Xu; Xinzhou Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41243) · [PDF](https://arxiv.org/pdf/2612.41243) · [Code](https://github.com/ForgeAI-Robotics/YanLing) · [Project](https://forgeai-robotics.github.io/YanLing/)
- Tags: YanLing, contact-centric, whole-body, retargeting, humanoid
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

言語指示と人教示からロボットと移動面の接触を表現し、接触を軸に姿勢転写・配置探索・物体状態条件付き制御を行う。

**主な貢献**

接触を保持・変化させる転写手法。400配置要求の325運動教示が独立フリーベース再生を通過、物体feedbackの有無を比較。実機G1の複数操作は実演。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。一次資料リンク先の公式projectを確認。 公開DataAugment/Policy等実装Apache-2.0: https://github.com/ForgeAI-Robotics/YanLing/blob/main/LICENSE 。checkpointフォルダがあるが実際の全モデル重み未確認。

### Contact Force on Demand: A Factored Diffusion Policy with Closed-Loop Compliant Execution

- ID: `VLA-0405`
- Published: 2026-12-24
- Authors: Malek Aburub; Cristian C. Beltran-Hernandez; Masashi Hamaya; Kensuke Harada
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40440) · [PDF](https://arxiv.org/pdf/2612.40440)
- Tags: FORTE, force-setpoint, compliant-execution, factored-action, contact
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

力目標をニュートン単位で軌道と分離した拡散方策と、実測力を目標値に追従させる積分フィードバックの実行層を組み合わせる。

**主な貢献**

UR3eの拭き動作で15/35Nを同じ場面で選択、行程中盤平均誤差0.4N以内。重荷重の箱反転で25N設定と閉ループ実行により0/15→15/15。力目標だけでは0/15。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML実験・実行器節: セットポイントは測定できる接触力、行程中盤の平均偏差はピーク・全行程精度とは異なる。3Nで反転成功と変形量低減も報告。

### Learning to Dynamically Ground Human Demonstrations for In-Context Robot Learning

- ID: `VLA-0398`
- Published: 2026-12-23
- Authors: Qi Shao; Guangyan Chen; Pengyu Shen; Zichen Zhou; Xiaofan Li; Mingyu Zhang; Yi Yang; Yufeng Yue
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39232) · [PDF](https://arxiv.org/pdf/2612.39232) · [Code](https://github.com/DuckSQ-BIT/DIG) · [Project](https://ducksq-bit.github.io/DIG-website/)
- Tags: DIG, in-context-imitation, human-video, progress-alignment
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

単一人間実演からロボット実行に対応する進捗位置を逐次予測し、参照動画の局所窓を更新する。

**主な貢献**

6388人間動画から19万件超の対応付き合成実演を生成し、未見タスクで最強比較法比シミュレーション21.3・実機30.6ポイント向上を報告。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。一次資料が案内する公式projectの到達確認。 公式training/evaluationコードApache-2.0: https://github.com/DuckSQ-BIT/DIG/blob/main/LICENSE 。HF専用DIG重み4 shardとApache-2.0表示: https://huggingface.co/Duck2151/DIG-Model 。データ・依存物の条件は別。

### MARPLE: Large Language Models Are Scalable Robot Policy Learners

- ID: `VLA-0396`
- Published: 2026-12-23
- Authors: Shijie Lian; Dongnan Gui; Bin Yu; Zhaolong Shen; Xiaopeng Lin; Zheng Chang; Jiazhen He; Changti Wu; Yao Zhang; Haishan Liu; Kai Hu; Yichao Du; Mao Zhang; Zhirui Zhang; Laurence Tianruo Yang; Jingdong Wang; Kai Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39169) · [PDF](https://arxiv.org/pdf/2612.39169)
- Tags: MARPLE, waypoint, native-token, speculative-decoding
- Model size: 27B; 9B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

時間同期距離で実演のウェイポイントを選び、絶対手先・関節目標を数値テキストとして既存MLLM語彙で学習する。

**主な貢献**

直前動作トークン再利用の投機復号で生成を最大8.95倍高速化。27B単一モデルでLIBERO 93.5%、RoboTwin Clean 76.4%と報告。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### LATCH: Sim-to-Real Visual-Force Learning to Assemble a Terminal into a Connector Housing with Recovery

- ID: `VLA-0394`
- Published: 2026-12-23
- Authors: Jaehyeok Oh; Yongmyeong Kwon; Joonhee Ryoo; Minho Hwang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38887) · [PDF](https://arxiv.org/pdf/2612.38887) · [Project](https://yongmyeong0225.github.io/latch/)
- Tags: LATCH, connector-insertion, visual-force, recovery, sim-to-real
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

端子挿入の実測係止力特性をシミュレータに反映し、正常および意図的失敗からの回復実演で視覚・軸方向力方策を学習する。

**主な貢献**

3424シミュレーション実演だけで物理端子挿入19/20、定義済み失敗状態からの回復実演有無で1/15から15/15。個別部品・条件の評価。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。一次資料が案内する公式projectの到達確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML §実験と図7–8。実機の15回ずつの回復は既定失敗状態であり、一般的自律復旧率ではない。projectはcoming soon。

### NUDGE: Efficient Structured Action Correction for Vision-Language-Action Models under Latency

- ID: `VLA-0392`
- Published: 2026-12-23
- Authors: Youngjin Hong; Tian Xie; Mingen Li; Hantao Ye; Ross Worobel; Houjian Yu; Yang Zhao; Changhyun Choi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38437) · [PDF](https://arxiv.org/pdf/2612.38437) · [Project](https://hongyoungjin.github.io/nudge_website/)
- Tags: NUDGE, latency, residual-correction, asynchronous-VLA
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

遅延VLA命令を現在のロボット状態・画像・動作履歴から有界変換で補正する小型補助器。基盤VLAは固定する。

**主な貢献**

時刻の異なる実演入力で補正教師を構成。ALOHA2挿入の約1秒遅延で素朴な非同期実行53.3%から70.0%（各30試行）。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。一次資料が案内する公式projectの到達確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 公式projectはコードcoming soon、abs記載repoは404。実装公開・重み・ライセンス未確認。

### PlanSpan: Learning Adaptive Execution Horizons for Vision-Language-Action Models

- ID: `VLA-0381`
- Published: 2026-12-22
- Authors: Aleksandar Krnjaic; Guodong Long; Dinh Dang Khoa Le; Dikai Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36206) · [PDF](https://arxiv.org/pdf/2612.36206) · [Project](https://alek5k.github.io/plan_span/)
- Tags: PlanSpan, adaptive-horizon, semi-Markov, inference-efficiency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLAの出力した行動列のうち何ステップを実行してから再観測するかを軽量方策で選ぶ。

**主な貢献**

半マルコフ決定過程として終端報酬で学習。MetaWorld 50タスク・2バックボーンで最良の各固定比較より成功率向上と推論呼出71.4–74.1%削減を報告。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公式projectの到達を確認。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Where Low-Bit VLA Policies Fail: Layer Isolation and Conditional Recovery on LIBERO-Spatial

- ID: `VLA-0379`
- Published: 2026-12-21
- Authors: Khagendra Khatri; Moayed Daniel Daneshyari
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.35884) · [PDF](https://arxiv.org/pdf/2612.35884)
- Tags: quantization, layer-sensitivity, mixed-precision, LIBERO
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

量子化で破綻するVLAの特定層と、その層だけ高精度で残した場合の回復を分けて評価する。

**主な貢献**

Cosmos Policyの時間埋込の4bit丸めのみで97/100→0/100。対象層を保護した条件で48/50（元精度49/50）、グループ化4bit全体で49/50。疑似量子化のシミュレーションで速度・メモリ未計測。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Understanding Learnable Structure in Robot Learning with Epiplexity

- ID: `VLA-0374`
- Published: 2026-12-18
- Authors: Noel Elias
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.31631) · [PDF](https://arxiv.org/pdf/2612.31631)
- Tags: supporting-foundation, epiplexity, action-tokenization
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

有限の計算資源で抽出可能な構造情報というepiplexityの考えをロボット行動データへ適用する研究。

**主な貢献**

行動離散化の粒度に対して学習可能な情報量が中間で最大になり、モデル規模・訓練時間に応じ最大点が移動することを報告。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 ロボットデータ上のトークン粒度評価を支援研究として収録。

### Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models

- ID: `VLA-0372`
- Published: 2026-12-18
- Authors: Bofang Jia; Kai Tang; Yingqi Zheng; Wei Xiao; Haichao Liu; Zhenyu Wu; Xinyang Song; Yuquan Xue; Ziwei Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30686) · [PDF](https://arxiv.org/pdf/2612.30686)
- Tags: flow-matching, conditioned-source, action-head
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測に応じた初期分布から行動へのフローを学習するVLAの行動ヘッド。

**主な貢献**

学習時のみ初期値候補の最終行動誤差を相対比較して分布中心を更新し、推論は一本の決定的経路にする。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### RoLT: Robot Learning with Text

- ID: `VLA-0367`
- Published: 2026-12-18
- Authors: Zhipeng Cai; Shugao Ma; Xitong Yang; Beibei Liu; Sizhe An; Robert Wang; Jakob Julian Engel
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30082) · [PDF](https://arxiv.org/pdf/2612.30082)
- Tags: text-actions, trajectory-compression, plan-while-execute
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボットの行動を文字列として予測し、二時点の画像を標準VLM学習の入力にする。

**主な貢献**

Ramer–Douglas–Peuckerで軌道の要点だけを言語化し、次の軌道計画を実行と重ねる。15–20 Hzは評価された制御条件。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising

- ID: `VLA-0364`
- Published: 2026-12-17
- Authors: Yuanhao Guo; Junhao Tan; Hejun Zhang; Boxuan Dong; Bin Xiao; Junyi Hu; Zhenxiong Tan; Weihao Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29037) · [PDF](https://arxiv.org/pdf/2612.29037) · [Code](https://github.com/iPPLab/DirectAct)
- Tags: DirectAct, action-chunk, direct-regression, Fast-WAM, inference-efficiency
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

行動専門部の入力にある行動内容埋め込みをゼロ化し、チャンクを教師ありで直接回帰する。同じ形のバックボーンと行動専門部で、ノイズ初期化や反復積分を省く。

**主な貢献**

Fast-WAMのRoboTwinで1回推論91.03%対10ステップ91.26%；π0.5系LIBEROで94.15%。10ステップ比の速度向上は行動専門部7.74–9.47倍、方策全体1.19–1.98倍。観測が同じで複数経路が混在すると決定論的回帰は不利になり得る。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §4–6、Tables 1/2/4を確認。Fast-WAMの補助動画目的は維持。Franka4課題は各方式50回/課題、RTX 5090で同期推論。速度の倍率は全制御ループや他機材への保証ではない。 公式GitHubの実装と自作コードMIT、別途第三者条項を確認。著者が案内するHugging Face ipplab/DirectActの公開・非ゲートファイル（Orbaxパラメータ）を一覧で確認。重みの別条項はRoboTwin/FrankaがApache-2.0、LIBEROがGemma Terms、未取得・未実行。

### SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation

- ID: `VLA-0362`
- Published: 2026-12-17
- Authors: Nilay Kushawaha; Carlo Alessi; Satvik Sharma; Lorenzo Natale; Egidio Falotico; Fares Abu Dakka
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28667) · [PDF](https://arxiv.org/pdf/2612.28667) · [Code](https://github.com/nilay121/Soft-VLA) · [Project](https://soft-vla.github.io/)
- Tags: SOFT-VLA, soft-robot, pneumatic, proprioception-free, continual-learning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

空気圧で駆動するソフトアームを、画像、目標、過去の圧力指令から制御する。ロボット内部の姿勢センサによるフィードバックを使わず、目標画像の軌道追従と言語指示による継続ピック・アンド・プレースを調べる。

**主な貢献**

視覚入力と過去の圧力指令から次の圧力変化列を予測し、デモ再利用で既習物体を維持する。未学習6形状の軌道追従平均誤差1.60 mm、3物体の操作精度83.3%をMuJoCo内で報告。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 本文の手法・実験を確認。AM I-Supportアームを模したシミュレーションであり、実機での圧力・応答誤差は未検証。 公式プロジェクトからリンクされたGitHubにVLA\_controlとsimulatorを確認。ルートに実装のライセンス表記を確認できず、学習済み重みも未確認。

### Unsupervised Discovery of Kinematics-Regularized Action Abstractions for Robotic Manipulation

- ID: `VLA-0360`
- Published: 2026-12-17
- Authors: Weiyuan Liu; Zhexi Wen; Zhi Hou; Bing Han; Zelin Nie; Zhibin Zhao; Xuefeng Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28315) · [PDF](https://arxiv.org/pdf/2612.28315) · [Project](https://xiaolanliu.github.io/Discovery-of-Action-Abstraction/)
- Tags: skill-discovery, kinematic-regularization, segmentation, action-experts
- Model size: 65M per action expert
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

未分割デモから、動作モデルで再現しやすく、局所運動の型が整う可変長区間を同時に発見する。区間ラベルを専門方策の学習と、現在の観測から選ぶ因果ルータに使う。

**主な貢献**

行動再構成と共通の運動テンプレートを結合して区間と割当を推定。RoboTwinでは4種類の専門方策で平均90.7%、実機4課題平均79.5%と報告。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 本文手法・実験を確認。RoboTwinはClean/Randomizedで各課題100ロールアウト/条件の平均。65Mは各専門MLPでありシステム総規模ではない。 公式GitHubは静的サイトとデモのみで、学習・推論実装とチェックポイントは含まないと明記。

### Outcome or Process? Rethinking Supervision for Flow-Matching VLA Policies

- ID: `VLA-0356`
- Published: 2026-12-17
- Authors: Zesen Wang; Ruixiao Zhu; Wei Chen; Ruihao Xiao; Xinhai Sun
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.27871) · [PDF](https://arxiv.org/pdf/2612.27871)
- Tags: PVD, flow-matching, policy-distillation, on-policy, teacher-velocity
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

フローマッチング方策の蒸留で教師の最終行動チャンクを模倣する代わりに、生徒自身のソルバーの中間状態を教師へ渡し、その点での速度場を回帰する。

**主な貢献**

同じ教師・生徒と学習露出を使ったDAgger行動ラベル比で、ManiSkillの4・8ステップ推論で+9.9/+10.1ポイント、Meta-Worldで+12.0ポイント、CALVINで+0.180サブタスク/列。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–4・Tables 1–3を確認。ManiSkill/CALVINは3シード、Meta-Worldは2。2ステップで学習・推論すると手法は失敗；実機検証ではない。 本文の明示リンクから当該実装、学習済み重み、ライセンスを確認できず。

### Kernel-Guided Optimal Transport for Visual Token Compression in Vision-Language-Action Policies

- ID: `VLA-0351`
- Published: 2026-12-16
- Authors: Haoyuan Guan; Yue Cao; Haojia Gao; Guanqiu Guo; Bokui Chen; Zhuo Zou; Xueqian Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26459) · [PDF](https://arxiv.org/pdf/2612.26459)
- Tags: visual-token-compression, optimal-transport, training-free, inference-latency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

前回採用された行動チャンクの時間整合したクエリを用い、新しい画像から手先や対象に関係する情報を残しながら、凍結済みVLAの視覚トークンを圧縮する。

**主な貢献**

視覚類似度とクエリ応答でアンカーを選び、最適輸送で統合する。LIBEROの87.5%削減時、RTX 4090で予測がOpenVLA-OFTで1.62倍、π0.5で1.20倍となったが、成功率は非圧縮よりそれぞれ0.45、1.15ポイント低い。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1要旨・本文の評価条件を確認。速度はモデル予測で、実機全体の応答時間ではない。論文中に実装・重み・ライセンスの公開先を確認できず、未確認。

### SIFT-VLA: Attention-Map-Free Relevance-Diversity Pruning for FlashAttention-Compatible Vision-Language-Action Inference

- ID: `VLA-0341`
- Published: 2026-12-15
- Authors: Woo-Jin Wang; Eun-Sol Park; Seong-Jun Kim; Su-Min Kim; Yong-Goo Shin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.23894) · [PDF](https://arxiv.org/pdf/2612.23894) · [Code](https://github.com/KU-AIVS/SIFT-VLA)
- Tags: SIFT-VLA, token-pruning, FlashAttention, inference
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

画像と言語の隠れ状態の類似性と残す集合内の特徴の多様性で視覚トークンを選ぶ、学習不要の推論軽量化手法。

**主な貢献**

注意行列を取り出さず、選択途中の集合に応じて関連度と多様性の寄与を調節する。FlashAttentionと併用した評価では選別・生成ループの時間も計測。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 公式リポジトリでトークン選別実装を確認。ルートの実装ライセンスは未確認（同梱バックボーンのLICENSEとは別）。追加重みも未確認。

### BitVLA on an Edge FPGA: Ternary Vision-Language-Action Inference End to End

- ID: `VLA-0343`
- Published: 2026-12-14
- Authors: Sangram Rout
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.23092) · [PDF](https://arxiv.org/pdf/2612.23092)
- Tags: FPGA, BitVLA, ternary-weights, edge-inference
- Model size: 2.82B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

2.82Bの三値重みBitVLAをAMD Kria KV260に載せ、行列演算のストリーミングと整数注意で端から端まで動かした報告。

**主な貢献**

実機ボードの1チャンク8動作の計測は15.24秒・96 J。LIBERO-Spatialの488/500はボードを使った実機成功率ではなく、配備算術を再現するエミュレーション。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 論文のBitNet-KV260参照実装は出発点であり、このVLA全体の版・FPGAビットストリーム・重みの公開は未確認。

### GET-VLA: Grounded Execution Tokens for Compact Vision-Language-Action Policies

- ID: `VLA-0332`
- Published: 2026-12-14
- Authors: Iok Tong Lei; Ying Jie Yap; Zhidong Deng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.21757) · [PDF](https://arxiv.org/pdf/2612.21757) · [Project](https://999tom.github.io/get-vla/)
- Tags: GET-VLA, execution-token, future-feature
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

指示と現在観測を圧縮したトークンで行動を条件付けし、同じトークンをタスク識別と未来の空間特徴予測でも教師付けする。

**主な貢献**

実行の問い合わせごとにトークンを更新し、段階ラベルや実行時の補助予測枝なしで、目標と動作に応じた情報を保持する。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 リンク先GitHubはプロジェクトサイトのファイル。学習実装・重み未確認。

### EASE: Guiding Vision-Language-Action Model Quantization with Execution-Aware Sensitivity

- ID: `VLA-0344`
- Published: 2026-12-12
- Authors: Xingyu Liu; Xinqi Chen; Yipu Zhang; Jiawei Liang; Zhaohui Chen; Jiang Xu; Wei Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.19715) · [PDF](https://arxiv.org/pdf/2612.19715)
- Tags: EASE, mixed-precision, quantization, execution-sensitivity
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

低精度化で変わる行動指令をロボットの状態に応じた軌道誤差へ変換し、混合精度で優先的に精度を維持する動作生成層を選ぶ。

**主な貢献**

層の数値誤差だけでなく、将来区間の実行影響を感度指標にする。シミュレーションの外部比較で最強の評価済み基準との差は平均成功率0.44〜8.06ポイント。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies

- ID: `VLA-0328`
- Published: 2026-12-12 · Updated: 2026-12-23
- Authors: Zerui Yang; Quan Xue; Weikang Guo; Haolin Ruan; Chaorui Zhang; Xiyuan Wang; Xueyan Niu; Guangcheng Song; Weixi Zhang; Wei Han; Bo Bai
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.19947) · [PDF](https://arxiv.org/pdf/2612.19947)
- Tags: internal-stopping, goal-retention, risk-calibration
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

シミュレータによる即時成功終了を外すと、達成後の動作で自ら結果を壊す場合がある。凍結VLAの内部状態から、停止して物理的に保持した後の成功を予測する。

**主な貢献**

瞬間の成功判定ではなく30ステップ保持後を教師にし、校正データで早すぎる停止のリスクを扱う。実機での安全保証ではない。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 2026-12-24再確認: v2要旨はv1と一致。HTML §3–4,6の関連箇所を確認、30ステップholdと校正の評価はシミュレーション。版日を更新。

### Gesture-in-the-Loop: Continuous and Compositional Human-Robot Interaction with Vision-Language-Action Policies

- ID: `VLA-0326`
- Published: 2026-12-11
- Authors: Deng Liang; Jiayin Deng; Gongxin Yao; Ji Ge; Yongsheng Zhao; Ziyi Yang; Han Gao; Lei Zhao; Baoping Cheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17870) · [PDF](https://arxiv.org/pdf/2612.17870)
- Tags: Gesture-in-the-Loop, interactive-policy, asynchronous-chunks
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人のジェスチャーを視覚入力として受け、途中で変わる指示や動く手に応じてVLAが行動を切り替える。単発デモだけで調整し、実機で連続指示を評価した。

**主な貢献**

静的な成功率が同じでも途中の指示変更への追従は異なることを示し、非同期推論と行動チャンクのつなぎ方も比較した。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。

### NetVLA: Networked Vision-Language-Action Models for Coordinated Multi-Robot Manipulation

- ID: `VLA-0324`
- Published: 2026-12-10
- Authors: Jiahe Cao; Qiang Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17748) · [PDF](https://arxiv.org/pdf/2612.17748)
- Tags: NetVLA, multi-robot, shared-spatial-context
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

複数ロボットの観測をエッジ側の3Dシーンに統合し、共通の調整情報を配信する一方、各機体はローカルで行動チャンクを生成する。

**主な貢献**

共通の協調推論と個別の行動生成を分離し、協調フェーズを教師信号にしてRoboFactoryの2〜4台でシミュレーション評価した。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。

### GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models

- ID: `VLA-0316`
- Published: 2026-12-10
- Authors: Haijier Chen; Shoujian Zhang; Xiaoquan Sun; Bo Chen; Ziyi Ding; Jiahui Chen; Jiarun Zhu; Huanzhang Hu; Dongchen Zheng; Mingqi Yuan; Jiayu Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16438) · [PDF](https://arxiv.org/pdf/2612.16438)
- Tags: 3d-geometry, residual-action, frozen-backbone, contact-rich
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

基盤VLAが出した行動チャンクを、タスクに関連する幾何特徴に基づく残差で補正する。異なる基盤方策を対象にシミュレーションと実機を評価する。

**主な貢献**

言語・幾何・基盤行動を結合する下流補正器と、別の基盤へ移す際にアダプタを合わせる段階的学習。

**確認記録**

- Checked: 2026-12-12 · Review: verified
- arXiv v1書誌・初稿日を確認。Method・Experiments。基盤方策を再学習しない設計だが、補正器と移植用アダプタの学習は必要。実装・重み・実装ライセンスは未確認。

### How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies

- ID: `VLA-0312`
- Published: 2026-12-10
- Authors: Ruoyu Wang; Mingyu Ma; Xintong Liu; Shengyao Zhou; Ying Wang; Rui Qian; Dawen Tian; Wenqi Ren
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16123) · [PDF](https://arxiv.org/pdf/2612.16123)
- Tags: IGAC, action-chunking, gripper-feedback, wrist-camera
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLAで実行する行動列の長さを、候補間の不一致と接触に関する観測に応じて調整する。

**主な貢献**

候補の分散で初期の長さを設定し、把持器と手首画像を使う隠れセミマルコフモデルで実行中に見直す。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–4確認。シミュレーションと実機を評価。コード・重みの公開は予定として記載され、公開実体は未確認。

### Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study

- ID: `VLA-0306`
- Published: 2026-12-08
- Authors: Zhang, Ruiyang; Zhang, Tinghua; Yuan, Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.12567) · [PDF](https://arxiv.org/pdf/2612.12567)
- Tags: asynchronous, jetson-thor, compute-energy, preregistered, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

Jetson Thor上のπ₀.₅でSO101のpick-and-placeを実行し、ブロッキングと固定グリッド非同期処理について、失敗やタイムアウトも含む計算機入力エネルギーを比較する。

**主な貢献**

246組の実機試行で対ごとの差の推定値は−144 J（95%区間−174〜−112）。総エネルギー比0.92の区間0.82〜1.04は1を含む。アーム電力を含めた値ではない。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実装・専用チェックポイントの公開は未確認。

### vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics

- ID: `VLA-0304`
- Published: 2026-12-08
- Authors: He, Alex; Luo, Andy
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.13120) · [PDF](https://arxiv.org/pdf/2612.13120)
- Tags: amd-apu, hip, inference, numeric-parity, edge
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

Radeon 8060S向けHIP推論基盤で11種類の公開方策を動かす。行動値の参照実装との一致、閉ループの成功、レイテンシを別々に調べる。

**主な貢献**

VLA特有の行数の少ない行列積と注意演算を最適化する。約65対123 msは同じAPU上でのGR00TとGEAR-SONICのシミュレーション構成であり、実機の制御周期ではない。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 本文§11はApache-2.0実装と公開リリースを案内するが、https://github.com/rocPAI-Forge/vla-hip の実体を確認できなかった。上流方策重みと当該ランタイムの配布は区別。

### VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms

- ID: `VLA-0303`
- Published: 2026-12-08 · Updated: 2026-12-17
- Authors: Wu, Chen; Nourian, Amirhossein; Wei, Yubai; Haghbayan, Hashem
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.13613) · [PDF](https://arxiv.org/pdf/2612.13613)
- Tags: hardware-in-the-loop, embedded, closed-loop, energy
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実物のJetson Orin NXでSmolVLAを推論し、ロボットと環境はIsaac Simで動かす閉ループ評価基盤。把持・押しタスクでCPU・GPUの周波数設定を比較する。

**主な貢献**

推論時間や消費エネルギーを、同じ閉ループで成功・衝突・動作の滑らかさと結び付けて測る。実機の組み込み演算を使うが、タスク実行はシミュレーション。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 論文の匿名実装リンクを確認したが、参照時にアクセスできず、実装・ライセンス・専用重みは未確認。 arXiv v2の書誌とHTMLを確認。v1にあった匿名実装へのリンクがv2 HTMLでは見当たらず、実装・重み・ライセンスは引き続き未確認。比較した評価表の数値差は見つからず。

### TRACE: Tracking Intra- and Inter-Chunk Evolution via Action-to-Action Attention for VLA Failure Detection

- ID: `VLA-0300`
- Published: 2026-12-04 · Updated: 2026-12-25
- Authors: Mingxiang Shen; Tianhao Lyu; Yutong Fu; Yuting Chen; Qingchen Li; Guanglei Ding; Jiajia Chen; Yijia Zhang; Guanghui He; Ningyi Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06941) · [PDF](https://arxiv.org/pdf/2612.06941) · [Code](https://github.com/TDSmike/TRACE) · [Project](https://tdsmike.github.io/TRACE/)
- Tags: TRACE, failure-detection, action-attention, closed-loop, no-resampling
- Model size: 542562 detector parameters（公開README記載）
- Open-source: true
- Code / weights / license: available / unavailable / open-source

**概要（日本語）**

VLA実行中の把持失敗や停滞を検出するため、行動チャンク内部の注意を使う。π0、π0.5、RhinoVLAを用いたシミュレーションと実機の評価を報告した。

**主な貢献**

同一チャンク内の行動間注意の構造と、再計画にまたがる推移を因果的にモデル化する。外部VLMや複数サンプリングを必要としないが、検出器の評価であり故障原因の特定や回復を保証しない。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。公開実装・専用重み・実装ライセンスは未確認。 2026-12-29再確認: v2要旨・作者projectと現在の公開実装を確認。元検出器重みとリンク先基盤方策を区別。 公式project到達確認。 公式Git公開ツリーのfailure\_detector/とMITの実装ライセンス（https://github.com/TDSmike/TRACE/blob/HEAD/LICENSE）確認。第三者資産は別条件。 公式READMEは元TRACE検出器重みと生の学習用map非同梱を明記。リンク先π0.5は元方策であり検出器重みではない。

### LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation

- ID: `VLA-0299`
- Published: 2026-12-04
- Authors: Zhan, Bo; Tan, Junhao; Ruan, Rouru; Li, Heshuai; Zhou, Dongxu; Zhang, Liang; Yang, Zhijun; Hu, Wenhai; Yu, Weihao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.07734) · [PDF](https://arxiv.org/pdf/2612.07734) · [Code](https://github.com/aitu-tech/LiteVA)
- Tags: LiteVA, task-id, industrial-workcell, edge-inference, vision-action
- Model size: 9.54M
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

上位システムからタスクIDが渡る工場セルを想定し、自由文言語の解釈を省いた小型視覚行動方策を学習する。RoboTwin 2.0、実機4タスクとJetson上の推論を評価した。

**主な貢献**

画像と機体状態をタスクIDで条件付け、フローマッチングで行動チャンクを生成する。自由文や未定義タスクへの対応を含む一般VLAの比較とは異なる。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。Jetson計時はシミュレーション用チェックポイントのTensorRT構成。分類はVLAの実行層に関する周辺研究。実装・重みの公開状況は別確認。 公式リポジトリに学習・推論実装あり。事前学習バックボーンとデータの案内は専用方策重みと区別し、専用重みの配布は未確認。 コードライセンス: Apache-2.0 https://github.com/aitu-tech/LiteVA/blob/main/LICENSE。

### Not Where You Think: Which Steps Matter to Robot Policies

- ID: `VLA-0327`
- Published: 2026-12-02
- Authors: Haoyun Yang; Ziheng Huang; Ruixi Zhou; Junhao Wu; Xueyang Zhou; Yi Ding; Yongchao Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.03212) · [PDF](https://arxiv.org/pdf/2612.03212) · [Code](https://github.com/FlowerNeverFade/Not-Where-You-Think) · [Project](https://not-where-you-think.github.io/)
- Tags: supporting-foundation, WAM, perturbation, failure-diagnosis
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

同じシミュレータ状態と方策乱数から分岐し、接近・把持などの段階を変えて短い横押しの影響を測る。別の実験では各段階で学習した補正方策の効果を調べた。

**主な貢献**

外乱で失う成功率と、補正で取り戻せる成功率を分けて測る。LIBERO-Longの約4 cm外乱では接近で34.1ポイント、把持で13.6ポイントの低下。実機試行では外乱の種類で結果が変わり、この差を直接再現していない。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 実装 MIT: https://github.com/FlowerNeverFade/Not-Where-You-Think/blob/main/LICENSE 。 実機の公開CSVを再集計。接近・把持・搬送の失敗は16/96、4/96、10/96。グリッパ反転を除くと10/84、4/84、3/84、層別正確検定の両側pは0.00780から0.16602へ変化。横ずれだけでは36試行で失敗なし、実測1.4–2.4 cm。実機・モデルは再実行していない。

### AnyH: One Action-Chunking Policy for Any Execution Horizon

- ID: `VLA-0283`
- Published: 2026-12-02
- Authors: Fang, Guian; Ci, Hai; Shou, Mike Zheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.04360) · [PDF](https://arxiv.org/pdf/2612.04360) · [Code](https://github.com/Enderfga/AnyH) · [Project](https://enderfga.cn/AnyH)
- Tags: action-chunking, execution-horizon, flow-map, latency
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

実行する行動チャンクの長さを推論時に指定できる方策。短い先読みは遅延で行動が途切れ、長い先読みは観測が古くなるという課題を、模擬環境とFrankaで調べた。

**主な貢献**

少数の長さで学習した一つの方策で未学習の整数長にも対応し、長さの選択を方策の一回の生成処理から切り離す。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公開anyh・scripts・LICENSEを確認。専用重みの配布は未確認。

### Do Inference Optimisations Survive the Closed Loop? A Cross-Layer Time-Budget Analysis of SmolVLA with Jetson Orin Nano Inference

- ID: `VLA-0274`
- Published: 2026-11-26
- Authors: Yuhang Huang; Yueheng Zhang; Xinrui Shen; Zhiqiang Que
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.36267) · [PDF](https://arxiv.org/pdf/2611.36267)
- Tags: SmolVLA, Jetson-Orin-Nano, closed-loop-latency, quantization
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

SmolVLAの高速化を、部品単体、方策呼び出し、HTTP経由のJetson推論、PC上のLIBERO-Spatialエピソードの各境界で測る。

**主な貢献**

単一のチェックポイントと機器で、量子化によるメモリ削減がFP16に対するJetsonの方策遅延短縮につながらないことを報告する。実機の非同期制御は未評価。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 §3–5。実機ロボットではなく、PCシミュレーションとJetson推論の組合せ。 確認した論文・公式案内の範囲で実装・重み・実装ライセンス未確認。

### RePace: Reasoning about Demonstration Speedup for Faster Vision-Language-Action Policies

- ID: `VLA-0262`
- Published: 2026-11-25
- Authors: Lee, Insup; Jeon, Hojin; Shin, Sunguk; Bae, Seoungbin; Kim, Taekwan; Shin, Jinwoo; Han, Dongsu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34864) · [PDF](https://arxiv.org/pdf/2611.34864)
- Tags: RePace, retiming, demonstration-speed, offline-reasoning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

位置合わせの精度が必要な場面を過度に加速しないよう、実演動画と操作系列の再タイミングを学習前に選ぶ。

**主な貢献**

複数の加速候補で変化する観測と行動の組を比較し、指示に沿って言語モデルが部分ごとの速度をオフラインで選択する。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 要旨・手法。LIBERO、RoboCasa-KitchenおよびFranka 3タスクの著者評価。成功試行の所要時間と全試行の成功率は別指標。公開実装・重み未確認。

### DexDuet: Learning Contact-Preserving Bimanual Dexterity from Human Demonstrations

- ID: `VLA-0271`
- Published: 2026-11-23
- Authors: Haoran Zhang; Haokai Ding; Han Zhou; Zuxing Lu; Heng Zhang; Xingxing Zuo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.30495) · [PDF](https://arxiv.org/pdf/2611.30495) · [Code](https://github.com/HaoranZhangumich/DexDuet) · [Project](https://rcl-robotics.github.io/Dexduet.io/)
- Tags: bimanual, dexterous, contact-preservation, imitation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

人の両手操作実演から、物体軌道だけでなく手と物体の接触関係を保つ両手指の操作方策を学ぶ。

**主な貢献**

相手の手の状態を条件とする重み共有の片手方策と、相対配置・接触を保つ報酬を組み合わせた。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §3.2–3.3 を確認。公式コードとMITライセンス https://github.com/HaoranZhangumich/DexDuet/blob/HEAD/LICENSE を確認。モデル一覧 https://huggingface.co/oldTOM/dexduet-checkpoints でチェックポイントアーカイブとMITの表記を別途確認。外部素材は別条件。

### DelayOPSD: On-Policy Self-Distillation from a Synchronous Teacher for Real-time Asynchronous Policies

- ID: `VLA-0267`
- Published: 2026-11-23
- Authors: Hyeonjae Kim; Jeongsol Kim; Sunwoo Park; Chanyu Moon; Yoojin Oh; Youngjun Jun; Kyumin Choi; Jong Chul Ye
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.30534) · [PDF](https://arxiv.org/pdf/2611.30534) · [Code](https://github.com/present091/DelayOPSD)
- Tags: DelayOPSD, asynchronous-execution, self-distillation, action-chunking, flow-matching
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

非同期実行で古い画像を見て次の行動を作る方策に、実際の実行時点の観測を見る同期版方策の出力を学習させる。遅延下で方策自身が訪れた状態から学ぶ。

**主な貢献**

実行中の既定動作を条件に、学生自身のデノイズ経路上で同期教師を模倣。LIBERO四スイート平均のSmolVLAは10ステップ遅延で78.70%、素の非同期70.40%。

**確認記録**

- Checked: 2026-11-28 · Review: verified
- arXiv v1 §§4–5・Table 2、公式リポジトリの実装と Apache-2.0 LICENSEを確認。実機READMEは該当チェックポイントの取得リンクをcoming soonと記載。他のベースモデルとは区別。

### NoveltyGate: Novelty, Not Error, Decides Which VLA Prefix Tokens to Compute Exactly

- ID: `VLA-0253`
- Published: 2026-11-23
- Authors: Lemeng Qi
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.31099) · [PDF](https://arxiv.org/pdf/2611.31099)
- Tags: NoveltyGate, low-rank, token-selection, prefix, inference-efficiency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLAの視覚・言語プレフィクスを低ランクで下書きし、文脈内で新規性の高いトークンのみ元の計算で更新する。

**主な貢献**

下書き後に厳密計算を割り当てる方式をπ0.5で比較。厳密計算率30%でプレフィクス1.56倍、LIBEROの5タスク計10試行で元モデルと同じ10/10成功。

**確認記録**

- Checked: 2026-11-24 · Review: verified
- arXiv v1 結果節・図1。速度はプレフィクスのみで全方策ではない。最大1.61倍は別の20%設定。公開実装・重み・ライセンスは未確認。

### FlowPAC: Flow-Guided Visual Pruning and Action Caching for Efficient VLA Inference

- ID: `VLA-0252`
- Published: 2026-11-20
- Authors: Jintao Cheng; Yipu Zhang; Haozhe Wang; Lin Jiang; Jiang Xu; Wei Zhang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.28256) · [PDF](https://arxiv.org/pdf/2611.28256)
- Tags: FlowPAC, token-pruning, optical-flow, action-cache, inference-efficiency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

前後フレームの動きから将来重要になりそうな視覚トークンを残し、トークンを詰めて配置する。同時に行動生成器の中間計算を再利用する。

**主な貢献**

視覚と行動の両経路を学習なしで最適化。π0.5のLIBERO全4スイートで30%保持時の中央値143.45 ms・成功95.80%、密計算は306.19 ms・96.15%。

**確認記録**

- Checked: 2026-11-24 · Review: verified
- arXiv v1 表I–II。A100、BF16、バッチ1、2視点・10ステップ、全40タスク各50試行。実機・独立再現なし。公開実装・重み・ライセンスは未確認。

### NF-VLA: A Normalizing-Flow Baseline for Vision-Language-Action Learning

- ID: `VLA-0247`
- Published: 2026-11-15
- Authors: Ruichen Deng; Qinyu Zhao; Yong-Hyun Park; Mutian Tong; Liang Zheng; Jiatao Gu
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.20314) · [PDF](https://arxiv.org/pdf/2611.20314)
- Tags: normalizing-flow, maximum-likelihood, action-density, score-refinement, LIBERO
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測と指示に条件付けた自己回帰正規化フローで動作を生成する。動作の条件付き密度を学び、その同じモデルで抽出したスコアで出力を一度補正する。

**主な貢献**

単一の最尤目的で学ぶ動作生成ベースラインを提示。SmolVLM-500M-Instructを初期値とし、ロボット事前学習なしでLIBEROは1,967/2,000成功、同じチェックポイントでLIBERO-Plusは72.6%と報告。

**確認記録**

- Checked: 2026-11-22 · Review: verified
- v1のみ。https://arxiv.org/html/2611.20314v1 の手法・評価を確認。著者のシミュレーション結果で実機検証なし。500Mはバックボーン名でモデル全体の総数ではない。実装・固有重み・ライセンスは未確認。

### VLALagBench: Understanding When and Why VLA Inference Latency Matters

- ID: `VLA-0246`
- Published: 2026-11-02 · Updated: 2026-11-16
- Authors: Qi Wen; Borui Xu; Hussein Amro; Hongshi Tan; Hanmin Lin; Chaoyi Ruan; Shanghao Liu; Gang Yang; Yuejiang Liu; Jiafei Duan; Bingsheng He; Jason Clemons; Christos Kozyrakis; Wenqi Jiang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.03103) · [PDF](https://arxiv.org/pdf/2611.03103) · [Code](https://github.com/codestrongestx/vla-lag-bench) · [Project](https://mast.stanford.edu/pubs/vlalagbench/)
- Tags: supporting-foundation, inference-latency, closed-loop, latency-injection, dynamic-manipulation
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

対象速度、推論遅延、同期・非同期実行を個別に変え、既存VLAの成功率が遅延でどのように変化するかを測る評価基盤。

**主な貢献**

同じ遅延でも課題により影響が異なる。著者のLIBEROで対象速度0.1 m/s、遅延100 msでは、載置は71.5→40.5%、把持は86.5→74.0%と報告。

**確認記録**

- Checked: 2026-11-22 · Review: verified
- https://arxiv.org/html/2611.03103v2 の評価節を確認。主評価は制御ステップに遅延を入れたシミュレーション。別途SO-101とMolmoAct2の実機確認あり。独自コードはCC BY-NC 4.0: https://github.com/codestrongestx/vla-lag-bench/blob/main/LICENSE 。既存方策の外部チェックポイントと評価専用の固有重みは区別。

### When One Step Is Enough: An Empirical Study of Euler Integration in Flow-Matching Policies

- ID: `VLA-0236`
- Published: 2026-10-22
- Authors: Shivakanth Sujit; Luca Nunziante; Rousslan Fernand Julien Dossa; Kai Arulkumaran
- Venue: CoRL 2026
- Links: [Paper](https://arxiv.org/abs/2610.30735) · [PDF](https://arxiv.org/pdf/2610.30735) · [Project](https://onestepflow.github.io/)
- Tags: flow-matching, Euler-integration, single-step-inference, efficiency, paired-evaluation
- Model size: VLA 450M–4.7B（6種）；DiT対照211M
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

追加の学習や蒸留なしに、既存フローマッチングVLAの行動生成を1回のEuler積分へ減らせるかを調べた実証研究。6種のVLAとDiT対照を用い、同じcheckpoint・初期条件で通常の4–10ステップ推論と比較する。

**主な貢献**

4種のシミュレーションbenchmarkと実機Franka suiteで比較し、十分に訓練された大規模モデルほど1ステップと多段推論の差が小さいと報告する。小型・長期課題や早期checkpointには差が残り、実機は各課題100試行で、モデル/個別課題では最大17ポイント差がある（π0.5では最大13ポイント）。公開checkpointの欠落で評価表は不完全であり、RL更新の有効性は未検証。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- 2026-10-22 v1。https://arxiv.org/html/2610.30735v1 のSections 3–5とarXiv採録comment、公式projectを確認。projectはHTTP 200、リンク先 https://github.com/lucanunz/flowsteps\_corl2026 はweb/GitHub APIとも404（2026-10-23）で公開コードとして扱わずcode\_url空欄。実験で利用した他研究の公開checkpointを本研究の重み公開とは区別し、code/weights/licenseはunknown。PDFはabsの実hrefのみ検証し未取得。 実機Table3は4課題計400試行で、FLOWER Close Ovenの92→75%（17ポイント差）も含む。

### Echo: Coupled Action and Task Status Signal Denoising for Vision Language Action Models

- ID: `VLA-0234`
- Published: 2026-10-22
- Authors: Yufeng Liu; Bohao Fan; Juntu Zhao; Xinyi Wang; Hang Yu; Wenzhuan Luo; Yingzhi Wang; Qinghai Li; Yingdong Hu; Junliang Guo; Richard Wang; Dequan Wang; Yang Gao; Cheng Ma
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.31569) · [PDF](https://arxiv.org/pdf/2610.31569) · [Code](https://github.com/lyfeng001/Echo-Sim) · [Project](https://lyfeng001.github.io/Echo/)
- Tags: task-status, failure-detection, failure-recovery, flow-matching, asynchronous-denoising
- Model size: unknown
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

停止と失敗を表す2信号を行動チャンクに追加し、単一VLAで行動と同時に生成するEcho。成功・失敗・介入前・回復の軌道区分から状態を教師化し、信号を先にノイズ除去して行動生成へ反映する。フレーム単位の進捗ラベルは不要だが、軌道区分や介入データは必要。

**主な貢献**

π0.5を共通基盤に実機5課題各30試行で評価し、Insert Flowerの0–10点完了スコアを5.67から8.33へ改善と報告する。成功・回復の行動教師は対照と共通だが、Echoは追加の失敗データで状態信号を学ぶ。公式公開実装はLIBERO-Recoveryの3種データ版で、実機4種版との相違が文書化されている。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- 2026-10-22 v1。https://arxiv.org/html/2610.31569v1 のSections 3–4とAppendix A、公式project/README/docs/experiments.md/THIRD\_PARTY.mdを確認。公開範囲はsimulation code。実装独自部分に適用される明示ライセンスをroot/README/THIRD\_PARTY/LICENSESで確認できず、上流Apache/MIT等をEcho全体へ外挿しない。公開学習済みEcho重みは未確認（評価設定はローカルcheckpoint path）。PDFはabsの実hrefのみ検証し未取得。

### PaceVLA: Adaptive Temporal Action Quantization in Vision-Language-Action Models

- ID: `VLA-0226`
- Published: 2026-10-19
- Authors: Hojin Jeon; Jimin Lee; Taekwan Kim; Nayoung Oh; Taeyoung Kim; Myungkyu Koo; Jinmo Koo; Joonwoo Ahn; Jinwoo Shin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.25961) · [PDF](https://arxiv.org/pdf/2610.25961) · [Project](https://pacevla.github.io/)
- Tags: PaceVLA, temporal-action-quantization, adaptive-horizon, routing, efficient-execution, dexterous-manipulation
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動の時間粒度と予測horizonを実行局面に応じて選ぶVLA拡張。共通action expert上に複数decoderを置き、粗い動作を許容する局面の判定と文脈依存routerで、自由空間の加速と精密接触時の細粒度制御を切り替える。

**主な貢献**

時間粒度とhorizonを固定設定でなく方策の意思決定対象にする。3シミュレーションbenchmarkと実機6タスクで速度・成功率の両面を評価。ALLEX搬送では3.6→6.3個/分、成功率86→94%を論文報告。

**確認記録**

- Checked: 2026-10-20 · Review: verified
- arXiv v1初稿2026-10-19、PDFと公式projectを確認。読解深度structured skim、確認範囲: HTML方法§3、評価§4（Tables 1–5）、結論を構造的に確認。GR00T N1.5/RLDX-1-IMGを拡張。公式projectおよび本文で実装・重み公開先は見つからず、非公開とは断定しない。project末尾のCC-BY-SA 4.0はウェブサイトのライセンスで、実装ライセンスではない。実機の一部タスクは部分点0.5を含み、実行時間は完全成功試行上の平均。

### Interaction Latents as Actions for Contact-Rich Manipulation

- ID: `VLA-0216`
- Published: 2026-10-13
- Authors: Yuhang Zheng; Yujie Zang; Yuchen Liu; Yupeng Zheng; Zhennan Jiang; Zebin Xing; Shuai Tian; Songen Gu; Jingxiang Guo; Chen Gao; Zhongpu Xia; Shuicheng Yan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.18855) · [PDF](https://arxiv.org/pdf/2610.18855) · [Project](https://mrsecant.github.io/ILA/proj_page/)
- Tags: interaction-latents, visuo-tactile, action-representation, flow-matching, offline-improvement, WAM-compatible
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

運動と触覚変形を共同再構成する潜在actionを学び、凍結decoderで実行動作へ戻すILA。π0.5、FastWAM、単独flow-matching方策の生成対象を同じinteraction表現へ変更する。

**主な貢献**

行動生成・専門家整合性の評価・オフライン補正を共通latent空間で行う。実機4課題で比較し、成功rolloutの重み付けと失敗予測への観測適合reference補正を検証。触覚を入力するだけの方式との差を調べる。

**確認記録**

- Checked: 2026-10-15 · Review: needs-review
- v1初稿2026-10-13・著者・正式題名: https://arxiv.org/abs/2610.18855 。既存canonical arXiv/DOI・正規化/近似題名を本文前に照合し一致なし。HTML https://arxiv.org/html/2610.18855v1 §3、§4.1/Table1、Appendix A.1/B.2を選読。各課題150専門家demo、各方式20rollout。切断SRだけは個々のcutが分母、他3課題はrollout単位なので4課題平均を単純なepisode成功率と扱わない。力指標はsensor-native触覚変形proxyでNへの校正なし。ILAのみS&amp;D視覚tokenも追加するため主要比較は構成全体の評価。128動作を30Hzで全実行後に再計画し、高頻度接触feedback補正とは区別。公式project https://mrsecant.github.io/ILA/proj\_page/ はCode Coming soonを明示、実装未公開、重み/実装LICENSE未確認。needs-review: 同公式projectから正式releaseの実source・checkpoint file・licenseを個別確認する。PDF linkはabs掲載URL、本文HTML利用、PDF/weights/data未download、実機再現なし。

### Beyond Actions: Learning Future Operation Targets for Vision-Language-Action Models

- ID: `VLA-0203`
- Published: 2026-10-09 · Updated: 2026-10-12
- Authors: Min Lin; Bokai Zhou; Jianqi Lin; Kaiyuan Yang; Yicheng Chang; Junjie Yu; Xiaofan Liu; Jianhua Han; Rui Li; Shen Zhao; Xiaodan Liang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.13212) · [PDF](https://arxiv.org/pdf/2610.13212) · [Code](https://github.com/AFCEProject/AFCE) · [Project](https://afceproject.github.io/AFCE-Web/)
- Tags: AFCE, future-grounded-effect, action-representation, robot-response, world-transition-supervision, flow-matching, bimanual, DexJoCo, pi0.5
- Model size: PaliGemma 2B + 300M action expert; tokenizer/decoder total not reported
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

実演行動・実際のロボット応答・疎な未来視覚変化を結合したEffectをVLAの予測対象にするAFCE。offline tokenizerが時間順のEffectを作り、現在の画像・指示・stateからflow matchingで予測したEffectをstate条件付きdecoderでaction chunkへ戻す。単腕・双腕のDexJoCo 11 taskで評価した。

**主な貢献**

未来の物理的変化を実行可能な表現の教師信号へ取り込み、推論時は未来画像を使わずEffect予測と行動readoutを共同学習する。原著rand-obj平均成功率50.97%はpi0.5比+11.82 pointsだが、改善は主に双腕taskに由来し単腕平均は62.33%でpi0.5の63.67%を下回る。

**確認記録**

- Checked: 2026-10-17 · Review: verified
- arXiv履歴 https://arxiv.org/abs/2610.13212 を2026-10-17再確認。v1は2026-10-09 08:29:46 UTC、v2は2026-10-12 06:58:05 UTC。今回の変更は改訂日metadataのみで、以下の本文・評価・実装確認記録は前回の選読に基づく。v2の内容差分は未再読。書誌・Sec.3–5とAppendix Dを選読。主貢献はfuture-grounded action targetとreadoutのためvla/action-system1に分類し、future-supervisionをtagsに保持。6単腕/5双腕task、各task/seed 50 episode、3環境seed、各method一つの学習checkpointで1,650 rollout。環境seed間の分散を独立training runの分散と混同せず、embodiment-invariant表現や全task改善を主張しない。原著LICENSE全文MITとafce/prepare.pyをGitHub APIで確認: https://github.com/AFCEProject/AFCE/blob/main/LICENSE 。READMEはcheckpointsを同梱せず外部参照はbaseline policiesのみで、AFCE学習済み重みはunknown。upstream componentの条件は別。README seed-0 51.64%は論文3-seed平均50.97%と区別。公開cleanup後のbit-exact private snapshot照合に注意があり再現未実施。model\_sizeはAppendix Dのbackbone構成のみでtotalではない。

### VioLA: Learning Generalist Humanoid Control Policies from Human Data

- ID: `VLA-0187`
- Published: 2026-10-08
- Authors: Mert Albaba; Jens Beißwenger; Anna Manasyan; Daniel Marta; Michael J. Black; Wieland Brendel; Andreas Krause; Georg Martius; Martin Riedmiller
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.12435)
- Tags: humanoid, human-motion-supervision, body-hand-latents, wam-compatible, zero-shot-instruction
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

人とロボットの動きを共通のbody/hand latentへ変換し、VLAがそのlatentを予測するVioLA。凍結body controllerとhand decoderが実機joint動作へ変換する。

**主な貢献**

Unitree G1の6姿勢/移動課題各5trialは30/30成功。7操作課題は31/35（88.6%）だが別のbottle-carry0/5を含めると31/40（77.5%）。課題別fine-tuningなしの指示追従を検査した。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.12435 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.12435v1 。§4.1–4.7/5とAppendixA.1/A.7選読。converted pool140.6M frameの93.2%は人のframe比で、training期待sampling比80%とは別。GR00T/π0.5/DiT4DiTは代替backbone比較で同時融合ではない。robot-onlyは操作33/35で人混合31/35を上回り、人教師の全課題優位は主張しない。主評価は1台・各5trial、hand decoderにcontact-force feedbackなし。absはcode/checkpoints future releaseでcode/weights unavailable、実装license unknown。 PDF未取得。

### REACT: Rolling Denoising and Dual Decoupling for Reactive Robot Control with VLA Models

- ID: `VLA-0184`
- Published: 2026-10-08
- Authors: Houlong Xiong; Zhenqi Qiu; Zechen Wang; Suohang Zhang; Yiyu Ren; Wanting Xu; Hongfei Niu; Chengyang He; Ge Sun; Ran Cheng; Qian Zhu
- Venue: CoRL 2026 Spotlight
- Links: [Paper](https://arxiv.org/abs/2610.12007) · [Project](https://react-vla.github.io/)
- Tags: rolling-denoising, persistent-action-buffer, asynchronous-control, reactivity
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動bufferの異なる部分を異なるflow時刻で逐次denoiseし、実行直前まで新しい観察を反映するREACT。観察、VLM encoding、DiT、実行を分離するdual decouplingを併用する。

**主な貢献**

RoboTwin 2.0と複数実機で反応速度・滑らかさ・成功を検査。実機6platform-task対の平均成功64.8%（π0.5長chunk58.7%）、ターゲット移動への反応は734ms（1505ms）。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.12007 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.12007v1 。§3/4と https://react-vla.github.io/ の条件を選読。実機の6対は各30trial、RoboTwinは7課題各100trial。3Hz観察/30Hz行動はS=10・M=2・単一RTX4090の条件で、全観察を30Hz推論する主張ではない。反応時間は専用ターゲット移動評価で全タスク共通latencyではない。schedulerは推論変更だがrolling用staircase学習を含む。公式projectに実装/重みの取得先は未確認でunknown。 PDF未取得。

### RoboPace: Contact-Aware Time-Optimal Retiming for Action-Chunk Policies

- ID: `VLA-0171`
- Published: 2026-10-07
- Authors: Mimo Shirasaka; Takehiko Ohkawa; Takuya Okubo; Nicola Scianca; Tatsuya Matsushima; Kei Ota
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09696) · [Project](https://robopace.airoa.io/)
- Tags: contact-aware-retiming, action-chunking, TOPP-RA, bimanual, real-time
- Model size: 接触予測器4.69M（VLA本体は未確認）
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLAが出す行動チャンクを幾何経路と実行時間に分離し、予測接触付近では減速、自由空間では加速する。TOPP-RAに接触依存速度上限と関節の速度・加速度制約を同時に入れ、方策を再学習せずオンラインで再時刻化する。OpenArm双腕の接触操作で検証した。

**主な貢献**

接触予測を経路上の速度制約としてロボット限界と統合。5命令各10試行で低速一律実行の22/50成功に対し32/50、うち4命令の成功時所要時間は低速条件の45〜59%。

**確認記録**

- Checked: 2026-10-08 · Review: needs-review
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.09696v1 （3定式化、4再時刻化・チャンク遷移、5.1〜5.4実機・失敗分析）。限界: 3課題5命令に限定され、命令は訓練時と同じ。物体保持中の接触予測は次の接触を予告できず、机以外の環境形状も一部未モデル化。成功率・速度は接触上限設定に敏感。 論文が公式project URLを明示するが、本確認のweb fetchは2回とも失敗した。具体的な追補: projectの到達性を再確認し、コード・checkpoint配布と実装LICENSEを照合する。各公開状況はunknown。

### TempoBridge: Language-Guided Tempo Control for Vision-Language-Action Policies

- ID: `VLA-0168`
- Published: 2026-10-07
- Authors: Yeonseo Lee; Hyosup Shin; Guebin Hwang; Sungho Jo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09451) · [Project](https://lysees.github.io/tempobridge-page/)
- Tags: tempo-control, language-steerability, phase-routing, frozen-policy, LIBERO
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

凍結VLA内部の文脈表現から速度を示す言語cueを読み出し、causal phase routerで進行段階へ割り当てる。段階に応じて公称移動コマンドを調整し、速度付きの追加実演や基盤VLAの速度用微調整なしで実行tempoを変える。LIBERO40課題とxArm6実機で検証した。

**主な貢献**

内部言語表現をprototype readoutと単調な段階遷移で物理速度へ接続。LIBEROの条件付きTempo Success Rate52.6→89.7%、全体Task &amp; Tempo成功48.8→82.0%、課題成功93.6→92.9%。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.09451v1 （III-A〜D読出し・router・動作調整、IV-A指標定義、IV-B〜F比較・ablation・実機）。限界: Tempo Success Rateは課題成功したrolloutの条件付き比較で、全試行の成功率ではない。2-eventは1度だけ前向きに切り替わる前提。routerは既存実演のphase境界注釈で訓練する。 arXivがリンクする公式projectは旧題名「From Language to Motion: Phase-Aware Tempo Control...」を使うが方法・指標・TempoBridgeが一致。Code (Coming Soon)の表示を確認したため2026-10-08時点code unavailable。重み・実装LICENSE提供は未確認。

### StairVLA: Stage-Aware Hierarchical Action Generation for Vision-Language-Action Models

- ID: `VLA-0165`
- Published: 2026-10-06
- Authors: Shangyuan Yuan; Xinda Qi; Yujiang Pu; Wenliang Guo; Xiaobo Tan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.07756) · [Code](https://github.com/Dicomsky/StairVLA) · [Project](https://dicomsky.github.io/projects/stairvla/)
- Tags: hierarchical-denoising, multi-rate-control, action-chunking, latency, LIBERO
- Model size: VLM backbone: Qwen3-VL-4B（simulation）/2B（real robot）；総数未確認
- Open-source: unknown
- Code / weights / license: available / unavailable / unknown

**概要（日本語）**

VLAのdenoising初期と後期で条件情報の役割が異なることを利用し、長い部分denoise済み軌跡を低頻度で生成・保持する。小型refinerが最新観測から局所チャンクを高頻度で仕上げ、重いVLA呼び出しを複数制御周期へ償却する。2基盤とシミュレーション・PiperX実機で評価した。

**主な貢献**

部分denoise済み行動を高位生成と低位観測補正のinterfaceにする。GR00T型LIBERO成功率96.5→97.8%、償却推論遅延115.0→44.2ms/チャンク。これは制御端から端の時間とは別。

**確認記録**

- Checked: 2026-10-08 · Review: needs-review
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.07756v1 （3.2〜3.4手法、4.2比較・視覚摂動、4.3分析・実機、5結論、Appendix C）。限界: 画像条件が変わるzero-shot camera摂動に敏感で、LIBERO-Plusの回復にはtarget-distribution微調整を用いる。論文間の遅延は測定範囲・hardwareが異なり絶対値の直接比較は不可。 公式repoの実装とREADME/NOTICEを確認。checkpoint配布・π-base stage2 configはTODO。 https://github.com/Dicomsky/StairVLA/blob/main/LICENSE （blob SHA 5f7f8f5d5a65be5ac50e55eaf7265d039ad49cdf）はMIT標題にrebase/commit維持の追加文、NOTICEにはNVIDIA由来file headerもある。具体的追補: 非標準追加文と各fileの適用ライセンスを確認しOSI承認実装と判断可能か解決する。現時点はlicense\_status/open\_source=unknown。

### When to Switch: Reliable Action-Chunk Extension for Vision-Language-Action Models

- ID: `VLA-0153`
- Published: 2026-10-05
- Authors: Seonghoon Yu; Dongwon Kim; HyungRok Jung; Yoonjae Baek; Byung-kwan Lee; Suha Kwak; Jeany Son
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.05719) · [Code](https://github.com/Seonghoon-Yu/RACE-VLA)
- Tags: RACE, action-chunking, transition-timing, flow-matching, inference-efficiency, π0.5
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

長い行動チャンクで増えるサブスキル切替時の誤差に着目する。補助的な1段denoisingで切替時刻のpriorを予測し、そのpriorで本体の行動生成を条件付けるRACEを提案する。

**主な貢献**

VLABench・RoboCasa-H50・LIBEROで同じチャンク長の微調整を上回る。実機の50試行では20行動を実行するRACEが66%、同長の微調整が48%。短い5行動の微調整に対してidle timeは2.11秒から0.41秒へ減った。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。初稿 2026-10-05 03:07:36 UTC、改訂なし。本文 https://arxiv.org/html/2610.05719v1 の§3–4.5、Appendix Fを選択読解。実機の時間は成功試行平均で、全体完了時間の改善は小さい。非常に長いopen-loop実行の誤差は残り、H\_exec=40ではbaselineを下回る。要旨のコード公開記述に対し、公式repoはmedia/READMEのみでCode will be released soonと明示。重み・実装ライセンスは未確認。

### Vela: Scaling Vision-Language-Action Models with Adaptive Action Curve Parametrization

- ID: `VLA-0151`
- Published: 2026-10-04
- Authors: Yifan Li; Jiaxu Wang; Dongming Wu; Yicheng Jiang; Ryan Ji; Xiangyu Yue; Yanwei Fu
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.05230) · [Project](https://clementine24.github.io/Vela/)
- Tags: Vela, B-spline, adaptive-horizon, trajectory-space, cross-embodiment, flow-matching
- Model size: 3B VLM + 300M action expert
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

固定12個のB-spline制御点と状況依存の予測期間を同時に生成するVLA。noiseを較正した適合基準で動作ごとの教師期間を選び、26次元の共通動作表現で多様なロボットデータを軌跡空間へ事前学習する。

**主な貢献**

LIBERO-X平均成功45.3%（π0.5は39.3%）、EBench成功49.7%/進捗Score66を報告。実機調理67.5%、千切り87.5%は各4段階の平均成功で、全タスク完遂率ではない。同じπ0.5初期値の軌跡post-training版も比較した。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文前にcanonical arXiv/DOIと正規化/類似タイトルをscripts/validate\_csv.py --candidateで照合し一致なし。書誌/履歴 https://arxiv.org/abs/2610.05230 : v1 2026-10-04 13:50:59 UTC、改訂なし。HTML https://arxiv.org/html/2610.05230v1 の§3/4、App.B/C/D/Eを選読。40,000時間は公開約20,000時間と私有約20,000時間で、π0.5との事前学習条件は同一ではない。LIBERO-X各課題10rollout、EBench510episode。π0.5基準は10step、Vela最大25stepで、同一初期値post-trainingとcap変更ablationも提示。実機各subtask10trial。全ての個別課題で最良ではなく、固定制御点数・大規模backboneへの拡張は未評価。公式projectはCode Coming soon、実装unavailable。重み・実装licenseは未確認unknown、論文CC BY4.0から推定しない。PDF未取得。

### CHASE-VLA: Post-Training Quantization Framework for Vision-Language-Action Models with Chunk-Aware Scale Estimation

- ID: `VLA-0144`
- Published: 2026-10-02
- Authors: Jin Hyun; Jung Gyu Min; Gyuhyun Jung; Youngjoo Lee
- Venue: ACCV 2026 (accepted; arXiv comments)
- Links: [Paper](https://arxiv.org/abs/2610.02666)
- Tags: quantization, post-training, action-chunk, efficient-inference
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

前回生成した行動chunk全体とdenoising段階群から活性化の量子化scaleを予測するVLA向けPTQ。実行済みprefixに加えて未実行suffixも因果的な行動文脈として使い、繰り返し呼ばれる行動expertのMLP・attention線形層をW4A4化する。

**主な貢献**

π0.5でW4A4後もLIBERO平均97.3%（FP16 97.1%）を維持。対象行動expert線形層の重み保存量を73.4%、chunk単位memory trafficを約71%削減。A100・batch 1で行動expert latencyをπ0.5で21.8%、GR00T N1.6で12.7%削減した。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- identity照合一致なし。v1: https://arxiv.org/abs/2610.02666 (2026-10-02 01:34:55 UTC、改訂なし)。ACCV 2026受理はarXiv commentsの著者申告、会議側未確認。HTML §3/4/5選読: https://arxiv.org/html/2610.02666v1 。3方策をLIBERO4suite各task20episodeで評価。節4.4の73.4%は量子化対象AE線形層の保存量、約71%はsingle-chunk trafficでありVLA全体の削減率ではない。latencyはA100 batch1のAEのみ、実機検証は確認できず。abs/HTMLと手法名code検索で公式実装・重み・project・実装ライセンス未確認、unknownを保持。PDFファイル未保存。

### WBAG: A Whole-Body and Attached-Geometry Safety Framework for Vision-Language-Action Manipulation

- ID: `VLA-0134`
- Published: 2026-10-01
- Authors: Samuel Zhen; Siwon Jo; Yanze Zhang; Wenhao Luo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.01083)
- Tags: safety-filter, whole-body, attached-geometry, control-barrier-function
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボット全身と把持物の形状をまとめた安全集合を構成し、VLAの運動指令をCBF-QPで小さく修正する推論時安全フィルター。把持の有無で保護対象を切り替え、グリッパ指令は維持する。

**主な貢献**

Bernstein多項式距離場による幾何制約を操作空間へ写像。SafeLIBEROの1600シミュレーション試行でScene Safety 97.38%、Safe Success 59.38%を報告するが、理想的な固定把持モードの保証と近似・緩和付き実装は区別される。

**確認記録**

- Checked: 2026-10-02 · Review: verified
- arXiv初稿・著者・arXiv DOIを確認。HTML https://arxiv.org/html/2610.01083v1 のIII–IV節、V節、結論の限界を読んだ。評価はシミュレータ由来の対象物役割情報を利用し、実機安全保証ではない。本文の公開リンクと対象タイトル検索で公式実装・重み・実装ライセンスを確認できずunknown。PDF未取得、正確なPDF href未抽出のためpdf\_urlは空欄。

### ChunkTrust: Adapting Execution Horizons for Robot Policies with Action-Expert Evidence

- ID: `VLA-0199`
- Published: 2026-09-30
- Authors: Fanding Huang; Jingyan Jiang; Shifeng Bao; Mingkang Pu; Shiwei Li; Jing Xu; Shijia Xu; Guanbo Huang; Chenghao Gu; Yuzhi Huang; Chenxin Li; Faisal Nadeem Khan; Huan Yang; Yan Wang; Cheng Chi; Zhi Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.39754) · [PDF](https://arxiv.org/pdf/2609.39754) · [Code](https://github.com/hf618/ChunkTrust) · [Project](https://hf618.github.io/ChunkTrust.github.io/)
- Tags: ChunkTrust, adaptive-execution-horizon, AHS, QHA, Beta-memory, frozen-policy, RoboTwin-2.0, RoboCasa, reproduction-gap
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

凍結したロボット方策のaction chunkから何ステップ実行して再観測するかを選ぶ。学習不要のAHSは生成traceの周波数安定性と実行履歴との連続性を組み合わせ、Beta memoryでepisode内のhorizon選好を更新する。任意のQHAはcontext依存の事前分布を学ぶ。

**主な貢献**

生成した行動値を変更せず、現在のaction-expert evidence、忘却付きepisode内記憶、任意の学習済みpriorを統合して実行prefix長を選択する。再計画時のhorizon推定として設計し、基底方策の再学習を必要としない。

**確認記録**

- Checked: 2026-10-12 · Review: needs-review
- arXiv v1 2026-09-30書誌、Sec.3–5とAppendix A/D/Gを選読。RoboTwin 50-taskの56.70→63.50% aggregateは公開記録と一致するがfresh rerunではなくpairing fallbackもある。実機4 taskは各method/task 15 rolloutのnormalized process scoreで成功率と区別。生成traceアクセスが必要で選択prefix途中の新たな外乱を検出せず、全task改善やepisode総時間短縮は保証しない。原著MIT LICENSE全文とsrc/chunktrustの公開実装を確認: https://github.com/hf618/ChunkTrust/blob/main/LICENSE 。公式HF https://huggingface.co/Niugan/ChunkTrust のmodel cardと著者catalogが固定revision/SHA256付きQHA-only releaseを宣言することを確認。2026-10-12に固定revision ce2f5cb6a297d960297c0f700eaa6eced283bf2eの公式HF tree APIでQHA-only checkpointを確認し、ocdbt.process\_0/d/d608dfcbedc812fe6033eefa792809e4（7,095,429 bytes、LFS SHA256 01835116edb2402f937f7ac42f4feebf143c82537f784823a497b5d6ae6bc9a7）の公開file metadataを確認したためweights\_status=available。https://huggingface.co/Niugan/ChunkTrust/tree/ce2f5cb6a297d960297c0f700eaa6eced283bf2e/checkpoints/qha\_pi05\_heldout6\_step10000 。QHA単独はVLAでなく対応base必須、重み条件はMIT実装と別。重み未download/実行。公式audit https://github.com/hf618/ChunkTrust/blob/main/docs/reproducibility.md はRoboCasa pi0.5 Base 42.08（論文40.08）、held-out AHS+QHA 41.25（論文42.75）との未解決差、およびeight-task QHA結果とcheckpoint対応未解決を明記。差のあるheadline数値をsummaryには採用せずneeds-review。

### Spike-driven Vision-Language-Action Model

- ID: `VLA-0126`
- Published: 2026-09-30
- Authors: Shuai Wang; Malu Zhang; Mingquan Liu; Weihui Dai; Dehao Zhang; Jieyuan Zhang; Yimeng Shan; Zijian Zhou; Yang Yang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.39514)
- Tags: spiking-neural-network, neuromorphic, efficiency, action-chunking
- Model size: 0.15B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

スパイキング視覚・言語エンコーダー、疎な多勝者融合、スパイキング行動チャンクTransformerを組み合わせたVLA。LIBEROとMeta-Worldで小規模モデルの操作性能と計算量を評価する。

**主な貢献**

直接エンドツーエンド学習できるスパイク駆動VLAを提案し、0.15Bパラメーターで操作方策を構成。エネルギーは演算ベースの推定値で、実測電力や実機汎化の証拠と区別する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. Primary HTML https://arxiv.org/html/2609.39514v1 Tables 1–2 verify 0.15B and estimated energy; §5 uses simulation benchmarks. No author-owned project/code/license or weights verified. Paper text and Table 3 disagree on LIBERO-Plus aggregate (53.2% versus 54.9%), so that metric is deliberately omitted. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### Toward Real-Time VLAs: Stage-Aware Two-Step Flow Denoising and System-Level Evaluation

- ID: `VLA-0125`
- Published: 2026-09-30
- Authors: Di Wu; Rongtian Shen; Ping Liu; Yan Shen; Zhenhan Yin; Shun Zuo; Xuhua Chen; He Zheng; Lingfeng Zhang; Jianglin Zhang; Tao Zhang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.39822) · [Code](https://github.com/MagiclabRobotics/Inference) · [Project](https://embodied.magiclab.top/works/inference/index.html)
- Tags: real-time, flow-matching, latency, distributed-runtime
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

VLA推論と物理ロボット実行の時間差を端から端まで測定し、流れ場の段階差に基づく2段階ノイズ除去を提案する。推論・行動公開・制御を独立周期で動かす実時間フレームワークを評価。

**主な貢献**

10ステップを非一様な2ステップへ削減し、論文のモデル推論時間を61.557msから21.956msへ短縮。双腕衣服折り畳みで6実行方式を共通条件で比較。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. arXiv comments directly link official project and GitHub. Actual client/server/scripts/tests present; README reports source release 2026-09-30, identifies Apache License 2.0, and GitHub shows Apache-2.0. Root LICENSE content independently read via GitHub connector and confirmed Apache-2.0: https://github.com/MagiclabRobotics/Inference/blob/main/LICENSE . Runtime supports external checkpoints, but paper-specific weights download unverified. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### Quantile Head for Vision-Language-Action Models

- ID: `VLA-0159`
- Published: 2026-09-28
- Authors: Xuan Wang; Yinan Wu; Haoran Duan; Jungong Han
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.34061) · [Code](https://github.com/xwangrs/Quantile-Head-for-VLA)
- Tags: Quantile-Head, single-pass, quantile-regression, median-policy, action-distribution, π0.5
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

中央値と正のgapから順序付きの周辺行動quantileを1回のforwardで予測し、masked pinball lossで共同学習する。凍結VLMへlearnable promptを加え、標準では中央値、任意ではquantile samplingで行動を生成する。

**主な貢献**

中央値方策はLIBERO平均99.3%、LIBERO-Pro 60.2%、LIBERO-Plus zero-shot 87.1%、実機2課題平均75.0%を報告。近傍quantileがcalibratedでgap固定などの局所条件下で、中央値更新の分散低下を解析する。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。初稿 2026-09-28 00:40:10 UTC、改訂なし。本文 https://arxiv.org/html/2609.34061v1 の§3–5とAppendix Aを選択読解。外部baselineは元の評価protocolを保持。周辺分布のquantileだけでjoint dependenceは特定せず、samplingの改善は課題依存。公式repoのmodeling\_quantile\_head.py実装とApache-2.0 LICENSEを別確認: https://github.com/xwangrs/Quantile-Head-for-VLA/blob/main/LICENSE 。専用学習済み重みの配布先は未確認。

### TAO-DA: Towards Autonomous Operation--A Dual-Arm Vision-Language-Action Model for Coordinated Manipulation

- ID: `VLA-0158`
- Published: 2026-09-27
- Authors: Yongsheng Zhao; Han Gao; Baoping Cheng; Jingyao Tang; Dian Zhou; Deng Liang; Ji Ge; Xuanzhang Wen; Lei Zhao; Ye Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.33197)
- Tags: TAO-DA, dual-arm-expert, intent-routing, bimanual, task-progress, humanoid
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

共有Eagle-2.5-VLの表現に、腕別の独立action towerと動作する腕を決めるroutingを接続する。明示的な腕指定は規則で解析し、曖昧な指示は学習multimodal分類器で補い、進捗予測で切替を安定させる。

**主な貢献**

AGIBOT G1の実機デモ9,080軌跡で学習し、単腕5課題の平均成功率88.4%、双腕茶作業100%、机上整理95%を報告。独立towerはinactive-arm proprioception摂動への予測誤差感度を下げた。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。初稿 2026-09-27 04:32:11 UTC、改訂なし。本文 https://arxiv.org/html/2609.33197v1 の§III–IV-Gを選択読解。tower比較はparameter-matchedではなく、routingの成功率への効果は独立ablation未実施。進捗はsemantic completionでなく正規化trajectory時刻で教師付け。腕役割転移は少数定性的試行。6台の統合restaurant成功92.08%は全システムの値で、TAO-DA単体とは区別。公式実装・重み・ライセンスは未確認。

### Direction-Scale Decomposition in Action Representation: Rethinking What to Tokenize for Vision-Language-Action Models

- ID: `VLA-0119`
- Published: 2026-09-24 · Updated: 2026-09-24
- Authors: Yufei Duan; Hang Yin; Alberta Longhini; Chao Tang; Danica Kragic
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.28865) · [PDF](https://arxiv.org/pdf/2609.28865) · [Project](https://vla-dsd.github.io/)
- Tags: DSD, action-representation, direction-scale-decomposition, tokenization, mixed-dataset
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

位置・回転の増分を方向と大きさへ分解してからトークン化するDSDを提案。速度やデータセットごとの正規化による表現の変化を抑え、BINとB-spline tokenizerで単一・混合データと実機の効果を評価した。

**主な貢献**

動作の幾何学的方向と振幅を別チャネルに保ち、トークン化前の表現設計を改善。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。一次arXivと公式projectのHTMLを確認。公式projectに実装・checkpointリンクを確認できず、release/licenseはunknown。

### Decoupled Early Exits for Task-Dependent Compute Allocation in Flow-Matching VLAs

- ID: `VLA-0118`
- Published: 2026-09-24 · Updated: 2026-09-29
- Authors: Riccardo Andrea Izzo; Rimvydas Rubavicius; Gianluca Bardaro; Subramanian Ramamoorthy; Matteo Matteucci; Alessandro Suglia
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.29382) · [PDF](https://arxiv.org/pdf/2609.29382) · [Code](https://github.com/esgi-research-group/ee-vla)
- Tags: early-exit, compute-allocation, flow-matching, KV-cache-synthesis, SmolVLA, π0.5
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

flow-matching VLAのVLM深さ、action expert深さ、denoising回数を独立に調整する。中間層のExit Transformerを最終表現へ蒸留し、飛ばしたVLM層のKV cacheを合成してexpertとの深さの結合を解く。

**主な貢献**

三つの計算軸の分離とKV cache synthesisにより、タスクごとの性能・FLOPs・遅延のtrade-offを制御。

**確認記録**

- Checked: 2026-10-04 · Review: needs-review
- 書誌・初稿2026-09-24・v2改訂2026-09-29・要旨をarXivで再確認。2026-10-04確認時、公式repoは公開閲覧可能だがmain 5b29eec62f67a817ed1543e6c31752b609a9dda7（2026-09-28）はREADMEのみ。source codeとdatasetは論文出版後に公開予定と明記され、実装・重み・実装ライセンスは未確認。以前の404記載を現在の状態へ修正し、論文の公開記載との不整合はneeds-reviewに保持。次回は実装releaseとLICENSEを独立再確認する。Oct3–4 UTCの新commit/releaseなし。 https://arxiv.org/html/2609.29382v2 ; https://github.com/esgi-research-group/ee-vla/blob/main/README.md

### Opt2VLA: Force-Aware Vision-Language-Action for Contact-Rich Humanoid Whole-Body Manipulation

- ID: `VLA-0120`
- Published: 2026-09-21 · Updated: 2026-09-21
- Authors: Fukang Liu; Yipu Chen; Jaehwi Jang; Danfei Xu; Zsolt Kira; Ye Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.23968) · [PDF](https://arxiv.org/pdf/2609.23968) · [Project](https://opt2vla.github.io/)
- Tags: Opt2VLA, force-conditioning, humanoid, whole-body-control, trajectory-optimization
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

接触の多いヒューマノイド操作で、VLAが幾何的動作目標と接触力参照を同時に予測する。力を明示した全身軌道最適化で教師を作り、task-specificなRL全身制御器が動作と力を追従する。

**主な貢献**

言語から接触力への明示的なVLA-to-controllerインターフェースと、物理整合性のある力・トルク教師。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公式projectのCodeボタンは同ページ内placeholderで公開実装先なし。実装の公開・ライセンスは未確認、重みはunknown。

### A Sim-to-Real Integration Pipeline for Training and Deployment of Chunk-Based VLA Manipulation Policies

- ID: `VLA-0263`
- Published: 2026-09-18
- Authors: Kappel, Mathilde; Grislain, Clémence; Chetouani, Mohamed; Sigaud, Olivier; Annabi, Louis; Amar, Fa\\"ız Ben; Doncieux, Stéphane; Khoramshahi, Mahdi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.21817) · [PDF](https://arxiv.org/pdf/2609.21817)
- Tags: sim-to-real, action-chunk, paired-replay, ROS2
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

シミュレータのチャンク化された操作を実機に再生し、同じスタックで収録と学習済み方策の閉ループ評価を行う。

**主な貢献**

ペアになった計画軌跡と実測を使い、再生可能性と学習方策の性能を別々に評価できるようにする。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 §III–IV。Frankaの立方体押しの開ループ再生200/200、収録から学習した方策の別条件の閉ループ評価6/20。幾何誤差は時刻ずれを評価しない。論文が示す https://gitlab.isir.upmc.fr/kappel/sim2real\_public\_chunk\_control とデータ配布の取得・ライセンスは未確認。

### VLPSA: Vision-Language-Poisson-Safe Actions for Full-Body Safety of Learned Policies

- ID: `VLA-0132`
- Published: 2026-09-18
- Authors: Meg Wilkinson; Emily Fourney; Joel W. Burdick; Aaron D. Ames
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.22462)
- Tags: safety-filter, control-barrier-function, full-body, collision-avoidance
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLAを再学習せず、知覚から生成するPoisson安全関数とCBF-QPでロボット全身および把持物の衝突回避を制約するVLPSA。複数解像度を組み合わせて実時間実行を目指す。

**主な貢献**

把持物を最終リンクの延長として安全制約へ含め、SafeLIBEROとFranka FR3の動的障害物環境で評価。安全保証は知覚・障害物速度・到達可能性等の仮定付き。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. Primary HTML https://arxiv.org/html/2609.22462v1 checked; no official implementation/license or weights verified. §IV-C5 explicitly states sensing/update-delay and robot velocity limitations; reported 91.2% collision avoidance is benchmark evidence, not unconditional real-world safety. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### SkipVLA: Skipping VLA Steps with Classical Planning for Fast Robot Manipulation

- ID: `VLA-0129`
- Published: 2026-09-17 · Updated: 2026-09-18
- Authors: Kaivalya Agrawal; Md Ashiqur Rahman; Raymond A. Yeh; Zachary Kingston
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.20648)
- Tags: classical-motion-planning, hybrid-control, efficiency, frozen-backbone
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

接触を要する操作だけをVLAに任せ、自由空間の移動を古典的な衝突回避プランナーで行うSkipVLA。凍結VLMの特徴からプランナー目標姿勢を予測する。

**主な貢献**

全区間で重い方策推論を繰り返さず、既存VLAの知識から目標予測器を学習。3VLA・13LIBEROタスクとYAM実機で、同程度の成功率のまま最大2.5倍の実行高速化を報告。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv exact v1/v2 submission dates verified; one identity. Primary HTML https://arxiv.org/html/2609.20648v2 checked; no official implementation/license or trained weights verified. Category is vla/action-system1 with hybrid-control tag: a classical planner alone is not inferred to be an LLM agent. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### Catch Me If You Can: Real-Time Feedback Denoising for Responsive VLAs

- ID: `VLA-0121`
- Published: 2026-09-17 · Updated: 2026-09-17
- Authors: Yiheng Ji; Xingru Zhou; Luis Sentis; Mingyo Seo
- Venue: CoRL 2026
- Links: [Paper](https://arxiv.org/abs/2609.21022) · [PDF](https://arxiv.org/pdf/2609.21022) · [Code](https://github.com/jidaxian010/VLA-Feedback-release) · [Project](https://vla-feedback.github.io/)
- Tags: VLA-Feedback, real-time-feedback, two-timescale-control, feedback-denoising, dynamic-manipulation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

低頻度のVLA拡散計画と高頻度の視覚feedbackを分ける。動作列の最後のdenoisingを軽量feedbackインターフェースとして残し、各動作を最新観測で補正して、動く物体への追従を改善する。

**主な貢献**

全VLMを再推論せずに動作チャンク内へ視覚feedbackを挿入する、最終denoising-stepの再利用。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。実装Apache-2.0。公開はsimulation checkpoint cp\_sim\_obs/cp\_libero\_obs: https://huggingface.co/jidaxian010/vla-feedback-sim 。実機重み公開とは区別。 Code license: Apache-2.0; https://github.com/jidaxian010/VLA-Feedback-release/blob/main/LICENSE.

### Action Chunk Scheduling for Batched Robot Policy Serving

- ID: `VLA-0244`
- Published: 2026-07-31
- Authors: Rohan Bansal; David He; Nadun Ranawaka Arachchige; Zhenyang Chen; Soobum Kim; Kexin Rong; Danfei Xu
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2608.00337) · [PDF](https://arxiv.org/pdf/2608.00337) · [Code](https://github.com/GaTech-RL2/armory) · [Project](https://gatech-rl2.github.io/actionchunkscheduling/)
- Tags: supporting-foundation, Armory, policy-serving, multi-robot, action-chunk-scheduling, latency
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

既存のロボット方策を共有GPUから配信する基盤研究。各機の行動バッファを見ながら推論要求をまとめ、ロボットが次の行動を待つ時間と処理量の配分を調整する。

**主な貢献**

将来の行動バッファを先読みし、消費速度や優先度が異なるロボットの推論をスケジュールする。PiPER 10台・L40S 1枚で動的課題1台と静的課題9台の場合、重み5の先読みは98.67件/分、EDFは83.00件/分。静的側の行動待ち割合は増加し、均質な設定では利益が限定的。

**確認記録**

- Checked: 2026-11-22 · Review: verified
- v1のみ、差分対象期間外の支援基盤枠。https://arxiv.org/html/2608.00337v1 §5・表5を確認。著者の実機測定、各条件1分×3シード。新規方策ではない。公開コードApache-2.0: https://github.com/GaTech-RL2/armory/blob/main/LICENSE 。公開mockは実機評価系と同一ではなく、実験固有チェックポイントは未確認。

### SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics

- ID: `VLA-0108`
- Published: 2025-06-02 · Updated: 2025-06-02
- Authors: Mustafa Shukor; Dana Aubakirova; Francesco Capuano; Pepijn Kooijmans; Steven Palma; Adil Zouitine; Michel Aractingi; Caroline Pascal; Martino Russi; Andres Marafioti; Simon Alibert; Matthieu Cord; Thomas Wolf; Remi Cadene
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2506.01844) · [PDF](https://arxiv.org/pdf/2506.01844) · [Code](https://github.com/huggingface/lerobot) · [Project](https://huggingface.co/lerobot/smolvla_base)
- Tags: SmolVLA, efficient-inference, asynchronous-control, community-data, flow-matching
- Model size: 450M (main model; ~100M action expert)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

小型VLMとflow-matching action expertを組み合わせ、低価格ロボットのコミュニティデータで学習。観測・推論と動作実行を非同期化し、推論待ちによる反応遅延を減らす。シミュレーションと実機で大規模VLAとの比較を行った。

**主な貢献**

VLM層・視覚トークン削減、交互のcross/self-attention、非同期実行を統合する低計算量VLA。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。一次本文§4.3で規模を確認。重みApache-2.0: https://huggingface.co/lerobot/smolvla\_base Code license: Apache-2.0; https://github.com/huggingface/lerobot/blob/main/LICENSE.

### GR00T N1: An Open Foundation Model for Generalist Humanoid Robots

- ID: `VLA-0109`
- Published: 2025-03-18 · Updated: 2025-03-27
- Authors: NVIDIA; Johan Bjorck; Fernando Castañeda; Nikita Cherniadev; Xingye Da; Runyu Ding; Linxi "Jim" Fan; Yu Fang; Dieter Fox; Fengyuan Hu; Spencer Huang; Joel Jang; Zhenyu Jiang; Jan Kautz; Kaushil Kundalia; Lawrence Lao; Zhiqi Li; Zongyu Lin; Kevin Lin; Guilin Liu; Edith Llontop; Loic Magne; Ajay Mandlekar; Avnish Narayan; Soroush Nasiriany; Scott Reed; You Liang Tan; Guanzhi Wang; Zu Wang; Jing Wang; Qi Wang; Jiannan Xiang; Yuqi Xie; Yinzhen Xu; Zhenjia Xu; Seonghyeon Ye; Zhiding Yu; Ao Zhang; Hao Zhang; Yizhou Zhao; Ruijie Zheng; Yuke Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2503.14734) · [PDF](https://arxiv.org/pdf/2503.14734) · [Code](https://github.com/NVIDIA/Isaac-GR00T) · [Project](https://developer.nvidia.com/isaac/gr00t)
- Tags: GR00T-N1, humanoid, dual-system, flow-matching, synthetic-data
- Model size: 2B (GR00T-N1-2B checkpoint)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

ヒューマノイド向けの汎用VLA。視覚言語モジュールと拡散Transformer行動モジュールを密に結合し、実機・人間動画・合成データを混ぜて学習。異なる身体のシミュレーションと実機双腕操作でデータ効率を評価した。

**主な貢献**

意味解釈と連続運動生成のdual-system構成を、異種データの共同学習で汎用ヒューマノイド制御へ展開。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。コードApache-2.0。重みは別のNVIDIAライセンス: https://huggingface.co/nvidia/GR00T-N1-2B 。open\_source判定はコードのみ。 Code license: Apache-2.0; https://github.com/NVIDIA/Isaac-GR00T/blob/main/LICENSE.

### FAST: Efficient Action Tokenization for Vision-Language-Action Models

- ID: `VLA-0112`
- Published: 2025-01-16 · Updated: 2025-01-16
- Authors: Karl Pertsch; Kyle Stachowicz; Brian Ichter; Danny Driess; Suraj Nair; Quan Vuong; Oier Mees; Chelsea Finn; Sergey Levine
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2501.09747) · [PDF](https://arxiv.org/pdf/2501.09747) · [Code](https://huggingface.co/physical-intelligence/fast) · [Project](https://www.pi.website/research/fast)
- Tags: FAST, action-tokenization, discrete-cosine-transform, compression, autoregressive-VLA
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

動作を次元・時刻ごとにビン分割すると高周波で器用な動作が学びにくい問題を検討。離散コサイン変換と圧縮を使うFASTで動作列をトークン化し、100万動作列から学習した汎用tokenizer FAST+を公開した。

**主な貢献**

周波数空間で行動列を圧縮して自己回帰VLAの離散表現を効率化するFASTと汎用FAST+。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。Hugging Faceにprocessorのソースと学習済みtokenizer。Apache-2.0: https://huggingface.co/physical-intelligence/fast 。weights\_statusはtokenizer artifactの公開を示す。

### π0: A Vision-Language-Action Flow Model for General Robot Control

- ID: `VLA-0106`
- Published: 2024-10-31 · Updated: 2026-01-08
- Authors: Kevin Black; Noah Brown; Danny Driess; Adnan Esmail; Michael Equi; Chelsea Finn; Niccolo Fusai; Lachy Groom; Karol Hausman; Brian Ichter; Szymon Jakubczak; Tim Jones; Liyiming Ke; Sergey Levine; Adrian Li-Bell; Mohith Mothukuri; Suraj Nair; Karl Pertsch; Lucy Xiaoyang Shi; James Tanner; Quan Vuong; Anna Walling; Haohuan Wang; Ury Zhilinsky
- Venue: RSS 2025
- Links: [Paper](https://arxiv.org/abs/2410.24164) · [PDF](https://arxiv.org/pdf/2410.24164) · [Code](https://github.com/Physical-Intelligence/openpi) · [Project](https://physicalintelligence.company/blog/pi0)
- Tags: π0, flow-matching, generalist-policy, dexterous-manipulation, action-chunking
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

事前学習VLMへflow-matchingの行動生成器を接続し、複数の単腕・双腕・移動ロボットのデータで学習。ゼロショット制御、言語指示への追従、新スキルへの微調整を多様な器用さの必要なタスクで検証した。

**主な貢献**

Web由来の意味表現を維持するVLMと、高周波の連続行動チャンクを生成するflow expertの統合。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。arXiv v4コメントにRSS 2025。公式READMEにpi0\_baseと実機タスク別checkpoint。https://github.com/Physical-Intelligence/openpi\#model-checkpoints Code license: Apache-2.0; https://github.com/Physical-Intelligence/openpi/blob/main/LICENSE.

### RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation

- ID: `VLA-0114`
- Published: 2024-10-10 · Updated: 2025-03-01
- Authors: Songming Liu; Lingxuan Wu; Bangguo Li; Hengkai Tan; Huayu Chen; Zhengyi Wang; Ke Xu; Hang Su; Jun Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2410.07864) · [PDF](https://arxiv.org/pdf/2410.07864) · [Code](https://github.com/thu-ml/RoboticsDiffusionTransformer) · [Project](https://rdt-robotics.github.io/rdt-robotics/)
- Tags: RDT-1B, diffusion-transformer, bimanual, unified-action-space, cross-embodiment
- Model size: 1.2B (main diffusion model)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

双腕操作の多峰性とデータ不足に対応する大規模diffusion方策。物理的意味を維持する統一行動空間で異なるロボットのデータを混ぜ、双腕データで微調整して実機の器用さ・未知物体・少数デモ適応を検証した。

**主な貢献**

物理的に解釈可能な統一行動空間と、大規模Transformer拡散生成を組み合わせた双腕基盤方策。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。要旨・公式projectは1.2Bと記載。コード・重みMIT: https://github.com/thu-ml/RoboticsDiffusionTransformer\#license Code license: MIT; https://github.com/thu-ml/RoboticsDiffusionTransformer/blob/main/LICENSE.

### BAKU: An Efficient Transformer for Multi-Task Policy Learning

- ID: `VLA-0222`
- Published: 2024-06-11 · Updated: 2024-07-16
- Authors: Siddhant Haldar; Zhuoran Peng; Lerrel Pinto
- Venue: NeurIPS 2024
- Links: [Paper](https://arxiv.org/abs/2406.07539) · [PDF](https://arxiv.org/pdf/2406.07539) · [Code](https://github.com/siddhanthaldar/BAKU) · [Project](https://baku-robot.github.io/)
- Tags: BAKU, multi-task-imitation, action-chunking, supporting-foundation
- Model size: 約10M（本文3.4の構成）
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

多タスク模倣学習の支援的基盤。視覚・自己受容感覚・タスク指示を観測trunkで統合し、独立した行動headからaction chunkを出力する小型方策を研究する。

**主な貢献**

FiLM条件付き視覚encoder、交換可能な行動head、action chunkingの組合せを比較・分析する。129のシミュレーション課題と30の実機課題で評価し、構成要素の効果を検証する。

**確認記録**

- Checked: 2026-10-18 · Review: needs-review
- 直近窓より前の基礎研究補充。arXiv履歴v1 2024-06-11、v2 2024-07-16。本文 https://arxiv.org/html/2406.07539v2 の3節と公式projectを選択確認。本文取得前にcanonical arXiv・10.48550/arXiv DOI alias・正規化/近似題名を既存351件と照合し一致なし。公式repoの実装とLICENSE全文（MIT、copyright 2025 Siddhant Haldar）確認。依存物は別条件。方策重みの公開fileと適用条件は未確認のためunknown。needs-review: checkpointの個別確認と実行再現。 確認時code HEAD 47e367059191de30ac4b6353ff5615fdef11d8c5、LICENSE blob 914accafb71fb6ae80a37896f7f8ad31136c3e92。

### Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware

- ID: `VLA-0110`
- Published: 2023-04-23 · Updated: 2023-04-23
- Authors: Tony Z. Zhao; Vikash Kumar; Sergey Levine; Chelsea Finn
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2304.13705) · [PDF](https://arxiv.org/pdf/2304.13705) · [Code](https://github.com/tonyzhaozh/act) · [Project](https://tonyzhaozh.github.io/aloha/)
- Tags: ACT, action-chunking, imitation-learning, bimanual, baseline, non-language-policy
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

低価格の双腕装置とテレオペレーションで集めたデモから、細かな実機操作を学ぶ。ACTは動作列をまとめて予測する生成モデルを使い、逐次模倣の誤差蓄積や人間デモの非定常性を抑える。

**主な貢献**

Action Chunking with Transformersによる動作列予測と時間的アンサンブル。VLAの比較基盤となる非言語条件付き方策。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。言語条件付きVLAではなく、ユーザー指定の主要action-policy先行研究として収録。 Code license: MIT; https://github.com/tonyzhaozh/act/blob/main/LICENSE.

### Diffusion Policy: Visuomotor Policy Learning via Action Diffusion

- ID: `VLA-0111`
- Published: 2023-03-07 · Updated: 2024-03-14
- Authors: Cheng Chi; Zhenjia Xu; Siyuan Feng; Eric Cousineau; Yilun Du; Benjamin Burchfiel; Russ Tedrake; Shuran Song
- Venue: RSS 2023; journal extension
- Links: [Paper](https://arxiv.org/abs/2303.04137) · [PDF](https://arxiv.org/pdf/2303.04137) · [Code](https://github.com/real-stanford/diffusion_policy) · [Project](https://diffusion-policy.cs.columbia.edu/)
- Tags: Diffusion-Policy, action-diffusion, receding-horizon, visuomotor, baseline
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

視覚条件付き方策を行動分布のdenoising diffusionとして表し、複数の妥当な動作や高次元行動を扱う。receding-horizon制御と時系列diffusion Transformerを組み合わせ、複数の操作ベンチマークと実機で評価した。

**主な貢献**

画像生成ではなく行動列へ拡散モデルを適用し、視覚条件と閉ループ再計画を統合。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。初稿は2023-03-07。arXiv v5はRSS 2023論文の拡張版。公式READMEに公開training outputs/checkpoints。 Code license: MIT; https://github.com/real-stanford/diffusion\_policy/blob/main/LICENSE.

### RT-1: Robotics Transformer for Real-World Control at Scale

- ID: `VLA-0101`
- Published: 2022-12-13 · Updated: 2023-08-11
- Authors: Anthony Brohan; Noah Brown; Justice Carbajal; Yevgen Chebotar; Joseph Dabis; Chelsea Finn; Keerthana Gopalakrishnan; Karol Hausman; Alex Herzog; Jasmine Hsu; Julian Ibarz; Brian Ichter; Alex Irpan; Tomas Jackson; Sally Jesmonth; Nikhil J Joshi; Ryan Julian; Dmitry Kalashnikov; Yuheng Kuang; Isabel Leal; Kuang-Huei Lee; Sergey Levine; Yao Lu; Utsav Malla; Deeksha Manjunath; Igor Mordatch; Ofir Nachum; Carolina Parada; Jodilyn Peralta; Emily Perez; Karl Pertsch; Jornell Quiambao; Kanishka Rao; Michael Ryoo; Grecia Salazar; Pannag Sanketi; Kevin Sayed; Jaspiar Singh; Sumedh Sontakke; Austin Stone; Clayton Tan; Huong Tran; Vincent Vanhoucke; Steve Vega; Quan Vuong; Fei Xia; Ted Xiao; Peng Xu; Sichun Xu; Tianhe Yu; Brianna Zitkovich
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2212.06817) · [PDF](https://arxiv.org/pdf/2212.06817) · [Code](https://github.com/google-research/robotics_transformer) · [Project](https://robotics-transformer1.github.io/)
- Tags: RT-1, generalist-policy, action-tokenization, real-robot, language-conditioned
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

画像履歴と自然言語指示から離散行動を予測するRobotics Transformerを提案。多様な実機デモを用い、未知タスク・物体・背景への汎化と異なるロボットの経験からの転移を検証した。

**主な貢献**

言語条件付きEfficientNet、TokenLearner、Transformerを接続し、大規模多タスク模倣学習を実機閉ループ制御へ展開。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公式READMEのtrained\_checkpointsに3種類のRT-1重み。https://github.com/google-research/robotics\_transformer\#using-trained-checkpoints Code license: Apache-2.0; https://github.com/google-research/robotics\_transformer/blob/master/LICENSE.

### Perceiver-Actor: A Multi-Task Transformer for Robotic Manipulation

- ID: `VLA-0190`
- Published: 2022-09-12 · Updated: 2022-11-11
- Authors: Mohit Shridhar; Lucas Manuelli; Dieter Fox
- Venue: CoRL 2022
- Links: [Paper](https://arxiv.org/abs/2209.05451) · [PDF](https://arxiv.org/pdf/2209.05451) · [Code](https://github.com/peract/peract) · [Project](https://peract.github.io/)
- Tags: PerAct, supporting-foundation, VLA-predecessor, voxel-action, Perceiver, language-conditioned-policy, behavior-cloning, 6-DoF
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

言語目標とRGB-Dのvoxel観測をPerceiverで符号化し、離散化した6-DoF pose・gripper・collision設定を検出する多タスク模倣学習。18のRLBench課題と7実機課題を評価し、予測した離散行動をmotion plannerで実行する。

**主な貢献**

観測と行動を共通のvoxel空間へ置く構造的priorにより、少数デモから多タスクの6-DoF操作を学習するVLA前史の手法。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- arXiv v1 2022-09-12/v2 2022-11-11、PMLR https://proceedings.mlr.press/v205/shridhar23a.html を確認（会議2022、proceedings公開2023）。HTML §§3–5/AppendixLを選読: https://arxiv.org/html/2209.05451v2 。18課題249variants、実機7課題18variantsを評価、広範な事前学習済みロボットfoundation modelではない。動的/器用な連続制御・未知物体汎化・履歴保持に制約、タスク終了にoracleを使用。公式repo実装/Apache-2.0全文とv1.0.0 releaseのuploaded 2048/512latents checkpoint assetsを確認: https://github.com/peract/peract/blob/main/LICENSE ; https://github.com/peract/peract/releases/tag/v1.0.0 。公開重みは18課題100demos/task版で、READMEは最終checkpointと最良task checkpointの違いを明記。重み未ダウンロード、独立した重みライセンスは未確認。

### A Generalist Agent

- ID: `VLA-0193`
- Published: 2022-05-12 · Updated: 2022-11-11
- Authors: Scott Reed; Konrad Żołna; Emilio Parisotto; Sergio Gómez Colmenarejo; Alexander Novikov; Gabriel Barth-Maron; Mai Giménez; Yury Sulsky; Jackie Kay; Jost Tobias Springenberg; Tom Eccles; Jake Bruce; Ali Razavi; Ashley Edwards; Nicolas Heess; Yutian Chen; Raia Hadsell; Oriol Vinyals; Mahyar Bordbar; Nando de Freitas
- Venue: TMLR 2022
- Links: [Paper](https://arxiv.org/abs/2205.06175) · [Project](https://deepmind.google/blog/a-generalist-agent/)
- Tags: Gato, supporting-foundation, generalist-policy, multimodal-token-sequence, multi-task, multi-embodiment, not-llm-orchestrator
- Model size: 1.18B main transformer; 79M/364M scaling variants
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像・文章・観測・行動をtoken列にそろえ、同じtransformerと重みでゲーム、画像記述、対話、実機ブロック積みを扱うGato。専門家データの教師あり学習から、文脈に応じて文章や身体ごとの行動を出力する。

**主な貢献**

異なるmodalitiesと行動空間を一つの自己回帰方策へ統合したgeneralist robot policyの基礎。実機での評価と少量デモによる新しい積み方への適応を示すが、対話とロボット操作の併存を言語指示の自由な実機groundingと同一視しない。

**確認記録**

- Checked: 2026-10-11 · Review: verified
- arXiv v1=2022-05-12/v3=2022-11-11とTMLR書誌を確認。https://arxiv.org/html/2205.06175v3 §1–3、実機適応§5.3–5.4を選読。分類は直接行動を出力する支援的基礎で、LLM tool orchestrationや学習した未来dynamicsを備えたHybridの実証ではない。公式blog/論文と公式組織対象のcode検索で原著実装・checkpoint・実装licenseを確認できずunknown。非公式Gato再実装を公式codeとして登録しない。短いcontextと限定的task分布を踏まえ、一般能力保証やAGIという解釈を加えない。PDF未取得。
