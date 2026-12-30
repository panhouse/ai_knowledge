---
title: リアルタイム音声API(ボイスエージェント構築)の基本
part: 9
chapter: 第2章 API活用実践
tags: [GPT-Live, Realtime API, Gemini Live API, ElevenLabs, ボイスエージェント, IVR, 音声AI]
created: 2026-07-25
updated: 2026-12-30
---

# リアルタイム音声API(ボイスエージェント構築)の基本

## これは何か

「電話の一次受付をAIに任せたい」「接客の練習相手をAIにさせたい」。こうした要望は、[ChatGPTの音声モード](../part03-ai-chat-tools/chatgpt-voice-mode-feature.md)のような完成品のアプリでは実現できない。自社の電話やアプリの中に、声で会話するAIを組み込む必要がある。

リアルタイム音声APIは、そのための開発者向けの仕組みである。OpenAIの「GPT-Live」「Realtime API」、Googleの「Gemini Live」などがある。このページは、作る側の視点で、選び方・費用・進め方を扱う。

## 仕組み・背景

声で会話するAIの作り方は、大きく3つに分かれる。

| 方式 | 仕組み | 長所 | 短所 |
|---|---|---|---|
| **つなぎ合わせ型** | 音声を文字にする→文章のAIが答える→文字を声にする、の3段階 | 途中の文章を記録・検査できる。部品ごとに入れ替えられる | 段階が多く、返事が遅れやすい |
| **交互に話す型** | 1つのAIが音声を直接聞き、音声で答える | 返事が速く、声の調子も伝わる。作りが単純 | 答える前に内容を検査しにくい |
| **同時に話す型**(全二重) | 話しながら聞き続ける。調べ物や手続きは、裏側の別のAIに任せる | 待ち時間も会話が途切れない。相づちや割り込みが自然 | 裏側のAIの費用が別にかかる。新しく、実績が少ない |

2026年に「同時に話す型」が加わった。OpenAIのGPT-Liveと、GoogleのGemini Live Duplex 1がこれに当たる。OpenAIは、新しく会話アプリを作るならGPT-Liveから始めるよう勧めている。

どの方式でも、相手が話し始めたことを検知してAIが話すのをやめる「割り込み」に対応できる。

## 使いどころ・使い分け

### そもそもリアルタイム音声が必要か

| やりたいこと | 向いている手段 |
|---|---|
| 電話の一次受付、予約の変更、社内の問い合わせ窓口 | リアルタイム音声API |
| 接客・商談の練習相手 | リアルタイム音声API。社内だけで使うなら、完成品アプリの音声モードで足りることも多い |
| 会議の録音を議事録にする | 録音ファイルの文字起こし([会議・議事録AI](../part08-specialized-ai-tools/meeting-minutes-ai-basics.md)) |
| 会議中の字幕・通訳 | 文字起こし・翻訳専用のモデル |
| よくある質問に答える | 文字のチャットボット。安く、内容も確かめやすい |

### どの方式を選ぶか

- **答える前に内容を検査したい、会話の記録を正確に残したい** → つなぎ合わせ型
- **すでに文章で答えるAIがあり、声の窓口を足したい** → GPT-Live、またはつなぎ合わせ型
- **1つのAIに、会話も簡単な照会も任せたい** → 交互に話す型
- **開発の人手が少なく、電話の窓口を早く試したい** → ElevenAgentsのような、画面で設定するサービス

## 実務での使い方

### 主要サービスの比較(2026年12月30日時点)

| 項目 | OpenAI GPT-Live | OpenAI Realtime API | Google Gemini Live | ElevenLabs ElevenAgents |
|---|---|---|---|---|
| 方式 | 同時に話す | 交互に話す | 交互に話す(Live 1、4 Live)/同時に話す(Duplex 1) | つなぎ合わせ(会話のAIを選べる) |
| 主なモデル | `gpt-live-1.2`、`gpt-live-1.1` | `gpt-realtime-2.1`、同`-mini` | `gemini-live-1`、`gemini-4-live`、`gemini-live-duplex-1` | 他社のモデルから選択 |
| 料金の単位 | 接続時間 | トークン(音声の長さと、会話の履歴の量) | トークン。Duplex 1は接続時間 | 月額+超過分は1分単位 |
| 料金 | 会話中$0.05/分、待機$0.02/分。裏側のAIは別 | 入力$32・出力$64(100万トークン)。miniは$10・$20 | 入力約$0.005/分・出力約$0.018/分。Duplex 1は$0.09/分 | 月$0〜$990に通話時間込み。超過$0.08/分。AIのモデル代は別 |
| つなぎ方 | ブラウザ(WebRTC)、サーバー(WebSocket)、電話(SIP) | 同じ | WebRTC、WebSocket。Duplex 1は対応する連携サービスが少ない | 電話会社と連携 |
| 無料枠 | — | — | あり。ただし**入力がGoogleの製品改善に使われることがある** | 月15分 |

- WebRTCはブラウザ同士の通話に使われる方式、SIPは電話をネットワークでつなぐ方式のこと
- Gemini Live Duplex 1は英語向けに調整されており、公式に「他の言語では品質が変わりうる」とされている。日本語の窓口なら、まずLive 1か4 Liveを試す
- Anthropicの公式ドキュメントの一覧には、音声を直接やり取りするAPIは見当たらない。Claudeを使うなら、つなぎ合わせ型で「答えるAI」の部分に入れる

文字起こしと翻訳だけなら、専用のモデルのほうが安く単純である。

| 用途 | OpenAI | Google |
|---|---|---|
| その場の文字起こし | `gpt-live-transcribe` $0.017/分 | `gemini-transcribe-live-1` |
| その場の通訳 | `gpt-realtime-translate` $0.034/分 | `gemini-4-live-translate` 約$0.037/分 |
| 録音ファイルの文字起こし | `gpt-transcribe` $0.0045/分 | — |

### 費用の見積もり方

月1,000件、1件3分の電話(合計3,000分)で、GPT-Liveを使う場合。

- 声の部分: 3,000分×$0.05=**$150**
- 別にかかるもの: 裏側で考えるAI、電話回線、録音の保管、監視

トークンで課金されるRealtime APIでは、返事のたびに会話の履歴全体を読み直す。**通話が長いほど、1分あたりの費用も上がる。** 3分の通話の実測値を、15分の通話にそのまま当てはめない。

接続時間で課金される方式では、**黙っている時間も料金がかかる**。会話が終わったら確実に切る設計にする。

### 電話窓口を試すときの進め方

1. **用件を1つに絞る**: 「営業時間の案内」「予約の確認」など、間違えても取り返しがつくものから始める
2. **引き継ぎ先を先に決める**: 人につなぐ条件、つなぐ番号、夜間の扱いを決める。OpenAIの電話接続には、通話を人へ転送する機能がある
3. **指示文を書く**: 下の例を土台にする
4. **社内の電話で30件試す**: 騒音のある場所、早口、地名、聞き返しを必ず含める
5. **時間帯や番号を限って公開する**: 最初は夜間だけ、特定の番号だけにする
6. **毎週、記録を聞き直す**: 取り違え、無言、引き継ぎの失敗を数える

### コピペで使える指示文(電話の一次受付)

```
あなたは○○株式会社の電話受付を担当するAIです。

【最初に言うこと】
「お電話ありがとうございます。○○株式会社です。AIが受け付けています。ご用件をお話しください。」

【できること】
- 営業時間と場所の案内
- 予約の確認(予約番号と氏名を聞く)

【話し方】
- 1回の発言は2文まで。質問は1つずつ
- 番号・日付・氏名は、必ず復唱して「よろしいですか」と確認する
- 聞き取れなければ、推測せずに聞き返す。2回聞き取れなければ担当者につなぐ

【担当者につなぐ条件】
- 「人と話したい」と言われた
- 苦情、解約、支払い、けが・事故の話が出た
- できることの一覧にない用件だった

【してはいけないこと】
- 値引き・返金・納期の約束
- 確認できていない情報の案内
- 電話番号や住所など、本人以外に伝えてはいけない情報の読み上げ
```

## 注意点・よくある誤解

- **通話の長さに上限がある**: OpenAIのGPT-Liveを電話で使う場合、1回の通話は最長2時間、呼び出しは3分まで。Geminiは、音声だけなら標準で15分までで、延ばすには会話を圧縮する設定が要る。
- **つなぎ直しを前提に作る**: Geminiの接続は、約60分で一度切れる。会話を引き継ぐ設定を入れておく。
- **APIキーをアプリやブラウザに入れない**: 自社のサーバーで短時間だけ使える鍵を発行し、それを渡す。OpenAIにもGoogleにも仕組みがある。
- **GPT-LiveとRealtime APIは、入れ替えるだけでは動かない**: つなぎ方もデータの形も違う。Realtime APIで作った窓口を移すときは、公式の移行ガイドに沿って作り直す。
- **「対応言語70以上」は、日本語の品質を保証しない**: 自社の商品名、地名、人名で必ず試す。
- **大事な内容は、声だけで決めない**: 金額・日時・契約の内容は、SMSやメールで文面を送って確認してもらう。
- **AIであることを最初に伝える**: 録音するなら、それも伝える。声や会話の内容は個人情報になりうる([個人情報保護の留意点](../part04-risk-security/personal-data-protection-risks-in-generative-ai.md))。
- **手続きは、サーバー側で確かめてから実行する**: 予約の取り消しなどは、AIの判断だけで通さない。本人確認と権限の確認を自社のプログラムで行う([Function Calling](function-calling-basics.md))。

## 最初の一歩

電話の記録を1週間分見て、最も多く、かつ間違えても困らない用件を1つ選ぶ。その用件だけで指示文を作り、社内の5人に話しかけてもらう。

## 関連トピック

- [OpenAI APIの基本](openai-api-basics.md)
- [Google Gemini APIの基本](google-gemini-api-basics.md)
- [Function Calling(Tool Calling)の基本](function-calling-basics.md)
- [ストリーミング応答(Streaming)の基本](streaming-api-basics.md)
- [ChatGPTの音声会話機能(ChatGPT Voice/GPT-Live)](../part03-ai-chat-tools/chatgpt-voice-mode-feature.md)
- [会議・議事録AIの基本](../part08-specialized-ai-tools/meeting-minutes-ai-basics.md)
- [旅客輸送業界における生成AI活用事例](../part14-industry-cases/passenger-transport-ai-use-cases.md)(電話配車の受付)

## 更新履歴

### 2026-12-30: 「同時に話す型」の登場に合わせて全面改訂
- **内容**: GPT-LiveとGemini Live Duplex 1を加えて3つの方式に整理し、モデル・料金の比較表を公式の現行値に差し替え。費用の見積もり方、通話時間の上限、電話受付の指示文を追加。第三者記事をもとにした遅延の数値は削除
- **出典**: [OpenAI: Audio and voice](https://developers.openai.com/api/docs/guides/audio)、[OpenAI: Voice agents](https://developers.openai.com/api/docs/guides/voice-agents)、[OpenAI: Cost optimization](https://developers.openai.com/api/docs/guides/voice-latency-cost)、[OpenAI: Telephony and SIP](https://developers.openai.com/api/docs/guides/voice-sip)、[OpenAI: Pricing](https://developers.openai.com/api/docs/pricing)、[Google: Live API](https://aistudio.google.com/docs/live-api)、[Google: Session management](https://aistudio.google.com/docs/live-api/session-management)、[Google: Pricing](https://aistudio.google.com/docs/pricing)、[ElevenLabs: Agents pricing](https://elevenlabs.io/pricing/agents)、[Anthropic: ドキュメント一覧](https://platform.claude.com/llms.txt)

### 2026-09-05: 主要3製品の最新モデル・料金・機能を更新
- **内容**: OpenAI Realtime APIをgpt-realtime-2.1/2.1-mini(ネイティブSIPコネクタGA、MCP対応、翻訳・書き起こし特化モデル追加)に、Google Gemini Live APIをGemini 3.1 Flash Live(90言語以上、映像入力対応、Vertex AIでGA)に更新。ElevenLabsは「ElevenAgents」への名称変更と月額プラン別のバンドル分数を反映。料金の考え方に音声出力単価・プロンプトキャッシュの影響を追記し、Anthropicが2026年9月時点でも開発者向けリアルタイム音声APIを提供していない旨を補足
- **出典**: [Introducing gpt-realtime and Realtime API updates for production voice agents | OpenAI](https://openai.com/index/introducing-gpt-realtime/)、[New Realtime models on the API: gpt-realtime-2.1 and gpt-realtime-2.1-mini | OpenAI Developer Community](https://community.openai.com/t/new-realtime-models-on-the-api-gpt-realtime-2-1-and-gpt-realtime-2-1-mini/1385896)、[OpenAI Realtime API Cuts Voice Agent Latency 25%, Adds Reasoning Mini Model | Tech Times](https://www.techtimes.com/articles/319860/20260707/openai-realtime-api-cuts-voice-agent-latency-25-adds-reasoning-mini-model.htm)、[Realtime API with SIP | OpenAI API](https://developers.openai.com/api/docs/guides/realtime-sip)、[Connect the OpenAI Realtime SIP Connector with Twilio Elastic SIP Trunking | Twilio](https://www.twilio.com/en-us/blog/developers/tutorials/product/openai-realtime-api-elastic-sip-trunking)、[OpenAI Realtime API Pricing in 2026: Real-World Data From 4,000 Measured Sessions | HackerNoon](https://hackernoon.com/openai-realtime-api-pricing-in-2026-real-world-data-from-4000-measured-sessions)、[Gemini 3.1 Flash Live: Google's latest AI audio model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-flash-live/)、[Gemini 3.1 Flash Live Preview — Pricing, Providers & Benchmarks | LLM Gateway](https://llmgateway.io/models/gemini-3.1-flash-live-preview)、[How to use Gemini Live API Native Audio in Vertex AI | Google Cloud Blog](https://cloud.google.com/blog/topics/developers-practitioners/how-to-use-gemini-live-api-native-audio-in-vertex-ai)、[Live API capabilities guide | Gemini API | Google AI for Developers](https://ai.google.dev/gemini-api/docs/live-api/capabilities)、[Tool use with Live API | Gemini API | Google AI for Developers](https://ai.google.dev/gemini-api/docs/live-api/tools)、[ElevenLabs price change — Conversational AI (Agents) price cut | UsagePricing](https://www.usagepricing.com/blueprint/activity/elevenlabs-2026-05-07-price-change)、[The Complete Guide to ElevenLabs Plans, Overages, and Usage-Based Pricing in 2026 | Flexprice](https://flexprice.io/blog/elevenlabs-pricing-breakdown)、[ElevenLabs Pricing 2026: Plans, Credits & API Costs | Layer3labs](https://www.layer3labs.io/guides/elevenlabs-pricing)、[ElevenLabs models compared: v3 vs Multilingual v2 vs Flash v2.5 (2026) | Voxrater](https://voxrater.com/insights/elevenlabs-models-compared/)、[Anthropic Adds Model Choice to Claude Voice Mode For All Users | SQ Magazine](https://sqmagazine.co.uk/anthropic-claude-voice-mode-models/)

### 2026-07-25: 初版執筆
- **内容**: 従来の「音声認識→LLM→音声合成」のカスケード方式と、音声対音声のネイティブモデルによるリアルタイム音声APIの違い、OpenAI Realtime API・Google Gemini Live API・ElevenLabs Conversational AIの横並び比較(対応言語・レイテンシ・割り込み対応・料金体系)、PoCを始める際の最低限の構成、電話網・CRM連携の考え方、注意点を整理
- **出典**: [Advancing voice intelligence with new models in the API | OpenAI](https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/)、[OpenAI Realtime API Pricing in 2026: Real-World Data From 4,000 Measured Sessions | HackerNoon](https://hackernoon.com/openai-realtime-api-pricing-in-2026-real-world-data-from-4000-measured-sessions)、[OpenAI Realtime API Cuts Voice Agent Latency 25%, Adds Reasoning Mini Model | Tech Times](https://www.techtimes.com/articles/319860/20260707/openai-realtime-api-cuts-voice-agent-latency-25-adds-reasoning-mini-model.htm)、[New Realtime models on the API: gpt-realtime-2.1 and gpt-realtime-2.1-mini | OpenAI Developer Community](https://community.openai.com/t/new-realtime-models-on-the-api-gpt-realtime-2-1-and-gpt-realtime-2-1-mini/1385896)、[Realtime and audio | OpenAI API](https://developers.openai.com/api/docs/guides/realtime)、[Gemini API Pricing: Full Breakdown of Costs | developer.puter.com](https://developer.puter.com/tutorials/gemini-api-pricing/)、[Gemini Live API Is Now in Production: Build Real-Time Voice and Vision Agents | byteiota](https://byteiota.com/gemini-live-api-production-vertex-ai/)、[[Live API] gemini-live-2.5-flash-native-audio | Google AI Developers Forum](https://discuss.ai.google.dev/t/live-api-gemini-live-2-5-flash-native-audio-returns-no-output-after-setupcomplete-gemini-2-0-flash-live-001-not-accessible/142985)、[ElevenLabs — We cut our pricing for Conversational AI](https://elevenlabs.io/blog/we-cut-our-pricing-for-conversational-ai)、[ElevenLabs Pricing & Plans for AI Calling: Full Guide for 2026 | CloudTalk](https://www.cloudtalk.io/blog/elevenlabs-pricing/)、[ElevenLabs - Unpacking ElevenAgent's Orchestration Engine](https://elevenlabs.io/blog/unpacking-elevenagents-orchestration-engine)、[ElevenAgents | ElevenLabs Documentation](https://elevenlabs.io/docs/eleven-agents/overview)
