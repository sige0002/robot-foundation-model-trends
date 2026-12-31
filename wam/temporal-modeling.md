<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# WAM · World / Action Models / temporal-modeling

[← wam](README.md) · [CSV master](../papers.csv)

55 records · Published date 降順（同日 ID 降順）

### Successor Targets for Representation Alignment in Decoder-Free World Models

- ID: `WAM-0444`
- Published: 2026-12-30
- Authors: Zeqiang Zhang; Zhao Yang; Fabian Wurzberger; Vincent François-Lavet; Arne Peter Raulf; Daniel Alexander Braun
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48464) · [PDF](https://arxiv.org/pdf/2612.48464)
- Tags: STREAM, successor-alignment, slow-context, RSSM
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

一時点の表現一致の代わりに割引した後続表現を学習目標にし、即時制御と緩慢な隠れ状態用の潜在streamを分ける。

**主な貢献**

割引係数0でR2-Dreamerの瞬時目標、極限1でSlow Feature Analysis型の目標。slow-context DMCとMeta-Worldで比較、標準環境でもR2-Dreamerに近い。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### TideWAM: A Lightweight World-Action Model with Dynamic Memory Routing for Robotic Manipulation

- ID: `WAM-0437`
- Published: 2026-12-30
- Authors: Wanruo Zhang; Minyang Li; Zhiwei Yang; Xiao Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47704) · [PDF](https://arxiv.org/pdf/2612.47704)
- Tags: TideWAM, memory-routing, KV-cache, edge, RMBench
- Model size: 1.0B (excludes offline feature extractors)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

過去特徴を再符号化せずにキャッシュし、空間参照・過去の相互作用・予測変化を別々のattentionで取得する軽量WAM。

**主な貢献**

1B（オフライン特徴抽出器除外）でRMBench9タスク85.56%、RT clean83.12%。実機PiPER3タスク51/60、2タスクの再計画待ち平均118.5ms。履歴なし56.78%、単一ゲート75.00%。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。 HTML表I–IV確認。公開済み事前学習付き・副タスクlabels付きの比較と同条件の学習規模を混同しない。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### MemAnchor: Memory-Anchored Denoising for Video World Models

- ID: `WAM-0393`
- Published: 2026-12-24
- Authors: Yunyi Chen; Yiyan Xu; Xingrui Wang; Jiahao Wang; Hansheng Zeng; Alan Yuille; Yu-Cheng Chou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40151) · [PDF](https://arxiv.org/pdf/2612.40151)
- Tags: MemAnchor, video-world-model, memory, latent-denoising, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

既観測視点を深度とカメラ姿勢に基づき再投影し、3D点記憶で不足を埋めて対象視点の潜在キャンバスを構成。

**主な貢献**

denoising初期に記憶とノイズ水準を揃えて部分領域を固定し、後半の生成自由度を残す。再訪整合性をMINDで比較、直接ロボット方策ではない。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### WorldShop: Training-Free Scene Editing for Interactive World Models

- ID: `WAM-0391`
- Published: 2026-12-24
- Authors: Kiymet Akdemir; Yusuf Dalva; Pinar Yanardag
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41455) · [PDF](https://arxiv.org/pdf/2612.41455)
- Tags: WorldShop, interactive-world-model, memory-editing, panorama, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

対話型動画世界モデルの観測履歴を編集インターフェースにし、重複視点をパノラマへ投影・編集して保持する潜在記憶間で同期する。

**主な貢献**

再学習なしで既生成場面への物体差替え・挿入・削除を後続の生成へ持続させる。画像の編集成功を評価し物理接触・制御性能とは別。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Strongly Language-Centric Causal World Models

- ID: `WAM-0390`
- Published: 2026-12-24
- Authors: Shengqu Cai; Jiuhai Chen; Zhiyang Xu; Hansheng Chen; Boyang Deng; Ceyuan Yang; Zhengzhong Liu; Lvmin Zhang; Maneesh Agrawala; Leonidas Guibas; Gordon Wetzstein
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41447) · [PDF](https://arxiv.org/pdf/2612.41447) · [Project](https://primecai.github.io/lcwm/)
- Tags: language-centric, causal-world-model, video-renderer, dense-state, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

数フレームごとに言語モデルで密な状態描写を更新し、テキストが表現できない部分を動画生成器で補う世界モデル。

**主な貢献**

言語と動画を共通履歴で共同訓練し、細粒度の言語遷移を長期生成の安定性・記憶に活用。直接ロボット制御の実証ではない。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。公式projectリンク到達。案内するGitHub https://github.com/primecai/LCWM はREADMEのみ確認、公開実装・重み・実装ライセンス未確認。

### R3M-WAM: Rethinking End-to-End Memory Supervision for History-Dependent Robotic Manipulation

- ID: `WAM-0383`
- Published: 2026-12-24
- Authors: Yiqi Deng; Jiafeng Xu; Haoming Xu; Xiaowen Chang; Xiurui Guo; Yaqing Xu; Hao Dong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40741) · [PDF](https://arxiv.org/pdf/2612.40741)
- Tags: R3M-WAM, recurrent-memory, partial-observability, latent-action, auxiliary-supervision
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

履歴によって同じ観測でも異なる行動が必要な問題に対し、チャンク境界で固定サイズの再帰状態を更新し、補助予測器で意思決定用記憶を学習する。

**主な貢献**

単なる動作denoisingだけでなく潜在動作と未来特徴の予測を補助教師にする軽量記憶適応。既存VLA/WAMへの一段階後学習とシミュレーション・実機評価。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML表1–6・Appendix A: LaWAM interface継承、9個のタスク別GRU 66.6%と共同Mamba2 61.1%は学習条件異なる。Put Back Block同10k設定でmemoryへの動作のみ勾配27%、予測のみ100%、両方100%（非memory部は常に全損失）。実機紙抜出LaWAM33/56 vs55/56、同データ・更新数だがサンプリング相違。

### SolarWM-Lite: Less Is More for Interactive World Models

- ID: `WAM-0377`
- Published: 2026-12-23
- Authors: Junchao Huang; Shengju Qian; Zixin Zhang; Zhuoran Zhao; Guian Fang; Dongyue Lu; Xinye Li; Yue Su; Xianghao Kong; Yihua Du; Zhuotao Tian; Xinting Hu; Shaoshuai Shi; Xin WANG; Li Jiang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39765) · [PDF](https://arxiv.org/pdf/2612.39765)
- Tags: SolarWM-Lite, video-world-model, LoRA, distillation
- Model size: 33B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

少数の選別動画で因果動画モデルを学習し、教師強制モデルのLoRAを蒸留済み4ステップ生成器へ転用し機能追加する。

**主な貢献**

約143万クリップ中67kを使い、著者条件で双方向適応のFVD23%低下。記憶LoRAの長期生成評価はロボット制御評価ではない。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Control Delayed, Not Denied: Low-Latency Video World Models with Speculative Camera Conditioning and Late-Arrival Correction

- ID: `WAM-0376`
- Published: 2026-12-23
- Authors: Haolin Lu; Yanni Zhang; Jinxu Xiang; Hanlei Guo; Haodong Li; Alan Zhao; Ran Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38546) · [PDF](https://arxiv.org/pdf/2612.38546)
- Tags: speculative-camera-conditioning, video-world-model, late-correction, latency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

カメラ入力の到着を待たず予測入力で動画生成を始め、実際の入力が届いた時点で中間潜在をワープ・修正する。

**主な貢献**

Self-ForcingとRolling-Forcingへの適用で入力から潜在までの遅延1.65倍・6.01倍高速化と報告。映像生成評価でありロボット制御性能ではない。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Spectral Latent World Models for Cadence-Flexible Planning

- ID: `WAM-0367`
- Published: 2026-12-22
- Authors: Manoj Alwani; Baishali Chaudhury; Himanshu Sharma; Chun-Hao Liu; Jae Oh Woo; Sungmin Hong; Divya Bhargavi
- Venue: NeurIPS 2026 Workshop
- Links: [Paper](https://arxiv.org/abs/2612.37900) · [PDF](https://arxiv.org/pdf/2612.37900)
- Tags: Spectral-WM, DCT, latent-planning, replanning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

時間格子上で学習した潜在世界モデルを任意の観測間隔から使うため、未来潜在系列を離散コサイン変換の係数として一括予測する。

**主な貢献**

細粒度再計画で自己回帰型より平均5.8ポイント高い成功率。一方、同じ幹の直接予測＋線形補間と成功率は同等であり、DCT固有の改善と一括予測の効果を区別する。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。HTMLの関連する手法・評価箇所を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML §3・Appendices E/F/J表3–6: 同一トランクDirectの線形補間はDCTの成功を同程度に保持し、予測誤差では有利。3.6倍はA10GでのCEM最適化ループ（画像encoderを除外）。

### State-Readout Decoupling for Latent World Models

- ID: `WAM-0358`
- Published: 2026-12-22
- Authors: Xianxin Lai; Ziyi Ding; Weiyu Chen; Xiao-Ping Zhang; Jiayu Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36436) · [PDF](https://arxiv.org/pdf/2612.36436)
- Tags: SRD, recurrent-hidden-state, LeWM, PLDM, efficient-rollout
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

予測潜在を次の予測入力とする自己回帰を避け、GRU内部状態の軌跡を進めて各時刻の未来潜在を共有readoutから取り出す。

**主な貢献**

LeWM・PLDMを用いた4視覚目標到達課題で8条件中7条件の平均成功を改善、予測器パラメータ53–58%減・平均評価時間44%減と報告。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 公開HTMLを取得し、関連する手法・評価記述を照合。全比較の追試なし。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Visual Memory as Evidence: Persistent Task-State Reasoning in World-Action Models

- ID: `WAM-0357`
- Published: 2026-12-22
- Authors: Junjie Gao; Zixuan Zhang; Zhonghua Wu; Siyuan Song; Zengrong Lin; Jiaxin Liu; Qingyi Tao; Yicheng Wu; Wen Nuan; Chen Change Loy; Mir Feroskhan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36341) · [PDF](https://arxiv.org/pdf/2612.36341)
- Tags: State-WAM, persistent-task-state, visual-memory, recurrent-reasoner
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

履歴画像の保持とタスク状態の持続的更新を区別し、過去の視覚証拠を統合する再帰的な状態推論器を備える。

**主な貢献**

RoboMME平均53.75%（RTP48.63%、再帰経路なし41.58%）、実機4タスク平均61.7%と報告。履歴KVと構造化状態監督を動作生成へ接続。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### REARVIEW: A Memory-Augmented World-Action Model with Key-Moment Lookahead for Humanoid Whole-Body Manipulation

- ID: `WAM-0354`
- Published: 2026-12-21
- Authors: Xinyuan Lv; Zhen Zhao; Bowei Zhang; Shuanghao Bai; Xinhua Wang; Shufang Zhang; Jian Tang; Lei Sun; Zhengping Che
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.35153) · [PDF](https://arxiv.org/pdf/2612.35153) · [Project](https://theia0001.github.io/rearview/)
- Tags: REARVIEW, memory-slots, asynchronous
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

固定個数の履歴スロットを更新し、未来世界モデルから選んだ一つの重要潜在時点を低頻度で政策へ渡す。

**主な貢献**

履歴の保持・未来フレーム選択を行動損失で学び、全身操作の段階達成スコアを最強比較先より24.3ポイント改善と報告。完全成功率ではない。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 公式サイトへの到達を確認。

### CadenceKV: Efficient Long-Horizon Robotic World Modeling via Predictive KV Cache Offloading

- ID: `WAM-0344`
- Published: 2026-12-19
- Authors: Yangming Zhang; Siyi Wu; Yuanbin Man; Miao Yin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.31771) · [PDF](https://arxiv.org/pdf/2612.31771)
- Tags: CadenceKV, KV-cache, offloading
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動画拡散世界モデルの履歴KVをホストへ退避し、前チャンクと層内の推定から必要な履歴を先読みする。

**主な貢献**

34秒のMiniWorldロールアウトで長窓比1.90倍、RoboTwinでLingBot-VAの履歴KVピークGPUメモリ64%削減と同程度の成功を報告。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Propagation-Aware Roll-in Training for Long-Horizon World Model Prediction

- ID: `WAM-0342`
- Published: 2026-12-18
- Authors: Yunxuan Fang; Zeshan Ma; Yangyang Zuo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30937) · [PDF](https://arxiv.org/pdf/2612.30937)
- Tags: roll-in-training, error-propagation, latent-dynamics
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

世界モデルの反復予測で、新たに生じる誤差と既存誤差の伝播を区別する。

**主な貢献**

凍結参照モデルの予測状態をロールイン入力に追加する。HalfCheetah 8対では伝播MSEが7シードで低下したが、50ステップNRMSEの区間はゼロを含む。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### Solis: Streaming Unified World Models for Robotic Interaction

- ID: `WAM-0339`
- Published: 2026-12-18
- Authors: Chenming Zhang; Wenzhao Zheng; Ruiqi Song; Ruilin Wang; Long Chen; Nanning Zheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30630) · [PDF](https://arxiv.org/pdf/2612.30630) · [Code](https://github.com/solis-robotics/Solis) · [Project](https://solis-robotics.github.io/)
- Tags: rolling-diffusion, streaming, value-prediction
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

観測、行動、進捗由来の価値を単一の動画拡散モデルで学習し、計画や評価にも使う。

**主な貢献**

先頭チャンクだけを実行可能にし、後続チャンクは部分的なノイズを残して新観測反映後も再利用。LIBERO平均98.4%はベンチマーク別事後学習後。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 12月21日作成の著者GitHubにモデル・ローリングサンプラ実装を確認。READMEのWan/DiffSynth上流ライセンスはSolis本体と区別。本体の適用条件や学習済み重み未確認。

### SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation

- ID: `WAM-0322`
- Published: 2026-12-17
- Authors: Hao Chen; Guodong Lv; Kewei Zhang; Wenbo Huang; Yintianrun Zhang; Daquan Zhou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29342) · [PDF](https://arxiv.org/pdf/2612.29342) · [Code](https://github.com/DAGroup-PKU/SwiftWAM) · [Project](https://dagroup-pku.github.io/SwiftWAM/)
- Tags: SwiftWAM, rolling-denoising, multi-horizon, IDM, RoboTwin, real-robot
- Model size: 0.63B deployed Async; 0.85B LIBERO variant
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

凍結した小型視覚特徴上で近い未来は密に、遠い未来は疎に予測するロボット世界モデル。近未来だけを言語入力のない逆動力学モデルに渡す。

**主な貢献**

ローリング予測で意思決定ごとに世界モデルを1回評価する。RoboTwin 2.0 C2Rで平均78.73%。実機双腕では0.63Bの非同期版をRTX 4090で閉ループ15〜30 Hzと報告。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–5、表1・5。実機の周波数は著者構成で、シミュレーション成功率と別。公式GitHubのコードとLICENSE、およびモデルカードMIT・非ゲートのLIBERO/RoboTwin .ptファイルを確認: https://huggingface.co/Laplx/SwiftWAM 。重み未ダウンロード。 実装ライセンス: MIT, https://github.com/DAGroup-PKU/SwiftWAM/blob/main/LICENSE。

### RoboForcing: Streaming Action-Conditioned World Models across Embodiments

- ID: `WAM-0318`
- Published: 2026-12-17
- Authors: Runjia Qian; Yunhan Zhou; Fan Wu; Jiaxing Li; Fan Xie; Zile Wang; Guanjie Chen; Kai Zou; Yaokun Li; Zidong Wang; Jihai Zhang; Yunyi Li; Xingyu Lai; Bolun Wang; Zexiang Liu; Yuzhong Wu; Fei Kang; Mengyin An; Hua Xue; Boyi Jiang; Yaohui Wang; Yang Liu; Yangguang Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28590) · [PDF](https://arxiv.org/pdf/2612.28590) · [Code](https://github.com/UNIA0735/roboforcing-code) · [Project](https://unia0735.github.io/roboforcing/)
- Tags: RoboForcing, action-conditioned-video, cross-embodiment, streaming, MoE
- Model size: 30B total; 2.9B active/token
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

人手とロボット把持部のキーポイントを画像上の軌跡に揃え、統一した入力で将来映像を逐次生成する。

**主な貢献**

ブロック因果の動画モデルを一貫性蒸留と自己ロールアウトで4ステップ化。人とロボットを含む99の保持例で40ステップ教師比PSNR中央値+0.45 dB。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §3–4、公式プロジェクト、GitHub推論コード、非ゲートの6 safetensorsシャードとインデックスを確認: https://huggingface.co/rickchains/RoboForcing 。重みライセンスはコードと別で未確認。映像予測の比較で、実ロボットの制御成功を直接測定していない。 実装ライセンス: Apache-2.0, https://github.com/UNIA0735/roboforcing-code/blob/main/LICENSE。

### EtherWM: Large Video Models for Minute-Long Robot World Modeling

- ID: `WAM-0308`
- Published: 2026-12-16 · Updated: 2026-12-17
- Authors: Shiqin Nie; Junyu Wu; Youyi Kou; Xiang Liu; Brian Qiu; Yinchen Tian; Baohua Yin; Jiajun Liu; Jingheng Ma; Shiji Zhou; Guocai Yao; Zhiwei Yu; Pengwei Wang; Zeyu Zhang; Zhaoxin Fan; Mengdi Xu; Miao Liu; TieLin Shi; Sen Cui; Changshui Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26939) · [PDF](https://arxiv.org/pdf/2612.26939) · [Project](https://etherwm.github.io/)
- Tags: EtherWM, long-horizon, action-conditioned-video, video-diffusion, trajectory-reranking
- Model size: 33B (MiniMax-H3 backbone)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結したMiniMax-H3をロボットの実行軌道に条件付け、視覚履歴と行動から予測した潜在遷移で動画生成の流れを補正する。短期参照と長期アーカイブを自己回帰チャンク間で共有する。

**主な貢献**

Motion Towerの遷移予測と動画モデルの推定が食い違うときに補正を適用。DROID/AgiBotの保持データ200エピソードの90〜110秒区間でPSNR 20.2 dB、MiniWorldは17.6 dB。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1の初稿・書誌と本文を確認。本文のモデル構成・ロングホライズン評価を確認。33BはMiniMax-H3バックボーンの規模。公式ページのコード・チェックポイント欄はTODO、公開実体・実装ライセンス未確認。 arXiv v2の要旨と評価節・図8でAgiBot G2の単視点WorldOracle-Core 81.79と、全エピソードを対象とするLong 74.40（比較先Pelican-Sim 2.0は78.73と69.74）を確認。動画予測スコアで実機のタスク成功率とは異なる。公式サイトのコード・重みは引き続きTODO。

### Characterizing Responsiveness in Interactive World Model Serving

- ID: `WAM-0301`
- Published: 2026-12-16
- Authors: Jimin Lee; Sanghyeon Lee; Hongbeen Kim; Jaehyuk Huh
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.25931) · [PDF](https://arxiv.org/pdf/2612.25931)
- Tags: interactive-world-model, action-to-frame-latency, chunking, serving, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

対話的な動画世界モデルで、フレーム生成速度と入力が映像に反映されるまでの待ち時間を分けて測る。

**主な貢献**

H100上の4モデルでチャンク境界待ち・生成・デコードを切り分け、チャンク短縮とGPU分担のトレードオフを整理。実機の制御周期は測っていない。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1書誌・要旨。対象は動画世界モデルの配信計測であり、ロボット方策の成功率比較ではない。計測実装・重み・実装ライセンスは未確認。

### When to Observe Again: Adaptive Execution Horizons for World Action Models

- ID: `WAM-0298`
- Published: 2026-12-15
- Authors: Xinyu Shao; Xiu Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24268) · [PDF](https://arxiv.org/pdf/2612.24268)
- Tags: WM-Horizon, adaptive-execution-horizon, action-chunking, attention, reobservation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動チャンク内で現在の観測トークンと未来予測トークンへの注意の比を使い、再観測までに何ステップ実行するかを既存WAMの再学習なしに調節する。

**主な貢献**

固定16ステップに対して、MotusのRoboTwin代表15課題では80.53%から89.22%（全50課題では+1.20ポイント）、実機3課題計60試行では37成功から51成功。Cosmos-PolicyのRoboCasaは67.50%から75.25%で、方策呼出回数29.5%減と論文が報告。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 手法§4・実験§5（実機表6）を確認。引用した基盤方策の公開とWM-Horizon実装の公開は別。実装・重み・ライセンス未確認。

### DuplexWAM: Memory Deserves Its Own Expert in World Action Models

- ID: `WAM-0290`
- Published: 2026-12-13 · Updated: 2026-12-26
- Authors: Xinyu Wang; Yuzhuo Chen; Huafeng Shi; Yucheng Wang; Ruicheng Zhang; Zexuan Yan; Yinhan Zhang; Jiahang Tu; Yikun Miao; Songlin Tang; Yulong Xu; Teng Xi; Guoxin Zhang; Pengfei Wan; Yue Ma
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.20826) · [PDF](https://arxiv.org/pdf/2612.20826)
- Tags: DuplexWAM, memory-expert, KV-cache
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

直近の動画を扱う枝とは別に、初期・直近の高解像度フレームと途中の圧縮キーフレーム・テキストを読む記憶枝を設ける。

**主な貢献**

記憶枝がノイズ付きトークンを参照しない設計で、再計画ごとに計算した記憶のキー・値を全デノイズ段で再利用する。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 2026-12-29再確認: v2要旨・改訂日確認。現行要旨でRMBench共学習Avg-9 72.6%、Fast-WAM-J比64.6ポイント、実機85%と報告。詳細条件は未再検証。

### WorldMemory: Unifying Recall and Prediction in World Action Models

- ID: `WAM-0276`
- Published: 2026-12-11 · Updated: 2026-12-14
- Authors: Jiahao Liu; Yupeng Zheng; Chaoyue Li; Yuhang Zheng; Zhongpu Xia; Haoran Li; Dongbin Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18403) · [PDF](https://arxiv.org/pdf/2612.18403) · [Code](https://github.com/liujiahao2077/WorldMemory) · [Project](https://worldmemory-anonymous.github.io/)
- Tags: WorldMemory, recurrent-memory, retrospective-supervision
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

世界モデルが観測ごとに固定個数の記憶トークンを更新する。未来の予測と過去の複数時点の動画再構成を同じ記憶から学び、記憶を要する操作で評価した。

**主な貢献**

過去の再構成を記憶更新への直接の教師信号にし、推論時の履歴入力を固定長にする。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 実装LICENSEはApache-2.0。重みは未確認。 https://github.com/liujiahao2077/WorldMemory/blob/main/LICENSE arXiv v2の改訂を確認。比較した本文では導入の説明が改稿され、主要手法と主要成功率に変更は見当たらない。公式実装の12/14更新は論文引用の追加。

### Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead

- ID: `WAM-0268`
- Published: 2026-12-10
- Authors: Jessica Bader; Mateusz Pach; Serge Belongie; Bartosz ZieliÅski; Dawid Rymarczyk
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17284) · [PDF](https://arxiv.org/pdf/2612.17284) · [Code](https://github.com/gmum/aot-cheat)
- Tags: arrow-of-time, codec-shortcut, video-evaluation, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

動画の時間方向を判別できるように見える世界モデルでも、圧縮由来の非対称な痕跡を利用している可能性を評価する。

**主な貢献**

COCOCHAOSと圧縮手掛かりを除いたAoT評価を使って、映像の意味とコーデック由来の手掛かりを比較する。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–7・公式リポジトリの実装ディレクトリ確認。ロボット行動成功の検証ではない。公開データと重みを区別。公開実験コードを確認。実装ライセンスの明示は確認できず。

### Learning Latent Skills for Hierarchical World Models

- ID: `WAM-0263`
- Published: 2026-12-10
- Authors: Muyang Lyu; Tianqiu Zhang; Fang Fang; Si Wu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16244) · [PDF](https://arxiv.org/pdf/2612.16244)
- Tags: WISH, latent-skills, actionless-video, hierarchical-generation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動ラベルのない動画から得た短期潜在行動と長期指示を対応づけ、潜在スキルを使って動画を生成する階層世界モデル。

**主な貢献**

下位の潜在行動列を読むエンコーダと上位の指示条件付き方策を揃え、可変区間の分割とスキル表現を同時に学ぶ。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–4確認。人からロボットへの動画転移と下流方策は著者のデータ条件下。実装・重み未確認。

### Atom-0.5: Continual Pretraining of World Action Models from Human Egocentric and Robot Data

- ID: `WAM-0261`
- Published: 2026-12-09
- Authors: Xiaoquan Sun; Dongchen Zheng; Junyang Zheng; Xinyu Tong; Can Chen; Jiayu Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.15177) · [PDF](https://arxiv.org/pdf/2612.15177)
- Tags: continual-pretraining, egocentric-video, data-curation, progress-supervision
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人の一人称映像・実機・シミュレーションから約6,100時間を選別し、2段階でWAMを継続事前学習する。

**主な貢献**

過去データを各段階に再投入し、サブタスクの記憶と進捗予測を付加。時間反転の補助データで進捗と単純な時刻の一致を崩す。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML手法。参照データセットの公開と本モデルの重み公開は別。

### LeapBot-CE: Learning Cloud-Edge Interfaces for Asynchronous World Action Models

- ID: `WAM-0248`
- Published: 2026-12-08 · Updated: 2026-12-18
- Authors: Daojie Peng; Pei Liu; Nan Zheng; Zheng Li; Lang Zhang; Mingyue Feng; Yaonong Wang; Jun Ma
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.13438) · [PDF](https://arxiv.org/pdf/2612.13438) · [Code](https://github.com/LeapWM/leapbot-ce) · [Project](https://daojiepeng.github.io/LeapBot-CE)
- Tags: cloud-edge, asynchronous, planning-token, stale-conditioning, latency
- Model size: 5B（クラウド）; 1.02B（エッジ行動エキスパート）
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

クラウドの動画モデルの中間特徴を圧縮して送り、エッジ側が最新の画像・身体状態を加えて行動を出す。古い特徴も同じ現在観測・正解行動と組み合わせて訓練する。

**主な貢献**

LIBERO評価で動的プラン伝送量36.1 MB→0.34 MB。40ステップ遅延窓の成績はシミュレーション、RTX 4090D・Jetson AGX Orinによるプロファイルとは区別。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公開実装はMIT（https://github.com/LeapWM/leapbot-ce/blob/main/LICENSE）。 公式の https://huggingface.co/DaojiePENG/leapbot-ce-libero と https://huggingface.co/DaojiePENG/leapbot-ce-robotwin2 にそれぞれ学習済みパラメータの .pt とMITのモデルカード表示を確認。READMEの記載では全バックボーンの単体重みではない。 v2の履歴と本文差分を確認。要旨と主要成績は同じで本文の重複したハードウェア記述等を整理。

### MemE-WAM: Memory-Efficient World Action Models with Multiscale Context and Latent Transition Supervision

- ID: `WAM-0217`
- Published: 2026-12-02
- Authors: Wang, Mingxin; Wang, Enyi; Wang, Yikun; Wu, Haoning; Xu, Chuxi; Jing, Bowen; Qian, Bin; Hu, Yingdong; Wang, Yan; Liu, Houde
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.03426) · [PDF](https://arxiv.org/pdf/2612.03426) · [Project](https://thu-wangmx.github.io/MemE-WAM/)
- Tags: multiscale-memory, latent-transition, long-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

直近の画像は高い時間・空間解像度で保持し、遠い履歴ほど圧縮する記憶付きWAM。RMBench、RoboMMEおよび実機操作で評価した。

**主な貢献**

潜在行動による過去・未来の遷移予測を学習時だけ要求し、圧縮した履歴に動作情報を保持させる。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。著者リンク先GitHubはプロジェクトサイトのファイルのみ確認し、学習実装・重みは未確認。

### Streaming Visual Memory for Generative World-Action Models

- ID: `WAM-0203`
- Published: 2026-11-30
- Authors: Shizhuo Zhang; Jiajun Wen; Yuanpeng He; Hao Tang; Fan He; Liang Chai; Hao Wang; Zhiliang Chen; Yifan Zhao; Yuchen Liu; Huixin Zhang; Jianhua Han; Hang Xu; Xiaodan Liang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.40433) · [PDF](https://arxiv.org/pdf/2611.40433)
- Tags: streaming-memory, gated-delta-rule, fixed-size-state, ewam
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

過去の視覚観測を固定長状態に圧縮し、現在の視点から読み出して生成型WAMに渡す。記憶を要するRoboDojoの6課題で比較。

**主な貢献**

新着フレームのみで状態を更新し、読み出した記憶トークンを同じ推論要求内の全デノイズ反復で再利用する。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML手法確認。著者評価では30K更新のEWAMベースで履歴なし7.7%とストリーミング21.3%。コード・重み未確認。

### SReWAM: JEPA-Written TTT-Memory for One-Step World-Action Models

- ID: `WAM-0194`
- Published: 2026-11-27 · Updated: 2026-12-19
- Authors: Hang Yu; Wenrui Bao; Kunyang Li; Anh Dao; Yuzhang Shang; Mubarak Shah
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.36798) · [PDF](https://arxiv.org/pdf/2611.36798) · [Code](https://github.com/HangyuDemo/SReWAM)
- Tags: SReWAM, V-JEPA, test-time-training, one-step-policy
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unavailable / open-source

**概要（日本語）**

観測履歴をフレーム列ではなく更新可能な高速重みに保持し、1ステップの行動生成に条件として加える。LIBERO-Plusと単一の実機操作タスクで評価した。

**主な貢献**

V-JEPA特徴から直接メモリを書き込み、選択した行動エキスパート層で読み出すことで追加パラメータを抑える。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- 一次資料arXiv v1の書誌・日時と要旨を確認。 公開HTMLの本文を確認できなかったため、要旨の範囲で記述。 確認した論文・公式案内の範囲で実装・重み・実装ライセンス未確認。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 v2公開実装（PyTorch・JAX、MIT: https://github.com/HangyuDemo/SReWAM/blob/main/LICENSE）を確認。READMEが本手法の学習済み重みを配布していないと明記。上流JEPA-WAM重みとは区別。

### Imagination Needs the Right History: World-Action Models versus VLAs for Long-Horizon Dexterous Bimanual Manipulation

- ID: `WAM-0193`
- Published: 2026-11-27
- Authors: Ji Pei
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.37173) · [PDF](https://arxiv.org/pdf/2611.37173)
- Tags: bimanual, latency, history-ablation, action-chunking
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同一実演データと動作空間で学習したVLAと動画拡散WAMを、双腕の長期操作における保留データ上で比較する。閉ループ実機比較は提案段階。

**主な貢献**

密な視覚履歴で見られたWAMの誤差上の利点が単一フレーム条件で失われ、実測遅延を反映したオフライン採点ではVLAが優位になることを報告する。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 §III–VI。データを保持したオフライン評価と実機プロトコルを区別。 確認した論文・公式案内の範囲で実装・重み・実装ライセンス未確認。

### Endogenous and Exogenous Memory for World Action Models

- ID: `WAM-0197`
- Published: 2026-11-26
- Authors: Zerui Gong; Marina Barannikov; Zhonghua Wu; Shanshan Lu; Junjie Gao; Zhe Yang; Jinglin He; Quanzhou Li; Weijie Qiao; Qinyue Li; Qingyi Tao; Chen Change Loy
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.35690) · [PDF](https://arxiv.org/pdf/2611.35690) · [Project](https://pawteam-eai.github.io/em-wam/)
- Tags: EM-WAM, endogenous-memory, surprise, RMBench-Dynamic
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

WAMの動画エキスパートから、目標に沿った進捗を表す記憶と、一時的な予期しない事象の記憶を構成する。双腕の記憶ベンチマークと実機で評価した。

**主な貢献**

状態更新スコアによるフレーム選別と、予想外の事象の記録による行動調整を分け、観測から消えた事象にも対応する。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 著者GitHubはREADMEと資料のみでコード・モデル公開は予定と記載。公式Hugging Faceコレクションに公開重み項目なし: https://github.com/PAWTeam-EAI/em-wam 。

### M²-WAM: Efficient Hierarchical Memory Across Modalities and Timescales for World-Action Models

- ID: `WAM-0174`
- Published: 2026-11-25
- Authors: Zhang, Xiaopeng; Yuan, Weiqi; Zhu, Xin; Huang, Jiaxi; Hu, Yueqi; Zhang, Yin; Yao, Jian; Li, Yanjie
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33710) · [PDF](https://arxiv.org/pdf/2611.33710)
- Tags: hierarchical-memory, action-history, long-horizon, MIKASA-Robo
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

長期操作に必要な視覚・行動履歴を別々に整理し、短期の詳細を残しながら長期記憶のサイズを抑える。

**主な貢献**

最近の視覚観測を密に保持し、追い出した項目を固定サイズ連想メモリへ反映する。実行済み行動の時系列記憶も層ごとに読ませる。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 要旨・手法。記憶容量の記述はオンライン記憶部分に関するもの。MIKASA-Robo・RMBenchと実機3タスクは著者評価。コード・重み未確認。

### SANA-Robot: Efficient World Action Model with Hybrid Memory

- ID: `WAM-0164`
- Published: 2026-11-21
- Authors: Yuyang Zhao; Zekai Li; Yicheng Pan; Jiaming Tang; Zhuoyang Zhang; Jiaxu Xing; Moritz Reuss; Quanquan Peng; Junsong Chen; Enze Xie; Zhijian Liu; Song Han
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.28943) · [PDF](https://arxiv.org/pdf/2611.28943) · [Code](https://github.com/NVlabs/Sana/tree/robot) · [Project](https://nvlabs.github.io/Sana/Robot/)
- Tags: SANA-Robot, hybrid-memory, edge-inference, async-control, quantization
- Model size: 4.5B
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

将来映像と行動を統合する4.5B WAM。短期の明示キャッシュと長期の圧縮状態を組み合わせ、非同期実行により長い操作履歴を利用する。

**主な貢献**

線形注意の履歴と局所注意を併用し、制御中の待機を短縮。30 Hz非同期制御と、RTX 5090のチャンク推論115 ms（NVFP4）は別の指標。

**確認記録**

- Checked: 2026-11-25 · Review: verified
- 論文・公式プロジェクトとrobotブランチの推論・微調整コードを確認。コードApache-2.0: https://github.com/NVlabs/Sana/blob/robot/LICENSE 。公式PretrainとRoboTwin2.0重みカードはApache-2.0、VAE・テキストエンコーダは別取得・別条件: https://huggingface.co/Efficient-Large-Model/SANA-Robot-AR-Pretrain ; https://huggingface.co/Efficient-Large-Model/SANA-Robot-AR-RoboTwin2.0 。重み未取得。

### LoCo-WAM: Test-Time Training as Long Context for World-Action Models

- ID: `WAM-0162`
- Published: 2026-11-19
- Authors: Sheng Cheng; Deqian Kong
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.26853) · [PDF](https://arxiv.org/pdf/2611.26853)
- Tags: LoCo-WAM, test-time-training, LoRA, video-expert, long-context
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測された動画を使い、計画時に動画エキスパートのrank-32 LoRAを自己教師あり予測で更新する。行動ラベルを用いず、明示的な入力履歴を長くしないまま過去の観測を反映する。

**主な貢献**

著者のLong-WAM/RoboCasa GR-1シミュレーションでは2.4秒の履歴＋適応で73.6%、9.6秒のベースラインで73.5%、4.8秒＋適応で78.3%。

**確認記録**

- Checked: 2026-11-23 · Review: verified
- arXiv v1と評価節を確認。評価はシミュレーションのみ。表1の同期推論では2.4秒履歴＋適応が0.76秒・14.6GB、9.6秒のベースラインが0.67秒・14.0GBで、この比較で推論負荷は減っていない。公式実装、重み、実装ライセンスは未確認。

### WAM-Cache: Staleness-Bounded KV Reuse for Efficient World Action Models

- ID: `WAM-0094`
- Published: 2026-10-08
- Authors: Kai Ding; Yang He; Ruijie Quan; Yi Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.11401) · [Code](https://github.com/DingKai0302/wam-cache) · [Project](https://dingkai0302.github.io/wam-cache/)
- Tags: training-free, kv-cache, staleness-bound, efficient-inference, fast-wam
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

WAMのvideo DiT prefillを毎chunk全再計算せず、KVを再利用する。action expertのcross-attentionと視覚surpriseで再計算tokenを選び、最大ageで古い特徴による誤差蓄積を抑える。

**主な貢献**

単なる視覚変化/KV driftだけでは足りないことを分析し、action-aware refreshとage boundを導入。Fast-WAMのprefill FLOPsを32〜42%削減し、RoboTwin/LIBERO/実機の成功率損失を評価。

**確認記録**

- Checked: 2026-10-09 · Review: needs-review
- v1初稿・著者・題名、HTML4節/5節/6節を確認: https://arxiv.org/html/2610.11401v1 。公式repoはREADME/docsのみでCode coming soonと明記し実装は確認時点でunavailable、重み・LICENSE各unknown。FLOPs削減はprefill段階でありpipeline全体の同比率高速化ではない。少token条件はGPU/kernel固定overheadで速度改善が小さく、phase移行で継承attentionが遅れる。実機はAIRBOT2課題各20試行。追補は実装公開とruntime計測条件。

### Long-WAM: Scaling the Context of World-Action Models

- ID: `WAM-0087`
- Published: 2026-10-07
- Authors: Wei Huang; Bohan Zhang; Chenzhi Liu; Isabella Liu; Shuai Yang; Weian Mao; Luozhou Wang; Yicheng Xiao; Weifeng Lin; Qixin Hu; Bryan Chu; Sifei Liu; Linxi Fan; Xiaojuan Qi; Song Han; Yukang Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.10528) · [Code](https://github.com/NVlabs/LongLive/tree/main/Long-WAM) · [Project](https://nvlabs.github.io/LongLive/Long-WAM/)
- Tags: Long-WAM, autoregressive-video-pretraining, visual-history, streaming-VAE, asynchronous-control, edge-deployment
- Model size: unknown
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

自己回帰のロボット動画事前学習を、因果的な動画・行動expert結合へ引き継ぎ、過去の観測と未来latentから行動chunkを生成する。履歴長を変えた操作評価と、streaming VAE・非同期実行・端末別高速化を検証し、実機の動的把持や長期操作に展開した。

**主な貢献**

履歴の追加効果を動画事前学習方式と合わせて分析。著者評価ではLIBERO-Long 99.5%、Unitree G1の動くカップ積み19/20成功。履歴長ごとに別モデルを訓練しており、可変長履歴の実機一般化は未検証。

**確認記録**

- Checked: 2026-10-08 · Review: needs-review
- 初稿・著者: https://arxiv.org/abs/2610.10528 。HTML §§3–6、Appendix A/Gを選択精読: https://arxiv.org/html/2610.10528v1 。実装Apache-2.0: https://github.com/NVlabs/LongLive/blob/main/Long-WAM/LICENSE 。重み実ファイル一覧を確認: https://huggingface.co/Efficient-Large-Model/Long-WAM-LIBERO-IDM/tree/main (model.pt); cardはlicense=otherで重み条件の詳細は未確認。制約: 長い履歴はpaddingと計算費増加、38.4秒で性能低下、GPU/実機再現は未実施。要確認: GR-1の短履歴値がabstract=0秒63.3%、Table 4=2.4秒63.3%、§5.3=2.4秒66.3%で不一致。著者修正または評価記録で履歴条件を照合する。公開コードのGPU/benchmark再現も未検証。PDFは未取得、URL欄も未検証のため空欄。

### SpectralCache: Accelerating Diffusion-Based World Models via Spectral Feature Caching

- ID: `WAM-0088`
- Published: 2026-10-02
- Authors: Zhendong Mi; Pu Zhao; Ziyu Hu; Xiaodong Yu; Yanzhi Wang; Grace Li Zhang; Shaoyi Huang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.02660)
- Tags: supporting-foundation, diffusion-world-model, spectral-cache, singular-subspace, training-free
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

拡散world modelの近接denoising stepで安定する特異部分空間を再利用し、少数の特異値を外挿/倍率補正するtraining-free高速化。繰り返すTransformer全計算を減らす。

**主な貢献**

SVD空間と特異値の時間構造を利用するcacheを設計し、HunyuanWorld-Voyager-13Bで5.22倍の生成高速化とWorldScoreを比較。rank/最大cache間隔/倍率の品質trade-offも分析。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- v1初稿2026-10-02・著者・題名、HTML3節/5.3〜5.4/6節を確認: https://arxiv.org/html/2610.02660v1 。Oct9cs.ROへのcross-listで発見した同一v1で、新改訂とは扱わない。13Bは評価対象の既存world generatorで新モデル規模ではない。評価は環境動画生成でrobot閉ループpolicyやaction followingの保証ではない。cache間隔増大は品質を悪化させる。本文リンク/題名著者検索で公式実装・独自重み・LICENSE未確認各unknown。追補は実装releaseとrobot制御評価。

### World Action Learning via Interaction-Centric Spectral Latent Guidance

- ID: `WAM-0071`
- Published: 2026-10-02
- Authors: Zhiming Liu; Yikun Miao; Ying Chen; Hongrui Yin; Fangqi Zhu; Xiaoyi Pang; Quanxin Shou; Zhengyang Yan; Haodong Wang; Song Guo
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.03607) · [Project](https://mikuz12.github.io/wing/)
- Tags: egocentric-video, latent-action, spectral-guidance, cross-embodiment
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

一人称動画の観察者運動と手・物体の相互作用を分離するWING-LAMを作り、人とロボットに共有されやすい低周波latent動作成分をDCTで抽出する。現在の観測・指示からこの高位動作priorを推定し、WAMのロボット固有の行動生成を条件付ける。

**主な貢献**

カメラ変動を抑えたlatent動作と周波数領域の共通構造を制御へ転用。LIBERO平均99.20%、RoboTwin 2.0平均93.80%、RoboCasa-GR1 57.7%を報告し、4実機課題の一般化も評価。直接latent動作を実行目標にする方法との差をablationした。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- identity照合一致なし。Oct5 announcementだがv1初稿は2026-10-02 17:08:12 UTC: https://arxiv.org/abs/2610.03607 、改訂なし。HTML §3/4/5選読: https://arxiv.org/html/2610.03607v1 。外部motion cuesと単一global affine warpに依存し、parallax/深度差/3Dcamera運動で教師noiseが増え得る。latent pretrainingとspectral guidanceは学習費用・pipeline複雑性を追加。公式 https://mikuz12.github.io/wing/ はCode COMING SOON、code unavailable。重みと実装licenseの公開は未確認unknown。PDFファイル未保存。

### FutureWorlds: Learning Robotic World Models from Alternative Futures

- ID: `WAM-0059`
- Published: 2026-10-01
- Authors: Hao Wu; Shengju Qian; Weiyan Wang; Fan Xu; Fan Zhang; Yuanpeng He; Qingsong Wen; Yuxuan Liang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.01019) · [Code](https://github.com/Alexander-wu/FutureWorlds)
- Tags: alternative-futures, candidate-memory, MemSPO, autoregressive-video, RL-post-training
- Model size: unknown
- Open-source: unknown
- Code / weights / license: available / unavailable / unspecified

**概要（日本語）**

同じ行動条件から多様な未来映像を探索し、候補ごとに初期状態と直近履歴を保持する自己回帰世界モデル。MemSPOは候補映像の相対的な品質を報酬にし、生成時と学習時の履歴を一致させて事後学習する。

**主な貢献**

三データセット各128軌跡の32フレーム予測で画質・運動・長期整合性を評価。候補履歴を有界に保つ設計と探索誘導学習を結びつけるが、実機制御や閉ループ計画での成功改善は未検証。

**確認記録**

- Checked: 2026-10-03 · Review: verified
- arXiv v1初稿・著者・arXiv DOIを確認。HTML https://arxiv.org/html/2610.01019v1 の3節、4.1節、5節を確認。公式repoのsrc実装とREADMEを独立確認。READMEは公開checkpoint/data配布と独自コードの最終ライセンスをpendingと明記し、weight manifestのハッシュ一覧を公開重みと扱わない。コードはavailable、重みはunavailable、実装ライセンスunspecified、open\_source=unknown。repoに示されたproject linkは今回取得できずproject\_urlは空欄。PDF未取得、正確なPDF href未抽出のためpdf\_urlは空欄。

### SplineWAM: Adaptive Action Horizons for World Action Models via B-Spline Representations

- ID: `WAM-0160`
- Published: 2026-09-30 · Updated: 2026-12-18
- Authors: Jun Guo; Xiaoshen Han; Qiwei Li; Nan Sun; Peiyan Li; Heyun Wang; Hang Lai; Weinan Zhang; Xinghang Li; Huaping Liu
- Venue: ICLR 2027 (arXiv comment)
- Links: [Paper](https://arxiv.org/abs/2609.39873) · [PDF](https://arxiv.org/pdf/2609.39873) · [Code](https://github.com/splinewam/splinewam) · [Project](https://splinewam.github.io/)
- Tags: B-spline, adaptive-horizon, action-chunking, asynchronous-control, policy-serving
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

3次Bスプラインの固定長パラメータで、時間分解能と実行時間が異なる動作チャンクを表すWAM。動画教師の抽出時刻も実演軌道に合わせる。

**主な貢献**

非同期環境では、実際に実行する軌道の先頭が確定済み行動と連続になるよう、デコーダのヤコビアンを介して補正。LIBERO-PlusとRoboCasaで、論文上の比較対象より成功率+8.2/+4.4ポイント、呼び出し回数22%/26%減。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v2の履歴・要旨・本文評価と公式プロジェクト確認。v2は3双腕実機課題を基準法と同程度の成功率、呼出し当たり制御ステップ1.2–1.6倍と記載。公開実装の本体はMIT（https://github.com/splinewam/splinewam/blob/main/LICENSE）、第三者部分は個別条件。LIBERO/RoboCasaの公開 .ptとモデルカードApache-2.0を別に確認: https://huggingface.co/sharinka0715/splinewam 。

### Linear Recurrent Memory Suffices to Distil a World-Model Policy for Robot Air Hockey

- ID: `WAM-0067`
- Published: 2026-09-30
- Authors: F. Olivia Fan; Oliver Obst
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.39151) · [Code](https://github.com/unswei/airhockey-distillation)
- Tags: supporting-policy-distillation, DreamerV3-teacher, linear-recurrence, partial-observability, simulation-only, air-hockey
- Model size: 12,002 total / 2,304 recurrent-core parameters (linear k=0 student)
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

追跡が一時途切れるシミュレーションのair-hockey守備で、DreamerV3教師を64次元の線形再帰学生へ蒸留する。非線形encoder/headは残し、学生軌跡の教師ラベルで分布ずれを補正する。

**主な貢献**

clean観測・400ms欠測・5seedで線形学生98.3%、GRU97.8%の守備成功を報告するが、差の区間は0を含み同等性の証明ではない。学生全体12,002対28,898 parametersの比較で、実機・長期反復遮蔽は未評価。

**確認記録**

- Checked: 2026-10-04 · Review: needs-review
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2609.39151v1 の3–6節を確認。要旨はtest splitを将来開くと記載する一方、本文3節とrepo STATUS.mdはgate後の48,600件評価完了を記載し、本文の実測値として限定。次回は改訂で要旨/READMEの未来表現が本文と整合するか確認。CPU p95はブロック平均の分位で個別呼出p95ではなく、実装も異なる。公式repoはsource/config/resultsを提供するが独自実装ライセンスと公開学習済み重みは未確認。上流MITから推定しない。PDF未取得。

### Round-Trip Consistency: Bidirectional Diffusion Models Can Predict Their Own Rollout Errors

- ID: `WAM-0045`
- Published: 2026-08-01 · Updated: 2026-08-13
- Authors: Alexander Scheinker
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2608.00675v2) · [PDF](https://arxiv.org/pdf/2608.00675v2) · [Code](https://github.com/alexscheinker/round-trip-consistency)
- Tags: Diffusion, Bidirectional Dynamics, Uncertainty, Error Calibration
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

正解の未来を観測できない推論時に、生成的な動力学モデルの長期予測誤差を推定する研究。物理シミュレーションと顔動画で評価し、ロボット制御は直接の実証対象ではない。

**主な貢献**

同じ拡散モデルを時間の順・逆両方向に学習し、往復ロールアウトで出発点に戻れない量を誤差の代理指標にする。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/alexscheinker/round-trip-consistency.

### Equation-Free Screening of Mittag-Leffler-Compatible Dynamics from Scalar Time Series via kNN Multi-Horizon Profiles

- ID: `WAM-0400`
- Published: 2026-07-09 · Updated: 2026-10-29
- Authors: N'Gbo N'Gbo; Andrei Velichko; Bruno Carpentieri
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2607.08588) · [PDF](https://arxiv.org/pdf/2607.08588)
- Tags: supporting-foundation, fractional-calculus, system-identification, model-selection, long-memory, diagnostics
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

スカラー時系列からk近傍法で複数予測ホライズンの緩和プロファイルを作り、Mittag-Leffler関数と指数関数等の候補を比較する。最新v3では分数階機構の同定ではなく、有限区間でのモデル適合性検査に問題を限定している。

**主な貢献**

異なる時定数を持つ整数階過程の混合も分数階らしい応答を示すことを合成実験で検証。ノイズなしでは二重指数を候補に入れると誤選択が消えた設定がある一方、ノイズありの3候補比較では古典系60%対分数階参照72%でMittag-Lefflerを選択。推定次数を物理的次数と同一視せず、競合モデルと独立した物理証拠が必要。

**確認記録**

- Checked: 2026-12-27 · Review: verified
- arXiv v3の改題・著者追加・§3–4、Table 7–8、Data Availabilityを確認。初稿の単一カオス記録に関する解釈は数値検証で撤回。合成のみ。論文が示すMATLAB再現資料 https://doi.org/10.5281/zenodo.23494805 はアクセス403で実体・ライセンス未確認、重み未確認。

### Contrast encodes inductive bias: separating slow noise from dynamics in predictive representation learning

- ID: `WAM-0014`
- Published: 2026-06-05 · Updated: 2026-06-05
- Authors: Paarth Gulati; Ilya Nemenman
- Venue: unknown / 未確認
- Links: [Paper](https://arxiv.org/abs/2606.07770v1) · [PDF](https://arxiv.org/pdf/2606.07770v1)
- Tags: Contrastive Learning, Slow Features, Distractors, Inductive Bias
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ゆっくり変化するノイズを動的状態と取り違える、対照的予測学習の弱点を調べる研究。軌跡ごとの背景差を使う近道を除くことで、物理的な動きの表現を改善する。

**主な貢献**

負例を軌跡間ではなく同じ軌跡内から選び、軌跡固有の静的ノイズがフレームを識別する手掛かりにならない目的へ変える。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation/weights release and license not independently verified.

### Mamba-3: Improved Sequence Modeling using State Space Principles

- ID: `WAM-0409`
- Published: 2026-03-16
- Authors: Aakash Lahoti; Kevin Y. Li; Berlin Chen; Caitlin Wang; Aviv Bick; J. Zico Kolter; Tri Dao; Albert Gu
- Venue: ICLR 2026
- Links: [Paper](https://arxiv.org/abs/2603.15569) · [PDF](https://arxiv.org/pdf/2603.15569) · [Code](https://github.com/state-spaces/mamba)
- Tags: supporting-foundation, mamba-3, state-space-model, complex-valued-state, mimo, exponential-trapezoidal
- Model size: up to 1.5B in reported comparisons
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

指数台形則に基づく離散化、複素状態の遷移、多入力多出力（MIMO）によって選択的SSMの再帰表現と推論計算効率を改善する。

**主な貢献**

再帰に隣接入力の寄与を持たせ、複素状態で状態追跡の表現力を増す。MIMO 1.5Bは言語評価の平均で次点Gated DeltaNetより1.8ポイント高いと報告。ロボット接触・物理記憶の実証ではない。

**確認記録**

- Checked: 2026-12-28 · Review: verified
- arXiv v1 §§3,4,Tables3,6,7。論文のICLR 2026記載。公式mamba\_ssm/modules/mamba3.py、Apache-2.0 LICENSE https://github.com/state-spaces/mamba/blob/main/LICENSE 。https://huggingface.co/state-spaces/mamba3-siso-1.5b と https://huggingface.co/state-spaces/mamba3-mimo-1.5b のpytorch\_model.bin、Apache-2.0メタデータ確認。MIMOのprefill負担や計測条件を区別。

### Efficient Training of Neural Fractional-Order Differential Equation via Adjoint Backpropagation

- ID: `WAM-0397`
- Published: 2025-03-20
- Authors: Qiyu Kang; Xuhao Li; Kai Zhao; Wenjun Cui; Yanan Zhao; Weihua Deng; Wee Peng Tay
- Venue: AAAI 2025
- Links: [Paper](https://arxiv.org/abs/2503.16666) · [PDF](https://arxiv.org/pdf/2503.16666) · [Code](https://github.com/kangqiyu/torchfde)
- Tags: supporting-foundation, fractional-calculus, neural-fde, adjoint, memory-efficiency, dynamics
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

分数階微分方程式で状態を進めるNeural FDEの勾配計算を随伴法で効率化する。将来の履歴依存世界モデルを訓練する際のメモリ負担に関係する基礎研究で、評価は合成捕食者・被食者系や画像・グラフ分類。

**主な貢献**

拡張した分数階方程式を逆向きに解き、順方向ソルバ全体への直接自動微分を避ける。Table 4のMNIST学習・積分時間T=200ではGPUメモリ20.7→8.4GB。§4.4で履歴和由来の時間二次項は残り、実機推論の高速化を保証するものではない。

**確認記録**

- Checked: 2026-12-27 · Review: verified
- arXiv v1 §4–5、Tables 3–4、著者コメント会議名を確認。公式torchfde/fdeadjoint.py・ソルバ・examples・MIT LICENSE https://github.com/kangqiyu/torchfde/blob/main/LICENSE を確認。重み未確認。

### Transformers are SSMs: Generalized Models and Efficient Algorithms Through Structured State Space Duality

- ID: `WAM-0408`
- Published: 2024-05-31
- Authors: Tri Dao; Albert Gu
- Venue: ICML 2024
- Links: [Paper](https://arxiv.org/abs/2405.21060) · [PDF](https://arxiv.org/pdf/2405.21060) · [Code](https://github.com/state-spaces/mamba)
- Tags: supporting-foundation, mamba-2, structured-state-space-duality, semiseparable, linear-attention, state-space-model
- Model size: 130M–2.7B (released language models)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

状態空間モデルと構造化マスク付きattentionを半分離行列の表現で統一し、Structured State Space Duality（SSD）からMamba-2を構成する。

**主な貢献**

状態行列をスカラー倍の単位行列とする構造のもとで、チャンク内の行列積とチャンク間の再帰を組み合わせる。論文のコア層比較でMambaに対し2–8倍高速、全ロボットシステムの速度ではない。

**確認記録**

- Checked: 2026-12-28 · Review: verified
- arXiv v1 §§3–6および要旨、公式コード内mamba2.py/ssd\_minimal.pyとApache-2.0 LICENSE https://github.com/state-spaces/mamba/blob/main/LICENSE 。公式READMEの https://huggingface.co/state-spaces/mamba2-130m にpytorch\_model.bin、Apache-2.0メタデータ確認。

### Neural Fractional Differential Equations

- ID: `WAM-0396`
- Published: 2024-03-05 · Updated: 2024-07-25
- Authors: C. Coelho; M. Fernanda P. Costa; L.L. Ferrás
- Venue: Applied Mathematical Modelling 2025
- Links: [Paper](https://arxiv.org/abs/2403.02737) · [PDF](https://arxiv.org/pdf/2403.02737) · [Code](https://github.com/CeciliaCoelho/neuralFDE)
- Tags: supporting-foundation, fractional-calculus, neural-fde, non-markovian, long-memory, dynamics
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

Caputo分数階微分を用い、ニューラルネットで未知の連続時間ダイナミクスと微分次数を推定する。合成の緩和振動・個体数増加と実際の株価時系列でNeural ODEと比較した。ロボットの物理的履歴依存モデルへの基礎研究。

**主な貢献**

全履歴に重みを付ける予測子・修正子法を微分可能な学習モデルに統合。§3.2の素朴な離散化は時間O(N²)、履歴の記憶O(N)。§4.3の初期実験（Altaba・3試行）では外挿MSEが0.0793から0.0542、ロボットでの性能や物理的次数の同定保証ではない。

**確認記録**

- Checked: 2026-12-27 · Review: verified
- arXiv v2 §3–4、Table 8、journal-refを確認。著者公式 https://github.com/CeciliaCoelho/neuralFDE のREADMEが当該arXivを明示しPECE.py/neuralFDE.pyを公開。リポジトリのライセンス明記を確認できず、重み未確認。

### Mamba: Linear-Time Sequence Modeling with Selective State Spaces

- ID: `WAM-0407`
- Published: 2023-12-01 · Updated: 2024-05-31
- Authors: Albert Gu; Tri Dao
- Venue: COLM 2024
- Links: [Paper](https://arxiv.org/abs/2312.00752) · [PDF](https://arxiv.org/pdf/2312.00752) · [Code](https://github.com/state-spaces/mamba)
- Tags: supporting-foundation, mamba, selective-ssm, state-space-model, linear-recurrence, long-context
- Model size: 130M–2.8B (released language models)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

入力に依存して状態空間モデルの離散化間隔・入力/出力射影を変える選択的再帰により、系列中の情報の保持と忘却を制御する。ハードウェアを意識した並列scanを用いる。

**主な貢献**

固定係数SSMでは難しい入力依存の選択を導入し、再帰による系列長に対する線形計算量と固定サイズ状態を維持。言語・音声・DNA等で評価され、ロボット用の精度やエッジ遅延は未検証。

**確認記録**

- Checked: 2026-12-28 · Review: verified
- arXiv v2 §§3–4及びCOLM一次資料 https://openreview.net/forum?id=tEYskw1VY2 。公式mamba実装、Apache-2.0: https://github.com/state-spaces/mamba/blob/main/LICENSE 。公式READMEモデル群のうち https://huggingface.co/state-spaces/mamba-130m にpytorch\_model.binとApache-2.0メタデータ確認、ロボット重みではない。

### Joint Embedding Predictive Architectures Focus on Slow Features

- ID: `WAM-0013`
- Published: 2022-11-20 · Updated: 2022-11-20
- Authors: Vlad Sobal; Jyothir S; Siddhartha Jalagam; Nicolas Carion; Kyunghyun Cho; Yann LeCun
- Venue: NeurIPS 2022 SSL Theory and Practice Workshop
- Links: [Paper](https://arxiv.org/abs/2211.10831v1) · [PDF](https://arxiv.org/pdf/2211.10831v1) · [Code](https://github.com/vladisai/JEPA_SSL_NeurIPS_2022)
- Tags: JEPA, Slow Features, Distractors, Failure Analysis
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

潜在予測が、制御に必要な動きよりも予測しやすい背景情報を選ぶ失敗を分析。軌跡中に固定された外乱と毎時刻変わる外乱で、JEPAの表現の違いを比較する。

**主な貢献**

移動点と背景外乱を切り分けた実験および理論で、固定ノイズがVICReg・SimCLR型JEPAを支配する条件を示す。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- Primary metadata and abstract checked via arXiv Atom API; first submission and latest revision are separate. Official implementation and MIT license license checked at https://github.com/vladisai/JEPA\_SSL\_NeurIPS\_2022.

### Efficiently Modeling Long Sequences with Structured State Spaces

- ID: `WAM-0406`
- Published: 2021-10-31 · Updated: 2022-08-05
- Authors: Albert Gu; Karan Goel; Christopher Ré
- Venue: ICLR 2022
- Links: [Paper](https://arxiv.org/abs/2111.00396) · [PDF](https://arxiv.org/pdf/2111.00396) · [Code](https://github.com/state-spaces/s4)
- Tags: supporting-foundation, s4, state-space-model, long-context, hippo, recurrent-dynamics
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

連続線形状態空間モデルを離散化し、学習には畳み込み表現、逐次推論には再帰表現を利用するS4。状態行列の構造を利用して長系列計算の負担を減らす。

**主な貢献**

normal-plus-low-rankパラメータ化とCauchyカーネルにより効率的な長系列学習を実現し、Long Range Arenaなどで評価。WAMの履歴保持モジュールの基礎だが、ロボット推論時間や物理状態同定を保証しない。

**確認記録**

- Checked: 2026-12-28 · Review: verified
- arXiv v3 §§2–4を確認。論文のHazyResearch/state-spacesはstate-spaces/s4に転送、公式実験構成あり。Apache-2.0: https://github.com/state-spaces/s4/blob/main/LICENSE 。公式READMEリンク先 https://huggingface.co/krandiash/sashimi-release/tree/main/checkpoints にS4 WikiText-103 v3/v4のptを確認、重みライセンス不明。原論文の全実験重みとは区別。

### Neural Controlled Differential Equations for Online Prediction Tasks

- ID: `WAM-0404`
- Published: 2021-06-21
- Authors: James Morrill; Patrick Kidger; Lingyi Yang; Terry Lyons
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2106.11028) · [PDF](https://arxiv.org/pdf/2106.11028) · [Code](https://github.com/jambo6/online-neural-cdes)
- Tags: supporting-foundation, neural-cde, causal-interpolation, online-prediction, async-sensors, irregular-sampling
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

Neural CDEで非因果な補間が未来情報を使う問題を整理し、時間と観測チャネルを別々に更新する矩形状経路と、後退差分を用いる区分的三次Hermite補間を導入する。

**主な貢献**

適合可測性、滑らかさ、有界性、一意性の条件から補間方式を比較。連続的なオンライン観測にはrectilinear方式が適し、MIMIC-IVの3監視タスクで実験した。センサ到着順に扱う世界モデルの設計基盤だがロボット閉ループは未検証。

**確認記録**

- Checked: 2026-12-28 · Review: verified
- arXiv v1 §§2–4,6、公式リンクのexperiments実装を確認。リポジトリ全体のLICENSEなし（GitHub license API 404、内包torchcdeには別LICENSEあり）。重み未確認。

### HiPPO: Recurrent Memory with Optimal Polynomial Projections

- ID: `WAM-0405`
- Published: 2020-08-17 · Updated: 2020-10-23
- Authors: Albert Gu; Tri Dao; Stefano Ermon; Atri Rudra; Christopher Ré
- Venue: NeurIPS 2020
- Links: [Paper](https://arxiv.org/abs/2008.07669) · [PDF](https://arxiv.org/pdf/2008.07669) · [Code](https://github.com/HazyResearch/hippo-code)
- Tags: supporting-foundation, hippo, orthogonal-polynomial, online-memory, state-space-model, timescale
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

過去の連続信号を時間に応じた測度の下で直交多項式へ射影し、有限次元の係数を逐次更新する履歴圧縮法。HiPPO-LegSは時間長に応じて測度を拡張する。

**主な貢献**

履歴の最適近似問題から再帰更新則を導き、タイムスケール変化への頑健性を理論・系列タスクで評価する。有限次元の圧縮記憶を規定する基盤であり、物理的な分数階記憶の同定ではない。

**確認記録**

- Checked: 2026-12-28 · Review: verified
- arXiv v2 §§2–4と会議一次資料 https://proceedings.neurips.cc/paper\_files/paper/2020/hash/102f0bb6efb3a6128a3c750dd16729be-Abstract.html を確認。公式実装model/hippo.py、model/memory.py、GitHub LICENSE APIでApache-2.0確認 https://github.com/HazyResearch/hippo-code/blob/master/LICENSE 。重み未確認。

### Neural Controlled Differential Equations for Irregular Time Series

- ID: `WAM-0403`
- Published: 2020-05-18 · Updated: 2020-11-05
- Authors: Patrick Kidger; James Morrill; James Foster; Terry Lyons
- Venue: NeurIPS 2020
- Links: [Paper](https://arxiv.org/abs/2005.08926) · [PDF](https://arxiv.org/pdf/2005.08926) · [Code](https://github.com/patrick-kidger/NeuralCDE)
- Tags: supporting-foundation, neural-cde, irregular-sampling, continuous-time, missing-data, control-path
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

不規則に観測される多変量時系列を補間して制御経路とし、その増分が隠れ状態の微分方程式を駆動するモデル。欠損チャネルや不均一な観測間隔を扱う。

**主な貢献**

通常の潜在ODEと異なり、観測を導入する制御経路を連続時間モデルへ直接組み込む。一定条件下の関数近似性を示す一方、原論文の自然三次スプラインは非因果でリアルタイム予測にはそのまま使えない。

**確認記録**

- Checked: 2026-12-28 · Review: verified
- arXiv v2 §§3,4,6.1を確認、NeurIPS 2020 Spotlight記載。公式論文リンクの実験・controldiffeqコード、Apache-2.0: https://github.com/patrick-kidger/NeuralCDE/blob/master/LICENSE 。重み未確認。ロボット実機評価なし。

### Latent ODEs for Irregularly-Sampled Time Series

- ID: `WAM-0402`
- Published: 2019-07-08
- Authors: Yulia Rubanova; Ricky T. Q. Chen; David Duvenaud
- Venue: NeurIPS 2019
- Links: [Paper](https://arxiv.org/abs/1907.03907) · [PDF](https://arxiv.org/pdf/1907.03907) · [Code](https://github.com/YuliaRubanova/latent_ode)
- Tags: supporting-foundation, latent-ode, ode-rnn, irregular-sampling, latent-dynamics, uncertainty
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

観測の間隔に応じて隠れ状態をODEで進め、観測時にRNNで更新するODE-RNNと、それを認識器に用いる変分潜在ODEを提案する。MuJoCoのホッパー軌道、医療時系列、人の活動データを用いて評価する。

**主な貢献**

状態のダイナミクス・観測尤度・認識モデルを分離し、任意の観測時刻と潜在初期状態の不確実性を扱う。時刻間隔を明示する通常微分ベースラインであり、実機の行動方策や接触計測の保証ではない。

**確認記録**

- Checked: 2026-12-28 · Review: verified
- arXiv v1 §§3,4.3,Table3と会議一次資料を確認: https://proceedings.neurips.cc/paper/2019/hash/42a6845a557bef704ad8ac9cb4461d43-Abstract.html 。著者実装lib/latent\_ode.py、lib/ode\_rnn.pyとMIT LICENSE: https://github.com/YuliaRubanova/latent\_ode/blob/master/LICENSE 。重み未確認。
