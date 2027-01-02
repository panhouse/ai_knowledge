---
title: "オープンソースAIモデルのライセンス比較(商用利用時の論点)"
part: 8
chapter: 第4章 ローカル・オープンモデル
tags: [オープンソース, オープンウェイト, ライセンス, Mistral 5, Qwen, Llama, Kimi, Apache 2.0, MIT, 法務]
created: 2026-07-25
updated: 2027-01-02
---

# オープンソースAIモデルのライセンス比較(商用利用時の論点)

## これは何か

「無料で公開されているモデルだから、自社のサービスに入れても大丈夫」とは限りません。会社の売上や事業の種類によっては、別の契約が必要なモデルがあります。しかも条件は、同じシリーズでも版ごとに変わります。

このページでは、公開モデルのライセンスを商用利用の条件で分け、法務・調達の担当者が確認する順番をまとめます。自社に必要かどうか、どのモデルが動くかは[ローカルLLMの基本](local-llm-basics.md)を参照してください。

このページは論点の整理で、法的な助言ではありません。契約の判断は、ライセンスの原文を専門家と確認してください。

## 仕組み・背景

### 「オープンウェイト」と「オープンソース」は違う

| 呼び方 | 公開されるもの |
|---|---|
| オープンウェイト | 学習済みのデータ(重み)だけ。動かしたり、追加学習したりできる |
| オープンソースAI(OSIの定義1.0) | 重みに加えて、学習に使ったコード一式と、学習データの詳しい情報 |

OSIは、オープンソースの定義を管理する非営利団体です。「オープンソース」と紹介されるモデルの多くは、この定義ではオープンウェイトにあたります。呼び名では利用条件が分からないため、ライセンスの本文を見る必要があります。

### 2026年後半に、条件付きのモデルが増えた

大きなモデルを中心に、売上や事業内容で条件を分けるライセンスが増えました。

- **Mistral**: 2026年12月に公開したMistral 5では、年間売上が10億ドルを超える企業は、社内で使うだけでも別契約が必要になった。前のMistral Large 4で対象だったのは、モデルをサービスとして提供する事業者だけだった
- **GLM(Z.ai)**: 審査が必要になる売上の基準が、GLM-5.3の100億ドルからGLM-5.4では10億ドルに下がった
- **Qwen(Alibaba)**: 小型のQwen4-35B-A3BはApache 2.0のまま。一方、大型のQwen3.8-Maxには売上の条件が付いた

反対に、Googleは2026年4月のGemma 4で独自の利用規約をやめ、Apache 2.0に変えました。

## 使いどころ・使い分け

### ライセンスの比較(2027年1月2日時点)

次の表で「モデル提供事業」と書いたのは、モデルを外部の人がAPIなどで自由に使えるように提供する事業(Model as a Service)です。自社アプリの一機能としてAIを組み込む場合は、多くのライセンスで対象外です。

| 区分 | 主なモデル | 別の契約や審査が必要になる条件 | 表示の義務 |
|---|---|---|---|
| **条件なし** | Apache 2.0: Gemma 4、Qwen4-35B-A3B、Qwen3.8-27B、Muse Glimmer 1.5、gpt-oss | なし | 著作権とライセンスの表示 |
| **条件なし** | MIT: DeepSeek V4.1-Flash、GLM-5.3-Flash、GLM-5.2 | なし | 著作権とライセンスの表示 |
| **モデル提供事業だけが対象** | GLM-5.4 | モデル提供事業を行い、グループの年間売上が10億ドル超(Z.aiの審査) | 同上 |
| 同上 | GLM-5.3 | 同じく、100億ドル超 | 同上 |
| 同上 | Kimi K3・K3.1-Pro | モデル提供事業を行い、グループの年間売上が2,000万ドル超 | 月間利用者1億人超、または月間売上2,000万ドル超の製品では、モデル名を画面に表示 |
| 同上 | Mistral Large 4 | モデル提供事業を行う(売上を問わない) | 著作権とライセンスの表示 |
| **モデル提供事業+AI業務支援サービスが対象** | Qwen3.8-Max(Qwen3.8-2.4T-A95B) | どちらかの事業を行い、グループの年間売上が5,000万ドル超 | 月間利用者1億人超、または月間売上2,000万ドル超の製品では、モデル名を画面に表示 |
| 同上 | Qwen3.8-Flash-Next | どちらかの事業を行う(売上を問わない) | 同上 |
| **会社の規模で決まる(社内利用も対象)** | Mistral 5 Nano・Flash(プレビュー版) | グループの年間売上が10億ドル超、またはモデル提供事業を行う | 著作権とライセンスの表示 |
| 同上 | Mistral Medium 3.5 | 世界全体の月間売上が2,000万ドル超 | 同上 |
| 同上 | PLaMo Community License(Preferred Networks) | 年間売上10億円が境目。未満なら無償で商用利用できる | 「Built with PLaMo」の表示など |
| **利用者数で決まる** | Llama 4 | Llama 4の公開時点で、前月の月間利用者が7億人超 | 「Built with Llama」の表示など |
| **商用利用できない** | Sarashina2.2-TTS(SB Intuitions) | 商用は個別に相談 | ― |

「年間売上」は、多くの条文で「連続する12か月の合計」とされ、子会社などの関連会社を含みます。

### 自社の場合はどう選ぶか

| 使い方 | 選び方 |
|---|---|
| 迷っている、早く始めたい | Apache 2.0かMITのモデルから選ぶ。審査が短く済む |
| 社内の業務だけで使う | 大企業は「会社の規模で決まる」区分に注意。子会社でも、グループの売上で判定される |
| 自社アプリの一機能に組み込む | 多くは対象外。ただし利用者や売上が大きいと、モデル名の表示義務が生じる |
| 顧客にモデルをAPIで提供する | Apache 2.0かMITに絞るのが安全 |
| 文書作成などのAI業務支援サービスを売る | Qwen3.8-MaxとQwen3.8-Flash-Nextは条文の「AI Work Assistant」にあたる可能性がある。法務に確認する |
| 追加学習したモデルを配布する | 元のライセンスが引き継がれる前提で確認する |

売上10億ドルは、1ドル150円なら約1,500億円です。国内の大手企業にも、Mistral 5の条件に該当する会社があります。

## 実務での使い方

### 1. ライセンスの原文を開く

1. [Hugging Face](https://huggingface.co/)(AIモデルの配布サイト)で、**開発元の名前が付いたページ**を開く
2. モデル名の下にあるライセンスの表示を見る。`apache-2.0` か `mit` なら、標準のライセンス
3. **`other` と出ていたら、条件が付いている可能性が高い**。「Files and versions」タブから `LICENSE` または `LICENSE.md` を開く
4. 英語の条文で、次の語を検索する

| 検索する語 | 分かること |
|---|---|
| `revenue` | 売上の条件 |
| `monthly active users` | 利用者数の条件 |
| `affiliates` | グループ会社を含めて判定するか |
| `Model as a Service` | モデル提供事業の定義 |
| `internal use` | 社内利用や試用の例外 |
| `display` | 画面への表示義務 |
| `derivative` | 追加学習したモデルの扱い |

5. `USAGE_POLICY` など、別のファイルに利用規約がないかを見る。gpt-ossはApache 2.0だが、法令を守ることを求める利用規約が別に付いている

### 2. AIに条文を整理させる

そのまま貼り付けて使えます。結果は下調べとして扱い、判断の前に原文の該当箇所を必ず確認してください。

```
あなたは企業の法務担当者の下調べを手伝います。
次のライセンス条文を読み、下の表を日本語で埋めてください。

・各行に、根拠となる英語の原文を1文そのまま引用する
・条文に書かれていない項目は「記載なし」とする
・推測で補わない

| 項目 | 内容 | 原文の引用 |
|---|---|---|
| 商用利用の可否 | | |
| 売上・利用者数の条件(金額、期間、グループ会社を含むか) | | |
| 社内利用だけの場合の扱い | | |
| 試用・評価の例外 | | |
| 名称やロゴの表示義務 | | |
| 追加学習したモデルの扱い | | |
| 出力した文章・画像の扱い | | |
| 保証と責任 | | |

【自社の使い方】
年間売上(グループ合計): ◯億円
用途: (例: 社内の問い合わせ対応。社外には提供しない)

【ライセンス条文】
(ここに貼り付ける)
```

### 3. 採用の記録を残す

版が変わると条件も変わります。「どの版を、いつ、どの条件で使い始めたか」を残してください。

```
モデル名と版:
入手元のURL:
入手日:
ライセンス名と、保存した条文のファイル:
用途(社内利用 / 製品に組み込み / 外部に提供):
自社に関係する条件(売上・利用者数・表示):
確認した人と日付:
次に見直す時期(新しい版に替えるとき、売上や用途が変わったとき):
```

### 国内モデルの条件

| 提供元 | 例 | 条件 |
|---|---|---|
| 国立情報学研究所 | LLM-jp-4.2 8B | Apache 2.0。ただし研究開発用で、本番サービスでの直接利用は想定していないと説明 |
| Third Intelligence | edama-petit-0.1 | Apache 2.0 |
| Preferred Networks | PLaMo 3系 | 独自のPLaMo Community License(上の表) |
| SB Intuitions | Sarashina系 | 製品ごとに違う。文字読み取りのSarashina2.2-OCRはMIT、音声合成のSarashina2.2-TTSは商用利用できない |

国産だから自由に使えるとは限りません。海外のモデルをもとにした製品では、元のモデルの条件も確認してください。

## 注意点・よくある誤解

- **「社内で使うだけなら関係ない」は誤解**: Mistral 5とMistral Medium 3.5は、社内利用でも売上の条件が適用される。Mistral 5には短期の試用・評価を認める例外があるが、そのまま本番で使い始めると条件に触れる
- **同じシリーズでも条件が違う**: Qwenは、小型のQwen4-35B-A3BがApache 2.0、大型のQwen3.8-Maxは独自の条件。「Qwenは自由に使える」と覚えない
- **追加学習しても条件は消えない**: 上の独自ライセンスの多くは、手を加えたモデル(derivative works)も対象に含めている
- **出力の誤りや権利侵害は補償されない**: Apache 2.0、MITと上の独自ライセンスは、無保証で提供される。補償を重視する場合は、法人向けのクラウド契約と比べる
- **クラウド経由なら条件が変わる**: Mistral 5は、Mistralの公式サービスを通じて使う場合、ライセンスの売上条件の対象外になる。自社に置く必要がなければ、そのほうが早いこともある
- **解説記事だけで判断しない**: 金額の桁や対象の事業が、記事によって違うことがある。数字は必ず `LICENSE` で確かめる

## 最初の一歩

社内で使っている(または検討中の)公開モデルを1つ選び、Hugging Faceのページでライセンスの表示を見てください。`other` と出ていたら、`LICENSE` を開いて `revenue` を検索します。

## 関連トピック

- [ローカルLLMの基本(自社PC・サーバーで動かす生成AI)](local-llm-basics.md)
- [Hugging Faceの基本(AIモデル・データセットのハブ)](huggingface-basics.md)
- [量子化(モデル軽量化)の基本](quantization-basics.md)
- [生成AIの著作権リスク](../part04-risk-security/copyright-risks-in-generative-ai.md)
- [DeepSeekの基本](../part03-ai-chat-tools/deepseek-basics.md)

## 更新履歴

### 2027-01-02: 各社のライセンス原文をもとに全面改訂し、Mistral 5・GLM-5.4・Kimi K3系などを追加
- **内容**: 「社内利用でも対象になるか」で区分し直した比較表に差し替え。売上10億ドル超の企業は社内利用でも別契約が必要なMistral 5、審査の基準が100億ドルから10億ドルに下がったGLM-5.4、売上条件が付いたQwen3.8-Maxを追加。原文で検索する語の一覧、条文を整理させるプロンプト、採用記録のひな形を追加
- **出典**: [Mistral 5 Nanoのライセンス](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)、[Mistral Large 4のライセンス](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/blob/main/LICENSE)、[Mistral Medium 3.5のライセンス](https://huggingface.co/mistralai/Mistral-Medium-3.5-128B/blob/main/LICENSE)、[GLM-5.4のライセンス](https://huggingface.co/zai-org/GLM-5.4/blob/main/LICENSE)、[GLM-5.3のライセンス](https://huggingface.co/zai-org/GLM-5.3/blob/main/LICENSE)、[Kimi K3.1-Proのライセンス](https://huggingface.co/moonshotai/Kimi-K3.1-Pro/blob/main/LICENSE)、[Qwen3.8-2.4T-A95Bのライセンス](https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B/blob/main/LICENSE)、[Qwen3.8-Flash-Nextのライセンス](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE)、[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)、[DeepSeek-V4.1-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)、[Llama 4 Community License](https://www.llama.com/llama4/license/)、[gpt-ossの利用規約](https://huggingface.co/openai/gpt-oss-20b/blob/main/USAGE_POLICY)、[PLaMo Community Licenseの解説(窓の杜)](https://forest.watch.impress.co.jp/docs/news/2017742.html)、[Sarashina2.2-TTS](https://huggingface.co/sbintuitions/sarashina2.2-tts)、[llm-jp-4.2-8b-thinking](https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking)、[OSI: Open Source AI Definition 1.0](https://opensource.org/ai/open-source-ai-definition)、[PPC Land: Mistral 5のライセンス](https://ppc.land/mistral-5-is-free-to-run-until-revenue-passes-1bn/)

### 2026-09-07: 主要モデルのライセンス系統を全面的に最新化
- **内容**: 比較表を刷新し、Gemma 4(2026年4月)が独自ライセンス+禁止行為ポリシーからApache 2.0へ全面移行した経緯を追加。Qwen3系がApache 2.0中心(大型モデルの一部はQwen Community License/Tongyi Qianwen Licenseに残存)である点、DeepSeek V4がMIT継続である点、Mistral Large 3/Small 4がApache 2.0・Mistral Medium 3.5が収益閾値付きの修正MIT型である点を整理。新たにGLM(Zhipu AI/Z.ai。GLM-5.2はMIT、GLM-5.3は累計収益100億ドル超でセキュリティレビューを要する独自ライセンス)とKimi(Moonshot AI。K2系はMAU・収益閾値超で表示義務が生じる修正MIT型、K3は独自ライセンス)を比較表に追加。国内モデル(PFNのPLaMo、SB IntuitionsのSarashina、ELYZA、rinna、Sakana AI)のライセンス状況を新設の小表にまとめ、日本語モデルだから制約がないという誤解に注意喚起を追加。ライセンス本体とは別に付随する利用ポリシー(gpt-oss usage policy等)の存在にも言及
- **出典**: [Llama 4 Community License Agreement - Meta](https://www.llama.com/llama4/license/)、[Google Releases Gemma 4 Open Models Under Apache 2.0 License - Winbuzzer](https://winbuzzer.com/2026/04/03/google-releases-gemma-4-open-models-under-apache-20-license-xcxwbn/)、[Gemma 4's Real Breakthrough Isn't the Benchmarks - Medium](https://medium.com/@AdithyaGiridharan/gemma-4s-real-breakthrough-isn-t-the-benchmarks-google-just-handed-enterprises-something-worth-7d658e41427c)、[Mistral Versions - license terms per release - mungomash.com](https://mungomash.com/ai/mistral/versions/)、[Mistral AI Models 2026 Complete Guide - Serenities AI](https://serenitiesai.com/articles/mistral-ai-models-2026-complete-guide)、[Qwen Versions - license terms per release - mungomash.com](https://mungomash.com/ai/qwen/versions/)、[DeepSeek V4 Open Source: MIT License Explained (2026) - Framia](https://framia.converge.ai/page/en-US/news/deepseek-v4-open-source-mit-license)、[Z.ai's GLM-5.3 goes open weight, but its new license aims at hyperscalers - The New Stack](https://thenewstack.io/zai-glm-weights-license/)、[What "Open Weights" Lets You Do: The 2026 Model License Map - Vetted Consumer](https://vettedconsumer.com/what-open-weights-lets-you-do-the-2026-model-license-map-read-from-the-actual-texts/)、[OpenAI open-weight models (gpt-oss) - OpenAI Help Center](https://help.openai.com/en/articles/11870455-openai-open-weight-models-gpt-oss)、[pfnet/plamo-3-nict-8b-base - Hugging Face](https://huggingface.co/pfnet/plamo-3-nict-8b-base)、[sbintuitions/sarashina2.2-3b-instruct-v0.1 - Hugging Face](https://huggingface.co/sbintuitions/sarashina2.2-3b-instruct-v0.1)、[elyza/Llama-3-ELYZA-JP-8B - Hugging Face](https://huggingface.co/elyza/Llama-3-ELYZA-JP-8B)、[Local LLM Development by Japanese Companies - codenote.net](https://codenote.net/en/posts/japanese-local-llm-development-case-studies/)、[Open Source AI Deep Dive - Open Source Initiative](https://opensource.org/deepdive)

### 2026-07-25: 初版執筆
- **内容**: 「オープンウェイト」と「オープンソース」の定義の違い(OSIのOpen Source AI Definitionに基づく整理)、Apache 2.0/MIT/Llama Community License/Tongyi Qianwen License/Gemma利用規約の横並び比較表、商用利用時に法務・調達が確認すべき論点(再配布条件・派生モデルの扱い・利用者数閾値・生成物の著作権と責任範囲・商標命名規則)を整理。モデル別の詳細な早見表は既存の[ローカルLLMの基本](./local-llm-basics.md)に譲り、本ページでは重複させない方針を明記
- **出典**: [LLAMA 4 COMMUNITY LICENSE AGREEMENT - Meta](https://www.llama.com/llama4/license/)、[Meta Llama 3 and the 700M MAU Limit - WCR.LEGAL](https://wcr.legal/llama-3-license-700m-mau-limit/)、[You're Probably Breaking the Llama Community License](https://notes.victor.earth/youre-probably-breaking-the-llama-community-license/)、[Gemma Terms of Use - Google AI for Developers](https://ai.google.dev/gemma/terms)、[Gemma Prohibited Use Policy - Google AI for Developers](https://ai.google.dev/gemma/prohibited_use_policy)、[Google Gemma: The Hidden Risks of an "Almost Open" License - WCR.LEGAL](https://wcr.legal/google-gemma-license-risks/)、['Open' AI model licenses often carry concerning restrictions - TechCrunch](https://techcrunch.com/2025/03/14/open-ai-model-licenses-often-carry-concerning-restrictions/)、[What Is Open Source AI? A Practical 2026 Guide to OSAID - Moesif Blog](https://www.moesif.com/blog/technical/api-development/Open-Source-AI/)、[Open Weights vs Open Source: The Real Difference (2026) - GEO Toolbox](https://geotoolbox.ai/blog/open-weights-vs-open-source)、[Mistral Releases Apache 2.0 Open Source Leanstral 1.5 - Open Source For You](https://www.opensourceforu.com/2026/07/mistral-releases-apache-2-0-open-source-leanstral-1-5/)、[Mistral Versions - license terms per release - mungomash.com](https://mungomash.com/ai/mistral/versions/)、[Tongyi Qianwen LICENSE AGREEMENT - GitHub](https://github.com/QwenLM/Qwen/blob/main/Tongyi%20Qianwen%20LICENSE%20AGREEMENT)、[Open-Weight License Landscape 2026 - Presenc AI](https://presenc.ai/research/open-weight-license-landscape-2026)、[Open Source AI Versus Proprietary AI Models: Key Differences in Contract Terms and IP Risks - Hunton](https://www.hunton.com/insights/publications/open-source-ai-versus-proprietary-ai-models-key-differences-in-contract-terms-and-ip-risks-part-2)、[How AI Models Are Licensed: A Brief Guide for Founders and Product Managers - WCR.LEGAL](https://wcr.legal/ai-model-licensing-guide-for-founders/)、[OpenAI open-weight models (gpt-oss) - OpenAI Help Center](https://help.openai.com/en/articles/11870455-openai-open-weight-models-gpt-oss)、[Open Source AI Licenses [2026]: Apache 2.0 to RAIL Guide - QubitTool](https://qubittool.com/blog/open-source-ai-license-compliance-guide)
