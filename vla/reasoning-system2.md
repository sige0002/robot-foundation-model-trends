<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# VLA · Vision–Language–Action / reasoning-system2

[← vla](README.md) · [CSV master](../papers.csv)

17 records · Published date 降順（同日 ID 降順）

### IFRoboEval: Compositional Evaluation of Fine-Grained Instruction Following in Robotic Manipulation

- ID: `VLA-0393`
- Published: 2026-12-23
- Authors: Xinzhu Dong; Xin Zhou; Zhaoyang Shi; Siting Li; Wuxuan Gong; Miao Jin; Chen Wei; Xiaobo Liu; Pengbo Wang; Weiran Xu; Sheng Gao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38776) · [PDF](https://arxiv.org/pdf/2612.38776)
- Tags: IFRoboEval, instruction-following, conditional-requirements, benchmark
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

対象選択・終端状態・動作順序・過程の要求を個別、同時または条件付きで組み合わせた指示追従ベンチマーク。

**主な貢献**

LIBERO40タスクから候補約1700、評価用416タスクを作成。6方策の通常成功と全指示満足が異なることを示す。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### Executable but Not Composable: Diagnosing Compositional Generalization Failures in Vision-Language-Action Models

- ID: `VLA-0370`
- Published: 2026-12-18
- Authors: Zhaoyang Shi; Xin Zhou; Xinzhu Dong; Miao Jin; Wuxuan Gong; Chen Wei; Xiaobo Liu; Jitong Huo; Pengbo Wang; Weiran Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30380) · [PDF](https://arxiv.org/pdf/2612.30380)
- Tags: skill-composition, boundary-supervision, diagnostics
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

低水準スキルの単発実行から未見の連鎖まで段階を分け、VLAが既習動作を組み合わせられるか調べる。

**主な貢献**

スキル終了の遅れ、次スキルの早期開始、事前学習での組合せ不足を分離し、境界の監督と階層実行を比較する。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### Graph2Act-VLA: Enhancing Long-Horizon Manipulation with Object-Centric Graph Representations of Stage Goals

- ID: `VLA-0361`
- Published: 2026-12-17 · Updated: 2026-12-20
- Authors: Shuai Shao; Yao Li; Chenxi Li; Yuxuan Xiao; WeiKai Shi; Wuyang Zhang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28606) · [PDF](https://arxiv.org/pdf/2612.28606)
- Tags: Graph2Act-VLA, object-state-graph, subgoal, waypoints, long-horizon
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

サブゴール画像全体の代わりに、物体の目標座標と関係をグラフとして表現し、その中間トークンを使って粗い3D経由点から細かな動作チャンクを生成する。

**主な貢献**

7シミュレーション課題で平均完遂62.4%、Franka/AgileXの4実機長期課題で73.5%と報告。実機にはブロックに加え、遮断器・ベアリング・管の順次コンベヤ投入を含む。

**確認記録**

- Checked: 2026-12-22 · Review: verified
- arXiv v1 §3–4・Tables 1/2・付録Gを確認。実機は各課題50試行；成功は課題全体の規定段階と最終構成で判定。工場運用での品質保証ではない。 本文の明示リンクから当該実装、学習済み重み、ライセンスを確認できず。 12月22日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価条件は旧確認記録に基づく。 要旨では従来の主要手法・評価を確認。改訂箇所の全差分は未確認。

### π1: Action-native pre-training for long-horizon reasoning and dexterous control

- ID: `VLA-0354`
- Published: 2026-12-16
- Authors: Physical Intelligence; Ali Amin; Jon Anderson; Raichelle Aniceto; et al.
- Venue: Physical Intelligence technical report
- Links: [Paper](https://www.pi.website/download/pi1.pdf) · [PDF](https://www.pi.website/download/pi1.pdf) · [Project](https://www.pi.website/blog/pi1)
- Tags: pi1, action-native, asynchronous-reasoning, video-auxiliary, value-conditioning
- Model size: 8B language backbone (not total)
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

言語モデルに視覚と行動を早期から共同学習させ、推論を低速のタスク判断と高速の動作判断に分けるロボット方策。

**主な貢献**

動画潜在の予測は学習時の補助信号で、制御時に未来動画を行動へ入力しない。価値モデルを使った行動条件付けも組み込む。論文の物理タスク地平はπ0.7の39秒に対し413秒で、人間の遠隔操作時間を基準とした指標であり、実行時間や完全成功率ではない。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- 2026-12-16公開の公式ブログと技術報告§3–4・図7。個人著者は抜粋。公式はパートナーAPIとベータを案内しており、公開実装・重み・実装ライセンスは未確認。

### Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back

- ID: `VLA-0310`
- Published: 2026-12-09
- Authors: Yu-Fan Lin; Chih-Chung Hsu; Xin Li; Ming-Ching Chang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.14234) · [PDF](https://arxiv.org/pdf/2612.14234) · [Project](https://vanlinlin.github.io/instruction-writeback/)
- Tags: instruction-write-back, kv-intervention, language-grounding
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結したVLAで、指示と中立文の差が画像の鍵・値表現に表れる場合、その差分を推論時に増幅する。

**主な貢献**

指示されたマグを最初に向くが途中で別のマグに流れる失敗を分離し、再学習なしで指示信号を補強した。

**確認記録**

- Checked: 2026-12-11 · Review: verified
- arXiv書誌・版履歴確認。本文§3–5確認。新しい開始条件のマグ実験で50.8→94.2%。LIBERO-CFでは改善するが、元のLIBEROでは4.05ポイント低下。全VLAに有効とは報告していない。

### SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation

- ID: `VLA-0301`
- Published: 2026-12-07
- Authors: Wang, Bin; Chen, Xinyi; Ma, Mengchen; Zhang, Pingrui; Zhong, Weipeng; Xu, Xiaoxu; Lin, Jingli; Yang, Shuai; Cao, Jiafei; Wang, Jingbo; Li, Kailin; Zhang, Weinan
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.11628) · [PDF](https://arxiv.org/pdf/2612.11628) · [Project](https://blinleaf.github.io/spavla/)
- Tags: 3D-geometry, spatial-QA, target-disambiguation, robot-control
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

3D特徴をVLMに融合し、軌道に対応する空間質問応答で学習する。推論時には指示から特定した対象や置き先を行動生成器に渡す。

**主な貢献**

空間理解を明示的な回答として動作へ接続し、20タスクのSimplerEnv-Spatialと実機で評価。HFモデルページにはカードのみで、重みファイルは確認できない。

**確認記録**

- Checked: 2026-12-08 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTML本文の手法・評価箇所を確認。 公式GitHubは空。https://huggingface.co/binwang02/SpaVLA-6B の確認時点のファイル一覧に重み本体なし（モデルカードはCC BY-NC 4.0）。実装ライセンスは未確認。 実行可能な学習済み重みは未確認。

### Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models

- ID: `VLA-0286`
- Published: 2026-12-03
- Authors: Simon Sukup; Albert Wilcox; Giuliano Albanese; Carl Brander; Isar Meijer; Reuben Tan; Marc Pollefeys; Oier Mees
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05733) · [PDF](https://arxiv.org/pdf/2612.05733) · [Code](https://github.com/adaptive-vla-reasoning/adaptive-vla-reasoning) · [Project](https://adaptive-vla-reasoning.github.io/)
- Tags: AWARE, adaptive-reasoning, self-distillation, manipulation-phase
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

毎ステップに長い推論列を生成するVLAから、現在の操作段階で行動予測に効く短い推論列を自己蒸留する。

**主な貢献**

元方策の行動予測との整合を利用して、推論するタイミング・内容・量を適応させる。正しい推論でも別の操作段階へ移すと性能が落ちることを介入で検証した。

**確認記録**

- Checked: 2026-12-04 · Review: verified
- arXivのv1投稿履歴・要旨・HTML本文の§III–IVを確認。公式リポジトリの学習実装とMITライセンスを確認。READMEは変換手順と学習元のECoT重みを案内するが、AWAREの重み公開は未確認。

### PhyDEX: A Benchmark for Physical Reasoning in Vision-Language-Action Models via Dynamic Extrinsic Dexterity

- ID: `VLA-0249`
- Published: 2026-11-19
- Authors: Hao Vo; Taisei Hanyu; Yuki Ikebe; Pham Tri Quang; Sreevenkata Anjani Tishita Godavarthi; Nghi D. Q. Bui; Daniel Sonntag; Chase Rainwater; Duy Minh Ho Nguyen; Anh Nguyen; Ngan Le
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.26565) · [PDF](https://arxiv.org/pdf/2611.26565)
- Tags: benchmark, physical-reasoning, dynamic-manipulation, extrinsic-dexterity, throwing
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボットの投擲を通じ、質量、重心、摩擦の異なる物体をVLAが扱えるかを調べる評価基盤。9タスク・100シーン、約3.5万軌跡を自動生成する。

**主な貢献**

投擲前の操作失敗と物理特性への対応不足を分析。評価した3種類の既存VLAはいずれも全体成功率3%未満で、真の物理特性を与える介入で成功率がおよそ倍になったと報告。

**確認記録**

- Checked: 2026-11-23 · Review: verified
- arXiv v1・HTMLのベンチマークと実験を確認。公式実装、重み、実装ライセンスは未確認。

### CoBoVLA: Decoupling Language from Action with Discrete Codes for Robust and Interpretable Robot Manipulation

- ID: `VLA-0240`
- Published: 2026-11-17 · Updated: 2026-11-17
- Authors: Mehul Arora; Dhruv Agarwal; Ambuj Agrawal
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.22395) · [PDF](https://arxiv.org/pdf/2611.22395)
- Tags: discrete-codes, paraphrase-robustness, action-segmentation, failure-diagnosis
- Model size: 250M
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

自然言語を離散ステップコードに変換し、視覚プランナーが行動コード列を生成する。運動制御器は言語を直接受け取らず行動コードを実行する。

**主な貢献**

意味と運動の中間コードを分け、指示理解と実行の失敗を切り分ける。LIBERO-Paraの条件を揃えたエピソードで78.5%、言い換えでLoRA調整したSmolVLAは36.5%。実機評価なし。

**確認記録**

- Checked: 2026-11-20 · Review: verified
- arXiv v1書誌・§§3–5を確認。比較はLIBERO-Goal系シミュレーション。標準評価の一部初期状態はDAgger学習と重複し、著者は除外集計も報告。実装・重み・ライセンス未確認。

### NavBind: Diagnosing Instruction-Action Binding at Route Forks in Navigation VLAs

- ID: `VLA-0237`
- Published: 2026-10-21 · Updated: 2026-10-22
- Authors: Josh Qixuan Sun; Xiaoying Xing; Yurun Chen; Huaiyuan Weng; Wentao Zhu; Mark Crowley
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.29203) · [PDF](https://arxiv.org/pdf/2610.29203)
- Tags: navigation, benchmark, instruction-grounding, counterfactual-evaluation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ナビゲーション成功率だけでは捉えにくい指示と行動の結びつきを、同じ位置・観測履歴・通過済みの指示を保ったまま、分岐先を指定する残りの指示だけを交換して調べる診断手法。R2R-CEとRxR-CEから、両方の経路が実行可能な3,252文脈を構成する。

**主な貢献**

4つの既存ナビゲーションVLAについて、生成行動列、固定参照行動の尤度、視覚的注意・勾配帰属を組み合わせ、報告済みの到達成功率の順位と指示への局所的応答が一致しないことを示す。評価は4行動の局所窓に限られ、後続の回復や注意領域の因果的妥当性は検証しない。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- arXiv履歴でv1=2026-10-21、v2=2026-10-22を確認。v2 HTMLの方法・Table 1・評価設定・Limitationsを選択確認: https://arxiv.org/html/2610.29203v2 。公式チェックポイントの報告済みSRを引用した診断であり、本研究による全経路SRの再測定ではない。論文内・arXivに公式コード/新規重みの提供先を確認できず、公開状態と実装ライセンスはunknown。PDF URLはabs HTMLのcitation\_pdf\_urlとリンクhrefを照合し、PDFは取得していない。

### Reasoning as a Distribution: Generative Plan Latents for Vision-Language-Action Models

- ID: `VLA-0227`
- Published: 2026-10-20 · Updated: 2026-12-18
- Authors: Matteo Cercola; Katie Z Luo; Milan Ganai; John Irvin Alora; Simone Formentin; Marco Pavone
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.28166) · [PDF](https://arxiv.org/pdf/2610.28166) · [Project](https://matcercola18.github.io/reasoning-as-a-distribution/)
- Tags: GPL, generative-plan-latent, rectified-flow, plan-steering, outcome-reranking, soft-token-interface, redundancy-principle, pi0, pi0.5
- Model size: pi0 / pi0.5 backbone; total unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

VLAの中間計画を単一ベクトルで確定せず、物体・把持・経路などの選択肢を持つ低次元の条件付き分布として学習する。計画をsoft token経由で行動生成へ渡し、推論時の選択指定や実行成否による候補の再重み付けを可能にする。

**主な貢献**

計画分布を行動分布と別の指定・再重み付けの対象にする。v3はSO-101上のπ0.5による実機選択課題を追加。標準4 SimplerEnv課題では成功率の差を検出せず、遮蔽前に算出した計画を保持する条件では0.12→0.38。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v3 §6.3とAppendix Jで、v1未記載のSO-101実機の選択課題を確認。実機例と、シミュレーションでの指定物体への接近割合0.48→0.94や遮蔽条件0.12→0.38を区別。コード・重み・実装ライセンスは未確認。

### Fast Plans, Faithful Actions: Closing the Planning-Execution Gap in Hierarchical Vision-Language-Action Models

- ID: `VLA-0139`
- Published: 2026-09-25
- Authors: Chuanliang Xie; Boyu Ma; Gen Li; Yizhou Liu; Houwang Chen; Xinyu Zhou; Jianfei Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2609.30833)
- Tags: hierarchical-VLA, Block-AR, normalized-goal-modulation, waypoints, anti-shortcut-training
- Model size: 3.66B total; 46.4M–49.6M trainable LoRA parameters
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

π0.5由来の階層VLAで、ウェイポイントを一括生成するBlock-ARと、行動層へ目標差分を注入するNormalized Goal Modulationを組み合わせる。計画の遅さと実行器が計画を無視する問題を別々に検査する。

**主な貢献**

同じ学習条件のLIBERO比較でBlock-ARへのNGM追加が平均成功95.85%から98.45%へ改善。双腕実機では計画時間1094msから125msを報告し、計画時間・通信込み遅延・運動時間比率を区別する。

**確認記録**

- Checked: 2026-10-03 · Review: verified
- arXiv v1初稿・著者・arXiv DOIを確認。HTML https://arxiv.org/html/2609.30833v1 の3節、4.1–4.4節、6.2–6.4節を確認。LIBEROは各suite 500試行、実機は各方式60試行で操作者判定。実機の8.7倍はplan latencyでエンドツーエンドの制御速度ではない。計画は同じ結合VLA内のモジュールで、独立汎用Agentとの統合とは分類しない。本文リンクと題名検索で専用実装・重み・実装ライセンス未確認。PDF未取得。

### H-VLA: Hierarchical Vision-Language-Action Model with Key-Action Reasoning and Motion Planning in a Unified Action Space

- ID: `VLA-0127`
- Published: 2026-09-19
- Authors: Xiongfeng Peng; Lu Xu; Yandong Wang; Jiaqian Yu; Zirui Zheng; Yamin Mao; Weiming Li; Inseop Chung; Hyun-woong Cho; Jaewook Yoo; Dongwook Lee; Daehyun Ji; Chao Zhang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2609.22895)
- Tags: hierarchical, key-action, camera-centric, motion-planning
- Model size: Prismatic-7B backbone; total unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

次の操作サブゴールを予測するKey-Action Modelと、そこへ到達する密な行動列を生成するMotion Planning Modelを分離するH-VLA。カメラ中心の共通行動空間で機体・視点の差を吸収する。

**主な貢献**

意味的な3D末端目標と低レベル動作生成を明示的に分け、サブゴール重視の事前学習と動作重視の微調整を採用。SimplerEnvおよびAgilex実機で汎化を評価。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- arXiv v1 only. Primary HTML https://arxiv.org/html/2609.22895v1 §3.1/B.2 verifies Prismatic-7B backbone; complete model size unverified. No official project, research implementation/license, or weights found in checked primary links and targeted title/repository search. Paper URL and arXiv-issued DOI verified on abstract page. PDF linked by arXiv but exact href not extracted and PDF not fetched; pdf\_url left blank. Unknown means unverified, not a closed-source claim.

### π0.5: a Vision-Language-Action Model with Open-World Generalization

- ID: `VLA-0107`
- Published: 2025-04-22 · Updated: 2025-04-22
- Authors: Physical Intelligence; Kevin Black; Noah Brown; James Darpinian; Karan Dhabalia; Danny Driess; Adnan Esmail; Michael Equi; Chelsea Finn; Niccolo Fusai; Manuel Y. Galliker; Dibya Ghosh; Lachy Groom; Karol Hausman; Brian Ichter; Szymon Jakubczak; Tim Jones; Liyiming Ke; Devin LeBlanc; Sergey Levine; Adrian Li-Bell; Mohith Mothukuri; Suraj Nair; Karl Pertsch; Allen Z. Ren; Lucy Xiaoyang Shi; Laura Smith; Jost Tobias Springenberg; Kyle Stachowicz; James Tanner; Quan Vuong; Homer Walke; Anna Walling; Haohuan Wang; Lili Yu; Ury Zhilinsky
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2504.16054) · [PDF](https://arxiv.org/pdf/2504.16054) · [Code](https://github.com/Physical-Intelligence/openpi) · [Project](https://www.physicalintelligence.company/blog/pi05)
- Tags: π0.5, open-world-generalization, co-training, semantic-subtasks, long-horizon
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

π0を基に、複数ロボット、Webデータ、高レベル意味予測などの異種タスクを共同学習。画像・言語・物体検出・サブタスク・低レベル行動を混ぜ、未経験の家庭環境で長期かつ器用な操作を評価した。

**主な貢献**

高レベル意味知識と低レベル行動の異種共同学習を使い、実世界の未経験環境への汎化を拡張。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公式openpi READMEにpi05\_baseとLIBERO/DROID checkpoint。公開実装はflow-matching headの訓練・推論をサポート。 Code license: Apache-2.0; https://github.com/Physical-Intelligence/openpi/blob/main/LICENSE.

### CogACT: A Foundational Vision-Language-Action Model for Synergizing Cognition and Action in Robotic Manipulation

- ID: `VLA-0115`
- Published: 2024-11-29 · Updated: 2024-11-29
- Authors: Qixiu Li; Yaobo Liang; Zeyu Wang; Lin Luo; Xi Chen; Mozheng Liao; Fangyun Wei; Yu Deng; Sicheng Xu; Yizhong Zhang; Xiaofan Wang; Bei Liu; Jianlong Fu; Jianmin Bao; Dong Chen; Yuanchun Shi; Jiaolong Yang; Baining Guo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2411.19650) · [PDF](https://arxiv.org/pdf/2411.19650) · [Code](https://github.com/microsoft/CogACT) · [Project](https://cogact.github.io/)
- Tags: CogACT, cognition-action, diffusion-transformer, action-ensemble, componentized-VLA
- Model size: 7B VLM + up to 300M action module
- Open-source: true
- Code / weights / license: available / available / open-source

**概要（日本語）**

VLMを単純な離散動作予測器へ変える代わりに、その認知特徴で専用diffusion action Transformerを条件付けする。行動モジュールの規模と設計を比較し、新ロボットへの適応・未知物体や背景への汎化を評価した。

**主な貢献**

VLMの認知表現と連続行動生成をモジュール分離し、類似度に基づく適応的行動アンサンブルを導入。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公式projectにVLMとaction module規模。コード・重みMIT: https://github.com/microsoft/CogACT\#license Code license: MIT; https://github.com/microsoft/CogACT/blob/main/LICENSE.

### RT-H: Action Hierarchies Using Language

- ID: `VLA-0113`
- Published: 2024-03-04 · Updated: 2024-06-01
- Authors: Suneel Belkhale; Tianli Ding; Ted Xiao; Pierre Sermanet; Quon Vuong; Jonathan Tompson; Yevgen Chebotar; Debidatta Dwibedi; Dorsa Sadigh
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2403.01823) · [PDF](https://arxiv.org/pdf/2403.01823) · [Project](https://rt-hierarchy.github.io/)
- Tags: RT-H, language-action-hierarchy, human-intervention, semantic-sharing, hierarchical-policy
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

高レベルタスクから直接動作へ写像せず、「腕を前へ動かす」などの言語的動作を中間段階に置く。異なるタスク間で低レベル構造を共有し、人間の言語介入に応じた修正と、その介入からの学習を評価した。

**主な貢献**

タスク→言語動作→ロボット行動という階層を学び、言語介入可能な低レベル制御を構成。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公開実装・重み・実装ライセンスは確認できずunknown。

### RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control

- ID: `VLA-0102`
- Published: 2023-07-28 · Updated: 2023-07-28
- Authors: Anthony Brohan; Noah Brown; Justice Carbajal; Yevgen Chebotar; Xi Chen; Krzysztof Choromanski; Tianli Ding; Danny Driess; Avinava Dubey; Chelsea Finn; Pete Florence; Chuyuan Fu; Montse Gonzalez Arenas; Keerthana Gopalakrishnan; Kehang Han; Karol Hausman; Alexander Herzog; Jasmine Hsu; Brian Ichter; Alex Irpan; Nikhil Joshi; Ryan Julian; Dmitry Kalashnikov; Yuheng Kuang; Isabel Leal; Lisa Lee; Tsang-Wei Edward Lee; Sergey Levine; Yao Lu; Henryk Michalewski; Igor Mordatch; Karl Pertsch; Kanishka Rao; Krista Reymann; Michael Ryoo; Grecia Salazar; Pannag Sanketi; Pierre Sermanet; Jaspiar Singh; Anikait Singh; Radu Soricut; Huong Tran; Vincent Vanhoucke; Quan Vuong; Ayzaan Wahid; Stefan Welker; Paul Wohlhart; Jialin Wu; Fei Xia; Ted Xiao; Peng Xu; Sichun Xu; Tianhe Yu; Brianna Zitkovich
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2307.15818) · [PDF](https://arxiv.org/pdf/2307.15818) · [Project](https://robotics-transformer.github.io/)
- Tags: RT-2, VLM-transfer, web-knowledge, action-tokenization, semantic-generalization
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

Web規模の視覚言語モデルをロボット軌跡と視覚言語タスクで共同微調整し、動作をテキストトークンとして出力するRT-2を提案。物体・指示の汎化に加え、ロボットデータに直接ない意味的判断を評価した。

**主な貢献**

言語出力と離散ロボット行動を同じトークン空間で学び、Web知識を低レベル制御へ直接転移。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公式論文・プロジェクトを確認。公開実装と実装ライセンスを確認できず、open\_sourceはunknown。
