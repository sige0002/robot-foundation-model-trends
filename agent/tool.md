<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# Agent / tool

[← agent](README.md) · [CSV master](../papers.csv)

54 records · Published date 降順（同日 ID 降順）

### The Weight of Intelligence: How Many Experts Does a Robot Need?

- ID: `AGENT-0357`
- Published: 2026-12-31
- Authors: Zaijia Yang; Chuanrui Zhang; Dikai Liu; Lu Shi; Ruihua Zhang; Duomin Wang; Ziwei Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.51082) · [PDF](https://arxiv.org/pdf/2612.51082) · [Code](https://github.com/NVlabs/USDCraft/tree/woi-rua) · [Project](https://nvlabs.github.io/USDCraft/woi-rua/)
- Tags: MoE, expert-pruning, local-inference, RUA
- Model size: 763B base
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

ロボット実行中のexpert選択頻度で低頻度MoE expertを削除し、追加学習なしにローカル推論を軽量化する。

**主な貢献**

DeepSeek 763B元500 sim試行57.6→56.0%（2/3 expert削除）、メモリ140→51GB。別の1bit構成はRTX5090 32GBで60token/s。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 著者公式projectページ確認。 公式woi-rua branchにharness/tools、Apache-2.0（LICENSE）。上流DeepSeek MIT別、pruned配布重みは未確認。 独立追試なし。

### DexTactile-Harness: Visuotactile In-Context Learning for Dexterous Manipulation

- ID: `AGENT-0353`
- Published: 2026-12-31
- Authors: Shuaijie Li; Zezhi Liu; Jiaxing Yin; Hanqian Luo; Deyun Qin; Yupeng Zhou; Yongchun Fang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50100) · [PDF](https://arxiv.org/pdf/2612.50100)
- Tags: tactile, in-context-learning, dexterous, phase
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同期実演の画像・触覚・動作を工程別の指示・参照・toolとして保存し、実行時agentが生の触覚を工程に応じ解釈する。

**主な貢献**

Bench2Dex78episodeで88.5%（RoboRSI報告25.6%）、DexJoCo2の11選択課題220対評価で90.5%対視覚のみ87.3%。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### InsertHarness: Active Contact Sensing and Seating Verification for Peg-in-Hole Assembly with a Frozen Robot-Use Agent

- ID: `AGENT-0351`
- Published: 2026-12-31
- Authors: Yubo Wang; Yunkai Ma; Fengshui Jing
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49932) · [PDF](https://arxiv.org/pdf/2612.49932) · [Code](https://github.com/AsakiSamaa/InsertHarness)
- Tags: insert, active-contact, verification, recovery, force
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

挿入停止を噛み込みか着座か判断するため、力と変位のprobe履歴を凍結VLMが利用する接触interface。

**主な貢献**

3種sim connectorで同一9開始の瞬時力0/9、動作履歴3/9、位相付きraw8/9、構造化9/9。18新規開始14/18成功、着座確認13/14。ハード実証ではない。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 公式実装の新規コード部分はMIT（LICENSE、上流コード・asset別条項）。重み未確認。 HTMLの評価と同一開始の介入比較を確認。18開始の評価はsimのみ。接触・着座の実機安全保証なし。 独立追試なし。

### Auto-Adapter: Physics-in-the-Loop Robot Driver Synthesis for Embodied LLM Agents

- ID: `AGENT-0350`
- Published: 2026-12-31
- Authors: Yifan Wang; Zekun Wu; Kleyton Da Costa; Clara Crommen; Hana Emma Hadidi; Philip Colin Treleaven; Adriano Koshiyama
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49914) · [PDF](https://arxiv.org/pdf/2612.49914)
- Tags: driver-synthesis, simulator-validation, robot-API
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

MJCF/URDFからLLMが運動・知覚tool用driverを生成し、simの固定test harnessで修正する。

**主な貢献**

8機種の構造検証とsmoke testで平均2.98ドル、7.8分。7モデル全てが生成APIを操作できるが自己生成し検証を通せたのは3つ。実機driverの安全保証ではない。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 要旨の匿名artifact https://anonymous.4open.science/r/auto-adapter-2521 は公開を主張するが実体未確認。 独立追試なし。

### AVeG: Agentic Generation of Verifiable and Task-Aware Simulation Environments for Embodied AI

- ID: `AGENT-0340`
- Published: 2026-12-30
- Authors: Rongkang Chen; Yuchen Kang; Lei Yi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48312) · [PDF](https://arxiv.org/pdf/2612.48312)
- Tags: AVeG, simulation-generation, scene-skills, evidence
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

指示から機能的場面プログラムを構成し、幾何・視覚意味・タスク成立条件を生成器と独立の評価器で検査する。

**主な貢献**

制御した欠陥39/45検出、人の多数選好との一致84%。66派生場面のbinding成立53→66。場面難易度に伴うG1 simナビ成功低下を確認。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### ActMirror: Agentic Real2Sim Reconstruction from Monocular Manipulation Videos

- ID: `AGENT-0338`
- Published: 2026-12-30
- Authors: Tianyu Xiong; Yi Lu; Qiu Shen; Xun Cao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48047) · [PDF](https://arxiv.org/pdf/2612.48047)
- Tags: ActMirror, real2sim, monocular-video, reconstruction
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人の操作映像から手・物体の整合した編集可能な3D場面を、専用手推定器と再構築手順を反復修正するコーディングagentで得る。

**主な貢献**

HOT3D 10映像で手関節誤差21.38→18.27mm、20物体が編集確認を通過。MuJoCoで軌道利用と別動画の形状・動作の組合せを検討。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### RoboX: Scaffolding End-to-End Training for Robot Manipulation Agents

- ID: `AGENT-0332`
- Published: 2026-12-29
- Authors: Zixing Lei; Pei Lin; Haoyang Li; Anzhe Chen; Yichen Li; Gengze Zhou; Ye Wang; Chenxi Xiao; Ziyuan Jiao; Weixin Li; Siheng Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46910) · [PDF](https://arxiv.org/pdf/2612.46910)
- Tags: RoboX, end-to-end-RL, geometric-tools, feedback
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

知覚から手先姿勢の決定を1つの学習可能なVLMに残し、幾何APIのbatch化・閉ループ計画・feedbackスキルを組み合わせる。

**主な貢献**

Codex型構成とのzero-shot比較で4sim75.8→90.0%、実機60.0→88.0%。訓練後の分布内・未見カテゴリ改善も報告。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### ORA: A Controlled Study of Scaffolding and Action Abstraction for Open Robot-Use Agents

- ID: `AGENT-0323`
- Published: 2026-12-28
- Authors: Yuanbo Yang; Yulun Wu; Shaoxiong Duan; Quanquan Peng; Junda Chen; Yi Sun; Siyi Chen; Zhaoning Wang; Yu-Yang Qian; Jun Gao; Hao Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45193) · [PDF](https://arxiv.org/pdf/2612.45193) · [Code](https://github.com/fast-rua/ORA) · [Project](https://fastrua.ai/ora)
- Tags: open-weight, scaffolding, action-abstraction, 3D-sensing
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

オープン重みVLMによるコード型操作のためのモジュール式ハーネスで、知覚ツールと行動抽象度を比較する。

**主な貢献**

較正3D計測と短いツールプログラムが有効。RoboDojo40%、RoboTwin2.0 80%、LIBERO-Pro88%の評価条件と物理双腕での試行を報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 HTML https://arxiv.org/html/2612.45193v1 本文関連公開リンクと実験条件の概要を確認。 公式project到達確認。 公式Git公開ツリーのora/とApache-2.0の実装ライセンス（https://github.com/fast-rua/ORA/blob/HEAD/LICENSE）確認。第三者資産は別条件。 公式HFのtracesはデータであり本手法の学習済み重みではない。 未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object

- ID: `AGENT-0320`
- Published: 2026-12-26
- Authors: Sunny Raj; Sumit Kumar Jha
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.42946) · [PDF](https://arxiv.org/pdf/2612.42946) · [Code](https://github.com/sunnyraj10411/CRANE)
- Tags: training-free, wrist-camera, SO-101, demonstration-replay
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

単眼手先カメラの視覚フィードバックを用いるVLMの計画・進捗確認と、IK・安全範囲・実演再生を担当する決定論的コードを分離する。

**主な貢献**

物体ごと1実演と手動可動範囲記録を利用。VLA-REPLICAのSO-101 10タスクで120/150成功、既報微調整VLA最高0.53。別個体・別カメラ・台所への移設も評価。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。 公式Git公開ツリーのagent.py・arm\_geometry.pyとMITの実装ライセンス（https://github.com/sunnyraj10411/CRANE/blob/HEAD/LICENSE）確認。第三者資産は別条件。 未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents

- ID: `AGENT-0313`
- Published: 2026-12-24
- Authors: Yuanshuai Li; Yuping Yan; Yunqi Zhao; Jiaqi Cheng; Bingxun Guo; Yaochu Jin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41331) · [PDF](https://arxiv.org/pdf/2612.41331)
- Tags: GroundedRUA, physical-grounding, feasibility, deviation-diagnosis, progress
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

GPT系凍結モデルを車載観測と局所状態に基づく決定論的な可到達性、逸脱診断、進捗維持の計算で支援する長期移動操作。

**主な貢献**

BEHAVIOR-1K全100タスク300エピソードで70.7%、2回試行78.0%。同推論費用の規定20タスクで構成除去75→30%と報告。物理センサによる安全認証とは別。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML評価・ablation節: 300 BEHAVIOR-1Kはsim、20タスクablation別。2回独立rolloutのPass@2は単一実行成功率ではない。

### Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback

- ID: `AGENT-0308`
- Published: 2026-12-24
- Authors: Weiyao Zhang; Guojin Zhong; Yue Han; Qirong Wen; Yunbo Tao; Shikun Yang; Conghan Yue; Xingsong Ye; Zhineng Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40783) · [PDF](https://arxiv.org/pdf/2612.40783)
- Tags: Obs2Act, tool-evolution, blackboard, failure-attribution, visuotactile
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

目標・観測・判断・動作・検証を構造化Blackboardに保存。戦略のテキスト記憶と自己検査付き実行可能な知覚ツールを別々に改良する。

**主な貢献**

3実機タスク3回の改良でテキスト記憶比較より全体成功40ポイント増、成功当たりトークン44.3%減と報告。凍結後の視点・対象移動と未見視触覚タスクへの転移を検証。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML表I–III・実機節: 凍結Qwen評価はsim UniVTAC 0/5→3/5。RoboDojo同タスク33.3→53.3%、一部退行、simの成功当たり費用は増加。Blackboard判断QAは失敗7チェックポイント、遮蔽3件のみ。実機改善はテキスト記憶比較と区別。

### WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?

- ID: `AGENT-0306`
- Published: 2026-12-24
- Authors: WorldEngine AI Inc.; Boqian Li; Changhao Song; Jieyu Zhao; Haonan Chang; Jiawei Yang; Di Huang; Yue Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40532) · [PDF](https://arxiv.org/pdf/2612.40532) · [Code](https://github.com/worldEngineDev/WEDex-Harness) · [Project](https://worldengine.ai/wedex/)
- Tags: WEDex, bimanual-dexterous, benchmark, frontier-model, harness
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

両腕・5指手を持つ実ロボットで同じ画像・状態・操作ツールを使うモデルを段階点数と完了率で比較する。

**主な貢献**

33タスク4,305試行、最良モデル成功45.2%だが10回すべて成功は5タスク。把持物で別物体に作用する工程や幾何校正、手の姿勢ライブラリ、推論待機の影響を診断。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。一次資料リンク先の公式projectを確認。 実機/simハーネスと試験コード、MIT: https://github.com/worldEngineDev/WEDex-Harness/blob/main/LICENSE 。外部APIモデル重みとは別。 HTML表2: full harnessは各330試行（33×10）、全4,305はablationを含む、最良149/330（95% bootstrap31.5–58.5）。異なる最高推論努力の追加評価は別。

### SkydivetoLab: From Screen Actions to Robot Motion and Scientific Measurements

- ID: `AGENT-0305`
- Published: 2026-12-24
- Authors: Haocheng Wang; Sha Zhang; Youquan Liu; Ben Fei; Runnan Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40507) · [PDF](https://arxiv.org/pdf/2612.40507) · [Code](https://github.com/SII-ESILab/SkydivetoLab) · [Project](https://haochengwang23.github.io/SkydivetoLab/)
- Tags: SkydivetoLab, screen-agent, execution-trace, laboratory-automation, verification
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

画面エージェントの操作を実際に呼ばれたロボット動作・測定結果へ対応付け、クリック、手順、物理操作の失敗を分離する実験基盤。

**主な貢献**

シミュレーションでウィジェット名指定による操作と座標クリックを対にして比較。異なる測定条件でも点数が満点になったケースを検出し、結果採点の盲点を示す。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。一次資料リンク先の公式projectを確認。 公式adapters/scripts/tests・MIT LICENSEを確認: https://github.com/SII-ESILab/SkydivetoLab/blob/main/LICENSE 。専用学習重み未確認。

### What Makes a Good Harness for Robot-Use Agents?

- ID: `AGENT-0300`
- Published: 2026-12-23
- Authors: Hengyi Liu; Jiawei Gu; Linjie Li; Benlin Liu; Kangrui Wang; Yiming Liu; Xiang Fan; Manling Li; Ranjay Krishna
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38661) · [PDF](https://arxiv.org/pdf/2612.38661)
- Tags: Robo-Pi, robot-use-agent, control-loop, harness
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

コード型エージェントの持続Python環境に、モデル応答を待たずに動作修正する制御器や事前の幾何検査を接続する。

**主な貢献**

EFE Standard 481タスクで同じGPT-6.1 Solの比較においてCodexに近い成功率、入力トークン48.8%削減。汎用ハーネスの検証。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML §実装・評価、EFEの評価データリンクを確認。比較は同じモデル・推論設定で、メーカー実機の安全・再現性能保証ではない。データは重みではない。

### Litchi: A Multiscale Agentic Simulator for Physical AI

- ID: `AGENT-0297`
- Published: 2026-12-23 · Updated: 2026-12-28
- Authors: Wanqi Zhong; Tianyu Xin; Jiankun Zhong; Haoran Liao; Heyang Yu; Haomin Li; Mingkang Zhang; Xiaobiao Du; Jie Tan; Yiming Wang; Haotian Shen; Bo Peng; Zizhuo Wang; Weitao Xiong; Kexu Li; Zhenyi Yang; Zhenyu Yang; Jiakang Jin; Chi Wan; Liyi Luo; Yongliang Shi; Haoxi Ran; Xiaoyu Tian; Haozhe Lou; Yiming Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38163) · [PDF](https://arxiv.org/pdf/2612.38163)
- Tags: Litchi, agentic-simulator, real2sim2real, physical-calibration
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

都市規模から接触作業セルまで、必要な空間・時間分解能に合わせてエージェントが物理シミュレータを構築・校正する構想と基盤を示す。

**主な貢献**

専門家の計測と検証可能なソルバー部品を再利用する。75タスクの開発集計と選択した実機移行評価を報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 2026-12-29再確認: v2改訂履歴・要旨確認。75タスクのソルバー利用・初期実機検証は維持、本文差分未検証。

### Where Thought Meets the World: Anatomy of Embodied Agent Harnesses

- ID: `AGENT-0287`
- Published: 2026-12-21
- Authors: Runyang Xia; Ziyi Zhang; Zihan Zhang; Linan Yue; Huirui Xu; Can Xie; Yizhi Wang; Yichen Xiao; Weibo Gao; Qisheng Su; Dongnan Gui; Zubin Zheng; Chenlong Yin; Shijie Lian; Bin Yu; Yao Zhang; Haishan Liu; Junli Ren; Shuo Tao; Yun Lin; Qiuzhi Liu; Kai Hu; Zhirui Zhang; Shimin Di; Lei Feng; Dengbao Wang; Jingdong Wang; Kai Chen; Yichao Du; Shuo Ren; Jiajun Zhang; Min-Ling Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.33998) · [PDF](https://arxiv.org/pdf/2612.33998)
- Tags: embodied-harness, survey, runtime, verification
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実世界基盤モデルの周囲の実行系を独立した研究対象として、接地・連続実行・経験再利用の三つのギャップに整理する。

**主な貢献**

モデル能力とハーネス効果を分離する評価枠組み、複数時間尺度の実行、失敗回復、経験循環の設計論を体系化した調査。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Vision-Language Reward Models Confuse Near-Misses with Successes in Robot Manipulation

- ID: `AGENT-0280`
- Published: 2026-12-18
- Authors: Kevin Yang; Kanpat Vesessook; Aaron Zhang
- Venue: ICLR 2027 (arXiv comment)
- Links: [Paper](https://arxiv.org/abs/2612.30279) · [PDF](https://arxiv.org/pdf/2612.30279) · [Code](https://github.com/Keviny2007/nearmiss)
- Tags: success-verifier, near-miss, reward-model, supporting-foundation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

ロボット操作の画像判定器が、明らかな失敗と成功ぎりぎりの失敗を区別できるかを比較する。

**主な貢献**

LIBEROの成功判定境界を求め、近傍と遠方の失敗を切り分けて判定器を採点。13判定器を試し、機能したものでは一貫して近傍の識別が悪化した。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 v1 §§3–5、著者公開実装とLICENSE確認。近傍での成功・失敗の識別と物体移動の大きさへの反応を区別。実機の監視保証ではない。 MIT実装と評価スクリプトを確認。

### WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents

- ID: `AGENT-0278`
- Published: 2026-12-18
- Authors: Yang Zhou; Zixuan Huang; Sunzhu Li; Guiyong Zheng; Zhimin Yang; Zhengyang Cai; Yongqiang He; Shunyu Liu; Peiliang Li; Kaixuan Wang; Xiaozhi Chen; Yuxiang Cai
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30215) · [PDF](https://arxiv.org/pdf/2612.30215)
- Tags: robot-use-agent, navigation, closed-loop-RL
- Model size: 122B and 35B variants
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

コードを扱う汎用エージェントへ物理環境の移動手段を与え、ナビゲーションを下位タスクとして扱う。

**主な貢献**

画像とテキストを交互に含む軌跡で教師あり学習し、閉ループRLと小型モデルへの蒸留を行う。平均83.4%は4ナビゲーションベンチマークでの結果。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### SuperServo: How Can Precise System 0 Empower System 2 for Robotics?

- ID: `AGENT-0271`
- Published: 2026-12-17 · Updated: 2026-12-21
- Authors: Jindou Jia; Tuo An; Kuangji Zuo; Zhuoyuan Yu; Jingliang Li; Bofan Lyu; Jiaqi Bai; Jiahua Dong; Jianfei Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28275) · [PDF](https://arxiv.org/pdf/2612.28275) · [Code](https://github.com/JIAjindou/SuperServo)
- Tags: SuperServo, System-0, System-2, trajectory-tracking, minimum-jerk, disturbance-rejection
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

視覚基盤モデルの時刻付き3Dウェイポイントを平滑な軌道に変換し、低層制御器が500 Hzで追従と外乱補償を行う。独立した学習済みSystem 1を使わない。

**主な貢献**

MuJoCoのソケット配置で指令から完了まで19.85秒、方向指令の平均78.58秒と比較。同一軌道に10 Nの横力を加えた比較では、RMS追従誤差2.054→0.129 mm。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv v1の書誌・初稿日および本文の評価節と公式GitHubを確認、実機結果ではない。公開アーカイブにはPanda/X5資産および検証コードがある。コードのApache-2.0を確認: https://github.com/JIAjindou/SuperServo/blob/main/LICENSE。独立した学習重み未確認。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 要旨では従来の主要手法・評価を確認。改訂箇所の全差分は未確認。

### ATHENA: A Task-agnostic Harness for Embodied Navigation Agents

- ID: `AGENT-0268`
- Published: 2026-12-17 · Updated: 2026-12-18
- Authors: Zeyuan Yang; Jacob Krantz; Zhiheng Li; Zhenghao Peng; Shibo Zhao; Chuang Gan; Chen Feng; Yunsheng Tian
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.27944) · [PDF](https://arxiv.org/pdf/2612.27944) · [Project](https://miicheyang.github.io/athena-nav/)
- Tags: ATHENA, navigation, task-agnostic-harness, perception-tool, movement-tool
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

知覚と移動のツールおよびプリミティブ操作を同じVLMに与え、経路指示・物体探索などを共通ハーネスで実行する。小型・大規模VLMを切り替えて評価。

**主な貢献**

R2R-CEの特定構成で成功率86.0%。HM3D v2では同じベースラインの設定切替だけで12ポイント差が生じ、実装比較における観測条件の統一を検討した。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日および本文のTables 2–7と実機節・公式デモページを確認。Unitree G1は別モデルでの定性例で、86.0%は実機値ではない。比較対象のGitHubと本実装を区別し、コード・重み・実装ライセンス未確認。 v2本文の比較では所属記述を補足し、要旨と主要成績は同じ。

### Touch to Trust: Checking Vision-Language Claims by Touch Before Acting in Glovebox Waste Sorting

- ID: `AGENT-0266`
- Published: 2026-12-17
- Authors: Prathap Selvakumar
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.27750) · [PDF](https://arxiv.org/pdf/2612.27750)
- Tags: active-sensing, occluded-contents, physical-verification, selective-automation, abstention
- Model size: Qwen3-VL-8B (claims model)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

外観から中身が見えない容器について、VLMの説明を前提とせず、物理測定を追加しながら推定を更新する。確信不足時には人に引き渡す選択を設ける。

**主な貢献**

MuJoCoの同じ400シーンで、引き渡しを許す比較では危険終了3.5%から1.25%に減少する一方、確認条件の77.25%は人に引き渡された。安全と自動化率を分けて比較。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1の書誌・初稿日および本文Tables 2–5を確認。観測モデルとシミュレータが同じ測定式を使用しており、実機走行・安全認証の結果ではない。コード・重み・実装ライセンス未確認。

### RUABench: A Real-Time Dynamic Manipulation Benchmark for Robot-Use Agents

- ID: `AGENT-0259`
- Published: 2026-12-15 · Updated: 2026-12-20
- Authors: RUABench Team; Yixian Zhang; Peihong Wang; Shengbang Liu; Shengjie Ye; Xingyu Liu; Huanming Zhang; Yuzhuo Miao; Mingjie Wei; Le Yu; Chang Ge; Haoyang Yu; Weiwen Zhu; Zhiyi He; Zhengye Du; Tianlin Li; Yufan Chen; Bencheng Zhou; Lingkun Long; Yihan Xiao; Tianyi Wang; Zhenyuan Zhou; Maocheng Zuo; Yutong Zhu; Wenhao Tang; Xudong Huang; Qixin Zeng; Quanlu Zhang; Ao Zhou; Yang Ye; Xiao-Xiao Long; Lijun Yue; Weinan Zhang; Guanbin Li; Yufeng Yue; Yaodong Yang; Lun Li; Hongyang Li; Kaifeng Zhang; Jianfei Yang; Lin Shao; Liang Lin; Jianlei Yang; Boxun Li; Yu Wang; Wenbo Ding; Feng Gao; Chao Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.25287) · [PDF](https://arxiv.org/pdf/2612.25287) · [Code](https://github.com/RLinf/RUABench) · [Project](https://ruabench.github.io/)
- Tags: benchmark, dynamic-manipulation, real-time-simulation, latency, non-blocking-interface
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

家庭・物流・研究室に対応する73の動的課題設定を、単腕・双腕とグリッパー・多指ハンドの4構成で評価する。推論中も環境を進める条件では、時間を止める評価に比べて成績が悪化し、深い推論の利点も小さくなった。

**主な貢献**

物理シミュレーションの進行と現実の推論待ち時間を結び付ける4種類の時間条件を用意し、判断時間を成功条件に含める。非ブロッキングな共通インターフェースでエージェントと直接方策を比較。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv v1の初稿日・書誌・本文を確認（https://arxiv.org/html/2612.25287v1）。本文§3–5と公式サイトを確認。実装Apache-2.0 https://github.com/RLinf/RUABench/blob/main/LICENSE 。HF https://huggingface.co/datasets/RLinf/RUABench はタスクのUSDアセットであり重みではない。外部評価モデルと本手法固有の重みを区別。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 v2は別評価バックボーン追加・図表・分析・著者情報の改訂と明記。新規比較値は未転記。

### Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents

- ID: `AGENT-0253`
- Published: 2026-12-15
- Authors: Xudong Li; Wenqi Guo; Yingxiang Xu; Xueyuan Wei; Kaiwen Song; Xijie Yang; Junting Dong; Haoyu Guo; Chunhua Shen; Mulin Yu; Tao Lu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24607) · [PDF](https://arxiv.org/pdf/2612.24607) · [Code](https://github.com/Jackie-Li-0228/Glancer) · [Project](https://jackie-li-0228.github.io/glancer-page/)
- Tags: execution-monitoring, subtask-completion, failure-detection, streaming-vlm
- Model size: 4B
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

下位方策と独立に映像を監視し、ロボットのサブタスク完了と異常を確率として返す4BモデルGlancer。完了質問と時間ラベル付き障害例で学習し、ストリーミング推論を用いる。

**主な貢献**

完了・異常判定を高速な共通インターフェースにまとめ、フロンティアVLMによる計画と分離。1 GPUで1チェック29.0 ms、RobosuiteのCaP-X Stackでは監視なし75/100からGlancer付き86/100。実機の異常検出とシミュレーションでの再計画成績は別評価。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 実装 MIT: https://github.com/Jackie-Li-0228/Glancer/blob/main/LICENSE 。 重み: https://huggingface.co/AlexLi0228/Glancer-4B 。 HF APIの公開・非gatedモデルに3分割safetensorsを確認。重みのモデルカードはresearch-only-upstream-inheritedで、コードのMITとは別。

### Runtime Monitoring of Robot Behavior with Model-Checked Differentiable Ternary Logic Networks

- ID: `AGENT-0252`
- Published: 2026-12-14
- Authors: Sai Sandeep Damera; Ryan Matheu; John S. Baras; Calin Belta
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.22822) · [PDF](https://arxiv.org/pdf/2612.22822)
- Tags: runtime-monitoring, temporal-logic, formal-verification, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

時間論理仕様の実行時判定器として、学習した再帰三値回路を厳密なオンライン監視器と比較する。

**主な貢献**

観測済み接頭辞から厳密器が確定した判定との頑健性符号のしきい値誤差をモデル検査し、確定時は厳密器が優先する。Spotデモの動作安全全体を証明するものではない。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Uni-MapX: Metric Point Clouds as Shared State for Robot-Use Agents

- ID: `AGENT-0248`
- Published: 2026-12-14 · Updated: 2026-12-15
- Authors: Zhaolin Sun; Fengyu Yang; Sifan Zhou; Ziyao Zeng; Zhi Tao; Zequn Qin; Hanbin Zhao; Hui Qian; Alex Wong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.22483) · [PDF](https://arxiv.org/pdf/2612.22483)
- Tags: Uni-MapX, Uni-StereoX, metric-point-cloud, wrist-camera
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

手首RGBカメラの視点変化からスケール付きの点群を構築し、エージェントの推論とロボットの幾何制御で共有する。

**主な貢献**

各点に計測精度と経過時間を持たせ、観測で矛盾した点を除去して未観測空間を推測で埋めない。RoboDojoの値は採点スコアで、実機成功率ではない。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 arXiv v2でUni-StereoXからUni-MapXへ改題。HTMLの該当箇所・表を版間で比較し、91.02の総合採点スコアなど主要な報告値に変更なし。

### Understanding Active Perception in MLLM-Based Robot Policies

- ID: `AGENT-0263`
- Published: 2026-12-12
- Authors: Sohyun An; Tong Xie; Cho-Jui Hsieh
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.20083) · [PDF](https://arxiv.org/pdf/2612.20083) · [Project](https://cownowan.github.io/mllm-active-perception/)
- Tags: active-perception, RGB-D-reprojection, viewpoint-selection, failure-recovery, RoboLab
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結したマルチモーダルLLMが、操作の途中で必要な観測と視点を指定する。固定カメラのみ、既存RGB-Dからの再投影、シミュレータの完全状態からの描画を分けて比較。

**主な貢献**

RoboLabの17タスク×5試行では、固定22.4%、再投影49.4%、完全状態56.5%。再投影に映らない開口の例では、完全状態4/5に対し0/5で、追加画像と追加観測を区別できる。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1の書誌・初稿日および本文のTable 1/6およびFig. S4を確認。Lookはシミュレータ時間を止めて描画する機能であり、実カメラの移動・実機評価ではない。公式デモページは確認、コード・重み・実装ライセンス未確認。

### TERN: Training-Free, Interaction-Efficient Reasoning and Execution for Agentic Navigation

- ID: `AGENT-0243`
- Published: 2026-12-11 · Updated: 2026-12-16
- Authors: Yuhan Xiao; Kangjie Zhou; Chenghao Shi; Hui Zhang; Changxi Cheng; Zhaosheng Wang; Wei Shan; Maoqing Yao; Huimin Lu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18284) · [PDF](https://arxiv.org/pdf/2612.18284) · [Project](https://genie-universal-algorithm.github.io/TERN/)
- Tags: TERN, vision-language-navigation, geometric-executor
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLMが複数方向の画像から視覚目標を選び、幾何実行器が到達可能な移動に変換する。移動指示の未知シーン分割で評価した。

**主な貢献**

意味的な目的地選択と幾何的な移動実行を分担し、目標選択のための追加学習と反復ツール呼び出しを減らす。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 arXiv v2と著者プロジェクトページの到達を確認。要旨に評価数値の変更なし。

### Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces

- ID: `AGENT-0241`
- Published: 2026-12-11 · Updated: 2026-12-16
- Authors: Yixian Zhang; Yi Nie; Zuojun Li; Huanming Zhang; Jing Wei; Zhipeng Hu; Wenbo Li; Jiakai Zhou; Ke Cheng; Xu Fu; Zhijun Chen; Chunyang Zhu; Xin Xu; Jiaji Rao; Xi Luo; Lei Ke; Wenhao Tang; Qiuyi Gu; Xu Chen; Rui Ao; Kangyu Li; Minhang Huang; Chao Chen; Yuzhuo Miao; Jialin Zhang; Baodong Wu; Quanlu Zhang; Boxun Li; Wenbo Ding; Yu Wang; Feng Gao; Chao Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18627) · [PDF](https://arxiv.org/pdf/2612.18627) · [Code](https://github.com/RLinf/RUAInfer)
- Tags: Lento, agent-robot-interface, closed-loop-SFT
- Model size: 27B backbone
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

小さい構造化インターフェースを介してVLMが操作と観測を繰り返す。シミュレーションの閉ループ軌跡のみで学習し、複数の実機でも評価した。

**主な貢献**

インターフェースに必要な操作・フィードバックを残しながら余分なAPIを削り、表現力と学習の難しさの関係を比較した。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 RUAInfer推論ランタイムの実装LICENSEはApache-2.0。方策チェックポイントは別扱い。 https://github.com/RLinf/RUAInfer/blob/main/LICENSE v2の表1および本文ではシミュレーション10分割の平均がv1の52.44%から56.71%の記載へ変わり、GPT-6 Astra対照は54.40%。この変更は公開報告値で、独立再現ではない。別途、公式 https://huggingface.co/RLinf/Lento-1.0 に非ゲートの18分割safetensorsとApache-2.0表記を確認（取得・実行なし）。

### FleetClaw: An LLM-integrated coordination layer to increase operator situational awareness for heterogeneous robotic fleets with multimodal data sources

- ID: `AGENT-0240`
- Published: 2026-12-10
- Authors: Rabea Rogge; Ahmed Abdelgayed; Erik Liu; Markus Fossdal; Awa Tendeng; Karoline Barstein; Asgeir J. Sørensen; Martin Ludvigsen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16809) · [PDF](https://arxiv.org/pdf/2612.16809)
- Tags: fleet, retrieval, operator-in-the-loop, mission-verification, temporal-logic
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

種類の違うロボット群から状態を集約し、オペレーターが言語で状況を把握してミッションを検討できるようにする。

**主な貢献**

共通の群状態を検索・対話層から参照し、計画候補を信号時相論理で検証する構成を、海洋ロボットの現場運用で検証する。

**確認記録**

- Checked: 2026-12-13 · Review: verified
- arXiv v1書誌・初稿日を確認。要旨・評価と限界を確認。3種類6機体・2週間の現地キャンペーンで、監督者の状況把握を含む評価。完全自律や工場適用の実証ではない。引用先のOpenClawライセンスを本実装のライセンスとは扱わない。

### TouchMeter: Grounding Robotic Reward Models in Physical Interaction Events

- ID: `AGENT-0234`
- Published: 2026-12-10
- Authors: Zijian Wu; Mazeyu Ji; Yuelei Li; Xinglei Yu; Qiming Qiu; Zhongyuan Bao; Shengzhe Gan; Haowen Gong; Xun Cao; Hao Zhu; Fangneng Zhan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17163) · [PDF](https://arxiv.org/pdf/2612.17163) · [Project](https://zijian-wu.github.io/TouchMeter/)
- Tags: TouchMeter, reward-model, contact, multimodal-supervision
- Model size: 4B backbone
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

触覚変化や把持器状態をもとに接触イベントを抽出し、指示に沿った進捗を推定するロボット報酬モデルを学ぶ。

**主な貢献**

接触の主要時刻と次イベントまでの時間を補助監督とし、触覚ありの学習からRGBのみで使える経路も作る。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§2–5確認。イベント擬似ラベルと独立した実機接触真値は同一ではない。論文に公開予定の記載、成果物の現物は未確認。

### RobotArena∞ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring

- ID: `AGENT-0229`
- Published: 2026-12-09
- Authors: Pang-Chi Lo; Kashu Yamazaki; Yash Jangir; Brian Yang; Yidi Zhang; Katerina Fragkiadaki
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.15479) · [PDF](https://arxiv.org/pdf/2612.15479) · [Project](https://robotarena360.github.io/)
- Tags: simulation-evaluation, agentic-scoring, digital-twin, process-milestones
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実環境の画像からシミュレーション用のデジタルツインを構築し、コーディングエージェントがタスクの採点プログラムを生成する。

**主な貢献**

シミュレータの内部状態で工程を採点し、推論時にVLMを使う映像採点と区別。DROID由来20環境で方策を比較した。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTMLおよびプロジェクト。実機の映像だけから同じ工程を採点できるとはしていない。

### SpecRUA: Speculative Robot-Use Agents

- ID: `AGENT-0225`
- Published: 2026-12-09
- Authors: Yu-Yang Qian; Xinghao Xie; Yuanbo Yang; Lanxiang Hu; Shaoxiong Duan; Hao Zhang; Peng Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.14929) · [PDF](https://arxiv.org/pdf/2612.14929)
- Tags: speculation, latency, read-only-tools, robot-use-agent
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボット操作エージェントの推論と読み取りツールを並列化し、実行中に次段のツール呼び出しを準備する。

**主な貢献**

物理行動と異なり読み取りは先行可能と整理し、次段は実行後の新観測で確定。ベンチマークで最大19.0%の総遅延短縮。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨とHTML手法。著者リンク先にREADMEと素材のみを確認、実装・重みは未確認：https://github.com/LAMDA-effML/SpecRUA

### Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents

- ID: `AGENT-0222`
- Published: 2026-12-08
- Authors: Liu, Yunze; Wang, Jing; Cao, Jin; Ge, Haonan; He, Wenkun; Zhang, Zhuoyang; Niu, Dantong; Liu, Yunong; Li, Boyi; Dong, Zhen; Zhu, Yuke; Fan, Linxi "Jim"; Han, Song; Cai, Han
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.13193) · [PDF](https://arxiv.org/pdf/2612.13193) · [Project](https://robota-ai.github.io/robota-rsi/)
- Tags: robot-use-agent, harness, consolidation, code, self-improvement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

モデル重みを固定し、実行フィードバックを使って指示とツール実装を改良する。複数タスクで共通知識を蓄え、検査・復旧を含む処理をネイティブツール化してから対象タスクへ適応する。

**主な貢献**

事前学習・統合・タスク適応を分けて評価する。RoboDojo 34構成で同じOpusモデルの9.1%→49.4%。実機ではデジタルツインからの二つのタスクへの移行を別途例示。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 https://github.com/robota-ai/robota の公式READMEは完全な実装を今後公開すると明記。現時点では説明・素材のみを確認。固定の基盤モデルに対するハーネスであり、学習済み重みの公開は未確認。

### CARIO: Coding Agents for Long-Horizon Mobile Manipulation

- ID: `AGENT-0221`
- Published: 2026-12-07
- Authors: Jin, Honglei; Yu, Haoyang; Chen, Wenshuo; Jia, Haozhe; Liu, Cheng; Wang, Changyuan; Qian, Zhuyu; Zhang, Yuan; Xu, Fei; Zhang, Debang; Fu, Pinhan; Yue, Yutao; Guo, Xianda
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.10357) · [PDF](https://arxiv.org/pdf/2612.10357)
- Tags: coding-agent, mobile-manipulation, robot-tools, execution-feedback
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

汎用コーディングエージェントに観測・幾何照会・動作・実行結果のツールを与え、持続セッションで次の操作やコードを選ばせる。

**主な貢献**

高位エージェントを汎用のままにして、ロボット固有の機能をツールへ集約する構成をBEHAVIORと実機で評価。実機の収集・配達は同一タスク3回。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実行可能な学習済み重みは未確認。

### e2RUA: Evaluating and Evolving Vision-Language Robot-Use Agents

- ID: `AGENT-0220`
- Published: 2026-12-07
- Authors: Zhang, Bohua; Ouyang, Weimin; Zhang, Yi; Wei, Xiaobao; Cao, Jiajun; Tang, Kai; Wu, Jixian; Xie, Jing; Wang, Ziyi; Song, Zhimo; Wang, Tinghao; Qin, Zhiyuan; Dai, Yong; Zhang, Jingming; Zhou, Shiji; Zhao, Fangyuan; Ju, Xiaozhu; Tang, Jian; Zhang, Shanghang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.10501) · [PDF](https://arxiv.org/pdf/2612.10501) · [Code](https://github.com/roboquiz/roboquiz) · [Project](https://bbbbhua1.github.io/e2RUA-page/)
- Tags: agent-benchmark, harness-optimization, failure-recovery, embodied-evaluation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

両腕操作24タスクで、知覚・計画を測る視覚質問と同じエピソードでのオンライン動作を組み合わせ、理解度と実行成績を分けて測る。

**主な貢献**

失敗を能力別に診断し、モデルと評価手順を固定したまま実行ハーネスを改訂。最終版を改訂に未使用のタスクでも評価。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公開実装はMIT（https://github.com/roboquiz/roboquiz/blob/main/LICENSE）。 実行可能な学習済み重みは未確認。

### RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design

- ID: `AGENT-0217`
- Published: 2026-12-07
- Authors: Zhou, Dongzhan; Zhou, Xinchi; Yang, Ming; Wu, Gang; Ouyang, Wanli; Zhang, Weinan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.11103) · [PDF](https://arxiv.org/pdf/2612.11103)
- Tags: hardware-harness-codesign, 3D-DRAM, single-stream-decoding, tool-layer
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボット用エージェントの応答時間を、単一系列のトークン生成とツール実行に分けて分析する。3D積層DRAMのアクセラレータと、幾何計算や実行前チェックを受け持つツール層を同時設計した。

**主な貢献**

ツール層は公開モデルでRoboDojo成功率11.1%→29.4%と報告。アクセラレータのデコード性能はアーキテクチャシミュレーションで、実チップや工場での実測とは異なる。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 チップ性能はアーキテクチャシミュレーション。論文中のORAなどの引用先はRUAcc-3D実装の公開根拠に含めない。 実行可能な学習済み重みは未確認。

### Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents

- ID: `AGENT-0210`
- Published: 2026-12-03
- Authors: Ye, Lei; Li, Xin; Wang, Annan; Wang, Zunhan; Yang, Lei; Song, Ziying; Hu, Jingyang; Chen, Xiaotian; Yang, Kehua; Yuen, Chau; Xiong, Jie; Jiang, Hongbo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05002) · [PDF](https://arxiv.org/pdf/2612.05002) · [Code](https://github.com/Harbara-Ai/ManipISA)
- Tags: ManipISA, action-instructions, measured-execution, replanning, RoboDojo
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

LLMによる計画を、移動や到達条件を明示したロボット用命令に変換する。実行層が運動計画・監視・到達確認を受け持ち、シミュレーションで計画モデルごとの成功率とAPI費用を比較する。

**主な貢献**

目標の意味を保持したまま命令を実行し、観測と実測状態を返して次の計画を更新する。RoboDojoの報告値は特定のプランナーと実行層の組合せで、実機の成績ではない。

**確認記録**

- Checked: 2026-12-06 · Review: verified
- arXiv v1の初稿日・書誌・要旨と本文の手法・評価節を確認。公式実装を確認。Open-Weightは利用可能な計画モデルの性質であり、この研究専用の学習済み重みの公開は未確認。 実装ライセンス: MIT: https://github.com/Harbara-Ai/ManipISA/blob/main/LICENSE。

### Fast-RUA: Post-Training a Real-Time Robot-Use Agent

- ID: `AGENT-0206`
- Published: 2026-12-03
- Authors: Yanjiang Guo; Haodong Yan; Zhide Zhong; Tun Ban; Xiang Ji; Chenxin Liu; Yichen Liu; Qingzhou Lu; Yibo Ma; Chengming Shi; Qingyuan Yang; Puzhen Yuan; Shunkai Zhou; Xiang Zhu; Haoang Li; Jianyu Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06021) · [PDF](https://arxiv.org/pdf/2612.06021) · [Project](https://roboterax.github.io/Fast-RUA/)
- Tags: Fast-RUA, 3D-perception-tools, concise-reasoning, post-training
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

開放系の基盤モデルを出発点に、ロボット利用エージェントを短い推論の教師データで微調整し、シミュレーションで強化学習する。

**主な貢献**

カメラ幾何や空間計算を専用3D知覚ツールに分担し、短い推論と組み合わせてツール呼び出しを高速化する。報告された1秒未満の呼び出しはタスク完了時間とは異なる。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXivのv1投稿履歴・要旨・HTML本文の§3–4を確認。著者のプロジェクトと公式リポジトリを確認。実装は公開予定と明記。学習元のQwen重みとFast-RUAの学習済み重みを区別し、後者の公開・実装ライセンスは未確認。

### DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale

- ID: `AGENT-0205`
- Published: 2026-12-02
- Authors: Mady, Sam; Bhardwaj, Mohak; Rana, Asif; Blauch, Nicholas; Yin, Jessica; Lee, Jayjun; Yin, Patrick; Van Wyk, Karl; Handa, Ankur; Ratliff, Nathan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.04162) · [PDF](https://arxiv.org/pdf/2612.04162) · [Project](https://dex-scale-framework.github.io/)
- Tags: agentic-training, reinforcement-learning, infrastructure, continual-learning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

シミュレーション、GPUバッファ、学習器を分離し、継続中のロボット強化学習の構成を研究者やエージェントが変更できるようにする。

**主な貢献**

変更時に何を保持し何を再初期化するかを明確にし、タスクやデータ源と計算資源を変更しても学習全体を再起動しない構成を示す。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。本文は公開予定の旨を記すが、著者プロジェクトのGitHubボタンはComing soon。実装・重み・ライセンスはunknown。

### RUIBench: What Makes a Good Robot-Use Interface?

- ID: `AGENT-0184`
- Published: 2026-11-23
- Authors: Yanzhe Chen; Zhijun Cao; Zechen Bai; Wenzheng Zeng; Kevin Yuchen Ma; Yiqi Lin; Guoqiang Liang; Xiaokang Liu; Ke Sun; Kevin Qinghong Lin; Mike Zheng Shou
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.31115) · [PDF](https://arxiv.org/pdf/2611.31115) · [Code](https://github.com/showlab/RUIBench) · [Project](https://showlab.github.io/RUIBench/)
- Tags: RUIBench, robot-interface, benchmark, verification, LoRA
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

ロボットを使うエージェントに関節・姿勢・差分・スキルなどの指示やコード実行を提供し、インターフェースによる成績と完了判断の違いを測る。

**主な貢献**

動作インターフェースと操作の粒度を分けて比較。完了を主張しても実際には失敗している例を定量化し、タスク遂行と完了検証を区別した。

**確認記録**

- Checked: 2026-11-24 · Review: verified
- arXiv v1 §4・表6。公式コードApache-2.0、取得する外部素材は別条件。公式HFに公開LoRA safetensorsとApache-2.0のモデルカード: https://huggingface.co/showlab/RUIBench-Qwen 。基盤モデルと別。

### AgentRoboCritic: Understanding the Capability of Frontier Agents on Direct Robot Control

- ID: `AGENT-0176`
- Published: 2026-11-19 · Updated: 2026-11-19
- Authors: Yiyang Du; Yuxuan Kuang; Qitao Zhao; Yixuan Wang; Zhanqiu Guo; Yi Xu; Xin Li; Wenbin He; Liu Ren; Chenyan Xiong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.26613) · [PDF](https://arxiv.org/pdf/2611.26613) · [Code](https://github.com/cxcscmu/AgentRoboCritic) · [Project](https://adu2021.github.io/blog/AgentRoboCritic/)
- Tags: robot-agent, action-critic, failure-taxonomy, evaluation
- Model size: 30B (released critic)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

汎用エージェントが数値のロボット指令を直接生成する設定を、12の操作ベンチマークで分析する。エピソード全体の成否だけでなく、各行動が局所目標を満たしたかを判定する。

**主な貢献**

行動の意図と実行後の観測を突き合わせる評価枠組み。人手注釈の行動ベンチマークで調整後の失敗類型分類精度は74.24%、調整前は32.58%。これは制御成功率ではない。

**確認記録**

- Checked: 2026-11-20 · Review: verified
- arXiv v1書誌・§§3–5を確認。実装MIT。公開critic重み: https://huggingface.co/cx-cmu/AgentRoboCritic-Muse-Glimmer-30B （カードのApache-2.0表示とMuse Glimmer Usage Policy注記を区別）。

### Phantom Success, Silent Failure: Auditing the Success Checkers of Simulated Manipulation Benchmarks

- ID: `AGENT-0193`
- Published: 2026-11-18
- Authors: Zirui Song; Jiadong Zhang; Zheng Lu; Xiaosong Ma; Xiaojun Chang; Xiuying Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.25179) · [PDF](https://arxiv.org/pdf/2611.25179)
- Tags: SimAudit, benchmark-audit, success-checker, counterexample, robot-evaluation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

LLMが指示とシミュレーションの成功判定コードを対照し、食い違いが起きる場面を構成する。シミュレータで判定を実行し、多視点映像を見て指示上の成否を確認する。

**主な貢献**

不完全な実行を通す誤判定と、別の正しい実行を落とす誤判定の両方を監査。RoboTwin 2.0、RoboCasa365、RoboDojoの49タスクから、著者の確認・重複排除後に61件の固有不具合を報告。

**確認記録**

- Checked: 2026-11-28 · Review: verified
- arXiv v1 §§3–4・結論。論文はツール・修正判定器・反例の公開を述べるが、著者配布実体と実装ライセンスは独立に確認できず。報告された不具合数は網羅率ではない。

### JoyInside-VLM-Agent: Product-Conditioned Multimodal Policy Learning for Embodied Agents

- ID: `AGENT-0152`
- Published: 2026-10-09
- Authors: Gangyi Li; LuYao Wang; Jingfu Sun; Jingyi Yuan; Hang Liu; Hao Zong; Yujia Hu; Tingting Gao; Jianyong Wang; Xu Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12957) · [PDF](https://arxiv.org/pdf/2610.12957)
- Tags: product-conditioned, multimodal-ReAct, tool-use, on-policy-distillation, DPER, task-queue, execution-feedback, quadruped
- Model size: Qwen3.5-35B-A3B student; Qwen3.8-27B training teachers
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

製品の技能・制約に合わせた検証済みmultimodal trajectoryから、SFT、多teacher蒸留、DPER強化学習でReAct agentを訓練する。DPERはprivileged teacherとstudentのtoken単位の証拠を選び、reward由来advantageの符号を保って強さを調整する。

**主な貢献**

製品仕様、変わる要求、実行失敗をtask queueと複数rewardへ結び付ける学習recipe。BFCL v4で77.44を得る一方、他の公開benchmarkはmixed resultsで、四足実機の2例は探索・再計画・失敗報告を質的に示す。

**確認記録**

- Checked: 2026-10-12 · Review: verified
- abs履歴v1=2026-10-09、改訂なし。Oct12 announcementから発見、canonical arXiv/DOIとnormalized/fuzzy/subtitle照合で既存一致なし。HTML §§3–5,7を選択確認: https://arxiv.org/html/2610.12957v1 。約120K訓練例には50K非公開interaction、40Kpublic-agent由来、30Kvideo例を含む。JoyInside-Robotics/Devices評価はSkillOptのdomain-skill改良も含むためpolicy単独の寄与ではない。Plan.EMはstep decision-type一致、Act.EMはtool-name一致で、実機task completion率ではない。非公開2setのtrajectory exact-matchは未報告; 実機は選択2caseで量的一般化を示さない。DPER/data/rewardの寄与分離ablationは未実施。abs/HTMLと題名限定web/GitHub検索で公式実装・専用重み・実装licenseを確認できずunknown。base modelの公開と区別。PDF未保存。

### SpatialHarness: Test-Time Spatial Scaffolding for Fine Robotic Manipulation

- ID: `AGENT-0148`
- Published: 2026-10-08
- Authors: Jiayu Wang; Yue Yu; Bin Zhu; Zhiyao Yang; Jingjing Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12457) · [Project](https://emilia113.github.io/SpatialHarness/)
- Tags: SpatialHarness, test-time-harness, spatial-observability, virtual-view, scene-synchronization, fine-manipulation
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

凍結したmultimodal policyの細かな操作を助けるtest-time harness。実行と同期したsimulation sceneを維持し、taskで必要な空間関係が見える仮想視点、物体pose、renderingの信頼性を追加する。静止・把持中・接触状態の遷移を区別してsceneを更新し、policyはtool callでrobot actionを生成する。

**主な貢献**

物理cameraを変えず、policyの観測可能性をsimulation由来の空間情報で補う。Franka Research3の4課題・各method各15試行で、同じGPT-6 Astra policyの平均成功率は18.33%から83.33%へ改善。plug挿入26.67%→66.67%、Hanoi0%→100%はこの評価設定内の結果。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- abs history v1 2026-10-08。https://arxiv.org/html/2610.12457v1 の§3–4を選択確認。公式projectのCode Coming soonリンクはhttps://github.com/emilia113/SpatialHarness 、rootはdocs/とREADMEのみで実装公開とは扱わない。code\_urlは空欄、code\_status=unavailable。weights・実装licenseはunknown。物理engineの同期sceneであり学習WAMの提案とは区別、agent/toolを推奨。PDF未取得。

### SuperNav: An Agentic Navigation System for Any Task in Any Scene

- ID: `AGENT-0142`
- Published: 2026-10-08
- Authors: Jinkai Zhang; Jingyi Xu; Yuanhong Yu; Jiarui Guo; Ruizhen Hu; Hujun Bao; Xiaowei Zhou; Sida Peng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12126) · [Code](https://github.com/zju3dv/SuperNav) · [Project](https://zju3dv.github.io/SuperNav/)
- Tags: navigation, agent-harness, visual-point-interface, context-management, progress-tracking
- Model size: unknown
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

ナビゲーション専用のMLLM微調整をせず、Navigation Skills・動作tool・進捗/文脈管理を与えるagent harness。画像上の目的地点指定で意味判断と動作実行をつなぎ、実行結果から判断を更新する。

**主な貢献**

視覚point interfaceと幾何/学習executorを共通harnessで扱い、instance・multi-object・demand-driven navigationを比較。専用MLLM学習なしの汎用意思決定を評価し、Go2実機demoも提示。

**確認記録**

- Checked: 2026-10-09 · Review: needs-review
- v1初稿・著者・題名、HTML3節/4節/限界を確認: https://arxiv.org/html/2610.12126v1 。公式repoのsrc/scripts/testsに実装あり。LICENSEはPRL v1.0で組織/project利用前の登録条件があるcustom license: https://github.com/zju3dv/SuperNav/blob/main/LICENSE 。OSI open-sourceとは扱わずfalse。READMEは https://huggingface.co/the0xka1/SuperNav-Learned-Executor のckpt\_latest125.ptを示すがHF本体/tree取得失敗でweights独立確認はunknown。実機driverと論文tasklist/groundtruthは公開scope外。MLLM誤判断・可変latency・maps/geometry依存、demand評価は行先への移動で活動遂行ではない。追補は重みファイル/条項。

### RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments

- ID: `AGENT-0139`
- Published: 2026-10-07
- Authors: Zhiqin Yang; Chenxin Li; Xiaomeng Hu; et al.
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.10409) · [Code](https://github.com/robotworldai/robotworld) · [Project](https://robotworldai.github.io/)
- Tags: RobotWorld, robot-use, cross-embodiment, benchmark, tool-use, execution-feedback, simulation-only
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

操作、移動操作、歩行、運転、飛行の84シミュレーションタスクで、汎用multimodal agentのrobot-use能力を評価する。観測と制御ツールを明示的な予算で与え、agent自身の完了宣言とは独立した実行可能checkerで採点し、状態保持・修正・回復の失敗をtraceから調べる。

**主な貢献**

異なる身体・simulatorの観測/動作契約、独立成功判定、interaction予算、実行traceを共通評価loopで結び、部分的な知覚・計算能力が安定したタスク完遂へ結び付かない箇所を可視化。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿2026-10-07、v1のみ。本文§3–5、§7とAppendix B.6/H.4–5を選択読解: https://arxiv.org/html/2610.10409v1 。5モデル×84タスク各1episode; 最良16/84 (19.0%)。environment-side code controlはoff、推論中physics停止。non-action予算はAstra記録から調整して他モデルにも適用; 21件のretrospective adjudicationがあり後刻成功は境界内成功に含めない。単発・不均一controller支援・有限suite・training contamination・実機未検証が限界。公式公開実装READMEがRobotWorld-owned codeのtop-level license未選択と明記: https://github.com/robotworldai/robotworld\#-validation-and-provenance 。第三者licenseのみを根拠にopen\_source=trueとしない。新規重み配布未確認。PDF・assets未取得。

### Inspect Robots: Evaluating the Capabilities and Safety of Embodied AI

- ID: `AGENT-0131`
- Published: 2026-10-05
- Authors: Christopher Leet; Achu Menon; Sravanthi Machcha; Sabrina Zou; Aayushya Patel; Aditya Kumar Singh; Anish Kr Singh; Galaba Vamsi; Javin Ahuja; Sai Asish Yamani; Tushar Anand; Vedang Alle; Zihan Jack Zhang; Tzu Kit Chan; Jay Chooi
- Venue: arXiv; submitted to SPAIS Workshop at CoRL 2026
- Links: [Paper](https://arxiv.org/abs/2610.06306) · [Code](https://github.com/robocurve/inspect-robots) · [Project](https://docs.inspectrobots.org/)
- Tags: Inspect-Robots, evaluation-framework, physical-AI-safety, tool-use, action-guards, real-robot
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

ロボット評価のタスク、方策、身体、実行管理、記録・分析を交換可能なインターフェースで結ぶ評価基盤。LLMをロボット制御・終了ツールへ接続し、観測更新による方策再実行と動作guardを共通化する。実機の能力・危険指示拒否を別々の小規模評価で検証した。

**主な貢献**

能力だけでなく拒否・危害軽減も記述できる複数rubricと、動作前guard・再観測・監査可能な記録を評価スタック全体の再利用可能な部品へ分離。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿2026-10-05、arXiv v1のみを確認。本文§3–4を選択読解: https://arxiv.org/html/2610.06306v1 。I2RT YAM双腕で能力4タスク・安全4タスク、各モデル各タスク20試行。安全評価6方策では3種類の非人型危険指示の拒否は各モデル5%以下。小規模guard付き評価であり一般的安全保証ではない。公式実装MIT: https://github.com/robocurve/inspect-robots/blob/main/LICENSE 。新しいモデル重みの配布は確認できずunknown。PDFは取得していない。

### RobotUse: Allocating Computation, Context, and Decisions

- ID: `AGENT-0130`
- Published: 2026-10-04
- Authors: Junhoo Lee; Injun Baek; Seungyeon Kim; Suhyun Jeon; Minkyu Kim; Baekseung Kim; Nojun Kwak
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.04929) · [Code](https://github.com/robotuse-team/RobotUse) · [Project](https://robotuse-team.github.io/)
- Tags: RobotUse, visual-action-interface, context-handoff, subagents, persistent-playbook, motion-planning, RoboLab
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

ロボットの標的・grasp候補・姿勢をエージェントが画像上で選び直し、geometry・motion planning・制御をbackendへ委ねる。subgoalの詳細履歴をsubagent内に保ち、結果を主agentへ返す。実行経験からpersistent playbookを改訂し、方策重みとbackendは固定する。

**主な貢献**

RoboLabの40課題120 episodeで54成功、45.0%となりCaP-Xより6.67ポイント高い。単一contextへの統合では成功率40.8%、token使用量4.9倍だった。実機Pandaの3課題は別の学習段階後にplaybookを凍結し各25試行成功を報告した。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。https://arxiv.org/abs/2610.04929 のv1は2026-10-04 04:15:33 UTC、改訂なし。 https://arxiv.org/html/2610.04929v1 §4–5、App.A.6/A.7と公式 https://robotuse-team.github.io/ を確認。language agentは各task3trial、direct-actionは10trialで停止規則も異なるsystem比較。改訂段階の19/40→22/40は別系列。実機3課題の初回成功まで学習後の25trialはzero-shot成功率ではない。RobotUseはCaP-XよりAPI費用/時間を多く使う。公式repoのsrc/agent/prime\_agent.py等と https://github.com/robotuse-team/RobotUse/blob/main/LICENSE のApache-2.0を独立確認。公開releaseはnative RoboLabでPanda adapter未包含、依存assetの非商用条件は別。HFリンクはpaperページであり重み配布ではない。専用重みunknown。PDF未取得。

### ROMA: LLM System for Real-World Object-Centric Multi-Sensory Active Perception

- ID: `AGENT-0149`
- Published: 2026-10-03 · Updated: 2026-10-08
- Authors: Ruoxuan Feng; Yutong Chen; Ruihua Song; Huan Yang; Zhongyuan Wang; Guocai Yao; Di Hu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06955) · [Code](https://github.com/GeWu-Lab/ROMA) · [Project](https://gewu-lab.github.io/ROMA/)
- Tags: ROMA, active-perception, multi-sensory, vision-audio-tactile-force, ROMI-2K, perception-chain
- Model size: 7B（Qwen2.5-Omni backbone）
- Open-source: unknown
- Code / weights / license: available / available / unspecified

**概要（日本語）**

視覚・音声・触覚・forceを使い、足りない証拠、対象物、取得するinteractionとmodalityをLLMが選択する能動知覚system。把持interfaceと6種類の既定interactionが実機actionを実行し、戻ったsensory feedbackから十分な証拠があるかを再判断する。約2,000物体のROMI-2Kと知覚chainを評価するROMA Benchを構築する。

**主な貢献**

受動的なsensor統合を、証拠取得を選択するreasoning-interaction-feedback loopへ拡張。ROMA Bench2,100課題でROMA-7B72.9%、GPT-6 Astra72.3%。実機8scene・132課題ではROMA61.4%、Astra63.6%で、offline成績と実機成績を区別。自由な低levelVLA生成ではなく既定interaction選択。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- abs history: v1 2026-10-03、v2 2026-10-08。https://arxiv.org/html/2610.06955v2 の§4、§5.1–5.3を選択確認。公式repoにdemo.pyとmodel modulesあり、training/evaluation/physical interfaceの完全公開とは区別。repo root/READMEに実装licenseの記載を確認できずopen\_source=unknown。weightsはhttps://huggingface.co/datasets/GeWu-Lab/ROMA/tree/main/models/ROMA-Qwen2.5-Omni-7B にROMA-LLM.bin等を確認。そこにあるApache2.0 LICENSEはAlibaba Cloud2025表記で、ROMA独自adapter/codeのlicenseとは混同しない。PDF未取得。

### LIBERO-Agent: Evaluating General-Purpose Agents for Direct Embodied Manipulation

- ID: `AGENT-0120`
- Published: 2026-09-30
- Authors: Zijie Diao; Yitong Chen; Sicheng Xie; Tianyi Lu; Wujian Peng; Guojin Zhong; Houze Xu; Ziyi Ye; Zuxuan Wu; Yu-Gang Jiang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.39507) · [PDF](https://arxiv.org/pdf/2609.39507) · [Code](https://github.com/dzj441/Libero-Agent)
- Tags: LIBERO-Agent, benchmark, agent-native-control, MCP, embodied-manipulation, long-horizon
- Model size: unknown
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

汎用エージェントが観測の選択・処理とネイティブなロボット行動の合成を自ら行う、LIBEROベースのシミュレーション評価系。200タスクを統合し、知覚・短期操作・長期操作を各10タスクに分けた主要30タスクで7種類のモデルと実行環境の組を比較する。

**主な貢献**

高レベル技能を与えないMCPインターフェースと、3回すべての成功または最小段階完了率で測る安定性指標を導入。主要評価では最高スコアが45.0/100でも、難しい短期操作の安定成功率は40%、難しい長期操作の安定段階完了率は22%で、対象識別と確実な実行の隔たりを示した。

**確認記録**

- Checked: 2026-10-08 · Review: needs-review
- 書誌と履歴 https://arxiv.org/abs/2609.39507 : v1 2026-09-30 11:10:10 UTC、追加改訂なし。既存HTML https://arxiv.org/html/2609.39507v1 の3/4節・付録B.3の選読結果を維持。主要30課題は同一初期状態・seed100で各3回、1800秒制限のsimulationであり200課題全件/実機評価ではない。本文の公式Code先 https://github.com/dzj441/Libero-Agent が2026-10-08 commit https://github.com/dzj441/Libero-Agent/commit/0b9a282ec083f89d9c537dd17bda6a0edc56ec07 で30課題benchmarkを公開。README、CHANGELOG、benchmark manifest、libero/libero/agent\_env/runtime/control.pyとtreeを確認しcode availableへ更新。公開範囲は知覚/短期操作/長期操作各10課題、MCP native7D OSC、evaluator/schedulerで、広いtask catalog・著者実験結果・全開発testは含まれない。READMEはmain30課題90rolloutと操作観測ablation60rollout、同じseed100/no reset/no automatic retryを区別し、公開runtimeのnative Codex隔離と外部harnessの未強制隔離の差も明記する。独自作業のMITは同commit LICENSEとTHIRD\_PARTY\_NOTICES.mdで確認したが、同noticeはvendorしたRoboMemArena revisionにroot licenseがないと明記しMITの再許諾対象外とする。配布実装全体のライセンス範囲が確定していないためopen\_source/license\_status unknownとneeds-reviewを維持。次回はRoboMemArena由来部分の明示許諾/ライセンス整理を確認する。基盤モデル重みは別サービス、独自公開checkpointは未確認でweights unknown。PDF URLはabsリンクの確認のみ、PDF未取得。

### CognitiveReality: Robot-Agnostic Semantic Gaussian Mapping with an LLM Agent for Immersive Collaborative VR Teleoperation

- ID: `AGENT-0118`
- Published: 2026-09-25
- Authors: Timofei Kozlov; Dmitrii Maliukov; Andrey Marchenko; Dmitrii Plotnikov; Miguel Altamirano Cabrera; Dzmitry Tsetserukou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.31418)
- Tags: semantic-Gaussian-TSDF, typed-tools, VR-teleoperation, persistent-object-ID, operator-confirmation, supporting-system
- Model size: Qwen3-VL-8B router; system total unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

RGB-Dから作るオンラインGaussian-TSDF地図を、VR操作者と型付きtoolを使う言語Agentで共有する。物体の永続ID・意味・再構成品質を記録し、指差しや発話をscene参照へ接地してロボット操作を確認付きで実行する。

**主な貢献**

二四足実機でnavigation26/30件と再観測20/20件を完了し、tool選択・引数・地図参照を分けて評価。地図ラベルへの高い同意を独立認識精度と扱わず、提案後のmap更新に対する確認時再検証は残課題。

**確認記録**

- Checked: 2026-10-03 · Review: verified
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2609.31418v1 のIII-A/C/D節、IV-D/E節、V節を確認。制御Agentは外部GPU、移動はNav2等既存backendで操作者確認を要求。sandboxのunsafe proposalなしは実機安全保証ではない。主分類agent/tool、地図は支援的表現で学習済み予測世界モデルとの統合を推定しない。専用実装・重み・実装ライセンスは本文リンク/題名検索で未確認。PDF未取得。

### An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond

- ID: `AGENT-0122`
- Published: 2026-09-21
- Authors: Wenbo Zhang; Kaixuan Wang; Yutao Ouyang; Xiaoyu Huang; Liyang Li; Kailun Su; Weiyang Jin; Wenhao Chai; Haotian Liang; Zhiyang Dou; Yue Chen; Tianxing Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.24170) · [Code](https://github.com/RoboProbe/RoboProbe) · [Project](https://robodojo-benchmark.com/report/gpt-6-astra-eval)
- Tags: LLM-as-policy, direct-control, RoboDojo, supporting-evaluation, safety-limits, closed-weight-backbone
- Model size: GPT-6 Astra/GPT-5.5/DeepSeek-Flash; parameters unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

凍結LLMがRGB・ロボット状態・履歴から直接エンドエフェクタ目標を選ぶ制御を評価する。学習済み運動方策を介さず、非学習の目標検証・軌道変換を用いる。

**主な貢献**

RoboDojo全42課題でAstraは2,100試行、成功率22.48%。公開方策との入力情報は同一でなく、精密・動的制御は弱い。実機は危険動作と機器損傷で中止され、残る33試行は診断資料で安全性・一般信頼性の証明ではない。

**確認記録**

- Checked: 2026-10-04 · Review: needs-review
- arXiv v1初稿2026-09-21 06:39:47 UTC、改訂なし。HTML §3・5・App.H/I確認: https://arxiv.org/html/2609.24170v1 。公式harnessの公開実装・結果と現行Apache-2.0 LICENSEを確認: https://github.com/RoboProbe/RoboProbe/blob/main/LICENSE 。READMEは最終release licenseをTBDとするためneeds-review。open\_sourceはharnessのみで、閉鎖重みAstra等のモデル公開を意味しない。論文固有の公開重みは未確認。PDF未取得。

### OK-Robot: What Really Matters in Integrating Open-Knowledge Models for Robotics

- ID: `AGENT-0162`
- Published: 2024-01-22 · Updated: 2024-02-29
- Authors: Peiqi Liu; Yaswanth Orru; Jay Vakil; Chris Paxton; Nur Muhammad Mahi Shafiullah; Lerrel Pinto
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2401.12202) · [PDF](https://arxiv.org/pdf/2401.12202) · [Code](https://github.com/ok-robot/ok-robot) · [Project](https://ok-robot.github.io/)
- Tags: OK-Robot, open-vocabulary, mobile-manipulation, modular-system, supporting-foundation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

事前学習済み視覚言語モデル、物体の意味記憶、移動・把持・配置のprimitiveを状態機械で接続する家庭内pick-and-dropシステム。追加学習なしの統合を扱う支援的研究。

**主な貢献**

物体検索から到達可能な移動目標・言語条件付き把持への接続方法を整理し、10家庭で評価する。静的な事前スキャンと失敗復旧などの限界を明示し、モジュール統合上の失敗要因を分析する。

**確認記録**

- Checked: 2026-10-18 · Review: needs-review
- 直近窓より前の基礎研究補充。arXiv履歴v1 2024-01-22、v2 2024-02-29。本文 https://arxiv.org/html/2401.12202v2 のI–II節と公式project/repoを選択確認。本文前にcanonical arXiv、arXiv DOI alias、関連DOI 10.15607/RSS.2024.XX.091、正規化/近似題名を既存351件と照合し一致なし。repo LICENSE全文はMIT（copyright 2024 NYU GRAIL）。AnyGraspのlicense/checkpointを別途取得する旨がREADMEにあり、全依存物がMITとは扱わない。統合方策重みの公開fileは未確認。needs-review: 依存モデル重みと各利用条件を個別再確認。 確認時code HEAD 174c742b6a1866a2da8f75a89e2c544bb77ab5f9、LICENSE blob fd6860b6efb979c66c392959e5cffc98012d6abb。

### ReAct: Synergizing Reasoning and Acting in Language Models

- ID: `AGENT-0107`
- Published: 2022-10-06 · Updated: 2023-03-10
- Authors: Shunyu Yao; Jeffrey Zhao; Dian Yu; Nan Du; Izhak Shafran; Karthik Narasimhan; Yuan Cao
- Venue: ICLR 2023
- Links: [Paper](https://arxiv.org/abs/2210.03629) · [PDF](https://arxiv.org/pdf/2210.03629) · [Code](https://github.com/ysymyth/ReAct) · [Project](https://react-lm.github.io/)
- Tags: ReAct, reasoning-action-loop, tool-use, environment-feedback, transferable-agent, not-physical-robot
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

推論記述と外部ツール・環境への行動を交互に生成し、取得した情報で計画を修正するLLMエージェント。QA、事実検証、ALFWorld、WebShopで評価され、実機ロボット制御の実証ではない。

**主な貢献**

推論と行動の反復を一つのprompt形式へ統合する、robot-agent設計にも転用される汎用エージェント基盤。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。実機ロボット論文ではなく、要求されたAgent基盤の先行研究として収録。 Code license: MIT; https://github.com/ysymyth/ReAct/blob/master/LICENSE.
