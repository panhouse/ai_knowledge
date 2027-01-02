---
title: "ローカルLLMの基本(自社PC・サーバーで動かす生成AI)"
part: 8
chapter: 第4章 ローカル・オープンモデル
tags: [ローカルLLM, Ollama, LM Studio, オープンウェイト, セキュリティ, オンプレミス, Qwen4, Gemma 4]
created: 2026-07-06
updated: 2027-01-02
---

# ローカルLLMの基本(自社PC・サーバーで動かす生成AI)

## これは何か

契約書や顧客情報を外部のサービスに送れないため、生成AIを使えない業務があります。**ローカルLLM**は、公開されているAIモデルを自社のPCやサーバーに入れ、その機材の中だけで動かす方法です。入力した文章が社外に出ないので、こうした業務でもAIを使える可能性があります。

代わりに、機材の用意と運用は自社の仕事になります。性能も、ChatGPTやClaudeの最上位モデルには届かないことが多いです。このページでは、自社に必要かどうかの判断と、PC1台で試す手順を説明します。

## 仕組み・背景

### 必要なものは2つ

| 必要なもの | 役割 | 例 |
|---|---|---|
| モデル本体 | 学習済みのデータ(重み)。無料で配布されている | Gemma 4、Qwen4、Muse Glimmer、gpt-oss |
| 動かすソフト | モデルを読み込み、チャット画面や接続口を用意する | LM Studio、Ollama |

重みが公開されているモデルを**オープンウェイトモデル**と呼びます。無料で入手できても、商用利用の条件はモデルごとに違います([ライセンス比較](open-source-model-license-comparison.md))。

### 動くかどうかはメモリで決まる

モデルは、全体をメモリに載せて動かします。GPU(画像処理用の部品。AIの計算にも使う)のメモリに収まれば速く、収まらなければ遅くなるか、動きません。

配布されているモデルの多くは、**量子化**(精度を少し落として容量を小さくする処理)済みです。Gemma 4の公式の目安では、量子化によって必要なメモリが約4分の1になります。

| Gemma 4のサイズ | 圧縮なし(16ビット) | 4ビットに量子化 |
|---|---|---|
| E2B | 11.4GB | 2.9GB |
| E4B | 17.9GB | 4.5GB |
| 12B | 26.7GB | 6.7GB |
| 26B A4B | 57.7GB | 14.4GB |
| 31B | 69.9GB | 17.5GB |

これはモデルを読み込むだけの量です。長い文章を読ませると、さらにメモリが必要になります。

名前の「12B」は、パラメータ(モデルの規模を表す数)が120億という意味です。「26B A4B」は、全体が260億で、1回の処理に使うのは約40億という意味です。この型は速く動きますが、**メモリは全体の分が必要**です。

## 使いどころ・使い分け

### ローカルとクラウドの比較

| 比べる点 | ローカルLLM | クラウド(ChatGPT・Claude・Geminiなど) |
|---|---|---|
| データの行き先 | 自社の機材の中だけ | 提供会社のサーバー。法人プランは学習に使わないのが基本 |
| 性能 | 下書き・要約・分類なら実用的 | 難しい分析や長い作業で優位 |
| 費用 | 最初に機材代。以後は電気代と運用の人件費 | 席の料金、または使った分 |
| ネット接続 | 不要(モデルの入手時を除く) | 必要 |
| 保守 | 自社で行う | 提供会社が行う |

### 判断の目安

| 状況 | 選び方 |
|---|---|
| 規則や契約で、データを社外に出せない | ローカルを検討する |
| 工場・船舶・研究所など、ネットにつながらない場所で使う | ローカルを検討する |
| 「なんとなく不安」でクラウドを避けている | 先に法人プランの契約条件を確認する。学習に使わない条件で足りることが多い |
| 費用を下げたい | 先に軽量モデルのAPIと比べる。入力100万トークンで$0.10の製品もあり、機材を買うほうが高くつく場合が多い |
| 難しい分析や調査に使う | クラウドを使う |

両方を使う形もあります。個人情報を消す作業だけをローカルで行い、消した後の文章をクラウドで分析する方法です。

## 実務での使い方

### 1. 手元のPCに合うモデルを選ぶ(2027年1月時点)

| PCの条件 | 候補 | ダウンロード容量の目安 | ライセンス |
|---|---|---|---|
| メモリ16GBの一般的なPC | Gemma 4 E4B | 7〜10GB | Apache 2.0 |
| 同上(日本語を試したい) | LLM-jp-4.2 8B(国立情報学研究所) | 5.5GB(4ビット版) | Apache 2.0 |
| GPUメモリ12〜16GB | Gemma 4 12B | 約8GB | Apache 2.0 |
| GPUメモリ16GB | gpt-oss 20B(OpenAI) | 14GB | Apache 2.0 |
| GPUメモリ24GB、またはメモリ32GBのMac | Qwen3.8 27B(Alibaba)、Muse Glimmer 1.5(Meta) | 約19GB | Apache 2.0 |
| GPUメモリ48GB以上、またはメモリ64GB以上のMac | Qwen4-35B-A3B(Alibaba、2026年12月公開) | 37GB | Apache 2.0 |
| GPUメモリ80GB級のサーバー | gpt-oss 120B | 65GB | Apache 2.0 |

- 48GB以上の行は、ダウンロード容量からの目安。Qwen4-35B-A3Bの必要メモリは、公式ページに記載がない
- 表の製品はどれも、利用料なしで商用利用できるライセンスで公開されている
- LLM-jp-4.2は研究開発用で、本番のサービスにそのまま使うことは想定していないと開発元が説明している。社内での検証用と考える
- 日本語を重視するなら、2026年12月公開の「edama-petit-0.1」(Third Intelligence、Apache 2.0)も候補になる

DeepSeek V4.1-Flash(ダウンロード容量511GB)やMistral 5 Flash(同232GB)のように、公開されていても普通のPCでは動かないモデルもあります。「オープン=手元で動く」ではありません。

### 2. LM Studioで試す(画面操作だけで使える)

推奨は、メモリ16GB以上です。Windowsでは、GPUのメモリ4GB以上も推奨されています。MacはAppleシリコン搭載機(M1以降)だけが対象です。

1. [lmstudio.ai](https://lmstudio.ai/)からアプリを入れる
2. 検索の画面(Discover)で「Gemma 4」などと入力し、自分のPCで動くかどうかの表示を見てからダウンロードする
3. チャット画面でモデルを選び、日本語で質問する
4. PDFなどの資料を読み込ませて質問する
5. **ネット接続を切って、もう一度質問する**。回答が返れば、手元だけで動いていることを社内に示せる

モデルの検索とダウンロード、アプリの更新にはネット接続が必要です。チャットと資料への質問は、接続なしで使えます。

### 3. Ollamaで動かす(社内システムとつなぐ場合)

[ollama.com/download](https://ollama.com/download)から入れ、ターミナルで次を実行します。

```bash
# モデルを入手して、そのまま会話を始める
ollama run gemma4:12b

# 動いているモデルと、GPUを使えているかを確認する
ollama ps
```

社内のシステムからは、`http://localhost:11434` に接続して使います。

**業務データを扱う前に、次の2つを設定してください。**

```bash
# 1. クラウドで動くモデルとWeb検索を無効にする(設定後にOllamaを再起動)
OLLAMA_NO_CLOUD=1

# 2. 一度に読める長さを広げる
OLLAMA_CONTEXT_LENGTH=64000
```

- **1つ目の理由**: Ollamaには、自社のPCではなくOllamaのサーバーで動くモデルも並んでいる(名前に `cloud` が付く)。選ぶと、入力した文章が社外に送られる
- **2つ目の理由**: GPUのメモリが24GB未満の場合、初期設定では約4,000トークンしか読めない。長い資料では途中が抜け、もっともらしい誤答になる。広げるほどメモリを使うため、動かなければ値を下げる

### 4. 試すときに使えるプロンプト

機密を含まない資料で、同じ指示をクラウドのAIにも出し、結果を並べて比べます。

```
次の議事録を読み、下の形式でまとめてください。
書かれていないことは補わず、「記載なし」と書いてください。

・決まったこと(3つまで)
・担当者と期限
・次回までに確認すること

【議事録】
(ここに貼り付ける)
```

10件ほど試し、「直さずに使えた件数」を数えます。クラウドで9件、ローカルで7件なら、その差を受け入れてでも社外に出さない価値があるかを判断できます。

### 5. 本格導入までの進め方

1. **PC1台で試す**: 1つの業務に絞り、2週間ほど使う
2. **部署で共有する**: サーバー1台に入れ、社内から接続する。Ollamaの公式の説明には、接続を認証する機能の記載がない。公開する範囲を絞り、認証は手前に置く仕組みで用意する
3. **運用を決める**: モデルの更新、利用記録、問い合わせの窓口、故障時の代わりの手段

2に進む前に、機材・電気・担当者の時間を3年分で合計し、クラウドの法人プランと比べてください。

## 注意点・よくある誤解

- **「ローカルなら漏洩しない」は誤解**: 社外への送信はなくなるが、PCの紛失、共有フォルダの権限、退職者のアカウントといった経路は残る
- **同じソフトの中に、社外へ送る機能が混ざることがある**: Ollamaのクラウドモデルが代表例。導入時だけでなく、更新のたびに設定を確認する
- **回答の誤りは減らない**: 手元で動かしても、事実と違う内容を書くことはある。小さいモデルほど起きやすいと考え、確認の手順を残す
- **知識は古いまま**: モデルは公開された時点より新しい情報を知らない。社内の資料を読ませる使い方に向く
- **配布元を確認する**: 第三者が手を加えたモデルも多く公開されている。安全のための制限を外した版もある。業務では、開発元か、ソフトの公式一覧にあるものを使う
- **更新が速い**: 表のモデルも数か月で入れ替わる。特定のモデルに合わせて作り込まず、差し替えられる構成にする

## 最初の一歩

自分のPCのメモリ容量を確認し、16GB以上あればLM Studioを入れて「Gemma 4 E4B」をダウンロードします。公開済みの自社のプレスリリースを1つ要約させ、そのまま使える品質かどうかを見てください。

## 関連トピック

- [オープンソースAIモデルのライセンス比較](open-source-model-license-comparison.md)
- [量子化(モデル軽量化)の基本](quantization-basics.md)
- [Hugging Faceの基本](huggingface-basics.md)
- [モデルの種類と選び方](../part02-llm-basics/model-types-and-selection-basics.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)
- [生成AI利用コストの管理・予算配分](../part12-business-practice/ai-cost-management-and-budgeting.md)

## 更新履歴

### 2027-01-02: 「自社に必要か」の判断を軸に全面改訂し、モデルを2026年12月時点に更新
- **内容**: PCの条件別のモデル表をQwen4-35B-A3B・Muse Glimmer 1.5・LLM-jp-4.2などに差し替え、Gemma 4の公式のメモリ目安を追加。Ollamaのクラウドモデルで入力が社外に送られる点と無効にする設定、初期設定では長い資料が途中で抜ける点を追加。費用面では軽量モデルのAPIと先に比べるよう追記し、二次情報だけを根拠にしていた機材の相場観とバージョン番号を削除
- **出典**: [Gemma公式: Gemma 4](https://gemma.ai/models/gemma-4/)、[Ollama: Context length](https://docs.ollama.com/context-length)、[Ollama: FAQ](https://docs.ollama.com/faq)、[Ollama: Cloud](https://docs.ollama.com/cloud)、[Ollama: gemma4](https://ollama.com/library/gemma4)、[Ollama: qwen4](https://ollama.com/library/qwen4)、[Ollama: qwen3.8](https://ollama.com/library/qwen3.8)、[Ollama: muse-glimmer-1.5](https://ollama.com/library/muse-glimmer-1.5)、[Ollama: gpt-oss](https://ollama.com/library/gpt-oss)、[LM Studio: System requirements](https://lmstudio.ai/docs/app/system-requirements)、[LM Studio: Offline](https://lmstudio.ai/docs/app/offline)、[Hugging Face: Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)、[Hugging Face: llm-jp-4.2-8b-thinking](https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking)、[GIGAZINE: edama-petit-0.1](https://gigazine.net/news/20261222-third-intelligence-edama-petit/)、[mezha: LLM-jp-4.2の4ビット版の容量](https://mezha.net/jp/news/mezha-365eeffaaa4d58b081dca96c_japan-s-new-8-59b-ai/)

### 2026-08-22: Ollama/LM Studioの最新版、Meta「Muse Glimmer」の登場、ハードウェア選定の目安を最新化
- **内容**: Ollama v0.32.14(TTFT高速化等)、LM Studio v0.4.21系(自律エージェント機能「Bionic」追加)に更新。オープンウェイトモデル表にMetaが新たにApache 2.0で公開した「Muse Glimmer」(30B・マルチモーダル・エージェント特化)とNVIDIA「Nemotron 3.5 Lightning」(総30B・実働3.6B程度のMoE、学習データまで公開するOpenMDW-1.1ライセンス)を追加し、QwenはQwen 3.8-27B(Apache 2.0)を軸に更新。ハードウェア選定の目安を「最低ライン/ちょうどいいライン/大型モデル/AMD GPU利用時の注意」の4段階に整理し、AMD GPUのROCm対応状況に関する注意点を追加。日本語特化モデルをPLaMo Community License(8Bクラスの小型版)・Sarashina3系(mini/nano/guard/embedding/rerank)の現行世代情報に更新
- **出典**: [Ollama Release Notes - Releasebot](https://releasebot.io/updates/ollama)、[LM Studio Bionic for Home Labs in 2026 - runaihome.com](https://runaihome.com/blog/lm-studio-bionic-local-ai-agent-hardware-guide-2026/)、[Muse Glimmer from Meta Superintelligence Labs is now available - Ollama Blog](https://ollama.com/blog/muse-glimmer)、[Meta returns to open source with Muse Glimmer - VentureBeat](https://venturebeat.com/technology/meta-returns-to-open-source-with-muse-glimmer-an-apache-2-0-licensed-30b-parameter-ai-model-optimized-for-agents-available-now)、[NVIDIA AI Releases Nemotron 3.5 Lightning - MarkTechPost](https://www.marktechpost.com/2026/08/11/nvidia-ai-releases-nemotron-3-5-lightning-and-nemo-switchyard/)、[Is Nemotron 3.5 Lightning Free? License and Costs - Layer3labs](https://www.layer3labs.io/guides/is-nemotron-3-5-lightning-free)、[Alibaba's Qwen team releases Qwen 3.8 models with open weights under the Apache 2.0 license - THE DECODER](https://the-decoder.com/alibabas-qwen-team-releases-qwen-3-8-models-with-open-weights-under-the-apache-2-0-license/)、[Alibaba Opens Qwen3.8-27B as Max Model Adds License Limits - eWeek](https://www.eweek.com/news/alibaba-qwen3-8-27b-license-apac-china/)、[Local LLM Hardware Requirements in 2026 - Overchat AI](https://overchat.ai/ai-hub/llm-hardware-requirements)、[Ollama System Requirements 2026 - Local AI Master](https://localaimaster.com/blog/ollama-system-requirements)、[Open Source LLM Leaderboard 2026 - Vellum](https://www.vellum.ai/open-llm-leaderboard)、[PLaMo 2の8Bモデルをオープンなライセンスで公開 - Preferred Networks Tech Blog](https://tech.preferred.jp/ja/blog/plamo-community-license/)、[pfnet/plamo-3-nict-8b-base - Hugging Face](https://huggingface.co/pfnet/plamo-3-nict-8b-base)、[Sarashinaとは?モデル一覧・使い方・ライセンス - issoh.co.jp](https://www.issoh.co.jp/tech/details/11856/)

### 2026-07-24: Ollama/LM Studioの最新版とオープンウェイトモデルの顔ぶれを最新化
- **内容**: Ollama v0.32系(エージェント化したCLI)、LM Studio v0.4系(LM Link・llmsterによるチーム利用対応)に更新。オープンウェイトモデル表をLlama 4 Scout・Gemma 4・Mistral Large 3/Small 4・Qwen 3.6・gpt-oss・DeepSeek V4に更新し、GLM-5.2やKimi K3など総パラメータ数が数百B〜1Tを超える最先端モデルは自社PC・サーバーでは動かしにくい旨を追記。MoE(Mixture of Experts)構造に関する注意点、日本語特化のPLaMo・Sarashinaの動向、インテック等によるオンプレミス生成AI導入支援の国内動向を追加
- **出典**: [Ollama Release Notes - Releasebot](https://releasebot.io/updates/ollama)、[Ollama Latest Version - Local AI Master](https://localaimaster.com/blog/ollama-version-history)、[LM Studio Review 2026 - infobro.ai](https://infobro.ai/reviews/lm-studio-review-2026-the-best-way-to-run-local-llms-on-your-own-hardware)、[LM Studio vs Ollama 2026 - kunalganglani.com](https://www.kunalganglani.com/blog/lm-studio-vs-ollama)、[Open Source LLM Comparison Table 2026 - ComputingForGeeks](https://computingforgeeks.com/open-source-llm-comparison/)、[Qwen 3.6 vs Gemma 4 vs Llama 4 vs GLM-5.1 vs DeepSeek V4 Comparison - Lushbinary](https://lushbinary.com/blog/qwen-3-6-vs-gemma-4-llama-4-glm-5-1-deepseek-v4-open-source-comparison/)、[Introducing gpt-oss - OpenAI](https://openai.com/index/introducing-gpt-oss/)、[Kimi K3 vs DeepSeek V4 Pro vs GLM-5.2 - MarkTechPost](https://www.marktechpost.com/2026/07/18/kimi-k3-vs-deepseek-v4-pro-vs-glm-5-2-open-trillion-scale-moe-models-compared-on-benchmarks-license-and-serving-cost/)、[インテック: オンプレミス環境で生成AIを活用できるローカルLLMの導入支援を開始](https://www.intec.co.jp/news/2026/0129_1.html)、[PLaMo 2.2 Prime リリース - Preferred Networks Tech Blog](https://tech.preferred.jp/ja/blog/plamo-2-2-prime-release/)、[sbintuitions/sarashina-embedding-v2-1b - Hugging Face](https://huggingface.co/sbintuitions/sarashina-embedding-v2-1b)

### 2026-07-06: 初版執筆
- **内容**: ローカルLLMの位置づけ(オープンウェイトモデルを自社機材で動かす方式、データが外部に出ない特徴)、Ollama・LM Studioの使い方、パラメータ数とPCスペックの関係の目安、クラウドAPIとの比較表、Llama/Gemma/Mistral/DeepSeek/Qwen/gpt-ossのライセンス一覧、注意点・最初の一歩を整理
- **出典**: [Ollama公式](https://ollama.com/)、[Ollama Download](https://ollama.com/download)、[Ollama library](https://ollama.com/library)、[GitHub: ollama/ollama](https://github.com/ollama/ollama)、[LM Studio公式](https://lmstudio.ai/)、[LM Studio Docs](https://lmstudio.ai/docs/app)、[Joshua Schultz: Every Open-Weight AI Model Worth Running in 2026](https://joshuaschultz.com/cheatsheets/open-weight-models-2026/)、[codersera: Best Open-Source LLM in May 2026](https://codersera.com/blog/best-open-source-llm-2026-llama-4-qwen-3-5-deepseek-v4-gemma-4-mistral/)、[computingforgeeks: Ollama Models Cheat Sheet 2026](https://computingforgeeks.com/ollama-models-cheat-sheet/)、[zeroka: なぜいまローカルLLMなのか](https://zeroka.jp/column/%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%ABllm%E3%81%AE%E3%83%A1%E3%83%AA%E3%83%83%E3%83%88%E8%B3%87%E7%94%A3%E5%8C%96%E3%81%A8%E3%82%B3%E3%82%B9%E3%83%88%E5%89%8A%E6%B8%9B%E3%81%AE%E5%8A%B9%E6%9E%9C)、[arte: ローカルLLMの必要スペック VRAM・GPU早見](https://arte.itlibra.com/ja/articles/local-llm-hardware-requirements)
