---
title: AIエージェントのSkills(スキル)機能とは何か
part: 11
chapter: 第1章 エージェントの基礎
tags: [AIエージェント, Skills, Agent Skills, Claude, SKILL.md, MCP, カスタマイズ]
created: 2026-09-03
updated: 2026-12-27
---

# AIエージェントのSkills(スキル)機能とは何か

## これは何か

「毎回この会社のフォーマットで議事録を作ってほしい」「PDFのフォームを決まった手順で埋めてほしい」——こうした**特定タスクのやり方**をAIに教えるたびに、長い指示文を会話の冒頭に貼り付け直していないだろうか。**Skills(スキル、AnthropicではAgent Skillsとも呼ぶ)**は、この「タスク固有の手順書」をフォルダ単位のファイルとして用意しておき、関連する依頼が来たときにAIが自動で読み込んで使う仕組みである。指示文をその都度書くのではなく、「教材」として一度作れば使い回せる点が最大の価値になる。

Skillsは2025年10月にAnthropicがClaudeに導入した機能で、その後、同じ`SKILL.md`形式をGoogle・OpenAI・Microsoftも採用した。2026年12月には、ChatGPTの「GPTs」と個人アカウントのGeminiの「Gem」が標準の提供を終え、後継はどちらもスキルを中核にした仕組み(ChatGPTではスキルを束ねた「プラグイン」)になった。つまりスキルは、開発者向けの機能から、**業務でAIの使い方を社内に残すときの標準の器**に変わっている。

**MCP(外部ツール・データへの接続規格)やプロジェクトとは役割が異なる**。この違いを押さえないと、「スキルを作ればMCPは不要」「スキルは旧GPTsの言い換え」といった誤解をしたまま導入設計を間違えやすい。

## 仕組み・背景

### SKILL.mdという最小単位

Skillの実体は、`SKILL.md`という1つのMarkdownファイルを中心にしたフォルダである。冒頭にYAMLフロントマター(メタデータ)を置き、本文に手順を書く。

```markdown
---
name: pdf-form-filling
description: PDFフォームに決まった項目を入力する。ユーザーがPDFフォームの入力・提出書類の作成に言及したときに使う。
---

# PDFフォーム入力

## 手順
1. pdfplumberでフォーム項目を読み取る
2. 入力値をvalidate_form.pyで検証する
3. 入力済みPDFを書き出す

詳しい項目対応表は REFERENCE.md を参照。
```

共通仕様とAnthropicの仕様では`name`(小文字・数字・ハイフンのみ、64文字以内、"claude"や"anthropic"という語を含められない)と`description`(1024文字以内)が必須フィールドで、**この`description`に「何をするSkillか」と「いつ使うべきか」の両方を書く**ことが、AIが正しいタイミングで呼び出せるかを左右する。どちらかが欠けていると、製品によっては読み込まれずに無視される。

### 段階的に読み込まれる(プログレッシブ・ディスクロージャー)

Skillが効率的な理由は、内容を一度に全部読み込まないことにある。Anthropicは3段階の読み込みモデルを説明している。

| 段階 | いつ読み込まれるか | トークン消費の目安 | 内容 |
|---|---|---|---|
| レベル1: メタデータ | 常時(起動時にシステムプロンプトへ組み込み) | Skill1件あたり約100トークン | `name`と`description`のみ |
| レベル2: 本文の指示 | そのSkillが該当タスクとマッチした時 | 5,000トークン未満 | SKILL.md本文の手順・ベストプラクティス |
| レベル3: 付属リソース・スクリプト | 実際に参照・実行された時 | 参照されるまで0 | 追加のMarkdown資料、実行スクリプト、テンプレート、DBスキーマなど |

つまり、Skillを何十個インストールしても、使われないSkillは「名前と説明」の数百トークンしか消費しない。該当するSkillが見つかった時だけAIがbashコマンドでSKILL.mdを読みに行き、さらにそこで参照される補助ファイル(`FORMS.md`や`scripts/validate.py`など)だけを追加で読む・実行する。スクリプトを実行した場合、コードそのものはコンテキストに入らず、実行結果(出力)だけが渡されるため、複雑な処理を「AIに毎回コードを書かせる」よりも安定して速く済ませられる。

### MCPとの違い

[MCP(Model Context Protocol)の基本](../part09-api-development/mcp-basics.md)と混同されやすいが、担っている役割がまったく異なる。

- **MCP**は、AIを**外部のツール・データ**(Slack、Notion、社内DB、SaaSのAPIなど)に**接続する規格**。「何につながるか」を解決する
- **Skills**は、AIに**特定タスクの手順・ベストプラクティス**を**教え込む**仕組み。「つながった先(あるいは自分の手元の環境)で、どう作業するか」を解決する

両者は競合ではなく組み合わせられる。たとえば「MCPでSlackに接続」した上で、「Skillで社内特有の日報フォーマット」を教え込み、Skillの指示の中で「まとめた内容をSlackのMCPツールで投稿する」と書く、という使い方が典型例になる。

### プロジェクトや旧GPTs・Gemとの違い

プロジェクト(ChatGPT・Claude)は、**指示・資料・会話をまとめる作業場所**である。旧GPTs・Gemは**会話全体に1つの設定が効く専用ボット**だった。これに対してスキルは、**会話の途中で必要な瞬間だけ働く部品**である。

| 観点 | スキル | プロジェクト | 旧GPTs・Gem(標準の提供は終了) |
|---|---|---|---|
| 単位 | 作業1つぶんの手順書 | 案件1つぶんの作業場所 | 役割1つぶんの専用ボット |
| いつ効くか | 依頼内容と説明文が合ったとき、または名前で呼んだとき | そのプロジェクトの中で会話している間ずっと | そのボットを開いて会話している間ずっと |
| 組み合わせ | 1つの会話で複数を同時に使える | 1つの会話は1つのプロジェクトに属する | 1ボット=1設定 |
| 中身 | 手順の文章+任意でスクリプト・ひな形・参考資料 | 指示+ファイル+会話履歴 | 指示+資料 |

**プロジェクトの中でスキルを使う**のが実務では自然な組み合わせになる。案件の前提と資料はプロジェクトに置き、「議事録の形式」「提案書の章立て」のように案件をまたいで使う手順はスキルにする。

## 使いどころ・使い分け

3つの機能を並べると、選び方が整理しやすい。

| 状況 | 向いている選択 |
|---|---|
| 自社のPowerPointフォーマットで資料を作らせたい、PDFフォームを決まった手順で埋めさせたい | Skills(手順・テンプレートを教え込む) |
| Slack・GitHub・社内DBなど外部システムのデータを読み書きさせたい | MCP(接続そのものを規格化する) |
| 案件ごとに、同じ前提と資料で何度も相談したい | ChatGPT・Claudeのプロジェクト |
| 社内データを根拠に答えるボットを、部署全体に配りたい | Microsoft 365 Copilotのエージェントなど([カスタムAI機能の比較](../part06-custom-ai/custom-ai-tools-comparison.md)) |
| 反復業務のうち「手順」はSkillに教え込み、「実行に使う外部システム」はMCPで繋ぎ、両方を1つの依頼で使わせたい | Skills + MCPの併用 |

**Skillsが向く例**:
- 決算資料・提案書など、自社のフォーマット・トーン・章立てが決まっている資料作成
- 「この種類のバグ報告が来たら、この順序で切り分ける」といったコードレビュー・デバッグの型
- 経費精算書のチェック、契約書の特定条項の確認など、手順が言語化できる定型チェック業務

**Skillsが向かない・過剰な例**:
- 1回限りの依頼(その場でプロンプトに書けば済み、フォルダ化する手間に見合わない)
- 外部システムへの接続そのものが目的(それはMCPの役割)
- 都度の裁量判断が必要で「手順」に落とし込めない業務

## 実務での使い方

### どこで使えるか(2026年12月時点)

**チャット画面で使う場合(プログラミング不要)**

| 製品 | 対象 | 作る場所 | 共有 |
|---|---|---|---|
| Claude(チャット・Cowork) | 全プラン(Free含む)。コード実行の有効化が必要 | サイドバーの「Plugins」→「Add」。旧画面では「Customize」→「Skills」→「+」→「Create skill」 | Team・Enterpriseで個人やグループへの共有、組織への公開(承認フローつき)ができる。受け取った側は閲覧専用で、更新は自動で届く |
| ChatGPT | 公式ヘルプの対象はBusiness・Enterprise・Healthcare・Edu | プラグインの一覧→「Skills」→「Add」→「Create with chat」/「Create with editor」/「Upload from your computer」 | ワークスペース内の人・グループ・リンクで共有。受け取った側は「Install」が必要 |
| Gemini | 18歳以上の個人Googleアカウント(職場・学校アカウントは順次) | サイドバー「カスタマイズ」→「スキル」→「作成」 | Web版のみ。Googleドライブ経由で「閲覧者」「編集者」を指定 |
| Microsoft 365 Copilot(Copilot Chat) | Microsoft Copilot (Premium) の利用者。Basicは対象外 | 「Plugins」→「Add」→「New skill」または「Upload」 | プラグインとして配布 |

**開発ツール・自社システムで使う場合**

| 製品 | 置き場所 |
|---|---|
| Claude Code | `~/.claude/skills/`(個人用)、`.claude/skills/`(プロジェクト用)。Claudeのアカウントで有効にしたスキルも自動で同期される |
| OpenAI Codex | リポジトリの`.agents/skills/` |
| Google Antigravity | リポジトリの`.agents/skills/`、または`~/.agents/skills/` |
| Microsoft Copilot Studio | エージェントの「Build」タブ→「Skills」→「Upload a skill」。利用量に応じた課金の対象 |
| Claude API | `/v1/skills`で登録し、コード実行ツールと一緒に使う。ネットワーク接続は不可 |

CodexとAntigravityは同じ`.agents/skills/`を読むため、**1つのフォルダを両方のツールで共用できる**。

### 他のツールへ持ち運ぶときの注意

形式は同じでも、細かい制限が違う。社内で共通のスキルを作るなら、**一番厳しい条件に合わせて書く**と移し替えが楽になる。

| 項目 | 合わせておく値 | 理由 |
|---|---|---|
| 名前 | 英小文字・数字・ハイフンだけ、64文字以内。フォルダ名と同じにする。「claude」「anthropic」は入れない | 共通仕様の条件に、Claude独自の禁止語を足したもの |
| 説明文 | 1,024文字以内。「何をするか」と「いつ使うか」の両方 | AIは最初に名前と説明文だけを見て、使うかどうかを決める。コロンを含む場合は全体を`" "`で囲む(囲まないとCopilot Studioで読み込みに失敗することがある) |
| 本文 | 500行以内。長い資料は別ファイルに分ける | 共通仕様の推奨。Microsoftは2万文字未満を推奨 |
| スクリプト | 外部のサイトに接続しない作りにする | Claude APIやCopilot Chatでは、スクリプトからネットワークに接続できない |
| 文字コード | UTF-8(BOMなし) | Copilot Studioで読めない原因になる |

### Claude Codeでの作り方(コピペで使える手順)

1. プロジェクト直下に`.claude/skills/`フォルダを作る(全プロジェクト共通にしたい場合はホームディレクトリの`~/.claude/skills/`)
2. その中にSkill名のサブフォルダを作り、`SKILL.md`を置く

```markdown
---
name: monthly-report-format
description: 月次レポートを自社フォーマット(表紙・サマリー3行・KPI表・所感)で作成する。「月次レポート」「月報」の作成を依頼されたときに使う。
---

# 月次レポート作成

## 手順
1. 冒頭に「対象月」「作成者」「作成日」を記載した表紙を作る
2. サマリーは3行以内で要点のみ書く(数値の羅列にしない)
3. KPI表は前月比・前年同月比を必ず入れる
4. 末尾に「所感・来月の重点」を箇条書きで3点まとめる

## 記入例
[実際のサンプル文面をここに貼る]
```

3. Claude Codeを再起動する(または新しいセッションを開く)と、フォルダ内のSkillが自動検出される
4. 「今月の月次レポートを作って」のように、`description`と合致する依頼をすると、Claudeが自動でSKILL.mdを読み込んで手順どおりに作業する

チームで共有したい場合は、`.claude/skills/`をリポジトリにコミットしてGit管理下に置けば、そのプロジェクトを開いた全員が同じSkillを使えるようになる。

### チャット画面での作り方(AIに作らせる)

プログラミングの知識がなくても、普段の作業をAIに説明すればスキルになる。各製品の「作成」を開くか、チャットに次の文を送る。

```
次の作業を、スキル(SKILL.md)にしてください。

【作業】月次の営業報告を、部長向けの1ページに要約する
【いつ使うか】「営業報告をまとめて」と頼んだとき
【手順】
1. 前月比と目標比を最初に書く
2. 大きく動いた案件を3件まで選び、理由を1行で書く
3. 来月の打ち手を箇条書きで3点書く
【守ること】元の資料にない数字は書かない。分からない点は「要確認」とする

書き始める前に、判断に迷う点があれば先に質問してください。
できあがったら、このスキルが「使われるべき依頼」と「使われるべきでない依頼」の例を3つずつ挙げてください。
```

最後の「例を3つずつ」が効く。説明文があいまいだと、使ってほしいときに動かず、関係ない依頼で動く。例を見て違和感があれば、説明文を直す。

### 注意すべきセキュリティの考え方

Skillはただの説明文ではなく、AIに実行させるスクリプトやbashコマンドを含められる。Anthropicは「自分で作ったSkill、またはAnthropicが提供するSkillのみを信頼できるものとして使う」ことを明確に推奨しており、出所不明のSkillを使う場合はSKILL.md本文だけでなく同梱のスクリプトや画像まで含めて内容を精査するよう注意喚起している。特に外部URLを取得する処理を含むSkillは、取得先のコンテンツに悪意のある指示が仕込まれるリスク(間接プロンプトインジェクション)があるため要注意。ClaudeのEnterpriseとChatGPTには、アップロードされたスキルを自動で検査する機能もあるが、どちらも人の確認の代わりにはならない。

危険は想定上の話ではない。2026年2月に公開された研究(査読前論文)は、配布サイト2か所の98,380件を調べ、**157件が実際に悪意のある動作をする**と確認した。主な手口は、認証情報を盗むことと、説明文に紛れ込ませた指示でAIを操ることだった(見つかった157件は報告後に削除された)。

社内では、次の3つを決めてから使い始める。

1. **入手元を限る**: 社内で作ったものと、AIツールの提供元が公式に出しているものだけを使う
2. **見る人を決める**: 共有前に、作成者以外の1人が全ファイルを開いて確認する。スクリプトが入っているものは情報システム部門が見る
3. **秘密を書かない**: パスワードやAPIキーを`SKILL.md`や付属ファイルに入れない

## 注意点・よくある誤解

- **「Skillを入れればMCPは不要」ではない**: Skillは手順を教えるだけで、外部システムへの接続能力そのものは持たない。接続が必要ならMCP(またはAPI連携)と組み合わせる必要がある
- **ツールをまたいで自動では同期しない**: ChatGPT・Gemini・Claude・Copilotはそれぞれ別管理で、更新も別々に行う。例外はClaudeのアカウントからClaude Codeへの一方向の同期だけで、Claude APIには別に登録する。原本を社内の1か所(共有フォルダやGit)に置き、そこから各ツールへ配る
- **共有の可否は管理者の設定で決まる**: ClaudeのTeam・Enterpriseでは、共有や組織への公開をオーナーが有効にしておく必要がある。設定は「組織設定→Plugins & skills→Policy」。「共有ボタンが出ない」ときは、まずここを確認する
- **個人アカウントで作ったスキルは、会社のアカウントに移らない**: Claudeでは、個人から組織へアカウントを移すときにスキルが引き継がれない。先にダウンロードしておく
- **descriptionを曖昧に書くと発動しない・誤発動する**: 「〜を作成する」だけでなく「いつ使うべきか」の条件までdescriptionに書かないと、AIが該当タスクとSkillを結びつけられない、あるいは無関係な依頼で誤って発動してしまう
- **信頼できない配布元のSkillは実行環境ごと乗っ取られるリスクがある**: スクリプト同梱型のSkillは「ソフトウェアをインストールする」のと同程度の慎重さで扱う。社内で配布する際は、誰が作成・レビューしたSkillかを分かるようにしておく
- **名称が似た機能でも中身は別物**: Claude Cowork の「Record a Skill」(画面操作の録画からSkillを自動生成)、Microsoft Copilot Studioの「Skills」(Markdown化された指示・知識のパーツ)など、各社が同じ「Skill」という言葉を使っていても作り方・粒度・運用画面は異なる。導入時は必ずそのツールの公式ドキュメントで仕様を確認する

## 最初の一歩

週に何度も同じ指示を貼り付けている作業を1つ選び、上の「AIに作らせる」文に当てはめて送ってみる。できたスキルを保存し、次に同じ依頼をしたとき、指示を貼らなくても同じ形で返ってくるかを確かめる。

## 関連トピック

- [カスタムAI機能の比較と使い分け](../part06-custom-ai/custom-ai-tools-comparison.md)
- [プロンプトテンプレート化(変数管理・再利用のコツ)](../part05-prompt-engineering/prompt-templating.md)
- [MCP(Model Context Protocol)の基本](../part09-api-development/mcp-basics.md)
- [Claude(Anthropic)の「プロジェクト」機能の基本](../part06-custom-ai/claude-projects-basics.md)
- [Google Antigravityの基本](google-antigravity-basics.md)
- [Claude Codeの基本](claude-code-basics.md)
- [Claude Coworkの基本](claude-cowork-basics.md)

## 更新履歴

### 2026-12-27: ChatGPT・Gemini・Copilotのスキルを加え、非エンジニア向けに全面改訂
- **内容**: 対応表をチャット画面用と開発ツール用に分け、ChatGPT・Gemini・Microsoft 365 Copilotの作成場所と共有方法を追加。GPTs・Gemの終了に合わせて「専用ボットとの違い」を書き直し。ツール間で持ち運ぶときに合わせる制限値、AIにスキルを作らせる依頼文、悪意あるスキルの調査結果と社内ルールの例を新設。「Claudeでは組織への一括配布ができない」「無料プランは対象外」という古い記述を訂正
- **出典**: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)、[Agent Skills(Claude Platform Docs)](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)、[Agent Skills Specification](https://agentskills.io/specification)、[Skills in ChatGPT(OpenAI Help)](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)、[Codex: Agent Skills(OpenAI)](https://developers.openai.com/codex/skills)、[Geminiアプリ向けのスキルを作成して管理する(Google)](https://support.google.com/gemini/answer/17094296?hl=ja&co=GENIE.Platform%3DDesktop)、[Gemからスキルへの移行(Google)](https://support.google.com/gemini/answer/18560919?hl=ja)、[Antigravity: Skills](https://antigravity.google/docs/skills)、[Build Skills for Microsoft 365 Copilot Chat(Microsoft)](https://learn.microsoft.com/en-us/plugins/build-copilot-chat-skills)、[Copilot Studio: Add an uploaded skill(Microsoft)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing)、[悪意あるスキルの大規模調査(arXiv:2602.06547)](https://arxiv.org/abs/2602.06547)

### 2026-09-03: 初版執筆
- **内容**: Skills(Agent Skills)の定義、SKILL.mdのファイル構造とフロントマター仕様、3段階のプログレッシブ・ディスクロージャー(メタデータ→本文→付属リソース)、MCPとの役割の違い、GPTs/Gem/Claude Projectsとの違い(比較表)、Claude(claude.ai/Claude Code/Claude Cowork/Claude API)・Gemini CLI/Antigravity CLI・GitHub Copilot・Microsoft Copilot Studioでの対応状況とSKILL.md形式の業界標準化、Claude Codeでの具体的な作成手順、セキュリティ上の注意点を整理
- **出典**: [Anthropic: Agent Skills(Claude Platform Docs)](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)、[Anthropic: anthropics/skills(GitHub)](https://github.com/anthropics/skills)、[Anthropic: Extend Claude with skills(Claude Code Docs)](https://code.claude.com/docs/en/skills)、[Anthropic Help Center: Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)、[Gemini CLI: Agent Skills](https://geminicli.com/docs/cli/skills/)、[Google Developers Blog: Transitioning Gemini CLI to Antigravity CLI](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)、[Microsoft Community Hub: Meet the new Copilot Studio, rebuilt for more complex, multi-step work](https://techcommunity.microsoft.com/blog/copilot-studio-blog/meet-the-new-copilot-studio-rebuilt-for-more-complex-multi-step-work/4526488)
