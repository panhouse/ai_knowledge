---
title: ChatGPTの「プロジェクト」機能
part: 3
chapter: 第3章 記憶・文脈の管理
tags: [ChatGPT, プロジェクト, Projects, カスタム指示, ファイル管理, ワークスペース]
created: 2026-07-06
updated: 2026-12-27
---

# ChatGPTの「プロジェクト」機能

## これは何か

プロジェクト(Projects)は、特定の案件・クライアント・テーマごとに「チャット」「参照ファイル」「カスタム指示」をひとまとめにして保管できるワークスペース機能。通常のチャットは1件ずつ独立していて、同じ資料を毎回アップロードし直したり、同じ前提を毎回説明し直したりする手間が発生するが、プロジェクトを使うとその手間をなくし、関連する会話を1か所に集約して迷子にならずに管理できる。

## 仕組み・背景

プロジェクトは「フォルダ+専属アシスタント」のようなイメージの機能で、以下の3要素を1つの箱にまとめる。

- **チャット**: そのプロジェクト内で開始した会話、または既存チャットから移動した会話
- **ファイル(Sources)**: PDF・Word・Excel・コードなど、プロジェクトにひもづくアップロード資料。一度アップロードすれば、そのプロジェクト内のすべてのチャットから参照できる
- **カスタム指示(Instructions)**: そのプロジェクト専用の口調・前提条件・出力形式の指定

重要な仕組みとして、プロジェクト内の指示・ファイルは**そのプロジェクトの外には影響しない**。逆に、アカウント全体に設定するグローバルな「カスタム指示」よりも、プロジェクト内で個別に設定した指示の方が優先される。また各プロジェクトは「デフォルト(アカウント全体の記憶を参照)」と「プロジェクト限定(project-only)」のどちらかの記憶モードを持ち、project-only を選ぶとプロジェクト内の会話だけを踏まえて回答し、他のプロジェクトや通常チャットの記憶・保存済みメモリは参照しない(逆にproject-only側の記憶が外に漏れ出すこともない)。2026年8月14日のアップデート以降は、共有していない既存プロジェクトであればこのモードを作成後からいつでも設定画面で切り替えられるようになり、以前のように「project-onlyにするには新規プロジェクトを作り直す」必要はなくなった(共有プロジェクトは引き続きproject-only固定、現時点ではWeb版のみ対応)。

## 使いどころ・使い分け

「普通のチャット」「プロジェクト」「スキル(プラグイン)」は、いずれも同じ説明を繰り返さないための手段だが、目的が違う。以前この役割の一部を担っていたGPTs(カスタムGPT)は、2026年12月11日に標準の提供が終わった(延長が承認された一部のEnterpriseなどは2027年2月28日まで)。

| 観点 | 普通のチャット | プロジェクト | スキル(プラグイン) |
|---|---|---|---|
| 主な用途 | その場限りの質問・作業 | 特定の案件・取引先・継続業務をまとめる「引き出し」 | 決まった作業の手順を部品にし、どの会話からでも呼び出す |
| 資料の扱い | チャットごとに毎回アップロード | プロジェクトに一度入れれば全チャットで共有 | 手順に必要な参照ファイルだけを同梱 |
| 指示の範囲 | そのプロンプトと、全体のカスタム指示 | プロジェクト内の全チャット(全体の指示より優先) | その作業を頼んだときだけ |
| 共有 | チャット単位のリンク共有 | 招待した人・リンクを知る人と、資料ごと共同利用 | ワークスペースの人・グループに配布 |
| 向いている場面 | 単発の質問、ちょっとした下書き | 「A社案件」「〇〇会議の資料一式」など、資料と会話が積み上がる業務 | 「見積書の確認」「議事録の整形」など、案件をまたいで繰り返す作業 |

判断の目安は、**資料と会話が積み上がるならプロジェクト、手順を使い回すならスキル、一回きりなら普通のチャット**である。両者は併用でき、案件の前提はプロジェクト、作業の手順はスキルに分けると管理しやすい。スキルの作り方は[AIエージェントのSkills(スキル)機能とは何か](../part11-ai-agents/claude-skills-and-agent-skills-basics.md)を参照。

### GPTsを使っていた人がプロジェクトに移すとき

OpenAIは、継続的な作業に使っていたGPTの移行先の1つとしてプロジェクトを挙げている。指示文と資料の控えがあれば、次の順で作り直せる。

1. GPTの「指示」に書いていた文章を、プロジェクトの「指示」欄に貼る
2. 「知識」に入れていたファイルを、プロジェクトのファイルに入れる(Freeは5件、Go・Plusは25件まで)
3. 外部サービスと連携する「Actions」を使っていた場合は、プロジェクトでは代わりにならない。連携アプリ(Apps)で足りるかを確認する
4. よく使った質問を1つ投げ、以前のGPTとの会話(履歴は残っている)と見比べる

## 実務での使い方

### 対応プラン(2026年12月時点)

プロジェクトは無料のFreeを含む全プランで使え、作れる数に上限はない。プランで変わるのは、1プロジェクトに入れられるファイル数と、共有できる人数である。

| プラン | 1プロジェクトあたりのファイル数上限 | 共有プロジェクトの招待人数上限 |
|---|---|---|
| Free | 5ファイル | 5人 |
| Go / Plus | 25ファイル | 10人 |
| Pro / Business / Enterprise / Edu | 40ファイル | 100人 |

なお1回のアップロード操作でまとめて追加できるのは最大10ファイルまでで、上限までは複数回に分けてアップロードする必要がある。ファイル自体には、1ファイルあたり512MB、テキスト・文書ファイルは1ファイルあたり最大200万トークン、画像は1枚20MBといった個別の上限もある。数値は改定が多いため、大量の資料を扱う前には[OpenAI公式のファイルアップロードFAQ](https://help.openai.com/en/articles/8555545-file-uploads-faq)で最新値を確認するとよい。

### 作成手順(目安)

1. ChatGPT(Web・デスクトップアプリ)を開き、左側サイドバーの「プロジェクト」欄にある「+」(新規作成)をクリック
2. プロジェクト名を入力して作成する(名前は「クライアント名+案件内容+時期」のように具体的にすると後で探しやすい。例:「A社_オンボーディング資料改訂_2026Q3」)
3. プロジェクトを開き、右上の「•••」→「プロジェクト設定」→「指示」に、そのプロジェクト専用の前提・口調・出力形式を書く
4. 「ファイルを追加する(Add files/Sources)」からPDF・Excel・Word・コードなどをアップロードする。SlackのチャンネルやGoogle Driveのファイル・フォルダを資料として追加することもできる
5. 以後、そのプロジェクト内で新規チャットを開始すると、自動的に手順3・4の指示とファイルを踏まえて回答が返ってくる
6. 既存のチャットをプロジェクトに移したい場合は、チャット一覧からそのチャットを対象プロジェクトへドラッグ、またはチャットメニューから「プロジェクトに移動」を選ぶ(以前カスタムGPTで始めたチャットは移せない)
7. プロジェクトを切り替えるときは、サイドバーのプロジェクト一覧から対象プロジェクト名をクリックするだけでよい(会話・ファイル・指示はプロジェクトごとに独立して保持される)
8. 他の人と共同編集したい場合は、プロジェクト名の右の「共有(Share)」から相手をメールアドレスや共有リンクで招待する(Free/Plus/Go/Proは個人を招待、Business/Enterprise/Eduはワークスペースのメンバー向けにリンクを発行)。招待時に「編集(指示の変更・ファイルの追加削除・他メンバーの招待が可能)」と「チャットのみ(閲覧・会話は可だが招待や指示変更は不可)」の2段階の権限を選べる

### プロジェクトで作業を任せる(2026年12月時点)

2026年12月14日から、Plus・Pro・Businessで「チャット」と「Work」のタブが廃止され、1つの会話に統合され始めた(Enterpriseはベータ)。推論の深さを上げると、同じ会話のまま、ファイルの作成・編集のような時間のかかる作業を任せられる。プロジェクトの中で頼めば、そのプロジェクトの指示とファイルを踏まえて進む。

エージェント機能の使い方と利用枠は[ChatGPTのエージェント機能(ChatGPT Work・dots)とスケジュールタスク](chatgpt-agent-mode-feature.md)を参照。

### コピペで使えるプロジェクト指示の例

```
## このプロジェクトについて
A社向けの月次レポート作成専用プロジェクトです。

## 前提
- 読み手はA社の経営層(非エンジニア)
- 数値は必ず前月比・前年同月比をセットで示す
- 専門用語には初出で一言説明を付ける

## 出力形式
- 見出し+箇条書きを基本とする
- 結論を冒頭に書く(結論→根拠の順)
- 「ですます調」で統一する
```

### ツール横断の対応付け

| 概念 | ChatGPT | Claude | Gemini |
|---|---|---|---|
| 案件単位の作業場所 | プロジェクト | プロジェクト(従来型の「クラシック」と、作業を並行で進める「新しいプロジェクト(ベータ)」の2種類) | 該当なし。資料を根拠に調べる用途はGemini Notebook(旧NotebookLM)が近い |
| 作業場所ごとの指示 | プロジェクト設定→「指示」 | プロジェクト画面の指示欄 | — |
| 作業場所ごとの資料 | プロジェクトのファイル・ソース | プロジェクトの知識 | Gemini Notebookのソース |
| 手順を使い回す部品 | スキル(プラグイン) | スキル | スキル(旧Gemの後継) |

Claudeのプロジェクトは「[Claude(Anthropic)の「プロジェクト」機能の基本](../part06-custom-ai/claude-projects-basics.md)」、4ツールの横並びは「[カスタムAI機能の比較と使い分け](../part06-custom-ai/custom-ai-tools-comparison.md)」を参照。

## 注意点・よくある誤解

- **「共有」は明示的な操作が必要**: 2025年10月以降はFree/Plus/Go/Proでも共有プロジェクトが使えるが、初期状態のプロジェクトは自分専用。共有するには自分で「共有」から相手を招待する操作が必要で、招待していない相手には見えない。「リンクを知っている全員」に設定すると、リンクが転送された相手も入れるため、社外秘の資料を入れたプロジェクトでは「招待した人のみ」を選ぶ
- **プロジェクトの指示はグローバルなカスタム指示より優先される**: アカウント全体のカスタム指示と矛盾する内容をプロジェクトの指示に書くと、そのプロジェクト内ではプロジェクト側が勝つ。「思った通りの回答が返ってこない」と感じたらプロジェクト側の指示を確認する
- **共有した瞬間に「記憶」の範囲が変わる**: 共有プロジェクトは必ず「プロジェクト限定」の記憶になり、元に戻せない。逆に共有していない「デフォルト」のプロジェクトでは、Businessを含む多くのプランで、プロジェクト外の会話も参照される(Enterprise・Eduはプロジェクト内に閉じる)。取引先ごとに情報を分けたい場合は、最初から「プロジェクト限定」にしておく
- **古い資料を放置しない**: 資料が改訂されたのに古いバージョンをプロジェクトに残しておくと、AIがどちらを参照すべきか判断できず精度が落ちる。ファイル名に版数・日付を入れ、古い版は削除する運用にする
- **ファイル数上限は無料プランで特に厳しい(5ファイル)**: 大量の資料を扱う業務ではPlus以上へのアップグレードを検討する
- **プロジェクトを削除すると中身も削除される**: チャット・ファイル・指示はプロジェクトに紐づいているため、プロジェクトごと削除すると復元できない場合がある。重要な会話は事前に別途保存しておく

## 最初の一歩

現在担当している案件や継続業務を1つ選び、ChatGPTでプロジェクトを新規作成して、その案件でよく使う資料を1つアップロードし、簡単な前提(口調・読み手など)をInstructionsに書いてみる。

## 関連トピック

- [カスタムAI機能の比較と使い分け](../part06-custom-ai/custom-ai-tools-comparison.md)
- [AIエージェントのSkills(スキル)機能とは何か](../part11-ai-agents/claude-skills-and-agent-skills-basics.md)
- [Claude(Anthropic)の基本](claude-basics.md)
- [ChatGPTの初期設定とカスタム指示の書き方](./chatgpt-custom-instructions.md)
- [ChatGPTのエージェント機能(ChatGPT Work・dots)とスケジュールタスク](chatgpt-agent-mode-feature.md)

## 更新履歴

### 2026-12-27: GPTsの終了とチャット/Workの統合を反映し、GPTsからの移し方を追加
- **内容**: 使い分け表の比較相手をGPTsからスキル(プラグイン)に差し替え、GPTsからプロジェクトへ移す手順を新設。Eduのファイル上限を40件に訂正し、指示欄の場所、Slack・Google Driveの資料追加、共有時の記憶の扱い、12月14日からのチャット/Work統合を公式ヘルプに合わせて更新
- **出典**: [Projects in ChatGPT(OpenAI Help)](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)、[Custom GPT retirement and migration FAQ(OpenAI Help)](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)、[ChatGPT Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)、[Skills in ChatGPT(OpenAI Help)](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)、[Gemからスキルへの移行(Google)](https://support.google.com/gemini/answer/18560919?hl=ja)

### 2026-09-14: 共有プロジェクト・プロジェクト記憶の切り替え・ChatGPT Workの拡張を反映して最新化
- **内容**: 「共有プロジェクト(Shared Projects)」が2025年10月以降Free/Plus/Go/Proにも拡大され招待制で共同編集できる点(Business/Enterprise/Eduはワークスペースリンク共有)、共有プロジェクトの招待人数上限(Free 5人/Plus・Go 10人/Pro・Business・Enterprise 100人)、1回のアップロードは最大10ファイルまでという制限、2026年8月14日以降は既存の非共有プロジェクトでも「デフォルト/project-only」の記憶モードを作り直さずに切り替えられるようになった点、ChatGPT Workの拡張(Plan mode、Webアプリを公開する「Sites」ベータ、2026年7月のプロジェクト横断統合検索)、プロジェクト内でのカスタムGPT呼び出し(`@`メンション)の挙動を反映し、使い分け表・注意点・実務手順を書き換え
- **出典**: [OpenAI Help Center: Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)、[OpenAI: More ways to work with your team and tools in ChatGPT](https://openai.com/index/more-ways-to-work-with-your-team/)、[OpenAI on X: Shared Projects expanding to Free, Plus, and Pro](https://x.com/OpenAI/status/1981432799212249119)、[Search Engine Journal: OpenAI Releases Shared Project Feature To All Users](https://www.searchenginejournal.com/openai-releases-shared-project-feature-to-all-users/559136/)、[avisainewsletter: How to Use ChatGPT's New Project-only Memory](https://avisainewsletter.substack.com/p/chatgpt-project-only-memory)、[OpenAI: ChatGPT is now a partner for your most ambitious work](https://openai.com/index/chatgpt-for-your-most-ambitious-work/)、[Elephas: ChatGPT Projects Limits: Files, Size and How Many Projects](https://elephas.app/resources/chatgpt-projects-limits-files-size-and-how-many-projects)

### 2026-07-28: 新エージェント機能「ChatGPT Work」との連携を追記
- **内容**: 2026年7月9日のGPT-5.6発表とあわせて登場した新エージェント機能「ChatGPT Work」(複数時間タスクをプロジェクトの文脈を踏まえて代行)の概要と提供プラン、7月16日以降のデスクトップアプリでのプロジェクト表示・Work スレッドのマルチデバイス同期を追記
- **出典**: [OpenAI: ChatGPT for your most ambitious work](https://openai.com/index/chatgpt-for-your-most-ambitious-work/)、[MacRumors: OpenAI Announces GPT-5.6 And ChatGPT Work](https://www.macrumors.com/2026/07/09/openai-chatgpt-work/)、[9to5Mac: OpenAI updating ChatGPT desktop app with GPT Voice for talking through Work](https://9to5mac.com/2026/07/23/openai-updating-chatgpt-desktop-app-with-gpt-voice-for-talking-through-work/)

### 2026-07-06: 初版執筆
- **内容**: ChatGPTのプロジェクト機能の概要(チャット・ファイル・カスタム指示をまとめるワークスペース)、普通のチャット/プロジェクト/カスタムGPTの使い分け比較表、作成〜ファイル追加〜切り替えの手順、プラン別ファイル数上限(Free 5/Plus・Go・Edu 25/Pro・Business・Enterprise 40)、Claude ProjectsとGemini Gemsとの対応表を整理
- **出典**: [OpenAI Help Center: Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)、[OpenAI Help Center: File uploads FAQ](https://help.openai.com/en/articles/8555545-file-uploads-faq)、[マネーフォワード クラウド: ChatGPTのプロジェクト機能とは？機能や利用手順・指示例を解説](https://biz.moneyforward.com/ai/basic/272/)、[GPT Master: ChatGPTに新機能「プロジェクト」登場！基本的な使い方を解説](https://chatgpt-enterprise.jp/blog/chatgpt-project/)、[Ravensight AI: Custom GPTs and ChatGPT Projects: A Simple Guide for Small Business Owners](https://ravensightai.com/custom-gpts-and-chatgpt-projects-a-simple-guide-for-small-business-owners/)、[Google Gemini アプリ ヘルプ: カスタムGem作成のヒント](https://support.google.com/gemini/answer/15235603?hl=ja)
