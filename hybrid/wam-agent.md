<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# Hybrid / wam-agent

[← hybrid](README.md) · [CSV master](../papers.csv)

28 records · Published date 降順（同日 ID 降順）

### When Does Prediction Help Planning? A Survey of World Models for Language Agents

- ID: `HYBRID-0296`
- Published: 2026-12-31
- Authors: Tusher Bhomik; Soumik Bhattacharjee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.51004) · [PDF](https://arxiv.org/pdf/2612.51004)
- Tags: survey, prediction-vs-planning, selection
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

言語agentにおける世界モデル126研究を分類し、予測評価と下流意思決定の関係を比較。

**主な貢献**

41研究1431対からの探索的統合。非同点の該当26研究平均一致75%、小予測差では17研究57%。予測score最上位が下流最上位に一致する割合46%（14研究）。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### Recursive Sim-to-Real: Co-Evolving a Simulator and a Policy through Physical Self-Improvement

- ID: `HYBRID-0281`
- Published: 2026-12-29
- Authors: Hanjiang Hu; Silong Yong; Cheng Yang; Menglei Chai; Spencer Ma; Bowei Li; Chen Cao; Leo Chenghui Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46234) · [PDF](https://arxiv.org/pdf/2612.46234) · [Project](https://persimlabs.ai/blog/announcement/#closing-loop)
- Tags: RS2R, sim-to-real, system-identification, residual-RL
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実機軌跡に基づく物理パラメータ同定とシミュレータ上の残差方策学習を交互に実行し、実機での最良動作から次の反復を始める。

**主な貢献**

54関節双腕ロボットの鍵盤演奏でMIDI出力を独立スコアとし、同一368音区間の誤音245→0。複数曲で改善を報告するが、他の操作の一般化は未確認。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 公式project到達確認。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### Agentic Interactive Real-to-Sim for Robotic Manipulation

- ID: `HYBRID-0276`
- Published: 2026-12-28
- Authors: Jiaxin Yang; Zofie Christian; Pranay Thangeda; Wanxin Jin; Yifan Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45572) · [PDF](https://arxiv.org/pdf/2612.45572)
- Tags: active-perception, real-to-sim, physical-identification
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

基盤モデルAgentがアームを操作して観測を補い、形状・質量・外観を含むシミュレーション環境を構築する。

**主な貢献**

既知の隠れた真値を持つSim2SimBenchと実機卓上で同じAPIを評価。視覚だけでは不可視な物性を介入から推定するが、摩擦・接触力・未見行動下予測は課題。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 HTML https://arxiv.org/html/2612.45572 の関連評価・表または本文を確認。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### E5prit: Explore, Envision, Execute, Evaluate, and Evolve in 4D for Robot-Use Agents

- ID: `HYBRID-0274`
- Published: 2026-12-27 · Updated: 2026-12-29
- Authors: Lingwei Dang; Yang Liu; Hanzhang Tu; Tianshun Han; Zhenhao Zhang; Ying Chai; Zhanfeng Liao; Jiajun Zhang; Chenghong Li; Rong Zhang; Hongwen Zhang; Yuxiang Zhang; Wenbin Ning; Kaida Shi; Pang Xiao; Yibing Zhou; Wei Min; Yebin Liu; Qingyao Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.43366) · [PDF](https://arxiv.org/pdf/2612.43366) · [Project](https://e5prit.github.io)
- Tags: 4D-contract, verification, self-improvement, event-driven-agent
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

4D WAMによる予測状態と実行後状態を共通の物理表現で比較し、プログラムの各工程に必要な条件を契約として表す。

**主な貢献**

Criticが実行前と後を別々に検査して予測不一致と実行失敗を区別し、解決不能時にLLMを呼ぶ。RoboDojoでRSIの有無を評価。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 HTML https://arxiv.org/html/2612.43366v1 選択本文・比較図表caption。物理契約の満足判定は安全認証ではない。 公式project到達確認。 未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。 2026-12-30再確認: v2（2026-12-29）の正式書誌・版履歴・要旨確認。 公式project到達確認。

### RUA-RSI: Robot-Use Agents That Build Worlds to Recursively Improve Themselves

- ID: `HYBRID-0272`
- Published: 2026-12-26
- Authors: Yunbei Zhang; Janet Wang; Yue Yang; Peilin Meng; Yunhao Luo; Jihun Hamm; Nuno Vasconcelos; Yijiang Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.43061) · [PDF](https://arxiv.org/pdf/2612.43061) · [Code](https://github.com/RUA-RSI/RUA-RSI) · [Project](https://RUA-RSI.github.io)
- Tags: recursive-self-improvement, rehearsal, physics-simulation, harness
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

初期観測から物理シミュレーションを構築し、摂動下のリハーサルで得た修正・検査手順をハーネスに記録して実機実行へ渡す。

**主な貢献**

LIBERO由来の3頑健性ベンチ640未見シーンで同じLLMの一発コード63.3%、ライブ67.8%、リハーサル79.7%、以前の改善ハーネスから83.6%。Frankaは10試行の小規模比較。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。 公式project到達確認。 公式Git公開ツリーのrua\_rsi/とMITの実装ライセンス（https://github.com/RUA-RSI/RUA-RSI/blob/HEAD/LICENSE）確認。第三者資産は別条件。 未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### Code2World2Action: Code-Guided World Action Models

- ID: `HYBRID-0271`
- Published: 2026-12-25
- Authors: Wenrui Bao; Xinxin Liu; Bin Ren; Yunhao Ge; Yuzhang Shang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.42338) · [PDF](https://arxiv.org/pdf/2612.42338)
- Tags: code, digital-twin, video-conditioning, sim-to-real
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

RGB-Dから構築した物理ツイン内でコードエージェントが操作計画を修正し、成功動画をWAMの条件にする。

**主な貢献**

同じWAMと学習データでRoboTwin未見7タスクの平均成功61.6%（人実演動画54.6%）。実機では未見缶の配置30試行中24成功。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents

- ID: `HYBRID-0269`
- Published: 2026-12-24
- Authors: Bohao Liao; Boyu Deng; Qipeng Song; Jin Cao; Jieling Wang; Jingchao Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41074) · [PDF](https://arxiv.org/pdf/2612.41074)
- Tags: ForeGuard, predictive-safety, world-model, closed-loop, goal-grounding
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

タスクに対するテキスト・空間・画像のリスクを分け、世界モデルの予測観測とエージェント方策の次行動を交互に生成し閉ループの先読みを行う。

**主な貢献**

現在観測に基づく動作許可と予測警告を分離して、UAV-ONの4エージェントでタスク成功、衝突、誤停止を評価。実環境の安全保証ではない。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model

- ID: `HYBRID-0252`
- Published: 2026-12-23 · Updated: 2026-12-28
- Authors: Guangyang Wu; Zhibin Qin; Wenting Luan; Xiufeng Song; Wenzhen Li; Xinchao Wang; Yongbin Zheng; Xiaohong Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38306) · [PDF](https://arxiv.org/pdf/2612.38306) · [Code](https://github.com/WURO-AI/WorldRUA) · [Project](https://wuro-ai.github.io/WorldRUA/)
- Tags: WorldRUA, foveated-world-model, active-perception, persistent-memory
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

コード型ロボットエージェントが次の操作に必要十分な3D世界表現を作り、事前リハーサルと能動観測、不確実な接触箇所の詳細化を組み合わせる。

**主な貢献**

同一基盤モデル比較でRoboTwin 2.0の成功85.0%から90.6%、物理双腕の3多段階タスク12試行で5から8成功。リハーサル判定は安全認証ではない。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。一次資料が案内する公式projectの到達確認。 公式実装のagent/runner/toolsを確認。独自コードApache-2.0: https://github.com/WURO-AI/WorldRUA/blob/main/LICENSE 。cuRoboと任意GraspGenには非商用制約、依存物は別。専用学習重み未確認。 HTML §3、§4表2・3確認。RoboTwin比較同一Opus 5.5, mean時間12.7→8.0分、実機は4試行×3タスク。未見領域は推測を含み、寸法余裕チェックの保証対象に注意。 2026-12-29再確認: v2要旨の同一モデルRoboTwin90.6%対85.0%、37%時間削減を確認。旧版実機結果の条件は旧確認記録、v2本文詳細未再検証。 公式project到達確認。

### WAM-Guard: Three Weak Signals Make a Stronger Failure Monitor for World Action Models

- ID: `HYBRID-0247`
- Published: 2026-12-22
- Authors: Tsung-Lung Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38068) · [PDF](https://arxiv.org/pdf/2612.38068)
- Tags: WAM-Guard, failure-monitor, progress, uncertainty
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

世界行動モデルが出す進捗変化、予測視覚変化、内部特徴の3信号を共通尺度化し、失敗監視スコアにする。

**主な貢献**

Cosmos Policyの10操作タスク・7設定で単一信号より平均AUROC向上（0.725から0.795）。10%誤警報時の検出率改善には標本条件がある。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML表III–IV: query16でまだ実行中のエピソード、各設定100新規開始状態。最強単一rise比AUROC差+0.070（95%区間0.013〜0.133）、10%誤警報時検出差+14pp（−3〜24）。探索時の固定閾値運用とは別。

### PreAct: Augmenting Robot-Use Agents with a Counterfactual Physical Reasoning Tool

- ID: `HYBRID-0243`
- Published: 2026-12-21 · Updated: 2026-12-29
- Authors: Jiachen Zhang; Kexin Chen; Wei Cheng; Junlin Wu; Binbin Chen; Yongxiang Tang; Jingyuan Zhang; Yuyang Du; Shentao Qin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.34891) · [PDF](https://arxiv.org/pdf/2612.34891)
- Tags: PreAct, FoCo-WAM, force, counterfactual, contact
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

提案動作と静止との接触力・物理結果の差を予測するWAMを、LLMの実行前評価ツールに用いる。

**主な貢献**

RoboDojo5双腕接触課題の平均進捗20.8→42.2（反応力覚24.1）。実機双腕で成功30→70%（各10対応初期姿勢）。局所候補補正と不確実性による発動制御。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・著者・要旨を確認。 公開HTMLを取得し、要旨と関連手法・評価記述を照合。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 著者はコード・重み・データを公開予定と記述。 2026-12-30再確認: v2（2026-12-29）の正式書誌・版履歴・要旨確認。 v2でFoCo-WAMからPreActへ改題（同じarXiv ID・stable ID）。Table1–3、Appendix D.1のツール利用条件と未選別値を確認。進捗は最終成功率ではない。コード・重み・データ公開予定。

### ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback

- ID: `HYBRID-0239`
- Published: 2026-12-18
- Authors: Zikai Wang; Zhilu Zhang; Zhixiong Ma; Hongzhi Zhang; Hui Li; Wangmeng Zuo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.31059) · [PDF](https://arxiv.org/pdf/2612.31059) · [Project](https://execworld.github.io/)
- Tags: world-reconstruction, code-synthesis, execution-feedback
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

操作動画からエージェントがシミュレーション環境を構築し、デモの再現と探索課題を実行して修正する。

**主な貢献**

映像一致・物理の妥当性・課題条件を別々に測り、世界表現と方策の修正箇所を絞る。Video2WorldのV2WScoreは実機成功率ではない。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式プロジェクト確認。著者GitHubはREADMEと素材のみで実装ファイルを確認できず、コードはunknown。 公式コード・専用重み・実装ライセンスの公開は未確認。

### DexSkydive: Real-Time Computer-Use Agents Steer In-Hand Manipulation through a Curve Dynamics Model

- ID: `HYBRID-0237`
- Published: 2026-12-18
- Authors: Haoyu Zhao; Xudong Wang; Feibo Duan; Weiguang Zhao; Chen Gao; Jianshu Zhou; Shuicheng Yan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30130) · [PDF](https://arxiv.org/pdf/2612.30130) · [Project](https://gulucaptain.github.io/DexSkydive/)
- Tags: computer-use, dexterous-hand, curve-dynamics
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画面操作エージェントに、多関節の手の姿勢を一つの曲線として操作させる。

**主な貢献**

曲線の先を予測するモデルと凍結残差方策を分担。実機Allegroはジェスチャーで、ペン回し20試行はMuJoCo。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### MOSAIC: Benchmarking Late-Bound Robotic Manipulation

- ID: `HYBRID-0233`
- Published: 2026-12-16
- Authors: Tingyi Yang; Yinghua Zhou; Hao Gu; Hao Dong; Maulik Bhatt; Thang Vu; Charles Ochoa; Rowan McAllister; Igor Vasiljevic; Vitor Guizilini; Junjie Ye; Yue Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.27226) · [PDF](https://arxiv.org/pdf/2612.27226) · [Project](https://yty101.github.io/mosaic/)
- Tags: late-bound-manipulation, retrieval, visual-memory, ReWAM, benchmark
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

ロボットが先に複数イベントを観測し、後で与えられた指示に応じて必要な過去だけを参照する操作課題を扱う。7種類のシミュレーション課題で、全履歴を与える方式と選択的検索方式を比較した。

**主な貢献**

履歴と実行開始状態を同一に保ったまま指示を分岐させ、関連イベントを注釈する設計。ReWAMは少数の履歴区間を取り出し、検索できない失敗と取り出した情報を使えない失敗を介入実験で分離する。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿日・書誌・本文を確認（https://arxiv.org/html/2612.27226v1）。公式ページ・公開リポジトリ https://github.com/YTY101/MOSAIC-Code を確認。READMEは実装・ベンチマーク・チェックポイントを準備中と明記。Apache-2.0表記は現時点の案内リポジトリであり、未公開実装のライセンスはunknown。

### TrustIntervene: Certified Interventions via World Modeling for Real-Robot Agentic Reinforcement Learning

- ID: `HYBRID-0232`
- Published: 2026-12-16
- Authors: Zeyi Liu; Kexian Li; Yicong Ye; Yudong Lin; Haoyuan Deng; Hongye Cao; Chunhua Yang; Weihua Gui; Keke Huang; Ziwei Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26920) · [PDF](https://arxiv.org/pdf/2612.26920) · [Project](https://liuzeyi25.github.io/TrustIntervene-website/)
- Tags: human-in-the-loop-RL, real-robot, intervention, action-conditioned-world-model, task-role
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実機強化学習の人手介入を減らすため、階層エージェントが修正動作を提案し、実行前にRoleWorldでその結果を予測する。実機6課題で、UniIntervene比の平均成功率は89.6%から93.8%、人手介入率は22.6%から13.6%。

**主な貢献**

行動条件付きの役割マスク・距離深度・進捗予測を使い、進捗と物体間関係の両方が悪化する候補を棄却し、デモに基づく復帰経路を確保する。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿日・書誌・本文を確認（https://arxiv.org/html/2612.26920v1）。本文の介入判定と表1を確認。数値は著者の実機評価。certificationは予測に基づく選別であり、実機安全の数学的保証とは区別。公式ページに実装・重み・実装ライセンスを確認できず。

### Mind the Cache: Agentic KV Memory Control for World Action Models

- ID: `HYBRID-0226`
- Published: 2026-12-15
- Authors: Junyan Wang; Zheyuan Liu; Bo Miao; Kangyi Ji; Qi Chen; Yang Bai; Bingzhang Hu; Xinyu Zhang; Feng Zheng; Anton van den Hengel; Dong Gong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24836) · [PDF](https://arxiv.org/pdf/2612.24836) · [Project](https://artificer-ai-lab.github.io/AMiND/)
- Tags: AMiND, agentic-memory, KV-cache, keyframe-recall, memory-dependent-manipulation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚言語エージェントが作業の進捗をテキストで保持し、長期操作で再利用する過去画像と現フレームの注目領域を決める。

**主な貢献**

エージェントの出力を言語指示だけにせず、進捗・過去フレーム・領域情報をWAMのネイティブKVに直接組み込む。論文ではRMBench 95.8%、RoboTwin-MeM 92.1%のシミュレーション平均成功率を報告。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴とPDFの関連箇所を確認。コード・重みは実行していない。 arXiv PDF §3–4・表1–2と付録Bおよび公式プロジェクトを確認（HTML未提供）。比較には既報値を含む。公式Codeは公開予告のみ、重み・ライセンス未確認。

### DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding

- ID: `HYBRID-0210`
- Published: 2026-12-09
- Authors: Zheng Cao; Yuncong Yang; Jiaben Chen; Kushaan Naskar; Haoyu Zhen; Chuang Gan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.15199) · [PDF](https://arxiv.org/pdf/2612.15199) · [Project](https://dejaworld.github.io)
- Tags: in-context-dynamics, video-world-model, heterogeneous-embodiment, action-preview
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画と行動の文脈例を与えて、環境やロボットごとの指令の意味を推定する行動条件付き動画モデル。

**主な貢献**

未知の設定で再学習せずに文脈例から動力学を調整し、VLMによる候補行動の事前比較に予測を用いる。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML手法・プロジェクト。未知環境での普遍的な無校正保証ではない。

### Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization

- ID: `HYBRID-0207`
- Published: 2026-12-08
- Authors: Park, Sungjin; Lee, Woojin; Lee, Junho; Nam, Changjoo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.12812) · [PDF](https://arxiv.org/pdf/2612.12812)
- Tags: sling, symbolic-planning, latent-world-model, replanning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結潜在世界モデルの観測表現を記号状態に写し、操作の前提・効果で高水準の順序を決める。選ばれた操作を潜在サブゴールに戻して連続動作を計画する。

**主な貢献**

抽象化と具体化で記号計画と潜在動作計画を接続し、実行中の観測から前提を再確認する。評価範囲はOGBench SceneとCube-Triple。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実装・専用チェックポイントの公開は未確認。

### HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation

- ID: `HYBRID-0186`
- Published: 2026-12-03
- Authors: Haoyuan Hu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05107) · [PDF](https://arxiv.org/pdf/2612.05107)
- Tags: HandoffSelect, skill-retrieval, action-conditioned-preview, skill-handoff
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

外側のエージェントが不足する能力を補うスキルを探索・適応し、内側のエージェントが行動条件付き動画予測で候補を比較する。

**主な貢献**

次のスキル開始時に必要な状態が残るかを選択基準にする。卵ホルダーのRoboDojo模擬評価では接触の先行警告を調べたが、警告感度の改善に伴い誤警報も増えた。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXivのv1投稿履歴・要旨・HTML本文の§3–7を確認。論文固有の実装・重み・実装ライセンスは未確認。

### Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation

- ID: `HYBRID-0184`
- Published: 2026-12-02
- Authors: Yi, Yang; Yang, Heqing; Xu, Haojun; Huang, Linjiang; Liu, Si
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.04330) · [PDF](https://arxiv.org/pdf/2612.04330) · [Code](https://github.com/yy-yi/StageCraft)
- Tags: rehearsal, articulation, scene-reconstruction, robot-evaluation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

エージェントが関節を持つタスク関連の3D場面を再構成し、動作を事前試行する。失敗時は場面または行動を修正し、新鮮な観測や速度制限を確認してから実行する。

**主な貢献**

仮想場面での試行と実行時の観測を往復し、再利用する場面資産・関節モデル・スキルの更新に両方の証拠を用いる。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。論文リンク先のsrc・設定・LICENSEを確認。依存先の認識モデルと本論文固有の重みは区別した。

### From World Dynamics to Task Progress: Task-State World Models for Embodied Decision-Making

- ID: `HYBRID-0182`
- Published: 2026-12-02
- Authors: Mao, Peng-zhe; Zhan, Yu-Wei; Pan, Qihe; Liu, Xiao-Qian; Chen, Zhen-Duo; Luo, Xin; Chen, Wenzheng; Xu, Xin-Shun
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.03548) · [PDF](https://arxiv.org/pdf/2612.03548)
- Tags: task-state, termination, world-model, decision-fusion
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

環境そのものの変化とは区別して、指示に対する進捗を潜在状態として更新する。視覚言語モデルと組み合わせ、ナビゲーションなどで行動選択と終了判定を評価した。

**主な貢献**

現在の場面の意味情報と行動後の進捗予測を別の根拠として使い、行動選択と終了判定で融合方法を分ける。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation

- ID: `HYBRID-0175`
- Published: 2026-11-30
- Authors: Chengzhi Wang; Yuke Zhao; Zanyang Huang; Zeyu Zhang; Shiyuan Zhang; Weijie Wang; Akide Liu; Jiasheng Tang; Yinghao Yu; Bohan Zhuang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.41757) · [PDF](https://arxiv.org/pdf/2611.41757) · [Code](https://github.com/alibaba-damo-academy/WorldOlympiad/tree/v2) · [Project](https://alibaba-damo-academy.github.io/WorldOlympiad/#v2)
- Tags: worldolympiad, evaluation-harness, trajectory-fidelity, benchmark
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

世界モデル評価を担うエージェントが参照エピソードの構築・実行インターフェースへの変換・採点を管理する。実際のロボット方策を自己改善する研究ではない。

**主な貢献**

RGBロールアウトから連続軌道を復元し、経路形状のずれと時間整合した速度のずれを分けてスコア化。採点規則を変えずに評価ツールを回帰テスト付きで更新する。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML手法、公式v2ブランチのコードツリーとデータ https://huggingface.co/datasets/Chengzhiwww/WorldOlympiad2.0 を確認。データは重みではない。既定ブランチのMITをv2の全コードに外挿しない。

### EmboEagle: An Efficient Agentic Embodied Framework for Long-horizon Robotic Manipulation

- ID: `HYBRID-0166`
- Published: 2026-11-23
- Authors: Fan Xu; Zhongtao Wang; Hao Wu; Yitong Zhu; Wenzhuo Ma; Long Li; Zhuohao Li; Zhisheng Chen; Rui Su; Kun Wang; Xian Wu; Wanli Ouyang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.31173) · [PDF](https://arxiv.org/pdf/2611.31173)
- Tags: EmboEagle, adaptive-gating, latent-delta, WAM, geometric-recovery
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

サブタスク条件付きWAMを通常実行に使い、行動チャンク前後の内部特徴からVLM介入の要否を判定する。介入時は把持や位置の記憶を利用して回復動作を選び、回復後に再確認する。

**主な貢献**

毎チャンクのVLM監視を潜在変化に基づく選択呼出しに置換。RMBench 9タスクで成功91.3%対密な監視93.7%、成功エピソードあたりの呼出しは3.93対15.26。

**確認記録**

- Checked: 2026-11-28 · Review: verified
- arXiv v1 §§4–5・Fig. 5を確認。論文記載 https://github.com/Markus-xu/EmboEagle は確認時に公開アクセス404。未公開との断定はせず、コード・重み・ライセンスは未確認。

### Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation

- ID: `HYBRID-0159`
- Published: 2026-11-23
- Authors: Jinzhong Gu; Jiakai Chen; Xinyi Cao; Yan Shen; Hangke Sui; Shutian Zheng; Xiang Xiao; Haoran Lu; Fan Xu; Lu Shi; Daochen Shi; Ruihua Zhang; Wei Zhan; Masayoshi Tomizuka; Ruihai Wu
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.31098) · [PDF](https://arxiv.org/pdf/2611.31098) · [Project](https://real2worlds2real.github.io/)
- Tags: Real2Worlds2Real, real-to-sim-to-real, coding-agent, skill-library, simulation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

実世界画像から複数のシミュレーション環境を作り、エージェントが制御プログラムを改良して再利用できるスキルを蓄積する。

**主な貢献**

異なるタスクから得た136スキルを使う条件ではLIBERO-Pro Longの20タスク各50初期状態で成功率82.2%、ライブラリなし52.9%。別の実機評価も報告。

**確認記録**

- Checked: 2026-11-24 · Review: verified
- arXiv v1 §4。82.2%はシミュレーションで実機への外挿不可。公式プロジェクトはCode soon。実装・重み・ライセンスは未確認（コードは公開予定表示）。

### Atomic-WAM: Execution-Grounded Atomic-Motion Reasoning for World Action Models

- ID: `WAM-0123`
- Published: 2026-10-14
- Authors: Shijun Shi; Zhe Liu; Zhi Hou; Yinan Chen; Tao Zhang; Kai Hu; Yong Liu; Jiangning Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.20157) · [PDF](https://arxiv.org/pdf/2610.20157) · [Code](https://github.com/ssj9596/Atomic-WAM) · [Project](https://ssj9596.github.io/Atomic-WAM-project/)
- Tags: Atomic-WAM, atomic-motion-reasoning, execution-grounded-GRPO, joint-video-action, DROID, RoboLab, hierarchical-control
- Model size: unknown
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

視覚言語reasonerが観測履歴と課題指示から次の局所動作を言語化し、WAMが未来動画と行動chunkを生成する。実行後の観測で動作記述を更新し、曖昧な指示の接地を助ける。

**主な貢献**

接触情報を含むDROIDの原子動作教師を作成し、凍結WAMで候補動作を実行した結果をEG-GRPOの報酬へ使ってreasonerだけを適応させる。

**確認記録**

- Checked: 2026-10-16 · Review: verified
- arXiv absの履歴でv1初稿2026-10-14（後続改訂なし）、全著者、PDFリンクを確認。HTML v1のIII–IV節で手法と限界を確認: https://arxiv.org/html/2610.20157v1 。EG-GRPOの実行成功報酬は現状で人手判定を使用。高levelの動作選択とWAM実行の閉loopに基づきhybrid/wam-agentに分類、安定IDを維持。公式projectがリンクするrepoで推論・RoboLab評価コードを確認（training/data公開とは区別）。repoはWAM/Reasoner LoRA公開を表明するが、各checkpointの実ファイルとimmutable tree/blob metadataを未確認のためweights\_statusはunknown。公式に案内された重み配布先: https://huggingface.co/datasets/MochunniaN1/Atomic-WAM\_Robolab （metadataはApache-2.0、README空、全重みへの適用範囲未確認）。実装はファイル別でCosmos由来OpenMDW-1.1とRoboLab由来Apache-2.0を保持: https://github.com/ssj9596/Atomic-WAM/blob/main/licenses/OpenMDW-1.1.txt 。新規scriptsを含む実装全体の明確なlicense適用を確定できずopen\_source/license\_statusはunknown。

### Future Anchored Verification and Online Recovery for World Action Models

- ID: `HYBRID-0117`
- Published: 2026-10-05
- Authors: Zhibin Qin; Zhenxiong Tan; Xinchao Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06280) · [PDF](https://arxiv.org/pdf/2610.06280)
- Tags: FAVOR, world-action-model, VLM-recovery, execution-verification, anchor-guided-recovery, closed-loop, simulation
- Model size: unknown (Qwen3-VL-2B-Instruct recovery VLM; total system size unverified)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

WAMが実行前に予測した未来フレームを保持し、実観測とのずれを学習済み検証器で検出するFAVOR。逸脱時はVLMが未来アンカーから短い修正指示を作り、強めた言語CFGでWAMを復帰へ導いた後、元のタスクを再開する。世界モデルの予測と高レベル言語による復旧判断が実行中に連携する。

**主な貢献**

凍結Fast-WAM-IDMの未来予測を検証と復旧の両方へ再利用。全評価エピソードでのLIBERO成功率は97.85%から98.10%へ0.25ポイント、LIBERO-Plusは72.60%から72.98%へ表示値で0.38ポイント改善。LIBERO失敗率の相対11.6%減と、成功率の小さな絶対改善を区別する。評価はシミュレーションで実機検証は報告されていない。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。arXivの書誌・v1初稿日2026-10-05を確認、後続版なし。HTML https://arxiv.org/html/2610.06280v1 の§4-6、Table 1-2、Appendix A/Bを確認。DINOv2+spatial Transformer+GRUのAnchor Verifierと、Qwen3-VL-2B-Instructによる修正指示・復帰確認がWAMへ操作的に結合するためhybrid/wam-agent。LIBEROは40タスク各100rollout、LIBERO-Plusは1698rollout。Table 1のLIBERO-Plus gain欄は0.37ppだが、丸めた72.60→72.98の差は0.38ppなので表示値の差として記録。基底方策を変更しないとは検証器の追加学習がない意味ではない。公式論文・HTMLと論文名のコード検索で、本研究固有の公式実装・重み・実装ライセンス・projectの公開先は未確認、すべてunknown。基底Fast-WAMやQwenの公開をFAVORの公開と混同しない。PDFリンクを確認、ダウンロードなし。

### PreAct-Nav: Agentic Reasoning Before Action for Urban Navigation

- ID: `HYBRID-0120`
- Published: 2026-10-04
- Authors: Jing Xie; Shouwei Ruan; Yubin Wang; Yuxiang Zhang; Junwei Yang; Songchang Jin; Dianxi Shi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.04916)
- Tags: PreAct-Nav, navigation-memory, action-conditioned-world-model, predictive-sandbox, action-review, frozen-policy, VLA-compatible, OmniVLA
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

中期subgoalと実行履歴をNavigation Memoryに保持し、凍結航行方策の候補動作をVLMが実行前に評価する。必要時だけCosmos3-Nanoのaction-conditioned動画予測を呼び、候補を保持または修正する。実観測で期待と結果を照合してsubgoalと記憶を更新する。

**主な貢献**

UrbanNav test-unseenの4,634 episodeでQwen reasonerの成功率は78.14%から83.38%、SPLは74.73%から77.87%へ改善。CityWalkerの154 routeでは79.22%成功を報告。生成動画の誤りと費用が残り、H200上でsandbox平均11.37秒を要するため実時間航行を保証しない。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。https://arxiv.org/abs/2610.04916 のv1は2026-10-04 03:50:39 UTC、改訂なし。 https://arxiv.org/html/2610.04916v1 §3–5、App.D/F/Gを選択確認。主系はUrbanNav方策＋Qwen3.8-27B＋Cosmos3-Nano、NoMaD/OmniVLAも比較。WAM toolとVLM agentが中心でwam-agent、VLAとの転移はtagで文脈化。UrbanNav seen4,179/unseen4,634はwatermark記述除外後、成功半径3m。定量評価は記録routeベース、outdoor実機は定性例。生成60frame・1,700rolloutの11.37秒はfastest complete run、VLM操作費用は別。予測整合ラベルはQwen判断で独立ground truthではない。正式題名/著者検索で専用実装/重み/ライセンスを未確認、unknown。PDF未取得。

### AR-WAM: A Visual-Conditioned Agent-Ready World Action Model for Robotic Manipulation

- ID: `HYBRID-0142`
- Published: 2026-09-20 · Updated: 2026-10-02
- Authors: Yicheng Jiang; Zesen Gan; Xiaobo Wang; Tianlun He; Chenxu Zhao; Minghui Wu; Xinyue Wang; Jiaxu Wang; Junhao He; Jianan Wang; Qiming Shao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.23578) · [PDF](https://arxiv.org/pdf/2609.23578) · [Code](https://github.com/AR-WAM/AR-WAM) · [Project](https://ar-wam.github.io/)
- Tags: AR-WAM, visual-prompt, agent-policy-interface, latent-foresight
- Model size: 0.5B
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

上位エージェントが対象bounding boxと原子的操作tokenを指定する視覚条件付きWAM。言語encoderを使わず、教師ありの意図出力と視覚・意味の将来潜在表現を行動生成と共同学習する。detect・execute・query interfaceで外部VLM/LLMと接続し、長期記憶と失敗復旧を上位側に担当させる。

**主な貢献**

空間groundingと操作選択を明示的なagent-policy interfaceにし、共有transformer上で意図推論と二段の未来整合を学習する。方策を小型に保ちながら、上位エージェントによる記憶・再試行と接続する。

**確認記録**

- Checked: 2026-10-17 · Review: needs-review
- 直近窓より前の欠落補充。arXiv v2の書誌・履歴、本文III-A～III-EとIVの選択確認。初稿2026-09-20、改訂2026-10-02。公式repoのmodels・dataloader・configs・train.py・train\_rla.pyを確認。GitHub APIのLICENSE全文（1076 bytes、標準MIT、copyright AR-WAM contributors、blob f68537c3d3d8606adea65fa388e12232fa62188f）を確認。継承部分と事前学習assetはupstream条件。AR-WAM方策重みの公開file tree未確認（DINOv3の重みと区別）。公式code HEAD:085d435b366755512ea078ea500a97da8ed2e9ed（GitHub API確認）。限定的選択確認で実行再現なし。 本文: https://arxiv.org/html/2609.23578v2 。本文前にcanonical arXivと正規化/近似題名を既存347件と照合し一致なし、version/DOI aliasも同一性なしを再確認。needs-review: 公式方策checkpointの公開fileと適用licenseを個別再確認。

### Compositional Foundation Models for Hierarchical Planning

- ID: `HYBRID-0110`
- Published: 2023-09-15 · Updated: 2023-09-21
- Authors: Anurag Ajay; Seungwook Han; Yilun Du; Shuang Li; Abhi Gupta; Tommi Jaakkola; Josh Tenenbaum; Leslie Kaelbling; Akash Srivastava; Pulkit Agrawal
- Venue: NeurIPS 2023
- Links: [Paper](https://arxiv.org/abs/2309.08587) · [Code](https://github.com/anuragajay/hip) · [Project](https://hierarchical-planning-foundation-model.github.io/)
- Tags: HiP, foundational, hierarchical-planning, LLM, video-diffusion, inverse-dynamics, iterative-refinement
- Model size: unknown
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

言語モデルのサブゴール、動画拡散モデルの視覚計画、逆動力学の行動を組み合わせるHiP。別々のデータで学習した専門モデル間を反復的な整合性評価でつなぎ、長期の操作計画を作る。

**主な貢献**

言語・映像・行動を単一モデルへ統合せず、下流の実行可能性を上流計画へ返す階層構成を示す。三つのシミュレーション操作環境で未知の物体・色・サブタスクの組合せを評価し、空だったWAM+Agent分類の基礎例を補う。

**確認記録**

- Checked: 2026-10-02 · Review: verified
- 分類の空白hybrid/wam-agentを補うための限定的な基礎論文追加。arXiv v1/v2日付、HTML https://arxiv.org/html/2309.08587v2 の2–3節を確認。NeurIPS公式掲載で会議とDOI 10.52202/075280-0979を確認: https://proceedings.neurips.cc/paper\_files/paper/2023/hash/46a126492ea6fb87410e55a58df2e189-Abstract-Conference.html 。公式project経由のinv\_dyn等の予備実装は存在するがroot LICENSEなし。第三者PVDMの条項を全実装へ推定せずopen\_source=unknown、専用重み未確認。PDF未取得。
