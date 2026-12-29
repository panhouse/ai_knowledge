---
title: ChatGPTのメモリ(Memory)機能
part: 3
chapter: 第3章 記憶・文脈の管理
tags: [ChatGPT, メモリ機能, メモリサマリー, 一時的なチャット, カスタム指示, パーソナライズ]
created: 2026-07-06
updated: 2026-12-29
---

# ChatGPTのメモリ(Memory)機能

## これは何か

新しいチャットを開くたびに「私は人事部で採用を担当していて」と説明し直すのは手間がかかる。**メモリ**は、過去の会話などから職種・好み・進行中の仕事といった情報を拾い、別の新しいチャットでも踏まえて答えてくれる機能である。

便利な反面、「何を覚えているか分からない」「消したはずの話が出てくる」という困りごとも起きる。このページでは、確認・修正・削除の方法と、業務で使うときの線引きを説明する。

混同しやすい**カスタム指示**は、自分で書いて登録する固定の設定である。メモリは、ChatGPTが会話から判断して更新していく記憶で、すべてを自分では決められない。

## 仕組み・背景

### メモリが参照する情報

メモリをオンにすると、次の情報のうち関係のあるものが回答に使われる(2026年12月時点)。

- 過去のチャット
- 保存されたメモリ(「覚えておいて」と頼んだ内容など)
- カスタム指示
- ライブラリやSpaceに保存したファイル
- 連携したアプリ(Gmailなど)

会話の細部をすべて覚えているわけではなく、毎回すべての履歴を検索しているわけでもない。

### 2つの方式がある

2026年6月に、記憶の作り方が新しくなった。アカウントによってどちらの画面が出るかが違う。

| 方式 | 記憶の持ち方 | 見え方 |
|---|---|---|
| 新しいメモリ(Improved memory) | 会話などをもとに、あなたについての要約を継続的に更新する | **メモリサマリー**という要約画面。すべてを列挙したものではない |
| 従来の保存されたメモリ(Legacy saved memories) | 覚えた項目を1件ずつ一覧で持つ | 項目の一覧。1件ずつ削除する |

切り替えに対応したアカウントでは、メモリの設定画面で「Saved memories」または「Try improved memory」を選ぶ。切り替えてもチャット履歴は消えない。

「何を覚えさせているかを1件ずつ管理したい」なら従来方式、「手入れの手間を減らしたい」なら新しい方式が向く。

### どの情報が使われたかを見る

メモリなどが回答に影響すると、回答の下に**「Sources(ソース)」**が出ることがある。ここから、どの記憶や過去のチャットが使われたかを確認できる。ただし、影響した要素のすべてが表示されるとは限らない。チャットを共有しても、相手にはこの表示は見えない。

## 使いどころ・使い分け

| 状況 | 使うもの |
|---|---|
| 毎回必ず守らせたいルール(口調・書式・禁止事項) | [カスタム指示](chatgpt-custom-instructions.md) |
| 少しずつ伝わっていけばよい情報(担当業務・好み・継続中の仕事) | メモリ |
| 特定の案件だけに効かせたい前提や資料 | [プロジェクト](chatgpt-projects-feature.md)(記憶をその案件の中だけに限る設定もある) |
| 機密の相談、いつもの前提に引っ張られたくない相談 | 一時的なチャット |
| 同僚にも同じ前提で使わせたい | カスタム指示の文面かスキルを配る(メモリは他人に渡せない) |

迷ったら**「忘れられたら困るか」**で決める。困るならカスタム指示かプロジェクトに書く。メモリは、あれば助かる程度の情報に使う。

## 実務での使い方

### 確認・修正・削除の手順(2026年12月時点)

**「設定」→「パーソナライズ」→「メモリ」**を開く。表示される項目は、プラン・地域・端末・会社の設定によって違う。

| やりたいこと | 操作 |
|---|---|
| 何を覚えているかを見る | メモリサマリーを開く。またはチャットで「私について何を覚えていますか」と聞く |
| 間違いを直す | サマリーに訂正を入力する。または該当箇所を選択して直す |
| 話題に出さないようにする | 「Don't mention this again(今後触れない)」を選ぶ。**元の情報は消えない** |
| 要約を消してメモリも止める | 「•••」→「Delete and turn off memory」。過去のチャットは残る |
| 過去のチャットを参照させない | 「チャット履歴を参照」をオフにする。過去のチャットから作られた情報は30日以内に削除される予定になる |
| 保存されたメモリの参照も止める | 「保存されたメモリを参照」をオフにする。チャット履歴の参照も同時にオフになる |

### 完全に消したいときの順番

1か所を消しただけでは残ることがある。漏れを防ぐには、次のすべてを確認する。

1. 保存されたメモリから、その項目を削除する
2. 最初にその話をしたチャットを削除する
3. 同じ話をした別のチャット、メモリサマリー、ライブラリやSpaceのファイルからも消す
4. 連携アプリに元の情報があれば、アプリ側で消すか連携を解除する

反映には時間がかかることがある。削除したメモリの記録は、安全対策や不具合調査のために最長30日間保管される場合がある。

### 一時的なチャットを使う

新しいチャットの画面で「一時的(Temporary)」を選んで始める。最初のメッセージを送る前に、次のどちらかを選べる。**会話を始めた後は変更できない。**

| 選択肢 | 既存のメモリ・カスタム指示・プラグイン | 新しい記憶 |
|---|---|---|
| Personalized(パーソナライズあり) | 使う | 作られない |
| Unpersonalized(パーソナライズなし) | 使わない | 作られない |

一時的なチャットはモデルの改善に使われない。ただし、安全対策のために最長30日間保管されることがある。途中で保存すると通常のチャットに変わり、以後は通常の設定が適用される。

### コピペで使える実例

覚えてほしいことを伝える:

```
次のことを覚えておいてください。
・私は中堅メーカーの人事部で、採用広報を担当しています
・資料のたたき台は「結論→理由→具体例」の順で書いてほしいです
```

四半期に一度の棚卸しをする:

```
私について覚えていることを、
「仕事の役割」「進行中の案件」「好み・書き方」「その他」に分けて一覧にしてください。
古くなっていそうなものには[要確認]と付けてください。
```

古くなった前提を直す:

```
4月に人事部から営業企画部へ異動しました。
採用広報の担当という前提は、今後使わないでください。
```

### プラン・会社契約での違い

- **Business・Enterprise・Eduなど**: ワークスペースの内容は、既定でモデルの学習に使われない
- **Business**: 管理者がワークスペース全体でメモリを使えるかを決める。管理者がメモリをオフにすると、**メンバーの保存されたメモリは削除される**
- **医療向け(ChatGPT for Healthcare)と規制対応のEnterprise**: 新しいメモリは既定でオフ。管理者が役割ごとに有効にできる
- **個人向け**: 会話を学習に使わせたくない場合は、メモリとは別に「設定」→「データコントロール」で「すべての人のためにモデルを改善する」をオフにする

他社ツールの呼び名・設定場所は[メモリ・プロジェクト機能比較](ai-chat-tools-memory-and-context-comparison.md)にまとめている。

## 注意点・よくある誤解

- **チャットを消してもメモリは消えない**: 保存されたメモリはチャットとは別に保管される。逆に、メモリを消しても元のチャットは残る
- **「今後触れない」は削除ではない**: 表に出にくくなるだけで、元の情報は残る。機密を書いてしまった場合は、前述の「完全に消したいとき」の手順を使う
- **オフにして再びオンにすると、記憶が復活することがある**: 履歴に残っているチャットから、新しい記憶が作られる場合がある
- **取引先名や未公表の人事情報は、通常のチャットに書かない**: 無関係な会話の回答に出てくる可能性がある。画面を共有しながら使う場面では特に注意する
- **一時的なチャットなら既存の記憶が必ず無効になるわけではない**: 影響を外したいなら「Unpersonalized」を選ぶ
- **メモリはWeb検索にも影響する**: 覚えている居住地や好みが、検索語の組み立てに使われることがある。会社や個人を特定できる情報は、この点でも覚えさせない方がよい
- **無料・Goプランでは広告の選択に使われることがある**: 広告のパーソナライズがオンで、メモリもオンの場合に限る。「設定」→「Ad Controls」でオフにできる。Plus以上と法人プランに広告は出ない

## 最初の一歩

「設定」→「パーソナライズ」→「メモリ」を開き、前の部署や終わった案件など、古くなった情報を1つ直す。

## 関連トピック

- [ChatGPTの初期設定とカスタム指示の書き方](chatgpt-custom-instructions.md)
- [ChatGPTの「プロジェクト」機能](chatgpt-projects-feature.md)
- [メモリ・プロジェクト機能比較](ai-chat-tools-memory-and-context-comparison.md)
- [ChatGPTの初期設定とデータ利用のオプトアウト](chatgpt-initial-setup-and-opt-out.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)

## 更新履歴

### 2026-12-29: 公式ヘルプの現行仕様で全面的に書き直し
- **内容**: 新旧2つのメモリ方式の違いと切り替え、メモリサマリーでの訂正・「今後触れない」・削除の違い、完全に消すときの順番(保管期間30日)、一時的なチャットの「パーソナライズあり/なし」を追加。一時的なチャットではカスタム指示が必ず適用されるとしていた説明を訂正。広告への利用は「広告のパーソナライズがオンの場合に限る」と明記。二次情報に頼っていた性能の数値と地域別の既定値、他社ツールの詳細表は外し、比較ページへ誘導
- **出典**: [Memory FAQ | OpenAI Help Center](https://help.openai.com/en/articles/8590148-memory-faq)、[How does "Reference saved memories" work? | OpenAI Help Center](https://help.openai.com/en/articles/11146739-how-does-reference-saved-memories-work)、[Temporary chat FAQ | OpenAI Help Center](https://help.openai.com/en/articles/8914046-temporary-chat-faq)、[Memory FAQ (Business Version) | OpenAI Help Center](https://help.openai.com/en/articles/9295112-memory-faq-business-version)、[Ads in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001047-ads-in-chatgpt)、[ChatGPT release notes | OpenAI Help Center](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

### 2026-09-14: Dreaming V3・メモリソース機能・法人プランの既定値を反映して仕組みと手順を刷新
- **内容**: 2026年6月4日に導入された「Dreaming V3」(保存されたメモリの一覧を土台にする設計から、全会話履歴を継続的にバックグラウンド合成する方式へ刷新。事実想起精度41.5%→82.8%など、原文の厳密な監査はしにくくなった旨も明記)、2026年5月導入の「メモリソース」機能(回答下の本アイコンから保存されたメモリ・過去チャット・カスタム指示・ファイル/Gmailの参照元を確認可能)を反映。設定画面のアカウントメニューの位置が左下から右上へ変わったこと、Team/Enterprise/Eduでメモリの既定値が異なりうることを追記。他ツール比較表をClaudeの2026年8月25日アップデート(トピック別再構成、Coworkとのメモリ共有、機微情報の既定除外)に合わせて更新
- **出典**: [ChatGPT Dreaming V3(dev.to)](https://dev.to/akaranjkar08/chatgpt-dreaming-v3-how-openai-rebuilt-memory-from-the-ground-up-june-2026-1jb3)、[ITmedia NEWS: ChatGPTの"記憶"を刷新](https://www.itmedia.co.jp/news/articles/2606/05/news091.html)、[TechTimes: ChatGPT Memory Dreaming Update](https://www.techtimes.com/articles/317840/20260605/chatgpt-memory-dreaming-update-openai-rewrites-personalization-engine-limits-audit-trail.htm)、[reconn-ai.com: ChatGPT Memory Sources](https://reconn-ai.com/news/chatgpt-memory-sources-ai-visibility/)、[IntuitionLabs: ChatGPT Enterprise Admin Controls](https://intuitionlabs.ai/articles/chatgpt-enterprise-admin-controls-security)、[Engadget: Claude's memory now works across both chats and Cowork sessions](https://www.engadget.com/2243753/claude-memory-now-works-across-both-chats-and-cowork-sessions/)

### 2026-07-28: 他ツール比較・広告パーソナライズの注意点を最新化
- **内容**: Claudeのメモリがカテゴリ別・個別編集可能な記憶エントリへ再構成され、月次要約「Reflect」・通知抑制「Time and focus」が追加されたことを反映。Microsoft 365 Copilotで会話をまたぐ文脈保持機能「Copilotノートブック」が一般提供されたことを追加。ChatGPTの広告表示拡大に伴い、メモリ情報が広告パーソナライズに使われる場合がある点(EUは明示的オプトイン必須、他地域は既定オンの場合あり)を注意点に追記
- **出典**: [OpenAI Help Center: Ads FAQ](https://help.openai.com/en/articles/20001047-ads-in-chatgpt)、[Claude変更履歴(2026-07-09)](https://ppcbasic.com/changelog/claude-desktop/2026-07-09/)、[WindowsForum: Copilot Notebooks come to Microsoft 365 Copilot app](https://windowsforum.com/threads/copilot-notebooks-come-to-microsoft-365-copilot-app-persistent-context-arrives-in-2026.435288/)

### 2026-07-06: 初版執筆
- **内容**: メモリ機能の仕組み(保存されたメモリ/チャット履歴を参照の連動、Dreamingによる記憶の統合)、カスタム指示・プロジェクトとの使い分け、設定画面での確認・削除手順、コピペで使える活用例、Free/Plus/Pro/Business・EnterpriseでのメモリとAutomatic Memory Managementの違い、EEA/英国/スイスでの既定オフ(GDPR対応)、Claude・Gemini・Microsoft Copilotとの対応表、プライバシー上の注意点を整理
- **出典**: [Memory FAQ | OpenAI Help Center](https://help.openai.com/en/articles/8590148-memory-faq), [How does "Reference saved memories" work? | OpenAI Help Center](https://help.openai.com/en/articles/11146739-how-does-reference-saved-memories-work), [Memory FAQ (Business Version) | OpenAI Help Center](https://help.openai.com/en/articles/9295112-memory-faq-business-version), [一時チャット FAQ | OpenAI Help Center](https://help.openai.com/ja-jp/articles/8914046-temporary-chat-faq), [OpenAI: Memory and new controls for ChatGPT](https://openai.com/index/memory-and-new-controls-for-chatgpt/), [OpenAI: Dreaming - Better memory for a more helpful ChatGPT](https://openai.com/index/chatgpt-memory-dreaming/), [OpenAI Developer Community: So OpenAI's solution to the EU's privacy laws is... to lock us out entirely?](https://community.openai.com/t/so-openai-s-solution-to-the-eu-s-privacy-laws-is-to-lock-us-out-entirely/1230166), [Use Claude's chat search and memory to build on previous context | Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context), [You can now ask Gemini to remember your preferences with memory feature | 9to5Google](https://9to5google.com/2024/11/19/gemini-remember-saved-info/), [Gemini launches new personalisation features in the UK | Google](https://blog.google/company-news/inside-google/around-the-globe/google-europe/united-kingdom/gemini-launches-new-personalisation-features-in-the-uk/), [Introducing Copilot Memory | Microsoft Community Hub](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/introducing-copilot-memory-a-more-productive-and-personalized-ai-for-the-way-you/4432059)
