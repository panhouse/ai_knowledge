---
title: "主要LLM APIの横断比較(OpenAI・Anthropic・Google)"
part: 9
chapter: 第1章 LLM APIの基礎
tags: [OpenAI API, Anthropic API, Gemini API, API比較, 認証, 料金, モデル選定]
created: 2026-07-30
updated: 2026-12-29
---

# 主要LLM APIの横断比較(OpenAI・Anthropic・Google)

## これは何か

社内システムや自動化ツールにAIを組み込むとき、「OpenAI・Anthropic(Claude)・Google(Gemini)のどれを使うか」「見積もりをどうそろえるか」で迷いやすい。3社のAPIは仕組みが似ているが、モデルの名前、単価の上がり方、呼び出し方は少しずつ違う。

このページは、3社を**同じ条件で並べて選ぶ**ためのものである。契約手順や機能の詳細は、[OpenAI](openai-api-basics.md)・[Anthropic](anthropic-api-basics.md)・[Google Gemini](google-gemini-api-basics.md)の各ページで扱う。

## 仕組み・背景

3社に共通する点は次のとおり。1社で覚えた考え方は、他社でもほぼ通用する。

- チャットアプリの月額契約とは別に、使った分だけ課金される
- トークン(文章を細かく分けた単位)の量で料金が決まり、出力の単価は入力より高い
- AIが答える前に考えた分も、出力として課金される
- 同じ前置きを使い回すと、入力の料金が大きく下がる(キャッシュ)
- 急がない処理をまとめて送ると、半額になる(Batch API)
- 外部の機能を呼び出す仕組み(Function Calling / Tool Use)と、Web検索の機能がある

違いが費用や手間に響くのは、**単価が上がる境目、無料枠、データの扱い、呼び出し方**の4つである。

## 使いどころ・使い分け

### まず外側の条件で絞る

性能を比べる前に、次の条件で候補を減らすと早い。

| 条件 | 候補 |
|---|---|
| 会社がすでに契約しているクラウドや、審査済みの提供元がある | その提供元で使えるモデル |
| 費用をかけずに試したい | Gemini API(一部のモデルに無料枠。ただし**入力がGoogleの製品改善に使われる**ので、業務データは入れない) |
| 10万トークンを超える長い資料を頻繁に読ませる | Claude(Opus・Sonnet)またはGemini。長文でも単価が変わらない |
| 使っているノーコードツールが特定の1社にしか対応していない | その1社 |
| 障害時に切り替えたい | 2社以上を契約し、同じ課題で動作を確かめておく |

### 次に、モデルを大きさでそろえて比べる

| 位置づけ | OpenAI | Anthropic | Google |
|---|---|---|---|
| 難しい課題向けの最上位 | GPT-6.3 Astra | Claude Fable 5.2 | Gemini 4 Carbon |
| 高度な分析・開発 | (AstraかSolで対応) | Claude Opus 5.6 | Gemini 4 Neon |
| 日常業務の主力 | GPT-6.2 Sol | Claude Sonnet 5.6 | Gemini Helium |
| 単純・大量の処理 | GPT-6 Luna | Claude Haiku 5.5 | Gemini 3.5 Flash-Lite |

これは価格と各社の説明をもとにした、このページでの整理である。同じ段でも性能が同じという意味ではない。OpenAIには、画像の読み取りや画面操作を安く行うGPT-6.1 Terraもある。

## 実務での使い方

### 料金の比較(2026年12月29日時点)

100万トークンあたりの米ドル。標準処理の単価。

| モデル(API ID) | 入力 | 出力 | キャッシュ読み取り | 単価が上がる条件 |
|---|---|---|---|---|
| GPT-6.3 Astra(`gpt-6.3-astra`) | 8 | 40 | 0.40 | 入力27.2万トークン超で入力2倍・出力1.5倍 |
| GPT-6.2 Sol(`gpt-6.2-sol`) | 2 | 10 | 0.10 | 同上 |
| GPT-6 Luna(`gpt-6-luna`) | 0.10 | 0.50 | 0.01 | 同上 |
| Claude Fable 5.2(`claude-fable-5-2`) | 8 | 40 | 0.20 | なし |
| Claude Opus 5.6(`claude-opus-5-6`) | 4 | 20 | 0.20 | なし |
| Claude Sonnet 5.6(`claude-sonnet-5-6`) | 2 | 10 | 0.10 | なし |
| Claude Haiku 5.5(`claude-haiku-5-5`) | 0.10 | 0.50 | 0.01 | 入力10万トークン超で入力・出力とも5倍 |
| Gemini 4 Carbon(`gemini-4-carbon`) | 4 | 20 | 0.20 | なし |
| Gemini 4 Neon(`gemini-4-neon`) | 3 | 15 | 0.15 | なし |
| Gemini Helium(`gemini-helium`) | 1.50 | 7.50 | 0.075 | なし |
| Gemini 3.5 Flash-Lite(`gemini-3.5-flash-lite`) | 0.30 | 2.50 | 0.03 | なし(キャッシュの保存に別料金) |

境目を超えると、超えた分だけでなく**その依頼全体**に高い単価がかかる。なお、Gemini 4系(Carbon・Neonなど)は、2027年1月12日からキャッシュの書き込みに入力単価の1.25倍がかかるようになる。

### 同じ業務で試算する

問い合わせの要約を月1万件、1件あたり入力2,000・出力300トークンとした場合。考えた分のトークンは含めていない。

| 段 | OpenAI | Anthropic | Google |
|---|---|---|---|
| 単純・大量 | Luna 約$3.5 | Haiku 約$3.5 | Flash-Lite 約$13.5 |
| 日常業務の主力 | Sol 約$70 | Sonnet 約$70 | Helium 約$52.5 |
| 最上位 | Astra 約$280 | Fable 約$280 | Carbon 約$140 |

この規模なら、提供元の違いよりも**段を1つ変える影響のほうがはるかに大きい**。まず軽いモデルで足りるかを確かめる。

ただし、同じ文章でもトークンの数え方は会社ごとに違う。Claudeは4.7以降のモデルで、旧モデルより約3割多く数える。試算は目安にとどめ、実際の文書を送って使用量を確かめる。

### そのほかの違い

| 項目 | OpenAI | Anthropic | Google |
|---|---|---|---|
| 管理画面 | platform.openai.com | platform.claude.com | aistudio.google.com |
| 認証の書き方 | `Authorization: Bearer <キー>` | `x-api-key: <キー>` | `x-goog-api-key: <キー>` |
| 版の指定 | 不要 | `anthropic-version`が必須 | URLに含まれる |
| 中心の呼び出し先 | `/v1/responses` | `/v1/messages` | `/v1beta/models/<モデル>:generateContent` |
| 一度に読める量 | 105万トークン | 100万トークン | 100万トークン(Helium・Neon・Carbon) |
| Web検索(1,000回あたり) | $10 | $10 | 月5,000件まで無料、以後$14(有料枠のみ) |
| まとめ処理 | 半額 | 半額 | 半額 |
| 無料で試す方法 | 条件つきの無料ティア | なし(最低$5の購入) | Helium・Flash-Liteなどに無料枠 |
| 月間の利用枠 | 購入累計で$500→$5,000→$200,000 | $500→$1,000→$200,000 | $250→$2,000→$20,000以上 |

利用枠は、実績に応じて自動で上がる。本番の開始日に大量に使う予定なら、早めに確認する。

### 同じ依頼を3社に送る例

```bash
# OpenAI
curl https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-6.2-sol", "input": "次の文を1行で要約して: ..."}'

# Anthropic
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{"model": "claude-sonnet-5-6", "max_tokens": 1024,
       "messages": [{"role": "user", "content": "次の文を1行で要約して: ..."}]}'

# Google
curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-helium:generateContent" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"contents": [{"parts": [{"text": "次の文を1行で要約して: ..."}]}]}'
```

### 選定の進め方

1. 外側の条件(契約・審査・データの扱い)で、候補を2社までに絞る
2. 実際の業務から20件を選び、正解を用意する
3. **各社の軽いモデルから試す**。合格しなければ1段上げる
4. 正解率・1件あたりの費用・応答の速さ・手直しの時間を記録する
5. 「正しく終わった1件あたりの費用」で決める

コピペで使える比較メモ:

```
【LLM API比較メモ】(確認日: ○年○月○日)
業務: 問い合わせの要約と分類(月○件)
課題集: 実例20件(普通12・例外5・答えてはいけないもの3)

| モデル | 合格数/20 | 1件の費用 | 平均の応答時間 | 手直しの時間 |
|---|---|---|---|---|

データの扱い: 学習への利用(有・無)/保存期間/処理される地域
決定: ○○  理由:
次に見直す日: ○年○月(モデルの終了予定も確認する)
```

## 注意点・よくある誤解

- **単価の安さが総額の安さになるとは限らない**: 考える量が多いモデルや、やり直しが多いモデルは、単価が低くても高くつく
- **無料枠に業務データを入れない**: Geminiの無料枠では、入力と出力がGoogleの製品改善に使われる。検証も、有料枠か架空のデータで行う
- **長文の境目は会社ごとに違う**: OpenAIは27.2万、Claude Haiku 5.5は10万トークン。長い資料は、必要な部分だけを送る
- **モデル名を直接書いた自動化は止まることがある**: 2027年1月14日にはOpenAIのGPT-4o・GPT-4.1系が終了する。Geminiでは、終了したモデルへの依頼が別のモデルに振り替えられ、単価が変わる場合がある
- **コードはそのまま使い回せない**: 認証・送る形・返ってくる形が違う。切り替える可能性があるなら、DifyやLangChainのような間に入る仕組みを使う
- **性能の順位表だけで決めない**: 数か月で入れ替わるうえ、自社の文書や言い回しでの結果とは一致しない
- **この表は数週間で古くなる**: 稟議の前に、各社の公式料金ページで確認する

## 最初の一歩

自社で自動化したい作業を1つ選び、実例を5件だけ用意して、GPT-6 Luna・Claude Haiku 5.5・Gemini 3.5 Flash-Liteで結果を見比べる。

## 関連トピック

- [OpenAI APIの基本](openai-api-basics.md)
- [Anthropic API(Claude API)の基本](anthropic-api-basics.md)
- [Google Gemini APIの基本](google-gemini-api-basics.md)
- [クラウド経由でLLM APIを使う方法](enterprise-cloud-llm-api-basics.md)
- [Function Calling(Tool Calling)の基本](function-calling-basics.md)
- [バッチ処理(Batch API)の基本](batch-api-basics.md)
- [生成AIのコスト管理・予算配分](../part12-business-practice/ai-cost-management-and-budgeting.md)

## 更新履歴

### 2026-12-29: 3社の現行モデルと料金に差し替え、同じ業務での試算を追加
- **内容**: OpenAIのGPT-6系、AnthropicのFable 5.2・Opus 5.6・Sonnet 5.6・Haiku 5.5、GoogleのGemini Helium・Gemini 4系に表とコード例を更新。単価が上がる境目の違い、月1万件の試算、選定の手順と比較メモを追加し、9月時点の旧モデル・旧価格の記述を削除
- **出典**: [Pricing | OpenAI](https://developers.openai.com/api/docs/pricing)、[Rate limits | OpenAI](https://developers.openai.com/api/docs/guides/rate-limits)、[Deprecations | OpenAI](https://developers.openai.com/api/docs/deprecations)、[Pricing | Claude Platform Docs](https://platform.claude.com/docs/en/about-claude/pricing)、[Pricing | Gemini API](https://aistudio.google.com/docs/pricing)

### 2026-09-14: 料金表・モデル一覧を2026年9月時点に最新化
- **内容**: OpenAI GPT-5.6(Sol/Terra/Luna)の価格改定(7月30日のTerra/Luna値下げ、8月21日のSol値下げ、27.2万トークン超の長文コンテキスト単価を明記)、AnthropicのClaude Sonnet 5導入価格の恒久化とClaude Fable 5.1(2026年9月1日リリース)の追加、Google Gemini 3.8 Flash/3.1 Pro Preview/3.1 Flash-Liteへの価格・モデルID更新とGrounding with Google Searchの具体的な料金($14/1,000件、月5,000件無料)を反映。3社のレート制限(利用枠)の昇格方式を比較する行を新設し、curlのモデルIDも最新のものに更新。注意点セクションに「長文コンテキストで単価が上がる境界」の実務上の注意を追加
- **出典**: [Claude Platform Docs: Pricing](https://platform.claude.com/docs/en/about-claude/pricing)、[Claude Platform Docs: Rate limits](https://platform.claude.com/docs/en/api/rate-limits)、[OpenAI API Pricing](https://developers.openai.com/api/docs/pricing)、[OpenAI: GPT-5.6 Sol model docs](https://developers.openai.com/api/docs/models/gpt-5.6-sol)、[OpenAI: Rate limits guide](https://developers.openai.com/api/docs/guides/rate-limits)、[Google AI for Developers: Gemini API Pricing](https://ai.google.dev/gemini-api/docs/pricing)、[Google AI for Developers: Gemini 3.1 Pro Preview](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-pro-preview)、[DeepMind: Gemini 3.8 Flash model card](https://deepmind.google/models/model-cards/gemini-3-8-flash/)、[emergent.sh: Anthropic Launches Claude Fable 5.1](https://emergent.sh/news/anthropic-launches-claude-fable-5-1)、[dev.to: OpenAI GPT-5.6 Pricing Update Cuts Terra and Luna Costs](https://dev.to/alifar/openai-gpt-56-pricing-update-cuts-terra-and-luna-costs-leaves-sol-unchanged-4ac7)

### 2026-07-30: 初版執筆
- **内容**: OpenAI・Anthropic・Google Gemini APIを認証方式・料金・コンテキストウィンドウ・キャッシュ・モデル命名の観点で横断比較する表と、認証まわりの最小コード例、選び方のフローチャートを新規執筆。2026年7月24日リリースのClaude Opus 5、同7月21日リリースのGemini 3.6 Flash/Gemini 3.5 Flash-Liteなど直近の変更を反映
- **出典**: [OpenAI: Previewing GPT-5.6 Sol](https://openai.com/index/previewing-gpt-5-6-sol/)、[OpenAI: GPT-5.6 announcement](https://openai.com/index/gpt-5-6/)、[Axios: Anthropic releases new model, Opus 5](https://www.axios.com/2026/07/24/anthropic-releases-new-model-opus-5)、[TechCrunch: Anthropic launches Opus 5](https://techcrunch.com/2026/07/24/anthropic-launches-opus-5/)、[Google Blog: Introducing Gemini 3.6 Flash, 3.5 Flash-Lite, and 3.5 Flash Cyber](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-6-flash-3-5-flash-lite-3-5-flash-cyber/)、[9to5Google: Google launches Gemini 3.6 Flash and 3.5 Flash-Lite](https://9to5google.com/2026/07/21/gemini-3-6-flash-launch/)、[BenchLM.ai: OpenAI API Pricing (July 2026)](https://benchlm.ai/openai/api-pricing)、[BenchLM.ai: Anthropic API Pricing (July 2026)](https://benchlm.ai/anthropic/api-pricing)、[BenchLM.ai: Gemini API Pricing (July 2026)](https://benchlm.ai/google/api-pricing)、[Claude Platform Docs: Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
