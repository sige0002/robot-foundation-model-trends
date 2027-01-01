<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# Hybrid / vla-agent

[← hybrid](README.md) · [CSV master](../papers.csv)

90 records · Published date 降順（同日 ID 降順）

### TaskJev: Streaming Execution Monitoring for Hierarchical Robotic Agents

- ID: `HYBRID-0295`
- Published: 2026-12-31
- Authors: Jingqiu Wu; Lei Yao; Yirui Zhou; Lap-Pui Chau; Yi Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50648) · [PDF](https://arxiv.org/pdf/2612.50648)
- Tags: streaming-verifier, Wait-Success-Failure, recurrent-memory
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚履歴から待機・成功・失敗を連続採点するverifier。近傍詳細と再帰圧縮された古い履歴を組み合わせる。

**主な貢献**

3sim benchmarkで周期的VLM照会と比較し、Piper実機で相対成功改善58.3%。絶対pt及び長時間性能は同一評価条件で解釈。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### ARMS: Alarm-triggered Routing with Matched Supervision for Frozen Vision-Language-Action Policies

- ID: `HYBRID-0294`
- Published: 2026-12-31
- Authors: Jianyu Chen; Chenyang Jiang; Junyu Long; Guoying Sun; Yandong Guo; Yiren Zhao; Ziyang Rao; Yiling Wu; Hongyang Yu; Weiyu Guo; Jingyong Su
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50263) · [PDF](https://arxiv.org/pdf/2612.50263)
- Tags: post-recovery-routing, failure-alarm, matched-counterfactual
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

失敗alarmでVLMの短い修正を行い、その修正後の同一状態から各凍結VLAを継続させた教師で次の方策を選択する。

**主な貢献**

RoboCasa365 2500試行52.44%、LIBERO-Pro 2000試行58.70%、単独最良比+6.84/+4.95pt。双腕humanoid実機の3課題71.67%は進捗ベースrouting。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### ConCap: Constraint- and Capability-Aware Brain-Cerebellum Collaboration for Robotic Manipulation

- ID: `HYBRID-0293`
- Published: 2026-12-31
- Authors: Wanyou Wang; Qichen Tan; Ziyi Liu; Sen Wang; Jiajie Xu; He Huang; Min Zhang; Zhijun Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50045) · [PDF](https://arxiv.org/pdf/2612.50045)
- Tags: constraint, capability, handover, frozen-VLA, experience
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

高位計画を測定可能な空間・運動制約で表し、開始状態ごとの技能能力と要求の共通部分を用いて技能選択と引継ぎを計画する。

**主な貢献**

凍結VLAと運動学toolでLIBERO95.8%、PRO94.9%、RoboCasa365 93.8%。試行から能力モデルを更新し方策重みを固定する。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 HTML表1等：RoboCasa365 unseen91.9%、all93.8%は異なる集計。課題制約と技能能力のデータ駆動計画であり実機制約充足保証ではない。 独立追試なし。

### Remember What Matters: On-Demand Memory for Long-Horizon Robotic Manipulation

- ID: `HYBRID-0292`
- Published: 2026-12-31
- Authors: Yaoting Huang; Yifu Yuan; Yue Wang; Yutong Li; Shuoheng Zhang; Hongyao Tang; Pengyi Li; Yi Ma; Yan Zheng; Jiangye Hao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49986) · [PDF](https://arxiv.org/pdf/2612.49986)
- Tags: memory, subtask-index, object-memory, long-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

OnCueは工程の言語記録から関連した過去段階を検索し、シーン記憶と物体記憶を現在画像・指示とともに低レベルexecutorへ渡す。

**主な貢献**

RMBench84.0%、RoboTwin-MeM95.8%、2実機platformの3課題88.3%平均。タスク条件付き検索と段階対応が貢献。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### RoGE: Benchmarking Robot Adaptation in a Changing World

- ID: `HYBRID-0291`
- Published: 2026-12-31
- Authors: Xuanya Zhu; Feifan Song; Wenqing Wang; Haosen Yang; Da Li; Xiatian Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49708) · [PDF](https://arxiv.org/pdf/2612.49708)
- Tags: benchmark, goal-change, environment-change, adaptation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実行済みの共通prefixから目標変更と環境変化を交差させ、既済作業の維持・変更・破棄を評価するRoGE。

**主な貢献**

目標と物理環境の各変更を単独で扱えても組合せで失敗することをVLA/WAMとagentの比較で示す。agentには推論コストも発生。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### DexFacet: Capability-Factored Learning for Long-Horizon Bimanual Dexterous Manipulation

- ID: `HYBRID-0290`
- Published: 2026-12-31
- Authors: Zhaoyan Qian; Yanan Zhou; Jinhe Tang; Ruixiao Dai; Weiming Zhi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49599) · [PDF](https://arxiv.org/pdf/2612.49599) · [Project](https://aus.bot/research/dexfacet/)
- Tags: dexterity, bimanual, capability-factorization, RL
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

段階ごとの左右手の目標をagentが割り当て、双腕協調を模倣、手内操作を局所RLで学ぶ。

**主な貢献**

異なる学習信号で不足能力を補う構成を実機のブラッシング、バーコード読取、ねじ回しで検証。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 著者公式projectページ確認。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### Interject: Measuring the Value of Interrupting a Robot Policy

- ID: `HYBRID-0288`
- Published: 2026-12-30
- Authors: Ziying Song; Zejian Kang; Lei Yang; Lin Liu; Shaoqing Xu; Mingyu Ma; Helong Huang; Peiliang Wu; Caiyan Jia; Xiangru Huang; Chen Lv
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48327) · [PDF](https://arxiv.org/pdf/2612.48327) · [Code](https://github.com/modaxiansheng/Interject) · [Project](https://modaxiansheng.github.io/Interject-Project/)
- Tags: Interject, frozen-VLA, intervention, counterfactual, evaluation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

同一sim状態からVLAへ補正を加える分岐と中断しない分岐を同じ期限で比較し、自然回復による見かけの功績を除く。

**主な貢献**

LIBERO-PROでは失敗しそうな状態で再配置+9.0pp、成功しそうな状態−38.3pp。stall時−2.4pp（CI−8.3〜4.2）。task lookupや未見タスク対照を用いて監督の追加価値を測る。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。公式プロジェクトの到達確認。公式repo 8b91219a312e：analysis/の比較実装とライセンス確認。外部モデルの重みは別。 実装Apache-2.0 https://github.com/modaxiansheng/Interject/blob/8b91219a312e0acbfc1c7554188fcf5d11681575/LICENSE 。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation

- ID: `HYBRID-0286`
- Published: 2026-12-30
- Authors: Yizhuo Wu; Bingxuan Li; Huan Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47921) · [PDF](https://arxiv.org/pdf/2612.47921) · [Project](https://premo-motion.github.io/)
- Tags: PreMo, motion-tokenization, frozen-VLM, B-spline
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLMのテキスト生成前の隠れ表現から粗い手先経路を読み出し、幾何条件付き軽量方策で細かい軌道へ変換する。

**主な貢献**

任意のprefixで全軌道が復号できる階層B-spline。LIBERO同一VLM/harnessのテキストagent比+8.8pp、成功までの時間54%減。実機4タスク平均93.3%と報告。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。公式プロジェクトの到達確認。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Code-Guided Policy Learning

- ID: `HYBRID-0282`
- Published: 2026-12-29
- Authors: Yaoyutong Shen; Di Wu; Dongchen Zheng; Jiahui Chen; Feiran You; Jiayu Chen; Hongyang Du
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46251) · [PDF](https://arxiv.org/pdf/2612.46251) · [Code](https://github.com/yutong021/CGPL) · [Project](https://yutong021.github.io/CGPL)
- Tags: CGPL, code-guided, on-policy-distillation, small-policy
- Model size: 3.1–4.5M
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

特権sim状態を使う閉ループプログラム教師をcoding agentが作り、RGB方策にon-policy蒸留する。

**主な貢献**

学生の失敗を診断して教師を変更。3.1〜4.5M CNN-MLPでDexJoCo98.4%、EmbodiedSWE94.4%、実機3課題でzero-shot転移を報告。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 公式project到達確認。 公式Gitツリーに実装を確認、MIT実装ライセンス（https://github.com/yutong021/CGPL/blob/HEAD/LICENSE）。 cgpl/実装、thirdpartyは別条件。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### One Action Protocol for All Robots

- ID: `HYBRID-0277`
- Published: 2026-12-29
- Authors: Fengxiaoxiao Li; Chao Liang; Xu Huang; Yufeng Sun; Ke Chen; Jianhuan Lai; Tianyi Ding; Jiawen Chen; Zhipeng Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45982) · [PDF](https://arxiv.org/pdf/2612.45982)
- Tags: US0, embodiment-transfer, action-interface, runtime
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

上位Agent・方策の動作意図を111次元共通インタフェースに変換し、機体別最適化・手のretarget・substep feedbackを下位層に残す。

**主な貢献**

上位固定で3種機体への転移を2ベンチマークで評価。RoboTwin50課題57.92%、BEHAVIOR-1K10課題36.67%スキル完了。固定上位命令で下位の改善も比較。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 個別実装・重みの公開は未確認。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf

- ID: `HYBRID-0266`
- Published: 2026-12-24
- Authors: Yichong Zhang; Jiayi Qian; Yanxiang Zhu; Zizhuo Wang; Jason Jabbour; Zishen Wan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40954) · [PDF](https://arxiv.org/pdf/2612.40954) · [Code](https://github.com/wan-research-group/EmbodiedPerf) · [Project](https://wan-research-group.github.io/EmbodiedPerf/)
- Tags: EmbodiedPerf, execution-system, co-execution, edge-latency, P99
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

単独モデルだけでなく知覚・計画・制御を同時実行する身体AIシステムの計算資源競合を測る評価枠組み。

**主な貢献**

協調実行の仕組みを同じバックエンドで比較し、制御応答P99をThor最大5.8倍、H100最大3.0倍、Orin最大2.8倍短縮、閉ループ着地シミュレーション28→47/50と報告。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。一次資料リンク先の公式projectを確認。 SDK/evaluation/Policy Backboneの公開実装MIT: https://github.com/wan-research-group/EmbodiedPerf/blob/main/LICENSE 。測定対象各方策の重みは別。 HTML表3–4: H100のπ0.5ではRoboTwinの時間97.5%が動作実行、LIBERO-Spatialは57.1%。推論時間・全タスク時間・電力は別。表3は記録再生とsim成功率、着地は閉ループsim。

### EquiKey: Object-Centric SE(3)-Equivariant Keypose Guidance for One-Shot VLA Adaptation

- ID: `HYBRID-0262`
- Published: 2026-12-24
- Authors: Zhian Su; Wei Yu; Yicheng Ma; Xidan Zhang; Weijie Kong; Huixu Dong
- Venue: ICLR 2027 (accepted, arXiv)
- Links: [Paper](https://arxiv.org/abs/2612.40587) · [PDF](https://arxiv.org/pdf/2612.40587)
- Tags: EquiKey, SE3-equivariance, keypose, one-shot, geometric-guidance
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

単一教示からタスク関連のキーポーズを予測する物体中心SE(3)同変モデルと、キーポーズ条件付き凍結VLAを階層化する。

**主な貢献**

疎な幾何目標を時間方向に指定して現在観測から密な動作を生成。RoboTwin2.0の10未見タスクと実機one-shotで評価し、実機73.3%対最良比較18.3%と報告。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。採択会議はarXivの著者コメントに基づく。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Virtual Hand: Test-Time Grasp Canonicalization for Sim-Trained VLAs in Precision Insertion

- ID: `HYBRID-0261`
- Published: 2026-12-23
- Authors: Kai Pei; Jiaqi Shan; Boyu Yang; Chencheng Wu; Siqi Zhang; Jiakang Wang; Qiufeng Wang; Yaran Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40013) · [PDF](https://arxiv.org/pdf/2612.40013)
- Tags: Virtual-Hand, precision-insertion, digital-twin, grasp-offset, geometric-canonicalization
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

挿入物とグリッパの相対姿勢差を推定し、実ロボットは部品を穴に整列、仮想双子は教示時の標準把持で画像を描画する。仮想方策の指令を実腕座標へ戻す。

**主な貢献**

追加教示・再学習をせず方策入力の把持分布を標準化する。実機2タスク、半径方向2.5mmすきまで120試行90.8%と報告。正確な姿勢推定が前提。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML表II–IV: 実機標準把持Pi0.5は20試行×2タスク、17.5→95%平均。変位あり正式試験はVirtual Handのみ、他手法は実機pilot失敗のためsim比較。実物姿勢推定/校正が必要。

### RoboWeave: A Probabilistic Neural Skill Graph for Continual Decoupled Manipulation

- ID: `HYBRID-0257`
- Published: 2026-12-23
- Authors: Zihao Li; Xihe Shao; Zihan Liu; Muqing Jiang; Ranpeng Qiu; Yincong Chen; Yusen Xie; Guoqiang Ren; Weiming Zhi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38929) · [PDF](https://arxiv.org/pdf/2612.38929)
- Tags: RoboWeave, SafeKernel, skill-graph, continual-learning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

オフラインのコードエージェントが固定スキル群を接続し、オンラインは画像・状態・履歴から境界遷移を一回の推論で判断する。

**主な貢献**

固定埋め込みの局所カーネル記憶でLoRA専門器を選び、競合する更新はオフラインのグラフ修正へ分離。RoboCasaと双腕実機を評価。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML手法・評価確認。凍結された技能ライブラリを前提とする。ゼロAPIトークンは配備時で、コード生成時の計算は別。

### Agent-Guided Reinforcement Learning for Robot Policy Improvement

- ID: `HYBRID-0254`
- Published: 2026-12-23
- Authors: Weijun Dong; Carl Qi; Mingyuan Zhang; Manikantan Nambi; Lillian J. Ratliff; Jeroen Vanbaar; Dylan Randle; Jose Barreiros
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38679) · [PDF](https://arxiv.org/pdf/2612.38679)
- Tags: agent-guided-RL, failure-analysis, soft-imitation, LIBERO
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

失敗ロールアウトをツール使用エージェントが非同期分析し、改善すべき状態と代替動作を提案する。RLとソフト模倣でその提案を利用。

**主な貢献**

LIBERO 10タスク400エピソード予算下で純RLの正規化成功スループットの6.9倍。提案の直接模倣との比較も実施。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### DexGauge: Benchmarking Dexterous Manipulation Beyond Task Success

- ID: `HYBRID-0251`
- Published: 2026-12-23
- Authors: Langyong Shi; Pengfei Wang; Runru Zhang; Chengjin Pi; Yulong Zhao; Zhengxu Hou; Shuo Gao; Wenli Li; Lingfei Liao; Qiangang Zhu; Wei Cheng; Chaojie Dong; Xinyi Quan; Zixin Ye; Yongchao Huang; Chunle Gao; Yi He; Yuhang Li; Tongyu Wei; Zhiyu Sun; Huaxia Xia; Xiaoxiao Hu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38303) · [PDF](https://arxiv.org/pdf/2612.38303)
- Tags: DexGauge, VTLA, tactile-ablation, independent-verifier
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

力・物体運動・変形を独立評価に使い、成功率だけでは区別できない把持過力や受け渡しの過程を測るシミュレーションベンチマーク。

**主な貢献**

同一初期状態で触覚の有無を比較。滑り回復では触覚除去により全段階到達が増えても過大初期把持力が5/20から20/20に増えた。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 absと書誌。HTML URL確認時404、本文数値の追加照合なし。全てシミュレーションであり物理的な触覚評価・品質保証ではない。

### Spatially Grounded Affordance Conditioning for Instruction-Guided 6-DoF Grasping

- ID: `HYBRID-0249`
- Published: 2026-12-23
- Authors: Xiaodong Li; Guohui Tian; Heng Liu; Yongcheng Cui; Xuyang Shao; Mengyang Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38184) · [PDF](https://arxiv.org/pdf/2612.38184)
- Tags: affordance, 3D-grounding, diffusion-grasp, UR3
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像と言語から機能的な把持部位を選び、画素座標でなく意味条件だけを3D点群側へ再接地し、拡散モデルで把持姿勢を生成する。

**主な貢献**

空間根拠付き条件と対象座標系での再接地を分離。UR3の4タスク比較で端末成功27.5%から87.5%を報告。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Propose, then Execute: A Fine-Tuned VLM Navigator with a Lattice Map Executor for Human-Aware VLN

- ID: `HYBRID-0248`
- Published: 2026-12-23
- Authors: Hoseong Kim; Jay Shim; Junwon Son; Rakwon Choi; Younggi Kim; Hyungmo Koo; Seokjun Lee; Myeongsu Kang; Areum Kim; Wonseop Lee
- Venue: RoboWorld Challenge 2026 technical report
- Links: [Paper](https://arxiv.org/abs/2612.38127) · [PDF](https://arxiv.org/pdf/2612.38127)
- Tags: VLN, lattice-A-star, human-aware, navigation
- Model size: Qwen3-VL-4B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

言語経路を解釈するVLMとRGB-D地図に基づく格子探索を分け、移動人物への衝突リスクを加味して実行する。

**主な貢献**

実行器を学習ループに組み込みRFTとGRPOで移動提案を改善。モデル選択用300エピソードと公式テスト順位は別評価。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### PARIS: A Physical Agent-in-the-Loop Recursive Improvement System for High-Precision Robotic Manipulation

- ID: `HYBRID-0242`
- Published: 2026-12-21
- Authors: Tongqing Chen; Hang Wu; Jiasen Wang; Guozhao Huang; Jia Li; Xiaopeng Xie; Xiaotao Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.34830) · [PDF](https://arxiv.org/pdf/2612.34830)
- Tags: PARIS, recursive-improvement, teacher, phase-switch
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

精密局面を分類するモデルでVLAと軽量RL Token方策を切り替え、学習中の難しい状態だけ教師エージェントを呼び出す。

**主な貢献**

実行された修正と行動を記録して局所方策を更新し、展開時は教師なし。実機4系統とシミュレーションの合計250試行で247成功（98.8%）と報告。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 公開HTMLを取得し、要旨と関連手法・評価記述を照合。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### A2-VLA: Ambiguity-Awareness for Vision-Language-Action Policies

- ID: `HYBRID-0240`
- Published: 2026-12-19
- Authors: Matthew Lisondra; Beno Benhabib; Goldie Nejat
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.32655) · [PDF](https://arxiv.org/pdf/2612.32655) · [Project](https://a2vla.github.io/)
- Tags: A2-VLA, ambiguity, target-grounding
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLAの前段にVLMで指示と候補物体の照合を行う仕組みを置き、競合する物体画像領域を補完置換する。

**主な貢献**

複数物体では完了確認後に次の対象を再評価して逐次操作。単腕シミュレーションと双腕実機で評価したが真に不足する意図情報を常に解消できるわけではない。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 公式サイトへの到達を確認。

### Native-RUA: Learning to Use Robots Beyond Action Policies

- ID: `HYBRID-0234`
- Published: 2026-12-17
- Authors: Zidong Wang; Bolun Wang; Zile Wang; Runjia Qian; Guanjie Chen; Fan Xie; Xiaoyang Tang; Yaokun Li; Yuhan Zhou; Xingyu Lai; Zeyu Lu; Xiangyuan Xue; Fan Wu; Yunyi Li; Zexiang Liu; Fei Kang; Mengyin An; Yaohui Wang; Wanli Ouyang; Yang Liu; Yangguang Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28879) · [PDF](https://arxiv.org/pdf/2612.28879) · [Code](https://github.com/WZDTHU/NativeRUA)
- Tags: Native-RUA, calibrated-RGB, 3D-grounding, code-as-action, execution-receipts, state-versioned-memory
- Model size: 9B
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

RGBとロボット状態から、校正付き3Dアンカーを使うPythonサブゴールを生成するVLMを学習する。接触などで制御を打ち切る実行層、観測を更新する実行結果、版管理付き空間記憶を組み合わせる。

**主な貢献**

9B版はシミュレーションのRoboDojoで51.3%、cleanのみで学習したRoboTwin 2.0のrandomizedで55.6%、LIBERO系列3ベンチ平均84.4%。校正済み双腕実機は4件の定性デモ。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1の書誌・初稿日および本文のTables 2–4/実機節と公式GitHubの実装・Apache-2.0 LICENSEを確認: https://github.com/WZDTHU/NativeRUA/blob/main/LICENSE。論文リンク先のHFコレクション https://huggingface.co/collections/Good-Fellow/nativerua 内でLibero・RoboTwin・RoboDojoの非ゲートsafetensorsファイル一覧とApache-2.0カードを個別確認、未取得。分類は学習済み視覚言語行動モデルと実行・再計画機構の一体化。

### GigaBrain-R0: Recursive Self-Improvement-Empowered Online RL for Precise Robotic Manipulation

- ID: `HYBRID-0231`
- Published: 2026-12-16
- Authors: GigaBrain Team; Angen Ye; Guan Huang; Hengyu Zhong; Kai Liu; Lv Feng; Pengfei Yi; Weijie Ke; Xiaofeng Wang; Xinze Chen; Yang Wang; Yifei Nie; Yun Ye; Zheng Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26856) · [PDF](https://arxiv.org/pdf/2612.26856) · [Project](https://gigaai.cc/blog/gigabrain-r0)
- Tags: online-reinforcement-learning, recursive-self-improvement, human-in-the-loop, precise-manipulation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

精密操作向けに、進捗推定を伴うオフライン事前学習と現場のオンラインRLを組み合わせ、人または固定の外部エージェントに評価・リセット・例外対応を担わせる。

**主な貢献**

オンライン段階でVLAと進捗推定器を凍結し、軽量なactor–criticのみ更新する。実機5タスクの著者報告では直近10回が連続成功する最初の時点は27〜49エピソードで、長期無介入の保証とは異なる。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1要旨・本文を確認。論文が明記した訓練コードは公開予定で、公式GitHubリンクは2026-12-17時点でAPI 404。コード・重み・ライセンスは未確認。

### Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation

- ID: `HYBRID-0230`
- Published: 2026-12-16
- Authors: Xingping Chen; Zihao Mo; Yimin Chen; Yu Lu; Zhanghui Kuang; Guanbin Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26742) · [PDF](https://arxiv.org/pdf/2612.26742) · [Code](https://github.com/bingaochen/Astra-on-RoboMME) · [Project](https://bingaochen.github.io/Astra-on-RoboMME/)
- Tags: RoboMME, GroundSG, execution-budget, monitoring, experience-memory, benchmark
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

既存VLAのGroundSGを凍結し、上位エージェントが観測履歴から部分目標を決めて監督する記憶依存操作。RoboMMEの全16課題、各50エピソードのシミュレーションで97.1%成功し、制御ステップの54.9%は上位の追加確認なしだった。

**主な貢献**

次回レビューまでの制御ステップ上限と早期割り込み監視を課題・進捗に応じて指定し、前回の監督経験を見直すことでVLAの重みを変えずに実行と復旧を調整する。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1の初稿日・書誌・本文を確認（https://arxiv.org/html/2612.26742v1）。論文の比較実験と著者ページ・実装を確認。実装Apache-2.0 https://github.com/bingaochen/Astra-on-RoboMME/blob/main/LICENSE 。Hugging Face https://huggingface.co/bingaochen/Astra-on-RoboMME-Monitor に監視器のApache-2.0表記の非ゲートLoRAファイルを確認（上位モデルやVLAの重み公開とは別）。

### XR-Harness: Unified Embodiment Primitives for Physical Foundation Models

- ID: `HYBRID-0229`
- Published: 2026-12-16 · Updated: 2026-12-26
- Authors: Heiro Lin; Vincent Chen; Haolin Zhuang; Alan Song; Niko Huang; Ebbo Xue; Tim Ma; Leon Pan; Adam Lee; Banghong Liang; Cris Wu; Ruiyang Xu; Harrison Huang; Lumen Zhang; Chris Pan; Lily Li; Howard Chen; Sloan Han; Kevin Cheung; Aden Zhou; Alex Li; Regis Cheng; Ryan Yu; Pushi Zhang; Wynton Wang; Enzo Yu; Porter Pan; Ingrid Yu; Howard Lu; Lian Ruan; Cloud Yan; Lane Jin; Shalfun Li; Roy Gan; Hao Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26417) · [PDF](https://arxiv.org/pdf/2612.26417) · [Code](https://github.com/X-Square-Robot/xr-harness) · [Project](https://x2robot.com/pages/xr-harness)
- Tags: Robot-Agent-Protocol, embodiment-discovery, asynchronous-execution, provenance, RoboDojo
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

上位の視覚言語エージェントと下位の操作方策を、ロボットの観測、実行能力、制御権を表す共通のインターフェースで接続する。RoboDojoと異なるシミュレータ・実機構成で統合を検証した。

**主な貢献**

Robot Agent Protocolが実機構成を実行時に解決し、計測された状態と指令の進行状態を分離する。異なる周期の推論、連続制御、結果確認、人による介入を非同期に扱い、来歴付きの実行記録にまとめる。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv v1の初稿日・書誌・本文を確認（https://arxiv.org/html/2612.26417v1）。本文§2–4・公式実装とREADMEを確認。XR Brain内の上流MIT表記は実装全体に適用できない。GitHubルートの統一ライセンスと固有重みの公開は未確認。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 v2はRoboDojoの追加バックボーン結果とレイアウト変更。公式リポジトリの統一ライセンスは依然未確認。 2026-12-29再確認: v3改訂コメントはChris Panの著者追加。最新著者と公式ライセンスを再確認。 公式project到達確認。 公式Git公開ツリーのrap-runtime/・xr-harness/とMITの実装ライセンス（https://github.com/X-Square-Robot/xr-harness/blob/HEAD/LICENSE）確認。第三者資産は別条件。 公式READMEはX Square Robot所有統合コード・XRプラグイン・RAP RuntimeについてMITを明示。第三者依存・モデル・APIは別条件。

### Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention

- ID: `HYBRID-0228`
- Published: 2026-12-15 · Updated: 2026-12-22
- Authors: Guiyi Wu; Zicheng Zhu; Siyuan Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24820) · [PDF](https://arxiv.org/pdf/2612.24820)
- Tags: sequential-monitoring, failure-detection, action-chunk, agent-takeover
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLAの行動チャンク列から異常の持続を推定し、一時的な外れ値では証拠をリセットする監視器ReSET。エピソード単位の成否だけで学習し、必要時に上位エージェントへ制御を渡す。

**主な貢献**

v3本文表3のLIBERO-10全10タスク200対・520ステップ共通予算（DeepSeek reasoning-50）でnative77.5%、ReSET-RUA82.5%、介入率18.5%、救済12・悪化2件。旧警報済み状態だけの評価とは異なる。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 arXiv本文とGitHub検索で公式実装・重みに到達せず、公開状況は未確認。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 要旨では従来の主要手法・評価を確認。改訂箇所の全差分は未確認。 12月23日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価は旧確認記録に基づく。 改訂箇所の全差分は未確認。 v3本文表3・16の全試行比較を確認し貢献欄を更新。全てシミュレーション。

### ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree

- ID: `HYBRID-0227`
- Published: 2026-12-15
- Authors: Mu Huang; Yubin Hu; Liangjun Xing; Kerui Ren; Tao Lu; Bo Dai; Yinghao Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24235) · [PDF](https://arxiv.org/pdf/2612.24235)
- Tags: pre-execution-rehearsal, skill-tree, recursive-self-improvement, trajectory-revision
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結したロボット方策が出す手先軌道を、VLMが画像と必要時の3D点問い合わせで実行前に審査・修正する。工程ごとの確認と修正手順をスキル木に持ち、失敗ログから段階ごとに更新する。

**主な貢献**

失敗を動作段階に帰属させ、共通の修正手順を再利用。3回のスキル木更新後にRoboTwin 2.0 Hardの凍結π0.5で94.2%（+17.4ポイント）。実機2課題の各5試行は同じVLMが生成する軌道の審査あり対なしであり、凍結VLAの実機比較ではない。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 関連する同名GitHubは確認時点で資料とREADMEのみ。手法の実装・重み・実装ライセンスは未確認。

### What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models

- ID: `HYBRID-0225`
- Published: 2026-12-14
- Authors: Shuai Liu; Jiawei Gu; Li Siyao; Lingdong Kong; Jingkang Yang; Ziwei Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.23105) · [PDF](https://arxiv.org/pdf/2612.23105) · [Code](https://github.com/choiszt/context-for-vla) · [Project](https://choiszt.github.io/context-for-vla/)
- Tags: context-conditioning, planner-interface, subgoals, ablations
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

上位の視覚言語プランナがVLAに渡す文脈を、知覚・知識・記憶・予測に分け、各情報の内容や形式を一つずつ変えて比較する。

**主な貢献**

目で見える冗長な情報でも学習後に依存が生じ得る。RoboMMEの7課題では、プランナの出力に合わせて学習した条件が指示のみより15〜35ポイント改善。言語形式だけを増やす効果とは別。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴を確認。コード・重みは実行していない。 実装 Apache-2.0: https://github.com/choiszt/context-for-vla/blob/main/LICENSE 。 arXiv要旨と著者の公式プロジェクトに掲載の実験・表を確認（arXiv HTML取得不可）。

### Policy-Conditioned Agentic Teaching: LLMs as Teachers that Improve VLA Performance at the Competence Frontier

- ID: `HYBRID-0223`
- Published: 2026-12-14
- Authors: Shengkai Sun; Baobin Zhang; Zonghao Guo; Wanting Li; Zhengtai Xie; Ziming Wang; Wanjin Feng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.21809) · [PDF](https://arxiv.org/pdf/2612.21809)
- Tags: PCAT, agentic-teaching, iterative-imitation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

生徒方策の失敗を教師エージェントが調べ、修正できた場面を初期状態から再実行して学習用デモにする。生徒が更新されるたびに収集を見直す。

**主な貢献**

現在の生徒の能力境界に合わせて収集するデモを変え、RoboTwinの3つのシミュレーション課題で2ラウンドを比較した。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### AtomHarness: Atomic-Level Harnessing for Efficient Robot-Use Agents

- ID: `HYBRID-0222`
- Published: 2026-12-14 · Updated: 2026-12-21
- Authors: Wenrui Bao; Anh Dao; Chetan Choudhary; Huanrui Yang; Di Wu; Yuzhang Shang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.22959) · [PDF](https://arxiv.org/pdf/2612.22959) · [Code](https://github.com/BWR-hhh/AtomHarness) · [Project](https://bwr-hhh.github.io/AtomHarness/)
- Tags: AtomHarness, atomic-action, failure-recovery
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

LLMで最初に作業全体を分割し、単一効果を確認できる短い動作ごとに解析的プリミティブか凍結VLAを選ぶ。実行中のLLM呼び出しは失敗からの回復に絞る。

**主な貢献**

動作ごとに検証可能な結果を置くことで、推論を各制御ステップから切り離す。LIBERO-PROとRoboTwin 2.0のシミュレーションで比較した。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 実装 Apache-2.0: https://github.com/BWR-hhh/AtomHarness/blob/main/LICENSE 。 基盤VLAの公開チェックポイントは本手法独自の重みとは区別。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 タイトルの Agentic Robots → Robot-Use Agents を反映。

### APXInf-RACE: An Efficient Robot-Use Agent System via Cloud-Edge Collaboration from Routing Policy Search to Execution

- ID: `HYBRID-0224`
- Published: 2026-12-13
- Authors: Jinhao Li; Xiaotian Qiu; Shan Huang; Jinchen Han; Chenxi He; Chao Yu; Shulin Zeng; Yu Wang; Guohao Dai
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.20788) · [PDF](https://arxiv.org/pdf/2612.20788) · [Code](https://github.com/RLinf/APXinf-robo)
- Tags: APXInf-RACE, cloud-edge, tool-interface, shared-serving
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

ロボット用エージェントで計画・定期呼出・ツールエラー回復を区別し、ローカルモデルとクラウド推論の振り分けを探索する。

**主な貢献**

探索ワーカーが常駐VLAをキューで共有し、ツールの繰り返し属性を実行側で補う。FrankaとJetson Thorで比較した二条件の全体遅延低下は18.3%と49.1%で、すべてのネットワーク条件を保証しない。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 実装 Apache-2.0: https://github.com/RLinf/APXinf-robo/blob/main/LICENSE 。 公式リポジトリにapxinf-rua/apxinf\_raceあり。依存する基盤モデルの公開と、この手法固有の重みは区別。

### PLAMI: Efficient Robot Agents for Long-Horizon Manipulation

- ID: `HYBRID-0219`
- Published: 2026-12-11
- Authors: Sara Pieri; Paul Pacaud; Josef Sivic; Shizhe Chen; Cordelia Schmid
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.19034) · [PDF](https://arxiv.org/pdf/2612.19034) · [Code](https://github.com/sarapieri/plami) · [Project](https://www.di.ens.fr/willow/research/plami/)
- Tags: PLAMI, execution-monitoring, failure-recovery
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

凍結VLAにサブタスクを任せ、エージェントが実行レポートと少数の観測画像から進捗を判断する。失敗時は再試行と直接操作による修正を使い分け、RoboCasa365、RoboVoLo、UR5で評価した。

**主な貢献**

特権的な成功フラグを使わず、構造化した実行証拠から高コストなエージェント介入を選択する。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 実装はCC BY-NC 4.0。 https://github.com/sarapieri/plami/blob/main/LICENSE

### LabFixer: A Policy-Agnostic Execution Framework for Reliable Embodied Manipulation in Biomedical Laboratories

- ID: `HYBRID-0218`
- Published: 2026-12-10
- Authors: Zhaohui Du; Huanbo Jin; Jiaming Gu; Quan Lu; Xiwen Cao; Qingwu Zeng; Dongzhan Zhou; Minting Pan; Qi Wang; Sixiang Liu; Zhaoan Jia; Hongmei Fei; Ruru Liu; Zhe Liu; Zhe Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16223) · [PDF](https://arxiv.org/pdf/2612.16223)
- Tags: execution-monitor, rgb-d-localization, local-correction, completion-verifier
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

既存の操作方策にRGB-Dの対象位置推定と実行監視を重ね、ずれを検出した場合だけ補正してから元の方策へ制御を戻す。

**主な貢献**

監視器、補正器、完了検証器を分離し、操作の節目で基盤方策の再学習なしに補正と復帰を挟める枠組み。

**確認記録**

- Checked: 2026-12-13 · Review: verified
- arXiv v1書誌・初稿日を確認。arXiv要旨と部分表示のHTML図1を確認。要旨の平均改善はPipetteとLabUtopiaのシミュレーション（計17タスク、5方策）で、図が言及する実機の改善値ではない。実装・重み未確認。

### Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning

- ID: `HYBRID-0215`
- Published: 2026-12-10
- Authors: Zirui Li; Zhiqi Mao; Dongming Wu; Qihang Huang; Yangang Ren; Boyu Ma; Ziwei Liu; Chen Lv
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16706) · [PDF](https://arxiv.org/pdf/2612.16706) · [Code](https://github.com/lzrbit/ALTER)
- Tags: ALTER, continual-learning, weight-space-programming, LoRA
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

LoRAでVLAに新しい作業を学習した後、LLMエージェントが重み更新の適用条件を編集し、古い作業での忘却を抑える。

**主な貢献**

新しいスキル学習と旧スキル保持を分離し、追加勾配学習なしの短い編集プログラムを、限られた練習ロールアウトから作る。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§III–IV確認。π0.5とLIBERO-PRO上の物体入替タスクで評価。実機や任意の新旧タスクへの一般化は未検証。実験用コードとHugging FaceのLoRA・編集済みアダプタのsafetensorsを確認: https://huggingface.co/datasets/lzrbit/ALTER/tree/main/adapters 。基盤モデルとは別。 実装MIT: https://github.com/lzrbit/ALTER/blob/main/LICENSE 。

### SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery

- ID: `HYBRID-0214`
- Published: 2026-12-10
- Authors: Boxiang Wang; Huizhi Chen; Zhiquan Wang; Zhaolin Yuan; Chao Yao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16278) · [PDF](https://arxiv.org/pdf/2612.16278)
- Tags: SAVER, factor-diagnosis, execution-monitoring, local-recovery
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

成功軌跡から状態の整合性と物理因子ごとの通常範囲を学び、実行中の異常を検出して局所的に復旧する。

**主な貢献**

擬似不整合を使う結合スコアで検出し、因子別の偏差から成功例の復旧先を選ぶ。方策全体を再学習しない。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–4確認。LIBERO-10でAUROC 92.70%の報告。因子推定の評価は実機の故障原因の完全同定とは異なる。

### Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners

- ID: `HYBRID-0209`
- Published: 2026-12-09
- Authors: Zirui Li; Zhiqi Mao; Kuiyu Chen; Zhi Hou; Yangang Ren; Dongming Wu; Qihang Huang; Ziwei Liu; Chen Lv
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.14682) · [PDF](https://arxiv.org/pdf/2612.14682)
- Tags: continual-learning, coding-agent, counterfactual-probes, skill-retention
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

操作工程の分解、反事実プローブ、対応付き検証をコーディングエージェントへ渡し、VLA追加学習の忘却を診断する。

**主な貢献**

LIBERO-Spatialの4課題で損失低下と実行成功の乖離を調べ、診断から経験再生ルールを組み立てた。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTMLを確認。シミュレーションの継続学習であり実機の自動改善を検証したものではない。

### PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies

- ID: `HYBRID-0206`
- Published: 2026-12-08
- Authors: Li, Dongting; Ye, Zipeng; Xie, Yuchen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.12919) · [PDF](https://arxiv.org/pdf/2612.12919)
- Tags: inference-time-guidance, frozen-policy, waypoint, trace, resampling
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

エージェントが対象物・工程・行動区間を指定し、方策アダプタが凍結VLAのサンプリングに空間コストや経由点制約を加える。

**主な貢献**

上位判断から環境コマンドまで追跡可能にする。比較はレビュアーと試行条件で分ける。RoboCasa365の選抜16失敗状態のうち10回復は事後最良の診断で、オンライン選択結果ではない。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実装・専用チェックポイントの公開は未確認。

### CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation

- ID: `HYBRID-0204`
- Published: 2026-12-08
- Authors: Hu, Hangtian; Wang, Zhekai; Wang, Hongcheng; Shen, Yan; Zheng, Shutian; Xu, Jiafeng; Li, Xiaoqi; Han, Nuowei; Jie, Shui; Wu, Ruihai; Dong, Hao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.13474) · [PDF](https://arxiv.org/pdf/2612.13474)
- Tags: dagger, recovery, agentic-teacher, handoff, continual-learning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

失敗したVLAをシミュレータ内のエージェント教師が局所的に修復し、復帰後に制御を戻す。教師は成功と失敗の対比からスキルを更新し、生徒は回復軌跡から学ぶ。

**主な貢献**

同じスナップショットからの分岐と巻き戻しで教師の修復を選び、介入範囲を限定して既存能力を保つ。実機引き出し・ボウルはデジタルツインで訓練し評価。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実装・専用チェックポイントの公開は未確認。

### Sisyphus Never Stops: Task-Agnostic Object Reset Toward Unattended Real-Robot Manipulation

- ID: `HYBRID-0213`
- Published: 2026-12-07
- Authors: Jiahui Zhao; Yueyao Si; Yeying Jin; Mengxuan Tian; Haoran Chen; Jingxiang Guo; Ziyi Ye; Haoyu Zhao; Shuicheng Yan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.10240) · [PDF](https://arxiv.org/pdf/2612.10240) · [Project](https://zhaooo1166.github.io/Sisyphus/)
- Tags: Sisyphus, real-robot-reset, placement-verification
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚言語モデルで戻す物体と目標位置を選び、色や形の属性を指定してOutis-VLAで実機の作業台を復元する。

**主な貢献**

誤把持・配置・後続動作による再ずれを別々に検証する。表8の完全版は無介助13/15回、配置検証なしは7/15回。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–4・付録H確認。2時間の25試行では試行間の初期配置を人が作り直した。別の同一方策比較では無介入化と試行処理量は別の結果。動画は公開、実装・重み未確認。

### NeuRobot: Self-Discovery-Driven Policy Evolution for Robot Manipulation with a Fully Autonomous Practice Loop

- ID: `HYBRID-0201`
- Published: 2026-12-07
- Authors: Xu, Huaiyuan; Chen, Junliang; Jing, Yixiong; Lu, Hao; Lin, Sixu; Sun, Xuebin; Wang, Yi; Sheil, Brian; Wang, Guangming; Chau, Lap-Pui
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.10197) · [PDF](https://arxiv.org/pdf/2612.10197) · [Project](https://metarobo.github.io/NeuRobot/)
- Tags: task-discovery, visual-verification, autonomous-practice, policy-refinement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

目標とシーンからVLMが練習課題を提案し、実行軌道を同じVLMで判定して方策更新に用いる。

**主な貢献**

課題設計から自己評価・再学習までをループ化。ManiSkill・RoboTwinの複数方策と、実機のπ0.5の8タスクを評価。検証器の誤判定と方策改善は区別が必要。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公式GitHub README（https://github.com/MetaRobo/NeuRobot）が実装未公開と明記。外枠のLICENSEを未公開の実装に適用しない。 実行可能な学習済み重みは未確認。

### Code as DAgger: Teaching Robot Policies to Recover through Agentic Coding

- ID: `HYBRID-0198`
- Published: 2026-12-07
- Authors: Zhou, Shunkai; Yuan, Puzhen; Guo, Yanjiang; Cao, Yingdian; Chen, Jianyu; Zha, Hongbin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.10332) · [PDF](https://arxiv.org/pdf/2612.10332) · [Project](https://shunkaizhou.github.io/code-as-dagger/)
- Tags: DAgger, recovery-data, coding-agent, policy-training
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

エージェントが少数の実行映像とタスク構造から、失敗を起こす摂動と回復行動を一つの再利用可能なプログラムにまとめる。

**主な貢献**

ロールアウトごとのエージェント呼出しなしで回復データを収集し、π0.5を改善。RoboDojo 6タスクのClean・Random条件で比較し、実機への転用は本文で未検証。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実行可能な学習済み重みは未確認。

### Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?

- ID: `HYBRID-0197`
- Published: 2026-12-07
- Authors: Koterov, Denis; Singh, Anukriti; Torshizi, Kasra; Tokekar, Pratap
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.10458) · [PDF](https://arxiv.org/pdf/2612.10458)
- Tags: weight-space-editing, SmolVLA, calibration, preliminary
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

LLMエージェントが学習済みSmolVLAの重みを勾配なしに編集し、差分と閉ループの挙動から補正効果を検査する予備研究。

**主な貢献**

SO-101の把持シミュレーションでは校正などのずれを補い、保持データで15/60→49/60。作業範囲外や取っ手把持への一般化には失敗し、実機結果も探索的。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実行可能な学習済み重みは未確認。

### LoopVLN: A Dual-Brain Harness Coupling Reasoning and VLA Execution Loops for Agentic Vision-and-Language Navigation

- ID: `HYBRID-0203`
- Published: 2026-12-05
- Authors: Yang, Ning; He, Ziheng; Yang, Jianhua; Yang, Jiabing; Ma, Qisen; Wang, Bing; Liu, Jing; Liu, Nianfeng; Huang, Yan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.08956) · [PDF](https://arxiv.org/pdf/2612.08956) · [Project](https://yangning-k.github.io/LoopVLN/)
- Tags: navigation, dual-loop, short-action-chunks, route-memory
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

長期の経路判断を大モデル、近距離の視覚閉ループ制御を小型VLAに分離する。下位ループから完了・中断・予算超過を返して経路を見直す。

**主な貢献**

上位が各微小動作を判断しないナビゲーション構成。OpenNav等とUnitree G1で評価し、実機でも下位推論はWi-Fi経由のGPUサーバーで実行。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公式プロジェクトのコードリンクが読み出せず、実装・重みの公開状態は未確認。 実行可能な学習済み重みは未確認。

### SEER: State-Estimated Event-Triggered Replanning for Frozen Robot Foundation Models

- ID: `HYBRID-0202`
- Published: 2026-12-05
- Authors: Zhu, Jiaqian; Zhang, Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.09158) · [PDF](https://arxiv.org/pdf/2612.09158)
- Tags: event-triggered-replanning, state-estimation, execution-monitor, predicate-memory
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

物体状態の推定を使い、目標条件の変化や予測からの逸脱が起きたときだけ凍結済みの高位プランナーを呼び直す。

**主な貢献**

定期的な再計画からイベント駆動に切り替え、進捗の記憶と実行時フィルタを共通の状態推定に接続。下位VLAの再学習を要しない。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実行可能な学習済み重みは未確認。

### DrillMem: Progressive Retrieval over Hierarchical Memory for Long-Horizon Robotic Manipulation

- ID: `HYBRID-0194`
- Published: 2026-12-04
- Authors: Zhang, Haoyue; Feng, Xuanzhi; Wang, Hanyong; Jiao, Ruolan; Gao, Weiheng; Liu, Yongjiang; Pang, Xiaoyi; Guo, Jingcai; Zhang, Jie; Guo, Song
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06747) · [PDF](https://arxiv.org/pdf/2612.06747)
- Tags: DrillMem, hierarchical-memory, progressive-retrieval, RoboMemArena
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

作業記憶に残る疑問に応じて、過去イベントの要約、キーフレーム付き記録、動画を段階的に探す。得た証拠を上位計画へ渡し、固定VLAで実行する。

**主な貢献**

履歴の詳細検索を軽量な検索器と分担し、高価な計画モデルへは必要な情報だけを一度提示する。RoboMemArenaで複数シードの成功率と計画遅延を比較した。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。論文中の別研究の方策リンクを、本研究の学習済み検索器・方策の公開とはみなさない。公開実装・専用重み・実装ライセンスは未確認。

### Genie Master-Harness: An Embodied Continual Harness for Persistent Multi-Robot Work

- ID: `HYBRID-0193`
- Published: 2026-12-04
- Authors: Song, JianHeng; Pan, Mingjie; Zhou, Yue; Wang, Sukai; Ju, Runkun; Cai, Xiaowei; Wu, Shijie; Li, Shaowei; Zhang, Long; Peng, Youlun; Wang, Wangzheng; JiangHan; Wei, Yifei; Lu, Xiaoya; Chen, Sen; Chen, Zonghua; He, Xindong; Yao, Maoqing; Ren, Guanghui
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06958) · [PDF](https://arxiv.org/pdf/2612.06958)
- Tags: Genie-Master-Harness, multi-robot, embodied-execution-protocol, task-continuity, RoboDojo
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

上位エージェント、複数のロボット技能、実行フィードバックをつなぎ、作業の再開や過去の知見の再利用を支援する。実機タスクとLIBERO-Pro・RoboDojoで評価した。

**主な貢献**

双方向の実行インターフェースを方策用の実演アノテーションと共同設計し、言語に加え画像上の指示や物体参照を下位方策へ渡す。RoboDojoでは再実行で改訂案も検証する。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。公開実装・専用重み・実装ライセンスは未確認。

### Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

- ID: `HYBRID-0208`
- Published: 2026-12-03 · Updated: 2026-12-07
- Authors: Xinyue Zhu; Shuangyu Xie; Kaiyuan Chen; Uksang Yoo; Yuke Zhu; Linxi Fan; Spencer Huang; Ken Goldberg
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06252) · [PDF](https://arxiv.org/pdf/2612.06252) · [Code](https://github.com/XinyueZhuXY/agentic-data-curation) · [Project](https://xinyuezhu.com/agentic-data-curation/)
- Tags: data-curation, coding-agent, imitation-learning, phase-diagnosis
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

コーディングエージェントがシミュレータの教師プログラム、収集データ、学習設定を反復修正し、失敗を工程単位で調べる。

**主な貢献**

比較可能な9単一タスクでは平均39.72%から98.39%。11タスク平均98.0%は別の分母で、実機は最終方策の評価。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v2の表2・4・8と付録D。単一タスク計173学習ジョブ。MIT実装と公開チェックポイント一覧を確認：https://huggingface.co/xinyue-zhu/agentic-data-curation

### Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies

- ID: `HYBRID-0192`
- Published: 2026-12-03
- Authors: Jianheng Hu; Yunpeng Zhang; Dongfang Xu; Dalong Du; Shuai Shen; Yang Li
- Venue: AAAI 2027
- Links: [Paper](https://arxiv.org/abs/2612.05317) · [PDF](https://arxiv.org/pdf/2612.05317) · [Code](https://github.com/dreamkeeperhu/Pass-Critic)
- Tags: Pass-Critic, phase-verification, candidate-selection, dual-memory
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

凍結VLAが提案した行動チャンクを進展・時期尚早・冗長・実行不能に分類し、判定に応じて採用または回復を選ぶ。

**主な貢献**

段階ごとの受入判定に加え、直近判断とエピソード横断の検証済み経験を分けて蓄積・再利用する。受入校正の保証は論文の仮定とメモリなしの条件に限定。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。HTML校正節および公式MIT実装を確認。既存π0.5ベース重みと学習済みクリティックの公開は別。 コードライセンスMIT: https://github.com/dreamkeeperhu/Pass-Critic/blob/main/LICENSE。

### PAT: A Local Physical Agent That Teaches Its Own VLA

- ID: `HYBRID-0190`
- Published: 2026-12-03
- Authors: Juyi Lin; Siyuan Ma; Yu Qi; Jingwu Luo; Xiaomeng Yang; Chence Yang; Sen Fang; Geng Yuan; Yanzhi Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.04896) · [PDF](https://arxiv.org/pdf/2612.04896) · [Project](https://lukelin-web.github.io/pat-website/)
- Tags: PAT, local-vlm, executor-self-bootstrapping, distillation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚言語オーケストレータのサブゴールを実行するVLAを、階層システムが収集した成功例で学習させる。

**主な貢献**

実行器の自己更新とオーケストレータの蒸留を分け、クラウドAPIなしで動く階層方策を三つのシミュレータの八ベンチマークで評価。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。 公開実装・重み・実装ライセンスは未確認。

### CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning

- ID: `HYBRID-0188`
- Published: 2026-12-03
- Authors: Wei Wang; Lei Jia; Yang Luo; Jingyu Sun; Wentao Bu; EreJin; Guang Dai; Jingdong Wang; Mengmeng Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05148) · [PDF](https://arxiv.org/pdf/2612.05148)
- Tags: CARE-VLA, step-level-retrieval, execution-memory, frozen-policy
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結したVLAを使う外部プランナーに、プリミティブの実行前後の観測、文脈、結果を記録した経験を検索して渡す。

**主な貢献**

意思決定境界で文脈適合を絞り、言語と画像の順位と出典エピソードの多様性を使って局所的なMemory Cardを組む。LIBERO-ProとRoboTwin C2Rで評価。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。 公開実装・重み・実装ライセンスは未確認。

### Agentic Hill Climbing: Test-Time Policy Optimization for Robot Learning

- ID: `HYBRID-0187`
- Published: 2026-12-03
- Authors: Wenxuan Yuan; Haoyu Wang; Yiming Yang; Xiaohang Tang; Zhuo Sun; Xiaoyuan Cheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05579) · [PDF](https://arxiv.org/pdf/2612.05579)
- Tags: agentic-search, policy-improvement, test-time-optimization, failure-recovery
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

失敗したロールアウトをもとにエージェントが局所的なシミュレータを構成し、修正チャンクを探索する。修正後の挙動を評価し、改善事例を方策へ学習させる。

**主な貢献**

探索時の推論計算と配備時の方策実行を分離。実機では局所シミュレーションで選んだ編集をロボットで実行し、人が結果を判定。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。HTML本文の実機評価を確認。 公開実装・重み・実装ライセンスは未確認。

### Where Should VLA Policies Take Over? Learning Capability Regions for Handoff State Selection

- ID: `HYBRID-0183`
- Published: 2026-12-02
- Authors: Han, Xu; Liu, Ziyi; Liu, Xin; Li, Tao; Tan, Qichen; Li, Zhijun
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.03777) · [PDF](https://arxiv.org/pdf/2612.03777) · [Project](https://mr-hanxu.github.io/VLA-Handoff/)
- Tags: handoff, capability-region, motion-planning, LIBERO
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

モーションコントローラから凍結VLAへ制御を渡す直前に、下流方策が把持しやすい姿勢を選ぶ。到達を検証した後の把持結果で学習し、LIBERO-Objectの入れ替え場面で評価した。

**主な貢献**

到達可能性と下流方策の成功しやすさを分け、後者を候補姿勢の分類・順位付けとして学習する。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。本文とプロジェクトを確認。本文のコードリンクは公開実装を確認できず、unknown。

### LATCH-VLA: Binding Historical Events to Closed-Loop Robot Actions

- ID: `HYBRID-0180`
- Published: 2026-12-01
- Authors: An, Yi; Zhang, Ziling; Weng, Pengfei; Sun, Yujia; Gao, Qing; Ju, Zhaojie
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.01416) · [PDF](https://arxiv.org/pdf/2612.01416) · [Code](https://github.com/chelseaalex/LATCH-VLA)
- Tags: video-memory, object-ledger, event-grounding
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

過去の映像からイベントを特定し、その対象を現在の場面で追跡して操作する。実行結果で物体ごとの履歴を更新し、RoboMMEで検証した。

**主な貢献**

過去の出来事の認識と、今まさにどの物体を触るかの制御を、対象物に結びついたゴールトークンで接続する。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公開リポジトリのsrcとLICENSEを確認。READMEは配布に専用重みを含まないと明記し、取得スクリプトの他モデル用重みと区別。

### RoboVerify: A Self-Verification Framework for Agentic Robotics

- ID: `HYBRID-0178`
- Published: 2026-11-30
- Authors: Yize Liu; Jacky Kwok; Yining Hong; Luis Pabon; Jadelynn Dao; Zhi Cao; Chongkai Gao; Yejin Choi; Azalia Mirhoseini; Leonidas Guibas; Marco Pavone
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.40769) · [PDF](https://arxiv.org/pdf/2611.40769) · [Project](https://roboverify.github.io/)
- Tags: failure-recovery, self-verification, geometric-evidence, takeover-520
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLAが失敗した区間で複数の復旧行動を生成し、同じモデルで比較して選ぶ。シミュレーションのπ0.5失敗520件と実機の全タスクで評価。

**主な貢献**

候補の文章説明ではなく、コードで計算した幾何学的な証拠をまとめて検証に使う。追加学習は不要。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML手法と公式サイト確認。サイトのGitHubボタンはcoming soon。本文中のORAは基盤実装。

### Harness²: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation

- ID: `HYBRID-0174`
- Published: 2026-11-30
- Authors: Zekai Li; Jiayi Yu; Jinlu Zhang; Leyao Wei; Xinze Liu; Zekun Qi; Yuxuan Wan; Luyang Niu; Sikai Liang; Ruixi Yu; Xuchuan Chen; Zhuo Cao; Dairu Liu; Yintianrun Zhang; YingSheng Zhang; He Wang; Yizhou Wang; Li Yi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.41846) · [PDF](https://arxiv.org/pdf/2611.41846) · [Project](https://galaxygeneralrobotics.github.io/Harness-2/)
- Tags: robot-harness, reinforcement-learning, skill-distillation, precision-insertion
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

外側のコーディングエージェントが精密作業を分解し、必要な段階の視覚位置推定器と動作スキルをシミュレーションで学習する。内側のVLMは実行時にそれらを呼ぶ。

**主な貢献**

計測可能な段階成功条件で道具の割当と改良を判断し、特権状態のRL教師から画像・自己状態入力のπ0.5へ蒸留する。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML §3–4と公式サイトを確認。実機の比較は2種類の挿入課題。公開実装・重み未確認。

### COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields

- ID: `HYBRID-0172`
- Published: 2026-11-27
- Authors: Xiaoshen Han; Jiahang Cao; Xinghang Li; Tao Kong; Hang Lai; Weinan Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.37941) · [PDF](https://arxiv.org/pdf/2611.37941) · [Project](https://compass-field.github.io/)
- Tags: COMPASS, compiled-task-fields, action-steering, bimanual
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLMが実行前に指示と場面を解釈し、実行中は固定方策が提案した行動チャンクをタスク場で評価する。4つの実機双腕タスクで比較した。

**主な貢献**

進捗を保持するポテンシャル場に高レベル判断をコンパイルし、チャンクを選別・補正しつつ、目標近傍では方策に制御を戻す。制御ループ内でVLMに再問い合わせしない。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 公式ページがリンクするCOMPASS実装は確認時に404。別リンクの汎用デプロイ基盤は本手法の実装と区別。

### Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation

- ID: `HYBRID-0173`
- Published: 2026-11-26
- Authors: Yuchen Sun; Haoyu Wang; Hang Zhang; Qihang Yan; Qi Jia; Guangtao Zhai
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.35981) · [PDF](https://arxiv.org/pdf/2611.35981) · [Code](https://github.com/embodied-manipulation/stage-robotics)
- Tags: STAGE, code-as-policy, executor-handoff, context-retention
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

VLMが進捗に応じて操作段階と完了条件を管理し、同じ段階内でVLAとコード実行を切り替える。RoboCasa365とLIBERO-PROのシミュレーションで評価した。

**主な貢献**

実行器の交代と目標段階の変更を分離し、段階内だけVLAの実行文脈を保持して、段階変更時は新しい観測で初期化する。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 著者リポジトリのstage実装と公開ロールアウト案内を確認。既存VLAチェックポイントや軌跡データは本手法の新規重みとは区別。

### Keep or Roll Back? Out-of-Loop Judges for Self-Improving VLA and End-to-End Embodied Policies

- ID: `HYBRID-0167`
- Published: 2026-11-25
- Authors: Zilin Huang; Zhengyang Wan; Kangan Qian; Zihao Sheng; Sikai Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33794) · [PDF](https://arxiv.org/pdf/2611.33794) · [Code](https://github.com/zilin-huang/SealedLoop) · [Project](https://zilin-huang.github.io/SealedLoop/)
- Tags: SealedLoop, independent-evaluation, sequential-testing, rollback, self-improvement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

自己改善ループから隔離した評価器で現行と候補方策の結果を対にして測り、逐次検定で改善が裏付けられた候補だけを採用する。操作と自動運転のケースを扱う。

**主な貢献**

ループ内評価器の判定誤差と、未見データへの移行で消える改善を分離。運転の既知比較集合では改善12件中11件を採用し、悪化59件は採用なし。

**確認記録**

- Checked: 2026-11-28 · Review: verified
- arXiv v1 §§3–5。判定コード・再集計スクリプトと https://huggingface.co/datasets/zilinhuang/SealedLoop の評価記録を別確認。改善ループ一式は公開予定、実装ライセンスと学習済み重みは未確認。

### RoboEvo²: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution

- ID: `HYBRID-0164`
- Published: 2026-11-25
- Authors: Liu, Chenzhi; Lin, Jiehong; Huang, Wei; Huang, Xuzhao; Li, Haoyuan; Zhang, Yang; Huang, Junchao; Cai, Chenyeyang; Wang, Bo; Kosuge, Kazuhiro; Wang, Zhongrui; Qi, Xiaojuan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34675) · [PDF](https://arxiv.org/pdf/2611.34675) · [Code](https://github.com/kaiknower/RoboEvo2) · [Project](https://kaiknower.github.io/RoboEvo2/)
- Tags: RoboEvo2, policy-harness, self-improvement, counterfactual-distillation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / available / unknown

**概要（日本語）**

方策の失敗からエージェントが補完スキルを探索し、検証済みの実行軌跡を使って方策側も改善する。

**主な貢献**

同じ初期状態からの成功した修正と失敗を対にする選好蒸留を、ハーネスと方策の相互更新に組み込む。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 手法・評価。GitHubで実装のソースを確認、コードライセンス未確認。 https://huggingface.co/Liukaikai/RoboEvo2 にゲート付き重みファイルの掲載を確認。全評価用ランタイムは未確認。

### Atomic Policy: Composing Atomic Manipulation Skills with Agentic Reasoning

- ID: `HYBRID-0171`
- Published: 2026-11-24
- Authors: Kaidi Zhang; Pengyuan Guo; Zhengtong Xu; Caiyi Zhang; Huayi Gou; Guanlin Huang; Aaron Lim; Anas Rafei; Yu She
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.32813) · [PDF](https://arxiv.org/pdf/2611.32813) · [Project](https://aaronzkd.github.io/atomic-policy/)
- Tags: PDDL, skill-composition, point-steering, replanning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLMで場面と目標を記号化し、PDDLの計画に従って学習済みの操作スキルを組み合わせる。

**主な貢献**

言語・視覚ポイントでスキルを誘導する共通のフェーズ単位インターフェースと、実行結果の確認から再計画へ戻る手順を設計した。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §3 を確認。著者プロジェクトを確認。方策・ハーネスの実装と学習済み重みは未確認。

### Next-Manip: On-Demand Agent-Policy Collaboration for Robotic Manipulation

- ID: `HYBRID-0169`
- Published: 2026-11-24
- Authors: Jiayi Liu; Ke Ye; Jiaming Zhou; Yufei Huang; Haotian Liang; Kun-Yu Lin; Junwei Liang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.32533) · [PDF](https://arxiv.org/pdf/2611.32533)
- Tags: executor-routing, recovery, long-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

高精度な低レベル操作を担う方策と、推論や復旧を担うマルチモーダルエージェントを実行中に切り替える。

**主な貢献**

エージェントを毎回呼び出さずに、現在の実行状況を軽量分類器で判定するAgent Invocation Controllerを導入した。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §3.2–3.3 を確認。公開実装、重み、実装ライセンスは未確認。

### Body and Soul: Decoupling Robotic Brain and Policy with RoboHarness-Zero

- ID: `HYBRID-0162`
- Published: 2026-11-23
- Authors: Yihao Shen; Yuxuan Chen; Xuantong Liu; Jun Gao; Weijian Luo; Tianyang Hu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.30550) · [PDF](https://arxiv.org/pdf/2611.30550) · [Code](https://github.com/polyadic-research/roboharness0)
- Tags: RoboHarness-Zero, VLM-harness, frozen-VLA, fallback, RoboCasa365
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

VLMが目標選択と進捗確認を担い、凍結VLAが連続運動を実行する。停滞時だけ指示の言い換えや短い復旧コードを用いる。

**主な貢献**

ハーネスの監督ルールを共通化し、方策別には薄い接続とスキル設定を用いる。RoboCasa365の200シーンで論文のVLM併用構成は57.5→70.5%、元の115成功中104を保持。

**確認記録**

- Checked: 2026-11-25 · Review: verified
- arXiv書誌・HTMLと著者のハーネス実装を確認。実装Apache-2.0: https://github.com/polyadic-research/roboharness0/blob/main/LICENSE 。依存VLA・VLMの利用条件とは別、当該ハーネス固有の重み未確認。

### PGX: Physically Grounded Execution for Long-Horizon Humanoid Loco-Manipulation

- ID: `HYBRID-0157`
- Published: 2026-11-19
- Authors: Kai Lu; Chenyang Ma; Ioannis Havoutis
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.26596) · [PDF](https://arxiv.org/pdf/2611.26596) · [Project](https://kl-research.github.io/pgx/)
- Tags: PGX, physical-predicates, state-machine, loco-manipulation, humanoid, recovery
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

物理的な述語を判定する状態機械、操作区間で働くVLA、世界座標で姿勢や接触目標を固定する制御を組み合わせ、移動を伴う長期ヒューマノイド操作を分担する。

**主な貢献**

同じ述語の定義で実演の区間分割、オンラインの段階遷移・復旧、段階別の評価を接続。Unitree G1のシミュレーション3タスクと実機1タスクで評価。

**確認記録**

- Checked: 2026-11-23 · Review: verified
- arXiv v1と著者リンクのプロジェクトを確認。公式実装、重み、実装ライセンスは未確認。

### A²-VLA: Adapting Vision-Language-Action Policies to New Tools through Agentic Affordance Discovery

- ID: `HYBRID-0154`
- Published: 2026-11-19 · Updated: 2026-11-19
- Authors: Chenyuan Zhou; Chaoyi Huang; Zibo Wang; Zhiyuan Li; Yong-Lu Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.25656) · [PDF](https://arxiv.org/pdf/2611.25656)
- Tags: affordance, tool-use, skill-library, simulation-validation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

未見の道具に適応するため、エージェントが再構成したシミュレーションで機能部位の抽出スキルを試し、検証できたものを再利用する。

**主な貢献**

検証した機能部位の幾何特徴をπ0.5の学習と推論に与える。軌道転用が可能な未見ツール実機3タスクの平均成功率は35.3%、標準π0.5は4.7%、エージェント単独は25.0%。

**確認記録**

- Checked: 2026-11-20 · Review: verified
- arXiv v1書誌・本文手法とTable 3を確認。実機評価は少数のタスクに限る。公式実装・重み・実装ライセンス未確認。

### RePlan-VLA: Progress-Aware Replanning for Long-Horizon Vision-Language-Action Models

- ID: `HYBRID-0153`
- Published: 2026-11-18
- Authors: Apoorva Vashisth; Manav Kulshrestha; Damon Conover; Zachary Kingston; Aniket Bera
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.23843)
- Tags: progress-monitor, replanning, execution-feedback, frozen-VLA, long-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

長い指示を短い操作に分割するVLMと、操作の進み具合を時系列画像から判断するVLMを、重みを固定したVLAに接続する。停滞や逸脱が起きた場合は、それまでの完了履歴を残して残りの計画を修正する。

**主な貢献**

時間経過ではなく個々の操作プリミティブの実行結果を判定し、失敗の言語診断から再計画する。低層VLAは再学習しないが、進捗推定器は教師あり学習する。

**確認記録**

- Checked: 2026-11-19 · Review: verified
- arXiv v1初稿2026-11-18。論文HTMLの方式と回復分析を選択確認。RoboCasa365・CALVINの比較とFranka Research 3の実機評価を報告。公式公開実装・重み・実装ライセンスはunknown。

### InteractVLA: Turning VLAs into Interactive Tools for Agentic Robotic Manipulation

- ID: `HYBRID-0156`
- Published: 2026-11-17
- Authors: Chen Zhao; Zipeng Ye; Shifeng Bao; Yihan Lin; Haitao Shen; Yining Luo; Yuchen Xie; Jing Zhang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.22584) · [PDF](https://arxiv.org/pdf/2611.22584) · [Code](https://github.com/LingwuPro/InteractVLA) · [Project](https://lingwupro.github.io/InteractVLA/)
- Tags: agentic-tool-use, frozen-vla, goal-pose, soft-time-alignment, recursive-self-improvement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

エージェントが指定した手先の位置・姿勢・把持状態を凍結VLAの行動候補に反映し、観測や生成動作のフィードバックから次の呼び出しを決める。

**主な貢献**

行動列の終端に固定せず、目標姿勢に達する時点をソフトに選びながら候補を誘導する。LIBERO-Plusでは同一VLA・目標姿勢・再帰的改善予算で、固定終端96.8%に対して99.4%と報告。

**確認記録**

- Checked: 2026-11-22 · Review: verified
- v1のみ。https://arxiv.org/html/2611.22584v1 §3・表7を確認。数値はシミュレーションで改善手順込み、基盤VLA単体ではない。著者実装は操作インターフェースと設定を提供し、互換の事前学習済み重みは利用者が用意する。配布固有重みとリポジトリ全体の実装ライセンスは未確認。

### FastHarness: Experience-Driven Review Scheduling for Vision-Language-Action Policies

- ID: `HYBRID-0151`
- Published: 2026-10-22
- Authors: Tao Lin; Yuxin Du; Haoxiao Wang; Zile Zhong; Bo Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.31427) · [PDF](https://arxiv.org/pdf/2610.31427) · [Code](https://github.com/FastHarness/fast-harness) · [Project](https://fastharness.github.io/)
- Tags: execution-harness, adaptive-supervision, memory, failure-recovery, frozen-policy
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

固定したπ0.5方策の行動チャンクに対するLLM監督を、段階別の実行経験と確認済み結果に基づいて間引く実行ハーネス。既知の段階では新しい観測から方策を実行し、失敗時は監督を集中させ、局所修正や検証済みサブゴールを利用して復旧する。

**主な貢献**

RoboDojoの4シミュレーション課題で、初回評価エピソードと最終5回平均の比較によるレビュー用トークン57.2%減、平均所要時間85.5分から52.0分を報告。課題平均成功率97.19%と外部報告のGPT-as-Policy 80%を比較するが、試行数・条件を揃えた同時再評価ではない。追加学習不要だが失敗検出の見逃しも観察される。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- arXiv v1=2026-10-22。https://arxiv.org/html/2610.31427v1 の方法・評価・Appendix B/D/Fを選択確認。公開実装のscheduler.pyとLICENSE全文冒頭のMIT grantを確認: https://github.com/FastHarness/fast-harness/blob/main/LICENSE 。MITの対象はハーネス実装で、RoboDojo/外部方策/レビューAPIは別。READMEは方策サーバと重みを利用者が別途用意すると明記し、独自学習重みの公開は確認していないためweights\_status=unknown。公式プロジェクト200応答。PDF hrefのみ確認、PDF未取得。 97.19%は4課題ごとの16/20/20/9 episodeから求めた非加重課題平均で、記憶を継承するため独立同分布のpooled試行率とはしない。

### SimPT: An Automated Simulation Framework for Intervention-Based VLA Post-Training

- ID: `HYBRID-0150`
- Published: 2026-10-21
- Authors: Caicheng Wang; Zipeng Ye; Zhexuan Zhou; Zilong Huang; Xi Zhang; Yuchen Xie
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.29161) · [PDF](https://arxiv.org/pdf/2610.29161)
- Tags: SimPT, agent-compiled-progress-graph, privileged-simulator-state, snapshot-recovery, CuRobo, intervention-post-training, RECAP-CF-LPF
- Model size: π0.5 policy backbone; total unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

Agentが事前構築・検証したProgress Graphでtask進捗と安定snapshotを追跡し、失敗後にCuRobo expertが先のstageから順に復旧してVLAの修正データを集める。収集・post-training・独立評価をsimulation内で統合する。

**主な貢献**

RoboTwin 7課題で固定間隔snapshotより復旧試行数を75.0%削減。RECAPへcross-fittingとvalue低域通過filterを加え、held-out 1,400試行の成功率を76.50%→79.36%に改善。実機cable挿入も18/25→24/25だが、人間介入収集は残る。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- 2026-10-10〜23の選択増分調査。本文前に既存392件へcanonical arXiv・DOI aliasと正規化/近似題名をvalidate\_csv.py --candidateで照合し一致なし。arXiv absで全著者・v1初稿10-21 03:53:00 UTC・改訂なしを確認。読解範囲 https://arxiv.org/html/2610.29161v1 §III–Vと全実験表。graphはtask sourceと特権stateからGPT-5.6-Solが事前生成・校正後に固定し、収集時のAgent再queryはない。評価時はVLAのみでgraph・expert・特権stateを使わない。各task 200 held-out seedsはexpertが解けるものを採用。PGはFlowPROでは成績を下げ、全手法に有効ではない。実機2腕PiPERの1課題・25scenarioで、simulation自動介入の実機完全自動化を示さない。abs/HTMLと正式題名・著者の限定検索で専用公式code・weights・実装licenseは未確認のためunknown。absの実PDF hrefを抽出・絶対URL化し、本体は取得せず。実行・数値再現なし。

### Plan First, Act Later: Streaming Reasoning for Executable Memory in Robot Control

- ID: `HYBRID-0148`
- Published: 2026-10-21
- Authors: Qinghang Liu; Conglin Wang; Zongsheng Li; Boyong He; Han Gao; Pengcheng Wang; Tao Sun; Lige Liu; Chang Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.29329) · [PDF](https://arxiv.org/pdf/2610.29329) · [Project](https://qinghangliu.github.io/pal-webpage/)
- Tags: PAL, streaming-memory, semantic-event-memory, executable-subtask-list, self-labeling, hierarchical-VLM-VLA, RoboMME
- Model size: Qwen3-VL-4B-Instruct high-level VLM, 33.0M trainable LoRA parameters; pretrained MemER VLA; total unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

短期画像buffer、意味的event記憶、実行可能なsubtask listの三層で履歴を保持するPAL。VLMは証拠が見えた時点で未来のsubtaskを記録し、実行時にはlistから選んで既存VLAへ渡す。密な更新教師と参照検証付き自己ラベル生成の二段階で記憶更新を学ぶ。

**主な貢献**

RoboMMEで56.05±1.38%を報告し、既報FrameSamp-Modulの44.51%を上回る。Frankaの4記憶依存課題・各30評価で平均60.83%。先回りしたsubtaskの書込みを検証する一方、逐次listは条件分岐を表現できない。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- 2026-10-09〜22の選択増分調査。本文前にcanonical arXiv/DOI aliasと正規化・近似題名を既存376件へ照合し一致なし。全著者・v1初稿2026-10-21・改訂なしをarXiv absで確認。読解範囲: https://arxiv.org/html/2610.29329v1 §4、§5、§6、Appendix B・C.3・D.2–D.3を選読。PALは50episode/task×5policy seed、既報π0.5/MemER/FrameSamp比較値は3checkpoint×3seedで同一再実行ではない。実機は10episode/taskを3反復。Stage2のverifierは参照textとの完全一致と座標誤差閾値によるlabel選別であり、一般的な物理成功の自動証明ではない。公式projectは閲覧できるがCodeリンク https://github.com/QinghangLiu/PAL\_official/tree/main はHTTP 404、GitHub公開repo APIも404（2026-10-22）。論文の再現性statementとは区別し、公開実装・weights・実装licenseを確認できないためunknown、code\_urlは空欄。projectのICLR2027表記だけで採択とはしない。実行・数値再現なし。 PDF URLはabsの実リンクをHEADでHTTP 200/application/pdf確認（本文bytes未取得）。

### From VLM Planners to Robotic Agents: Self-Evolving Harnesses for History-Dependent Manipulation

- ID: `HYBRID-0147`
- Published: 2026-10-21
- Authors: Tingwen Du; Haoyu Guo; Hanxue Zhang; Xuanxu Wang; Junting Dong; Chao Gao; Mingfei Han; Tao Lu; Mulin Yu; Chunhua Shen; Xiaojun Chang; Zhihui Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.29560) · [PDF](https://arxiv.org/pdf/2610.29560)
- Tags: SERA, editable-harness, task-context, self-evolution, frozen-VLA, history-dependent-manipulation, RoboMME
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

固定VLA実行器の周囲に、進捗・実行結果・不確実性を更新するVLM Agentのharnessを置くSERA。開発時rolloutの失敗診断から計画指針、判定基準、復旧規則を改訂し、選んだharnessをheld-out評価前に固定する。

**主な貢献**

RoboMMEの16課題・計800episodeで、自己改訂前44.38%から自動選択後51.38%へ成功率を7.00ポイント改善と報告。モデル重み更新や無制限のオンラインcode修正ではなく、VLA命令interfaceを保つ外部harness改訂の検証である。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- 2026-10-09〜22の選択増分調査。本文前にcanonical arXiv/DOI aliasと正規化・近似題名を既存376件へ照合し一致なし。全著者・v1初稿2026-10-21・改訂なしをarXiv absで確認。読解範囲: https://arxiv.org/html/2610.29560v1 §§3–5、Appendix B.1–B.3を選読。high-level plannerはgpt-5.6-sol（reasoning high）、総規模は未確認。命令候補は既存executorの学習label catalogに由来し、既知taskやbenchmark仕様の初期priorを使う。offline診断は内部trace/専門家実演を含み得る。自動選択51.38%にはsearch予算終了時のdevelopment fallbackも含み、全改訂がfresh validationに合格した値ではない。main table比較先は既報leaderboard値、MemER局所再現は別表。VLM推論遅延と実行失敗からの復帰が課題で、主評価はsimulation。abs/HTMLと正式題名の限定検索で専用公式code・weights・実装licenseは確認できずunknown。論文licenseを実装へ転用しない。実行・数値再現なし。 PDF URLはabsの実リンクをHEADでHTTP 200/application/pdf確認（本文bytes未取得）。

### Let the Mind Conceive, Let the Hand Achieve: Following Multimodal Instructions for Long-Horizon Robotic Manipulation

- ID: `HYBRID-0140`
- Published: 2026-10-13
- Authors: Youpeng Wen; Gang Wang; Tianyu Huang; Weiwei Zhang; Zhijian Huang; Wei Chen; Xieyuanli Chen; Yunhui Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.18352) · [PDF](https://arxiv.org/pdf/2610.18352) · [Code](https://github.com/youpengwen/Orchestra) · [Project](https://youpengwen.github.io/Orchestra/)
- Tags: long-horizon, multimodal-instructions, visual-grounding, working-memory, progress-evaluator
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unavailable / unspecified

**概要（日本語）**

Orchestraはマルチモーダル指示を順序付きサブタスクに分解し、対象物の位置と進捗を追跡するエージェント基盤。共有文脈を用いるVLA動作方策と別学習の進捗評価器を組み合わせ、サブタスクを切り替える。

**主な貢献**

計画、空間的グラウンディング、作業記憶、動作生成、進捗判定を分離して連携。RMBench-Composeで平均連続成功サブタスク数7.35と著者報告し、4実機課題でも基盤pi0.5使用時からの改善を報告。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- arXiv v1・方法/実験: https://arxiv.org/abs/2610.18352 ; https://arxiv.org/html/2610.18352v1 。公式project: https://youpengwen.github.io/Orchestra/ 。公式repoにembodied\_agent・policy/modified\_pi05等の実装を確認: https://github.com/youpengwen/Orchestra 。repoルートにLICENSEなし、実装利用許諾はunspecified。projectのHugging FaceはComing soonで本研究の重み未公開。後日ライセンスと重みを再確認。

### EndoRSI: Physical-Evidence-Driven Recursive Improvement of Endoscopic Robot Policies

- ID: `HYBRID-0134`
- Published: 2026-10-09 · Updated: 2026-12-23
- Authors: Chi Kit Ng; Yidong Zhang; Tianchun Wu; Siu Hing Lui; Hanlin Zhao; Jinsong Lin; Huxin Gao; Hongliang Ren
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.13376)
- Tags: recursive-self-improvement, research-time-agent, physical-evidence, failure-supervision, endoscopy, human-authorisation, ex-vivo, real-robot
- Model size: Qwen3-VL-4B policy backbone + flow-matching head; Qwen3.7-Max research agent (parameter count unknown)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

EndoForge coding agentが実験結果を解析して内視鏡方策を改訂する、人の管理下の研究システム。物理試験で段階的skill合成の危険を検出し、Qwen3-VL-4Bの特徴とflow-matching action headを使う停止可能なVLAへ進み、成功・失敗trajectoryから後続世代を更新する。

**主な貢献**

実機の反証を表現・合成仮説・教師信号の変更へ戻す研究loopを具体化。実行権限を独立runtimeと人に置いたままVLAを改訂し、開発時の挿入成功はGen1の2/21からGen4の17/21へ進んだ。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- abs履歴v1=2026-10-09、改訂なし。Oct12 announcement; canonical arXiv/DOI、normalized/fuzzy/subtitle照合は既存一致なし。HTML Results/Discussion/Methods/Supplementary Notes5–9を選択確認: https://arxiv.org/html/2610.13376v1 。Agentは研究時にcode/教師信号/候補を改訂し、armed robotのcamera/serial/motorへ直接accessしない。VLAのaction head更新が中心なのでHybrid/vla-agent、実行時agent orchestrationとは区別。6独立porcine specimen、単一挿入課題; Gen4 ex-vivo replication16/21、teleoperation21/21。世代間でcheckpoint・instruction・execution profileが変わり、failure supervisionの因果効果を分離しない。生体動物・患者・臨床判断の研究ではない。論文のreview archive記載は公開実装の証拠ではなく、abs/HTMLと題名限定web/GitHub検索で公式実装URL、専用checkpoint、実装licenseを独立確認できずunknown。PDF未保存。 2026-12-24再確認: v2の著者Jinsong Lin追加を反映。要旨はEndoForgeを権限付き物理実験を含む研究枠組みと表現し直した。実機2/21→17/21の結果は要旨で維持。v2 HTML Results/Methods見出し・関連結果確認。

### REMM: Revisable Embodied Memory for Manipulation

- ID: `HYBRID-0136`
- Published: 2026-10-08
- Authors: Revanth Krishna Senthilkumaran; Ruwan Wickramarachchi; Alessandro Oltramari; Jonathan Francis
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12710) · [PDF](https://arxiv.org/pdf/2610.12710) · [Project](https://revanthsenthil.github.io/remm/)
- Tags: revisable-memory, support-dependencies, truth-maintenance, recovery-scheduling, frozen-VLA, G0.5, real-robot, operator-assisted
- Model size: Qwen3-VL-4B-Instruct supervisory model; frozen G0.5 executor (total unspecified)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

固定G0.5 VLAの外に、追記のみの証拠履歴と改訂可能な現状・task queueを置く。物体関係と完了条件の依存を明示し、支持事実が変わると関連する結論を撤回して、検証済みskill境界で対象を絞った復旧指示を送る。

**主な貢献**

歴史の保持と現在の支持状態を分け、物理的な変更から記憶の撤回、復旧行動まで追跡可能な監督interfaceを示す。51実機試行で介入復旧の記録済み進捗57→91%、系列想起43→70%を報告するが、完遂成功率とは異なる。

**確認記録**

- Checked: 2026-10-13 · Review: verified
- abs履歴v1=2026-10-08 20:42:35 UTC、改訂なし。HTML §§III–VIと公式projectを選読: https://arxiv.org/html/2610.12710v1 。PDF 12頁をfetch確認。51試行はoperator-assisted runと不完全なlabelを含む。依存graphはtask compilerと固定ontologyから与えられ、因果構造を自動発見しない。進捗の一部はcompletion/decision labelのfallbackで、全試行の独立checkpoint採点ではない。生成動画診断42clipは上位指示のみでmotor実行を評価しない。論文§VI-Bは将来の実装releaseを記し、projectに公開実装リンクを独立確認できずcode/weights/implementation licenseはunknown。PDFのCC BYを実装licenseへ流用しない。

### Gamma: Grounded Multi-Agent Memory with Mechanical Audit for Memory-Intensive Manipulation

- ID: `HYBRID-0135`
- Published: 2026-10-08
- Authors: Yudong Liu; Yueqian Lin; Zijia Tang; Yuxi Zheng; Yuan Li; Shuai Zhang; Yi Li; Taotao Jing; Shuangjun Liu; Dashan Gao; Ning Bi; Jingwei Sun; Yiran Chen; Hai Helen Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.12793) · [Code](https://github.com/1999Lyd/GAMMA)
- Tags: GAMMA, grounded-text-memory, multi-agent, mechanical-verification, append-only-memory, subgoal-conditioned, pi0.5, RoboMME, RoboMemArena, simulation-only
- Model size: Qwen3.5-9B writer/reasoner with LoRA; Qwen3.5-0.8B variant; fixed pi0.5 executor (total unspecified)
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

過去の出来事を要する操作を、記憶から接地したsubgoalを作る上位系と固定pi0.5実行器へ分解する。SAM-3の検出を使うVLM writerが短い事実を追記し、別のreasonerが記憶から次のsubgoalを出す。両者の主張を視覚的証拠で検証する。

**主な貢献**

学習時と実行時に共通のadmit/defer/correct/reject契約を置き、誤った記憶や早すぎる完了判断を抑える。RoboMMEの16課題で平均成功66.0%、特権oracle84.1%の78.5%に相当するが、評価はシミュレーションに限る。

**確認記録**

- Checked: 2026-10-13 · Review: verified
- abs履歴v1=2026-10-08 23:00:01 UTC、改訂なし。一次HTML §§4–6を選読: https://arxiv.org/html/2610.12793v1 。固定subgoal-conditioned pi0.5をoracleと共有し、baseline値はRoboMME報告値。2/16課題の一部記憶主張は決定的readerが供給するため純粋な学習系ではない。公式repositoryのserve実装とLICENSE全文MITをGitHub APIで確認: https://github.com/1999Lyd/GAMMA/blob/main/LICENSE 。CHECKPOINTS.mdは2つのGoogle Drive archiveとSHA-256を示すが、配布先fetchがcache missで実体アクセス未確認のため重みunknown。重み固有のlicenseも未確認。PDFは公式リンクがあるがweb fetch容量上限に達しpdf\_url空欄。実験再現未実施。

### ARC: A Reasoning Recipe for Robot Foundation Models

- ID: `HYBRID-0131`
- Published: 2026-10-08
- Authors: Gokul Puthumanaillam; Tao Sun; Elie Aljalbout; Moritz Reuss; Zhaoshuo Li; Fabio Ramos; Ankit Goyal; Jenai Xuning Yang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.12386) · [Project](https://arc-robot-reasoning.github.io/)
- Tags: action-grounded-reasoning, external-vlm, causal-traces, wam-compatible, droid
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

既存DROIDデモから行動の理由と効果を示すcausal traceを自動生成し、既存RFMをtrace条件付き制御へ微調整するARC。実行時には外部VLMが観察からtraceを更新する。

**主な貢献**

VLAとWAMへの別々の適応recipeを示し、RoboLab-120のdefault指示でπ0.5は28.0%→45.3%、Cosmos3-Nanoは36.8%→48.8%。追加の新規ロボットデモなしで推論教師を構築した。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.12386 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.12386v1 。§4.2–5.1選読。約75K DROID episode/1.2M frameを再labelし、既存デモでfine-tuneするためtraining-freeではない。外部reasoner条件付きVLAを主分類vla-agent、WAM variantはtags/説明に保持し三要素同時融合としない。hardwareの91.7%は28再現課題の集計で一般成功保証ではない。https://arc-robot-reasoning.github.io/ はCode/Model/Dataset Coming soonとreview後releaseを明記し、code/weights unavailable、実装ライセンスunknown。 PDF未取得。

### RoboAware: Learning to Coordinate Embodied Skills from Counterfactual Outcomes

- ID: `HYBRID-0129`
- Published: 2026-10-08
- Authors: Bohan Zhou; Xingbei Chen; Emily Huang; Weilin Ruan; Haojian Huang; Yehang Zhang; Zexi Li; Wenqian Li; Qize Yu; Zetian Song; Leyi Wu; Jinghao Li; Mingxuan Song; Xinrun Xu; Zongyang Qiu; Yangkai Wei; Tianyi Zhang; Kaiwen Zhou; Yinchuan Li; James Cheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.11480)
- Tags: skill-orchestration, counterfactual-branching, policy-family-coordinator, q-learning, mcts
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結coding agentとmodular skill/VLA系policyを組み合わせ、現在状態に適したpolicy familyの責任を学習する。P5段階構造と同一状態からの反実仮想実行で、選ばれなかった枝の結果も収集する。

**主な貢献**

State-Locked Counterfactual BranchingとMCTS/Q-learningでfamily-conditioned価値を学び、推論時は観測文脈だけでfamilyを選ぶ。100simulation課題のsingle-episode評価で77.0%overall成功を報告。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- v1初稿・著者・題名、HTML3節/SCB-EAL/5節を確認: https://arxiv.org/html/2610.11480v1 。trainではsimulator snapshot復元・oracle mask・GT object poseとreward evaluatorを用い、deploymentでprivileged signal/online searchを使わない主張とは分ける。policy switchingはP5境界に限られ、atomic end-to-end呼出中の一時失敗の細粒度割込は未解決。本文リンク/題名検索で公式実装・独自重み・LICENSE未確認（同名旧IRF repoは別研究）。追補は専用releaseと実機評価。

### NavGPT-3: Harnessing Context in a Hierarchical Navigation Runtime

- ID: `HYBRID-0127`
- Published: 2026-10-07
- Authors: Gengze Zhou; Yicong Hong; Jiazhao Zhang; Xunyi Zhao; Jian Zhou; Zixing Lei; Zun Wang; Chongyang Zhao; Xionghui Chen; Stephen Gould; Anton van den Hengel; Qi Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.10787) · [Code](https://github.com/metacognitionai/NavGPT-3) · [Project](https://metacognitionai.github.io/NavGPT3/)
- Tags: navigation, hierarchical-runtime, motion-authority, context-allocation, route-repair
- Model size: NavGPT VLA variants: 4.44B and 8.77B (4B/8B names); Planner size varies
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

言語モデルPlannerとナビゲーションVLAを、状態/文脈管理・空間tool・route修復harnessで結ぶ。上位runtimeが推論、行動、監視のthreadとmotion authorityを管理し、割込後の再検証を行う。

**主な貢献**

harness/runtime/VLAを共同設計し、scene変化に応じたvisual token配分も学習。full-split R2R-CE/RxR-CEで評価し、8B単独のRxR-CE SR78.19%からcomplete harness90.43%へ改善。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- v1初稿・著者・題名、HTML3節/4.8/5節とprojectを確認: https://arxiv.org/html/2610.10787v1 。公式sourceはVLA inference/harness/simulation evalでApache-2.0全文確認: https://github.com/metacognitionai/NavGPT-3/blob/main/LICENSE 。HF両variantにsafetensors shard/indexを独立確認: https://huggingface.co/Metacognition-AI/NavGPT3-4B/tree/main ; https://huggingface.co/Metacognition-AI/NavGPT3-8B/tree/main 。モデルカードはAGPL-3.0でsourceと別条項。UnitreeのZEOS deployment/thread実装は別repoで後日予定。19.28Mは再利用/augmentationを含むeffective recordでunique trajectory数ではない。human参考値はdiscrete研究でcontinuous RxR-CEと条件が異なる。

### Co-Evolving Robot Orchestrators and Policies through Deployment

- ID: `HYBRID-0125`
- Published: 2026-10-06
- Authors: Xilun Zhang; Maggie Wang; Erik Bauer; Hong-Xing Yu; Huang Huang; Jiajun Wu; Marco Pavone
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09228) · [Project](https://robo-cop.pages.dev/)
- Tags: Robo-COP, deployment-time-learning, VLA-orchestration, skill-demonstration-curation, policy-verification, episodic-memory, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLM orchestratorがVLAとscripted skillを組み合わせて実行し、失敗episode内の成功skillも学習例として抽出する。更新を必要と判断した時だけVLAをfine-tuneし、期待skillの改善を検証して採用・巻き戻しを決め、古い方策に依存する記憶を更新する。

**主な貢献**

単に固定VLAへ回復動作を追加するだけでなく、実行データのskill単位選別、訓練開始判断、candidate policyの検証、orchestrator記憶の改訂を連結してVLAとAgentを共進化。

**確認記録**

- Checked: 2026-10-08 · Review: needs-review
- 初稿2026-10-06、v1。本文§3–5を選択読解: https://arxiv.org/html/2610.09228v1 。DROID π0.5＋Gemini 3.8 Flash orchestrator、RoboLab10タスク各100deployment trial後に50held-out初期化へ凍結評価; 平均73.8%対fixed-policy64.8%、実機3タスク38.3→50.0%。単一learning runで、自己実行で部分成功できるskillのみを学習; 実機resetは人手、訓練・curation・検証costが増える。orchestratorの推論・judge・scripted skill自体は固定。VLA呼出とAgent判断が実行時にも中心なのでHybrid/vla-agent。要旨の公式projectはcode提供を宣言するがweb取得失敗; 実装URL/license/checkpointを独立確認できずunknown。Follow-up: 公式projectから公開実装を辿りLICENSEとfine-tuned policy重みを確認する。PDF未取得。

### Recursive Video In-Context Learning for Agentic Robot

- ID: `HYBRID-0118`
- Published: 2026-10-05
- Authors: Wenrui Bao; Xinxin Liu; Bingxin Xu; Yuzhang Shang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06843) · [Code](https://github.com/BWR-hhh/rvicl) · [Project](https://bwr-hhh.github.io/rvicl/)
- Tags: RV-ICL, hierarchical-video-memory, in-context-learning, frozen-VLA, read-only-tools, LIBERO-PRO
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

一つのデモ動画を全体keyframe・phase・moment・短いclipの四階層へ変換し、LLMエージェントが計画時と接触動作時で必要な粒度だけ参照する。HarnessVLA上で凍結π0.5を操作ツールとして使い、重み更新を行わず実行中にデモへ再アクセスする。

**主な貢献**

LIBERO-PROで成功率92.6%から96.5%、LIBERO-Plusの層化抽出120変種で86.7%から95.8%へ改善。長期課題では同じ動画の全提示やkeyframeだけより階層アクセスが有効だった。評価はシミュレーションのみで、デモの状態情報と単一ロボットに依存する。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。https://arxiv.org/abs/2610.06843 のv1は2026-10-05 17:59:11 UTC、改訂なし。Oct 6告知日とは区別。 https://arxiv.org/html/2610.06843v1 §3–5、Limitationsを選択読解。PROは8セル各50試行で既報baseline各100試行と別run、Plusは公式全10,030件ではない。gripper/fixture状態から事象を切り出し、phaseに物体状態も使用する。clip再読込はcontextと費用を増やす。本文リンク先の https://github.com/BWR-hhh/rvicl でpatch/scriptsとscripts/run\_sweep.pyを確認、 https://github.com/BWR-hhh/rvicl/blob/main/LICENSE のApache-2.0を独立確認。デモと外部基盤重みは別ライセンスで、専用重み配布は未確認。PDF未取得。

### ProactiveVLA: Augmenting Embodied Memory through Proactive Environment Exploration

- ID: `HYBRID-0132`
- Published: 2026-10-04
- Authors: Shizuo Tian; Haodong Luo; Yutong Li; Yuebing Song; Yunxin Liu; Yuanchun Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06999)
- Tags: ProactiveVLA, proactive-exploration, deployment-time-adaptation, embodied-memory, frozen-VLA, affordance, LIBERO-Pro
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

高level agentと凍結VLAを組み合わせ、初期task完了後の残りのinteraction budgetを環境の自主探索に使う。物体affordance、状態変更、interactionの組合せを自己提案し、結果の視覚検証と独立した証拠reviewを通して経験をglobal memoryへ統合し、次の計画と制御を助ける。

**主な貢献**

VLA自体の更新をせず、限られた環境経験の取り方と記憶の整理によって適応する。LIBERO-Pro Goal-TのVLA呼出し最多1回の再評価で48%成功、Harness VLA19%。この上限はVLA callだけで、知覚・解析的制御toolは利用可能。実験はLIBERO-ProとRoboCasa365 Composite-Seenのsimulationで単一実行stack。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- abs history v1 2026-10-04、改訂なし。https://arxiv.org/html/2610.06999v1 の§3.1–3.3、§4.1、§5–6を選択確認。Harness VLA上の同じCodex planner比較、評価時のVLAとglobal memoryは凍結。real-world transfer未評価。選択確認した一次資料に当該研究の公式code/weights/実装licenseへのリンクなし、unknown。PDF未取得。

### RoboBridge: A Self-Evolving Embodied Agent Framework for Sim-to-Real Transfer

- ID: `HYBRID-0123`
- Published: 2026-10-02
- Authors: Chenxi Li; Zhangrui Zhao; Rui Li; Yuan Gao; Kehui Liu; Jiarui Li; Dong Wang; Tong Si; Minting Pan; Wanli Ouyang; Dongzhan Zhou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.02717)
- Tags: RoboBridge, sim-to-real, procedural-skills, skill-evolution, validation-gating, inference-time-guidance, frozen-VLA, LIBERO-PRO
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結したVLAを行動ツールとして用いるエージェントが、観測・操作・結果検証を結ぶ手続き的スキルを実行フィードバックで修正する。候補スキルを検証してから保存し、仮想環境で得た手続きを共通インターフェース経由で実機へ移し、方策を再学習せず継続適応させる。

**主な貢献**

検証付きスキル改訂と、エージェントが設定する推論時の報酬誘導を統合した手続き的sim-to-real。LIBERO-PROの800テストで成功率74.4%（Harness VLA 72.1%）を報告し、実機3タスクでも移行後のスキル適応を評価した。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。書誌・初稿日は https://arxiv.org/abs/2610.02717 の履歴v1（2026-10-02 02:53:57 UTC）で確認、改訂なし。 https://arxiv.org/html/2610.02717v1 §3、§4、§5、付録C–Eを確認。Codex/GPT-5.5と凍結π0.5を使用し、仮想環境はRLinf LIBERO、実機はOpenPI DROIDの異なるチェックポイント。実機は共通のタスク意味・観測／操作インターフェースを整えた3タスク、各15評価試行であり、一般的な未整備環境への転移を示すものではない。§5は他の基盤モデル／ハーネスへの拡張を未検証とする。本文・要旨と限定検索では公式コード、プロジェクト、重み配布先・実装ライセンスを未確認。既存基盤の公開性を本実装の公開性に転用しない。PDFの取得・エンドポイント確認は行わず空欄。

### Bridging Frontier Reasoning and Robot Execution: From Autonomous Demonstration Generation to Dense Language Supervision

- ID: `HYBRID-0115`
- Published: 2026-10-02
- Authors: Bosung Kim; Alexander Trevithick; Ruiyi Wang; Prithviraj Ammanabrolu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.03615)
- Tags: frontier-reasoning, autonomous-demonstrations, dense-language-supervision, hierarchical-instructions, local-VLA, latency
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

高遅延のfrontier modelによる推論を高速なローカル方策へ接続する二つの方法を検討する。補正デモを参照した自律軌跡生成をVLAの学習データへ加え、primitive・atomic・compositeの三階層と多面的な言語記述で方策の指示追従を学習する。

**主な貢献**

SO-101の4課題で、人間20本と生成20本を混ぜた方策と人間40本のみの方策は各80試行中41成功。RoboCasa365とBEHAVIOR-1Kでは階層的かつ多面的な言語監督の併用が比較条件中で最良となった。生成デモだけの学習や統計的同等性、系全体の実時間性は示していない。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- 本文取得前にrevisionなしarXiv/DOIと正規化/類似タイトルをローカル照合し一致なし。https://arxiv.org/abs/2610.03615 で正式著者・v1 2026-10-02 17:12:29 UTC・改訂なしを確認。HTML https://arxiv.org/html/2610.03615v1 の§3、§4の方法/評価設定、App.A、App.C.4/C.6を選択読解。物理方策はOpenPI π0.5をfine-tuneし、PaliGemma gemma\_2bとgemma\_300m action expertを用いるとApp.C.4に記載、系全体のparameter数は未確認。四課題の混合デモ比較は20人間のみの対照がなく、生成デモ追加の独立効果や統計的同等性は主張しない。言語監督比較は2組のtrain/eval seedで、評価taskは学習に含まれ、物理crosswordは5ゲーム。30Hzは目標であり一律の達成値ではなく、frontier API待ちが残る。生成の時間/費用は成功episodeのみ、失敗試行や一部hardware修正時間を含めない。abs/HTMLの公開リンクと正式タイトル・著者名による検索で公式実装、専用重み、実装ライセンスは確認できず各unknown。PDF未取得。

### MobiAgent: Dual-Loop Recursive Policy Self-Improvement for Long-Horizon Mobile Manipulation

- ID: `HYBRID-0114`
- Published: 2026-10-02
- Authors: Chenzhi Liu; Yue Zhang; Jiehong Lin; Jianan Wang; Bo Wang; Zhongrui Wang; Xiaojuan Qi
- Venue: CoRL 2026
- Links: [Paper](https://arxiv.org/abs/2610.03476) · [Project](https://kaiknower.github.io/mobiagent/)
- Tags: MobiAgent, mobile-manipulation, skill-experts, visual-critic, recursive-improvement, replanning
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実行時はVLMが原子的技能を逐次計画し、π0.5由来の共有VLMと技能別flow-matching expertが動作を生成する。視覚criticが再試行と再計画を選び、別の学習ループが収集軌跡を分割・検証して技能方策を更新する。

**主な貢献**

BEHAVIOR-1Kの選択した4タスクでは平均65.0%で、タスク別π0.5-TAの42.5%を上回る。RoboCasaの16複合タスクで基礎方策7.50%から最高27.50%、Astribot S1では32.5%から57.5%へ改善。技能干渉、姿勢補正の反復、遮蔽下のcritic誤判定が残る。

**確認記録**

- Checked: 2026-10-05 · Review: needs-review
- 本文取得前にrevisionなしarXiv ID/DOIと正規化/類似タイトルをローカル照合し一致なし。https://arxiv.org/abs/2610.03476 の正式著者、CoRL 2026採択コメント、v1 2026-10-02 15:48:23 UTC、改訂なしを確認。https://arxiv.org/html/2610.03476v1 の§3.1/3.2、§4.1、§5と選択した補足設定を読解。BEHAVIOR-1K全件ではなく4タスクで各10試行、RoboCasa365 Composite-Seenは16タスクで対象scene各5試行。後半更新roundは25.00〜27.50%に飽和。π0.5 VLA executorとVLM planner/criticの統合なのでhybrid/vla-agentに分類。公式projectのCodeとCheckpointを独立確認。Codeは https://github.com/kaiknower/MobiAgent を指すがweb取得失敗、GitHub connectorも404のため公開実装とライセンスを確認できず、code\_urlは空欄、各statusはunknown。公式checkpoint https://huggingface.co/Liukaikai/MobiAgent は25,000-stepの共有backbone/6 expertsを説明するが手動審査のアクセス申請が必要。未承認でファイル内容・重みライセンス未確認なのでweights\_status=unknown。アクセス申請・ダウンロードは行わず、この配布確認の残件をneeds-reviewに記録。PDF未取得。

### DuoMind: Enabling Distributed Multi-Robot Coordination with Semantic Communication

- ID: `HYBRID-0124`
- Published: 2026-10-01
- Authors: Hanchu Zhou; Dechen Gao; Hang Wang; Brendan Lynch; Boqi Zhao; Qiyao Ma; Raman Goyal; Junshan Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.02161) · [Code](https://github.com/ucd-dare/DuoMind) · [Project](https://hanchuzhou.github.io/duomind_project_page/)
- Tags: DuoMind, multi-robot-coordination, semantic-communication, hierarchical-control, distributed-control, Qwen3-VL, pi0.5, RoboPoly, RoboTwin
- Model size: VLM: Qwen3-VL-4B-Instruct; VLA: π0.5（総パラメータ数未確認）
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

各ロボットのVLMが局所観測と相手からの意味的メッセージを使って短期指示を生成し、VLAが低レベル動作を実行する分散階層型システム。意図・サブゴール・タスク信念・任意の不確実性を自然言語で共有し、長期の協調操作を閉ループで進める。

**主な貢献**

VLMの意味推論とVLA制御を各ロボットで組み合わせ、構造化自然言語通信による協調を実現。7タスクのRoboPolyを構築し、RoboTwinの8タスクと各タスク400ロールアウトで比較。RoboPoly Cook Potは成功率39.25%（π0.5単体1.00%）を報告した。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。書誌・初稿日は https://arxiv.org/abs/2610.02161 の履歴v1（2026-10-01 17:53:09 UTC）で確認、改訂なし。 https://arxiv.org/html/2610.02161v1 §2–4、付録B–Dを確認。評価は二エージェントのシミュレーションで、実機と大規模チームは未検証。VLAはタスク別LoRA調整、VLM指示を許容例へ制限し停滞時に段階進行する。全タスクで優越するわけではなくRoboTwin Put Object Cabinetは43.25%対π0.5単体46.50%。論文リンクの公式projectから公開repoを確認。実装LICENSEは https://github.com/ucd-dare/DuoMind/blob/main/LICENSE のApache-2.0（第三者MIT/BSD通知併記）、論文CC BY-NC-SAとは別。公開コードはRoboPoly、データ生成、評価、policyテンプレートを確認（ https://github.com/ucd-dare/DuoMind/blob/main/policy/custom/my\_policy.py は未実装ロード部）。DuoMind本体の完全な再現実装・調整済み重みは未確認。 https://huggingface.co/datasets/ucd-dare/robopoly\_demo はデモデータで、重みと区別。PDFは未取得・未確認で空欄。

### Recova: Agent-Guided Failure Recovery for Autonomous Robotic Manipulation

- ID: `HYBRID-0113`
- Published: 2026-10-01
- Authors: Isabella Liu; An-Chieh Cheng; Johan Bjorck; Zhiding Yu; Hongxu Yin; Jan Kautz; Linxi Fan; Yuke Zhu; Sifei Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.01178) · [Project](https://www.liuisabella.com/Recova/)
- Tags: failure-recovery, digital-twin, code-as-policy, DAgger, human-intervention, parallel-workstations
- Model size: π0.5 task/recovery policies; total parameters unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

エージェントが再構成MuJoCo digital twinで失敗復帰コードと軌跡を開発し、課題方策と復帰方策を別々に学習する。実行時は進捗監視・復帰・場面復元確認を行い、解決できない失敗の人間デモを対応する方策へ追加する。

**主な貢献**

LIBERO-Pro六条件とMolmoSpaces四分類で平均成功78.8%・64.9%。実機四課題各20試行でDAgger後77.5%、復帰追加87.5%。人間介入0%は一課題の第四収集round七episodeの観測で、無人運用や一般安全性を保証しない。対照は既報値で同時再実験ではない。

**確認記録**

- Checked: 2026-10-04 · Review: verified
- canonical arXiv IDと正規化/類似タイトルのローカル重複確認後に本文を確認し一致なし。arXiv v1初稿2026-10-01 06:52:05 UTC、改訂なし。HTML §3・4・App.A/C確認: https://arxiv.org/html/2610.01178v1 。twinは再構成MuJoCoシミュレータで学習型WAMとは数えずvla-agentに分類。simulationはMolmoAct2+復帰プログラム、実機はπ0.5課題/復帰方策+Gemini 3.8 Flash監視。復帰は時間上限付きで未登録/失敗時は操作者に交代。公式projectと著者/手法名検索で公開実装・重み・実装ライセンス未確認。PDF未取得。

### RoboAssist: Interactive Human-Humanoid Planning for Long-Horizon Surgical Assistance

- ID: `HYBRID-0116`
- Published: 2026-09-30
- Authors: Jingwei Jia; Keyu Zhou; Jiewei Wang; Peisen Xu; Xingyuan Zhou; Liang Wang; Jiming Chen; Gaofeng Li; Jin Wang; Shunlei Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.39384) · [Project](https://roboassist.github.io/)
- Tags: RoboAssist, residual-replanning, workflow-memory, human-robot-handover, runtime-safety, GR00T
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人間の作業進行と実行可能なロボット課題列を分けて保持し、要求変更時には影響を受けた未完了部分だけを再計画する。LLMの課題判断、GR00T由来の操作expert、航行・受渡し・全身runtime監視を統合し、G1の模擬手術補助環境で評価する。

**主な貢献**

要求順序変更の16試行では成功率81.25%で、全未完了課題を再計画するFullReplanの68.75%を上回る。10ログ試行の平均再計画時間は3.62秒から1.20秒、変更後の計画tokenは20.02kから11.41kへ減少。臨床での安全性や一般的な実時間保証を示す評価ではない。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- 本文取得前にrevisionなしarXiv ID/DOIと正規化/類似タイトルをローカル比較し一致なし。https://arxiv.org/abs/2609.39384 で正式著者、v1 2026-09-30 09:34:17 UTC、改訂なしを確認。HTML https://arxiv.org/html/2609.39384v1 の§III、§IV-A/B/C、§Vを読解。shared GR00T N1.7 backboneと物体別grasp/shared placement-handover action expertsをLLM task agentが実行するためhybrid/vla-agentとした。G1ハードウェアを使う模擬手術補助場面であり臨床試験ではない。FullReplan比較のlatency/tokenはspeech recognitionとphysical execution、初期planning/perceptionを除いた計画コスト。効率別実験は各methodで成功5runのみ。force-feedback 20.11msとVLM 4.833sは異なるhazard triggerに対する応答で厳密に揃えたend-to-end比較ではない。最終subtaskでの失敗原因はplanningかphysical executionか分離されていない。公式projectはPaper/Code/TODO表示の雛形で、公開実装・専用重み・実装ライセンスは未確認のためunknown。PDF未取得。

### LexiconVLA: Learning Reusable Atomic Action Codebooks for Manipulation

- ID: `HYBRID-0160`
- Published: 2026-09-29 · Updated: 2026-11-20
- Authors: Zeming Wei; Jianheng Ye; Xinshuai Song; Sirui Chen; Yang Liu
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.36774) · [PDF](https://arxiv.org/pdf/2609.36774)
- Tags: LexiconVLA, action-codebook, subtask, VLM-planner, retry
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

操作を成す基本動作を離散符号にまとめ、視覚言語モデルが分けた指示ごとに符号を検索して低水準方策を条件付けする。

**主な貢献**

基本動作の再利用と、進捗判定に基づく再試行・再計画を接続する。再試行は更新した観測を使うが既存の符号を再利用し、同一サブタスクの再計画でも再検索は保証しない。

**確認記録**

- Checked: 2026-11-24 · Review: verified
- arXiv v2の現行題・著者、本文と付録。公開実装・重み・ライセンスは未確認。

### Where Memory Belongs: Ledger, an Object Ledger for Memory-Augmented VLAs

- ID: `HYBRID-0101`
- Published: 2026-09-28 · Updated: 2026-09-28
- Authors: Tanguy Dieudonné; Jack B. Jedlicki; Heng Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.34554) · [PDF](https://arxiv.org/pdf/2609.34554)
- Tags: Ledger, object-memory, temporal-memory, LLM-planner, π0.5, RoboMME
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

短期の知覚記憶をVLA内部、長期の物体状態・遮蔽・履歴を外部の読み取り可能なledgerへ分ける。SAM3の追跡とVLMのデモ説明をLLM plannerが参照し、実行ステップの境界で目標を決める単一π0.5方策を評価した。

**主な貢献**

記憶の種類に応じた配置分離と、ステップ境界での外部物体履歴groundingをVLAへ接続する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。一次HTMLで外部ledger・LLM planner・π0.5の構成を確認。公開実装・重み・ライセンスのリンクは未確認。https://arxiv.org/html/2609.34554v1

### SEES: A Self-Evolving Embodied System via Failure-Guided VLA Policy Adaptation

- ID: `HYBRID-0106`
- Published: 2026-09-26
- Authors: Ziwen Li; Hanlue Zhang; Zhenyang Ren; Tianyu Huang; Runqi Lin; Haoyu Wang; Zhengqing Gao; Yandong Guo; Fakhri Karray; Tongliang Liu; Chris Russell; Mingming Gong
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.32698)
- Tags: failure-guided, online-rl, long-horizon, adapter
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

長期タスクを原子スキルに分解し、実行失敗から弱いスキルを特定する。LLMでシミュレーションの成功判定を生成し、同系統スキルが共有するVLAアダプターをオンラインRLで改善する。

**主な貢献**

追加の専門家デモを集めず、失敗状態の復元・タスク生成・共有アダプター更新を反復する自己改善システム。複数VLAと未知タスクへの転移を評価。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. Relevant primary HTML https://arxiv.org/html/2609.32698v1 checked for author-owned project/code links; none verified. Referenced RLinf is upstream training infrastructure, not proof that SEES implementation or weights are released. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### AdaHVLA: Adaptive Harnesses for Long-Horizon Vision-Language-Action Execution

- ID: `HYBRID-0122`
- Published: 2026-09-24
- Authors: Junyi Tang; Jie Peng; Zezhen Ding; Yuan Shen; Tianlong Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.29204) · [Code](https://github.com/Haaareally/AdaHVLA-Adaptive_Harness_VLA)
- Tags: AdaHVLA, adaptive-harness, code-revision, revision-graph, behavioral-assessment, frozen-VLA, long-horizon
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

実行履歴・指示・進捗・回復・完了判定を管理するcode harnessを、rollout間で改訂する。証拠分析・code修正・行動評価を別agent contextへ分け、事前の検証可能な仮説と改訂後の挙動をrevision graphへ結びつける。保持したharnessと適応記憶を次課題へ継承する。

**主な貢献**

NaVILA-LH held-out40課題の3適応restart平均で初期harness22.5%から31.7–57.5%へ改善。π0.5操作L1では25.0%から55.8%、L2では10.0%から38.3%へ改善し、VLA重みを変えず調整規則の適応を示した。実機結果は例示的なtrajectoryである。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。https://arxiv.org/abs/2609.29204 のv1は2026-09-24 08:14:03 UTC、改訂なし。 https://arxiv.org/html/2609.29204v1 §III–Vを確認。50instanceは10適応/40test、各run最大16candidate、held-out証拠で選択しない。test値は120評価で120別taskではない。SR-only selection/flat-history消融は同予算だが各機構の単独因果効果を証明しない。共有基盤モデルの視覚/空間誤りは分割contextでも残る。論文のCodeリンクと https://github.com/Haaareally のJunyi Tang本人表示から公式repoを確認、src/adahvla/adaptation.py等と https://github.com/Haaareally/AdaHVLA-Adaptive\_Harness\_VLA/blob/main/LICENSE のApache-2.0を独立確認。公開releaseはGo2 simulationのsample harnessで、全manipulation/実機adapterを含むと主張しない。専用調整重み未確認、unknown。PDF未取得。

### MedVLA: A Hierarchical Vision-Language-Action Framework for Closed-Loop Precision Medical Robot Manipulation

- ID: `HYBRID-0108`
- Published: 2026-09-22
- Authors: Junjie Xie; Chuxuan He; Angen Ye; Yujia Song; Dapeng Zhang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.25756)
- Tags: medical-robotics, hierarchical, function-constrained, cot
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

高水準の視覚言語推論を低水準の制約付き関数実行と組み合わせ、精密医療ロボットの閉ループ操作を行うMedVLA。複数エージェントでスキル志向CoT学習データを生成する。

**主な貢献**

連続行動だけでなく非行動のシステム関数も扱える階層的実行を導入。電極挿入100試行で95%成功を報告するが、臨床的安全性の実証とは扱わない。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. Primary HTML https://arxiv.org/html/2609.25756v1 and targeted title/code search checked; no official implementation/license, project, or weights verified. Classification as hybrid vla-agent is a curator interpretation of reasoning plus function-level execution. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.
