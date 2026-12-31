<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# Agent / skill

[← agent](README.md) · [CSV master](../papers.csv)

37 records · Published date 降順（同日 ID 降順）

### Who Decides the Next Move? Phase-Aware Decision Allocation for Efficient Robot-Use Agents

- ID: `AGENT-0343`
- Published: 2026-12-30
- Authors: Jinghong Xu; Shengdong Du; Xiuwen Yi; Jie Hu; Yan Yang; Tianrui Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48877) · [PDF](https://arxiv.org/pdf/2612.48877)
- Tags: PhaseRUA, phase-aware, local-feedback, decision-allocation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

上位VLMは現在の操作段階・対象・制約を選び、繰り返す幾何的修正は視覚・身体feedbackの局所スキルへ委譲する。

**主な貢献**

言語を必要としない再利用スキルを評価タスクから独立したランダム合成場面で学習。重要判断時に上位へ戻すことで呼出し頻度と一回の推論負担の両方を削減。 LIBERO-PRO各120試行で112→113成功、全平均時間10:55→7:41、推論token 55.77%減。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。 HTML表I–II確認：LIBERO-PRO各120試行で112→113成功、全平均時間10:55→7:41、VLM呼出し44.68→36.13、reasoning tokens 99,359→43,946。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Second Nature: Consolidating Experience and Reasoning into the Habits of a Robot-Use Agent

- ID: `AGENT-0334`
- Published: 2026-12-30
- Authors: Lijie Wang; Yiming Wang; Xiaoyu Wang; Zheng Lu; Zhengbo Zhang; Yi Xiong; Yizhou Hong; Chenqing Wang; Fan Yang; Wei Shan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47702) · [PDF](https://arxiv.org/pdf/2612.47702)
- Tags: Second-Nature, habit, deliberation, self-improvement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

推論しながら練習した成功経験を同一モデルの高速な習慣モードにまとめ、失敗兆候で熟考へ切り替える。

**主な貢献**

既知LIBEROタスクで習慣モード84.7%対熟考83.7%、エピソード中央値15倍高速と報告。目標変更時に習慣が妨げとなることも示す。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 公式GitHub https://github.com/NorwegianSmokedSalmon/Second-Nature はREADMEのみ（実装・重み未確認、公開予告）。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Instant-RUA: Less Reasoning through Skill and Program Reuse

- ID: `AGENT-0328`
- Published: 2026-12-29
- Authors: Kangjie Chen; Xiangyu Li; Boyi Sun; Wenxuan Zeng; Choo Sin Wai; Dake Zhong; Puyi Wang; Jinlong Wang; Dongbin Zhang; Yu Zhang; Xianming Liu; Boyang Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46283) · [PDF](https://arxiv.org/pdf/2612.46283) · [Code](https://github.com/chenkangjie1123/Instant-RUA) · [Project](https://chenkangjie1123.github.io/Instant-RUA/)
- Tags: Instant-RUA, program-reuse, contact-alignment, repair
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

成功したプログラムの接触点を個別に再対応付けし、局所修正で不十分な場合にのみ言語モデルへ戻す。

**主な貢献**

固定ライブラリ6sim suiteでFast-RUA\*比8.44倍（共通成功のwall time）・82.6→95.9%。オンライン作成込みでは3.70倍、95.8→95.1%。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 公式project到達確認。 公式Gitツリーに実装を確認、Apache-2.0実装ライセンス（https://github.com/chenkangjie1123/Instant-RUA/blob/HEAD/LICENSE）。 instant\_rua/実装を確認。本文の公開予定記載より後の公開状態。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### SchemaRUA: Bootstrapping and Re-Bootstrapping Motor Skills for Robot-Use Agents

- ID: `AGENT-0327`
- Published: 2026-12-29
- Authors: Dongze He; Qianqian Xu; Zitai Wang; Cong Hua; Qingming Huang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45878) · [PDF](https://arxiv.org/pdf/2612.45878)
- Tags: SchemaRUA, skill-library, fault-recovery
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

低レベル関節制御プログラムを保存し、試行間に既存の歩容を短い校正試験で選択し、全て失敗した場合だけ固定LLMで書き直す。

**主な貢献**

初期ライブラリなし・段階間リセットなしのシミュレーションで四足5段階951/960、過去条件への回帰745/768対435/768。事前に故障ラベルは入力しない。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### SAGE-PhyRUA: Physical Self-Improvement for Precision Manipulation and Force Control

- ID: `AGENT-0321`
- Published: 2026-12-27
- Authors: Wei Xiao; Qi Zhang; Jianan Li; Yunfan Zhang; Maokai Qing; Xiang Zhang; Xuan Hou; Zehui Kong; Yiqing Wang; Jisong Cai; Li Zhang; Yao Mu; Yong Li; Hansen Zhong; Fuxian Huang; Weinan Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.43622) · [PDF](https://arxiv.org/pdf/2612.43622)
- Tags: precision, force-control, physical-self-improvement, optical-alignment
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボット・計測機器を操作するコードと実行時の複数計測値を使い、精密操作の失敗を診断し実機試行で技能を改善する。

**主な貢献**

ねじ組立と光ファイバ結合を含む実機評価。光結合の初回成功時平均1.224mWから最良回3.467mW（手動参考約3.5mW）。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### ImiAgent: Geometry-Grounded Agentic Imitation for Robotic Manipulation

- ID: `AGENT-0319`
- Published: 2026-12-25
- Authors: Hung Mai; Hanh Nguyen; Tuan Do; Bin Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41945) · [PDF](https://arxiv.org/pdf/2612.41945)
- Tags: agentic-imitation, geometric-constraints, harness-refinement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

参照実演の物体間の幾何学関係を現在のシーンへ移し、実践を通じて模倣用ハーネスを改善する。

**主な貢献**

初期のRoboDojo4タスクで、タスク成功だけでなく実演の相互作用制約を守ることを評価。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### One-shot contact-rich manipulation via keypoint-anchored retargeting

- ID: `AGENT-0312`
- Published: 2026-12-24
- Authors: Xinjian Deng; Jianhua Liu; Haozhe Wang; Huishi Huang; Hao Gong; Marcelo H. Ang Jr
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41192) · [PDF](https://arxiv.org/pdf/2612.41192) · [Code](https://github.com/ThoughtToTorque/alk-retarget-anon)
- Tags: keypoint-retargeting, one-shot, precision-assembly, VLM, admittance
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

単一教示から異なる物体・姿勢へ技能を移植する。VLMに離散的な軸端点選択をさせ、マスクと深度の4キーポイントから幾何的に6DoF姿勢を求め、登録とアドミッタンス制御で修正する。

**主な貢献**

シミュレーション300試行の正解選択81%、Qwen3-VL-32B 68%、物理UR3で5タスク34/50。モデル依存のフロントエンド誤りと幾何計算を分離して事前評価。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公式pipeline/simtasks/baselines/testsの公開確認。独自コードMIT: https://github.com/ThoughtToTorque/alk-retarget-anon/blob/main/LICENSE 。専用学習重み未確認。 HTML手法・実験節: VLM離散選択を正解にしたoracle、実モデル、異モデルの同タスク比較。実機5タスク50試行。対象軸やランドマークに依存し万能校正ではない。

### STARS\*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model

- ID: `AGENT-0304`
- Published: 2026-12-24
- Authors: Chang Liu; Sibo Tian; Jiuzhou Lei; Xiao Liang; Minghui Zheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40330) · [PDF](https://arxiv.org/pdf/2612.40330) · [Project](https://stars-disassembly.github.io)
- Tags: STARS-star, recursive-self-improvement, disassembly, RGB-only, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実ロボットの基板分解を対象に、ソース基板で測った姿勢誤差とRGB・ロボット状態からメモとコード技能を反復改訂する。接触技能には部品種ごとに1教示を使う。

**主な貢献**

他基板の情報漏えいを別モデルで監査してライブラリを凍結し、新規モデル呼出しで再利用を評価。技能開始姿勢への到達はソース100%、未見5基板64.6%（分解全工程の完了とは異なる）。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。一次資料リンク先の公式projectを確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML表I: 許容姿勢領域、source board 51/51、未見A〜E 181/280。比較は開始姿勢の計測で全分解/品質保証ではない。OnlineとOffline+（A–D試験から更新）は別条件。

### JevBot: Embodied Decision Models as Efficient Robot-Use Agents

- ID: `AGENT-0298`
- Published: 2026-12-23
- Authors: Tianshan Zhang; Arsh Chawla; Akira Zhao; Yue Yang; Hao Tang; Zeyu Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38446) · [PDF](https://arxiv.org/pdf/2612.38446) · [Code](https://github.com/AIGeeksGroup/JevBot) · [Project](https://aigeeksgroup.github.io/JevBot/)
- Tags: JevBot, decision-model, RURL, keyframe
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / available / unknown

**概要（日本語）**

言語推論文を逐次生成せず、1回のモデル計算で8つの選択問題を解いて手先キーフレームを決め、運動計画器で実行する。

**主な貢献**

実演キーフレーム教師とシミュレーション中の二値報酬RLを組み合わせ、RLBench-18 59.1%、実機120回中100成功と報告。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。一次資料が案内する公式projectの到達確認。 公式repoのrlbench\_rl/robot\_useを確認。ルート実装ライセンス不明。HF公開アダプタ・ヘッド: https://huggingface.co/AIGeeksGroup/JevBot （重みライセンス未確認）。

### RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents

- ID: `AGENT-0294`
- Published: 2026-12-22 · Updated: 2026-12-23
- Authors: Xingwu Zhang; Jingyi Zhang; Yuxi Wei; Fan Feng; Duanyang Du; Changxu Wei; Zhiyu Zheng; Dongzhou Cheng; Xiaojuan Qi; Jiangning Zhang; Jiaxing Huang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.37516) · [PDF](https://arxiv.org/pdf/2612.37516) · [Code](https://github.com/xwzhang221/RUA-Arena) · [Project](https://xwzhang221.github.io/RUA-Arena/)
- Tags: RUA-Arena, recursive-self-improvement, practice-freeze-transfer, benchmark
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

練習・更新物凍結・未見条件への転移の手順でロボットエージェントの自己改善ハーネスを比較する。

**主な貢献**

7ハーネス×3モデル、4ロボット・8室内シーン、4410エピソード。最大held-out成功68.9%、モデル能力と制限時間で優位ハーネスが変化（Isaac Simのベンチマーク、最大値はEmbodiedEvo/GPT-6.3 Astra）。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 公開HTMLを取得し、関連する手法・評価記述を照合。全比較の追試なし。 公式projectの到達を確認。 公式シミュレーションサーバ・評価コードとApache-2.0 LICENSEを確認。HFリンクはOpenUSD資産で重みではない。表2の68.9%はEmbodiedEvo/GPT-6.3 Astraの値。実機汎化とは区別。 2026-12-24再確認: v2の要旨と評価総数はv1と同じ。公式project・コード公開ページとv2 HTML評価節の関連箇所確認。モデル比較最大68.9%はシミュレーション。

### Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration

- ID: `AGENT-0288`
- Published: 2026-12-21
- Authors: Jing Liu; Toshiaki Koike-Akino; Ye Wang; Alexander Schperberg; Kei Suzuki; Pu Wang; Moitreya Chatterjee; Daniel Nikovski
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.35284) · [PDF](https://arxiv.org/pdf/2612.35284)
- Tags: AALS-1T, single-demonstration, micro-practice
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人の1回の遠隔操作例から不足スキルを抽出し、小区間をシミュレーションで練習して組立スキルを段階改善する。

**主な貢献**

卓上板を90度回す課題で7初期向きすべてから目標姿勢へ到達した実験を報告。単一課題の検証で一般化には追加評価が必要。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Scaling Unattended Evolution of Robot-Use Agents in the Real World

- ID: `AGENT-0265`
- Published: 2026-12-16 · Updated: 2026-12-30
- Authors: Ting Mao; Hao Shi; Bin Qiu; Kai Cheng; Yiming Meng; Yanming Shao; Yao Mu; Ping Luo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.27471) · [PDF](https://arxiv.org/pdf/2612.27471) · [Code](https://github.com/PhysicalRSI/COHERE) · [Project](https://hydrofoooil.github.io/COHERE/)
- Tags: COHERE, unattended, real-robot, autonomous-reset, asynchronous-reflection, skill-library
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

実機タスクを行うExecutorと次の初期配置を作るResetterを別々の上位プランナにし、下位実行エージェントを共有する。別系統のWriterとReviewerが完了ログからスキルとツールを整理する。

**主な貢献**

実機5台3身体、延べ200時間超の無人介入運転を報告。v3の10タスク各5試行、記憶なし・進化済みライブラリの新規agentで41/50（82%）対ASPIRE12/50（24%、+58pp）。ロボット横断の技能・ツール再利用も報告。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1の書誌・初稿日および本文の実機フリート評価と公式プロジェクトを確認。既知タスク群・著者環境での実測であり、展開境界にはセッション再起動がある。公式実装のcoevolve/とMIT LICENSEを確認: https://github.com/PhysicalRSI/COHERE/blob/main/LICENSE。外部基盤モデルの重み公開は別。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 要旨では従来の主要手法・評価を確認。改訂箇所の全差分は未確認。 12/31：v3 12/30改訂の要旨・本文タスク別比較表を照合。GitHub COHERE e299a82ac9a3でcoevolve実装とMIT再確認。全変更点未監査。

### RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents

- ID: `AGENT-0254`
- Published: 2026-12-15
- Authors: Weiye Hu; Baijun Chen; Zhangzheng Tu; Chen Jing; Zeming Yang; Zihuan Peng; Zanxin Chen; Yuhao Wang; Shengfang Zhai; Zihan Yang; Jiaheng Zhang; Mingyu Ding; Weinan Zhang; Xiaokang Yang; Yao Mu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.25122) · [PDF](https://arxiv.org/pdf/2612.25122) · [Project](https://scalelab-evolve.github.io/roborsibench.github.io)
- Tags: recursive-self-improvement, skill-transfer, benchmark, physical-verification
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

3環境の30操作課題を三段階の依存グラフにまとめ、エージェントが練習時に蓄積したコード・スキル・メモリの転移を測るシミュレーションベンチマーク。

**主な貢献**

6,000制御ステップの練習後に状態を固定し、未見シードの一発試験で直接練習と前提スキルだけの練習を分離。Table 9では未見15課題で2方式ともゼロショットに対し前提練習で平均成功率が5.3ポイント増えたが、課題別には悪化もあった。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 公式プロジェクトの課題・スコア紹介ページを確認。公開されているサイトのコードはベンチマーク実装や重みではない。

### From My Robot to Yours: Turning Local Experience into Transferable Robot Skills

- ID: `AGENT-0233`
- Published: 2026-12-10
- Authors: Peiyan Li; Tianyi Xia; Yunfan Lou; Yutao Wang; Xiyu Zhu; Tianle Jin; Chengdong Xu; Zihan Wang; Zeding Li; Junjian Chi; Qisen Ma; Wenke Xia; Zhi Wang; Wen Ye; Yixiang Chen; Jiabing Yang; Yuan Xu; Yuze Zhu; Yide Guan; Wenxuan Song; Qiwei Li; Jun Guo; Pinxin Liu; Yingdong Hu; Dong An; Keji He; Chenyang Si; Shiyu Huang; Zhibo Pang; Sizhe An; Xiao Ma; Hanwu Liu; Yan Huang; Liang Wang; Tao Kong; Baoqiu Cui; Tieniu Tan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17072) · [PDF](https://arxiv.org/pdf/2612.17072) · [Project](https://robot-opensauce.github.io/)
- Tags: OpenSauce, skill-transfer, coding-agent, environment-mcp
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

開発・デバッグの経験を、コーディングエージェントが別機体へ持ち運べる明示的スキルに蒸留する。

**主な貢献**

機体に依存しない作業知識と環境固有の操作MCPを分け、新しいロボットごとにスキルを適応する。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–5・公式ページ確認。8シミュレーション基盤・2実機形態の評価は著者設定。転用側に実行・デバッグの試行が必要。

### LoopROS: A Deployable Embodied Recursive Self-Improvement Framework Based on Logical and Physical Constraints

- ID: `AGENT-0232`
- Published: 2026-12-10
- Authors: Meilin Suo; Jun Xie; Junliang Zhang; Huanxu Lin; Yangguang Sun; Zechen Bai; XiaoGuang Ma
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16642) · [PDF](https://arxiv.org/pdf/2612.16642) · [Code](https://github.com/Boxjod/LoopROS_Client) · [Project](https://loopmaster.ai/loopros/?lang=en)
- Tags: LoopROS, self-improvement, physical-constraints, trajectory-editing
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

実演から得る論理的制約で動作区間の選択・評価・再利用を管理し、物理的条件を踏まえて区間ごとの軌道を調整する。

**主な貢献**

論理による経験再利用と、積み上がった軌道誤差を抑える局所調整を同じ自己改善ループに接続する。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–4・公式ページ確認。RoboDojoのスコアと実機デモは別評価。公開クライアントと研究パイプライン全体の範囲は区別。デプロイ用クライアント実装。プランニングを行うBrainとは別。 実装GPL-3.0: https://github.com/Boxjod/LoopROS\_Client/blob/main/LICENSE 。

### Dataset as Policy: Generalizing Dexterity through Agentic Composition

- ID: `AGENT-0231`
- Published: 2026-12-09
- Authors: Jingliang Li; Daoyuan Zhu; Jindou Jia; Jiahua Dong; Tuo An; Yuxuan Hu; Yuman Gao; Jianfei Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.14378) · [PDF](https://arxiv.org/pdf/2612.14378) · [Project](https://jingliangli.com/DaP/)
- Tags: DaP, contact-snippet, skill-graph, tactile-adaptation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

指先の接触変化で実演を短い動作に分け、コーディングエージェントが検索・連結し、新しいロボット作業のプログラムを作る。

**主な貢献**

同一の手と物体クラスで接続候補を作り、実行時に物体座標系・触覚への適応と可動性や衝突の検査を行う。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§2–3・付録実機結果確認。実機40/50は対象機上でのプログラム調整後。公開SharpaDexは元データで、生成プログラムや重みの公開を意味しない。

### RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding

- ID: `AGENT-0226`
- Published: 2026-12-09
- Authors: Bingxuan Li; Yizhuo Wu; Siqi Song; Rui Yang; Tong Zhang; Huan Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.15093) · [PDF](https://arxiv.org/pdf/2612.15093) · [Project](https://robolive-latent2target.github.io)
- Tags: latent-grounding, multi-rate-execution, VLM, robot-use-agent
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLMの注意から連続制御目標を直接読み出し、VLMが組み立てた動作ブロックを別周期で実行する。

**主な貢献**

文章による目標出力を省く読み出し器と20 Hzの制御を分離。シミュレータを止めない評価と実機への転移例を報告。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML手法。公開プロジェクトのコード導線はあるが実装の公開状態は未確認。

### Kinex: One Self-Improving Agent for Every Robot

- ID: `AGENT-0223`
- Published: 2026-12-08
- Authors: Gao, Chenxiao; Qiang, Rushi; Ma, Haitong; Zhao, Yizhou; Tang, Huijie; Zhang, Yuyang; Li, Lening; Li, Na; Dai, Bo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.12448) · [PDF](https://arxiv.org/pdf/2612.12448)
- Tags: ros2, harness, code-as-policy, code-as-skill, sim-to-real
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ROS 2機器層、非同期実行層、必要時に読み込むスキル層を分け、シミュレータと実機の時間処理を揃える。実行経験を単独プログラムか再利用スキルにまとめる。

**主な貢献**

LLM呼び出しなしで動くCode-as-Policyと、LLMが実行時に呼び出すCode-as-Skillを分ける。シミュレーションでのスキル転用と実機双腕の動作を別に評価。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 本文にROS 2構成と評価設定を確認。参照に挙がる別研究の公開物は本実装の公開根拠にしない。

### DexTacHIL-RL: Task-Constrained Human Intervention for Visuo-Tactile Dexterous Reinforcement Learning

- ID: `AGENT-0212`
- Published: 2026-12-03
- Authors: Wang, Ruiqiang; Zhu, Fucai; Lai, Yanhou; Hashimoto, Koichi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05756) · [PDF](https://arxiv.org/pdf/2612.05756)
- Tags: DexTacHIL-RL, dexterous, tactile, human-intervention, skill-coordinate
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視触覚を使った多指ハンドの実機強化学習で、人間の介入と方策を同じ操作座標へ写す。4種類の接触タスクで視覚のみの条件や模倣学習と比較した。

**主な貢献**

手で教えた少数の16自由度キーポーズをタスクごとの経路にし、進み具合を1次元で指示する。汎用的な16自由度制御を学ぶのではなく、経路に沿った操作に介入を絞る。

**確認記録**

- Checked: 2026-12-06 · Review: verified
- arXiv v1の初稿日・書誌・要旨を確認。公開実装・重み・実装ライセンス未確認。

### ToolCraft: Learning State-Changing Manipulation Skills For Robotic Tool Use

- ID: `AGENT-0211`
- Published: 2026-12-03
- Authors: Mandikal, Priyanka; Dass, Shivin; Martín-Martín, Roberto; Grauman, Kristen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.04995) · [PDF](https://arxiv.org/pdf/2612.04995) · [Project](https://vision.cs.utexas.edu/projects/toolcraft)
- Tags: ToolCraft, tool-use, motion-primitives, state-changing-manipulation, contact
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

切る・むく・つぶすといった対象物の状態を変える繰り返し作業を、実演から取り出した動作プリミティブで学習する。シミュレータと実機で、未見形状や人の動画由来の初期動作を扱う。

**主な貢献**

道具を作用させる位置と接触動作の仕方を分け、代表的なスキルから粗く探索して絞り込む。ToolCraftBenchで接触が継続する状態変化を評価する。

**確認記録**

- Checked: 2026-12-06 · Review: verified
- arXiv v1の初稿日・書誌・要旨と本文の手法・評価節を確認。公式プロジェクトのコードは公開予定、リンク先はREADMEのみ。実装・重み・実装ライセンス未確認。

### GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots

- ID: `AGENT-0202`
- Published: 2026-12-01
- Authors: Cherepanov, Egor; Kachaev, Nikita; Ermakov, Aleksandr; Staroverov, Aleksei; Onishchenko, Anatoly; Shodiev, Damir; Pshenitsyn, Artem; Spiridonov, Andrei; Soshin, Konstantin; Krapukhin, Alexander; Zinkovich, Viktoriia; Smirnova, Victoria; Shakhuro, Vlad; Yudin, Dmitry; Panov, Aleksandr I.; Kovalev, Alexey K.; Zemskova, Tatiana
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.02290) · [PDF](https://arxiv.org/pdf/2612.02290) · [Project](https://gigaevo-robotics.github.io)
- Tags: evolutionary-search, paired-rollouts, failure-driven, skill-reuse
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

コーディングエージェントがロボットの閉ループ制御コードを書き、ロールアウトに基づいて進化的に改善する。獲得したスキルや知見、プランナーを次の探索に再利用する。

**主な貢献**

親と派生制御器を同一の条件で走らせ、改善と回帰を比較して候補選択とスキル蓄積に反映する。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式デモとGitHubリンクは確認済みだが、実装の公開ファイルは未確認。

### RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling

- ID: `AGENT-0199`
- Published: 2026-11-30
- Authors: Chi Zhang; Shumin Meng; Yingge Xie; Xiao Long; Zhaoxi Chen; Wanpeng Zhang; Sipeng Zheng; Zongqing Lu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.40946) · [PDF](https://arxiv.org/pdf/2611.40946)
- Tags: asynchronous-execution, skill-scheduling, dagger, latency
- Model size: 9B (local planner)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

計画と実行を並行させるロボットエージェント。スキル実行中に次を準備するか、新しい観測を待つか、中間報告で再計画するかを選ぶ。

**主な貢献**

遅い教師が生徒の観測状態で判断を付ける遅延整合型DAggerで、同じ実時間予算下の計画器を学習する。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML手法を確認。報告された9Bはローカル計画器。公開実装・重み未確認。

### CHASE: Curiosity-Guided Skill Acquisition for Embodied Task Execution

- ID: `AGENT-0190`
- Published: 2026-11-25
- Authors: Zixuan Wang; Wei Zhang; Chenlei Zhu; Naiyu Chen; Xihua Wang; Jie Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34416) · [PDF](https://arxiv.org/pdf/2611.34416)
- Tags: CHASE, active-perception, skill-acquisition, verified-execution
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

情報や技能が不足する部分観測下で、仮説を立てて調査し、必要な技能を実行時に獲得する。

**主な貢献**

情報価値と調査・獲得コストを比較し、探索で得た技能を未使用例で検証する。物理効果と取得証拠を別々に確認する。

**確認記録**

- Checked: 2026-11-27 · Review: verified
- arXiv書誌・公式PDFリンク・HTML §3–4。シミュレーションと実機で評価。

### Skeptic: Grounding Failure Diagnosis for Robot Skill Discovery

- ID: `AGENT-0189`
- Published: 2026-11-25
- Authors: Wenfang Sun; Jianghao Deng; Wenzhe Yin; Yingjun Du; Cees G. M. Snoek
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33560) · [PDF](https://arxiv.org/pdf/2611.33560)
- Tags: Skeptic, failure-diagnosis, skill-library
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実行失敗を物理的な不可能と誤認して技能探索を終える問題を、実測ログと技能採用条件で扱う。

**主な貢献**

深度と自己状態の観測を診断と分け、技能採用には独立再現に加えて元プログラムの開発時成功を求める。

**確認記録**

- Checked: 2026-11-27 · Review: verified
- arXiv書誌・公式PDFリンク・HTML §3–4。固定モデル・同じプログラム改訂予算で評価。基盤LLMの重みは本手法の配布物と区別。

### RESET: One Demonstration, One Verified World, Self-Improved Skills Across Embodiments

- ID: `AGENT-0192`
- Published: 2026-11-24 · Updated: 2026-11-25
- Authors: Zheng Sun; Zhuo Li; Zhihao Li; Hengyi Sim; Ge Wang; Ziyue Zhu; Mingkai Jia; Fei Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.31894) · [PDF](https://arxiv.org/pdf/2611.31894) · [Code](https://github.com/ZainZh/RESET) · [Project](https://zainzh.github.io/RESET/)
- Tags: RESET, real-to-sim, verified-world, frozen-scorer, skill-programs
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

各タスク1回の実演からシミュレーション環境と固定の成功判定器を組み立て、再生軌道とシルエットで環境を照合する。コーディングエージェントがシミュレーション内でノード単位の失敗を使って技能コードを更新する。

**主な貢献**

復元誤差の検証と技能改善を分離し、生成済みのコードは実行時にLLMを呼ばない。論文では4機体で実機223/280成功。うちG1の試験範囲は4タスク。

**確認記録**

- Checked: 2026-11-28 · Review: verified
- arXiv v2 §§3–4と公式README。2026-11-24初稿、11-25 v2。公開は再構築世界・32凍結プログラム・シミュレーション実行器・判定器・試験配置。エージェント改善パイプライン・生実演・実機スタックは配布範囲外。公開コードMIT: https://github.com/ZainZh/RESET/blob/main/LICENSE 。

### Contact Harness: Enabling VLM Agents to Perform Contact-Rich Manipulation

- ID: `AGENT-0186`
- Published: 2026-11-22
- Authors: Shan, Shilin; Hu, Yuxuan; Zhou, Chuhao; Dong, Yimeng; Hou, Bohan; Bai, Jiaqi; Ma, Boyu; Dong, Jiahua; Yang, Jianfei
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.29377) · [PDF](https://arxiv.org/pdf/2611.29377) · [Code](https://github.com/NTUMARS/Contact-Harness) · [Project](https://github.com/NTUMARS/ContactHarness)
- Tags: contact, force-feedback, VLM-agent, compliance
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

視覚と言語だけでは判断しにくい接触状態を、力の信号・作業段階・再利用可能なスキルからVLMで判断する。

**主な貢献**

上位の状態判断と、局所的な力計測に基づくコンプライアント動作を分ける。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1要旨と著者結果・公開実装。ROKAEで事前把持済み15種類のコネクタ136/150挿入。Franka・Contact-4実装確認、ROKAE実験全体の再現は未確認。 実装ライセンス: MIT (https://github.com/NTUMARS/Contact-Harness/blob/HEAD/LICENSE)。

### EvoTER: Evolving Embodied Agents via Tool-Use Experience and Reflection

- ID: `AGENT-0180`
- Published: 2026-11-20
- Authors: Yingting Zhou; Yuyin Zhou; Yongliang Wang; Haoran Li; Dongbin Zhao
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.27797) · [PDF](https://arxiv.org/pdf/2611.27797) · [Project](https://evoter-project.github.io/)
- Tags: EvoTER, tool-use, reflection, recovery, skill-reuse, validation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

探索時の操作ログから、診断役が再利用可能なツール利用規則・完了条件・復旧手順を提案し、別の検証役が新しい全タスク試行で採否を決める。各段階でモデル、ツール、ハーネスは固定。

**主な貢献**

探索、規則改訂、再試行での検証を分離。RoboCasa365 Target50の空ライブラリからの比較で53.6%から80.4%と報告。一部の未見評価はVLA側の未見性を指し、エージェント開発試行まで完全に分離した主張ではない。

**確認記録**

- Checked: 2026-11-23 · Review: verified
- arXiv v1と公式プロジェクトを確認。シミュレータの特権情報は探索停滞時の診断に限定され、検証・実行には使わない。実装、重み、実装ライセンスは未確認。

### Alignment Drives Reuse: Learning Generalizable Robot-Use Agents from Heterogeneous Experience

- ID: `AGENT-0178`
- Published: 2026-11-19
- Authors: Ziyue Wang; Yaopeng Yang; Liyi Zhou
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.26376) · [PDF](https://arxiv.org/pdf/2611.26376)
- Tags: UniCraft, skill-reuse, embodiment-adapters, execution-feedback, cross-embodiment
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測・座標・操作を共通形式にそろえ、異なるシミュレータやロボットで得た実行経験から共有スキルを改善する。

**主な貢献**

実演や基盤モデルの重み更新に頼らず、実行フィードバックを使ってスキルと呼び出し規則を修正する。固定済みスキルを新しいアダプターで再利用するRoboDojoの固定レイアウト評価は42課題各5試行で115/210成功と報告。

**確認記録**

- Checked: 2026-11-22 · Review: verified
- v1のみ。https://arxiv.org/html/2611.26376v1 §§3–4・表4を確認。数値は固定シード・レイアウトで特定エージェントを用いた著者のシミュレーション結果。実機での改善幅、公式コード、固有重み、実装ライセンスは未確認。

### InstAgent: A Recursively Self-Improving Agent Operating System for Heterogeneous Robot Collaboration

- ID: `AGENT-0164`
- Published: 2026-10-16
- Authors: Haoyang Luo; Junhao Qin; Jingyan Cao; Yi Huang; Guangjie Yang; Xiaoyu Chen; Haotao Lu; Tianxiang Gui; Ye Shi; Jingya Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.23098) · [PDF](https://arxiv.org/pdf/2610.23098) · [Project](https://instagent01.github.io/)
- Tags: multi-robot, behavior-tree, procedural-memory, recursive-self-improvement, handoff-verification
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

異種ロボットの能力と引継ぎ条件を実行可能な行動木にまとめるROS 2ベースのシステム。実行フィードバックで協調手順を修正し、検証済みの行動木と適用条件の文書を再利用する。共有画像・説明・位置・時刻メモリが計画と診断を支える。

**主な貢献**

G1・Go2・ALOHAの固定チームで20課題、3モデル、4条件の計480実機試行を実施。更新済み経験は経験なしの行動木に比べ成功率を15〜25ポイント改善と著者報告。評価中は経験ライブラリを固定しており、モデル重みの自己更新ではない。新しいロボットチームや長期運用への転移は今後の課題。

**確認記録**

- Checked: 2026-10-19 · Review: verified
- 2026-10-06〜19の選択増分調査。本文前にcanonical arXiv/version/DOI alias・正規化/近似題名を既存355件と照合し一致なし。arXiv履歴はv1=2026-10-16のみ: https://arxiv.org/abs/2610.23098 。本文III・IVで手法、凍結経験ライブラリ、同一回復予算、実機評価範囲を確認: https://arxiv.org/html/2610.23098v1 。公式projectはHTTP 200で確認。配信UIはCode Coming Soon、公的repo URL未確認と明記: https://instagent01.github.io/assets/site.js 。公開実装は未提供と明示されるためcode\_status=unavailable。実装ライセンスと配布重みは未確認でunknown。論文のarXivライセンスを実装へ転用しない。 実行・数値再現なし。 E0→E2の差は再利用と改訂保持の複合差で、改訂保持を狭く比較するE1→E2は3モデルで10/17.5/15ポイント。

### MUCO: A Mani-Unit-Structured Manipulation Framework for Compositional Long-Horizon Robot Tasks

- ID: `AGENT-0161`
- Published: 2026-10-14
- Authors: Xiangyi Wei; Hanzhe Yao; Jingwen Shang; Zhenhong Wu; Yang Li; Changbo Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.19913) · [PDF](https://arxiv.org/pdf/2610.19913)
- Tags: MUCO, Mani-Unit, skill-composition, heterogeneous-policy, visual-verification, local-recovery, long-horizon, VLA-executor, experimental-placeholders
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

長期操作を、局所目標・開始条件・成否判定を持つ再利用可能なMani-Unitへ分解する。凍結した能力レジストリから実行器を選び、視覚検証に応じて次の単位へ進むか、現状態から再試行・別実行器への切替を行う。初稿の提案手法の評価値は未記入。

**主な貢献**

操作単位と実行方策を分離し、共通キー・実行器別アダプタ・事前校正した成功率で異種方策を統合する設計。確認済みの前半を再実行せず局所回復する仕組みを示すが、定量的効果は初稿では検証できない。

**確認記録**

- Checked: 2026-10-16 · Review: needs-review
- arXiv absの書誌・履歴を確認（v1: 2026-10-14、改訂なし）。HTML Method・ExperimentsとPDF pp.6–7を照合: https://arxiv.org/html/2610.19913v1 。表2のMUCO行、表3〜6の実験値は未記入で、複数表がplaceholdersと明記。RoboTwinのタスク名・実行器詳細等も後続版に記載予定。要旨の優位性主張は採用せず、評価完了の再確認が必要。VLAは登録可能な実行器の一種で、主要貢献は方策非依存の単位再利用・実行調停のためagent/skill。論文内と題名検索で公式project・公開実装・重み・実装ライセンスを確認できずunknown。確認範囲は初稿2026-10-02〜10-15の選定候補、確認日はJST。

### ChunkAct: Action Chunking for Agentic Robotics

- ID: `AGENT-0155`
- Published: 2026-10-13
- Authors: Bingxin Xu; Wenrui Bao; Xinxin Liu; Jiawei Zhou; Yuzhang Shang; Emilio Ferrara
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.18874) · [PDF](https://arxiv.org/pdf/2610.18874)
- Tags: action-chunking, procedural-memory, LLM-planning, VLA-tools, robot-manipulation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

LLMエージェントが知覚・制御・VLAツールを一手ずつ呼ぶ負荷を減らす。オフラインで手続き記憶を実行可能な動作チャンクに編成し、オンラインでは一回の呼び出しで連鎖実行し、失敗時だけ構造化されたエラーをプランナーへ返す。

**主な貢献**

エージェントの記憶を複数プリミティブの実行手順へ事前コンパイルし、LLM呼び出しを個々の動作から意思決定単位へ移す。LIBERO-Proで既存エージェント系比較より成功率5.0ポイント増、LLM呼び出し2.9分の1と著者報告。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- arXiv v1・著者・要旨・本文の方法/実験・PDFリンク確認: https://arxiv.org/abs/2610.18874 ; https://arxiv.org/html/2610.18874v1 。本文に公式実装・重みの公開先を確認できず、公開状況はunknown。VLAは呼び出されるツールであり本研究の主貢献はエージェントのスキル実行効率。実機汎用性は未検証。後日著者の公開先を再確認。

### BT-Agent: Deploying Onboard Robot Agents with Behavior Trees and Multi-Fidelity Evaluation

- ID: `AGENT-0151`
- Published: 2026-10-09
- Authors: Fabio Hübel; Adam Lilja; Yue Yin; Siming He; Claire Tomlin; Shankar Sastry; Jonas Frey; Marco Pavone
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.13862) · [PDF](https://arxiv.org/pdf/2610.13862) · [Code](https://github.com/fabiohuebel/bt-agent)
- Tags: behavior-tree, onboard-inference, structured-failure-feedback, runtime-guards, multi-fidelity-evaluation, real-robot, Spot
- Model size: Qwen3.5 NVFP4 4B/9B/27B/122B-A10B; onboard 9B
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

LLMが事前定義のbehavior-tree技能を選択し、技能内の局所guardが実行条件と中断を管理するonboard robot agent。161タスクのtext評価、39タスクのHabitat評価、SpotとJetson Thor上の9Bモデルによる実機試験を接続する。

**主な貢献**

モデル判断を待たずに技能を停止させ、構造化した失敗診断で再試行・再計画を支える実行interfaceを設計。共通161タスクで最良Act/ReAct比の成功率差は4Bで10.1、9Bで5.0percentage points、実機は11/15成功。

**確認記録**

- Checked: 2026-10-12 · Review: verified
- abs履歴v1=2026-10-09、改訂なし。Oct12 cs.RO announcementから発見しcanonical arXiv/DOIとnormalized/fuzzy/subtitle title matcherで既存一致なし。HTML §§III,V,VIを選択確認: https://arxiv.org/html/2610.13862v1 。text成功の57.3%のみHabitatでも成功、10.9倍throughputはtimeout除外。固定技能・scene prior・人のmotion承認に依存し、guardの19msはcommanded velocityで物理停止保証ではない。公式repo READMEが論文を明示し実装runtime.pyとApache-2.0全文を確認。public commit f90990ea9e842c07e4844ff59eebe33b1ea2185a=2026-10-12。https://github.com/fabiohuebel/bt-agent/blob/main/docs/RELEASE\_READINESS.md とLICENSE-SCOPE.mdではcompanion benchmarkは再配布許可待ち、weights/assets/recordings未同梱、release自体のlive robot検証未実施。コードlicenseはデータ・重みへ拡張されず、専用重み配布未確認。project URLはREADMEにあるが取得失敗で空欄。PDF未保存。

### Skill-SLM: Agent Skill-driven Small Language Models for Reliable Robot Operation

- ID: `AGENT-0141`
- Published: 2026-10-07
- Authors: Wenhao Wang; Yanyan Li; Jiawei Yuan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.10812)
- Tags: small-language-model, context-free-grammar, skill-composition, progressive-orchestration, onboard-uav
- Model size: Llama 3B/8B; Qwen3 4B/8B with LoRA; onboard Q4\_K\_M
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

小型言語モデルのrobot操作を、課題の丸ごと模倣からtask分解/skill合成へ組み替える。robot操作意味を反映するCFGでskillを抽出し、LLM教師から分解と段階的code合成を学ぶ。

**主な貢献**

skill-aware CFG、技能document、分解/合成の別LoRA adapter、progressive orchestrationを統合。Jetson Orin NX搭載UAV/地上車で、既知pattern・新組合せ・新能力の課題群を評価。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- v1初稿・著者・題名、HTML III-B,C,D/IV-A,Cを確認: https://arxiv.org/html/2610.10812v1 。各skillのrobot APIへのgroundingはhuman expertが行い、300training instruction由来の教師データで学習。3/4/8Bは再利用SLMbackboneで研究独自total規模/公開重みではない。未知能力は準備されたskill/APIとCFG範囲であり自由な新技能獲得と区別。本文リンクと題名/著者検索で実装・独自重み・LICENSE未確認、各unknown。追補は専用release/データとskill外指示評価。

### SharedKV-BT: Node-Local Typed Decisions for Behavior-Tree Agents

- ID: `AGENT-0146`
- Published: 2026-10-05
- Authors: Naoki Wake; Justin Wagle
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.07327)
- Tags: behavior-tree, typed-decision, shared-kv, node-local-candidates, external-postconditions
- Model size: Qwen2.5-3B-Instruct; additional Qwen3-4B check
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

事前定義behavior treeの現在ノードに必要な技能・引数候補だけを提示し、共通prefixのKVを再利用して候補を並列採点する。独立した実行系と外部postconditionが動作順序と達成確認を管理する。

**主な貢献**

prefix再利用の速度、ノード局所interfaceの選択精度、実行gateの役割を分離評価。promptを揃えた自己回帰decodeより意思決定が2.36–4.15倍速く、Adaptive PickPlaceの完了率は局所候補で18/30、全候補で0/30。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- arXiv履歴v1=2026-10-05、改訂なし（commentsのlast updatedも同日）。HTML §§III,IV-B,IV-C,VIを選択読解: https://arxiv.org/html/2610.07327v1 。Robosuite Stack/PickPlace/NutAssemblySquare/Door、RoboCasa NavigateKitchen、WindowsAgentArena固定3taskで評価。実機/未知taskへの一般化は未検証。手作業structured state/事前BT/候補/技能/一部sim内部postconditionに依存し、候補なし時の信頼できる棄権や任意のfield互換性保証は未解決。18/30は公開candidate順のみ、順序を変えた閉ループ頑健性は未評価。公式実装/専用重み/実装licenseをHTML/absと題名限定検索で確認できずunknown、base modelの公開と区別。PDFは取得していない。

### Skill2Real: Agentic Skill Learning for Zero-Shot Sim-to-Real Robot Manipulation

- ID: `AGENT-0124`
- Published: 2026-10-02
- Authors: Xincheng He; Siyu Ma; Chang Yu; Yunuo Chen; Yanjia Huang; Ying Nian Wu; Yin Yang; Chenfanfu Jiang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.02788)
- Tags: Skill2Real, executable-skills, hierarchical-memory, sim-to-real, PVG, validation-gated-learning
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

Proposer・Verifier・Governorの役割を分け、シミュレータの評価情報を用いて実行可能な技能を検証・蓄積する。まず局所操作のCerebellumを学習・凍結し、その技能を組み合わせるBrainを学習する。凍結した二階層の技能記憶を共通API経由で実機へ移す。

**主な貢献**

LIBERO-90でSolが学習した凍結技能をAstraで評価すると、未学習のLIBERO-Pro Longで成功率2.0%から56.3%へ改善。UR5eの実機4課題では平均78.75%を報告。Verifier/Governor除去でPro Longが各17.3/13.3ポイント低下し、検証を伴う技能記憶更新の効果を調べた。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- 本文取得前にrevisionなしarXiv ID/DOIと正規化/類似タイトルをローカル比較し一致なし。https://arxiv.org/abs/2610.02788 で正式著者・v1 2026-10-02 04:25:12 UTC・改訂なしを確認。HTML https://arxiv.org/html/2610.02788v1 の§3、§4、§5.1/5.2/5.3/5.4、§6およびApp.B.4〜B.6を選択読解。転移対象はモデルparameterではなく凍結したコード/API技能の知識でありagent/skillと分類。LIBERO-Pro Long checkpoint系列は20task各10seedで、別の固定C3/B3比較は10task各20trialの独立記録なので数値を混在させない。実機4task各20trial。Verifierはsimulation trainingでprivileged evidenceを使うがtarget evaluationには参加せず、実機転移はtask-policy fine-tuneや技能記憶更新なし。特権の効果だけを切り分けるにはpublic-only Verifier対照が必要とApp.B.6に記載。本文の公開リンクと正式タイトル/著者による公開検索で公式実装・専用重み・実装ライセンスは未確認、すべてunknown。PDF未取得。 §6では現状はpure code-as-policyで、end-to-end policyをcallable toolとして組み込むのは将来課題。VLM推論遅延と狭い場所のreactive controlが残る。

### Voyager: An Open-Ended Embodied Agent with Large Language Models

- ID: `AGENT-0108`
- Published: 2023-05-25 · Updated: 2023-10-19
- Authors: Guanzhi Wang; Yuqi Xie; Yunfan Jiang; Ajay Mandlekar; Chaowei Xiao; Yuke Zhu; Linxi Fan; Anima Anandkumar
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2305.16291) · [PDF](https://arxiv.org/pdf/2305.16291) · [Code](https://github.com/MineDojo/Voyager) · [Project](https://voyager.minedojo.org/)
- Tags: Voyager, skill-library, lifelong-learning, code-generation, Minecraft, not-physical-robot
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

Minecraftで探索とスキル獲得を継続するLLMエージェント。自動カリキュラム、検索可能な実行コードのスキルライブラリ、環境feedback・エラー・自己検証による反復修正を使う。実機ロボット制御の評価ではない。

**主な貢献**

実行可能コードの蓄積・検索と自動探索を組み合わせ、再利用可能スキルを継続獲得する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公開実装MIT。仮想embodied agentであり、物理ロボットへの直接評価ではない。 Code license: MIT; https://github.com/MineDojo/Voyager/blob/main/LICENSE.

### Learning Latent Plans from Play

- ID: `AGENT-0169`
- Published: 2019-03-05 · Updated: 2019-12-20
- Authors: Corey Lynch; Mohi Khansari; Ted Xiao; Vikash Kumar; Jonathan Tompson; Sergey Levine; Pierre Sermanet
- Venue: CoRL 2019 (PMLR 100, 2020)
- Links: [Paper](https://arxiv.org/abs/1903.01973) · [PDF](https://proceedings.mlr.press/v100/lynch20a/lynch20a.pdf) · [Project](https://learning-from-play.github.io/)
- Tags: supporting-foundation, Play-LMP, latent-plan, goal-conditioned-policy, learning-from-play, self-supervised-control, simulation-only
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

非分節・非ラベルの人間teleoperation遊びデータから再利用可能な潜在計画と目標条件付き制御を同時学習するPlay-LMP。言語モデルを使うAgentではなく、後年のロボットskill・潜在計画学習を支える基礎研究として収録する。

**主な貢献**

系列全体からの計画認識分布と始点・目標からの計画提案分布をKLで整合し、計画条件付き方策が行動を再構成する。単一シミュレーション環境18課題で画像入力69.4%、真値状態入力85.5%の平均成功を報告し、両条件を区別する。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- agent/skillの潜在計画基礎を補う選択的backfill。本文前にarXiv/DOI alias・正規化/近似題名を既存376件と照合し一致なし。arXiv履歴で初稿2019-03-05/v2 2019-12-20、PMLR https://proceedings.mlr.press/v100/lynch20a.html でCoRL書誌を確認。v2 HTML https://arxiv.org/html/1903.01973v2 §§3–4/Appendix A.5を選読。画像入力の69.4±10.8は3訓練seedの区間、対照BC66.5±12.1。85.5%は状態入力で画像性能ではない。学習データ量/収集法は対照と異なり、同一room内の目標一般化であり未知環境や実機への保証なし。単一目標状態で表現できる課題と比較的均衡した遊びデータを仮定。論文はcode/data availableとするが公式projectの配布先と実装license/重みを今回確認できずunknown。第三者再実装を公式扱いせず。PDF URLはPMLR提供先を検証、ファイル保存/独立再現なし。
