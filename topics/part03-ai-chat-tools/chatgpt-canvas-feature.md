---
title: "ChatGPTのCanvas機能"
part: 3
chapter: 第4章 生成・分析の主要機能
tags: [ChatGPT, Canvas, ライティングブロック, コードブロック, Space, ページ, 文書作成, コーディング]
created: 2026-07-06
updated: 2026-12-29
---

# ChatGPTのCanvas機能

## これは何か

「長い文章の1か所だけ直したいのに、全文が書き直されて差分を確認し直すはめになる」。この困りごとを解決するために2024年10月に登場したのが、画面右側の専用パネルで文章やコードを編集する**Canvas(キャンバス)**だった。

**2026年12月時点では、この独立パネルはなくなっている。** 同じ役割は、次の2つに引き継がれた。

- **ライティングブロック/コードブロック**: チャットの回答の中に出る編集枠。1人で下書きを仕上げるときに使う
- **Spaceの「ページ」**: ChatGPT内に残る編集可能な文書。下書きを保存し、チームで共同編集するときに使う

社内マニュアルに「Canvasを開く」と書いてある場合は、この2つの使い分けに書き換えるとよい。

## 仕組み・背景

| 時期 | 変化 |
|---|---|
| 2024年10月 | Canvasが公開される。範囲を選んで部分修正する編集方法が広まる |
| 2026年5月28日 | GPT-5.5 Instant/Thinkingで独立パネルが使えなくなり、チャット内のブロックに置き換わる。有料プランは旧モデル経由でしばらく利用できた |
| 2026年6月8日 | ライティングブロックが長文(企画書・報告書など)に対応。全画面の編集画面と目次が付く |
| 2026年8月26日 | 旧パネルを使えた最後のモデルo3がChatGPTから退役する |
| 2026年11月20日 | 文書やスライドの置き場所「Space」がPlusにも広がる。従来の「ライブラリ」を置き換える位置づけ |
| 2026年12月14日 | チャットとWork(成果物づくりのエージェント)のタブが1つになる(Plus・Pro・Businessから順次、Enterpriseはベータ) |

12月の統合により、「短い相談」から「資料を丸ごと作らせる作業」までを同じ会話の中で進められるようになった。以前のように、始める前にタブを選び分ける必要はない。

## 使いどころ・使い分け

| やりたいこと | 使うもの |
|---|---|
| その場で答えが欲しい質問、2〜3行の返信文 | 通常のチャット |
| メール・提案書・報告書の下書きを、部分修正しながら1人で仕上げる | ライティングブロック |
| 短いコードや簡単な画面を作り、その場で動きを見る | コードブロック |
| 文書を残して、同僚と共同編集・コメントする | Spaceのページ(Plus・Pro・Business・Enterprise) |
| 調査から資料作成までをまとめて任せる | 同じ会話で推論の段階を上げて依頼する(旧Work) |

判断の目安は**「その文書を、チャットを閉じた後も育てるか」**。今日使い切る文面ならブロックで足りる。来週も直す文書や、他人が手を入れる文書はページにする。

## 実務での使い方

### ライティングブロックの使い方(2026年12月時点)

1. チャットで「〜の下書きを書いて」と頼む。手直しや再利用をしそうな文章だと、ChatGPTが編集枠(ブロック)で出すことがある
2. 直したい部分を選択し、**「Ask for changes(変更を依頼)」**を選んで、どう直すかを書く。枠の中に直接入力してもよい
3. 全体を直したいときは、何も選択せずにチャット欄から指示する
4. 仕上がったら、枠のメニューから書き出す

メニューに出る項目は、下書きの種類や契約によって変わる。

| 項目 | できること |
|---|---|
| Open editor | 広い編集画面で開く |
| Undo / Redo | 直前の編集を戻す・やり直す |
| Copy / Download | コピー、ファイルとして保存 |
| Open in email | メールの下書きをメールソフトで開く(宛先と内容は送信前に確認する) |
| Save as Page | 編集できるページとしてSpaceに保存する |
| Add to library | ライブラリに保存する |

Web版では、太字・見出し・リンク・箇条書き・チェックリストなどの書式も付けられる。

### コードブロックの使い方

- **Preview**: HTMLページ、Reactの部品、SVG画像、Mermaid(文字で書く図)、Vega/Vega-Liteのグラフは、「Code」と「Preview」を切り替えて見た目を確認できる
- **Run**: 対応するPythonコードはその場で実行でき、結果とエラーが表示される
- 実行はサンドボックス(隔離された環境)の中で行われる。法人契約では、管理者がコードの実行や外部通信を制限できる

### ページに保存してチームで使う

「Save as Page」でSpaceに保存すると、相手ごとに閲覧・編集の権限を決めて共有できる。本文の特定の箇所にコメントも付けられる。条件は次のとおり。

- 使えるのはPro・Business・Enterpriseと、順次提供中のPlus。いずれも18歳以上
- 無料プランの人は共有ページを開けない。誰でも見られる公開リンクも作れない
- 社外の取引先に渡す文書は、WordやPDFなど相手が開ける形式に移す

### コピペで使える実例

下書きをブロックで出してもらう:

```
新規取引先向けの提案書の下書きを、後から編集できる形で書いてください。
・相手: 中小製造業の購買部門
・目的: 在庫管理クラウドサービスの導入提案
・分量: A4で1枚、見出し付き
・金額と導入実績は書かず、[要確認]と入れてください
```

「価格」の段落を選択してから、「Ask for changes」に書く:

```
初期費用と月額費用を分けた箇条書きに直してください。
事実や数字は足さないでください。
```

全体の仕上げをチャット欄から頼む:

```
この下書き全体を、購買部門の課長が3分で読める長さに縮めてください。
削った内容は、最後に箇条書きで教えてください。
```

### 他のツールとの対応

Claudeでは「Artifacts」、Geminiでは「Canvas」、Microsoft Copilotでは「Pages」が近い役割を持つ。画面や書き出し先の違いは[主要AIチャットツールのCanvas/Artifacts機能比較](ai-chat-tools-canvas-artifacts-comparison.md)にまとめている。料金は[ChatGPTのプラン比較](chatgpt-plan-comparison.md)を参照。

## 注意点・よくある誤解

- **「Canvasボタンがない」のは不具合ではない**: 独立パネルは終了した。長めの下書きを頼み、回答内の編集枠を使う
- **範囲を選ばずに頼むと全体が対象になる**: 1段落だけ直したいときは、必ずその部分を選択してから依頼する
- **一時的なチャットの下書きは残らない**: 編集内容は通常、会話と一緒に少し遅れて自動保存される。一時的なチャットでは、画面を離れる前にコピーする
- **共有ページには「元資料を見られない人」にも内容が見える**: 社内の限定資料を要約してページに載せると、元資料の権限がない人もその要約を読める。共有前に、書かれた内容そのものを見直す
- **プレビューで動いても本番で使えるとは限らない**: 隔離環境での簡易確認にすぎない。業務で使うコードは、通常の開発環境とレビューを通す
- **機密情報の扱いは通常のチャットと同じ**: 個人向けプランで業務文書を扱う場合は、先に[学習利用の設定](chatgpt-initial-setup-and-opt-out.md)を確認する

## 最初の一歩

今日書く予定のメールか報告書を1つ選び、「後から編集できる形で下書きして」と頼む。出てきた枠の1段落だけを選択して「Ask for changes」から短くしてもらう。

## 関連トピック

- [主要AIチャットツールのCanvas/Artifacts機能比較](ai-chat-tools-canvas-artifacts-comparison.md)
- [ChatGPTのプラン比較](chatgpt-plan-comparison.md)
- [ChatGPTのモデル一覧と使い分け](chatgpt-model-lineup.md)
- [ChatGPTの「プロジェクト」機能](chatgpt-projects-feature.md)
- [生成AIによるプレゼン資料・ドキュメント作成の実務活用](../part12-business-practice/ai-presentation-and-document-creation.md)

## 更新履歴

### 2026-12-29: ブロックとSpaceの「ページ」の2本立てに書き直し
- **内容**: 公式ヘルプの現行の画面(Ask for changes・Open editor・Save as Pageなど)に合わせて手順を書き直し、Spaceへの保存と共有条件、2026年12月14日のチャットとWorkの統合を反映。プレビューできる形式と隔離環境での実行を追加。料金表はプラン比較ページに一本化し、旧モデル中心の経緯説明を短くした
- **出典**: [Working with writing blocks and code blocks in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001246-working-with-writing-blocks-and-code-blocks-in-chatgpt)、[Getting started with Space in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001549-getting-started-with-space-in-chatgpt)、[ChatGPT release notes | OpenAI Help Center](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

### 2026-09-15: パネル型Canvasの完全終了とGPT-6 Astra登場を反映し最新化
- **内容**: 2026年8月26日にo3が予告どおり退役し、レガシーモデル経由のパネル型Canvasアクセスが完全に閉じたこと、2026年9月3〜4日に登場した最新モデルGPT-6 Astraもブロック方式を引き継いでいることを反映。プラン体系をFree・Go($8)・Plus($20)・Pro(100/200ドルの2段階)・Business(Standard/Premium、旧Team)・Enterprise/Eduの最新構成に更新し、「ChatGPT Work」と「ChatGPT Business」を混同しないよう注意点に追記。サイブリングページ([主要AIチャットツールのCanvas/Artifacts機能比較](ai-chat-tools-canvas-artifacts-comparison.md))と重複していた4ツール比較表は撤去し、リンク参照に一本化
- **出典**: [Working with writing blocks and code blocks in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001246-working-with-writing-blocks-and-code-blocks-in-chatgpt)、[OpenAI Retired o3 From ChatGPT Today | Forkast](https://forkast.news/openai-retired-o3-from-chatgpt-today-the-real-cost-is-the-churn-it-forces-on-everyone-else/)、[GPT-6 Astra - Wikipedia](https://en.wikipedia.org/wiki/GPT-6_Astra)、[OpenAI launches its new family of models with GPT-5.6 | TechCrunch](https://techcrunch.com/2026/07/09/openai-launches-its-new-family-of-models-with-gpt-5-6/)、[ChatGPT Business Rename FAQ | OpenAI Help Center](https://help.openai.com/en/articles/12111915-chatgpt-business-rename-faq)、[ChatGPT pricing | OpenAI](https://openai.com/chatgpt/pricing/)

### 2026-07-30: パネル型Canvas終了のタイムラインを反映し全面改訂
- **内容**: 2026年5月28日のGPT-5.5アップデートでパネル型Canvasが削除されライティングブロック/コードブロックに統合された経緯、GPT-4.5退役(6月27日)・GPT-5.6(Sol/Terra/Luna)登場(7月9日)・o3退役予定(8月26日)という2026年のタイムライン、レガシーモデル経由でのパネル型Canvas利用方法、新機能「ChatGPT Work」との違いを反映し、「これは何か」「仕組み・背景」「使いどころ・使い分け」「実務での使い方」「ツール横断の対応付け」「注意点」を全面的に書き換え
- **出典**: [Working with writing blocks and code blocks in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001246-working-with-writing-blocks-and-code-blocks-in-chatgpt)、[ChatGPT Canvas sunset: key dates, impacts, migration guidance | AI CERTs](https://www.aicerts.ai/news/chatgpt-canvas-sunset-key-dates-impacts-migration-guidance/)、[The new GPT-5.6 family: Luna, Terra, Sol | Simon Willison](https://simonw.substack.com/p/the-new-gpt-56-family-luna-terra)、[Model Release Notes | OpenAI Help Center](https://help.openai.com/en/articles/9624314-model-release-notes)、[OpenAI launches ChatGPT Work and unveils unified desktop app with Codex built in | Neowin](https://www.neowin.net/news/openai-launches-chatgpt-work-and-unveils-unified-desktop-app-with-codex-built-in/)

### 2026-07-06: 初版執筆
- **内容**: Canvasの仕組み(部分編集・ショートカットコマンド・バージョン履歴)、起動方法、対応プラン、GPT-5.5系モデルでのライティングブロック/コードブロックへの統合という2026年の変化、Claude Artifacts・Gemini Canvas・Microsoft Copilot Pagesとの比較表を整理
- **出典**: [Introducing canvas | OpenAI](https://openai.com/index/introducing-canvas/)、[What is the canvas feature in ChatGPT and how do I use it? | OpenAI Help Center](https://help.openai.com/en/articles/9930697-what-is-the-canvas-feature-in-chatgpt-and-how-do-i-use-it)、[モデルリリースノート | OpenAI Help Center](https://help.openai.com/ja-jp/articles/9624314-model-release-notes)、[ChatGPTでのライティングブロックとコードブロックの使用 | OpenAI Help Center](https://help.openai.com/ja-jp/articles/20001246-working-with-writing-blocks-and-code-blocks-in-chatgpt)、[What are artifacts and how do I use them? | Claude Help Center](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)、[Gemini Canvas — write, code, & create in one space with AI | Google](https://gemini.google/overview/canvas/)、[Get started with Microsoft 365 Copilot Pages | Microsoft Support](https://support.microsoft.com/en-us/microsoft-365-copilot/get-started-with-microsoft-365-copilot-pages)
