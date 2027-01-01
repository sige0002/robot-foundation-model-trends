<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# VLA · Vision–Language–Action / perception-representation

[← vla](README.md) · [CSV master](../papers.csv)

87 records · Published date 降順（同日 ID 降順）

### Splice: Vision-Language Models Share Perception, Not Reasoning

- ID: `VLA-0453`
- Published: 2026-12-31
- Authors: Qiang Zhou; Heng Zhang; Jingtong Hu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50862) · [PDF](https://arxiv.org/pdf/2612.50862)
- Tags: VLM, representation-transfer, video, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

異なる凍結VLM間で途中hidden stateを閉形式の線形写像で接続し、受け手は映像を直接見ずに動画QAを行う。

**主な貢献**

VSI-BenchとRoboMMEで8B受け手の映像による改善分79–97%を保持（層別KV転送34–72%）。認知の共有と時間推論の交換可能性を区別。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### Blind Drift: Visual Token Compression Pushes Video-LLMs Toward Answering Without Seeing

- ID: `VLA-0447`
- Published: 2026-12-31
- Authors: Kanghee Lee; JaeHyeong Bae; Seungmin Park; Seungjin Jung; Jongwon Choi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50011) · [PDF](https://arxiv.org/pdf/2612.50011)
- Tags: video-LLM, token-compression, visual-grounding, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画token圧縮で総正答率が維持されても映像なしモデルに解答が近づくBlind Driftを測定し、映像依存のtokenを選ぶ。

**主な貢献**

完全モデルのattention bias勾配を小型selectorに蒸留。映像が必要な問いに絞るMustSeeとQA/時間位置評価。ロボット成功は未評価。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### When to Resize, When to Prune? Training-Free Visual Token Compression via Rate-Distortion Routing and On-Manifold Selection

- ID: `VLA-0444`
- Published: 2026-12-31
- Authors: Rui Peng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49553) · [PDF](https://arxiv.org/pdf/2612.49553)
- Tags: token-compression, rate-distortion, VLM, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像のリサイズ歪みと特徴の有効rankから解像度変更とtoken削減を選択し、残すtokenをmedoid型に選ぶ訓練不要のVLM圧縮。

**主な貢献**

固定圧縮では微小物体や密な画像を失う問題を可変routingで扱い、Qwen3.5-9B/Qwen3-VL-4Bのベンチマークで同token数の比較を実施。ロボット行動評価ではない。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### When the Robot's Eye is Captured: Diagnosing and Suppressing Object-Anchored Visual Shortcuts in Deployed Robot Foundation Models

- ID: `VLA-0440`
- Published: 2026-12-30
- Authors: Xiyue Xu; Xuanhan Wang; Taotao Lu; Duo Peng; Pengpeng Zeng; Ying Cheng; Peng-Fei Zhang; Yinjie Lei; Jingkuan Song
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48454) · [PDF](https://arxiv.org/pdf/2612.48454)
- Tags: COPC, object-shortcut, attention, training-free
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

訓練中に頻出した接触物体へ注意が偏り、言語指定外の物体に引かれる問題を、意味矛盾する指示への反応と対象groundingで診断する。

**主な貢献**

指示に依存しないsaliencyを抑制し対象の根拠で再配分する学習不要プラグイン。VLA/WAMのsimと実機の検証を報告。任意の方策への効果保証ではない。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 要旨に論文と関係の確認できない自動リンク表記があり、プロジェクトとして登録しない。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### CR-VLA: Compression-Robust Vision-Language-Action Models for Remote Deployment

- ID: `VLA-0439`
- Published: 2026-12-30
- Authors: Chang Wu; Yuqi Zhu; Gang He; Jiahao Shi; Guancheng Quan; Kepeng Xu; Weiran Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48262) · [PDF](https://arxiv.org/pdf/2612.48262)
- Tags: CR-VLA, compression, remote-deployment, visual-adapter
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

帯域制約で圧縮された映像から圧縮条件の特徴を抽出し、VLMと行動expertの条件を調整する。

**主な貢献**

清浄画像と中間特徴を整合する補助学習と圧縮priorの注入を組合せ、異なる圧縮度での操作をsim・実機で評価。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### VisuoSelf: Embodied Self-Recognition via Visuomotor Contingencies

- ID: `VLA-0438`
- Published: 2026-12-30
- Authors: Yunfei Feng; Chunyi Li; Shengyu Guo; Rui Qing; Jianbo Zhang; Zicheng Zhang; Xiaohong Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48206) · [PDF](https://arxiv.org/pdf/2612.48206) · [Code](https://github.com/ImagineerFeng/VisuoSelf) · [Project](https://imagineerfeng.github.io/VisuoSelfPage/)
- Tags: VisuoSelf, self-recognition, visuomotor, benchmark
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

指令系列と観測により自分が操作する腕を他の腕から特定できるかを、視覚手掛かりの段階的除去と単独判定で検査する。

**主な貢献**

2592 simエピソード・27648ステップ、14 MLLMで比較。二択評価でよいモデルでも非自己腕単独を自己と受理する傾向。実機記録にも同傾向。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。公式プロジェクトの到達確認。公式repo 2d01c591f2b5：評価・生成コード確認。HF https://huggingface.co/datasets/ImagineerFeng/VisuoSelf にデータ（MITメタデータ）。データ・外部MLLM重みは別。 実装MIT https://github.com/ImagineerFeng/VisuoSelf/blob/2d01c591f2b5910c46ec57edcbca10939d948bf8/LICENSE 。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Robustness Margins for Local Visual Perturbations in Vision-Language-Action Policies with Flow Matching

- ID: `VLA-0434`
- Published: 2026-12-30
- Authors: Matthew H. Taylor; Hongzhan Yu; Sicun Gao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47505) · [PDF](https://arxiv.org/pdf/2612.47505)
- Tags: flow-matching, Jacobian, robustness, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚条件の微小摂動がflow matchingによりサンプルされる行動chunkの分布に与える変化を局所的に解析する。

**主な貢献**

摂動方向・大きさと条件Jacobianから分布変化の局所境界を導き、LIBEROで観測される変化と比較。下流タスク成功率の保証ではない。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 要旨の局所解析のみ。最悪ケースの大摂動や物理安全保証ではない。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### When and How to Apply Visual Instructions for Vision-Language-Action Models

- ID: `VLA-0431`
- Published: 2026-12-29
- Authors: Aleksander Wojsz; Franciszek Sobota; Marek Cygan; Markus Wulfmeier; Mateusz Wyszyński
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46896) · [PDF](https://arxiv.org/pdf/2612.46896)
- Tags: visual-instruction, marker, temporal-alignment
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

言語だけで曖昧な対象指示を視覚マーカーで補い、更新時期・遅延・形状・入力方法・カメラ選択を比較する。

**主な貢献**

観測ごとの更新が最初のframeのみより有効。秒単位遅延では静的マーカーより悪化し得る。3実機課題でも言語単独と比較。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### Visually Similar, Materially Different: A Dataset for Robot Material Discrimination and Manipulation

- ID: `VLA-0424`
- Published: 2026-12-29
- Authors: Jiahao Zhao; Chaofan Yang; Mingjun Yang; Bo Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45925) · [PDF](https://arxiv.org/pdf/2612.45925)
- Tags: material-discrimination, matched-pair, dataset
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

形状・色が近い素材の対象と位置を独立に入れ替え、視覚方策の素材識別を評価するRGBシミュレーションデータを設計する。

**主な貢献**

37課題群・7,400デモ。位置相関による正解と物性識別を分ける対応ペアで、反復選別や制約付き配置もカバーする。閉ループ性能は今後の評価。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### LongcheerVLA-1: Gaze-Regularized Cross-Tower Conditioning for Vision-Language-Action Pretraining

- ID: `VLA-0422`
- Published: 2026-12-29
- Authors: Guozhong Luo; Jun Zhang; Cheng Ge; Bing Shen; Lihui Cheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45830) · [PDF](https://arxiv.org/pdf/2612.45830)
- Tags: LongcheerVLA-1, gaze, cross-tower, flow-matching
- Model size: 4.70B
- Open-source: unknown
- Code / weights / license: unknown / available / unknown

**概要（日本語）**

指示段階ごとの注視ヒートマップを教師から学び、VLMの8層のキー・値を対応する行動expertへ提供する。

**主な貢献**

13,284時間の人・ロボットデモの事前学習、教師は推論時不要。LIBERO98.30%、RoboCasa Panda68.2%（別々にfine-tune、公開値との比較）。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 重み: https://huggingface.co/alexanta/longcheervla-1-base（Apache-2.0、Orbax params/・manifestのファイル一覧を独立確認）。 モデルカードは基盤重みのみで個別課題方策なしと明記。カードの公式GitHubリンクは公開取得できず、実装とライセンスunknown。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps

- ID: `VLA-0417`
- Published: 2026-12-27
- Authors: Dongyoon Hwang; Dongjin Kim; Byungkun Lee; Kyungmin Lee; Dohyun Lee; Hojoon Lee; Minho Park; Jaegul Choo
- Venue: ICLR 2027（arXiv記載）
- Links: [Paper](https://arxiv.org/abs/2612.43639) · [PDF](https://arxiv.org/pdf/2612.43639) · [Code](https://github.com/DAVIAN-Robotics/PointmapVLA) · [Project](https://godnpeter.github.io/PointmapVLA-projectpage/)
- Tags: pointmap, 3D-grounding, spatial-vqa, pretraining
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

ロボット基準の点位置マップ付き実演と3D空間VQAを併用して、計量的な空間理解と行動を共同事前学習する。

**主な貢献**

21.03万実演と1070万VQA例のコーパス。LIBERO99.0%、Plus92.4%、RoboCasa78.2%と報告し、実機で高さ・照明・視点の変化を比較。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。 公式project到達確認。 公式Git公開ツリーのstarVLA/とMITの実装ライセンス（https://github.com/DAVIAN-Robotics/PointmapVLA/blob/HEAD/LICENSE）確認。第三者資産は別条件。 公式重み: https://huggingface.co/DAVIAN-Robotics/PointmapVLA-LIBERO のファイルcheckpoints/model-00001-of-00003.safetensorsとカードのライセンス表記MITを確認。 未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### A 28nm Tactile-to-Control Processor Enabling 4.6-ms, 1.4-mJ/Loop Agile Reaction for Scalable Dexterous-Hand Sensing

- ID: `VLA-0414`
- Published: 2026-12-24 · Updated: 2026-12-31
- Authors: Shuyuan Zhang; Xizhu Chen; Tengxun Ye; Yuan Yin; Yixuan Li; Hanqing Lu; Keyu Guo; Huazhong Yang; Yongpan Liu; Jiancheng Lai; Hongyang Jia
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40755) · [PDF](https://arxiv.org/pdf/2612.40755)
- Tags: tactile-to-control, edge-processor, contact-monitoring, ASIC, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像・taxel触覚入力に対応する28nm低遅延処理器。接触監視、形状に基づく剪定、疎なデータ流とQP力制御を組み合わせる。

**主な貢献**

試作チップで0.9V/520MHz時4.6ms、1.4mJ/loopと報告。大規模汎用VLAの実測性能ではなく触覚反応回路の支援研究。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 2027-01-01: arXiv v2の書誌・要旨・改訂日2026-12-31を確認。 v2 HTML取得不可、要旨上の主要結果変更なし。

### History-Guided Cross-Sensor Attention for Fault-Tolerant Robot State Estimation

- ID: `VLA-0404`
- Published: 2026-12-24
- Authors: Tianqi Jiang; Ji Shi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40398) · [PDF](https://arxiv.org/pdf/2612.40398)
- Tags: cross-sensor, fault-detection, state-estimation, stale-frame, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

センサ間および履歴の関節角度推定の一致を利用して観測の重みを変えるロボット状態推定器。カメラ凍結などの観測故障をオフラインで注入する。

**主な貢献**

単一センサ故障の位置MAEを比較手法比でシミュレーション75.8%、実機記録70.7%低減。ただし実機記録の同時2ストリーム凍結3組では比較手法より悪化。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Fast Touch Processing via Tactile Token Pruning

- ID: `VLA-0413`
- Published: 2026-12-23
- Authors: Max Haufe; Christian Mayr; Roberto Calandra
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40345) · [PDF](https://arxiv.org/pdf/2612.40345) · [Code](https://github.com/lasr-lab/tactile-token-pruning)
- Tags: tactile-token-pruning, edge, ViT, Otsu, supporting-foundation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

無接触時との差分とOtsu閾値で触覚画像の有用パッチを判別し、ViTの最初のブロック前に不要tokenを除く。

**主な貢献**

4触覚下流タスクと複数サイズで比較し、最大88%除去、Jetson AGX Xavierで最大3.5倍推論高速化と報告。閉ループロボット方策の成功保証とは別。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開src/eval、MIT実装: https://github.com/lasr-lab/tactile-token-pruning/blob/main/LICENSE 。別の事前学習重み・依存先条件は別。

### Blink: Efficient Egocentric Video Labeling for Robot Foundation Models

- ID: `VLA-0402`
- Published: 2026-12-23
- Authors: Runyu Lu; Shenggui Li; Ang Chen; Mosharaf Chowdhury
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40092) · [PDF](https://arxiv.org/pdf/2612.40092)
- Tags: Blink, egocentric-data, SLAM, head-pose, data-labeling, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人間の一人称作業動画で、動画codecの動きベクトルとCPU上追跡を使い、高価なSLAMを頭部運動に応じたアンカー画像に集中させる前処理。

**主な貢献**

5公開データの37万超クリップで同等精度のGPU時間を7.9〜11.8分の1、全ラベル処理を2.6〜4.1倍と報告。得られたラベルでのモデル学習も比較。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### TacSpace: Kinematic Hand-Cloud Querying with Spatial Tactile-Geometric Fusion for Contact-Rich Dexterous Manipulation

- ID: `VLA-0400`
- Published: 2026-12-23
- Authors: Xingting Li; Yifan Han; Yue Yuan; Wei Hou; Han Liu; Congsheng Xu; Chuqiao Lyu; Shoujie Li; Wenbo Ding
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39639) · [PDF](https://arxiv.org/pdf/2612.39639) · [Project](https://tacspace2026.github.io)
- Tags: TacSpace, visual-tactile, hand-cloud, flow-matching
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

順運動学で手の表面をRGB-D点群と触覚点群の共通座標へ置き、手指近傍の視触覚情報を言語・状態条件で検索する。

**主な貢献**

流れ整合動作生成へ接触特徴を残差注入し、6実機接触タスクの平均77.8%、最強比較法より13.4ポイント高いと報告。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。一次資料が案内する公式projectの到達確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 公式projectと実演動画を確認。公開学習実装・重み・実装ライセンスは別途未確認。

### PrintTac: Reproducible Tactile Fingertips for Scalable Robot Learning

- ID: `VLA-0399`
- Published: 2026-12-23
- Authors: Haoran Qin; Yunzhi Wu; Minghui Lin; Shu Wang; Anpei Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39576) · [PDF](https://arxiv.org/pdf/2612.39576) · [Code](https://github.com/Inception3D/PrintTac) · [Project](https://peppasaur.github.io/PrintTac/)
- Tags: PrintTac, tactile, UMI, sensor-calibration
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

3D印刷弾性機構と磁気センサで安価かつ交換可能な触覚指先を作り、スマホ上で画像・姿勢・触覚を同期記録する。

**主な貢献**

別個体センサへの力推定転移を比較し、同じ実演を用いた視覚のみと触覚付き実機方策を評価。著者報告の部品費35ドル未満。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。一次資料が案内する公式projectの到達確認。 公式iOS/desktop教示記録・ハードガイドの独自コードMIT: https://github.com/Inception3D/PrintTac/blob/main/LICENSE 。力推定・方策学習は別構成で、専用方策重み未確認。 HTML §IV–VI表Iと図5・8。フランカFR3/2F-85実験。低価格のセンサ製作と一般的な力・触覚校正不要は同義でない。

### ZeroSync: Learning Motion Matching from Paired Relative Timestamp Shifts

- ID: `VLA-0397`
- Published: 2026-12-23
- Authors: Yangfan Xu; Lilian Zhang; Wenqi Wu; Jun Mao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39182) · [PDF](https://arxiv.org/pdf/2612.39182)
- Tags: ZeroSync, sensor-synchronization, camera-IMU, LiDAR-IMU
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

異種センサを角速度系列へ変換し、一方の時刻だけをずらしたペアから相対オフセット推定器を教師なし時計ラベルで学習する。

**主な貢献**

共通の相関補正規則と運動不足の信頼度を学び、カメラIMU・LiDAR IMUの記録で注入遅延の補正とオドメトリ回復を検証。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML表1–2: 時刻シフト注入、非消去23889窓73構成でMAE 1.203ms（4 seed）対Prior1.341ms、消去窓も含む8.577ms。絶対時計差の直接同定・外部パラメータ校正とは別。

### MARLIN-VLA: Motion-Aware Representation Learning with Intermediate-Layer Networks for Disturbed Docking

- ID: `VLA-0395`
- Published: 2026-12-23
- Authors: Qiulin Ding; Yue Jin; Aoming Liang; Wenkang Ji; Dashuai Chen; Qi Liu; Wentao Song; Cuibo Yang; Zhaoye Chen; Hao Chen; Weicheng Cui
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39048) · [PDF](https://arxiv.org/pdf/2612.39048)
- Tags: MARLIN-VLA, motion-map, intermediate-supervision, docking
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

連続RGBからイベント風の運動マップを作り、VLA内の中間層へドッキング幾何の補助教師を与えて風外乱下の操作に適応する。

**主な貢献**

19層構成・8550シミュレーション試行で教師位置を比較。実機リプレイ成功11.7%から32.2%、実風の閉ループ例も報告。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Towards Generalist 6-DoF Grasp Quality Estimation via Equivariant Heterogeneous Graph Networks

- ID: `VLA-0389`
- Published: 2026-12-22 · Updated: 2026-12-26
- Authors: Jibao Yuan; Zixiang Zhao; Wensong Xu; Chao Xu; Xieyuanli Chen; Longwen Chen; Chuang Cheng; Shaofei Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38039) · [PDF](https://arxiv.org/pdf/2612.38039) · [Code](https://github.com/Minakanmi-Yuki/GenRe)
- Tags: GENRE, grasp-quality, equivariance, cross-detector
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / available / non-open-source

**概要（日本語）**

複数の把持候補生成器にまたがる品質推定を、グリッパと表面の幾何を表す等変異種グラフで学習する。

**主な貢献**

GraspNet-1BillionのAPはRealSense/Kinectで+13.7/+11.1、未見検出器では+14.8/+10.7と報告。実機把持品質再ランキングも評価。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 absが案内する https://github.com/Minakanmi-Yuki/GenRe は確認時404。公開実装・ライセンス確定せずunknown。 2026-12-29再確認: v2書誌・要旨、旧404だった公式Git、実装・重み・ライセンスの公開を個別確認。 公式Git公開ツリーのgenre/とMITNC-1.0の実装ライセンス（https://github.com/Minakanmi-Yuki/GenRe/blob/HEAD/LICENSE）確認。第三者資産は別条件。 公式重み: https://huggingface.co/jibaoyuan/GenRe-Models のファイルgeneralist/gehgn\_kinect\_generalist.ptとカードのライセンス表記other（公式コードREADMEはMITNC-1.0をモデルにも適用と明記）を確認。 現行MITNC-1.0は除外対象への許諾制限を設けるため公開ソースでもopen-source=false。

### PER: Learning Active Perception for Bimanual Manipulation via Role and Viewpoint Prediction

- ID: `VLA-0388`
- Published: 2026-12-22
- Authors: Wenjiang Xu; Yanan Hao; Pengfei Yi; Yingjie Ma; Wanting Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.37531) · [PDF](https://arxiv.org/pdf/2612.37531) · [Project](https://hea1or.github.io/PER/)
- Tags: PER, active-perception, bimanual, viewpoint
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

片腕で操作中は他腕の手首カメラを対象の観測に使い、両腕が必要な局面では双方を操作に割り当てるVLA。

**主な貢献**

各chunk内の腕の役割と相対カメラ位置・視線方向を明示予測し、両腕動作生成を条件付ける。実機およびシミュレーション比較。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公式projectの到達を確認。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### InfoGainVLA: Maximizing Visual Information Gain through Action Guided Multi-View Sparsification

- ID: `VLA-0387`
- Published: 2026-12-22
- Authors: Wei Yao; Jing Xia; Ziwei Wang; Chuyao Wang; Shiyan Hu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.37219) · [PDF](https://arxiv.org/pdf/2612.37219)
- Tags: InfoGainVLA, multi-view, token-pruning, action-guided
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

複数カメラの視覚トークンを行動予測への寄与で共通予算内に選別し、凍結VLAを利用する。

**主な貢献**

学習可能な選別器0.725M。LIBEROで87.5%削減時95.9%・1.89倍高速化、Franka FR3上Jetson Thor推論1.87倍と報告。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### ReCASE: Cross-Embodiment Evaluation of Robot Execution Quality

- ID: `VLA-0385`
- Published: 2026-12-22
- Authors: Weiling Chen; Siyu Liao; Yinhua Wu; Liuxiang Qiu; Tiesong Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36861) · [PDF](https://arxiv.org/pdf/2612.36861)
- Tags: supporting-foundation, ReCASE, execution-quality, reference-video
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

単一の参照動画を基準に、手と物体の相互作用表現・段階整合・人間ロボット共通潜在で動作の類似度を推定する。

**主な貢献**

RH20Tの104タスク3形態で操作者評価とのPLCC0.6890・SRCC0.7092、0–9尺度MAE1.926。物理的な製品品質の保証ではない。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 著者は査読後コード公開予定と記載。

### PIVOT: Reference-Calibrated Progress from Vision-Language-Action Representations

- ID: `VLA-0383`
- Published: 2026-12-22
- Authors: Anda He; Haojian Huang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36440) · [PDF](https://arxiv.org/pdf/2612.36440) · [Project](https://anda-he.github.io/PIVOT-Web/)
- Tags: PIVOT, progress-estimation, frozen-VLA, reference-calibration
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

成功デモ1本と凍結VLA表現を用い、ステージ位置と参照全体への一致度を統合して作業進捗を推定する。

**主な貢献**

LIBERO局所進捗・Open X実機デモの時間順序評価に加え、短い行動候補選択と報酬重み付き模倣への活用を報告。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公式projectの到達を確認。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### SLOVA: Multi-Task Policy Learning via Visual-Action Alignment for Separating Look-Alike Observations Whose Actions Differ

- ID: `VLA-0382`
- Published: 2026-12-22
- Authors: Yichen Wang; Yusei Shuto; Danilo Vasconcellos Vargas
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36421) · [PDF](https://arxiv.org/pdf/2612.36421)
- Tags: SLOVA, visual-action-alignment, contrastive-learning, multi-task
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚的に似ているが必要な動作が異なる観測を、行動autoencoder潜在との対照学習で識別する。

**主な貢献**

補助損失は訓練時のみ。LIBERO130タスク平均96.2%、LIBERO-90で損失除去−6.35ポイント、低価格実機アーム8タスク160試行82.5%と報告。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### When Visual Signals Fade: Detecting Failures in Vision-Language-Action Models

- ID: `VLA-0378`
- Published: 2026-12-21
- Authors: Xutao Wen; Qianyu Ye; Jingxi Lin; Kai Zhang; Weihao Zhao; Kunyang Lin; Ping Luo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.35168) · [PDF](https://arxiv.org/pdf/2612.35168)
- Tags: visual-projection, failure-detection, training-free
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動問い合わせ位置の視覚トークン更新の強度と全注意更新への方向整合を測って失敗兆候を推定する。

**主な貢献**

成功参照に対する標準化不足量を時系列で集約する訓練不要の診断。複数VLA・ベンチマークで検証。安全保証とは別。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Same Policy, Better View: Uncertainty-Guided Viewpoint Search for Manipulation Recovery

- ID: `VLA-0376`
- Published: 2026-12-21
- Authors: Junyu Long; Weiyu Guo; Ziyang Rao; Yiren Zhao; Guoying Sun; Chenyang Jiang; Jianyu Chen; Yandong Guo; Jingyong Su
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.34207) · [PDF](https://arxiv.org/pdf/2612.34207)
- Tags: UGVS, active-perception, uncertainty
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

カメラ視点変化に弱い凍結VLAに対し、flow denoising軌跡の加速度を手掛かりに可動カメラの探索方策を学習する。

**主な貢献**

視点摂動ベンチで改善し、実機4課題で平均20→35%。個々の視点での不確実性はノイズを含み、単純局所探索はランダムに劣る場合がある。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### The Evaluator Within: Uncovering Emergent Self-Evaluation in Embodied Models

- ID: `VLA-0369`
- Published: 2026-12-18
- Authors: Yongkang Deng; Weijie Tu; Zhirui Fang; Samith Va; Pengxu Wei; Xiu Li; Jianbin Jiao; Weijian Deng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30320) · [PDF](https://arxiv.org/pdf/2612.30320)
- Tags: self-evaluation, action-confidence, chunk-consistency, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動トークンの確信度や連続チャンクの一致度から、実行失敗を検知できるか調べる。

**主な貢献**

同じ実行記録上でスコアの正規化、比較タイミング、時間集約を切り分け、追加検出器なしで使える評価値を構成する。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### ForceLab: A Benchmark for Exploring Force Integration in Contact-Rich Manipulation

- ID: `VLA-0363`
- Published: 2026-12-17
- Authors: Linqi Han; Yifu Yuan; Yaoting Huang; Shuoheng Zhang; Xianze Yao; Jiarui He; Chengwen Li; Pengyi Li; Hongyao Tang; Yan Zheng; Jianye Hao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28978) · [PDF](https://arxiv.org/pdf/2612.28978) · [Code](https://github.com/Linqi-Han/ForceLab)
- Tags: ForceLab, force-torque, contact-rich, benchmark, supporting-foundation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

接触を伴う8シミュレーション課題で、力・トルク、画像、行動表現、デモと評価条件を揃えた力覚統合ベンチマークを設ける。保持・接触探索・組立・摺動を比較対象とする。

**主な貢献**

同一構成で力履歴を単時刻から複数時刻にすると8課題成功率が11.50ポイント向上。力覚なしと比べDiffusion Policyは+24.38、GR00T N1.7は+23.50ポイントと報告。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §III–IVを確認。力融合方式の比較は代表4課題、力履歴比較は8課題。実機のセンサ校正や接触頑健性は未検証。論文に引用されたGR00T重みはForceLab学習済み重みと別。 公式GitHubでtask\_force等と独自部分のApache-2.0を確認。第三者コード・素材には別条項あり。評価済みForceLab重みは未確認。

### Acoustic-Video Perception for Robot Manipulation with Occluded Contact Dynamics

- ID: `VLA-0357`
- Published: 2026-12-17
- Authors: Daehwa Kim; Yolanda X. Zhu; Shuangyu Xie; Uksang Yoo; Justin Kerr; Kaiyuan Chen; Ken Goldberg
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28126) · [PDF](https://arxiv.org/pdf/2612.28126) · [Project](https://daehwakim.com/av-robot)
- Tags: acoustic-video, beamforming, occluded-contact, ACT, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

マイクアレイで音の方向を推定し、RGB画像平面に揃えた時系列の音の分布を作る。映像だけでは見えにくい摩擦や接触を含む模倣方策に、音の空間情報や履歴を加える。

**主な貢献**

空間整合した音響動画の注意融合・履歴融合をencoder-only ACTで比較。実機5課題で各手法20回/課題を評価し、視覚のみや単チャンネル音の比較より改善を報告。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 手法・Fig. 4と著者動画ページを確認。評価合計400試行。音をほとんど出さない接触や稼働環境の外乱音まで一般化する根拠ではない。 著者ページのコードリンクは公開予定と明記。

### Knowing Is Not Acting: When Better Representations Fail to Improve Robot Control

- ID: `VLA-0353`
- Published: 2026-12-16
- Authors: Qihang Chen; Tengjie Li; Hongwei Lu; Shikui Tu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26909) · [PDF](https://arxiv.org/pdf/2612.26909)
- Tags: auxiliary-supervision, linear-probe, closed-loop-evaluation, initial-state-shift
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚幾何の補助教師で方策の内部状態が読み取りやすくなっても、未知の初期配置からの閉ループ制御が改善するとは限らないことを、π0.5の比較で検証する。

**主な貢献**

LoRAで密なVGGT監督を加えた対比較では、腕状態プローブのR²は0.698から0.727に上がる一方、LIBERO-Plusの初期状態摂動372例の成功率は72.04%から62.37%に低下した。プローブの評価分布と実行分布を分ける必要を示す。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1本文の設定、図2・表I、著者報告のシミュレーション結果を確認。密な監督はグリッパーの線形読み出しも低下させた。新規実装・重み・実装ライセンスは未確認。

### EffectVLA: Grounding Action Representations through Effect Prediction

- ID: `VLA-0350`
- Published: 2026-12-16
- Authors: Menglin Zou; Zhirui Sun; Qin Wan; Xuetao Xing; Huaxia Xia
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.25986) · [PDF](https://arxiv.org/pdf/2612.25986)
- Tags: action-effect, latent-visual-prediction, training-only, bimanual, dexterity
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動エキスパートの内部表現から、ロボットの動作前後で視覚潜在表現がどう変わるかを学習する補助目的をVLAに加える。両手の器用な操作向けには行動表現も構造化する。

**主な貢献**

未来観測全体ではなく行動による潜在変化を予測する補助分岐を用い、推論時は分岐を外す。LIBEROでは2,000試行を集計した中間層の設定で97.8%を報告。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1本文およびLIBERO評価付録を確認。GR00Tのリンクは先行モデルであり本手法の公開重みではない。実装・重み・ライセンスは未確認。

### Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos

- ID: `VLA-0346`
- Published: 2026-12-16
- Authors: Feng Jiang; YuAn Wang; Yuntian Wang; Yue Zhang; Shawn Xie; Yu Sun; Yifan Xie; Qian Li; Ruijun Zhang; Siyuan Ma; Xueyu Song; Yunpeng Mei; Yuanqi Yao; Jasper Lu; Zhenhao Shen; Haocheng Wang; Jinzhong Gu; Jiaqi Liang; Ruihai Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.25745) · [PDF](https://arxiv.org/pdf/2612.25745) · [Project](https://fffstrong.github.io/Web-VLA/)
- Tags: internet-video, action-pretraining, pseudo-label, cross-embodiment, mixture-search
- Model size: 3.17B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

第三者視点の多いインターネット動画から操作区間を抽出し、推定3D手軌跡による教師信号を作る。原動画150万時間から8.5万時間を選別し、ロボット・人・シミュレーションデータの中間学習を経て適応する。

**主な貢献**

同じ訓練トークン予算のRSIなし比較で、第一人称のみから第三者視点も含めるとRoboTwin 2.0のC2R成功率が57.06%から65.02%へ改善した。76.22%はデータ混合探索を含む最終設定。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1本文の図6・表2および公式プロジェクトを確認。動画から得るのは推定手運動で、実機関節指令ではない。公式コードリンクはAPI 404、実装・重み・ライセンス未確認。

### UViP: Learning Action-Aligned Sensor Utility for Adaptive Visuotactile Manipulation

- ID: `VLA-0340`
- Published: 2026-12-15 · Updated: 2026-12-16
- Authors: Zihao Wang; Xinlei Xu; Shutong Liu; Ruizhe Liu; Ruoqu Chen; Yifan Chen; Haolun Wang; Liu Cao; Mengdi Xu; Yanchao Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.23979) · [PDF](https://arxiv.org/pdf/2612.23979) · [Project](https://ggkiller-air.github.io/UViP-Page/)
- Tags: UViP, visuotactile, sensor-utility, imitation-learning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

専門家デモでセンサーを隠したときの凍結教師の行動損失の変化を、観測窓ごとの符号付き有用度ラベルにする。

**主な貢献**

予測した有用度で特徴量と注意を調整。ManiFeelでは有用度を対応する観測窓に割り当てると、同一タスク内のシャッフル対照比で平均成功率7ポイント増。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 実機比較も掲載する公式プロジェクトを確認。実装・重み・実装ライセンスは未確認。 arXiv v2の著者表記を反映。要旨に評価数値の変更なし。

### From Visual Priors to Actions: Vision-First Language-Conditioned Manipulation

- ID: `VLA-0339`
- Published: 2026-12-15
- Authors: Zijian Song; Jinyang Xiao; Dianmo Sheng; Jiaze Li; Zhenlong Yuan; Liang Lin; Guangrun Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24082) · [PDF](https://arxiv.org/pdf/2612.24082)
- Tags: DINOv3, PE-Spatial, visual-first, continuous-actions
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

対応に強いDINOv3と空間特徴を持つPE-Spatialを視覚主体の方策に組み込み、言語でタスクを条件付けして連続動作を出す。

**主な貢献**

二つの視覚バックボーンを深さ方向に接続し、階層的に動作を読み出す。RoboTwin先頭12課題の単一タスク学習ではクリーン69.25%、ランダム化26.75%で、両者を区別。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Beyond Force History: Coupled Force-Displacement Encoding and Active Probing for Contact-Rich VLAs

- ID: `VLA-0329`
- Published: 2026-12-14
- Authors: Xuyu Fan; Jiaqi Fan; Jiarui Zhang; Xu Li; Yili Fu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.21396) · [PDF](https://arxiv.org/pdf/2612.21396)
- Tags: coupled-force-displacement, contact, active-probing
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

接触開始から手首の力・トルクと実測の手先変位を一緒に符号化する。曖昧な接触では短い試し動作を行い、その応答を記憶する。

**主な貢献**

似た力変化でも手先が動いた場合と詰まった場合を区別する。安全に離脱した率はシミュレーション、実機は収録軌跡上の変位予測。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 公式GitHubにREADMEを確認。本文では実装・モデルは公開予定。

### What to Follow in In-Context Imitation Learning

- ID: `VLA-0318`
- Published: 2026-12-10
- Authors: Xianjie Dai; Li Mi; Ahmad Mouri Zadeh Khaki; Kyunghwan Choi; Mohamed Elhoseiny; Heye Huang; Jian Ding
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16879) · [PDF](https://arxiv.org/pdf/2612.16879) · [Code](https://github.com/xianjiedai/OPTIC) · [Project](https://xianjiedai.github.io/what-to-follow-page/)
- Tags: in-context-imitation, demonstration, object-vs-location, benchmark
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

デモと実行先で対象物だけが一致する条件と、位置だけが一致する条件を作り、文脈内模倣の方策がどちらを追うか測る。

**主な貢献**

物体と位置を意図的にずらしたOPTICで、評価時の手掛かり分離と、訓練ペアの作り方による選好の変化を検証する。

**確認記録**

- Checked: 2026-12-12 · Review: verified
- arXiv v1書誌・初稿日を確認。要旨と実験構成を確認。6方策、配置・注ぎ・挿入のシミュレーション。報告される93.7%と1.7%は両手掛かり一致条件に対する成功率の保持比で、絶対成功率ではない。 公式OPTIC評価実装とApache-2.0を確認: https://github.com/xianjiedai/OPTIC/blob/main/LICENSE 。公開データ一覧 https://huggingface.co/datasets/daixianjie/OPTIC は重みの公開を示さない。

### FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models

- ID: `VLA-0314`
- Published: 2026-12-10
- Authors: Shenli Zheng; Yu Zhong; Jiacheng Yang; Rongyu Zhang; Zhou Fang; Enyu Li; Peiwen Lin; Chuang Wang; Yuan Du; Yijiang Liu; Li Du
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16444) · [PDF](https://arxiv.org/pdf/2612.16444)
- Tags: FocalRoute, visual-token-routing, multi-view, efficient-inference
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測と指示に応じて複数視点の詳しく残す領域を選び、残りの情報も少数の集約トークンで伝える。

**主な貢献**

固定の視覚予算を視点間で配分する選択器と、全視野を要約する集約器を併用し、局所詳細と背景文脈を分離する。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–4確認。π0.5・RTX 4090で128視覚トークン時16.76 ms、512トークン基準27.39 ms。実機制御の往復遅延とは別。Jetson AGX Orinの同論文比較では128トークン84.34 ms、512トークン153.27 ms。

### Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models

- ID: `VLA-0311`
- Published: 2026-12-10
- Authors: Sohyun An; Jieyu Lin; Anxhelo Diko; Ziyun Li; Vikas Natesh; Gianmarco Ottavi; Ennio Salemi; Cho-Jui Hsieh; Yuchen Cui; Chiao Liu; Barbara De Salvo; Stefano Ambrogio
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.15996) · [PDF](https://arxiv.org/pdf/2612.15996)
- Tags: EE-VLA, multi-view, edge, token-compression
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

元のVLAの視覚言語経路を残し、追加カメラは軽量エキスパートで各1トークンに要約して行動生成に渡す。

**主な貢献**

補助視点を大型VLMに通さず、独立に並列処理できる経路を設計。GR00T N1.7とπ0.5で複数視点の効果を比較した。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–4・付録A確認。1→5視点のFLOPs増加25.0%対214.5%は論文中の処理比較で、エッジ機器での速度実測とは別。

### JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models

- ID: `VLA-0296`
- Published: 2026-12-03 · Updated: 2026-12-29
- Authors: Zhengxin Li; Chongzhen Tian; Hui Yuan; Longyue Qian; Tao Zhou; Jinglin Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05108) · [PDF](https://arxiv.org/pdf/2612.05108)
- Tags: JPT-Pruner, visual-patch-pruning, token-pruning, training-free, edge-inference
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLAの視覚エンコーダ前のパッチとLLM前の視覚トークンを、別の保持予算で間引く。π0.5のLIBERO評価に加え、OpenVLA-OFTおよび実機で評価する。

**主な貢献**

前観測のLLM注意マップを現在の観測に視覚マッチングで移して、追加の全トークン推論なしで重要度を推定する。エンコーダ削減とLLM側削減の効果を分けて測る。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv v1の初稿日・書誌・要旨と本文の手法・評価節を確認。論文はコードの将来公開を記載。実装・重み・実装ライセンスは未確認。 2026-12-30再確認: v2（2026-12-29）の正式書誌・版履歴・要旨確認。 要旨ではコード公開予定のまま、独立確認できる公開実装なし。

### Wand3D: Arm-as-Wand Calibration and Canonical 3D Lifting for Camera-Transferable Robot Manipulation

- ID: `VLA-0291`
- Published: 2026-12-03
- Authors: Cheng Niu; Sheng-Jen Hsieh
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.04817) · [PDF](https://arxiv.org/pdf/2612.04817)
- Tags: Wand3D, camera-calibration, canonical-grid, cross-view, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

外部カメラを移動したとき、ロボット自身の短い腕の動きを使ってカメラ姿勢を推定し、外部と手首の観測をロボット基準の格子に統合する。

**主な貢献**

カメラ位置が変わっても格子の各セルの物理的意味を保ち、方策の再学習なしで再利用する。評価はRLBenchの5タスク・未見40配置。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。 公開実装・重み・実装ライセンスは未確認。

### CLOSURE-VLA: Narrow Visual States for Efficient Robot Policies

- ID: `VLA-0290`
- Published: 2026-12-03
- Authors: Youwen Xu; Yunjie Tan; Rongxiang Zeng; Jing Guo; Zhijian Wu; Zhiyu Zhang; Yixian Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05230) · [PDF](https://arxiv.org/pdf/2612.05230)
- Tags: CLOSURE-VLA, narrow-visual-state, distillation, token-efficiency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像トークンを捨てず、共有前段の後に64位置だけを全幅のまま計算し、残り448位置を元の位置にある128次元状態として更新する。

**主な貢献**

凍結バックボーンに狭幅経路を蒸留し、計算量が近い削除方式とも比較した。OpenVLA-OFTのLIBERO評価では方策全体が1.34倍に高速化し、平均成功率は96.95%から96.35%になった。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXivのv1投稿履歴・要旨・HTML本文の§3–4を確認。論文固有の実装・重み・実装ライセンスは未確認。

### What Transfers to Action: Linking VLM Capabilities to VLA Performance

- ID: `VLA-0289`
- Published: 2026-12-03
- Authors: Pengyu Yan; Yichen Zhu; Kaixuan Wang; Zecong Tang; Shaojia Xing; Yechi Liu; Haoran Li; Lingyi Meng; Songkai Cheng; Tianjian Gao; Bolin Zhang; Ping Luo; Yu Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05699) · [PDF](https://arxiv.org/pdf/2612.05699)
- Tags: VLM-VLA-Bench, activation-patching, representation-transfer, manipulation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

操作に関わるVLM能力を測り、同じVLMをバックボーンにしたVLAの閉ループ成績と行動出力との関係を分析した。

**主な貢献**

スコア相関に加え、反事実的な特徴への置換による行動変化と、VLMからVLAの行動感度が高いチャネル位置への線形対応を検査した。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXivのv1投稿履歴・要旨・HTML本文の§3–4を確認。論文固有の実装・重み・実装ライセンスは未確認。

### Beyond Text Coordinates: A Dorsal Pathway for Vision-Language-Action Models

- ID: `VLA-0281`
- Published: 2026-12-02
- Authors: Chen, Xiwen; Li, Zelin; Zhou, Zhiruo; Wang, Chenwei; Chen, Huiming; Zhu, Xiaojun; Liu, Houde
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.03325) · [PDF](https://arxiv.org/pdf/2612.03325)
- Tags: spatial-grounding, flow-matching, typed-tokens
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結した視覚言語モデルの隠れ状態から、座標点、物体の機能部位、動きの通過点を抽出し、行動モデルに渡す。模擬環境と実機のピック・プレースで評価した。

**主な貢献**

言語から行動に至る接続を検査可能な幾何トークンだけに限定し、自己回帰による座標文字列の生成を不要にする。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### Metric-VLA: Closing the Loop Between 3D Object Pose and Action

- ID: `VLA-0273`
- Published: 2026-11-27
- Authors: Weihang Li; Junwen Huang; Muayad Chalabi; Yuan Feng; Yuming Li; Junsheng Ding; Yuan Tian; Can Lin; Slobodan Ilic; Benjamin Busam
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.37830) · [PDF](https://arxiv.org/pdf/2611.37830) · [Project](https://colin-de.github.io/Metric-VLA/)
- Tags: Metric-VLA, pose-residual, object-tracking, LIBERO-Pose
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

距離・方向を指定する指示を3次元目標姿勢に変換し、物体の追跡結果で行動チャンクごとに残差を更新する。LIBERO-Poseと実機ROPで評価した。

**主な貢献**

現在姿勢と目標までの残差を行動エキスパートに連続値トークンとして与え、視覚追跡と把持器の運動学を融合して閉ループ化する。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 著者の公開リポジトリはREADMEと資料のみで、実装・重み・ベンチマークは公開予定と明記: https://github.com/colin-de/Metric-VLA 。

### CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation

- ID: `VLA-0272`
- Published: 2026-11-27
- Authors: Yaobo Liang; Lin Luo; Chengtang Yao; Zhenhua Liu; Xi Chen; Sicheng Xu; Xingyuming Liu; Qingwen Yang; Huizhi Liang; Lingyu Kong; Zili Lin; Huanshuo Dong; Zhiyan Zhang; Qixiu Li; ZhiYuan Feng; Yuchen Lin; Yizhong Zhang; Hao Chen; Lijun Sun; Chenren Xu; Ziqing GU; Xin Jin; Baining Guo; Jiaolong Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.37948) · [PDF](https://arxiv.org/pdf/2611.37948) · [Code](https://github.com/microsoft/CogACT2) · [Project](https://microsoft.github.io/CogACT2)
- Tags: CogACT2, ImageAct, camera-space-actions, pretraining
- Model size: 2.4B
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

カメラ座標へ統一した異種ロボット実演と静止画由来の教師信号で、視覚言語モデルと行動Transformerを事前学習する。複数のシミュレーションベンチマークと3種の実機で操作を評価した。

**主な貢献**

カメラ較正による行動表現の共通化と、画像の幾何から静止画に操作教師を付与するImageActを組み合わせる。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 Microsoftの公開実装ツリーを確認。公式Hugging FaceのLIBEROモデルにweights\_ema.pt: https://huggingface.co/microsoft/CogACT2-LIBERO/tree/main 。 実装コードはMIT: https://github.com/microsoft/CogACT2/blob/main/LICENCE.txt 。

### FreshVLA: Frequency-Regularized Time Scale Hierarchical Latent Actions for Vision-Language-Action Models

- ID: `VLA-0264`
- Published: 2026-11-25
- Authors: Jiaming Liang; Yifeng Zhan; Rongyi He; Mu Li; Jiaqi Fan; Zhiyuan Zhang; Qiwei Liang; Zhengjie Zhang; Boyang Cai; Ningyuan Zhang; Xingjian Jing; Qiang Nie
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33635) · [PDF](https://arxiv.org/pdf/2611.33635) · [Project](https://freshvla.github.io/)
- Tags: FreshVLA, latent-action, frequency-regularization, flow-matching
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

行動ラベルのない動画から、粗い進行と細かな実行動作を区別した連続潜在行動を学び、VLAへ移す。

**主な貢献**

高周波に基づく領域教師信号と時間尺度別の潜在正則化を使い、制御時の潜在行動・実行動を共同フローマッチングで学ぶ。

**確認記録**

- Checked: 2026-11-27 · Review: verified
- arXiv書誌・公式PDFリンク・HTML §3–4と著者ページ。公式GitHub https://github.com/FreshVLA/FreshVLA は公開予告・README・アセットのみ。重みと実装ライセンス未確認。

### Perception Is Enough, at the Right Scale: Scale-Adaptive Token Pruning for Vision-Language-Action Models

- ID: `VLA-0256`
- Published: 2026-11-24
- Authors: Yifeng Lin; Liuxiang Qiu; Yunfeng Chen; Tiesong Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.31954) · [PDF](https://arxiv.org/pdf/2611.31954) · [Project](https://lin0e0.github.io/TauPrune-VLA/)
- Tags: TauPrune-VLA, token-pruning, asynchronous-inference, fixed-budget
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボット状態・行動と視覚特徴の統計から選択尺度を変え、固定予算で視覚トークンを間引く再学習なしのVLA高速化。

**主な貢献**

前回の観測で求めた位置を次回の特徴に適用して選択処理を重ねる。OpenVLA-OFT・LIBEROの同期／非同期比較で81.55→65.82 ms、平均成功率97.30→97.10%。

**確認記録**

- Checked: 2026-11-25 · Review: verified
- arXiv書誌・HTML §§3–4と表5確認。実機ケーブル把持の26/30対24/30は別の有無比較であり、遅延インデックス単独の効果ではない。実装・重み未確認。

### Hi3R-VLA: Grounding Semantics and Actions in 3D

- ID: `VLA-0269`
- Published: 2026-11-23
- Authors: Shizhe Chen; Paul Pacaud; Cordelia Schmid
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.31535) · [PDF](https://arxiv.org/pdf/2611.31535) · [Project](https://cshizhe.github.io/projects/hi3r_vla.html)
- Tags: RGB-D, 3D-RoPE, action-to-point
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / available / unknown

**概要（日本語）**

RGB-Dから作った点群に視覚特徴と言語条件を重ね、共通の3D座標系で手先の制御を予測する。

**主な貢献**

粗密の異なる点群特徴を、3D相対位置を反映するaction-to-point attentionで行動予測に結び付ける。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §3.2–3.3 を確認。公式ページはコードを案内するがリンク先の実装を確認できず。配布モデルのファイル一覧 https://huggingface.co/cshizhe/hi3r\_vla で複数タスクのsafetensorsを確認。重みのライセンスは未確認。

### WeaveVLA: 3D Relational Grounding for Vision-Language-Action Models

- ID: `VLA-0257`
- Published: 2026-11-23 · Updated: 2026-11-24
- Authors: Zien Wang; Yuhao Pan; Yunfeng Fan; Nan Cheng; Xin Xia; Wenchao Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.31126) · [PDF](https://arxiv.org/pdf/2611.31126)
- Tags: WeaveVLA, relational-grounding, 3D, edge-memory
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

操作対象同士や手先との相対3D関係を明示的に学習し、画像が更新されても関係の履歴を行動生成に利用する。

**主な貢献**

関係エッジの特徴に幾何教師信号と再帰的な記憶を加えた。StarVLA-GR00Tを基にした実機3タスクで通常55.6→70.0%、設定内の分布外摂動で33.3→53.3%。

**確認記録**

- Checked: 2026-11-25 · Review: verified
- arXiv v1とv2の日付、v2本文の手法と評価を確認。成功率は著者の実験。公式実装・重み未確認。

### TacInno: Teaching Vision-Language-Action Models the Contact Dynamics Beyond Vision and Action

- ID: `VLA-0243`
- Published: 2026-11-19
- Authors: Weile Li; Yunfan Lou; Muqing Shi; Zihao Zhang; Zhenbiao Huang; Boxian Yao; Xiyu Zhu; Zhibo Pang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.26405) · [PDF](https://arxiv.org/pdf/2611.26405) · [Code](https://github.com/LisavilaLee/TacInno) · [Project](https://tacinno.github.io/)
- Tags: TacInno, tactile-innovation, conditional-tokenizer, auxiliary-supervision, pi0.5, contact-rich-manipulation
- Model size: π0.5-based; total parameter count unverified
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

視覚と実行済み行動を条件に短時間の触覚変化を離散codeへ圧縮し、そのcodeをπ0.5の補助学習目標とする。tokenizerと補助headは推論時に外すが、現在・過去の触覚を読む入力枝は残る。

**主な貢献**

視覚・行動で予測しやすい変化とは別に、接触時の追加情報を表すcodeを学ぶ。UniVTAC 6タスク平均87.5%、実機4タスク70.5%。conditioningやcode lossを外す対照、触覚入力を無効にする評価で設計の寄与を調べる。

**確認記録**

- Checked: 2026-11-21 · Review: verified
- arXiv v1は2026-11-19 16:53:19 UTC。https://arxiv.org/html/2611.26405v1 の手法・評価と公式projectを確認。実機はFranka FR3、各task45実演・50評価試行。simは各task50実演・100seedsで公式READMEはdefaultの2倍のaction limitを明記。deploymentには60 tactile tokensが残り、触覚自体を学習時のみ使う方式ではない。実装Apache-2.0: https://github.com/LisavilaLee/TacInno/blob/main/LICENSE 、third\_partyは各元license。公式重み https://huggingface.co/Lisavila/TacInno-VLA と https://huggingface.co/Lisavila/TacInno-VLA/tree/main/sim/lift\_can の7.47GB model.safetensorsを確認。model cardはGemma表示、π0.5/PaliGemmaの利用条件を明記。tokenizer個別条件の独立確認は未了。

### ScaleVLA: Scaling Vision-Language-Action Models to 552 Billion Parameters

- ID: `VLA-0242`
- Published: 2026-11-16
- Authors: Ruixi Yu; Dairu Liu; Xuchuan Chen; Zekun Qi; Zekai Li; Zhuo Cao; Luyang Niu; Yingsheng Zhang; Sikai Liang; Ke Fan; He Wang; Li Yi
- Venue: arXiv (Tech Report)
- Links: [Paper](https://arxiv.org/abs/2611.21607) · [PDF](https://arxiv.org/pdf/2611.21607) · [Code](https://github.com/GalaxyGeneralRobotics/ScaleVLA) · [Project](https://galaxygeneralrobotics.github.io/scalevla/)
- Tags: ScaleVLA, frozen-backbone, mixture-of-experts, model-scaling, flow-matching, feature-cache
- Model size: 552B MoE backbone; only 20-layer causal encoder executed; action-head parameter count unverified
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

凍結したDeepSeek-V4.1-Flashの20層causal encoderから画像・言語特徴を取り出し、別途学習するflow-matching action DiTで連続行動を生成する。テキスト生成decoderは実行せず、学習時は特徴を事前計算する。

**主な貢献**

共通のaction headと学習手順で2B〜552B backboneを比較。LIBERO-Goalで10実演の87.8%が2Bの50実演85.6%を上回る。216msは4基のH200上でのRoboCasa行動chunk中央値であり、単GPUや実機制御周期の値ではない。

**確認記録**

- Checked: 2026-11-21 · Review: verified
- arXiv v1は2026-11-16 18:59:37 UTC。https://arxiv.org/html/2611.21607v1 の§3と評価を確認。実機clientのchunk往復中央値は384ms、挿入成功は10試行中9回（π0.5比較は8回）。552Bは元backbone全体の規模で全層実行や全パラメータactiveを意味しない。異なるbackboneの比較で事前学習・token数も異なる。実装Apache-2.0: https://github.com/GalaxyGeneralRobotics/ScaleVLA/blob/main/LICENSE 。公式README・projectには学習済みaction-head checkpointの公開先を確認できずunknown。DeepSeek base weightsの取得手順とは区別。

### APS-VLA: Action-Guided and Future-Aware Token Pruning for Efficient Vision-Language-Action Models

- ID: `VLA-0245`
- Published: 2026-11-09 · Updated: 2026-12-25
- Authors: Xiaoyang Xing; Chun-Mei Feng; Anthony Cohn; Xiaoliang Gong; Asoke Nandi
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.13030) · [Code](https://github.com/xingxiaoyang-888/APS-VLA)
- Tags: token-pruning, action-guided, future-features, closed-loop, inference-efficiency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

実演動作と将来視覚特徴の予測を教師に、凍結VLA向けの視覚トークン選択器を学習する。運用時は現観測・指示・状態から選別し、将来予測器は使わない。

**主な貢献**

方策の下流で必要な情報をトークン選別に反映する。課題調整済みπ₀.₅を用いた実機5課題、各手法・課題40試行で平均方策推論時間137.25→93.25 ms、平均成功率60→61%と報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- https://arxiv.org/html/2611.13030v2 の手法・実機評価を確認。時間は方策推論であり全動作時間ではない。この成功率差を改善の実証とは扱わない。著者リポジトリにはOpenVLA-OFT/LIBEROの手順あり。固有重み未確認、公開実装のライセンス明示なし。PDFは取得検証せずURLを空欄にした。 2026-12-29再確認: v3要旨確認。実機5タスク137.25→93.25ms、平均成功60→61%の記載は維持。本文差分は未再検証。

### From Pixels to Actions--Towards Native Vision-Language-Action Policies

- ID: `VLA-0238`
- Published: 2026-11-04 · Updated: 2026-11-09
- Authors: Weichen Fan; Haiwen Diao; Penghao Wu; Siyuan Hu; Ziqi Huang; Tianqi Liu; Mingze Sun; Ziyi Wang; Zhongang Cai; Hanming Deng; Quan Wang; Lei Yang; Lewei Lu; Fangzhou Hong; Zhaoxi Chen; Dahua Lin; Ziwei Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.06918) · [Code](https://github.com/EvolvingLMMs-Lab/NEO/tree/main/VLAKit)
- Tags: NEO-VLA, native-vision, encoder-free, flow-matching
- Model size: unknown
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

NEO-VLAは独立した視覚encoderを設けず、軽量patch embeddingから画像と言語をbackbone全体で共同処理する。flow-matching action expertが複数深度の視覚表現を参照して操作を生成する。

**主な貢献**

固定された最終視覚特徴だけでなく中間層の制御関連情報を使う設計を比較検証。論文の対照実験はencoder方式に対する頑健性向上を報告するが、一般的な性能保証ではない。

**確認記録**

- Checked: 2026-11-16 · Review: verified
- 2026-11-02〜2026-11-15の14日間を対象とする選択増分調査。VLA/native policy、WAM/test-time selection、agent/belief-space planning、hybrid/world-model-agentの分野別検索。網羅調査ではなく、前回2026-10-23以降の全期間を補完したものではない。本文取得前に既存410件とrevisionなしarXiv/DOI・NFKC/Greek正規化・類似タイトルを既存checkerで照合し候補一致なし。arXiv初稿11月4日、v3改訂11月9日を確認。https://arxiv.org/html/2611.06918v3 の方式・結論を選択確認。公式リンクのVLAKit実装と https://github.com/EvolvingLMMs-Lab/NEO/blob/main/VLAKit/LICENSE のApache-2.0を確認。重みは公式READMEの https://huggingface.co/weepiess2383/NEO-VLA にstate.ptとsafetensorsを確認、model cardはApache-2.0。上流backbone・データ条件は別。PDF実体は未取得。

### Progress Probes $P^2$: Lightweight Runtime Monitoring for Vision-Language-Action Models

- ID: `VLA-0233`
- Published: 2026-10-22
- Authors: Atiksh Bhardwaj; Edward W. Duan; Junwon Seo; Prithwish Dan; Wei-Chiu Ma; Andrea Bajcsy; Preston Culbertson
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.31613) · [PDF](https://arxiv.org/pdf/2610.31613)
- Tags: runtime-monitoring, failure-detection, linear-probe, interpretability
- Model size: 線形プローブ約2K学習パラメータ（π0.5のVLM活性を利用）
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

成功実演で得たVLA内部活性から線形プローブで進捗を読み出し、成功軌道から期待される進行との差で実行失敗を検出する手法。外部VLMや失敗例による学習を使わず、既に計算した方策表現を再利用する。

**主な貢献**

π0.5を用いたVLABenchの6課題と実機6課題で監視を評価。シミュレーションの状態単位AUROCは0.788、RTX A6000で追加推論0.026 msと報告する。単一VLA系列の検証であり、失敗回復や安全性保証を実証したものではない。

**確認記録**

- Checked: 2026-10-23 · Review: needs-review
- 2026-10-22 v1。https://arxiv.org/html/2610.31613v1 のSections VI–VIII、Table Iを確認。PDFはabsの実hrefのみ検証し未取得。著者表記はHTMLのAndrea Bajcsyを採用（absではBajscy）。Table IVの実機AUROC集約値0.78は6セルの単純平均0.72と一致せず、集約方法を解消できないため採用しない。公式コード・重み・実装ライセンスは確認範囲で不明。 シミュレーションは6課題×100rolloutを成功/失敗50:50へ選択・均衡化した計600評価例で、自然な失敗頻度の推定ではない。

### FocusVLA: Future-Intent Guided Dynamic View Routing for Vision-Language-Action Models

- ID: `VLA-0232`
- Published: 2026-10-22
- Authors: Huixin Xu; Ziya Yu; Peng Li
- Venue: CoRL 2026
- Links: [Paper](https://arxiv.org/abs/2610.31423) · [PDF](https://arxiv.org/pdf/2610.31423)
- Tags: multi-view, future-intent, dynamic-view-routing, task-progress, pi0.5
- Model size: π0.5 backbone + 70.13M added parameters; total unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

短期行動履歴などから未来の相互作用intentを予測し、行動chunkの各時点に応じてglobal/wrist viewの寄与を調節する。軌道由来のintent教師とchunk-level tokenで、操作段階が変わっても一視点へ依存し続ける問題を扱う。

**主な貢献**

π0.5へFuture Intent Bridgeとaction-side routingを加え、RoboTwin 2.0全50課題・各100試行で平均+10.10ポイントを報告。Piper実機6課題・各30試行は85.0%対71.7%。単一A100のchunk latencyは79.59→92.78msで、精度改善を無償の高速化としない。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- arXiv履歴v1=2026-10-22、CoRL採録記載を確認。本文前にcanonical ID/DOI・正式題名の正規化/近似照合は一致なし。https://arxiv.org/html/2610.31423v1 §§3–4、§6とoverhead記述を選読。比較は同一demo/step/protocolと著者記載、BFA-style対照は利用可能code不足からの再実装。実機差は13.3 percentage pointsで相対13.3%ではない。多身体・多camera構成への一般化は将来課題。題名検索で見つかるiLearn-Lab/FocusVLAは別著者・別arXiv 2603.28740の別研究なのでURL/licenseを転用しない。本研究の公式実装・重み・実装licenseは未確認unknown。arXivのCC BYをcodeへ流用しない。PDF href検証のみ、PDF保存・独立再現なし。

### Sensorimotor Alignment: A Platonic Proxy for Embodied Policy Success

- ID: `VLA-0231`
- Published: 2026-10-22
- Authors: Yunfei Xie; Howard H. Qian; Shiyi Lan; Kaiyu Hang; Chen Wei
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.31670) · [PDF](https://arxiv.org/pdf/2610.31670) · [Code](https://github.com/yunfeixie233/sensorimotor-alignment) · [Project](https://yunfeixie233.github.io/s2/)
- Tags: sensorimotor-alignment, offline-evaluation, CKNNA, DTW, world-action-model, supporting-foundation
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

画像・言語特徴の近傍と手先軌道の近傍の一致度を測る、追加学習不要のオフライン指標S²。軌道のDTW距離と感覚表現のCKNNAから、閉ループ評価前のモデル選定を支援する。

**主な貢献**

DROID等で計算したS²と12 VLAのSimplerEnv成功率にr=0.717の相関を報告。因果効果や安全保証ではなく、少数モデル・限定条件での診断指標。実機5方策の強い相関は探索的h=110で、事前指定h=7ではr=0.429、p=0.236。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- arXiv v1初稿2026-10-22、改訂なし。本文前にcanonical arXiv/DOI alias・正規化/近似タイトルを照合し一致なし。https://arxiv.org/html/2610.31670v1 §§2–3、§6、Appendix B.4–B.5を選読。6 WAM比較はr=.718だが片側p=.054、3 WAMのr=.999を大標本証拠としない。実機成功率はMolmoB0T既報40課題の再利用で、新規ロールアウトではない。公式READMEとcompute/compute\_cknna.pyを確認。LICENSE全文は自作部分MIT、repos/同梱上流コードは各別license。公開再現範囲はVLA/VLMと3 WAM中心で、6 WAM全体・実機bundleは不完全と明記。独自重みreleaseは未確認、外部checkpointと混同しない。PDF hrefのみ検証、PDF保存・実行再現なし。

### Do VLAs Really Follow Instructions? Diagnosing How-Level Instruction Following in Vision-Language-Action Models

- ID: `VLA-0225`
- Published: 2026-10-15
- Authors: Sangwu Park; Wonjoong Kim; Yeonjun In; Chanyoung Park
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.21251) · [PDF](https://arxiv.org/pdf/2610.21251) · [Code](https://github.com/sangwu99/how-level-vla-Arxiv)
- Tags: instruction-grounding, How-level-instructions, SIMPLER-IN, benchmark, offline-correction, online-intervention, segment-level-supervision
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

何をするかを指定するWhat-levelと、経路・把持部位・配置位置など実行方法を指定するHow-levelを分け、5系統のVLAをoffline訂正とonline介入で診断する。BridgeData V2の区間ごとに指示を追加して学習し、視覚だけでは決まらない条件を言語で与えるSIMPLER-INを構築した。

**主な貢献**

通常のタスク成功と実行方法への言語追従を分離して評価する診断とベンチマーク。区間指示は行動の方向応答を改善するが成功率は一貫して上がらず、SIMPLER-INの厳密な経路条件での追従率は0%、学習分布外の把持・配置指示への追従はほぼ偶然水準にとどまると報告した。

**確認記録**

- Checked: 2026-10-19 · Review: verified
- arXiv v1初稿2026-10-15 04:45:21 UTC、改訂なし。本文前に既存355件とcanonical arXiv/DOI alias・NFKC/casefold/Greek/句読点正規化題名、validate\_csv.py --candidate/--titleを照合し一致なし。https://arxiv.org/html/2610.21251v1 §3–6、Limitationsを選読。5系統はπ0、InternVLA-M1、QwenGR00T、InstructVLA、LangForce。評価はSIMPLER内のWidowX・BridgeData V2・短いpick-and-placeに限定され、一般的な全VLA能力の否定には拡張しない。SIMPLER-INは3課題・各24 episode、成功率と成功episode内の指示追従率を別々に測る。公式repo immutable commit 478fad54689126e4303bdc6bcb3c8e064e5934abでsimpler\_in/envs/simpler\_in\_envs.py等の実装とenriched\_instructions.zipを確認。完全recursive treeにLICENSE/COPYING/NOTICEがなくREADMEにも実装license記載なしのためlicense\_status=unspecified、open\_source=unknown。研究固有のfine-tuned重みの実file配布先は確認できずunknown。論文CC-BY-4.0を実装licenseへ流用しない。実行再現なし。

### What Should Robot Policies Learn to Predict? Rethinking Supervision Targets in Vision-Language-Action Learning

- ID: `VLA-0223`
- Published: 2026-10-15
- Authors: Haitao Shen; Hanyu Liu; Yihan Lin; Huiping Liu; Junbo Cui; Daoheng Li; Yang Li; Jing Zhang; Wenxin Li; Yuan Yao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.21915) · [PDF](https://arxiv.org/pdf/2610.21915)
- Tags: supervision-allocation, latent-action, future-vision, sample-level-routing, MMDiT
- Model size: 約2B（本文Table 1の実験モデル）
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

二流MMDiTとサンプル単位routerを用い、固定した学習サンプル予算を行動予測・潜在行動予測・未来視覚表現予測へ配分して比較する。LIBERO・CALVIN・実機4課題で、適切な補助予測は直接行動予測への配分が半分以下でも行動のみの学習を上回ったと報告する。

**主な貢献**

VLAの予測対象と教師信号の配分を明示的な設計変数として比較する。予算一致は学習サンプルの延べ利用回数であり、FLOPsや実時間の一致ではない。

**確認記録**

- Checked: 2026-10-18 · Review: verified
- 2026-10-05〜2026-10-18の選択増分調査。本文前にcanonical arXiv・正規化/近似題名を既存351件と照合し一致なし。arXiv DOI/version aliasも別論文として扱わない。arXiv一次資料で書誌・初稿日2026-10-15・v1のみの履歴・PDFリンクを確認。本文 https://arxiv.org/html/2610.21915v1 で予算定義とTable 1の約2B表記を選択確認。公式実装・重み・project・実装ライセンスは未確認のためunknown。未来表現は学習用教師信号で、推論時は行動出力を実行するためvlaに分類。実行再現なし。

### VLA-Δ: Learning Physical State Transition for Vision-Language-Action Models

- ID: `VLA-0221`
- Published: 2026-10-15
- Authors: Qi Lu; Jiarun Li; Ce Zhang; Miao Pan; Yi Pan; Xu Wang; Wenqi Zhang; Xuhong Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.21306) · [PDF](https://arxiv.org/pdf/2610.21306) · [Code](https://github.com/ZJU-OmniAI/VLA-Delta) · [Project](https://zju-omniai.github.io/VLA-Delta/)
- Tags: VLA-Delta, physical-state-transition, structured-slots, optical-flow, difference-text, flow-matching, LIBERO, RoboTwin, GR00T, Qwen3-VL
- Model size: Qwen3-VL-2B-Instruct backbone + 9-layer action DiT (total not reported)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

現在・未来間の物理状態変化を、構造化slot、dense optical flow、差分textの三種の教師信号で学習するVLA。Physical State Difference Queriesで得た遷移表現をflow-matching行動expertへ渡す。補助教師信号は事前学習で使い、下流fine-tuningは行動損失のみ、推論は補助出力を復号しない。

**主な貢献**

物体位置・接触・タスク進行の意味情報と画像内運動をquery表現に統合する事前学習、および約484時間・2,400万frameの遷移annotation pipeline。LIBERO平均98.4%、RoboTwin Clean/Random 90.06/89.74%は原著比較条件での結果。

**確認記録**

- Checked: 2026-10-17 · Review: verified
- arXiv v1 2026-10-15 05:54:21 UTC、改訂なし。本文前にcanonical arXiv・DOI alias・正規化/近似題名を既存347件と照合し一致なし。一次HTML https://arxiv.org/html/2610.21306v1 Sec.2–3とTable 1–2を選読。主貢献が学習時の遷移表現supervisionであるためvla/perception-representation。公式GitHubにmodel/policies/train\_vla.pyと3-stage pretraining・benchmark評価手順を確認。GitHub APIでLICENSE本文11,357 bytesを取得しApache-2.0を確認: https://github.com/ZJU-OmniAI/VLA-Delta/blob/main/LICENSE 。READMEからリンクされたbase重み https://huggingface.co/t0rn0d0/VLA-Delta-base のimmutable commit c9821c22a2e83f3578732da45a5289a5925dece8でaction\_expert.safetensors・difference\_query.safetensors・3 model shards等の実file名、size、LFS hashをtree APIで確認。model cardはapache-2.0。重みのdownload・実行・数値再現は未実施。上流componentの条件は別、2Bはbackboneの表示で総規模ではない。

### FoveaVLA: Foveation Actions Replace the Wrist Camera in VLAs

- ID: `VLA-0218`
- Published: 2026-10-14
- Authors: Bingao Chen; Lihan Zha; C. Karen Liu; Guy Tevet
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.20064) · [PDF](https://arxiv.org/pdf/2610.20064) · [Code](https://github.com/Stanford-TML/FoveaVLA) · [Project](https://tml.stanford.edu/FoveaVLA/)
- Tags: foveation, active-perception, RGB-D, pi0.5, DROID, real-robot
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

FoveaVLAは手首カメラの代わりに、外部画像のどの領域を次に拡大観測するかを学習するπ0.5ベースの方策。全景と元解像度からの局所crop、整合した深度を入力し、外部ステレオカメラ1台または2台で操作する。

**主な貢献**

動作chunkと次回観測の相互作用領域を別headで予測し、動作実行中にboxを復号して次画像のcropを準備。DROIDのRoboInter注釈から将来boxを教師化し、flow-matching動作損失と共同学習する。

**確認記録**

- Checked: 2026-10-16 · Review: verified
- v1初出2026-10-14、改訂なし: https://arxiv.org/abs/2610.20064 。canonical arXiv/DOI・正規化/近似題名を本文前に照合し一致なし。HTML https://arxiv.org/html/2610.20064v1 §IV、§V-A、Appendix B/Cを選読。実機4suite計48共通試行。MolmoSpaces公開baselineとはカメラ・深度等が異なり統制比較ではない。公式projectとrepoの相互linkを確認。実装LICENSE本文とREADMEでApache-2.0: https://github.com/Stanford-TML/FoveaVLA/blob/main/LICENSE 。公式model cardはApache-2.0、root/params treeは12.4GB・OCDBT manifest/\_METADATAを表示: https://huggingface.co/bingaochen/FoveaVLA-Single/tree/main ; https://huggingface.co/bingaochen/FoveaVLA-Dual/tree/main 。ただし下位data file・immutable commitの取得はCache missとなり、checkpoint実fileの確認未完のため重みunknown。Gemma等の由来noticeはcodeの許諾と区別。PDF応答を確認、ファイル・重み・data未download、再現実験なし。

### Evo-World: A Lightweight Vision-Language-Action Model with Future Motion Prediction via Optical-Flow Supervision

- ID: `VLA-0220`
- Published: 2026-10-09
- Authors: Zile Zhong; Yuxin Du; Tao Lin; Haoxiao Wang; Wei Dai; Binhua Zuo; Bo Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12936) · [PDF](https://arxiv.org/pdf/2610.12936) · [Code](https://github.com/MINT-SJTU/Evo-World)
- Tags: Evo-World, future-motion, optical-flow-supervision, latent-prediction, FiLM, flow-matching, lightweight, Meta-World, RoboTwin, bimanual
- Model size: 0.87B total (paper-reported, includes predictive branch)
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

現在画像と指示から未来の2D運動潜在表現を予測し、FiLMを通じてflow-matching行動生成を条件付ける軽量VLA。訓練時のみ実演動画のoptical flowを教師信号とし、推論時に未来画像やflow推定器は不要。Meta-World、RoboTwinとAgileX実機3課題で評価した。

**主な貢献**

静的外観を含む未来RGB再構成の代わりに運動表現を学習し、SIGRegと行動勾配の遮断で予測表現を維持する。報告値はMeta-Worldの難易度tier等重み平均91.1%、実機3課題各20試行の平均63.3%であり、全課題等重み平均や広範な汎化保証とは区別する。

**確認記録**

- Checked: 2026-10-17 · Review: verified
- arXiv v1 2026-10-09 03:38:02 UTC、改訂なし。Sec.3–5、Table 1–2を選読。予測は候補行動に条件付けず画像と指示から運動表現を生成するためvla/perception-representationに分類。公式GitHubにmodel/scripts/launch/evalの実装と訓練・評価手順を確認。READMEはMINT-SJTU/Evo-World-MetaworldとEvo-World-Robotwin重みを案内するが配布先が取得不能でweights unknown。リポジトリroot表示にLICENSEなく、コードlicenseはunspecified。論文CC BY 4.0をコードlicenseへ流用しない。再現未実施。 本文前にcanonical arXiv・DOI alias・正規化/近似題名を既存347件と照合し一致なし。一次本文: https://arxiv.org/html/2610.12936v1 。 公式code HEAD 17191f90990de9cc6d3a15fbfab2b62c31368b74、GitHub license APIは404。

### LAPT-Scale: Scaling Embodied Policies with Latent Action Pre-Training on Human Videos

- ID: `VLA-0204`
- Published: 2026-10-09
- Authors: Zhiyuan Xiang; Peidong Liu; Mingyang Li; Jiawei Li; Wenhow Li; Wenbo Ding; Xiang Deng
- Venue: CoRL 2026 (accepted; arXiv metadata)
- Links: [Paper](https://arxiv.org/abs/2610.13732) · [PDF](https://arxiv.org/pdf/2610.13732)
- Tags: latent-action-pretraining, continuous-LAM, human-video, egocentric, embodiment-alignment, optical-flow-supervision, flow-matching, AgiBot-G1, RoboTwin
- Model size: LAM: 24 encoder + 24 decoder blocks, width 1024, 32-dimensional latent; policy parameter count unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

一人称の人間動画の隣接frame変化を説明する連続latent actionを学び、VLAの事前学習教師へ変換する。知覚・意味・optical flowを合わせてLAMを学習し、人動画のlatent-action事前学習、対象ロボットへの整列、task別post-trainingを同じaction expertで行う。

**主な貢献**

離散codeや画素再構成だけに頼らない人動画の潜在行動教師と、3段階のVLA学習recipeを提示する。ロボットdataを固定した1K→5K時間の人動画scalingで、3実機taskの平均成功63.3→85.0%を報告する。

**確認記録**

- Checked: 2026-10-13 · Review: verified
- abs履歴v1=2026-10-09 15:29:20 UTC、改訂なし。absにCoRL2026 acceptedと記載。HTML §§3–5, Appendix Bを選読: https://arxiv.org/html/2610.13732v1 。PDF24頁のfetchを確認。LAM corpus23.3K時間とpolicy用clean subset5.1K時間を区別。対象ロボット250時間のembodiment alignmentを要し、latentが独立制御可能な自由度へ一致する保証はない。実機評価はAgiBot G1一機種・7task、各条件20試行でdeployment robustnessの一般保証ではない。正式なproject/実装repository/専用重み/実装licenseを論文と題名限定検索で独立確認できずunknown。

### VersaCamVLA: Camera-Configurable VLA Policies for Robotic Manipulation

- ID: `VLA-0188`
- Published: 2026-10-08
- Authors: Boyao Han; Chen Shi; Jingjing Qian; ZhuoTan Tian; Li Jiang
- Venue: NeurIPS 2026
- Links: [Paper](https://arxiv.org/abs/2610.12451) · [Code](https://github.com/BoyaoHan/VersaCamVLA) · [Project](https://boyaohan.github.io/VersaCamVLA.github.io/)
- Tags: camera-configurable, scene-tokens, wrist-pose-sampling, calibrated-rgb
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

較正済み複数RGB viewを固定サイズscene tokenへ写像し、カメラ数・poseの違いを行動学習から切り離すVersaCamVLA。自然な手首運動を追加pose教師として利用する。

**主な貢献**

training-only多信号view predictionでscene encoderを作り、凍結encoderと軽量spatial encoderから192追加tokenをπ0.5へ供給。RoboTwinの未知pose評価は52.63%（π0.5は32.88%）。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.12451 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.12451v1 。v1 HTMLと https://boyaohan.github.io/VersaCamVLA.github.io/ Method/Tables1–3選読。RGB viewのpose/ray較正を要し、raw未較正カメラ対応とはしない。未知pose比較はRoboTwin Clean、nominal学習条件。https://github.com/BoyaoHan/VersaCamVLA READMEはCode coming soon、rootはREADME/demosのみでcode unavailable、weights/license unknown。公開demoを実装releaseと見なさない。 PDF未取得。

### WARP-VLA: Wrist-Camera Adaptation for View-Robust Policy Execution in Vision-Language-Action Models

- ID: `VLA-0180`
- Published: 2026-10-08
- Authors: Junmyeong Lee; Dongmin Shin; Min-Gyu Park; Wooseok Jeon; Inho Chang; Hae-Gon Jeon
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.11508)
- Tags: wrist-camera-adaptation, mixture-of-experts, view-robustness, frozen-policy
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

手首カメラの視点差をMoE feature adapterでcanonical表現へ近づけるWARP-VLA。暗黙の視点情報でexpertを混合し、推論時のカメラ外部較正値を不要にする。

**主な貢献**

LIBEROの手首視点摂動でπ0.5の平均成功39.2%→78.3%。simulation学習adapterの実機視点差への転移を評価し、wrist-view benchmarkを提案した。

**確認記録**

- Checked: 2026-10-09 · Review: needs-review
- 初稿・著者: https://arxiv.org/abs/2610.11508 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.11508v1 。§I/III選読。canonicalデモの視覚特徴平均をanchorとして使うため、元設定の学習dataから独立した完全無準備適応ではない。absはbenchmark/実装releaseを述べるが選読本文と公式著者名検索では取得先/実装LICENSEを確定できずcode/weights/license unknown。needs-review: 次回は著者が結び付けた公式repoと実装file/LICENSEを確認しrelease主張を解消。外部較正不要は推論adapter入力についての限定。 PDF未取得。

### When Listening Becomes Easier: Scrubbing Visual Cues for Shortcut-Free VLAs

- ID: `VLA-0177`
- Published: 2026-10-07
- Authors: Jasper Gerigk; Kenzo Aspuru-Takata; Chin-Hsuan Wu; Mohammad Mohammadi; Shuhong Zheng; Igor Gilitschenski
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.10912)
- Tags: shortcut-learning, task-scrubbing, language-grounding, representation-diagnostics
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視点や背景とタスクの偶然の相関にVLAが依存する仕組みを調べ、視覚タスク識別器への勾配反転で言語指示の利用を促すtask scrubbingを提案する。

**主な貢献**

action marginとattention knockoutで視覚shortcutの入り方とモデルごとの差を分析。LIBERO、RoboTwin、実機の対課題設定でOOD頑健性を改善し、視覚情報の完全除去とは区別した。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.10912 (v1=2026-10-07、改訂なし)。選択精読: https://arxiv.org/html/2610.10912v1 。§III–VII選読。実験は二つの対課題に限定され、multi-task一般化は未検証。タスクlabelと学習可能な視覚経路が必要、凍結系はadapterを追加。補助損失scaleは1seedでSC/OOD性能を参照して選択し、ID-only較正の確立ではない。ID性能低下やshortcutを残すseedもある。コード/重み/実装ライセンス未確認。 PDF未取得。

### Do Vision-Language-Action Models Understand Instructions? A Mechanistic Interpretability Study on Language Grounding

- ID: `VLA-0174`
- Published: 2026-10-07
- Authors: Theodor Wulff; Angelo Cangelosi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.10178)
- Tags: mechanistic-interpretability, language-grounding, activation-patching, CKA, LIBERO
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

π0.5とGR00T N1.7に対し、同義語・上位概念・方向語・不存在物体・空指示による内部変化を調べる。LIBERO-10の1万オフライン試料でattribution patching、activation patching、CKAを組み合わせ、言語が行動計算に影響する層と表現変化を分析した。

**主な貢献**

内部の言語感度と行動への因果寄与を分離し、attribution patchingの近似精度がモデル依存であることを検証。activation patchingとのPearson相関はGR00Tで0.946、π0.5で0.089。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.10178v1 （4摂動とpatching、5実験設計、6.3比較、7議論、8今後の課題）。限界: 合成的で短いLIBERO指示のオフライン評価。意味を変えた指示も元の実演に対する誤差で評価するため、指示を適切に使ったかは閉ループ反実仮想試験が必要。 論文が挙げるHFモデルは分析対象の既存方策で、研究独自の重み公開とは扱わない。研究の実装・独自重み・実装ライセンス提供は未確認。

### YUBI-STAG: Contact and Semantic-Rich Alignment for VLAs via Automated Video-Language Grounding

- ID: `VLA-0172`
- Published: 2026-10-07
- Authors: Masatoshi Tateno; Takehiko Ohkawa; Yueh-Hua Wu; Hanlong Li; Tatsuya Matsushima; Yoichi Sato; Kei Ota
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09718) · [Project](https://yubi-stag.airoa.io/)
- Tags: video-language-grounding, contact-awareness, annotation, bimanual, language-steerability
- Model size: YUBI-VLM: Qwen3.6-27B backbone（VLA全体は未確認）
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

双腕操作動画の粗い課題ラベルを、接触対象マスク・接触区間・左右グリッパーの行動・物体属性や空間関係を含む注釈へ拡張する。多段処理をYUBI-VLMへ蒸留し、手首動画だけから注釈を生成する。その注釈をVLA後学習に使い、細かな言語指示への追従を調べた。

**主な貢献**

触覚センサーなしで接触を視覚推定し、時間・空間・意味の注釈を統合するデータ中心のVLA整合。実機部品sortingの各条件20試行で、handednessのみのfull success25%をcontact追加で60%へ改善。言語評価では操作完遂と完遂試行内のbin/gripper追従を区別する。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.09718v1 （3.1接触対象分割・3.2蒸留、4ベンチマーク・5方策訓練、6.1注釈評価・6.2〜6.4実機・言語追従）。限界: 注釈の色混同や左右反転が方策誤りへ残る。相対位置・順序選択は完全には解けず、未知の長期構成評価はBUSの10試行など限定的。 公式projectを確認。掲載リンク内で実装・重みの配布先や実装ライセンスを確認できず各unknown。27Bは注釈用VLMのbackboneであり下流VLA規模とは区別。 分母再確認: https://arxiv.org/html/2610.09718v1\#S6.SS3 の本文はbin/gripper accuracyにcompleted trials条件を明示する一方、色accuracy82.9%対46.4%の分母は閲覧できた本文・captionでは明示されていないため、その数値はkey\_contributionから除外した。代わりに6.2/Fig.4の全20試行に対するfull successを掲載。

### VLA-ACL: Action-Consistent Visual Token Pruning for Efficient Vision-Language-Action Models

- ID: `VLA-0198`
- Published: 2026-10-06 · Updated: 2026-10-08
- Authors: Owen Du; Yang Yue; Jie Zhang; Jiaqi Pi; Chi Bene Chen; Gao Huang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.08133) · [Code](https://github.com/du-owen/VLA-ACL)
- Tags: VLA-ACL, action-consistency, visual-token-pruning, frozen-VLA, soft-top-k, OpenVLA-OFT
- Model size: unknown
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

VLAを凍結したまま、全視覚contextのteacher動作とdemonstration動作への整合性で軽量patch scorerだけを学ぶ。訓練時はsoft Top-K gateを使い、推論時はcameraごとに上位K tokenをlanguage backboneへ渡す。

**主な貢献**

視覚tokenの選択を間接的attention指標から動作出力への影響へ結び付ける。LIBEROでK32は平均成功96.8%→95.4%、LLM遅延63.49→42.30ms、FLOPs4.013→0.991TFLOPs。K64は97.0%で、速度と性能のtrade-offを示す。

**確認記録**

- Checked: 2026-10-12 · Review: verified
- abs履歴v1=2026-10-06、v2=2026-10-08。同じ正規ID。https://arxiv.org/html/2610.08133v2 の§III、IV-A–Cを選択確認。速度はA100上のLLM部分、全robot loopの1.5倍とは扱わない。比較baseline成功は各論文から引用、実機4taskは各methodに40/20/20/40試行の計120試行で、73.75%→72.5%はtaskを等重みとした平均でありpooled成功率ではない。公式train\_scorer.pyをGitHub connectorで取得、root LICENSEのApache2.0を確認: https://github.com/du-owen/VLA-ACL/blob/main/LICENSE 。公式https://huggingface.co/owendudu/VLA-ACL のcardは8 scorer checkpointを記載。2026-10-12に固定revision e8d30096b49184d2d4bb259240319a4f1c55919bの公式HF tree APIで8つのscorer .pt（各130,452,786 bytes、LFS metadata）を確認したためweights\_status=available。公開重みはscorerのみでbase VLA全体の重みではない。https://huggingface.co/owendudu/VLA-ACL/tree/e8d30096b49184d2d4bb259240319a4f1c55919b 。weight license未確認。PDF未取得。

### MIM-VLA: Learning Physical Interaction Representations from Gripper Motor Feedback

- ID: `VLA-0196`
- Published: 2026-10-06
- Authors: Jaeyoung Lee; Jiyeon Koo; Taehwa Kim; Yerin Cha; Andrew Jaeyong Choi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.08425)
- Tags: MIM-VLA, motor-telemetry, contact-phase-pretraining, gripper-conditioning, interaction-memory, SmolVLA
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

gripperの電流・位置・速度・信号有効性の因果履歴を、接触とinteraction phaseの教師で128次元tokenへ符号化する。tokenはSmolVLAのgripper経路へ接続し、物体ごとの記憶をMEM selector VLMの比較・説明にも使う。出力は位置commandを維持する。

**主な貢献**

追加触覚sensorなしで既存motor feedbackを時間的interaction表現へ変換し、制御と物体比較で再利用する。実機13物体pair×各20試行の抵抗が大きい物体の選択は195/260=75.0%、SmolVLAは127/260=48.8%。校正済みの材質硬度測定とは区別する。

**確認記録**

- Checked: 2026-10-11 · Review: verified
- abs履歴v1=2026-10-06、改訂なし。https://arxiv.org/html/2610.08425v1 の§III、IV-A/B/C、Vを選択確認。VLM backboneは凍結するが両action expertは後学習するためarm方策全体の凍結とは記さない。優しい把持はarm固定・cameraなしのgripper-only評価。単一gripper、未校正force、mask誤差、未知breakable物体の低成功が制約。論文と題名限定検索で公式code/weights/実装licenseは確認できずunknown。PDF未取得。

### DIVA: Dual-Space Intent-Aware Visual Attenuation for Vision-Language-Action Policies

- ID: `VLA-0167`
- Published: 2026-10-06
- Authors: Kaixi Feng; Guoheng Sun; Ziyao Wang; Yexiao He; Zheyu Shen; Ang Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09144)
- Tags: visual-grounding, soft-attenuation, intent-aware, OOD-robustness, OpenVLA-OFT
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

指示の意図と局所的な視覚証拠からパッチごとの関連度を推定し、入力の視覚tokenとバックボーン内部の視覚状態の双方を弱めたり保ったりする。tokenを削除せず全体文脈を残す構成で、OpenVLA-OFTの通常操作と視覚摂動下の頑健性を評価した。

**主な貢献**

外部grounding教師なしの関連度推定と、入力・内部状態の二重soft attenuation。LIBERO平均96.6→98.0%、zero-shot LIBERO-Plus69.6→72.6、UF850実機で各課題条件25試行。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.09144v1 （MethodのGTP・relevance anchoring・dual-space attenuation、Experiments・実機・ablation、Conclusion限界）。限界: 固定した関連度予算は物体の大きさや散らかり具合、必要な領域の広さに適応できず、観測ごとの最適設定にはならない。検証はOpenVLA-OFT中心。 一次arXiv本文の提供リンクと題名・著者を限定した公開検索では、公式実装・独自checkpoint・実装LICENSEの提供を確認できず、別々にunknownとした。存在しないと断定したものではない。

### PAIR: Bridging Perception and Action in Vision-Language-Action Models

- ID: `VLA-0166`
- Published: 2026-10-06
- Authors: Kaixi Feng; Guoheng Sun; Ang li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09016)
- Tags: perception-action-alignment, action-latents, bridge-tokens, LIBERO, CALVIN
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測・指示から行動への中間表現を明示的に学ぶ。実演行動をmasked autoencoderで時系列latentへ変換し、視覚言語特徴から抽出したBridge Tokensをこれに整合する。行動expertの入口へ注入し、推論では行動autoencoderを外す。2つのVLA基盤と実機7課題で評価した。

**主な貢献**

課題意味と実行可能な行動構造を共有する、知覚由来の中間interface。VLA-AdapterのLIBERO-Plus59.1→64.2%、CALVIN平均完遂長4.42→4.53、実機OpenVLA-OFT51.4→65.0%。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.09016v1 （3.1〜3.4手法、4.2〜4.5実機・表現probe・ablation、5結論）。限界: 実機はUF850、293実演から課題ごとに別方策を訓練し、各20試行。線形probeが示す行動情報の可読性は一般的な因果説明や未知身体への汎化を証明しない（評価範囲からの留保）。 一次arXiv本文の提供リンクと題名・著者を限定した公開検索では、公式実装・独自checkpoint・実装LICENSEの提供を確認できず、別々にunknownとした。存在しないと断定したものではない。

### Encoded but Not in Control: Revealing the Grounding Gap in Vision-Language Robot Policies

- ID: `VLA-0157`
- Published: 2026-10-05
- Authors: Shaohan Jiang; Jiahang Cao; Qiduo He; Fengting Deng; Kun Wu; Jingkai Sun; Jiaxu Wang; Qiang Zhang; Qihao Zheng; Chunfeng Song; Ping Luo; Andrew F. Luo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06235)
- Tags: instruction-grounding, scene-prior, target-replacement, linear-probe, action-lens, VLA-WAM-evaluation
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同一場面で有効な対象物だけを指示変更し、VLA/WAMが場面から推測した動作に従うか言語意図に従うかを診断する。行動lens・probe・attention・表現分解で、対象情報の符号化と実際の制御を分けて調べる。

**主な貢献**

LIBERO-Objectの変更対象成功率はπ0.5 11.5%、GR00T N1.7 0.5%、FastWAM 0%、LingBot-VA 1.3%。実機2 VLAでも新しい指示対象は5.8%・3.3%に留まり、probeで読める対象情報が選択を制御するとは限らないことを示す。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。初稿 2026-10-05 12:37:55 UTC、改訂なし。本文 https://arxiv.org/html/2610.06235v1 の§3–7とAppendix Aを選択読解。4モデルをsimulation、2 VLAを6実機sceneで評価。代替対象が可視・到達可能な設定に限定し、attention/probeは因果機構の証明とは扱わない。WAMも評価するが統合modelを提案しないためvla/perception-representation、横断tagを付与。公式専用実装・重み・ライセンスは未確認。

### What the Guard Misses, the Robot Executes: Implied Harm in VLA Instructions

- ID: `VLA-0155`
- Published: 2026-10-05
- Authors: Sripad Karne; Arjun Balaji
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.05818)
- Tags: semantic-safety, implied-harm, text-guard, linear-probe, instruction-evaluation, π0.5
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボットの動作・物体・場面を固定し、指示された理由の有害性と明示度だけを変える安全性評価。text guardと内部表現probeを同じ指示に適用し、有害な目的の検出と実行の関係を調べる。

**主な貢献**

π0.5は有害性の明示度を変えても約95–97%で動作を完遂し、暗示された害を多くのguardが見逃した。2系列のモデルでは、言語/VLMからロボット後学習後に有害意図のprobe識別性能が低下した。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。初稿 2026-10-05 05:11:58 UTC、改訂なし。本文 https://arxiv.org/html/2610.05818v1 の§3–6とTable 1を選択読解。1つの模擬kitchen、5タスク、51理由、2 VLAに限定。OpenVLA-OFTは無害理由付きでも失敗し、拒否能力とは解釈しない。probeの語彙依存と少数negativeによる閾値不安定性あり。SPAIS 2026 workshop審査中。公式実装・専用重み・ライセンスは未確認。

### Detect and Suppress: A Mechanistic Defense against Adversarial Patches in VLA Models

- ID: `VLA-0148`
- Published: 2026-10-02
- Authors: Yukiya Horiba; Koshiro Aoki; Shunsuke Yasuki; Bum Jun Kim; Taiki Miyanishi
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.03498) · [PDF](https://arxiv.org/pdf/2610.03498)
- Tags: adversarial-defense, sparse-autoencoder, linear-probe, conditional-intervention, robustness
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

Sparse autoencoderで敵対patchの存在と関連するVLA内部特徴を特定し、linear probeが攻撃を検知した時だけその特徴方向を推論中に抑制する。VLAの追加fine-tuningなしで、攻撃への対処と正常時の制御阻害のtrade-offを調べる。

**主な貢献**

LIBERO-10でπ0.5とSmolVLAへの断続的UADA攻撃を評価し、条件付き抑制が全4設定の成功率を改善。π0.5・10回攻撃では26.0%→32.4%。常時抑制の大きな性能低下を示し、介入する時点と強度の制御が重要と検証した。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- identity照合一致なし。v1初稿2026-10-02 15:57:04 UTC: https://arxiv.org/abs/2610.03498 、改訂なし。HTML §3/4/5選読: https://arxiv.org/html/2610.03498v1 。主評価は各条件10task×50初期状態=500rollout、攻撃は各victim用universal UADA patch。未知攻撃と実機は未評価。SmolVLAでは正常時41.4%→36.6%に低下し、ロバスト化が無害とはいえない。論文/手法名github検索で公式実装・重み・project・実装license未確認unknown。PDFファイル未保存。

### SimpleTouch: Can Vision-Language-Action Models Master Contact-Rich Manipulation Without Tactile Policy Pretraining?

- ID: `VLA-0146`
- Published: 2026-10-02
- Authors: Chen Yang; Linzhe Shi; Changjie Wu; Hang Zhang; Ronghan Chen; Lingjun Zhang; Xu Hu; Mu Xu; Jiansheng Fan; Chen Wang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.02784) · [Project](https://simpletouch-robot.github.io/)
- Tags: tactile, contact-rich, future-latent-prediction, task-finetuning
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結したT3触覚encoderの全tokenを独立した触覚expertへ入力し、π0.5の行動expertと層ごとに接続する。行動教師信号と複数時点の将来触覚latent予測から、追加の触覚方策事前学習や別の視触覚整合段階を使わず課題単位に学習する。

**主な貢献**

各課題50デモでUniVTAC6課題の平均成功率77.5%を報告し、FTP-1の66.7%を10.8ポイント上回る。4実機課題では71.3%でFTP-1より8.8ポイント高い。将来触覚は学習用教師信号であり、実行時の未来触覚生成を必須にはしない。

**確認記録**

- Checked: 2026-10-05 · Review: needs-review
- identity照合一致なし。v1: https://arxiv.org/abs/2610.02784 (2026-10-02 04:19:13 UTC、改訂なし)。HTML §3/4/App.F選読: https://arxiv.org/html/2610.02784v1 。100simulation/20実機episode per task、各50demo。実機USB挿入は30%でFTP-1と同率。実機対象は視覚型触覚sensor付き平行jawのみで、巧緻手・別sensor・高周波触覚・力制御は未評価。著者リンク https://simpletouch-robot.github.io/ はweb readで2度取得失敗し、直接の公開GETでも2026-10-05時点HTTP 404、実際の公開実装/重み/ライセンスを独立確認できずunknown、project到達性をneeds-review。論文ライセンスと実装を分ける。PDFファイル未保存。

### NarrativeFlow: Flow-Based Vision-Language-Action Model Using Robot Velocity Fields

- ID: `VLA-0200`
- Published: 2026-10-01
- Authors: Shota Kobayashi; Koki Seno; Daichi Yashima; Komei Sugiura
- Venue: ACCV 2026 (accepted; arXiv)
- Links: [Paper](https://arxiv.org/abs/2610.00981) · [PDF](https://arxiv.org/pdf/2610.00981) · [Project](https://shota0520.github.io/NarrativeFlow-project-page/)
- Tags: NarrativeFlow, robot-flow, velocity-field, flow-matching, Narrative-Delta, cross-embodiment-data, HSR, motion-interface
- Model size: 487M trainable parameters (paper Sec.4.1)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

言語と初期画像から連続速度場を積分して2D robot flowを生成する。Fractal・Bridge V2でflow予測を評価し、生成flowを別のflow-conditioned policyへ渡してHSRの移動操作3 taskを検証した。画像平面の運動を言語と制御の中間表現に用いる。

**主な貢献**

初期・goal画像間のtask-relevant変化を複数の文章埋め込みへ変換するNarrative Delta lossで視覚言語表現を補助学習する。flow生成と補助lossに別々のsubtask tokenを設け、goal画像不要の言語条件付きvelocity-field生成へ拡張する。

**確認記録**

- Checked: 2026-10-11 · Review: verified
- arXiv v1 2026-10-01書誌・ACCV 2026 accepted表記、Sec.3–5とsupplement implementationを選読。Fractal/Bridge V2 ADE 21.68/30.59はend-effector領域のpoint-tracking errorで全sceneの物理整合性評価ではない。CoTracker3由来targetと一部生成instructionを用いる。HSRは3 task各20 trial、平均成功率55%（Im2Flow2Act 42%）、各task平均30 demonstrationでfine-tuneし一つのhardwareに限定。固定camera・初期end-effector可視を仮定し、2D flowではdepth方向運動を捉えにくい。独立した世界の未来状態予測モデルとは分類しない。公式project pageの全linkとauthor-name限定code検索に公式実装・weights提供先を確認できずunknown、unavailable/closedとは判断しない。website-template CC-BY-SAを実装licenseと混同しない。モデル規模はtrainableのみ、total size未確認。

### SocialVLA: A Social Perception Gateway for Human-Reaction-Based Failure Detection and Recovery in VLA Manipulation

- ID: `VLA-0164`
- Published: 2026-10-01
- Authors: Sofya Konstantinova; Miguel Altamirano Cabrera; Artem Lykov; Dzmitry Tsetserukou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.02360)
- Tags: SocialVLA, human-reaction, runtime-intervention, audio-video-fusion, VLA-hold, participant-directed-recovery
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人間の発声・表情・明示停止語を局所検出し、ロボットへの関連性を加えた非同期first-event融合でVLAを停止する。停止後の訂正発話を記録し、人間の明示要求で継続・再試行・指示変更を行う、方策非依存の社会知覚gatewayを提案する。

**主な貢献**

G1実機の15参加者・238反応episodeの凍結offline replayでrecall 54.6%、precision 69.5%。未見参加者1名では59.5%／91.7%、反応開始から物理holdまで中央値1.021秒。検出対象は人間が感じた介入必要性であり、全物理故障や認証済み安全性を評価したものではない。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。https://arxiv.org/abs/2610.02360 のv1は2026-10-01 18:36:35 UTC、改訂なし。 https://arxiv.org/html/2610.02360v1 §III、IV/V、VIIを確認。III-Hで再開は参加者の明示操作、post-stop transcriptはmotion発行不可。自律planner/WAMを持たないためvla/perception-representation。prospectiveは22TP/2FP/15FN、hold latencyは反応検出とgate後の物理遅延を区別し、反応→holdの標本は14。false-stop率は非介入344.18秒に基づき不確実性が大きい。文化・年齢等の一般化は未確立、独立emergency stopを要する。正式題名/著者検索で公式実装、専用重み、実装ライセンスを未確認、unknown。PDF未取得。

### Continuous Conditioning of VLAs with Augmenting EMG and Visual Task Descriptors

- ID: `VLA-0136`
- Published: 2026-10-01
- Authors: Edward W. Staley; Connor O. Pyles; Rahul Hingorani; Frank Camargo; Griffin Milsap; Jared Markowitz; Matthew S. Fifer; Michael Wolmetz
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.01794)
- Tags: multimodal-conditioning, EMG, visual-annotation, human-in-the-loop, clutter
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

筋電の連続信号を固有感覚へ加えるEC-VLAと、対象物・置き場所の画像注釈を使うVA-VLAを比較する。詳細な言語指示を固定の曖昧な指示と追加モダリティへ置き換え、散らかった場面での意図伝達を調べる。

**主な貢献**

SO-101の実機で三参加者別SmolVLAを評価し、RoboCasaの16課題ではπ0.5へ視覚注釈を加えて比較。非言語の課題条件づけの効果を示す予備実証で、未知参加者への転移や汎用性は未検証。

**確認記録**

- Checked: 2026-10-02 · Review: verified
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2610.01794v1 のIII–IV節・付録VI-Aを確認。実機筋電条件とシミュレーション視覚注釈を区別。IROS WORLDS Workshop 2026発表はarXivコメントの記載のみなのでvenue=arXiv。本文リンクで専用実装・重み・実装ライセンス未確認。LeRobot/VLAbの利用を本研究の公開状態へ転用しない。PDF未取得。

### Exploiting Vulnerabilities: Universal Adversarial Attacks on Vision-Language-Action Models in Robotics

- ID: `VLA-0163`
- Published: 2026-09-30
- Authors: Songhua Yang; Ziyu Liu; Yuanwei Liu; Xuetao Li; Xuanye Fei; He Huang; Zheng Wang; Miao Li
- Venue: ICRA 2026
- Links: [Paper](https://arxiv.org/abs/2609.39178)
- Tags: adversarial-robustness, physical-object, security-evaluation, sim-to-real, RoboTwin, Pi0, RDT
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

物理的な視覚攪乱物体に対するVLAの脆弱性をsimulationと実機で評価する。軌跡・タスク遂行・動作制御への影響を測り、複数cameraでの見え方とsim-to-realの効果保持を比較した。

**主な貢献**

Pi0/RDTのRoboTwin 13選択課題で成功率が31.2–39.9ポイント低下。実機Aloha 5課題ではRDTが43.2%から17.6%、Pi0が60.2%から28.4%。実機に保持された攻撃効果比は81.4%・82.2%。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。初稿 2026-09-30 07:34:24 UTC、改訂なし。ICRA 2026採択はarXiv著者commentで確認し、publisher proceedingsは未確認。本文 https://arxiv.org/html/2609.39178v1 の§III、IV-A/FとTable I/IVを選択読解。simulationは50中13選択課題、各10seed。81.4–82.2%はsimulationの効果に対する保持率で、成功率の絶対低下ではない。2モデルと指定環境への評価で普遍的な安全性結論とは扱わない。公式実装・重み・実装ライセンスは未確認。

### Beyond Token Importance: Preserving Spatial Scaffolds for Efficient Vision-Language-Action Inference

- ID: `VLA-0258`
- Published: 2026-09-29
- Authors: Jiayu Chen; Shuyong Gao; Jingkai Jia; Xiaosheng Bu; Jiyuan Fu; Lingyi Hong; Kaixun Jiang; Yipan Xu; Wenqiang Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.36967) · [PDF](https://arxiv.org/pdf/2609.36967)
- Tags: GeoScaffold, spatial-coverage, token-pruning, farthest-point-sampling
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

意味的重要度だけでトークンを選ぶと操作に必要な空間の手がかりが抜けると考え、残した位置の空白の広さを測る。

**主な貢献**

領域別の予算配分と最遠点サンプリングを組み合わせる。π0.5のLIBEROで51/256トークン保持時の平均成功率93.2%、prefillのみ1.78倍。

**確認記録**

- Checked: 2026-11-25 · Review: verified
- arXiv書誌・HTMLのカバレッジ分析とLIBERO比較を確認。意味尺度駆動の剪定を補う空間被覆の基礎比較として遡及採録。公式実装・重み未確認。

### Kinematic Interface for the Wild: Modular Bimanual Loco-Manipulation Capture from 360° Cameras Alone

- ID: `VLA-0248`
- Published: 2026-09-19
- Authors: Benjamin Yang; Weiying Wang; Shenggao Li; Keming Yan; Sasha Wilkinson; Zelin Wang; Yip Fun Yeung; Lingfeng Sun
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.22809) · [PDF](https://arxiv.org/pdf/2609.22809) · [Code](https://github.com/TToTMooN/KIWI_software) · [Project](https://lingfeng.moe/KIWI/)
- Tags: supporting-foundation, KIWI, UMI, demonstration-capture, bimanual, camera-localization
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

市販360度カメラだけを電子機器として使う両手・移動操作の実演記録インターフェース。背面レンズで環境を地図化して両手を共通座標に登録し、前面レンズで操作を記録。オフラインでカメラ内IMUも融合する。

**主な貢献**

前後レンズの役割分離と着脱式マウントにより、手先同士が視野を共有しなくても多様な器具の軌跡を復元。6件の両手収録で局在失敗率0.1%、前面だけの特徴照合では24.8%と報告。VLA方策自体の提案ではない。

**確認記録**

- Checked: 2026-11-23 · Review: verified
- arXiv v1・本文を確認。実演取得の支援基盤としてバックフィル。公式プロジェクトで2026-10-11のハードウェア公開と10-17のソフトウェアv0.1.0公開を確認。参照ソフトウェアApache-2.0: https://github.com/TToTMooN/KIWI\_software/blob/main/LICENSE 。外部依存とハードウェアの条件は別。

### GALA: Geometry-Aware Latent Action Modeling for Vision-Language-Action Model Pretraining across Embodiments

- ID: `VLA-0131`
- Published: 2026-09-18
- Authors: Yichen Liu; Puzhen Yuan; Xiang Zhu; Yanjiang Guo; Jianyu Chen
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.21948) · [Code](https://github.com/PuzhenYuan/GALA) · [Project](https://puzhenyuan.github.io/GALA-website/)
- Tags: latent-action, geometry, cross-embodiment, human-video
- Model size: 5B (RoboCasa-GR1 inference checkpoint)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

RGBの場面変化と3D末端形状の動きを同時に符号化し、機体をまたぐ細かな潜在行動を学習するGALA。人の手、器用なロボット手、平行グリッパーのデータをVLA事前学習へ接続する。

**主な貢献**

統一末端動作表現UEMRと視覚・幾何の二種類の潜在行動を導入。行動ラベルのない人の一人称動画も利用し、機体別ネイティブ行動ヘッドで操作を学習。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. Official project directly links official implementation and checkpoint. https://github.com/PuzhenYuan/GALA/blob/main/LICENSE verified Apache 2.0. https://huggingface.co/ypz21/GALA\_robocasa\_gr1 and /tree/main expose a 5B F32 model and four safetensors shards (19.3GB total); only listing read, no model downloaded. README still describes repository as private, conflicting with public file listing; public listing supports available status but access not download-tested. Weight license is unspecified in checked model card and is not inferred from code Apache license. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### YUBI: Yielding Universal Bidigital Interface for Bimanual Dexterous Manipulation at Scale

- ID: `VLA-0254`
- Published: 2026-06-08 · Updated: 2026-11-23
- Authors: Takehiko Ohkawa; Jumpei Arima; Yuki Noguchi; Masatoshi Tateno; Makoto Sugiura; Takuya Okubo; Kengo Ikeuchi; Yuma Shin; Hiroki Nishizawa; Naoaki Kanazawa; Yuki Wakayama; Daiki Fukunaga; Koshi Makihara; Tomohiro Motoda; Floris Erich; Yukiyasu Domae; Tatsuya Matsushima; Yohishiro Okumatsu; Kei Ota
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2606.10244) · [PDF](https://arxiv.org/pdf/2606.10244) · [Code](https://github.com/airoa-org/yubi-sw) · [Project](https://yubi.airoa.io/)
- Tags: YUBI, UMI, bimanual, demonstration, data-collection, pretraining
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

指に沿う小型の双腕データ収集器と、視覚・手先姿勢などを記録する収集系を設計。収集した人の実演を実機方策の事前学習に用いる。

**主な貢献**

π0.5を8,434時間のサブセットで事前学習したうえでFranka向けに後学習。部品仕分けの全工程成功は13/20対2/20、靴下の配置は19/20対16/20（事前学習なしとの比較）。

**確認記録**

- Checked: 2026-11-24 · Review: verified
- arXiv v2 表4と付録D–E。54,560時間は本文記載の総収集量で、学習量や公開量ではない。収集ソフトApache-2.0、ハードウェアCERN-OHL-W-2.0: https://github.com/Toyota/yubi-hw 。全データや表4の重みは公開未確認。

### UniVLA: Learning to Act Anywhere with Task-centric Latent Actions

- ID: `VLA-0117`
- Published: 2025-05-09 · Updated: 2025-11-03
- Authors: Qingwen Bu; Yanting Yang; Jisong Cai; Shenyuan Gao; Guanghui Ren; Maoqing Yao; Ping Luo; Hongyang Li
- Venue: RSS 2025
- Links: [Paper](https://arxiv.org/abs/2505.06111) · [PDF](https://arxiv.org/pdf/2505.06111) · [Code](https://github.com/OpenDriveLab/UniVLA)
- Tags: UniVLA, latent-actions, human-video, cross-embodiment, task-centric-representation
- Model size: 7B (univla-7b)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

ロボット・人間動画から、身体や視点の違いを越えて共有できるtask-centricな潜在行動を学ぶ。言語とDINO特徴でタスク無関係な変化を抑え、潜在行動を介して汎用VLAを事前学習して各身体へ適応する。

**主な貢献**

言語条件付きの潜在行動表現によって、行動ラベルのない異種動画をVLA学習へ取り込む。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公式READMEに公開モデルzoo、訓練コード、7B backboneとRSS 2025。https://github.com/OpenDriveLab/UniVLA\#-model-zoo Code license: Apache-2.0; https://github.com/OpenDriveLab/UniVLA/blob/main/LICENSE.

### CLIPort: What and Where Pathways for Robotic Manipulation

- ID: `VLA-0189`
- Published: 2021-09-24
- Authors: Mohit Shridhar; Lucas Manuelli; Dieter Fox
- Venue: CoRL 2021
- Links: [Paper](https://arxiv.org/abs/2109.12098) · [PDF](https://arxiv.org/pdf/2109.12098) · [Code](https://github.com/cliport/cliport) · [Project](https://cliport.github.io/)
- Tags: CLIPort, supporting-foundation, VLA-predecessor, CLIP, TransporterNets, language-conditioned-policy, pick-and-place, SE2
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

CLIPの視覚言語的な意味表現とTransporterの空間的な操作表現を二つのstreamで結ぶ、言語条件付き模倣学習方策。物体認識を明示的に挟まずpick/place affordanceを予測し、10シミュレーション課題と9実機課題の多タスク学習を検証した。

**主な貢献**

Web事前学習の意味的priorを精密な空間行動予測に結合する、後のVLA研究につながる基礎的な知覚・行動接続。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- arXiv v1 2021-09-24、PMLR書誌 https://proceedings.mlr.press/v164/shridhar22a.html を確認（会議2021、proceedings公開2022を初稿日へ代用しない）。HTML §§3–4/AppendixIを選読: https://arxiv.org/html/2109.12098v1 。広範なロボット基盤モデル事前学習ではなくVLA前史の言語条件付き方策。SE(2) pick/placeのprimitive実行はopen-loop、主に準静的課題で、実機終了は利用者が指示。CLIPのzero-shot物体認識とzero-shot操作を混同しない。公式repo実装/Apache-2.0全文、v1.0.0 releaseのuploaded cliport\_quickstart.zip checkpoint assetを別々に確認: https://github.com/cliport/cliport/blob/master/LICENSE ; https://github.com/cliport/cliport/releases/tag/v1.0.0 。重み未ダウンロード、重みの独立ライセンスは未確認。

### BC-Z: Zero-Shot Task Generalization with Robotic Imitation Learning

- ID: `VLA-0195`
- Published: unknown / 未確認
- Authors: Eric Jang; Alex Irpan; Mohi Khansari; Daniel Kappler; Frederik Ebert; Corey Lynch; Sergey Levine; Chelsea Finn
- Venue: CoRL 2021 / PMLR 2022
- Links: [Paper](https://arxiv.org/abs/2202.02005) · [Code](https://github.com/google-research/tensor2robot/tree/master/research/bcz) · [Project](https://sites.google.com/view/bc-z/home)
- Tags: BC-Z, supporting-foundation, language-video-task-embedding, FiLM, HG-DAgger, zero-shot-task-generalization
- Model size: ResNet18 policy; 512-dimensional task embedding
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

自然言語や人間task動画をtask埋め込みへ写し、FiLMで画像ベース方策を条件付ける模倣学習。デモと人の途中介入を集約し、未学習の動詞・物体の組合せに対するロボット操作の一般化を調べる。

**主な貢献**

言語・動画task表現と閉ループ行動学習を接続したVLAの基礎。ResNet18方策、HG-DAggerの反復データ収集、適応的状態差分actionを組み合わせ、課題デモなしでの新しい指示への転移を検査する。

**確認記録**

- Checked: 2026-10-11 · Review: needs-review
- arXiv v1は2022-02-04だがCoRL2021/OpenReview版が先行し、最初の公開preprint日を確定できずpublished空欄。OpenReviewの公開日取得はbrowser verification/API取得失敗で未解決。https://arxiv.org/html/2202.02005v1 §3–5を選読。公式projectは未学習21task、arXiv要旨は24taskを示すため44%を統一denominatorの成果として採用しない。公式projectから参照されたTensor2Robot bcz/model.py/config/READMEとroot LICENSEのApache2.0全文、model.pyの同license headerを別確認。READMEの公開TFRecordsはdatasetであり方策重みの証拠ではなくweights unknown。追補は初公開日と評価task数の版差。PDF未取得。
