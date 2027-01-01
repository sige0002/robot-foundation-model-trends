<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# WAM · World / Action Models / dynamics

[← wam](README.md) · [CSV master](../papers.csv)

64 records · Published date 降順（同日 ID 降順）

### Reversed Action Effects in Driving World Models

- ID: `WAM-0460`
- Published: 2026-12-31
- Authors: Jewel Benny
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50937) · [PDF](https://arxiv.org/pdf/2612.50937) · [Code](https://github.com/jewelben/reversed-action-effects) · [Project](https://jewelben.vercel.app/reversed-action-effects)
- Tags: causal-confounding, action-effect, counterfactual, driving
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

専門家の状態依存行動ログから学んだ世界モデルが、部分観測により作用の符号を逆に学び得ることを示す。

**主な貢献**

高速道路simの1step作用推定が真値の−14倍。適切な行動摂動と可視運動を併用した条件ではlatent0.58倍、画像1.05倍。通常予測誤差だけでは判別困難。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 著者公式projectページ確認。 自作実装MIT（LICENSE）。https://huggingface.co/datasets/jewelben/DriveEffect のCC BY-NC 4.0カード・gated（承諾要）・models/\*.safetensors実体を確認。上流LeWMは別MIT。 独立追試なし。

### Dual-Sim: Interlocked Physical-Generative World Simulator for Robotic Manipulation

- ID: `WAM-0448`
- Published: 2026-12-30
- Authors: Chen Gao; Ke Jin; Yuhang Zheng; Xiangrun Meng; Tianye Zhou; Zekai Huang; Jiayi Luo; Jingxiang Guo; Weize Li; Yujie Zang; Wei Huang; Xiaobin Hu; Yue Liao; Shuicheng Yan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48815) · [PDF](https://arxiv.org/pdf/2612.48815) · [Code](https://github.com/chengaopro/Dual-Sim) · [Project](https://dual-sim-project.github.io/)
- Tags: Dual-Sim, physics-generative, kinematic-seeding, video-state
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

物理simの軌道と状態を使い、生成simで映像と自己状態を同時に予測する。物理的な関節運動と視覚の実在性を組み合わせる。

**主な貢献**

video-state MoTの共通flow、物理simの運動をノイズ付加した初期値にするkinematic seedingで長期指令追従と未見身体を評価。学習・評価利用も報告するが物理正当性の一般保証ではない。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。公式プロジェクトの到達確認。公式repo 4c5394992583：dualsim/実装とMIT LICENSE。公式HF https://huggingface.co/JK2727/Dual-Sim にAgibot/Robotwinのsafetensors重み（MIT cardメタデータ）、外部基盤・素材の条件は別。 実装MIT https://github.com/chengaopro/Dual-Sim/blob/4c5394992583712ebc26ab148f5e3b2379c5d2bb/LICENSE 。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Test-Time Morphology Adaptation for Shared Model-Based Control

- ID: `WAM-0443`
- Published: 2026-12-30 · Updated: 2026-12-31
- Authors: Bingsheng Wei; Ziqing Zhou; Yuning Chen; Yuanjun Zhou; Zhongxue Gan; Chun Ouyang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48252) · [PDF](https://arxiv.org/pdf/2612.48252)
- Tags: TTMA, morphology-adaptation, latent-dynamics, MPC
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

複数の機体を一つの世界モデル・plannerで扱い、未知形状には学習済みネットを凍結したまま身体埋込みを適合させる。

**主な貢献**

DMC10身体で学習し18未見身体で1000実行stepを用いて予測誤差を最適化。walker557→761、humanoid319→395平均return。複数初期候補と選択が寄与。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。 2027-01-01: arXiv v2の書誌・要旨・改訂日2026-12-31を確認。 v2 HTMLの構成表および要旨確認。主要な数値は要旨上同じ。

### TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation

- ID: `WAM-0441`
- Published: 2026-12-30
- Authors: Chak-Wing Mak; Zewen Yang; Xiaojie Zhang; Guanyu Zhu; Yuhan Rui; Yu-Kai Wang; Yinyu Wu; Chuyao Fu; Kuangzhi Ge; Shengjie Gao; Kevin Zhang; Xiaowei Chi; Yike Guo; Sirui Han; Shanghang Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47800) · [PDF](https://arxiv.org/pdf/2612.47800) · [Code](https://github.com/tower-benchmark/TOWER) · [Project](https://tower-benchmark.com)
- Tags: TOWER, contact-rich, Jenga, real2sim, benchmark
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

接触で構造安定性が変化するJengaを用い、長期双腕操作の実機・シミュレーション対の評価環境を構築する。

**主な貢献**

6タスク群12構成に実機6000・sim6000デモ。四方策48設定960人手評価rolloutで進行度・撹乱を測定。実機sim相関r=0.880、成功ゼロでも部分進行11.9–77.5%。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。公式プロジェクトの到達確認。公式repo c9f378641f3f：公式sim実装。HF https://huggingface.co/datasets/tower-benchmark/TOWER-SimData に600公開HDF5デモ、https://huggingface.co/datasets/tower-benchmark/TOWER-Assets に場面asset（両方CC BY 4.0メタデータ）。論文の12,000全デモ公開とは区別。 実装Apache-2.0 https://github.com/tower-benchmark/TOWER/blob/c9f378641f3f64173ea4f2ba7dd00785149516ff/LICENSE 。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Outcome Testing and Grounding for Action-Conditioned Video World Models

- ID: `WAM-0435`
- Published: 2026-12-29
- Authors: Sajib Acharjee Dip; Rakibul Hasan Rafi; Adrika Zafor; Xuan Wang; Liqing Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47408) · [PDF](https://arxiv.org/pdf/2612.47408)
- Tags: hazard-twins, action-conditioning, contact, outcome-evaluation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同じ保存状態から落下・滑り・押しの原因となる動作成分だけを変えたペアで、動画世界モデルが行動の物理的結果を区別できるか検査する。

**主な貢献**

4モデルで物体結果判別が偶然水準。接触モデルの軌道条件を追加した結果判別はAUROC最大0.81（実映像0.87）、落下は未見タスクへ一部転移するが滑りでは転移せず、軌道単体の判別が動画より良い。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Pain as a Common Interface Between Failure Models and Robot Policies

- ID: `WAM-0434`
- Published: 2026-12-29
- Authors: Andrey Morozov
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47391) · [PDF](https://arxiv.org/pdf/2612.47391) · [Code](https://github.com/SafeAutonomousIntelligence/pain-policy)
- Tags: failure-model, condition-monitoring, supporting-foundation, protective-control
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

関節の劣化予測と動作時の害の指標を共通化し、故障モデルごとに別の方策を一から実装する負担を減らす。

**主な貢献**

温度・劣化等の異なるモデルを二種類の関節別指標へ変換し、RL・模倣・最適化方策で利用。8故障モデルのシミュレーションで最初の関節故障までの進行距離を比較。実機安全認証ではない。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。公式repo 31ce387b0702：pain\_policy/の実装を確認。robots/\*/policies/\*.npzとLICENSES.mdで自作方策もBSD-3-Clause。外部機体モデルは別ライセンス。 実装BSD-3-Clause https://github.com/SafeAutonomousIntelligence/pain-policy/blob/31ce387b07020046fa438eccb2ab3d50f27bd4c8/LICENSE 。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### 3DProgramWorld: Learning Programmatic World Models for Dense 3D Dynamics

- ID: `WAM-0410`
- Published: 2026-12-25
- Authors: Ali Bahri; Hongliang Li; Mehrdad Noori; Mahdi Beitollahi; Sobhan Hemati; Mehdi Setayesh; Jie Chuai; Zhitang Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41623) · [PDF](https://arxiv.org/pdf/2612.41623)
- Tags: programmatic-world-model, 3D-dynamics, data-efficiency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測点群と行動から将来の点位置を予測する実行可能なプログラムをLLMが作成し、記録クリップからパラメータを学習する。

**主な貢献**

BEHAVIOR-1KとRoboTwinでニューラル予測器との点位置誤差を比較。データ適合後のプログラムはLLMやシミュレータを介さずCPUで実行できると報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### WorldPACE: Physically Aligned Post-Training for Reliable World Modeling

- ID: `WAM-0384`
- Published: 2026-12-24
- Authors: Yuquan Xue; Chuanrui Zhang; Zhiliang Zhu; Zhirui Fang; Jinwei Liu; Baorui Ma; Ziwei Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40834) · [PDF](https://arxiv.org/pdf/2612.40834)
- Tags: WorldPACE, physical-alignment, self-forcing, contact-dynamics, post-training
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結方策を異なる物理相互作用へ誘導し、実際の結果を用いて世界モデルの校正と予測を後学習する。自己生成履歴を使う訓練と実観測特徴の整合化を併用。

**主な貢献**

動画の外観だけでなく接触・状態変化の一貫性を狙った学習。WorldArena2.0と実世界操作シナリオの予測品質を比較。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### The Geometry of Action-Induced Change in World Models

- ID: `WAM-0374`
- Published: 2026-12-23
- Authors: Yupu Yao; Lu Cheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39633) · [PDF](https://arxiv.org/pdf/2612.39633)
- Tags: Locally-Linear-WM, low-rank-update, action-geometry, latent-planning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

高次元状態全体を残し、状態依存で回転する局所的な低次元作用部分空間と動作依存座標混合に遷移を分解する。

**主な貢献**

4視覚制御ベンチマーク3シード平均93.3%（LeWM比10ポイント改善）と計画遅延9.66分の1。部分空間固定では5.9ポイント低下。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML表1–2,4,15: 局所95%応答ランク4.5〜18.4、状態全体73〜99。平均Solve 572.4→59.3ms（画像encoder除外）、固定初期部分空間劣化の比較95%区間+4.0〜7.8pp。高次元状態自体の崩壊やLaWAMを評価していない。

### DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models

- ID: `WAM-0371`
- Published: 2026-12-23 · Updated: 2026-12-24
- Authors: Haobo Li; Yanhong Zeng; Zeyu Lou; ZePeng Lin; Haoran Qian; Qin Zhao; Zhihao Xie; Yujun Shen; Zhipeng Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39173) · [PDF](https://arxiv.org/pdf/2612.39173) · [Code](https://github.com/robbyant-research/DreamTamer)
- Tags: DreamTamer, action-conditioned-video, seed-variance, RL-post-training
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

同一入力でも動作結果がサンプリング乱数で変わる動画世界モデルの問題を、生成初期へのRLと運動・視覚の複合報酬で抑える。

**主な貢献**

画像類似報酬だけで動作を抑えてしまう現象を報告。RoboArena実軌跡の成功再現率はCtrl-World 72.7%に対しDreamTamer 90.6%。実ロボット方策の成功率とは別。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。 公式学習・評価実装、独自コードMIT: https://github.com/robbyant-research/DreamTamer/blob/main/LICENSE 。HF3種policy.ptはアダプタのみ: https://huggingface.co/Robbyant-Research/DreamTamer 。基盤重みの利用条件は別。 HTML §3.2–4.4表5: RoboArena128実軌跡×4予測。成功再現率は生成結果の正解との一致に関する評価で閉ループ実行成功率でない。 2026-12-25再確認: v2の著者Yujun Shen追加を反映。v1/v2要旨の結果は一致、訓練・評価・重み公開の既存情報を維持。

### LatentBFM: A Latent-Predictive Behavioral Foundation Model for Zero-Shot Humanoid Whole-Body Control

- ID: `WAM-0370`
- Published: 2026-12-23
- Authors: Zeru Zhao; Junhao Li; Yujun Liang; Yuzhi Jiang; Aoyang Li; Han Ding; Lijun Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39159) · [PDF](https://arxiv.org/pdf/2612.39159)
- Tags: LatentBFM, TD-JEPA, humanoid, reference-metric
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ヒューマノイドの姿勢・動作・報酬を統一方策で扱う行動基盤モデルにTD-JEPAを採用し、オンライン学習時の非等方潜在座標を参照計量で整合する。

**主な貢献**

G1シミュレーションの姿勢300目標で270を保持（UFO 241）。物理G1でも固定ポリシーを50Hzで動作させる。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Fine-Tuning World Models Without Losing Their Sense of External Forces

- ID: `WAM-0369`
- Published: 2026-12-23
- Authors: Niraj Pudasaini; Nikolaus Correll
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38820) · [PDF](https://arxiv.org/pdf/2612.38820)
- Tags: force-observability, system-identification, fine-tuning, external-force
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

外力未計測のロボットログを使う世界モデルの微調整が、外力と自発運動の識別性能を失わせる問題を調べる。

**主な貢献**

シミュレーションG1の20N牽引では未記録外力で微調整した場合の検出2%、外力なし98%。元モデル外力推定を補助入力とした学習で感度を保持。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML 手法・実験確認。計測外力のない行動ログからの外力感度喪失はシミュレーションで検証、元モデルの外力推定を補助入力として利用。外部ソルバ・upstreamコードと専用実装は区別。

### DR-JEPA: Dead Reckoning with JEPA World Models for Long-Horizon Manipulation under Unreliable Vision

- ID: `WAM-0355`
- Published: 2026-12-21
- Authors: Yonghao Wang; Yunpeng Zhang; Dalong Du; Shuai Shen; Yang Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.35193) · [PDF](https://arxiv.org/pdf/2612.35193)
- Tags: DR-JEPA, dead-reckoning, belief-state, inverse-dynamics
- Model size: 30M
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

順・逆ダイナミクスの共有潜在を学習し、言語サブゴールと実行行動で更新した推定状態から次の行動を出す。

**主な貢献**

単眼のシミュレーション評価で50ステップごとの画像でもLIBERO平均75.7%、古い画像条件58.9%。実機未検証で推定状態に不確実性は持たない。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 公開HTMLを取得し、要旨と関連手法・評価記述を照合。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 論文に匿名コードURL https://anonymous.4open.science/r/DR-JEPA の記載があるが到達・配布内容は未確認。結論の実機未評価と点推定beliefの限界を確認。

### Tactile World Models for Robotic Grasping and Manipulation

- ID: `WAM-0348`
- Published: 2026-12-19
- Authors: Mohsen Kaboli
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.32297) · [PDF](https://arxiv.org/pdf/2612.32297)
- Tags: tactile-world-model, review, contact, observability
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

触覚世界モデルの予測と機械的観測可能性・接触推定・フィードバック制御を結び付けたレビュー。

**主な貢献**

27報告36比較群を整理。予測の具体的経路・地平・目的を調べた実機8比較は個別の利点を示すが、資源を揃えた最適化済み触覚フィードバックへの優越は確立されていない。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### I Feel How You See: A Dynamics Model for Predicting Forces and Kinematics for High-Touch Robotic Manipulation

- ID: `WAM-0345`
- Published: 2026-12-19
- Authors: Shivani Kamtikar; Ninad Khargonkar; Joao Marcos Correia Marques; Aditya Mehrotra; Mudit Agrawal; Harpreet Sawhney
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.31969) · [PDF](https://arxiv.org/pdf/2612.31969)
- Tags: BDM, force-torque, contact, flow-matching
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

接触前RGB-D・セグメント・掃引計画から、軌道と力トルク時系列および接触後視覚特徴を共同生成する。

**主な貢献**

実機の箱内掃引で軌道CRPS 0.036→0.009、RMSE 0.034→0.025m（各指標の最強比較先は異なる）。閉ループ方策成功とは別の予測評価。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Res-JEPA: Residual Prediction for Latent World Modeling

- ID: `WAM-0341`
- Published: 2026-12-18
- Authors: Dongao Cai; Bohan Hou; Jiahua Dong; Jiuning Gu; Xianjing Han; Na Zheng; Jianfei Yang; Xuemeng Song
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30832) · [PDF](https://arxiv.org/pdf/2612.30832)
- Tags: JEPA, residual-dynamics, action-grounding, visual-planning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

現在の潜在状態を残し、行動で生じる潜在差分を予測して画像目標への計画に使う。

**主な貢献**

観測差分と予測差分の両方から行動を復元させ、画像から得た物理状態・変化も教師にする。OGBench-Cubeの95.40%はシミュレーションで、LaWAMの実験ではない。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 v1 §3–4、補足の同一500 start–goal条件比較を確認。計画は候補行動を潜在予測で評価する。 公式コード・専用重み・実装ライセンスの公開は未確認。

### TacMimic: Tactile-Aware World Model Is All You Need for Dexterous Hand-Object Tracking Control

- ID: `WAM-0338`
- Published: 2026-12-18
- Authors: Zhaoyang Liu; Shutong Ding; Panxin Tao; Yimiao Zhou; Jingya Wang; Ye Shi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30622) · [PDF](https://arxiv.org/pdf/2612.30622)
- Tags: tactile-training, differentiable-world-model, contact-jacobian
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

指・掌の接触力を訓練中だけ使い、物体と手指の運動をモデル化する。

**主な貢献**

ロールアウト中は予測接触力を次段へ渡し、方策を最適化。実機のペン回し23回連続は触覚なしのWuji Hand 2の例。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### STANCE: Contact-Routed World Models for Differentiable Humanoid Control

- ID: `WAM-0336`
- Published: 2026-12-18 · Updated: 2026-12-29
- Authors: Xiaolei Chu; Guanren Zhou; Ziqi Wang; Khalid Mosalam
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30257) · [PDF](https://arxiv.org/pdf/2612.30257)
- Tags: differentiable-dynamics, humanoid, contact-forces, simulator
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

浮遊基部のダイナミクスを学習する際、残差トルクを駆動関節に制限し、外力は接地点だけに作用させる。

**主な貢献**

支持脚を介さない架空の力の最適化を抑える。v2は既訪問平面上の閉ループreplayと未見氷上の摩擦円錐を比較。MuJoCo/Drake・オフライン実機ログであり実機閉ループとは別。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。 2026-12-30再確認: v2（2026-12-29）の正式書誌・版履歴・要旨確認。

### DiPA-WM: Diffusion Policy Adaptation with Continual World Modeling

- ID: `WAM-0331`
- Published: 2026-12-17
- Authors: Imran Adham; Hang Wang; Boqi Zhao; Shatadal Mishra; Ahmadreza Moradipari; Nejib Ammar; Junshan Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29789) · [PDF](https://arxiv.org/pdf/2612.29789)
- Tags: offline-to-online-RL, diffusion-policy, model-adaptation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

世界モデルをオフライン学習し、その後の方策が訪れる状態に合わせてダイナミクスを更新する。

**主な貢献**

コンテキスト表現を通常は固定し、オンポリシー収集によるアダプタ更新と、より低頻度の表現更新を分ける。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### Action-coordinate world models for precise control from offline data

- ID: `WAM-0329`
- Published: 2026-12-17
- Authors: Tobias Schmähling; Edgar Wolf; Tobias Windisch
- Venue: ICLR 2027 (arXiv comment)
- Links: [Paper](https://arxiv.org/abs/2612.29612) · [PDF](https://arxiv.org/pdf/2612.29612) · [Code](https://github.com/hs-kempten/ac_world_model)
- Tags: action-coordinates, offline-control, latent-dynamics
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

行動による変化が線形で、目標が原点となる潜在座標を学習し、微小な位置合わせに使う。

**主な貢献**

座標が存在し観測から学べる条件を整理し、条件の下で閉形式の方策を導出する。任意の接触環境に対する保証ではない。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 v1本文の定理・実験および著者コード参照を確認。 公式実装の学習・評価コード、MITのLICENSEを確認。

### Imitative Autonomous Play for Robotic World Model Data Collection

- ID: `WAM-0321`
- Published: 2026-12-17
- Authors: Albert J. Zhai; Huang Huang; Yide Shentu; Philipp Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29261) · [PDF](https://arxiv.org/pdf/2612.29261) · [Code](https://github.com/ajzhai/imitative-auto-play) · [Project](https://ajzhai.github.io/imitative-auto-play/)
- Tags: IAP, autonomous-play, imitation-learning, world-model-data, supporting-foundation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

少量の人の探索操作を模倣する方策で、自律的に遊びデータを追加収集する。自律収集データを学習に混ぜた世界モデルの予測と計画を比較する。

**主な貢献**

人操作と模倣自律操作の収集コストを分け、未見の自己探索・タスク実行での予測と目標距離の減少で評価する。人の操作ゼロで収集できるという主張ではない。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–4、表1–5、公式プロジェクトとGitHubを確認。Hugging Faceの非ゲートのスナップショットに方策・世界モデルの .pt とMITカードあり: https://huggingface.co/ajzhai/imitative-auto-play-checkpoints 。データも別公開。重みは未ダウンロード。 実装ライセンス: MIT, https://github.com/ajzhai/imitative-auto-play/blob/main/LICENSE。

### A²-JEPA: From Continuation to Consequences, Learning Action Dynamics in JEPA World Models

- ID: `WAM-0317`
- Published: 2026-12-17
- Authors: Jin Li; Yijun Shen; Mingxi Huang; Boyao Yang; Jingheng Ma; Zhiwei Yu; Sen Cui; Changshui Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28528) · [PDF](https://arxiv.org/pdf/2612.28528)
- Tags: A2-JEPA, action-excitation, inverse-dynamics, action-conditioning, Meta-World
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

模倣データで状態と行動が強く相関し、同じ状態で別の行動を取った結果を学びにくい問題を扱う。収集時に行動を変化させ、学習時には逆動力学で実行行動を予測させる。

**主な貢献**

同一データ予算のMeta-World 7課題で、デモ軌道外の目標成功率は専門家デモ23.9%、行動摂動45.4%、逆動力学併用71.9%。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–4、表2。実機、LaWAM潜在の崩壊解消を立証する実験ではない。公式実装、重み、実装ライセンスは未確認。

### Inertial-JEPA: Efficient Object-Centric World Modeling Based on Inertial Residuals

- ID: `WAM-0304`
- Published: 2026-12-16
- Authors: Tianchi Xu; Yuanxin Zhong; Wenbo Zhao; Zhecheng Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26477) · [PDF](https://arxiv.org/pdf/2612.26477)
- Tags: Inertial-JEPA, object-centric, inertial-residual, interaction, Push-T
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

物体の特徴を過去から慣性的に外挿し、実観測との差を相互作用の手掛かりとする世界モデル。

**主な貢献**

残差を物体間で注意機構により混合し、運動が変化する標本を優先して学ぶ。CLEVRER・MOVi-CのほかPush-T計画を評価。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1書誌・要旨を確認。実機評価やコード・重み・実装ライセンスは未確認。

### Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators

- ID: `WAM-0303`
- Published: 2026-12-16 · Updated: 2026-12-27
- Authors: Qin Zhao; Haobo Li; Yanhong Zeng; Xinyang Wang; Zeyu Lou; Yujun Shen; Bo Dai
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26425) · [PDF](https://arxiv.org/pdf/2612.26425) · [Code](https://github.com/robbyant-research/TwinTrial)
- Tags: TwinTrial, Ego-100k, robot-policy-evaluation, paired-evaluation, DROID
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

Franka DROID構成で3方策の419実機試行を集め、同じ初期観測から実行行動を再生する場合とモデル内で閉ループ実行する場合を、実映像で較正した共通判定器で照合する。

**主な貢献**

Ego-100kは実測行動による再生で3方策の順位が一致しても、試行ごとの約46%を誤判定し成功率を43ポイント過小評価。方策の順位を当てることと、個別成否の妥当性を区別する評価法を提示。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv v1の初稿・書誌と本文を確認。本文のTwinTrial設計、開・閉ループ評価を確認。閉ループの一致率48〜52%、再試行した実機同士は71%と報告。対象モデルと機体の結果であり、一般のWAM全てに外挿しない。公式実装・重み・実装ライセンス未確認。 2026-12-29再確認: v2書誌・要旨と本文の公式重み/コードリンク確認。現行要旨の419実機試行、個別判定と順位の区別は維持。 公式Git公開ツリーのtwintrial/とApache-2.0の実装ライセンス（https://github.com/robbyant-research/TwinTrial/blob/HEAD/LICENSE）確認。第三者資産は別条件。 公式重み: https://huggingface.co/Robbyant-Research/TwinTrial-WM のファイルego-100k/model.safetensorsとカードのライセンス表記Apache-2.0を確認。

### World-Model-Based System Identification and Adaptive Humanoid Control

- ID: `WAM-0300`
- Published: 2026-12-16
- Authors: Wenxi Chen; Vittorio Pastore; Alessandro Roncone; Mac Schwager
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.25700) · [PDF](https://arxiv.org/pdf/2612.25700) · [Project](https://wenxichen2746.github.io/WMsysID/)
- Tags: WMsysID, system-identification, domain-randomization, humanoid, payload-adaptation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実機行動の多ステップ予測と観測との差から、微分可能な世界モデルの物理パラメータ入力を最適化する。学習済み重みは変えず、損失曲率で同定の不確実性も見積もる。

**主な貢献**

推定した積載重量を条件付き歩行方策へオンラインで渡し、実機の積載時に停止後も足が出た割合を32.2%から19.0%へ低減した。別条件の実機→シミュレータ調整では意図しない踏み出し24.9%→5.9%。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿・書誌と本文を確認。本文の実機評価・Fig.10/Table IIIと公式ページ確認。多数の物理パラメータの同定精度は主としてシミュレーション。公開プロジェクトには依存ソフトの参照があるが本研究実装・重み・ライセンスは未確認。

### RoboWorld4D: A Coherent 4D World Model Toward Real-Time Scene Forecasting for Robotic Manipulation

- ID: `WAM-0294`
- Published: 2026-12-14
- Authors: Penglin Li; Weihang Li; Wanli Ma; Qizhen Ying; Yuan Feng; Brian Sheil; Guangming Wang; Benjamin Busam
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.23210) · [PDF](https://arxiv.org/pdf/2612.23210) · [Project](https://cnlintum.github.io/RoboWorld4D/)
- Tags: RoboWorld4D, goal-flow, rigid-motion, metric-3d
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

シーン符号化と軌道復号を分け、任意の照会点のメートル単位3D軌道を一度の順伝播で予測する。

**主な貢献**

点間の共動確率から剛体運動を推定し、整合する軌道を閉ループ方策の目標フローに利用。Frankaでの10 Hzガイダンス報告と、シミュレーション成績を区別。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 公式プロジェクトを確認。実装・重み・実装ライセンスは未確認。

### Contact-Aware Neural Reduced Dynamics for Robot Policy Learning

- ID: `WAM-0283`
- Published: 2026-12-14
- Authors: Harry Zhang; Hongyu Wang; Kyle Arron Sha; Hanwen Wang; Yourong Zang; Dan Negrut
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.21354) · [PDF](https://arxiv.org/pdf/2612.21354) · [Code](https://github.com/uwsbel/sbel-reproducibility/tree/49945822b869b4ba43e7274b2c15622ba47f32ff/2026/Zhang-IEEEAccess-ContactNRD)
- Tags: neural-reduced-dynamics, contact-model, sim-to-real
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

剛体の自由運動、接触ペアの検出、接触による速度補正を別々のネットワークにし、元のシミュレータから学習する。

**主な貢献**

同程度のパラメータ数の対照で、接触前の見せかけの運動と方策学習への影響を比較した。歩行の開ループ誤差などで分離型が常に優れるわけではない。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 実装 BSD-3-Clause: https://github.com/uwsbel/sbel-reproducibility/blob/master/LICENSE 。 再現・検査用コード。全文の実験一式や重みとは区別。

### Sound2Place: Learning Gentle and Stable Robotic Placement from Contact Audio Rewards

- ID: `WAM-0280`
- Published: 2026-12-11
- Authors: Chenyu Wang; Yidi Li; Liang Qin; Yi Shi; Yanwen Guo; Dimitrios Kanoulas; Weiwei Wan; Kensuke Harada
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18391) · [PDF](https://arxiv.org/pdf/2612.18391)
- Tags: supporting-foundation, contact-audio, placement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

衝撃音の大きさ、接触回数、余韻で物体の置き方を評価し、生成音を使うシミュレーション学習と実機マイクを使う適応をつなぐ。

**主な貢献**

初回衝撃と解放後の揺れを音響報酬で区別する。シミュレーションの成功基準は物理量、実機は音響量であり、成功率は直接比較しない。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。

### AssetWeave: Closing the Asset-to-Data Loop for Contact-Rich Robot Learning

- ID: `WAM-0273`
- Published: 2026-12-10
- Authors: Zhifei Teng; Bo Feng; Zong Chen; Cheng Jiang; Yong Chen; Borui Zhang; Runchen Wei; Min Li; Zhouping Yin; Yiqun Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16464) · [PDF](https://arxiv.org/pdf/2612.16464)
- Tags: contact-rich, tactile-observability, active-data-collection, privileged-world-model
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

接触操作のシミュレーションを、部品形状や内部機構、センサーの読み出し、試行内容を変えられるデータ収集実験として構成する。

**主な貢献**

接触の物理と観測の生成を分け、どの物理量が復元できるかを比較する。特権観測の世界モデルと学習側の誤差を使って次の試行を選ぶ。

**確認記録**

- Checked: 2026-12-13 · Review: verified
- arXiv v1書誌・初稿日を確認。手法と等インタラクション予算の比較を確認。接触応答・状態予測および方策への効果は論文内のシミュレーションで、実機一般の触覚効果ではない。

### AMODE: Action-Grounded Motion Decomposition for Efficient Visual World Models

- ID: `WAM-0259`
- Published: 2026-12-09 · Updated: 2026-12-22
- Authors: Le-Tuan Nguyen; Minh-Duong Nguyen; Dung D. Le
- Venue: AAAI 2027 (accepted; arXiv)
- Links: [Paper](https://arxiv.org/abs/2612.15008) · [PDF](https://arxiv.org/pdf/2612.15008)
- Tags: residual-motion, visual-world-model, action-sensitivity, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

過去の潜在状態を内容の基準に残し、行動で変わる成分を残差運動として予測する。

**主な貢献**

小さな運動表現を用い、行動に応じた未来の分離とロールアウト安定性を正則化で支援。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML手法。Atari100KおよびDeepMind Visual Controlによる支持的基礎研究。 12月23日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価は旧確認記録に基づく。 arXivコメントのAAAI採択記載を反映。

### Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control

- ID: `WAM-0271`
- Published: 2026-12-08
- Authors: Dixuan Jiang; Weitao Zhang; Gangyang Li; Xueyang Feng; Yunsong Zhang; Yuanyuan Li; Yu Wang; Zhongyuan Wang; Shiwu Zhang; Wei Gao; Shaqi Luo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.12764) · [PDF](https://arxiv.org/pdf/2612.12764)
- Tags: supporting-foundation, contact-force, whole-body, humanoid, data-augmentation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

運動デモに欠けている両手の相互作用力を、対象物を個別にモデル化せず合成し、全身模倣制御の学習データを増やす。

**主な貢献**

運動量、足裏支持、腕のトルク制約から動作位相ごとの力の候補を求め、時系列に連続性を持たせてサンプリングする。

**確認記録**

- Checked: 2026-12-12 · Review: verified
- arXiv v1書誌・初稿日を確認。手法・式8・表Iを確認。20/20はシミュレーション。表Iの分布比較は時間集約した両手の合力で、左右の力配分や接触時刻の一致とは別。130 kgは実機で押した対象の質量で可搬重量ではない。

### WorldTruth: Benchmarking Failure Fidelity in Robotic World Models

- ID: `WAM-0253`
- Published: 2026-12-07
- Authors: WorldMind Team
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.11851) · [PDF](https://arxiv.org/pdf/2612.11851) · [Project](https://worldtruth-benchmark.github.io/)
- Tags: failure-fidelity, benchmark, success-hallucination, agentic-harness
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

失敗した行動を成功した映像として予測する現象を測るために、接近・接触・協調・配置の失敗を含むロボット操作ベンチマークを構築する。

**主な貢献**

エージェントによる実行・レビューで506の失敗テンプレートを用意し、画質や時間的一貫性とは別に失敗事象が保存されたかを評価する。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 本文・公式プロジェクトは公開予定の評価素材を案内。GitHub https://github.com/worldtruth-benchmark/WorldTruth のトップ階層はLICENSEのみで、同ファイルを未掲載実装の確認根拠としない。

### One Touch, Two Futures: Counterfactual Evaluation and Calibration for Contact World Models

- ID: `WAM-0251`
- Published: 2026-12-07
- Authors: Sengupta, Biswa; Wang, Jinhua
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.11970) · [PDF](https://arxiv.org/pdf/2612.11970)
- Tags: touch, counterfactual, maniSkill, belief, calibration
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

一度の接触を観測した後、未実行行動の予測がどの程度変わるべきかを、局所摩擦を共有・再抽選する対のシミュレーションで測る。

**主な貢献**

行動ごとの周辺予測精度と触覚での更新量の妥当性を切り分ける。新規ManiSkill評価では幾何ゲート等が過大更新を抑えたが、短い摩擦場への分布変化では回復が乏しい。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実装・専用チェックポイントの公開は未確認。

### LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator

- ID: `WAM-0241`
- Published: 2026-12-07
- Authors: Yan, Hongyu; Cao, Jiahang; Lai, Hang; Ye, Hangjun; Kong, Tao; Li, Xinghang; Mu, Yadong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.10559) · [PDF](https://arxiv.org/pdf/2612.10559)
- Tags: video-world-model, multi-view, action-conditioning, robot-simulator
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

両手先の姿勢・グリッパ状態から頭部と左右手首の映像を予測する。視点に合わせた光線表現と座標変換を、事前学習済みの動画モデルに入力する。

**主な貢献**

姿勢条件の計算量をトークン数に対して線形に抑え、動画モデルの4ステップ蒸留で閉ループ生成。合成ロールアウトで学んだ下流方策をRoboTwin・LIBEROおよび実機で評価。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実行可能な学習済み重みは未確認。

### ContactForge: Amortizing Dexterous Skill Learning via a Shared Contact-Centric World Model

- ID: `WAM-0238`
- Published: 2026-12-07
- Authors: Liang, Lifang; Cui, Leiyao; Ruan, Lecheng; Zhao, Zihang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.11705) · [PDF](https://arxiv.org/pdf/2612.11705) · [Code](https://github.com/contactforge/ContactForge) · [Project](https://contactforge.github.io)
- Tags: contact-dynamics, differentiable-world-model, dexterous, skill-transfer
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

複数の人間デモに対応する器用な手の方策が、手と物体の接触を予測する世界モデルを共有する。方策と価値関数はデモごとに別に学習する。

**主な貢献**

共有モデル上の予測軌道を通じて各方策を更新し、既習の接触ダイナミクスを新規デモの初期学習に再利用。公開実装の設定はSHARPAのpick-and-place向けで、論文中の全条件とは区別。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公開実装はApache-2.0（https://github.com/contactforge/ContactForge/blob/main/LICENSE）。 公開実装の範囲はSHARPAのpick-and-place設定。世界モデル重みを https://github.com/contactforge/ContactForge/blob/main/checkpoints/sharpa\_pick\_and\_place\_wm.pt で確認。方策重みは未確認。

### RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model

- ID: `WAM-0228`
- Published: 2026-12-03
- Authors: Dong, Chenhui; Wang, Zhipeng; Xu, Haozhe; Feng, Wenhao; Zhao, Yifei; Zhou, Yanmin; He, Bin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06159) · [PDF](https://arxiv.org/pdf/2612.06159) · [Project](https://Robo-Mo.github.io)
- Tags: RoboMo, humanoid, whole-body, differentiable-dynamics, motion-tracking
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

テキストや音楽を条件とする拡散モデルでヒューマノイドの全身動作を生成し、物理実行しやすい動作へ補正する。長い指示は区間ごとに動作を作り、区間間の遷移を予測する。

**主な貢献**

追従方策を含む微分可能な世界モデルで生成動作をロールアウトし、追従誤差の勾配を生成側に戻す。運動学的に自然な動きと実機で追従可能な動きを区別する。

**確認記録**

- Checked: 2026-12-06 · Review: verified
- arXiv v1の初稿日・書誌・要旨と本文の手法・評価節を確認。公式プロジェクトのデモを確認。コード・重み・実装ライセンスは未確認。

### Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients

- ID: `WAM-0227`
- Published: 2026-12-03 · Updated: 2026-12-25
- Authors: Tianhao Zang; Pengfei Zhou; Hanyu Zhou; Haidong Huang; Heng Zhang; Haoyuan Chen; Hexin Wang; Shixuan Chen; Chengtai Li; Wei Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06199) · [PDF](https://arxiv.org/pdf/2612.06199) · [Project](https://toccata-dex.github.io)
- Tags: Toccata, differentiable-dynamics, dexterous-tracking, contact-wrench
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人の手と物体の動きをロボットハンドで追従するため、学習済み世界モデルまたは微分可能シミュレータの物理勾配を用いる。

**主な貢献**

参照軌跡上の状態から開始し、接触レンチモデルの平滑化勾配またはクリップした正確勾配で学習。1944軌跡のランダム化シミュレーションを評価し、実機では10軌跡を計算済み動作の開ループ再生で確認。閉ループ実機は未評価。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。 公開実装・重み・実装ライセンスは未確認。 12月23日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価は旧確認記録に基づく。 公式project到達を確認。改訂要旨ではToccata-WMとToccata-Simを明示。数値の詳細な条件は未再検証。 v2本文評価条件・実機節・結論を追加確認。 2026-12-25再確認: v3改訂コメントでToccata-Sim更新法の出典∇Mimic (2610.41654) とsimulator勾配NablaEngine (2612.14423) のv2での帰属欠落を訂正し∇POを追記。著者によると結果不変。v2/v3要旨も照合し、正確勾配はサンプル単位clipと明示。 2026-12-29再確認: v4履歴・要旨確認。v3の出典訂正記録を維持、最新要旨の28倍計算量差は特定のシミュレーション比較。本文差分未再検証。 公式project到達確認。

### Taming First-Order Gradients in Differentiable World Models for Agile Humanoid Control

- ID: `WAM-0226`
- Published: 2026-12-03
- Authors: Han Yu; Yubiao Ma
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05318) · [PDF](https://arxiv.org/pdf/2612.05318)
- Tags: differentiable-world-model, pathwise-gradient, contact, humanoid-tracking
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

接触を含む高速ヒューマノイド動作で、微分可能な世界モデルを通る勾配の歪みを、長期逆伝播・終端価値勾配・ロールアウト選択に分けて扱う。

**主な貢献**

頑健な勾配制限、追従と生存を分解した微分整合クリティック、モデル誤差を考慮した優先ロールアウトを組み合わせ、G1モデル上で3シード比較。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。 公開実装・重み・実装ライセンスは未確認。

### RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos

- ID: `WAM-0215`
- Published: 2026-12-02
- Authors: Wu, Jiayi; Alzayer, Hadi; He, Botao; He, Zihao; Fermuller, Cornelia; Huang, Jia-Bin; Huang, Furong; Liu, Ruoshi; Aloimonos, Yiannis
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.03019) · [PDF](https://arxiv.org/pdf/2612.03019)
- Tags: human-video, cross-embodiment, contact-prediction, egocentric
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人の一人称動画だけで事後学習した動画世界モデルを、グリッパや多指ハンドの映像・接触予測へ転移する。候補の順位付けはオフラインで検証した。

**主な貢献**

観測カメラ座標で稠密な表面法線と接触場を表し、指や関節の番号に依存しない行動条件と接触出力を設ける。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。論文記載のプロジェクトリンクは表示未確認。コード・重み・実装ライセンスはunknown。

### Beyond the Happy Path: Generalizing Robot World Models from Simulated Failures

- ID: `WAM-0172`
- Published: 2026-11-25
- Authors: Zhao, Zhiyue; Liu, Mingyu; Zhang, Bolin; Li, Liyang; Huang, Guangyu; Zhao, Canyu; Shi, Jinchuan; Zhang, Haokai; Chen, Hao; Shen, Chunhua
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33925) · [PDF](https://arxiv.org/pdf/2611.33925) · [Code](https://github.com/aim-uofa/WorldReforge) · [Project](https://aim-uofa.github.io/WorldReforge/)
- Tags: WorldReforge, failure-trajectories, contact, surface-correspondence
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

成功中心の訓練では外れや滑りなどの失敗接触を予測しにくいとして、摂動付き把持のシミュレーション動作を使う。

**主な貢献**

接触・対象物領域の再構成損失と、同じ物理表面点を時系列で対応付ける学習信号を加える。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 手法・評価。Cosmos3 Nanoでの物体軌跡誤差の改善は著者設定。公式コードと https://huggingface.co/WorldReforge/Cosmos3-Nano-WorldReforge の重み7シャードを確認。重みの利用条件はコードと別、未確認。 実装ライセンス: Apache-2.0 (https://github.com/aim-uofa/WorldReforge/blob/HEAD/LICENSE)。

### SplatWAM: Splatting World Action Models for Real-Time 3D Imagination

- ID: `WAM-0189`
- Published: 2026-11-24 · Updated: 2026-12-02
- Authors: Frank Tsu-Fang Lu; Karthik Sundar Senthilkumar; Christopher Thirgood; Oscar Mendez; Simon Hadfield
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33467) · [PDF](https://arxiv.org/pdf/2611.33467) · [Project](https://frankcholula.com/splatwam)
- Tags: gaussian-splatting, 3D-dynamics, novel-view, flow-matching
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

複数視点を一定数の3D Gaussianトークンに圧縮し、行動に応じたトークンの変化を予測する。

**主な貢献**

各行動を一回の順伝播で予測して同じ3D状態を異なる視点へ描画し、さらにGaussian表現を軽量なflow-matching方策へ接続した。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXiv履歴で初稿11月24日、v2は12月1日、v3は12月2日。v1/v3のHTMLを比較し、図参照・補足説明の更新を確認。要旨の主張は同一。v3に記載の公式プロジェクトで実装・重みは公開予定と明記。実装ライセンスは未確認。

### PhysiCalWorld: In-Context Physics Calibration for World Models

- ID: `WAM-0137`
- Published: 2026-10-21
- Authors: Yunhao Luo; Wentao He; Yinpei Dai; Hyelin Nam; Hongze Fu; Joyce Chai; Nima Fazeli; Jeong Joon Park
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.30125) · [PDF](https://arxiv.org/pdf/2610.30125) · [Code](https://github.com/physical-world/physical-world-release) · [Project](https://physical-world.github.io/)
- Tags: PhysiCalWorld, in-context-physics-calibration, latent-world-model, physics-descriptor, visual-planning
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

テスト環境での短い観測・行動クリップから物理特性を表す単一tokenを抽出し、行動条件付き潜在世界モデルの予測を校正する。物理ラベルやテスト時の重み更新を使わず、同じ環境のrolloutと視覚計画で記述子を再利用する。

**主な貢献**

DINO-WMとLeWMに軽量なcontext encoderを接続。物理条件を変える4つのシミュレーション環境で予測・計画を評価し、DINO-WMのPush-T計画成功率を53.3%から62.7%へ改善した。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- arXiv absのv1履歴・全著者、HTML https://arxiv.org/html/2610.30125v1 §3–5と実験表、公式projectを確認。評価はPush-T/Reacher/BeerPong/FetchSlideのシミュレーション。物理条件別の軌跡group化、情報を含む探索prompt、episode内で定常な物理条件が必要。公式実装MIT: https://github.com/physical-world/physical-world-release/blob/main/LICENSE （GitHub file APIで本文確認）。重み: https://huggingface.co/physical-world/physical-world-checkpoints-release のmodel cardと14GB file treeを確認、重みライセンスはmodel cardのMIT表示のみ（別のLICENSE本文は未確認）。重み未ダウンロード、コード未実行。

### Physical Canvas: A Vision Tactile World Model For Robot Policy Evaluation And Learning

- ID: `WAM-0135`
- Published: 2026-10-20
- Authors: Zebin Xing; Yuhang Zheng; Yupeng Zheng; Yichen Zhang; Zichen Li; Shangqing Zhou; Yujie Zang; Yuchen Liu; Zhongpu Xia; Haoran Li; Qichao Zhang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.28613) · [Project](https://zebinx.github.io/PhysCanvas_HomePage/)
- Tags: PhysCanvas, visuo-tactile, multimodal-canvas, action-conditioned-simulator, policy-evaluation, imagined-GRPO, contact-rich
- Model size: Wan2.2-TI2V-5B backbone; total unknown
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

多視点RGB・触覚画像・marker変位・task状態を共通canvasへ描き、同じvideo VAE/生成backboneで予測するPhysCanvas。ロボット関節指令を投影したmotion画像で条件付け、閉ループpolicy評価と想像内学習に使う。

**主な貢献**

scene・modality・stateの凍結reward modelで生成の整合性を追加学習。4実機taskの評価batch間成功率相関と、想像内GRPO後のpolicy成功を別々に検査し、π0.5平均59.1%→70.8%を報告する。

**確認記録**

- Checked: 2026-10-21 · Review: verified
- 初稿・題名・著者・版履歴をarXiv absで確認（v1=2026-10-20、改訂なし）。https://arxiv.org/html/2610.28613v1 の§3/4、Appendix C/Gと公式projectを選読。ARX AC One双腕・Xense触覚による4taskに限定。相関0.602→0.885はtask別Pearsonの算術平均で、全試行pooled相関ではない。追加整合学習は全低レベル指標や全taskを一律改善せず、FMは2taskで成功0のまま。行動を生成するpolicyと観測を生成するWMは別で、WM/RMを固定してpolicyを更新する。公式projectがCode/Model Coming Soonを明記し各unavailable。実装licenseはunknown、論文licenseとは別。PDF未取得。 2026-10-08〜21の選択増分調査（基礎文献は分類補完の例外）。独立した実行・数値再現なし。

### Ropedia W0: Scaling Loco-Manipulation World Models across Embodiments with Human Experience

- ID: `WAM-0132`
- Published: 2026-10-19
- Authors: Tianqi Liu; Hanfei Zhao; Qifeng Liang; Hui En Pang; Jiarui Xu; Sayang Mu; Penghao Qiu; YingSheng Zhang; Jun Wang; Ziang Cao; Mingze Sun; Yukang Cao; Fangzhou Hong; Zhaoxi Chen; Ziwei Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.26855) · [Code](https://github.com/Ropedia/ropedia-w0) · [Project](https://ropedia.github.io/ropedia-w0/)
- Tags: cross-embodiment, egocentric-video, loco-manipulation, kinematic-conditioning, human-video, policy-evaluation
- Model size: 5B dense; A14B MoE (approximately 27B total / 14B active)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

カメラ姿勢と投影骨格を共通の運動条件にし、人間と異なるロボット身体の一人称移動・操作映像を予測する。人間10k時間とロボット3k時間を統一注釈し、Xp-Teleop評価と方策評価・候補行動選択・WAM初期化を検証した。

**主な貢献**

身体別の数値行動を共通の幾何条件へ写像。著者実験ではFastWAMの動画backbone初期化を置換するとLIBERO-Plus成功率50.06%→56.82%。世界モデルによる実機候補選択はtask progress55%で、完全成功率とは区別する。

**確認記録**

- Checked: 2026-10-20 · Review: verified
- arXiv v1初稿日・全著者、HTML §4/§6.4/Appendix Fを確認: https://arxiv.org/html/2610.26855v1 。公式5B推論実装とApache-2.0 LICENSE: https://github.com/Ropedia/ropedia-w0/blob/main/LICENSE 。重み2種の実在とCC BY-NC 4.0を別確認: https://huggingface.co/ropedia-ai/Ropedia-W0/tree/main 。A14B・post-training/evaluation codeは公開予定で、全recipe公開とはしない。運動条件は接触・物体物理を直接記述しない。PDFリンク取得は取得エラー、HTMLで本文確認しpdf\_urlは空欄。

### From Pixels to Executable Physics: Behavior-Grounded World Models for Embodied Action Consequence Prediction

- ID: `WAM-0141`
- Published: 2026-10-13
- Authors: Ruo Chen; Jiahua Pang; Yingjie Niu; Hongyi Lin; Jun Tian; Yang Zhu; Chao Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.17630) · [PDF](https://arxiv.org/pdf/2610.17630)
- Tags: DR-WM, behavior-grounded-physics, quadruped-navigation, terrain-contact, action-consequence-prediction, VLM-action-selection
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像から再構成した地形に、実機の行動応答で校正した接触特性を与え、Genesisの物理rolloutで四脚ロボットの動きと将来カメラ軌跡を推定する。その軌跡と幾何情報で動画世界モデルを条件付け、生成画像による地形更新と予測を反復する。

**主な貢献**

地形接触を空間的に変える予測と、行動結果の視覚生成を接続。未見22シーン34clipの物理ablationで、幾何のみのbaselineに対してbase ATEを18.0%低減。90の行動選択シーンではDR-WM付き8B VLMが単独32Bを6指標中5指標で上回った。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- arXiv absのv1履歴・全著者、HTML https://arxiv.org/html/2610.17630v1 §3–5、Appendix Bと比較・ablation表を確認。初期実画像と行動からの因果rolloutで、校正mappingはtest時固定。生成画像を再構成へ戻すため誤差伝播の可能性があり、行動応答に合う有効接触値は真の物性値を一意に同定するものではない。Appendix Aはdata/code releaseを予定と記すが公式公開実装・重み・ライセンスは未確認。検索で見つかった同名展示用GitHubは著者との対応が未検証のためURL不採用。

### Beyond Successful Robot Demonstrations: Learning from Human Interactions and Modeling Failure Dynamics

- ID: `WAM-0143`
- Published: 2026-10-09
- Authors: Peiyan Tu; Cong Wang; Hanxin Zhu; Xin Jin; Zhibo Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.13522) · [PDF](https://arxiv.org/pdf/2610.13522) · [Project](https://peiyantu.github.io/HF-WM/)
- Tags: HF-WM, failure-dynamics, human-robot-transfer, stabilized-pointflow, GRPO, policy-evaluation, test-time-action-selection
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人間とロボットの相互作用を、カメラ運動を補正したpointflowの補助予測で結ぶ行動条件付き世界モデルHF-WM。成功実演の行動に摂動を加え、行動整合性と物理妥当性の報酬によるGRPOで、対応する正解動画なしに失敗時のダイナミクスも学習する。

**主な貢献**

100成功・100失敗の実機軌跡で動画生成と行動追従を検証。6方策×90の対応sessionでは予測成功率と実機成績のPearson相関0.983を報告。LIBERO-90のπ0.5候補選択では、HF-WMとRoboMeterにより成功率27.8%→30.0%を報告した。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- arXiv absのv1履歴・全著者、HTML https://arxiv.org/html/2610.13522v1 §3–5とAppendix B/Cの学習・評価設定、論文からリンクされた公式projectを確認。Cosmos 3 Nanoを約45Kロボット・83K人間軌跡で調整。補助pointflowは学習時のみ、物理妥当性報酬はVLM評価。相関は6方策の集計成功率で、540独立方策の相関ではない。LIBERO候補選択には同domain fine-tuneと別のscorerが必要。公式project/論文で実装・重み・実装ライセンス公開先は確認できずunknown。

### DreamTrue: Action-Faithful Robot World Model with Counterfactual Post-Training

- ID: `WAM-0102`
- Published: 2026-10-08
- Authors: Junyan Li; Ruizhi Li; Yu Liu; Xiangshuo Liu; Mingchao Sun; Hongyu Pan; Mu Xu; Lue Fan; Zhaoxiang Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12468) · [Code](https://github.com/brave-eai/DreamTrue)
- Tags: cross-embodiment, multi-view, counterfactual-post-training, video-reward, geometric-calibration
- Model size: unknown
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

複数身体・複数視点の行動条件付き動画世界モデル。既存データの幾何校正を直し、反実仮想行動で生成した動画を、人の欠陥注釈から学ぶ報酬モデルで後学習する。

**主な貢献**

行動軌道の画像条件への統一、オフライン校正、相互作用欠陥の報酬学習を組み合わせる。AgiBotの160反実仮想条件で、人評価の相互作用欠陥率をStage Iの48.12%から6.25%へ低減。

**確認記録**

- Checked: 2026-10-09 · Review: needs-review
- v1初稿・著者・題名、HTML3節/4.1/4.2/5節を確認: https://arxiv.org/html/2610.12468v1 。公式repoのcalibration/wmvideo/rewardに実コードあり。rootと各pyprojectに新規実装ライセンスを確認できずunspecified。READMEの配布先 https://modelscope.cn/datasets/huoxingdawang/DreamTrue はdatasetリンクでありリンク自体はcheckpoint公開の証拠ではない。本確認で配布ファイルにアクセス不能なのでweightsはunknown。project https://brave-eai.github.io/DreamTrue/ も再確認で取得失敗。限界: 画像空間の生成/報酬は遮蔽下で見かけが自然でも物理的に誤った相互作用を許す。追補は配布ファイルと利用条項・実装LICENSE。

### VGGTWorld-VLA: Intent-Conditioned 3D World Evolution for Autonomous Driving

- ID: `WAM-0092`
- Published: 2026-10-08
- Authors: Zhaoyang Liu; Kun Jiang; Ziying Song; Diange Yang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.11161)
- Tags: 3d-world-prediction, driving-intent, vla-semantic-features, navsim, supporting-method
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VGGT-Worldの将来3D幾何へ走行maneuver、trajectory/速度、VLA由来の意味tokenを条件付けするVGGTWorld-VLA。同じ場面でも行動による異なる将来形状を表現する。

**主な貢献**

NAVSIMの3,000clip motion subsetで行動をzero/shuffle/wrongに変える介入と、意味token追加ablationを実施。正しい行動条件で予測を改善するが、raw geometry全指標での一律改善ではない。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.11161 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.11161v1 。§4.3–5/Tables1–4選読。主評価はfuture geometryでdepthはVGGT pseudo ground truth、閉ループ運転成功や衝突安全性の評価ではない。baselineよりRMSE/thresholdは改善するがAbsRelは悪化する指標trade-offがある。VLA moduleは予測条件の供給で、実行robot policyを共同学習するHybridとは分けた。semantic追加は小幅で追加computeの限界。コード/重み/実装ライセンス未確認。 PDF未取得。

### RoboJEPA: Scaling Robotic Latent World Models

- ID: `WAM-0086`
- Published: 2026-10-07
- Authors: Artem Zholus; Nicolas Beltran-Velez; Jianhao Yuan; Sarath Chandar; Tushar Nagarajan; Daniel Severo; Koustuv Sinha; Michal Drozdzal; Adriana Romero Soriano; Jeannette Bohg; Nicolas Ballas; Mahmoud Assran
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.10515) · [Code](https://github.com/facebookresearch/robo_jepa) · [Project](https://robojepa.github.io/)
- Tags: RoboJEPA, JEPA, multi-embodiment, latent-dynamics, scaling-laws, image-goal-CEM, fixed-encoder
- Model size: 22M–8B predictor; frozen V-JEPA 2.1 encoder
- Open-source: false
- Code / weights / license: available / available / non-open-source

**概要（日本語）**

凍結V-JEPA 2.1表現上で、行動・状態・複数視点を入力するlatent予測器を22Mから8Bまで拡張する。23公開データセット・12embodimentを統合し、rollout誤差の計算量依存と画像目標CEM計画の性能を、DROID/RoboCasaとFranka操作で調べた。

**主な貢献**

小規模22M–2Bのfitから4B/8Bを外挿する比較で二次power lawが良好。固定表現上の予測誤差と計画能力の関係を実測。encoder共同scaleやテキスト目標は扱わず、大規模CEMは複数GPUで数秒を要する。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- 初稿2026-10-07/v1、改訂なしをabsで再確認: https://arxiv.org/abs/2610.10515 。前回のHTML §2,§3.1–3.4,§5,Appendix G.7確認による制約は継続: 固定encoder/corpus、image-goalのみ、複数GPUの大規模CEM、VLAと目標仕様/訓練/controllerが異なる。2026-10-10に公式project→repoの公開を再確認、Oct8の404/coming soon状態は解消。READMEの訓練/eval/Franka・RoboCasa deployment構成とworld\_model.py実装を確認: https://github.com/facebookresearch/robo\_jepa/blob/main/app/robo\_jepa/world\_model.py 。実装root LICENSE全文はCC BY-NC-SA 4.0で非商用制限、したがってopen\_source=false: https://github.com/facebookresearch/robo\_jepa/blob/main/LICENSE ; upstream codeは個別license。READMEに22M–8B/8B DROID720p checkpointの公式dl.fbaipublicfiles.com配布リンク一覧、例 https://dl.fbaipublicfiles.com/robojepa/wm/wm-50m/cooldown\_50m\_120k.pth.tar 。独立した重み利用条件は未確認、実装licenseと区別。CHANGELOGの初release2026-08-08はpreprint初稿日でなく実際のpublic化日も特定せず。公開dataset converterはDROID/AgiBotのみ、他datasetは今後。PDF/weights/dataは取得していない。

### DepthWorld: 3D World Model for Robot Manipulation

- ID: `WAM-0109`
- Published: 2026-10-06
- Authors: Jai Bardhan; Josef Šivic; Vladimír Petrík
- Venue: CoRL 2026
- Links: [Paper](https://arxiv.org/abs/2610.08780) · [Code](https://github.com/Jai2500/depthworld) · [Project](https://jaibardhan.com/depthworld/)
- Tags: DepthWorld, multi-view-rgb-depth, DROID-3D, spatial-latent-tiling, action-conditioned-video, geometric-supervision
- Model size: unknown
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

DROIDの複数視点映像を、ロボットごとに共有する運動学パラメータと場面ごとの外部校正を同時最適化して3D教師信号にする。既存VAEを変えずRGBと深度の潜在表現を空間配置し、行動条件付きで未来の両者を予測する。

**主な貢献**

DROID-3Dの幾何校正と、点地図補助損失を備えた動画世界モデルを接続。256保留軌道・10連続rolloutの予測評価で、RGBのみの同一backboneに対し外部視点PSNRを1.48dB改善。ロボット方策の成功率改善を直接評価した値ではない。

**確認記録**

- Checked: 2026-10-11 · Review: verified
- arXiv v1日付・書誌、https://arxiv.org/html/2610.08780v1 §3–5と限界を選読。深度評価の参照はDROID-3D推定深度をVAEでencode/decodeしたもので、手首視点の精度低下と自己回帰誤差蓄積を記載。公式repoのtrain/eval実装とLICENSE.txtの完全なMIT本文を別確認: https://github.com/Jai2500/depthworld/blob/main/LICENSE.txt 。重みは https://huggingface.co/jaibrdhn/depthworld/tree/main のhoriz\_90k\_ema.pt/horiz\_dpt\_vggt\_90k\_ema.pt実ファイルを確認。model cardは前者Stability AI Community、後者は追加CC-BY-NC4.0で非商用と区別。root MITは重み・外部backboneへの包括許可ではない。PDF/重み未取得。

### World Models Dream of Success: Diagnosing and Repairing Failure Insensitivity in Robot World Models

- ID: `WAM-0082`
- Published: 2026-10-06
- Authors: Jiuyi Xu; Xiao Hu; Meida Chen; Peng Gao; Yang Ye; Yangming Shi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09134) · [Code](https://github.com/jiuyixu25/CureWM)
- Tags: CureWM, failure-insensitivity, execution-verified-counterfactuals, world-model-repair, success-failure-discrimination
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unavailable / open-source

**概要（日本語）**

成功デモの行動を重症度別に変え、simulationまたは実機で成否を検証したreplayを既存world modelの追加学習へ使うCureWM。architectureやlossを変えず、失敗への楽観的予測と成功・失敗の識別を、Cosmos PolicyとCtrl-World系列で診断・修復する。

**主な貢献**

検証済み反実仮想replayを、同予算のon-policy失敗と比較。LIBERO-Goalの例で楽観率79.55%→30.17%、AUROC 0.495→0.743だが、成功の誤警報率も31→38%に増加。予測修復を操作性能向上と同一視しない評価を提示。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿・書誌: https://arxiv.org/abs/2610.09134 。HTML §3、§4.1/§5、§6を精読: https://arxiv.org/html/2610.09134v1 。実装MITを本文確認: https://github.com/jiuyixu25/CureWM/blob/main/LICENSE 。公式READMEはmodel weights/fine-tuned checkpoints/datasetsを再配布しないと明記: https://github.com/jiuyixu25/CureWM\#what-is-not-here 。制約: 484 LIBERO failures中未見元デモは53、転移不均一、短い予測horizon、1robot/2objectsの小規模実機。RoboCasaのrepair-control tradeoff、best-of-N制御改善に統計的証拠なし。weights unavailableは著者の積極的な非配布表明に基づく。PDFは未取得、URL欄は未検証のため空欄。

### SimForcing: Distilling Simulation Motion Priors into Real-Domain Robot World Models

- ID: `WAM-0076`
- Published: 2026-10-05
- Authors: Xiaodong Wang; Tianle Li; Chuanxin Song; Junliang Xie; Zhanmi Zhong; Suiying Wu; Peixi Peng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06598) · [PDF](https://arxiv.org/pdf/2610.06598) · [Code](https://github.com/Wang-Xiaodong1899/SimForcing) · [Project](https://wang-xiaodong1899.github.io/SimForcing/)
- Tags: action-conditioned-video, sim-to-real, latent-motion-distillation, simulation-conditioning, policy-pretraining
- Model size: Wan2.2-TI2V-5B video backbone + 1B Action DiT
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

シミュレーション教師の隣接潜在状態の差分を実映像の生徒へ蒸留し、行動に応じた運動知識を移すロボット世界モデル。複数ブロックへの条件付けとdropoutで不正確なシミュレーション予測への依存を抑え、推論時は同一の生徒がシミュレーション条件と実領域映像を生成する。Bridge、InternData-A1、下流LIBERO方策学習で検証。

**主な貢献**

外見の差を避ける潜在運動蒸留と、シミュレーション条件のCFGを統合。Bridgeでは身体性事前学習を使わない比較群内でPSNR・SSIM・LPIPS・FVDが最良だがFIDは最良ではない。下流のaction-only学習で平均LIBERO成功率が82.6%から89.2%へ改善。推論時に別の教師モデルは不要だが、運動条件の生成と実映像生成は必要。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。arXiv書誌とv1初稿日2026-10-05を確認、後続版なし。HTML https://arxiv.org/html/2610.06598v1 の§3-5、Table 1/5、Appendix A.3/A.5を確認。研究の主対象は行動条件付き映像予測で、事前学習中に行動を生成するモデルではないためWAM/dynamics。教師の合成データはロボット運動に集中し、物体相互作用と背景を除く。標準設定は初期腕領域のsegmentationを要し、計測条件による遅延の制約も記載。論文からリンクされた公式実装、projectを確認。実装MIT: https://github.com/Wang-Xiaodong1899/SimForcing/blob/main/LICENSE 。READMEは第三者コードの元ライセンスを保持しWanのApache-2.0も同梱と明記。READMEの重み・学習手順とprojectを別に確認したが、学習済みSimForcing重みの公開配布先は未確認でunknown。コードにはsimulation renderingが含まれないと明記。PDFリンクを確認、ダウンロードなし。

### Learning Fractional-Order Dynamics from a Single Trajectory

- ID: `WAM-0398`
- Published: 2026-09-16 · Updated: 2026-11-30
- Authors: Xiaole Zhang; Ziyi Zhang; Zehao Zhao; Stephen Tu; Guannan Qu; Yorie Nakahira; Paul Bogdan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.18127) · [PDF](https://arxiv.org/pdf/2609.18127) · [Code](https://github.com/Eric0312/FO-GS)
- Tags: supporting-foundation, fractional-calculus, system-identification, non-markovian, long-memory, theory
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

離散時間の分数階線形時不変システムを1本の観測軌跡から同定する。各状態成分が異なる次数を持つことを許し、過去全体をGrünwald–Letnikov差分で扱う。物理的記憶を仮定する動力学モデルの基礎研究。

**主な貢献**

行ごとの次数グリッド探索と最小二乗推定を組み合わせる。安定性、励起・分離、局在化、十分な軌跡長とグリッド精度等の条件下で次数・行列の高確率推定誤差境界（tの平方根に反比例するオーダー）を与える。合成とEEG（36名、19チャンネル、1ステップ予測）で評価、非線形ロボット世界モデルの保証ではない。

**確認記録**

- Checked: 2026-12-27 · Review: verified
- arXiv v2 §3–6、Theorems 1–2、§6.2を確認。論文リンク先の公式Synthetic\_Experiment・EEG\_Experiment実装を確認。ライセンスファイル・重み未確認。

### LAWM-3D: Learning 3D-Aware Latent Actions from Human Videos for Generalizable Robot World Models

- ID: `WAM-0036`
- Published: 2026-08-06 · Updated: 2026-08-06
- Authors: Jiarui Yang; Jiale Zhange; Jiawei Li; Hang Guo; Wen Huang; Jinpeng Wang; Peidong Liu; Shu-Tao Xia
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2608.05706v1) · [PDF](https://arxiv.org/pdf/2608.05706v1)
- Tags: Latent Action, Human Video, Multi-view, 3D Geometry, RGB-D
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動ラベルのない人の動画から、視点をまたいで使える三次元的な潜在行動を学ぶ研究。動画を複数視点に増やすだけでは残る、見た目による近道を扱う。

**主な貢献**

複数視点で共有する行動トークン、三次元基盤特徴との幾何整合、RGB-D共同再構成を結合して未来フレームの外観漏洩を抑える。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### FeelWorld: Visuo-Tactile World Model for Hierarchical Contact Prediction and Planning

- ID: `WAM-0038`
- Published: 2026-07-27 · Updated: 2026-07-27
- Authors: Wenxuan Ma; Chaofan Zhang; Chao Xue; Yinghao Cai; Guocai Yao; Shaowei Cui; Shuo Wang
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2607.24267v1) · [PDF](https://arxiv.org/pdf/2607.24267v1)
- Tags: Visuo-tactile, Contact, Slip Prediction, CEM, FeelWorld
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

見た目だけでは捉えにくい接触と滑りを、視覚・触覚の未来予測へ組み込むFeelWorldを提案。接触を伴う把持や挿入で、予測と候補行動の計画を評価する。

**主な貢献**

接触状態、力を含む三次元触覚潜在、滑り状態を階層的に予測し、接触前後で注意経路を切り替えるcontact gatingを使う。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels

- ID: `WAM-0001`
- Published: 2026-03-13 · Updated: 2026-06-03
- Authors: Lucas Maes; Quentin Le Lidec; Damien Scieur; Yann LeCun; Randall Balestriero
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2603.19312v3) · [PDF](https://arxiv.org/pdf/2603.19312v3) · [Code](https://github.com/lucas-maes/le-wm) · [Project](https://le-wm.github.io/)
- Tags: JEPA, Latent Dynamics, Pixel Control, SIGReg
- Model size: ~15M
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

画素から小さな潜在状態と行動条件付き予測を同時に学び、画像目標への計画に使う世界モデル。大規模な固定視覚エンコーダを使う方式に対し、学習と候補行動の探索を軽くする設計を検証した。

**主な貢献**

次状態の潜在予測誤差とSIGRegの二項だけで表現崩壊を抑え、エンコーダと予測器を一体学習する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Implementation license checked: MIT; source: https://github.com/lucas-maes/le-wm.

### Physics-Informed Neural Network based inverse framework for time-fractional differential equations for rheology

- ID: `WAM-0399`
- Published: 2024-06-06
- Authors: Sukirt Thakur; Harsa Mitra; Arezoo M. Ardekani
- Venue: Biology 2025
- Links: [Paper](https://arxiv.org/abs/2407.09496) · [PDF](https://arxiv.org/pdf/2407.09496)
- Tags: supporting-foundation, fractional-calculus, viscoelasticity, PINN, system-identification, physical-memory
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

時間分数階の異常拡散方程式と粘弾性の分数階Maxwellモデルを対象に、観測と物理制約を組み合わせて未知パラメータを逆推定する。柔軟物体や接触の履歴依存力学をモデル化する際の基礎研究で、ロボット方策は扱わない。

**主な貢献**

分数階の数値近似をPINNの残差損失へ組み込み、データの標準偏差に応じたスケールを使用。合成拡散（25%ガウス雑音を含む）で拡散係数と次数の相対誤差10%未満、豚組織3試料の既報緩和弾性率との相対誤差10%未満と報告。一般の触覚・接触性能は未検証。

**確認記録**

- Checked: 2026-12-27 · Review: verified
- arXiv v1 §2–3、Fig. 2、Table 1を確認。出版版 https://www.mdpi.com/2079-7737/14/7/779 。実装・重み・コードライセンスは独立未確認。

### Learning Interactive Real-World Simulators

- ID: `WAM-0131`
- Published: 2023-10-09 · Updated: 2024-09-26
- Authors: Sherry Yang; Yilun Du; Kamyar Ghasemipour; Jonathan Tompson; Leslie Kaelbling; Dale Schuurmans; Pieter Abbeel
- Venue: ICLR 2024
- Links: [Paper](https://arxiv.org/abs/2310.06114) · [PDF](https://arxiv.org/pdf/2310.06114) · [Project](https://universal-simulator.github.io/unisim/)
- Tags: UniSim, action-conditioned-video, generative-simulator, sim-to-real, supporting-foundation
- Model size: 5.6B (UniSim simulator; policy sizes are separate)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像・動画・ロボット操作などの異種データを統合し、言語指示や低レベル制御に対する未来の観測動画を生成するUniSim。生成した経験を上位VLM方策の学習や低レベル方策の強化学習に用い、実機への転移を検証する。

**主な貢献**

異なる形式の行動を共通の条件表現へ変換し、有限の観測履歴から動画を予測する拡散モデルを自己回帰的に接続する。生成環境内の方策改善を示す基礎研究であり、物理的正確性や未知機体への一般化を保証しない。

**確認記録**

- Checked: 2026-10-19 · Review: verified
- 直近窓より前の選択的基礎研究補充。本文前にcanonical arXiv、version/10.48550/arXiv DOI alias、正規化/近似題名を既存355件と照合し一致なし。arXiv履歴v1 2023-10-09、v3 2024-09-26。本文 https://arxiv.org/html/2310.06114v3 の2節・4.1–4.2節・6節を選読。主な限界は不可能な指示への幻覚、有限履歴、未知機体、視覚以外の力等の未表現。Table 3の81%は生成動画を定性的に判定したシミュレーション48課題で実機成功率ではない。公式projectのリンク先を確認。専用実装・checkpoint実file・実装LICENSEは個別に未確認のため各unknown。論文/サイトのlicenseを実装に流用しない。PDF hrefのみ確認、PDF/weights/data未download、実行再現なし。

### Denoised MDPs: Learning World Models Better Than the World Itself

- ID: `WAM-0016`
- Published: 2022-06-30 · Updated: 2023-04-06
- Authors: Tongzhou Wang; Simon S. Du; Antonio Torralba; Phillip Isola; Amy Zhang; Yuandong Tian
- Venue: ICML 2022
- Links: [Paper](https://arxiv.org/abs/2206.15477v6) · [PDF](https://arxiv.org/pdf/2206.15477v6) · [Code](https://github.com/facebookresearch/denoised_mdp) · [Project](https://ssnl.github.io/denoised_mdp/)
- Tags: Factorized State, Controllability, Reward-conditioned, Denoised MDP
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

外界の情報を、制御できるか・報酬に関係するかで分けて世界モデルを学ぶ研究。背景などの外乱を明示的に分離し、制御に使う潜在状態を絞る。

**主な貢献**

制御可能性と報酬関連性による四種類の潜在因子を設け、制御可能かつ報酬関連な状態へ方策学習を集中させる。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Venue and author list cross-checked against https://proceedings.mlr.press/v162/wang22c.html. Official implementation and CC-BY-NC 4.0 license checked at https://github.com/facebookresearch/denoised\_mdp.

### Contrastive Learning of Structured World Models

- ID: `WAM-0048`
- Published: 2019-11-27 · Updated: 2020-01-05
- Authors: Thomas Kipf; Elise van der Pol; Max Welling
- Venue: ICLR 2020
- Links: [Paper](https://arxiv.org/abs/1911.12247v2) · [PDF](https://arxiv.org/pdf/1911.12247v2) · [Code](https://github.com/tkipf/c-swm)
- Tags: Object-centric, Graph Dynamics, Contrastive Learning, C-SWM
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

画素から物体と関係を分けて学び、構造化した潜在空間で行動後の状態を予測するC-SWMを提案。複数物体が独立に操作される環境で、再構成型モデルとの違いを評価する。

**主な貢献**

物体単位の状態埋め込みとグラフニューラルネットワークによる遷移を、対照的な予測目的で学習する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/tkipf/c-swm.

### Learning Latent Dynamics for Planning from Pixels

- ID: `WAM-0040`
- Published: 2018-11-12 · Updated: 2019-06-04
- Authors: Danijar Hafner; Timothy Lillicrap; Ian Fischer; Ruben Villegas; David Ha; Honglak Lee; James Davidson
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/1811.04551v5) · [PDF](https://arxiv.org/pdf/1811.04551v5) · [Code](https://github.com/google-research/planet) · [Project](https://danijar.com/project/planet/)
- Tags: Model-based RL, Stochastic Dynamics, Latent Overshooting, PlaNet
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

画像から環境の動力学を学び、潜在空間内のオンライン計画だけで行動を選ぶPlaNetを提案。部分観測や接触、疎な報酬を含む連続制御でモデルの長期予測を評価する。

**主な貢献**

決定論的な再帰状態と確率的な潜在状態を組み合わせ、複数段先の整合を学ぶlatent overshooting目的を加える。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and Apache-2.0 license license checked at https://github.com/google-research/planet.

### Neural Ordinary Differential Equations

- ID: `WAM-0401`
- Published: 2018-06-19 · Updated: 2026-10-09
- Authors: Ricky T. Q. Chen; Yulia Rubanova; Jesse Bettencourt; David Duvenaud
- Venue: NeurIPS 2018
- Links: [Paper](https://arxiv.org/abs/1806.07366) · [PDF](https://arxiv.org/pdf/1806.07366) · [Code](https://github.com/rtqichen/torchdiffeq)
- Tags: supporting-foundation, neural-ode, continuous-dynamics, adjoint, continuous-normalizing-flow
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

隠れ状態の時間微分をニューラルネットで表現し、数値積分による連続深度モデルを構成する。連続正規化フローや潜在時系列モデルにも応用する。

**主な貢献**

随伴方程式を逆向きに解いて勾配を求めることで、積分ステップごとの中間状態を保存しない学習を可能にした。時間発展の通常微分モデルとして比較基盤になるが、分数階記憶やロボット方策を検証したものではない。

**確認記録**

- Checked: 2026-12-28 · Review: verified
- arXiv v6 §§2,4,5,6とFig.3cを確認。2026-10-09 v6で関数評価回数の訂正（後向き/前向き中央値約0.8、指定許容誤差範囲、旧版の約0.5を撤回）。著者のtorchdiffeqに実装・実験例あり。MIT: https://github.com/rtqichen/torchdiffeq/blob/master/LICENSE 。重み未確認。

### Deep Reinforcement Learning in a Handful of Trials using Probabilistic Dynamics Models

- ID: `WAM-0044`
- Published: 2018-05-30 · Updated: 2018-11-02
- Authors: Kurtland Chua; Roberto Calandra; Rowan McAllister; Sergey Levine
- Venue: NeurIPS 2018
- Links: [Paper](https://arxiv.org/abs/1805.12114v2) · [PDF](https://arxiv.org/pdf/1805.12114v2) · [Code](https://github.com/kchua/handful-of-trials) · [Project](https://sites.google.com/view/drl-in-a-handful-of-trials/)
- Tags: Probabilistic Dynamics, Ensemble, Uncertainty, Model-based RL, PETS
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

少数の実環境試行から使える動力学モデルPETSを提案。モデル予測の不確実性を候補軌跡へ伝え、モデルベース制御のデータ効率と最終性能を両立させる。

**主な貢献**

確率的ニューラル動力学のアンサンブルと、粒子を使うtrajectory samplingによる不確実性伝播を結合する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/kchua/handful-of-trials.

### World Models

- ID: `WAM-0103`
- Published: 2018-03-27 · Updated: 2018-05-09
- Authors: David Ha; Jürgen Schmidhuber
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/1803.10122) · [PDF](https://arxiv.org/pdf/1803.10122) · [Code](https://github.com/hardmaru/WorldModelsExperiments) · [Project](https://worldmodels.github.io/)
- Tags: World-Models, supporting-foundation, VAE, MDN-RNN, latent-imagination, evolution-strategies, not-physical-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / available / unknown

**概要（日本語）**

画像をVAEで圧縮し、行動条件付きMDN-RNNで潜在状態の推移を学ぶ。小さな線形controllerを進化戦略で最適化し、CarRacingとVizDoomで評価した。VizDoomではモデルが生成した環境内で学んだ方策を元のゲームへ移す。

**主な貢献**

知覚・再帰的世界モデル・制御器を分離し、学習した潜在環境での方策訓練と元環境への転移を実証した世界モデル研究の基礎。

**確認記録**

- Checked: 2026-10-10 · Review: needs-review
- arXiv書誌/v1 2018-03-27/v4 2018-05-09と公式記事のAgent Model・両ゲーム実験・Discussionを選読。実機ロボットや一般的sim-to-realの実証ではない。CarRacingのcontroller訓練は元環境、VizDoomは夢環境であり区別。モデル誤差の悪用と温度調整の限界も記載。公式記事→著者の実験解説→参照実装を確認: https://blog.otoro.net/2018/06/09/world-models-experiments/ 。公開tf\_modelsのvae/rnn JSONとcontrollerの使用手順を確認、重み未ダウンロード。READMEはMITと宣言するが完全な実装ライセンス本文を未確認のためlicense/open\_sourceはunknown・要再確認。記事のCC-BYと混同しない。公式サイトは後の会議版タイトルRecurrent World Models Facilitate Policy Evolutionを引用するが、本行の正式タイトル/日付はarXiv原稿を維持。
