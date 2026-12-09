---
title: Google Julesの基本(非同期コーディングエージェント)
part: 11
chapter: 第2章 コーディングエージェント
tags: [AIエージェント, Jules, Google, コーディングエージェント, GitHub, サービス終了]
created: 2026-08-07
updated: 2026-12-09
---

# Google Julesの基本(非同期コーディングエージェント)

> **2026年12月時点の状況: Julesは2026年12月31日で提供終了する。**
> Googleは2026年10月29日に終了を告知し、2026年11月11日を最後に新しい作業はできなくなった
> (以降は年末まで閲覧のみの読み取り専用)。これから新たに導入する選択肢ではない。
> 利用していた人は**年内にデータをエクスポート**し、後継の候補へ移行する必要がある。

## これは何か

Jules は Google が提供していた**非同期型**のコーディングエージェントである。
「バグを直して」「依存パッケージを更新して」のようにタスクを渡すと、
GitHubリポジトリをクラウドの仮想マシンにクローンし、対話なしで自律的に実装・テストを進め、
**プルリクエスト(PR)として結果を返す**。

Google自身はJulesを「非同期型のコーディングエージェントが開発者の出荷をどう速められるかを
学ぶための実験」と位置づけており、その知見を[Antigravity](google-antigravity-basics.md)
(Googleのエージェント中心の開発基盤)などに引き継ぐとして、コーディングエージェントの取り組みを
集約する方針を示している。

このページは、(1) Julesを使っていた人が**終了までに何をすべきか**、
(2) 「Issueを渡してPRで受け取る」という**非同期委任型の使い方をどこへ移すか**、
を判断するための資料として残す。

## 仕組み・背景

### 終了までのスケジュール(2026年12月時点)

| 日付 | 出来事 |
|---|---|
| 2026年10月29日 | Jules公式のChangelogで終了(Turndown)を告知 |
| 2026年11月11日 | 実行中セッションを仕上げられる期限。以降は年末まで読み取り専用 |
| 2026年12月31日 | 提供終了 |

コード・ブランチ・PRはもともとGitHub側にあるため消えない。失われるのは
**Jules側にだけ保存されていた設定や履歴**(リポジトリごとのセットアップスクリプト、
メモリー、定期実行タスク、セッション履歴など)である。
告知では、Antigravityのどの機能がJulesを置き換えるのか、その時期は示されておらず、
**メモリーなどがAntigravityへ自動で引き継がれるという案内もない**。

### Julesはどう動いていたか(移行先を選ぶための前提)

移行先を選ぶうえでは、Julesで「何を任せていたか」を棚卸しするのが早い。
Julesの主な機能は次のとおりだった。

| 機能 | 内容 |
|---|---|
| 依頼方法 | Web画面、CLI(Jules Tools)、REST API、GitHub Issueへの`jules`ラベル付与 |
| 実行フロー | リポジトリをクラウドVMにクローン → 実装計画 → 実装・テスト → 差分を提示 → PR作成 |
| 定期実行タスク | 決まった作業を定期的に実行させる(2026年1月に編集・一時停止・再開に対応) |
| CI修正 | 自分が作ったPRのGitHub Actionsのチェック失敗を検知して修正に取り組む(2026年2月追加) |
| MCP連携 | Linear・Supabase・Neonなどの外部サービスとMCP(AIと外部ツールをつなぐ共通規格)で接続(2026年2月追加) |
| モデル | 2026年1月に全プランの基本モデルがGemini 3 Flashに、3月にProプランの既定モデルがGemini 3.1 Proに変更 |

**特に「定期実行タスク」と「Issueラベルでの割り振り」を業務フローに組み込んでいた場合は、
移行先で同じ運用が組めるかを先に確認する**必要がある。

## 使いどころ・使い分け(移行先の選び方)

Julesが担っていた「タスクを投げて後でPRを回収する」使い方は、他社の非同期委任型エージェントで
代替できる。Google製品に寄せるか、運用スタイルを優先するかで選ぶ。

| こうしたい | 候補 | 備考 |
|---|---|---|
| Googleのツールに寄せたい・Google AI Pro/Ultraを契約済み | [Antigravity](google-antigravity-basics.md) | 対話型が中心。Julesのような非同期のバックグラウンド実行の提供時期は告知で示されていない |
| GitHub Issueを割り振ってPRで受け取る運用を続けたい | GitHub Copilot コーディングエージェント / [Devin](devin-basics.md) | 比較は[主要AIエージェントの比較と選び方](ai-agent-tools-comparison.md)を参照 |
| クラウドで並列にタスクを走らせたい | [OpenAI Codex](openai-codex-basics.md) | 詳細は各論ページを参照 |
| ターミナルで対話しつつ任せたい | [Claude Code](claude-code-basics.md) / Antigravity CLI | 非同期委任より「並走」型 |

料金・上限は各ページの「◯年◯月時点」の記載を確認すること。

## 実務での使い方(終了前の対応手順)

### 1. データをエクスポートする(2026年12月31日まで)

Jules公式Changelog(2026年10月29日)が案内している手順は次のとおり。

1. ターミナルでJules Tools(JulesのCLI)をインストールし、ログインする
   ```bash
   npm install -g @google/jules
   jules login
   ```
2. GitHubアカウントがJulesに接続されていることを確認する
   (接続されていないとリポジトリ関連のデータがエクスポートに含まれない)
3. ホームディレクトリでCLI型のコーディングエージェント(例としてAntigravity CLIが挙げられている)
   を起動し、Changelogの「Show the export prompt」に掲載されたエクスポート用プロンプトを貼り付ける
4. エージェントがエクスポートを実行し、`~/jules-export` フォルダに保存される

なお公式のエクスポート用プロンプトには、Julesのログイン資格情報をOSの資格情報ストアから読み出す処理が含まれる。
エージェントに丸ごと貼り付ける前に中身を読み、社内のPCで実行してよいか情報システム部門のルールを確認すること。

保存される主な内容:

| 中身 | 移行先での使い道 |
|---|---|
| 接続していたリポジトリの一覧 | 移行先エージェントに接続するリポジトリの棚卸し |
| リポジトリごとのセットアップスクリプト・テストコマンド・メモリー | 移行先の指示ファイル(AGENTS.md など)や環境設定の材料 |
| 設定・環境変数・定期実行タスク(JSON) | 定期作業の再設定 |
| セッションごとの要約(`summary.md`)・作業ログ・差分 | 過去の依頼のうち「うまくいったタスク」の例として再利用 |

### 2. 移行先に「任せ方」を引き継ぐ

- エクスポートしたメモリー・セットアップスクリプトを読み、プロジェクト固有のルール
  (ビルド手順、テストの実行方法、コーディング規約)を移行先の指示ファイルにまとめ直す
- 定期実行タスクは一覧にして、移行先で代替できるもの・人手やCIに戻すものに仕分ける
- 移行先で、Julesで実績のあった小さなタスク(依存パッケージ更新など)を1件流し、
  同等の品質のPRが返ってくるかを確かめてから本格的に切り替える

## 注意点・よくある誤解

- **エクスポートした環境変数は機密情報**: 公式の案内でも、`env-variables.json` には
  環境変数の値が含まれるため、フォルダを非公開で保管し、リポジトリにコミットしないよう
  注意喚起されている。APIキーなどが含まれていた場合は、移行後に**キーの再発行(ローテーション)**も検討する
- **「コードが消える」わけではない**: コード・ブランチ・PRはGitHubにある。慌てるべきなのは
  Jules側だけにある設定・メモリー・履歴のほうである
- **Antigravityへ自動移行されるわけではない**: 2026年12月時点の告知では、Julesの機能やデータが
  Antigravityへ自動で移る案内はない。必要なものは自分でエクスポートする
- **GitHub連携の後片付け**: 終了後に使わなくなるGitHub Appの連携や、Issueに付けていた
  `jules`ラベルの運用ルールは、エクスポート完了後に組織のルールに沿って整理する
- **「実験的サービス」は終わりうる**: Google自身が「実験」と位置づけていたJulesは、2025年の公開から2年足らずで終了した。
  ベータ段階のエージェントを業務フローの中核に据える場合は、**設定や指示を自社側
  (リポジトリ内の指示ファイルなど)に持っておく**と、乗り換えの負担が小さくなる
- **間接プロンプトインジェクションの注意は移行先でも同じ**: Issueやコードコメントに埋め込まれた
  指示に従ってしまうリスクは、非同期委任型のエージェント全般に共通する
  ([プロンプトインジェクションとは何か](../part04-risk-security/prompt-injection-basics.md))

## 最初の一歩

Julesを使っていたなら、今日中に `jules login` までを済ませてエクスポートを実行し、
`~/jules-export` に設定とメモリーが保存されたことを確認する(期限は2026年12月31日)。

## 関連トピック

- [AIエージェントとは何か](ai-agent-basics.md)
- [Google Antigravityの基本](google-antigravity-basics.md)
- [主要AIエージェントの比較と選び方](ai-agent-tools-comparison.md)
- [Devinの基本](devin-basics.md)
- [Claude Codeの基本](claude-code-basics.md)
- [OpenAI Codexの基本](openai-codex-basics.md)
- [プロンプトインジェクションとは何か(仕組みと対策)](../part04-risk-security/prompt-injection-basics.md)

## 更新履歴

### 2026-12-09: 提供終了(2026年12月31日)を反映し、移行ガイドとして全面改訂
- **内容**: 2026年10月29日の終了告知(11月11日以降は読み取り専用、12月31日で提供終了)を反映。
  導入ガイドから「終了前のエクスポート手順と移行先の選び方」中心に書き換え、2026年の機能追加
  (定期実行タスク・CI修正・MCP連携・Gemini 3 Flash/3.1 Proへのモデル変更)を整理。
  既に意味を持たないプラン別のタスク上限表は削除
- **出典**: [Changelog(Jules公式)](https://jules.google/docs/changelog/) /
  [Google kills off Jules, its AI coding agent(TechRadar)](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to)

### 2026-08-07: 初版執筆
- **内容**: Julesの位置づけ(非同期型のコーディングエージェント、Antigravityとの対話型/非同期型の対比)、
  Web画面・CLI・GitHub Issueラベルの3つの依頼方法、クローン→計画→実装→差分承認→PR作成の実行フロー、
  音声による変更内容サマリー(audio changelog)、2026年6月のGemini CLI→Antigravity CLI統合とは
  別の独立製品である点、2026年8月時点のプラン(Free/Pro/Ultra、タスク数・同時実行数の上限)、
  タスク上限が個人単位でプールされない点を整理
- **出典**: [Jules: Google's autonomous AI coding agent(Google公式)](https://blog.google/innovation-and-ai/models-and-research/google-labs/jules/) /
  [FAQ(Jules公式)](https://jules.google/docs/faq/) /
  [Google Jules Pricing 2026(HackUp)](https://hackup.ai/ai-plans/jules/) /
  [An important update: Transitioning Gemini CLI to Antigravity CLI(Google Developers Blog)](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)
