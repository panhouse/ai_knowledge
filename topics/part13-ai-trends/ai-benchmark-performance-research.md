---
title: "生成AIは人間をどこまで超えたか:主要ベンチマークで見る到達点と限界(2026年時点)"
part: 13
chapter: 第1章 技術トレンド
tags: [ベンチマーク, MMLU, ARC-AGI, FrontierMath, HLE, IMO, SWE-bench, METR, 飽和, モデル動向]
created: 2026-07-11
updated: 2026-12-04
---

# 生成AIは人間をどこまで超えたか:主要ベンチマークで見る到達点と限界(2026年時点)

## これは何か

「生成AIが人間の専門家を超えた」という見出しは2024年以降ほぼ毎月のように登場するが、
分野によって「圧倒的に超えている」「わずかに超えた」「まだ大きく劣る」がまったく違う。
記事や社内説明でこの手の見出しを引用する際、根拠となるベンチマーク(能力を測る共通テスト)の
性質を知らずに数字だけを転記すると、誇張や誤りをそのまま広めることになりかねない。
本ページは、知識・数学・コーディング・資格試験・科学的発見・自律エージェント能力といった
主要な指標で生成AIがどこまで到達し、どこでまだ人間に及ばないのかを整理し、
これらの数字を記事や社内資料で引用する際に確認すべき注意点をまとめる。

**本ページは2026年12月時点のスナップショットであり、スコアは数か月単位で更新される。**
[生成AIの最新モデル動向](ai-model-trends-basics.md)が「新モデルに乗り換えるべきか」という
実務判断のためのページであるのに対し、本ページは「AIの能力向上そのものをどう理解し、
どう引用するか」に焦点を当てる。

## 仕組み・背景

### 「人間を超えた」を測る6つの物差し

| カテゴリ | 代表的な指標 | 何を測るか |
|---|---|---|
| 学術ベンチマーク | MMLU-Pro、GPQA Diamond、ARC-AGI、FrontierMath、HLE | 知識・専門知識・抽象推論・研究レベル数学 |
| 競技・大会 | IMO(国際数学オリンピック)、Codeforces、ICPC | 数学・競技プログラミングの人間トップ層との比較 |
| 資格・専門家試験 | 司法試験、LSAT、USMLE(医師国家試験) | 実在の資格試験での合格ライン・偏差値相当 |
| 科学的発見 | AlphaFold、AlphaEvolve、GNoME | 実際の未解決問題を解いた・新発見をしたか |
| コーディング実務 | SWE-bench Verified/Pro、Terminal-Bench 2.1 | 実際のGitHub issueやターミナル操作をどれだけ自力で片付けられるか |
| 自律エージェント性能 | METR Time Horizon | 人間の助けなしにどれだけ長い作業をやり切れるか(タイムホライゾン) |

2026年に入って新たに実務上の定番になったのが「コーディング実務」の**Terminal-Bench**と
「自律エージェント性能」の**METR Time Horizon**。前者はSWE-bench同様のコード修正ではなく、
ターミナル操作を伴う一連のエンジニア作業(ビルド・調査・デバッグ等)を評価し、
後者は「50%の成功率で自律的にやり切れる作業時間の長さ」を継続測定する指標で、
単発の正答率では見えない「どれだけ長く任せて放置できるか」を示す。

### 到達点(2026年12月時点)

| ベンチマーク | 人間基準 | AIの到達点 | 到達した時期 |
|---|---|---|---|
| MMLU(57科目の知識) | 専門家89.8% | Gemini Ultraが90.04%で初めて超えた(2023/12)。以後は上位モデルが軒並み88〜90%台に達し完全に飽和 | 2023年 |
| GPQA Diamond(博士レベル科学) | PhD専門家65〜70% | OpenAI o1が77.3%で初超え(2024/09)。Artificial Analysisの独立測定ではGPT-6 Astra(Xhigh)の96.3%が最高、Gemini 3.8 Flash(High)が95.3%(2026年12月確認)。上位は95〜96%台で横並びの実質飽和で、Artificial Analysisの総合指標(Intelligence Index v5.0.2)の構成評価からも外れている | 2024〜2026年 |
| FrontierMath(研究者レベル数学) | ―(公開当初は最先端AIでも2%未満) | Epoch AIが2026年6月に「v2(Tier4)」へ全面切り替え(旧版は監査で問題の42%に誤りが判明したため)。2026年9月、GPT-6 AstraがTier 4で98%を記録し、唯一残っていた未解決問題も解いたため、Epoch AIはTier 4を「飽和」と判断した。後継のより難しい「FrontierMath Erdős」(未解決のエルデシュ問題集)では、GPT-6 Astraが68問中2問を解いたのが初の正解 | 2024年の2%未満から約2年で飽和(2026年9月) |
| ARC-AGI-2(未知パターンへの抽象推論) | 人間平均66% | ARC Prizeのリーダーボードで、GPT-6.2 Astraが95.8%、GPT-6 Astraが95.0%、Gemini 4 CarbonとGPT-6.1 Solが94.2%(2026年11月時点)。人間平均は上回ったが、これは「上位人間層」ではなく「平均的な受験者」基準である点に注意 | 人間平均を超過(2026年) |
| ARC-AGI-3(対話型・より難化) | 人間ほぼ100% | ARC Prizeの標準ハーネス(評価用の外回りの仕組み。モデルが自分で残したメモだけを持ち越せる)ではClaude Fable 5.2の81.2%が最高で、GPT-6.2 Astra 70.3%、Gemini 4 Carbon 65.1%が続く。各社の推論状態を保持できる「プロバイダ・アダプタ」ではGPT-6.2 Astraが100.0%、Gemini 4 Carbonが99.1%(2026年11月時点)。2026年3月のOpus 4.6は0.5%程度、7月のOpus 5は30.2%だった | 約8か月で急伸。条件しだいで人間並み(2026年11月) |
| Humanity's Last Exam(超高難度・全分野) | 専門家目安90%程度 | Artificial Analysisの独立測定でClaude Fable 5.2(Max)が74.3%で最高(2026年12月確認)。2026年7月の最高値は別の集計サイトで53.3%だった(集計元が異なるため厳密な比較ではない) | 未到達だが急接近 |
| SWE-bench(実務コーディング) | ― | Verifiedは2026年もOpenAIが評価対象から除外したまま(汚染により無効化)。汚染耐性が高いとされたSWE-bench Proでは、ベンダー発表値でClaude Mythos 5が80.3%・Claude Fable 5が80%(2026年7月時点)だが、Scale AIが運営する標準化された公開セットではMuse Spark 1.1が61.5%、GPT-5.4(xHigh)が59.1%(2026年12月確認)と大きく異なる。さらにEpoch AIは2026年9月、監査で多くのタスクに欠陥があるとしてSWE-bench Proを「Flawed(欠陥あり)」と評価した | VerifiedもProも数字は参考程度に |
| Terminal-Bench 2.1(ターミナル操作を伴う実務コーディング) | ― | 運営元Snorkel AIの公式リーダーボードでは、GPT-6 Astra(Codex CLI)が87.4%で首位、Claude Fable 5(Claude Code)が83.8%で続く(2026年12月確認)。スコアは「モデル×エージェント」の組み合わせで決まる。ICLR 2026掲載の研究発端で、エージェント評価の参照先として定着した一方、Artificial Analysisはより新しい版(Terminal-Bench 4.1)を採用している | 2026年に定番指標化 |
| IMO(国際数学オリンピック) | 金メダル35/42点、満点42点(2026年は666人中満点7人のみ) | 2025年はGoogle DeepMindのGemini Deep ThinkがIMO公式に金メダル相当と認定。2026年大会(7月10〜21日、上海)では、HuaweiのAIモデル「Celia」とXiaohongshu(小紅書)の「dots-note 3.0」がIMO運営自身の採点で満点42/42を取得。これはAIが公式採点で満点を取った初の事例 | 2025年に金メダル相当、2026年に満点達成 |
| METR Time Horizon(自律作業時間) | ― | 2019〜2025年平均で7か月ごとに倍増していたが、2024〜2025年は4か月ごとの倍増に加速。2026年11月、METRはより難しいタスク群「TH2」を追加して再測定し、「50%成功率で完遂できる作業時間」はGPT-6 Astraが約40時間、Claude Opus 5.5が約39時間とした。ただし95%信頼区間はそれぞれ13〜2,645時間、12〜1,253時間と非常に広く、METR自身もTH2の人間側の作業時間見積もりは「かなり推測的」としている。倍増ペースは約3.6か月(2026年1月のTH1.1ではClaude Opus 4.6が約12時間だった) | 加速中、ただし測定が追いつかなくなりつつある |

この表からわかる通り、「知識を問う」「決まったパターンを当てはめる」領域(MMLU、GPQA、数学オリンピック)では
すでに人間の専門家を超えているか、僅差まで迫っている一方、「見たことのないパターンに対話的に適応する」
領域(ARC-AGI-2/3)でも2026年後半に差が急速に縮まった。ARC-AGI-2は2026年に人間平均を上回り、
より難化したARC-AGI-3も、2026年11月には標準ハーネスで81.2%、各社向けのハーネスでは100%に達した。
ただしARC-AGI-3のスコアは評価ハーネスや推論設定で数十ポイント動くため、単純に「人間超え」とは言いにくい。
ARC Prizeの創設者François Cholletは
「高スコアモデルでも、人間には非常に簡単なタスクで失敗し続ける」と指摘しており、
単一の「AI IQ」のような総合順位では捉えきれない凹凸がある。

## 使いどころ・使い分け

### この種の数字を引用してよい場面・避けるべき場面

| 場面 | 判断 | 理由 |
|---|---|---|
| 記事で「AIの進歩の速さ」を示す事例として引用 | ◯ | 「2024年に2%未満だった指標が2年で90%近くまで伸びた」という**変化の速度**は再現性のある事実 |
| 「このベンチマークで1位だから業務にも最適」と結論づける | ✕ | ベンチマークは特定タスクの成績であり、自社データでの検証なしに実務適性は判断できない([生成AIの最新モデル動向](ai-model-trends-basics.md)の乗り換え判断チェックリスト参照) |
| 「AIはもう医師・弁護士に取って代わる」の根拠として単独引用 | ✕ | 資格試験のスコアは知識問題の再現力であり、臨床判断・対人交渉・責任所在などの実務要素を測っていない |
| ベンダー自身の発表スコアをそのまま「客観的な世界記録」として記載 | △ | 自己申告スコアは独立評価機関(Artificial Analysis、Epoch AI、ARC Prizeなど)の値と乖離することがあるため、可能な限り併記する |
| 「同じベンチマーク名」だからと異なる情報源のスコアを単純比較する | ✕ | SWE-bench Proのように、評価環境(エージェントの足回り=スキャフォールディング)次第で同一モデルでも10〜20ポイント動く指標がある。情報源(ベンダー発表か、標準化された第三者測定か)を必ず揃える |

### 「人間超え」の粒度を区別する

- **飽和した指標**(MMLU、GPQA Diamond、ARC-AGI-1/2、FrontierMath Tier 4等): 上位モデル同士の差が誤差レベルまで縮まっており、「1位」を強調する意味が薄い
- **急伸中の指標**(ARC-AGI-3、HLE、METR Time Horizon): 数か月単位でスコアが大きく動き、評価条件(ハーネス・推論設定)への依存も大きいため、記事化する際は測定時期と条件を必ず明記する
- **依然として大きな差が残る指標**(FrontierMath Erdősのような未解決問題集): 2026年9月時点で68問中2問。「AIは万能」という論調へのカウンターとして使える
- **採点主体が公式か自己申告かを区別する**: 2026年のIMOでは、Huawei・Xiaohongshuの満点はIMO運営自身が公式採点した一方、同時期に「別の投資家が独自に実施しClaude系エージェントに採点させた」非公式テストでも複数モデルが満点相当と報告された。同じ「IMOで満点」でも採点の権威づけが全く違うため、記事化する際は必ず区別する

## 実務での使い方

### 記事・資料への引用テンプレート

コピペしてベンチマーク数字を記事や資料に落とし込む際は、以下の4点を必ずセットで書く。

```
[ベンチマーク名]で[モデル名]が[スコア]を記録(測定:[年月]、出典:[評価機関名])
※人間基準:[基準値]/[出典]
※自己申告か独立評価かの別:[ベンダー発表 / 第三者評価(Artificial Analysis等) / 公式採点(IMO運営等)]
※評価条件:[ハーネス・エージェント名/推論設定(effort)/指標の版番号]
```

### 最新スコアの一次情報源(定点観測先)

| 情報源 | 特徴 |
|---|---|
| [Artificial Analysis](https://artificialanalysis.ai/) | 複数モデルのベンチマークを独立測定し横並びで公開。合成指標「Intelligence Index」(v5.0.2、2026年11月24日に手法更新)を提供。2026年12月時点の首位はClaude Fable 5.2、次いでGPT-6.2 Astra・Gemini 4 Neon。構成する評価は定期的に入れ替わるため、版番号を併記して引用する |
| [Epoch AI](https://epoch.ai/) | FrontierMathなど研究レベルベンチマークの独立運営元。汚染対策(非公開問題)に積極的。2026年6月にv2へ刷新し、9月にはTier 4を飽和と判断。後継の難問セットとしてFrontierMath Erdősを運営 |
| [ARC Prize](https://arcprize.org/) | ARC-AGIシリーズの公式運営。人間ベースラインとの比較や「まだ解けないタスク」の分析を公開 |
| [METR](https://metr.org/) | AIエージェントが自律的にやり切れる作業時間の長さ(タイムホライゾン)を測定。2026年1月にTH1.1へ改訂し、11月に難度の高いTH2を追加 |
| [IMO公式サイト](https://www.imo-official.org/) | 国際数学オリンピックの公式結果・採点情報。AIの成績が「公式採点」か「ベンダー・第三者の自己申告」かを確認する一次情報源 |

### 数字を記事化する際のチェック手順

1. スコアの発表元が**ベンダー自身か第三者評価機関・公式運営か**を確認する
2. **測定時期**を明記する(数か月で数値が大きく動くため)
3. 「人間基準」がどう定義されているか(平均受験者か、専門家平均か、トップ層か)を確認する
4. データ汚染(ベンチマークの正解が学習データに混入)の指摘がないか、該当ベンチマークの運営元発表を確認する
5. 同じベンチマーク名でも評価環境(スキャフォールディング・ハーネス)の違いで数値が動くケースがないか確認する(SWE-bench Pro、ARC-AGI-3が典型例)
6. その指標が**運営元から「飽和」「欠陥あり」と判断されていないか**を確認する(FrontierMath Tier 4、SWE-bench Proなど)

## 注意点・よくある誤解

- **自己申告スコアの偏り**: SWE-bench Verifiedの例のように、ベンダー自身が公表するスコアは独立評価より高く出る傾向がある。2026年、OpenAIはSWE-bench Verifiedの失敗ケースの約6割がテスト自体の欠陥であり、かつ主要フロンティアモデルに学習データ汚染があったことを認め、以後は汚染に強いSWE-bench Proへの移行を推奨した。SWE-bench Proでも、ベンダー発表値(70〜80%台)とScale AIの標準化された公開セットでの測定値(50〜60%台)には大きな開きがある
- **「同じベンチマークで満点」でも採点の権威づけは別物**: 2026年のIMOでHuawei・Xiaohongshuが獲得した満点42/42はIMO運営自身が公式採点したものだが、同時期に複数のモデルが「満点相当」と報告された別の非公式テストは、投資家が独自に用意しClaude系エージェントに採点させたものだった。「AIがIMOで満点」という見出しだけを見て、採点主体を確認しないまま引用しないこと
- **「専門家超え」の再評価**: GPT-4の司法試験スコアは当初「上位90パーセンタイル」と発表されたが、MIT研究者らの再評価により、実際は7月受験者全体で約68位、弁護士との比較では約48位相当と大幅に下方修正された。ベンダーの一次発表を鵜呑みにせず、独立検証の有無を確認する
- **科学的発見の成果にも訂正例がある**: DeepMindのGNoME(新結晶構造探索AI)が発見したとされた安定材料の一部は、2025年後半に「既知構造との重複」を理由とした撤回要求が学術誌に提出されている。「AIが新発見をした」という成果発表も、事後の検証で見直されることがある
- **飽和したベンチマークでの僅差比較は無意味に近い**: MMLUやGPQA Diamondのように上位モデルが軒並み90%台に達した指標では、1〜2ポイントの差を「業界トップ」の根拠にするのは誤解を招く
- **ARC-AGIの急伸と急落は今も続く**: OpenAI o3はARC-AGI-1で87.5%(人間基準を超過)に達したが、より難化したARC-AGI-2では当初3%未満まで急落した(2026年は上位モデルが人間平均を超えるまで急伸)。さらに難化したARC-AGI-3も公開(2026年3月)時点では最先端モデルで1%未満だったが、同年11月には条件付きで100%に達した。シリーズが更新されるたびに一旦リセットされ、1年足らずで再び追いつくサイクルが短くなっている。「1つのベンチマークで人間を超えた」ことは、次の版・他のベンチマークでも同様に人間を超えたことを意味しない
- **飽和の連鎖と指標の入れ替え**: 2026年後半だけで、GPQA Diamond・ARC-AGI-1/2・FrontierMath Tier 4が実質的に飽和し、評価機関はIntelligence Index v5.0.2、FrontierMath Erdős、METR TH2のように指標そのものを入れ替えている。古い記事の数字と新しい数字を並べる際は、指標名に版番号も添える
- **点の値を断定しない**: METRの最新値は信頼区間が数十倍の幅を持ち、METR自身も能力の伸びに測定が追いつかなくなっていると述べている。「AIは40時間の作業をこなせる」のように点の値だけで書かない
- **「◯◯ベンチで1位」の情報源アグリゲーターは玉石混淆**: BenchLM.aiやllm-stats.comのような非公式の集計サイトは速報性は高いが、算出方法の記載が薄いことがある。数字を確定情報として引用する際は、可能な限り運営元(Artificial Analysis、Epoch AI、ARC Prize、METR、IMO公式)の一次情報に当たる

## 最初の一歩

記事や資料で「AIが人間を超えた」という数字を引用する前に、まず発表元が
ベンダー自身か独立評価機関・公式運営(Artificial Analysis、Epoch AI、ARC Prize、IMO公式など)かを1つ確認する習慣をつける。

## 関連トピック

- [生成AIの最新モデル動向(2026年:主要モデルの進化とベンチマークの見方)](ai-model-trends-basics.md)
- [AIエージェントとは何か](../part11-ai-agents/ai-agent-basics.md)
- [生成AI業界の主要プレイヤーと動向(資金調達・提携・戦略)](ai-industry-major-players-trends.md)
- [AIプロジェクトの進め方と評価指標の基礎](../part01-ai-basics/ai-project-and-evaluation-basics.md)

## 更新履歴

### 2026-12-04: 主要ベンチマークのスコアを2026年12月時点に最新化
- **内容**: GPT-6/6.2 Astra・Claude Fable 5.2/Opus 5.5・Gemini 4 Carbon世代のスコアに更新。FrontierMath Tier 4の飽和判断とFrontierMath Erdős、ARC-AGI-2/3の最新値(ARC-AGI-3はハーネス別)、HLE・GPQA DiamondのArtificial Analysis独立測定値、SWE-bench ProのScale公開セット値とEpoch AIの「Flawed」評価、Terminal-Bench 2.1の公式リーダーボード値、METRのTH2追加後のタイムホライゾン(信頼区間付き)を反映。使い分けの区分、引用テンプレート(評価条件欄)、チェック手順、注意点(飽和の連鎖・点の値を断定しない)を改訂
- **出典**: [ARC Prize: Leaderboard](https://arcprize.org/leaderboard)、[ARC Prize: GPT-6.2 Astra結果](https://arcprize.org/results/openai-gpt-6-2-astra)、[ARC Prize: Claude Fable 5.2結果](https://arcprize.org/results/anthropic-claude-fable-5-2)、[Epoch AI: The Epoch Brief – September 12, 2026](https://epochai.substack.com/p/the-epoch-brief-september-12-2026)、[Epoch AI: SWE-Bench Pro Benchmark Review](https://epoch.ai/benchmarks/swe-bench-pro/review)、[METR: Q4 2026 capability update(2026年11月20日)](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)、[Artificial Analysis: Models Leaderboard](https://artificialanalysis.ai/leaderboards/models)、[Artificial Analysis: Humanity's Last Exam](https://artificialanalysis.ai/evaluations/humanitys-last-exam)、[Artificial Analysis: GPQA Diamond](https://artificialanalysis.ai/evaluations/gpqa-diamond)、[Scale Labs: SWE-Bench Pro (Public) Leaderboard](https://labs.scale.com/leaderboard/swe_bench_pro_public)、[Snorkel AI: Terminal-Bench 2.1 Leaderboard](https://snorkel.ai/leaderboard/terminal-bench-2-1/)

### 2026-08-03: 主要ベンチマークのスコアを2026年8月時点に最新化
- **内容**: Claude Opus 5・Claude Fable 5/Mythos 5・GPT-5.6(Sol/Terra/Luna)・Gemini 3.1 Pro Previewなど新世代モデルのスコアに全面更新。GPQA Diamondが実質飽和(上位モデルが93〜95%で団子状態)したこと、FrontierMathがv2(Tier4)へ刷新されたこと、ARC-AGI-2が人間平均を超えた一方でARC-AGI-3は依然30%程度にとどまること、SWE-bench Proでベンダー発表値と標準化測定値に大きな開きがあることを反映。2026年7月のIMO本大会でHuawei・Xiaohongshuのモデルが公式採点で満点42/42を達成した事例(非公式な満点報告との違いを含む)を追加。新たに定番化したTerminal-Bench 2.1・METR Time Horizon・Artificial Analysis Intelligence Indexを指標一覧に追加
- **出典**: [BenchLM.ai: ARC-AGI-2 Leaderboard (July 2026)](https://benchlm.ai/benchmarks/arcAgi2)、[BenchLM.ai: ARC-AGI-3 Leaderboard (July 2026)](https://benchlm.ai/benchmarks/arcagi3)、[ARC Prize: ARC-AGI-3 Human Leaderboard](https://arcprize.org/arc-agi/3/leaderboard)、[Artificial Analysis: GPQA Diamond Benchmark Leaderboard](https://artificialanalysis.ai/evaluations/gpqa-diamond)、[Epoch AI: FrontierMath Tier 4 (v2)](https://epoch.ai/benchmarks/frontiermath-tier-4-v2)、[BenchLM.ai: Humanity's Last Exam Leaderboard](https://pricepertoken.com/leaderboards/benchmark/hle)、[OpenAI: Why we no longer evaluate SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)、[morphllm.com: SWE-bench Pro Leaderboard (2026)](https://www.morphllm.com/swe-bench-pro)、[digitalapplied.com: SWE-bench in 2026: Benchmarks vs Scaffolding Reality](https://www.digitalapplied.com/blog/swe-bench-verified-june-2026-benchmark-vs-scaffolding-analysis)、[Snorkel AI: Terminal-Bench 2.1](https://snorkel.ai/leaderboard/terminal-bench-2-1/)、[METR: Time Horizon 1.1](https://metr.org/blog/2026-1-29-time-horizon-1-1/)、[techxplore.com: AI catches up with humans to score 100% at top math contest](https://techxplore.com/news/2026-07-ai-humans-score-math-contest.html)、[digitalapplied.com: Four AIs Scored a Perfect 42/42 on IMO 2026. So What?](https://www.digitalapplied.com/blog/imo-2026-perfect-scores-ai-benchmark-saturation)、[Malay Mail: Huawei, Xiaohongshu AI storm Olympiad, join maths elite with perfect 100pc score](https://www.malaymail.com/amp/news/tech-gadgets/2026/07/23/huawei-xiaohongshu-ai-storm-olympiad-join-maths-elite-with-perfect-100pc-score/228720)、[IMO official: IMO 2026 Concludes in Shanghai](https://www.imo-official.org/news/imo-2026-concludes-in-shanghai/)、[TechCrunch: OpenAI launches its new family of models with GPT-5.6](https://techcrunch.com/2026/07/09/openai-launches-its-new-family-of-models-with-gpt-5-6/)、[Axios: Anthropic releases new model, Opus 5](https://www.axios.com/2026/07/24/anthropic-releases-new-model-opus-5)、[BenchLM.ai: Artificial Analysis Intelligence Index Leaderboard (August 2026)](https://benchlm.ai/benchmarks/artificialanalysis)

### 2026-07-11: 初版執筆(教材ページとして再構成)
- **内容**: 社内に残っていた未整形のベンチマーク調査メモ(2026-07-06時点の3本のDeep Researchレポートのマージ)を、教材ページの型(これは何か/使いどころ/実務での使い方/注意点)に沿って再構成。HLE・ARC-AGI-2/3・FrontierMath・SWE-bench・IMOの最新スコアを2026年7月時点で再検証し、独立評価機関の情報源一覧と、記事化する際の引用チェック手順を追加
- **出典**: [pricepertoken.com: Humanity's Last Exam Leaderboard 2026](https://pricepertoken.com/leaderboards/benchmark/hle)、[BenchLM.ai: ARC-AGI-2 Benchmark 2026](https://benchlm.ai/benchmarks/arcAgi2)、[ARC Prize: ARC-AGI-3 Human Leaderboard](https://arcprize.org/arc-agi/3/leaderboard)、[Epoch AI: FrontierMath Tier 4 (v2)](https://epoch.ai/benchmarks/frontiermath-tier-4-v2)、[the-decoder.com: Claude Fable 5 outpaces GPT-5.5 by 13 points on FrontierMath's toughest problems](https://the-decoder.com/claude-fable-5-outpaces-gpt-5-5-by-13-points-on-frontiermaths-toughest-problems/)、[OpenAI: Why we no longer evaluate SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)、[blockchain.news: OpenAI Abandons SWE-bench Verified After Finding 59% of Failed Tests Were Flawed](https://blockchain.news/news/openai-abandons-swe-bench-verified-contamination-flawed-tests)、[Google DeepMind: Advanced version of Gemini with Deep Think officially achieves gold-medal standard at the IMO](https://deepmind.google/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad/)、[Polymarket: AI wins IMO gold medal in 2026?](https://polymarket.com/event/ai-wins-imo-gold-medal-in-2026)、[Scientific American: Mathematicians Question AI Performance at International Math Olympiad](https://www.scientificamerican.com/article/mathematicians-question-ai-performance-at-international-math-olympiad/)
