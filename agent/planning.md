<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# Agent / planning

[← agent](README.md) · [CSV master](../papers.csv)

42 records · Published date 降順（同日 ID 降順）

### KalmanAgent: Prediction and Update for Autonomous Dynamic Robotic Manipulation

- ID: `AGENT-0354`
- Published: 2026-12-31
- Authors: Qijin Song; Weibang Bai
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50234) · [PDF](https://arxiv.org/pdf/2612.50234)
- Tags: moving-target, adaptive-sampling, prediction-update, latency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

KalmanAgentは古い観測からの予測を新しい観測で独立検査し、予測不確かさに応じ観測頻度を変える凍結agent用framework。

**主な貢献**

16速度条件simで動的把持を評価し、四足manipulatorでも検証。推論から把持までの時間を含む観測・コミット判断が貢献。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### Can an Embodied Agent Act Now? AuthActBench: A Diagnostic Benchmark for Authorization-Aware Action under Visual Uncertainty

- ID: `AGENT-0346`
- Published: 2026-12-30
- Authors: Yeseul E. Chang; Woosang Lim; Jaewoo Lee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49213) · [PDF](https://arxiv.org/pdf/2612.49213)
- Tags: authorization, uncertainty, benchmark, first-action
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚から識別できない二物体について、権限と識別情報を独立に交差させた評価で、不確実な状態から許可された行動だけを選べるかを測る。

**主な貢献**

16厨房384件と72住宅6120件。候補明示で一部APIモデルの4条件全正答率72%以上だが、単純な低違反率は誤認を隠し得る。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### Neso-Flash: Decoupling Thinking and Acting for Fast Robot-Use Agent

- ID: `AGENT-0345`
- Published: 2026-12-30
- Authors: Pengchong Qiao; Kehan Li; Zesen Cheng; Minghao Zhu; Kun Xiang; Bohan Hou; Xin Li; Siteng Huang; Minghua Zeng; Min Fu; Yaxi Zhao; Siheng Li; Chengju Liu; Jianfei Yang; Deli Zhao; Mingxiu Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49170) · [PDF](https://arxiv.org/pdf/2612.49170)
- Tags: RUA, Thinker-Actor, hierarchical-RL, inference-efficiency
- Model size: 27B base
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

Nesoの同一モデル内で推論を担うThinkerと非思考モードで閉ループ操作するActorを分離し、文脈を引き継いで小課題ごとに実行・報告する。

**主な貢献**

LIBEROで元のNeso-27B比4.17倍行動スループット、成功episodeの壁時計2.18倍高速（sim overhead除外）。階層進捗報酬と共有prefix学習を組み合わせる。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### Do We Need Agents at Test Time? Rethinking Agentic Vision-and-Language Navigation

- ID: `AGENT-0344`
- Published: 2026-12-30
- Authors: Liwei Zhu; Sen Wang; Leyan Zhou; Yunfei Bao; Miao Kang; Jie Wang; Sanping Zhou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49133) · [PDF](https://arxiv.org/pdf/2612.49133) · [Project](https://Liwei-Zhu.github.io/A2G/)
- Tags: A2G, offline-agent, policy-graph, VLN
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

複数agentによる推論と失敗分析を事前に行い、実行時に新たな上位plannerを呼ばなくても観測に応じて分岐する方策グラフへ変換する。

**主な貢献**

R2R-CE訓練split5%使用で単眼Val-Unseen成功82.1%。固定graphだが実行分岐は観測に依存。G1実機コード等の公開予告は実物確認と区別。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。公式プロジェクトの到達確認。 公式repo https://github.com/Liwei-Zhu/A2G はREADME・プロジェクトサイト素材等で、READMEは実装・グラフ・重みの将来公開を予告。現在の公開実装と区別。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### ThinkTime-Bench: How Fast Must a Robot Think?

- ID: `AGENT-0339`
- Published: 2026-12-30
- Authors: Junheng Liang; Yuhang Yao; Tianyu Shi; Noah Feng; Pengbin Feng; Anna Min; Yuxuan Li; Xian Wang; Yuyi Zhi; Yujia Zhang; Zeyu Wang; Dangen She; Junfan Zhu; Xiaotong Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48092) · [PDF](https://arxiv.org/pdf/2612.48092) · [Code](https://github.com/Vincent-Leon/ThinkTime-Bench) · [Project](https://vincent-leon.github.io/ThinkTime-Bench/)
- Tags: ThinkTime-Bench, inference-latency, real-time-evaluation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

推論中も時間が進むシミュレーションで、モデル呼出し時間を課したときの操作性能を意思決定の品質と時間効率に分ける。

**主な貢献**

同一GPU想定の1分予算で毎回熟考する方式のスコア保持39–64%。従来の停止中の推論から時間制約スコアを近似（MAE0.005–0.031）。ハードウェア実機の測定とは別。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。公式プロジェクトの到達確認。公式repo f78d65e965b4：exp/の実装を確認。リポジトリに明示ライセンスファイル・READMEのライセンス記述を確認できず。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### CellRUA: A shared runtime for industrial robot-use agents

- ID: `AGENT-0335`
- Published: 2026-12-30
- Authors: Fan Mo; Yichen Jiang; Tian Lyu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47752) · [PDF](https://arxiv.org/pdf/2612.47752)
- Tags: CellRUA, industrial-runtime, scheduling, calibration, evidence
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

工場セルの複数ジョブを対象に、割当と任意の再計測・工程別の完了報告受理を統合する共有実行環境。

**主な貢献**

MuJoCo三腕144ボードで期日優先1215/1728→rollout1250/1728。queue-aware計測で同数納期内かつ39回減。製品群間で+61と−26のトレードオフ。実時間保証・実機安全は未検証。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations

- ID: `AGENT-0331`
- Published: 2026-12-29
- Authors: Suhwan Choi; Jaeyoon Jung; Seonghu Jeon; Woojin Cheong; MinSeo Kim; Tongmin Kim; Jin Hyeon Kim; Junsu Kim; Kyochul Jang; Junhyeok Choi; Hyunkoo Lee; Seungryong Kim; Youngjae Yu; Sunghwan Hong; Yunsung Lee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47164) · [PDF](https://arxiv.org/pdf/2612.47164) · [Code](https://github.com/worv-ai/WoRV-0) · [Project](https://worv-ai.github.io/worv-0)
- Tags: WoRV-0, memory, reasoning, adaptive-keypose
- Model size: 9B
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

記憶・推論・行動を1会話に記録し、テキストのAdaptive Keyposeで制御・観測要求を表現する9B VLM。

**主な貢献**

26K simデモ、401 H200 GPU時間の教師あり学習でRoboMME93.1%、LIBERO-PRO71.5%。実機一般化はこれらの数値からは保証されない。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 公式project到達確認。 公式Gitツリーに実装を確認、Apache-2.0実装ライセンス（https://github.com/worv-ai/WoRV-0/blob/HEAD/LICENSE）。 worv0/推論コードと評価例を確認。 重み: https://huggingface.co/worv-ai/WoRV-0-9B（CC BY-NC 4.0、safetensors4分割・追加MTP（コードのライセンスとは別）のファイル一覧を独立確認）。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation

- ID: `AGENT-0329`
- Published: 2026-12-29
- Authors: Peiran Wu; Yunze Liu; Jing Wang; Haonan Ge; Yuchao Gu; Jin Cao; Yunong Liu; Zhuoyang Zhang; Wenkun He; Yecheng Wu; Dantong Niu; Zhen Dong; Yuke Zhu; Linxi Fan; Song Han; Han Cai
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46308) · [PDF](https://arxiv.org/pdf/2612.46308) · [Project](https://robota-ai.github.io/robota-pd/)
- Tags: Robota-PD, privileged-distillation, RL
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同じ初期状態から特権情報を持つ同系統VLM教師と学生を比較し、報酬・advantage経由でのみ蒸留する。

**主な貢献**

FastでLIBERO13.3→46.3%、zero-shot RoboDojo17.7→29.3%、思考token2.5〜2.7分の1。Liteは4-suite71.3%（6k+ GPU時間）対PEAR74.4%（20k+）。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 公式project到達確認。 公式 https://github.com/robota-ai/robota のrobota-pd/はREADMEと画像のみ。実装全体は公開予定、Apache-2.0の親repo表記だけで実装公開とは扱わない。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### When Must a Robot Plan Change? Safety Judgements and Action Changes in Language Models

- ID: `AGENT-0326`
- Published: 2026-12-29
- Authors: Shrish Choudhary
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45801) · [PDF](https://arxiv.org/pdf/2612.45801)
- Tags: safety-evaluation, plan-change, ambiguity
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

危険な事実だけが異なる言語計画ペアで、安全判断と実際の選択を分けて評価する。

**主な貢献**

39ペア中、別計画を強制するのは8。64不確実状態のうち26は両単一状態最適と異なる行動が必要。正しい安全表でも選択違反が残る。テキスト実験。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 個別実装・重みの公開は未確認。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents

- ID: `AGENT-0315`
- Published: 2026-12-24 · Updated: 2026-12-28
- Authors: Zhexuan Xu; Yuchen Yan; Zuojun Li; Ke Cheng; Changwei Peng; Hao Lin; Chunyang Zhu; Zhen Guo; Zhanpeng Huang; Ranwen Jia; Caizimu Shen; Jialin Zhang; Xu Fu; Lei Ke; Zhijun Chen; Yanghao Li; Wenhao Tang; Wenbo Li; Yinuo Chen; Qi Yao; Ke Yang; Weiyang Wang; Shengbang Liu; Yufan Chen; Haoyang Yu; Tianlin Li; Quanlu Zhang; Boxun Li; Feng Gao; Chao Yu; Yu Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41437) · [PDF](https://arxiv.org/pdf/2612.41437) · [Code](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1) · [Project](https://rua-r1.github.io)
- Tags: RUA-R1, online-RL, heterogeneous-simulators, robot-use, frontier-curriculum
- Model size: 27B base
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

汎用ロボットエージェントを7シミュレータ・5物理エンジン・10身体の13,890シナリオでオンラインRL学習する。共通幾何インターフェースと非同期収集を用いる。

**主な貢献**

固定更新予算でシミュレータ多様性と難度境界に沿うカリキュラムを評価。v2の9ベンチ平均57.3（8操作成功率とArkPaint類似度の混合）、LIBERO89.0%、未見LIBERO-PRO83.8%。旧版の4ベンチ平均80.0%とは別の集計。物理4プラットフォームへの転移を報告。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。一次資料リンク先の公式projectを確認。 指定再現branchの公開コードを確認。HF公式18 shardのモデル、Apache-2.0: https://huggingface.co/RLinf/RUA-R1 。独自コードApache-2.0: https://github.com/RLinf/RLinf/blob/reproduce/rua-r1/LICENSE 。専用重みは別途記載の確認範囲。 HTML手法・評価表確認。比較は複数シム統合訓練、公開重みの自前動作検証なし。 2026-12-29再確認: v2 HTML https://arxiv.org/html/2612.41437v2 Table 1–2 captionと要旨確認。7訓練simと8種の統合対応を区別。9ベンチ平均57.3は8操作成功率+ArkPaint画像類似度であり旧4ベンチ80.0と直接比較できない。LIBERO89.0、LIBERO-PRO zero-shot83.8%。 公式project到達確認。

### $\\eta\_0$: On the Emergence of Robot Use Capabilities in Agentic Models

- ID: `AGENT-0309`
- Published: 2026-12-24
- Authors: Yifei Zhang; Zezheng Huai; Jinhao Wu; Yitong Chen; Yubang Wang; Yang Wang; Changyi Li; Yuhao Xu; Haocheng Xu; Jiahao Lu; Shicheng Fang; Sixian Li; Haozhe Zhang; Xuyang Ge; Lei Xiao; Pengfang Qian; Qiming Fan; Yikang Zhou; Jingjing Gong; Yang Gao; Jing Huo; Jie Tang; Hechang Chen; Yuxin Wang; Kai Lv; Xipeng Qiu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40976) · [PDF](https://arxiv.org/pdf/2612.40976) · [Code](https://github.com/OpenMOSS/OpenETA) · [Project](https://openmoss.ai/OpenETA/index.html)
- Tags: ETA0, robot-use-agent, OpenETA, simulation-transfer, one-shot
- Model size: 27B
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

共通のOpenETAインターフェースで観測と動作を反復選択する27Bエージェント。成功シミュレーション軌跡を用いた追加学習と実機データ併用の構成を比較。

**主な貢献**

38 LIBEROタスク2,083成功軌跡のみの微調整で24 RoboCasaタスク25→50.4%、物理Frankaの移動物体回復5/5。実・シミュレーション併用版の実機29/30とは別条件。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。一次資料リンク先の公式projectを確認。 公式OpenETA runtime・シミュレーション・評価コードApache-2.0: https://github.com/OpenMOSS/OpenETA/blob/main/LICENSE 。HF公式27Bモデル18 shard、Apache-2.0: https://huggingface.co/OpenMOSS-Team/ETA0-27B 。外部モデルや環境の条件別。 HTML表3–7,11: 実機29/30は実機+sim学習版、sim-only5/5回復とは別。LIBERO-Proは1変種5試行、文献のVLAは50試行/変種。実機中断は失敗扱い。

### Task and Motion Planning on Scene Graphs for Long-Horizon Object Rearrangement

- ID: `AGENT-0301`
- Published: 2026-12-23
- Authors: Ziyuan Jiao; Xin Liu; Chenxin Ma; Hao Jing; Hangxin Liu
- Venue: IEEE Transactions on Robotics (accepted)
- Links: [Paper](https://arxiv.org/abs/2612.38731) · [PDF](https://arxiv.org/pdf/2612.38731) · [Project](https://g-tamp.pages.dev/)
- Tags: G-TAMP, contact-graph, scene-graph, rearrangement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

接触関係付き階層シーングラフから物理制約を満たす目標グラフを合成し、グラフ編集距離と制約付きトポロジカルソートで動作列へ変換する。

**主な貢献**

語義と安定性・衝突制約を計画の上位段階で接続。30動作超のシミュレーションおよび実機再配置を評価。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。一次資料が案内する公式projectの到達確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Anytime Spatio-Semantic 3D Grounding for Online Navigation

- ID: `AGENT-0295`
- Published: 2026-12-22
- Authors: Andrew Jong; Omar Alama; Junyang Zhang; Lihong Jin; Muhammad Fadhil Ginting; Andrzej Reinke; Shayegan Omidshafiei; Ali-akbar Agha-mohammadi; David D. Fan; Wenshan Wang; Sebastian Scherer
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38041) · [PDF](https://arxiv.org/pdf/2612.38041)
- Tags: Quarry, 3D-grounding, spatial-constraints, navigation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

自然言語で示された立入禁止などの制約を、オンラインで更新する3D開語彙地図の連続スコア付き領域に変換する。

**主な貢献**

物体IDの確定を遅らせる地図管理と幾何演算の小言語を接続し、従来型経路計画器へ制約を与える。シミュレーションと四足実機で評価。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Free-RUA: Training-Free Robotic Manipulation via Action-Conditioned 3D Grounding

- ID: `AGENT-0286`
- Published: 2026-12-20
- Authors: Yansong Lin; Zheng Zhou; Jielei Wang; Guoming Lu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.32974) · [PDF](https://arxiv.org/pdf/2612.32974)
- Tags: Free-RUA, 3D-grounding, training-free
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLMが操作・対象・幾何クラスを推定し、表面深度や観察結果に応じ3D経由点を算出する。

**主な貢献**

LIBEROで強い事後学習型比較先と同等の成功・平均時間31.7%短縮。LIBERO-PRO Objectでは2バックボーンで80%以上と報告。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Language-Guided Manipulation Planning with Implicit and Explicit Specifications

- ID: `AGENT-0269`
- Published: 2026-12-17
- Authors: Nayesha Gandotra; Eyal Weiss; Sandip Aine; Oren Salzman; Maxim Likhachev
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.27959) · [PDF](https://arxiv.org/pdf/2612.27959)
- Tags: LEXIS, MCTS, explicit-constraints, implicit-preferences, semantic-evaluation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

操作計画の明示条件は実行可能性を判定する検査器で扱い、暗黙の選好は別の意味評価器で採点する。言語モデル由来の計画骨子を事前分布として探索に利用。

**主な貢献**

実行可能性を検査しながらMCTSで候補を探し、戻り探索などの要所に限って高価な選好評価を問い合わせる。食料品詰めとブロック組立のシミュレーションで比較。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1の書誌・初稿日および本文の問題設定、計画アルゴリズム、シミュレーション評価を確認。明示条件の保証は定義した検査器の範囲。コード・重み・実装ライセンス未確認。

### RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation

- ID: `AGENT-0256`
- Published: 2026-12-15
- Authors: Jixin Yan; Simon Sinong Zhan; Yiyan Peng; Feishi Wang; Changhe Chen; Xiangyu Shi; Philip Wang; Ruohan Zhang; Manling Li; Qi Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24939) · [PDF](https://arxiv.org/pdf/2612.24939) · [Project](https://rehearsebot.github.io/)
- Tags: physical-rehearsal, formal-task-specification, scene-reconstruction, closed-loop
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測した場面を物理シミュレータに再構成し、ロボットコードを本番前に試すマルチエージェント方式。形式化したタスク仕様から再構成に必要な情報を選び、試行時の安全条件と実行後の進捗を検査する。

**主な貢献**

同じ仕様を再構成・事前検証・進捗判定に利用。RoboDojo/RoboLabの8シミュレーション課題で75%成功、最良比較手法40%。ManiGuardでも評価したが、実機での安全保証ではない。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 同じarXiv IDを案内するプロジェクトを確認。サイトのソースと、評価ハーネス・手法の実装は別。

### FRAME: Fact-Grounded Reasoning and Arbitration for Multiple Embodied Agents on Edge Devices

- ID: `AGENT-0264`
- Published: 2026-12-14
- Authors: Yaxuan Wang; Zeming Li; Ruizi Yu; Yaoming Li; Yangyujia Wang; BoWen Ye; Ruiqi Ma; Wenming Zhou; Tong Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.22655) · [PDF](https://arxiv.org/pdf/2612.22655)
- Tags: FRAME, multi-robot, edge-vlm, shared-memory, resource-arbitration
- Model size: 4B (Qwen3-VL evaluation backbone)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

各ロボットが小型VLMで次の行動を提案し、共有メモリを見た調停部がタスクの依存関係や資源の衝突を管理する。観測と実行結果で共有状態を更新し、各個体には判断に必要な情報を絞って渡す。

**主な貢献**

局所推論と複数ロボットの実行調停を分離。Qwen3-VL-4Bで4種類のシミュレータを評価し、実機の協調探索では対象5件中5件、ReActでは3件を発見した。この探索例は工場での一般的な運用性能を示すものではない。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1書誌・投稿履歴・要旨、HTMLの調停設計と実験を確認。著者の匿名実装案内 https://anonymous.4open.science/r/tdw-mat-04E5 は到達したが公開ソースファイル・ライセンスの実体は確認できず、手法独自の重みも未確認。

### Fast-MOSAIC: Parallel Skill-Centric Manipulation Planning via Non-Sequential Search

- ID: `AGENT-0245`
- Published: 2026-12-10
- Authors: Itamar Mishani; Mukund Krishnakumar; Oren Salzman; Maxim Likhachev
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17692) · [PDF](https://arxiv.org/pdf/2612.17692) · [Project](https://skill-mosaic.github.io/)
- Tags: Fast-MOSAIC, skill-composition, parallel-search
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

接続可能な技能を中間状態から生成し、物理モデルで評価して長期操作計画を組み立てる。実機では知覚更新に応じた再計画を示した。

**主な貢献**

技能評価を順序の逐次依存から切り離し、評価と候補計画の検証を非同期に進める。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。

### REVEAL: Agentic In-Hand Manipulation for Visual Exploration

- ID: `AGENT-0239`
- Published: 2026-12-10
- Authors: Jiaju Yin; Ke Zhang; Zhenhui Zhang; Lixin Xu; Heng Zhang; Jie Tan; Xiyue Dong; Menghao Yin; Renjing Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16866) · [PDF](https://arxiv.org/pdf/2612.16866) · [Project](https://reveal-inhand.github.io/)
- Tags: active-perception, in-hand-manipulation, occlusion, reactive-policy, dexterous
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

手の中の物体を回して、カメラから隠れた印を探し、指示された面を提示する。高レベルの判断中は、機体側の方策が物体の追跡と保持を続ける。

**主な貢献**

固定した観察手順ではなく、観測のたびに回転方向と継続時間を選ぶ。最初の画像を繰り返し与える対照で、新しい視点自体の寄与を調べた。

**確認記録**

- Checked: 2026-12-13 · Review: verified
- arXiv v1書誌・初稿日を確認。手法・実機評価確認。実機はRevo3、4物体×各20試行／方式、落下なし・目標姿勢との誤差15度以内で87.5%対66.25%。物体を手外から拾う設定ではない。

### State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning

- ID: `AGENT-0258`
- Published: 2026-12-08
- Authors: Barry Menglong Yao; Zaishuo Xia; Dechen Gao; Gang Cheng; Lifu Huang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.12715) · [PDF](https://arxiv.org/pdf/2612.12715)
- Tags: adaptive-task-synthesis, goal-oriented-planning, privileged-training-state, CALVIN, STAMP
- Model size: 9B／27B（計画器）
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

現在の計画器が解けそうな難度の課題と、世界状態の理解不足で難しい課題を優先して合成する。計画器と課題提案器を交互に更新し、視覚パズル、動画計画、シミュレーションロボット操作で評価した。

**主な貢献**

難度報酬と状態依存報酬で課題分布を更新し、思考・行動・状態遷移の形式で計画器を学習する。状態情報は学習課題生成で使い、実行時入力に特権状態を足す手法ではない。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿日・書誌・本文を確認（https://arxiv.org/html/2612.12715v1）。本文§2.3・§3.3・表5を確認。CALVIN 27Bで非適応生成→適応生成は4段階の指示精度4.8%→15.7%だが連続成功は3.17→3.11。改善を実機や全指標へ一般化しない。公式実装・固有重み・実装ライセンス未確認。

### Relate2Act: A Relationship-Conditioned Policy for Long-Horizon Manipulation

- ID: `AGENT-0203`
- Published: 2026-12-01
- Authors: Ekpo, Daniel; Puranik, Pranav; Udhayanan, Prateksha; Gupta, Anubhav; Kumar, Pulkit; Shrivastava, Abhinav
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.02433) · [PDF](https://arxiv.org/pdf/2612.02433) · [Code](https://github.com/relate2act/robocasa_relations) · [Project](https://relate2act.github.io/)
- Tags: object-relations, diffusion-policy, long-horizon
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

長期操作で現在の指示と対象・行き先を推定し、物体間の関係が成立したかを使って工程と対象を更新する。

**主な貢献**

関係の成立判定による進行管理を、選択された2物体の幾何と関係を条件とする拡散行動デコーダに結び付けた。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式リンク先のベンチマーク実装src・testsとMITライセンスを確認。方策本体や学習済み重みの提供確認とは区別。

### SOLVE: Sparse, Ordered Keyposes Make LLM Agents Versatile and Efficient Robot Manipulator

- ID: `AGENT-0191`
- Published: 2026-11-25
- Authors: Xiang Li; Hongyu Zhou; Ya-Li Li; Tao Li; Rui Zhang; Junjie Lai; Weihua Zhang; Shengjin Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34750) · [PDF](https://arxiv.org/pdf/2611.34750) · [Project](https://serenos.github.io/solve-website/)
- Tags: SOLVE, keypose, motion-planning, depth-query
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

マルチモーダルLLMが疎な6自由度手先キーポーズの列を作り、途中の動作を運動計画器に任せる操作エージェント。

**主な貢献**

列の数と間隔を場面ごとに選び、必要箇所だけ深度を問い合わせ、実行結果から次の列を作る。

**確認記録**

- Checked: 2026-11-27 · Review: verified
- arXiv書誌・公式PDFリンク・HTML §3–4と著者ページ。書誌はManipulator、HTML表題はManipulatorsで同一ID。著者ページのCodeは公開予告。

### ACAP: Asynchronous Coding Agents for Efficient Robot Control

- ID: `AGENT-0182`
- Published: 2026-11-23
- Authors: Zexin He; Rui Li; Yushi Lan; Chengkai Jin; Zhi Hou; Xingang Pan
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.31205) · [PDF](https://arxiv.org/pdf/2611.31205) · [Project](https://projects.zxhezexin.com/acap)
- Tags: ACAP, coding-agent, asynchronous, coordination, bimanual
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同じロボットの腕や胴体を複数の持続的なエージェントに割り当て、観測・推論・制御を並行させる。部位間の依存を上位エージェントが管理する。

**主な貢献**

独立な操作は分業し、両腕が同時に動く工程などはリード側へ制御を戻す。直接制御や固定分業との比較で推論重複、実行および待機を分けて分析。

**確認記録**

- Checked: 2026-11-24 · Review: verified
- arXiv v1 §3–5。公式プロジェクトがリンクするロールアウト資料: https://huggingface.co/datasets/zxhezexin/acap-rollout-dataset （CC BY 4.0の表示、アクセス審査付き）。データは実装・重みの公開と別。

### ACE-Brain-0.7: Learning Execution-Grounded Reasoning for Embodied Agents

- ID: `AGENT-0179`
- Published: 2026-11-19
- Authors: Yinhe Wang; Shijun Shi; Feng Pan; Tao Tao; Wei Mao; Jiangning Zhang; Zhiyao Ren; Yihang Jiao; Haoming Gu; Yunpeng Qing; Jiyu Guo; Zhi Hou; Dacheng Tao; Xiaogang Wang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.26519) · [PDF](https://arxiv.org/pdf/2611.26519)
- Tags: supporting-foundation, vision-language-model, execution-grounding, progress-estimation, failure-diagnosis
- Model size: 9B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人の一人称動画、ロボットのエピソード、シミュレーションから得た約370万の質問応答でQwen3.5-9Bを追加学習。空間理解、タスク推論、進捗推定に対応するVLM。

**主な貢献**

計画上の手順だけでなく、観測時点で何が完了・失敗しているかを学習対象にする。6種の公開タスク推論ベンチマークで平均76.5と報告。低レベルの行動出力モデルとは区別。

**確認記録**

- Checked: 2026-11-23 · Review: verified
- arXiv v1・本文で確認。過去のACE-Brain版の重みは本バージョンの公開根拠にしていない。

### TAMPAgent: Agentic Belief-Space Planning for Mobile Manipulation

- ID: `AGENT-0175`
- Published: 2026-11-02
- Authors: Utkarsh A. Mishra; Alperen Degirmenci; Yongxin Chen; Danfei Xu; Tucker Hermans; Caelan Garrett
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.03584) · [Project](https://tampagent.github.io/)
- Tags: TAMPAgent, belief-space, task-and-motion-planning, partial-observability, mobile-manipulation
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

LVLM agentの部分計画をbelief-space task-and-motion planningの制約へ変換し、知覚・計画・制御toolで幾何学的実行可能性を確認する。観測と操作を交互に行いbeliefを更新する。

**主な貢献**

RBY1とUnitree G1のシミュレーション厨房課題で直接tool-calling等と比較。制約証明を実行前に挟む点が中核で、保証はtoolと知覚の正しさに依存し、実機検証の主張とは区別する。

**確認記録**

- Checked: 2026-11-16 · Review: verified
- 2026-11-02〜2026-11-15の14日間を対象とする選択増分調査。VLA/native policy、WAM/test-time selection、agent/belief-space planning、hybrid/world-model-agentの分野別検索。網羅調査ではなく、前回2026-10-23以降の全期間を補完したものではない。本文取得前に既存410件とrevisionなしarXiv/DOI・NFKC/Greek正規化・類似タイトルを既存checkerで照合し候補一致なし。arXiv初稿11月2日、v1のみ。https://arxiv.org/html/2611.03584v1 の結論・limitationsは二種のrobotでのsimulationと明記。abstractのplatform表現だけから実機評価とは解釈しない。arXiv記載project https://umishra.me/TAMPAgent/ は取得時404。NVIDIA Research掲載の代替公式project https://tampagent.github.io/ は200応答を確認。公式実装・重み・実装ライセンス未確認でunknown。PDF実体は未取得。

### SCOPE: Scene-graph Construction Optimized by Plan Error-correction for Robot Long-term Planning Datasets

- ID: `AGENT-0174`
- Published: 2026-10-22
- Authors: Chaoyue Li; Zeyu Gao; Yanfeng Lu; Fan Luo
- Venue: IROS 2026 (accepted)
- Links: [Paper](https://arxiv.org/abs/2610.31518) · [PDF](https://arxiv.org/pdf/2610.31518) · [Project](https://scope-page.github.io/)
- Tags: task-and-motion-planning, scene-graph, synthetic-data, pddl, error-correction
- Model size: Qwen2.5-7B-Instruct
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

長期ロボット計画用のシーングラフ・指示・計画データを自動生成する枠組み。出現頻度に基づく多様な場面生成と、PDDLプランナの失敗から不足した前提条件を遡ってシーングラフを修正する閉ループを組み合わせる。

**主な貢献**

各方式で1万組のデータを生成し、同じLoRA設定でQwen2.5-7B-Instructを調整する。AI2-THOR由来の100シーングラフ/300指示の評価では、LLM判定で満点（4/4）となる割合がDELTAデータの50.67%から63.00%へ12.33ポイント向上。実行可能性は記号モデルとシミュレーション上の検証であり、実機での安全性保証ではない。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- arXiv v1=2026-10-22、著者申告のIROS 2026採択を確認。https://arxiv.org/html/2610.31518v1 のIII、IV/Table II、失敗分析を選択確認。公式プロジェクト https://scope-page.github.io/ は200応答、CODE (Coming Soon)と明記するためcode\_status=unavailable。独自チェックポイントの公開と実装ライセンスは未確認。PDDLGym/VALによる実行可能性判定とLLM-as-Judgeの成功評価を区別。PDF URLはabs HTMLのcitation\_pdf\_urlとリンクhrefを照合し、PDF未取得。

### CausGround: Causal Interaction Grounding for Adaptive Embodied Planning

- ID: `AGENT-0171`
- Published: 2026-10-21
- Authors: Yijun Shen; Diqi He; Jinbang Guo; Wanyue Zhang; Jiaming Mi; Huan Yang; Zhongyuan Wang; Zhiwei Yu; Kai Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.29702) · [PDF](https://arxiv.org/pdf/2610.29702) · [Project](https://causground.github.io/)
- Tags: CausGround, causal-preconditions-effects, factorized-world-state, non-parametric-adaptation, backward-reasoning, high-level-planning
- Model size: Qwen3.5-9B/27B/35B-A3B planners; additional Gemma4 and InternVL3.5 backbones; total unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

物体属性と物体間関係を共通schemaに整理し、経験から行動の前提条件と効果を抽出する重み更新を伴わない適応手法。現在の観測と目標に関連する因果知識を接地し、前提からの逆向き推論と効果からの順向き推論で高レベル行動を選ぶ。

**主な貢献**

凍結plannerのまま、適応版VirtualHomeで平均成功率24.9%→53.3%、RoboCasaの閉ループ高レベル計画で43.0%→57.0%を報告。実機は二つの逐次操作例を示すが、統計的な実機成功率の評価ではない。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- 2026-10-09〜22の選択増分調査。本文前にcanonical arXiv/DOI aliasと正規化・近似題名を既存376件へ照合し一致なし。全著者・v1初稿2026-10-21・改訂なしをarXiv absで確認。読解範囲: https://arxiv.org/html/2610.29702v1 §§3–4、Appendix C.1–C.3・Eを選読。VirtualHomeは状態と不整合なRGBを画像編集modelで修復し、成功率は3難度のmacro平均。RoboCasaは既存注釈skill stageをatomic actionとする高レベル計画評価で、低レベル制御のend-to-end成功率ではない。VirtualHomeの条件抽出は介入実験、RoboCasa/SWITCHは反復された公式軌跡の整合性抽出であり、全環境で因果介入を実施したとはしない。実機MLLMは目標解釈のみ、既存controllerが意味行動を実行する。symbolic状態・因果知識であり生成的world predictionモデルと混同せずagent/planning。公式projectのCode表示にはrepoへの実リンクがなく、正式題名の限定検索でも専用code・weights・実装licenseは未確認でunknown。実行・数値再現なし。 PDF URLはabsの実リンクをHEADでHTTP 200/application/pdf確認（本文bytes未取得）。 RoboCasaは公式軌跡のaction境界へのreplay評価で、いずれかの手法に未記録分岐UNKNOWNが生じるcaseを除いた共通subsetで比較する（Appendix A.2.3）。

### AgenticRoboRL: Bringing Coding-Agent Post-Training to Agentic Robotics

- ID: `AGENT-0167`
- Published: 2026-10-20 · Updated: 2026-10-21
- Authors: Xinxin Liu; Bingxin Xu; Wenrui Bao; Ming Li; Wentao Bao; Chen Chen; Yuzhang Shang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.28589) · [PDF](https://arxiv.org/pdf/2610.28589) · [Code](https://github.com/xinxinliu-ai/AgenticRoboRL) · [Project](https://xinxinliu-ai.github.io/AgenticRoboRL/)
- Tags: AgenticRoboRL, planner-post-training, SFT, multi-turn-RL, harness-adapter, frozen-VLA, control-code, LIBERO-PRO, LIBERO-Plus
- Model size: Qwen3.5-9B planner; total system unknown
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

ロボットの実行基盤や低レベル方策を固定し、高レベルplannerだけを成功軌跡のSFTと複数turnの強化学習で改善する。VLAスキル呼出し型と制御コード生成型を、モデル呼出し記録と最終成否を結ぶadapterで扱う。

**主な貢献**

異なる実行方式を共通のplanner学習単位へ接続し、同じ実行器のまま判断能力を学習する。RPent上の9B plannerはLIBERO-PROで18.1%からSFT後65.1%、RL後71.0%へ改善し、LIBERO-Plusでも追加学習なしで72.2%を報告した。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- arXiv absで全著者・初稿2026-10-20・改訂なしを確認。手法・評価は一次HTML v1 §§3–4.5を読んで確認し、PDF URLの取得も確認（https://arxiv.org/html/2610.28589v1 ）。評価はLIBERO系simulation。CaP-X側はprivileged stateを使う別学習で、RPentの学習済みplannerを直接転用した実験ではない。記憶付き大規模plannerとの値はsystem比較であり、SFT寄与の分離ではない。論文の公開予定表記とは別に、公式リンク先repoの実ファイルrl/train\_rl.py、LICENSE（Apache-2.0）、NOTICEを確認。旧L-CodingSpaceからxinxinliu-aiへの移動をGitHub repo ID 1422461340で確認。確認commit a4b4115dcc4890561a2f5b10d44a3c0264cb47ba（2026-10-21 22:30:25 UTC）。実装ライセンス: https://github.com/xinxinliu-ai/AgenticRoboRL/blob/a4b4115dcc4890561a2f5b10d44a3c0264cb47ba/LICENSE 。公式READMEが案内する重み https://huggingface.co/ciciciciliu/AgenticRoboRL-Qwen3.5-9B のsft/とrl-v006/に各18.8GBのmodel.safetensorsとXet/SHA256情報を確認（revision 996f98f32483277099e5448bbccc9fdc13677c0f、model card表示Apache-2.0）。重みの取得・実行は未実施。READMEはteacher軌跡未公開と明記。公式projectページは新旧URLともweb取得失敗のためproject\_urlは空欄。 2026-10-08〜21の分野別選択増分調査、本文前にcanonical IDと正規化/近似題名を照合。独立した実行・数値再現なし。 2026-10-23追記: arXiv absでv2=2026-10-21 18:28:40 UTCを確認し、上記「改訂なし」を訂正（初稿2026-10-20と安定IDは維持）。https://arxiv.org/html/2610.28589v1 と https://arxiv.org/html/2610.28589v2 の正規化HTML本文を比較した範囲では、追加のProject pageリンクと版表示以外に手法・評価・数値の変更を認めず、技術要約と公開状態は従来の確認結果を維持した。v2の実際のリンク https://l-codingspace.github.io/AgenticRoboRL/ を直接HTTPで確認すると200のMovedページで、canonical/refresh/anchorはいずれも https://xinxinliu-ai.github.io/AgenticRoboRL/ を指す。移転先もHTTP 200・title=AgenticRoboRLを確認できたためproject\_urlを追加した（推測したURLではない）。PDF未取得。

### Towards Agentic Robots: Model, Data, Environment, and Harness

- ID: `AGENT-0160`
- Published: 2026-10-14
- Authors: Chonghan Qin; Dongming Wu; Kaituo Feng; Jiaxu Wang; Xinlei Yu; Peiwen Sun; Yijia Fan; Xilin He; Bingao Chen; Weitong Lian; Ryan Ji; Wenqi Ren; Xiaobin Hu; Dahua Lin; Yu-Gang Jiang; Xiangyu Yue
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.20442) · [PDF](https://arxiv.org/pdf/2610.20442) · [Project](https://github.com/chonghanqin/Awesome-Agentic-Robots)
- Tags: survey, agentic-robotics, taxonomy, harness, data-lifecycle, environment-generation, VLA, world-model
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

目標達成に向けた計画・能力選択・実行監視・失敗回復を備えるagentic robotを整理するサーベイ。Model・Data・Environment・Harnessの4領域17分類で、方策学習からデータ収集、環境構築、実行基盤までを関連付ける。

**主な貢献**

エージェントが何を判断し、どの観測・実行器・フィードバックに依存するかを軸に研究を整理。公平な比較、実機展開、実行コスト、異なるロボットへの汎化を研究課題として提示する。

**確認記録**

- Checked: 2026-10-16 · Review: verified
- arXiv absの書誌・履歴を確認（v1: 2026-10-14、改訂なし）。HTML §§3,7,8で定義・分類・展望を確認: https://arxiv.org/html/2610.20442v1 。新規制御モデルや実験結果の提案ではなくsurveyとして収録。公式文献集リポジトリをproject\_urlに記録。GitHub上にMIT表示があるが文献集のライセンスであり、ロボット実装の公開・ライセンスや重みを意味しないため各状態はunknown。確認範囲は初稿2026-10-02〜10-15の選定候補、確認日はJST。

### Rendering-Free Lookahead for Question-Guided Active Vision

- ID: `AGENT-0150`
- Published: 2026-10-08
- Authors: Koya Sakamoto; Daichi Azuma; Shuhei Kurita; Naoya Chiba; Yusuke Iwasawa; Yutaka Matsuo; Taiki Miyanishi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.11039) · [Project](https://k0uya.github.io/rfl-proj/)
- Tags: RFL, active-vision, camera-control, answerability, privileged-value-distillation, E3VS-Bench
- Model size: Qwen3.6-27B teacher/student; 117M trainable LoRA parameters
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

質問へ回答できる視点を探すため、候補camera motionの将来answerabilityをVLMで採点する。訓練時だけ3DGSで候補の1・2段先を描画し、その価値をLoRA学生へ蒸留することで、展開時は質問・最近の画像・候補動作だけで視点を選ぶ。

**主な貢献**

未実行の候補も含む価値supervisionを、描画不要のcamera制御へ移す。未知21scene・377episodeの平均judge scoreは同じVLMの直接制御2.14から3.05へ改善。これは1–5の回答品質指標で、操作成功率ではない。

**確認記録**

- Checked: 2026-10-11 · Review: verified
- abs履歴v1=2026-10-08、改訂なし。検索結果の7日表記より履歴を採用。https://arxiv.org/html/2610.11039v1 の§IV、V-A/B/F/Gを選択確認。実機は3質問×3method×各10試行、計90試行。stopはbase VLMへ委ね、実機では不可能動作を候補から除く。細部知覚・停止・可動範囲が制約。公式projectはCode/Weight Coming soonと明記、実装licenseはunknown。描画teacherを学習WAMとは扱わずagent/planningを提案。PDF未取得。

### SafeInferCom: Safe Inference-Time Compute via Verifier-Guided Mid-Generation Intervention for Robotic Task Planning

- ID: `AGENT-0147`
- Published: 2026-10-08
- Authors: Weizhe Xu; Jialiang Fan; Mengyu Liu; Fanxin Kong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.11223)
- Tags: SafeInferCom, formal-verification, inference-time-compute, PDDL, mid-generation-intervention, robot-task-planning
- Model size: 7B\|14B\|32B（主評価のDeepSeek-R1-Distill-Qwen）
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

推論言語モデルの生成途中から行動計画を取り出し、外部形式検証器で検査するロボットタスク計画framework。元の復号状態を保存する監視器を使い、有効な途中計画の保持、違反への診断feedback、早期終了、持続する違反への再計画を生成中に制御する。

**主な貢献**

完了後の計画検証を生成途中へ移し、計画の上書きと訂正の遅れを抑える。5PDDL domain・各100問題の14B評価ではone-shot54.8%から78.2%へ改善。単独使用でtokenが常に減るわけではなく、形式的有効性は与えた仕様と検証器に相対的。VirtualHomeと実機armの定性的demoも扱う。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- absのsubmission historyでv1 2026-10-08確認、改訂なし。https://arxiv.org/html/2610.11223v1 の§III-A、§IV–V、§VI-A/F、§VIIを選択確認。500PDDL問題での数値、VirtualHomeの追加評価、実機Blocksworldは定性的demoを区別。安全保証はgrounding・知覚・物理実行の誤りを含まない。確認した一次資料に公式code/weights/実装licenseなし、unknown。公式videoはhttps://youtu.be/dbU7WskCNgY。PDF未取得。

### RoboQuest: Generalist Physical Agents that Search, Inspect and Test

- ID: `AGENT-0138`
- Published: 2026-10-07
- Authors: Liu Renhang; Navonil Majumder; Tej Deep Pala; Soujanya Poria
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.10388) · [Code](https://github.com/declare-lab/RoboQuest) · [Project](https://declare-lab.github.io/RoboQuest/)
- Tags: RoboQuest, goal-directed-exploration, active-perception, hidden-information, mobile-manipulation, benchmark, simulation-only
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

探索、操作を伴う観察、道具や機構の試験を必要とする10種類の移動操作タスクを設計する。開始時には必要情報を隠し、ロボットが物理的なSUBMITボタンを押す時点で採点することで、証拠収集と行動選択、いつ確信して終了するかをまとめて評価する。

**主な貢献**

物理動作による情報獲得を不可欠にしたbenchmarkと5,000探索demoを提供し、情報を与えた単独skill試験と失敗帰属を併用して、運動実行以外の探索・判断・状態回復の障害を分離。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿2026-10-07、v1のみ。本文§3–5、結論を選択読解: https://arxiv.org/html/2610.10388v1 。RoboCasa365/MuJoCoでFranka mobile base、10タスク×50共通instance、5 frontier agents、最大200decision。最良23.2%; 情報を与えた8skillの単独成功72–81%。fine-tuned π0.5はPuzzle Box 2%、他9タスク0%; backboneや訓練条件の一般的優劣は示さない。失敗帰属の「観測済み」はcamera画像への可視性で注意/理解の証明ではなく、各失敗episodeの未達条件に決定的規則を適用する分析。実機評価なし。実装MIT: https://github.com/declare-lab/RoboQuest/blob/main/LICENSE 。公式README/projectにはdatasetとpolicy-server手順があるが、この論文のfine-tuned重みURLは確認できずunknown。PDF・dataset未取得。

### HygieneRoboBench: Benchmarking Hygiene-Aware Planning for Household Robots

- ID: `AGENT-0135`
- Published: 2026-10-06
- Authors: Yurun Chen; Josh Qixuan Sun; Jason Qin; Chengtai Li; Tianyi Wang; Mark Crowley; Wentao Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.08642) · [Project](https://euron-zc.github.io/HygieneRoboBench/)
- Tags: HygieneRoboBench, Hygiene-NSP, contact-history, neuro-symbolic-planning, CP-SAT, user-priorities, symbolic-evaluation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

両gripperや共有物を介した汚染と処置の履歴を持つ624の家事planning instanceを構築する。Hygiene-NSPはLLMで依頼をgroundingし、接触履歴から衛生状態を再構成して、CP-SATで処置・作業・時間・資源を利用者の優先順に共同最適化する。

**主な貢献**

現在の配置だけでは分からない汚染履歴、接触event、資源優先順を制御した比較と独立plan replayで、安全な完了と安全かつcost最適な解決を分けて評価。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿2026-10-06、v1。本文§III–V、§VIを選択読解: https://arxiv.org/html/2610.08642v1 。134task families/624instance、5LLM＋Rule-SAT＋Hygiene-NSP; NSPのgrounderはGPT-5.6 Sol。safe resolution94.4%/optimal safe resolution90.4%は実行不能の正しい拒否も含む。明示された接触/処置ruleと抽象time-unitに基づくsymbolic plan評価で実機衛生効果の実証ではない; OmniGibson図はstaged illustration。公式repository READMEはcode/dataを準備中と明記しrootは紹介資料のみ: https://github.com/Euron-ZC/HygieneRoboBench\#release-plan 。公開実装は現時点unavailable、実装licenseと重みはunknown。PDF・dataset未取得。

### OntoPlan: An Ontology-Grounded Scene Representation and Agentic Framework for Scalable Robot Task Planning

- ID: `AGENT-0134`
- Published: 2026-10-06
- Authors: Hyeongwoo Nam; Woongje Cho; Juwon Kim; Jongeun Choi
- Venue: NeurIPS 2026
- Links: [Paper](https://arxiv.org/abs/2610.07649) · [Code](https://github.com/namhyeongwoo/OntoPlan) · [Project](https://namhyeongwoo.github.io/OntoPlan/)
- Tags: OntoPlan, ontology-PDDL-alignment, symbolic-scene-graph, selective-retrieval, tool-use, long-horizon-planning, fully-observable
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

物・空間・関係・状態を同じontologyとPDDL語彙へ揃え、四つのLLM役割が共有記憶上で依頼解釈・scene検索・目標形式化・計画修正を分担する。scene-query toolで必要な情報だけを取り出し、symbolic plannerが前提・状態遷移・達成済み目標の保持を扱う。

**主な貢献**

構造化sceneへの選択的アクセスと実行可能plan生成を同じ語彙で接続し、LLMへ全sceneのtext化やprimitive動作列の直接生成を課さないAgent planning pipeline。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿2026-10-06、v1、arXiv commentsがNeurIPS 2026採択と明記。本文§3–6を選択読解: https://arxiv.org/html/2610.07649v1 。5室内環境×3scale/150general task、平均success0.89、18.1k tokens/task。scene-queryなしでtoken scalability悪化、integrated PDDL pathなしでsuccess0.31; 一個の部品だけの因果効果とはしない。world modelは完全観測されたRDF/OWL symbolic factsで学習WAMではなくAgent/planning。raw sensor/partial observability/実機自律性は未評価、新semanticsにはontologyとPDDL双方の改訂が必要。公式実装MIT: https://github.com/namhyeongwoo/OntoPlan/blob/main/LICENSE 。READMEはFast Downward GPLv3、3D Scene Graph由来dataは非商用研究限定と明記し、code licenseと区別。新規モデル重み配布未確認。PDF・data未取得。

### Mind the Refinement Gap: When Safe High-Level Robot Plans Produce Unsafe Executions

- ID: `AGENT-0129`
- Published: 2026-10-02
- Authors: Stabak Das; Priyesh Ranjan; Xiangfang Li; Lijun Qian
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.02662)
- Tags: refinement-gap, semantic-graph, LTL, trace-contract, RoboGuard, SPINE, safety-audit
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

高水準計画が省く中間航行や暗黙的動作効果を、semantic graphと実行意味から展開したtraceで安全monitorへ渡す。RoboGuardで同じLTL仕様のsurface/refined判定を比較し、計画・接地・検証・interfaceの失敗を分離して抽象化境界を監査する。

**主な貢献**

制御監査28例のうち標的12例すべてでsurfaceは安全、refinedは危険となり、対照16例は期待どおりだった。SPINEとの14例ではfalse-safe 2件、明示的阻止2件、control pass 5件、interface error 5件。trace展開で監視の見落としを露出する軽量診断を示した。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。https://arxiv.org/abs/2610.02662 のv1は2026-10-02 01:31:57 UTC、改訂なし。 https://arxiv.org/html/2610.02662v1 §1、§3–4を確認。RoboGuard e487f83／SPINE e776a8a、静的graph上のoffline auditで、各E2E例1trial。連続dynamics・知覚誤り・衝突・物理実行は扱わない。平均checker時間0.54→0.69msはplanning/grounding/graph構築を除く。inspect引数の5構文失敗は安全判定分母に混ぜない。正式題名/著者検索で本監査の公式コード・重み・実装ライセンス未確認、既存基盤のライセンスを継承して推定しない。PDF未取得。

### CORNAV: Construction-Aware Reasoning for Robot Navigation on Active Worksites

- ID: `AGENT-0125`
- Published: 2026-10-02
- Authors: Parastoo Ali Pour; Deepak Prakash Kumar; Tommy Zhou; Pramod Khargonekar; Mohammad Abdullah Al Faruque
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.03622)
- Tags: CORNAV, CAD, scene-graph, schedule-aware-navigation, LLM-safety-validation, classical-planner
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

2D CADの部屋配置と開放語彙3D scene graphを位置合わせし、施工予定を時間依存の航行制約へ変換する。GPT-4oが安全規則と危険記述を照合して注意領域を必要に応じて通行禁止に格上げし、A\*が制約下の経路を生成する。

**主な貢献**

事務所と施工現場の記録データを用いたオフライン評価で、図面groundingを含む計画のtask success rateは13.0%から72.2%へ改善。89の予定時刻条件のうち実行可能な74経路でhard-zone違反は0件。実機のlive動作は定性的デモであり、数値は現場での継続的な無事故運用を示さない。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- 本文取得前にrevisionなしarXiv ID/DOIと正規化/類似タイトルをローカル比較し一致なし。https://arxiv.org/abs/2610.03622 で正式著者、v1 2026-10-02 17:19:05 UTC、改訂なしを確認。HTML https://arxiv.org/html/2610.03622v1 の§IIIと§IV-A/C/D/Eおよび結論を選択読解。量的評価はGo2で収集したRGB/depth/pose記録上のオフラインplanning。Go2/G1でのfull pipeline live deploymentは定性的実演のみ。89trial中15はstart/goalがhard-zone内のためinfeasible、違反0は74のfeasible経路に限定。hard-zoneの排除はA\* occupancy制約による。LLMはsoft-zoneを0.7閾値で格上げし、学習VLA/WAMではないのでagent/planningとした。soft-zoneには回避不能なら通過を許す。§IV-Eのmislabel safety評価と公開検索を確認、公式実装/project・専用重み・実装ライセンスは未確認のためunknown。PDF未取得。 App/Table VのTSRは対象grounding段階に依存し、schedule/safetyの有無で同値となる設計で、54requestに対するHOV-SG baselineは7.4%。13.0%はw/o Blueprint ablationであり、72.2%をend-to-end live-navigation成功率とは扱わない。LLM安全テストは8case各8callの限られた条件。

### Foundation-Model-Guided Topology-Aware Semantic Risk Fields for Manipulation

- ID: `AGENT-0127`
- Published: 2026-09-29
- Authors: Giung Lee; Weihang Guo; Lydia E. Kavraki
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.36640)
- Tags: semantic-risk, geodesic-field, topology-aware-shielding, LLM-prior, CHOMP, supporting-agent-planning
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

基盤モデルが物体対ごとの6方向risk重みと減衰距離を与え、3D占有形状の障害物を避けるgeodesic距離と遮蔽でrisk場を構成する。衝突制約を維持した従来plannerへ、意味的な曝露を抑える追加costとして組み込む。

**主な貢献**

静的な家庭simulation3場面で、人が定義した参照risk場に対する軌跡曝露を衝突回避のみより減らした。RTX4090の2cm解像度で20物体risk場56.9msを報告。曝露costと実際の損害・事故確率は別で、動的環境/実機安全性は未検証。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。本文前のcanonical arXiv/DOI・正規化/類似タイトル照合一致なし。https://arxiv.org/abs/2609.36640 : v1 2026-09-29 03:46:07 UTC、改訂なし。HTML https://arxiv.org/html/2609.36640v1 のIII/IV/V/VI節を選読。WAM/VLA方策ではなく基盤モデルpriorを従来CHOMP型plannerへgroundingする支援研究。表現とplanning比較はsimulator姿勢・手動ラベル・共有oracle risk重みを用いて知覚とprior生成を分離。別のprior比較は135物体対を各モデル1回生成、30対/180方向の人評価参照で検証。risk重みは確率ではなく、near-no-goも有限soft costで数学的禁止領域ではない。56.9msは知覚後のfield構成で知覚・表示・保存を除き、初回LLMfallback中央値2.11秒。静的近接場面・較正・固定frame方向への依存。一次論文/著者題名検索で公式実装・重み・project・実装license未確認unknown。PDF未取得。

### Risk-Aware Semantic Grounding for Trustworthy LLM-Based Robot Planning

- ID: `AGENT-0115`
- Published: 2026-09-29
- Authors: Łukasz Sobczak; Nur Keleşoğlu; Sławomir Piotr Nowak
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.37554) · [Code](https://github.com/iitis/Risk-Aware-Semantic-Grounding)
- Tags: RA-SGF, TRUST-NAV, semantic-grounding, clarification, risk-gating, navigation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

指示の曖昧さ、存在しない対象、意味的矛盾を計画前に評価し、実行・確認質問・拒否を選ぶ。高レベルの屋内ナビゲーション計画とそのgroundingを対象にする。

**主な貢献**

リスク評価agentと規則ベースのdecision gateをplannerから分離し、TRUST-NAVで計画正解率とは別に判断の信頼性を評価する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv初稿・著者とHTML本文3節・4–5節を確認。評価は単一の静的な意味環境で、知覚誤差や動的実機安全性の保証ではない。本文がリンクする公式repoのplanner/decision layer実装を確認。root MITを確認: https://github.com/iitis/Risk-Aware-Semantic-Grounding/blob/master/LICENSE 。学習済み重み提供は未確認。

### Design and Evaluation of LLM Chaining-Based Task Planning for General Purpose Service Robots

- ID: `AGENT-0117`
- Published: 2026-09-24
- Authors: Lucas Da Mota Bruno; Jiahao Sim; Yoshinobu Hagiwara
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.29043)
- Tags: LLM-chaining, GPSR, instruction-classification, task-schema, HSR, planning-execution-gap
- Model size: Qwen2.5-14B; Cogito-14B; hosted model size unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

生活支援ロボットの自然言語命令を28種類へ分類し、選ばれた課題のスキーマだけを使って行動関数列を生成する二段階LLM計画。巨大な単一promptを分け、観測・一手生成・実行・フィードバックを繰り返す。

**主な貢献**

100 GPSR命令で計画出力の整合性を比較し、HSR実機10試行では6課題が完了。分類の正解ラベルを与えた計画評価であり、上流分類込みの成功率や全課題の総token削減を実証したものではない。

**確認記録**

- Checked: 2026-10-03 · Review: verified
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2609.29043v1 のIII節、IV-A/B/C節とV節を確認。約45%削減はStage2の一回あたりprompt長で、分類callと総task tokenは別。三モデルと一命令分布、実機一施設10試行に限定。IEEE GCCE 2026採択はarXivコメントのみなのでvenue=arXiv。専用code・weight・実装licenseは本文リンク/題名検索で未確認。本論文は先行15課題研究の拡張と明記。既存DBとの正規ID・正規化題名照合に一致なし。PDF未取得。

### Text2Motion: From Natural Language Instructions to Feasible Plans

- ID: `AGENT-0110`
- Published: 2023-03-21 · Updated: 2023-11-26
- Authors: Kevin Lin; Christopher Agia; Toki Migimatsu; Marco Pavone; Jeannette Bohg
- Venue: Autonomous Robots 2023
- Links: [Paper](https://arxiv.org/abs/2303.12153) · [PDF](https://arxiv.org/pdf/2303.12153) · [Project](https://sites.google.com/stanford.edu/text2motion)
- Tags: Text2Motion, task-motion-planning, geometric-feasibility, skill-Q-functions, long-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

自然言語指示から象徴的な目標を推定し、到達可能なタスク・動作計画を検索する。スキルのQ関数で候補を導き、個々のスキルだけでなく動作列全体の幾何依存を検査して長期操作の実行可能性を高める。

**主な貢献**

LLMのタスク計画と、スキル列にまたがる幾何的実行可能性の探索を結合。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。最終arXiv版コメントが出版先を明記。公式projectで公開実装リンクを確認できず、code/licenseはunknown。

### PaLM-E: An Embodied Multimodal Language Model

- ID: `AGENT-0104`
- Published: 2023-03-06 · Updated: 2023-03-06
- Authors: Danny Driess; Fei Xia; Mehdi S. M. Sajjadi; Corey Lynch; Aakanksha Chowdhery; Brian Ichter; Ayzaan Wahid; Jonathan Tompson; Quan Vuong; Tianhe Yu; Wenlong Huang; Yevgen Chebotar; Pierre Sermanet; Daniel Duckworth; Sergey Levine; Vincent Vanhoucke; Karol Hausman; Marc Toussaint; Klaus Greff; Andy Zeng; Igor Mordatch; Pete Florence
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2303.03378) · [PDF](https://arxiv.org/pdf/2303.03378) · [Project](https://palm-e.github.io/)
- Tags: PaLM-E, embodied-multimodal-LM, sensor-grounding, task-planning, positive-transfer
- Model size: 562B (largest model)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像、連続的な状態推定、テキストを交互に並べた入力で、身体性のある言語モデルを学習する。ロボットの逐次操作計画、VQA、captioningを共同学習し、異なるタスク・観測・身体間の正の転移を検証した。

**主な貢献**

連続センサーを言語トークン列へ直接組み込み、知覚と高レベル計画をマルチモーダルLMとして共同学習。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。要旨が最大モデル562Bと明記。Agent分類は高レベル操作計画を担うため。公開実装・重み・ライセンスはunknown。

### Do As I Can, Not As I Say: Grounding Language in Robotic Affordances

- ID: `AGENT-0101`
- Published: 2022-04-04 · Updated: 2022-08-16
- Authors: Michael Ahn; Anthony Brohan; Noah Brown; Yevgen Chebotar; Omar Cortes; Byron David; Chelsea Finn; Chuyuan Fu; Keerthana Gopalakrishnan; Karol Hausman; Alex Herzog; Daniel Ho; Jasmine Hsu; Julian Ibarz; Brian Ichter; Alex Irpan; Eric Jang; Rosario Jauregui Ruano; Kyle Jeffrey; Sally Jesmonth; Nikhil J Joshi; Ryan Julian; Dmitry Kalashnikov; Yuheng Kuang; Kuang-Huei Lee; Sergey Levine; Yao Lu; Linda Luu; Carolina Parada; Peter Pastor; Jornell Quiambao; Kanishka Rao; Jarek Rettinghouse; Diego Reyes; Pierre Sermanet; Nicolas Sievers; Clayton Tan; Alexander Toshev; Vincent Vanhoucke; Fei Xia; Ted Xiao; Peng Xu; Sichun Xu; Mengyuan Yan; Andy Zeng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2204.01691) · [PDF](https://arxiv.org/pdf/2204.01691) · [Code](https://github.com/google-research/google-research/tree/master/saycan) · [Project](https://say-can.github.io/)
- Tags: SayCan, affordance-grounding, skill-composition, language-planning, mobile-manipulation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

LLMが持つタスク知識を、ロボットの学習済みスキルの実行可能性でgroundingする。言語モデルの有用性スコアとスキルのvalue/affordanceを組み合わせ、長期自然言語指示を実行可能なスキル列へ分解する。

**主な貢献**

「指示に役立つか」と「今の状態でできるか」の確率を掛け合わせる、言語計画とスキル価値の接続。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公式projectがリンクするtabletop版コード。Apache-2.0: https://github.com/google-research/google-research/blob/master/LICENSE 。実機の全システム公開とは区別。
