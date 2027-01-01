<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# Agent / replanning

[← agent](README.md) · [CSV master](../papers.csv)

33 records · Published date 降順（同日 ID 降順）

### Physical RSI Gym: An Evaluation Framework for Physical Recursive-Self-Improvement

- ID: `AGENT-0356`
- Published: 2026-12-31
- Authors: Fan Yang; Junsong Wu; Yihui Cai; Chenyang Fu; Ruiyuan Zhang; Xianyang Liu; Ge Yan; Qian Feng; Xinyang Han; Jiankai Sun; Guanchu Wang; Boyi Li; Tianyu Shi; Zhenya Lin; Guang Chen; Weinan Zhang; Xia Hu; Jun Wang; Shangding Gu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50975) · [PDF](https://arxiv.org/pdf/2612.50975)
- Tags: physical-RSI, benchmark, forgetting, transfer
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

7つの物理自己改善手法・3ロボットbenchmarkを統合し、改善量に加え継続性・能力保持・転移を区別する。

**主な貢献**

複数回更新軌跡の66.7%に後退、タスク間で忘却は過適合の2.6倍。正の転移事例83%で適応中に初期優位縮小。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 著者リンク https://github.com/SAIL-Research-Lab/RSI-Gym はREADMEのみ（coming soon）。実装未確認。 独立追試なし。

### RoboLesson: Closing the Learning Loop for Robot-Use Agents via Adaptive Curricula

- ID: `AGENT-0352`
- Published: 2026-12-31
- Authors: Rongkang Chen; Yuchen Kang; Ning Zhang; Yu Qiu; Chenhui Wang; Xiaoyu Yue; Lei Yi; Wenwei Zhang; Yixiao Ge
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50057) · [PDF](https://arxiv.org/pdf/2612.50057)
- Tags: physical-RSI, adaptive-curriculum, simulation, learning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

完全なsim実行で弱点を診断し、環境条件と訂正すべき判断を同時選択する自動学習ループ。

**主な貢献**

2B/27B/35B Qwenの静的curriculum、場面のみ、行動のみの比較と独立held-out再評価を実施。実機の自律継続学習ではない。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### RecoverScope: Physical-State Scoped Skill Recovery for Robot-Use Agents

- ID: `AGENT-0347`
- Published: 2026-12-31
- Authors: Jiaqi Fan; Xuyu Fan; Rui Xu; Qing Wang; Xu Li; Yili Fu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49571) · [PDF](https://arxiv.org/pdf/2612.49571)
- Tags: recovery, matched-counterfactual, physical-state, skill-library
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

失敗時の物理観測状態ごとに救済skillの有効範囲を学び、凍結VLMの実行中に三値検証で選択する。

**主な貢献**

開発3課題の同一失敗checkpointから候補と通常retryを対に比較。未見RoboCasa10課題でオンラインVLM修正比実行時間29.6%、token50.2%削減。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 著者リンクの https://github.com/Jq-F/RecoverScope はREADME・videosのみ、code coming soon。実装・重み未確認。 独立追試なし。

### RoboMurphy: Benchmarking Closed-Loop Recovery of Robot-Use Agents under Chained Physical Traps

- ID: `AGENT-0337`
- Published: 2026-12-30
- Authors: Zhiquan Wu; Kaining Ying; Guanglu Wan; Jie Hu; Henghui Ding
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47970) · [PDF](https://arxiv.org/pdf/2612.47970) · [Code](https://github.com/FudanCVL/RoboMurphy) · [Project](https://FudanCVL.github.io/robotics/robomurphy/)
- Tags: RoboMurphy, physical-traps, paired-benchmark, recovery
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

通常環境と同じ場面に重量・ロック・電源等の隠れた物理条件を加え、検出、原因の推定、回復を区別する双腕操作ベンチマーク。

**主な貢献**

Isaac Sim101タスク202場面、5モデル886試行。全タスク対象4モデル平均、単一障害64.4%から4障害27.0%。正常場面との差や過剰な警戒も測定。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。公式プロジェクトの到達確認。公式repo 8bb8872c74c2：robomurphy/・agents/の実装確認。外部モデル・Isaac Sim資産は別。 実装Apache-2.0 https://github.com/FudanCVL/RoboMurphy/blob/8bb8872c74c2a7615028430d66b5d0572cbfa3b8/LICENSE 。 HTML表の全101タスク対象4モデルと36タスクの第5モデル、参照controllerを区別。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### RASP: Recovery-Aware Scheduling and Planning for Mobile Manipulation under Task Insertion

- ID: `AGENT-0336`
- Published: 2026-12-30
- Authors: Hao Yang; Zhixuan Zhao; Weiming Tang; Xiaoshi Li; Yunxiao Shan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47916) · [PDF](https://arxiv.org/pdf/2612.47916)
- Tags: RASP, task-insertion, scheduling, recovery
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

新規要求が途中で入る移動操作を部分順序計画で扱い、把持状態や位置・時間を考慮して中断と復帰を選択する。

**主な貢献**

AI2-THOR 233挿入エピソードでQwen3.7 92.27%、DeepSeek V4.1 94.85%の共同成功。順次実行/即時切替との待ち時間・残り時間比較、実機3室は実現可能性評価。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### DuoRUA: Full-Duplex Human-Robot Interaction While Acting

- ID: `AGENT-0330`
- Published: 2026-12-29 · Updated: 2026-12-31
- Authors: Yicheng Shi; Zhe Wu; Shiyuan Dong; Jianrong Cai; Yirui Sun; Xintao Chao; Peibo Sun; Yunkai Gao; Fang Chen; Yan Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46803) · [PDF](https://arxiv.org/pdf/2612.46803) · [Project](https://wire-byte.github.io/DuoRUA/)
- Tags: DuoRUA, full-duplex, human-feedback, interruptibility
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

次工程を事前発話し、動作・発話・聴取を並行して共通agendaを更新する。把持・解放後は既済工程として扱い、指示対象の工程だけを修正する。

**主な貢献**

v2要旨・図4等：模擬人間とのLIBERO/RoboTwin評価で誤った初手の期限内成功67.8→85.8%、進行中の指示変更37.5→86.0%。実機例追加は定量sim成績と区別。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。 2027-01-01: arXiv v2の書誌・要旨・改訂日2026-12-31を確認。 v2 HTML図・要旨及び公式project確認。旧v1の数値はv2と混在させず更新。実機例追加の改訂コメント。

### REGAIN: Understanding Failure Handling in Robot Foundation Models

- ID: `AGENT-0322`
- Published: 2026-12-27
- Authors: Jiajun Liu; Yifan Chen; Mingkang Zhang; Yangming Xiong; Heyang Li; Chenyu Zhang; Haozhe Lou; Weili Fu; Chuxi Xu; Liu Cao; Ruoqu Chen; Sicheng He; Jinyi Bai; Caiyun Liu; Yiming Li; Mengdi Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.43849) · [PDF](https://arxiv.org/pdf/2612.43849) · [Project](https://regain-robotics.github.io/)
- Tags: failure-detection, recovery, paired-trials, benchmark
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同一状態からの失敗継続と修正動作を組にしたデータを構築し、オンライン失敗検出・局所回復・タスク全体の救済を分けて調べる。

**主な貢献**

9方策38操作タスクの12,368記録。最良回復エージェントでも750失敗中33.1%を修復。切替が成功軌跡を損なう例を対照試行で確認し、検出性能と全体成功を区別。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 HTML https://arxiv.org/html/2612.43849v1 本文評価の表III・IVのcaptionで介入条件とpaired ON/OFFの分母を確認。 公式project到達確認。 未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### maPO-Exec: An Execution Ontology for Efficient Multi-Agent Plan Execution and Fault Diagnosis

- ID: `AGENT-0296`
- Published: 2026-12-22
- Authors: Bharath Muppasani; Biplav Srivastava; Vignesh Narayanan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38064) · [PDF](https://arxiv.org/pdf/2612.38064)
- Tags: maPO-Exec, execution-graph, multi-robot, fault-diagnosis
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

複数ロボットの計画と実行の不一致を知識グラフ化し、観測事実・規則による導出・モデル推定を区別して記録する。

**主な貢献**

障害物ケース40件の局所修復で追加遅延の68%を削減、注入故障60件中56件で対象ロボットと種類を特定したと報告。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### StreamingRUA: Physical Choices Are All You Need for Streaming Robot-Use Agents

- ID: `AGENT-0293`
- Published: 2026-12-22 · Updated: 2026-12-25
- Authors: Ruotong Wang
- Venue: AAAI 2027 Workshop MultiRobust（arXiv記載）
- Links: [Paper](https://arxiv.org/abs/2612.37232) · [PDF](https://arxiv.org/pdf/2612.37232) · [Code](https://github.com/mikamikasuki/StreamingRUA)
- Tags: StreamingRUA, reachable-choice, real-time, full-duplex
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

モデルの推論途中で動くことによって後から指示を変更できる範囲が狭まる問題を、到達可能性と余裕に基づき分析する。

**主な貢献**

シミュレーション7腕で理論境界の両側の成功差を検証し、Pandaの5制御器で余裕符号による結果分類98.9%を報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 README・Apache-2.0 LICENSE確認。元データと図は別CC BY 4.0。実機への同等性は未検証。 2026-12-29再確認: v2改訂履歴、AAAI 2027 MultiRobust採択記載、公開コードと利用条件を再確認。 公式Git公開ツリーのsrc/とMITNC-1.1の実装ライセンス（https://github.com/mikamikasuki/StreamingRUA/blob/HEAD/LICENSE）確認。第三者資産は別条件。 旧Apache-2.0記録を現行MITNC-1.1（OSI非承認との記載、利用制限あり）へ訂正。データ・図はCC BY 4.0。

### ForceDuplex: Full-Duplex Force-Aware Robot Agents that Listen, Feel and Revise While Acting

- ID: `AGENT-0291`
- Published: 2026-12-22
- Authors: Wangyu Sun; Shuai Li; Yuhua Zheng; Naimeng Cang; Suoquan Wu; Yihong Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36391) · [PDF](https://arxiv.org/pdf/2612.36391)
- Tags: ForceDuplex, full-duplex, force-feedback, revocable-command
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動作中にも自然言語と接触情報を受け付け、期限・版管理・取消可能な命令で高速制御器に指示する。

**主な貢献**

432対MuJoCo課題で完了90.0%対半二重38.9%、シミュレーションで取消中央値4ms。UR5実機は監督下の未知物体pick/place実演であり全ベンチマークの実機再現ではない。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning

- ID: `AGENT-0283`
- Published: 2026-12-18
- Authors: Rui Li; Zexin He; Chengkai Jin; Zhi Hou; Xingang Pan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.31345) · [PDF](https://arxiv.org/pdf/2612.31345) · [Project](https://auro-rua.github.io/)
- Tags: robot-use-agent, harness, reflective-fine-tuning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

操作エージェントの失敗履歴を調べ、原因となったターンから再探索した回復の軌跡を学習する。

**主な貢献**

監査エージェントの振り返りと、代替の知覚・操作ツールを活用。80.9%はLIBERO-PROの成績で、未見AgileX実機の検証とは別。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式プロジェクト確認。題名のOpen-Source表現だけで公開実装・重み・ライセンスの状態を判断しない。 公式コード・専用重み・実装ライセンスの公開は未確認。

### Phase-Frame-Object: Pre-Execution Screening for One-Shot Imitation Learning in Robotic Manipulation

- ID: `AGENT-0274`
- Published: 2026-12-17
- Authors: Xiaoshuai Chen; Wei Chen; Dongmyoung Lee; Rui Zong; Jingqi Jiang; Nicolas Rojas; Petar Kormushev
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29549) · [PDF](https://arxiv.org/pdf/2612.29549)
- Tags: imitation, pre-execution-verification, contact-phase, object-binding
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

単一実演を別の配置へ移す前に、接触工程の切り分け、座標変換、対象物の対応を別々に検査する。

**主な貢献**

三つの受理余裕を統合し、拒否時はどの処理を再試行するか決める。7実機タスク451試行を使用。4.5%は受理した試行の失敗率で、全試行の失敗率ではない。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 v1 §III–IV、§VII、Tables VII–VIII確認。82.3%のカバー率・4.0%の受理内リスクは再対応付け後（5分割平均）。 公式コード・専用重み・実装ライセンスの公開は未確認。

### HERON-WorldRUA-Preview: Agentic Robots That Understand Their World Instead of Memorizing Tasks

- ID: `AGENT-0273`
- Published: 2026-12-17
- Authors: Baorui Ma; Qihao Sun; Jiahui Yang; Zhiqiang Wang; Zheyuan Jiang; Chen Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29099) · [PDF](https://arxiv.org/pdf/2612.29099)
- Tags: WorldRUA, geometry-state, pre-execution-validation, grasp-feedback, calibrated-RGB
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLMの計画器と、機体形状・シーン・把持物を明示状態として扱う実行層を分離。動かす前に候補軌道を検査し、手首画像の指開度と接触反応で実行中の状態を更新する。

**主な貢献**

RoboDojoでヒントなし71.74%、ヒントあり74.44%、別機体のRoboVoLo 126タスクで89.7%を報告。試行前の幾何検査と、指令値の反映ではない開度観測を組み合わせた。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1の書誌・初稿日および本文Tables 1–3を確認。シミュレーション評価。論文参照のQ0-Previewは比較用先行アダプタ、参照PR \#189はHWM-0-Previewで別実装。WorldRUA自体は公開予定の記載のみで、コード・重み・実装ライセンス未確認。

### StreamRUA: Full-Duplex Streaming Robot-Use Agents

- ID: `AGENT-0262`
- Published: 2026-12-16 · Updated: 2026-12-21
- Authors: Lin Yao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26902) · [PDF](https://arxiv.org/pdf/2612.26902) · [Code](https://github.com/synsis/StreamRUA)
- Tags: streaming-agent, asynchronous-execution, commit-validation, override, simulation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

VLMが操作コードを行単位で生成し、ロボット側が生成と並行して実行する。実行待ちの行を新しい観測で確認し、位置の小さなずれを補正、大きな変化や指示割り込みでは再計画する。

**主な貢献**

生成済みの指令を実行直前に再検証する仕組み。20 Hz実時間進行シミュレーションの割り込み比較では応答が8.09秒から0.41秒。290.9 msの初動は初期スキャン後・推論モードなしの条件。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv v1の初稿日・書誌・本文を確認（https://arxiv.org/html/2612.26902v1）。著者のシミュレーション評価であり実機遅延ではない。本文の公式GitHubの実装とMITライセンス https://github.com/synsis/StreamRUA/blob/main/LICENSE を確認。依存基盤モデルに対するライセンス・重みと区別し、本手法固有の重みはunknown。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 要旨では従来の主要手法・評価を確認。改訂箇所の全差分は未確認。

### Fast Monitor, Slow Agent: Learning Phase-Aware Monitors for Robot Code Policies via Dynamically Stratified GRPO

- ID: `AGENT-0260`
- Published: 2026-12-16
- Authors: Chen Chen; Jiawei An; Jun Ma; Jinming Ma; Haiyi Liu; Shiyi Chen; Haiyan Mao; Chun Zhang; Minglei Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26338) · [PDF](https://arxiv.org/pdf/2612.26338)
- Tags: code-as-policies, phase-aware-monitoring, GRPO, recovery, simulation
- Model size: 9B（主なオフライン監視器）／27B（閉ループ事例）
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

コード型ロボット方策を常時上位モデルで検査せず、異常の疑いがあるときだけ停止して再検討する監視器を学習する。20回のシミュレーションから切り出した607動画窓のオフライン評価で、9Bモデルの介入再現率は19.82%から96.40%に上がり、偽陽性率は3.77%から0.26%に低下。

**主な貢献**

工程ごとの監視条件を与え、学習中の判定・形式エラーを再評価して訓練窓の抽出を変えるGRPO。別の27B監視器ではASPIRE内で誤配置を指摘し、初期化せずコードを書き換える事例を示す。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿日・書誌・本文を確認（https://arxiv.org/html/2612.26338v1）。本文の動画窓採点と閉ループ事例を確認。9Bのオフライン結果は実機・閉ループの成功率ではない。著者実装・学習済み監視器の重み・実装ライセンス未確認。

### Agentic Progress Estimation for Robotic Tasks

- ID: `AGENT-0230`
- Published: 2026-12-08
- Authors: Minha Lee; Jonghoon Lee; Byungwoo Jeon; Seong Hyeon Park; Jinwoo Shin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.13848) · [PDF](https://arxiv.org/pdf/2612.13848)
- Tags: APE, progress-estimation, physical-effects, failure-recovery
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

把持器の動き、物体状態、接触をVLMベースの別々の担当に観測させ、実行の進み具合と失敗を推定する。

**主な貢献**

進捗を単一スコアで終わらせず、失敗時点・種類・再開点として記録し、予測した物理的効果と観測のずれを復旧判断につなげる。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–4確認。RoboCasa365の診断・復旧評価と実機のデータ選別実験は別。接触推定は独立センサーによる直接測定とは限らない。

### Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement

- ID: `AGENT-0216`
- Published: 2026-12-03
- Authors: He, Sida; Xie, Lingxi; Cao, Yunning; Chen, Pengfei; Duan, Kaiwen; Ge, Jiannan; Huo, Xinyue; Shao, Jiacheng; Tian, Qi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05648) · [PDF](https://arxiv.org/pdf/2612.05648) · [Code](https://github.com/hesd10/trajectory-diagnosis)
- Tags: trajectory-diagnosis, causal-evidence, RoboCasa365, harness-evaluation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

タスク失敗の時系列を観測と実行ログから整理し、物理事象・計画判断・原因候補を区別する。RoboCasa365の44タスク・193失敗軌跡を同一入力で比較した。

**主な貢献**

記述、整理、仮説評価、元証拠への再照合の4段階で、根拠不十分な断定と観測の抜けを別々に減らす。AIによる匿名化レビューの診断成績であり、方策改善率ではない。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。前回12月4日発表分からの繰越。著者の公開リポジトリを確認。 公開コードは診断成果のオフライン検証も含む。大容量の元証拠の取得とライブ再現は未確認。専用重みは未確認。 コードライセンス: Apache-2.0 https://github.com/hesd10/trajectory-diagnosis/blob/main/LICENSE。

### Context-Aware Failure Recovery for Long-Horizon Agentic Robot Task Execution

- ID: `AGENT-0215`
- Published: 2026-12-03
- Authors: Kang, Gyuree; Shim, David Hyunchul
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06597) · [PDF](https://arxiv.org/pdf/2612.06597)
- Tags: failure-recovery, symbolic-validation, parameter-ranking, mobile-manipulator
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLMで生成した計画の違反と、実機の実行失敗を共通形式で表し、修復・再計画・終了を選ぶ。複数階の配送を含む移動マニピュレータのタスクで検証した。

**主な貢献**

回復戦略、補正動作、現在の候補集合に対する引数の順位付けを分ける。固定の引数語彙や自由文生成ではなく、環境の観測でパラメータを具体化する。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。100件の回復判断精度と実機タスク検証は異なる評価。公開実装・専用重み・実装ライセンスは未確認。

### ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors

- ID: `AGENT-0207`
- Published: 2026-12-03
- Authors: Wontaek Kim; Daesol Cho; Jeongeun Park; Minjung Kim; Chan Lee; Jennifer G. Kim; Sehoon Ha
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05833) · [PDF](https://arxiv.org/pdf/2612.05833) · [Project](https://dnjsxor999.github.io/Agentic-Motion-Adaptation/)
- Tags: ADLIB, event-triggered-replanning, loco-manipulation, motion-library
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

言語エージェントがライブラリから動作を選び、高速の非生成型視覚言語モデルが対象や場面の変化に合わせて動作を編集する。

**主な貢献**

編集だけでは目標を満たせない場合だけ言語側に再計画を要求する。15のシミュレーション課題で評価し、実機は複数動作の事例を提示。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。 公開実装・重み・実装ライセンスは未確認。

### SCAR: Stage-Contracted Adaptation and Refinement of Executable Code Policies for Robot Manipulation

- ID: `AGENT-0201`
- Published: 2026-12-01
- Authors: Rao, Zhifeng; Guo, Xiaoyu; Ren, Bo; Tian, Zhen; Wang, Min; Zheng, Mingkai
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.01225) · [PDF](https://arxiv.org/pdf/2612.01225)
- Tags: stage-contracts, code-policy, verification, skill-reuse
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

多段階操作で持ち物・グリッパの空き・シーン安定性などを次工程前に再確認する。完了済み工程を台帳で保持し、詰まった部分のみ再計画する。

**主な貢献**

型付きの完了証跡と最新状態の検査を組み合わせ、局所的なスキル完了を次工程の準備完了と区別する。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures?

- ID: `AGENT-0198`
- Published: 2026-11-26
- Authors: Yuxiang Xie; Chenyu Zhang; Ho-Jui Fang; Enqiao Lu; Yu-Chiao Huang; Xuanting Ding; Jiaxin Fang; Junqi Jing; Pingyue Sheng; Weikang Wan; Yuxiang Gao; Mengdi Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.36670) · [PDF](https://arxiv.org/pdf/2611.36670) · [Project](https://peter-cuhk.github.io/LEAF/)
- Tags: LEAF, failure-diagnosis, memory-free-retry, agent-harness
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

隠れた失敗要因を含む40の操作タスクで、ツールを用いるAgentの診断と回復を評価する。試行内の修正と試行間の回復を区別する。

**主な貢献**

記憶なしの再試行と原因を明示した対照を使い、成功率の改善を再サンプリング効果と原因診断に切り分ける。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 論文はコード公開を記載するが、確認時の公式プロジェクトのコードボタンは公開予定。著者のリプレイデータは公開ファイルを確認: https://huggingface.co/datasets/COCOMatrix/LEAF-Bench/tree/main 。方策重みとは別。

### ReWeave: Emergent Physical Task Topologies for Embodied Harness Optimization and Cross-Task Meta-Distillation

- ID: `AGENT-0185`
- Published: 2026-11-23
- Authors: Yicheng Xu; Wencan Jiang; Zihao Zhu; Keru Zhou; Chang Zhou; Li Liu; Maoqing Yao; Yong Liu; Jiangning Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.31053) · [PDF](https://arxiv.org/pdf/2611.31053) · [Code](https://github.com/xuyicheng-zju/ReWeave) · [Project](https://xuyicheng-zju.github.io/ReWeave/)
- Tags: ReWeave, embodied-harness, task-topology, meta-distillation, LIBERO-PRO
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

実行方策と認識モデルは固定したまま、ロボットの試行からタスク構造と指示・手順・制御ループを改善する。

**主な貢献**

更新されたタスク構造で過去試行を再評価して探索先を選び、タスク別ハーネスから共通の改善則を抽出する。未見LIBERO-PRO 8タスクで直接蒸留41.3%に対し共有ハーネス51.3%。

**確認記録**

- Checked: 2026-11-25 · Review: verified
- arXiv書誌・要旨、著者プロジェクト、CPUデモとGPU評価手順を持つ公式リポジトリを確認。実装Apache-2.0: https://github.com/xuyicheng-zju/ReWeave/blob/main/LICENSE 。依存するπ0.5とSAM3は別であり、この手法の公開重みは未確認。

### Know When to Escalate: Critic-Guided Adaptive Execution for Cloud-Local Embodied Agents

- ID: `AGENT-0173`
- Published: 2026-10-22
- Authors: Wei Zhang; Lirong Xiang; Charles Fleming
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.30587) · [PDF](https://arxiv.org/pdf/2610.30587)
- Tags: cloud-local-collaboration, adaptive-execution, critic, handoff-memory, latency
- Model size: Qwen3.6-35B-A3B (local executor and critic); cloud size undisclosed
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

局所実行器の信頼性をcriticが監視し、必要なときだけ強いクラウドモデルへ制御を移すCAREを提案する。復旧までは制御移譲を維持し、直近の観測・行動・結果と確認済みのタスク進捗を共有メモリで引き継ぐことで、毎ステップの独立ルーティングと区別する。

**主な貢献**

Habitat 120件、EmbodiedBench 80件、VLABench 80件で、最良の比較協調方式に対し成功率+6.3〜18.3ポイント、Cloud-onlyに対し行動間の中央値遅延28.8〜82.6%減を報告。Cloud-onlyの成功率は2ベンチで上回るがEmbodiedBenchでは5ポイント下回る。評価は低レベル制御より上の意思決定層で、実機・ネットワーク変動・ハードウェア障害への効果は未検証。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- arXiv v1=2026-10-22。https://arxiv.org/html/2610.30587v1 のIII、IV-A/Table I、Vを選択確認。クラウドはClaude Sonnet 4.6、局所とcriticは同一のzero-shot Qwen checkpointで、比較手法にも同じ記憶を提供。CRRは投機的クラウド呼出しを含みcritic呼出しを除く。論文内・arXivに公式実装/独自重みの提供先を確認できず、code/weights/licenseはunknown。論文のCC BY-SA 4.0をコードのライセンスとは扱わない。PDF hrefのみ確認、PDF未取得。 局所QwenもH200 serverで動作し、onboard端末の実測遅延とはしない。

### TARSphere: A Robot-Oriented Full-Stack Framework for Long-Horizon Embodied Agents in Evolving Physical and Social Environments

- ID: `AGENT-0170`
- Published: 2026-10-21
- Authors: Yicheng Xu; Zhikai Xu; Ziyuan Chen; Yuhang Dong; Tao Zhang; Zhucun Xue; Yong Liu; Jiangning Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.30043) · [PDF](https://arxiv.org/pdf/2610.30043) · [Code](https://github.com/xuyicheng-zju/TARSphere) · [Project](https://xuyicheng-zju.github.io/TARSphere/)
- Tags: TARSphere, simulation-benchmark, hierarchical-memory, executable-skills, human-robot-interaction, task-update, physical-safety
- Model size: 8 frozen MLLM backends; total system unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

物理シミュレータ内のG1と人型NPCを結び、実行完了や会話の到達によってタスク状態を更新する基盤。凍結MLLMは階層記憶と実行可能skillを使い、観測・動作誤差・人の情報・要件変更を受けて再計画する。

**主な貢献**

30室内scene・360 episodeのbenchmarkで8モデルを同じharnessと100判断上限で比較。最良モデルでもnavigation/delivery成功率40.6%/47.8%で、衝突発生率84%/98%を報告し、完了と物理安全を別に評価する必要性を示す。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- 2026-10-09〜22の選択増分調査。本文前にcanonical arXiv/DOI aliasと正規化・近似題名を既存376件へ照合し一致なし。全著者・v1初稿2026-10-21・改訂なしをarXiv absで確認。読解範囲: https://arxiv.org/html/2610.30043v1 §3、§4.1–4.3、§5を構造的に選読。評価は単一G1機体と2室内service task familyのsimulationのみ。Base＋5条件の対比較で、モデル重みは固定。進捗は部分点、成功は要件充足と転倒/物体喪失を反映し、一般的な接触だけでは成功を取消さない。実機transferとVLA backendは今後の計画で、現状をhybridとしない。公式repoのharness実装とLICENSE全文（Apache-2.0）を確認: https://github.com/xuyicheng-zju/TARSphere/blob/43e0f801bce9e38bef7858fef40f48014c2f5128/LICENSE 。確認commit 43e0f801bce9e38bef7858fef40f48014c2f5128。公開repoはtask examplesを提供し、論文全360episodeの一式公開とは主張しない。assets/READMEは外部モデル・scene・robot・animationを別配布とし各条件を保持するため、本研究固有の重み状態はunknown。実行・数値再現なし。 PDF URLはabsの実リンクをHEADでHTTP 200/application/pdf確認（本文bytes未取得）。

### GPT-6 Astra Is a Native Visuo-Tactile Policy for Contact-Rich Manipulation

- ID: `AGENT-0165`
- Published: 2026-10-19
- Authors: Chen Yang; Linzhe Shi; Hang Zhang; Mu Xu; Jiansheng Fan; Chen Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.26846) · [Code](https://github.com/ccyydd/TacTalent) · [Project](https://tactalent.github.io/)
- Tags: TacTalent, visuo-tactile, in-context-learning, closed-loop-control, contact-rich-manipulation, simulation-evaluation
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

汎用マルチモーダルモデルへ視覚式触覚センサーのRGB画像を直接与え、少数デモと対話履歴から接触操作を閉ループ制御できるか検証する。接触推定・試行的な探索・補正行動を分析し、視覚だけでも解ける手掛かりと残る制御上の弱点を区別する。

**主な貢献**

UniVTAC/OpenViTac計19タスクのsceneを10%層化抽出し、入力設定ごと210 scene seedで評価。視触覚の平均成功率93.8%/81.8%を報告するが、比較先は既報baselineであり同一試行の再実行比較ではない。

**確認記録**

- Checked: 2026-10-20 · Review: verified
- arXiv v1初稿は2026-10-19。公式projectのreport表示Oct17とHTML本文のDate Oct20は異なるため、改訂日としては採用しない。読解深度structured skim、確認範囲: HTML方法§3、評価§4–5、制約§6–8、公式repositoryを構造的に確認。全実験はsimulation、多くは各設定10試行/task、Grasp Chipに判定調整あり。adapter/eval実装Apache-2.0: https://github.com/ccyydd/TacTalent/blob/main/LICENSE （公式GitHubで内容確認）。基盤モデルの重み公開・規模は未確認、コード公開と区別。PDFは公式リンクを確認したがarXiv取得失敗、project PDFはサイズ超過で取得できずpdf\_urlは空欄。

### I2O2I-Nav: A Benchmark with a Modular Agent for Long-Horizon Indoor-to-Outdoor-to-Indoor Navigation

- ID: `AGENT-0159`
- Published: 2026-10-13
- Authors: Zhengjie Shu; Wanyu Li; Di Xiao; Lingxin Jiang; Lai Jiang; Kaidi Hu; Xincheng Tang; Wenkang Hu; Haoran Wang; Jinchuan Zhang; Chang Chen; Wei Li; Jia Pan; Ruigang Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.18307) · [PDF](https://arxiv.org/pdf/2610.18307) · [Project](https://i2o2i-nav.github.io/)
- Tags: navigation, benchmark, indoor-outdoor, policy-orchestration, long-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

屋内から屋外を経て別の屋内へ移る4段階の連続ナビゲーションを測るベンチマーク。MODULAR-Agentは既存の固定ナビゲーション方策を切り替え、段階終了の検証、引き継ぎ、限定的な再計画を行う。

**主な貢献**

20の複合シーンと1,374エピソードで、段階ごとの実到達位置を保った連続評価と失敗箇所を測る条件付き指標を導入。固定方策の単純連結と比べ全行程成功率は1.15%から4.02%へ改善するが、完遂率は低い。

**確認記録**

- Checked: 2026-10-15 · Review: needs-review
- arXiv v1・方法/結果: https://arxiv.org/abs/2610.18307 ; https://arxiv.org/html/2610.18307v1 。公式project: https://i2o2i-nav.github.io/ 。公式repo https://github.com/i2o2i-nav/i2o2i\_nav のREADMEは現状paper/project docsのみで、benchmark評価コード・MODULAR-Agentコード・場面資産は後日公開予定と明記。故にcode\_url空欄、重み/ライセンスunknown。シミュレーション評価を実環境の完遂実証と混同しない。後日実装とデータ公開を再確認。

### AutoAgent0: An Agentic Runtime for Safe Closed-Loop Driving

- ID: `AGENT-0157`
- Published: 2026-10-13
- Authors: Jiageng Liu; Seth Z. Zhao; Zewei Zhou; Alejandro Huerta; Aidan Bayer-Calvert; Yuxin Bao; Haotian Lin; Robert Spataru; Zijun Cui; Yining Hong; Bolei Zhou; Jiaqi Ma
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.18866) · [PDF](https://arxiv.org/pdf/2610.18866) · [Code](https://github.com/jiagengliu02/AutoAgent0) · [Project](https://jiagengliu02.github.io/AutoAgent0/)
- Tags: autonomous-driving, runtime-monitoring, trajectory-verification, recovery, VLM
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

既存の運転軌道生成器を固定したまま、その周囲にシーン再評価、規則に基づく軌道検証、失敗時の回復計画を置く実行時ハーネス。候補軌道を検証し、採用できなければVLM支援で代替操作を探索する。

**主な貢献**

独立した知覚スキルで検証用文脈を補い、名目軌道と回復軌道を共通の規則で検査する実行時オーケストレーション。Fail2DriveとNavSafe-infinityのシミュレーション評価で複数の既存運転器の閉ループ成績改善を報告。形式的な安全保証や実車実証ではない。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- arXiv v1・方法/結果: https://arxiv.org/abs/2610.18866 ; https://arxiv.org/html/2610.18866v1 。公式project: https://jiagengliu02.github.io/AutoAgent0/ 。公式repoでagenticdriving等の実装を確認: https://github.com/jiagengliu02/AutoAgent0 。repoルートにLICENSEを確認できず実装ライセンスはunspecified、open\_source=unknown。checkpointsディレクトリはあるが配布重みの実体/利用条件を確認できずweights=unknown。実験はシミュレーションのみ。後日ライセンスとチェックポイント実体を確認。

### VeriFine: Scaling Verification for Self-Improvement in Embodied Reasoning

- ID: `AGENT-0145`
- Published: 2026-10-06
- Authors: Zewei Zhou; Rachel Luo; Yulong Cao; Chaowei Xiao; Chensheng Peng; Boyi Li; Thomas Tian; Zheng Lian; Yan Wang; Jiaqi Ma; Boris Ivanovic; Marco Pavone; Wenhao Ding
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.08761) · [Project](https://veri-fine.github.io/)
- Tags: agent-harness, co-evolving-judge, adaptive-curriculum, human-calibration, robot-navigation
- Model size: Qwen3-VL 2B navigation policy and student judge
- Open-source: unknown
- Code / weights / license: unknown / unavailable / unknown

**概要（日本語）**

自己改善で変わる失敗パターンに合わせ、方策・訓練カリキュラム・評価judgeを共進化させるagent harness。失敗に基づく方策改善と、検証能力の頭打ちで人の助言を使うjudge改善を交互に実施する。

**主な貢献**

参照解答を要しないrubric judgeを、データ選択・方策学習・人による校正の共通interfaceにした。運転reasoningとロボットnavigationで、judge更新後に方策改善が再開することを比較評価。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- arXiv履歴v1=2026-10-06、改訂なし。HTML §§3,4.1,4.4,Appendix A.5を選択読解: https://arxiv.org/html/2610.08761v1 。主評価は社内2million運転clip、navigationはVLNVerseでSFT、reasoning score68.09→77.59を報告（task successとは別）。方策は各round同じbaseから固定訓練budgetで学習し、改善状態はjudge/curriculum側で累積。固定policy評価集合、人の検証済みreasoning、人のcoactive校正への依存が残る。公式projectがModel Coming soonと明示するためweights\_status=unavailable（確認時点）、codeリンク/実装licenseは確認できずunknown。公開後に実装・LICENSE・model cardを再確認。PDFは取得していない。

### CIRRA: Dual-Level Continual Instruction Reconciliation with Ongoing Execution for Embodied Robot Agents in Interactive Household Tasks

- ID: `AGENT-0133`
- Published: 2026-10-05
- Authors: Ci Zhang; Enfu Nan; Arman Akbari; Lin Zhao; Li Wang; Chen Wang; Weiwei Chen; Yanzhi Wang; Geng Yuan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.08862)
- Tags: CIRRA, continual-instruction-reconciliation, execution-aligned-planning, interruptibility, CHIRP, humanoid, real-robot
- Model size: Qwen3-8B compiler/judge; 4B and 32B ablations
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

進行中の家事へ新しい依頼が来た時、元のsubtask順序を維持したまま曖昧な指示をskill・場所へgroundingする。場所が一致する区間だけへ新subtaskを挿入し、LLMが依存関係と衝突を判定して融合・待機・中断・確認を選ぶ。

**主な貢献**

rule制約で既存の実行backboneと安全な中断境界を守り、LLMの自由な全体再計画を局所的なinstruction reconciliationへ限定。CHIRP benchmarkで言語compilerの誤りとschedule統合を分離。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿2026-10-05、primary arXivはv1のみ。本文§3–5を選択読解: https://arxiv.org/html/2610.08862v1 。CHIRP text120episodeで8B DA74.2%; oracle仕様で100%。実機G1は2table/8 ImageWAM-fine-tuned skills、5combination×25trialでDA95.6%、中断compliance100%; grasp失敗trialは除外。改善は高level指示統合が主貢献なのでAgent/replanning、低level既存ImageWAM使用をHybrid化の根拠にしない。限定環境とcompiler/judge誤りが限界。公式著者homepage https://brankozz.github.io/ のGitHub/HF欄はplaceholderで実装・重みURLの証拠にならず、code/license/weightsはunknown。PDF未取得。

### CAPEX: Efficiently Distilling Foundation Model Behavior into Deployable Robot Policies through Experience-Adaptive Reasoning

- ID: `AGENT-0126`
- Published: 2026-09-26
- Authors: Shivam Aarya; Zhang Xi-Jia; Chengyue Huang; Junhyun Kim; Huishu Xue; Hrishit Leen; Roman Yakunin; Animesh Garg; Zsolt Kira
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.33007) · [Project](https://capex-paper.github.io/)
- Tags: CAPEX, autonomous-demonstrator, confidence-calibration, bounded-memory, waypoint-planning, supporting-data-generation
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLMが複数waypointと到達確率を提案し、過去の実行結果で確率を較正して信頼できる先頭部分だけを実行する。少数の成功例と段階別の信頼度を次の収集に渡し、成功軌跡をDiffusion Policy/ACTの教師データにする。

**主な貢献**

RoboCasa18課題360開始状態で収集成功12.5→53.6%、成功demo当たりの論文時点API費用を80%削減。実機YAMは40/42成功。学生方策は人demoに近づくが、20k学習stepの平均は人demo未満で、事前学習DPの差も残る。

**確認記録**

- Checked: 2026-10-06 · Review: needs-review
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。本文前のcanonical arXiv/DOI・正規化/類似タイトル照合一致なし。初稿 https://arxiv.org/abs/2609.33007 : v1 2026-09-26 23:05:46 UTC、改訂なし。HTML https://arxiv.org/html/2609.33007v1 の§3/4/5を選読。較正は同じ課題の過去waypoint成否、少なくとも1waypointを実行する。後続学生はDP/ACTでVLA/世界モデルの推論時融合ではなくagent/replanningに分類。収集性能は基盤モデル依存、Qwen+CAPEXは5/350。記憶の改善は成功例取得後に集中し、失敗履歴のみでは改善しない。学生simulationは選択6課題、3seed各50rollout、実機Frankaは3課題各方策10trialで絶対成功は低い。実機resetと成功判定は人手、完全無人収集の証拠ではない。費用は2026-09-22のlist-price評価。公式projectリンクはwebで2度取得失敗し到達性未確認のためneeds-review。著者/題名code検索でも公式実装・重み・実装license未確認unknown。PDF未取得。

### RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement

- ID: `AGENT-0119`
- Published: 2026-09-23
- Authors: Kailin Wang; Haoxiang Jie; Yaoyuan Yan; Zhiyou Heng; Zhaosong Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.27612)
- Tags: evidence-gated-runtime, role-isolated-context, versioned-memory, bounded-recovery, configuration-revision, supporting-system
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

計画提案、skill実行、独立検証、制限付き復旧を分け、証拠と版に結びつく状態更新だけを進捗として受理するロボットAgent runtime。履歴から構成変更候補を作り、固定回帰検査と版管理で採用する手順を定義する。

**主な貢献**

倉庫巡回・画像観察・報告・帰還の実機記録と、出発/経路進捗/帰還が必要な周回例で完了判定を具体化。RSIは構成改訂プロトコルで、統制比較の改善量や再帰的能力向上、オンライン重み更新の実証ではない。

**確認記録**

- Checked: 2026-10-03 · Review: verified
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2609.27612v1 の1節、6.2節の実機例、6.5–6.8節、7–8節を確認。HROSは先行runtimeで本稿のharness契約の基盤。6.8はfault injection・ablation・RSI評価手順を規定するが、その比較結果は記載されていない。VLA/world model/TAMPを接続できる契約と実機navigation/inspection実証を区別する。専用code・weight・実装licenseは本文リンク/題名検索で未確認。PDF未取得。

### SayPlan: Grounding Large Language Models using 3D Scene Graphs for Scalable Robot Task Planning

- ID: `AGENT-0112`
- Published: 2023-07-12 · Updated: 2023-09-27
- Authors: Krishan Rana; Jesse Haviland; Sourav Garg; Jad Abou-Chakra; Ian Reid; Niko Suenderhauf
- Venue: CoRL 2023
- Links: [Paper](https://arxiv.org/abs/2307.06135) · [PDF](https://arxiv.org/pdf/2307.06135) · [Project](https://sayplan.github.io/)
- Tags: SayPlan, 3D-scene-graph, semantic-search, classical-path-planning, simulator-feedback
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

大規模な階層3D scene graphを意味検索で絞り、LLMが長期ロボットタスクを計画する。古典的経路計画でLLMの負担を減らし、scene graph simulatorのfeedbackから不可能な動作を修正して反復再計画する。

**主な貢献**

階層scene graphの検索・古典計画・実行可能性feedbackを組み合わせ、複数階・部屋の環境へLLM計画を拡張。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。arXivコメントと公式projectがCoRL 2023 oralと明記。公開実装とライセンスは未確認。

### Inner Monologue: Embodied Reasoning through Planning with Language Models

- ID: `AGENT-0103`
- Published: 2022-07-12 · Updated: 2022-07-12
- Authors: Wenlong Huang; Fei Xia; Ted Xiao; Harris Chan; Jacky Liang; Pete Florence; Andy Zeng; Jonathan Tompson; Igor Mordatch; Yevgen Chebotar; Pierre Sermanet; Noah Brown; Tomas Jackson; Linda Luu; Sergey Levine; Karol Hausman; Brian Ichter
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2207.05608) · [PDF](https://arxiv.org/pdf/2207.05608) · [Project](https://innermonologue.github.io/)
- Tags: Inner-Monologue, closed-loop-planning, execution-feedback, scene-description, human-feedback
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

成功判定・シーン記述・人間とのやり取りを言語feedbackとしてLLMへ戻し、ロボットの高レベル計画を更新する。追加のLLM訓練なしに、卓上配置と実世界の長期移動操作で閉ループfeedbackの効果を検証した。

**主な貢献**

実行結果と環境変化を自然言語にまとめ、LLMの次のスキル選択・再計画へ連続的に反映。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公式論文・projectを確認。公開実装・重み・実装ライセンスはunknown。
