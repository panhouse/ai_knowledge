---
title: "Azure OpenAI Service・Amazon Bedrock経由でのLLM API利用の基本(直接契約との違い)"
part: 9
chapter: 第1章 LLM APIの基礎
tags: [Azure OpenAI Service, Amazon Bedrock, Microsoft Foundry, Vertex AI, 国内処理, エンタープライズ調達, データレジデンシー, IAM, LLM API]
created: 2026-08-31
updated: 2027-01-01
---

# Azure OpenAI Service・Amazon Bedrock経由でのLLM API利用の基本(直接契約との違い)

## これは何か

社内システムにAIを組み込みたいのに、「新しいベンダーとは契約できない」「データを国内から出せない」と止められることがある。そのときの選択肢が、**すでに契約しているクラウド(Azure・AWS・Google Cloud)を通して、GPTやClaude、Geminiを使う方法**である。

請求や権限管理を既存のクラウドにまとめられる。ただし、「クラウド経由なら国内で処理される」「データは保存されない」とは限らない。このページでは、どの入口を選ぶかと、契約前に確かめる点を整理する。

## 仕組み・背景

### 入口は3種類ある

同じモデルでも、「誰が動かしているか」で入口が分かれる。

| 入口 | 動かしている会社 | 請求 | 例 |
|---|---|---|---|
| 直接契約 | モデルの開発元 | 開発元から | OpenAI API、Claude API、Gemini API |
| クラウドが運用 | クラウド事業者 | クラウドの請求 | Azure OpenAI、Amazon Bedrock、Google CloudのGeminiとClaude(Google管理) |
| 請求だけクラウド | モデルの開発元 | クラウドの請求 | Claude Platform on AWS、Microsoft FoundryのClaude |

見落としやすいのが3つ目である。請求書はAWSやAzureから届くが、**データを処理する立場はAnthropicになる**。「AWSだけがデータを扱うこと」が審査の条件なら、Amazon Bedrockのほうを選ぶ。

### どのクラウドで、どの会社のモデルが使えるか(2027年1月1日時点)

| | GPT | Claude | Gemini |
|---|---|---|---|
| Microsoft Foundry(Azure) | ○ | ○ | × |
| Amazon Bedrock | ○ | ○ | × |
| Google Cloud(旧Vertex AI) | 公開モデルのgpt-ossのみ | ○ | ○ |

「GPTはAzureだけ」ではなくなった。BedrockでもGPT-6.3 Astra、GPT-6.2 Sol、GPT-6.1 Terra、GPT-6 Lunaが使える。

## 使いどころ・使い分け

### 判断の順番

1. **すでに契約しているクラウドがあるか**: あれば、そのクラウドの入口を第一候補にする。契約と請求を増やさずに済む
2. **国内で処理する必要があるか**: 必要なら、次の表で使えるモデルを先に確かめる。ここで候補が大きく減る
3. **データを一切残せないか**: 残せないなら、上位モデルの一部が候補から外れる(後述)
4. **必要な機能があるか**: Web検索、ファイルの預かり、まとめ処理などは、クラウド経由だと使えないことがある
5. どれにも当てはまらないなら、**直接契約が最も簡単**である。小さな検証のためだけにクラウド環境を作る必要はない

### 日本から使うとき、処理はどこで行われるか

東京リージョンを選んでも、処理が国内で終わるとは限らない。**「保存の場所」と「AIが計算する場所」は別**で、後者は配置の種類で決まる。

| クラウド | 国内で処理できるもの | 国外で処理される可能性があるもの |
|---|---|---|
| Amazon Bedrock | `jp.`で始まるIDを使うClaude Opus 5.5・Sonnet 5.5・Haiku 5.5(東京と大阪の間で処理) | 最新のClaude Opus 5.6・Sonnet 5.6と、GPT-6.2 Sol・GPT-6.3 Astra。東京から呼べるのは世界共通の`global.`だけ |
| Azure OpenAI | 東日本リージョン限定の従量課金の配置。公式の表で確認できるのはGPT-4oとGPT-4.1 miniなど旧世代 | GPT-6系。東日本から使えるのは「グローバル」か、アジア太平洋の範囲で処理する「データゾーン」 |
| Google Cloud | Gemini 3.8 Flash・3.5 Flashなど。**日本での処理には、容量の予約契約(Provisioned Throughput)が要る** | Gemini HeliumとGemini 4系。新しいClaudeも、選べるのは世界共通・米国・EU |

「国内処理が必須で、なるべく新しいモデル」という条件なら、2027年1月1日時点ではBedrockの`jp.`付きのClaudeが有力である。逆に、最新モデルを使うなら国外での処理を認めるかどうかを社内で決める必要がある。

## 実務での使い方

### 設定する場所の対応表

| 項目 | Azure OpenAI | Amazon Bedrock | Google Cloud |
|---|---|---|---|
| 管理画面 | ai.azure.com | AWSコンソールの「Amazon Bedrock」 | Google Cloudコンソールのモデル一覧(Model Garden) |
| モデルの指定 | 自分で付けた**デプロイ名** | `jp.`や`global.`が付いたモデルID | モデルID |
| 認証 | APIキー、または社員アカウントの仕組み(Microsoft Entra ID) | AWSの権限(IAM)、またはBedrockのAPIキー | Google Cloudの権限(IAM) |
| 使い始める手続き | リソースを作り、モデルを配置する。契約の段階によっては枠の申請が必要 | 最初の呼び出しで自動的に有効になる。Marketplaceの権限が必要 | 提携モデルは、モデルごとに有効にする |

Bedrockでは以前、「Model access」の画面でモデルを有効にする作業が必要だった。**現在、通常のリージョンではこの作業は不要**で、古い手順記事のとおりに進めると迷う。Claude Opus 4.7より前のモデルだけは、最初に利用目的の入力が求められる。

### 呼び出しの例

**Azure OpenAI**(日付つきの`api-version`は不要になった)

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://<リソース名>.openai.azure.com/openai/v1/",
    api_key="<Azureで取得したキー>",
)
response = client.responses.create(
    model="<自分で付けたデプロイ名>",
    input="次の文を1行で要約して: ...",
)
print(response.output_text)
```

**Amazon Bedrock**(国内で処理するClaude Sonnet 5.5)

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="ap-northeast-1")
response = client.converse(
    modelId="jp.anthropic.claude-sonnet-5-5",
    messages=[{"role": "user", "content": [{"text": "次の文を1行で要約して: ..."}]}],
)
```

**Google CloudのClaude**

```python
from anthropic import AnthropicVertex

client = AnthropicVertex(project_id="<プロジェクトID>", region="global")
message = client.messages.create(
    model="claude-sonnet-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "次の文を1行で要約して: ..."}],
)
```

### 料金の考え方(2027年1月1日時点)

| 条件 | 料金への影響 |
|---|---|
| 世界共通(グローバル)で使うClaude | BedrockとGoogle Cloudでは、地域を限定しない呼び出しに割増はない |
| 地域を限定して使うClaude | BedrockとGoogle Cloudは、地域限定が10%増し。FoundryとClaude Platform on AWSは、米国内限定が1.1倍 |
| BedrockのGPT(リージョン内限定) | GPT-6.2 Solは入力$2.20・出力$11。直接契約の標準($2・$10)より10%高い |
| 容量の予約 | 月額などの固定費がかかる。利用量が読めるまでは従量課金で始める |

(100万トークンあたりの米ドル。入力が長い依頼は単価が上がる)

**国内限定にすると、1割ほど高くなる**と見込んでおくとよい。このほか、閉域の接続やログの保存には、クラウド側の費用が別にかかる。

### データの保存: 上位モデルは「保存しない」設定では使えないことがある

Claude Opus 5.6やFable 5.2は、開発元が30日間のデータ保存を利用条件にしている。クラウド経由でも、この条件は変わらない。

| クラウド | Opus 5.6を使うための条件 |
|---|---|
| Amazon Bedrock | データ保存の設定を`aws_review`にする。入出力はAWSの中で保存・確認され、Anthropicには渡らない |
| Google Cloud | 「データ共有」を有効にする。**Anthropicが指示文と回答を見られるようになる** |
| Microsoft Foundry | Anthropicの設備で動く版だけが提供されている |

いずれも、審査を通れば「保存なし」で使える場合がある。Bedrockの保存設定は**リージョンごと**なので、東京で設定しても他のリージョンには反映されない。

### 情報システム部門に確認する質問票(コピペ用)

```
【クラウド経由でのAIモデル利用について】
用途: ○○(例: 問い合わせメールの要約。月○件)
扱うデータ: ○○(個人情報: 有・無/機密区分: ○○)

1. 契約中のクラウドと、追加の契約なしで使えるAIサービスはどれですか
2. AIの処理は国内に限る必要がありますか(保存場所だけでなく、計算する場所)
3. 入力と回答が最長30日保存されることは許容できますか
4. 保存された内容を、クラウド事業者または開発元が確認する可能性は許容できますか
5. 使ってよいモデルと、承認の手続きを教えてください
6. 月の上限額と、超えたときの連絡先を教えてください
```

## 注意点・よくある誤解

- **「東京リージョンを選んだから国内処理」ではない**: Bedrockの`global.`やAzureの「グローバル」は、国外で計算されることがある。IDと配置の種類を必ず見る
- **直接契約と同じ機能がそろうとは限らない**: BedrockやGoogle CloudのClaudeでは、ファイルの預かり、コード実行、まとめ処理(Anthropic独自のBatch API)などが使えない。BedrockのGPTでも、Proモードや画像生成の機能は使えない
- **AzureのClaudeは、中身がAnthropicの運用である**: Azureの設備で動く版と、Anthropicの設備で動く版を、配置のときに選ぶ。最新のOpus 5.6は後者だけである
- **Azureの`model`にはデプロイ名を書く**: 直接契約のサンプルをそのまま貼ると、モデルが見つからないというエラーになりやすい
- **新しいモデルほど、国内で使えるまでに時間がかかる**: Azureは「グローバル→データゾーン→地域限定」の順に提供し、地域限定の時期は約束していない
- **終了日はクラウドごとに違う**: 開発元のAPIで終了したモデルが、クラウドではしばらく残ることがある。逆もあるので、使っている入口の一覧で確かめる
- **この表は月単位で変わる**: 社内資料には「○年○月○日時点」と書き、契約前に公式の対応表を見直す

## 最初の一歩

上の質問票の1〜3だけを、情報システム部門に送る。「国内処理が必須か」「30日の保存を許容できるか」の答えが分かれば、使えるモデルはほぼ決まる。

## 関連トピック

- [主要LLM APIの横断比較(OpenAI・Anthropic・Google)](llm-api-cross-tool-comparison.md)
- [OpenAI APIの基本](openai-api-basics.md)
- [Anthropic API(Claude API)の基本](anthropic-api-basics.md)
- [Google Gemini APIの基本](google-gemini-api-basics.md)
- [個人情報保護の留意点](../part04-risk-security/personal-data-protection-risks-in-generative-ai.md)

## 更新履歴

### 2027-01-01: 現行モデルに合わせて全面改訂し、「日本から使うとどこで処理されるか」を追加
- **内容**: GPTがBedrockでも使えるようになった点、Bedrockのモデル有効化が自動になった点、Azureの呼び出し方の変更を反映。入口の3分類、国内処理の可否、上位モデルの30日保存の条件、情シス向けの質問票を追加。一次情報で確認できなかった「Azureは15〜40%割高」「反映が数週間〜数か月遅れる」などの記述は削除
- **出典**: [Foundry Models sold by Azure](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure)、[同・リージョン別の提供状況](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure-region-availability)、[同・配置の種類](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types)、[Azure OpenAI v1 API](https://learn.microsoft.com/en-us/azure/foundry/openai/api-version-lifecycle)、[Bedrock: モデルの利用開始](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html)、[Bedrock: OpenAIのモデル](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-openai.html)、[Bedrock: Claude Sonnet 5.5](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-sonnet-5-5.html)、[Bedrock: Claude Opus 5.6](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-6.html)、[Bedrock: データ保存](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)、[OpenAI: Amazon Bedrock](https://developers.openai.com/api/docs/guides/amazon-bedrock)、[Claude in Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock)、[Claude Platform on AWS](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws)、[Claude in Microsoft Foundry](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry)、[Claude on Google Cloud](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/google-managed)、[Google Cloud: データの所在](https://docs.cloud.google.com/gemini/platform/resources/data-residency)、[Claudeの料金](https://platform.claude.com/docs/en/about-claude/pricing)

### 2026-08-31: 初版執筆
- **内容**: Azure OpenAI Service・Amazon Bedrock・Google Vertex AI(Gemini Enterprise Agent Platform)経由でのLLM API利用と、OpenAI/Anthropic/Google直接契約との違いを整理。企業がクラウド経由を選ぶ理由(既存クラウド契約への一本化、データレジデンシー・SOC2/ISO/FedRAMP対応、IAM統合)、認証方式(Azureキー/Entra ID+デプロイ名、Bedrock IAM+モデルID、Vertex AIプロジェクト/リージョン)の違い、Azure OpenAI Serviceのリソース作成〜モデルデプロイの画面手順、料金の同一性・非同一性(Bedrock ClaudeはAnthropic直接APIと同額、Azureは周辺コストで15〜40%程度割高になりうる、Vertex AIのClaudeはリージョン指定で約10%割増)、新モデル反映タイミングの違い(Azureは数週間〜数か月遅れが常態化、AnthropicはBedrock/Vertex AIとほぼ同時公開の方針)を新規執筆
- **出典**: [Microsoft Learn: Endpoints for Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/endpoints)、[Microsoft Learn: Create and deploy an Azure OpenAI resource](https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/create-resource)、[Microsoft Learn: Limited access to Azure OpenAI in Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/limited-access)、[Azure Blog: GPT-5.6 now available in Microsoft Foundry](https://azure.microsoft.com/en-us/blog/gpt-5-6-now-available-in-microsoft-foundry/)、[CloudZero: Azure OpenAI pricing in 2026](https://www.cloudzero.com/blog/azure-openai-pricing/)、[AWS: Claude Opus 5 is now available on AWS](https://aws.amazon.com/about-aws/whats-new/2026/07/claude-opus-5-aws/)、[AWS Blog: Introducing Claude Opus 5 on AWS](https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-on-aws-anthropics-most-capable-opus-model/)、[AWS Security Blog: Simplified model access in Amazon Bedrock](https://aws.amazon.com/blogs/security/simplified-amazon-bedrock-model-access/)、[Anthropic: Claude in Amazon Bedrock approved for FedRAMP High and DoD IL4/5](https://www.anthropic.com/news/claude-in-amazon-bedrock-fedramp-high)、[Claude Platform Docs: Claude on Google Cloud (Vertex AI)](https://platform.claude.com/docs/en/build-with-claude/claude-on-vertex-ai)、[Google Cloud: Try Claude on Agent Platform's Model Garden](https://cloud.google.com/products/model-garden/claude)、[Hikari's Notebook: Comparing Anthropic API and AWS Bedrock Pricing](https://www.hikari-dev.com/en/blog/2026/03/30/anthropic-api-vs-bedrock-price/)、[EPC Group: Azure OpenAI vs OpenAI API: Enterprise Comparison 2026](https://www.epcgroup.net/blog/azure-openai-vs-openai-api-enterprise-comparison-2026)、[Reintech: OpenAI API vs Azure OpenAI vs AWS Bedrock: Enterprise LLM Comparison 2026](https://reintech.io/blog/openai-api-vs-azure-openai-vs-aws-bedrock-enterprise-llm-comparison-2026)
- **注記**: モデル世代・料金・提供リージョンは変更が非常に頻繁なため、本文の数値は目安として扱い、導入時は必ずMicrosoft Learn(learn.microsoft.com)・AWS公式ドキュメント(docs.aws.amazon.com)・Google Cloud公式ドキュメント(docs.cloud.google.com)・Anthropic公式ページ(platform.claude.com)で最新状況を確認すること
