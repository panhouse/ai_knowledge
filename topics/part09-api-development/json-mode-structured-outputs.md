---
title: "JSONモード・Structured Outputsの基本"
part: 9
chapter: 第2章 API活用実践
tags: [API, JSONモード, Structured Outputs, データ抽出, JSON Schema]
created: 2026-07-06
updated: 2026-12-28
---

# JSONモード・Structured Outputsの基本

## これは何か

LLM(大規模言語モデル)に「この問い合わせメールから会社名と希望金額を抜き出して」と頼むと、返ってくるのは「承知しました。会社名は◯◯株式会社、ご希望金額は120万円です。」のような自然文であることが多い。これをそのままスプレッドシートやDBに流し込みたい場合、開発者は「会社名は」の後ろの文字列を正規表現で抜き出す…といった処理を書くはめになる。しかしこの方法は、モデルが言い回しを変えたり前置きの一文を付けたり、項目の順番を変えたりするだけで簡単に崩れる、非常に脆いやり方である。

JSONモード(JSON mode)とStructured Outputs(構造化出力)は、この問題をAPI側の機能で解決する仕組みで、「モデルの最終回答そのものを、事前に決めたJSON形式に従わせる」機能である。プログラムがそのまま`json.loads()`のような処理で読み取れる出力を、安定して受け取れるようになる。

両者には重要な違いがある。**JSONモード**は「文法的に正しいJSON(カッコの対応や引用符の付け方が正しい)であること」しか保証しない古い世代の機能で、キー名や型が想定と違っていても、そのまま返ってくることがある。**Structured Outputs**は、開発者が渡したJSON Schema(「どんな構造のデータであるべきか」を定義する規格)に、キー名・型・必須項目・入れ子構造まで合わせる新しい世代の機能で、OpenAI・Google・Anthropicの主要APIすべてで使える。

ただし、**スキーマに必ず一致するとは限らない**。拒否や文字数の上限で途中で終わることがあるうえ、2026年12月21日に出たClaude Opus 5.6・Sonnet 5.6では、Anthropicが「スキーマ一致の保証」をやめた。どのAPIでも「正常に終わったかを確認してから読み取る」処理が必要になる。


## 仕組み・背景

### JSONモード(旧世代・ゆるい保証)

OpenAIが最初に提供した`response_format: {"type": "json_object"}`が代表例。モデルに「有効なJSONで返して」と指示し、出力の途中でJSONとして文法的に破綻しないよう軽く制約をかける仕組みで、プロンプト側でどんなキー・構造にすべきかを説明はできるが、**その説明に従うかどうかはモデルの精度に依存する**。キーを1つ忘れる、型を文字列と数値で揺らす、といった崩れが起こり得る。

### Structured Outputs(新世代・スキーマに合わせる)

渡されたJSON Schemaを「文法(grammar)」に変換し、モデルが次の1トークン(文字のかたまり)を選ぶたびに、文法に合わない候補を選べないようにする方式が広く使われてきた。「JSONで返して」とお願いするだけのJSONモードと違い、キーの欠落や型の不一致が起きにくい。値の内容が正しいかどうかは別の問題である。

2026年12月時点の3社の状況は次のとおり。

| 提供元 | 現在の推奨の使い方 | スキーマ一致の扱い |
|---|---|---|
| OpenAI | Responses APIの`text.format` | 拒否されず最後まで完了した出力は、スキーマに合う |
| Google(Gemini) | Interactions APIの`response_format`(2026年6月に正式提供。以前の`generateContent`は「旧来の方式」扱いだが引き続き使える) | 文法的に正しく、スキーマに沿ったJSONを返す。文字数の上限など、一部の条件は無視される |
| Anthropic(Claude) | Messages APIの`output_config.format` | **Opus 5.6・Sonnet 5.6からは保証なし**。まれに一致しない応答があり、停止理由で知らせる |

### Claude Opus 5.6・Sonnet 5.6で変わったこと(移行前に対応が必要)

Claude 5.5以前から5.6世代に切り替えるときは、モデル名を書き換えるだけでは足りない([Claude Platformの変更履歴](https://claude.com/changelog/structured-outputs-v2))。

- **新しい停止理由が増えた**: スキーマに合わせられなかった応答は、`stop_reason`(応答が終わった理由)が`schema_enforcement_failed`になる。**HTTPステータスは200のまま**なので、通信の成否だけを見る処理では見逃す
- **Amazon Bedrockでは動きが違う**: 同じ状況で400エラーが返る。直接APIとBedrockを併用しているなら、両方に備える
- **課金はされる**: 一致しなかった応答も料金の対象になる
- **ツールの引数も対象**: `strict: true`を付けたツール呼び出しも、保証の対象から外れた

公式が示す対処は、①その応答を捨てる(ツールも実行しない)、②同じリクエストを送り直す、③それでも失敗するなら、プロンプトとスキーマが同じ項目を求めているか確かめる、④解決しなければ記録して人に回す、の順である。SDK(公式の開発用部品)は自動では再送しない。

### Function Callingとの違い(重要な区別)

[Function Calling(Tool Calling)の基本](function-calling-basics.md)と混同されやすいが、両者は目的が異なる。

- **Function Calling**は、モデルに「外部のツール・関数を呼びたい」という意思表示をさせる仕組み。呼び出し先の関数を実際に実行するのは開発者側のコードであり、モデルの最終回答はその実行結果を踏まえた自然文になることが多い。
- **JSONモード/Structured Outputs**は、外部のツール実行を伴わない。モデルが返す最終回答そのものを、機械が読める形式に整えるための機能である。ツールを何も持たない1回のAPI呼び出しでも使える。

ただし実務上は重なる部分もある。契約書からの項目抽出のように「決まった形式でデータを取り出したい」だけの用途であれば、ツールを1つも定義せずJSONモード/Structured Outputsだけで済むことが多い。逆に、抜き出したデータをその場で別システムに書き込みたい(＝抜き出しと同時に外部処理を実行したい)場合はFunction Callingの方が自然である。またOpenAIのstrictモードやAnthropicのstrict tool useのように、**Function Callingの引数(arguments)自体にもJSON Schemaの厳密一致を適用する仕組み**があり、「ツールを呼びつつ、その引数の型もスキーマに合わせる」という組み合わせも可能になっている。

### データ形式としてのJSON

[AIが扱いやすいデータ形式](../part07-data-analysis/ai-friendly-data-formats.md)で触れたとおり、JSONは「API連携やDBとの受け渡しなど、機械的処理をさせたいとき」に向く形式である。本ページで扱うJSONモード/Structured Outputsは、その「AIの出力を機械処理しやすいJSONにする」という要求を、プロンプトでの工夫ではなくAPIの機能として実現する手段だと位置づけられる。

## 使いどころ・使い分け

| したいこと | 向いている手段 |
|---|---|
| 自由な文章で説明・要約・提案をさせたい(人がそのまま読む) | 通常のプロンプト(制約不要) |
| 文章から会社名・金額・日付などの項目を抜き出し、DBやスプレッドシートに登録したい | Structured Outputs(JSON Schemaで厳密に定義) |
| 問い合わせ内容を「バグ報告/機能要望/その他」のように定型カテゴリへ分類したい | Structured Outputs(`enum`で選択肢を固定) |
| 抜き出したデータを使って、その場で別のシステム操作(メール送信・DB更新など)まで実行させたい | Function Calling(実行系のツールとして登録) |
| とりあえず崩れにくいJSON文字列が返ればよく、キー構造の厳密さは求めない、または古いモデルしか使えない | JSON mode(レガシー。新規開発では基本的にStructured Outputsを優先) |
| 1回のやり取りで、モデルの「考え方」も含めて人に説明したい(思考過程を自然文で見せたい) | 通常のプロンプト。JSON化すると読みにくくなるため不向き |

判断基準はシンプルに「その回答を人がそのまま読むのか、プログラムが読み込んで次の処理に渡すのか」。後者であればJSONモード/Structured Outputsの出番になり、新規に組むなら基本的にStructured Outputsを選ぶ。

## 実務での使い方

### OpenAIのStructured Outputs(コピペ用の最小例)

OpenAIは、新規開発には**Responses API**(`/v1/responses`)を案内している。Structured Outputsを使うときは、`text.format`にJSON Schemaを渡す。以下は「数学の解き方をステップごとのJSONで返させる」最小例(2026年12月時点のドキュメントに基づく)。

```bash
curl https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-6.3-astra",
    "input": [
      { "role": "system", "content": "You are a helpful math tutor." },
      { "role": "user", "content": "8x + 7 = -23 を解いて" }
    ],
    "text": {
      "format": {
        "type": "json_schema",
        "name": "math_reasoning",
        "strict": true,
        "schema": {
          "type": "object",
          "properties": {
            "steps": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "explanation": { "type": "string" },
                  "output": { "type": "string" }
                },
                "required": ["explanation", "output"],
                "additionalProperties": false
              }
            },
            "final_answer": { "type": "string" }
          },
          "required": ["steps", "final_answer"],
          "additionalProperties": false
        }
      }
    }
  }'
```

旧来のChat Completions APIを使う場合は、`text.format`の代わりに`response_format: {"type": "json_schema", "json_schema": {"name", "schema", "strict": true}}`という一段深い入れ子構造になる(既存コードの多くはまだこちらの形)。

Python SDKでは、Pydanticモデルを渡すだけでスキーマを自動生成してくれる`client.responses.parse(text_format=YourPydanticModel)`(Chat Completions側は`client.chat.completions.parse(response_format=YourPydanticModel)`)というヘルパーが用意されており、生のJSON Schemaを手書きしなくても済む。

旧世代のJSONモードを使う場合は`"response_format": {"type": "json_object"}`(Chat Completions)を指定する(スキーマは渡せない。プロンプト側で構造を説明する必要があり、崩れる可能性も残る)。

### Claudeで「失敗を見逃さない」最小例(コピペ用・Python)

5.6世代で必要になった確認を入れた形。`stop_reason`が`end_turn`(正常終了)のときだけJSONを読み取る。

```python
import json
import anthropic

client = anthropic.Anthropic()
schema = {
    "type": "object",
    "properties": {
        "company": {"type": "string"},
        "budget_yen": {"type": ["integer", "null"]},
    },
    "required": ["company", "budget_yen"],
    "additionalProperties": False,
}

def extract(mail_text, retries=1):
    for _ in range(retries + 1):
        res = client.messages.create(
            model="claude-opus-5-6",
            max_tokens=2048,
            messages=[{"role": "user", "content": "会社名と希望金額を抜き出して:\n" + mail_text}],
            output_config={"format": {"type": "json_schema", "schema": schema}},
        )
        if res.stop_reason == "end_turn":
            texts = [b.text for b in res.content if b.type == "text"]
            return json.loads(texts[-1])
        if res.stop_reason != "schema_enforcement_failed":
            break  # 拒否・文字数超過などは送り直しても直らないことが多い
    return None  # 人の確認に回す
```

金額が書かれていないメールもあるため、`budget_yen`は「必須だが`null`でもよい」にしている。空の値を許さないと、モデルがもっともらしい数字を作ってしまうことがある。

### 各社での呼び方・パラメータの対応表(2026年12月時点)

| 項目 | OpenAI | Anthropic(Claude) | Google(Gemini) |
|---|---|---|---|
| Structured Outputsの指定 | Responses API: `text.format: {"type": "json_schema", "name", "schema", "strict": true}` / 従来のChat Completions: `response_format: {"type": "json_schema", "json_schema": {…}}` | `output_config.format: {"type": "json_schema", "schema": {…}}`(古い`output_format`は非推奨で、ベータ用のヘッダーがないとエラー) | Interactions API: `response_format: {"type": "text", "mime_type": "application/json", "schema": {…}}` / 従来の`generateContent`: `response_mime_type`+`response_schema`または`response_json_schema` |
| JSONモード(文法だけ保証) | `{"type": "json_object"}`。プロンプトにも「JSONで返して」と書く必要がある | 専用の指定はない | `generateContent`で`response_mime_type: "application/json"`だけを指定する |
| SDKの簡易ヘルパー | `client.responses.parse(text_format=YourModel)` | `client.messages.parse(output_format=YourModel)`(PythonのPydanticモデルを渡す) | PydanticやZodでスキーマを作り、受け取った後の検証にも使う |
| 任意の項目の書き方 | 全項目を`required`に入れ、値に`null`を許す | 同左を推奨(任意の項目は、入力に値があっても省かれることがある) | `["string", "null"]`のように`null`を許す |
| 想定外のキー | `additionalProperties: false`が必須 | `additionalProperties: false`が必須 | `additionalProperties`で指定できる |
| 正常終了の確認 | 応答の`status`と未完了の理由、`refusal`(拒否) | `stop_reason`が`end_turn`か | 応答の終了理由を確認し、アプリ側でも検証する |

どのAPIでも、安全上の理由で拒否された場合や、`max_tokens`(出力の上限)に達して途中で切れた場合は、スキーマに合わない。「HTTP 200=成功」と考えず、終了の理由を確かめてから読み取る。

### 業務での活用例

- **問い合わせメールの構造化**: 「会社名・氏名・希望プラン・緊急度」をJSON Schemaで定義し、受信メールの本文から一発でCRMに登録できる形に変換する
- **アンケート自由記述のタグ付け**: 自由記述の回答を、事前に決めた`enum`のカテゴリ(「価格」「機能」「サポート」等)に分類し、集計しやすい形で出力させる
- **レポートの定型フォーマット化**: 週次レポートの「達成事項・課題・次週の予定」を毎回同じJSON構造で出力させ、社内ダッシュボードに自動反映する
- **複数モデルの回答比較**: 複数のLLMに同じ評価項目のJSONを出力させ、スプレッドシート上で横並びに比較する

## 注意点・よくある誤解

- **Function Callingと同じものではない**: 前述のとおり、Function Callingは「外部ツールを呼ぶ意思表示」、JSONモード/Structured Outputsは「最終回答自体の整形」であり、役割が異なる。
- **「スキーマ一致は保証されている」という前提の古いコードに注意**: Claude 5.6世代では`schema_enforcement_failed`を処理していないと、空のデータや途中で切れたJSONが下流に流れる。モデルを切り替える前に、この停止理由が返ったときの動きをテストする。
- **スキーマが複雑すぎると精度が落ちる・遅くなる**: 深い入れ子構造や大量のプロパティを持つ巨大なスキーマを渡すと、モデルの出力品質が下がったり、初回リクエストでスキーマを内部の「文法」にコンパイルする分レイテンシが増えたりする(コンパイル結果は一定時間キャッシュされるプロバイダーもある)。1回の抽出で欲張らず、必要なら複数回のAPI呼び出しに分割する。
- **使えるJSON Schemaの書き方は会社ごとに違う**(2026年12月時点)。同じスキーマを使い回すとエラーになったり、条件が黙って無視されたりする。

  | 書き方 | OpenAI | Claude | Gemini |
  |---|---|---|---|
  | 数値の範囲(`minimum`・`maximum`) | 使える | 400エラー | 使える |
  | 文字数(`minLength`・`maxLength`) | 使える | 受け付けるが**守られない** | **無視される** |
  | 配列の件数(`minItems`・`maxItems`) | 使える | `minItems`の0か1だけ | 使える |
  | `allOf`(条件の合成) | 使えない | 条件つきで使える | **無視される** |
  | 再帰(自分自身を参照する構造) | 使える | 使えない | 任意の項目にするなどの工夫が必要 |

  無視される条件は、受け取った側のプログラムで確かめる。
- **構造が正しいことと、内容が正しいことは別問題**: スキーマに完全一致していても、値そのものが誤って抽出されている(ハルシネーション)可能性は残る。特に金額・日付・固有名詞などは、受け取り側のプログラムで型チェックだけでなく妥当性の検証(存在するIDか、金額が現実的な範囲か等)を必ず行う。「スキーマ一致=検証不要」という誤解は避ける。
- **モデルや提供経路によって動きが違う**: Claudeは直接API・Amazon Bedrock・Google Cloud・Microsoft Foundryのいずれでも使えるが、前述のとおり失敗時の返り方が違う。OpenAIも古いモデルではJSONモードしか使えない。使う予定のモデルと経路の組み合わせで、必ず試験をする。
- **旧世代JSONモードだけで運用するリスク**: スキーマを渡せない分、プロンプト側で構造を細かく指示しても、キーの欠落・型の揺れ・(まれに)出力が終わらず同じ文字を繰り返すような崩れが起こり得る。新規に構築するなら、対応モデルがあるかぎりStructured Outputsを優先する。

## 最初の一歩

すでに「文章から項目を抜き出す」プロンプトを運用しているなら、その出力形式をJSON Schemaとして書き出し、OpenAI(`text.format`または`response_format`)・Claude(`output_config.format`)・Gemini(`response_format`)いずれかに渡してみる。これまで正規表現でパースしていた処理を`json.loads()`に置き換えられるかを確認するのが最短の検証になる。すでにClaudeで運用中なら、5.6世代に切り替える前に`stop_reason`を確認しているかどうかをコードで調べる。

## 関連トピック

- [Function Calling(Tool Calling)の基本](function-calling-basics.md)
- [AIが扱いやすいデータ形式](../part07-data-analysis/ai-friendly-data-formats.md)
- [OpenAI APIの基本](openai-api-basics.md)
- [Anthropic API(Claude API)の基本](anthropic-api-basics.md)
- [Google Gemini APIの基本](google-gemini-api-basics.md)

## 更新履歴

### 2026-12-28: Claude 5.6世代で一致保証がなくなった点を反映し、対応表を全面更新
- **内容**: Claude Opus 5.6・Sonnet 5.6でスキーマ一致の保証がなくなり、停止理由 `schema_enforcement_failed` が追加された点と対処手順、Pythonの実例を追加。GeminiのInteractions API正式提供、OpenAIの現行モデルを反映し、使えるスキーマの書き方の3社比較表を新設。
- **出典**: [Structured outputs v2(Claude変更履歴)](https://claude.com/changelog/structured-outputs-v2)、[Troubleshooting structured outputs(Claude公式)](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting)、[Structured outputs schema rules(Claude公式)](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules)、[Structured model outputs(OpenAI公式)](https://developers.openai.com/api/docs/guides/structured-outputs)、[Structured outputs(Gemini API公式)](https://aistudio.google.com/docs/structured-output)、[Interactions API(Gemini API公式)](https://aistudio.google.com/docs/interactions)

### 2026-09-05: Anthropicパラメータ移行・OpenAI GPT-5.6・Gemini新API登場を反映して最新化
- **内容**: Anthropicの`output_config.format`移行状況を更新(Python SDK v1.0以降は旧`output_format`非対応、Bedrock経由はすでに新パラメータ必須)。厳密モードで使えるJSON Schemaキーワードの一覧をClaude・OpenAIとも具体的に明記。OpenAIの最新モデル世代がGPT-5.6(Sol/Terra/Luna)であること、旧JSONモードが公式に「レガシー」と位置付けられたことを追記。GoogleがOpenAIのResponses APIに相当する新しい「Interactions API」を2026年に導入し構造化出力の指定が`response_format`に一本化されつつあるが、安定運用には従来の`generateContent`(`response_schema`/`response_json_schema`)が引き続き推奨される点を追加。OpenAI/Claudeの拒否(`refusal`)・打ち切り(`max_tokens`)時の具体的なフィールド名を明確化。Anthropicの対応モデルにClaude Sonnet 5・Opus 5・最上位のFable 5.1/Mythos 5.1を反映
- **出典**: [Anthropic: Structured outputs (Claude Platform Docs)](https://platform.claude.com/docs/en/build-with-claude/structured-outputs), [Anthropic: Structured outputs with Anthropic Claude models (Gemini Enterprise Agent Platform Docs)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/structured-outputs), [Amazon Bedrock: Get validated JSON results from models](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-messages-structured-outputs.html), [Anthropic: Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5), [Anthropic: Claude Fable 5.1 and Claude Mythos 5.1](https://www.anthropic.com/claude-fable-and-mythos-5-1), [OpenAI: GPT-5.6](https://openai.com/index/gpt-5-6/), [Google AI for Developers: Structured outputs (Interactions API)](https://ai.google.dev/gemini-api/docs/interactions/structured-output), [Google AI for Developers: Migrating to the Interactions API](https://ai.google.dev/gemini-api/docs/migrate-to-interactions), [Google AI for Developers: Structured output (generateContent)](https://ai.google.dev/gemini-api/docs/structured-output)

### 2026-07-24: Anthropic GA化・OpenAI Responses API・Gemini最新状況を反映して最新化
- **内容**: Anthropic Structured Outputsが2025年11月ベータから2026年に一般提供(GA)へ移行し、ベータヘッダー不要・対応モデルがHaiku 4.5やSonnet 5等に拡大したことを反映。OpenAIはChat Completions APIの`response_format`に加え、新規開発で推奨されるResponses APIの`text.format`という現行の呼び出し方を追記し、コピペ用最小例を更新(モデル例も2026年7月時点の最新世代であるGPT-5.6系に更新)。Gemini`response_json_schema`が引き続きプレビュー状態であることを確認。各社の対応表・SDKヘルパー・strict tool useの記述を最新の呼称に合わせて整理
- **出典**: [Anthropic: Structured outputs (Claude Platform Docs)](https://platform.claude.com/docs/en/build-with-claude/structured-outputs), [Anthropic: Strict tool use (Claude Platform Docs)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use), [Anthropic Blog: Structured outputs on the Claude Developer Platform](https://claude.com/blog/structured-outputs-on-the-claude-developer-platform), [AWS: Structured outputs now available in Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/02/structured-outputs-available-amazon-bedrock/), [OpenAI: Migrate to the Responses API](https://platform.openai.com/docs/guides/migrate-to-responses), [OpenAI: Structured model outputs](https://developers.openai.com/api/docs/guides/structured-outputs), [OpenAI: Previewing GPT-5.6 Sol](https://openai.com/index/previewing-gpt-5-6-sol/), [OpenAI: GPT-5.6](https://openai.com/index/gpt-5-6/), [Google AI for Developers: Structured output (Gemini API)](https://ai.google.dev/gemini-api/docs/structured-output)

### 2026-07-06: 初版執筆
- **内容**: JSONモード(構文のみ保証)とStructured Outputs(スキーマ完全一致)の違い、制約付きデコーディングの仕組み、Function Callingとの役割の区別、OpenAI/Anthropic/Geminiのパラメータ対応表、OpenAIのコピペ用最小例(`response_format.json_schema.strict`)、各社のスキーマ制限・注意点を整理
- **出典**: [OpenAI: Structured model outputs](https://developers.openai.com/api/docs/guides/structured-outputs), [OpenAI: Introducing Structured Outputs in the API](https://openai.com/index/introducing-structured-outputs-in-the-api/), [Anthropic: Structured outputs (Claude Platform Docs)](https://platform.claude.com/docs/en/build-with-claude/structured-outputs), [Google AI for Developers: Structured output (Gemini API)](https://ai.google.dev/gemini-api/docs/structured-output), [Google Blog: Gemini API structured outputs (JSON Schema support)](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-structured-outputs/), [Firebase AI Logic: Generate structured output](https://firebase.google.com/docs/ai-logic/generate-structured-output)
