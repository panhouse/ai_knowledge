---
title: ChatGPTの初期設定とカスタム指示の書き方
part: 3
chapter: 第2章 初期設定とデータ保護
tags: [ChatGPT, カスタム指示, パーソナライズ, メモリ, 初期設定]
created: 2026-07-06
updated: 2026-12-28
---

# ChatGPTの初期設定とカスタム指示の書き方

## これは何か

カスタム指示(Custom Instructions)とは、「自分が何者か」「どう答えてほしいか」をあらかじめ登録しておくことで、毎回の会話で同じ前提説明を繰り返さずに済む機能である。これを設定しないままChatGPTを使っていると、「私はマーケティング担当なのですが」「です・ます調で」「結論から書いて」といった前置きを、質問のたびに手で入力し続けることになる。カスタム指示は無料プランを含む全プランで使え、設定内容は保存した瞬間からすべての会話に適用される。2025年11月の仕様変更以降、この反映は新規チャットだけでなく**進行中の既存の会話にも即座に及ぶ**ようになっており(それ以前は新規チャットにしか効かなかった)、「途中まで話していたチャットに設定変更を反映させたければ新しいチャットを開き直す」という以前の運用は不要になっている。

似た働きをする機能に「メモリ(Memory)」があるが、両者は仕組みが異なる。カスタム指示は自分で書いて明示的に登録する「固定の設定」、メモリは会話の中でChatGPTが自動的に学習していく「動的な記憶」である。この違いを理解していないと、「前に話した内容をなぜ覚えていないのか」「なぜ設定した通りに答えてくれないのか」といった誤解が生まれやすい。

## 仕組み・背景

カスタム指示に書いた内容は、ユーザーには見えない形で会話の裏側に追加され、以後のやり取りの前提として扱われる。2026年12月時点では、次の3つの仕組みが「パーソナライズ」という設定画面にまとまっている。

| 仕組み | 何を設定するか | 更新のされ方 |
|---|---|---|
| カスタム指示 | 自分の属性・背景、回答してほしい形式やトーン | 自分で書いて手動で更新する。変更は、既存の会話でもそれ以降の新しい回答に反映される |
| 基本のスタイル(Base style and tone) | Default・Professional・Friendly・Candid・Quirky・Efficient・Cynicalから選ぶ口調と、温かみ・熱量・見出しやリスト・絵文字の量の調整(「Nerdy」は2026年3月に廃止) | 選択式。既存の会話にも反映される。話し方だけが変わり、できることは変わらない |
| メモリ(Memory) | 過去の会話、保存されたメモリ、カスタム指示、連携アプリなどから、関連する情報を自動で使う機能(使える範囲はプランや地域で異なる) | 自動で更新される(2026年6月に刷新)。「メモリサマリー」で内容を確かめ、直したり「今後は触れない」を選んだりできる |

カスタム指示とメモリは併用され、両方の内容が回答生成時に加味される。優先順位としては、プロジェクト(特定の案件やテーマ専用のワークスペース)内で個別に指示を設定した場合、その指示がプロジェクト内ではグローバルなカスタム指示より優先される。

以前Pro向けにあった、毎朝話題を提案する「ChatGPT Pulse」は、2026年6月17日に終了が発表され、役割は「スケジュールされたタスク」に移った。Pulseの設定を案内する解説記事は古い情報である。

## 使いどころ・使い分け

| やりたいこと | 向いている機能 |
|---|---|
| 自分の役職・業界・文体の好みなど、常に一貫して適用したい前提がある | カスタム指示 |
| 会話の中で自然に出てきた情報(担当プロジェクト名、好みの言い回しなど)を、指示として書くほどではないが覚えておいてほしい | メモリ(保存されたメモリ/チャット履歴を参照) |
| 特定の案件・クライアントワークだけに閉じた設定にしたい。他の会話に情報が漏れると困る | プロジェクト機能内の指示欄(プロジェクト外のチャットには影響しない) |
| 決まった作業のやり方を部品にして、社内の他メンバーとも共有したい | スキル(以前の「GPTs」は2026年12月11日に標準の終了日を迎えた)。詳しくは[Skills(スキル)機能とは何か](../part11-ai-agents/claude-skills-and-agent-skills-basics.md) |
| 自分の設定や過去の会話の影響を受けない答えがほしい | 一時的なチャット(Temporary Chat)。最初のメッセージを送る前に「Unpersonalized(パーソナライズなし)」を選ぶと、カスタム指示・メモリ・プラグインを使わない |
| 組織として統一したルール(表記ゆれの防止、社内用語集の遵守など)をメンバーに使ってほしい | 本ページの記入例を社内のひな形として配る、またはプロジェクトの指示欄・スキルに書いて共有する |

判断に迷ったら、「守らせたい永続的なルール」はカスタム指示に、「会話の流れで覚えてほしい個別の事実」はメモリに任せる、という切り分けが基本になる。

## 実務での使い方

### 設定画面の場所(2026年12月時点)

OpenAIの公式ヘルプが案内する手順は次のとおり([ChatGPT Custom Instructions](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions))。

**パソコン(ブラウザ・デスクトップアプリ)**

1. 「設定」を開く
2. 「パーソナライズ」を選ぶ
3. 「カスタム指示」の「ChatGPT」の欄に書いて保存する

**スマートフォン(iOS・Android)**

1. 「設定」を開く
2. 「ChatGPTをカスタマイズ」を選ぶ
3. 「カスタマイズを有効にする」がオンになっているのを確かめて、指示を書く

「カスタマイズを有効にする」をオフにすると、書いた文章を残したまま、適用だけを止められる。

### 書ける文字数

| プラン | 上限 |
|---|---|
| Free・Go | 1,500文字 |
| Plus・Pro・Business・Enterprise・Edu | 5,000文字(2026年7月15日に1,500文字から引き上げ) |

古い解説記事には、「何を知っておいてほしいか」「どう応答してほしいか」の2つの欄に分けて書く手順が多い。画面の欄が分かれていない場合は、下の記入例を1つにつなげて貼ればよい。

### コピペで使える記入例

自分についての部分:

```
## 私について
- 職種:マーケティング部門のマネージャー(BtoB SaaS企業)
- ChatGPTを使う主な目的:市場調査の要約、社内向け資料のドラフト作成、英語メールの下書き
- 前提知識:マーケティング用語には詳しいが、統計・データ分析の専門用語は初心者向けに一言説明してほしい

## 会社について
- 業種:法人向けSaaS(会計クラウドサービス)
- 想定読者:社内の経営層・営業チーム・代理店パートナー
- 出力に含めてはいけない情報:顧客の個人情報・具体的な契約金額
```

回答のしかたについての部分:

```
## 回答のトーン・形式
- 「である調」ではなく「です・ます調」の丁寧語で書く
- 結論を最初に一言でまとめてから、理由・詳細を箇条書きで続ける
- 資料のドラフトを頼まれたときは見出し付きのMarkdown形式で書く
- 断定できない情報は「推測です」「要確認です」と明示する
- 頼んだ内容に複数の解釈があり、結果が大きく変わるときは、先に1つだけ質問する
- 絵文字は使わない。専門用語には初出で一言説明を付ける
```

このように「## 私について」「## 会社について」「## 回答のトーン」のように見出しを付けて箇条書きにすると、後から見返して直しやすく、社内の他メンバーにテンプレートとして配布しやすい。

### 主要ツールでの対応関係

| 概念 | ChatGPT | Gemini | Microsoft Copilot | Claude |
|---|---|---|---|---|
| いつも効かせる自己紹介・回答スタイル | 設定→パーソナライズ→カスタム指示 | 設定→「パーソナル インテリジェンス」→「Gemini へのカスタム指示」 | 設定→「パーソナライゼーション」→「カスタム指示」 | 設定の「Your Claude」→「Instructions」 |
| 案件ごとの指示 | プロジェクトの指示欄 | スキル(旧Gem。Workspaceアカウントは2027年3月までGemも利用可) | Agent Builderなどで作るエージェントごとの指示 | プロジェクトの指示欄 |
| 自動でたまる記憶 | メモリ | メモリ | メモリ | メモリ |

各ツールの手順と学習利用の設定は[主要AIチャットツールの初期設定とデータ利用の比較](ai-chat-tools-privacy-and-setup-comparison.md)、記憶の違いは[メモリ・プロジェクト機能比較](ai-chat-tools-memory-and-context-comparison.md)にまとめている。

### 料金面

カスタム指示は、無料プランを含む全プランで追加料金なしに使える。プランによる違いは、書ける文字数だけである。

## 注意点・よくある誤解

- **機密情報を書き込む場所ではない**: カスタム指示の内容は、モデルの改善に使われることがある(設定でオプトアウトできる)。また、使っている他社製プラグインに、指示の中の関連する情報が渡る場合もある。個人情報や社外秘の数値は書かない。
- **メモリをオフにしても、過去のチャットは消えない**: 記憶ごと消したいときは、メモリサマリーから「削除してメモリをオフにする」を選ぶ。
- **チャットを消しても、そこから保存されたメモリが残ることがある**: チャットの削除とメモリの削除は別の操作なので、両方を確かめる。
- **一時的なチャットでも、カスタム指示が効いていることがある**: 使うかどうかは会話を始める前に選び、始めた後は変えられない。まっさらな状態で試したいときは、最初に「Unpersonalized」を選ぶ。
- **プロジェクトの指示はカスタム指示より優先される**:グローバルなカスタム指示と矛盾する内容をプロジェクトの指示に書くと、そのプロジェクト内ではプロジェクト側が勝つ。挙動が想定と違う場合はプロジェクト設定を確認する。
- **「口調プリセット」は話し方だけを変える**:Professional・Friendlyなどのプリセットや温かみ・熱量のスライダーは、推論の質や機能を変えるものではなく、あくまで文体の調整である。回答の正確さを上げたい場合はモデル選択やプロンプトの書き方で対応する。
- **メールやコードなどの成果物には、口調の設定が表れないことがある**: 履歴書・メール・コードなどでは、その場の指示や文脈が優先される。文体をそろえたい文書は、依頼文にも条件を書く。
- **あいまいな指示は、AIが自分の解釈で補う**: 必ず守ってほしい条件ほど、数値・使ってはいけない言葉・禁止事項などを具体的に書く。
- **仕様は頻繁に変わる**:入力欄の文言や文字数上限、プリセットの種類は改定が多い項目のため、実際の設定時は画面表示を確認すること。

## 最初の一歩

「設定→パーソナライズ→カスタム指示」を開き、上記の記入例を自分の業務内容に置き換えて貼り付けてみる。次の新規チャットで、前置き説明なしにどれだけ意図通りの回答が返るかを試すのがよい確認方法になる。

## 関連トピック

- [ChatGPTのプラン比較](chatgpt-plan-comparison.md)

## 更新履歴

### 2026-12-28: 設定手順・文字数・メモリの説明を公式ヘルプの現行内容に更新
- **内容**: 終了したChatGPT Pulse・GPTs・口調「Nerdy」の記述を整理し、設定手順と文字数上限、メモリの刷新(2026年6月)、一時的なチャットの「Unpersonalized」を反映。他ツールとの対応表をスキル中心に差し替え、記入例に確認質問の条件を追加。
- **出典**: [ChatGPT Custom Instructions(OpenAI公式ヘルプ)](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions)、[Customizing your ChatGPT personality(OpenAI公式ヘルプ)](https://help.openai.com/en/articles/11899719-customizing-your-chatgpt-personality)、[Memory FAQ(OpenAI公式ヘルプ)](https://help.openai.com/en/articles/8590148-memory-faq)、[ChatGPT release notes(OpenAI公式ヘルプ)](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

### 2026-09-12: 既存チャットへの即時反映・GPT-6 Astra・Pulse・Claudeメモリ導入を反映して最新化
- **内容**: (1)2025年11月の仕様変更でカスタム指示・基本のスタイルの変更が新規チャットだけでなく既存の会話にも即座に反映されるようになった点を「これは何か」「仕組み・背景」で修正、(2)2026年投入のGPT-6 Astraによる指示追従の強化と、曖昧な指示を自己判断で補う挙動への注意を追加、(3)先回り提案機能「ChatGPT Pulse」をカスタム指示・メモリと混同しないための解説を追加、(4)Business/Enterprise管理者による共有指示セット・RBAC・メモリのデフォルト有効無効の違いを更新、(5)ツール横断比較表でClaudeが2026年3月に全ユーザー向けメモリを導入し2026年8月にCoworkと記憶を統合した点を反映。文字数上限(Free/Go 1,500文字、有料プラン5,000文字)は2026年9月時点でも変更なしを確認
- **出典**: [OpenAI Help Center: ChatGPT Custom Instructions](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions)、[devicebase.net: Personality and custom instructions now apply to all chats](https://devicebase.net/en/openai-chatgpt/updates/personality-and-custom-instructions-now-apply-to-all-chats/82c)、[OpenAI: GPT-6 Astra: A new generation of intelligence](https://openai.com/index/gpt-6-astra/)、[OpenAI Help Center(日本語): ChatGPT Pulse](https://help.openai.com/ja-jp/articles/12293630-chatgpt-pulse)、[TechCrunch: Claude Cowork finally remembers what you told the app in chat](https://techcrunch.com/2026/08/25/claude-cowork-finally-remembers-what-you-told-the-app-in-chat/)、[intuitionlabs.ai: ChatGPT Enterprise: Admin Controls & Security Settings](https://intuitionlabs.ai/articles/chatgpt-enterprise-admin-controls-security)

### 2026-07-28: 文字数上限の引き上げを反映
- **内容**: 2026年7月15日頃、Pro・Enterprise・Business・Educationなどの有料プランでカスタム指示の各欄の文字数上限が1,500文字から5,000文字に引き上げられたこと(既存チャットにも遡って適用、Free・Goは1,500文字のまま)を反映
- **出典**: [CryptoBriefing: OpenAI ChatGPT Custom Instructions 5,000 Characters](https://cryptobriefing.com/openai-chatgpt-custom-instructions-5000-characters/)、[FindSkill: ChatGPT Custom Instructions 5,000 Characters](https://findskill.ai/blog/chatgpt-custom-instructions-5000-characters/)

### 2026-07-06: 初版執筆
- **内容**: ChatGPTのカスタム指示・パーソナライズ画面の設定場所、記入例(コピペ用)、メモリ機能との違いと使い分け、プロジェクト/一時的なチャットとの関係、Gemini・Microsoft Copilot・Claudeとの対応表を整理
- **出典**: [OpenAI Help Center: ChatGPT Custom Instructions](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions), [OpenAI Help Center: Is memory different from Custom Instructions?](https://help.openai.com/en/articles/8983151-is-memory-different-from-custom-instructions), [OpenAI Help Center: Memory FAQ](https://help.openai.com/en/articles/8590148-memory-faq), [OpenAI Help Center: Memory FAQ (Business Version)](https://help.openai.com/en/articles/9295112-memory-faq-business-version), [OpenAI Help Center: Customizing Your ChatGPT Personality](https://help.openai.com/en/articles/11899719-customizing-your-chatgpt-personality), [OpenAI: Memory and new controls for ChatGPT](https://openai.com/index/memory-and-new-controls-for-chatgpt/), [OpenAI Help Center(日本語): 保存されたメモリーを参照はどのように機能しますか?](https://help.openai.com/ja-jp/articles/11146739-%E4%BF%9D%E5%AD%98%E3%81%95%E3%82%8C%E3%81%9F%E3%83%A1%E3%83%A2%E3%83%AA%E3%83%BC%E3%82%92%E5%8F%82%E7%85%A7%E3%81%AF%E3%81%A9%E3%81%AE%E3%82%88%E3%81%86%E3%81%AB%E6%A9%9F%E8%83%BD%E3%81%97%E3%81%BE%E3%81%99%E3%81%8B), [Google Gemini アプリ ヘルプ: カスタム指示でGeminiの回答をカスタマイズする](https://support.google.com/gemini/answer/16598625?hl=ja), [Microsoft Support: Microsoft 365 Copilotの応答方法をカスタマイズする](https://support.microsoft.com/ja-JP/Microsoft-365-Copilot/customize-how-microsoft-365-copilot-responds-to-you), [Claude Help Center: Understanding Claude's personalization features](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features)
