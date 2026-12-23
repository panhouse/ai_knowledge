---
title: "コンテキストウィンドウの基本(なぜ大切か・モデル別の違い)"
part: 2
chapter: 第1章 LLMの仕組み
tags: [コンテキストウィンドウ, トークン, LLM, 長文処理, Lost in the Middle]
created: 2026-07-06
updated: 2026-12-23
---

# コンテキストウィンドウの基本(なぜ大切か・モデル別の違い)

## これは何か

コンテキストウィンドウ(context window)とは、AI(LLM = 大規模言語モデル)が1回の応答を作るときに「同時に読み込める文章量の上限」のこと。指示文(プロンプト)だけでなく、それまでの会話履歴、添付した資料、そして生成中の回答そのものまで、すべてがこの1つの枠の中に積み上がっていく。単位は[トークン](what-are-tokens.md)(AIが文章を処理する最小単位)で、「25.6万トークン」「100万トークン」のように表記される。2026年12月時点では、OpenAI・Anthropic・Googleの主力モデルがAPI上でいずれも約100万トークンの枠を持つ一方、チャットアプリでは契約プランによってその数分の1に絞られていることが多い。

この枠を意識せずに長い会話を続けたり、大量の資料をそのまま貼り付けたりすると、「さっき伝えた指示をAIが無視する」「途中から話が噛み合わなくなる」「長文の途中に書いた重要な条件を読み落とす」といった不具合が起きる。コンテキストウィンドウは、AIに何をどこまで一度に任せられるかを決める、業務利用の土台になる仕組みである。

## 仕組み・背景

### 何が枠の中に入るのか

コンテキストウィンドウには、次のものがすべて含まれ、合計トークン数で1つの上限を共有する(Anthropicの公式ドキュメントが挙げる例)。

- システムプロンプト(AIへの役割・ルール設定)
- それまでの会話履歴(ユーザーの発言・AIの応答すべて)
- 添付した文書・画像・ツールの実行結果
- ツールの定義そのもの(Function Callingを使う場合)
- **これから生成する回答自体**(内部で考える「思考(thinking)」トークンも含む)

つまり「入力用の枠」と「出力用の枠」が別々にあるのではなく、1つの枠を入力と出力で分け合っている。長い資料を貼るほど、AIが長い回答を返すほど、この枠は早く埋まっていく。

### 枠が埋まるとどうなるか

API(開発者がプログラムから直接AIを呼び出す方式)では、入力だけで上限を超えると「プロンプトが長すぎる」というエラーになり、生成の途中で上限に達すると回答が強制的に途中で打ち切られる。(新しいClaudeモデルのように、入力は受け付けたうえで上限に達した時点で生成を止める方式もある。)一方、ChatGPT・Claude.ai・Geminiアプリのような一般ユーザー向けのチャット画面では、上限に近づくと**古い発言から順に自動で会話履歴が捨てられる(先入れ先出し)**か、要約されて圧縮される仕組みを取っていることが多い(Anthropicも「claude.aiのようなチャット画面は先入れ先出しで管理することがある」と説明し、有料プランでは古いやり取りを自動要約する機能を提供している)。API側でも、古い部分をサーバー側で自動要約して上限を超えて会話を続けられる「コンパクション(compaction)」のような仕組みが用意され始めている。これが「さっき伝えた指示を、会話が長くなるとAIが忘れる」ように見える主な原因で、実際には忘れているのではなく、そもそも枠の外に押し出されて見えなくなっている。

[RAG(検索拡張生成)の基本](../part07-data-analysis/rag-basics.md)で扱っているチャンク化(資料を小さな断片に分割する処理)も、根本的にはこのコンテキストウィンドウの制約に対処するための工夫である。1万ページの社内マニュアルを毎回丸ごと読み込ませることはできないため、質問に関連する部分だけを検索して、その断片だけをコンテキストウィンドウに詰め込む、という設計になっている。

### 枠の中に収まっていても精度が落ちる(Lost in the Middle / コンテキスト腐敗)

見落とされがちなのが、「上限に収まっているから大丈夫」とは限らない点。長い文章・長い会話の**真ん中あたりに埋もれた情報は、AIが見落としやすい**ことが複数の研究で確認されており、"Lost in the Middle"(真ん中で迷子になる)と呼ばれる。文章の最初と最後に近い情報ほど正しく参照され、中盤の情報ほど参照ミスが増えるU字型の傾向で、2023年に複数モデルで確認された後、2026年時点でも構造的な弱点として残っている(Transformer[LLMの内部構造の方式]という仕組み自体に起因するとされ、モデルの世代が新しくなっても完全には解消されていない)。Anthropicは公式ドキュメントでこれを**「コンテキスト腐敗(context rot)」**と呼び、「コンテキストウィンドウが大きいほど良い、ではない。トークン数が増えるほど精度・記憶の正確さは低下する」と明言している。むしろコンテキストウィンドウが100万トークン級に大きくなるほど、「技術的には収まるが実際には読み落とされる」範囲が広がるという指摘もある。

データベース企業Chromaが2025年7月に公開した検証(GPT-4.1・Claude 4・Gemini 2.5・Qwen3など18モデルを対象)は、この現象をさらに具体的に裏付けた。「20万トークンの窓でも、5万トークン程度の入力からすでに精度低下が始まる」「100万トークンの窓があっても、実際に100万トークン全体にわたって一貫して推論できるわけではない」「答えと紛らわしい情報が周囲に多いほど劣化が速い」、そして意外なことに「整然と構造化された入力の方が、あえてシャッフルした入力より精度が落ちやすい」という結果まで報告されている。この検証チームが導く2026年時点の実務上の結論は、「関連しそうな箇所を5万〜20万トークン程度にまで検索で絞り込んでから、その範囲内で長文推論させる」というハイブリッド構成であり、これは次項「使いどころ・使い分け」で述べるRAGと長文一括投入の使い分けの根拠にもなっている。

料金への影響は[トークンとは何か](what-are-tokens.md)で詳しく扱っているが、要点だけ言えば「コンテキストウィンドウを大きく使うほどトークン消費が増え、料金も上がる」。さらに長い会話を続けるほど、次の発言のたびに過去の会話履歴をまるごと読み込み直すため、雪だるま式にコストが積み上がっていく。

## 使いどころ・使い分け

コンテキストウィンドウの大きさだけで「良い・悪い」を判断せず、やりたいことに応じて手段を選ぶ。

| したいこと | 向いている手段 | 理由 |
|---|---|---|
| 数ページの資料を読んで質問したい | そのままチャットに貼る・添付する | 資料が小さければコンテキストウィンドウの制約もLost in the Middleの影響も出にくい |
| 数十〜数千ページの資料から、必要な箇所だけ正確に探して答えさせたい | [RAG](../part07-data-analysis/rag-basics.md)(ファイルアップロード機能・ナレッジベース・[NotebookLM](../part08-specialized-ai-tools/notebooklm-basics.md)など) | 関連部分だけを検索して渡すため、巨大な資料を丸ごと1つのコンテキストウィンドウに詰め込まずに済み、Lost in the Middleの影響も抑えられる |
| 資料全体の「大まかな流れ・論調」をつかみたい(細部の一言一句より要約重視) | 大きいコンテキストウィンドウのモデルにそのまま丸ごと読み込ませる | 要約や全体像の把握はLost in the Middleの影響を受けにくく、検索の手間もかからない |
| 同じチャットで長時間・長期間、対話や作業を続けたい | 定期的に新しいチャットを始める、または要約して引き継ぐ | 会話履歴が肥大化するほどコストと精度劣化(コンテキスト腐敗)のリスクが上がる |
| 巨大な資料の中の「特定の1つの数字・条件」を一字一句正確に確認したい | 該当箇所をピンポイントで抜粋・検索してから質問する | 大きいコンテキストウィンドウに丸ごと入れるより、狙った箇所を直接渡す方が読み落としのリスクが低い |

判断基準はシンプルに、「その資料の全体像をつかみたいのか」「その資料の中の特定の一点を正確に取り出したいのか」で分ける。後者ほど、コンテキストウィンドウの大きさに頼らず検索・抜粋で的を絞る方が安全。

## 実務での使い方

### 主要モデルのコンテキストウィンドウ比較(2026年12月時点)

いずれもAPI(開発者向けの直接利用)で使う場合の上限。一般向けチャット画面での実際の上限はプランごとに小さくなることが多い(次項参照)。

| 提供元 | モデル | コンテキストウィンドウ | 出力上限 |
|---|---|---|---|
| OpenAI | GPT-6.3 Astra(最上位)/ GPT-6.2 Sol / GPT-6.1 Terra / GPT-6 Luna(最軽量) | 約105万トークン(入出力の合計) | 12.8万トークン |
| Anthropic | Claude Fable 5.2(最上位)/ Opus 5.6 / Sonnet 5.6 / Haiku 5.5 | 100万トークン | 12.8万トークン |
| Anthropic | Claude Haiku 4.5(旧世代の軽量モデル) | 20万トークン | 6.4万トークン |
| Google | Gemini Helium(普及版。2026年12月18日提供開始) | 100万トークン | - |
| Google | Gemini 4 Carbon(最上位)/ Gemini 4 Neon / Gemini 4 Hydrogen | 1,048,576トークン(約100万。入力と出力で共有) | 既定65,536トークン、長文出力(long decode)指定で最大1,048,576トークン |
| xAI | Grok 4.7 / 4.6 / 4.5 | 50万トークン | - |
| xAI | Grok 4.3 / Grok 4.20 | 100万トークン | - |
| Meta | Llama 4 Scout(2025年4月公開のオープンウェイト) | 公称1,000万トークン | - |

補足:
- 2026年12月時点で、OpenAI・Anthropic・Googleの主力モデルはいずれも「約100万トークン」に横並びになった。窓の大きさそのものより、**後述の長文料金・プラン別の上限・精度(コンテキスト腐敗)**で差がつく段階に入っている
- Anthropicのモデル一覧は、迷ったらOpus 5.6から始め、難しい推論や長時間のエージェント作業にはFable 5.2を使う、という使い分けを示している。旧世代のOpus 5.5・Opus 5・Sonnet 5.5・Sonnet 5なども引き続き100万トークンでAPI提供されている
- Gemini 4は「入力と出力で1つの枠を共有する」と明記されており、長い資料を入れるほど出力に使える量が減る(コンテキストウィンドウの基本どおりの動き)
- xAIは新しいGrok 4.5〜4.7が50万トークン、ひとつ前のGrok 4.3・4.20が100万トークンで、**「新しい・上位のモデルほど窓が大きい」とは限らない**
- Llama 4 Scoutの1,000万トークンは公称値であり、実際に情報を正確に取り出せる範囲はそれより狭いと考えておく(下記「注意点」)。xAIのGrok系・MetaのLlama系はAPIや自社ホスティングでの利用が主で、一般的な業務利用ではOpenAI・Anthropic・Googleの3社が中心になる

### 長文を入れると料金が上がるか(2026年12月時点)

100万トークン級の資料を毎回丸ごと送る使い方は、モデルによって料金の仕組みが大きく違う。API利用で長文を扱う前に確認する。

| 提供元 | 長文入力の料金ルール |
|---|---|
| Anthropic | Claude 4.6以降のモデルは100万トークンまで**通常料金のまま**(90万トークンのリクエストも9千トークンと同じ単価)。例外はHaiku 5.5で、入力が10万トークンを超えると単価が上がる(入力$0.10→$0.50/百万トークン、出力$0.50→$2.50) |
| OpenAI | 入力が27.2万トークンを超えるリクエストは、入力・キャッシュ料金が2倍、出力はリクエスト全体で1.5倍(料金ページに載るGPT-6系の各モデルで共通) |
| xAI | 入力が20万トークンに達したリクエストは、**そのリクエストの全トークン**が高い単価(おおむね2倍)で課金される(例: Grok 4.3は入力$1.25→$2.50/百万トークン) |

参考までに通常単価(百万トークンあたり、入力/出力)は、Claude Opus 5.6が$4/$20、Claude Sonnet 5.6が$2/$10、Claude Fable 5.2が$8/$40、GPT-6.3 Astraが$8/$40、GPT-6.2 Solが$2/$10、Gemini 4 Carbonが$4/$20、Gemini 4 Neonが$3/$15、Gemini Heliumが$1.50/$7.50(いずれも2026年12月時点)。

### 「モデルの上限」と「実際に使える上限」は別物

上の表はAPIで使う場合の最大値であり、**ChatGPT・Claude.ai・Geminiアプリなど一般ユーザー向けの画面では、契約プランによってこれより小さい上限に制限されていることが多い**(2026年12月時点)。

| ツール | プラン | チャットでのコンテキストウィンドウ |
|---|---|---|
| ChatGPT | 無料 | 即答型(Instant)2.7万トークン、推論型は「変動」 |
| ChatGPT | Go / Plus | 即答型(Instant)5.4万トークン、推論型25.6万トークン |
| ChatGPT | Pro | 即答型12.8万トークン、推論型40万トークン |
| Claude.ai | 有料プラン共通 | Fable 5.2 / Opus 5.6 / Sonnet 5.6 / Haiku 5.5(およびFable 5.1・Opus 5.5・Opus 5・Sonnet 5.5・Sonnet 5)は100万トークン(チャットとCoworkが統合されたアカウントでは、Sonnet 5.6・5.5は50万)。Fable 5・Opus 4.6〜4.8・Sonnet 4.6は50万トークン。それ以外のモデルは20万トークン |
| Geminiアプリ | AIプランなし(無料) | 3.2万トークン |
| Geminiアプリ | Google AI Plus | 12.8万トークン |
| Geminiアプリ | Google AI Pro / Ultra | 100万トークン |

補足:
- **ChatGPTは画面とAPIの差が特に大きい**。APIでは約105万トークンのモデルでも、Plusのチャット画面では即答型5.4万・推論型25.6万トークンが上限になる。無料版は「GPT-6」でテキストチャット無制限、Plusは「GPT-6.3」の推論モデルも使える、という位置づけ。Business / Enterpriseの上限は料金ページに記載がないため、管理者に確認する
- **Claudeは画面によっても上限が変わる**。業務エージェントのCowork(クラウド上で作業を任せる機能)ではOpus 5.6・Fable 5.2が100万トークンだが、Sonnet 5.6・Haiku 5.5は50万トークン。大量の資料を任せるならOpusかFableを選ぶ
- **Claude.ai**では、最上位のFable 5.2はPro・標準Teamシートでは週の利用上限の最大50%まで使える扱い。上限に近づくと古いやり取りを自動で要約する「自動コンテキスト管理」は、有料プランで「コード実行」機能をオンにしている場合に働く
- **Geminiアプリ**では、Google AI Pro / Ultraの加入者はモデル選択メニューからGemini 4 Neonを選べる。利用上限に達した場合は軽量のFlash-Liteで会話を続ける形になる

同じモデル名でも「どの画面・どの契約プランから使っているか」でコンテキストウィンドウが変わるため、長文が読み込めない場合はまずこの点を確認する。

### コンテキストウィンドウの限界に達しているかどうかの見分け方

次のような症状が出たら、コンテキストウィンドウの限界に近づいているサインと考える。

- チャットの序盤で伝えたルール・キャラクター設定・禁止事項を、AIが途中から守らなくなる
- 「さっき言ったのに」と感じる指示の繰り返しが増える
- 長文資料を読み込ませた後、本来含まれているはずの記述について「そのような記述はありません」と誤って答える
- 画面に「これ以上のメッセージは要約されます」「コンテキストが上限に近づいています」といった警告が表示される
- 長い資料や画像を添付した直後に、明確な「入力が長すぎます」というエラーが返る

### すぐに使える対処法

- **タスクが変わったら新しいチャットを始める**: 同じチャットを延々と続けず、話題が変わった時点で新規スレッドに切り替える。コストと精度の両面で有利
- **資料を丸ごと貼らず、RAG的な機能を使う**: 大量の資料を扱う場合は、[NotebookLM](../part08-specialized-ai-tools/notebooklm-basics.md)やChatGPTのプロジェクト機能など、資料を検索して必要な部分だけを参照する仕組みを使う。詳しい判断基準は[RAG(検索拡張生成)の基本](../part07-data-analysis/rag-basics.md)を参照
- **重要な指示は冒頭と末尾の両方に書く**: 長い会話・長いプロンプトでは、文章の最初と最後に近い情報ほど正しく参照されやすい。特に守ってほしいルールは、指示文の冒頭だけでなく末尾でも再掲する
- **本当に読み込んでいるか、要点を聞いて確認する**: 長文を読み込ませた直後に「読み込んだ資料の第◯章の要点を3行で教えて」のように具体的な箇所を尋ね、狙った内容が正しく参照されているかを一度確認する
- **不要な定型文はあらかじめ削る**: 目次・免責事項・ヘッダー/フッターの繰り返しなど、本文と関係のない部分はコンテキストウィンドウを無駄に消費するノイズになる。貼る前に削っておく

コピペで使える確認プロンプトの例(長文を読み込ませた直後に使う):

```
今読み込んだ資料の内容だけを根拠に、以下に答えてください。
一般知識で補完せず、資料に書かれていないことは「記載なし」と答えてください。

1. 資料全体を200字で要約してください
2. 資料の中盤(全体の30〜70%の位置)に書かれている内容を1つ具体的に引用してください
3. 上記の引用が資料のどの章・見出しに該当するか教えてください
```

2番目の質問で的確な引用が返ってこない場合、Lost in the Middleの影響が出ている可能性が高い。その資料は丸ごと読み込ませるより、RAG的な検索の仕組みを使う方が安全と判断できる。

## 注意点・よくある誤解

- **「コンテキストウィンドウが大きいモデル=常に高精度」ではない**: 前述の「コンテキスト腐敗」のとおり、詰め込む情報量が増えるほど関連性の低い情報が混ざり、回答の精度が落ちることがある。大きい枠は「収められる量が増える」だけで、「収めた分だけ正確に使いこなせる」ことは保証しない
- **枠に収まっている=正しく参照される、ではない**: Lost in the Middleにより、特に長文の中盤に埋もれた情報は読み落とされやすい。重要な条件・数値ほど、文章の冒頭付近に置くか、該当箇所を別途抜粋して渡す方が安全
- **「アプリで使える上限」と「モデルの最大上限」を混同しない**: 同じモデルでも、APIと一般ユーザー向けアプリ、さらに契約プランによって実際に使える上限は異なる。長文が拒否された場合、モデルの限界ではなく契約プラン側の制限であることも多い
- **長い会話は「忘れられている」のではなく「押し出されている」ことが多い**: 一般ユーザー向けチャット画面の多くは、上限に近づくと古い発言を自動で削除・要約する。これは不具合ではなく仕組み上の挙動であり、重要な情報は会話の途中で一度メモとして書き出しておくと安全
- **画像・音声・添付ファイルもコンテキストウィンドウを消費する**: テキストだけでなく、画像1枚・音声ファイルもトークンに変換されて枠を消費する。大量の画像を含む資料は、テキストだけの場合より早く上限に近づく
- **「100万トークン」が収まる文章量はモデルごとに違う**: トークンの数え方(トークナイザー)はモデルによって異なる。たとえばAnthropicは、Claude 4.7以降の新しいトークナイザーは同じ文章で約30%多くトークンを数えるとしており、100万トークンは英語で約55.5万語に相当する(旧トークナイザーでは約75万語)。モデルを乗り換えたら、同じ資料でも枠の余裕と料金が変わる前提で見積もり直す
- **長文の料金ルールはモデルで大きく違う**: 100万トークンまで通常料金のモデルもあれば、一定量(27.2万・20万・10万トークンなど)を超えるとリクエスト全体の単価が上がるモデルもある。大きな資料を毎回丸ごと送る設計は、料金表の「長文(long context)」欄を確認してから採用する
- **「整った資料だから安心」とは限らない**: Chromaの検証(2025年7月)では、見出し・箇条書きが整然と構造化された入力の方が、あえてシャッフルした入力より精度が落ちやすいという結果が出ている。読みやすく整形すること自体は、Lost in the Middle対策として万能ではない

## 最初の一歩

いま長く続けているチャットを1つ選び、そのチャットの序盤で伝えた指示やルールをAIが正しく守れているか、あらためて質問して確認してみる。守れていなければ、その指示を新しいチャットの冒頭で再掲するところから始める。

## 関連トピック

- [トークンとは何か](what-are-tokens.md)
- [LLMの仕組み:確率的単語予測と学習プロセス](llm-mechanism-basics.md)
- [LLMの得意・不得意と挙動の特性](llm-strengths-and-limitations.md)
- [RAG(検索拡張生成)の基本](../part07-data-analysis/rag-basics.md)
- [NotebookLMの基本](../part08-specialized-ai-tools/notebooklm-basics.md)

## 更新履歴

### 2026-12-23: Claude 5.6世代・GPT-6.3 Astra・Gemini Heliumを反映し、Claudeの画面別の上限を追記
- **内容**: モデル比較表・通常単価・プラン別上限を最新モデルに更新。Claudeはチャットでは100万トークンのSonnet 5.6が、チャットとCoworkの統合アカウントやCoworkでは50万トークンになる点を追加
- **出典**: [Claude Docs: Models overview](https://platform.claude.com/docs/en/models/overview)、[Claude Docs: Pricing](https://platform.claude.com/docs/en/about-claude/pricing)、[Claude Help Center: How large is the context window on paid Claude plans?](https://support.claude.com/en/articles/8606394-how-large-is-the-context-window-on-paid-claude-plans)、[OpenAI API: Models](https://developers.openai.com/api/docs/models)、[OpenAI API: Pricing](https://developers.openai.com/api/docs/pricing)、[ChatGPT: Pricing](https://chatgpt.com/pricing)、[Google AI Studio: pricing](https://aistudio.google.com/docs/pricing)、[xAI Docs: Models](https://docs.grok.com/docs/models)

### 2026-12-03: 主要モデル比較・長文料金・プラン別上限を2026年12月時点に最新化
- **内容**: モデル比較表を2026年12月時点の現行モデルに全面更新(OpenAI GPT-6.2 Astra/Sol・GPT-6.1 Terra・GPT-6 Luna=約105万トークン・出力12.8万、Anthropic Claude Fable 5.2/Opus 5.5/Sonnet 5.5/Haiku 5.5=100万・出力12.8万、Google Gemini 4 Carbon/Neon/Hydrogen=1,048,576トークン共有・出力既定65,536、xAI Grok 4.5〜4.7=50万/Grok 4.3・4.20=100万)。新たに「長文を入れると料金が上がるか」の節を設け、Anthropic(100万まで通常料金、Haiku 5.5のみ10万超で割増)・OpenAI(27.2万超で入力2倍・出力1.5倍)・xAI(20万以上でリクエスト全体が割増)を整理。プラン別上限を表に作り直し、ChatGPT(無料2.7万/Go・Plus 5.4万・推論25.6万/Pro 12.8万・推論40万)、Claude.ai(有料プランのモデル別100万/50万/20万、Fable 5.2のPro利用枠、自動コンテキスト管理の条件)、Geminiアプリ(3.2万/12.8万/100万)に更新。API側のコンパクション、Claudeの上限到達時の停止挙動、トークナイザー差による「100万トークンに入る量」の違いを追記。Grok 4.1 Fastの提供終了予定、Gemini 3.5 Proの未提供状況、Llama 5の未確認情報など陳腐化した補足を削除
- **出典**: [Claude Platform Docs: Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)、[Claude Platform Docs: Pricing](https://platform.claude.com/docs/en/about-claude/pricing)、[Claude Platform Docs: Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)、[Claude Help Center: How large is the context window on paid Claude plans?](https://support.claude.com/en/articles/8606394-how-large-is-the-context-window-on-paid-claude-plans)、[Anthropic: Introducing Claude Opus 5.5](https://www.anthropic.com/news/claude-opus-5-5)、[Anthropic: Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)、[OpenAI API Docs: Models](https://developers.openai.com/api/docs/models)、[OpenAI API Docs: GPT-6.2 Astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra)、[OpenAI API Docs: GPT-6 Luna](https://developers.openai.com/api/docs/models/gpt-6-luna)、[OpenAI: Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol)、[ChatGPT: Pricing](https://chatgpt.com/pricing)、[Google AI Studio: Gemini models](https://aistudio.google.com/docs/models)、[Google AI Studio: Gemini 4 Carbon](https://aistudio.google.com/docs/models/gemini-4-carbon)、[Google: Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)、[Gemini Apps Help: Gemini Apps limits & upgrades for Google AI subscribers](https://support.google.com/gemini/answer/16275805)、[xAI Docs: Models and pricing](https://docs.grok.com/developers/models)、[Hugging Face: meta-llama/Llama-4-Scout-17B-16E-Instruct](https://huggingface.co/meta-llama/Llama-4-Scout-17B-16E-Instruct)

### 2026-08-09: 主要モデルのコンテキストウィンドウ比較とLost in the Middle研究を最新化
- **内容**: モデル別比較表を2026年8月時点に更新。AnthropicはClaude Opus 5(2026年7月24日リリース、Opus 4.8後継、価格据え置きの$5/$25)を追加し、Claude ProプランでのOpus系列の実際の上限(既定20万トークン→使用クレジット有効化で100万トークンに拡張)を反映。OpenAIはChatGPT無料/Go版の既定モデルが2026年8月6日にGPT-5.6 Lunaへ切り替わったこと、Plus/Pro向けにGPT-5.6 Solの思考深度スライダーが導入されたことを追記。xAIはGrok 4.1 Fastの提供終了予定(2026年8月15日)とGrok 4.20(200万)/Grok 4.3(100万)/Grok 4.5(50万、コーディング・エージェント特化であえて窓を縮小)の現行3系統を整理。Googleは次世代Gemini 3.5 Proが2026年8月9日時点でも一般提供されておらず「パートナー企業とテスト中」の段階であることを更新。一部サイトで流通する「Meta Llama 5(600Bパラメータ・500万トークン窓、2026年4月発表)」の情報は、Meta公式・Hugging Face公式アカウントで裏付けが取れなかったため採用せず、その旨を明記。あわせて、Chroma Research社の検証(2025年7月、GPT-4.1・Claude 4・Gemini 2.5・Qwen3など18モデル対象)を引用し、Lost in the Middle/コンテキスト腐敗の節に「意味的に紛らわしい情報が多いほど劣化が速い」「整然と構造化された入力の方がシャッフルより精度が落ちやすい」「実務は関連箇所を5万〜20万トークンに絞ってから長文推論するハイブリッド構成が基本」という知見を追加
- **出典**: [OpenAI: GPT-5.6](https://openai.com/index/gpt-5-6/)、[OpenAI Help Center: ChatGPT Business - Models & Limits](https://help.openai.com/en/articles/12003714-chatgpt-business-models-limits)、[digitalapplied: ChatGPT Goes GPT-5.6 — Free Tier Gets Unlimited Luna](https://www.digitalapplied.com/blog/chatgpt-gpt-5-6-luna-free-default-unlimited-chats)、[Anthropic: Introducing Claude Opus 5](https://www.anthropic.com/news/claude-opus-5)、[Claude Platform Docs: What's new in Claude Opus 5](https://platform.claude.com/docs/en/about-claude/models/whats-new-opus-5)、[Wade Tregaskis: Claude Opus 5 is limited to a 0.2M token context window by default](https://wadetregaskis.com/claude-opus-5-is-limited-to-a-0-2m-token-context-window-by-default/)、[techjacksolutions: Grok 4.5](https://techjacksolutions.com/ai-tools/grok/what-is-grok-4-5/)、[datanorth.ai: xAI releases Grok 4.5](https://datanorth.ai/news/xai-releases-grok-4-5-coding-focused-model)、[docs.x.ai: Grok 4.3](https://docs.x.ai/developers/models/grok-4.3)、[TechTimes: Gemini 3.5 Pro targets July 17 after full rebuild, every spec remains unconfirmed](https://www.techtimes.com/articles/320308/20260713/gemini-35-pro-targets-july-17-after-full-rebuild-every-spec-remains-unconfirmed.htm)、[Hugging Face: meta-llama organization](https://huggingface.co/meta-llama)、[Chroma: Context Rot: How Increasing Input Tokens Impacts LLM Performance](https://www.trychroma.com/research/context-rot)、[GitHub: chroma-core/context-rot](https://github.com/chroma-core/context-rot)

### 2026-07-22: 主要モデルのコンテキストウィンドウ比較を最新化
- **内容**: 主要モデルのコンテキストウィンドウ比較表を更新。OpenAIはGPT-5.6(Sol/Terra/Luna、2026年7月9日GA、API上は約105万トークン)を追加しつつ、ChatGPT画面の既定モデルは引き続きGPT-5.5 Instantであることを明記。AnthropicはClaude Fable 5(最上位、100万トークン)とHaiku 4.5(20万トークン)を追加し、Claude.aiプランごとの実際の上限(Sonnet 5は全プランで100万、Opus 4.8は既定50万でクレジット有効化により100万に拡張、Fable 5はMax/Team/Enterpriseで既定100万)を更新。Googleは2026年7月21日にGAしたGemini 3.6 Flash(100万トークン)を追加し、未リリースのGemini 3.5 Pro(200万トークン級と噂されるが7月22日時点で正式発表なし)を補足として言及。xAIはGrok 4 Fastが非推奨化(2026年5月15日)・提供終了予定(2026年8月15日)であることを反映し、現行のGrok 4.20(200万トークン)とGrok 4.3(100万トークン)の2系統に更新
- **出典**: [Claude Platform Docs: What's new in Claude Sonnet 5](https://platform.claude.com/docs/en/about-claude/models/whats-new-sonnet-5)、[Claude Help Center: How large is the context window on paid Claude plans?](https://support.claude.com/en/articles/8606394-how-large-is-the-context-window-on-paid-claude-plans)、[Anthropic: Introducing Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8)、[Anthropic: Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5)、[Anthropic: System Card: Claude Haiku 4.5](https://www.anthropic.com/claude-haiku-4-5-system-card)、[OpenAI Help Center: ChatGPT Business - Models & Limits](https://help.openai.com/en/articles/12003714-chatgpt-business-models-limits)、[OpenAI Help Center: GPT-5.6 in ChatGPT](https://help.openai.com/articles/11909943)、[CNBC: OpenAI to publicly release GPT-5.6](https://www.cnbc.com/2026/07/08/openai-expanding-gpt-5point6-ai-model-release-ending-government-limits.html)、[9to5Google: Google launches Gemini 3.6 Flash and 3.5 Flash-Lite, teases Gemini 4](https://9to5google.com/2026/07/21/gemini-3-6-flash-launch/)、[TechTimes: Gemini 3.5 Pro targets July 17 after full rebuild, every spec remains unconfirmed](https://www.techtimes.com/articles/320308/20260713/gemini-35-pro-targets-july-17-after-full-rebuild-every-spec-remains-unconfirmed.htm)、[Oracle Cloud Docs: xAI Grok 4 Fast (Deprecated)](https://docs.oracle.com/en-us/iaas/Content/generative-ai/xai-grok-4-fast.htm)、[llm-stats: Grok 4.3 benchmarks, pricing & context window](https://llm-stats.com/models/grok-4.3)、[Apiyi: Grok 4.20 Beta解説(2Mトークンコンテキスト)](https://help.apiyi.com/en/grok-4-20-beta-xai-flagship-hallucination-multimodal-agent-guide-en.html)

### 2026-07-06: 初版執筆
- **内容**: コンテキストウィンドウの定義(システムプロンプト・会話履歴・添付資料・出力すべてが1つの枠を共有する)、チャット画面での「先入れ先出し」による履歴の押し出し挙動、RAG・チャンク化との関係、Lost in the Middle/コンテキスト腐敗(context rot)という精度劣化現象、OpenAI・Anthropic・Google・xAI・Metaの主要モデルのコンテキストウィンドウ比較表、モデル上限とアプリ・プラン上限の違い、限界を見分けるサインと具体的な対処法・確認用プロンプト例を整理
- **出典**: [Claude Platform Docs: Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)、[Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)、[Lost in the Middle: An Emergent Property from Information Retrieval Demands in LLMs (arXiv)](https://arxiv.org/pdf/2510.10276)、[GPT-5.5 Model | OpenAI API](https://developers.openai.com/api/docs/models/gpt-5.5)、[GPT-5.5's Million-Token Context Window: Practical Strategies for Codex CLI (codex.danielvaughan.com)](https://codex.danielvaughan.com/2026/04/25/gpt-5-5-million-token-context-window-codex-cli-long-context-workflows/)、[OpenAI Help Center: ChatGPT Business - Models & Limits](https://help.openai.com/en/articles/12003714-chatgpt-business-models-limits)、[Claude Help Center: How large is the context window on paid Claude plans?](https://support.claude.com/en/articles/8606394-how-large-is-the-context-window-on-paid-claude-plans)、[MarkTechPost: Google AI Releases Gemini 3.1 Pro with 1 Million Token Context](https://www.marktechpost.com/2026/02/19/google-ai-releases-gemini-3-1-pro-with-1-million-token-context-and-77-1-percent-arc-agi-2-reasoning-for-ai-agents/)、[Google AI for Developers: Long context](https://ai.google.dev/gemini-api/docs/long-context)、[Writingmate: Grok 4 Fast's 2M Context Window](https://writingmate.ai/blog/grok-4-fast-2m-context-window-pricing-vs-chatgpt-2026)、[digitalapplied: AI Context Window Comparison 2026: 1M to 10M Tokens](https://www.digitalapplied.com/blog/ai-context-window-comparison-2026-1m-to-10m-tokens)
- **注記**: 一部の一次情報ページ(support.claude.com、support.google.com、deepmind.google等)は本セッションから直接アクセスできず、検索エンジンのスニペットおよび複数の第三者記事の突き合わせに基づく記述を含む。ChatGPT・Claude.ai・Geminiアプリの契約プラン別コンテキストウィンドウは変更が頻繁なため目安とし、契約・運用前には必ず各社公式ヘルプページで最新値を確認すること
