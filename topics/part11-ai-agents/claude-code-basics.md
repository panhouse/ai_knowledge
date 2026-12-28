---
title: Claude Codeの基本
part: 11
chapter: 第2章 コーディングエージェント
tags: [AIエージェント, Claude Code, Anthropic, コーディングエージェント, CLI]
created: 2026-08-05
updated: 2026-12-28
---

# Claude Codeの基本

## これは何か

Claude Code は Anthropic 公式のコーディングエージェントで、**「このバグを直して」「この機能を追加して」と
自然文で頼むと、コードベースを自分で読み、複数ファイルを編集し、テストを走らせ、
最後にPRを出すところまで一気に進める**ツールである。

AIチャットにコードを貼って答えをもらう使い方との決定的な違いは、**人がコピペをしない**点にある。
チャットは「こう書けばいい」と教えてくれるだけで、ファイルを開いて貼り付け、動かして、
エラーを持ち帰って再度聞く往復は人がやる。Claude Code はその往復ごとAIが回す。
結果として、人の仕事は「指示を出す」と「出てきた差分をレビューする」の2点に寄る。

2026年12月時点では、確認なしで実行できる範囲を広げる「自動モード(Auto)」がターミナル・VS Codeの
既定になり、数十〜数百のサブエージェントを台本(スクリプト)で動かす「ダイナミックワークフロー」、
クラウドでの定期実行、Slackからの依頼受付(Claude Tag)など、**任せられる範囲そのものを広げる機能追加**が
続いている。便利さが増すほど、権限とレビュー体制の設計が重要になる点は後述する。

エンジニア向けの製品だが、非エンジニアでも「社内向けの小さなツールを作る」「大量のファイルを
一括で変換する」といった用途で使われている。ただし後述のとおり、**出てきたものの妥当性を
判断できない領域では使わない**のが原則である
([非エンジニアのための「バイブコーディング」実践ガイド](vibe-coding-for-non-engineers.md))。

## 仕組み・背景

### エージェントループ

Claude Code の中核は、[AIエージェントとは何か](ai-agent-basics.md)で扱った
「思考→ツール実行→結果観察」のループである。具体的には次を自分で選んで繰り返す。

1. ファイルを検索・読み込む(どのファイルを見るかをAIが決める)
2. ファイルを編集する
3. コマンドを実行する(テスト、ビルド、lint、git 操作)
4. 結果を見て、失敗していれば直して再実行する

「テストが落ちたら直して再実行」を人の介在なしに回せることが、チャットとの体験差を生んでいる。

### 動作する場所(提供形態、2026年12月時点)

どの入口も同じエージェントエンジンにつながっており、リポジトリの `CLAUDE.md`・設定・MCPサーバー構成が
共通で効く([Claude Code Overview(公式)](https://code.claude.com/docs/en/overview))。

| 入口 | 主な使い方 | 補足 |
|---|---|---|
| ターミナル(CLI) | 全機能が使える中心的な入口。`claude` で起動 | ネイティブインストーラ(推奨・自動更新)、Homebrew、WinGet、apt/dnf/apk で導入 |
| VS Code 拡張(Cursorにも対応) | エディタ内でインライン差分・@メンション・プランのレビュー・会話履歴 | 拡張機能ビューで「Claude Code」を検索 |
| JetBrains プラグイン | IntelliJ IDEA・PyCharm・WebStorm等で差分表示・選択範囲の共有 | CLIを別途インストールしておく必要がある |
| デスクトップアプリ(Code タブ) | 差分を視覚的にレビュー、複数セッションの並列実行、定期実行、クラウドセッションの開始 | macOS / Windows(x64・ARM64)、Ubuntu・Debianはベータ。claude.aiアカウントでは有料プランが必要。SSH接続先のマシンでの実行にも対応 |
| Web(claude.ai/code)・モバイル | ローカル環境なしでクラウド上のVMで実行。PCを閉じても作業が続く | iOS/Android の Claude アプリの Code タブからも操作。GitHub連携が前提 |
| CI/CD | GitHub Actions・GitLab CI/CD でPRレビューやIssueトリアージを自動化 | PRごとの自動コードレビュー(GitHub Code Review)も用意 |
| Slack(Claude Tag) | チャンネルで `@Claude` にバグ報告を投げるとPRで返ってくる | **Team・Enterprise限定**。詳細は後述 |
| Chrome | 動いているWebアプリのデバッグ | ブラウザ操作全般は[ブラウザ操作型AIエージェントの基本](browser-agent-basics.md) |

入口をまたいだ引き継ぎもできる。外出先からスマホでローカルのセッションを続ける「Remote Control」、
クラウドで始めた作業を手元に引き取る `claude --teleport`、ターミナルから新しいクラウドセッションを
起こす `claude --cloud "依頼内容"`、今のターミナルのセッションをデスクトップアプリで開く `/desktop` がある
(`--teleport` と `/desktop` は claude.ai のサブスクリプションが必要)。クラウドセッションは既定では
Anthropicが管理する環境で動くが、組織の自己ホスト型環境(セルフホスト環境)に振り向けることもできる。

2026年12月には、**音声で会話しながら作業させる機能**(Web・デスクトップ、Pro/Max/Ultra/Teamでベータ、
12月15日)と、**承認したデスクトップアプリをクリック・入力で操作させるコンピュータ操作**(Team・Enterprise
向けベータ、12月4日から順次展開。Pro・Max・Ultraでも利用できる。デスクトップアプリのCodeタブ〈Mac・Windows〉とMacのCLI。
既定はオフで、オーナーが「組織設定→Capabilities」で有効化)も加わった
([Claude Changelog](https://claude.com/changelog/voice-conversations-in-claude-code))。

### 押さえておきたい機能概念

| 概念 | 何をするもの | 置き場所・操作 |
|---|---|---|
| **CLAUDE.md** | プロジェクトの前提・規約を毎セッション読ませる指示ファイル。1ファイル200行未満が推奨。他のエージェント向けの `AGENTS.md` しかないリポジトリではそれを代わりに読む | `./CLAUDE.md`(チーム共有)、`~/.claude/CLAUDE.md`(個人・全プロジェクト)、`./CLAUDE.local.md`(個人・このプロジェクトだけ) |
| **自動メモリ(auto memory)** | 人が訂正した内容や好みを Claude が自分でメモし、次回以降に持ち越す。ローカルのセッションでは既定でオン | `/memory` で確認 |
| **Skills(スキル)** | 特定作業の手順・知識を必要なときだけ読み込ませる部品。`/スキル名` で手動実行、内容が依頼に合えば自動で使われる。旧来のカスタムスラッシュコマンドはスキルに統合された | `.claude/skills/<名前>/SKILL.md`(共有)、`~/.claude/skills/`(個人)。[AIエージェントのSkills機能とは何か](claude-skills-and-agent-skills-basics.md) |
| **サブエージェント** | 専用のコンテキスト・権限を持つ子エージェント。組み込みの Explore(調査)・Plan(計画)・General-purpose(実装まで)などに加え、Markdown+YAMLで自作できる | `.claude/agents/`(共有)、`~/.claude/agents/`(個人)。[マルチエージェント・オーケストレーションの基本](multi-agent-orchestration-basics.md) |
| **ダイナミックワークフロー** | Claudeが書いたJavaScriptの台本で多数のサブエージェントを並列に動かす。コードベース全体の監査・数百ファイルの移行・相互検証付きの調査向け。組み込みの `/deep-research` あり | 有料の全プランで利用可(Proは `/config` でオン)。`/workflows` で進捗確認 |
| **エージェントチーム(実験的)** | 複数のClaude Codeインスタンスをリード役が調整する。既定は無効 | 環境変数 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` で有効化 |
| **フック(Hooks)** | ツール実行の前後などのタイミングでシェルコマンド・HTTP・プロンプト判定などを挟み、ブロック・書き換え・ログ記録を行う(`PreToolUse`/`PostToolUse`/`SessionStart`/`Stop` 等) | 各 `settings.json` の `hooks`。`/hooks` で確認 |
| **MCP** | 外部ツール(GitHub、Jira、社内システム等)への接続口。ツール定義は既定で遅延読み込みされ、使うまでコンテキストをほとんど消費しない | `claude mcp add`。チーム共有は `.mcp.json`。`/mcp` で状態確認・OAuth認証。[MCPの基本](../part09-api-development/mcp-basics.md) |
| **定期実行(クラウドのスケジュールタスク、旧称ルーティン)** | スケジュール・API呼び出し・GitHubイベントを起点に、クラウドでタスクを自動実行。PCが閉じていても動く(リサーチプレビュー) | claude.ai/code/routines、または CLI の `/schedule` |
| **サンドボックス** | Bashコマンドが書き込めるフォルダ・接続できる外部サイトをOSレベルで制限する。既定はオフ(macOS/Linux/WSL2) | `/sandbox` で有効化 |

## 使いどころ・使い分け

### 向く仕事・向かない仕事

| 向く | 向かない |
|---|---|
| 既存コードの調査(「この処理はどこで呼ばれている?」) | 仕様そのものを決める(何を作るべきかの判断) |
| 定型的な修正の一括適用(命名変更、APIの移行) | 出てきたコードの妥当性を誰も判断できない領域 |
| テストの追加、失敗しているテストの修復 | 本番データを直接触る作業 |
| ドキュメント・コメントの整備 | 障害対応の初動(状況把握を人がやるべき場面) |
| 大量ファイルの機械的な変換・整形 | セキュリティ設計・認証周りの新規実装 |

### 入口の使い分け

| こういう場合 | この入口 |
|---|---|
| 手元のリポジトリで対話しながら進めたい | ターミナル、またはVS Code / JetBrains |
| 差分を画面で見ながら、複数タスクを並べて管理したい | デスクトップアプリのCodeタブ |
| 長時間かかる作業を投げて席を外したい、手元にないリポジトリを触りたい | Web(claude.ai/code)のクラウドセッション |
| 毎朝のPRレビュー、夜間のCI失敗分析など決まった作業を回したい | クラウドのスケジュールタスク(`/schedule`) |
| チームのSlackで出たバグ報告をそのままPRにしたい | Claude Tag(Team・Enterprise) |
| PRごとに自動でレビュー・トリアージしたい | GitHub Actions / GitLab CI/CD / GitHub Code Review |

### 他のツールとの使い分け

| こういう場合 | これを使う |
|---|---|
| 自分でコードを書きながら補完してほしい | GitHub Copilot / Cursor([Part 8](../part08-specialized-ai-tools/coding-assistant-ai-comparison.md)) |
| タスクを丸ごと任せて、結果をレビューしたい | Claude Code |
| コードではない業務(資料作成・調査)を任せたい | [Claude Cowork](claude-cowork-basics.md) |
| ChatGPT系で揃えたい | [OpenAI Codex](openai-codex-basics.md) |
| Google系・IDEのGUIで管理したい | [Google Antigravity](google-antigravity-basics.md) |

製品横断の比較は[主要AIエージェントの比較と選び方](ai-agent-tools-comparison.md)を参照。

## 実務での使い方

### 始め方(ターミナルの場合)

1. インストーラを実行する(ネイティブ版が推奨で、バックグラウンドで自動更新される)。
   - macOS / Linux / WSL: `curl -fsSL https://claude.ai/install.sh | bash`
   - Windows PowerShell: `irm https://claude.ai/install.ps1 | iex`
   - Homebrew(`brew install --cask claude-code`)や WinGet(`winget install Anthropic.ClaudeCode`)も使えるが、
     自動更新されないので定期的に手動で更新する
   - ネイティブのWindowsでは Git for Windows を入れておくと Bash ツールが使える(ない場合は PowerShell を使う)
2. 新しいターミナルを開いて `claude --version` でバージョンが表示されるか確認する
3. プロジェクトのディレクトリに移動して `claude` を実行
4. 初回はログインを求められる。**有料のClaudeプラン(Pro / Max / Ultra / Team / Enterprise)か、
   Claude Console(API)のアカウントが必要**(無料プランでは使えない)
5. `/init` を実行すると、リポジトリを解析して `CLAUDE.md` の雛形を作ってくれる

**最初にやるべきは `CLAUDE.md` の整備である。** ここに書いた内容は毎回読まれるので、
「このプロジェクトのルール」を一度書けば毎回指示しなくて済む。特定の作業でしか使わない詳しい手順は
スキルに分けると、普段のコンテキストを圧迫しない。

### コピペで使える CLAUDE.md の例

```markdown
# このプロジェクトについて
- 社内の請求書集計ツール。Python 3.12 / pandas を使用
- 実行は `make run`、テストは `pytest tests/` で走る

## 守ってほしいこと
- 既存のコードスタイルに合わせる(コメントの粒度・命名も周囲に揃える)
- 依存ライブラリを勝手に追加しない。必要なら理由を先に説明する
- `data/` 配下の実データは読み取り専用。絶対に書き換えない
- テストを追加せずに機能を変更しない

## やってはいけないこと
- git push、本番環境への接続、外部へのデータ送信は行わない
- 秘密情報(.env の値)を出力・ログに含めない
```

### 設定ファイルの置き場所

設定(JSON)はスコープごとに分かれており、同じ項目は上の行ほど優先される
([Settings files and precedence(公式)](https://code.claude.com/docs/en/settings))。
`permissions.allow` のようなリスト項目は上書きではなく**合算**される。

| 優先度 | スコープ | ファイル | 使い方 |
|---|---|---|---|
| 1(最優先) | 組織管理(Managed) | `managed-settings.json`・MDM・claude.ai管理コンソールからの配信 | 情シスが強制するセキュリティポリシー。個人では上書きできない |
| 2 | コマンドライン | `claude --settings '{...}'` | そのセッションだけ試す |
| 3 | プロジェクト個人用 | `.claude/settings.local.json` | 自分だけの例外。確認画面で「今後は確認しない」を選ぶとここに許可ルールが保存される。gitには入れない |
| 4 | プロジェクト共有 | `.claude/settings.json` | チームの権限・フック・プラグイン。コミットして共有する |
| 5 | ユーザー | `~/.claude/settings.json` | 自分の全プロジェクト共通の好み |

どの設定が読み込まれているかは `/status` の「Setting sources」で確認できる。
**自動モード(`auto`)と全許可モード(`bypassPermissions`)を既定にする設定は、プロジェクトの設定ファイルからは
効かない**(ユーザー設定か組織管理で設定する)。リポジトリに仕込まれた設定で勝手に権限が緩むのを防ぐためである。

**コピペで使える `.claude/settings.json` の例**(テストとlintは確認なし、`.env` の読み取りとpushは禁止)

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Bash(npm run lint)",
      "Bash(npm run test *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Bash(git push *)"
    ]
  }
}
```

`deny`(拒否)ルールは、後述のどの権限モード(全許可モードを含む)でも必ず効く。

### 権限の考え方(ここが最重要)

Claude Code の権限は「モード」(会話全体の既定の緩さ)と「ルール」(特定のツール・コマンドを
個別に許可/確認/拒否する設定)の2層で決まる
([Choose a permission mode(公式)](https://code.claude.com/docs/en/permission-modes))。

**2026年12月時点のモード一覧**

| モード(設定値) | 確認なしで実行される範囲 | 向いている場面 |
|---|---|---|
| Manual(`default`) | 作業フォルダ内のファイル読み取り、サブエージェントの起動など | 機微な作業、見慣れないコードを1つずつ確認したい |
| Accept Edits(`acceptEdits`) | 読み取り、ファイル編集、`mkdir`/`touch`/`mv`/`cp` 等の基本コマンド | 差分をあとでまとめてレビューしたい |
| Plan(`plan`) | 読み取りと、分類器が審査して承認した調査コマンド。編集は計画の承認まで保留 | 変更前に方針を確認したい |
| Auto(`auto`) | ほぼすべて。ただし「分類器(classifier)」という別のAIモデルが実行前に審査し、危険と判断したものを止める | 長時間タスクを任せ、確認疲れを減らしたい |
| Don't Ask(`dontAsk`) | 読み取りと事前に許可したツールのみ。確認が必要になるものは自動で拒否 | CI・ロックダウンされた自動化 |
| Bypass Permissions(`bypassPermissions`) | ごく一部の例外を除きすべて確認なし | ネット接続のないコンテナ・VM内限定 |

**既定のモード**: Claude Code v2.1.283 以降のターミナル・VS Code では、**すべてのプラン・提供経路で
Auto が既定**になっている。一方、スクリプトから使う `claude -p`(非対話モード)と Agent SDK は
Manual が既定で、承認が必要な操作はルールやフックで許可しない限り拒否される。
Team・Enterprise では管理者が組織管理の設定(`permissions.disableAutoMode` を `"disable"`)で
Autoモードを無効にできる。なお v2.1.349(12月16日)からは、`git status`・`git diff`・`git log` も、信頼済みリポジトリでのAutoモードを除いて
実行前に確認が入る。モードは `Shift+Tab` で切り替えられ、ステータスバーに
`⏵⏵ auto mode on`・`⏸ manual mode on`・`⏸ plan mode on` などと表示される。

**Autoモードの分類器が既定で止めるもの**(例): `curl | bash` のような外部コードのダウンロード実行、
force push、本番へのデプロイ・マイグレーション、`git reset --hard` 等の変更破棄、`terraform destroy` 等の
破壊的操作、**人が承認していないPRのマージ**、機微なデータの外部送信。

**既定で確認なしに通るもの**(例): 作業フォルダ内のファイル操作、ロックファイル等に宣言された
依存パッケージのインストール、**`.env` を読んで対応するAPIに認証情報を送る処理**、読み取り専用の
HTTPリクエスト、そして**作業中リポジトリのデフォルトブランチを含む任意のブランチへのpush**
(`production` や `gh-pages` のようにデプロイ先とわかる名前のブランチは個別に判断される)。
共有ブランチへの誤pushを防ぎたい場合は、上の例のように `permissions.deny` で明示的に止めておく。

分類器はチャットで伝えた制約も考慮する。「pushしないで」「レビューするまでデプロイしないで」と書けば、
後のメッセージで解除するまで該当する操作をブロックする。また、分類器が**3回連続または合計20回**
ブロックするとAutoモードは一時停止し、通常の確認プロンプトに戻る。分類器には既定で Claude Sonnet 5 が
使われる(2026年12月時点)。

**2027年2月16日の変更(要対応)**: この日から**Autoモードはサーバー側の安全チェックが必須**になり、
クライアント側だけのチェックは使えなくなる。Autoモードを使い続けるには、Claude Code 2.1.345以降・
Claude Desktop 19.9903.1以降、Agent SDK は TypeScript 0.3.345以降/Python 0.2.192以降、GitHub Actions は
`@v1` または v1.0.298以降への更新が必要になる。LLMゲートウェイ(社内の中継サーバー)を挟んでいる場合は、
リクエストとレスポンスを改変せずにClaudeのモデルへ中継する構成になっているかを確認する。
サーバー側チェックを止める設定(`CLAUDE_CODE_AUTO_MODE_SERVER=0` など)は2.1.345以降では効かなくなる。
対応しないと、Autoモードが使えなくなるほか、`claude -p` を使うスクリプト・CI・ランナーが明確なエラーなしに
失敗することがある([Claude Changelog: Auto mode changes on February 16](https://claude.com/changelog/auto-mode-changes-february-16))。
社内でバージョンを固定している場合は、CIやセルフホストのランナーも含めて計画的に更新する。

**もう1層の防御: サンドボックス。** `/sandbox` で有効にすると、Bashコマンドの書き込み先は起動フォルダと
一時フォルダに限られ、未許可のサイトへの接続時には確認が入る(macOS/Linux/WSL2)。ただし公式は
**「サンドボックスはセキュリティ境界ではない」**と明言しており、読み取りは多くのファイルに及ぶ。
Claude Code自体の到達範囲を本気で絞るなら、コンテナやVMの中で動かす
([Bash sandboxing overview(公式)](https://code.claude.com/docs/en/sandboxing))。

**常時許可・確認・拒否の目安**(モードを問わず、組織のルールとして決めておくとよい)

| 常時許可にしてよい | 毎回確認すべき | 明示的に拒否ルールを入れる |
|---|---|---|
| ファイル読み取り、検索 | 依存パッケージの追加 | 共有ブランチへの `git push`(Autoでは既定で通る点に注意) |
| テスト実行、lint、ビルド、型チェック | ファイル・ディレクトリの削除 | 本番DB・本番環境への接続 |
| ロックファイル通りの依存インストール | シークレットマネージャーへの書き込み | 外部へのデータ送信、決済 |
| | インフラ変更(Terraform等) | 認証情報を含むファイルの読み取り(`.env` 等) |

自律度の段階と権限の切り方は[AIエージェントの自律度レベルと権限設計の基本](ai-agent-autonomy-levels-and-permission-design.md)、
組織としてのルール化は[AIエージェント運用のガバナンス設計](ai-agent-governance-basics.md)と
[Human in the Loop(人間参加型)の業務設計](../part12-business-practice/human-in-the-loop-basics.md)
の考え方をそのまま当てはめればよい。

### 使えるプランと料金(2026年12月時点)

Claude Code は**無料プラン以外のすべてのClaudeプランに含まれる**。サブスクの月額は「利用量込みの定額」、
Console(API)は純粋な従量課金である([Claude Plans & Pricing(公式)](https://claude.com/pricing)。
価格は税別)。

| プラン | 月額 | Claude Codeの利用量の目安 |
|---|---|---|
| Free | $0 | **利用不可** |
| Pro | $20(月払い)/ $17相当(年払い $200) | 個人で試す入口。重い作業だと上限に当たりやすい |
| Max | $100 | 5時間ごと・週ごとの利用量がProの5倍(旧称「Max 5x」) |
| Ultra | $200 | 週の利用量がProの10倍。認証済み(verified)アカウントは5時間ごとの上限なし。Fable用の週次上限は別枠(旧称「Max 20x」) |
| Team Standard席 | 1人$25(月払い)/ $20(年払い) | **全席にClaude Codeが含まれる**。Proより多い利用量。2〜150人 |
| Team Premium席 | 1人$125(月払い)/ $100(年払い) | Standard席の5倍の利用量。開発者など利用量の多いメンバー向け |
| Enterprise | 1席$20(年払い)+利用分をAPI料金で別途請求、20席以上 | 新規・セルフサーブ契約は単一の席にClaude Codeが含まれる。席ごとの利用上限はなく従量で請求 |
| Console(API) | トークン従量課金 | CIへの組み込みやAPIキーでの利用 |

2026年9月時点では「TeamのStandard席にはClaude Codeが含まれない」扱いだったが、現在は
**Team の全席に含まれる**([Use Claude Code with your Team or Enterprise plan(公式ヘルプ)](https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan))。
ただし Team に付与される月次のAPIクレジットは Claude Code では使えない。プラン全体の比較と
モデルごとの扱いは[Claude(Anthropic)の基本](../part03-ai-chat-tools/claude-basics.md)、
API料金は[Anthropic API(Claude API)の基本](../part09-api-development/anthropic-api-basics.md)を参照。

**利用枠の考え方**: サブスクの利用枠はClaudeのチャット・Cowork・Claude Codeで共有され、クラウドセッション
(claude.ai/code)のVMにも別料金はかからず同じ枠を消費する。上限に達すると「セッション上限」
「週次上限」のメッセージが出る。`/usage-credits` で使用量クレジット(上限超過分の従量課金)をオンにするか、
リセットを待つ。Team・Enterpriseでメンバーに課金権限がない場合は、同じコマンドで管理者に
追加をリクエストできる。

### 使えるモデル(2026年12月時点)

`/model` で切り替える。モデルは「エイリアス」(別名)で指定でき、Anthropicの推奨バージョンに自動で追従する
([Model configuration(公式)](https://code.claude.com/docs/en/model-config))。

| エイリアス | 実体(Anthropic API経由) | 使いどころ |
|---|---|---|
| `opus`(既定) | Claude Opus 5.6 | 多くのコーディング・複数ステップ作業の出発点。**Pro / Max / Ultra / Team / APIの既定**(Enterpriseだけは既定がOpus 5.5で、5.6を選ぶには組織側の許可が要る) |
| `sonnet` | Claude Sonnet 5.6 | 範囲の決まった軽めの作業。Opusより安い |
| `haiku` | Claude Haiku 5.5 | 単純な作業 |
| `fable` | Claude Fable 5.2 | 最も難しく長時間の作業。どのプランでも既定ではない |
| `opusplan` | 計画はOpus、実行はSonnet | 計画の質とコストの両立 |

- 上記4モデルはいずれも**100万トークンのコンテキスト**を標準で使える。ただし既定では約40万トークン付近で
  会話を自動要約(オートコンパクト)してコストを抑える
- **Fableは使い放題ではない。** プラン・席種によっては定額の利用枠ではなく使用量クレジットから請求され、
  `/model` の一覧に「Requires usage credits」と表示される。対話中は確認が出るが、**`claude -p` やAgent SDKでは
  確認なしにクレジットで請求される**ので、自動化でFableを指定するときは特に注意する
- 推論の深さは `/effort` で `low`〜`max` の5段階から選べる。Opus 5.6・Sonnet 5.6・Haiku 5.5・Fable 5.2 の既定は `medium`
- **Opus 5.6・Sonnet 5.6(2026年12月21日公開)を使うには Claude Code v2.1.354以降が必要**。API単価は前世代と同じ
  (100万トークンあたり Opus 5.6 が入力$4・出力$20、Sonnet 5.6 が入力$2・出力$10)だが、Sonnet 5.6 は読み込む情報が増えるため、
  Claude Codeの既定設定では **Sonnet 5.5 より約10%高くつく**とAnthropic自身が説明している。費用を抑えたい作業では
  `/effort low` に下げる([Introducing Claude Opus 5.6 and Claude Sonnet 5.6(公式)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6))
- **途中でモデルが切り替わることがある。** サイバーセキュリティ・生物学などに関わる依頼が安全用の分類器に引っかかると、
  旧モデルで処理し直し、**その後のセッションも旧モデルのまま続く**。脆弱性診断などで急に手応えが変わったら
  `/model` で確認し、元のモデルに戻す。切り替え前に確認してほしい場合は `/config` で「Ask each time」を選ぶ
- 社内で固定したいバージョンがある場合は、エイリアスではなく `claude-opus-5-6` のような正式なモデル名で指定する

### コストの目安と管理

**公式の実測値**: エンタープライズ導入全体の平均は**開発者1人あたり稼働日1日約$13、月$150〜250**で、
90%のユーザーは稼働日1日$30未満に収まる([Manage costs effectively(公式)](https://code.claude.com/docs/en/costs))。
小規模なパイロットで基準値を作ってから展開するのが安全。

| 確認したいこと | 操作 |
|---|---|
| 今のセッションのトークン消費・プランの使用状況 | `/usage`(サブスクではスキル・サブエージェント・MCPごとの内訳と改善提案も表示) |
| 自分の使い方の傾向・つまずき | `/insights`(直近のセッションを分析したHTMLレポート) |
| コンテキストを何が占めているか | `/context` |
| 組織全体の支出 | Team/Enterprise: claude.aiの「組織設定→Usage」で上限設定、分析画面で利用者別の支出。Console: Costページ・ワークスペースごとの上限 |

消費が膨らみやすいのは、**関係ない作業を同じセッションで続ける**(毎回会話全体を送り直すため。
作業が変わったら `/clear`)、**Opusを軽い作業にも使い続ける**、**サブエージェント・ワークフロー・
エージェントチームを多用する**(エージェントチームは、メンバーを計画モードで動かした場合で通常の約7倍の
トークン)といった使い方である。ダイナミックワークフローは、エージェントが25体を超えるか見込みトークンが
150万を超えると「Large workflow」の警告が出る。詳しくは
[生成AI利用コストの管理・予算配分](../part12-business-practice/ai-cost-management-and-budgeting.md)を参照。

### Slackから使う(Claude Tag)

Team・Enterpriseプランでは、Slackのチャンネルで `@Claude` にバグ調査や修正を頼むと、スレッドに
進捗のチェックリストを出しながら作業し、GitHubに下書きPRを作って返す「Claude Tag」が使える
([Work with Claude Tag(公式)](https://claude.com/docs/claude-tag/overview))。個人プラン(Free/Pro/Max/Ultra)では使えない。

- **設定**: 組織のオーナーが claude.ai の管理画面(Claude Tag の設定ページ)でSlackワークスペースとペアリングし
  (Slackで `@Claude connect` と送ってペアリングコードを取得)、月次の利用上限を決めてチャンネルに追加する
- **課金**: Slack利用者がそれぞれClaudeの席を持つ必要はない。チャンネルでの作業は組織の利用残高から
  従量で引かれ、オーナーが上限を設定する。1対1のDMは本人のClaudeアカウントの枠を使う
- **作業場所**: 会話ごとに使い捨てのサンドボックスで動き、手元のPCでは動かない。リポジトリへのアクセスは
  Claude GitHub App に対象を許可して与える
- **社内システムにつなぐ場合**: 自己ホスト型のランナーでClaude Codeを動かしている組織向けに、
  社内のAPI・ツールの認証情報をセッションに渡さずに使わせる中継プログラム「Agent Proxy」がベータで
  提供されている(2026年12月18日、対象のTeam・Enterprise組織でClaude Tagの設定が前提)。
  ただしリクエストの内容の一部(Cookie・APIキーを含みうる)はAnthropic側に送られ、ランナーの通信を
  プロキシ経由に限定するネットワーク設定をしないと他の宛先に直接つながる点に注意する
  ([Claude Changelog](https://claude.com/changelog/proxy-for-self-hosted-claude-code))

### レビューのしかた

任せた結果をそのまま信じないための最低ラインは次の3つ。Autoモードの分類器はあくまで
「明らかに危険な操作」を止める安全網であり、**設計判断の妥当性までは審査しない**点に注意する。

1. **差分を必ず読む**(`git diff`、デスクトップアプリなら差分ビュー)。特に「頼んでいないファイルが変わっていないか」
2. **テストが実際に通っているかを自分で確認する**。AIの「通りました」を信じない
3. **消えたコードを確認する**。動かすために既存の処理を消していることがある

方向がずれ始めたら `Esc` ですぐ止め、`/rewind`(または `Esc` 2回)で会話とコードを以前の時点に戻せる。

## 注意点・よくある誤解

- **「自律的」「分類器が審査する」は「無監督でよい」ではない。** 公式も「Autoモードは確認を減らすが
  安全を保証しない」と明記している。レビューなしにマージすると、動くけれど筋の悪い実装、テストを通すため
  だけの実装が混ざる。**PRレビューの手間は減らない**(読む対象が人のコードからAIのコードに変わるだけ)
- **間接プロンプトインジェクションは分類器だけでは防ぎきれない。** 分類器が見るのはユーザーの発言・
  `CLAUDE.md`・ツール呼び出しで、ファイル読み取りのような一部の読み取り操作は審査対象から外れる。
  取り込んだ内容に仕込まれた指示を検知するサーバー側の仕組みも別にあるが、外部から取り込んだ内容
  (Issue本文、Webページ、他人のリポジトリ)を扱う作業では権限を絞る運用を続ける
  ([プロンプトインジェクションとは何か](../part04-risk-security/prompt-injection-basics.md))。
  外部コンテンツを取ってくるMCPサーバーも同じリスクがあるため、信頼できるものだけを接続する
- **Autoモードは `.env` を読んで対応するAPIに送る処理を既定で許可する。** `.env` に用途の異なる
  シークレットが混在していると意図しない送信が起きうる。`permissions.deny` で読み取り自体を止めておく
- **他人のリポジトリの設定ファイルをうのみにしない。** `.claude/settings.json` の許可ルールは、
  フォルダを「信頼」して初めて有効になり、`.mcp.json` のMCPサーバーも使う前に承認を求められる。
  見知らぬリポジトリで確認が出たら、中身を見てから承認する
- **料金・モデル・既定動作は数か月単位で変わる。** 2026年だけでも、プラン名の変更(Max 5x→Max、
  Max 20x→Ultra)、TeamのStandard席への開放、既定モデルの交代、Autoモードの既定化が起き、2027年2月16日には
  Autoモードの必須バージョンが上がる。ネット上の解説記事には古い情報が多いので、契約・社内展開の前に
  公式ページで確認する
- **非エンジニアが使う場合の落とし穴**: 動いているように見えるが、エラー処理がない・
  セキュリティ上問題がある、という成果物が普通に出てくる。**社外に出すもの・お金や個人情報を扱うものには使わない**
- **大きすぎるタスクを一度に投げると精度が落ちる。** 「認証機能を作って」ではなく
  Planモードで「まず設計方針を3案出して」→選ぶ→「1案目で実装して」と刻む方が結果がよく、
  やり直しのトークンも減る([タスク分解プロンプティング](../part05-prompt-engineering/task-decomposition-prompting.md))

## 最初の一歩

自分のプロジェクトで `claude` を起動し、ステータスバーのモード表示を確認する。既定では
`⏵⏵ auto mode on` になっているので、`Shift+Tab` を押して `⏸ manual mode on` に切り替え、
**まず書き込みをさせずに**「このリポジトリの構成を説明して。主要な処理の流れを図で示して」と聞いてみる。
コードベースをどれだけ正確に読めるかが分かり、任せられる範囲の見当がつく。

## 関連トピック

- [AIエージェントとは何か](ai-agent-basics.md)
- [AIエージェントの自律度レベルと権限設計の基本](ai-agent-autonomy-levels-and-permission-design.md)
- [AIエージェント運用のガバナンス設計(権限ポリシー・監査ログ・コスト管理)](ai-agent-governance-basics.md)
- [マルチエージェント・オーケストレーションの基本](multi-agent-orchestration-basics.md)
- [AIエージェントのSkills(スキル)機能とは何か](claude-skills-and-agent-skills-basics.md)
- [主要AIエージェントの比較と選び方](ai-agent-tools-comparison.md)
- [Claude Coworkの基本](claude-cowork-basics.md)
- [OpenAI Codexの基本](openai-codex-basics.md)
- [ブラウザ操作型AIエージェントの基本(Claude in Chrome・ChatGPT・Comet等)](browser-agent-basics.md)
- [非エンジニアのための「バイブコーディング」実践ガイド](vibe-coding-for-non-engineers.md)
- [Claude(Anthropic)の基本](../part03-ai-chat-tools/claude-basics.md)
- [Anthropic API(Claude API)の基本](../part09-api-development/anthropic-api-basics.md)
- [コーディング支援AIの選び方・比較](../part08-specialized-ai-tools/coding-assistant-ai-comparison.md)
- [MCP(Model Context Protocol)の基本](../part09-api-development/mcp-basics.md)
- [プロンプトインジェクションとは何か(仕組みと対策)](../part04-risk-security/prompt-injection-basics.md)
- [生成AI利用コストの管理・予算配分](../part12-business-practice/ai-cost-management-and-budgeting.md)

## 更新履歴

### 2026-12-28: モデルの節をOpus 5.6・Sonnet 5.6世代に更新
- **内容**: 既定モデルとエイリアスの表をOpus 5.6・Sonnet 5.6に更新し、必要なバージョン(v2.1.354以降)、Sonnet 5.6の消費増、安全用の分類器による旧モデルへの切り替え、Enterpriseだけ既定がOpus 5.5である点を追加。gitの閲覧コマンドに確認が入る変更も反映。
- **出典**: [Model configuration(公式)](https://code.claude.com/docs/en/model-config)、[Introducing Claude Opus 5.6 and Claude Sonnet 5.6(公式)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)、[Claude Code Changelog(公式)](https://code.claude.com/docs/en/changelog)

### 2026-12-21: 2026年12月時点の提供形態・プラン・モデル・権限モード・機能を最新化
- **内容**: 料金表を公式Pricingで確認した2026年12月時点の内容(Pro/Max/Ultra、Team Standard・Premium席、
  Enterprise、Freeは利用不可)に差し替え、第三者記事を根拠にしていた旧記述と「Team Standard席には含まれない」を
  修正。既定モデルOpus 5.5とエイリアス(opus/sonnet/haiku/fable/opusplan)、Fableの使用量クレジット課金、
  effort設定の節を新設。権限モードを最新の定義に更新し、Autoがv2.1.283以降のターミナル・VS Codeで全プラン既定、
  `-p`/SDKはManual既定、分類器の挙動(制約の尊重・3回連続/20回で一時停止)と、2027年2月16日からの
  サーバー側安全チェック必須化・最低バージョンを追記。提供形態の表をHomebrew/WinGet・デスクトップの
  Codeタブ・クラウドセッション・Claude Tag(Slack)・Remote Control/teleportに更新し、音声会話(12月15日ベータ)・
  コンピュータ操作(12月4日ベータ)・自己ホスト型Agent Proxy(12月18日ベータ)を追加。設定ファイルの置き場所と
  優先順位、コピペ用settings.json、スキル・サブエージェント・フック・MCP・ダイナミックワークフロー・
  クラウドのスケジュールタスク(旧ルーティン)・自動メモリの置き場所を整理。サンドボックスが
  「セキュリティ境界ではない」点、コスト確認コマンドを追記
- **出典**: [Claude Code Overview(公式)](https://code.claude.com/docs/en/overview)、
  [Choose a permission mode(公式)](https://code.claude.com/docs/en/permission-modes)、
  [Model configuration(公式)](https://code.claude.com/docs/en/model-config)、
  [Manage costs effectively(公式)](https://code.claude.com/docs/en/costs)、
  [Settings files and precedence(公式)](https://code.claude.com/docs/en/settings)、
  [How Claude remembers your project(公式)](https://code.claude.com/docs/en/memory)、
  [Skills(公式)](https://code.claude.com/docs/en/skills)、
  [Subagents(公式)](https://code.claude.com/docs/en/sub-agents)、
  [Hooks reference(公式)](https://code.claude.com/docs/en/hooks)、
  [MCP(公式)](https://code.claude.com/docs/en/mcp)、
  [Bash sandboxing overview(公式)](https://code.claude.com/docs/en/sandboxing)、
  [Dynamic workflows(公式)](https://code.claude.com/docs/en/workflows)、
  [Scheduled tasks(公式)](https://code.claude.com/docs/en/routines)、
  [Use Claude Code in the cloud(公式)](https://code.claude.com/docs/en/claude-code-on-the-web)、
  [Claude Plans & Pricing(公式)](https://claude.com/pricing)、
  [Use Claude Code with your Team or Enterprise plan(公式ヘルプ)](https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan)、
  [What is the Ultra plan?(公式ヘルプ)](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)、
  [Work with Claude Tag(公式)](https://claude.com/docs/claude-tag/overview)、
  [Claude Changelog: Auto mode changes on February 16](https://claude.com/changelog/auto-mode-changes-february-16)、
  [Claude Changelog: Self-hosted Agent Proxy for Claude Code (beta)](https://claude.com/changelog/proxy-for-self-hosted-claude-code)、
  [Claude Changelog: Voice conversations in Claude Code](https://claude.com/changelog/voice-conversations-in-claude-code)、
  [Claude Changelog: Computer use in Claude Code](https://claude.com/changelog/computer-use-in-claude-code-team-enterprise)、
  [Claude Changelog: Also shipped this week (December 14–18)](https://claude.com/changelog/also-shipped-december-14-2026)

### 2026-09-05: 権限モデル・料金・機能を最新化
- **内容**: 権限モードがManual/Plan/AcceptEdits/Auto/Don'tAsk/BypassPermissionsの6種に整理され、
  Pro/Max/Teamでは新規セッションの既定がAuto(分類器による自動審査)に変わった点を反映。
  Autoモードが既定でブロック/許可する操作の具体例(pushが既定で通る点を含む)、サンドボックス、
  サブエージェントの内訳(組み込み4種+カスタム)、フック・ルーティン(Routines)・
  エージェントチーム(実験的)を機能概念に追加。動作する場所の表をVS Code/JetBrains/CI・CD/Chromeを
  含む形に更新。プランの料金体系(Teamのシート区分・最低シート数・利用枠のリセット周期)、
  公式の実測コスト(1人1日約$13・月$150〜250が平均)を追記。インストール手順をネイティブ
  インストーラ推奨に更新。間接プロンプトインジェクションと`.env`自動送信に関する注意点を追記
- **出典**: [Claude Code Overview(公式)](https://code.claude.com/docs/en/overview)、
  [Choose a permission mode(公式)](https://code.claude.com/docs/en/permission-modes)、
  [Manage costs effectively(公式)](https://code.claude.com/docs/en/costs)、
  [Subagents in Claude Code(公式)](https://code.claude.com/docs/en/sub-agents)、
  [Claude Models Supported by Claude Code(公式)](https://code.claude.com/docs/en/model-config)、
  [Advanced setup(公式)](https://code.claude.com/docs/en/setup)、
  [Claude Code Pricing 2026](https://duet.so/blog/claude-code-pricing)

### 2026-08-05: 初版執筆
- **内容**: Claude Code の位置づけ(委任型コーディングエージェント)、動作する場所6種、
  サブエージェント・ルーティン・MCP等の機能概念、向く仕事/向かない仕事の切り分け、
  コピペ用 `CLAUDE.md` の例、常時許可にしてよい操作/してはいけない操作の権限表、
  2026年8月時点のプラン別料金、レビューの3点確認、非エンジニアが使う際の落とし穴を整理
- **出典**: [Claude Code(公式製品ページ)](https://claude.com/product/claude-code)
