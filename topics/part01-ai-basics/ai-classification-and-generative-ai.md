---
title: AIの分類と生成AIの位置づけ
part: 1
chapter: 第1章 人工知能とは
tags: [AI基礎, 生成AI, 機械学習, ディープラーニング, エージェントAI]
created: 2026-07-04
updated: 2027-01-02
---

# AIの分類と生成AIの位置づけ

## これは何か

会議で「AIを導入しよう」と決まっても、ある人は売上予測を、別の人はChatGPTを思い浮かべていることがあります。「AI」が指す範囲が広いためです。このまま進むと、製品選びも予算も噛み合いません。

このページでは、AIを「何をさせるものか」で5つに分け、目的に合う種類を選べるようにします。

## 仕組み・背景

### 言葉の関係は、入れ子になっている

**AI ⊃ 機械学習 ⊃ ディープラーニング ⊃ 今の生成AI**

| 言葉 | 意味 |
|---|---|
| AI(人工知能) | 人の知的な作業をコンピュータにさせる技術の総称。最も広い言葉 |
| 機械学習 | 人がルールを書く代わりに、データから規則を見つけさせる方法 |
| ディープラーニング(深層学習) | 機械学習の一種。計算の層を何段も重ね、画像や言葉のような複雑なデータを扱う |
| 生成AI | 文章・画像・音声などを新しく作るAI。ChatGPT・Claude・Geminiなど |

ChatGPTはAIですが、AIがすべてChatGPTのようなものではありません。

### 「何をさせるか」で分ける5種類

| 種類 | すること | 例 | 弱点 |
|---|---|---|---|
| ルールベース | 人が決めた条件で判定する | 申請の金額チェック、自動発注 | 想定外の状況に対応できない |
| 予測・識別のAI | 過去のデータから、数値や分類を答える | 需要予測、不正検知、顔認証 | 学習用のデータが必要。理由を説明しにくい |
| 生成AI | 新しい文章や画像を作る | 提案書の下書き、議事録の要約 | もっともらしい間違いをする |
| AIエージェント | 目標を受け取り、手順を考えて、道具を使いながら作業を進める | 複数サイトの調査、システムへの入力、プログラムの修正 | 間違った操作が、そのまま実行されるおそれがある |
| フィジカルAI | 現実の環境を認識し、機械を動かす | 倉庫のロボット、自動運転 | 事故につながるため、安全対策の負担が大きい |

AIエージェントの多くは、生成AIを頭脳として使っています。違いは、**答えて終わるか、実際に操作するか**です。

AIエージェントとフィジカルAIは、総務省と経済産業省が2026年3月31日に公表した「AI事業者ガイドライン(第1.2版)」で、新たに定義が加わりました。操作できる範囲の制限、人の判断を挟む仕組み、操作履歴の確認が留意点に挙げられています。社内のAIルールを文章だけを想定して作った会社は、「AIが操作する場合」の項目が足りているかを確認してください。

## 使いどころ・使い分け

### 目的から選ぶ

| やりたいこと | 選ぶ種類 |
|---|---|
| 条件がはっきりした判定を自動化したい | ルールベース。AIを使わないほうが安く、確実 |
| 来月の売上や在庫を予測したい | 予測・識別のAI |
| 不良品や不正な取引を見つけたい | 予測・識別のAI |
| 文章の下書き、要約、翻訳をしたい | 生成AI |
| 問い合わせに文章で答えたい | 生成AI+社内文書の検索 |
| 調べて、まとめて、登録するまで任せたい | AIエージェント。確定の操作は人が承認する |
| 判断の理由を、監査や顧客に説明する必要がある | ルールベースを中心にし、AIは参考情報にとどめる |

### よくある選び間違い

- **売上予測を、いきなり生成AIに頼む**: 生成AIは、数字を予測する専用の道具ではない。過去のデータをもとにした予測の仕組みを使い、結果の説明文を生成AIに書かせる
- **条件が決まっている判定を、生成AIに任せる**: 同じ申請でも判定が変わることがある。「5万円以上は部長の承認」のような規則は、プログラムで判定する
- **全部を1つのAIでこなそうとする**: 実際の業務では、組み合わせるほうがうまくいく

### 組み合わせの例: 問い合わせ対応

| 工程 | 使う種類 |
|---|---|
| 内容を「請求」「故障」「解約」に分ける | 生成AI、または識別のAI |
| 契約者本人かを確認する | ルールベース |
| 回答の文章を作る | 生成AI+社内文書の検索 |
| 返金の手続きをする | AIエージェント+人の承認 |

## 実務での使い方

### 生成AIの種類と代表的な製品(2027年1月時点)

| 作るもの | 代表的な製品 | 詳しいページ |
|---|---|---|
| 文章 | ChatGPT、Claude、Gemini、Microsoft 365 Copilot | [チャットツールの比較](../part03-ai-chat-tools/ai-chat-tools-plan-model-comparison.md) |
| 画像 | ChatGPT、Gemini、Midjourney、Adobe Firefly | [画像生成AIの基本](../part08-specialized-ai-tools/image-generation-ai-basics.md) |
| 動画 | Google Flow、Runway、Kling AI、Luma、Adobe Firefly | [動画生成AIの基本](../part08-specialized-ai-tools/video-generation-ai-basics.md) |
| 音声・音楽 | ElevenLabs、Suno、Google Lyria | [音声・音楽生成AIの基本](../part08-specialized-ai-tools/audio-music-generation-ai-basics.md) |
| プログラム | Claude Code、Codex、GitHub Copilotなど | [コーディング支援AIの比較](../part08-specialized-ai-tools/coding-assistant-ai-comparison.md) |

動画生成で知られたOpenAIのSoraは、2026年に提供を終えました。製品の入れ替わりは速いため、社内資料では製品名より先に「何を作るためのAIか」を書いておくと、長く使えます。

### 会議で認識をそろえる質問

「AIを導入したい」という話が出たら、次の4つを聞きます。

1. 欲しいのは**予測・判定**か、**文章や画像**か、**作業の代行**か
2. 正解は1つに決まるか。決まるなら、どうやって確かめるか
3. 過去のデータや、手本になる文書はあるか
4. 間違えたとき、誰にどんな影響があるか

### コピペで使える整理用プロンプト

業務を思い浮かべながら入力すると、種類の見当がつきます。結果は議論のたたき台として使ってください。

```
次の業務にAIを使いたいと考えています。工程に分けて、それぞれに合う方法を選んでください。

【選択肢】
A: ルールベース(決まった条件で判定するプログラム)
B: 予測・識別のAI(過去のデータから数値や分類を出す)
C: 生成AI(文章や画像を作る)
D: AIエージェント(複数の作業を、道具を使って進める)
E: 人が行う

【出力】
| 工程 | 合う方法 | 理由 | 間違えたときの影響 | 人の確認が必要か |

最後に、最初に試すとよい工程を1つ選び、理由を2文で書いてください。
Aで足りる工程に、BからDを勧めないでください。

【業務の内容】
(例: 取引先から届く注文メールを読み、在庫を確認し、受注システムに登録して返信する)
```

## 注意点・よくある誤解

- **「AI搭載」と書かれていても、中身は分からない**: ルールベースの製品も、生成AIの製品もある。営業担当には「どの種類のAIが、どの工程で動くか」を聞く
- **新しい種類ほど優れている、は誤解**: 条件が決まった判定なら、ルールベースのほうが速く、安く、説明もしやすい
- **生成AIは判定も答えてくれるが、根拠は別に必要**: 「この契約に問題はありますか」に答えは返るが、正しいとは限らない。重要な判断は、根拠の箇所を示させて人が決める
- **エージェントに変えると、リスクの種類が変わる**: 文章の間違いは読めば直せる。送信・登録・削除の間違いは、実行された後に気づく。権限と承認の設計が必要になる
- **予測のAIは、環境が変わると外れやすくなる**: 過去のデータをもとにしているため、価格改定や制度変更の後は精度を確かめ直す

## 最初の一歩

社内で「AI」と呼ばれている仕組みを3つ挙げ、上の5種類のどれにあたるかを書き出してください。1つも予測・識別のAIがなければ、過去のデータを生かせる業務が残っている可能性があります。

## 関連トピック

- [機械学習の基礎(教師あり学習・教師なし学習・強化学習)](machine-learning-basics.md)
- [ディープラーニング(深層学習)の基礎](deep-learning-basics.md)
- [認識系AIの応用](recognition-ai-applications.md)
- [LLMの仕組み](../part02-llm-basics/llm-mechanism-basics.md)
- [AIエージェントとは何か](../part11-ai-agents/ai-agent-basics.md)
- [生成AIに向く業務・向かない業務の切り分け](../part12-business-practice/ai-task-suitability.md)

## 更新履歴

### 2027-01-02: 「目的から種類を選ぶ」を軸に全面改訂し、代表的な製品を現行に更新
- **内容**: AIをルールベース・予測と識別・生成AI・AIエージェント・フィジカルAIの5種類に整理し直し、目的別の選び方、よくある選び間違い、組み合わせの例を追加。会議で聞く4つの質問と整理用プロンプトを追加。GPT-5.6系・Veo 3.1・Soraなど旧世代の製品名を現行に差し替え
- **出典**: [PwC Japan: AI事業者ガイドライン(第1.2版)の解説](https://www.pwc.com/jp/ja/knowledge/column/ai-governance/ai-guideline-03.html)、製品名は本リポジトリの各ページ(2026年12月27〜31日に公式情報で確認)

### 2026-08-05: エージェントAIの位置づけに日本政府の公式定義を反映し、テキスト生成の代表例をGPT-5.6系列に更新
- **内容**: 「AI⊃機械学習⊃ディープラーニング⊃生成AI」の分類骨子が2026年時点のJDLA G検定シラバスでも維持されていることを明記。エージェントAI(エージェンティックAI)の説明を、2026年3月31日公表の「AI事業者ガイドライン(第1.2版)」(総務省・経済産業省)によるAIエージェントの正式定義(生成AIの受動的な役割に対し、目的に応じて自律的に判断・行動し複数タスク・外部システム連携を統合的に遂行する能動的な役割)に沿って更新し、出典を差し替え。テキスト生成の代表例をChatGPTのGPT-5.6系列(Sol/Terra/Luna、2026年7月9日一般提供開始)に更新し、GPT-5.5 Instantの併存にも言及。画像・動画・音声生成の代表例(Nano Banana Pro/2/2 Lite、Veo 3.1、Runway Gen-4.5、Kling 3.0、ElevenLabs、Suno/Udio)は2026年8月5日時点でも現行であることをWeb検索で再確認した
- **出典**: [総務省・経済産業省: AI事業者ガイドライン(第1.2版)](https://www.meti.go.jp/shingikai/mono_info_service/ai_shakai_jisso/pdf/20260331_1.pdf)、[PwC Japan: 「AI事業者ガイドライン(第1.2版)」改定のポイントと事業者への期待](https://www.pwc.com/jp/ja/knowledge/column/ai-governance/ai-guideline-03.html)、[日本ディープラーニング協会(JDLA): G検定について](https://www.jdla.org/certificate/general/)、[CNBC: OpenAI to publicly release GPT-5.6, rolls out conversational AI models](https://www.cnbc.com/2026/07/08/openai-expanding-gpt-5point6-ai-model-release-ending-government-limits.html)、[Axios: OpenAI releases GPT-5.6 and ChatGPT Work tool](https://www.axios.com/2026/07/09/ai-openai-gpt-release)、[Google DeepMind: Gemini 3.1 Flash-Lite Image – Nano Banana 2 Lite](https://deepmind.google/models/gemini-image/flash-lite/)

### 2026-07-21: モダリティ別の代表サービス例を現行世代に更新し、エージェントAIとの関係を追加
- **内容**: テキスト・画像・動画・音声生成の代表サービス例をGPT-5.5系列/Claude Sonnet 5・Opus 4.8・Fable 5/Gemini Flash・Pro、Nano Banana Pro/2/2 Lite、Google Veo 3.1・Runway Gen-4.5・Kling 3.0、ElevenLabs・Suno/Udioなど2026年7月時点の世代に更新。OpenAI Soraのアプリ提供終了(2026年4月26日)・API提供終了予定(2026年9月24日)を「代表例も入れ替わる」実例として明記。生成AIの発展形である「エージェントAI(エージェンティックAI)」との違いを仕組み・使いどころ・注意点の各節に追加し、関連トピックを実在ページへのリンクに差し替え。ルールベース/機械学習/生成AIの3分類の枠組み自体は2026年7月時点でも通用することをWeb検索で再確認した
- **出典**: [JAPAN AI ラボ: ルールベース型AIとは？仕組み・機械学習との違い・活用事例まで解説](https://japan-ai.co.jp/media/7009/)、[OvalEdge: Agentic AI vs Generative AI: Key Differences, Use Cases & How to Choose in 2026](https://www.ovaledge.com/blog/agentic-ai-vs-generative-ai)、[OpenAI Help Center: What to know about the Sora discontinuation](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)、[Anthropic: Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents)(本リポジトリの[画像生成AIの基本](../part08-specialized-ai-tools/image-generation-ai-basics.md)・[動画生成AIの基本](../part08-specialized-ai-tools/video-generation-ai-basics.md)・[音声・音楽生成AIの基本](../part08-specialized-ai-tools/audio-music-generation-ai-basics.md)・[Claude(Anthropic)の基本](../part03-ai-chat-tools/claude-basics.md)・[Google Geminiの基本](../part03-ai-chat-tools/google-gemini-basics.md)で既に裏取り済みのモデル名・料金情報も参照)

### 2026-07-04: 初版執筆
- **内容**: AIの分類階層(AI/機械学習/ディープラーニング/生成AI)、ルールベースAIと機械学習AIの違い、識別系AIと生成系AIの違い、モダリティ別の代表サービスを整理
- **出典**: [マネーフォワード クラウド](https://biz.moneyforward.com/ai/basic/649/)、[Microsoft AI 101](https://www.microsoft.com/en-us/ai/ai-101/generative-ai-vs-other-types-of-ai)、[Hakky Handbook](https://book.st-hakky.com/data-science/difference-between-rule-based-and-ml)、[クラウドコンタクトセンター](https://www.cloud-contactcenter.jp/blog/explanation-of-what-generative-ai-is.html)、[aismiley](https://aismiley.co.jp/ai_news/generative-ai-compare/)
