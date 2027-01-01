---
title: "モデルの種類と選び方(マルチモーダル・パラメータ数・SLM・VLM)"
part: 2
chapter: 第2章 モデルの種類と選び方
tags: [マルチモーダル, SLM, VLM, パラメータ数, モデル選び, モデル世代]
created: 2026-07-06
updated: 2027-01-01
---

# モデルの種類と選び方(マルチモーダル・パラメータ数・SLM・VLM)

## これは何か

ChatGPT・Gemini・Claudeのモデル選択画面には、Astra、Sol、Neon、Opusのような名前が並ぶ。違いが分からず既定のまま使い、簡単な作業に高いモデルを使い続けたり、音声を扱えないモデルに音声を渡したりする失敗は多い。

モデルの違いは「賢さ」だけではない。このページでは、**大きさ**(性能と費用)、**扱えるデータの種類**(画像・音声・動画)、**動かす場所**(提供元か自社か)の3つの軸で選べるようにする。「じっくり考えるモデルかどうか」は[推論モデルとは何か](reasoning-model-basics.md)で扱う。

## 仕組み・背景

### 大きさ: パラメータ数は「性能と費用のダイヤル」

**パラメータ**は、モデルが学習で身につけた数値の集まりである。「31B」は310億個を表す(Bは10億)。一般に、多いほど複雑な判断や幅広い知識に強く、そのぶん計算量・費用・待ち時間が増える。

- OpenAI・Anthropic・Googleの主力モデルは、**パラメータ数を公表していない**。ネット上の「○兆個」は推測である。実務では、料金を大きさの目安にする
- 中身を公開しているモデル(**オープンウェイト**)では、数が分かる。GoogleのGemma 4は31Bまでの5サイズがある
- 「35B-A3B」のような表記は、全体の350億個のうち、1回の計算で使うのは30億個という意味である(**MoE**、専門家の一部だけを呼び出す方式)。計算は軽いが、**全体を読み込むメモリは必要**になる

### 小さいモデル(SLM): 手元で動かせる

**SLM**(小規模言語モデル)は、パソコンやスマートフォン、自社のサーバーで動かせる大きさのモデルを指す。明確な境界はない。利点は、データを社外に出さずに済むことと、通信できない場所でも動くことである。分類や抽出のような決まった作業に向き、幅広い知識や何段階もの判断が要る作業は苦手である。

### 扱えるデータの種類: マルチモーダルとVLM

**マルチモーダル**は、文章のほかに画像・音声・動画なども扱えることを指す。そのうち、画像を見て言葉で答えるモデルを**VLM**(視覚言語モデル)と呼ぶ。

注意したいのは、**同じ会社でも、モデルによって扱える種類が違う**ことである。

| モデル(API) | 画像 | 音声 | 動画 |
|---|---|---|---|
| GPT-6.3 Astra | ○ | ○ | 音声とコマ画像に分けて処理 |
| GPT-6.2 Sol | ○ | × | × |
| Claudeの現行モデル | ○ | × | × |
| Gemini Helium | ○ | ○ | ○ |
| Gemma 4(公開モデル) | ○ | E2B・E4B・12Bのみ | ○ |

(2027年1月1日時点。○は入力できるもの)

チャットアプリの「音声で話せる」機能は、モデルが音声を直接扱えることとは別である。音声をいったん文字に直して渡している場合がある。会議の録音を大量に処理したいなら、専用の文字起こしを使うほうが安く確実である([認識系AIの応用](../part01-ai-basics/recognition-ai-applications.md))。

## 使いどころ・使い分け

### 迷ったときの順番

1. **データを外に出せるか**: 出せないなら、自社で動かす公開モデルか、契約済みクラウドの国内処理を選ぶ
2. **画像・音声・動画を読ませるか**: 読ませるなら、上の表で対応モデルに絞る
3. **軽いモデルで足りるか**: 実際の仕事を10〜20件試し、合格しなければ1段上げる

「一番よいモデルから始めて、あとで下げる」人が多いが、**下げる作業は後回しにされやすい**。大量に使う仕事ほど、軽いほうから試す。

### 仕事と段の対応

| 仕事 | 最初に試す段 | 1段上げる目安 |
|---|---|---|
| 問い合わせの分類、項目の抜き出し | 軽量 | 例外的な言い回しを間違える |
| メール・要約・議事録の整理 | 主力 | 論点の抜けや、数字の取り違えが目立つ |
| 契約書の比較、企画の論点整理 | 主力〜高度 | 条件が重なる部分で判断を誤る |
| 長時間の調査、大きな開発 | 高度〜最上位 | 途中で方針がずれ、やり直しが増える |
| 社外に出せない文書の定型処理 | 自社で動かす小型 | 精度が足りない(国内処理のクラウドも検討) |

## 実務での使い方

### 主要モデルの段と料金(2027年1月1日時点)

100万トークンあたりの米ドル(入力/出力)。

| 段 | OpenAI | Anthropic | Google |
|---|---|---|---|
| 最上位 | GPT-6.3 Astra($8/$40) | Claude Fable 5.2($8/$40) | Gemini 4 Carbon($4/$20) |
| 高度 | — | Claude Opus 5.6($4/$20) | Gemini 4 Neon($3/$15) |
| 主力 | GPT-6.2 Sol($2/$10) | Claude Sonnet 5.6($2/$10) | Gemini Helium($1.50/$7.50) |
| 軽量 | GPT-6 Luna($0.10/$0.50) | Claude Haiku 5.5($0.10/$0.50) | Gemini 3.5 Flash-Lite($0.30/$2.50) |

段の分け方は、価格と各社の説明をもとにしたこのページの整理で、同じ段なら同じ性能という意味ではない。主力と軽量の差は、OpenAIとAnthropicでは**20倍**ある。長い入力で単価が上がる条件などは[主要LLM APIの横断比較](../part09-api-development/llm-api-cross-tool-comparison.md)を参照。

チャットの月額プランでは単価を意識しないが、上位モデルほど利用枠を早く使い切る。考え方は同じである。

### 自社で動かす公開モデルの目安

| モデル | 必要なメモリの目安(4ビットに圧縮した場合) | ライセンス |
|---|---|---|
| Gemma 4 E4B | 約4.5GB | Apache 2.0 |
| Gemma 4 12B | 約6.7GB | Apache 2.0 |
| Gemma 4 26B A4B | 約14.4GB | Apache 2.0 |
| Gemma 4 31B | 約17.5GB | Apache 2.0 |
| Qwen4-35B-A3B(2026年12月公開) | 公式ページに記載なし | Apache 2.0 |

Gemma 4の数字はモデルを読み込む分だけで、長い文章を扱うとさらに増える。「26B A4B」は計算に使うのが40億個でも、メモリは260億個分が必要になる。始め方は[ローカルLLMの基本](../part08-specialized-ai-tools/local-llm-basics.md)、利用条件は[ライセンスの比較](../part08-specialized-ai-tools/open-source-model-license-comparison.md)を参照。

### 名前の読み方

| 手がかり | 読み方 | 例 |
|---|---|---|
| 数字 | 世代。**会社をまたいだ比較には使えない** | GPT-6.3、Claude Opus 5.6 |
| 段を表す名前 | 世代が変わっても、同じ名前なら同じ位置づけ | Astra>Sol>Terra>Luna、Fable>Opus>Sonnet>Haiku |
| 元素の名前 | Gemini 4系の種類。名前だけでは段が分からない | Carbon(最上位)、Neon(中間)、Helium(普及版。正式名に「4」が付かない) |
| Lite、mini、nano | 軽量版 | Gemini 3.5 Flash-Lite |
| ○B、A○B | 全体の大きさと、1回に使う大きさ | Gemma 4 26B A4B |
| 日付 | その時点で固定した版。API向け | `gpt-5.4-nano-2026-03-17` |

数字の更新は段ごとにずれる。たとえばOpenAIでは、2027年1月1日時点でAstraが6.3、Solが6.2、Lunaが6である。**「数字が小さいから古くて使えない」とは限らない。**

### 軽いモデルで足りるかを確かめる依頼文(コピペ用)

同じ課題を2つのモデルに解かせたあと、次の文で見比べる。どちらがどのモデルかは書かない。

```
同じ依頼に対する2つの回答を比べてください。

# 依頼
(ここに元の依頼)
# 満たすべき条件
1. ○○が抜けていない
2. 数字と固有名詞が元の資料と一致している
3. そのまま社内に出せる文体である
# 回答A
(貼り付け)
# 回答B
(貼り付け)

条件ごとに、A・Bそれぞれが満たすかを「満たす/満たさない」で答え、
根拠となる部分を引用してください。総合の優劣は書かないでください。
```

AIの判定にも癖があるので、数字と固有名詞は人が原本と照合する。

## 注意点・よくある誤解

- **「一番新しいモデル=今の仕事に最適」ではない**: 定型の作業では、軽いモデルで結果がほとんど変わらないことがある。費用は20倍違う
- **軽いモデルの失敗は目立ちにくい**: 文章は自然なまま、条件を1つ落とすような間違い方をする。条件を書き出して確認する
- **画像が読めても、正確に写せるとは限らない**: 手書きや細かい表では読み違いが起きる。確認の方法は[画像・PDFの読み取り活用](../part07-data-analysis/vision-input-basics.md)を参照
- **「オープン」でも条件が付くことがある**: Gemma 4やQwen4-35B-A3BはApache 2.0だが、年間売上が一定額を超える提供事業者に別契約を求めるモデル(Qwen3.8-2.4T)もある
- **自社で動かせば安い、とは限らない**: 利用料はかからないが、機器・電気・保守の費用がかかる。少量なら軽量モデルのAPIのほうが安いことが多い
- **モデル名と価格は数か月で変わる**: 社内資料には「○年○月時点」と書く。選ぶ順番のほうは変わらないので、そちらを手順書に残す

## 最初の一歩

今週AIに頼んだ定型作業を1つ選び、1段軽いモデルで同じ依頼をしてみる。上の条件3つを満たしていれば、次からはそのモデルを既定にする。

## 関連トピック

- [推論モデル(Reasoning Model)とは何か](reasoning-model-basics.md)
- [コンテキストウィンドウの基本](context-window-basics.md)
- [LLMの得意・不得意と挙動の特性](llm-strengths-and-limitations.md)
- [ChatGPTのモデル一覧と使い分け](../part03-ai-chat-tools/chatgpt-model-lineup.md)
- [主要LLM APIの横断比較](../part09-api-development/llm-api-cross-tool-comparison.md)
- [ローカルLLMの基本](../part08-specialized-ai-tools/local-llm-basics.md)
- [クラウド経由でLLM APIを使う方法](../part09-api-development/enterprise-cloud-llm-api-basics.md)

## 更新履歴

### 2027-01-01: 現行モデルに合わせて全面改訂し、3つの軸(大きさ・データの種類・動かす場所)に整理
- **内容**: モデル表をGPT-6系・Claude 5.6世代・Gemini Helium/Gemini 4系に差し替え。モデルごとの画像・音声・動画の対応表、公開モデルに必要なメモリ、名前の読み方、軽いモデルで足りるかを確かめる依頼文を追加。終了した旧モデルと、出典で確認できない記述を削除
- **出典**: [GPT-6.3 Astra | OpenAI](https://developers.openai.com/api/docs/models/gpt-6.3-astra)、[GPT-6.2 Sol | OpenAI](https://developers.openai.com/api/docs/models/gpt-6.2-sol)、[Pricing | OpenAI](https://developers.openai.com/api/docs/pricing)、[Foundry Models sold by Azure(Astraの音声・動画の扱い)](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure)、[Models overview | Claude](https://platform.claude.com/docs/en/about-claude/models/overview)、[Gemini Helium | Google](https://aistudio.google.com/docs/models/gemini-helium)、[Pricing | Gemini API](https://aistudio.google.com/docs/pricing)、[Gemma 4 | Google](https://ai.google.dev/gemma/docs/core)、[Qwen4-35B-A3B | Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B)、[Qwen | Wikipedia](https://en.wikipedia.org/wiki/Qwen)

### 2026-09-19: オープンウェイトの大型MoEモデル(Qwen3.8シリーズ)の動向を追記
- **内容**: AlibabaのQwenシリーズが2026年8月にQwen3.8-Max(総計2.4兆・実処理約950億パラメータのMoE、Qwen3.8-2.4T-A95Bという名称で独自ライセンスのオープンウェイトを公開、クラウドAPI版はコーディング・エージェント用途で高精度をうたう)、2026年9月2日には軽量版のQwen3.8 27Bを投入したことを、パラメータ数・MoEの仕組み、SLMの代表例、主要モデル比較表にそれぞれ追記した。あわせて、オープンウェイトのライセンスは寛容なもの(Apache 2.0)と条件付きの独自ライセンスが混在する点を注意点に追加。OpenAI GPT-6 Astraのキャッシュ読込料金($1)とコンテキストウィンドウ(100万トークン)を追記。Anthropic Sonnet 5/Opus 5/Haiku 4.5/Fable 5.1の料金とGoogle Gemini 3.5 Proが2026年9月時点も未提供であることは、この2週間で変更がないことを確認済み
- **出典**: [DataCamp: Qwen3.8-Max: Features, Benchmarks, and Pricing](https://www.datacamp.com/blog/qwen3-8-max)、[llm-stats.com: Qwen3.8-Max Open Weights: First Max-Class Qwen You Can Download](https://llm-stats.com/blog/research/qwen3-8-max-open-weights)、[Developers Digest: Qwen 3.8 Max Ships: 2.4T MoE, 1M Context, $2/$6 per MTok, Open Weights Next Week](https://www.developersdigest.tech/blog/qwen-3-8-max-release-2026)、[latent.space: [AINews] Qwen 3.8 Max(2.4T) and 27B, new open weights models](https://www.latent.space/p/ainews-qwen-38-max24t-and-27b-new)、[eesel AI: GPT-6 Astra pricing: every API tier and ChatGPT plan in 2026](https://www.eesel.ai/blog/gpt-6-astra-pricing)、[BenchLM.ai: Claude API Pricing (September 2026)](https://benchlm.ai/anthropic/api-pricing)、[eesel AI: Gemini 3.5 Pro: is it out yet? What we know (2026)](https://www.eesel.ai/blog/gemini-3-5-pro)

### 2026-09-05: 主要モデルの世代・料金・オープンウェイト動向を2026年9月時点に更新
- **内容**: OpenAIが2026年9月3日にGPT-6 Astra($10/$50、コンピュータ操作・サイバーセキュリティ・科学等で最高性能をうたう新世代)を投入した一方、GPT-5.6 Sol・Terra・Lunaも併売が続いていることを反映し、料金を8月22日の値下げ後の水準(Sol $4/$20、Terra $2/$12、Luna $0.20/$1.20)に更新。AnthropicがClaude Opus 5($5/$25、7月24日)とClaude Fable 5.1・Mythos 5.1($10/$50、9月1日、Mythosは認定組織限定)を投入したこと、Sonnet 5の値上げ予定($3/$15への変更)が撤回され$2/$10のまま据え置かれたことを追記。GoogleはGemini 3.1 Proが依然フラッグシップで、後継の3.5 Proが発表から3回延期され2026年9月時点も未提供であること、軽量層がGemini 3.8 Flash($0.75/$3.75、導入価格)・3.5 Flash-Lite($0.30/$2.50)に更新されたことを反映。オープンウェイト勢は、GoogleがGemma 4(E2B/E4B/12B/26B A4B/31Bの5サイズ)を投入したこと、MicrosoftがPhi-5(14B前後)を展開しつつあること、MetaがLlama後継Behemothの投入を事実上凍結し一時は非公開の「Muse Spark」路線に転じた後、2026年8月にオープンウェイトの常駐エージェント向けモデル「Muse Glimmer」(30B、Apache 2.0)で回帰したことを追記。あわせて、Claudeの音声モードが2026年7月にSonnet・Opusへ拡大された(ただし音声認識+読み上げ方式でネイティブ音声理解ではない)ことをマルチモーダル比較表に反映し、「発表された新モデル・階層は必ずしも計画通りに出荷されない」「最上位モデルは数か月単位で入れ替わる」という実務上の注意点を追加した
- **出典**: [OpenAI: GPT-6 Astra: A new generation of intelligence](https://openai.com/index/gpt-6-astra/)、[Axios: OpenAI releases new model GPT-6 Astra, says it may represent AGI](https://www.axios.com/2026/09/03/openai-astra-gpt-6-agi-brockman)、[aipricing.guru: OpenAI API Pricing (September 2026): GPT-6 Astra & GPT-5.6](https://www.aipricing.guru/openai-pricing/)、[Anthropic: Introducing Claude Fable 5.1 and Claude Mythos 5.1](https://www.anthropic.com/claude-fable-and-mythos-5-1)、[MacRumors: Anthropic Launches Claude Fable 5.1 With Lower Costs and Fewer False Positives](https://www.macrumors.com/2026/09/01/anthropic-claude-fable-5-1/)、[Axios: Anthropic releases new model, Opus 5](https://www.axios.com/2026/07/24/anthropic-releases-new-model-opus-5)、[BenchLM.ai: Claude API Pricing (September 2026)](https://benchlm.ai/anthropic/api-pricing)、[Fortune: Google shipped four Gemini Flash models in 106 days. But its flagship frontier model is still nowhere to be seen.](https://fortune.com/2026/09/03/google-shipped-four-gemini-flash-models-in-106-days-but-its-flagship-frontier-model-is-still-nowhere-to-be-seen/)、[devtk.ai: Gemini 3.1 Pro Preview API Pricing](https://devtk.ai/en/models/gemini-3-1-pro/)、[eesel AI: Gemini 3.8 Flash review 2026](https://www.eesel.ai/blog/gemini-3-8-flash)、[Google AI for Developers: Gemma 4 model overview](https://ai.google.dev/gemma/docs/core)、[Google Developers Blog: Gemma 4 12B: The Developer Guide](https://developers.googleblog.com/gemma-4-12b-the-developer-guide/)、[VentureBeat: Meta returns to open source with Muse Glimmer](https://venturebeat.com/technology/meta-returns-to-open-source-with-muse-glimmer-an-apache-2-0-licensed-30b-parameter-ai-model-optimized-for-agents-available-now)、[InfoQ: Meta Open-Sources Muse Glimmer](https://www.infoq.com/news/2026/08/meta-muse-glimmer/)、[Computerworld: Meta hits pause on 'Llama 4 Behemoth' AI model amid capability concerns](https://www.computerworld.com/article/3987990/meta-hits-pause-on-llama-4-behemoth-ai-model-amid-capability-concerns.html)、[TechCrunch: Anthropic updates Claude voice mode with more capable models](https://techcrunch.com/2026/07/23/anthropic-updates-claude-voice-mode-with-more-capable-models/)、[Spheron: Deploy Microsoft Phi-5 on GPU Cloud](https://www.spheron.network/blog/deploy-phi-5-gpu-cloud/)

### 2026-07-27: 主要モデルの世代・料金例と命名規則の節を最新化
- **内容**: 2026年7月時点の最新ラインナップに合わせて更新。OpenAIがGPT-5.6でSol(最上位)・Terra(標準)・Luna(軽量)という、世代番号と恒久的な階層名を切り離す新しい命名方式を採用したことを追記。Anthropicが既存のOpus/Sonnet/Haikuの3階層のさらに上に「Mythos級」(公開版Fable 5・限定提供版Mythos 5)という新階層を新設した動きを、命名規則の注意点として追加。Google Gemini 3.6 Flash・3.5 Flash-Lite(2026年7月21日発表)とGemini 3.1 Pro(現行フラッグシップ、3.5 Proはテスト中)の料金を反映。主要モデルの規模・料金比較表とツール横断のマルチモーダル対応表のモデル名表記を更新
- **出典**: [OpenAI: GPT-5.6](https://openai.com/index/gpt-5-6/)、[TechCrunch: OpenAI launches its new family of models with GPT-5.6](https://techcrunch.com/2026/07/09/openai-launches-its-new-family-of-models-with-gpt-5-6/)、[aipricing.guru: GPT-5.6 Pricing (July 2026)](https://www.aipricing.guru/openai-pricing/)、[CNBC: Anthropic releases Mythos-like AI model to the public, Claude Fable 5](https://www.cnbc.com/2026/06/09/anthropic-mythos-claude-fable-5.html)、[Anthropic: Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5)、[Al Jazeera: US lifts restrictions on Anthropic's powerful AI models Fable and Mythos](https://www.aljazeera.com/economy/2026/7/1/us-lifts-restrictions-on-powerful-ai-models-fable-mythos-anthropic-says)、[TechCrunch: Google releases three new Gemini models — but no 3.5 Pro](https://techcrunch.com/2026/07/21/google-releases-three-new-gemini-models-but-no-3-5-pro/)、[Google Blog: Introducing Gemini 3.6 Flash, 3.5 Flash-Lite, and 3.5 Flash Cyber](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-6-flash-3-5-flash-lite-3-5-flash-cyber/)、[eesel AI: Gemini 3.5 Pro pricing (2026)](https://www.eesel.ai/blog/gemini-3-5-pro-pricing)

### 2026-07-06: 初版執筆
- **内容**: モデル選びを左右する2軸(扱えるデータの種類=マルチモーダル・VLM、モデルの規模=パラメータ数・SLM)を整理。パラメータ数と性能・コストのトレードオフ、SLMが選ばれる理由(コスト・プライバシー・速度)、マルチモーダル/VLMの仕組みと業務活用例、2026年7月時点の主要モデルの規模・料金比較表、ツール横断のマルチモーダル対応表、画像読み取りのコピペ用プロンプト例、モデル名から世代・性能傾向を読み取るコツと注意点をまとめた
- **出典**: [Harmonic Society: SLM(小規模言語モデル)とは？](https://harmonic-society.co.jp/what-is-slm-small-language-model/)、[HP Tech&Device TV: SLM徹底比較ガイド2026](https://jp.ext.hp.com/techdevice/ai/ai_explained_42/)、[Smart Generative Chat: SLM導入ガイド｜エッジAIで低コスト化する方法](https://smart-generative-chat.com/2025/12/15/slm-edge-ai-cost-reduction-guide/)、[KPMG: マルチモーダルLLM時代における視覚言語モデル（VLM）の構成とビジネス活用の課題](https://kpmg.com/jp/ja/insights/2026/06/alh-vision-language-model.html)、[日立ソリューションズ・テクノロジー: VLM活用実証実験開始](https://www.hitachi-solutions-tech.co.jp/corporate/news/2025/nr251113.html)、[note(Fushiki): ChatGPT/OpenAI 2026年春アップデート徹底解説](https://note.com/zouplans/n/n201761e26abf)、[OpenAI: Introducing gpt-realtime](https://openai.com/index/introducing-gpt-realtime/)、[Hikari's Notebook: GPT-5.4 / mini / nano Pricing and Performance Comparison](https://www.hikari-dev.com/en/blog/2026/04/18/gpt-54-pricing-comparison/)、[Uravation: GPT-5.4にminiとnano追加｜推論コスト最大92%減](https://uravation.com/media/gpt-54-mini-nano-api-cost-92-percent-cut-2026/)、[Uravation: Gemini 3.1 Flashとは？料金・性能・GPT-4o比較](https://uravation.com/media/gemini-31-flash-guide/)、[サーバーワークスエンジニアブログ: Claude Sonnet 5 リリース！](https://blog.serverworks.co.jp/2026/07/01/084500)、[Anthropic: Introducing Claude Haiku 4.5](https://www.anthropic.com/news/claude-haiku-4-5)、[pricepertoken: Claude Haiku 4.5 API Pricing 2026](https://pricepertoken.com/pricing-page/model/anthropic-claude-haiku-4.5)、[Google Developers Blog: Introducing Gemma 3](https://developers.googleblog.com/en/introducing-gemma3/)、[arXiv: Phi-3 Technical Report: A Highly Capable Language Model Locally on Your Phone](https://arxiv.org/pdf/2404.14219)
