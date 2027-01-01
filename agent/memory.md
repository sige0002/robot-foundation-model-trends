<!-- GENERATED from papers.csv by scripts/build_markdown.py; do not edit directly. -->
# Agent / memory

[← agent](README.md) · [CSV master](../papers.csv)

35 records · Published date 降順（同日 ID 降順）

### Read, Act, Check: A Code-Writing Robot Agent with Task Knowledge from Human Demonstrations

- ID: `AGENT-0348`
- Published: 2026-12-31
- Authors: Sheng Wang; Yong Yin; Yiyang Yu; Yanxi Lu; Guangrui Shen; Yingzhe Li; Yuanjun Sun; Guanxiong Sun; Qing Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.49828) · [PDF](https://arxiv.org/pdf/2612.49828)
- Tags: demonstration-to-text, proprioception, code-agent, RoboCasa
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

TermiAgent-RSIは人の遠隔操作記録を評価前にテキスト知識化し、関連ページを検索してコード実行し、固有受容から滑り・停止を検知する。

**主な貢献**

モデル重みを更新せずRoboCasa365 leaderboard93.2%、未実演16課題93.3%と著者報告。知識抽出用実演あり、実機結果ではない。

**確認記録**

- Checked: 2027-01-01 · Review: verified
- arXiv初稿日・正式タイトル・著者・要旨・PDFリンク確認（PDF未取得）。 HTMLの要旨および関連図表・本文抜粋を選択確認。全本文精読ではない。 未確認の実装・重み・実装ライセンスはunknown。 独立追試なし。

### MEMI: Reverse-Engineering What Robots Should Remember

- ID: `AGENT-0342`
- Published: 2026-12-30
- Authors: Sooyoung Ryu; Yinpei Dai; Yilun Du; Chelsea Finn; Yuejiang Liu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48606) · [PDF](https://arxiv.org/pdf/2612.48606)
- Tags: MEMI, inverse-memory, reasoning, self-improvement
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

デモの将来行動を説明するために過去観測から必要な記憶を逆問題として推定し、注釈器・方策のpromptを反復改善する。

**主な貢献**

十分性、予測可能性、必要性で記憶候補を制約し、RoboMME16・MIKASA5・実機2タスクで評価。強力な推論モデルでRoboMME97.0%、下位制御あり99.4%。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### RoboDB: Retrieval-Augmented Robot In-Context Learning from Internet Demonstrations

- ID: `AGENT-0341`
- Published: 2026-12-30
- Authors: Wenqi Jiang; Qi Wen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.48582) · [PDF](https://arxiv.org/pdf/2612.48582)
- Tags: RoboDB, Robot-RAG, internet-demonstrations, SO-101
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

公開ロボットデータの映像・指示から検索索引を作り、現在の指示と場面に近い他機種のデモをRUAのin-context例として利用する。

**主な貢献**

1.1万超のHFデータセットからエピソードを選別・索引化。SO-101の実機対象タスクで成功47→67%、進行70→84。対象機種同一学習済み方策とは別の比較。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。公開HTMLの関連手法・評価記述を照合（全節の再検証ではない）。 本文表3の後日追加カード課題ではRoboDB3/5、デモなし3/5で全タスクに改善を保証しない。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### A Systematic Study of Long-Context Streaming Audiovisual Memory Representations for Embodied Agents

- ID: `AGENT-0333`
- Published: 2026-12-29
- Authors: Haochen Zhang; Sachit Mahajan; Omid Alizadeh; Richard Kim; Yonatan Bisk; Luca Carlone
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.47401) · [PDF](https://arxiv.org/pdf/2612.47401)
- Tags: streaming, audio-visual, memory-evaluation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ストリーミング映像音声の長期記憶を暗黙・生データ・構造化・混合方式に整理し、逐次の更新と問い合せに必要な指標を比較する。

**主な貢献**

正確性、保持、強化、可塑性に加え容量と読書き遅延を同じ枠組みで比較し、有力方式の保持のボトルネックを改良。ロボット制御実績の代替指標ではない。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv v1書誌・初稿日・著者・要旨・PDFリンク確認（PDF未取得）。要旨記載範囲。 未確認の実装・重み・ライセンスはunknown（明示ライセンス未発見はunspecified）。独立追試なし。

### Uni-MemRSI: Recursive Self-Improvement through Generalizable Memory for Robot-Use Agents

- ID: `AGENT-0318`
- Published: 2026-12-25
- Authors: Zefan Feng; Yaoyu Yang; Tianqi Ni; Zhi Tao; Sifan Zhou; Fengyu Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41662) · [PDF](https://arxiv.org/pdf/2612.41662)
- Tags: robot-use-agent, self-improvement, tool-reuse, scene-binding
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボット操作の再利用可能なツールと、現在の場面から決める座標・引数を分離し、成功手順と失敗診断を別々に保存する。

**主な貢献**

RoboDojoの4能力平均で成功93.15%と報告。モデル重みを変えず、場面ごとに引数を再推定するメモリによって同一タスク反復時の実行時間を削減。

**確認記録**

- Checked: 2026-12-29 · Review: verified
- arXiv初稿日・書誌・著者と要旨を確認（PDFリンクのみ、PDF未取得）。 数値・条件は要旨の記載範囲。本文詳細は未検証。  未確認のコード・重み・実装ライセンスはunknown。自前の学習・実機再現なし。

### Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots

- ID: `AGENT-0316`
- Published: 2026-12-24
- Authors: Jonguk Cheon; Jeonghwa Heo; Seokjin Park; Yeonsoo Park; Gyeongrak Choe; H. Jin Kim; Youngseok Jang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41439) · [PDF](https://arxiv.org/pdf/2612.41439) · [Project](https://seasoned-place.github.io)
- Tags: Seasoned-Place, long-term-spatial-memory, event-annotation, RGBD, benchmark
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

2部屋・180時系列セッション・362物体インスタンスを収録し、永続ID・6DoF姿勢・メッシュ・配置変化の原因イベントと多センサ観測を関連づける。

**主な貢献**

時刻と活動の因果的手がかりを分離して場所履歴・予測を評価。時刻とイベントの対応崩れ条件で対象収納場所正解率39.5→79.9%と報告。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。要旨の範囲。一次資料リンク先の公式projectを確認。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### When Should Robot-Use Agents Forget?

- ID: `AGENT-0311`
- Published: 2026-12-24
- Authors: Yi Zhang; Linseng Zhang; Xiqiao Xiong; Xiang Fan; Hongwei Du
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.41181) · [PDF](https://arxiv.org/pdf/2612.41181)
- Tags: robot-use-agent, stale-dialogue, counterfactual-branching, memory-clearing, grasp-slip
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

物理状態が変わって履歴と現状が矛盾する場合を、把持保持・滑落後の同一状態から会話保持/消去の反実仮想実験で調べる。

**主な貢献**

消去は滑落後+44.3ポイントだが保持時−42.0ポイントと相反。凍結視覚の検知で動きを止め古い対話を消去するAnchor Preemptionを評価。

**確認記録**

- Checked: 2026-12-25 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/25告知）。HTML関連手法・評価を選択確認。 一次資料記載GitHub https://github.com/yikise/RUA-Forget は確認時404。資料の存在とコード提供を区別。 HTML counterfactual・closed-loop評価: 同一分岐状態と新カメラで対照。履歴消去の正負効果は滑落/保持を分けて評価、汎用の毎回消去則ではない。

### Selection, Not Compression: Adaptive Context Management for Embodied Agents in Long-Horizon Manipulation

- ID: `AGENT-0302`
- Published: 2026-12-23 · Updated: 2026-12-30
- Authors: Jiaji Rao; Shengbang Liu; Yixian Zhang; Xinyu Shi; Chang Ge; Yuyang Yan; Yufan Chen; Zhilong Wan; Wenbo Li; Wenhao Tang; Yang Zhao; Gongyue Teng; Feng Gao; Ziyu Xiong; Guanghui Ren; Maoqing Yao; Yu Wang; Wenbo Ding; Chao Yu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.39037) · [PDF](https://arxiv.org/pdf/2612.39037) · [Project](https://rpent-skim.github.io/)
- Tags: SKIM, context-selection, long-horizon, token-efficiency
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

長期操作エージェントの視覚、計画、動作フィードバック、経験の記録を別々に採点し、必要情報を選択するコンテキスト管理。

**主な貢献**

記録全体の要約を避け、軽量RLで選択閾値を調整。実機平均58.3%から71.7%、入力トークン73%削減と報告。

**確認記録**

- Checked: 2026-12-31 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。 12/31：v2 12/30に改訂、要旨・実験表・公式projectを確認。公式projectの実装リンク https://github.com/RLinf/RPent/tree/dev/rpent-skim はdev refを取得できず、既定branch上に該当実装未確認。外部RPentライセンスを当該手法と混同せずunknown維持。

### Not Your Average Joe: Role-Guided Robot Acclimation at Deployment

- ID: `AGENT-0299`
- Published: 2026-12-23
- Authors: Jadelynn Dao; Milan Ganai; Yasmina Abukhadra; Mozhgan Nasr Azadani; Clark Barrett; Jiajun Wu; Marco Pavone
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.38641) · [PDF](https://arxiv.org/pdf/2612.38641)
- Tags: role-guided-acclimation, site-specific-knowledge, value-of-information
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

導入時の環境探索を単なる地図被覆でなく、ロボットの役割から想定される物体・判断に条件付ける。方策本体は固定する。

**主な貢献**

情報価値に基づいて探索先と保持経験を選ぶ。約44万シミュレーション評価・255実機試行で予算が小さい場合の効果を検証。

**確認記録**

- Checked: 2026-12-24 · Review: verified
- arXiv書誌・版履歴・要旨を確認（12/24告知）。要旨の範囲で記述。 公開実装・重み・実装ライセンスは独立未確認（unknown）。

### HomeBody: A Humanoid That Explores, Remembers, and Acts on Its Own

- ID: `AGENT-0290`
- Published: 2026-12-22
- Authors: Gio Huh; Cayden Gu; Takara E. Truong; Justin Gu; C. Karen Liu; Guy Tevet
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.36163) · [PDF](https://arxiv.org/pdf/2612.36163)
- Tags: HomeBody, humanoid, semantic-map, exploration
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

未知の室内を自律探索して空間意味情報を蓄積し、言語目標に応じて既存スキルを組み合わせるヒューマノイド基盤。

**主な貢献**

タスク専用学習なしの実機G1で探索・記憶・計画修正を統合し、複数タスクにおける空間情報と意味情報の組合せを比較。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv書誌・初稿日・著者・要旨を確認。 要旨の範囲で記述。 公開コード・重み・実装ライセンスは個別未確認（unknown）。

### From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation

- ID: `AGENT-0282`
- Published: 2026-12-18
- Authors: Chenxin Ma; Xin Liu; Hao Jing; Zhihao Zhang; Zeyu Zhang; Ziyuan Jiao
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.31068) · [PDF](https://arxiv.org/pdf/2612.31068)
- Tags: persistent-runtime, mobile-manipulation, async-execution
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

移動操作エージェントが依頼ごとに切り離されないよう、世界状態と根拠付き記憶を実行間で維持する。

**主な貢献**

実行器・モデルを変更せず、共有空間と先回りの協調を追加。3シーンの連続課題では完了率91.7→99.2%、応答回数と移動量も別に集計した。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 v1 §§3–4、本文Table 1確認。91.7→99.2%は同表の比較で、同じ91.7%の記憶なし条件との比較もある。引用されたPyRUA基盤は当該システムの公開実装とは区別。 公式コード・専用重み・実装ライセンスの公開は未確認。

### Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness

- ID: `AGENT-0279`
- Published: 2026-12-18 · Updated: 2026-12-22
- Authors: Yuxuan Yan; Shiqi Jiang; Siru Chen; Ruichun Ma; Yifan Yang; Xin Ding; Ting Cao; Qianqian Yang; Zhiguo Shi; Yuanchao Shu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30218) · [PDF](https://arxiv.org/pdf/2612.30218)
- Tags: embodied-navigation, experience-reuse, verification
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

ロボットが過去に通った軌跡、映像、完了結果を保存し、別の軌跡の断片を意味領域で接続する。

**主な貢献**

上位VLMと局所VLNを分担し、既存モデルの追加学習なしで記憶の更新と複数段の検証を組み込む。

**確認記録**

- Checked: 2026-12-23 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 要旨の公開実装リンクは掲載されているが、確認時にGitHubの公開ツリーを取得できず、配布はunknown。リンクのMMI-Navはデータセットで重みではない。 公式コード・専用重み・実装ライセンスの公開は未確認。 12月23日：arXiv改訂履歴・要旨・著者欄を確認。旧版本文の評価は旧確認記録に基づく。 改訂コメントは結果・評価記述更新。掲載のGitHubは404、HFデータセットは401で、実装・重みの公開状況は未確認。

### LociNav: Pose-Indexed Visual Caching and Retrieval for Iterative Object-Goal Navigation

- ID: `AGENT-0277`
- Published: 2026-12-18
- Authors: Shuyao Shi; Kang G. Shin
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.30051) · [PDF](https://arxiv.org/pdf/2612.30051)
- Tags: embodied-navigation, visual-cache, KV-reuse
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

連続する物体探索で、以前の観測特徴を場所と視線方向にひも付けて再利用する。

**主な貢献**

目標に関連する記憶のみを選び直し、視覚再エンコードとKVプレフィックスの再計算を減らす。HM3D系およびGOAT-Benchで評価。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 公式コード・専用重み・実装ライセンスの公開は未確認。

### Canvas-VLN: From Future Plans to Execution-Grounded Memories for Vision-Language Navigation

- ID: `AGENT-0275`
- Published: 2026-12-18
- Authors: Hansheng Liang; Junyuan Liang; Yakun Fang; Xinting Jiang; Xueli Jiang; Song Peng; Ruifang Zhai
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.29957) · [PDF](https://arxiv.org/pdf/2612.29957) · [Code](https://github.com/Haidarshow/Canvas-VLN)
- Tags: VLN, execution-trace, visual-memory
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

言語誘導ナビゲーションで画像上の経路を予測し、短い先頭部分を実行する。

**主な貢献**

予定した軌跡ではなく、実際に通った点を過去の画像へ逆投影して保存し、次の計画に使う。評価はR2R-CE/RxR-CEの未見分割。

**確認記録**

- Checked: 2026-12-21 · Review: verified
- arXiv v1の書誌・初稿日・要旨を確認。 著者GitHubにsrc/configsとMITのLICENSEを確認。

### Stop Going Back and Forth: Closed-Loop Global Spatial Memory for Lifelong Object Navigation

- ID: `AGENT-0270`
- Published: 2026-12-17
- Authors: Yuanfeng Hu; Zeyi Liu; Zixuan Chen; Jing Zhou; Keke Huang; Chunhua Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.28129) · [PDF](https://arxiv.org/pdf/2612.28129)
- Tags: LoopNav, lifelong-object-navigation, spatial-memory, decision-oscillation, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

観測を意味・外観・幾何の整合性で選別し、物体と未探索領域を全体地図に統合する。VLMには直近の移動履歴も与え、同じ場所を往復する判断を抑える。

**主な貢献**

3つのナビゲーション評価で強い比較対象より最大13.5ポイントの成功率改善。実環境試行ではカテゴリ目標24/25、参照画像21/25、文章記述18/25で、計63/75。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1の書誌・初稿日および本文のTables 1–4および実環境評価を確認。13.5ポイントは特定ベンチの最大差で、63/75は著者の限定した設定。コード・重み・実装ライセンス未確認。

### Lessons, Not Gradients: Experience-Driven Learning for Robotic Agents

- ID: `AGENT-0267`
- Published: 2026-12-17
- Authors: Yuen Fui Lau; Nga Teng Chan; Yichen Luo; Mohamed Sobhy Morsi; Zile Kang; Qifeng Chen
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.27860) · [PDF](https://arxiv.org/pdf/2612.27860)
- Tags: experience-consolidation, video-demonstrations, conditional-strategies, RoboDojo, frozen-VLM
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLMの操作履歴とデモ動画を、適用条件・確認点・復旧・制約付きの文章戦略に要約して記憶する。後続タスクの評価時は獲得知識を固定する。

**主な貢献**

RoboDojoでPyRUA-Leanより加重タスク得点が5.8点高い。動画併用は5回目の知識獲得パスで相互作用のみの55.25点に対して65.40点。得点であって成功率ではない。

**確認記録**

- Checked: 2026-12-18 · Review: verified
- arXiv v1の書誌・初稿日および本文の評価設計、Table 1および逐次学習結果を確認。評価はシミュレーション、コード・重み・実装ライセンス未確認。

### VENOM: A Persistent Embodied Agent with Continuous Presence, Multi-Horizon Tasks, and Evidence-Preserving Memory

- ID: `AGENT-0244`
- Published: 2026-12-11
- Authors: Yeyi Guan; Jihong Wang; Jiawei Tian; Ran Chen; Cheng Zhang; Wei Fang; Xingyu Lou; Jun Wang; Guangping Fu; Xin Liao; Jiangtao Luo; Longhua Mai; Yalong Song; Malin Wang; Jia Wu; Dun Zeng; Chao Zhu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.18131) · [PDF](https://arxiv.org/pdf/2612.18131) · [Code](https://github.com/MadeAgents/VenomAgent)
- Tags: VENOM, asynchronous-runtime, evidence-preserving-memory
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

常時知覚・対話・行動を並行処理する身体エージェントのランタイム。期限、実行中の状態、観測証拠を保持し、割込みや遅延した完了通知を扱う。

**主な貢献**

長期責務と短期の行動を分離し、古い実行結果で現在状態を上書きしない制御と、証拠を残す記憶を統合する。

**確認記録**

- Checked: 2026-12-14 · Review: verified
- arXiv版履歴・要旨およびHTMLの手法・評価の関連箇所を確認。実装・重みは実行していない。 実装LICENSEはApache-2.0。 https://github.com/MadeAgents/VenomAgent/blob/main/LICENSE

### Spatially-Grounded Lifelong Memory for Safe Task Planning of Embodied Agents

- ID: `AGENT-0236`
- Published: 2026-12-10
- Authors: Siyuan Li; Zhiyong Lu; Taiyan Lang; Yichao Zhu; Jing He; Aoqi Yan; Peng Liu; Wangmeng Zuo
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.16165) · [PDF](https://arxiv.org/pdf/2612.16165)
- Tags: spatial-memory, hazard-retrieval, vlm-planning, replanning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

環境とのやり取りから得た危険の知識を空間に結び付け、後のタスクで参照するVLMベースの計画手法。

**主な貢献**

ランドマーク・物体からなる階層グラフを近傍から段階的に探索し、危険の根拠をプランナーへ返して実行前の再計画につなぐ。

**確認記録**

- Checked: 2026-12-12 · Review: verified
- arXiv v1書誌・初稿日を確認。要旨・HTML手法構成を確認。著者はシミュレーションと実機で評価。安全認証や未評価環境での保証ではない。TPAMIは投稿中として記載され、採択未確認。

### Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work

- ID: `AGENT-0227`
- Published: 2026-12-09
- Authors: Jiaji Deng; Hao Chen; Yue Wu; Zhaoyang Liu; Bolin Ding
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.15352) · [PDF](https://arxiv.org/pdf/2612.15352) · [Code](https://github.com/tapeo-ai/robot-daily-exam) · [Project](https://www.robot-daily-exam.com)
- Tags: robot-use-agent, persistent-memory, workplace-benchmark, physical-verification
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

六つの模擬職場で十日間の作業を連続実行し、対話から作業ノートや制御コードを残すロボットエージェントを評価する。

**主な貢献**

日をまたぐ記憶と隠れた職場制約への順応を比較。利用者シミュレータの判定は物理的な検証より成功を過大評価し得る。

**確認記録**

- Checked: 2026-12-10 · Review: verified
- arXiv書誌・投稿履歴確認。v1の要旨・HTML。MITのベンチマーク実装を確認。比較対象の基盤モデルは本論文で学習・公開した重みではない。

### How Far Can We Compress? On the Limits of KV Caching for Vision-and-Language Navigation

- ID: `AGENT-0251`
- Published: 2026-12-04
- Authors: Wenhan Jiang; Jiabao Wu; Linrui Xu; Lizheng Zu; Yue Zeng; Yanshan Li; Pan Zhou
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.06975) · [PDF](https://arxiv.org/pdf/2612.06975)
- Tags: OpKV, visual-KV-cache, navigation, supporting-foundation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚言語ナビゲーションのKVキャッシュに対し、注意スコアで残す項目を選び、既取得queryでの出力再構成誤差を使って保存精度を割り当てる。

**主な貢献**

削除耐性と量子化耐性を分離。Table 16のStreamVLN R2R-CEでは視覚KV 101.25→5.59 MiBでも予測0.271→1.317秒、ピーク17.56→16.24 GiB。閉ループシミュレーションで、実機エッジ測定ではない。

**確認記録**

- Checked: 2026-12-16 · Review: verified
- arXiv書誌・版履歴、要旨・HTMLの手法と評価の関連箇所を確認。コード・重みは実行していない。 論文の§3、4と付録C。使用した既存モデルのチェックポイントはOpKV独自の重みではない。実装・重み・実装ライセンスは未確認。

### Robots Should Not Start Over

- ID: `AGENT-0209`
- Published: 2026-12-03
- Authors: Lou, Zeyu; Zeng, Yanhong; Yu, Shaohan; Wang, Yong; Li, Ken; Wei, Jiazhe; Tan, Wende; Shen, Yujun; Cao, Yukang; Si, Chenyang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.05284) · [PDF](https://arxiv.org/pdf/2612.05284)
- Tags: SnowBall, execution-memory, conditional-reuse, RoboDojo, failure-recovery
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

SnowBallは過去の成功・失敗の記録を整理し、重みを更新しないVLMの次回の操作判断に使う。RoboDojoのほか、実機でもタスクや機体をまたいだ事例の再利用を評価した。

**主な貢献**

経験を適用条件と根拠付きの事例・知識に変換し、現在の場面で不足する情報は新たに計測する。今回の実行結果で記憶側の適用条件と知識を再改訂する。

**確認記録**

- Checked: 2026-12-06 · Review: verified
- arXiv v1の初稿日・書誌・要旨と本文の手法・評価節を確認。本文のRoboDojo全体結果と固定ライブラリの未見設定評価は別条件。公開実装・重み・実装ライセンスは未確認。

### EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents

- ID: `AGENT-0204`
- Published: 2026-12-02
- Authors: Gu, Zhifeng; Chen, Ying; Hu, Zhe; Jiang, Rui; Zhang, Zhengjie; Yi, Lei; Zhang, Wenwei; Ge, Yixiao; Wang, Bing
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.03276) · [PDF](https://arxiv.org/pdf/2612.03276)
- Tags: experience-graph, self-improvement, continual-learning
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

実行結果に基づきエージェントの経験を継続更新する。現在状態から目標状態までをつなぐ経験を組み合わせ、既存の経験と関係が古くなる場合にも対応する。

**主な貢献**

経験同士の依存関係をグラフに表し、個々の経験とその適用関係をまとめて更新する。評価は公開のシミュレーション系ベンチマーク。

**確認記録**

- Checked: 2026-12-03 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### TouchMem: Improving Embodied Coding Agents with Tactile Memory

- ID: `AGENT-0200`
- Published: 2026-12-01
- Authors: Li, Jizhong; Shi, Mufan; Min, Nan; Zhou, DaLi; Lu, Shunlin; Ye, Ziyi; Wu, Zuxuan; Jiang, Yu-Gang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2612.01109) · [PDF](https://arxiv.org/pdf/2612.01109)
- Tags: tactile-memory, code-as-policies, contact-rich
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

視覚言語モデルによるコード方策に、触覚履歴と再利用可能な操作スキルを組み込む。シミュレーション8タスクと実機2タスクを使う。

**主な貢献**

生の触覚入力を物理特徴へ変換し、接触履歴を圧縮・検索した後にオンラインのセンサー情報で適用可否を確認する。

**確認記録**

- Checked: 2026-12-02 · Review: verified
- arXiv v1の書誌・投稿履歴・要旨とHTMLの方法・評価の関連箇所を確認。公式実装・重み・実装ライセンスは未確認。

### RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies

- ID: `AGENT-0196`
- Published: 2026-11-27
- Authors: Shilin Ma; Mu Lin; Chubin Zhang; Deyi Zhu; Geyi Fan; Jingqi Tian; Changyuan Wang; Xulong Bai; Xuantang Xiong; Yansong Tang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.37041) · [PDF](https://arxiv.org/pdf/2611.37041)
- Tags: RoboMite, cross-task-dependencies, multi-turn, agent-benchmark
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

以前の操作や観察、証拠、推定した嗜好に依存する後続操作を含む17系列で、ロボットAgentを評価する。VLAとコード実行を共通の評価枠で比較した。

**主な貢献**

独立エピソードでは捉えにくいタスク間依存を4種類に分け、構造化した履歴や、特権的な物体姿勢を与える対照実験を用意する。

**確認記録**

- Checked: 2026-11-30 · Review: verified
- 一次資料arXiv v1の書誌・日時とHTMLの方法・評価節を確認。 確認した論文・公式案内の範囲で実装・重み・実装ライセンス未確認。

### SEEK: Self-Evolution through Execution Knowledge for Robot-Use Agents

- ID: `AGENT-0187`
- Published: 2026-11-25 · Updated: 2026-12-16
- Authors: Guan, Zeyang; Zhao, Qihao; Gong, Rui; Haitian, Zhang; Dai, Yalun; Huang, Yangyu; Xiao, Lingao; Du, Haozhe; Yu, Xuehui; Lu, Ye; Gao, Jianjun; Wang, Ruoyu; Bai, Haowen; Li, Hao; Li, Scarlett; Yap, Kim-Hui
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2611.33915) · [PDF](https://arxiv.org/pdf/2611.33915) · [Code](https://github.com/ZeyangGuan/SEEK-Agentic-Robot-Manipulation) · [Project](https://zeyangguan.github.io/SEEK-Agentic-Robot-Manipulation/)
- Tags: SEEK, execution-knowledge, programmatic-policy, failure-memory
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

凍結した基盤モデルを使う操作エージェントが、試行をまたいで実行手順と操作結果を保持する。

**主な貢献**

再利用可能な手順と、失敗例を含む実測の行動効果を別々に保存し、適用できない条件での手順改訂に使う。

**確認記録**

- Checked: 2026-12-17 · Review: verified
- arXiv v1 手法・RoboDojo評価。著者リポジトリのruntime・evaluation・MIT LICENSEを確認。特定の新規学習重みは未確認。 実装ライセンス: MIT (https://github.com/ZeyangGuan/SEEK-Agentic-Robot-Manipulation/blob/HEAD/LICENSE)。 arXiv v2（2026-12-16）の改題と要旨を確認。RoboDojoのGPT-6.2 Astra比較は42課題の5回試行後で平均タスクスコア80.8対52.3、モデル呼出し76.4%減。v1の34課題比較と区別。

### Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation

- ID: `AGENT-0181`
- Published: 2026-11-20
- Authors: Zhenxuan Fan; Zhuoya Wang; Yuqian Yuan; Wenqiao Zhang; Juncheng Li; Jun Xiao; Siliang Tang; Yueting Zhuang
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2611.27689) · [PDF](https://arxiv.org/pdf/2611.27689)
- Tags: Embodied-Harness, failure-reflection, procedural-memory, execution-memory, manipulation
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

凍結VLMの実行役と振り返り役を分け、短期の実行記憶と長期の経験記憶を維持する。実行失敗の観測を根拠に操作手順の助言を改訂し、次のラウンドで評価する。

**主な貢献**

モデル重みでなく蓄積した手順を改善。論文ではRoboTwin 2.0のC2RでRound 0の59.2%からRound 4の82.4%、PiPER実機3タスク計30試行で29成功を報告。

**確認記録**

- Checked: 2026-11-23 · Review: verified
- arXiv v1の手法・評価節を確認。報告値は選択タスク・GPT-6 Astra評価条件で、広い実機一般化の主張とは区別。公式実装、重み、実装ライセンスは未確認。

### Externalise the Memory: A Pre-Registered Study of Where an Embodied Agent's Experience Should Live

- ID: `AGENT-0172`
- Published: 2026-10-21
- Authors: Cheng-Yin Tu
- Venue: arXiv; CL4FMAgents Workshop at NeurIPS 2026 (non-archival short version)
- Links: [Paper](https://arxiv.org/abs/2610.30478) · [PDF](https://arxiv.org/pdf/2610.30478) · [Code](https://github.com/TPEmist/AionGenos)
- Tags: retrieval-memory, pre-registered-study, negative-result, lora, robot-manipulation
- Model size: Gemma-4-31B-it; LoRA rank 16
- Open-source: unknown
- Code / weights / license: available / available / unknown

**概要（日本語）**

ロボットの経験を方策の重みに蒸留する場合と、過去の教訓・画像を外部メモリから推論時に検索する場合を比較する事前登録研究。単腕リーチ課題で同じ教師軌跡からLoRA学生を学習し、重みを固定したまま検索バッファの有無を比較する。

**主な貢献**

各群100試行の主課題で、記憶蒸留と行動のみの対照の差は+1ポイントで有意でなく、検出力不足として主張を撤回するが反証とはしない。固定重みへの検索追加は探索的比較で+34ポイント、事前登録済みのプロトコル比較では+23ポイント。第2課題の+6ポイントは有意でなく、特定課題・LoRA容量への限定と計測上の欠陥を明示する。

**確認記録**

- Checked: 2026-10-23 · Review: verified
- arXiv v1=2026-10-21。https://arxiv.org/html/2610.30478v1 の設計・結果・Limitations・公開範囲を選択確認。公式release https://github.com/TPEmist/AionGenos/releases/tag/paper-v1-artifacts のAPIでpublished\_at=2026-10-23T03:34:46Zと、SFT/KTOの2つのGGUF LoRA・547画像付き固定バッファのuploaded状態を確認（ファイル未取得）。pyproject.tomlはMITを宣言するがルートにLICENSE本文はなく、独立した許諾本文を確認できないため実装のopen\_source/license\_statusはunknown。重みの独立ライセンスも未確認。生リプレイは未公開。PDF hrefのみ確認、PDF未取得。

### Industrial ReMEmbR: Scaling Spatiotemporal Memory to Robot Fleets

- ID: `AGENT-0166`
- Published: 2026-10-20
- Authors: Jad Yammine; Malek Wahidi; Abrar Anwar; Yan Chang; Mihir Acharya; Anthony Rizk
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.28624)
- Tags: Industrial-ReMEmbR, fleet-memory, spatiotemporal-retrieval, edge-server-split, cached-vision-tokens, on-demand-captioning, semantic-traffic-map
- Model size: Nemotron-3-Nano-4B agent; total system unknown
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

倉庫ロボット群の観測を、位置・時刻付きの共有記憶へ蓄積する。各機体で検索用埋め込み、説明用の視覚token、再構成用latentを一度作り、質問された場面だけサーバーで言語化する。

**主な貢献**

観測時の一律caption生成を省き、同じ表現を検索・通路状況分類・後日の説明へ再利用する構成。模擬倉庫914フレームの通路分類はbalanced accuracy 71.3%で、比較したcaption方式の最高値を6.0ポイント上回った。

**確認記録**

- Checked: 2026-10-21 · Review: verified
- arXiv absで全著者・初稿2026-10-20・改訂なしを確認。読了範囲は一次HTML v1 §§3–7（https://arxiv.org/html/2610.28624v1 ）で、手法・評価・運用上の範囲を確認。PDFリンクはabs/HTML双方から取得を試したがwebで失敗したためpdf\_urlは空欄。4Bはagent単体で総規模ではない。450回のcached-token一致は150フレーム×3質問のgreedy decodingでの結果。100台の計算量・通信量は測定値からの外挿で、100台実運用の実証とは区別。新規の制御方策ではなく共有記憶基盤としてagent/memory。一次論文と題名による限定検索で本研究固有の公式実装・重み・実装ライセンスを確認できずunknown。基盤モデルや原版ReMEmbRの公開状況を継承しない。 2026-10-08〜21の分野別選択増分調査、本文前にcanonical IDと正規化/近似題名を照合。独立した実行・数値再現なし。

### SEAR: Self-Evolving Agentic Robotics

- ID: `AGENT-0158`
- Published: 2026-10-13
- Authors: Xinyi Wang; Bangzheng Li; Hanyu Wang; Lin Zhang; Andrea Yaoyun Cui; Zhenggang Tang; Shyamal Buch; Dejia Xu
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.18792) · [PDF](https://arxiv.org/pdf/2610.18792) · [Project](https://sear.bot/)
- Tags: self-improvement, benchmark, code-as-policy, agent-as-policy, auto-research, skill-memory
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

ロボットエージェントの経験からの改善を調べる枠組み・ベンチマーク。コード方策、実行時エージェント、VLAを微調整する自動研究の三形態を比較し、反復試行、計算時間、記憶継承などを分離する対照評価を設ける。

**主な貢献**

単なる再試行と持続的なスキル・記憶の効果を切り分けるマッチした対照群と、タスク・シミュレータ・実機をまたぐ一般化段階を提示。330シミュレーション課題と5実機課題で、転移は共有手順に限定され、個別解や誤った記憶は一般化しにくいと報告。

**確認記録**

- Checked: 2026-10-15 · Review: needs-review
- arXiv v1・方法/結果: https://arxiv.org/abs/2610.18792 ; https://arxiv.org/html/2610.18792v1 。公式project: https://sear.bot/ 。論文はコード公開を記すが公式repo https://github.com/Self-Evolving-Agentic-Robotics/SEAR はREADME・assets・MIT LICENSEのみで「code is on its way」と明記。実装未公開なのでcode\_url空欄、MIT表示を未公開実装のライセンス証拠にしない。後日repoに実装/重みが入ったかと適用ライセンスを再確認。

### Can a Frontier VLM Serve as a Robot Policy for Memory-Dependent Manipulation?

- ID: `AGENT-0163`
- Published: 2026-10-12 · Updated: 2026-10-16
- Authors: Jack B. Jedlicki; Amish Sethi; Heng Yang
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.17350) · [PDF](https://arxiv.org/pdf/2610.17350) · [Code](https://github.com/jackbjed/embodied-astra-robomme) · [Project](https://embodied-astra.github.io/)
- Tags: frozen-VLM, full-context, waypoint-control, RoboMME, memory-evaluation
- Model size: unknown
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

凍結したGPT-6-Astraに観測画像と過去の応答をエピソード全体で保持させ、手先ウェイポイントとグリッパ指令を直接生成する。RoboMMEの時間・空間・物体・手続き記憶を要する16課題で、専用学習なしの制御能力を検証する。

**主な貢献**

全800試行の単一実行で737成功（92.1%）という能力ベースラインと、全63失敗の監査を提示。人間参照値や既存方策とは実行インターフェースが異なり、記憶チャネルの寄与を分離していない。テスト分割を用いた設定調整があり、実機・実時間制御への一般化は未検証。

**確認記録**

- Checked: 2026-10-19 · Review: verified
- 2026-10-06〜19の選択増分調査。本文前にcanonical arXiv/version/DOI alias・正規化/近似題名を既存355件と照合し一致なし。arXiv履歴でv1=2026-10-12、v2=2026-10-16を確認。本文Setup・Protocol・Limitationsを確認: https://arxiv.org/html/2610.17350v2 。公式実装のharness/astra\_waypoint\_eval\_v3.pyと結果ログを確認。実装LICENSEはMIT: https://raw.githubusercontent.com/jackbjed/embodied-astra-robomme/main/LICENSE 。GPT-6-AstraはAPI利用で新規学習なし、公開チェックポイントは確認できず重みはunknown。APIの固定日付スナップショットはなく、シミュレータは推論中に停止する。 実行・数値再現なし。 確認時code commit 79dcc7f73f536948cb039103d3fc5e722d689207。

### What Should Embodied Agents Remember? Benchmarking and Evaluating Memory Modality for Embodied Agents

- ID: `AGENT-0154`
- Published: 2026-10-08
- Authors: Junxiang Wang; Yuchen Liu; Yi Wu; Guofei Chen; Nir Pechuk; Tao Chen; Zackory Erickson; Yuzhe Qin; Tianyu Li
- Venue: arXiv preprint
- Links: [Paper](https://arxiv.org/abs/2610.12561) · [Code](https://github.com/jimwang418/MeMoREval)
- Tags: MeMoREval, memory-modality, embodied-benchmark, scene-graph, visual-memory, inference-cost, open-loop-plan
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

ロボットAgentが過去の経験を何の形式で保持すべきかを、観察段階と後続要求段階を分離したMeMoREvalで比較する。4室内環境・53課題で文章、画像説明、カメラframe、scene graphとその組合せの記憶を検査し、成功と書込・読出時の推論費用を別々に測る。要求時には新たな観察を許さず、動作要求は一括planのopen-loop実行として記憶欠落の探索による補償を防ぐ。

**主な貢献**

同一の観察・Agent条件で保持modalityを変える評価protocolと、履歴蓄積・frame選別・writer視覚入力の拡張を提示。frame＋scene graphは試した3モデルすべてで最良の集約成績だが、frame単独の説明文に対する優位はモデル依存。実機は手作業で注釈したmapを用いる2つの実演であり、広範な実機benchmark結果ではない。

**確認記録**

- Checked: 2026-10-13 · Review: verified
- 書誌/v1 2026-10-08: https://arxiv.org/abs/2610.12561 。HTML§3–5.3とAppendix Aの一部を選読: https://arxiv.org/html/2610.12561v1 。主要モデルは5backend×3seed、補助2モデルは3backend×1seed。費用はモデル内の価格重み付token比較で保存容量や全system費用を含めない。simulationの空間情報は観察物体に制限したsimulator stateから生成。公式repo READMEはsimulation/skills/memory/Agent/grading実装をpeer review後に公開予定と明記、現在はtask JSONとrobot assets等のみ: https://github.com/jimwang418/MeMoREval/blob/main/README.md 。root Apache-2.0全文とNOTICEは確認したが、未公開benchmark実装のlicenseを確認した意味ではなくimplementation license/open\_sourceはunknown。専用weight配布未確認、scene datasetリンクをweight公開と扱わない。本文の公式projectは2回取得失敗のためURL欄を空欄にした。PDF未取得、数値再現なし。

### COOL: Curiosity-Driven Object Ownership Learning for Personalized Robotic Assistance

- ID: `AGENT-0137`
- Published: 2026-10-07
- Authors: Samira Huber; Ruben Hammele; Sören Pirk
- Venue: CoRL 2026
- Links: [Paper](https://arxiv.org/abs/2610.09358) · [Project](https://samirahuber.github.io/cool)
- Tags: COOL, ownership-inference, persistent-spatial-memory, curiosity-driven-exploration, personalization, real-robot
- Model size: unknown / 未確認
- Open-source: unknown
- Code / weights / license: unknown / unknown / unknown

**概要（日本語）**

人・物・場所・時刻と接触履歴を長期記憶へ結び、日常の観測から物の所有関係を推論する。利用者の依頼を解くlanguage agentと、古い観測を更新するため移動先を選ぶcuriosity agentを組み合わせ、所有者を条件にした物探しと移動を行う。

**主な貢献**

明示的な所有ラベルに依存せず、persistent identityと人–物相互作用の証拠を蓄積・検索し、能動的な記憶更新から個人化されたナビゲーションへ接続。

**確認記録**

- Checked: 2026-10-08 · Review: needs-review
- 初稿2026-10-07、v1; arXiv commentsがCoRL 2026採択と明記。本文§3、§4.3–4.4、§5を選択読解: https://arxiv.org/html/2610.09358v1 。単一officeで5navigationタスク各10run、成功条件は目標1m以内で停止し各90–100%。curiosityを15synthetic office logsと4.5時間実機runで評価。曖昧/借用/短い接触で所有推定は不確実; 長期人物観測の同意・最小化・保持期間が課題。本文はcode/prompts/data提供を公式projectへ案内するがweb取得に失敗し、実装URL・実装license・重みを独立確認できずunknown。Follow-up: 公式projectの公開repositoryへのリンクを確認し、実装とLICENSE、fine-tuned re-ID重みの配布を別々に調査する。PDF未取得。

### MarvisNav: Making Memory Visible on Route Choices for Zero-Shot Object Navigation

- ID: `AGENT-0128`
- Published: 2026-10-05
- Authors: Jincheng Wang; Chi Pui Chan; Wei Zeng; Shuyang Zhang; Jianhao Jiao; Dimitrios Kanoulas
- Venue: arXiv
- Links: [Paper](https://arxiv.org/abs/2610.06510) · [Project](https://wangjincheng1998.github.io/MarvisNav/)
- Tags: MarvisNav, topological-memory, visual-route-choices, zero-shot-object-navigation, VLM, Go2
- Model size: unknown
- Open-source: unknown
- Code / weights / license: unavailable / unknown / unknown

**概要（日本語）**

探索中のトポロジーグラフに端点・分岐の探索状態を保持し、候補経路とその状態を自我視点画像へ直接描画する。VLMが物体との関連性と探索進捗を同じ視覚候補上で判断し、低レベル航行へ渡すため、別段の履歴融合やrerankingを要しない。

**主な貢献**

HM3D v0.2の1,000 episodeで成功率81.2%、SPL 42.5%を報告。共有Gemini-2.5-Flash比較でもWMNav/OpenFrontierを上回り、VLM呼出数を削減した。MP3Dでは一律に首位ではなく、失敗の多数は標的誤検出である。

**確認記録**

- Checked: 2026-10-06 · Review: verified
- 2026-09-23〜2026-10-06の選択増分調査。本文取得前に既存165件とのrevisionなしarXiv/DOI・正規化/類似タイトル照合で一致なし。https://arxiv.org/abs/2610.06510 のv1は2026-10-05 15:28:25 UTC、改訂なし。 https://arxiv.org/html/2610.06510v1 §4–5、App.A/B/Fを確認。全3benchmarkは5,195 episode、主比較は既報値も含む。効率はruntimeではなく共有backboneで1,000 episodeのquery数。実機Go2は定性的な屋内外runで集計成功率なし。表現付きグラフとVLM route selectionをagent/memoryと分類し、グラフを学習WAMとは扱わない。公式 https://wangjincheng1998.github.io/MarvisNav/ を確認、現在Code Soon／公開予定の表示のみなのでcode\_status=unavailable、実装ライセンス・専用重みはunknown。PDF未取得。

### ReMEmbR: Building and Reasoning Over Long-Horizon Spatio-Temporal Memory for Robot Navigation

- ID: `AGENT-0168`
- Published: 2024-09-20
- Authors: Abrar Anwar; John Welsh; Joydeep Biswas; Soha Pouya; Yan Chang
- Venue: ICRA 2025
- Links: [Paper](https://arxiv.org/abs/2409.13682) · [PDF](https://arxiv.org/pdf/2409.13682) · [Code](https://github.com/NVIDIA-AI-IOT/remembr) · [Project](https://nvidia-ai-iot.github.io/remembr/)
- Tags: ReMEmbR, supporting-foundation, spatio-temporal-memory, retrieval-augmented, navigation, NaVQA
- Model size: VILA1.5-13B captioner; multiple LLM backends; deployment uses quantized VILA-3B
- Open-source: false
- Code / weights / license: available / unknown / non-open-source

**概要（日本語）**

移動ロボットの動画説明・位置・時刻を蓄積し、過去の出来事への質問や移動目標の生成に使う記憶システム。LLMが関連する経験を反復検索する構成で、長時間のロボット記憶を扱う基礎文献として補完する。

**主な貢献**

テキスト・空間・時間の検索をLLMの関数呼出しで組み合わせ、構造化された回答と目標座標を生成する。NaVQAの210問とNova Carterの定性的実演を示すが、caption誤認や反復情報の蓄積が限界。

**確認記録**

- Checked: 2026-10-21 · Review: verified
- agent/memoryの未収録基礎を選択追加。本文前にarXiv ID・正規化/近似題名を既存369件と照合し一致なし。初稿v1=2024-09-20、後続版なしをarXiv履歴で確認。https://arxiv.org/html/2409.13682v1 §IV–IXを選読。NaVQAは7動画由来、成功判定は空間15m/時間2分の閾値を含み、手法3seed対baseline1seed、テキスト回答はLLM判定。一般的な実機成功率や均等計算量比較とは扱わない。公式repoの実装を確認。https://github.com/NVIDIA-AI-IOT/remembr/blob/main/LICENSE.md §3.3は研究・評価の非商用限定（NVIDIA等の例外あり）のため、公開コードだがopen\_source=false。独自重みの配布未確認でunknown、外部VILA/LLMの提供条件を転用しない。実行・数値再現なし。 2026-10-08〜21の選択増分調査（基礎文献は分類補完の例外）。独立した実行・数値再現なし。 公式projectのICRA2025表記をvenueへ採用。

### TidyBot: Personalized Robot Assistance with Large Language Models

- ID: `AGENT-0111`
- Published: 2023-05-09 · Updated: 2023-10-11
- Authors: Jimmy Wu; Rika Antonova; Adam Kan; Marion Lepert; Andy Zeng; Shuran Song; Jeannette Bohg; Szymon Rusinkiewicz; Thomas Funkhouser
- Venue: Autonomous Robots 2023; IROS 2023
- Links: [Paper](https://arxiv.org/abs/2305.05658) · [PDF](https://arxiv.org/pdf/2305.05658) · [Code](https://github.com/jimmyyhwu/tidybot) · [Project](https://tidybot.cs.princeton.edu/)
- Tags: TidyBot, personalization, preference-summarization, household-cleanup, few-shot
- Model size: unknown / 未確認
- Open-source: true
- Code / weights / license: available / unknown / open-source

**概要（日本語）**

少数の片付け例からLLMが利用者の一般的な収納好みを要約し、未経験物体にも適用する。言語計画と知覚を組み合わせた移動マニピュレータで、個人ごとに異なる片付け先への適応を検証した。

**主な貢献**

個別の例を再利用可能な言語的好みへまとめ、以降の家庭内物体配置判断へ反映する。

**確認記録**

- Checked: 2026-10-01 · Review: verified
- 書誌・初稿日・最終改訂日・要旨をarXiv一次資料で確認。公式コードMIT。Memory分類は利用者の好みの要約・再利用に対するもの。 Code license: MIT; https://github.com/jimmyyhwu/tidybot/blob/main/LICENSE.
