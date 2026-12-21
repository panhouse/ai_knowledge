---
title: AIエージェントの自律度レベルと権限設計の基本
part: 11
chapter: 第1章 エージェントの基礎
tags: [AIエージェント, 自律度, 権限設計, Human in the Loop, ガバナンス, 権限モード, 自動承認]
created: 2026-08-07
updated: 2026-12-21
---

# AIエージェントの自律度レベルと権限設計の基本

## これは何か

「エージェントにどこまで任せるか」は、製品を選ぶ前に決めておくべき最も重要な設計事項である。
**任せる範囲(自律度)**と**チェックを入れる場所(権限設計)**を先に言葉にしておかないと、
「怖くて全部確認してしまい、結局チャットと同じ手間になる」か
「無審査で通してしまい事故が起きる」のどちらかに振れやすい。

2026年12月時点では、主要なエージェント製品の多くが**「毎回確認」ではなく、サンドボックス内の自動実行や
「AIが人の代わりに承認を審査する」自動モードを既定の動作にしている**。何もしなければ「かなり任せた状態」から始まるため、
自分の業務にとってどこまでが妥当かを判断する枠組みがこれまで以上に必要になっている。

[AIエージェントとは何か](ai-agent-basics.md)では権限ポリシーのテンプレート例を紹介しているが、
本ページは一歩進んで、**自律度を段階的に分類する枠組み**と、
**個々の操作の権限をどう決めるかという体系的な考え方**、
そして**主要製品の権限モードがその枠組みのどこに当たるか**を扱う。

## 仕組み・背景

### 自律度は5段階で考えると整理しやすい

自動運転車のSAEレベル(0〜5)分類と同じ発想で、AIエージェントの自律度も段階的に整理できる。
厳密な業界標準ではないが、社内で「どこまで任せるか」を議論する共通言語として使いやすい。

| レベル | 呼び方 | 何が起きるか | 製品での例(2026年12月時点) |
|---|---|---|---|
| L0 | 手動 | AIは提案するだけ。実行は人間 | 通常のチャット回答 |
| L1 | 補助実行 | 新しい種類の操作のたびに人間が承認してから実行 | 各製品の「手動承認」モード(Claude CodeのManual、AntigravityのRequest Review、CoworkのManualなど) |
| L2 | 条件付き自動実行 | 決めておいた種類の操作は無承認、それ以外は確認。**ルールで線を引く** | Claude Codeの`acceptEdits`(編集は自動、コマンドは確認)、Codexのサンドボックス内自動実行(サンドボックス外に出る操作は確認) |
| L2+ | AI審査付き自動実行 | 原則は無承認で進み、**別のAIが実行前に危険度を審査**して怪しい操作だけ止める | Claude CodeのAuto、CodexのAuto-review、AntigravityのAuto、CoworkのAuto |
| L3 | 目標委任 | ゴールだけ渡し、達成までの手順はAIが決めて実行。**要所でのみ**人間が確認 | Claude Cowork、ChatGPT Work、GitHub Copilot cloud agent(Issueを渡してPRで受け取る) |
| L4 | 完全自律 | 事前に決めた範囲内は人間の介在なしで継続的に稼働 | Claude Codeのクラウドのスケジュールタスク、ChatGPTのdots(常時稼働型)、定期実行するエージェントパイプライン |

**レベルが上がるほど速いが、事故の被害も大きくなりうる。** 実務では「L4を目指す」ことが目的ではなく、
**その業務のリスクに見合ったレベルを選ぶ**ことが目的になる。

### L2+「AI審査付き自動実行」が主流になった理由と限界

従来の選択肢は「毎回人が確認する(L1)」か「ルールで決めた範囲だけ自動にする(L2)」だった。
しかし確認が多すぎると、人は中身を読まずに「許可」を押し続けるようになり(**確認疲れ**)、
形式上は人が承認していても実質的には無審査になる。

そこで各社が導入したのが、**分類器(classifier)・レビュアーエージェントと呼ばれる別のAIに、
実行前の承認判断を肩代わりさせる**方式である。2026年12月時点で、次のように各製品に入っている。

- **Claude Code**: Autoモード。v2.1.283以降のターミナル・VS Codeでは全プランで既定
- **OpenAI Codex**: `approvals_reviewer = "auto_review"` で、承認待ちの操作をレビュアーエージェントに回す
- **Google Antigravity**: アプリのAutoプリセット。サンドボックス外のコマンドを自動評価し、危険なものだけ確認
- **Claude Cowork**: Autoモード。Pro・Max・Ultra・Teamでは新しい会話が通常Autoで始まる
- **ChatGPT**: クラウドブラウザの「Auto approve」(URLを審査し、危険そうなときだけ止める)、dotsの自動レビュー

ただし、AIの審査は**人の判断の代わりではなく、確認疲れを減らすための仕組み**である。
例えばClaude CodeのAutoは、作業中リポジトリのデフォルトブランチへのpushを既定では止めない
([Claude Codeの基本](claude-code-basics.md))。審査AIが「危険」と見なす範囲と、
自社が「止めたい」範囲は一致しないので、**止めたい操作は拒否ルールで明示する**のが前提になる。

### 監視のしかたも3種類ある

自律度のレベルと別に、**人間がいつ関与するか**という軸もある。

| 呼び方 | 人間の関与のタイミング | 向く場面 |
|---|---|---|
| Human-in-the-Loop(HITL) | 実行**前**に承認しないと先に進まない | 取り消せない操作、影響範囲が大きい操作 |
| Human-on-the-Loop(HOTL) | 実行**中・後**に監視し、必要なら介入・停止する | 中リスクで、スピードが重要、かつ後から取り消せる操作 |
| Human-out-of-the-Loop | 事後ログの確認のみ | 低リスクで反復頻度が高い操作(定型レポート作成など) |

業務内の一連の作業でも、**操作ごとにこの3つを使い分けるのが実務上の基本**である
(例: 調査・ドラフト作成はHuman-out-of-the-Loop、送信・決済はHuman-in-the-Loop)。
L2+のAI審査は、人の目で見るとHOTLに近い(人は通知されたときだけ判断する)と考えると位置づけやすい。

### 「モード」と「ルール」の2層で考える

主要製品の権限設定は、ほぼ共通して次の2層でできている。

| 層 | 役割 | 例 |
|---|---|---|
| **モード(プリセット)** | 会話・セッション全体の既定の緩さを決める | Manual / Auto / 全許可 など |
| **ルール(個別の許可・確認・拒否)** | 特定の操作・コマンド・接続先だけ扱いを変える | 「`git push` は拒否」「メール送信ツールは毎回確認」 |

多くの製品で**拒否(deny)ルールはモードより優先**される(Claude Codeは全許可モードでも拒否ルールが効き、
Antigravityは「拒否>確認>許可」の順で評価する)。そのため実務では、
**モードは作業の性質で気軽に切り替え、絶対に止めたい操作は拒否ルールで固定する**のが基本形になる。

## 使いどころ・使い分け

### 権限設計の3ステップ

```
1. 操作を洗い出す
   そのエージェントが実行しうる操作を具体的にリストアップする
   (読み取り/書き込み/送信/削除/決済/外部通知 など)

2. 各操作を「取り消せるか」「影響範囲」で3段階に分ける
   - 承認不要: 読み取り、社内向けドラフト作成など、失敗しても被害が小さい/簡単に戻せる
   - 要所で確認: ファイルの上書き、社外に見える文書の作成など
   - 必ず事前承認(または禁止): 送信・決済・削除・本番環境への書き込みなど、取り消せない/影響が大きい

3. 業務のリスクに見合った自律度レベルを選ぶ
   上記の分類に応じて、L1〜L4のどこで運用するかを決め、
   「必ず事前承認/禁止」の操作は拒否ルール・「毎回確認」設定で固定する
```

このステップは、[AIエージェントとは何か](ai-agent-basics.md)の権限ポリシーテンプレートと
組み合わせて使うと、テンプレートの「承認不要」「承認必須」の欄を具体的に埋められるようになる。

### 「取り消せるか」を優先する判断軸にする

権限設計で迷ったときは、**「間違っていたときに、いつ・誰が気づき、どのくらいのコストで元に戻せるか」**
を最優先の判断軸にする。影響が社内に留まり、翌日には気づいて修正できる業務ほど自律度を上げやすく、
社外に出る・お金が動く・削除を伴う操作ほど承認を必須にする。

### どのモードで動かすかの目安

| こういう作業なら | 目安のレベル | 理由 |
|---|---|---|
| 初めて使うツール・プラグイン・サイトを含む作業 | L1(手動承認) | 何が起きるか分からないうちは1つずつ見る |
| 機微なファイル・アカウント・本番環境に触れる作業 | L1 | 誤操作の被害が大きい。Coworkの公式ガイドもこの場合はManualを推奨 |
| 変更後に差分をまとめてレビューできる作業(Gitで戻せるコード修正など) | L2〜L2+ | 途中の確認を省いても、最後のレビューで止められる |
| 長時間の調査・下書き・ローカルでの試行錯誤 | L2+ | 確認疲れを避けつつ、明らかに危険な操作はAI審査で止まる |
| Issueを渡してPRで受け取る開発作業 | L3 | 人のレビューを通らないとマージされない仕組みと組み合わせる |
| 毎朝の要約・定型レポートなど読み取り中心の反復作業 | L4 | 送信・購入・削除を含めないことが条件 |

## 実務での使い方

### 主要エージェント製品の権限モード対応表(2026年12月時点)

同じ「どこまで自動で進めるか」が、製品ごとに別の名前で用意されている。

| 製品 | L1 手動承認 | L2〜L2+ 条件付き・AI審査 | 全許可(隔離環境以外では非推奨) | 既定 | 設定場所 |
|---|---|---|---|---|---|
| [Claude Code](claude-code-basics.md) | Manual(`default`)、Plan(計画承認まで編集を保留) | Accept Edits(`acceptEdits`)、Auto(`auto`、分類器が審査)、Don't Ask(`dontAsk`、事前許可分のみ実行し他は自動拒否) | Bypass Permissions(`bypassPermissions`) | ターミナル・VS Code(v2.1.283以降)はAuto。`claude -p`・Agent SDKはManual | `Shift+Tab`、`--permission-mode`、設定ファイルの`permissions.defaultMode`/`allow`/`deny` |
| [OpenAI Codex](openai-codex-basics.md)(CLI・IDE拡張) | Safe read-only(`read-only`+`on-request`) | Auto(`workspace-write`+`on-request`)、Auto-review(Autoに`approvals_reviewer = "auto_review"`を追加) | `--dangerously-bypass-approvals-and-sandbox`(別名`--yolo`) | Git管理下のフォルダはAuto、それ以外は読み取り専用。ネット接続は既定オフ | セッション中の`/permissions`、`--sandbox`・`--ask-for-approval`、`config.toml`の`sandbox_mode`・`approval_policy`・`approvals_reviewer` |
| [Google Antigravity](google-antigravity-basics.md)(アプリ) | Request Review(サンドボックス内は許可、外は確認。MCP・Webは確認) | Auto(サンドボックス外のコマンドを自動評価し、危険なものだけ確認) | Turbo(サンドボックス無効・全ファイル・MCP/Webも許可) | Request Review | 設定→General→Global Permissions→Permission Preset(プロジェクト単位・会話単位でも変更可) |
| Google Antigravity(CLI) | `default`モード(`request-review`) | `accept-edits`、`auto`モード、`proceed-in-sandbox` | `always-proceed`(`--dangerously-skip-permissions`) | 利用可能な環境では`auto`(v1.5.7以降) | `--mode`、`Shift+Tab`、`~/.gemini/antigravity-cli/settings.json`の`permissions`(allow/ask/deny) |
| [Claude Cowork](claude-cowork-basics.md) | Manual(新しいツール・サイトを使う前に確認) | Auto(大半の操作の前に自動の安全チェック) | (旧UIの「Skip all approvals」。一部のスケジュールタスクのみ) | Pro・Max・Ultra・TeamはAuto、EnterpriseはManual | 入力欄の権限設定。コネクタのツール単位はCustomize→Connectors→Permissions(Always allow/Needs approval/Always ask/Blocked) |
| [ChatGPT Work・dots](../part03-ai-chat-tools/chatgpt-agent-mode-feature.md) | クラウドブラウザ「Always ask」、カスタムルール「実行前に確認」「利用者に引き渡す」 | クラウドブラウザ「Auto approve」、dotsの自動レビュー | クラウドブラウザ「Always allow」(非推奨) | 予約確定・支払いなど取り消しにくい操作は、サイトを許可していても確認が入る | 設定→クラウドブラウザ、Customize→Custom rules(dots) |
| [GitHub Copilot cloud agent](../part08-specialized-ai-tools/github-copilot-basics.md) | (モード切替ではなく、仕組みとして人の承認が組み込まれている) | ファイアウォールで外部接続を制限(推奨許可リストのみ) | ファイアウォールの無効化 | 押せるのは自分のブランチ1本のみ。PRの承認・マージは不可。Actionsのワークフローは人が「Approve and run workflows」を押すまで動かない | リポジトリのSettings→Copilot→Internet access。組織側のCopilot設定 |

Googleの非同期型コーディングエージェント[Jules](google-jules-basics.md)は2026年12月31日で提供を終了するため、
新規の権限設計の対象からは外してよい(移行先の選び方は同ページ)。

**表の読み方のコツ**:

- **「既定」列が最も重要**。Claude Code・Codex・Cowork(Enterprise以外)・Antigravity CLIは、
  設定を何も変えなければL2(ルールで線を引いた自動実行)〜L2+(AI審査付き自動実行)から始まる。社内展開時は「既定のまま使ってよい業務」と
  「Manualに切り替える業務」を最初に決めておく
- **全許可モードは「隔離された使い捨て環境」専用**と考える。Claude Code公式もBypass Permissionsは
  コンテナ・VM内限定、Codex公式も`--yolo`は非推奨としている
- **コネクタ・ツール単位の「毎回確認」は、モードより強い歯止めになる**。CoworkではAlways askにしたツールは
  どのモードでも毎回確認が入る(ただし同じ情報に別のツールで届く場合があるので、関連ツールもまとめて設定する)

### 管理者が組織として固定できる設定

| 製品 | 組織で固定できる主な内容 |
|---|---|
| Claude Code | 組織管理の設定でAutoモードを無効化(`permissions.disableAutoMode`)。Autoと全許可を既定にする設定はプロジェクトの設定ファイルからは効かない |
| Claude Cowork | Team・Enterpriseではコネクタのツール権限で組織設定が優先。Web検索・Claude in Chromeの無効化 |
| GitHub Copilot | 組織でファイアウォール設定をロック(「Let repositories decide」以外にする)、エージェントが作ったPRへの承認ルール(rulesets) |

### コピペで使える権限ポリシーの書き出し方

```
## このエージェントに承認なしで実行してよい操作
- (例: 社内向けドラフトの作成、ファイルの読み取り、Web検索)

## 実行前に必ず確認を取る操作
- (例: 社外に送るメール・文書の最終版作成、既存ファイルの上書き)

## このエージェントには絶対にやらせない操作
- (例: 決済、本番環境への書き込み、認証情報を含む操作)

## 動かすモード
- 通常: (例: Auto / Manual)
- 次の作業ではManualに切り替える: (例: 顧客データを含むフォルダ、初めて使うプラグイン)
```

書き出した内容は、ツールの設定に次のように落とし込む。

| ポリシーの欄 | Claude Code | Codex | Antigravity | Cowork |
|---|---|---|---|---|
| 承認なしでよい | `permissions.allow` | サンドボックス内の操作(`workspace-write`) | allowルール | コネクタのツールを「Always allow」 |
| 必ず確認 | `permissions.ask` | `on-request`でサンドボックス外を確認 | askルール | コネクタのツールを「Always ask」 |
| 絶対にやらせない | `permissions.deny` | サンドボックスで書き込み・ネット接続を封じる | denyルール | コネクタのツールを「Blocked」、フォルダを渡さない |

エージェントに作業を渡す前に、この内容を1分で書き出す習慣をつけるだけで、
「なんとなく怖いから使わない」と「気づかず事故る」の両方を避けやすくなる。

## 注意点・よくある誤解

- **自律度を上げること自体がゴールではない**: L4(完全自律)が最も進んでいるわけではなく、
  低リスクな定型業務ではL4が適切、影響が大きい業務ではL1〜L2に留めるのが正しい判断になる
- **「AIが審査するから安全」ではない**: L2+の審査AIは確認疲れを減らす仕組みであり、
  自社の「止めたい操作」をすべて知っているわけではない。共有ブランチへのpush、外部へのデータ送信など、
  止めたい操作は拒否ルールで明示する。Claude CodeのAutoは`.env`を読んで対応するAPIに送る処理も既定で通す
- **既定値が「かなり任せた状態」に変わっている**: 2026年12月時点で、主要製品の既定は「毎回確認」ではなく
  自動実行寄りのモード(Claude CodeのAuto、CodexのAuto、CoworkのAutoなど)になっている。古い社内マニュアルの「既定では毎回確認が出る」という前提は通用しないことが多い。
  導入時に既定モードを確認し、必要なら組織設定で固定する
- **「常に許可」の運用は積み重なる**: 便利さから「常に許可」を増やしていくと、
  気づかないうちに権限が広がっていく(スコープクリープ)。定期的な棚卸しが必要。
  Coworkでは、チャットやスマホで「Always allow」を押すとツールの「Always ask」設定を上書きする点にも注意
- **サンドボックス・隔離は「何を読めるか」までは絞らない**: Coworkのクラウド実行環境やCodexのサンドボックスは
  手元のPCや社内ネットワークを守るが、渡したフォルダ・接続先の範囲で何を読み・何をするかは別問題。
  Claude Code公式も「サンドボックスはセキュリティ境界ではない」としている。渡す範囲そのものを絞る
- **コンピュータ操作はフォルダ制限の外に出る**: Coworkの公式ガイドは、コンピュータ操作(画面を見て
  クリック・入力する機能)には画面との間にサンドボックスがなく、承認したアプリ経由で接続フォルダ外の
  ファイルも変更・削除できるとしている。銀行・医療系などのアプリは対象から外す
- **監視(HOTL)は「見ているから安全」ではない**: 実行速度が人間の確認速度を上回ると、
  問題が起きてから気づくまでの間に被害が広がることがある。重要な操作はHITL(事前承認)に留める
- **見ていない時間に動く仕組み(L4)は対象を絞る**: スケジュールタスクや常時稼働型エージェントには、
  送信・購入・機微なファイルへのアクセスなど取り消しにくい操作を含めない(Cowork公式も同様に推奨)
- **セキュリティはPart 4に丸投げしない**: 権限の過剰付与・認証情報の扱いはエージェント固有のリスクであり、
  [情報漏洩を防ぐデータ管理](../part04-risk-security/information-leakage-prevention.md)や
  [プロンプトインジェクションとは何か](../part04-risk-security/prompt-injection-basics.md)と
  合わせて各エージェントの運用ルールに組み込む

## 最初の一歩

いま使っているエージェントを開き、**現在の権限モードの表示を確認する**(Claude Codeならステータスバー、
Cowork・Antigravityなら入力欄の権限設定)。そのうえで、上記の「承認なしでよい」「必ず確認」
「絶対にやらせない」の3行を書き出し、「絶対にやらせない」操作を1つだけ拒否ルール(またはBlocked)に設定してみる。

## 関連トピック

- [AIエージェントとは何か](ai-agent-basics.md)
- [主要AIエージェントの比較と選び方](ai-agent-tools-comparison.md)
- [AIエージェント運用のガバナンス設計](ai-agent-governance-basics.md)
- [Claude Codeの基本](claude-code-basics.md)
- [OpenAI Codexの基本](openai-codex-basics.md)
- [Google Antigravityの基本](google-antigravity-basics.md)
- [Claude Coworkの基本](claude-cowork-basics.md)
- [ChatGPTのエージェント機能(ChatGPT Work・dots)とスケジュールタスク](../part03-ai-chat-tools/chatgpt-agent-mode-feature.md)
- [GitHub Copilotの基本](../part08-specialized-ai-tools/github-copilot-basics.md)
- [Human in the Loop(人間参加型)の業務設計](../part12-business-practice/human-in-the-loop-basics.md)
- [情報漏洩を防ぐデータ管理](../part04-risk-security/information-leakage-prevention.md)

## 更新履歴

### 2026-12-21: 主要エージェント製品の権限モード対応表を2026年12月時点に最新化
- **内容**: L1の例を各製品の手動承認モードに改め(Claude CodeはAutoが既定になったため)、
  AI審査付き自動実行(L2+)の段階と「モード+ルール」の2層構造の節を新設。Claude Code・OpenAI Codex・
  Google Antigravity(アプリ/CLI)・Claude Cowork・ChatGPT Work/dots・GitHub Copilot cloud agentの
  権限モード・既定値・設定場所の対応表、組織で固定できる設定、ポリシーの各欄をツール設定に落とす対応表、
  作業別のモード選びの目安を追加。Codexの旧モード名(suggest/auto-edit/full-auto)を現行の設定値に置き換え、
  Jules終了を反映
- **出典**: [Choose a permission mode(Claude Code Docs)](https://code.claude.com/docs/en/permission-modes) /
  [Agent approvals & security(Codex)](https://learn.chatgpt.com/docs/agent-approvals-security) /
  [Agent permissions(Google Antigravity)](https://antigravity.google/docs/permissions) /
  [Use Cowork safely(Claude)](https://claude.com/docs/cowork/safety) /
  [Using cloud browser in ChatGPT(OpenAI Help Center)](https://help.openai.com/en/articles/20001280-using-cloud-browser-in-chatgpt) /
  [Introducing dots(OpenAI)](https://openai.com/index/introducing-dots/) /
  [Risks and mitigations for Copilot cloud agent(GitHub Docs)](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations) /
  [Customizing the firewall for Copilot cloud agent(GitHub Docs)](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/customize-the-agent-firewall)

### 2026-08-07: 初版執筆
- **内容**: 自動運転のSAEレベルを類推元にした自律度L0〜L4の5段階分類、
  Human-in-the-Loop/Human-on-the-Loop/Human-out-of-the-Loopの3種類の監視方式、
  「操作の洗い出し→リスク3段階分類→自律度レベル選択」という権限設計の3ステップ、
  「取り消せるか」を優先する判断軸、Claude Code・OpenAI Codex・Antigravity・Claude Coworkの
  権限設定粒度の対応表、コピペで使える権限ポリシーの書き出しテンプレートを整理
- **出典**: [Choose a permission mode(Claude Code Docs)](https://code.claude.com/docs/en/permission-modes) /
  [How we built Claude Code auto mode(Anthropic)](https://www.anthropic.com/engineering/claude-code-auto-mode) /
  [Securing OpenAI Codex: Sandbox Modes, Approval Policies](https://anomity.ai/blog/securing-openai-codex-sandbox-and-approvals-guide/) /
  [Agentic AI Autonomy Levels and Control Framework(Cloud Security Alliance)](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/03/agentic-ai-autonomy-levels-control-framework-v2-csa-styled.pdf)
