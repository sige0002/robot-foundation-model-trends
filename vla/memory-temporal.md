<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# VLA · Vision–Language–Action / memory-temporal

[← vla](README.md) · [CSV master](../papers.csv)

34 records · Published date 降順（同日 ID 降順）

### StateKV: Visibility-Aware KV Cache Management for Vision-Language-Action Policies

- ID: `VLA-0451`
- Published: 2026-12-31
- Authors: Xuji Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50662) · [PDF](https://arxiv.org/pdf/2612.50662)
- Tags: KV-cache, occlusion, state-table, event-log
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

隠れる前の視覚KVを空間cell別に管理し、腕の運動は変化点event logへ分離する有界記憶。

**主な貢献**

512slotのRoboMME800試行で455成功対364（+11.4pt）、128slot55.4%。可視性に応じた更新とrank16 adapterを行動lossだけで学習。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### RoboMME-Tempo: Benchmarking and Mitigating Temporal Shortcuts in Robotic Memory

- ID: `VLA-0450`
- Published: 2026-12-31
- Authors: Xuji Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50651) · [PDF](https://arxiv.org/pdf/2612.50651)
- Tags: event-memory, temporal-shortcut, RoboMME, benchmark
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

事象順序を維持して実行テンポを変える16課題17条件のRoboMME-Tempoを導入し、時刻bufferではなく離散工程graphで記憶を更新する。

**主な貢献**

FrameSamp+Modulのテンポ変化時31.86%→64.39%、標準成功の97.7%を維持。遅い操作による古い証拠の追出しも分析。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### MemoWrist: Spatial Memory for Real-Time Robot Manipulation with a Single Wrist Camera

- ID: `VLA-0446`
- Published: 2026-12-31
- Authors: Hsuan-I Ho; Can Zhang; Yu-Chiang Frank Wang; GimHee Lee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49995) · [PDF](https://arxiv.org/pdf/2612.49995) · [Project](https://memowrist.github.io/)
- Tags: wrist-camera, 3D-memory, occlusion, VLA
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

操作前の短い手首カメラscanで3D空間記憶を構築し、視野外を補う入力として現在の手首画像と組み合わせる。

**主な貢献**

実機30未見配置で93.3%対手首画像だけ56.7%。外部カメラ不要の微調整・実行、外観や配置変化に対する評価。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 著者公式projectページ確認。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### When the Gate Does Not Gate: Bounded Memory Injection with Normalized Direction for Vision-Language-Action Models

- ID: `VLA-0432`
- Published: 2026-12-29
- Authors: Huawei Ji; Siting Wang; Yuanhao Sun; Lei Ren; Kun Zhan; Xie Yan; Yuhui Wan; Cheng Deng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46477) · [PDF](https://arxiv.org/pdf/2612.46477)
- Tags: BIND-VLA, memory-gate, normalization, identifiability
- Model size: 3.6168B backbone +118.6M inference memory
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

メモリ注入のgateと射影の積だけが拘束される尺度曖昧性を分析し、現在表現と直交化・単位正規化した方向に固定予算の一部を注入する。

**主な貢献**

同一構成のMIKASA-Robo9課題でdot-gate32.4→38.4%、固定平均gateで9.2ポイント低下。LIBEROでは92.4対memoryなし92.2%。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 HTML https://arxiv.org/html/2612.46477 の関連評価・表または本文を確認。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### ResetGuard: Preparing Context Resets Ahead of Demand in On-Device Streaming Vision-Language Navigation

- ID: `VLA-0391`
- Published: 2026-12-23
- Authors: Seungtae Hong; Seongjin Yun; Jeong-Si Kim
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38133) · [PDF](https://arxiv.org/pdf/2612.38133)
- Tags: ResetGuard, KV-cache, edge, streaming-VLN
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ストリーミングVLNのコンテキスト再構築を前倒しして隔離したKV状態に保持し、実際のリセット要求と一致した際だけ切り替える。

**主な貢献**

Jetson AGX Orinの32ステップリセット応答2.1秒から0.51秒。平均だけでなく期限超過を抑える再構築ライフサイクル。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### MemSeek: Learning Whole-Body Search and Spatial-Memory Recall for Humanoid VLAs

- ID: `VLA-0380`
- Published: 2026-12-22
- Authors: Daesol Cho; Wontaek Kim; Donghoon Baek; Jeongeun Park; Jinwoong Park; Akash Iyer; Joobee Park; Andrew Lieu; Jeonghwan Kim; Vineet Kulkarni; Jude Rifai; MinKi Kim; JinSeong Park; Seong-yeol Yoo; Jeyoun Dong; Joonho Lee; Sehoon Ha
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36166) · [PDF](https://arxiv.org/pdf/2612.36166) · [Project](https://dscho1234.github.io/MemSeek/)
- Tags: MemSeek, humanoid, spatial-memory, active-perception
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視野内の探索と視野外物体への再接近を地図に紐付く物体記憶およびゲート付き経路で学習する全身VLA。

**主な貢献**

60時間の全身・手・首操作データを収集。G1実機の予備実験では探索時間がスクリプト走査より39.8%、隠れ目標探索時間がπ0.5より64.2%短縮。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公式projectの到達を確認。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Action Error Is Not Consequence: Closed-Loop Memory Allocation for Vision-Language-Action Policies

- ID: `VLA-0377`
- Published: 2026-12-21
- Authors: Chongyi Wang; Jianing Liang; Jiacheng Qv; Jiarui Zhu; Xiaoting Ye; Hengyang Zhou; Jianshan Yang; Yipeng Yu; Jian Huang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.35054) · [PDF](https://arxiv.org/pdf/2612.35054)
- Tags: closed-loop-memory, quantization, physical-margin
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動復元誤差ではなく、フィードバック後に残る偏差と物理許容幅を基準に記憶ビットを配分する。

**主な貢献**

RoboMME RouteStickで同じ圧縮条件下の候補記憶が53/128対17/128。より小さい全体行動誤差がより良い閉ループ結果とは限らないことを示す。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### CrossMemVLA: Anchor-Event Memory Coupling for Vision-Language-Action Models

- ID: `VLA-0368`
- Published: 2026-12-18
- Authors: Wei Chai; Jiahao Zhu; Hongqing Liu; Di Wu; Xuetao Xing; Huaxia Xia
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30283) · [PDF](https://arxiv.org/pdf/2612.30283)
- Tags: event-memory, keyframes, progress-prediction
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

長い操作で過去の画像の断片と、実行工程・状態の履歴を組み合わせて行動を出す。

**主な貢献**

工程推定で画像記憶を検索し、その画像で再び工程を判別する双方向の仕組み。実機3課題の平均70.7%は論文の双腕条件。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### ST-ICL: Spatiotemporal In-Context Learning from Demonstrations for Robotic Manipulation

- ID: `VLA-0358`
- Published: 2026-12-17
- Authors: Yiding Tian; Yixiang Chen; Shixiong Xu; Changyuan Wen; Hongyuan Yu; Yan Huang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28200) · [PDF](https://arxiv.org/pdf/2612.28200)
- Tags: ST-ICL, in-context-imitation, optical-flow, demonstration-alignment, RoboCasa
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

一つのデモを実行時の文脈に利用し、現在の操作段階に対応する時間区間と、オプティカルフローに基づく動作領域を抽出する。新規課題への適用時に課題固有の追加学習を行わない。

**主な貢献**

デモと現在の実行の時間対応を取り、運動領域を強調して行動を生成。RoboCasa-ICLの未見課題平均成功28.9%、Franka FR3の未見課題65.0%対π0.5 42.5%。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 本文手法・評価を確認。未見課題はベンチマーク定義に依存し、初期学習用データが不要という主張ではない。 本文の明示リンクから当該実装、学習済み重み、ライセンスを確認できず。

### LIBERO-Belt: Benchmarking Vision-Language-Action Models When the World Keeps Moving

- ID: `VLA-0348`
- Published: 2026-12-16
- Authors: Jinhyung Kim; Dowon Kim; Jung Min Lee; Gunhee Lee; Hyunmin Lee; Jisung Kim; Sihaeng Lee; Seung Hwan Kim
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.25945) · [PDF](https://arxiv.org/pdf/2612.25945)
- Tags: conveyor-belt, inference-latency, asynchronous-control, temporal-input, benchmark
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

移動する物体や容器を扱う速度課題と、同じ作業を繰り返す課題をLIBEROに追加し、実測した推論遅延をシミュレーション時間へ反映してVLAを比較する。

**主な貢献**

差分画像と配信最適化を組み込んだπΔは、シミュレーション10設定の平均で最良のVLAベースラインである2フレーム版π0.5を13.7ポイント上回った。実機コンベヤの2タスクでも各34/54、33/54で最高だが、1フレーム版との差はプールした検定で有意ではない。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1本文・表2・実機節を確認。速度と反復回数が学習範囲を外れると性能は低下。新規ベンチマークのコード・重み・実装ライセンスは未確認。

### PHASE: History-Aware Perception for Memory-Dependent Robot Manipulation

- ID: `VLA-0337`
- Published: 2026-12-15
- Authors: Zhiwei Yang; Qingda Hu; Wanruo Zhang; Bingqian Wu; Shanshuai Yuan; Hanwen Huang; Bobin Niu; Zihan Li; Moyang Liu; Ziwei He; Jieru Zhao; Wenchao Ding
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24579) · [PDF](https://arxiv.org/pdf/2612.24579) · [Project](https://phase-policy.github.io/)
- Tags: PHASE, visual-memory, perception-modulation, in-context-imitation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結した補助エンコーダが履歴を小さなキャッシュに書き、現フレームから履歴を参照して方策の画像トークンを変調する。

**主な貢献**

同じ見た目でも作業段階が違う状況に対し、履歴を追加の指示ではなく知覚の文脈として使う。著者の実機xArm7の記憶依存4課題でX-VLAは20.0%から72.5%。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 公式GitHubはREADMEと素材のみで実装準備中。重みと実装ライセンスは未確認。

### Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation

- ID: `VLA-0309`
- Published: 2026-12-09
- Authors: Jiacong Zhou; Jiaxu Miao; Yourun Lin; Tian Xu; Xiaoxing You; Jun Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.14495) · [PDF](https://arxiv.org/pdf/2612.14495)
- Tags: recurrent-memory, episodic-memory, visual-retrieval, long-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

短い回帰状態と、過去画像の特徴を保持するエピソード記憶を組み合わせたVLA。

**主な貢献**

注意のクエリごとに固定数の関連視覚記憶を読むことで、継続的な進捗要約と過去の局所証拠を分ける。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML手法を確認。固定取得数は記憶保存・検索全体の計算量が一定であることを意味しない。

### TempoLAM: Stable Event Content and Adaptive Temporal Alignment for Long-Horizon Manipulation

- ID: `VLA-0298`
- Published: 2026-12-04
- Authors: Xu, Ziheng; Zhang, Huaidong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.07906) · [PDF](https://arxiv.org/pdf/2612.07906)
- Tags: TempoLAM, event-boundary, temporal-alignment, residual-conditioning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

長い操作を複数の行動チャンクにまたがるイベントとして保持し、実行速度や遅れに応じて時間条件を更新する。RoboCasa365、RoboDojoおよび実機で比較した。

**主な貢献**

イベント内容を切り替える境界と、タイムスタンプ付き視覚変化・過去コマンドから作る進行速度の表現を分離し、既学習方策へ加算型の条件付けを行う。

**確認記録**

- Checked: 2026-12-07 · Review: verified
- arXiv v1の書誌・初稿日・要旨と本文の関連節を確認。公開実装・専用重み・実装ライセンスは未確認。

### Learning Task Completion: Unified Training for VLA and Egocentric Video

- ID: `VLA-0295`
- Published: 2026-12-03
- Authors: Zhang, Binjie; Shou, Mike Zheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05789) · [PDF](https://arxiv.org/pdf/2612.05789)
- Tags: CREST, task-completion, termination, event-memory, egocentric-video
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

見た目が似ていてもタスクの進み具合が異なる問題に対し、VLAの停止判断と一人称動画の手順認識に共通する学習枠組みを提案する。

**主な貢献**

完了が検証された実演からSTOP目標と短い指示付き軌跡を作り、完了イベントの累積数で因果的な記憶表現を教師あり学習する。補助プローブは学習後に外す。

**確認記録**

- Checked: 2026-12-06 · Review: verified
- arXiv v1の初稿日・書誌・要旨と本文の手法・評価節を確認。論文本文のプロジェクト・GitHub URLは確認時に404。公開実装・タスク用重み・実装ライセンスは未確認。

### S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models

- ID: `VLA-0292`
- Published: 2026-12-03
- Authors: Jiahang Bai; Leyang Wang; Zixuan Huang; Wenxuan Guo; Xutao Sun; Kaixi Ying; Xiaowen Qin; Ze Chen; Erjin Zhou; Yixing Gao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06133) · [PDF](https://arxiv.org/pdf/2612.06133) · [Project](https://jiahangbai.github.io/S2Mem/)
- Tags: S2Mem, keyframe-memory, proprioception, masked-reconstruction
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

短期映像、DCTで圧縮した固有感覚履歴、動的キーフレームを組み合わせ、過去の短い手がかりに依存する操作を扱う。

**主な貢献**

行動損失だけでは稀な履歴利用を学びにくい点に対し、マスクした過去イベントのDINOv2特徴再構成を追加。履歴を差し替えた目標選択も評価。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。 公開実装・重み・実装ライセンスは未確認。

### What Should an Embodied Policy Model Remember? Learning Policy-Sufficient Memory for Non-Markovian Robotic Control

- ID: `VLA-0288`
- Published: 2026-12-03
- Authors: Junyang Shu; Yongtao Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05151) · [PDF](https://arxiv.org/pdf/2612.05151)
- Tags: PSM, fixed-capacity-memory, event-queries, non-Markovian-control
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

今の画像に残らない物体状態や完了済みの操作を扱うため、行動予測と同時に固定容量のオンライン記憶を学習する。

**主な貢献**

学習可能なイベントクエリをスロットへ対応づけ、維持・書込・蓄積・忘却の混合で更新する。履歴全体や外部エピソードバンクなしで記憶依存操作を評価した。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXivのv1投稿履歴・要旨・HTML本文のMethod・Experimentsを確認。論文コメントでAAAI-27採択と著者が記載。公式リポジトリ https://github.com/VDIGPKU/PSM は実装公開予定。重みと実装ライセンスは未確認。

### Introspective Features for Failure Prediction in Vision-Language-Action Models

- ID: `VLA-0285`
- Published: 2026-12-03
- Authors: Ziyao Shangguan; Ann Song; Tesca Fitzgerald
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06308) · [PDF](https://arxiv.org/pdf/2612.06308)
- Tags: WAIT, failure-prediction, introspection, temporal-features
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLAの実行ログから注意、値ベクトル、隠れ状態の関係を時系列で抽出し、エピソード単位の成功・失敗ラベルで失敗予測器を学習する。

**主な貢献**

世界変化への感度、注意と帰属の一致、内部協調、時間的一貫性を特徴群として定義し、3方策系・2種類のLIBERO系設定で早期失敗検出と未見タスクへの転移を評価した。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXivのv1投稿履歴・要旨・HTML本文の§3–5を確認。論文固有の実装・重み・実装ライセンスは未確認。

### SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models

- ID: `VLA-0282`
- Published: 2026-12-02
- Authors: Chiang, Lufang; Lin, Yu-Cheng; Li, Kang-Shuo; Huang, Chi-Pin; Yang, Fu-En; Wang, Yu-Chiang Frank
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.03522) · [PDF](https://arxiv.org/pdf/2612.03522) · [Project](https://lexvvcy.github.io/SnapAct/)
- Tags: visual-action-memory, action-reconstruction, long-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

各方策呼び出しの画像と、呼び出し間に実行した行動列の要約をペアで保存するVLA。記憶が必要な長期操作ベンチマークで評価した。

**主な貢献**

画像アンカー間の実行行動を自己教師あり再構成で一つのトークンに符号化し、後で行動列を復号できる記憶にする。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式プロジェクトからリンクするGitHubの学習実装・重みは確認できず、unknown。

### Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training

- ID: `VLA-0275`
- Published: 2026-11-26
- Authors: Mingzhe Ye; Xiao Xia; Congsheng Xu; Zhongxi Chen; Jianbo Zhou; Wenchao Yue; Xinjun Sheng; Zhijie Deng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.35793) · [PDF](https://arxiv.org/pdf/2611.35793) · [Project](https://mem-ttt.github.io/)
- Tags: Mem-TTT, timestamped-recall, hierarchical-memory, VLA
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚トークンと実行済み動作の履歴を短い窓の高速重みに記録し、窓を階層的に集約する、既存VLA向けのメモリを提案する。

**主な貢献**

時刻を指定した過去特徴・動作の再構成で記憶を方策と別に学習し、因果的な履歴をオフラインでキャッシュして軽量アダプタを訓練する。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 確認した論文・公式案内の範囲で実装・重み・実装ライセンス未確認。

### Memory before Goal: Role of Pre-History Memory for Humanoid Loco-Manipulation

- ID: `VLA-0235`
- Published: 2026-10-22
- Authors: Chenyuan Chen; Ran Ding; Lechen Zhang; Zewen He; Yoshihiko Nakamura
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.31166) · [PDF](https://arxiv.org/pdf/2610.31166) · [Project](https://memory-before-goal.github.io/)
- Tags: pre-history-memory, object-event, humanoid, loco-manipulation, SAM3, benchmark
- Model size: 凍結Qwen3-VL-2B backbone；全体パラメータ数未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

WholeBodyMemは、目標に向けて動く前に観測され後から消える手掛かりを全身VLAへ保持する知覚メモリ。SAM3で追跡した物体の出現・消失などから最大7フレームを選び、外観・幾何・時刻を持つ物体トークンとともに行動expertへ渡す。

**主な貢献**

記憶依存のHuMeGo（シミュレーション6課題・Unitree G1実機6課題）を整備。基盤方策Ψ0に対し、シミュレーション成功率29.1%→72.6%、実機では各課題10試行の計60試行で22/60→53/60と報告する。未検出物体の手掛かりは保持できず、追跡計算負荷とsim-to-real gapが残る。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- 2026-10-22 v1。https://arxiv.org/html/2610.31166v1 のSections III–VI（memory budget、凍結2B backbone、real trials、limitations）と公式projectを確認。RA-Lは投稿中との著者記載のみで採録未確認。公式ページは匿名review版だがarXivから直接リンクされる。コード・重み・実装ライセンスの公開先を確認できずunknown。PDFはabsの実hrefのみ検証し未取得。 実機は各課題15demoで別々に学習した評価で、課題横断の単一汎用方策とはしない。

### GeoMem-VLA: Internalizing 3D Scene Understanding into Temporal Memory for Vision-Language-Action Models

- ID: `VLA-0230`
- Published: 2026-10-21
- Authors: Qinfan Zhang; Yifan Luo; Haoyuan Shi; Guanlin Liu; Han Dong; Haozhe Shan; Yong Dai; Xiangcong Ren; Xiaozhu Ju
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.29866) · [PDF](https://arxiv.org/pdf/2610.29866) · [Code](https://github.com/GeoMem-VLA/GeoMem-VLA) · [Project](https://geomem-vla.github.io/)
- Tags: GeoMem-VLA, GeoPlan, geometric-supervision, causal-episodic-memory, VGGT, Qwen3-VL, flow-matching, LIBERO, RoboTwin
- Model size: Qwen3-VL-4B backbone + GR00T-style action expert（総規模unknown）
- Open-source: unknown
- Code / weights / license: available / unavailable / unknown

**概要（日本語）**

VGGTの点mapと将来手先軌道を補助教師として、専用GeoPlan tokenへ幾何情報を学習させる。観測・幾何のepisode内memoryから因果的に履歴を検索・融合し、推論では3D教師や明示再構成を使わずaction chunkを生成する。

**主な貢献**

幾何教師と有界の時間memoryを結合し、標準設定のLIBERO平均98.9%、RoboTwin Clean/Randomized 91.10/91.24%を報告。実機は2platform・5課題各10rolloutで平均78.0%。公開sourceは短いLIBERO workflowとRoboTwin adapterで、論文全体の再現packageではない。

**確認記録**

- Checked: 2026-10-22 · Review: needs-review
- arXiv absでv1初稿2026-10-21 15:23:18 UTC、改訂なしを確認。著者はabsのXiangcong Renを採用したがHTMLはXiancong Ren表記。本文前に既存376件とcanonical arXiv/DOI alias・正規化/近似題名をvalidate\_csv.py --candidateで照合し一致なし。読了範囲は https://arxiv.org/html/2610.29866v1 §§3–4、Appendix A、再現/倫理声明の選択精読。公開比較値は各原著protocolを保持し統制ランキングではない。公式GitHub commit a71a643770d86d38b93653f47886431be02346bb のREADME/RELEASE\_NOTES、QwenGeoGR00T.py、geoplan実装を確認。READMEは20k-step既定例が論文protocolでなく、実機package未収録と明記。論文§3.2の同座標frameのEEF教師に対し、公開QwenGeoGR00T.py冒頭は正規化action変位でVGGT frameと未共通と記載し、完全一致は未解決。LICENSE全文はMIT表記にupstream2commit保持の追加文を含むため、標準OSI MITとしてopen\_source=trueを確定せずlicense unknown。HF https://huggingface.co/rxc205/GEOMEM-VLA はcoming soonでfilesは.gitattributes/READMEだけ、重みunavailable。HFカードapache-2.0をcodeへ流用しない。projectのcoming soon表示より実際のsourceを優先。PDF/重みdownload・実行再現なし。 arXiv absの生HTMLで実在するPDF相対href /pdf/2610.29866 を抽出し絶対URLへ解決。PDF本体は取得しない。

### FlowVLA: Learning Flow-Aware Physical Completion for Quantitative Robotic Pouring

- ID: `VLA-0229`
- Published: 2026-10-21
- Authors: Liwen Yang; Yutian Zhang; Jiaqi Zhai; Li Yang; Tutian Tang; Qiwei Shan; Yancheng Bi; Qiankuan Shangguan; Yangkun Zhu; Ce Hao; Dong Wei; Qiaojun Yu; Dibo Hou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.29692) · [PDF](https://arxiv.org/pdf/2610.29692)
- Tags: FlowVLA-pouring, quantitative-pouring, physical-completion, force-belief, mass-estimation, residual-outflow, pi0.5
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

見た目や姿勢が変わらない注ぎ中にも進む物理量を、視覚・関節・手首力覚・再帰beliefの履歴から推定する。π0.5の運動生成と物理的な完了判定を分け、移送済み質量と戻し動作中の残流量の合計で復帰を開始する。

**主な貢献**

行動chunkの段階境界をまたぐ教師信号を抑制し、target非依存の質量推定と残流予測を接続。coffee-pot/waterで完了試行の目標均等MacroMAE 13.1g、全試行に対する完了かつ目標±10%は53.7%を報告した。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- arXiv absで全著者とv1初稿2026-10-21 13:07:39 UTC、改訂なしを確認。本文前に既存376件とcanonical arXiv/DOI alias・正規化/近似題名をvalidate\_csv.py --candidateで照合し一致なし。読了範囲は https://arxiv.org/html/2610.29692v1 §III、IV-A–C、結論、Tables I–IIIの選択精読。物理量の持続状態による観測aliasing解消を主眼としvla/memory-temporal。主実験は123attempt・79完了質量記録。83.5%の±10%率は完了質量記録だけが分母で、全attemptの53.7%と混同しない。150/250gは同一モデルの補間だが、他の容器/液体はdomain別再訓練でzero-shot転移ではない。訓練にoffline電子秤教師を要し、grasp失敗も残る。題名と著者を含む限定検索、abs/HTMLで公式実装・重み・project・実装license取得先を確認できずunknown。別著者の2025年同名FlowVLAと混同しない。PDF/重みdownload・実行再現なし。 arXiv absの生HTMLで実在するPDF相対href /pdf/2610.29692 を抽出し絶対URLへ解決。PDF本体は取得しない。

### REKI: Registering Knowledge in VLAs

- ID: `VLA-0224`
- Published: 2026-10-15
- Authors: Juliette Marrie; Paul Pacaud; Adrien Ramanana Rahary; Shizhe Chen; Moritz Böhle
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.22178) · [PDF](https://arxiv.org/pdf/2610.22178) · [Code](https://github.com/kyutai-labs/reki) · [Project](https://kyutai.org/reki/)
- Tags: REKI, register-memory, KV-cache, flow-matching, public-data-pretraining, Qwen3.5, LIBERO-Plus, RoboTwin, RoboCasa365
- Model size: 2.4B (2.2B VLM + 0.2B action expert)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

公開のロボット・一人称人間動画・視覚言語データのみで事前学習した2.4B VLA。Qwen3.5-2Bとflow-matching行動expertを組み合わせ、フレームごと32個のregister tokenをexpert内のKV cacheへ残す。通常は1秒間隔の3フレームを使い、過去画像をVLMへ再入力せず短い履歴を行動生成へ渡す。

**主な貢献**

行動ノイズやflow時刻に依存しないregisterをdenoising間・フレーム間で再利用する記憶機構と、データ整備から実機配備までの実装を提示。原著条件でLIBERO-Plus 90.4%、RoboTwin Clean2Rand 65.8%、RoboCasa365 38.4%。同じ重みから履歴を除くとRoboTwinの往復振動episodeが4.1%から14.8%に増えた。

**確認記録**

- Checked: 2026-10-19 · Review: verified
- arXiv v1初稿2026-10-15 16:34:06 UTC、改訂なし。本文前に既存355件とcanonical arXiv/DOI alias・NFKC/casefold/Greek/句読点正規化題名、およびvalidate\_csv.py --candidate/--titleを照合し一致なし。https://arxiv.org/html/2610.22178v1 §4、6–7、Appendix D.3–4を選読。比較モデルの事前学習data・計算量は一致せず、21.8 ms/chunkはH100・2画像・compiled経路の値。実機はUR5の5課題、各10評価episodeで部分点を含む。公式実装reki/policy/modeling.pyとMIT LICENSE本文、Apache-2.0由来のNOTICEを確認。GitHub確認commit 8823011f76358e4dd4d800e9182251b00c157fc1（2026-10-19）。公式HF https://huggingface.co/kyutai/reki-2b のimmutable revision c6b747e9c8ab046f41917870f966a0c12eb7792eでmodel.safetensors 4814273856 bytes、ema.safetensors 8608097048 bytesとLFS oidをtree APIで確認。重みはCC-BY-NC-SA-4.0で商用自由利用ではなく、上流data/model条件は別。新規state layoutには入力層の学習、推論周期には学習時strideとの整合が必要。download・実行再現は未実施。

### Physical Time as a Missing Dimension of Robot Policy Memory Dynamics

- ID: `VLA-0217`
- Published: 2026-10-14
- Authors: Yushen Liang; Yue Peng; Baosheng Jin; Tianluo Zhang; Xinyu Zhang; Shuyi Zhou; Zhuoran Chen; Xinqi Liu; Shenji Wan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.20524)
- Tags: physical-time, continuous-time-memory, diffusion-policy, flow-matching, pi0.5, real-robot
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

Temporal Flow Policyは、観測回数では区別できない待機時間や遮蔽前の運動を、実測経過時間で発展する記憶状態に保持する。Diffusion Policyとπ0.5に組み込み、観測周期が変わる制御課題と実機操作で評価する。

**主な貢献**

観測と過去記憶から候補状態・チャネル別時定数を別々に予測し、経過時間を積分区間とする指数更新を導入。更新記憶を動作生成器の適応正規化へ与え、時計入力への介入で行動時刻との関係を検証。

**確認記録**

- Checked: 2026-10-16 · Review: verified
- v1初出2026-10-14、改訂なし: https://arxiv.org/abs/2610.20524 。canonical arXiv/DOI・正規化/近似題名を本文前に照合し一致なし。HTML https://arxiv.org/html/2610.20524v1 §3、§4.1–4.4を選読。時間aware記憶の比較は制御シミュレーション、Galaxea A1実機は各backboneのreactive方策と比較し各課題・方式20試行。指数更新の区間合成は候補と時定数を固定した局所性質。論文・検索で公式project、実装、重み、実装ライセンスは確認できずunknown。arXiv掲載PDFの取得がツール内部エラーとなりpdf\_urlは空欄、本文はHTMLで確認。PDF・重み・data未download、再現実験なし。

### MemoryVLN: From Ego-Aware Memory Representation to Cross-Context Memory Reuse in Vision-Language Navigation

- ID: `VLA-0214`
- Published: 2026-10-13
- Authors: Xueyao Wei; Yifei Wang; Delun Li; Shaoan Wang; Junzhi Yu; Wenjie Song; Xingyu Chen
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18478) · [PDF](https://arxiv.org/pdf/2610.18478) · [Code](https://github.com/ZGCA-HMI-Lab/MemVLN) · [Project](https://zgca-hmi-lab.github.io/MemVLN/)
- Tags: MemoryVLN, vision-language-navigation, hierarchical-memory, cross-context-reuse, spatial-grounding, long-horizon
- Model size: Qwen2.5-VL-7B + frozen VGGT-1B (reference configuration)
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

長距離の視覚言語ナビゲーションで、観測履歴を新旧に応じて圧縮し、2D意味特徴・3D幾何特徴・6D自己姿勢を含む記憶を構築する。エピソード内と環境文脈ごとの記憶を階層的に維持し、現在状態に関係する記憶を検索して次の離散移動行動の予測に組み込む。

**主な貢献**

履歴圧縮から空間的記憶の構築・更新・再利用まで統合し、R2R-CE/RxR-CEのval-unseenでデータ量を揃えた比較先に対する成功率差を約2.0/6.5ポイントと報告。

**確認記録**

- Checked: 2026-10-15 · Review: needs-review
- arXiv v1公開2026-10-13 UTC、改訂なし。arXiv要旨・HTMLの記憶設計・R2R-CE/RxR-CE val-unseen評価、著者project、公式GitHub README/CODE.md/THIRD\_PARTY\_NOTICES.md/LICENSE\_VGGT.txt、論文からリンクされたHugging Face model indexを確認。GitHubは評価コードのみを公開し学習コードと訓練データ構築を意図的に非公開。自作部分はApache-2.0だが同梱VGGT派生ファイルに用途制限付きVGGT licenseが適用されるため全実装はOSI適合と言えない。HF indexはSafetensors/9Bを表示するがtree取得が失敗しMemoryVLN学習済みcheckpointの実ファイルを確認できないためweights unknown。要再確認: HFのfiles一覧とcheckpoint内容/モデルカードを開き、同梱VGGT派生範囲と配布条件を照合。https://arxiv.org/abs/2610.18478 ; https://arxiv.org/html/2610.18478v1 ; https://github.com/ZGCA-HMI-Lab/MemVLN ; https://github.com/ZGCA-HMI-Lab/MemVLN/blob/main/CODE.md ; https://github.com/ZGCA-HMI-Lab/MemVLN/blob/main/THIRD\_PARTY\_NOTICES.md ; https://github.com/ZGCA-HMI-Lab/MemVLN/blob/main/LICENSE\_VGGT.txt ; https://huggingface.co/xiaoxiaoxiaoyyy/MemVLN

### Dual-Stream Memory for Vision-Language-Action Policies

- ID: `VLA-0202`
- Published: 2026-10-09
- Authors: Yang Wang; Ping Liu; Ruiyu Wang; Xuhua Chen; Lingfeng Zhang; Tao Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.13262) · [PDF](https://arxiv.org/pdf/2610.13262)
- Tags: dual-stream-memory, Gated-DeltaNet, execution-context, task-conditioned-retrieval, multi-scale-fusion, pi0.5, RoboMME, Piper
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

記憶依存の操作に必要な実行段階と、現在は見えない視覚証拠を別の記憶経路で扱う。Gated DeltaNetが履歴を一つのtemporal tokenへ圧縮し、task条件付きretrieverが関連frameを保持する。各frameを16個のmulti-scale spatial tokenとしてpi0.5のaction expertへ渡す。

**主な貢献**

固定幅の再帰的実行文脈と選択的な視覚履歴アクセスを統合する二段階学習を提案。原著RoboMME 16 task平均は49.22%（公開FrameSamp+Modul参照44.51%）、Piper実機4 task平均は62.5%（参照37.5%）だが、cup swap時の持続的な物体同一性追跡は未解決。

**確認記録**

- Checked: 2026-10-12 · Review: verified
- arXiv v1は2026-10-09 09:14:59 UTC、改訂なし。書誌・Sec.III–Vを選読。RoboMMEは各task/seed 50 episode、3 seed、published checkpoint aggregation参照でmatched architectural effectとは区別。実機は4 task各30 rollout、全method同じ400実演だがcheckpoint基準はtraining stepを揃えない。temporal memoryは固定幅でもspatial bankと全履歴scoringは保持frame数・prefix長とともに増える。Shellは40.0%で参照53.3%を下回り、全task改善や持続的identity追跡成功を主張しない。arXiv/HTMLに公式code/project/weights提供先を確認できずunknownを保持。論文のarXiv perpetual non-exclusive licenseを実装ライセンスと混同しない。総parameter数未確認、結果未再現。

### Recompose and Refine Latent Reasoning Flows for Vision-Language-Action Models

- ID: `VLA-0185`
- Published: 2026-10-08
- Authors: Hongyu Shi; Sen Zhao; Zuyu Zhang; Lifeng Shen; Ding Zou; Xinyu He; Xu Zhang; Qinghua Zhang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.12090)
- Tags: latent-reasoning, reasoning-reuse, multi-episode-memory, zero-shot-robustness
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

成功した潜在推論の流れを保存し、現在の状況に合う断片を複数エピソードから再構成・修正して行動expertへ渡すFlowMem。観察の蓄積だけでなく、再利用可能な推論過程を記憶する。

**主な貢献**

RoboMME Full-16で48.0%（記憶なしLaST₀は46.3%）、標準LIBERO学習後のLIBERO-Plusで77.3%（73.2%）。互換性・順序・進捗に関する記憶介入も検査した。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.12090 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.12090v1 。§3.3–3.6/4.1–4.3とTables1–2選読。RoboMMEは16課題各50固定episodeの課題macro平均、LIBERO-Plusは10,030 instanceのpooled平均。学習・記憶供給・評価episodeは分離。コード/重み/実装ライセンスの公式releaseは未確認でunknown。 PDF未取得。

### PMTRM: Pseudo-Memory Temporal Re-encoding Module for Embodied Policy Learning

- ID: `VLA-0178`
- Published: 2026-10-08
- Authors: Changchuan Yang; Haoxuan Xu; Wenbo Chen; Shuai Ren; Jianlong Zheng; Huarui Zhang; Tianfu Li; Guanzhong Tian
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.11168)
- Tags: phase-ambiguity, executed-history, supporting-method, temporal-reencoding
- Model size: 追加module: 訓練7.61M / 推論3.81M
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実行済みstate/actionの有界履歴を再encodeし、似た観察でも異なる操作phaseを区別するPMTRM。時間的heterogeneityと再構成教師を使い、既存のACT・DP・VLAのaction headを保つ。

**主な貢献**

訓練用decoderを捨て、推論時は3.81M encoderだけを使う。T=128のACT判断でRTX4090上0.42ms追加という条件付き測定と、反復操作での履歴効果を報告した。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.11168 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.11168v1 。§III-F–G/IV-A–BとTABLE V選読。総訓練module7.61Mと推論encoder3.81Mを区別。0.42msは6.8ms base ACTに対する6.2%増で、全VLA共通latencyではない。preceding executed actionのみqueueに入れ将来chunkは含めない。実機は各10rolloutでconfidence幅が広く、simulation multi-seedと証拠強度を分ける。MemoryVLAへの追加結果はaligned action stream不足で省略。コード/重み/実装ライセンス未確認。 PDF未取得。

### MIKASA-Robo-VLA: Benchmarking Memory in VLA Models for Long-Horizon Manipulation

- ID: `VLA-0192`
- Published: 2026-09-30
- Authors: Egor Cherepanov; Nikita Kachaev; Aleksandr I. Panov; Alexey K. Kovalev
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.00604) · [Code](https://github.com/CognitiveAISystems/MIKASA-Robo) · [Project](https://mikasarobo.github.io/)
- Tags: MIKASA-Robo-VLA, memory-benchmark, language-conditioned, partial-observability, information-gap, ManiSkill, RLDS, LeRobot
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

行動に必要な手掛かりが消えた後の記憶を測る、90言語条件付き操作task・10memory typeのbenchmark。80taskは記憶を必要とし、10taskは手掛かりが見えるreactive control。情報が確実に見えないintervalとepisode horizonを区別し、22,500 oracle trajectoryをRLDS/LeRobot形式で提供する。

**主な貢献**

記憶内容、遅延、観測interface、seed、成功基準を明示してVLA評価を標準化。現時点のpi0.5参照baselineはhistory/明示memoryなしの14task subset・各20episodeで平均成功0.211±0.044。全90taskの代表成績とは扱わず、Long-split低下はopen-loop chunkとmemory type構成が交絡する。

**確認記録**

- Checked: 2026-10-10 · Review: verified
- arXiv IDは2610だがsubmission history v1は2026-09-30、改訂なし。https://arxiv.org/html/2610.00604v1 の§3、§5.2、Datasheet Distributionを選択確認。公式docs/repoにVLA suiteと評価code、MIT licenseはhttps://github.com/CognitiveAISystems/MIKASA-Robo/blob/main/LICENSE で確認。weightsは未確認でunknown。dataset releaseとmodel weightsを混同しない。projectのICLR2026引用は前身MIKASA-Robo論文であり、このVLA論文のvenueとは扱わない。PDF未取得。

### Remember What You Did: Action-History Memory with Dual-Expert Denoising for Long-Horizon Vision-Language-Action Policies

- ID: `VLA-0141`
- Published: 2026-09-29
- Authors: Yaxin Zhao; Dianye Huang; Chenwei Wang; Chenguang Yang; Zhongliang Jiang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.37307) · [PDF](https://arxiv.org/pdf/2609.37307)
- Tags: ActMem-VLA, action-history, Mamba-2, dual-expert-denoising, frozen-base-policy, LIBERO-Mem
- Model size: 追加パラメータは基盤VLAの3.45%（総パラメータ数は未確認）
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ActMem-VLAは、実行済み行動の履歴をMamba-2で記憶し、軽量PreAction Expertが高ノイズ側の生成を担当した後、凍結した元のAction Expertへ途中状態を引き継ぐ。調整済み基盤VLAのVLMとAction Expertを固定し、記憶モジュールとPreAction Expertだけを学習して、観測が似る異なる作業段階の混同を抑える。

**主な貢献**

行動履歴による初期デノイジングと凍結方策による後段精密化を分離し、追加パラメータ3.45%で時間的適応を行う。シミュレーションではデモ長に基づくタスク別ステップ制限下のLIBERO-Mem 10タスクで80.8%（π0.5:65.2%、MemoryVLA:49.5%）。DOBOT Novaの4タスク各20試行ではπ0.5の35.0%から63.75%へ改善した。

**確認記録**

- Checked: 2026-10-04 · Review: needs-review
- 書誌と履歴: https://arxiv.org/abs/2609.37307 。v1は2026-09-29 11:43:19 UTC、改訂なし。方法・評価: https://arxiv.org/html/2609.37307v1 のIII節・IV-B・IV-C・IV-D。80.8%は標準600step制限の数値ではなく、デモ長95分位から作るタスク別期限での平均。標準条件では循環動作で成功でき、記憶利用を識別しにくい限界を本文が明記。実機の28.8%表記はIV-Dの35.0%→63.75%から28.8 percentage pointsと解釈し、相対改善率にはしない。部品除去の効果はタスク依存。abs/HTMLに公式公開先はない。検索で https://github.com/hit-my/PhaseVLA と https://huggingface.co/HITdongdong/ActMem-VLA を確認したが、論文著者による公式提供との結び付きを検証できないため正式URL/statusには採用せずneeds-review。候補repoの https://github.com/hit-my/PhaseVLA/blob/main/LICENSE はApache-2.0だが、本文との公式関係は未確認。候補の https://github.com/hit-my/PhaseVLA/blob/main/releases/2026-09-28/README.md とモデルカードは、修正前後の履歴勾配・タスク別plugin・探索的checkpoint選択を区別し、matching baseの公開downloadを示していない。論文CC BY-SA 4.0とコード・重みのライセンスは別。PDF URLはabsページのリンクのみ確認し、PDFを取得していない。

### Vision-Language-Action Autonomous Driving Agent with Language-based Memory

- ID: `VLA-0140`
- Published: 2026-09-29
- Authors: Kai Yan; Xiangyu Chen; Yulong Cao; Alex Naumann; Peter Karkus; Yan Wang; Jef Packer; Alex Schwing; Yuxiong Wang; Boris Ivanovic; Wenjie Luo; Marco Pavone
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.38641) · [Project](https://kaiyan289.github.io/projects/ad-memo/)
- Tags: AD-Memo, driving, language-memory, Da-Capo, semi-closed-loop-RL, supporting-foundation
- Model size: Alpamayo 2 2B VLA backbone; 8B SFT ablation
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

運転に重要な周辺物体を言語メモとして書き、後の軌跡予測と質問応答に再利用するAD-Memo。Da Capoは運転トークンへ時点別、メモへ将来依存の学習信号を割り当てる。

**主な貢献**

四方停止と一般運転の実映像クリップで軌跡品質・記憶質問応答・他モデルへのメモ移植を評価。制御入力は正解履歴を再生し、記憶だけを閉ループ化するため、実車の閉ループ走行成功や安全性能を実証した結果ではない。

**確認記録**

- Checked: 2026-10-03 · Review: verified
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2609.38641v1 の3節、4節のbaseline設定、付録D.2/Fと公式projectの評価を確認。主実験は約10秒の言語メモと2B VLA backboneで、Alpamayoのaction expertは含まない。8BはSFT追加評価。本文/公式projectに専用code・weight・実装license提供先を確認できずunknown。運転分野の支援研究として扱い、マニピュレーションへの効果は未検証。PDF未取得。

### D²-VLA: Dual-Memory Dual-Frequency Vision-Language-Action Model For Long Dynamic Manipulation

- ID: `VLA-0124`
- Published: 2026-09-28 · Updated: 2026-09-30
- Authors: Zijian Ye; Chengqi Wei; Wei Huang; Anlin Zheng; Chunyu Zou; Liangyu Wu; Zikang Zhao; Zhenjie Peng; Yushuo Yang; Shuman Zhao; Zhongrui Wang; Xiaojuan Qi
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.34792)
- Tags: dual-memory, kv-cache, multi-rate, dynamic-manipulation
- Model size: PaliGemma-3B backbone; total unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

過去の視覚情報を保持しながら動く物体へ素早く反応するD²-VLA。VLMと行動専門家に別々の履歴KV参照を持たせ、低頻度VLM更新の間は新しい視覚特徴で行動条件を補正する。

**主な貢献**

ブロック単位の因果KV再利用と非対称な二重記憶、異なる更新周期の制御を統合。過去の視覚手掛かりと動的操作を要するDOMINO-Longを導入。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 and v2 exact dates verified; one identity, not two additions. Primary HTML https://arxiv.org/html/2609.34792v2 links https://github.com/CVMI-Lab/DMDF-VLA; repository currently shows Readme.md and images only, so actual implementation, code license and weights remain unknown. Linked project on zijianyy.github.io failed to fetch; exact project path not recorded. Backbone stated in §5.1; total parameters not verified. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### MemBodied: Recurrent Associative Memory for Vision-Language-Action Models

- ID: `VLA-0130`
- Published: 2026-09-23
- Authors: Tej Deep Pala; Navonil Majumder; Bryce Goh; Raphael Yee; Jianfei Yang; Liming Chen; Soujanya Poria
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.28256) · [Code](https://github.com/declare-lab/MemBodied) · [Project](https://declare-lab.github.io/MemBodied/)
- Tags: associative-memory, episodic-anchor, recurrent, partial-observability
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

エピソードの初期場面を保持するアンカーと、行動後の結果を書き込む連想記憶をVLAへ追加するMemBodied。過去画像列を無制限に入力せず、固定サイズの状態から行動を生成する。

**主な貢献**

層別の連想読み出しと遅延した遷移条件付き書き込みにより、履歴依存の操作を支援。5RMBenchタスクで平均成功率50%を報告し、記憶の構成を比較。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv submission history shows v1 only on 2026-09-23, despite secondary indexing timestamps on Sep 24; do not treat indexing as revision. Official project and implementation verified. https://github.com/declare-lab/MemBodied/blob/main/LICENSE is Apache 2.0; vendored components retain their licenses. README explicitly says trained checkpoints are not bundled; no public weight download verified, so weights unknown. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation

- ID: `VLA-0116`
- Published: 2025-08-26 · Updated: 2026-01-30
- Authors: Hao Shi; Bin Xie; Yingfei Liu; Lin Sun; Fengrong Liu; Tiancai Wang; Erjin Zhou; Haoqiang Fan; Xiangyu Zhang; Gao Huang
- Venue: ICLR 2026
- Links: [Paper](https://arxiv.org/abs/2508.19236) · [PDF](https://arxiv.org/pdf/2508.19236) · [Code](https://github.com/shihao1895/MemoryVLA) · [Project](https://shihao1895.github.io/MemoryVLA)
- Tags: MemoryVLA, working-memory, episodic-memory, temporal-context, long-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / available / unspecified

**概要（日本語）**

現在観測の知覚・認知トークンをworking memoryとし、過去の低レベル詳細と意味情報をmemory bankへ保持するVLA。必要な記憶の検索・融合・重複統合を行い、記憶条件付き拡散行動生成で長期操作を評価した。

**主な貢献**

Perceptual-Cognitive Memory Bankとworking-memory検索を接続し、現在フレームだけでは解けない時間依存操作へ対応。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。実装とモデルcollectionを確認。2026-10-01時点で公開リポジトリrootにLICENSEなし、GitHub license=null。ライセンス未指定のためopen\_sourceはunknown。https://huggingface.co/collections/shihao1895/memoryvla
