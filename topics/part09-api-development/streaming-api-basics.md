---
title: ストリーミング応答(Streaming)の基本
part: 9
chapter: 第2章 API活用実践
tags: [API, Streaming, SSE, レイテンシ, UX, Function Calling, Batch API]
created: 2026-08-19
updated: 2026-12-30
---

# ストリーミング応答(Streaming)の基本

## これは何か

ChatGPTやClaudeに質問すると、回答が一度に出るのではなく、少しずつ画面に流れてくる。この「できた分から順に表示する」仕組みがストリーミング(Streaming)である。APIで自社のチャットボットや業務アプリを作るときも、設定を1つ加えれば同じ表示にできる。

使わないと、AIが回答を作り終えるまで画面が止まって見える。長い回答ほど、利用者は「壊れたのでは」と感じやすい。

## 仕組み・背景

### 通常の呼び出しとの違い

通常の呼び出しは、AIが回答をすべて作り終えてから、まとめて1回で返す。ストリーミングは、作った分から細切れ(delta、差分)で送り続ける。

**短くなるのは「最初の文字が出るまでの時間」であり、作り終えるまでの時間は基本的に変わらない。** AIが速くなるわけではなく、待っている感覚が減る仕組みと考えるとよい。

### SSEという送り方

3社とも、SSE(Server-Sent Events)という方式を使う。サーバーから画面側へ、接続を開いたまま一方向にデータを送り続ける、Webの標準的な仕組みである。

送られてくるのは文字だけではない。「開始」「文字の断片」「ツールの呼び出し」「完了」「エラー」といった**イベント**(出来事の通知)が順に届く。プログラムは、イベントの種類を見て処理を分ける。

## 使いどころ・使い分け

「人がその場で読むか、プログラムが完成品を読むか」で決める。

| 場面 | 選ぶ方式 | 理由 |
|---|---|---|
| チャット画面、文章の下書き支援 | ストリーミング | 人が画面の前で待っている |
| 長い報告書の生成 | ストリーミング | 通信が途中で時間切れになるのを防げる |
| 分類・抽出の結果をJSONで受け取る | 通常の呼び出し | 途中のJSONは不完全で、使えない |
| 1つの依頼の中でツールを何度も使う | 通常でもよい。画面に進み具合を出すならストリーミング | ツールは、引数がそろうまで実行できない |
| 数百件以上をまとめて処理する | [Batch API](batch-api-basics.md) | 半額になる。ストリーミングとは併用できない |
| GASから呼び出す | 通常の呼び出し | `UrlFetchApp`は、応答を受け取り終えてから返す |
| 音声で会話する | [リアルタイム音声API](realtime-voice-api-basics.md) | 双方向の通信が必要 |

## 実務での使い方

### 3社の対応付け(2026年12月30日時点)

| 項目 | OpenAI(Responses API) | Anthropic(Claude) | Google(Gemini、Interactions API) |
|---|---|---|---|
| 有効にする方法 | `stream: true` | `stream: true`(SDKでは`messages.stream()`) | `stream: true`(直接呼ぶときはURLに`?alt=sse`も付ける) |
| 開始 | `response.created` | `message_start` | `interaction.created` |
| 文字の断片 | `response.output_text.delta` | `content_block_delta`(中身が`text_delta`) | `step.delta`(中身が`text`) |
| 正常な完了 | `response.completed` | `message_stop` | `interaction.completed` |
| 途中で終わった・失敗した | `response.incomplete`、`response.failed`、`error` | `error`。上限到達などは`message_delta`の`stop_reason`で分かる | `error` |
| 途中からの再開 | バックグラウンド実行の応答は、最後に受け取った位置から再開できる | 続きを書かせる依頼を送り直す(下記) | 最後に受け取ったイベントIDを指定して再開できる |

SDKは、各社が配っている呼び出し用の部品のこと。Geminiの以前の方式(`streamGenerateContent`)も引き続き使えるが、Googleは新しい開発にInteractions APIを勧めている。OpenAIの以前の方式(Chat Completions API)では、断片が`choices[0].delta.content`に入る。

### 最小のコード例(Python)

**OpenAI**

```python
from openai import OpenAI
client = OpenAI()

finished = False
stream = client.responses.create(
    model="gpt-6.2-sol",
    input="会議の開き方のコツを3つ教えて",
    stream=True,
)
for event in stream:
    if event.type == "response.output_text.delta":
        print(event.delta, end="", flush=True)
    elif event.type == "response.completed":
        finished = True
if not finished:
    print("\n(回答が途中で終わりました。もう一度お試しください)")
```

**Anthropic**

```python
import anthropic
client = anthropic.Anthropic()

with client.messages.stream(
    model="claude-sonnet-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "会議の開き方のコツを3つ教えて"}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
    message = stream.get_final_message()   # 完成した全文

if message.stop_reason != "end_turn":
    print("\n(終了理由:", message.stop_reason, ")")
```

**Google**

```python
from google import genai
client = genai.Client()

stream = client.interactions.create(
    model="gemini-helium",
    input="会議の開き方のコツを3つ教えて",
    stream=True,
)
for event in stream:
    if event.event_type == "step.delta" and event.delta.type == "text":
        print(event.delta.text, end="", flush=True)
```

GeminiのInteractions APIは、やり取りを既定で保存する(有料枠で55日、無料枠で1日)。残したくない場合は`store=false`を指定する。

### 画面には出さず、時間切れ対策だけに使う

長い出力を通常の呼び出しで待つと、データが来ない時間が続いて接続が切れることがある。ストリーミングなら断片が届き続けるので、切れにくい。

Anthropicの公式SDKは、出力の上限(`max_tokens`)を大きくした依頼に、ストリーミングを求める。文字を順に表示する必要がなければ、上の例の`for`の2行を消して`get_final_message()`だけを呼べばよい。通常の呼び出しと同じ形の結果が返る。

### 開発者に渡す要件メモ(コピペ用)

```
【チャット画面の表示要件】
- 回答はストリーミングで表示する
- 最初の文字が出るまで「考えています」と表示する
- 「正常な完了」のイベントを受け取るまでは、回答を仮のものとして扱う
- 途中で切れたら「回答が途中で終わりました」と表示し、再試行ボタンを出す
- 保存・メール送信・他システムへの連携は、完了後の全文だけを使う
- 停止ボタンを付ける
- 未知のイベントが届いても、エラーにせず読み飛ばす
```

## 注意点・よくある誤解

- **「ループが終わった=成功」ではない**: 通信が切れただけでも、受信の処理は静かに終わることがある。OpenAIの公式ガイドも、完了のイベントを受け取るまでは仮の文章として扱うよう求めている。
- **始まった後にもエラーは起きる**: 混雑によるエラーが、文章の途中で届くことがある。最初の応答が正常でも安心しない。
- **途中で切れたClaudeの回答は、続きの頼み方が変わった**: Claude 4.6以降のモデルでは、途中までの文章を「利用者の発言」に入れ、「続きから書いて」と頼む。AI側の発言の書きかけとして渡す以前の方法は、4.5以前のモデル向けである。JSONの形を指定した出力は続きから再開せず、捨てて最初からやり直す。
- **考えている間、画面が止まって見える**: Claude 4.7以降は、考えている内容を既定では送ってこない。要約の表示を指定しても、Opus 5.6とSonnet 5.6では考え終わってから届く。「考えています」という表示を自分で用意する。
- **ツールの引数は、そろってから実行する**: 引数は細切れで届く。Claudeの厳密な形式指定(strict)では、最後にまとめて届くことや、区切りの合図が来ないこともある。終了理由が`tool_use`だと確かめてから実行する。
- **不適切な内容の検査が難しくなる**: 検査が終わる前に、文章が利用者の目に触れる。OpenAIの検査スコアも、全文ができた後にしか届かない。社外向けの画面では、検査してから出す通常の呼び出しも検討する([出力検証の基本](../part04-risk-security/ai-output-validation-basics.md))。
- **自社サーバーが断片をため込むことがある**: APIは対応しているのに、画面にまとめて表示されるなら、間にある中継サーバーを疑う。nginxなら`proxy_buffering off;`を設定するか、応答に`X-Accel-Buffering: no`を付ける。
- **クラウド経由では形式が違うことがある**: Amazon Bedrockの`bedrock-runtime`という接続先は、通常のSSEの形では送ってこない。直接契約のコードをそのまま移せない。

## 最初の一歩

上のコード例のうち、契約している会社のものを1つ動かす。次に、途中でネットワークを切り、「回答が途中で終わりました」と表示されるかを確かめる。

## 関連トピック

- [主要LLM APIの横断比較(OpenAI・Anthropic・Google)](llm-api-cross-tool-comparison.md)
- [バッチ処理(Batch API)の基本](batch-api-basics.md)
- [リアルタイム音声API(ボイスエージェント構築)の基本](realtime-voice-api-basics.md)
- [Function Calling(Tool Calling)の基本](function-calling-basics.md)
- [JSONモード・Structured Outputsの基本](json-mode-structured-outputs.md)
- [GAS(Google Apps Script)からのAI API連携](gas-ai-api-integration.md)
- [生成AIの出力検証(出力側ガードレール)の基本](../part04-risk-security/ai-output-validation-basics.md)

## 更新履歴

### 2026-12-30: 3社の現行APIに合わせて全面改訂
- **内容**: コード例と対応表をOpenAI Responses API・Claude 5.6世代・Gemini Interactions APIに差し替え。途中で切れたときの見分け方と再開方法、考えている間の表示、内容検査の難しさ、開発者に渡す要件メモを追加
- **出典**: [OpenAI: Streaming API responses](https://developers.openai.com/api/docs/guides/streaming-responses)、[Anthropic: Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming)、[Google: Streaming interactions](https://aistudio.google.com/docs/streaming)、[Google: Interactions API](https://aistudio.google.com/docs/interactions)、[Google: Text generation](https://aistudio.google.com/docs/text-generation)、[nginx: ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)

### 2026-08-19: 初版執筆
- **内容**: ストリーミング応答(SSEベースの逐次出力)の仕組みと、非ストリーミング(同期呼び出し)との違い(TTFT改善であり合計時間や料金は変わらない点)を整理。OpenAI(Chat Completions/Responses API)・Anthropic(Claude API)・Google Gemini APIそれぞれのパラメータ名・SDK呼び出し方・イベント種別の対応表とコード例を作成。JSONモード/Structured Outputs・Function Callingとの相性、Batch APIとの併用不可、GASのUrlFetchAppが非対応であること、nginx等のプロキシバッファリング(`X-Accel-Buffering`)の落とし穴を注意点として追記
- **出典**: [OpenAI: Streaming API responses](https://developers.openai.com/api/docs/guides/streaming-responses)、[OpenAI: Chat Completions streaming events](https://developers.openai.com/api/reference/resources/chat/subresources/completions/streaming-events)、[OpenAI Cookbook: How to stream completions](https://cookbook.openai.com/examples/how_to_stream_completions)、[Anthropic: Streaming Messages](https://platform.claude.com/docs/en/build-with-claude/streaming)、[Google AI for Developers: Streaming interactions](https://ai.google.dev/gemini-api/docs/streaming)、[nginx: ngx_http_proxy_module (X-Accel-Buffering)](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)、[oneuptime: How to Configure Server-Sent Events Through Nginx](https://oneuptime.com/blog/post/2025-12-16-server-sent-events-nginx/view)
