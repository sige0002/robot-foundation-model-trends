<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# Hybrid / vla-wam-agent

[← hybrid](README.md) · [CSV master](../papers.csv)

20 records · Published date 降順（同日 ID 降順）

### Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies

- ID: `HYBRID-0287`
- Published: 2026-12-30
- Authors: Weifeng Lin; Xuecheng Wu; Ruiqi Yan; Chaojun Ni; Haotian Hou; Ganlong Zhao; Yuning Zhang; Yufei Liu; Hao Li; Huangxuan Lin; Xuanyao Tian; Yitao Huang; Siyuan Huang; Jianbo Liu; Xiaogang Wang; Hongsheng Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47935) · [PDF](https://arxiv.org/pdf/2612.47935)
- Tags: Reflex-RUA, ReflexWAM, fast-slow, judge, harness-evolution
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

高速WAMとVLM駆動の3D操作枝を使い分け、軽量advisorが指示を調整しjudgeが異常時に上位を呼ぶ。失敗ログからharnessとwrapperも改善する。

**主な貢献**

RoboDojo全5軸でTurbo成功80.1%・進行83.5、Flash71.5%・77.6。推定API費$3.42/$1.52対HexaShell$5.02。高速枝のみ29.8%、advisorなし72.3%、judgeなし75.7%（同著者ablation）。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。 表の外部比較モデル・baselineのGitHubは当該Reflex-RUAの公開実装と区別。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### RoGeTA: A Hierarchical Real-to-Sim-to-Real Agentic AI Framework for General-Purpose Robotic Tasks

- ID: `HYBRID-0285`
- Published: 2026-12-30
- Authors: Dooyeol Koh; Yeong Sang Park; Jieyeon Woo; Yerin Kim; Sungho Jung; Chang-Hyun Kim; Byungtae Ahn; Jae-Won Im; Jeong-Jung Kim
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47917) · [PDF](https://arxiv.org/pdf/2612.47917)
- Tags: RoGeTA, real2sim2real, agent-harness, skill-library
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

物理scene virtualizationと高位LLM/VLM計画・監視、通常制御とVLA/IL/RLのスキルを統合する階層実行基盤。

**主な貢献**

タスク抽出、仮想化、動作実行を接続。著者Living Labの移動双腕で片付け・リサイクル・配送を評価し90%超と報告。実機全般の成功保証ではない。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications

- ID: `HYBRID-0280`
- Published: 2026-12-29
- Authors: Dahui Gao; Kewei Shi; Meishan Guo; Lu Liu; Ruonan Wu; Xiangrui Hou; Jiayi Zhou; Chaozhuo Li; Chenhao Yu; Yaodong Yang; Wei Cui; Bowen Qin; Xi Wang; Jiakang Liu; Wenxuan Song; Boyuan Chen; Yuhao Zhang; Huanran Wang; Huan Yang; Shaqi Luo; Guocai Yao; Pengwei Wang; Zhiwei Yu; Yance Jiao; Zhe Lin; Haoyu Zhu; Guozheng Li; Bingqing Wei; Yuanchen Su; Junyang Shu; Yuanzhi Liu; Shuo Zhang; Yuxuan Zhang; Ruining Chang; Tairan Peng; Jingbin Wang; Yufei Liao; Changwen Dong; Yongtao Wang; Kongming Liang; Zheqi He; Xuejing Li; Ying Liu; Jingshu Zheng; Haiyu Xu; Wenting Zhang; Borong Zhang; Tianlin Huo; Ziyuan He; Yuwan Liu; Zhaoxing Ren; Chenyang Zhao; Boning Zhao; Ruoxuan Feng; Di Hu; Wanyue Zhang; Shuo Ren; Han Dong; Zhi Lu; Yang Yang; Qiwei Ye; Chongxuan Li; Hongyang Li; Huazhe Xu; Bo An; Jun Wang; Yonghua Lin; Zhongyuan Wang; Tiejun Huang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46224) · [PDF](https://arxiv.org/pdf/2612.46224)
- Tags: REAL, physical-AI, benchmark, deployment
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

Physical AIの55能力を5領域・14次元に整理し、世界モデル、身体推論、sim操作、実機操作の評価を構築する。

**主な貢献**

59モデル（世界モデル18）を比較し成功率以外のコスト・効率・安全・実行品質も診断する。評価上の制約遵守は現場安全認証ではない。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### Failure-Driven Flywheel

- ID: `HYBRID-0278`
- Published: 2026-12-28
- Authors: Heliang Pu; Yeyi Chen; Yunpeng Xiong; Hao Yin; Dong Huang; Cheng Wang; Limeng Wang; Cheng Chi
- Venue: RoboSynChallenge 2026 technical report（arXiv記載）
- Links: [Paper](https://arxiv.org/abs/2612.46009) · [PDF](https://arxiv.org/pdf/2612.46009)
- Tags: failure-driven, synthetic-data, sim-to-real, competition
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

データ生成・訓練・実行の3層を故障診断から見直し、閉ループexpert・回復デモ・実データ併用・実行時平滑化を反復改善する。

**主な貢献**

RoboSynChallenge 2026の提出結果。広い配置範囲7課題77.1対46.7%、本戦10双腕課題でシミュレーション80.8%、実機156/200。複数変更の総合効果。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 個別実装・重みの公開は未確認。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### MoRA-World: A World Robots Can Practice In

- ID: `HYBRID-0268`
- Published: 2026-12-24
- Authors: Ye Fang; Shuai Yang; Xin Ma; Yixuan Li; Dongzhou Cheng; Gengxiong Zhuang; Weizhi Xue; Taoran Yi; Owen Cheng; Xingwu Zhang; Maoke Yang; Weizhi Chen; Yuxi Wei; Fan Feng; Xiruo Wang; Yikai Kang; Biyin Feng; Yao Li; Chufeng Tang; Jiaxing Huang; Jie Gui; Wenyao Jin; Siyuan Dong; Tianwei Lin; Xiaoqing Ye; Tai Wang; Qingqiu Huang; Tong Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40964) · [PDF](https://arxiv.org/pdf/2612.40964) · [Code](https://github.com/morphi-ai/MoRA-World)
- Tags: MoRA-World, hybrid-simulator, video-world-model, coding-agent, sim-to-real
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

明示的な3Dシミュレーション・グリッパ軌道で動画生成を誘導し、頭部・手首の同期映像を描く。coding agentで1教示を多環境の動作プログラムに展開。

**主な貢献**

7機体等5,000時間超の事前学習、4 denoising stepへの蒸留、24fps VR操作を報告。5物理タスクの拡張データ方策平均18→66%。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公式学習・推論コードApache-2.0: https://github.com/morphi-ai/MoRA-World/blob/main/LICENSE 。HFはアクセス申請が必要な4アダプタ構成（8 safetensors、license other）: https://huggingface.co/morphi-data/MoRA-World 。基盤重みMiniMax H3の条件別、利用可能性の実行確認なし。 HTML関連手法・実験節: 3D物理エンジンからのguidanceと画像生成を分担し、初期画像のみの対話モデルと区別。5タスク実機方策の評価は拡張データ効果。

### Auriga-Atom: Hierarchical Composition of Deliberative Planners and Action Models for Bimanual Manipulation

- ID: `HYBRID-0264`
- Published: 2026-12-24
- Authors: Chengcheng Wang; Yuheng Shi; Jinjing Zhao; Yutong Wang; Siyu Xu; Chenghao Xia; Yuechuan Ma; Wenbo Wang; Yanxiang Ma; Zijian Wang; Minjing Dong; Xiu Su; Yunke Wang; Chengbin Du; Tao Huang; Jianyuan Guo; Chang Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40608) · [PDF](https://arxiv.org/pdf/2612.40608) · [Code](https://github.com/StellarEdge-AI/Auriga-Atom)
- Tags: Auriga-Atom, hierarchical-control, confidence-gating, trajectory-refinement, RoboDojo
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

重い視覚言語計画器と凍結した動作モデルを階層的に接続。構造化条件と履歴、実行中監視、境界軌道補正のインターフェースで両腕操作を調整する。

**主な貢献**

16 RoboDojoタスクの各システム800整列エピソードで52.3%対System2のみ49.5%、トークン14.1%削減。外部動作モデルと固定重みプリセットも比較。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公式実行コードApache-2.0: https://github.com/StellarEdge-AI/Auriga-Atom/blob/main/LICENSE 。HF Apache-2.0のmodel.safetensorsと任意judge.pt: https://huggingface.co/StellarEdge/Auriga-Atom 。Auriga計画器別repo: https://github.com/lose4578/Auriga 。 HTML表3・D.4: 418/800 vs396/800はsim。Judge停止無効の45遷移試行では強い計画器と組合せ88.9% vs planner単体80.0%、main比較とは別。

### DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation

- ID: `HYBRID-0244`
- Published: 2026-12-21 · Updated: 2026-12-23
- Authors: Sharpa; Shuai Chen; Yiming Chen; Yiyang Chen; Zhongxi Chen; Zhijie Deng; Xiaoyang Du; Haotian He; Xiao Huang; Jiachun Jin; Jiacheng Li; Yaping Li; Zhanhui Lin; Xiangcheng Liu; Zhihong Liu; Haonan Wang; Yiqing Wang; Xiaoqian Wu; Ziheng Xi; Xiao Xia; Wei Xiao; Congsheng Xu; Yi Yang; Mingzhe Ye; Wenchao Yue; Qi Zhang; Zhisheng Zheng; Jianbo Zhou; Zetong Zhou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.35449) · [PDF](https://arxiv.org/pdf/2612.35449) · [Project](https://dexwla.github.io)
- Tags: DexWLA, dexterity, tactile, critic
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

汎用VLMの意味推論と多指操作の反応的な世界言語行動モデルを分離し、触覚を含む異種データで学習する。

**主な貢献**

実機Sharpa Northで25Hz、10タスクzero-shot65%、接触6課題の微調整比較を報告。ユーザー割込反応平均146.6msは著者条件での値。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 公式サイトへの到達を確認。 著者サイトはComing soonのみ。 2026-12-24再確認: v2要旨はv1と一致、公式projectはComing soon。専用コード・重みは未確認。本文詳細の変更は評価していない。

### Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot

- ID: `HYBRID-0221`
- Published: 2026-12-11 · Updated: 2026-12-21
- Authors: Thinker Team; Peng Gao; Jichao Jiao; Wenhao Li; Chen Liao; Daqin Luo; Zihao Mao; Baiyu Pan; Xiao Ren; Jiyuan Wang; Yiming Wang; Xiongwei Zhao; Yu Zheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18668) · [PDF](https://arxiv.org/pdf/2612.18668) · [Project](https://thinkercosmos.ubtrobot.com/thinker-rsi/)
- Tags: Thinker-RSI, robot-harness, policy-improvement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLA、WAM、幾何ベースの動作生成、逆運動学を、推論・技能・実時間制御の三層で組み合わせる。シミュレーションとUBTECH実機で評価した。

**主な貢献**

実行経験から上位ハーネスの戦略・リカバリを改善するループと、方策側を改善するループを分ける。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 本文のSenseNova-RoboRSIは先行・関連モデル。公開されている同モデルの実装と27B重みをThinker-RSI自体の公開とは扱わない。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 公式プロジェクトリンクの到達を確認。

### Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation

- ID: `HYBRID-0220`
- Published: 2026-12-11 · Updated: 2026-12-17
- Authors: Juncheng Mu; Chengyu Bai; Longfei Li; Chenxiao Zhang; Youliang Zhang; Shaoting Qiao; Heyuan Yao; Hao Luo; Yucheng Wang; Zhilong Zhang; Guanghao Li; Shanghang Zhang; Boyi Li; Huazhe Xu; Qian Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.19032) · [PDF](https://arxiv.org/pdf/2612.19032) · [Project](https://visual-thought-action-model.github.io/)
- Tags: visual-thought, inverse-dynamics, video-prior
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

エージェントが分割した操作を動画モデルで想像し、逆動力学モデルで低次元の記憶に変換して、VLAの閉ループ制御に渡す。RoboTwinと実機の未見タスクで評価した。

**主な貢献**

動画による長い意味的計画と高頻度の行動実行を、行動に接地した記憶でつなぐ。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 arXiv v2の著者一覧にYucheng Wangを追加。要旨と本文の比較箇所に主要な評価値の差なし。公式プロジェクト掲載を再確認し、専用コード・重み・実装ライセンスは未確認。

### PhAIL: Real-Robot Policy Benchmarking from First Principles

- ID: `HYBRID-0217`
- Published: 2026-12-10
- Authors: Sergey Arkhangelskiy; Dmitry Matov; Vladimir Yakunin; Alexander Sobol
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16633) · [PDF](https://arxiv.org/pdf/2612.16633) · [Project](https://phail.ai/)
- Tags: benchmark, real-robot, active-evaluation, calibrated-completion
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

共通の卓上セットアップを使って、VLA、動画／世界行動モデル、言語エージェントと遠隔操作を比較する実機ベンチマーク。

**主な貢献**

方策・タスク・実験セッションの効果を分けて成功率を推定し、実験時間あたりの期待情報量で次の方策・タスクの組合せを選ぶ。

**確認記録**

- Checked: 2026-12-12 · Review: verified
- arXiv v1書誌・初稿日を確認。§2・4–6と公式リーダーボード。289 DROIDタスクで3,800試行を報告。不均等割付を補正した推定値で、全モデルが全タスクを同回数試した集計ではない。比較対象の重み公開と本ベンチマークの実装公開は別。

### Steer-S1: Scaling World-Action Models via Steerability Pretraining

- ID: `HYBRID-0212`
- Published: 2026-12-09
- Authors: Hanyang Yu; Haitao Lin; Qijin She; Wun Lam Yeung; Yu Liu; Yutong Wang; Jingbo Zhang; Zeyu Huang; He Zhang; Zeming Li; Ping Tan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.15277) · [PDF](https://arxiv.org/pdf/2612.15277) · [Code](https://github.com/hanyangyu1021/Steer-S1) · [Project](https://hanyangyu1021.github.io/Steer-S1/)
- Tags: steerable-WAM, VLM-guidance, progress-prediction, RoboTwin
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

外部VLMのサブタスク指示、対象領域、2次元手先軌道を受け取り、WAMが制御と未来予測を担う。

**主な貢献**

6,500時間のガイダンス付き事前学習を構築し、ガイダンス進捗の学習で物理操作につなぐ。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML。MIT実装と事前学習・RoboTwin・RoboDojo重みファイル一覧を確認：https://huggingface.co/Hanyangyu/Steer-S1-ckpt

### GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling

- ID: `HYBRID-0205`
- Published: 2026-12-08
- Authors: Long, Xin; Cao, Yue; Zhang, Ziyue; Guo, Guanqiu; Yan, Chuan; Gao, Haojia; Zou, Zhuo; Wang, Xueqian; Chen, Bokui
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.13192) · [PDF](https://arxiv.org/pdf/2612.13192)
- Tags: scene-graph, memory, verifiable-subgoals, change-history
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

シーングラフの時系列を型付きの変更履歴として保持し、誰が何を変えたかも記録する。タスク条件付きモデルが次の変化を予測し、VLAがサブゴールを実行する。

**主な貢献**

予測した変化と観測後の履歴を同じ形式で照合し、専用検証器を別に訓練せず進捗を判定。グラフのスナップショットと履歴をRoboMMEおよび実機課題で比較。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実装・専用チェックポイントの公開は未確認。

### RoboIntervene: A Dataset for Learning When to Step In and How to Recover Robot Policy Execution

- ID: `HYBRID-0189`
- Published: 2026-12-03
- Authors: Cixiao Zhang; Jingwei Xu; Mufan Liu; Runhao Li; Yanhao Liu; Xiangyu Xu; Yehan Zhao; Zhenbo Yu; Yin Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05133) · [PDF](https://arxiv.org/pdf/2612.05133)
- Tags: RoboIntervene, intervention-detection, tool-call-recovery, dataset
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

複数のVLA・WAMが三つのシミュレータで起こした失敗に介入点を付け、そこから局所回復を達成したツール呼び出しの軌跡を対応付ける。

**主な貢献**

タスク別規則と人のレビューを用いて介入判断と実行可能な修正生成の教師情報を作る。12,230は選別された成功修正軌跡の数で、総失敗数ではない。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。HTML本文の介入規則・修正選別を確認。データは論文で公開予定と記載。 公開実装・重み・実装ライセンスは未確認。

### InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning

- ID: `HYBRID-0235`
- Published: 2026-12-01
- Authors: Junwei Yu; Tsung-Han Wu; Zirui Wang; Fangzhou Zhao; Guanyou Li; Joseph E. Gonzalez; Adam Yala; David M. Chan; XuDong Wang; Trevor Darrell
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.04415) · [PDF](https://arxiv.org/pdf/2612.04415) · [Code](https://github.com/InSync-robotics/InSync) · [Project](https://insync-robotics.github.io/)
- Tags: hierarchical-control, reinforcement-learning, turn-level-credit, world-state-verifier, replanning, simulation
- Model size: Qwen3.5-4B planner (RoboLab)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

視覚言語プランナーと固定した低レベル方策を組み合わせ、処理後の観測から次の指示を選ぶ。学習時はシミュレータの状態と指示を照合し、空のグリッパーで置こうとするなど、実行結果と食い違う指示に報酬上のペナルティを与える。

**主な貢献**

タスク全体の結果に加え、状態と矛盾したターンを個別に評価してプランナーを強化学習。RoboLab-120の未学習97タスクで、固定π0.5上の成功率は同じプランナーのGRPO 23.0%に対し27.1%。固定Cosmos3-Nano-Policy上では全120タスクで34.2%に対し40.8%（別学習）。いずれもシミュレーション。

**確認記録**

- Checked: 2026-12-19 · Review: verified
- arXiv v1の書誌、§2–3・表2・付録C.1/C.2を確認。状態検証器は学習時にシミュレータ情報を利用し、実機での独立した成功判定は実証していない。公式GitHubの実装LICENSEはApache-2.0。作者の公開・非ゲートのRoboLab用π0.5接続プランナーにmodel.safetensorsがあり、モデルカードはApache-2.0表記: https://huggingface.co/insync-robotics/robolab-qwen35-insync-planner-pi05 。下位方策や全実験の重み一式の確認ではない。

### AWAM-0: Agentic World Action Model for Embodied Intelligence

- ID: `HYBRID-0179`
- Published: 2026-11-29
- Authors: Ruiqi Song; Baiyong Ding; Shimin Shu; Chenming Zhang; Ruilin Wang; Dujun Nie; Yuanhui Huang; Lei Fan; Yuchen Li; Wenzhao Zheng; Yuhang He; Chen Lv; Hangbin Wu; Long Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.39553) · [PDF](https://arxiv.org/pdf/2611.39553) · [Project](https://ruiqi-song.github.io/AWAM/)
- Tags: agentic-wam, closed-loop-deliberation, experience-memory, world-evidence
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

高レベル推論と未来・動作生成を分け、記憶検索と予測された物理結果を使って動作意図を更新する。

**主な貢献**

学習時は同一状態からの複数意図をシミュレーションで採点し、推論時は一つの意図を実行して必要時に再推論する。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML §3–6参照。公式GitHub https://github.com/ruiqi-song/AWAM はREADME/ライセンスのみ。公式HFモデル・データは.gitattributesのみで、本体公開ではない。

### Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents

- ID: `HYBRID-0163`
- Published: 2026-11-25
- Authors: Lai, Yuxiang; Zhong, Jike; Li, Yu-Jhe; Wang, Lan; Liu, Chengzhi; Tang, Youbao; Li, Ming; Xiao, Xi; Yang, Xiaofeng; Zhao, Liang; Mai, Zheda; Fan, Ruixi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34778) · [PDF](https://arxiv.org/pdf/2611.34778)
- Tags: X-Harness, robot-use-agent, policy-harness, evaluation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLMによるロボット操作ハーネスと凍結VLA/WAMの組み合わせを、8つのシミュレーションベンチマークで系統的に調べる。

**主な貢献**

知覚の接地、閉ループコード、能力に応じた役割分担、条件付きの実行時救済をX-Harnessにまとめる。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 手法・結論。47万超は著者の総ロールアウト数。結論が評価コード・ログの配布先に挙げる https://github.com/google-research/x-as-policies は確認時に公開ファイル取得不可。実装・重み未確認。

### Mind2Act World: A Diagnostic Benchmark for Embodied Mind, Physical Action, and Mind-Action Composition in Robotic Manipulation

- ID: `HYBRID-0158`
- Published: 2026-11-19
- Authors: Yuzhi Huang; Jie Wu; Fanding Huang; Junchao Lin; Weichen Zhang; Ziyi Xiong; Yang Li; Zhengwei Xie; Zhimin Wang; Zhen Liu; Jiazhen Huang; Yuzheng Zhang; Yuche Liu; Hongyi Yang; Chen Tang; Shixiang Tang; Hakan Aktas; Adam Wu; Duo Wu; Kangye Ji; Shuzhao Xie; Huanan Liu; Weijue Bu; Chenxin Li; Xinyuan Wang; Tianyi Bai; Yinan Mao; Jiawei Wang; Minglei Li; Heng Yu; Ehsan Adeli; Minchen Li; Yong-Lu Li; Cengiz Öztireli; Huazhe Xu; Chao Yu; Jing Zhang; Shanghang Zhang; Weitao Zhou; Wenwu Zhu; Cheng Chi; Jingyan Jiang; Zhi Wang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.26444) · [PDF](https://arxiv.org/pdf/2611.26444) · [Code](https://github.com/Mind2Act/Mind2Act_World) · [Project](https://mind2act-world.com/)
- Tags: benchmark, closed-loop, failure-diagnosis, task-state, physical-execution
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

30種のシミュレーション操作を180の設定に展開し、履歴を用いる推論(Mind)、精密な動作(Act)、行動結果を次の判断に使う統合(Mind2Act)を切り分ける。マルチモーダルエージェント、VLA、WAMを評価する診断基盤であり、三者を統合した方策の提案ではない。

**主な貢献**

三つの設定と実行診断を組み合わせ、推論・動作・両者の接続のどこで失敗するかを分析。最も成績の良いエージェントでも論文報告の成功率はMind 52.7%、Act 39.0%、統合12.0%。

**確認記録**

- Checked: 2026-11-23 · Review: verified
- arXiv v1・公式ベンチマーク実装を確認。原著コードMIT: https://github.com/Mind2Act/Mind2Act\_World/blob/main/LICENSE 。配布デモや評価アセットは方策重みではなく、第三者のコード・アセットにも別条件がある。

### RynnUnify: Towards Unified Embodied Brain

- ID: `HYBRID-0161`
- Published: 2026-10-23 · Updated: 2026-11-20
- Authors: Minghao Zhu; Bohan Hou; Kun Xiang; Zixuan Wang; Yinzhou Tang; Yifei Yang; Zhikai Wang; Tianyi Zhang; Kehan Li; Haoyu Zhao; Siteng Huang; Leigang Qu; Sicong Leng; Dongchi Huang; Xiao Lin; Ronghao Dang; Mingxiu Chen; Shijian Lu; Yue Wang; Xiaodan Liang; Zhenyu Zeng; Deli Zhao; Chengju Liu; Jianfei Yang; Xin Li
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.32965) · [PDF](https://arxiv.org/pdf/2610.32965) · [Code](https://github.com/alibaba-damo-academy/RynnUnify) · [Project](https://alibaba-damo-academy.github.io/RynnUnify.github.io/)
- Tags: RynnUnify, embodied-reasoning, world-generation, action, interleaved-thinking
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

視覚言語による身体化推論、世界の生成、動作生成を共有基盤で扱い、用途別に推論器や操作用のチェックポイントへ展開する。

**主な貢献**

推論と将来視覚の生成を交互に使うための統合モデルを構成し、RoboCasaで世界・行動モデルとして評価する。

**確認記録**

- Checked: 2026-11-24 · Review: verified
- arXiv v2・公式実装を確認。プロジェクト独自コードとBCPOはApache-2.0、VisualPlanはOpenMDW-1.1の別条件。公式HFにRoboCasa用7シャード・独自の重み条件: https://huggingface.co/Alibaba-DAMO-Academy/RynnUnify-WAM-RoboCasa 。外部依存や実機は未検証。

### Agentic World Action Models

- ID: `HYBRID-0146`
- Published: 2026-10-21
- Authors: Zhuoyang Liu; Dantong Niu; Botong Zhang; Boning Shao; Jing Wang; Ruijie Zheng; Yuvan Sharma; Runyu Lu; Jiaming Liu; Renrui Zhang; Roei Herzig; Yutong Bai; Ken Goldberg; Danfei Xu; Yuke Zhu; Guanzhi Wang; Linxi "Jim" Fan; Trevor Darrell
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.30136) · [PDF](https://arxiv.org/pdf/2610.30136) · [Code](https://github.com/ZhuoyangLiu2005/agentic-wam) · [Project](https://agentic-wam.github.io/)
- Tags: AW-0, joint-code-video-action, mixture-of-transformers, skill-library, masked-code-diffusion, hybrid-execution, bimanual
- Model size: SDAR-1.7B code body + Cosmos-Predict2.5-2B video expert + action DiT; frozen Qwen3-VL-2B vision tower; total unknown
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

視覚と言語に接地したskillコード、未来動画、低レベル行動を三専門家の共同denoisingで生成するAW-0。実演からskillライブラリと時刻整合したプログラムを自動抽出し、通常はコードを予測の文脈として使い、任意の実行モードではコード呼出しと行動chunkを切り替える。

**主な貢献**

RoboTwin 2.0の50課題でclean/random平均成功率50.7%、2機体8実機課題で平均rubric score 71.1%を報告。後者は二値成功率ではない。コードを世界予測と制御に接続する構造を示すが、視覚的分布変化への弱さとskill引数の接地誤りは残る。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- 2026-10-09〜22の選択増分調査。本文前にcanonical arXiv/DOI aliasと正規化・近似題名を既存376件へ照合し一致なし。arXiv absで全著者・v1初稿10-21・改訂なしを確認。読解範囲は https://arxiv.org/html/2610.30136v1 §§2–3、Appendix A・Lの構造的選読。実機は各課題3学習seed×16試行。simulation hybridは別収集CaP実演を使い、defaultとの純粋な実行方式だけの比較ではない（clean63.1/random29.2、default80.8/20.6）。実機hybridはYAMの1課題のみ、オンライン自己学習の実証なし。公式project→repoの実モデル実装を確認、commit 7ad228bebb897bf01705cc10171e1d88cf5e9b22。実装BSD-2-Clause: https://github.com/ZhuoyangLiu2005/agentic-wam/blob/7ad228bebb897bf01705cc10171e1d88cf5e9b22/LICENSE 。公式配布 https://huggingface.co/miniFranka/agentic-wam-pretrain-yamego3k-soup-e1 のagenticwam\_pretrain.pt（9,959,836,973 bytes、revision 603c59fd434774a269978e704730ba60740b1c17）とmodel cardのBSD-2-Clauseを独立確認。外部凍結モデルは各自の条件、事前学習corpusと初期Cosmos動画checkpointはこのreleaseに含まれない。総parameter数は未確認。重み取得・実行・数値再現なし。 PDF URLはabsの実リンクをHEADでHTTP 200/application/pdf確認（本文bytes未取得）。

### RoboCoach: World Models as Active Coaches for Compositional Robot Skills

- ID: `HYBRID-0104`
- Published: 2026-09-30
- Authors: Jiajun Liu; Yifan Chen; Yichao Liu; Jiayi Zhang; Ruoqu Chen; Shaoxuan Xie; Guocai Yao; Mengdi Xu; Sen Cui; Changshui Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.39685) · [Code](https://github.com/RoboCoach-AI/CoachWorld) · [Project](https://robocoach-ai.github.io/)
- Tags: RoboCoach, CoachWorld, skill-routing, progress-judge, targeted-demonstrations, LoRA
- Model size: CoachWorld backbone: Wan2.2-TI2V-5B; full system total unknown
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

VLAスキル専門家を行動条件付き世界モデル内で実行し、進捗判定器が最初の未完了サブタスクを特定する。その失敗を集約して、追加デモと更新対象の専門家を選ぶ。

**主な貢献**

Route–Imagine–Diagnose–Improveループで、計画・世界モデルの想像・スキル別LoRA更新を接続。長期タスク全体の追加デモではなく局所的な監督に予算を配分する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv初稿とHTML本文3.1–3.4節の共有VLA backbone、router、judge、CoachWorldを確認。公式実装公開はCoachWorld部分であり全router/進捗判定/専門家更新パイプラインの公開とは区別。実装root MITを確認: https://github.com/RoboCoach-AI/CoachWorld/blob/main/LICENSE 。Wan2.2等の第三者コードは別条項。HF dit\_model.safetensorsを確認: https://huggingface.co/JEdward/CoachWorld/tree/main 。重み利用ライセンスは未確認。
