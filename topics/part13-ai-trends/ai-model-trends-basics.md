---
title: "生成AIの最新モデル動向と乗り換えの判断基準"
part: 13
chapter: 第1章 技術トレンド
tags: [モデル動向, モデルの終了, 乗り換え, 料金, GPT-6, Claude, Gemini]
created: 2026-07-07
updated: 2027-01-01
---

# 生成AIの最新モデル動向と乗り換えの判断基準

## これは何か

生成AIのモデルは数週間ごとに新しくなり、そのたびに「過去最高」という発表が出る。追いかけ続けると、検証と作り直しの手間ばかりが増える。一方で、放っておくと、ある日**使っていたモデルが止まったり、請求額が変わったりする**。

このページでは、2026年の動きから読み取れる傾向と、「いつ乗り換えるか」を決める基準をまとめる。能力の到達点と順位表の読み方は[主要ベンチマークで見る到達点](ai-benchmark-performance-research.md)、今のモデルの一覧は[モデルの種類と選び方](../part02-llm-basics/model-types-and-selection-basics.md)で扱う。

## 仕組み・背景

2026年の動きは、次の4つに整理できる。

### 1. 小刻みな更新が増えた

大きな世代交代の間に、数字の小さい更新が短い間隔で入るようになった。

- **OpenAIの最上位**: GPT-6 Astra(9月3日)→ GPT-6.2 Astra(11月17日)→ GPT-6.3 Astra(12月11日)
- **AnthropicのOpus**: Opus 5(7月24日)→ 5.5 → 5.6(12月21日)
- **Googleの普及版**: Gemini 3.6 Flash(7月21日)→ 3.7 Flash(8月13日)→ 3.8 Flash(9月2日)→ Gemini 4 Hydrogen(11月12日)→ Gemini Helium(12月18日)

普及版は、約5か月で4回入れ替わった。「最新かどうか」を基準にすると、検証が終わる前に次が出る。

### 2. 同じ段の値段が下がった

| 段 | 前 | 2027年1月1日時点 |
|---|---|---|
| OpenAIの最上位 | GPT-6 Astra $10/$50 | GPT-6.3 Astra $8/$40 |
| Anthropicの最上位 | Fable 5.1 $10/$50 | Fable 5.2 $8/$40 |
| Anthropicの高度 | Opus 5 $5/$25 | Opus 5.6 $4/$20 |
| Anthropicの軽量 | Haiku 4.5 $1/$5 | Haiku 5.5 $0.10/$0.50 |

(100万トークンあたりの米ドル、入力/出力)

特に軽量の段は、Haikuで**10分の1**になった。「AIに全件を見させるのは高すぎる」と以前に見送った業務は、計算し直す価値がある。ただし、Haiku 5.5は入力が10万トークンを超えると単価が5倍になる。同じ文章でも、新しい世代では約3割多く数えられる。

### 3. 古いモデルが早く止まる

| モデル | 提供されていた期間の目安 |
|---|---|
| GPT-5(2025年8月7日版) | 約16か月(2026年12月11日に終了) |
| Claude Sonnet 4.5(2025年9月29日版) | 約14か月(2026年11月30日に終了) |
| Gemini 2.5 Pro | 約17か月(2026年12月1日に終了。別モデルへ振り替え) |
| Gemini 4 Argon | **約2か月**(2026年10月13日に公開、12月15日に終了。振り替え) |

正式版なら1年あまりが目安だが、数か月で消えるものもある。Anthropicは現行モデルの多くについて「少なくとも公開の約1年後までは終了しない」と日付を示している。**長く使う仕組みには、終了の目安が示されたモデルを選ぶ**とよい。

### 4. 止まらずに、中身と値段が変わることがある

見落としやすいのがこれである。Googleでは、終了したモデルへの依頼が別のモデルに振り替えられ、**振り替え先の単価で請求される**場合がある。2027年1月1日には、Gemini 3.8 Flashと3.6 Flashの単価が2倍(入力$0.75→$1.50、出力$3.75→$7.50)になった。終了した`gemini-2.5-pro`は3.8 Flashに振り替えられるので、古い設定のまま動いている仕組みも影響を受ける。

## 使いどころ・使い分け

### 乗り換えを検討するのは、次のどれかに当てはまるとき

| きっかけ | 対応 |
|---|---|
| 使っているモデルの終了日が発表された | **期限から逆算して必ず対応する**。3か月前に検証を始める |
| 単価の変更や振り替えの予告が出た | 月の費用を計算し直す |
| 今のモデルで困っていることがある(間違い、遅さ、費用) | その困りごとの実例20件で、新しいモデルを試す |
| 同じ段の新しいモデルが、安く出た | 時間のあるときに試す。急がない |
| 順位表で1位になった、話題になった | **それだけでは動かない** |

### 用途で、追いかける頻度を変える

| 使い方 | 見直しの頻度 |
|---|---|
| チャット画面で使う | 既定のモデルに任せる。困ったときだけ切り替える |
| GAS・Dify・n8nなどの自動化 | 3か月に1回、終了日と単価を確認する |
| 顧客が使うサービス | 毎月。終了の通知を受け取る担当者を決める |
| 開発のようにモデルの差が成果に直結する仕事 | 新しいモデルを少人数で試し、よければ広げる |

## 実務での使い方

### 公式の確認先

| 提供元 | 終了の予定 | 料金 |
|---|---|---|
| OpenAI | developers.openai.com/api/docs/deprecations | developers.openai.com/api/docs/pricing |
| Anthropic | platform.claude.com/docs/en/about-claude/model-deprecations | platform.claude.com/docs/en/about-claude/pricing |
| Google | aistudio.google.com/docs/deprecations | aistudio.google.com/docs/pricing |

クラウド経由で使っている場合は、**クラウド側の終了日**を見る。開発元と違うことがある([クラウド経由でLLM APIを使う方法](../part09-api-development/enterprise-cloud-llm-api-basics.md))。

### 2027年1〜4月に予定されている主な終了(2027年1月1日時点)

| 日付 | 対象 |
|---|---|
| 1月6日 | OpenAIの読み上げAPI(`tts-1`、`gpt-4o-mini-tts`など) |
| **1月14日** | OpenAIのGPT-4o、GPT-4o mini、GPT-4.1、GPT-4.1 mini |
| 1月22日 | Claude Opus 4.5 |
| 2月26日 | OpenAIの文字起こしAPI(`whisper-1`、`gpt-4o-transcribe`など) |
| 4月1日 | OpenAIのGPT-5.1、GPT-5.4 nanoなど |

### 使っているモデルの台帳(コピペ用)

モデルの名前を1か所に書いておくと、終了の発表が出たときに探さずに済む。

```
【AIモデル利用台帳】(更新日: ○年○月○日/担当: ○○)

| 業務 | 使っている場所 | モデル名(API ID) | 終了予定日 | 月の件数と費用 | 代わりの候補 | 課題集の場所 |
|---|---|---|---|---|---|---|
| 問い合わせ分類 | GAS「受信箱整理」 | ○○ | 未発表(○月○日確認) | ○件・○円 | ○○ | 共有ドライブ>○○ |

確認のタイミング: 3か月ごと(次回 ○月○日)
```

### 乗り換えの検証シート(コピペ用)

```
【モデル乗り換えの検証】
きっかけ: 終了/値上げ/困りごと(具体的に: ○○)
今のモデル → 候補: ○○ → ○○
課題集: 実例20件(うち、過去に間違えたもの5件)

| 見る点 | 今 | 候補 |
|---|---|---|
| 合格した件数/20 | | |
| 前は正しかったのに間違えた件数 | | |
| 出力の形が崩れた件数 | | |
| 1件あたりの費用(考えた分も含む) | | |
| 平均の待ち時間 | | |

判定: 乗り換える/見送る  理由:
切り替え日:   戻し方:
```

「前は正しかったのに間違えた件数」を必ず見る。全体の点数が上がっても、大事な業務で悪くなることがある。

## 注意点・よくある誤解

- **順位表の1位が、自社の1位とは限らない**: 順位は決まった問題での成績で、自社の文書や判断基準は含まれない
- **「安くなった」は総額で確かめる**: 考える量が増えると、単価が下がっても費用が増えることがある
- **発表された日に使えるとは限らない**: 段階的に広がったり、プランや地域で制限されたりする。発表されたまま提供されなかった例もある(Gemini 3.5 Proは中止になった)
- **数字の大小を会社間で比べない**: GPT-6.2とClaude 5.6のどちらが新しいかは、数字からは分からない
- **古いプロンプトがそのまま最適とは限らない**: 新しいモデルでは、細かい手順の指示が不要になったり、エラーになる設定があったりする([CoTプロンプティング](../part05-prompt-engineering/chain-of-thought-prompting.md))
- **資料には時点を書く**: 社内資料や記事でモデル名を出すときは「○年○月時点」を付け、可能なら「主力の段」「軽量の段」のように段で書く

## 最初の一歩

社内の自動化を1つ選び、使っているモデル名を上の「2027年1〜4月に予定されている主な終了」と見比べる。載っていれば、今週中に検証を始める。

## 関連トピック

- [モデルの種類と選び方](../part02-llm-basics/model-types-and-selection-basics.md)
- [生成AIは人間をどこまで超えたか(主要ベンチマーク)](ai-benchmark-performance-research.md)
- [生成AI業界の主要プレイヤーと動向](ai-industry-major-players-trends.md)
- [主要LLM APIの横断比較](../part09-api-development/llm-api-cross-tool-comparison.md)
- [推論モデル(Reasoning Model)とは何か](../part02-llm-basics/reasoning-model-basics.md)
- [生成AIのコスト管理・予算配分](../part12-business-practice/ai-cost-management-and-budgeting.md)

## 更新履歴

### 2027-01-01: 「いつ乗り換えるか」を軸に全面改訂し、2026年の傾向と終了予定を追加
- **内容**: 更新の間隔・同じ段の値下がり・提供期間の短さ・振り替えによる単価の変化の4点に整理。2027年1月1日のGemini 3.8 Flash・3.6 Flashの値上げと、1〜4月の終了予定、利用台帳と検証シートを追加。順位表の解説はベンチマークのページへ集約し、9月時点の旧モデルの一覧を削除
- **出典**: [Deprecations | OpenAI](https://developers.openai.com/api/docs/deprecations)、[Pricing | OpenAI](https://developers.openai.com/api/docs/pricing)、[GPT-6 Astra | Azure Blog](https://azure.microsoft.com/en-us/blog/gpt-6-astra-frontier-intelligence-for-work-now-available-in-microsoft-foundry/)、[Foundry Models sold by Azure(各版の日付)](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure)、[Model deprecations | Claude](https://platform.claude.com/docs/en/about-claude/model-deprecations)、[Pricing | Claude](https://platform.claude.com/docs/en/about-claude/pricing)、[Deprecations | Gemini API](https://aistudio.google.com/docs/deprecations)、[Pricing | Gemini API](https://aistudio.google.com/docs/pricing)

### 2026-09-19: GPT-6 AstraのPlus展開・Gemini 3.8 Flash・Zhipu AIのGLM-5.2追加を反映して最新化
- **内容**: GPT-6 Astraの一般提供が9月7日に$20のChatGPT Plusプランへ拡大したこと(入力27.2万トークン超の別料金表の存在も追記)、GoogleがGemini 3.7 Flashからわずか3週間後の9月2日に「Gemini 3.8 Flash」・セキュリティ版「3.8 Flash Cyber」を投入した一方でGemini 3.5 Proが9月上旬にも延期を重ねていること(直前のベンチマークで性能低下の兆候が見つかったとの報道)、Metaが「Muse Spark 1.3」(9月2日)とそれを基盤にした個人向けAIエージェント「Muse」(9月8日)を投入したこと、Claude Haiku 4.5($1/$5、20万トークン文脈window)を主要モデル一覧・価格表に追加したことを反映。あわせて、これまで本ページで扱っていなかった中国Zhipu AI(智譜/Z.ai)のオープンウェイトモデル「GLM-5.2」(6月13日提供開始、MITライセンス、744B総パラメータ/40B活性化のMoE)を新規に追加し、Claude Fable 5/Mythos 5の輸出規制停止の48時間後に登場した「規制の影響を受けにくい代替」としての位置付けを地政学リスクの節に追記。Artificial Analysis Intelligence Indexが9月中旬時点で集計元により首位モデルの表示が食い違う点も注意点に追加
- **出典**: [Anthropic: Introducing Claude Haiku 4.5](https://www.anthropic.com/news/claude-haiku-4-5)、[MindStudio: GPT-6 Astra Pricing and Access — Who Can Use It Now](https://www.mindstudio.ai/blog/gpt-6-astra-pricing-access)、[TechBriefly: OpenAI rolls out GPT-6 Astra to $20 ChatGPT Plus users](https://techbriefly.com/2026/09/07/gpt6-astra-20-usd-chatgpt-plus-users/)、[Notebookcheck: GPT-6 Astra is on ChatGPT Plus, but only in Work and Codex](https://www.notebookcheck.net/GPT-6-Astra-is-on-ChatGPT-Plus-but-only-in-Work-and-Codex.1391574.0.html)、[9to5Google: Gemini 3.8 Flash rolling out three weeks after last release](https://9to5google.com/2026/09/02/gemini-3-8-flash-launch/)、[Google Blog: Introducing Gemini 3.8 Flash and 3.8 Flash Cyber](https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/)、[KuCoin: Google Upgrades Gemini 3.8 Flash, Price Frozen Until 2026](https://www.kucoin.com/news/flash/google-upgrades-gemini-3-8-flash-price-frozen-until-2026)、[tech-insider.org: Gemini 3.5 Pro Still Missing at 67 Days, Rivals Gain](https://tech-insider.org/au/gemini-3-5-pro-67-days-delay-2026/)、[nokiapoweruser: Gemini 3.5 Pro Delayed — Deployment Issues Push Release to Next Week](https://nokiapoweruser.com/gemini-3-5-pro-delayed-again-deployment-issues/)、[VentureBeat: Goodbye, Llama? Meta launches new proprietary AI model Muse Spark](https://venturebeat.com/technology/goodbye-llama-meta-launches-new-proprietary-ai-model-muse-spark-first-since)、[TechCrunch: Meta debuts its Muse AI agent. Will consumers trust it?](https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/)、[Axios: Meta debuts Muse, its long-planned personal AI agent](https://www.axios.com/2026/09/08/meta-debuts-muse-personal-ai-agent)、[Pandaily: Zhipu AI Open-Sources GLM-5.2 With 1 Million Token Context](https://pandaily.com/zhipu-ai-glm-5-dot-2-open-source-mit-jun2026)、[NIST: CAISI Assessment of Z.ai's GLM-5.2](https://www.nist.gov/news-events/news/2026/07/caisi-assessment-zais-glm-52)、[morphllm.com: GLM-5.2 — 753B Open-Weight Coding Model, 1M Context, Benchmarks, Pricing](https://www.morphllm.com/glm-5-2)、[go-to-agency.com: GLM-5.2 pricing — $1.40 / $4.40 per million tokens](https://go-to-agency.com/en/blog/glm-5-2-open-weights-llm)、[orcarouter.ai: Grok 5 Release Date — No Date Yet, but the Picture Is Clear](https://www.orcarouter.ai/blog/grok-5-release-date)

### 2026-09-04: GPT-6 Astra・Claude Fable 5.1という2大世代交代モデルの投入を反映して最新化
- **内容**: OpenAIが世代番号を繰り上げた最上位モデル「GPT-6 Astra」を9月3日に発表(自社Preparedness Framework上で初の「Critical」水準サイバー能力と判定され、認可企業・Enterprise優先の段階公開、$10/$50・約105万トークン文脈window、ARC-AGI-3で99.9%〈標準採点では62.7%〉・FrontierMath Tier 4で97.6%等)、Anthropicが「Claude Fable 5.1」を9月1日に発表(公開済み全ベンチマークでOpus 5・旧Fable 5を上回り、キャッシュ読み込み単価を75%減の$0.25に)したことを反映し、主要ラボの系譜表・価格表を全面更新。あわせてGoogleのGemini 3.7 Flash(8月13日)、MetaのオープンウェイトMuse Glimmer(8月10日)、DeepSeekのV4-Flash-0731・V4-Flash-Vision-Exp(8月下旬)を追記。ARC-AGI-3の「99.9% vs 62.7%」がハーネス(採点条件)依存で変わる典型例であることをベンチマーク表・注意点に追加し、Artificial Analysis Intelligence Indexの9月時点の首位(Claude Fable 5.1)を反映。安全性審査による段階公開という新しい可用性リスクを、乗り換え判断チェックリストと注意点に追加
- **出典**: [OpenAI公式X投稿: GPT-6 Astra rollout](https://x.com/OpenAI/status/2095595757072191802)、[Bloomberg: OpenAI Rolls Out GPT-6 Astra Model With Added Cyber Guardrails](https://www.bloomberg.com/news/articles/2026-09-03/openai-rolls-out-gpt-6-astra-model-with-added-cyber-guardrails)、[Axios: OpenAI releases new model GPT-6 Astra, says it may represent AGI](https://www.axios.com/2026/09/03/openai-astra-gpt-6-agi-brockman)、[MarkTechPost: OpenAI Releases GPT-6 Astra — A 1.05M-Context Computer-Use Model Gated Behind a 'Critical' Cyber Threshold](https://www.marktechpost.com/2026/09/03/openai-releases-gpt-6-astra-a-1-05m-context-computer-use-model-gated-behind-a-critical-cyber-threshold/)、[ARC Prize: OpenAI's GPT-6 Astra on ARC-AGI-3](https://arcprize.org/blog/astra)、[officechai: GPT-6 Astra "Major Breakthrough" On ARC-AGI-3 With Score Of 62%](https://officechai.com/ai/gpt-6-astra-major-breakthrough-on-arc-agi-3-with-score-of-62/)、[Artificial Analysis: GPT-6 Astra model page](https://artificialanalysis.ai/models/gpt-6-astra)、[MarkTechPost: Anthropic Releases Claude Fable 5.1 and Claude Mythos 5.1](https://www.marktechpost.com/2026/09/01/anthropic-releases-claude-fable-5-1-and-claude-mythos-5-1-52-6-on-terminal-bench-science-and-75-cheaper-cache-reads/)、[MacRumors: Anthropic Launches Claude Fable 5.1 With Lower Costs and Fewer False Positives](https://www.macrumors.com/2026/09/01/anthropic-claude-fable-5-1/)、[DataCamp: Claude Fable 5.1 — Features, Benchmarks, and Pricing](https://www.datacamp.com/blog/claude-fable-5-1)、[BenchLM.ai: Artificial Analysis Intelligence Index Leaderboard (September 2026)](https://benchlm.ai/benchmarks/artificialanalysis)、[9to5Google: Gemini 3.7 Flash launches three weeks after last model](https://9to5google.com/2026/08/13/gemini-3-7-flash-launch/)、[Google Blog: Gemini 3.7 Flash — our most intelligent workhorse model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-3-7-flash/)、[The AI Rankings: Gemini 3.5 Pro Release Date — Three Delays and Still Unreleased](https://theairankings.com/google/gemini-3-5-pro/)、[Forbes: Meta Turns Muse Glimmer Into A Local AI Model That Undercuts The Cloud](https://www.forbes.com/sites/jonmarkman/2026/08/11/meta-unveils-muse-glimmer-a-30b-parameter-ai-model-that-runs-locally/)、[Meta AI Research: Introducing Muse Glimmer](https://research.meta.ai/blog/introducing-muse-glimmer-open-agentic-model)、[Yotta Labs: DeepSeek V4 — Release Date, Specs, and How to Access It](https://www.yottalabs.ai/post/deepseek-v4-release-date-specs-how-to-access-2026)

### 2026-08-14: Claude Opus 5・Grok 4.6・DeepSeek V4 Pro 0813等の投入とベンチマーク重心の変化を反映して最新化
- **内容**: Anthropicが噂されていた「Honeycomb」ではなく正式名称「Claude Opus 5」を7月24日に発表(Fable 5に迫る性能を半額程度で提供、Claude Max/Proの既定・最上位モデルに)、Claude Sonnet 5の$2/$10価格を8月10日に恒久化(予定していた値上げを撤回)、Grok 4.5の後継Grok 4.6の一般公開(8月12日)、Meta Muse Spark 1.2・Muse Codeの投入(8月5日、contributor料金プラン新設)、DeepSeek V4 Proの改訂版「0813」がプレビューを終えて正式版に(8月12〜13日)、Gemini 3.5 Proがさらに延期し続けている状況を反映して主要ラボの系譜表・価格表を更新。GDPval/GDPval-AA・Frontier-Benchという「実務代替性」を測る新しい主要ベンチマークを追加し、MMLU等の旧来指標が見出しから外れつつある潮流を明記。Artificial Analysis Intelligence Index(v4.0)の8月時点の順位(Claude Opus 5が首位)を反映し、Chatbot Arenaの「Leaderboard Illusion」問題を注意点に追加
- **出典**: [Anthropic: Introducing Claude Opus 5](https://www.anthropic.com/news/claude-opus-5)、[Axios: Anthropic releases new model, Opus 5](https://www.axios.com/2026/07/24/anthropic-releases-new-model-opus-5)、[CloudZero: Claude Opus 5 pricing](https://www.cloudzero.com/blog/claude-opus-5-pricing/)、[techjournal.org: Claude Sonnet 5 Pricing Now Permanent](https://techjournal.org/claude-sonnet-5-pricing-now-permanent)、[TechCrunch: Google releases three new Gemini models — but no 3.5 Pro](https://techcrunch.com/2026/07/21/google-releases-three-new-gemini-models-but-no-3-5-pro/)、[Google: Introducing Gemini 3.6 Flash, 3.5 Flash-Lite, and 3.5 Flash Cyber](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-6-flash-3-5-flash-lite-3-5-flash-cyber/)、[llm-stats.com: Grok 4.6 — xAI's Agent-Focused Frontier Model](https://llm-stats.com/blog/research/grok-4.6-launch)、[Meta AI Research: Introducing Muse Code and Muse Spark 1.2](https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2)、[eesel AI: Meta Muse Spark 1.2 — what changed, what it costs](https://www.eesel.ai/blog/meta-muse-spark-12)、[Unite.AI: DeepSeek Ships V4 Pro as Its Flagship Model Leaves Preview](https://www.unite.ai/deepseek-ships-v4-pro-as-its-flagship-model-leaves-preview/)、[South China Morning Post: DeepSeek's updated V4 Pro AI model struggles on benchmarks, shines in cybersecurity](https://www.scmp.com/tech/big-tech/article/3363895/deepseeks-updated-v4-pro-ai-model-struggles-benchmarks-shines-cybersecurity)、[Northflank: Kimi K3 — benchmarks, pricing, hardware requirements](https://northflank.com/blog/what-is-kimi-k3-self-hosting)、[BenchLM.ai: Artificial Analysis Intelligence Index Leaderboard (August 2026)](https://benchlm.ai/benchmarks/artificialanalysis)、[codersera: Claude Opus 5 Benchmarks Explained — Frontier-Bench, ARC-AGI-3 and SWE-bench](https://codersera.com/blog/claude-opus-5-benchmarks-explained-2026/)、[AiCE-Lab: The Complete Guide to LLM Benchmarks (2026)](https://www.aice-lab.org/posts/llm-benchmarks-complete-guide-2026/)

### 2026-07-23: 主要モデルの系譜・価格・ベンチマーク動向を全面的に最新化
- **内容**: GPT-5.6ファミリー(Luna/Terra/Sol)の一般提供開始、Claude Sonnet 5・Fable 5/Mythos 5(輸出規制の一時停止と解除)・未発表のOpus 5(Honeycomb)の状況、Gemini 3.5 Proの度重なる延期、Grok 4.5の一般公開、Kimi K3(2.8兆パラメータのオープンウェイトモデル)、DeepSeek V4正式提供とピーク時間帯課金を反映して主要ラボの系譜表を刷新。SWE-bench Proの約3割欠陥発覚によるOpenAIの推奨撤回、METR Time Horizon 1.1による指標改定、LMArena/Artificial Analysis Intelligence Indexの版・時期によるランキング変動を追記。政府の輸出規制がモデルの入手可能性に影響する新しいリスクとして「乗り換え判断チェックリスト」に追加し、主要モデルの料金表を新設
- **出典**: [OpenAI: GPT-5.6](https://openai.com/index/gpt-5-6/)、[CNBC: OpenAI to publicly release GPT-5.6](https://www.cnbc.com/2026/07/08/openai-expanding-gpt-5point6-ai-model-release-ending-government-limits.html)、[MarkTechPost: OpenAI Releases GPT-5.6](https://www.marktechpost.com/2026/07/09/openai-releases-gpt-5-6-a-three-tier-model-family-with-programmatic-tool-calling/)、[OpenAI: Separating signal from noise in coding evaluations](https://openai.com/index/separating-signal-from-noise-coding-evaluations/)、[Anthropic: Introducing Claude Sonnet 5](https://www.anthropic.com/news/claude-sonnet-5)、[TechCrunch: Anthropic launches Claude Sonnet 5](https://techcrunch.com/2026/06/30/anthropic-launches-claude-sonnet-5-as-a-cheaper-way-to-run-agents/)、[Claude Platform Docs: Introducing Claude Fable 5 and Claude Mythos 5](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5)、[Al Jazeera: US lifts restrictions on Anthropic's Fable and Mythos](https://www.aljazeera.com/economy/2026/7/1/us-lifts-restrictions-on-powerful-ai-models-fable-mythos-anthropic-says)、[CNN: White House asks OpenAI to limit its next model release](https://edition.cnn.com/2026/06/25/tech/openai-limit-release-white-house)、[explainx.ai: Claude Opus 5 Release Date Rumors](https://explainx.ai/blog/claude-opus-5-release-speculation-july-2026)、[HackerNoon: Google Delays Gemini 3.5 Pro to July 17](https://hackernoon.com/google-delays-gemini-35-pro-to-july-17-the-strategic-play-behind-the-scrapped-base-model)、[TechCrunch: SpaceXAI releases Grok 4.5](https://techcrunch.com/2026/07/08/spacexai-releases-grok-4-5-which-elon-describes-as-an-opus-class-model/)、[Tom's Hardware: Moonshot releases 2.8 trillion parameter Kimi K3](https://www.tomshardware.com/tech-industry/artificial-intelligence/moonshot-releases-2-8-trillion-parameter-kimi-k3)、[TechNode: DeepSeek to launch V4 in mid-July with new peak-time API pricing](https://technode.com/2026/06/30/deepseek-to-launch-v4-in-mid-july-with-new-peak-time-api-pricing/)、[CloudZero: DeepSeek pricing 2026](https://www.cloudzero.com/blog/deepseek-pricing/)、[VentureBeat: Meta launches new proprietary AI model Muse Spark](https://venturebeat.com/technology/goodbye-llama-meta-launches-new-proprietary-ai-model-muse-spark-first-since)、[METR: Time Horizon 1.1](https://metr.org/blog/2026-1-29-time-horizon-1-1/)、[LessWrong: METR Time Horizons — Now 10x/Year](https://www.lesswrong.com/posts/EYb2K9acKfyG2bome/metr-time-horizons-now-10x-year)

### 2026-07-07: 初版執筆
- **内容**: OpenAI・Anthropic・Google・xAI・Meta・DeepSeekの直近1年のモデル系譜と更新頻度の整理表、主要ベンチマーク(MMLU/MMLU-Pro、GPQA Diamond、SWE-bench Verified/Pro、ARC-AGI-2/3、METRタイムホライゾン、HLE、Chatbot Arena)の「何を測るか・過信すると危険な理由」表、新モデル登場時の乗り換え判断チェックリスト(4項目)、回帰テストの実務手順、主要ツールでのモデル確認場所を整理
- **出典**: [OpenAI: Why we no longer evaluate SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)、[blockchain.news: OpenAI Abandons SWE-bench Verified After Finding 59% of Failed Tests Were Flawed](https://blockchain.news/news/openai-abandons-swe-bench-verified-contamination-flawed-tests)、[TechCrunch: OpenAI's GPT-5 is here](https://techcrunch.com/2025/08/07/openais-gpt-5-is-here/)、[TechCrunch: Google launches Gemini 3 with new coding app and record benchmark scores](https://techcrunch.com/2025/11/18/google-launches-gemini-3-with-new-coding-app-and-record-benchmark-scores/)、[Google Cloud Blog: Gemini 3 is available for enterprise](https://cloud.google.com/blog/products/ai-machine-learning/gemini-3-is-available-for-enterprise)、[Anthropic: Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5)、[Anthropic: Redeploying Claude Fable 5](https://www.anthropic.com/news/redeploying-fable-5)、[MacRumors: Anthropic's Claude Fable 5 Available Again After U.S. Lifts Export Controls](https://www.macrumors.com/2026/07/01/anthropic-fable-5-relaunch/)、[felloai: Best AI Models in July 2026](https://felloai.com/best-ai-models/)、[wavespeed.ai: June 2026 AI Launch Wave](https://wavespeed.ai/blog/posts/june-2026-ai-launch-wave/)、[labs.adaline.ai: ARC-AGI In 2026 — Why Frontier Models Still Don't Generalize](https://labs.adaline.ai/p/what-is-the-arc-agi-benchmark-and)、[LessWrong: METR Time Horizons — Now 10x/Year](https://www.lesswrong.com/posts/EYb2K9acKfyG2bome/metr-time-horizons-now-10x-year)、[METR: Time Horizon 1.1](https://metr.org/blog/2026-1-29-time-horizon-1-1/)、[FourWeekMBA: Lmsys Chatbot Arena Hits $100M](https://fourweekmba.com/ai-arena-ai-leaderboard-100m-business-model/)、[Artificial Analysis: Intelligence Benchmarking Methodology](https://artificialanalysis.ai/methodology/intelligence-benchmarking)
