---
title: "ChatGPTのWeb検索機能"
part: 3
chapter: 第4章 生成・分析の主要機能
tags: [ChatGPT, Web検索, ChatGPT search, 出典, OAI-SearchBot, ハルシネーション]
created: 2026-07-06
updated: 2026-12-29
---

# ChatGPTのWeb検索機能

## これは何か

AIは学習した時点までの知識で答えるため、「この製品の今の料金は?」と聞くと、古い情報をそのまま返すことがある。**ChatGPTのWeb検索**は、質問に応じてその場でWeb上の情報を調べ、出典のリンクを付けて答える機能である。無料プランを含む全プランで使え、ログインしていなくても利用できる(2026年12月時点)。

名前が似ている別の機能と区別しておく。

- **チャット内の検索**: 自分の過去のチャットやファイルを探す機能。Webは調べない
- **Deep Research**: 多数のページを時間をかけて読み、長いレポートにまとめる機能
- **ブラウザの操作**: サイトを開いて入力や手続きを進める機能

## 仕組み・背景

ChatGPTは、最新の情報が必要だと判断すると自動で検索する。流れは次のとおり。

1. 質問を、検索に向いた言葉に書き換える
2. 検索し、質問との一致度・新しさ・質問の意図などから使うページを選ぶ
3. 読み取った内容をまとめ、出典を付けて答える

書き換えた検索語は、外部の検索事業者に送られることがある。その際に渡るのは検索語とおおまかな地域で、IPアドレスやアカウント情報は渡らない。ただし、**メモリをオンにしていると、覚えている居住地や好みが検索語に反映される**ことがある。

## 使いどころ・使い分け

| 場面 | 向いている使い方 |
|---|---|
| 文章の下書き、アイデア出し、一般的な知識の相談 | 検索なしの通常のチャット |
| 料金・営業時間・制度の施行日など、今の正しい値を1つ知りたい | Web検索 |
| 5社の比較や市場調査など、多くの資料を突き合わせたい | [Deep Research](../part12-business-practice/ai-research-and-information-gathering.md) |
| 社内の規程や議事録を根拠に答えてほしい | ファイルの添付、プロジェクト、社内データとの連携(Web検索では公開情報しか調べられない) |
| 法令の条文や統計の原典が必要 | 省庁などの公式サイトを自分で開く。Web検索は入口を探す用途にとどめる |

目安は**「答えが1つか、比較・整理が必要か」**。前者ならWeb検索、後者ならDeep Researchを使う。

## 実務での使い方

### 検索をオンにして出典を確認する手順(2026年12月時点)

1. chatgpt.comの入力欄で**「+」→「Web search(ウェブ検索)」**を選ぶ。「@」を入力して選んでもよい
2. 質問を送る。自動で検索されることもあるが、確実に調べさせたいときは手動で選ぶ
3. 回答の中の引用を選んで、元のページを開く。パソコンでは、カーソルを合わせると概要が出る
4. 参照元をまとめて見るときは、回答の「•••」→**「View sources」**、または「Sources」ボタンを使う
5. 検索せずに答えたようなら、「Webで調べ直して」と続けて頼む

「Web search」が見当たらないときは、新しいチャットを始める、アプリを更新する、chatgpt.comで試す、の順に確認する。会社のアカウントでは、管理者が役割ごとに使えないようにしている場合がある。

### 地域に関する設定

- 近くの店や天気を聞くと、IPアドレスから推定したおおまかな位置が使われることがある
- 端末の位置情報の共有は、既定でオフ。変更は「設定」→「データコントロール」→「位置情報」から行う
- VPNを使っていると、違う地域と判定されることがある。**質問に市区町村名を書くのが最も確実**

### 料金

Web検索に追加料金はかからない。検索の回数は、契約プランの利用上限に含まれる。

### コピペで使える実例

最新の値を確かめる:

```
Webで検索して、次の点を調べてください。
・対象: [サービス名]の法人向けプランの月額料金と最低契約人数
・公式サイトを優先し、見つからない項目は「確認できず」と書く
・各項目に、出典のURLとページの更新日(分かる場合)を付ける
・税込・税別、年払い・月払いの違いも書く
```

期間とサイトを絞る:

```
[制度名]の2026年度の変更点を、省庁の公式サイト(go.jp)の情報だけで調べてください。
施行日と対象者を表にし、それぞれの根拠になる箇所を1文で示してください。
```

回答を検証させる:

```
今の回答の数値を、出典のページともう一度照らし合わせてください。
ページに書かれていない内容や、古い日付の情報があれば指摘してください。
```

### 他のツールでの同じ機能

| ツール | 使い方の特徴 |
|---|---|
| Gemini | Google検索の結果をもとに答える |
| Microsoft Copilot | Bingの検索と、法人契約では社内のデータを組み合わせる |
| Claude | Web検索のオン・オフを切り替えて使う |
| Perplexity | 検索して答えることがサービスの中心 |

違いは[Web検索機能の比較](ai-chat-tools-web-search-comparison.md)を参照。

### 自社サイトをChatGPTの検索に載せたい場合

OpenAIのクローラー(サイトを巡回するプログラム)は用途別に分かれている。`robots.txt`(巡回の可否を伝えるファイル)で、個別に設定できる。

| 名前 | 用途 | 設定の考え方 |
|---|---|---|
| OAI-SearchBot | ChatGPTの検索結果に載せるための巡回 | 検索に載せたいなら許可する。反映まで約24時間かかる |
| GPTBot | モデルの学習に使う可能性のある巡回 | 学習に使わせたくないなら拒否する。検索への掲載とは別に決められる |
| ChatGPT-User | 利用者の質問に応じてページを開く | 利用者の操作によるため、`robots.txt`が適用されない場合がある |

「検索には載せたいが、学習には使わせたくない」場合の書き方:

```
User-agent: OAI-SearchBot
Allow: /

User-agent: GPTBot
Disallow: /
```

許可しても、掲載や順位は保証されない。

## 注意点・よくある誤解

- **出典が付いていても正しいとは限らない**: 古いページや、内容の読み違いが混じることがある。金額・日付・固有名詞は、必ず元のページを開いて確かめる([ハルシネーション対策](../part04-risk-security/hallucination-and-countermeasures.md))
- **検索語にも機密を書かない**: 質問を書き換えた検索語が外部の検索事業者に渡ることがある。未公表の案件名や取引先名は入れない
- **「Unpersonalized」の一時的なチャットでも地域は影響する**: 記憶を外しても、書いた内容と位置に応じて結果は変わる
- **広告と出典を取り違えない**: 無料・Goプランでは広告が表示されることがある。広告にはラベルが付き、回答の内容には影響しないとされている。資料に引用するのは出典のリンクだけにする
- **日本では使えない機能がある**: 映画の上映時間、ライブイベント、医療機関の予約枠などの検索は、2026年12月時点で米国向けの提供
- **予約や購入は相手先のサイトで完結する**: 検索結果からの予約や購入は、提携先のページで内容を確かめて進める

## 最初の一歩

社内資料に載せている他社サービスの料金を1つ選び、「+」→「Web search」で今の金額を聞く。出典を開き、資料の数字と合っているかを確かめる。

## 関連トピック

- [Web検索機能の比較](ai-chat-tools-web-search-comparison.md)
- [生成AIによる情報収集・リサーチの実務活用(Deep Research機能)](../part12-business-practice/ai-research-and-information-gathering.md)
- [ハルシネーションとは何か・対策](../part04-risk-security/hallucination-and-countermeasures.md)
- [ChatGPTのメモリ(Memory)機能](chatgpt-memory-feature.md)
- [ChatGPTのプラン比較](chatgpt-plan-comparison.md)

## 更新履歴

### 2026-12-29: 公式ヘルプの現行仕様で書き直し、クローラー別の設定例を追加
- **内容**: 出典の開き方(View sources)、位置情報の設定場所、検索語に反映されるメモリ、米国限定の検索機能を反映。OAI-SearchBot・GPTBot・ChatGPT-Userの役割表と`robots.txt`の例を追加し、ChatGPT-Userも`robots.txt`で制御できるとしていた説明を訂正。検索エンジンの内訳や検索語の比率など、第三者の推計にもとづく記述は、分析どうしの食い違いが大きいため削除
- **出典**: [ChatGPT Search | OpenAI Help Center](https://help.openai.com/en/articles/9237897-chatgpt-search)、[Overview of OpenAI Crawlers | OpenAI](https://developers.openai.com/api/docs/bots)、[Ads in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001047-ads-in-chatgpt)、[Temporary chat FAQ | OpenAI Help Center](https://help.openai.com/en/articles/8914046-temporary-chat-faq)

### 2026-09-05: 検索クエリのfan-out化・広告の選定ロジック・Atlas終了を反映して最新化
- **内容**: (1) 2026年8月8日以降、ChatGPT検索が1つの質問を複数の`site:`演算子付きクエリに分解して並列実行する「fan-out」検索へ大きく比重を移したこと(`site:`演算子の使用率が0.4%前後→17%前後に急増、検索回数もほぼ倍増)を仕組みの節に追記。あわせて、検索対象への掲載可否を左右する「OAI-SearchBot」と、実際にページ本文を読みに来る「ChatGPT-User」クローラーの役割の違いを明記。(2) Bing/Google一致率については、Profoundの分析(Bing一致率26%→8%、Google一致率12%→33%)に対しSeer Interactive社が逆の結果(Bing上位10位との一致率87%)を出している点を追記し、算出方法によって数字が振れることを明示。(3) 広告(Sponsored Recommendations)について、日本を含む主要国への展開時期を整理した上で、2026年8月にOpenAIが公式に説明した「過去のチャット履歴ではなく、その場の会話・おおまかな位置情報・デバイスを基に選定する」という仕組みを追記。(4) Goプランの日本での料金(月額1,400円)を明記。(5) 2026年8月9日にスタンドアロンのAIブラウザー「ChatGPT Atlas」が提供終了しChatGPTデスクトップアプリ・Chrome拡張機能に統合されたことを、本ページのWeb検索とは別機能である旨とあわせて追記
- **出典**: [ChatGPT search now uses the site: operator at scale | Promptwatch](https://promptwatch.com/data/chatgpt-site-operator-fanouts)、[Inside ChatGPT Search: how web.run and fan-out queries shape AI visibility | Search Engine Land](https://searchengineland.com/inside-chatgpt-search-web-run-fan-out-queries-ai-visibility-477339)、[OpenAI user agents (ChatGPT-User/OAI-SearchBot) | xSeek Docs](https://www.xseek.io/docs/openai-crawlers-and-user-agents)、[AI Search Shift: ChatGPT's growing alignment with Google's index | Profound](https://www.tryprofound.com/blog/ai-search-shift)、[Why ChatGPT Citations Come From Bing, Not Google | Seer Interactive分析まとめ](https://www.brandcited.ai/blog/chatgpt-citations-bing-not-google)、[Free ChatGPT users get ads picked from whatever they just asked about | Help Net Security](https://www.helpnetsecurity.com/2026/08/31/chatgpt-ads-privacy-policy/)、[OpenAI Expands ChatGPT Ads Test to UK, Mexico, Brazil, Japan, and South Korea | gHacks](https://www.ghacks.net/2026/08/13/openai-expands-chatgpt-ads-test-to-uk-mexico-brazil-japan-and-south-korea/)、[OpenAI to introduce ads to ChatGPT in Japan | The Japan Times](https://www.japantimes.co.jp/business/2026/06/19/companies/openai-chatgpt-advertisements/)、[【2026年最新】ChatGPT Goプランを知らない人、損してますよ](https://shin-nakauchi.com/blog/chatgpt-go-plan-price-japan-2026/)、[OpenAI shuts down its Atlas browser after not even a year | TechRadar](https://www.techradar.com/pro/openai-shuts-down-its-atlas-browser-after-not-even-a-year)、[Evolving Atlas into ChatGPT for browser-based agentic work | OpenAI Help Center](https://help.openai.com/en/articles/20001371-evolving-atlas-into-chatgpt-for-browser-based-agentic-work)

### 2026-07-27: 検索エンジン構成・広告表示・関連の新機能を反映して最新化
- **内容**: (1) 裏側の検索エンジン構成について、Bing一致率の低下(26%→8%)とGoogle一致率の上昇(12%→33%)という2026年の分析を追記しつつ、robots.txtでOAI-SearchBotを拒否しないという実務原則は変わらないことを明記。(2) 2026年6月19日から日本を含む一部国のFree・Goプランに導入された「スポンサー」表示の広告(Sponsored Recommendations)を、Web検索の引用リンクと混同しないよう対応プラン節と注意点に追記。(3) 2026年7月14日に追加された、チャット履歴・プロジェクト・画像・ドキュメントを横断する「チャット内検索」機能が本ページのWeb検索とは別機能である旨を明記。(4) Goプランの世界展開(2026年1月、月額8ドル前後)を反映
- **出典**: [AI Search Shift: ChatGPT's growing alignment with Google's index | Profound](https://www.tryprofound.com/blog/ai-search-shift)、[「ChatGPT広告」日本上陸 無料版と「Go」で表示、電通・博報堂など支援 | ITmedia](https://www.itmedia.co.jp/aiplus/article/2606/19/2000000107/)、[ChatGPT、日本で広告表示開始 | Impress Watch](https://www.watch.impress.co.jp/docs/news/2118443.html)、[OpenAI、「ChatGPT」に新しい検索機能 | Impress Watch](https://forest.watch.impress.co.jp/docs/news/2125169.html)、[Introducing ChatGPT Go, now available worldwide | OpenAI](https://openai.com/index/introducing-chatgpt-go/)、[ChatGPT Rolls Out Search Across Chats, Projects, Images, and Documents | Progressive Robot](https://www.progressiverobot.com/2026/07/14/chatgpt-rolls-out-search-across-chats-projects-images-and-documents/)

### 2026-07-06: 初版執筆
- **内容**: ChatGPTのWeb検索機能(ChatGPT search)の定義、Bing・OAI-SearchBotによる仕組みと4段階の処理フロー、自動判定と手動オンの手順、出典の確認方法、対応プラン(無料プラン含め全プランで利用可・Enterprise/Eduの管理者設定)、Deep Researchとの使い分け、他ツール(Gemini/Copilot/Perplexity)との対応表、位置情報の扱い、出典があっても検証が必要という注意点を執筆
- **出典**: [ChatGPT Search | OpenAI Help Center](https://help.openai.com/en/articles/9237897-chatgpt-search)、[Introducing ChatGPT search | OpenAI](https://openai.com/index/introducing-chatgpt-search/)、[ChatGPT search for Enterprise and Edu | OpenAI Help Center](https://help.openai.com/en/articles/10093903-chatgpt-search-for-enterprise-and-edu)、[ChatGPT Search Is Now Free To Use Without An Account | Forbes](https://www.forbes.com/sites/kateoflahertyuk/2025/02/07/chatgpt-search-is-now-free-to-use-without-an-account-is-it-safe/)、[ChatGPT search is now available to all free users | Search Engine Land](https://searchengineland.com/chatgpt-search-available-free-users-449367)、[Does ChatGPT Use Bing or Google? The Full Search Architecture Explained (2026) | AI+Automation](https://aiplusautomation.com/blog/chatgpt-bing-or-google)、[How ChatGPT reads your content and sees the web | LLMrefs](https://llmrefs.com/blog/how-gpt-sees-the-web)、[ChatGPT uses my IP location to search the web without asking | OpenAI Developer Community](https://community.openai.com/t/chatgpt-uses-my-ip-location-to-search-the-web-without-asking/1011012)、[Best AI Search Engines in 2026: ChatGPT vs Perplexity vs Gemini vs Copilot | AIapps](https://www.aiapps.com/blog/ai-search-engines-comparison-chatgpt-perplexity-gemini-copilot-2026/)
