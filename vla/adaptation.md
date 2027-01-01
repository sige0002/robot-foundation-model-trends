<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# VLA · Vision–Language–Action / adaptation

[← vla](README.md) · [CSV master](../papers.csv)

126 records · Published date 降順（同日 ID 降順）

### It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers

- ID: `VLA-0455`
- Published: 2026-12-31
- Authors: Zengyi Wo; Yukang Cao; Shiyu Zhang; Zeyu Lou; Chengjing Yuan; Wende Tan; ZY Cui; Jingkang Yang; Shiqi Yang; Liang Wang; Chenyang Si
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.51119) · [PDF](https://arxiv.org/pdf/2612.51119)
- Tags: DAgger, failure-replay, proactive-reactive, physical-RSI
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

失敗を再生して誤り前の予防と誤り発生時の回復を別々に教師化し、再生部分と局所的欠陥をmaskして学習する。

**主な貢献**

RoboTwin2 50課題で2round後Clean70.68→83.28%、Random43.74→57.14%。物理5課題平均14→67→84%。元状態再現・人的介入の条件に依存。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### CFG-DAgger: Learning from Corrections, Steering Away from Mistakes

- ID: `VLA-0454`
- Published: 2026-12-31
- Authors: Xi Zhang; Caicheng Wang; Ziyuan Qin; Shuo Li; Zipeng Ye; Jie Hu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.51021) · [PDF](https://arxiv.org/pdf/2612.51021)
- Tags: CFG, failed-rollouts, DAgger, flow-policy
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

失敗直前からの負例と必要な遠隔修正を分けて収集し、正負条件付きflow方策のclassifier-free guidanceで誤り方向を避ける。

**主な貢献**

RoboTwin7課題で遠隔修正0%でもSFT比+7.50pt、25%修正では78.14%対HG-DAgger71.79%・RECAP70.14%。100%修正条件では同程度。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### PoseAdapt: Pose-Conditioned Action Policy Learning with Test-Time Adaptation for Robotic Manipulation

- ID: `VLA-0452`
- Published: 2026-12-31
- Authors: Jian Liu; Shujuan Chen; Jian Xiao; Junyao Song; Yuchang Zhu; Na Zhao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50682) · [PDF](https://arxiv.org/pdf/2612.50682) · [Project](https://cnjianliu.github.io/PoseAdapt/)
- Tags: object-pose, 6DoF, 3D, test-time-optimization
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

物体の6DoF poseを3D visuomotor方策の明示条件とし、実行時最適化で未見の物体・ロボット配置に適合させる。

**主な貢献**

局所的に自然な行動と大域的な相対幾何の不整合を扱う。benchmarkと実機評価を実施。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 内容と数値は要旨記載範囲。 著者公式projectページ確認。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### FlowTether: Online Policy Distillation for Flow-Matching Vision-Language-Action Models under Nested Drift

- ID: `VLA-0448`
- Published: 2026-12-31
- Authors: Jingliang Gu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.50536) · [PDF](https://arxiv.org/pdf/2612.50536)
- Tags: flow-matching, online-distillation, nested-drift, DAgger
- Model size: student 0.45B / 0.24B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

行動chunk内のODE誤差と外側閉ループ状態ずれを同時に扱うオンライン蒸留。連続時刻速度と共有noiseの全軌跡を教師と合わせる。

**主な貢献**

自律評価でSmolVLA0.45B LIBERO81.15→97.30%、CALVIN-D 2.534→4.514、実機Piper3課題61.7→80.0%。追加推論moduleなし。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 HTML表：0.45B 100M trainable、0.24B 37M。π0.5 teacher LIBERO97.00%、両loss統合97.30%。CALVIN平均連続成功数であり百分率ではない。 独立追試なし。

### BasisMerge: Continual Merging of Vision-Language-Action Policies with Protected Singular Subspaces

- ID: `VLA-0437`
- Published: 2026-12-30
- Authors: Weidong Wang; Yifan Han; Ruojiang Bai; Lu Yin; Hanqing Wang; Weiyu Guo; Qianyi Cai; Keyu Zhu; Weiqing Shen; Wenzhao Lian
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47872) · [PDF](https://arxiv.org/pdf/2612.47872) · [Project](https://basismerge.github.io/)
- Tags: BasisMerge, continual-learning, low-rank, singular-subspaces
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

共通基盤から得た複数のVLA更新を低ランク容量内で統合し、既存方策が利用していた応答を保つ。

**主な貢献**

既存更新の主要左右特異部分空間を保護して残差を最小二乗で計算し、個別action headと適合する実行枝を復元。LIBERO/Plus・RoboTwin・実機で評価。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。公式プロジェクトの到達確認。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### AirDive: Selective Corrections for Frozen Robot Policies

- ID: `VLA-0436`
- Published: 2026-12-30
- Authors: Ziying Song; Wanshui Gan; Lei Yang; Lin Liu; Zirui Li; Zhuoran Xu; Caiyan Jia; Chen Lv
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47757) · [PDF](https://arxiv.org/pdf/2612.47757) · [Code](https://github.com/modaxiansheng/AirDive) · [Project](https://modaxiansheng.github.io/AirDive/)
- Tags: AirDive, selective-correction, paired-evaluation, frozen-policy
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

凍結方策に対し同じ初期状態から補助動作の有無を評価し、救済と悪化の差で補助対象を選ぶ。

**主な貢献**

LIBERO-PROのπ0.5で27中7タスク補助57.8→78.2%、全タスク補助71.4%。比較する方策に適合させたリストで方策間差も変化し、補助条件の公平な比較が必要。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。公式プロジェクトの到達確認。公式repo 65476d3e412a：airdive/・実験コードと自作実装のライセンス確認。外部方策・simは別。 実装Apache-2.0 https://github.com/modaxiansheng/AirDive/blob/65476d3e412a2cd7e0a09214203d1d22a972c61b/LICENSE 。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### What Clean Demonstrations Cannot Teach: Identifiability, Variance, and Contact Stability in Source-Only Bimanual Manipulation

- ID: `VLA-0433`
- Published: 2026-12-29
- Authors: Shaokai Wu; Yong Deng; Zeyu Huang; Yubo Dong; Yue Ding; He Zhang; Hongtao Lu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47340) · [PDF](https://arxiv.org/pdf/2612.47340)
- Tags: HY-VLA-Geo, Clean2Random, contact, stereo, chunk-alignment
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

白い机のデモだけでは支持面高さ・外観・接触時の誤差を識別しにくい問題を、VLM構造を変えずに幾何損失と軌道蒸留で扱う。

**主な貢献**

高さ輸送、外観変化の軌道蒸留、重複chunkの共有ノイズ、接触前のhorizon切替を組み合わせる。RoboTwin 50タスク・2500共通初期状態で同著者の整合済み比較66.40→79.08%（未整合60.40%）。ターゲットデモなしのシミュレーション。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Keep What You Know, Fix As You Go: Evolving Vision-Language-Action Models Beyond Demonstrations

- ID: `VLA-0430`
- Published: 2026-12-29
- Authors: Mingxi Jiang; Zikang Chen; Xinran Yu; Yasutaka Narazaki; Ziying Song
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46774) · [PDF](https://arxiv.org/pdf/2612.46774)
- Tags: SOLVER, recursive-self-improvement, forgetting, LoRA
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

成功失敗のみの自己学習で正しい動作prefixまで悪化する問題と、易しい課題の成功に偏る更新を分析する。

**主な貢献**

分岐位置分割・グリッパ状態guard・速度場の基準固定・複数基準による更新制約を一つのAction Expert LoRAに適用。推論時の追加処理なし。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### RegICL: In-Context Robot Learning with Region-Level Retrieval

- ID: `VLA-0429`
- Published: 2026-12-29
- Authors: Ningwei Bai; Zonghao Yan; Jiarui Li; Liuhaichen Yang; Bojun Long; Hanbo Ma; Yi Dong; Zezhi Tang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46574) · [PDF](https://arxiv.org/pdf/2612.46574)
- Tags: RegICL, in-context-learning, region-retrieval, grounding
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像全体だけでなく対象物のboxでデモを検索し、言語入力にも位置boxを含め、重み更新なしで操作する。

**主な貢献**

真値box付き未見LIBEROで7〜8物体の成功1.9→15.5%、4物体10.0→24.3%。固定配置では改善せず、検出器誤差条件とは区別する。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### Idle-Frame Removal Can Erase Gripper Events: A Data-Export Pitfall in Vision-Language-Action Fine-Tuning

- ID: `VLA-0425`
- Published: 2026-12-29
- Authors: Xinlei Li; Jing Du; Xian Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.46019) · [PDF](https://arxiv.org/pdf/2612.46019) · [Code](https://github.com/Xinleilijonathan/gripper-cut-audit)
- Tags: gripper-events, data-export, idle-removal, audit
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

腕が静止するフレームを間引くデータ出力で、把持・解放イベントが削除または境界に近づくことを検証する。

**主な貢献**

積み重ね/注ぎの影響イベント49/29%→5.6/3.1%（間引きなし）。UR12e小標本の注ぎ持上げ0/5対5/10、解放1/5対4/5。前後1秒保護ルールの再学習は未検証。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 HTML https://arxiv.org/html/2612.46019 の関連評価・表または本文を確認。 公式Gitツリーに実装を確認、MIT実装ライセンス（https://github.com/Xinleilijonathan/gripper-cut-audit/blob/HEAD/LICENSE）。 監査スクリプトであり基盤方策の専用重みとは別。 本文Limitation: replayは訓練データ上、実機5〜10試行は非blind・非interleaved、照明等の差あり。再出力注ぎモデルは持上げ後に人の手が入り、把持閉動作の改善までで注ぎの完了を意味しない。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### Data, Training Duration and Repeatability: Real-Trained SO-101 Policies Evaluated in a Digital Twin

- ID: `VLA-0421`
- Published: 2026-12-28
- Authors: Simon Cowling
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.45470) · [PDF](https://arxiv.org/pdf/2612.45470)
- Tags: SO-101, data-efficiency, repeatability, digital-twin
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / available / unknown

**概要（日本語）**

実機で収集した12〜200デモでACT、SmolVLA、π0.5を訓練し、学習長と配置・照明変化の影響をデジタルツインで比較する。

**主な貢献**

123 checkpoint・9,840試行。25デモのACTで同程度のaction誤差でも60/80対33/80成功。標準条件の実機との比較でツインは25ポイント高く、学習長の実機効果は未試験。

**確認記録**

- Checked: 2026-12-30 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンクを確認（PDF未取得）。 内容と数値は要旨記載範囲。 事前規定・モデル一覧は https://huggingface.co/datasets/fysical/so101-training-length 。 重み: https://huggingface.co/fysical/study2-smolvla-s050-6000（Apache-2.0（当該SmolVLA checkpointのみ）、safetensorsのファイル一覧を独立確認）。 未確認のコード・重み・実装ライセンスはunknown。独立追試なし。

### From Trial Counts to Evidence: Effective Sample Sizes and a Reporting Standard for Real-Robot VLA Benchmarks

- ID: `VLA-0420`
- Published: 2026-12-25
- Authors: Zimo Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41997) · [PDF](https://arxiv.org/pdf/2612.41997) · [Code](https://github.com/Embodied-Evaluation-Observatory/EEO-PhAIL-analysis)
- Tags: evaluation, effective-sample-size, within-episode-correlation, supporting-foundation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

実機VLAの反復操作が独立でない場合の評価精度を、PhAILの配置時間データと級内相関から定量化する。

**主な貢献**

60秒時点のepisode内項目完了の相関0.09–0.34、225–240操作が有効72–139観測相当。評価量とクラスタを定義した報告・予算設計を提案、全評価指標への一律係数ではない。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 HTML https://arxiv.org/html/2612.41997v1 HTML到達・要旨の有効標本数定義を確認。 公式Git公開ツリーのanalysis/とApache-2.0の実装ライセンス（https://github.com/Embodied-Evaluation-Observatory/EEO-PhAIL-analysis/blob/HEAD/LICENSE-APACHE-2.0.txt）確認。第三者資産は別条件。 分析コードApache-2.0、データ・表・図CC BY 4.0。別DOI https://doi.org/10.5281/zenodo.25606951 も重複照合。 未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### Decoupled Counterfactual Action Distillation: Resolving the Debiasing-Manipulation Conflict in Vision-Language-Action Models

- ID: `VLA-0415`
- Published: 2026-12-25
- Authors: Jinyi Li; Jingbo Wang; Xuemiao Xu; Zilai Wang; Yiyang Yao; Dijia Zhan; Jie Tang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41990) · [PDF](https://arxiv.org/pdf/2612.41990)
- Tags: counterfactual-distillation, language-grounding, action-guidance
- Model size: 7B
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚に依存して言語指示を無視する方策に対し、空指示の視覚事前分布を参照して反事実的動作を蒸留する。

**主な貢献**

開いたグリッパの段階に誘導を限定し、把持直前の不要な姿勢誘導を停止。LIBERO-CFの4系列平均は4.68%対VA-CAG2.20%で、絶対成功率は低い。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation

- ID: `VLA-0411`
- Published: 2026-12-24
- Authors: Haoyin Fan; Yifan Zhang; Xu Yang; Zilong Huang; Xianyu Shu; Longtao Zeng; Hao Chen; Mengjun Chao; Boren Jiang; Ke Tang; Yucheng Zhang; Shuiqi Cheng; Jiarong Feng; Kai Wang; Zilong Zhang; Yi Liu; Jian Yin; Tianyuan Wei; Chujie Qin; Jingbo Gong; Qibin Hou; Han Qi; Shengsheng Qian; Li Zhang; Peng Lu; Chao Yu; Daquan Zhou; Liyun Li; Xuanyi Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41209) · [PDF](https://arxiv.org/pdf/2612.41209) · [Project](https://engineai-robotics.github.io/Awaken/)
- Tags: AWKN-Mark, humanoid, stage-level-benchmark, real-to-sim, loco-manipulation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

EngineAI T800 Proの18タスク62段階、1,800教示を含む全身操作診断ベンチマーク。物理的段階判定で次指示へ自動移行する。

**主な貢献**

4,320シミュレーション試行では同じ全体成功率の比較61組中48で進捗差を判別。実機との相対順位を2方策4タスクで確認。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。一次資料リンク先の公式projectを確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### MF-OPD: On-Policy Distillation for Multi-Task Flow VLAs

- ID: `VLA-0410`
- Published: 2026-12-24
- Authors: Yifan Chang; Jiangnan Shao; Xiaofeng Wang; Guosheng Zhao; Xinyu Zhou; Hengtao Li; Boyuan Wang; Guan Huang; Zheng Zhu; Xingang Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41128) · [PDF](https://arxiv.org/pdf/2612.41128)
- Tags: MF-OPD, on-policy-distillation, flow-VLA, multi-task, confidence
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

フロー方策の決定論的サンプリングを確率化し、学生の軌跡に対するステップ単位の蒸留を連続動作チャンクへ適用。

**主な貢献**

学生観測を保持するバッファでオンライン教師相互作用を削減し、分布外の教師信頼性で重み付け。シミュレーション・実機の複数操作タスクで比較。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models

- ID: `VLA-0409`
- Published: 2026-12-24
- Authors: Hankyeol Kim; Jinwoo Park; Woojun Lee; Jaeik Park; Pilsung Kang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41035) · [PDF](https://arxiv.org/pdf/2612.41035)
- Tags: WSP4VLA, weight-space-programming, visual-projection, cross-task, retention
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

LLMが重み編集規則をコードとして生成し、清浄画像と変化画像間で視覚射影の出力を合わせる。編集規則の再利用と編集重み自体の転移を別評価。

**主な貢献**

カメラ回転時SmolVLAは他タスク更新の転用59.6→58.0%、タスク別に同じ規則を再実行77.7%。共同編集の改善と清浄画像での能力退行を分離。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### DexTrust: Learning Dexterous Manipulation from Noisy Hand-Object Estimates in Monocular Videos

- ID: `VLA-0408`
- Published: 2026-12-24
- Authors: Haoxuan Xu; Yinghao Liu; Chengfeng Zhao; Haoran Xu; Yao Sun; Liang Pan; Yuan Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40788) · [PDF](https://arxiv.org/pdf/2612.40788) · [Project](https://haoxuanxu1024.github.io/DexTrust/)
- Tags: DexTrust, human-video, residual-RL, contact-gating, retargeting
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

単眼動画から推定した手・物体姿勢のノイズに対し、指先力で接触を判断し、接触前は手物体距離、接触後は物体動作を報酬の中心に切り替える残差RL。

**主な貢献**

誤差の重要性が接触前後で異なることを利用し、参照の偏り補正と到達済み接触前状態からの再開を組み込む。複数データ・3種の多指手で評価。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。一次資料リンク先の公式projectを確認。 公式projectに対応するGitHubは静的サイトの内容のみ確認、学習コード実体・重み・実装ライセンス未確認。

### SuTaR: Surrogate-Guided Tactile Residual Learning for Vision-Language-Action Models

- ID: `VLA-0407`
- Published: 2026-12-24
- Authors: Bo Yin; Jingyun Chang; Yifan Chen; Kaiyou Song
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40558) · [PDF](https://arxiv.org/pdf/2612.40558)
- Tags: SuTaR, tactile-residual, flow-matching, surrogate, contact
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結した触覚エンコーダと軽量アダプタを用い、動作専門器の中間特徴を接触条件付き残差で補正。学習時のみ代理モデルが有効な補正候補を探索する。

**主な貢献**

現行方策で予測誤差を減らす候補だけを残差教師に採用する。実機3タスク平均62.7%対代理誘導なし49.3%とGR00T26.7%。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Constrained Chunking: Online Policy Optimization for Contact-Rich Manipulation via Inference-Time Refinement

- ID: `VLA-0406`
- Published: 2026-12-24
- Authors: Yuxing Qin; Shuai Tian; Yuhui Chen; Yupeng Zheng; Mingcai Zhou; Zhengtao Zhang; Haoran Li; Dongbin Zhao
- Venue: IEEE RA-L (accepted, arXiv)
- Links: [Paper](https://arxiv.org/abs/2612.40531) · [PDF](https://arxiv.org/pdf/2612.40531)
- Tags: Constrained-Chunking, online-RL, contact-cost, action-refinement, force
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

報酬を最大化する方策とコストを推定する微分可能なcriticを分離し、実行前に高コストを予測した動作チャンクを修正するオンラインRL。

**主な貢献**

修正済み動作を学習データに戻して低コスト行動を方策へ内在化。4実機タスクで最大接触力と予測コスト境界違反を低減、収束約1.5倍を報告。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。採択会議はarXivの著者コメントに基づく。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### The cost of repeated robot reconfiguration: an experimental comparison of imitation learning and conventional programming

- ID: `VLA-0403`
- Published: 2026-12-24
- Authors: Joung Min Choi; In Seon Jang; Hyun Jong Na; Jin Young Suh; Si Chan Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.40286) · [PDF](https://arxiv.org/pdf/2612.40286)
- Tags: changeover, imitation-learning, industrial-robot, operator-time, cost-model, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

多品種少量生産でのロボット再設定を模倣学習と従来プログラム修正で比較し、作業者の拘束時間、セル停止時間、費用を測定する。

**主な貢献**

27ジョブずつの2系列で模倣学習は作業者時間63%減だが段取り時間38%増。学習中の作業者再配置と集計期間が損益分岐を変える。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML実験・費用分析: 54比較中53で労働削減。学習中別業務をする仮定では労働+計算費が2系列48%/69%減、アイドルなら82%/7%増。セル機会費用は別。

### What Should We Collect Next? Budget-Aware Data Mixture Allocation for Policy Hill Climbing

- ID: `VLA-0401`
- Published: 2026-12-23
- Authors: Xinyuan Liu; Ransalu Senanayake
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39999) · [PDF](https://arxiv.org/pdf/2612.39999)
- Tags: BudgetMix, data-mixture, collection-cost, policy-hill-climbing, surrogate
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

方策を再学習・評価する反復で、各データ源の異なる収集費用とタスク別学習効果を代理モデルで見積もり、予算内の追加教示配分を更新する。

**主な貢献**

成功率の上昇と飽和をタスク別に予測して全目標到達の累積収集費用を最適化する。5シミュレーション設定とUnitree G1物理試験で最大半減と報告。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 HTML表I–III: 目標全て50%に同時到達、3seedでPeg-Regions 957±151→699±100教示、Cube-3Task 320±55→279±29。最大半減は全条件共通ではない。

### VALID: Validation Aware Leaf Influence-weighted Data Mixing for Physical AI Fine-tuning

- ID: `VLA-0390`
- Published: 2026-12-23
- Authors: Anjali Parashar; Apoorva Sharma; Heng Yang; Wenhao Ding; Zheng Lian; Chenyu Zhang; Boris Ivanovic; Chuchu Fan; Marco Pavone; Rachel Luo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38122) · [PDF](https://arxiv.org/pdf/2612.38122)
- Tags: VALID, data-mixing, influence-estimation, fine-tuning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

操作・走行のデータをシナリオ属性で細分化し、少数の影響測定から階層ベイズ推定で対象環境向けの学習混合比を決める。

**主な貢献**

属性を共有するデータ単位間で推定を補い、検証集合を基準にKL制約付きのサンプリング比更新を行う。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### ForceSteer: Force-Guided Noise and Compliance Steering for Real-World VLA Reinforcement Learning

- ID: `VLA-0386`
- Published: 2026-12-22
- Authors: Yuxuan Xiao; Changtong Chen; Yao Li; Shuai Shao; Weikai Shi; Zhimeng Zhao; Meng Wang; Ruoyu Pang; Jianmin Ji; Yanyong Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.37085) · [PDF](https://arxiv.org/pdf/2612.37085)
- Tags: ForceSteer, force-guided-RL, noise-steering, compliance
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚・身体状態・力トルク履歴から事前学習VLAの行動ノイズを変更し、高頻度力制御によるコンプライアンスを組み合わせる。

**主な貢献**

潜在ノイズを低次元ブロックに分解し、過大力・力変動・急動作を罰する報酬を用いる。実機接触課題で成功率と組立時ピーク力を評価。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Successful, but Lucky: Policy-Free Physical Health Checks and Repair for Robot Demonstrations

- ID: `VLA-0384`
- Published: 2026-12-22 · Updated: 2026-12-30
- Authors: Jie Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36489) · [PDF](https://arxiv.org/pdf/2612.36489)
- Tags: supporting-foundation, demonstration-curation, physics-robustness, repair
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測上成功したデモでも質量・摩擦変化で失敗するものを、記録目標の閉ループ再生で抽出しロボット間のデータ系譜を利用して置換する。

**主な貢献**

挿入2タスク4アームのデモを調査し、flagされた905件中677件に頑健な代替を確認。Square-IIWAで380/1000件を修復し物理摂動下BC58.0→80.3%（シミュレーション）。 v2追加比較：同一配置・source比の10seedで再検査なし70.2%、あり79.7%（物理摂動+9.5pp）。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 公開HTMLを取得し、関連する手法・評価記述を照合。全比較の追試なし。 公開コード・重み・実装ライセンスは個別未確認（unknown）。 12/31：v2 12/30の要旨とnominal/mass&amp;friction/impulse/CoMの10seed再検査表を確認。元の5seed比較と区別。

### HATSUNE: Human-Reset-Aware Temporally Local Residual Policy for Online VLA Adaptation

- ID: `VLA-0375`
- Published: 2026-12-21
- Authors: Kaneyoshi Hiratsuka; Satoshi Yamamori; Jun Morimoto
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.34118) · [PDF](https://arxiv.org/pdf/2612.34118)
- Tags: HATSUNE, residual-policy, autonomous-retry
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLAの把持局面に限定して残差方策を更新し、逆再生で短区間を反復する。

**主な貢献**

LIBERO-Plus6課題で4回の人リセット以内に成功率を改善し、5課題でDSRLとEXPO-FTより14〜63ポイント上回ると報告。実機検証ではない。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### Scaling Embodiments for Robot Manipulation

- ID: `VLA-0373`
- Published: 2026-12-18
- Authors: Bo Ai; Shresth Grover; Darin Djapri; Etienne Casanova; Marcel Torne; Yixuan Huang; Jiankai Sun; Tom Silver; Anirudha Majumdar; Dhruv Shah; Chelsea Finn
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.31577) · [PDF](https://arxiv.org/pdf/2612.31577)
- Tags: CORES, embodiment-token, sim-to-real
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

多数の形態をシミュレーションで生成し、機体情報を明示トークンとして政策を条件付けする。

**主な貢献**

86,000の生成形態・140万デモを公開ロボットデータと併用し、未学習の実機TidyBotとYAMへの転移を報告。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### ReCo: Reactivating and Consolidating Skill Engrams for Continual Vision-Language-Action Learning

- ID: `VLA-0371`
- Published: 2026-12-18
- Authors: Xinyuan Yuan; Yangbo Feng; Wandong Zhang; Kailun Yang; Zhao Chen; Yukun Zuo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30528) · [PDF](https://arxiv.org/pdf/2612.30528)
- Tags: continual-learning, adapters, skill-reuse
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

過去の実演を保存せずに新しいVLAスキルを学び、既習スキルも維持する。

**主な貢献**

過去・現在のアダプタから隠れユニットを固定予算で選択し、統合時に検証損失が悪化すれば蒸留で補う。LIBEROのAUCを評価。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### What Your Policy Cannot See: Robot Data Curation via Observability Estimation

- ID: `VLA-0366`
- Published: 2026-12-17 · Updated: 2026-12-22
- Authors: Tian Gao; Zhengxu Yan; Anubha Mahajan; Rohan Tan Bhowmik; Joey Hejna; Dorsa Sadigh; Chelsea Finn
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29411) · [PDF](https://arxiv.org/pdf/2612.29411) · [Project](https://focus-observability.github.io/)
- Tags: FOCUS, demonstration-curation, observability, conditional-mutual-information, view-history
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

方策の観測だけからデモ行動を説明できるかを調べ、現在の観測に補助視点や過去画像を加えると行動分布が大きく変わるエピソードを選別する。補助映像は採点時だけで、実行時の入力には加えない。

**主な貢献**

観測の有無での条件付き行動分布のKL差を用いてデモを順位付け。60%を残したπ0.5学習は、シミュレーション2・実機4課題平均で全データ学習より追加視点版+17.2ポイント、履歴版+23.8ポイント。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv v1 §4–5、Fig. 4、Appendix A.1を確認。各条件1学習方策、評価は各シミュレーション課題100・各実機課題20回。QoQとの比較はシミュレーション2課題のみ。両入力が接触を捉えない場合に低KLは観測可能性を保証しない。 公式プロジェクトのコードボタンはComing soonで無効。重みと実装ライセンスは未確認。 12月23日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価は旧確認記録に基づく。 改訂要旨は6課題で平均20.5ポイント向上（60%デモ保持）と記載。旧版の視点・履歴別値は旧本文の条件であり最新版の詳細未再検証。 v2本文Fig.4・結論で追加視点+17.2・履歴+23.8ポイントの2方式平均が20.5ポイントであることを確認。

### DexLoop: A Scalable, Generalizable, Asynchronous Learning System for Real-World Robot Post-Training

- ID: `VLA-0365`
- Published: 2026-12-17
- Authors: Long Yang; Xiaohang Shi; Xianchi Deng; Chao Wang; Siyu Zhang; Biao Wang; Zhiyu Duan; Ze Yu; Botao Liu; Kangjun Guo; Jie Zhao; Kai Liu; Bin Xie; Tiancai Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29272) · [PDF](https://arxiv.org/pdf/2612.29272) · [Project](https://dexmal.github.io/dexloop/)
- Tags: DexLoop, robot-post-training, edge-cloud, human-intervention, asynchronous-learning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実機上の推論・介入とクラウド側の収集・学習を分離し、データとチェックポイントを非同期に更新する事後学習基盤。要求行動、安全上限適用後の指令、実測状態をログ上で分ける。

**主な貢献**

Dexmal Mirrorで16課題の自律試行平均93.1%。同一初期重み・ハードの3課題比較では、反復オフラインSFT＋HG-DAgger比で事後学習の総所要時間3.9–8.3倍短縮、操作者の収集時間を半減。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 Tables 1/3/4を確認。自律評価は各課題20回、ワークフロー比較は各課題・条件1ラン。1–16台の基盤評価と単一課題成功率は別条件。 公式プロジェクトでシステム説明と動画を確認。対象の実装・学習済み重み・ライセンスは未確認。

### Ego2Robot: Generating Object-Centric Robot Demonstrations from Egocentric Videos with Astra

- ID: `VLA-0359`
- Published: 2026-12-17
- Authors: Jianli Sun; Yonglin Tian
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28251) · [PDF](https://arxiv.org/pdf/2612.28251) · [Code](https://github.com/spencerjlsun/ego2robot-sim) · [Project](https://spencerjlsun.github.io/ego2robot-sim/)
- Tags: Ego2Robot, egocentric-video, simulation-replay, object-centric, retargeting
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

単眼の人間作業映像から、手の姿勢を直接写さず、物体の移動目標・支持面・接触制約を推定する。動く物体とロボットを選択的にシミュレートし、固定背景は登録済み映像として残す。

**主な貢献**

64軌道の可視ペア3,005件で物体中心誤差の中央値を画像対角比11.11%から4.98%に減らしたと報告。異種アーム・グリッパへの再計画と模倣学習をMuJoCoで検証。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 Tables 1–4・制限節を確認。人間映像は実世界だが、ロボット再生と閉ループ評価はシミュレーション；実機グリップの成績ではない。 公式GitHubでego2robot実装を確認。ルートに実装ライセンスを確認できず、公開軌道資料は学習済み重みと別。

### Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation

- ID: `VLA-0352`
- Published: 2026-12-16
- Authors: Zhonghao Yan; Hao Chen; Nuowei Han; Di Wu; Xuheng Zhang; Odin Zhang; Peng Jia; Pheng-Ann Heng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.26675) · [PDF](https://arxiv.org/pdf/2612.26675) · [Code](https://github.com/zzzyzh/ReOPD) · [Project](https://zzzyzh.github.io/reopd.github.io/)
- Tags: on-policy-distillation, reinforcement-learning, sparse-reward, human-correction
- Model size: 1B student / 4B teacher
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

VLAの学習で、教師モデルによる密な指導と環境報酬のどちらを優先するかを変えながら、離散行動と連続行動の両方で小型方策を改善する。

**主な貢献**

主となる更新と同じ向きの副信号のみ残すReOPDを提案。LIBERO・RoboTwin 2.0の評価で1B生徒が対応する4B教師を上回り、実機版では自律ロールアウトに人の修正区間を組み込む。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1本文・実験と公式プロジェクトを確認。公式GitHubには学習スクリプトとMIT LICENSEあり。公式HFに教師・warmupの公開safetensorsを確認したが、最終学習済み生徒と重みライセンスは未確認（https://huggingface.co/collections/zzzyzh/reopd）。

### Demonstration-Free VLA Adaptation by Inferring Actions from Task-Agnostic Probing

- ID: `VLA-0349`
- Published: 2026-12-16
- Authors: Donghyun Shin; Jimin Ryu; Byeonghwi Kim; Yejun Kim; Seongwon Cho; Jonghyun Choi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.25949) · [PDF](https://arxiv.org/pdf/2612.25949) · [Project](https://donghyun1228.github.io/projects/probe/)
- Tags: inverse-dynamics, deployment-shift, action-expert, task-agnostic-probing
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

カメラや行動座標系が変わったとき、新環境で作業の模範を撮り直さず、物体を扱わない短い試運転からVLAを適応する。

**主な貢献**

試運転の観測ペアから行動を逆推定する課題を既存の行動エキスパートに課し、層別の正則化で元の作業技能を保持する。視点変更と30度の行動座標回転を組み合わせたUR10eの評価で、約10分の対象側試運転を用い54.2%から92.4%へ改善。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1実験・付録、公式プロジェクトを確認。対象の実演なしであり対象環境のデータ不要ではない。公式ページはコード公開予定；新規コード・重み・ライセンスは未確認。

### Rethinking High-Fidelity View Synthesis: Simple Homography Augmentation for Viewpoint-Robust VLAs

- ID: `VLA-0347`
- Published: 2026-12-16
- Authors: Yusei Koen; Taiki Miyanishi; Yuta Oshima; Shu Morikuni; Daichi Azuma; Masahiro Suzuki; Yutaka Matsuo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.25825) · [PDF](https://arxiv.org/pdf/2612.25825)
- Tags: viewpoint-shift, homography, wrist-camera, geometric-augmentation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

外部カメラの訓練画像だけを2次元ホモグラフィで変形し、対応する手首画像と行動ラベルは変えずにVLAを微調整する。

**主な貢献**

高コストな新規視点合成を使わず、同データの無拡張学習よりRLBenchで11.8、LIBEROで16.4ポイント改善した。実機3タスクの外部カメラ2変更視点では平均12.2ポイント改善を報告した。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1要旨および実験・付録を確認。実機の追加学習比較は単一シードで、手首画像がある条件。新規コード・重み・実装ライセンスは未確認。

### A Few Minutes of Robot Motion Make Location Words Usable for a VLA

- ID: `VLA-0342`
- Published: 2026-12-15
- Authors: Zhengcheng Shen; Florian Fleckner; Volodymyr Shcherbyna; Jiaming Wang; Jens Lambrecht; Linh Kästner
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.23524) · [PDF](https://arxiv.org/pdf/2612.23524)
- Tags: spatial-language, shortcut-learning, contact-free-data, intervention
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

固定に近い物体位置を覚えた方策に、手先基準の方向語と画像クロップ、ロボットが自動収録した非接触動作を加える。

**主な貢献**

シミュレーションの位置交換評価で、SimVLAは動作データ単独0.4%、位置入力のみ12.0%、併用67.8%。方向決定には開始時の操作者マークを使い、自律対象選択とは区別。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Learning What Not to See: Saliency-Guided Counterfactual Recomposition for Robust Vision-Language-Action Policies

- ID: `VLA-0338`
- Published: 2026-12-15
- Authors: Lei Zhao; Yongsheng Zhao; Ji Ge; Han Gao; Gongxin Yao; Deng Liang; Huimin Chen; Jiayin Deng; Ze'an Liu; Jingyao Tang; Xuanzhang Wen; Baoping Cheng
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24176) · [PDF](https://arxiv.org/pdf/2612.24176)
- Tags: counterfactual-augmentation, invariance, saliency, robustness
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動作損失の画像勾配が小さい領域を他の訓練シーンの内容で置き換え、照明も変えて、元の動作を保つように方策を学習する。

**主な貢献**

物体分割や推論時の追加処理を使わず、学習時に方策依存の反実仮想介入を行う。RoboTwin 2.0のランダム化50課題でπ0.5は48.1%から64.0%。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Under Pressure: Characterizing the Reliability of Learned Rewards in Real-World Robot Reinforcement Learning

- ID: `VLA-0336`
- Published: 2026-12-15
- Authors: Zhaolong Shen; Chenyu Su; Shijie Lian; Bin Yu; Xiaopeng Lin; Haipeng Cao; Weiwei Shang; Zhirui Zhang; Cong Huang; Kai Chen; Quan Quan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24602) · [PDF](https://arxiv.org/pdf/2612.24602)
- Tags: reward-shaping, proxy-reliability, completion, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

学習した進捗報酬の重みを変え、報酬改善が実際の作業完了と一致する範囲を実機操作3タスクで調べる。

**主な貢献**

報酬強度を変えるオンライン実験と、状態情報を使う診断用報酬との対照で不一致を切り分ける。固定データでの事前選別は事後検証で、実機検証の代替とはしていない。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### WeaveVLA: Should Long-Horizon Robot Policies Keep Their Weights Fixed?

- ID: `VLA-0335`
- Published: 2026-12-15
- Authors: Guodong Du; Wanyu Lin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24678) · [PDF](https://arxiv.org/pdf/2612.24678)
- Tags: WeaveVLA, hypernetwork, LoRA, long-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

指示・画像・機体状態を融合した文脈から、凍結VLAの視覚言語部と動作部に挿すLoRAを二つのハイパーネットが生成する。

**主な貢献**

各動作チャンクの問い合わせ時に重みを更新し、チャンク内のサンプリングでは再利用する。BEHAVIOR-1Kの50活動のシミュレーションでQwenPI\_v3は全課題達成34.5%、共有LoRA比4.7ポイント増。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Identifying Embodiment Gaps as Context for Cross-Embodiment Robotic Policy Learning

- ID: `VLA-0334`
- Published: 2026-12-15
- Authors: Zhaolong Shen; Chenyu Su; Xiaopeng Lin; Shijie Lian; Bin Yu; Haipeng Cao; Zishen Zhuang; Cong Huang; Kai Hu; Zhirui Zhang; Kai Chen; Quan Quan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24804) · [PDF](https://arxiv.org/pdf/2612.24804)
- Tags: INSIDE, system-identification, cross-embodiment, motion-grounded
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

共通の実測運動を基準に、指令から運動への関係と運動から画像への関係を別々の文脈に符号化し、複数機体で共有する方策を条件付けする。

**主な貢献**

統一動作表現に加え、機体ごとの観測・動力学を履歴から識別する。実機双腕3機種の同一デモによる比較で、プール学習42.6%に対し平均60.7%。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Camera is All You Need: Teaching VLA Contact-rich Manipulation without Force Sensors

- ID: `VLA-0333`
- Published: 2026-12-15
- Authors: Wenrui Xie; Ziyu Wan; Jialong Li; Davide Tateo; Maj Stenmark; Lin Zhao; Volker Krueger
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.24864) · [PDF](https://arxiv.org/pdf/2612.24864)
- Tags: ExTra, contact-rich, proprioception, torque-estimation, residual-policy
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

柔軟なアームの指令位置と実到達位置の差を接触動作に利用し、VLAが実到達軌道、軽量な残差器が接触時の位置オフセットを予測する。

**主な貢献**

モータ努力量と関節運動から推定した外力トルクを残差器に入力し、専用力センサーを追加せずに学習。著者の実機4課題でπ0.5の成功率は40%から85%。画像だけで接触力を推定する手法ではない。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### PHABS: A Handheld Haptic Device for Force-Annotated Bimanual Teleoperation Data

- ID: `VLA-0331`
- Published: 2026-12-12
- Authors: Calvin Joyce; Vela Benedicto; Jake Honma; Thejo Tattala; Florian Richter; Tania Morimoto; Ananya Rao; Michael Yip
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.20216) · [PDF](https://arxiv.org/pdf/2612.20216)
- Tags: supporting-foundation, PHABS, force-annotated-data
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

両手の把持力と手の間に働く内力を提示する手持ち型の遠隔操作装置。力の記録を伴うデモを、10人の操作者とシミュレーション上の従動機で評価した。

**主な貢献**

両手が互いを押す構造で机に固定せず内力を提示し、壊れやすい対象への過大な力を減らす。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。

### Toward Observability in Physical AI: Offline Diagnostics for Imitation-Learning Policies in Robotics

- ID: `VLA-0330`
- Published: 2026-12-11
- Authors: Sameer Shah
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.19325) · [PDF](https://arxiv.org/pdf/2612.19325) · [Code](https://github.com/sameershah21/physical-ai-observability)
- Tags: supporting-foundation, ACT, offline-diagnostics
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

学習後のファイルから模倣学習のチェック項目を計算し、更新不足、入力への依存、学習時からのデータずれなどを順番に診断する。

**主な貢献**

実機での失敗の見た目だけでは分からない問題を、ACTの損失や入力への感度を使って切り分ける。推奨閾値の一般化は未確認。

**確認記録**

- Checked: 2026-12-15 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 実装 MIT: https://github.com/sameershah21/physical-ai-observability/blob/main/LICENSE 。 重み: https://huggingface.co/sameer-s1/act-ball-in-the-hole 。 実験で用いたACTの一例についてモデルファイル一覧を確認（モデルカード上Apache-2.0）。診断器の学習済み重みを意味しない。

### BoCon: An Extremely Low-Cost Universal Robot Teleoperation Framework

- ID: `VLA-0325`
- Published: 2026-12-11
- Authors: Meilin Suo; Huanxu Lin; Jun Xie; Xiaoguang Ma; Fuhai Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17981) · [PDF](https://arxiv.org/pdf/2612.17981) · [Code](https://github.com/box2ai-robotics/bocon)
- Tags: supporting-foundation, teleoperation, game-controller
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

市販ゲームコントローラーを使い、複数種類のロボットアームから操作デモを収集する。操作入力と関節の対応付けを実機とシミュレーションで調べた。

**主な貢献**

安価な汎用入力と、関節角度の整合・速度近似を用いる制御を組み合わせたデモ収集基盤。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 公式リポジトリで実装ファイルを確認したがLICENSEファイルは空で、実装の許諾条件を未確認。

### A Generalist via Latent Actions for Real-World Robot Manipulation

- ID: `VLA-0322`
- Published: 2026-12-11 · Updated: 2026-12-17
- Authors: Jung Min Lee; Kyuhwan Shim; Dowon Kim; Jisung Kim; Sihaeng Lee; Seung Hwan Kim; Jinhyung Kim; Jungwoo Lee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18079) · [PDF](https://arxiv.org/pdf/2612.18079) · [Project](https://lgai-research.github.io/GLA/)
- Tags: GLA, MVP-LAM-v2, latent-action
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

約1.41万時間の異種動画から潜在行動を抽出し、ロボット行動と併せてVLAを事前学習する。未見タスク・シーンで実機評価を行った。

**主な貢献**

視点が異なっても一貫するタスク関連の潜在行動を学習し、行動ラベルのない動画をVLA事前学習に取り込む。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 arXiv v2の表1・本文・詳細表を確認。タスク別微調整後のシミュレーションRoboCasa-GR1 Tabletop平均成功率の記載が58.0%から60.8%に改訂された。実機の結果とは別で、独立再現ではない。公式プロジェクトのCodeはComing soon、重み・実装ライセンスは未確認。

### Σ-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration

- ID: `VLA-0321`
- Published: 2026-12-11
- Authors: Sheng Yin; Rui Li; Jiabao Tang; Yingzhu Wang; Hanfang Liang; Qingyao Xu; Zibo Zhou; Jiayue Du; Weixin Li; Yue Hu; Yunhong Wang; Siheng Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18396) · [PDF](https://arxiv.org/pdf/2612.18396) · [Project](https://shengyin1224.github.io/sigma0-humanoid/)
- Tags: Sigma-0, achieved-geometry, cross-source-demonstrations
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ヒューマノイドの遠隔操作と人間のモーションキャプチャを、頭部・胴体基準・手首の姿勢および指先位置として統合する。Unitree G1の全身操作で評価した。

**主な貢献**

指令の共通化ではなく、実際に達成した幾何を学習ラベルにして、同一の全身制御器から実行する。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 公式GitHubにはサイト素材を確認。学習実装やモデル重みとは区別。

### Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners

- ID: `VLA-0323`
- Published: 2026-12-10
- Authors: Hyeongmin Lee; Seonghu Jeon; Sunghwan Hong; Jaeyoon Jung; Suhwan Choi; Jin Hyeon Kim; Seungryong Kim; Yunsung Lee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.17541) · [PDF](https://arxiv.org/pdf/2612.17541) · [Code](https://github.com/worv-ai/collaparte) · [Project](https://worv-ai.github.io/collaparte/)
- Tags: CollaParte, Fermata, temporal-shift, benchmark
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

共同作業者の動きの時間差が、デモ学習したロボット方策に与える影響を検証する。待機中の教師チャンクに、合図の後に始めるべき動作が含まれることに着目した。

**主な貢献**

パートナーのタイミングをずらすベンチマークで、時系列の抜け道に頼る方策と、時間変化に頑健な学習法を比較した。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 実装LICENSEはApache-2.0。 https://github.com/worv-ai/collaparte/blob/main/LICENSE

### Live Imitation: Robot Learning in Minutes

- ID: `VLA-0320`
- Published: 2026-12-10
- Authors: Aneesh Muppidi; Lars Ankile; John Hua Yao; Ajay Sridhar; Brian Kim; Chelsea Finn
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16126) · [PDF](https://arxiv.org/pdf/2612.16126) · [Project](https://aneeshers.github.io/live-imitation/)
- Tags: supporting-foundation, interactive-imitation, online-learning, human-intervention, wall-clock
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人間がロボットの誤動作を修正する間に方策を並行学習し、最新の重みをエピソード途中でも使う。オフラインデモや事前学習なしで始め、難しい場合は残差強化学習を追加する。

**主な貢献**

介入の収集と更新を交互に止めず、今の方策に対する修正を集める。サンプル数だけでなく起動からの実時間で比較した。

**確認記録**

- Checked: 2026-12-13 · Review: verified
- arXiv v1書誌・初稿日を確認。要旨と学習手順確認。9つの実機両腕タスク、うち7タスクで17〜40分・88〜100%は任意の残差RLを含む結果。言語条件付きVLAそのものではなくロボット方策の適応手法。

### When Does Tracking Error Matter in UMI? An Empirical Study of Pose Noise and Manipulation Performance

- ID: `VLA-0319`
- Published: 2026-12-10
- Authors: Hong Li; Yue Xu; Yankang Dong; Yujun Shen; Nan Xue; Yong-Lu Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16040) · [PDF](https://arxiv.org/pdf/2612.16040)
- Tags: supporting-foundation, UMI, pose-tracking, data-quality, imitation-learning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同じ運動を複数の姿勢トラッカーで同期記録して誤差を比べ、軌跡ノイズが実機の操作方策学習にどう影響するかを調べる。

**主な貢献**

相対姿勢と絶対姿勢のノイズを分けて評価し、クリーンな遠隔操作データを利用する二段階学習で劣化を緩和できるか検証する。

**確認記録**

- Checked: 2026-12-12 · Review: verified
- arXiv v1書誌・初稿日を確認。要旨とHTMLの評価構成を確認。記載の位置・角度の閾値は論文内のタスクと摂動設定での結果で、他の収集機器・操作の許容値ではない。arXiv掲載のプロジェクト先は取得できなかった。

### Asynchronous Sim-Real Co-training for On-Policy Robot Learning with Limited Real Hardware

- ID: `VLA-0317`
- Published: 2026-12-10
- Authors: Liangzhi Shi; Yinghan Wang; Yitao Wang; Bingwen Wei; Hongzhi Zang; Jiakai Zhou; Yajun Gao; Xinlei Chen; Tongtong Cao; Chao Yu; Yu Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16584) · [PDF](https://arxiv.org/pdf/2612.16584)
- Tags: sim-real, online-rl, ppo, policy-lag, residual-policy
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実機一台がリセット等で停止しても、シミュレーションと実機のロールアウト収集・最適化を独立に続けるオンライン強化学習。

**主な貢献**

取得可能量に合わせて実機データ比を調整し、新しいロールアウトを優先。方策の版ずれを考慮するPPO更新を、直接方策と凍結π0.5の残差方策双方に適用する。

**確認記録**

- Checked: 2026-12-12 · Review: verified
- arXiv v1書誌・初稿日を確認。§III–IV。評価は実機操作3タスク。基盤π0.5の公開重みと、本論文の残差方策の重み公開は別。

### MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos

- ID: `VLA-0315`
- Published: 2026-12-10
- Authors: Weiyu Zhao; Haozhe Xie; Shuo Yang; Sizhe Zhao; Huan Wang; Shuigen Wang; Qinglin Liu; Chenyang Wang; Shengping Zhang; Xiangyang Ji
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16918) · [PDF](https://arxiv.org/pdf/2612.16918) · [Code](https://github.com/Weiyu0726/MiDiVLA) · [Project](https://weiyu0726.github.io/midivla/)
- Tags: MiDiVLA, latent-action, video-pretraining, multiscale-quantization
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

インターネット動画の量子化潜在を多段階で分析し、動作を表す擬似ラベルでVLAを事前学習してロボットデータに適応する。

**主な貢献**

動作の主成分を最粗スケールに寄せる制約と、複数時点の遷移を組み合わせる学習を導入する。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§III–VI・公式ページ確認。著者のEgoDex設定でFranka実機4課題平均38.7→61.7%。粗視化は全ての動作情報が単一スケールにあるという主張ではない。学習・出力スクリプトあり。一部上流LAPAはMITだが、リポジトリ全体の実装ライセンスは確認できず。リンク先の基盤重みとMiDiVLA学習済み重みを区別。

### Visual State-Attention Stagnation for Detecting and Escaping VLA Failures

- ID: `VLA-0313`
- Published: 2026-12-10
- Authors: Hyeonbeom Choi; Daechul Ahn; Taewook Kang; Jonghyun Choi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16143) · [PDF](https://arxiv.org/pdf/2612.16143) · [Project](https://hyeonbeomchoi.github.io/projects/vsas/)
- Tags: VSAS, AVS, runtime-monitor, failure-recovery
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚状態と行動に関わる視覚注意が連続してほとんど変わらない現象を、VLAの反復失敗を見つける信号に使う。

**主な貢献**

滞留スコアで小さな視覚変化の増幅を制御し、1判断1回の順伝播のまま失敗検出と行動の立て直しを試す。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–5・公式ページ確認。4方策を評価。停滞信号は接触の独立計測やすべての停止の原因同定ではない。

### ViewLA: Recovering Frozen VLA Performance through Active Camera Control

- ID: `VLA-0308`
- Published: 2026-12-09
- Authors: Woojin Jang; Seojin Ji; Junseo Park; Seungchan Kim; Hyung-Sin Kim
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.14488) · [PDF](https://arxiv.org/pdf/2612.14488)
- Tags: active-camera, frozen-VLA, pan-tilt-zoom, calibration
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

既知の訓練時カメラ条件に観測を近づけるため、ロボット自身のキーポイントと姿勢情報でパン・チルト・ズームを補正する。

**主な貢献**

方策を凍結したまま開始前と動作チャンク間に視点を補正。カメラ中心固定・訓練時パラメータ既知が前提。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML手法を確認。任意のカメラ移設や内部パラメータ未知の適応とは区別。

### Physical-Action Distillation: Learning VLA Policies from Heterogeneous Black-Box Teachers

- ID: `VLA-0307`
- Published: 2026-12-09
- Authors: Linglin Jing; Junpan Wu; Yuki Huang; bin Hu; Jun Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.14407) · [PDF](https://arxiv.org/pdf/2612.14407)
- Tags: distillation, black-box-teacher, action-normalization, flow-matching
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

混合方策が訪れた状態で教師の物理行動を取得し、生徒側の正規化でフローマッチングの教師信号にする。

**主な貢献**

異なる内部表現・正規化・チャンク長の教師を同じ学習枠で利用し、汎用デモを混ぜて既存技能の保持を試す。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML手法を確認。教師内部の速度場を直接蒸留する方法とは別。

### Structured Experience Distillation for VLA Self-Improvement

- ID: `VLA-0305`
- Published: 2026-12-08
- Authors: Yang, Yuchen; Wu, Yue; Zhang, Shilin; Wu, Wenhao; Xie, Xinyi; Wang, Rui; Wang, Pichao; Wang, Junyan; Sun, Zhenhong; Wang, Zhi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.12927) · [PDF](https://arxiv.org/pdf/2612.12927) · [Code](https://github.com/NJU-RL/StED)
- Tags: mcts, experience-distillation, action-value, self-improvement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

同じ状態からの複数の行動を木探索で試し、成功経路と代替行動の経験価値を蒸留する。改善した方策と新しい価値評価器を次の探索に戻す。

**主な貢献**

成功例の一律模倣ではなく、複数の行動を残しつつ探索から得た相対価値で学習重みを変える。PiPER-Xの6実機タスク集計で38.3%→57.8%。

**確認記録**

- Checked: 2026-12-09 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公式GitHubに設定・訓練コードを確認。リポジトリ全体の実装ライセンスと公開済み学習チェックポイントは未確認。

### The Illusion of Success: Why Valid Demonstrations Break Visuomotor Policies

- ID: `VLA-0355`
- Published: 2026-12-07
- Authors: Hanyun Cui; Lingwei Cao; Kangye Ji; Yuan Meng; Zhi Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.10781) · [PDF](https://arxiv.org/pdf/2612.10781)
- Tags: demonstration-curation, execution-prefix, pause-trimming, viewpoint-augmentation, closed-loop
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

完遂済みデモでも、実行チャンクと同程度以上の連続停止や撮影視点での対象の欠落により、学習後の閉ループ方策が停止・失敗し得ると分析する。停止区間の短縮、対象が見える視点での再描画、推論時の複数候補を組み合わせる。

**主な貢献**

同じ2倍の時間伸長でも、LIBERO-Goalのπ0.5は滑らかな低速化で成功46.2%／停止0.3%、連続停止挿入で4.4%／74.1%。停止短縮のみで成功57.8%；Franka FR3の2実機課題を合計すると7/40から16/40。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1 §III–V、Tables I/IIIを確認。実機結果はGR00T N1.7の停止短縮のみで、視点再描画を含む全系の検証ではない。正常な接触・制御待ちの無条件削除までは検証していない。論文はコード公開予定と記載。 実装ライセンスおよび学習済み重みは未確認。

### System 0.5: Learning to Restore Nominal VLA Execution Under Unknown Low-Level Changes

- ID: `VLA-0302`
- Published: 2026-12-05
- Authors: Yun, Sangho; Kim, Minsoo; Yu, Hwanjo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.08624) · [PDF](https://arxiv.org/pdf/2612.08624) · [Project](https://devsangho.github.io/System0.5-public/)
- Tags: frozen-VLA, control-interface, system-identification, nominal-execution
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結したVLAと低位制御器の間に、直近の命令と実測運動から動力学の変化を推定し、指令を補正する層を入れる。

**主な貢献**

指令そのものではなく、名目上の機体で実際に生じる動きを追従目標にする。学習で見ていない8種の低位変化を含むLIBEROで、π0.5の成功率76.9%→84.7%。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 実行可能な学習済み重みは未確認。

### Dual-Channel Human Intervention Learning and Variable Residual Authority for Frozen-VLA Residual RL

- ID: `VLA-0297`
- Published: 2026-12-03
- Authors: Kamiguchi, Shohei; Cuccaro, Fabio; Hernandez, Cristian C. Beltran; Hamaya, Masashi
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05206) · [PDF](https://arxiv.org/pdf/2612.05206)
- Tags: human-intervention, residual-RL, frozen-VLA, critic, residual-authority
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLAの出力を小さな残差方策で修正し、人間の介入を複数の学習信号として使う。無加工で経験再生に入れる基準法と実機の3操作タスクで比較した。

**主な貢献**

介入で提案との差分を残差方策に教え、乗っ取り直前の自律行動をクリティックで抑え、人間の修正が現在の上限を超える頻度から残差の許容幅も調整する。

**確認記録**

- Checked: 2026-12-06 · Review: verified
- arXiv v1の初稿日・書誌・要旨を確認。要旨記載の同一許容幅の追加比較を確認。公開実装・重み・実装ライセンス未確認。

### DemoPrior: Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks

- ID: `VLA-0294`
- Published: 2026-12-03
- Authors: Liu, Minghao; Zhang, Xueyi; Bista, Hrishika; Wang, Kai; Wang, Tianyi; Cheng, Jielong; Li, Lei; Zhao, Xun
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06043) · [PDF](https://arxiv.org/pdf/2612.06043) · [Project](https://demoprior2026.github.io/)
- Tags: DemoPrior, one-shot, video-demonstration, action-prior, unseen-tasks
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

単一の実演動画を条件として、タスク専用の重み更新なしで未見の操作を行う。実機ロボット、人間、生成動画、シミュレーションの実演を用いた評価を報告する。

**主な貢献**

実演から対象や相互作用の意味と、タスクに対する相対位置関係を抽出して現在の場面に移し、行動の下書きを作る。フロー型方策が新しい観測に基づき下書きを閉ループで修正する。

**確認記録**

- Checked: 2026-12-06 · Review: verified
- arXiv v1の初稿日・書誌・要旨と本文の手法・評価節を確認。公式プロジェクトあり。公式GitHubはREADMEのみでコード公開予定と記載。実装・重み・実装ライセンスは確認できず。

### SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning

- ID: `VLA-0293`
- Published: 2026-12-03
- Authors: Aditya Dutt; Rong Xue; Benjamin J Kolligs; Junjie Ye; Yuliang Guo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06289) · [PDF](https://arxiv.org/pdf/2612.06289)
- Tags: SuGA, gradient-conflict, multi-task, noise-scheduling, LoRA
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

接触操作のマルチタスク事後学習で、勾配干渉がノイズ水準や視覚・言語・行動モジュールごとに変わることを分析する。

**主な貢献**

タスクとノイズのサンプリング調整に加え、モジュール別の勾配ゲートとタスク別LoRAを使う。シミュレーションと実機双腕操作の双方で比較。

**確認記録**

- Checked: 2026-12-05 · Review: verified
- arXiv v1の書誌・初稿日・要旨とPDFリンクを確認。 公開実装・重み・実装ライセンスは未確認。

### LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts

- ID: `VLA-0287`
- Published: 2026-12-03
- Authors: Bofang Jia; Runxu He; Xinyang Song; Fengyin Ke; Jingbo Gao; Qi Zhang; Wei Xiao; Zhenyu Wu; Haichao Liu; Haoqian Wang; Shizhe Zhang; Jingsong Liang; Yingqi Zheng; Peizhi Tang; Minghui Lin; Yuquan Xue; Xiaofeng Wang; Zheng Zhu; Wanhua Li; Ziwei Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06147) · [PDF](https://arxiv.org/pdf/2612.06147) · [Code](https://github.com/BofangJia/LoopEngine) · [Project](https://bofangjia.github.io/LoopEngine/)
- Tags: LoopEngine, deployment-rollouts, binary-feedback, recursive-post-training
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

汎用ロボット方策を再実行して蓄積した成功・失敗軌跡を使い、二値のタスク結果だけで反復的に追加学習する。

**主な貢献**

成功軌跡の模倣に、同じタスクの現ラウンドと前ラウンドを基準にした相対フィードバックを加える。現ラウンドの結果が一様でも、過去の結果を比較に使える。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXivのv1投稿履歴・要旨・HTML本文の§3–4を確認。公式実装のApache-2.0と、著者のHugging Faceコレクション https://huggingface.co/collections/bofang1227/loopengine の4モデルで非ゲートのparamsファイル一覧を確認。重みのライセンスと動作は未確認。

### EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments

- ID: `VLA-0284`
- Published: 2026-12-02
- Authors: Li, Chengyang; Xu, Bai; Su, Chi; Li, Anqi; Sun, Haowen; Wu, Kui; Lin, Li; Shi, Yiming; Ren, Jinshan; Tian, Fengrui; Li, Chenhao; Schmitz, Maximilian; Dou, Zhiyang; Wu, Zhen; Wang, Zihan; Xie, Shuangyu; Chen, Kaiyuan; Chen, Yuxin; Tian, Thomas; Ivanovic, Boris; Wang, Yi Ru; Hou, Kolento; Kuang, Yuxuan; Yao, Xiangtong; Xie, Yi; Lei, Jiahui; Zhu, Wentao; Wang, Yizhou; Duan, Yueqi; Long, Mingsheng; Ding, Mingyu; Knoll, Alois; Peters, Jan; Kragic, Danica; Billard, Aude; Katzschmann, Robert; Shah, Dhruv; Matusik, Wojciech; Pavone, Marco; Gupta, Abhishek; Fox, Dieter; Tomizuka, Masayoshi; Goldberg, Ken; Malik, Jitendra; Li, Zhaoshuo; Liu, C. Karen; Wu, Jiajun; Yang, Jianfei; Song, Shuran; Fan, Linxi "Jim"; Liu, Ming-Yu; Abbeel, Pieter; Wu, Jialong; Liu, Fangfu; Lyu, Jiangran
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.04362) · [PDF](https://arxiv.org/pdf/2612.04362) · [Code](https://github.com/MirroS-Lab/EmbodiVerse) · [Project](https://embodiverse.github.io)
- Tags: benchmark, cross-embodiment, sensor-fault, supporting-foundation
- Model size: unknown / 未確認
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

143種の機体と1,000タスクを含む、シミュレーションの物理AI評価基盤。通常条件に加え、構成情報の欠落やセンサー・アクチュエータの故障も扱う。

**主な貢献**

見慣れない機体での移動・操作と故障への適応を横断評価する。公開SDKとシミュレーション資産の配布条件は別。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公開SDK・例・テストと用途を限定するLICENSE本文を確認。個別のシミュレーション資産や評価器の配布・ライセンスとは区別。方策重み未確認。

### Can the General Public Teach Robots Using Vision-Language-Action Models? A Study on the Utility of VLAs and Data Collection Interfaces for Diverse User Populations

- ID: `VLA-0279`
- Published: 2026-12-01 · Updated: 2026-12-21
- Authors: Weiwei Gu; Prabin Kumar Rath; Prabhath Adireddi; Kartikay Milind Pangaonkar; Anmol Gupta; Anant Sah; Anudeep Sai Gottapu; Nakul Gopalan
- Venue: HRI 2027
- Links: [Paper](https://arxiv.org/abs/2612.02385) · [PDF](https://arxiv.org/pdf/2612.02385) · [Code](https://github.com/prabinrath/lerobot/tree/vla_hri) · [Project](https://prabinrath.github.io/vla-user-study-webpage/)
- Tags: human-study, data-collection, teleoperation, accessibility
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

若年・高齢成人を対象に、卓上操作でVLAへの言語指示と人による操作を比較し、若年群ではGELLOとVRによる実演収集も検討した。

**主な貢献**

実演を教える課題の違いが事後学習の成績に影響した一方、この実験では収集機器の差は有意と判定されなかった。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。HRI 2027の会議名はarXivコメント。 12月23日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価は旧確認記録に基づく。 公式project到達を確認。HRI 2027の会議表記も確認。 公式projectがリンクするLeRobotのvla\_hriブランチの公開ツリーとApache-2.0 LICENSE（https://github.com/prabinrath/lerobot/blob/vla\_hri/LICENSE）を確認。全実験環境の再現は未検証。

### CUE-VLA: Adaptive Reuse and Grounded Refinement for Efficient and Reliable Manipulation

- ID: `VLA-0278`
- Published: 2026-12-01
- Authors: An, Yi; Zhang, Ziling; He, Zijue; Zhou, Jingtang; Sun, Yujia; Gao, Qing; Ju, Zhaojie
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.01383) · [PDF](https://arxiv.org/pdf/2612.01383) · [Code](https://github.com/chelseaalex/CUEVLA)
- Tags: query-reuse, latency, target-grounding
- Model size: 2.96M additional trainable parameters
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

凍結VLAの過去の計画を、対象物の対応付けと最近の動作履歴に基づいて補正・再利用する。RoboTwin 2.0とLIBERO-Objectで評価した。

**主な貢献**

再問い合わせの判断を新旧コマンドの不一致から学び、問い合わせを省いたときの時間アンサンブル後のコマンドも直接教師にする。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公開リポジトリのsrc・設定・LICENSEを確認。専用重みは未確認。

### iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation

- ID: `VLA-0277`
- Published: 2026-11-30
- Authors: Rojas, Miguel; Araya, Mauricio
- Venue: IEEE ICDL 2026
- Links: [Paper](https://arxiv.org/abs/2612.00389) · [PDF](https://arxiv.org/pdf/2612.00389) · [Project](https://camada-utfsm.github.io/icub-lerobot/)
- Tags: teleoperation, data-collection, iCub, VR
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VRでiCubを操作し、固有感覚・視線・触覚をLeRobot形式へ記録する収集基盤。検証はMuJoCoの片腕実証で、実機や両腕への対応は設計上の位置づけ。

**主な貢献**

ヒューマノイドの複数センサーを、VLA学習に使える共通のデータ形式に接続した。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式プロジェクトのGitHubはサイト資料のみ確認。実装と重みの配布は未確認。IEEE ICDL 2026の採択表記はarXivコメント。

### RAPID: Architecture-Agnostic Post-Training for Real-World Humanoid Manipulation

- ID: `VLA-0276`
- Published: 2026-11-30
- Authors: Kun Song; Luyao Zhang; Wenqi Ge; Yin Zhang; Zejia Liu; Tengye Xu; Dongjie Yu; Zhen Fu; Hua Chen; Jia Pan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.41658) · [PDF](https://arxiv.org/pdf/2611.41658) · [Project](https://song-kun.github.io/RAPID/)
- Tags: humanoid, black-box-distillation, human-intervention, offline-rl
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLA・WAMなどのブラックボックス教師を使い、教師の重みを参照せず小型のヒューマノイド全身方策を後学習する。

**主な貢献**

事前蒸留・教師が引き継ぐオンポリシー蒸留・人間の連続的な介入からのチャンク単位IQLを組み合わせる。

**確認記録**

- Checked: 2026-12-01 · Review: verified
- arXiv書誌・投稿履歴・要旨を確認。HTML手法および公式サイトを確認。実機での報告は4課題。公開実装・重み未確認。

### DataForgeVLA: Fully Synthetic Manipulation Demonstrations for Vision-Language-Action Training

- ID: `VLA-0268`
- Published: 2026-11-25
- Authors: Sergei Kurchev; Iaroslav Kolomiets; Filipp Maksimov; Elizaveta Semenyakina; Miguel Altamirano Cabrera; Artem Lykov; Dzmitry Tsetserukou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34287) · [PDF](https://arxiv.org/pdf/2611.34287)
- Tags: DataForgeVLA, synthetic-demonstrations, video-to-action, LeRobot, RoboHaMeR
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

生成した操作動画にRGBから推定したロボット状態と行動を付け、VLMで選別する。公開データのカードは合成340エピソードと採否を記載する。

**主な貢献**

採用300エピソードのみでGR00T N1.6を追加学習し、単一物体の実機pick-and-placeで16/20成功。実データ105エピソード版の18/20との差は少数試行かつ学習データ構成が異なる。

**確認記録**

- Checked: 2026-11-28 · Review: verified
- arXiv v1 §§3–6。https://huggingface.co/datasets/mws-physical-ai/dataforgevla-340 の公開データ一覧とMIT表記を確認。アーカイブの中身は未取得。生成・ラベル抽出の完全な実装、実装ライセンス、重みは未確認。

### M²AdaptVLA: Multimodal Memory-Augmented Vision-Language-Action Model with Predictive Test-Time Adaptation

- ID: `VLA-0266`
- Published: 2026-11-25
- Authors: Liufan Tan; Tong Wang; Yuehao Yin; Jian Chen; Yihang Yin; Ying Qu; Wenyu Li; Ruyi Gan; Hao Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34560) · [PDF](https://arxiv.org/pdf/2611.34560) · [Project](https://tlf-tlf.github.io/M2AdaptVLAPage/)
- Tags: M2AdaptVLA, multimodal-memory, wrench, test-time-training
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚記憶と手首の力・トルク履歴を併用し、接触条件の変化に実行中に適応するVLA。

**主な貢献**

高速重みで視覚の過去を保持し、接触履歴をゲートで選ぶ。測定した力・トルクの予測誤差を使い、最終デノイズ段だけを通して低ランクアダプタを更新する。

**確認記録**

- Checked: 2026-11-27 · Review: verified
- arXiv書誌・公式PDFリンク・HTML §3–4・付録C/Dと著者ページ。論文の更新時間は制御全体の遅延ではない。コード・重み未確認。

### FailPoint-X: A Policy-Matched, Failure-Anchored Benchmark for Offline VLA Post-Training from Human Takeovers

- ID: `VLA-0265`
- Published: 2026-11-25
- Authors: Zirui Li; Yujie Yan; Jingxuan Qian; Yangang Ren; Haizhou Yin; Haoran Xu; Chen Lv
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33769) · [PDF](https://arxiv.org/pdf/2611.33769) · [Project](https://lzrbit.github.io/FailPoint_X/)
- Tags: FailPoint-X, human-takeover, failure-recovery, benchmark
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

同じπ0.5の自然失敗から人の復旧実演を集め、同じ状態に復元できる事後学習ベンチマークを作る。

**主な貢献**

失敗開始を区間で記録し、更新回数を揃えて復旧実演の効果を比較。難度L1–L3の復旧改善と通常開始での性能低下を分けて報告。

**確認記録**

- Checked: 2026-11-27 · Review: verified
- arXiv書誌・公式PDFリンク・HTML §3–5と著者ページ。論文記載のMIT実装 https://github.com/yujieyan81/failpoint-x は匿名で404、実装・ライセンス未確認。データ・重みは公開予定。

### DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering

- ID: `VLA-0261`
- Published: 2026-11-25
- Authors: Wang, Ruixiang; Yao, Xinyue; Zhou, Xuanning; Deng, Yueci; Su, Yongyi; Jia, Kui
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34671) · [PDF](https://arxiv.org/pdf/2611.34671) · [Code](https://github.com/RobbinW/DemoFoundry) · [Project](https://robbinw.github.io/DemoFoundry-Web)
- Tags: DemoFoundry, synthetic-demonstrations, coding-agents, generative-rendering
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

コード生成で物理シミュレータの操作を作り、行動ラベルを保ちながら生成レンダラで映像の見た目を実写に近づける。

**主な貢献**

実映像と代理映像の対応でレンダラを学習し、実行検査を通じて合成デモを選別する。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 手法・評価。MITの公開推論コード、 https://huggingface.co/RobbinWang123/demofoundry-h3 のレンダラ重み（別のLICENSE.model）、 https://huggingface.co/datasets/RobbinWang123/DemoFoundry の実映像・代理映像のペアを確認。全生成パイプラインやVLA重みとは別。 実装ライセンス: MIT (https://github.com/RobbinW/DemoFoundry/blob/HEAD/LICENSE)。

### CamAct: Learning Robotic Manipulation from In-the-Wild Videos via Camera Motion

- ID: `VLA-0260`
- Published: 2026-11-25
- Authors: Gu, Haoming; Qing, Yunpeng; Hou, Zhi; Zhang, Weinan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34257) · [PDF](https://arxiv.org/pdf/2611.34257)
- Tags: CamAct, egocentric-video, camera-motion, motion-supervision
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人の物体操作を含まない一般動画でも、カメラ運動を推定してロボット実演を補助する学習信号に使う。

**主な貢献**

カメラ運動から得た監督を実演データと併用し、物体操作動画に限定しない事前収集データの利用を検証。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 要旨・手法。LIBERO 96.40→98.10%、RoboCasa 365 22.96→29.32%は著者の対照設定。視点運動を教師として用いる結果で、任意の人動画から実行軌道を復元したわけではない。公開実装・重み未確認。

### Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs

- ID: `VLA-0259`
- Published: 2026-11-25
- Authors: Kratimenos, Agelos; Daniilidis, Kostas; Chatzipantazis, Evangelos
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.34914) · [PDF](https://arxiv.org/pdf/2611.34914)
- Tags: Cairn, object-centric, SE3-trajectory, test-time-steering
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

学習時と異なる物体配置や障害物に対して、凍結VLAの行動を保持物体の3次元経路で誘導する。

**主な貢献**

点群から生成した物体のSE(3)経路を、VLAの候補動作に合わせて選び直し、次のウェイポイントでノイズ除去を誘導する。

**確認記録**

- Checked: 2026-11-26 · Review: verified
- arXiv v1 手法・要旨。24.5%→95.1%は配置変更・障害物を含む著者のLIBEROシーン設定。通常LIBERO、LIBERO-PROおよび実機検証とは別。公開実装・重み未確認。

### OmniAct: One Policy, One Million Embodiments

- ID: `VLA-0255`
- Published: 2026-11-24
- Authors: Xiang Fan; Yuheng Wang; Jiayuan Yan; Bohan Fang; Wisdom Oluchi Ikezogwo; Ainaz Eftekhar; Max Argus; Jason Ren; Jiafei Duan; Ranjay Krishna
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33158) · [PDF](https://arxiv.org/pdf/2611.33158)
- Tags: OmniAct, cross-embodiment, kinematic-graph, variable-DoF
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

カメラ座標系で表した関節構造と画像・言語を条件に、未知のロボット形態に適応する操作方策。手続き的に生成した100万の形態のシミュレーション軌跡で学習した。

**主な貢献**

関節グラフのノードに対応づけて関節変位と手先姿勢を共同予測する。形態とシーンを分離したシミュレーション2000試行で成功率63.0%、最良比較法57.9%。

**確認記録**

- Checked: 2026-11-25 · Review: verified
- arXiv書誌とHTML §§2–3を確認。HTML表題は One Policy, One Million Manipulators、書誌と同一arXiv ID。著者記載の https://omniact.github.io/ は到達未確認。実装・重み未確認。

### Policy-intrinsic Demonstration Curation

- ID: `VLA-0270`
- Published: 2026-11-23 · Updated: 2026-11-24
- Authors: Sunjae Jeong; Geunhyeok Yu; Dowoon Lee; Hyoseok Hwang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.30099) · [PDF](https://arxiv.org/pdf/2611.30099)
- Tags: PICKER, demonstration-selection, forward-only
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

少数の対象タスク実演で方策を適応させる前に、他タスクの候補実演から役立ちそうなものを選ぶ。

**主な貢献**

既知の対象タスク誤差と候補実演の誤差の整合性を、事前学習済み生成方策の順伝播から評価する。選別時に候補ごとの再学習をしない。

**確認記録**

- Checked: 2026-11-29 · Review: verified
- arXivの投稿履歴、要旨、HTML本文 §4 を確認。公開実装、重み、実装ライセンスは未確認。

### FoRe: A Force-Guided Framework for Autonomous Grasp Recovery in Vision-Language-Action Models

- ID: `VLA-0251`
- Published: 2026-11-20
- Authors: Shuai Peng; Yongkai Liao; Yuxin Cheng; Haoyuan Wang; Jian Huang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.27011) · [PDF](https://arxiv.org/pdf/2611.27011)
- Tags: FoRe, force-sensing, grasp-recovery, retry-policy, suction
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

力の信号で実演を接近・把持と搬送・配置に区切り、把持失敗から局所的に再試行する方策を学習。力とグリッパ指令で通常操作と再試行の切り替えを判定する。

**主な貢献**

吸着把持のLIBERO-SUCTIONを追加し、DOBOT実機の評価ではVLA-Adapterの成功率26.7%→51.7%、π0.5は48.3%→70.0%と報告。初回接触を要する把持復旧で、任意の実行失敗が対象ではない。

**確認記録**

- Checked: 2026-11-23 · Review: verified
- arXiv v1の評価節を確認。ベンチマーク公開は予定とされ、公式実装、重み、実装ライセンスは未確認。

### Risk-Controlled Test-Time Adaptation for Vision-Language-Action Models

- ID: `VLA-0250`
- Published: 2026-11-19
- Authors: Zixuan Liu; Hashem Haghbayan; Zizhan Zheng; Siavash Khajavi
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.26438) · [PDF](https://arxiv.org/pdf/2611.26438)
- Tags: R2-VLA, test-time-adaptation, retrieval, uncertainty, human-in-the-loop
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

検索した実演を参照するVLAに、行動の不確実性に応じて人の支援を求める仕組みを加える。エキスパートの修正を検索用メモリに追加し、VLA本体の重みは更新しない。

**主な貢献**

タスク単位の失敗リスク目標に合わせて不確実性の閾値を較正。LIBEROの4スイート、3バックボーンで平均成功率9.2〜11.2ポイント改善を報告。現場全般に無条件で成立する安全保証ではない。

**確認記録**

- Checked: 2026-11-23 · Review: verified
- arXiv v1・HTMLで確認。公式実装、重み、実装ライセンスは未確認。

### Towards Pose-Robust Few-Shot Vision-Language-Action Models

- ID: `VLA-0239`
- Published: 2026-11-18 · Updated: 2026-12-27
- Authors: Wenhao Li; Zhongyi Han; Yuhao Wei; Liang Han; Yilong Yin; Liqiang Nie
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.24360) · [Code](https://github.com/peacelwh/WACO) · [Project](https://peacelwh.github.io/WACO/)
- Tags: WACO, camera-shift, base-shift, RGB-D, few-shot, canonicalization
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

関節角から得たアーム形状と静的な場面を二つの基準にして、撮影カメラとロボット台座の位置ずれを分離する。画像と状態・行動をそれぞれ校正時の座標に戻し、推定誤差を含むデータで既存VLAを微調整する。

**主な貢献**

カメラ移動と台座移動を単一のカメラ対台座変換として放置せず、入力画像と行動座標に別々の補正を適用する。LIBERO-PoseShiftとUR5eの4タスクで位置ずれへの頑健性を評価した。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv v1初稿2026-11-18。論文HTMLの方式と評価設計を確認。校正時の基準情報と実行時のRGB-Dが必要で、任意の単眼視点への一般化ではない。論文記載の公式project https://peacelwh.github.io/WACO/ は閲覧未確認。コード・重み・実装ライセンスはunknown。 2026-12-29再確認: v2要旨でWACOのRGB-D単フレーム推定、シミュレーションのずれ条件で+13.2ポイント、oracle差の90%回復と報告。校正基準と別座標への補正の区別を維持。 公式project到達確認。 公式Git公開ツリーのsrc/とApache-2.0の実装ライセンス（https://github.com/peacelwh/WACO/blob/HEAD/LICENSE）確認。第三者資産は別条件。 公式重み: https://huggingface.co/Bluexxx/WACO-pi05-LIBERO のファイルmodel.safetensorsとカードのライセンス表記gemmaを確認。

### Hidden Variables Behind Real-Robot Data Quality: Lessons from Hundreds of Thousands of Hours

- ID: `VLA-0241`
- Published: 2026-11-17
- Authors: Maniformer Real-World Manipulation Team; Che Tsang Calvin; Xingyu Chen; Bowen Jiang; Naixiang Gao; Xiongfeng Cai; Enlin Gu; Ruiying Li; Peize Li; Mianrui Zhu; Haomiao Zhang; Xin He; Minhui Yu; Jun Zhao; Zihao Zhu; Yang Chen; Jingmei Jin; Keru Zhou; Chen Wang; Chang Zhou; Zhiwen Hou; Di Yang; Wenjun Sun; Fan Yang; Liyan Zhang; Yi Lu; Haojun Ma; Jun Zhu; Pengxin Zha; Zhaosheng Wang; Xin Zhao; Xindong He; Chiming Liu; Jianheng Song; Jiayao Ma; Maoqing Yao; Guanghui Ren; Qian Wang; Wei Shan; Yang Yang; Li Liu; Wenhao Wang
- Venue: arXiv technical report
- Links: [Paper](https://arxiv.org/abs/2611.22388) · [Project](https://teleop.agibot.com/)
- Tags: supporting-foundation, data-quality, teleoperation, real-robot, imitation-learning, calibration, embodiment, pi0.5
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボットの形態と可動域、遠隔操作の設計、実演データの観測欠落・校正不整合・迂回動作が、収集効率と模倣方策に与える影響を調べる。双腕ロボットの運動学解析、遠隔操作の比較、π₀.₅の追加学習後の実機検証を組み合わせた技術報告。

**主な貢献**

データ選別アルゴリズムではなく、収集前から対処できる品質要因を実験で特定。学習に必要な視覚手掛かりが記録にない場合、実演が成功していても方策が適切な行動を選べず、実演の余分な迂回も学習後に残ることを代表課題で示す。

**確認記録**

- Checked: 2026-11-21 · Review: verified
- arXiv v1のみ（2026-11-17）。本文§§2–4/6と公式掲載先を確認。20万時間超は収集の背景規模で、全量を使った比較実験ではない。品質比較は限定課題と単一方策・行動表現で、一部は人工的校正ずれまたは単一学習ラン。公式プロジェクトURLは論文コメントに明記、個別の研究コード・追加学習重み・データ公開・コードライセンスは未確認。公式PDFリンクは取得上限超過のためPDF欄空欄。

### LeBox: A Self-Resetting, Self-Scoring Task Board for Low-Cost Real-World Evaluation of Robot Manipulation Policies

- ID: `VLA-0280`
- Published: 2026-11-11
- Authors: Cowling, Simon
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.02474) · [PDF](https://arxiv.org/pdf/2612.02474)
- Tags: SO-101, physical-evaluation, self-reset, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

SO-101向けに、試験後の初期化と採点を環境側で自動化するモジュール式タスクボードを設計した。初期構成はスイッチ、ダイヤル、押し引き機構、スライダーの4種。

**主な貢献**

各モジュールのサーボを、非通電時の受動関節、採点用エンコーダ、初期状態へ戻す駆動器として兼用する。v1は設計提案で実機結果なし。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。arXivのv1履歴は11月11日、12月3日公示一覧で発見。著者は付属CADを案内。動作ソフト・実機の検証結果は今後の版と明記。

### Post-hoc Epistemic Uncertainty for Vision-Language-Action Policies

- ID: `VLA-0228`
- Published: 2026-10-21
- Authors: Johannes Keller; Albrecht M. Bloße; Adrian Lindenmeyer; Thomas Neumuth; Daniel Schneider
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.29730) · [PDF](https://arxiv.org/pdf/2610.29730) · [Code](https://github.com/post-hoc-vla-uncertainty/post-hoc-vla-uncertainty)
- Tags: post-hoc-uncertainty, Gaussian-process, kernel-variance, active-demonstration-acquisition, supervisor-referral, SmolVLA, LIBERO
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

凍結した単一VLAの埋め込みと訓練デモのsupportから、Gaussian processの条件付き分散を計算する後付けheadを提案する。方策の勾配更新や回帰targetを使わず、追加デモの取得と上位方策への委譲に利用する。

**主な貢献**

SmolVLA・LIBERO-10で二方策ensembleと比較し、タスク間のdata coverageとタスク内の順位付けを区別して評価。制御した摂動ではKV-Decのタスク内referral nAUCが0.46、VFDが0.40だった。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- arXiv absで全著者とv1初稿2026-10-21 13:34:03 UTC、改訂なしを確認。本文前に既存376件とcanonical arXiv/DOI alias・正規化/近似題名をvalidate\_csv.py --candidateで照合し一致なし。読了範囲は https://arxiv.org/html/2610.29730v1 §§3–5と評価表の選択精読。評価は1architecture・simulation10task・3seedのみ。coverageは失敗確率そのものではなく、referralは同じ初期状態から別実行する自動supervisor proxyで、人間介入や実行中のhandoverを検証しない。摂動referralのsupervisorは同じ摂動familyで訓練済み。最大約50倍は不確実性scoringの条件付き比較で総制御速度ではない。公式repo commit f658266ab68aae58f04ba6d728a118457cfe12c2 のhandoff/q5/kv\_reference.py、README、Apache-2.0 LICENSE全文を確認。公開範囲はhead・実験・結果解析で上流UQ-VLAに依存。固有の方策重み配布は未確認でunknown。PDF/重みdownload・コード実行・結果再現なし。 arXiv absの生HTMLで実在するPDF相対href /pdf/2610.29730 を抽出し絶対URLへ解決。PDF本体は取得しない。

### Steertuning Policies from a Few Human Videos

- ID: `VLA-0213`
- Published: 2026-10-13
- Authors: Billy Yan; Isaac Tu; Kelly Lee; Blake Chang; Kenny Ma; Kanad Patel; Dhawal Kabra; Neer Patel; Kevin Wu; Lerrel Pinto; Irmak Guzey
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18711) · [PDF](https://arxiv.org/pdf/2610.18711) · [Project](https://steertuning.github.io/)
- Tags: Steertuning, human-video, few-shot-adaptation, diffusion-policy, action-steering, sim-to-real
- Model size: 400M parameters (diffusion policy)
- Open-source: unknown
- Code / weights / license: unavailable / unavailable / unknown

**概要（日本語）**

一人称人間動画で事前学習した4億パラメータの言語条件付き拡散方策を、新規タスクの人間実演5本で短時間LoRA微調整する。配備時には現在の観測に近い実演軌跡を使い、拡散の逆サンプリング中に行動を誘導してロボット動作へ転用する。

**主な貢献**

少数実演での微調整と推論時の軌跡ステアリングを組み合わせ、12タスク・12環境の実機評価で平均成功率71%を報告。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- arXiv v1公開2026-10-13 UTC、改訂なし。arXiv要旨・HTMLの人間動画処理、方策、微調整・評価節と公式project公開欄を確認。71%は論文の12タスク/各10試行の評価で、一般的成功率ではない。論文はコードと重みを将来公開と記し、公式projectのCode/Model表示に有効な配布リンクはない。実装ライセンス未確認。https://arxiv.org/abs/2610.18711 ; https://arxiv.org/html/2610.18711v1 ; https://steertuning.github.io/

### ACCRUE: Continual Off-Policy Reinforcement Learning for Robot Foundation Models

- ID: `VLA-0212`
- Published: 2026-10-13
- Authors: Changyeon Kim; Kimin Lee; Yashraj Narang; Yijie Guo
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18596) · [PDF](https://arxiv.org/pdf/2610.18596) · [Project](https://accrue-rl.github.io/)
- Tags: ACCRUE, continual-learning, off-policy-RL, actor-critic, skill-retention, assembly
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

ロボット基盤モデルの逐次的な新規タスク学習に向け、前段の軽量actor・criticを継承するオフポリシー強化学習。criticは現タスク遷移だけで更新し、保持した少数の過去エピソードに対するactor出力の蒸留で旧タスクの振る舞いを保つ。

**主な貢献**

基盤方策更新後も固定視覚特徴と参照行動条件付けで軽量学習器を引き継ぐ構成を提案し、組立タスクの実機実験では単一タスクRL比でロボット相互作用時間31.0–68.5%減と報告。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- arXiv v1公開2026-10-13 UTC、改訂なし。arXiv要旨・HTMLの方法・シミュレーション/実機評価節と公式projectのrelease欄を確認。31.0–68.5%はAutoMate実機新規タスクの単一タスクRLとの比較で、他設定へ一般化しない。公式projectはCode coming soon、重み・実装ライセンスは未確認。https://arxiv.org/abs/2610.18596 ; https://arxiv.org/html/2610.18596v1 ; https://accrue-rl.github.io/

### LIBERO-RIG: A Hardware-Setup Robustness Benchmark for Vision-Language-Action Models

- ID: `VLA-0211`
- Published: 2026-10-13
- Authors: Andrea Yaoyun Cui; Hanyu Wang; Xinyi Wang; Bangzheng Li; Lin Zhang; Zhenggang Tang; Shyamal Buch; Dejia Xu; Matthew Tancik
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18843) · [PDF](https://arxiv.org/pdf/2610.18843)
- Tags: LIBERO-RIG, hardware-robustness, evaluation, camera-calibration, control-rate, benchmark
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

LIBEROのタスク条件を固定し、カメラ配置・光学系、手眼較正、制御ゲイン／周期、状態ノイズ、ベース位置、把持パッドなどロボット機材側だけを変える頑健性ベンチマーク。11軸×5段階から成る210条件で9種のVLA系モデルを評価する。

**主な貢献**

機材変更に対する失敗をタスク変更から切り分けて測定し、4スイートで比較可能な8モデルのプール成功率が通常条件0.932から中程度0.767、最大強度0.509に下がると報告。

**確認記録**

- Checked: 2026-10-15 · Review: needs-review
- arXiv v1公開2026-10-13 UTC、改訂なし。arXiv要旨・HTMLの軸定義、評価設計、主要結果、制約節を確認。実験は単一ロボット形態のシミュレーションで各エピソード1軸のみ変更。論文はベンチマークとmanifestを公開すると記すが、論文・検索で著者公式の配布URLは特定できず、code\_url/実装ライセンス/重みは未確認。要再確認: 著者または公式projectが示す配布先を探し、manifest・実装ファイル・ライセンスを実際に開いて照合する。https://arxiv.org/abs/2610.18843 ; https://arxiv.org/html/2610.18843v1

### What Matters in Quality-Aware VLA Pretraining: A Benchmark and Empirical Study

- ID: `VLA-0210`
- Published: 2026-10-13
- Authors: Mingxuan Yan; Litian Gong; Dihong Huang; Zhixu Li; Tianyu Zhang; Wenqian Zhang; Hefeifei Jiang; Peihao Li; Jian Zhang; Mengfei Zhao; Yikai Tang; Hai Zhai; Zehao Wang; Ruijian Liang; Yanjia Huang; Lin Shao; Changliu Liu; Kaiyu Hang; Zhiwen Fan; Masayoshi Tomizuka; Jianfei Yang; Jiachen Li
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.18869) · [PDF](https://arxiv.org/pdf/2610.18869) · [Project](https://axis-bench.github.io/)
- Tags: AXIS-Bench, quality-aware-pretraining, demonstration-quality, conditioning, sim-to-real, benchmark
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

品質にばらつく人間のシミュレーション実演を使い、VLA事前学習での品質に応じた重み付け・選別・条件付けを、報酬定義とエピソード／行動チャンク単位のラベルを変えて比較する。3種のVLAを同一データ・学習予算で24タスクに微調整して評価し、再生可能な軌跡を備えたAXIS-Benchを提示する。

**主な貢献**

品質ラベルの粒度と利用法の相互作用を統制比較し、試した3種では接近過程を考慮したエピソード単位の条件付けが通常の行動クローニングより平均成功率を高めたと報告。

**確認記録**

- Checked: 2026-10-15 · Review: verified
- arXiv v1公開2026-10-13 UTC、改訂なし。arXiv要旨・HTMLのベンチマーク設計、品質ラベル定義、実験節、および公式projectの公開欄を確認。5,000実演・24タスク・3 VLAの比較で、実世界9.6%→31.7%は別の参照実験であり一般化保証ではない。公式projectはCode/Dataset Coming Soonで、実装・重み・実装ライセンスは未確認。https://arxiv.org/abs/2610.18869 ; https://arxiv.org/html/2610.18869v1 ; https://axis-bench.github.io/

### Recovering Low-Bit Failures in Vision-Language-Action Policies via Quantization-Conditioned Reinforcement Learning

- ID: `VLA-0215`
- Published: 2026-10-11
- Authors: Seongmin Park; Jaewon Lee; Yujun Heo; Yoonsik Kim; Seheon Choi; Hyoung-rock Kim; Jungwook Choi
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.15675) · [PDF](https://arxiv.org/pdf/2610.15675)
- Tags: QCRL, quantization, offline-RL, deployment, progress-reward, INT4, NVFP4
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

低ビット量子化したVLAで、模倣ベースの量子化対応学習後にも残る長期タスクや分布シフト下の失敗を検証する。QCRLは全精度方策と量子化方策のロールアウトを併用し、部分達成に応じた終端罰則から優位度を推定して、推論時に有利な参照行動を量子化方策から選べるよう学習する。

**主な貢献**

5種のVLA・実機4,050試行で量子化の残存失敗を調べ、QCRLでπ0.5の3種の視覚シフト下平均タスクスコアをINT4 W4A16では全精度比99.3%、NVFP4 W4A4では100.7%と報告。前者のモデルメモリ42.9%減と、後者のJetson Thor上1.73倍高速化は異なる量子化・計測条件。

**確認記録**

- Checked: 2026-10-15 · Review: needs-review
- arXiv v1公開2026-10-11 UTC、改訂なし。arXiv要旨・HTMLの比較設計、実機タスク/フル成功と部分進捗の定義、QCRL方法、実機/LIBERO/TensorRT評価表を選択的に確認。99.3%/100.7%は視覚シフト3条件の平均タスクスコアを各FP基準で正規化した値であり成功率ではない。42.9%はINT4 W4A16でモデル常駐メモリ6.46→3.69 GiB。1.73倍はNVFP4/FP8でJetson ThorのFP16対96.61→55.85msでありW4A16の速度改善ではない。論文のcode/project/重みの著者公式配布先と実装ライセンスは見つからずunknown。要再確認: 著者公式配布先を確認し、実ファイル・重み・ライセンスをそれぞれ開く。https://arxiv.org/abs/2610.15675 ; https://arxiv.org/html/2610.15675v1

### RARA: Robust Policy Fine-Tuning through Retrieval-Anchored Representation Alignment for Robotic Manipulation

- ID: `VLA-0201`
- Published: 2026-10-09
- Authors: Xuhui Kang; Sung-Wook Lee; Yan Zhuang; Tianle Zhong; Yen-Ling Kuo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.13578) · [PDF](https://arxiv.org/pdf/2610.13578) · [Code](https://github.com/Shua-Kang/RARA) · [Project](https://shua-kang.github.io/RARA_robot/)
- Tags: RARA, retrieval-anchored-alignment, representation-drift, robust-fine-tuning, OOD-generalization, Diffusion-Policy, GR00T, RoboTwin, RoboCasa
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

少数の実演で事前学習済みロボット方策を適応する際の表現変化とOOD性能低下を扱う二段階手法。言語指示と運動の類似性で事前学習実演を検索し、対象実演の表現を整列してからanchor付き行動学習を行う。Diffusion PolicyとGR00Tをシミュレーション・実機の13 taskで評価した。

**主な貢献**

関連する事前学習実演の表現だけを保持するretrieval anchorを、適応前のcontrastive alignmentと適応中のbehavior cloningへ組み込む。原著は通常fine-tuning比でID平均+9.5、OOD平均+13.6 percentage pointsを報告し、推論時はprojectorを除いて適応方策のみを使う。

**確認記録**

- Checked: 2026-10-12 · Review: verified
- arXiv v1は2026-10-09 13:31:20 UTC、改訂なし。書誌・Sec.4–5と公式projectを選読。公開コードはRoboTwin 2.0のmove pill bottle task向けDiffusion Policy学習・評価pipelineで、論文の全13 taskやGR00T実装一式の公開とは判断しない。LICENSE全文MITとscripts/train.shをGitHub APIで確認: https://github.com/Shua-Kang/RARA/blob/main/LICENSE 。公式HF model card https://huggingface.co/ShuaKang/RARA-robotwin-pill はMITを表示。公開API https://huggingface.co/api/models/ShuaKang/RARA-robotwin-pill?blobs=true でprivate=false、gated=false、revision 4ee290bde7eaefd2c5cfa693bedd987c6780adc3とrara.pt/rara\_stage1.ptを含むsiblings/LFS metadataを確認しweights\_status=available。rara.ptは520,072,995 bytes、SHA256 228ef5e26c941052a640afdf72da43cf09571b102ad8abe3d4e84866c0c66dd4。重みの対象はRoboTwin-pillのDiffusion Policyで、GR00T重み提供は未確認。重み未download/実行、原著成功率は未再現。

### RESETTLE: Robotic Recovery through Disagreement-Triggered Retrieval and Efficient Corrective Control

- ID: `VLA-0186`
- Published: 2026-10-08
- Authors: Yuxin Chen; Senqiao Yang; Zixuan Wang; Jinhui Ye; Changsheng Lu; Pengguang Chen; Shu Liu; Zhuotao Tian; Jiaya Jia
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.12185) · [PDF](https://arxiv.org/pdf/2610.12185) · [Code](https://github.com/JIA-Lab-research/RESETTLE)
- Tags: frozen-policy-recovery, action-disagreement, demonstration-retrieval, v-jepa, agent-compatible
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

同じ条件で二つのaction提案が継続して不一致になると復帰を発動するRESETTLE。V-JEPAで同課題デモを検索し、state-servo priorとguarded visual residualで一手補正後に凍結方策へ戻す。

**主な貢献**

6base policyのsimulationと実機2方策で復帰を検査。VLA/Harness併用にも適用するが、補正自体は追加VLM推論やオンライン軌跡最適化を必要としない。

**確認記録**

- Checked: 2026-10-22 · Review: verified
- arXiv absで全著者・初稿v1=2026-10-08 15:49:03 UTC、改訂なしを再確認。前回2026-10-09に選読した https://arxiv.org/html/2610.12185v1 §4.3/Table5の範囲は維持し、今回は公式releaseを選択再確認。実機平均にbinary SRとUse Spoonのstage completionが混在し、78.75/92.92を純成功率にしない。QwenPI latency比較も全task実行速度と区別。前回emptyだった公式repoはcommit 2676190b35df739de8a976682594b5d7eb9d52c7 でREADME、train.sh、build\_bank.py、vjepa\_recovery\_service.py、guarded\_executor.py等を公開済み。LICENSE全文はMIT、上流component用APACHE-LICENSEも存在。公開範囲はLIBEROのV-JEPA2-AC訓練、expert bank、HTTP recoveryと一手guard変換例。base-policyのpersistent disagreement trigger・実機/Simulator接続は呼出側が用意し、二seed recovery-head例を論文のbase-policy triggerと混同しない。公式配布のtrained checkpointはREADMEに取得先なくunknown、初期V-JEPA重みは利用者が用意。10/09のcode unavailableと空repo不一致は解消したが、完全なend-to-end論文再現releaseとはしない。PDF/重みdownload・コード実行・結果再現なし。 arXiv absの生HTMLで実在するPDF相対href /pdf/2610.12185 を抽出し絶対URLへ解決。PDF本体は取得しない。

### CAPABLE: Capability-Aware Policy Adaptation via Behavioral Latent Encoding

- ID: `VLA-0183`
- Published: 2026-10-08
- Authors: Mohammad Khoshnazar; Mohammad Dehghani Tezerjani; Deyuan Qu; Zhiyuan Gao; Yanxiang Zhan; Jeroen Schafer; Andrew Melnik; Qing Yang; Michael Beetz
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.11971) · [Project](https://capable-vla.github.io/)
- Tags: capability-inference, joint-fault-recovery, frozen-vla, residual-rl
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

各jointのcommand–response履歴とJacobianから実現可能性のlatentを推定し、凍結OpenVLA-OFTの腕動作へ有界residualを加えるCAPABLE。故障labelや故障joint名を推論入力にしない。

**主な貢献**

28 LIBERO課題の学習から除外したj₂ lockで24.8%→59.3%、同パラメータglobal-history residualより17.4pp高い。実機3task-joint条件各10trialで24/30成功（比較13/30）。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.11971 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.11971v1 。v1 HTMLと https://capable-vla.github.io/ のMethod/Results選読。3training seedのtask-balanced評価。実機lockはjoint-reference層のsoftware施行、hardware RLなしのdigital-twin転移。6joint leave-one-out平均67.0%対42.4%は別8課題subset。partial effectiveness/range restrictionでは比較baselineが優位な条件もあり、万能故障復帰ではない。projectのCode表示に実装取得先を確認できずcode/weights/license unknown。 PDF未取得。

### Tell Robot What Not to Do: A Negation Understanding Perspective

- ID: `VLA-0182`
- Published: 2026-10-08
- Authors: Fazeng Li; Gan Sun; Hao Cheng; Weihong Ren; Yang Cong
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.11952)
- Tags: negation-understanding, parameter-efficient-adaptation, teacher-guided-alignment, negabench
- Model size: π0.5構成: 11.6M追加学習パラメータ / 3.7B全体
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLAの視覚言語層へNegation Transformation Layersを挿入し、条件を満たす肯定指示をteacherとして視覚表現を整列するNegaAlign。既存デモから作った画像言語教師で除外条件の追従を学ぶ。

**主な貢献**

π0.5のNegaBench否定指示成功2.60%→88.45%、実機5否定指示計250trialで31/250→222/250。肯定指示は229/250→227/250で、除外対象を一律に禁止する方式と区別した。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.11952 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.11952v1 。§3/4.1–4.3とTable9選読。全既存VLA/action generatorを凍結し挿入層だけ学習、否定行動軌跡の追加収集ではない。NegaBenchは5domain/10scenario。π0.5構成11.6M trainable、full表示3.7Bは同構成。実機結果は250否定trialと別250肯定trial。コード/重み/実装ライセンスの公式releaseは未確認。 PDF未取得。

### PathTime-VLA: Path-Time Decoupling for Factorized Post-Training of Vision-Language-Action Policies

- ID: `VLA-0181`
- Published: 2026-10-08
- Authors: Qing Huang; Yifei Yang; Ziqing Zou; Anzhe Chen; Zhenjie Zhu; Yufei Wei; Rong Xiong; Yue Wang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.11771)
- Tags: path-time-factorization, speed-control, dagger, residual-post-training
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

幾何経路と実行タイミングを別々に表すPathTime-VLA。デモとDAggerで経路priorを作り、Speed-DQNで速度倍率を選び、結果に基づくPath-AWRで経路生成だけを改善する。

**主な貢献**

Frankaの3課題各20試行で最終方式58/60成功、BC+DAgger・固定1倍の57/60と比べ成功試行の平均完了時間を約39–52%短縮。経路とタイミングの学習インターフェースを分離した。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.11771 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.11771v1 。§III/IV-A–D選読。比較は同じ初期条件・60秒上限で、安全停止/timeoutも失敗に含む。30デモをDAggerで60軌跡へ拡張。時間短縮の分母は成功試行だけで、少数成功差の統計的有意性は主張しない。推論時はchunkごとに経路を再予測し、全episode固定経路ではない。コード/重み/実装ライセンス未確認。 PDF未取得。

### SimVLA: Zero-Shot Sim-to-Real VLA Learning for Mobile Manipulation

- ID: `VLA-0179`
- Published: 2026-10-08
- Authors: Kyoungin Baik; Youngwoon Lee
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.11248) · [Code](https://github.com/kyounginbaik/SimVLA) · [Project](https://kyounginbaik.github.io/simvla/)
- Tags: sim-to-real, mobile-manipulation, synthetic-data, privileged-vqa, simdeploy
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unavailable / open-source

**概要（日本語）**

simulationの技能API合成によるSimAction、特権状態由来のSimVQA、方策rolloutのSimDeployを組み合わせ、移動操作VLAを学習するSimVLA。PaliGemma backboneとflow action expertを使う。

**主な貢献**

35課題の合成データで訓練し、未知の実機台所・pantry・homeへ転移。mock kitchenでは実機50デモのπ0.5より高いtask progressを示すが、実機200デモの比較方策が全課題で上回る条件もある。

**確認記録**

- Checked: 2026-10-09 · Review: verified
- 初稿・著者: https://arxiv.org/abs/2610.11248 (v1=2026-10-08、改訂なし)。選択精読: https://arxiv.org/html/2610.11248v1 。§1/3、AppendixG/Table13選読。新しいロボット訓練dataは合成で、PaliGemmaの既存事前学習までゼロではない。実機trialはtask progressとbinary successを別に報告。https://github.com/kyounginbaik/SimVLA commit497b74b57c514d3c34778438d4b8918318afe02d のREADME/src/simvla/cli.py、pyprojectのBSD-3-Clause、LICENSE/THIRD\_PARTY\_NOTICESを確認しcode available/open-source。公開範囲は場面/技能/goal/SimAction/SimVQA等でtraining recipe・SimDeploy policy adapter・paper checkpointは含まれずweights unavailable。外部assets/dependenciesは別条件、公開codeだけで論文方策性能を再現できるとしない。 PDF未取得。

### RoboPrompt: Intuitive Robot Policy Steering with Sparse Human Input

- ID: `VLA-0176`
- Published: 2026-10-07
- Authors: Yanwen Zou; Chenyang Shi; Guoxuan Xu; Wenye Yu; Wendi Chen; Ye Pan; Cewu Lu; Chuan Wen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.10534) · [Code](https://github.com/yanwen-zou/Roboprompt) · [Project](https://yanwen-zou.github.io/Roboprompt-Website/)
- Tags: human-in-the-loop, policy-steering, sparse-prompt, diffusion, DAgger
- Model size: 0.77B（Phase I steering model；下流方策は別）
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

人が画像上の点・軌跡や粗い方向を示すと、補助VLAが行動案へ変換し、既存のdiffusion/flow方策がnoise空間で修正する。基盤方策にsteerability訓練を加えず、人の意図と方策priorを調整する。介入付き成功軌跡を時間重み付き最適輸送で選び、DAggerによる方策改善にも使う。

**主な貢献**

同じsteering moduleをDiffusion Policy・π0.5・FastWAMに接続。3課題のπ0.5ではDAgger後の平均課題進捗80.0→95.5%と平均介入2.86→1.60を報告し、自律的zero-shot成功とは区別する。

**確認記録**

- Checked: 2026-10-08 · Review: needs-review
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.10534v1 （III-A〜C補助module訓練・noise制御・TOT、IV実機とDAgger、V限界）。限界: Phase Iは同一robotの500 play-data軌跡で訓練しており、補助モデルまで訓練不要ではない。エンドエフェクタ姿勢のsteering中心で多指handは未対応。人の介入を含む課題進捗指標。 公式projectからrepoを確認。steering/Web UI/Phase I実装が公開、root一覧とpyproject.tomlで新規実装LICENSEは確認できずunspecified。READMEは https://huggingface.co/datasets/ywzou/Roboprompt\_Play\_Data のckpt/evo1\_fullとckpt/pi05\_toasterを示すが、HF本体・tree/APIは本確認でアクセス不能、weight存在と配布条件を独立確認できずunknown。具体的追補: HF checkpoint一覧・model/dataカードと新規steering実装LICENSEを確認する。

### Rephrase Before You Act: Characterizing and Mitigating Language Sensitivity in Vision-Language-Action Models

- ID: `VLA-0175`
- Published: 2026-10-07
- Authors: Mikey Watts; Yuchen Cui
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.10526) · [Code](https://github.com/sttawm/phrase-rl) · [Project](https://sttawm.github.io/rephrase-before-you-act/)
- Tags: language-sensitivity, instruction-rephrasing, frozen-policy, SIMPLER, LIBERO
- Model size: unknown
- Open-source: unknown
- Code / weights / license: available / unknown / unspecified

**概要（日本語）**

指示の単語や表記の小さな変更がVLAの成功率を大きく変える現象を調べ、複数課題の実行結果からLLMで言い換え規則を抽出する。推論前に指示を一度だけ書き換え、方策の重みを変えずに未使用課題へ適用する。SIMPLERの12課題とLIBEROで評価した。

**主な貢献**

実行証拠を10〜20の明示的な言い換え規則に圧縮する訓練不要の入力適応。π0の改善16〜27%は相対値で、π0.5のLIBERO内分布成功率93.6→97.8%とは別の評価。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.10526v1 （IV-B統計と曖昧性除外、V手法、VI-D〜F評価、VII結論）。限界: 2種類のVLA・シミュレーションのみ。単語差の検定には多重比較補正がなく、非実行課題ではgripper誤差を代理指標に使う。開始前の2モデル呼び出し時間も必要。 公式projectがリンクするコードrepoを確認し、src/phrase\_rlとscriptsが公開。root一覧・READMEで実装ライセンス表記を確認できずunspecified、open\_source=unknown。論文がリンクする再利用資料repo https://github.com/sttawm/vla-rephrasing-artifacts とは区別。新規モデル重みは未確認。

### Many Ways to Succeed: Diversity-Driven RL Fine-Tuning for VLA Generalization

- ID: `VLA-0173`
- Published: 2026-10-07
- Authors: Haoru Li; Jinmei Liu; Zhiyong Wang; Xiaoming Li; Zhenhong Sun; Daoyi Dong; Chunlin Chen; Zhi Wang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09943)
- Tags: DRIVE, reinforcement-learning, behavioral-diversity, OOD-generalization, bimanual
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

RLによるVLA後学習で成功軌跡の多様性を増やすDRIVEを提案する。同じ課題・初期条件の軌跡をVLM特徴と時間整列で比較し、成功した軌跡だけに相対的な多様性報酬を加える。3つのシミュレーション系と双腕実機の2課題で分布外条件を評価した。

**主な貢献**

失敗の多様化を報酬化せず、成功モードの被覆を後学習目的にする。通常RL後学習に対するOOD平均改善はπ0で5.3ポイント、π0.5で2.0ポイント、実機のOOD条件平均は64.1→73.3%。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.09943v1 （4.1〜4.3手法、5.1分布分割と比較、5.3実機、6限界）。限界: 組内の軌跡対GAK比較に追加計算が必要で、VLM特徴が意味のある戦略差を捉えることに依存する。実機はClick BellとPress Stapler、各条件20試行。長期課題・多様な身体・実機オンライン学習は未検証。 一次arXiv本文の提供リンクと題名・著者を限定した公開検索では、公式実装・独自checkpoint・実装LICENSEの提供を確認できず、別々にunknownとした。存在しないと断定したものではない。

### Sparse Feature Policy Unlearning Mitigates State Hallucination in Vision-Language-Action Models

- ID: `VLA-0170`
- Published: 2026-10-07
- Authors: Jiho Lee; Jeongeun Park; Heayoun Choi; Taekyung Kim; Eunwoo Kim
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09496)
- Tags: SOUL, state-hallucination, sparse-autoencoder, policy-unlearning, LoRA
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

掴めていない物体を運ぶなど、未達状態を達成済みとして動くVLAのstate hallucinationを分析する。SAEで視覚領域別の内部特徴を分解し、hallucinationに関連する特徴を抑え、成功に関連する特徴を残すSOULを提案する。OpenVLAとπ0.5、シミュレーションとFranka実機で評価した。

**主な貢献**

失敗分析で得たsparse featureをpolicy unlearningの忘却・保持対象にする。選んだLIBERO-Plus課題のhallucination failure60→38%、overall success26→58%、RoboCasaも改善を報告。

**確認記録**

- Checked: 2026-10-08 · Review: verified
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.09496v1 （III定義・領域別SAE分析、IV忘却/保持loss、V-A〜C評価・実機・ablation、VI結論）。限界: 選定したpick-and-placeに限定。simulation maskと実機の手動領域注釈、成功/幻覚失敗rollout分類が必要で、長期・多様な操作にそのまま適用できるとは未検証（評価範囲からの留保）。 一次arXiv本文の提供リンクと題名・著者を限定した公開検索では、公式実装・独自checkpoint・実装LICENSEの提供を確認できず、別々にunknownとした。存在しないと断定したものではない。

### TMT: Runtime Backdoor Detection for Vision-Language-Action Policies on Unseen Tasks

- ID: `VLA-0169`
- Published: 2026-10-07
- Authors: Zirun Zhou; Jingfeng Zhang; HaoChuan Xu; Xizhe Zhang; Elliott Wen; Jing Sun; Hong Jia
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.09462)
- Tags: backdoor-defense, runtime-detection, latent-transitions, unseen-tasks, security
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

良性rolloutでinput tokenの分布と隣接層のlatent遷移を学ぶTMTを提案する。既知課題で統計基準により確認したincidentから固定監視遷移を選び、その後の未知課題でbackdoor発動を検出する。3種のbackdoorと既存検出器、WidowX実機で評価し、良性入力の行動を教師とするpolicy自己蒸留も探索した。

**主な貢献**

input分布異常と層間遷移誤差を組み合わせ、detector学習にtrigger例やclean reference policyを使わず、既知課題でのscore-confirmed incidentから監視遷移を選ぶ。その選択後の実機GoBA評価はTDR100%・FRR0%（RNDも同値）、未知DropVLAはTDR73.6%。

**確認記録**

- Checked: 2026-10-08 · Review: needs-review
- 初稿・著者・正式題名をarXiv v1で確認。選読: https://arxiv.org/html/2610.09462v1 （3脅威/defender前提、4 detector、5自己蒸留、6.1〜6.5評価・実機・ablation、Appendix F）。段階条件を再確認: https://arxiv.org/html/2610.09462v1\#S4.SS3 と https://arxiv.org/html/2610.09462v1\#A6 。detector predictorはverified benign rolloutで学習するが、訓練/referenceに含まれる既知課題で追加rolloutを実行し、token-manifold scoreとrollout-wide latent-deviation基準で確認したincidentから最大standardized excessの遷移を選ぶ。score-confirmedとは外部のmalicious labelではなく統計基準による確認。選択後にheld-out benign rolloutで監視閾値を較正し、固定遷移を未知課題で監視する。未知課題の結果はincident-driven selection後の評価であり、incident不要の初期cold-start保証ではない。限界: 内部activationと信頼できる良性referenceが必要。実機は4課題中2課題で学習・2課題でGoBA評価。誤検出ゼロは評価標本内の結果で一般保証ではなく、purificationは予備評価。公式project https://zzr42.github.io/tmt/ はHTTP404、project\_urlを空欄とし独自コード・重み・LICENSEはunknown。具体的追補: 著者の公式公開先で移転/公開状況を確認し、正しいproject URL・実装・checkpoint配布条件を補う。

### Adapting Vision-Language-Action Models to Unknown Visual Disruptions During Execution

- ID: `VLA-0197`
- Published: 2026-10-06
- Authors: Ahin Lee; Jinwoo Seo; Youngsoo Jang; Taesik Gong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.07946)
- Tags: SALT, test-time-adaptation, leftover-trajectory, transition-anchoring, sequential-correction, visual-corruption
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

前回のaction chunkの未実行部分を、同じ未来区間に対応する自己教師としてVLAを展開中に適応するSALT。正常軌跡で校正したgateが更新を開始し、更新後chunkを再生成して残りを次の教師へ渡す。外部の破損annotationやexpert動作を要しない。

**主な貢献**

破損前の計画による境界anchorと、その後の局所更新の伝播を分離する。LIBERO-10の5種類の持続的視覚破損でSmolVLA成功43.9%→53.2%、GR00T N1.7は58.7%→66.0%。実機0.49→0.61は平均task progressで、成功率ではない。

**確認記録**

- Checked: 2026-10-11 · Review: verified
- abs履歴v1=2026-10-06、改訂なし。https://arxiv.org/html/2610.07946v1 の§4.3、5.1–5.3、Appendix E/F/I/Jを選択確認。主simulationは各task/condition20episode、破損は正常軌跡30–70%から継続。実機3task×4破損×各20試行。最初から破損なら32.5%→32.9%に留まり、物体移動・目標変更は対象外。H200測定でSmolVLAの平均replan遅延は正常1.5倍・破損2.9倍。公式code/weights/licenseは確認できずunknown。PDF未取得。

### Arm-wise Compositional Generalization in Dual-Arm Vision-Language-Action Models

- ID: `VLA-0156`
- Published: 2026-10-05
- Authors: Zaibin Zhang; Binghao Ran; Yuhan Wu; Zhongbo Zhang; Yifan Wang; Junwei Jiang; Junlan Xiao; Wangcheng Shi; Li Kang; Yiran Qin; Zhenfei Yin; Lijun Wang; Huchuan Lu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06184)
- Tags: ACG-Bench, AE-VLA, bimanual, compositional-generalization, SkillLoRA, arm-wise-attention
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

双腕の既知原子スキルを新しい順序・同期・タスクの組合せで再利用するACG-Benchを導入。共通π0.5に腕別token、SkillLoRA、腕別attentionを追加したAE-VLAを、同じデータ・指示で比較する。

**主な貢献**

17未見条件の制約順守成功率はAE-VLAが21.53%、独立Dual π0.5が5.53%。実機SO101の5未見条件では39.00%対10.00%。成功には目標達成に加えて順序・同期・milestoneを満たす必要がある。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。初稿 2026-10-05 12:03:04 UTC、改訂なし。本文 https://arxiv.org/html/2610.06184v1 の§3–6とAppendix Bを選択読解。評価は供給されたper-arm原子prompt/skill構造下の実行で、novel-task plannerは提案していない。純同期とin-domain性能は課題。SkillLoRAは追加重みとrouter supervision、AWAは腕間と時間attentionの両方を変える。公式実装・重み・ライセンスは未確認。

### VLA-ZO: Fast Zeroth-Order Adaptation for Vision-Language-Action Models

- ID: `VLA-0154`
- Published: 2026-10-05
- Authors: Jaemin Kim; Jiahn Kim; Taesik Gong
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06271)
- Tags: VLA-ZO, zeroth-order-optimization, one-shot-adaptation, prefix-cache, prefetch, camera-shift
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

forward計算だけのzeroth-order適応を、VLAの計算構造に合わせて高速化する。行動側だけを更新し、凍結した視覚言語prefixの条件状態を摂動query・更新step間で再利用し、prefetchで転送を隠す。

**主な貢献**

π0.5のLIBERO視点変化で、cold cacheを含む適応時間を同じquery数のbaseline ZOに対しq=16で25.59倍、q=64で32.54倍短縮。未適応の48.27%に対し成功率は58.17%・63.58%。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。初稿 2026-10-05 13:05:34 UTC、改訂なし。本文 https://arxiv.org/html/2610.06271v1 の§3–5、Appendix Aを選択読解。π0.5とOpenVLA-OFT、LIBERO 40タスク、sceneごとに1デモの計5デモで適応。seed=0、実機検証は未確認。比較のFLA/DARTは著者のZO-SGD置換実装であり元の一階法との同等比較ではない。公式実装・専用重み・ライセンスURLは未確認。

### How (and How Not) to Use Data Augmentation in VLA Post-Training

- ID: `VLA-0152`
- Published: 2026-10-05
- Authors: Bram Grooten; Joaquin Vanschoren
- Venue: NeurIPS 2026 RoboPAD workshop
- Links: [Paper](https://arxiv.org/abs/2610.05994) · [Code](https://github.com/bramgrooten/vla-augm) · [Project](https://bramgrooten.nl/vla-augm/)
- Tags: RL-post-training, critic-only-augmentation, visual-OOD, PPO, π0.5, GR00T-N1.5
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

VLAのPPO後学習で、画像拡張をactor・criticのどこへ入れるべきかを比較する。rollout時は元の画像を使い、更新時のcriticだけにoverlayまたはshiftを与える構成が視覚分布外への汎化を改善した。

**主な貢献**

LIBERO-Plusの5視覚軸の非加重平均で、π0.5はoverlayにより73.9%から81.7%、GR00T N1.5はshiftにより66.0%から76.0%へ改善。actorの拡張は両モデルで学習を崩した。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。初稿 2026-10-05 08:48:13 UTC、改訂なしをarXivで確認。NeurIPS 2026 RoboPAD workshop採択はarXiv著者commentと公式author projectの記載で確認し、publisher proceedingsは未確認。本文 https://arxiv.org/html/2610.05994v1 の§3–6を選択読解。シミュレーション、LIBERO-Spatial/PPO、各構成1学習seedに限定。公式projectから実装を確認し、augmentation.pyとApache-2.0 LICENSEを別々に確認: https://github.com/bramgrooten/vla-augm/blob/main/LICENSE 。専用重みの配布先は未確認。

### Beyond LLM Serving: Characterizing Vision-Language-Action Workloads for Embodied AI System Design

- ID: `VLA-0219`
- Published: 2026-10-04 · Updated: 2026-10-10
- Authors: Seonghun Jung; Sieun Moon; Jiyoung Jeong; Jimin Lee; Jaehyuk Huh
- Venue: ASPLOS 2027 (to appear; arXiv preprint)
- Links: [Paper](https://arxiv.org/abs/2610.05062) · [PDF](https://arxiv.org/pdf/2610.05062)
- Tags: supporting-research, inference-efficiency, benchmark, edge-deployment, energy, closed-loop
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

既存の4種のVLAをサーバGPUとロボット搭載向けSoCで測定するシステム研究。推論段階ごとの計算・メモリ律速と、閉ループ実行時の精度・速度・エネルギーの関係を調べる。新しいロボット方策の提案ではない。

**主な貢献**

段階別roofline解析とDVFSの測定を、観測の古さに伴う成功率変化まで接続する。LIBERO上の非同期実行を比較し、運用制約に共通する単一の最適設定はないことを示す。段階別DVFSの利得は切替コストを除く評価で、実機ロボット検証ではない。

**確認記録**

- Checked: 2026-10-17 · Review: verified
- arXiv v1 2026-10-04, v2 2026-10-10; abs says ASPLOS 2027 to appear and links related DOI https://doi.org/10.1145/3845814.3850089. Selected v2 sections 3-6 methods, results and limitations checked; no numerical reproduction or figure-pixel verification. Profiles GR00T N1.6, pi0.5, OpenVLA-OFT and Cosmos-Policy on RTX 4090, Jetson Thor and AGX Orin; 40 LIBERO tasks and 43,200 simulated closed-loop episodes. No new model is trained; existing official fine-tuned checkpoints are evaluation inputs, not this work's new weight release. Study-specific code/project and implementation license not identified in selected paper or exact-title/arXiv/author searches; unknown is not a closed-source claim. Paper CC-BY-4.0 is not a code license. Energy boundaries differ across platforms; phase-DVFS evaluation excludes switching overhead and no scheduler is implemented.

### TUCO: Curating Simulation Demonstrations for Sim-to-Real Robot Policy Co-Training

- ID: `VLA-0205`
- Published: 2026-10-04
- Authors: Ning Zhu; Mengfei Zhao; Yikai Tang; Zhangyujie Sun; Peihao Li; Dongyue Ni; Jindou Jia; Jianfei Yang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.05407) · [PDF](https://arxiv.org/pdf/2610.05407v1) · [Code](https://github.com/Z-yiwei/tuco) · [Project](https://tuco-curation.github.io/)
- Tags: supporting-foundation, data-curation, sim-to-real, co-training, influence-functions, diffusion-policy
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

少量の実機データと併用するシミュレーション実演を、対象環境での閉ループ挙動への影響から選ぶデータ選別法。対象ロールアウトに有益な軌道と、既選択集合を補完する軌道を同時に残す。新規VLA基盤モデルではなく、BC・Diffusion Policyのsim-to-real共学習を改善する支援研究。

**主な貢献**

影響関数による軌道ごとのロールアウト影響ベクトルを、報酬方向の効用と直交成分の被覆表現へ分解。正の効用と報酬方向への整合条件の下で、効用品質付きlog-determinantの限界被覆利得を用い貪欲選択する。実機3課題では各1200本から600本を選び、課題ごと10本の成功実機軌道と共学習し、平均成功率85.8%を報告（同じ600本の無作為選択25.8%、全1200本の併用も25.8%、各課題・手法40試行）。保持数・混合比は所与で、観測・行動インターフェースが整合する操作課題に評価範囲が限られる。

**確認記録**

- Checked: 2026-11-21 · Review: verified
- v1のみ (2026-10-04)。https://arxiv.org/html/2610.05407v1 §§4.2–4.4、5.1 表1、付録C.3。実機成功軌道は本文では凍結したシミュレーション事前学習方策の実行（操作者確認）、プロジェクトでは遠隔操作と記載が異なるため、本文に従う。公式実装で選別・学習・評価とRoboMimic手順を確認。対応するFranka専門方策・リセット資産は未配布で、実機軌道は利用者が用意する。重みと実装ライセンスは未確認。

### ManiPhysicsBench: Physics-Based Assessment of Object Preservation in VLA Manipulation

- ID: `VLA-0150`
- Published: 2026-10-02
- Authors: Sangwu Park; Yeonjun In; Wonjoong Kim; Sungwon Kim; Sein Kim; Chanyoung Park
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.02802) · [PDF](https://arxiv.org/pdf/2610.02802) · [Code](https://github.com/sangwu99/ManiPhysicsBench_Arxiv)
- Tags: supporting-evaluation, object-preservation, physics-assessment, gripper-supervision, FEM, simulation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

文献に基づく材料特性と形状をまとめたManiPhysicsZooと、把持位置・接触力から損傷閾値を求める物理solver評価を提案。LIBEROとSimplerEnvの剛体rollout後に、タスク達成と物体保持を分けて評価する。VLAの把持指令分析と連続gripper教師による再学習を通じ、成功しても物体を守れない問題を調べる。

**主な貢献**

3種類の物理応答と3難度の評価を、把持ごとの材料・形状依存損傷判定へ接続。SimplerEnvの高・中難度では公開checkpoint平均の成功48.3%に対しSafe SRは13.5%。連続教師による再学習ではSafe SRが改善する一方でタスク成功が低下し、材質差への一般化は限定的。損傷はシミュレーション後の予測で、実機安全を実証した結果ではない。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- arXiv v1初稿2026-10-02 04:49:46 UTC・著者・履歴を確認。HTML https://arxiv.org/html/2610.02802v1 の3–7節とreproducibility statement、App.F.2を確認。各model/objectは12 episodes、平均数値は3軸のHigh/Mid対象。再学習はBridge-only/LoRAで公開Bridge–RT-1 checkpointと訓練条件が異なり、教師ラベル差の単独因果比較ではない。把持のみのoffline損傷予測で、落下/衝突や変形後feedbackは含まず、実機による直接検証は今後。本文がリンクする公式README、targets.py、pyproject.tomlとmodels.jsonを確認。実装は公開、確認head db717ec0 の414-file treeはtruncated=falseで、見つかったlicenseはthird\_party/vendor用のみ。root LICENSEは404かつpyprojectにlicense指定なし。上流依存のライセンスから推定せず実装license/open\_sourceはunknown、専用再学習重みの公開も未確認。PDF URLはabsリンクのみ確認、PDF未取得。

### MixVLA: Adaptive Mixing of Non-Invariant Information for Generalizable Vision-Language-Action Models

- ID: `VLA-0147`
- Published: 2026-10-02
- Authors: Pingrui Zhang; Yu Zhang; Pengyuan Wu; Bin Wang; Haoming Song; Xianqiang Gao; ZhaxiZhuoma; Zhigang Wang; Dong Wang; Bin Zhao; Xuelong Li
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.02898) · [PDF](https://arxiv.org/pdf/2610.02898)
- Tags: ood-generalization, invariant-representation, feature-mixing, information-bottleneck
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

情報bottleneckで不変表現を学び、重み差から得た非不変表現を確率的に混合して行動予測へ再統合するモデル非依存の学習法。環境特有の手掛かりを全て捨てず、予測に有用な情報を残しつつ相関への過依存を抑える。

**主な貢献**

OpenVLA-OFTとπ0.5に適用し、追加OOD学習データなしでLIBERO-Plusの全体成功率76.2%（比較OpenVLA-OFT 69.6%）を報告。RoboTwinのclean-to-randomized評価と実機照明変動も検証し、単一学習履歴を再利用するSelf-MixVLAを探索した。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- identity照合一致なし。v1: https://arxiv.org/abs/2610.02898 (2026-10-02 06:44:43 UTC、改訂なし)。HTML §3/4/App.D選読: https://arxiv.org/html/2610.02898v1 。camera変動では49.6%と比較OpenVLA-OFT 56.4%を下回り、全変動で優位ではない。App.Dは大きな幾何変動への限界を明記。実機Frankaの照明変動定量は1課題2条件各5試行で60%対20%、広範な実機一般化と断定しない。abs/HTMLと手法名github検索では公式実装・重み・project・実装ライセンス未確認、unknown。論文CC BY-NC-SAを実装に転用しない。PDFファイル未保存。

### FastOPD: On-Policy Distillation for Lightweight VLA Deployment

- ID: `VLA-0145`
- Published: 2026-10-02
- Authors: Yoojin Oh; Jeongsol Kim; Yeonwoo Seo; Jangho Park; Seonghyun Jin; Sunwoo Park; Youngmin Kim; Youngjun Jun; Kyumin Choi; Jong Chul Ye
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.02832) · [Project](https://fastopd.github.io/)
- Tags: on-policy-distillation, flow-map, few-step, efficient-inference, wam-teacher
- Model size: 451M (student)
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

大規模VLAから小さなfew-step方策へ知識を移すon-policy蒸留。学生が到達した一つの状態だけで教師の速度場を照会し、自己整合性損失で有限時間のflow mapに伝播する。視覚言語backboneを凍結し行動expertなどを調整する。

**主な貢献**

451M学生がLIBEROで2step・平均81.8%を達成し、π0.5教師97.5%の約84%を保持しながら推論latencyを78.1%短縮。LingBot-VLA教師ではRoboTwin 2.0の1step成功率が初期学生から15.9ポイント改善。WAM教師とMolmoAct2からの実機蒸留も検証。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- identity照合一致なし。v1: https://arxiv.org/abs/2610.02832 (2026-10-02 05:24:20 UTC、改訂なし)。HTML §3/4/5選読: https://arxiv.org/html/2610.02832v1 。教師依存の蒸留で、81.8%は教師と同じ成功率ではない。simulationはLIBERO/RoboTwin各task50試行、実機は1課題。損失重みが小さ過ぎると性能崩壊。公式 https://fastopd.github.io/ はCode (TBA)と表示、code unavailable。論文固有の重み公開・実装ライセンスは未確認でunknown、基盤学生/教師の公開とは分ける。451Mはtime projectionを追加した学生規模。PDFファイル未保存。

### eRLT: Efficient VLA Reinforcement Learning via Action-Relevant Token Routing

- ID: `VLA-0149`
- Published: 2026-10-01
- Authors: Dehao Huang; Jianbang Liu; Jianpan Gao; Chao Tang; Zilang Cen; Zedong Dan; Jiaheng Wang; Tingguang Li; Yue Wang; Hong Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.00913) · [PDF](https://arxiv.org/pdf/2610.00913)
- Tags: frozen-VLA, online-RL, action-relevant-token, layer-routing, sample-efficiency, human-assisted-insertion
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結したVLAの複数層から行動に必要な特徴を学習済みrouting tokenで取り出し、軽量actor/criticへ渡すeRLT。実演の行動予測で初期化し、オンラインRLのcritic損失で表現を更新する。LIBERO・RoboTwinの7課題とRB-Y1実機の2挿入課題で、固定予算内の学習効率を評価した。

**主な貢献**

観測ごとのtoken集約とタスク内で共有する層重みを分離し、VLA本体を変えずにRL状態表現を適応する。7シミュレーション課題の平均正規化学習曲線AUCは0.626で、固定圧縮RLTの0.506、独立encoderの0.585を上回る。これは最終成功率の差ではない。実機のAUC改善は人手支援を含む収集条件に限定され、試行間変動と介入頻度の影響は未解決。

**確認記録**

- Checked: 2026-10-05 · Review: verified
- arXiv v1初稿2026-10-01 01:43:42 UTC・著者・履歴を確認。HTML https://arxiv.org/html/2610.00913v1 の4–6節、App.C.3/C.4/C.6とD.1/D.2を確認。実機は80/90収集軌跡にwarm-upと5連続失敗後の人手支援を含み、支援数は方策成績に依存。USB 108.9%とribbon 46.7%はAUCの相対改善で成功率percentage pointsではない。本文のRLinfリンクは上流であり専用公開実装と扱わない。題名・著者名・code検索と本文で専用実装・重み・実装ライセンス未確認。PDF URLはabsリンクのみ確認、PDF未取得。

### Is Success All You Need? Investigating the Impact of Input Perturbations on VLA Behaviour in Tabletop Manipulation Tasks

- ID: `VLA-0137`
- Published: 2026-10-01
- Authors: Sophie Higham; Riccardo Andrea Izzo; Matteo Matteucci; Alessandro Suglia
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.01351) · [Project](https://github.com/esgi-research-group/vla-reliability)
- Tags: supporting-evaluation, behavioural-robustness, input-perturbations, trajectory-metrics, reliability
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

成功したVLA軌跡に限定して、入力摂動による滑らかさ・移動距離・グリッパ挙動とそのばらつきを測る評価手法。成功率だけでは隠れる行動変化をLIBEROとLIBERO-Plusで調べる。

**主な貢献**

軌跡指標の典型値変化とMADによるばらつきを区別し、統計検定とFDR補正を適用。π0.5とVLANeXtは四スイート、OpenVLA-OFTはSpatialだけを評価し、実機での効果と失敗軌跡は検証範囲外。

**確認記録**

- Checked: 2026-10-02 · Review: needs-review
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2610.01351v1 のIII–IV節・VI節を確認。本文はfull code availableと記載するが公式repo default branch initial-setupはREADMEのみで、READMEは公開を論文出版後と明記。確認時の研究実装はunavailableとしcode\_urlは空欄、公開状態の不整合をneeds-reviewに保持。重み・実装ライセンスはunknown。新規VLA方策ではなく評価の支援研究。PDF未取得。

### ChunkVLA-AM: Parallel Action Chunking for Vision-Language-Action Robot Control in Additive Manufacturing

- ID: `VLA-0135`
- Published: 2026-10-01
- Authors: Zhugang Liu; Kaichuang Zhang; Jinman Zhang; Pu Sun; Martha Asare; Jose Hernandez; Maxim Ermolinsky; Efren Saenz; Qi Lu; Jinghao Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.01856)
- Tags: embodiment-adaptation, action-chunking, manufacturing, LoRA, cloud-edge
- Model size: OpenVLA-OFT 7B backbone
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

OpenVLA-OFTをFAIRINO FR3の固定製造セルへ適応させるデータ変換・LoRA・実行パイプライン。単眼デモをTFDS/RLDSへ揃え、遠隔推論で得た8ステップの行動チャンクを実行後に再観測する。

**主な貢献**

座標系・行動正規化・チャンク実行の整合を具体化し、実機の対象物移送42試行で39成功を報告。並列ホスト推論は実機評価に使われず、適応とチャンク長の効果は単独で分離されていない。

**確認記録**

- Checked: 2026-10-02 · Review: verified
- arXivのv1初稿・著者・arXiv DOIを確認。HTML https://arxiv.org/html/2610.01856v1 のIV節、V節の実機・照明評価を読んだ。固定セルの赤/青ブロック移送は汎用製造能力の実証と区別。実装・専用重み・実装ライセンスの公式提供先は本文リンクとタイトル検索で未確認。PDF未取得、正確なPDF href未抽出のためpdf\_urlは空欄。

### Efficient Adaptation of Vision-Language-Action Models via Explicit Skill Memory

- ID: `VLA-0191`
- Published: 2026-09-30 · Updated: 2026-12-21
- Authors: Zaijing Li; Rui Shao; Bing Hu; Haoyu Zhang; Dongmei Jiang; Liqiang Nie
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.39794) · [Project](https://cybertronagent.github.io/OptimusR.github.io/)
- Tags: Optimus-R, inline-memory, query-skill-memory, skill-retrieval, continual-learning, data-efficient-adaptation, pi0.5
- Model size: 約3.6B total\|7M added\|約0.3B trainable（Table3・丸め値）
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

明示的なquery-skill memory bankでVLAを適応するOptimus-R。queryとskillを分けて動作をプロトタイプ化し、別ドメインのqueryを整合して制御を補正する。

**主な貢献**

既存スキルの検索・補正・追加と潜在記録の再生で全体重み更新を減らす。改訂要旨は実機20課題、sim-to-real平均成功率の相対20.2%改善、実機継続学習の最終成功率相対16.2%改善を報告。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- abs history v1 2026-09-30、改訂なし。https://arxiv.org/html/2609.39794v1 の§3、§4.1–4.5、Tables2–3を選択確認。初期backboneはpi0.5、LIBERO/CALVIN/RoboTwin2.0と実機9課題のscopeを区別。memoryはquery-skill適応用であるためvla/adaptationを推奨。確認した論文に公式code/weights/project linkなし、各status unknown。model\_sizeは論文表の丸め値。PDF未取得。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 題名変更と公式プロジェクトを確認。新要旨の評価記載に更新したが新本文全表は未再検証。

### Learning from Runtime Feedback through Failure-Bank Self-Evolution for Vision-Language-Action Models

- ID: `VLA-0138`
- Published: 2026-09-30
- Authors: Mingyue Cui; Zheyuan Liu; Yihan Zhu; Zheyuan Zhang; Meng Jiang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.39820) · [Code](https://github.com/Mingyuee88/FailBank) · [Project](https://mingyuee88.github.io/FailBank/)
- Tags: FailBank, self-evolution, failure-bank, observe-only-teacher, guarded-LoRA, safety
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

方策が実行した行動へ観察専用CBF教師の反事実的補正を記録し、結果で選別した失敗バンクと成功行動のアンカーからLoRAを更新するFailBank。検証損失と行動ドリフトのガードを満たす更新だけを採用する。

**主な貢献**

一時的なランタイム制約を永続的な方策学習信号へ変える四段階手順。VLA-Arenaの静的障害物二難度・π0/π0.5で成功率と方策由来接触コストを併記し、平均改善を全課題や動的障害物の安全保証とは扱わない。

**確認記録**

- Checked: 2026-10-02 · Review: verified
- arXiv v1初稿・著者、HTML https://arxiv.org/html/2609.39820v1 の4節・5.2節・6.3節を確認。収集教師は特権シミュレータ形状を使い、展開方策には不要。公式project経由のsrc実装・READMEとroot Apache-2.0を確認: https://github.com/Mingyuee88/FailBank/blob/main/LICENSE 。第三者成分は別条項。READMEのVLA-Arena重みは基礎方策でありFailBank専用adapterの提供を確認できずweights\_status=unknown。PDF未取得。

### Cooperative Multi-Agent Vision-Language-Action Models via Reinforced Fine Tuning

- ID: `VLA-0162`
- Published: 2026-09-29
- Authors: Ruixiao Xu; Wong Lik Hang Kenny; Zhiqian Liu; Jianing Guo; Hanxiao Li; Kejian Shi; Shuning Zhang; Pu Feng; Yongjia Ma; Yuqing Ma; Kai Chen; Qi Dou; Yaodong Yang; Xianglong Liu; Simin Li
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.36588) · [Code](https://anonymous.4open.science/r/mavla_rft-2BC0/)
- Tags: cooperative-MARL, reinforced-finetuning, agent-wise-credit, latent-noise-RL, multi-robot, π0.5
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

失敗する初期配置で人間デモを補う収集、agent別advantageで軌跡を選ぶoffline微調整、凍結VLAのlatent noiseを学ぶonline RLの3段階で協調制御を後学習する。各ロボットは局所画像・状態と共通画像・指示を入力する。

**主な貢献**

π0/π0.5でRoboTwin 4課題、RoboFactory 4課題、実機Franka 3課題を評価。CHORUSのSFTに対する平均成功率増は各群で23.1・16.4・44ポイント。実機online段階は50rolloutのproof-of-concept。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。初稿 2026-09-29 03:05:50 UTC、改訂なし。本文 https://arxiv.org/html/2609.36588v1 の§4–6とAppendix Aを選択読解。multi-agentは低レベルMARLの方策主体でLLM plannerではないためvla/adaptation。単調改善の命題は正確なadvantageとデータsupport等の仮定下のみ。公式anonymous repoリンクを開いたがreadable fileが返らず、実装・重み・ライセンスの実体は未確認でunknown。

### VLaRL: Augmenting Vision-Language-Action Models with Simulation-Trained Latent-Conditioned Residual RL

- ID: `VLA-0161`
- Published: 2026-09-25
- Authors: Namiko Saito; Kinam Kim; Heecheol Kim; Katsushi Ikeuchi; Yasuyuki Matsushita
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.30868)
- Tags: VLaRL, residual-RL, sim-to-real, latent-alignment, contact-rich, force-feedback
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実機デモで微調整したVLAを凍結し、simulation latentを実機latentへ整合するmapperを学習する。mapped latent・VLA行動・固有感覚・力から残差RLをsimulationで学び、実機ではmapperなしで修正行動を出す。

**主な貢献**

Franka Research 3の接触4課題、FlowerとGR00T N1.7の全8組合せで実機成功率が改善。Flowerのbutton pressingは67.5%から100%、block pushingは22.5%から50%。実機でRLやonline適応を行わず転移を評価した。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。初稿 2026-09-25 06:18:40 UTC、改訂なし。本文 https://arxiv.org/html/2609.30868v1 の§III–VI-Cを選択読解。実機デモ32件/task、各実機条件40trial。task別digital twinと概ね対応するsim–real軌跡が必要で、実機データ不要ではない。mapperはbackbone別、残差方策はtask別。摩擦・contact dynamics差は直接補正せず、未知物体評価も限定的。検索で見つかったGuanxingLu/vlarlは著者・題名が違う別研究。公式専用実装・重み・ライセンスは未確認。

### Self-Adaptive VLA for Robust Robot Deployment

- ID: `VLA-0123`
- Published: 2026-09-24
- Authors: Hongxin Zhang; Chunru Lin; Tsun-Hsuan Wang; Zhenjia Xu; Chuang Gan
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.30092) · [Project](https://icefoxzhx.github.io/self-adaptive-vla/)
- Tags: test-time-adaptation, hardware-shift, context, bimanual
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

駆動バイアスや関節エンコーダーのずれに対し、自身の試行履歴を文脈トークンへ圧縮してVLAを補償する事後学習法。複数試行のトークンを統合し、配備先で反復的に補正する。

**主な貢献**

既存の専門家デモを既知の機器ずれに事前補償し、軽量文脈エンコーダーとAdaLNを学習。精密な双腕・器用操作4タスクで性能回復を報告。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. Official project videos/method and primary HTML https://arxiv.org/html/2609.30092v1 checked; no research code repository, implementation license, or trained weight download verified. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### BEE: Intervention-Adaptive Real-World Reinforcement Learning with Vision-Language-Action Models

- ID: `VLA-0160`
- Published: 2026-09-23
- Authors: Weihui Zhao; Xiaohan Yan; Zunian Wan; Xuan Du; Zhaozhan Chi; Jianbo Mao; Ruipu Wu; Rushuai Yang; Houlin Li; Shukai Yang; Jing Wu; Yuxiang Yan; Yongcheng Liu; Chuankang Li; Guanghui Ren; Wei Shan; Maoqing Yao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.27450)
- Tags: BEE, human-intervention, residual-RL, correction-uncertainty, real-robot, π0.5
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLAの提案と人間の修正を対で保持し、修正の平均・分散を次元別に学ぶCorrection Modelを導入する。一貫した修正方向では方策を強く拘束し、ばらつく方向は緩めて残差RLを進める。

**主な貢献**

実機3課題とLIBERO-Pro 1課題の固定online-data予算で平均成功率91.2%、RLT 57.5%、DSRL 42.1%。この平均はphone charging・cloth aligningの精密段階の成功率と、残る2課題の全体成功率を混在させた値。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。初稿 2026-09-23 07:14:20 UTC、改訂なし。本文 https://arxiv.org/html/2609.27450v1 の§IV–VとAppendix D/Eを選択読解。π0.5をtaskごとにBC微調整後凍結。3評価round各20trial。human intervention率は訓練control-step比率で、評価時介入なし。RLTは著者再実装、from-scratch比較は小予算に限定。学習制約は安全保証とは扱わない。公式実装・専用重み・ライセンスURLは未確認。

### Dissecting Advantage-Guided Post-Training for Vision-Language-Action Policies

- ID: `VLA-0128`
- Published: 2026-09-23
- Authors: Jiahang Cao; Hanye Zhao; Hang Lai; Shenyu Zhang; Xiaoshen Han; Xinghang Li; Futeng Liu; Wanli Peng; Heyun Wang; Yunhong Wang; Jason Li; Yong Yu; Weinan Zhang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.28161) · [Project](https://dissectvla.github.io/)
- Tags: post-training, advantage-weighting, offline-diagnostics, bimanual
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLAの優位度に基づく事後学習を、優位度構成・尺度校正・方策利用の3段階に分解する制御比較。実機評価の前に候補を選べる段階別オフライン診断を導入する。

**主な貢献**

TD優位度、グループ別校正、連続重み付けの組合せを識別。固定データ・方策・予算による4双腕タスクの比較で診断と実機性能の整合性を調べる。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. Primary HTML https://arxiv.org/html/2609.28161v1 directly links verified project https://dissectvla.github.io/. Project contains videos and study details, no verified research code or trained weight release; website template/website CC license is not an implementation license. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### SafeLoop: Risk-Aware Rollback for Vision-Language-Action Manipulation

- ID: `VLA-0143`
- Published: 2026-09-22
- Authors: Zeyu Lou; Tianran Zhang; Xinquan Yue; Ya Jing; Chenyang Si
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.26313) · [Code](https://github.com/Loule0-0/SafeLoop/tree/release/safeloop)
- Tags: execution-safety, hazard-prediction, rollback, safe-waypoint-memory, frozen-VLA, asymmetric-PPO
- Model size: Qwen2.5-VL-3B predictor backbone; total parameters unknown
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

凍結VLAへ外付けの危険予測と復帰制御を加える。身体・物体の危険確率と発生までの時間を推定し、低頻度PPO制御器が続行・安全地点記録・関節空間rollbackを選ぶ。

**主な貢献**

24 LIBERO課題×16seed、実機三課題×25試行で安全性と成功率を比較。実機は予測器を適応しdeciderをそのまま移す。安全地点は予測閾値に基づき形式保証ではなく、不可逆な物体変化は戻せない。公開releaseはPi0向けで訓練データは含まれない。

**確認記録**

- Checked: 2026-10-04 · Review: verified
- arXiv v1初稿2026-09-22 12:22:44 UTC、改訂なし。arXiv commentsはIROS 2026受理を記載するが、会議側では独立確認していない。HTML §III–V確認: https://arxiv.org/html/2609.26313v1 。公式release/safeloop実装とApache-2.0 LICENSE確認: https://github.com/Loule0-0/SafeLoop/blob/release/safeloop/LICENSE 。HF公開head重み・Apache-2.0カード確認: https://huggingface.co/Jaqen0-0/SafeLoop/tree/main/decision\_heads 。pi0-v1の8ファイルmanifest: https://github.com/Loule0-0/SafeLoop/blob/release/safeloop/configs/release/artifacts\_pi0\_v1.json 。重み未ダウンロードでchecksum自体は未検証。基盤モデルは別ライセンス。PDF未取得。

### RouteRLT: Learning When and Which RL Specialist Should Control a Vision-Language-Action Policy

- ID: `VLA-0142`
- Published: 2026-09-22
- Authors: Chongyu Zhu; Jaden Hinds; Hyegang Kim; Juan Sebastian Rojas; Ramy Elmallah; Chi-Guhn Lee
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.26467)
- Tags: RL-specialist, controller-routing, SmolVLA, action-chunk, precision-control, operator-aligned-handoff
- Model size: SmolVLA backbone; total router/specialist parameters unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結SmolVLAの潜在表現から担当制御器を推定し、精密段階だけRL専門方策へ切り替える。ヒステリシス等で切替を安定化し、担当変更時に古いaction chunkの未実行部分を破棄する。

**主な貢献**

LIBERO Object三課題・60保持試行・三学習seedで全課題成功85.00%から92.22%。実機挿入は6.7%から35.0%だが、挿入開始前に操作者が位置合わせする。大規模専門方策群・完全自律の多専門方策合成・他の幾何形状は未検証。

**確認記録**

- Checked: 2026-10-04 · Review: verified
- arXiv v1初稿2026-09-22 14:15:28 UTC、改訂なし。arXiv commentsはIROS 2026 IARL Workshop受理を記載するが、会議側では独立確認していない。HTML §III・IV・Vで手法・評価・制約を確認: https://arxiv.org/html/2609.26467v1 。実機はRouteRLT20試行、対照30試行。phaseラベル・専門方策学習にはprivileged境界を使用し、実行時router入力には使わない。本文と著者/手法名検索で公式公開実装・重み・実装ライセンス・独立project未確認。PDF未取得。

### Beyond Appearance Shifts: Task-Semantic Action Calibration for VLA Models

- ID: `VLA-0122`
- Published: 2026-09-20
- Authors: Shuaijun Liu; Feiyang You; Chengyu Wu; Shuyang Hao; Chenglong Zhang; Jingyao Cai; Xingwei Chen; Ningxin Su
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.23650) · [Code](https://github.com/NEBULIS-Lab/Beyond-Appearance-Shifts) · [Project](https://nebulis-lab.com/Beyond-Appearance-Shifts/)
- Tags: semantic-calibration, frozen-vla, robustness, residual
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

見た目だけが変わる条件と、対象物や制約が変わる条件を区別し、凍結VLAの出力行動を補正するBAS-VLA。意味変更後に旧タスクを続ける失敗を抑え、外観変動への頑健性も評価する。

**主な貢献**

意味変更を中心とした残差キャリブレーターと、意味の一貫性を確認した場合だけ有効化する補助経路を統合。旧タスク抑制と新タスク達成を別指標として評価。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. Official project links official GitHub. Actual bas\_vla implementation, training/evaluation scripts and LICENSE are present; GitHub identifies MIT license. Root LICENSE content independently read via GitHub connector and confirmed standard MIT: https://github.com/NEBULIS-Lab/Beyond-Appearance-Shifts/blob/main/LICENSE . README requires separately supplied carrier and adapter weights; public adapter download unverified. Project/repository claim NeurIPS 2026, but organizer acceptance not independently checked. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### VLA-Scope: Shift-Aware Failure Prediction for Vision-Language-Action Models

- ID: `VLA-0133`
- Published: 2026-09-18
- Authors: Kaiwen Zhu; Dongfang Liu; Liangkai Liu
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.21246)
- Tags: failure-prediction, ood, execution-history, reliability
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

入力の分布外変化を検出・分類し、行動履歴と実行進捗を組み合わせてVLAの失敗確率を更新するVLA-Scope。OpenVLAのLIBERO-Spatial10タスクで評価する。

**主な貢献**

分布外入力と実行失敗を同一視せず、共有ロジスティック回帰で履歴依存の失敗予測を行う。1400分布外試行で進捗特徴の効果を比較。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. Primary HTML https://arxiv.org/html/2609.21246v1 checked for author-owned implementation/license or weight links; none verified. CC Zero shown on arXiv is the paper license, not evidence of released implementation. This is a reliability framework rather than a new generalist action backbone. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### RoboDrop: Curating VLA Post-Training Data via Local Gradient Compatibility

- ID: `VLA-0206`
- Published: 2026-09-09
- Authors: Runze Xu; Yuanfan Xu; Cuijie Xu; Shuang Dai; Yining Li; Yu Wang; Jincheng Yu
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.10021) · [PDF](https://arxiv.org/pdf/2609.10021v1)
- Tags: data-curation, post-training, gradient-compatibility, flow-matching, real-robot, historical-gap-fill
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

誤操作・センサずれ・時刻不整合を含むVLA後学習データを、小規模な良質検証集合との局所勾配整合性で監査する。1エポックのウォームアップ中に標本を採点し、エピソード単位で不適切な教師データを除外して、新しい初期モデルを再学習する。

**主な貢献**

T5の指示埋め込みとDINO視覚特徴で検証標本を文脈一致検索し、更新過程に沿った正規化勾配のcosine整合性を集約。BICで1成分・2成分Gaussianを比較する任意の自動除外も提案する。実機4課題、各20試行でπ0.5-Baseの平均成功率は未選別35.0%、固定20%除外63.75%、自動除外67.5%。良質な参照集合を必要とし、勾配方向の整合性は閉ループ成功への直接的な因果寄与量ではなく代理指標である。

**確認記録**

- Checked: 2026-10-13 · Review: verified
- Historical gap-fill, outside current discovery window. https://arxiv.org/abs/2609.10021 records v1 only, 2026-09-09 (first/latest), complete authors and preprint status. https://arxiv.org/html/2609.10021v1 §§4.1–4.5,5.4/Table5 verifies scoring, clean-reference dependence and distinct fixed-budget/automatic results. PDF URL opened successfully. No official implementation, checkpoint files, or implementation license verified in reviewed primary sources; unknown does not mean closed or unavailable. Evaluated backbones are not a new RoboDrop model.

### Auditing Instruction-Trajectory Mismatches in Multimodal Robot Demonstrations

- ID: `VLA-0208`
- Published: 2026-08-08
- Authors: Simon Holk; Ryosuke Takanami; Tatsuya Matsushima; Yusuke Iwasawa; Yutaka Matsuo; Yueh-Hua Wu; Kei Ota
- Venue: IEEE Robotics and Automation Letters (accepted, 2026)
- Links: [Paper](https://arxiv.org/abs/2608.07895) · [PDF](https://arxiv.org/pdf/2608.07895v1)
- Tags: data-curation, instruction-grounding, label-noise, multimodal-fusion, proprioception, historical-gap-fill
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

動作自体は妥当でも言語指示が誤っているロボット実演を、視覚・固有感覚の証拠から検出・修正する監査法MMPF。近傍とタスク代表点からラベル分布を作り、モダリティごとの予測エントロピーで信頼度を調整して融合する。言語による課題識別が必要な条件で下流学習を改善する。

**主な貢献**

局所k近傍のラベル一致と大域prototype類似度を組み合わせ、信頼度重み付きproduct-of-expertsで誤指示を推定。監査・融合に分類器学習を要しないが、固有感覚エンコーダは各監査データセットで自己教師学習して凍結する。LIBEROの合成誤指示は監査に用いるCosmos-Embed1空間でも生成されるため、ほぼ完全な検出値の一般化には注意が必要。下流成功はLIBERO-Goalで58.7%→77.5%だが、Objectでは86.2%→83.2%と全条件では向上しない。

**確認記録**

- Checked: 2026-10-13 · Review: verified
- Historical gap-fill. https://arxiv.org/abs/2608.07895 records v1 only, 2026-08-08 (first/latest), authors and RA-L acceptance; https://holken.github.io/research corroborates venue. https://arxiv.org/html/2608.07895v1 §§III,IV-A,IV-D/TableIII and verified PDF p4 establish fusion, transductive state-encoder training, embedding-based noise and non-universal downstream gains. No official implementation/checkpoint files or implementation license verified in reviewed paper/author sources, so statuses remain unknown. External pretrained encoders are not paper-specific released weights.

### SIEVE: Structure-Aware Data Selection for Imitation Learning with VLA Models

- ID: `VLA-0207`
- Published: 2026-07-07
- Authors: Changti Wu; Bin Yu; Zhaolong Shen; Shijie Lian; Xiaopeng Lin; Cong Huang; Zhirui Zhang; Lei Zhang; Kai Chen
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2607.06442) · [PDF](https://arxiv.org/pdf/2607.06442v1) · [Code](https://github.com/ChangtiWu/SIEVE)
- Tags: data-curation, imitation-learning, primitive-discovery, compositional-structure, medoid-selection, historical-gap-fill
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

VLA模倣学習の実演を再利用可能な動作プリミティブ列と遷移の構成として捉え、構造を保つ小規模部分集合を作る。Bridge-V2・Fractalの実機収集データとGR00T-X-Simを用い、選別後の方策をSimplerEnvおよびRoboCasa-GR1で評価する。

**主な貢献**

把持・解放状態の切替で軌道を分割し、V-JEPA2特徴、PCA、MiniBatch K-Meansでプリミティブを発見。再利用頻度で重み付けしたプリミティブ・遷移露出の対数目的により構成パターン別予算を割り当て、medoidに近い軌道を選ぶ。Bridge-V2の50%実演・50%学習ステップ設定で平均成功率56.3%（全データ51.8%）を報告。分割はend-effector状態の変化に依存し、この結果はシミュレータ評価であって実機展開での性能保証ではない。

**確認記録**

- Checked: 2026-10-13 · Review: verified
- Historical gap-fill. https://arxiv.org/abs/2607.06442 records v1 only, 2026-07-07 (first/latest), complete authors. https://arxiv.org/html/2607.06442v1 method and Experiments/Table1 support construction and evaluation scope. Actual implementation inspected: https://github.com/ChangtiWu/SIEVE/blob/main/scripts/select.py (greedy allocation and medoid selection) and scripts/cluster.py. Root tree/README contains no verified implementation-license evidence; open\_source and license\_status remain unknown. No paper-specific policy/checkpoint files verified; weights\_status unknown. Qwen3-VL-4B is an evaluated backbone, not a claimed standalone SIEVE parameter count.

### Improving Robotic Imitation Learning via Trajectory Standardization

- ID: `VLA-0345`
- Published: 2026-06-22
- Authors: Licheng Yang; Lingfeng Qian; Fei Zheng; Yonghao He; Wei Sui; Shuangshuang Li; Hu Su
- Venue: IROS 2026
- Links: [Paper](https://arxiv.org/abs/2606.22907) · [PDF](https://arxiv.org/pdf/2606.22907) · [Code](https://github.com/D-Robotics-AI-Lab/ISR) · [Project](https://d-robotics-ai-lab.github.io/isr.page/)
- Tags: ISR, trajectory-resampling, demonstration-curation, imitation-learning, supporting-foundation
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

遠隔操作デモの手先軌跡を、変位や加速度の変化に沿って間引き、模倣学習に使う。

**主な貢献**

実機Piperの3課題でπ0.5の平均成功率47.8%から71.8%を報告。比較は一様3倍間引きで、保持率は厳密には同一でない。著者の学習手順では行動目標を状態値に置換する一方、公開の間引きコマンド自体はその置換をしない。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1 §IV/表I、著者README §4とbatch CLIを確認。実装Apache-2.0 https://github.com/D-Robotics-AI-Lab/ISR/blob/main/LICENSE 。学習済み重み未確認。過去文献のデータ選別枠補完。

### SCIZOR: A Self-Supervised Approach to Data Curation for Large-Scale Imitation Learning

- ID: `VLA-0209`
- Published: 2025-05-28 · Updated: 2025-09-09
- Authors: Yu Zhang; Yuqi Xie; Huihan Liu; Rutav Shah; Michael Wan; Linxi Fan; Yuke Zhu
- Venue: ICRA 2026
- Links: [Paper](https://arxiv.org/abs/2505.22626) · [PDF](https://arxiv.org/pdf/2505.22626v2) · [Code](https://github.com/UT-Austin-RPL/SCIZOR) · [Project](https://ut-austin-rpl.github.io/SCIZOR/)
- Tags: data-curation, self-supervised-learning, transition-filtering, deduplication, imitation-learning, historical-gap-fill
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: available / unknown / unknown

**概要（日本語）**

大規模模倣学習の実演を、軌道全体より細かい状態・行動ペア単位で選別する自己教師あり手法。進捗が乏しい低品質遷移と繰り返しの多い冗長遷移を別々に除き、OXEのOcto、RoboMimicのBC、Sirius-FleetのBC-Transformerを評価する。

**主な貢献**

時間差に基づく自己教師ありタスク進捗予測で停滞・逸脱遷移を除外し、状態・行動の結合表現を用いた類似度ベース重複除去を組み合わせる。全データ学習に対しRoboMimicで5.4pp、OXE-Magicで8.1pp、実機Sirius-Fleetで32.9ppの絶対成功率改善を報告。閾値はシミュレーションで探索し実機へ適用する。良質な遷移が多数を占めることと線形タスク進捗を仮定し、待機・反復が本来必要な行動や低品質データ優勢の場合には限界がある。

**確認記録**

- Checked: 2026-10-13 · Review: verified
- Historical gap-fill. https://arxiv.org/abs/2505.22626 verifies first v1 2025-05-28 and latest v2 2025-09-09. https://ut-austin-rpl.github.io/SCIZOR/ verifies ICRA2026 (author project; oral stated). https://arxiv.org/html/2505.22626v2 §§3,4.2,6,A.1 supports method, absolute gains and limitations. Actual files inspected: https://github.com/UT-Austin-RPL/SCIZOR/blob/main/curation/suboptimal\_classifier/train.py and curation/semdedup/semdedup.py. No verified license for the complete SCIZOR implementation; inherited component headers do not establish project-wide licensing. No paper-specific checkpoint files verified; weights and license remain unknown.

### OpenVLA: An Open-Source Vision-Language-Action Model

- ID: `VLA-0104`
- Published: 2024-06-13 · Updated: 2024-09-05
- Authors: Moo Jin Kim; Karl Pertsch; Siddharth Karamcheti; Ted Xiao; Ashwin Balakrishna; Suraj Nair; Rafael Rafailov; Ethan Foster; Grace Lam; Pannag Sanketi; Quan Vuong; Thomas Kollar; Benjamin Burchfiel; Russ Tedrake; Dorsa Sadigh; Sergey Levine; Percy Liang; Chelsea Finn
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2406.09246) · [PDF](https://arxiv.org/pdf/2406.09246) · [Code](https://github.com/openvla/openvla) · [Project](https://openvla.github.io/)
- Tags: OpenVLA, generalist-policy, parameter-efficient-finetuning, quantization, cross-embodiment
- Model size: 7B
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

97万件の実機軌跡で学習した7BのVLAを公開。DINOv2とSigLIPの視覚特徴をLlama 2へ接続し、複数ロボット制御と新環境への微調整を評価した。LoRAと量子化による利用コスト削減も検証した。

**主な貢献**

公開の汎用VLAと、消費者向けGPUでの効率的な適応・推論手順を一体化。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。重み: https://huggingface.co/openvla/openvla-7b 。コードMITと基盤Llama 2の利用条件は別。 Code license: MIT; https://github.com/openvla/openvla/blob/main/LICENSE.

### Octo: An Open-Source Generalist Robot Policy

- ID: `VLA-0105`
- Published: 2024-05-20 · Updated: 2024-05-26
- Authors: Octo Model Team; Dibya Ghosh; Homer Walke; Karl Pertsch; Kevin Black; Oier Mees; Sudeep Dasari; Joey Hejna; Tobias Kreiman; Charles Xu; Jianlan Luo; You Liang Tan; Lawrence Yunliang Chen; Pannag Sanketi; Quan Vuong; Ted Xiao; Dorsa Sadigh; Chelsea Finn; Sergey Levine
- Venue: RSS 2024
- Links: [Paper](https://arxiv.org/abs/2405.12213) · [PDF](https://arxiv.org/pdf/2405.12213) · [Code](https://github.com/octo-models/octo) · [Project](https://octo-models.github.io/)
- Tags: Octo, generalist-policy, diffusion-policy, goal-conditioning, cross-embodiment
- Model size: 27M (Small); 93M (Base)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

80万軌跡から事前学習したTransformerベースの汎用ロボット方策。言語または目標画像で指示し、新しいセンサー入力や行動空間へ少量データで適応できる設計を9種類のロボット環境で評価した。

**主な貢献**

柔軟な観測・タスクトークン化と拡散行動ヘッドにより、ロボットごとの入出力変更へ効率的に適応。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公式プロジェクトにモデル規模とRSS 2024書誌、Hugging Face重みへのリンク。 Code license: MIT; https://github.com/octo-models/octo/blob/main/LICENSE.

### Open X-Embodiment: Robotic Learning Datasets and RT-X Models

- ID: `VLA-0103`
- Published: 2023-10-13 · Updated: 2025-05-14
- Authors: Open X-Embodiment Collaboration; Abby O'Neill; Abdul Rehman; Abhinav Gupta; Abhiram Maddukuri; Abhishek Gupta; Abhishek Padalkar; Abraham Lee; Acorn Pooley; Agrim Gupta; Ajay Mandlekar; Ajinkya Jain; Albert Tung; Alex Bewley; Alex Herzog; Alex Irpan; Alexander Khazatsky; Anant Rai; Anchit Gupta; Andrew Wang; Andrey Kolobov; Anikait Singh; Animesh Garg; Aniruddha Kembhavi; Annie Xie; Anthony Brohan; Antonin Raffin; Archit Sharma; Arefeh Yavary; Arhan Jain; Ashwin Balakrishna; Ayzaan Wahid; Ben Burgess-Limerick; Beomjoon Kim; Bernhard Schölkopf; Blake Wulfe; Brian Ichter; Cewu Lu; Charles Xu; Charlotte Le; Chelsea Finn; Chen Wang; Chenfeng Xu; Cheng Chi; Chenguang Huang; Christine Chan; Christopher Agia; Chuer Pan; Chuyuan Fu; Coline Devin; Danfei Xu; Daniel Morton; Danny Driess; Daphne Chen; Deepak Pathak; Dhruv Shah; Dieter Büchler; Dinesh Jayaraman; Dmitry Kalashnikov; Dorsa Sadigh; Edward Johns; Ethan Foster; Fangchen Liu; Federico Ceola; Fei Xia; Feiyu Zhao; Felipe Vieira Frujeri; Freek Stulp; Gaoyue Zhou; Gaurav S. Sukhatme; Gautam Salhotra; Ge Yan; Gilbert Feng; Giulio Schiavi; Glen Berseth; Gregory Kahn; Guangwen Yang; Guanzhi Wang; Hao Su; Hao-Shu Fang; Haochen Shi; Henghui Bao; Heni Ben Amor; Henrik I Christensen; Hiroki Furuta; Homanga Bharadhwaj; Homer Walke; Hongjie Fang; Huy Ha; Igor Mordatch; Ilija Radosavovic; Isabel Leal; Jacky Liang; Jad Abou-Chakra; Jaehyung Kim; Jaimyn Drake; Jan Peters; Jan Schneider; Jasmine Hsu; Jay Vakil; Jeannette Bohg; Jeffrey Bingham; Jeffrey Wu; Jensen Gao; Jiaheng Hu; Jiajun Wu; Jialin Wu; Jiankai Sun; Jianlan Luo; Jiayuan Gu; Jie Tan; Jihoon Oh; Jimmy Wu; Jingpei Lu; Jingyun Yang; Jitendra Malik; João Silvério; Joey Hejna; Jonathan Booher; Jonathan Tompson; Jonathan Yang; Jordi Salvador; Joseph J. Lim; Junhyek Han; Kaiyuan Wang; Kanishka Rao; Karl Pertsch; Karol Hausman; Keegan Go; Keerthana Gopalakrishnan; Ken Goldberg; Kendra Byrne; Kenneth Oslund; Kento Kawaharazuka; Kevin Black; Kevin Lin; Kevin Zhang; Kiana Ehsani; Kiran Lekkala; Kirsty Ellis; Krishan Rana; Krishnan Srinivasan; Kuan Fang; Kunal Pratap Singh; Kuo-Hao Zeng; Kyle Hatch; Kyle Hsu; Laurent Itti; Lawrence Yunliang Chen; Lerrel Pinto; Li Fei-Fei; Liam Tan; Linxi "Jim" Fan; Lionel Ott; Lisa Lee; Luca Weihs; Magnum Chen; Marion Lepert; Marius Memmel; Masayoshi Tomizuka; Masha Itkina; Mateo Guaman Castro; Max Spero; Maximilian Du; Michael Ahn; Michael C. Yip; Mingtong Zhang; Mingyu Ding; Minho Heo; Mohan Kumar Srirama; Mohit Sharma; Moo Jin Kim; Muhammad Zubair Irshad; Naoaki Kanazawa; Nicklas Hansen; Nicolas Heess; Nikhil J Joshi; Niko Suenderhauf; Ning Liu; Norman Di Palo; Nur Muhammad Mahi Shafiullah; Oier Mees; Oliver Kroemer; Osbert Bastani; Pannag R Sanketi; Patrick "Tree" Miller; Patrick Yin; Paul Wohlhart; Peng Xu; Peter David Fagan; Peter Mitrano; Pierre Sermanet; Pieter Abbeel; Priya Sundaresan; Qiuyu Chen; Quan Vuong; Rafael Rafailov; Ran Tian; Ria Doshi; Roberto Martín-Martín; Rohan Baijal; Rosario Scalise; Rose Hendrix; Roy Lin; Runjia Qian; Ruohan Zhang; Russell Mendonca; Rutav Shah; Ryan Hoque; Ryan Julian; Samuel Bustamante; Sean Kirmani; Sergey Levine; Shan Lin; Sherry Moore; Shikhar Bahl; Shivin Dass; Shubham Sonawani; Shubham Tulsiani; Shuran Song; Sichun Xu; Siddhant Haldar; Siddharth Karamcheti; Simeon Adebola; Simon Guist; Soroush Nasiriany; Stefan Schaal; Stefan Welker; Stephen Tian; Subramanian Ramamoorthy; Sudeep Dasari; Suneel Belkhale; Sungjae Park; Suraj Nair; Suvir Mirchandani; Takayuki Osa; Tanmay Gupta; Tatsuya Harada; Tatsuya Matsushima; Ted Xiao; Thomas Kollar; Tianhe Yu; Tianli Ding; Todor Davchev; Tony Z. Zhao; Travis Armstrong; Trevor Darrell; Trinity Chung; Vidhi Jain; Vikash Kumar; Vincent Vanhoucke; Vitor Guizilini; Wei Zhan; Wenxuan Zhou; Wolfram Burgard; Xi Chen; Xiangyu Chen; Xiaolong Wang; Xinghao Zhu; Xinyang Geng; Xiyuan Liu; Xu Liangwei; Xuanlin Li; Yansong Pang; Yao Lu; Yecheng Jason Ma; Yejin Kim; Yevgen Chebotar; Yifan Zhou; Yifeng Zhu; Yilin Wu; Ying Xu; Yixuan Wang; Yonatan Bisk; Yongqiang Dou; Yoonyoung Cho; Youngwoon Lee; Yuchen Cui; Yue Cao; Yueh-Hua Wu; Yujin Tang; Yuke Zhu; Yunchu Zhang; Yunfan Jiang; Yunshuang Li; Yunzhu Li; Yusuke Iwasawa; Yutaka Matsuo; Zehan Ma; Zhuo Xu; Zichen Jeff Cui; Zichen Zhang; Zipeng Fu; Zipeng Lin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2310.08864) · [PDF](https://arxiv.org/pdf/2310.08864) · [Code](https://github.com/google-deepmind/open_x_embodiment) · [Project](https://robotics-transformer-x.github.io/)
- Tags: Open-X-Embodiment, RT-X, cross-embodiment, dataset-mixture, transfer
- Model size: 55B (RT-2-X)
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

複数機関・22種類のロボットのデータを統一形式で集約し、RT-1-XとRT-2-Xを訓練。異なる身体の経験を混ぜることで、各ロボットの単独学習より有利になる正の転移を示した。

**主な貢献**

異種ロボットデータの標準化とクロスエンボディメント方策学習を、共有データとモデルで検証。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。open\_sourceは公開リポジトリの実装に対する判定。RT-1-Xの公開checkpointと非公開RT-2-Xを区別。https://github.com/google-deepmind/open\_x\_embodiment Code license: Apache-2.0; https://github.com/google-deepmind/open\_x\_embodiment/blob/main/LICENSE.

### RoboCat: A Self-Improving Generalist Agent for Robotic Manipulation

- ID: `VLA-0194`
- Published: 2023-06-20 · Updated: 2023-12-22
- Authors: Konstantinos Bousmalis; Giulia Vezzani; Dushyant Rao; Coline Devin; Alex X. Lee; Maria Bauza; Todor Davchev; Yuxiang Zhou; et al.
- Venue: TMLR
- Links: [Paper](https://arxiv.org/abs/2306.11706) · [Project](https://deepmind.google/blog/robocat-a-self-improving-robotic-agent/)
- Tags: RoboCat, supporting-foundation, visual-goal-conditioned, multi-embodiment, self-generated-data, decision-transformer, no-language-conditioning
- Model size: 1.18B decoder-only transformer; 364M ablation variants
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

画像goalで指定した課題を、複数の実機・simulationの視覚と行動経験から学ぶgeneralist方策。新しい身体や課題へデモで適応し、その方策から得たデータを次の訓練へ戻して操作能力を拡張する。

**主な貢献**

異なる観測・行動空間のrobot経験を利用するdecision transformerと、100–1000デモによる課題適応・自己生成データの反復訓練を評価。名称のAgentや自己改善だけからLLM agentと分類せず、visual goal方策の適応に位置づける。

**確認記録**

- Checked: 2026-10-11 · Review: verified
- arXiv v1=2023-06-20/v2=2023-12-22とTMLR書誌を確認。出版年は原稿の12/2023表記とOpenReview profileの2024表記が異なるためvenueでは年を省略。https://arxiv.org/html/2306.11706v2 導入、§3、§4.2、§5.3を選読。3実機身体の検査を含むが、未学習KUKA身体のzero-shot成功は0であり、全身体への即時転移を主張しない。言語条件なしの支援的基礎。原著実装/重み/実装licenseは公式blog・論文・公式組織対象code検索では確認できずunknown。外部のRoboCAT名再実装を公式releaseと扱わない。出版側のFoundation Agentという別表題では別rowを作らずarXiv正式題名を維持。PDF未取得。
