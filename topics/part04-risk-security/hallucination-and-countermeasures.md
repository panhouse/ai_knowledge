---
title: ハルシネーションとは何か・対策
part: 4
chapter: 第3章 ハルシネーション対策
tags: [ハルシネーション, リスク管理, ファクトチェック, RAG]
created: 2026-07-05
updated: 2026-12-30
---

# ハルシネーションとは何か・対策

## これは何か

生成AIは、実在しない制度や文献、間違った数字を、本当のことと同じ自信のある文章で答えることがある。これを「ハルシネーション」(hallucination、幻覚)と呼ぶ。

困るのは、**読んだだけでは見分けがつかない**ことである。2026年6月には、米国ミシシッピ州の連邦裁判所で、争っている双方の弁護士がAIの作った実在しない判例を提出し、4人が処分を受けた。

ハルシネーションは「たまに起きる故障」ではなく、「一定の割合で必ず起きる性質」と考え、確かめる手順とセットで使う。

## 仕組み・背景

### なぜ起きるのか

- **続きそうな言葉を選んで文章を作っている**: 事実の一覧表を引いているわけではない。めったに出てこない事実(人の誕生日、細かい数値など)は、文章の規則から推測できず、間違えやすい。
- **「わかりません」と言うより、当てずっぽうのほうが得をしてきた**: OpenAIの研究は、正解数だけで採点する評価の仕方が、AIに推測を促していると指摘する。試験で、空欄より何か書いたほうが得なのと同じである。
- **知識に期限がある**: 学習した時点より後の出来事や、社内の情報は知らない。

OpenAIが示した例では、正解率がほぼ同じ2つのモデルで、間違いの割合が大きく違った。

| モデル | 正解 | 間違い | 「わからない」と答えた |
|---|---|---|---|
| gpt-5-thinking-mini | 22% | 26% | 52% |
| o4-mini | 24% | 75% | 1% |

**「よく答えるAI」が「正しいAI」とは限らない。**

### 新しいモデルなら安心か

安心とはいえない。文書の要約に、元の文書にない内容が混ざる割合を測るVectaraのランキング(2026年11月30日更新)では、次の結果だった。

| モデル | 要約に誤りが混ざった割合 |
|---|---|
| antgroup/finix_s1_32b(1位) | 1.8% |
| GPT-6 Sol | 6.5% |
| GPT-6 Astra | 8.7% |
| Claude Opus 5.5 | 9.9% |
| Gemini 4 Argon | 12.1% |

元の文書を渡して要約させても、10回に1回前後は誤りが混ざるモデルがある。また、この数字は「要約」の試験の結果であり、資料なしで知識を問う場合の成績とは別である。**「誤り率○%」を見たら、何の試験かを必ず確かめる。**

## 使いどころ・使い分け

「間違っていたら、誰にどんな損害が出るか」で、確かめ方を決める。

| 危険度 | 例 | 確かめ方 |
|---|---|---|
| 高い | 法令・判例、契約、医療、金額、顧客への回答、社外への発表 | 全項目を、人が原典で確認する。確認した人と日付を残す |
| 中くらい | 市場調査、競合分析、社内の報告書 | 結論を支える数字・固有名詞・引用を確認する |
| 低い | アイデア出し、言い換え、自分で書いた文章の推敲 | 違和感がないかを読む |

同じ作業でも、使う場面が変われば危険度も変わる。社内の下書きを社外に出すときは、「高い」に切り替える。

## 実務での使い方

### 対策1: 根拠になる資料を渡す(最も効く)

AIの記憶に頼らせず、資料やWebの情報をもとに答えさせる。

| やりたいこと | 使う機能(2026年12月時点) |
|---|---|
| 手元の資料だけをもとに答えさせる | Gemini Notebook(旧NotebookLM)。引用を押すと、資料の該当箇所を確かめられる |
| Webで調べさせる(ChatGPT) | 入力欄の「+」→「Web search」。出典は、回答のメニュー(•••)の「View sources」か「Sources」で見る |
| Webで調べさせる(Claude) | 左下の「+」→「Web search」。新しい画面では切り替えがなく、必要に応じて自動で検索する |
| Webで調べさせる(Gemini) | 回答の近くに出る「ソース」ボタンで、参照先を見る。ボタンが出なければ、リンクは提供されていない |
| 社内の文書全体から答えさせる | [RAG](../part07-data-analysis/rag-basics.md)(社内文書を検索してから答えさせる仕組み) |

### 対策2: 「わからない」と言えるようにする

資料をもとに答えさせるときの指示(コピペ用):

```
添付した資料だけを根拠に、次の質問に答えてください。

1. まず、質問に関係する箇所を、資料から一字一句そのまま抜き出し、番号を付ける
2. 抜き出した箇所だけを使って答え、文ごとに番号を示す
3. 資料に書かれていないことは「資料に記載なし」と書く。一般的な知識で補わない
4. 資料どうしが食い違う場合は、両方を示す

質問: ○○
```

先に原文を抜き出させる方法は、Anthropicの公式ガイドが、長い文書を扱うときの対策として勧めている。

### 対策3: 書いた後に、別の作業として点検させる

書いた会話の続きではなく、**新しい会話**で頼む。

```
次の文章を点検してください。書き直しはしないでください。

文章に含まれる事実(数字・日付・固有名詞・引用・制度の説明)を1つずつ表にしてください。
列: 該当する文 / 根拠になる資料の原文 / 判定
判定は次の3つから選ぶ。
- 一致: 資料の原文と意味が同じ
- 不一致: 資料と食い違う
- 根拠なし: 資料に見当たらない

【文章】○○
【資料】○○
```

この点検も間違えることがある。「不一致」「根拠なし」を先に直し、危険度の高いものは「一致」も人が確かめる。

### 対策4: 人の確認を、仕事の流れに組み込む

| 確認するもの | 確かめ方 |
|---|---|
| 出典のURL | 開いて、**その主張が本当に書かれているか**を読む。ページがあるだけでは不十分 |
| 法令・判例 | e-Gov法令検索や判例データベースで、番号と本文を引く |
| 統計・市場の数字 | 発表した機関の資料で、年・単位・対象を確かめる |
| 計算 | 表計算ソフトで計算し直す |
| 人名・会社名・役職 | 公式サイトで確かめる |

資料の末尾に付ける記録(コピペ用):

```
【AI利用と確認の記録】
AIを使った範囲: 下書き・要約・翻訳・その他(○○)
原典で確認した項目: 数字○件、引用○件、固有名詞○件
確認できず削除した項目: ○件
確認した人: ○○/確認日: ○年○月○日
```

## 注意点・よくある誤解

- **「Web検索を使えば正しくなる」とは限らない**: 検索先の情報が古い・間違っていることも、AIが読み違えることもある。出典が付いているのは「確かめられる状態」であって、「正しい」という意味ではない。
- **「複数のAIに聞いて一致したから正しい」とは言えない**: 同じ誤情報を学習していれば、同じように間違える。答えが割れたら怪しい、という見分けには使える。
- **「ハルシネーションを起こさないで」という指示は弱い**: 「資料にないことは記載なしと書く」のように、行動で指定する。
- **署名した人が責任を問われる**: 冒頭のミシシッピ州の件では、AIを使った弁護士だけでなく、内容を確かめずに名前を連ねた弁護士も、担当を外され罰金を科された。上司が確認せずに承認した場合も、同じ構図になる。
- **件数は増え続けている**: 裁判でAIの作った誤った内容が問題になった例を集めるデータベースには、2026年12月23日の時点で2,478件が載っている。
- **チャットボットの誤案内は、会社の責任になりうる**: カナダでは2024年に、航空会社Air Canadaのチャットボットが誤った割引の案内をし、会社が賠償を命じられた。社外向けに使うなら、[出力の検証](ai-output-validation-basics.md)と、人につなぐ道を用意する。
- **EUでは、ソフトウェアの欠陥にも「過失がなくても責任」の考え方が及ぶ**: 改正された製造物責任指令は、ソフトウェアを製品に含め、2026年12月9日より後に市場に出た製品に適用される。EU向けにAI機能を提供する企業は、法務に確認する。
- **資料を渡す前に、入れてよい情報かを確かめる**: 正確さのために社内文書を渡すと、今度は情報漏洩が問題になる([情報漏洩対策](information-leakage-prevention.md))。

## 最初の一歩

最近AIに作らせた資料を1つ開き、数字と固有名詞を3つ選んで、原典で確かめてみる。1つでも違っていたら、その種類の作業には「確認の記録」を付けることにする。

## 関連トピック

- [生成AIの出力検証(出力側ガードレール)の基本](ai-output-validation-basics.md)
- [生成AI利用における情報漏洩対策](information-leakage-prevention.md)
- [RAG(検索拡張生成)の基本](../part07-data-analysis/rag-basics.md)
- [NotebookLM(Gemini Notebook)の基本](../part08-specialized-ai-tools/notebooklm-basics.md)
- [ChatGPTのWeb検索機能](../part03-ai-chat-tools/chatgpt-web-search-feature.md)
- [プロンプトの基本構成要素](../part05-prompt-engineering/prompt-basic-structure.md)
- [Human in the Loop(人間参加型)の業務設計](../part12-business-practice/human-in-the-loop-basics.md)

## 更新履歴

### 2026-12-30: 対策を4段階に整理して全面改訂
- **内容**: 裁判例とランキングの数値を2026年11〜12月時点に差し替え、各ツールの検索・出典確認の手順を現行の画面に更新(NotebookLMはGemini Notebookに改称)。点検用の指示と「AI利用と確認の記録」を追加。原典を確認できなかった数値と、古いモデルの成績は削除
- **出典**: [OpenAI: Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/)、[Vectara: Hallucination Leaderboard](https://github.com/vectara/hallucination-leaderboard)、[Damien Charlotin: AI Hallucination Cases](https://www.damiencharlotin.com/hallucinations/)、[Business Insider Japan(2026年7月)](https://www.businessinsider.jp/article/2607-mississippi-judge-removes-lawyers-lawsuit-ai-hallucinations-court-filings/)、[Anthropic: Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)、[ChatGPT search](https://help.openai.com/en/articles/9237897-chatgpt-search)、[Claude: Web search](https://support.claude.com/en/articles/10684626-enable-and-use-web-search)、[Gemini: ソースの表示](https://support.google.com/gemini/answer/14143489?hl=ja&co=GENIE.Platform%3DDesktop)、[Gemini Notebook ヘルプ](https://support.google.com/notebooklm/answer/16179559?hl=ja)、[ブリティッシュコロンビア州民事紛争審判所: Moffatt v. Air Canada](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do)、[EU: Directive 2024/2853](https://eur-lex.europa.eu/eli/dir/2024/2853/oj/eng)

### 2026-08-22: Vectara定番リーダーボードの最新値、GPT-5.6の評価手法、8月の法的トラブル事例とEUの無過失責任規制を追記

- **内容**: 「仕組み・背景」にVectaraの定番HHEM-2.3リーダーボード(2026年5月時点、上位Finix S1 1.8%・GPT-5.4-nano 3.1%・Gemini 2.5 Flash-Lite 3.3%、下位Ministral 3 3B 24.2%等)の具体的な数値を追加し、AA-Omniscience系の知識問答ベンチマークの記述は集計元による数値のばらつきを踏まえて「要約と知識問答で同一モデルでも結果が大きく変わる」という論点にフォーカスするよう調整。OpenAIのGPT-5.6(2026年8月)による幻覚評価の手法変化(ユーザーが報告した誤りの再現率を測る方式)とその限界(評価対象が幻覚しやすい場面に限定)を追記。「注意点」の法的トラブル事例をDamien Charlotin氏のデータベース最新値(2026年8月11日時点で世界1,870件)に更新し、2026年8月の新規事案3件(Barteca Holdings v. Tacobarn、Booker v. U.S. Bank、In re BFI Waste Systems of Tennessee)を追加。EU AI Actの適用拡大(2026年8月2日)と改正EU製造物責任指令による無過失責任の規制動向を新規に追記
- **出典**: [vectara/hallucination-leaderboard | GitHub](https://github.com/vectara/hallucination-leaderboard)、[Latest AI Hallucination Rates & Benchmarks for New AI Models August 2026 | Suprmind](https://suprmind.ai/hub/ai-hallucination-rates-and-benchmarks/)、[AI Model Hallucination Rates 2026 | CodingFleet](https://codingfleet.com/blog/ai-model-hallucination-rates-2026/)、[GPT-5.6: The System Card | Don't Worry About the Vase (Zvi Mowshowitz)](https://thezvi.wordpress.com/2026/06/28/gpt-5-6-the-system-card/)、[GPT-5.6 Preview System Card | OpenAI Deployment Safety Hub](https://deploymentsafety.openai.com/gpt-5-6-preview/introduction)、[A Spoonful Of Sugar: Bryan Sugar's AI Litigation Insights - August 2026 | Mondaq](https://www.mondaq.com/unitedstates/new-technology/1832336/a-spoonful-of-sugar-%7C-bryan-sugars-ai-litigation-insights-august-2026)、[AI Hallucination Cases Database – Damien Charlotin](https://www.damiencharlotin.com/hallucinations/)、[AI Hallucination Cases: The 1,598/1,870-Case Sanctions Tracker | HAQQ](https://www.haqq.ai/blog/ai-legal-hallucination-audit)、[AI Act | Shaping Europe's digital future | European Commission](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)、[How to Draft an AI Vendor Contract Addendum to Meet the EU AI Act and Reduce Model Hallucination Liability in 2026 | Attorneys.Media](https://attorneys.media/how-to-draft-an-ai-vendor-contract-addendum-to-meet-the-eu-ai-act-and-reduce-model-hallucination-liability-in-2026/)

### 2026-07-24: ベンチマーク数値と法的トラブル事例を最新化
- **内容**: 「仕組み・背景」のVectaraベンチマーク記述を2026年の次世代版(HHEM+FaithJudge)に基づく数値に更新し、要約タスクと知識問答タスクでは同じモデルでも幻覚率が大きく異なる点(例: Gemini 3 Proが要約では低くAA-Omniscienceでは約88%)を追加。OpenAIのGPT-5.2〜5.5 Instantによる幻覚率削減(最大52.5%)とその要因(モデル改良ではなくpost-trainingの工夫)を追記。「注意点」の法的トラブル事例をDamien Charlotin氏のデータベース最新値(2026年6月時点で世界1,598件)、インディアナ州連邦地裁の制裁事案、City of Aberdeen事件、連邦裁判所のAI開示標準命令の最新状況(300人超の連邦判事・30以上の地裁)に更新
- **出典**: [AI Model Hallucination Rates 2026: Vectara HHEM & AA-Omniscience Rankings | CodingFleet](https://codingfleet.com/blog/ai-model-hallucination-rates-2026/)、[Introducing the Next Generation of Vectara's Hallucination Leaderboard](https://www.vectara.com/blog/introducing-the-next-generation-of-vectaras-hallucination-leaderboard)、[GPT-5.5 Instant reduces hallucinations by 52.5% | rollingout](https://rollingout.com/2026/05/05/openais-gpt-5-5-instant-reduces/)、[GPT-5.5 didn't cut hallucinations 60%. Here's what it did. | Wire Blog](https://usewire.io/blog/gpt-5-5-hallucination-drop-is-a-context-engineering-win/)、[AI Hallucination Cases Database – Damien Charlotin](https://www.damiencharlotin.com/hallucinations/)、[1,227 Fabricated Citations and Counting | PlatinumIDS Blog](https://blog.platinumids.com/blog/ai-hallucination-crisis-courts-2026)、[AIが生成した「架空の判例」を使用した弁護士に1万5,000ドルの制裁金 | Ledge.ai](https://ledge.ai/articles/ai_generated_fake_cases_legal_sanction)、[Court AI Disclosure Requirements: A Tracker | Tracelaw Knowledge Base](https://trace.law/kb/court-ai-disclosure-orders)

### 2026-07-06: 重複ページの統合
- **内容**: 重複していた hallucination-countermeasures.md と hallucination-mitigation.md を本ページに統合。推論モデルの幻覚率(o3のPersonQA約33%)、Copilot/Perplexityの検索機能、Claude Citationsの効果(出典誤り10%→0%)、NotebookLMのソースグラウンディングとプロンプト例、Geminiの「回答を再確認」機能、弁護士制裁事例の詳細(Mata v. Avianca、オレゴン州11万ドル制裁、連邦地裁の標準命令)を取り込み
- **出典**: [Introducing Citations on the Anthropic API](https://claude.com/blog/introducing-citations-api)、[How does Perplexity work? | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/10352895-how-does-perplexity-work)、[NY Lawyer Fined $5,000 for ChatGPT Fake Citations | Spellbook](https://spellbook.com/learn/lawyer-who-used-chatgpt)、[A New Wrinkle in AI Hallucination Cases | LawSites](https://www.lawnext.com/2025/09/a-new-wrinkle-in-ai-hallucination-cases-lawyers-dinged-for-failing-to-detect-opponents-fake-citations.html)、[AI Hallucination Rates Across Different Models 2026](https://www.aboutchromebooks.com/ai-hallucination-rates-across-different-models/)、[Google Gemini アプリ ヘルプ](https://support.google.com/gemini/answer/14143489?hl=ja)、[アスカゼ: NotebookLMのハルシネーション対策](https://asukaze.co.jp/notebooklm-hallucination/)

### 2026-07-05: 初版執筆
- **内容**: ハルシネーションの定義・発生要因(OpenAIの2025年研究に基づく仕組みの解説)、業務でのリスク判断基準、Web検索・RAGの活用法、出典要求・自己検証プロンプト例、ファクトチェック工程の設計、ChatGPT/Claude/Geminiの引用表示機能の比較、法律分野の幻覚率・Air Canadaの訴訟事例などを整理
- **出典**: [Why language models hallucinate | OpenAI](https://openai.com/index/why-language-models-hallucinate/)、[Computerworld](https://www.computerworld.com/article/4059383/openai-admits-ai-hallucinations-are-mathematically-inevitable-not-just-engineering-flaws.html)、[OpenAI Help Center: ChatGPT Search](https://help.openai.com/en/articles/9237897-chatgpt-search)、[Claude web search now available globally on all plans | Anthropic](https://www.anthropic.com/news/web-search)、[Claude Web Search Tool | Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)、[Grounding with Google Search | Gemini API](https://ai.google.dev/gemini-api/docs/google-search)、[Vectara Hallucination Leaderboard解説 | CodingFleet](https://codingfleet.com/blog/ai-model-hallucination-rates-2026/)、[ChatGPT虚偽判例でユタ州弁護士が制裁処分 | innovatopia](https://innovatopia.jp/tech-social/tech-social-news/56141/)、[生成AIに騙される弁護士がいまだに相次ぐ | JBpress](https://jbpress.ismedia.jp/articles/-/86872)、[What Air Canada Lost In 'Remarkable' Lying AI Chatbot Case | Forbes](https://www.forbes.com/sites/marisagarcia/2024/02/19/what-air-canada-lost-in-remarkable-lying-ai-chatbot-case/)、[Moffatt v. Air Canada: A Misrepresentation by an AI Chatbot | McCarthy Tétrault](https://www.mccarthy.ca/en/insights/blogs/techlex/moffatt-v-air-canada-misrepresentation-ai-chatbot)
