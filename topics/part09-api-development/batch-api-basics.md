---
title: "バッチ処理(Batch API)の基本"
part: 9
chapter: 第2章 API活用実践
tags: [Batch API, API, コスト削減, 非同期処理, JSONL, RAG, Mistral]
created: 2026-07-06
updated: 2026-12-30
---

# バッチ処理(Batch API)の基本

## これは何か

「過去の問い合わせ3万件を分類したい」「社内文書をすべて要約したい」。こうした大量の処理をAPIに1件ずつ送ると、時間あたりの回数制限にかかり、費用もかさむ。

Batch API(バッチAPI)は、大量の依頼をまとめて預け、**24時間以内を目安に処理してもらう代わりに、料金が半額になる**仕組みである。OpenAI・Anthropic・Google・Mistralがいずれも50%引きで提供している(2026年12月時点)。

## 仕組み・背景

流れは4社ともほぼ同じである。

1. **依頼をまとめる**: 1行に1件ずつ依頼を書いたファイル(JSONL形式)を作る。各行に、自分で決めた番号(`custom_id`)を付ける
2. **預ける**: ファイルや依頼の一覧をAPIに送る
3. **待つ**: 処理が終わったかをときどき確認する。Geminiでは、完了の通知を受け取る設定(Webhook)もできる
4. **受け取る**: 結果を取得し、番号で元のデータと突き合わせる

24時間は「目安」または「期限」であり、必ず終わる約束ではない。間に合わなかった依頼は期限切れになる。Anthropicは「ほとんどが1時間以内に終わる」と説明している。

## 使いどころ・使い分け

| 向いている | 向いていない |
|---|---|
| 夜のうちに、その日の問い合わせを分類する | 画面の前で人が答えを待っている |
| 蓄積した議事録・報告書をまとめて要約する | 1つの結果を見てから、次の依頼を決める |
| 商品説明文を数百点分つくる | 数十件以下で、準備の手間のほうが大きい |
| プロンプトやモデルを変えて、同じ課題集で採点する | 締め切りが数時間後に迫っている |
| [RAG](../part07-data-analysis/rag-basics.md)の準備で、大量の文書を検索用の数値に変換する | 保存期間を極力短くしたい機密データ |

### どれだけ安くなるか

問い合わせの要約を月1万件、1件あたり入力2,000・出力300トークン(文章を細かく分けた単位)とした場合の試算。考えた分のトークンは含めていない。

| モデル | 通常 | Batch |
|---|---|---|
| GPT-6.2 Sol / Claude Sonnet 5.6 | 約$70 | 約$35 |
| GPT-6 Luna / Claude Haiku 5.5 | 約$3.5 | 約$1.75 |

**軽いモデルに変えるほうが、Batchにするより節約の幅は大きい。** まず軽いモデルで足りるかを確かめ、そのうえでBatchを使う。

## 実務での使い方

### 提供元ごとの比較(2026年12月30日時点)

| 項目 | OpenAI | Anthropic | Google(Gemini) | Mistral |
|---|---|---|---|---|
| 割引 | 50% | 50% | 50% | 50% |
| 1回の上限 | 5万件、200MB | 10万件または256MB | ファイルで2GB、直接書き込みは20MB未満 | ファイルで100万件、直接書き込みは1万件未満 |
| 渡し方 | ファイル | APIの依頼に直接並べる | ファイル、または直接 | ファイル、または直接 |
| 期限 | 24時間 | 24時間 | 目安は24時間。48時間を超えると期限切れ | 公式ガイドに時間の記載なし |
| 期限切れのとき | 終わった分は受け取れる(課金あり) | 終わった分は受け取れる。未処理分は課金なし | **結果は残らない** | — |
| 結果の保存 | 既定で30日(1時間〜30日で指定可) | 作成から29日 | 公式ガイドに記載なし | 公式ガイドに記載なし |
| 1回に混ぜられるモデル | 1つだけ | 依頼ごとに変えられる | 1つだけ | 1つだけ |
| 画像生成 | できる | — | できる | — |

「—」は、このページでは確認していない、または該当しない項目。

Geminiでは、新しいInteractions APIがまだBatchに対応していない。以前の方式(`generateContent`)の書き方で依頼を作る。

**xAI(Grok)は50%引きではない。** 割引は20%で、対象もGrok 4.7・4.6・4.5などの一覧にあるモデルに限られる。

### 依頼の書き方

**OpenAI**(ファイルの1行。実際は改行しない)

```json
{"custom_id": "ticket-00001", "method": "POST", "url": "/v1/responses",
 "body": {"model": "gpt-6-luna",
  "instructions": "問い合わせを『苦情・質問・要望』のどれか1つに分類し、分類名だけを出力してください。",
  "input": "(問い合わせの本文)"}}
```

```python
from openai import OpenAI
client = OpenAI()

file = client.files.create(file=open("requests.jsonl", "rb"), purpose="batch")
batch = client.batches.create(
    input_file_id=file.id,
    endpoint="/v1/responses",
    completion_window="24h",
)
print(batch.id, batch.status)

# 後で確認する
batch = client.batches.retrieve(batch.id)
if batch.status == "completed" and batch.output_file_id:
    print(client.files.content(batch.output_file_id).text)
```

**Anthropic**

```python
import anthropic
client = anthropic.Anthropic()

batch = client.messages.batches.create(requests=[
    {
        "custom_id": "minutes-001",
        "params": {
            "model": "claude-haiku-5-5",
            "max_tokens": 500,
            "messages": [{"role": "user", "content": "次の議事録を3行で要約して: (本文)"}],
        },
    },
])
print(batch.id, batch.processing_status)

# processing_status が "ended" になったら受け取る
for r in client.messages.batches.results(batch.id):
    if r.result.type == "succeeded":
        print(r.custom_id, r.result.message.content)
    else:
        print(r.custom_id, "要再送:", r.result.type)
```

`custom_id`は、Anthropicでは英数字・ハイフン・下線だけの64文字以内。日本語や個人名を使わず、社内の管理番号を入れる。

### 失敗しない進め方

1. 実例を20件選び、通常のAPIで指示文を固める
2. 同じ20件をBatchに送り、書式の誤りがないかを確かめる
3. 200件ほどで費用を実測し、全体の金額を見積もる
4. 全件を、数千件ずつに分けて送る
5. 結果を番号で突き合わせ、失敗・期限切れの分だけを送り直す

2の手順を省かない。Anthropicでは書式の誤りが、**バッチ全体の処理が終わるまで分からない**。

### 発注・設計の確認表(コピペ用)

```
【バッチ処理の確認表】
対象: ○○(○件、1件あたり平均○字)
結果が必要な時刻: ○時(預けてから24時間以上あるか)
モデル: ○○(軽いモデルで試した結果: ○/20件合格)
費用の見積もり: ○ドル(200件の実測から計算)
番号の付け方: 社内の管理番号(個人名は入れない)
個人情報: 含む・含まない/提供元に結果が残る日数: ○日
失敗した分の再送: 自動・手動/担当: ○○
間に合わなかったときの代わりの手段: ○○
```

## 注意点・よくある誤解

- **並び順は当てにしない**: 結果は、送った順に返ってくるとは限らない。必ず`custom_id`で突き合わせる。
- **「終了」は「全件成功」ではない**: 処理が終わっても、一部は失敗や期限切れのことがある。件数を照合し、足りない分を送り直す。
- **途中で指示文を直せない**: 誤りに気づいたら、取り消して送り直す。すでに終わった分は、OpenAIでは課金される。
- **予算の上限を少し超えることがある**: Anthropicは、処理が並行して進むため、設定した上限をわずかに超える場合があると説明している。
- **長い共通の前置きは、キャッシュで安くする**: Anthropicでは、同じ前置きを使い回す割引(プロンプトキャッシュ)とBatchの割引が重なる。処理が5分を超えることが多いので、1時間保持の設定を使う。ただし必ず効くわけではなく、公式の説明では適用率は30〜98%と幅がある。
- **Claudeの長文出力の拡張は、最新モデルでは使えない**: 出力を30万トークンまで増やす試験機能は、Opus 5.5などには使えるが、Opus 5.6とSonnet 5.6では12.8万トークンを超える依頼が失敗する。
- **JSONの形を指定しても、確かめてから使う**: Claudeでは「成功」の結果でも、まれに指定した形と合わないことがある([JSONモード・Structured Outputsの基本](json-mode-structured-outputs.md))。
- **データが提供元に残る**: 結果は一定期間保存される。AnthropicのBatch APIは、データを保存しない契約(ゼロデータ保持)の対象外である。機密データを扱う前に、社内の担当に確認する。
- **回数制限は、通常のAPIと別枠**: 日中のチャットボットを圧迫しにくい。ただし、待ち行列に入れられる量にも上限があり、契約の段階によって違う。

## 最初の一歩

「急がないが、件数が多くて手が付いていない作業」を1つ選び、20件分を通常のAPIで試す。合格したら、同じ20件をBatchに送って結果を見比べる。

## 関連トピック

- [主要LLM APIの横断比較(OpenAI・Anthropic・Google)](llm-api-cross-tool-comparison.md)
- [OpenAI APIの基本](openai-api-basics.md)
- [Anthropic API(Claude API)の基本](anthropic-api-basics.md)
- [ストリーミング応答(Streaming)の基本](streaming-api-basics.md)
- [GAS(Google Apps Script)からのAI API連携](gas-ai-api-integration.md)
- [RAG(検索拡張生成)の基本](../part07-data-analysis/rag-basics.md)
- [生成AIのコスト管理・予算配分](../part12-business-practice/ai-cost-management-and-budgeting.md)

## 更新履歴

### 2026-12-30: 4社の現行仕様に合わせて全面改訂
- **内容**: 結果の保存期間の誤りを訂正(OpenAIは「自動削除なし」ではなく既定で30日)し、xAIの割引対象を更新。Geminiの48時間での期限切れ、Claude 5.6世代で長文出力の拡張が使えない点、費用の試算、現行モデルでのコード例、確認表を追加
- **出典**: [OpenAI: Batch API](https://developers.openai.com/api/docs/guides/batch)、[OpenAI: Pricing](https://developers.openai.com/api/docs/pricing)、[Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)、[Google: Batch API](https://aistudio.google.com/docs/batch-api)、[Google: Interactions API](https://aistudio.google.com/docs/interactions)、[Mistral: Batch](https://docs.mistral.ai/capabilities/batch/)、[xAI: Pricing](https://docs.grok.com/developers/pricing)

### 2026-09-09: Mistral Batch API・xAI Grokの割引実態を追記し、3社の上限・機能を2026年9月時点に最新化
- **内容**: 2026年5月に追加されたMistral AI Batch API(La Plateforme上の全モデル対象、割引約50%、1ジョブ最大100万件規模)を新規に1セクション追加し、比較表を4社比較に拡張。xAI(Grok)のBatch APIが旧モデルのみ約20%割引・最新の主力モデルGrok 4.6には割引なしという「バッチ=一律50%割引ではない」実態を「使いどころ」「注意点」に追記。OpenAIはバッチ作成自体の1時間あたり2,000件レート制限と埋め込み向け組織全体キュー上限(最大100万件)を追記。Anthropicはサーバー側ツールにAdvisor・Tool Searchが加わったことと、ベータヘッダー`output-300k-2026-03-24`によるバッチ限定の出力上限拡張(300kトークンまで)を追記。Google Gemini Batch APIは同時実行ジョブ数(最大100件)・ストレージ合計上限(最大20GB)を追記
- **出典**: [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)、[Mistral AI: Batch API](https://mistral.ai/news/batch-api/)、[xAI: API Pricing](https://docs.x.ai/developers/pricing)、[OpenAI Help Center: Batch API FAQ](https://help.openai.com/en/articles/9197833-batch-api-faq)、[OpenAI Developer Community: OpenAI file size limit and Batch API result files](https://community.openai.com/t/openai-file-size-limit-and-batch-api-result-files/897738)、[Google AI for Developers: Batch API](https://ai.google.dev/gemini-api/docs/batch-api)、[Google AI for Developers: Rate limits](https://ai.google.dev/gemini-api/docs/rate-limits)

### 2026-07-29: Google Gemini Batch APIの節を新設し、3社比較表・料金/上限を最新化
- **内容**: OpenAI Batch APIの対応エンドポイントを画像・動画生成系まで拡張して更新、結果ファイルの保存期間の違い(OpenAIは自動削除なし・Anthropicは29日・Gemini)を整理。Anthropic Message Batches APIは100,000件/256MB・50%割引・29日保存・全アクティブモデル対応・1時間キャッシュ推奨を再確認。Google Gemini Batch API(Batch Mode)を新規に1セクション追加し、インライン送信(20MB未満)とJSONLファイルアップロード(最大2GB)の2方式、埋め込みモデル対応、2026年6月に追加されたOpenAI SDK互換レイヤーを解説。比較表をOpenAI/Anthropic/Google Geminiの3社比較に拡張し、注意点にBatch専用レート制限・結果保存期間の違いを追記
- **出典**: [Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)、[OpenAI Developer Community: Batch API is now available](https://community.openai.com/t/batch-api-is-now-available/718416)、[OpenAI Help Center: Batch API FAQ](https://help.openai.com/en/articles/9197833-batch-api-faq)、[Google Developers Blog: Batch Mode in the Gemini API](https://developers.googleblog.com/scale-your-ai-workloads-batch-mode-gemini-api/)、[Google Developers Blog: Gemini Batch API now supports Embeddings and OpenAI Compatibility](https://developers.googleblog.com/en/gemini-batch-api-now-supports-embeddings-and-openai-compatibility/)、[Google AI for Developers: Batch API](https://ai.google.dev/gemini-api/docs/batch-api)

### 2026-07-06: 初版執筆
- **内容**: Batch APIの基本的な仕組み(JSONLでの一括送信・24時間以内の非同期処理・約50%の割引)、OpenAI Batch APIとAnthropic Message Batches APIの使い方と比較表、業務での使いどころ(サポートチケット分類・文書要約・RAG向け埋め込み生成・モデレーション)、注意点を整理
- **出典**: [OpenAI: Batch API](https://developers.openai.com/api/docs/guides/batch)、[OpenAI Developer Community: Batch API file size limit](https://community.openai.com/t/openai-file-size-limit-and-batch-api-result-files/897738)、[Anthropic: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)、[Google Developers Blog: Batch Mode in the Gemini API](https://developers.googleblog.com/scale-your-ai-workloads-batch-mode-gemini-api/)
