---
title: "生成AI利用コストの管理・予算配分"
part: 12
chapter: 第1章 導入の設計
tags: [コスト管理, 予算配分, チャージバック, トークン課金, 利用上限, FinOps, AIエージェント]
created: 2026-07-25
updated: 2027-01-02
---

# 生成AI利用コストの管理・予算配分

## これは何か

「AIに毎月いくら使っているのか」「どの部署が負担するのか」「来年度はいくら積めばよいのか」。利用が広がると、経営企画や情報システム部門はこの3つを聞かれます。人数で決まる契約と、使った分だけ請求される契約が混ざるため、ライセンス数×単価の計算だけでは答えられません。

このページでは、費用の**見積もり・上限の設定・部門への配分**を扱います。投じた費用に見合う成果が出たかどうかは[生成AI導入のROI測定・効果測定の考え方](ai-roi-measurement.md)を参照してください。

## 仕組み・背景

### 費用は3種類に分かれる

| 種類 | 例 | 毎月の金額 |
|---|---|---|
| 席の料金(1人いくら) | ChatGPT Business、Claude Team、Microsoft 365 Copilot | 人数で決まる |
| 従量課金(使った分) | OpenAI・Anthropic・GoogleのAPI | 処理した量とモデルで決まる |
| 席の料金+従量課金 | Claude Enterprise、ChatGPT Enterpriseのトークンベース課金、Copilotの一部の高度な機能 | 基本額は読めるが、上乗せ分は使い方しだい |

3つ目の形が増えています。「席の契約だから定額」と決めつけず、契約書で上乗せの有無を確認してください。

従量課金は**トークン**(AIが文章を処理するときの単位)の量で決まります。送る文章(入力)と返ってくる文章(出力)で単価が違い、主要モデルでは出力が入力の5〜8倍ほどです。詳しくは[トークンとは何か](../part02-llm-basics/what-are-tokens.md)で説明しています。

### 予算が外れる主な原因

- **モデルの選び方で桁が変わる**: 同じ処理でも、最上位と軽量のモデルでは単価が80倍違うことがある
- **1回の依頼が何回もの処理になる**: AIエージェント(手順を自分で考えて作業を進めるAI)は、調べる・判断する・確かめるたびにAIを呼び出す。Gartnerは2026年3月、エージェント型の処理は通常のチャットの5〜30倍のトークンを使うと指摘した
- **画面に出ない処理も課金される**: 回答の前に考える時間が長いモデルでは、考えた分も出力として請求される
- **単価が途中で変わる**: 下がるだけでなく、上がることもある(次の節)

### 単価は下がるとは限らない(2027年1月の例)

2027年1月2日時点で、次の変更が公式の料金ページに載っています。

| 変更 | 内容 | 影響を受ける使い方 |
|---|---|---|
| Gemini 3.8 Flash・3.6 Flashの値上げ(2027年1月1日) | 入力$0.75→$1.50、出力$3.75→$7.50(100万トークンあたり) | この2つを使う自動処理は、同じ量でも請求が2倍になる |
| Gemini 4系のキャッシュ書き込みの有料化(2027年1月12日) | 書き込みが入力単価の1.25倍に。読み取りは入力単価の5%のまま | 同じ資料を繰り返し読ませる処理。1回しか読まない資料では割高になる |
| 軽量モデルの低価格化 | Claude Haiku 5.5とGPT-6 Lunaが入力$0.10・出力$0.50。1世代前のClaude Haiku 4.5は入力$1・出力$5 | 分類・抽出・短い要約。旧モデルのまま動いている処理は見直す価値がある |

値上げ後のGemini 3.8 Flashは、上位にあたるGemini Heliumと同じ単価です。安さを理由に選んでいた場合は、選び直しの対象になります。

**キャッシュ**は、毎回送る同じ文章を一時的に保存し、2回目以降を安く読む仕組みです。

## 使いどころ・使い分け

### 席の契約と従量課金のどちらにするか

| 状況 | 向く契約 | 理由 |
|---|---|---|
| 多くの社員が毎日チャットで使う | 席の料金 | 人数で予算が確定する |
| 社内システムに組み込む、大量の書類を自動処理する | 従量課金 | 人数と関係なく、処理量に比例する |
| 月に数回しか使わない人が多い | 席を絞り、希望者に割り当てる | 使わない席が無駄になる |
| 一部の人だけ上限に何度も達する | その人だけ上位の席にする | 全員を上位にするより安い |

上位の席は、ChatGPT Business・Claude Teamとも標準の5倍の料金です(年払いで$20と$100)。50人の会社で考えると次のようになります。

- 全員が標準席: 50席×$20=**月$1,000**
- 5人だけ上位席: 45席×$20+5席×$100=**月$1,400**
- 全員が上位席: 50席×$100=**月$5,000**

### モデルを使い分けると費用はどう変わるか

問い合わせ1万件を要約する処理を例に、月額を試算しました。1件あたり入力2,000トークン・出力500トークン、割引なしの条件です。

| モデルの位置づけ | 例 | 月額の目安 |
|---|---|---|
| 軽量 | GPT-6 Luna、Claude Haiku 5.5 | 約$4.5 |
| 軽量 | Gemini 3.5 Flash-Lite | 約$18.5 |
| 日常業務の主力 | Gemini Helium | 約$67.5 |
| 日常業務の主力 | GPT-6.2 Sol、Claude Sonnet 5.6 | 約$90 |
| 高度な分析 | Claude Opus 5.6 | 約$180 |
| 最上位 | GPT-6.3 Astra、Claude Fable 5.2 | 約$360 |

2027年1月2日時点の公式単価で計算した値です。同じ文章でも会社ごとにトークンの数え方が違うため、実際の請求とは差が出ます。単価の一覧は[主要LLM APIの横断比較](../part09-api-development/llm-api-cross-tool-comparison.md)にまとめています。

まず軽量モデルで試し、品質が足りない処理だけ上位に替えるのが基本です。ただし、安いモデルでやり直しや人の手直しが増えると、かえって高くつきます。**1件を完了するまでの費用**で比べてください。

## 実務での使い方

### 1. 席の料金を確認する(2027年1月時点)

| 製品 | 標準の席(年払い/月払い) | 予算で見落としやすい点 |
|---|---|---|
| ChatGPT Business | $20 / $25 | APIクレジットが1席あたり月$20付く(上位席は$100。会社全体で月$500まで) |
| Claude Team | $20 / $25 | 席数は2〜150 |
| Claude Enterprise | $20(年払い、20席以上) | 使った分は別に、APIの料金で請求される |
| Gemini Team | $20 / $25 | 200席まで。Google Workspaceの契約は不要 |
| Microsoft 365 Copilot Business | $21 / $25.20 | 別にMicrosoft 365の契約が必要。$18の割引は2026年12月31日までの申し込みが対象で、初年度だけ |
| ChatGPT Enterprise | 個別見積もり | 席の料金に使用量を足す契約がある |

表は米ドル・税別です。プランごとの機能は[主要AIチャットツールのプラン・料金・モデル横断比較](../part03-ai-chat-tools/ai-chat-tools-plan-model-comparison.md)を参照してください。

Copilot Businessの割引は、2027年1月2日の時点でも公式ページに$18と表示されていました。申込期限は過ぎているため、見積もりには通常価格の$21を使い、割引が続くかどうかは販売店に確認してください。

### 2. 従量課金に上限を設定する

上限には「通知だけ」のものと「実際に止まる」ものがあります。各社で場所も動作も違います。

| 提供元 | 設定する場所 | 上限に達したとき |
|---|---|---|
| OpenAI | Organization limitsの「Edit spend limit」で月額を入力し、**「Enforce a hard limit」をオン**にする。プロジェクトやAPIキーごとにも設定できる | オンなら止まる。通知(Spend alerts)だけの設定では止まらない |
| Anthropic | Claude Consoleの「Spend limits」。ワークスペース(用途や部署ごとの区画)単位でも設定できる | 止まる |
| Google(Gemini API) | Google AI Studioの「Spend」ページにある「Monthly spend cap」(プロジェクト単位、試験的な機能) | 反映に約10分かかり、超えることがある。前払いの残高が0になった場合は止まる |

- OpenAIも反映が即時ではなく、設定額を少し超えることがあると説明している
- 上限に達すると、顧客向けのサービスも止まる。**本番用と検証用は分け、検証用だけ低い上限にする**
- 上限の8割で担当者に通知が届くようにし、止まる前に判断する時間をつくる

### 3. 費用を下げる順番

1. **使われていない処理と席を止める**: 管理画面で30日間使っていない席を探す
2. **モデルを下げて試す**: 同じ20件を軽量モデルで処理し、合格率を比べる
3. **急がない処理をまとめる**: 3社とも、まとめて後から受け取る方式(バッチ処理)は通常の半額。夜間の集計や大量の分類に向く
4. **繰り返し送る文章をキャッシュする**: 長い指示文や社内規程を毎回送る処理に効く
5. **出力を短くする**: 「200字以内」「JSONの3項目だけ」のように指定する。出力のほうが単価が高いため、効果が大きい

### 4. 部門に配分する

| 方式 | 内容 | 向く時期 |
|---|---|---|
| 見せるだけ(ショーバック) | 部門ごとの利用額を共有し、請求はしない | 導入初期。利用の実態をつかむ段階 |
| 請求する(チャージバック) | 実績に応じて各部門の予算から差し引く | 分け方に合意できた後 |

最初から請求すると「そんなに使っていない」という反発が起きやすく、利用も縮みます。数か月は見せるだけにして、分け方に納得を得てから請求に移ります。

分けられるようにするには、**契約した日から**部署や用途ごとにプロジェクト・ワークスペース・APIキーを分けておく必要があります。1つのキーを全社で使い回すと、後から内訳を出せません。

### 5. コピペで使える月次報告のひな形

```
【生成AI費用 月次報告】 対象: 2027年◯月 / 部署: ◯◯部

1. 席の料金
   契約◯席(うち30日以内に利用◯席)× 単価$◯ = $◯

2. 従量課金
   用途A(問い合わせの分類): $◯ / 処理◯件 / 1件あたり$◯
   用途B(議事録の要約)  : $◯ / 処理◯件 / 1件あたり$◯

3. 合計  $◯(予算$◯に対して◯%) 円換算: 社内レート1ドル=◯円

4. 前月からの増減と理由
   例: 用途Aの件数が1.5倍。1件あたりの費用は変わらず

5. 来月の変更予定
   例: 使っている◯◯の単価が◯日に改定。影響額は月$◯

6. 判断してほしいこと
   例: 未使用の◯席を解約してよいか
```

合計額だけでなく**1件あたりの費用**を書くのが要点です。業務量が増えた結果なのか、無駄が増えたのかを見分けられます。

### 6. 開発者向けツールの予算

コーディング用のエージェントは、1人あたりの金額が大きくなりやすい分野です。Anthropicは、企業でのClaude Codeの平均を開発者1人・稼働1日あたり約$13、月$150〜250と公表しています。利用者の9割は1日$30未満です。

平均だけで全員分を積まず、少人数で1か月試した実績をもとに予算を組むよう、Anthropicも勧めています。

## 注意点・よくある誤解

- **「席を契約しているからAPIも使える」は誤解**: 基本は別の契約・別の請求になる。ChatGPT BusinessやClaude Teamにはクレジットが付くが、月の上限がある。付いているかどうかと、その範囲を確認する
- **上限なしのAPIキーを渡さない**: キーが外部に漏れると、第三者の利用分まで請求される。キーごとに上限を付け、プログラムの中に直接書かない
- **旧モデルの単価で見積もらない**: 新しいモデルは単価が同じでも、同じ文章のトークン数が増えることがある。Anthropicは、Claude 4.7以降では同じ文章が約30%多いトークンになると説明している
- **長い資料で単価が上がるモデルがある**: GPT-6系は入力が27.2万トークンを超えると、その依頼の全体が入力2倍・出力1.5倍になる。Claude Haiku 5.5は10万トークンを超えると5倍になる
- **単価が下がっても総額は下がらない場合がある**: Gartnerは2026年8月、トークン単価が下がる一方で、エージェント型の処理1件あたりの費用は2028年までに5倍を超えると予測した
- **割引後の金額で稟議を通さない**: 初年度だけの割引や期間限定の単価は、2年目に差額が出る。通常価格の年額を書き、割引は別の行に示す

## 最初の一歩

会社で使っているAPIキーを1つ選び、管理画面で上限の設定を開いてください。「通知だけ」なのか「実際に止まる」のかを確かめ、止まらない設定なら月額の上限を入れます。

## 関連トピック

- [生成AI導入のROI測定・効果測定の考え方](ai-roi-measurement.md)
- [生成AI導入の社内展開・浸透のすすめ方](ai-adoption-rollout-basics.md)
- [主要AIチャットツールのプラン・料金・モデル横断比較](../part03-ai-chat-tools/ai-chat-tools-plan-model-comparison.md)
- [主要LLM APIの横断比較(OpenAI・Anthropic・Google)](../part09-api-development/llm-api-cross-tool-comparison.md)
- [バッチ処理(Batch API)の基本](../part09-api-development/batch-api-basics.md)
- [トークンとは何か](../part02-llm-basics/what-are-tokens.md)

## 更新履歴

### 2027-01-02: 2027年1月の料金改定に合わせて全面改訂
- **内容**: Gemini 3.8 Flash・3.6 Flashの値上げ、Gemini 4系のキャッシュ有料化、軽量モデルの低価格化を反映し、モデル別の月額試算を追加。OpenAIの上限は「通知だけで止まらない」としていた記述を、強制停止を選べる現行仕様に訂正。3社の上限設定の比較表と月次報告のひな形を追加し、一次情報で確認できない調査の数値を削除
- **出典**: [Google: Gemini API Pricing](https://aistudio.google.com/docs/pricing)、[Google: Gemini API Billing](https://aistudio.google.com/docs/billing)、[OpenAI: API Pricing](https://developers.openai.com/api/docs/pricing)、[OpenAI: Spend limits](https://developers.openai.com/api/docs/guides/spend-limits)、[OpenAI: Business plan pricing](https://openai.com/api/pricing/)、[Claude Platform Docs: Pricing](https://platform.claude.com/docs/en/about-claude/pricing)、[Claude Platform Docs: Rate limits](https://platform.claude.com/docs/en/api/rate-limits)、[Claude Code Docs: Manage costs effectively](https://code.claude.com/docs/en/costs)、[Microsoft 365 Copilot Plans and Pricing](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing)、[Gartner: LLM推論費用の予測(2026年3月)](https://www.gartner.com/en/newsroom/press-releases/2026-03-25-gartner-predicts-that-by-2030-performing-inference-on-an-llm-with-1-trillion-parameters-will-cost-genai-providers-over-90-percent-less-than-in-2025)、[Gartner: AI Inference Costs Per Agentic Workflow](https://www.gartner.com/en/newsroom/press-releases/2026-08-17-gartner-predicts-ai-inference-costs-per-agentic-workflow-will-increase-more-than-fivefold-through-2028)

### 2026-09-19: 料金プラン・API単価・課金方式の変化を最新化
- **内容**: OpenAIがChatGPT Enterpriseの新規契約向けに、座席料+利用量(トークン計測)のハイブリッド課金「トークンベース課金」を追加した点(既存のクレジット制Enterpriseと並存)を反映し、「シート課金 vs 従量課金」の二分法にハイブリッド契約という第三の選択肢が出てきたことを追記。Google Workspaceの新アドオン「AI Expanded Access」(2026年2月提供開始、画像・動画生成やNotebookLMの利用上限を引き上げる、価格非公開)をGeminiの価格表に追加。Microsoft 365 Copilot Businessの期間限定価格($18、2026年7月1日〜12月31日)を公式ページで再確認(変更なし)。モデル単価の具体例として、OpenAI「GPT-6 Astra」(入力$10/出力$50、2026年9月3日リリース)・Anthropic「Claude Opus 5」(入力$5/出力$25)・Google「Gemini 3.5 Flash-Lite」(入力$0.30/出力$2.50程度)を追加し、Anthropicが「Claude Sonnet 5」の導入価格($2/$10)を2026年9月1日の値上げ予定($3/$15)を撤回してそのまま据え置くと発表した点(モデル単価の予見可能性に関する事例)を追記
- **出典**: [ChatGPT Rate Card (Enterprise token-based pricing) - OpenAI Help Center](https://help.openai.com/en/articles/20001415-chatgpt-rate-card-enterprise-token-based-pricing)、[Token-based billing for ChatGPT Enterprise - OpenAI Help Center](https://help.openai.com/en/articles/20001520-token-based-billing-for-chatgpt-enterprise)、[Microsoft 365 Copilot Plans and Pricing(公式)](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing)、[Google Workspace Updates: Get higher access to advanced AI in Google Workspace(公式)](https://workspaceupdates.googleblog.com/2026/02/google-workspace-ai-expanded-access.html)、[AI Expanded Access - Google Workspace Help(公式)](https://knowledge.workspace.google.com/admin/generative-ai/workspace-with-gemini/ai-expanded-access)、[GPT-6 Astra: A new generation of intelligence - OpenAI(公式)](https://openai.com/index/gpt-6-astra/)、[GPT-6 Astra Pricing Confirms OpenAI's Premium Track - Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/gpt-6-astra-pricing-confirms-125442006.html)、[Pricing - Claude Platform Docs(公式)](https://platform.claude.com/docs/en/about-claude/pricing)、[Claude Opus 5 pricing in 2026 - eesel AI](https://www.eesel.ai/blog/claude-opus-5-pricing)、[Gemini pricing in 2026 - CloudZero](https://www.cloudzero.com/blog/gemini-pricing/)

### 2026-08-28: 料金プラン・統計データを最新化
- **内容**: ChatGPT Businessに5倍利用量・5時間上限撤廃の新シート「Premium」($125/$100)が2026年8月に新設された点、Microsoft 365 Copilot Businessの特別価格($18)の適用期間が2026年12月31日まで延長された点、Claude Teamのシート数下限が2026年7月20日に5席→2席へ緩和され上限150席が明示された点、Claude Enterpriseがセルフサーブ最低20席・営業経由最低50席である点を反映。FinOps Foundation「State of FinOps 2026」の新データ(AI予算超過企業73%、エージェント型プロジェクトの予算超過率2.4倍、トークン単価8割下落に対しAI支出総額は4.8倍に増加)、Gartnerが2026年8月に発表した「推論のパラドックス」(トークン単価は下がるがエージェント型ワークフローの推論コストは2028年までに5倍超に増加)を追加。Anthropic公式のClaude Code実コスト目安(開発者1人・1日$13、月$150〜250)、Copilot Studioクレジットの機能別消費量(エージェントのアクション1回で25クレジット以上)を新たに追記
- **出典**: [ChatGPT Business Pricing: The New $125 Premium Seats - tokenkarma](https://tokenkarma.app/blog/chatgpt-business-premium-seats-pricing-2026/)、[ChatGPT Business Adds $125 Premium Seat for Power Users Hitting Five-Hour Cap - Tech Times](https://www.techtimes.com/articles/323905/20260811/chatgpt-business-adds-125-premium-seat-power-users-hitting-five-hour-cap.htm)、[Microsoft 365 Copilot Plans and Pricing (公式)](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing)、[Claude Team Now Starts at 2 Seats - Pasquale Pillitteri](https://pasqualepillitteri.it/en/news/8545/claude-team-2-seats-small-teams)、[Anthropic Cuts Claude Team Plan Minimum to Two Seats - AI News Blitz](https://www.ainewsblitz.com/brief/ue66jgUJWFuS)、[What is the Team plan? - Anthropic Help Center](https://support.claude.com/en/articles/9266767-what-is-the-team-plan)、[Claude Pricing 2026 - CloudZero](https://www.cloudzero.com/blog/claude-pricing/)、[Manage costs effectively - Claude Code Docs](https://code.claude.com/docs/en/costs)、[State of FinOps 2026 Report - FinOps Foundation](https://data.finops.org/)、[AI FinOps in 2026: 73% Blow Budget, 98% Now Track - THE D*AI*LY BRIEF](https://www.beri.net/article/ai-finops-2026-73-percent-blow-budget-cfo-fix)、[The State of FinOps 2026 Report - Revenium](https://www.revenium.ai/post/the-2026-state-of-finops-report)、[Gartner Predicts AI Inference Costs Per Agentic Workflow Will Increase More Than Fivefold Through 2028 (公式)](https://www.gartner.com/en/newsroom/press-releases/2026-08-17-gartner-predicts-ai-inference-costs-per-agentic-workflow-will-increase-more-than-fivefold-through-2028)、[Agentic AI costs set to balloon fivefold by 2028 - The Register](https://www.theregister.com/ai-and-ml/2026/08/17/agentic-ai-costs-set-to-balloon-fivefold-by-2028/)、[Agentic AI Inference Cost: Why Agents Burn 5-30x Tokens - Spheron](https://www.spheron.network/blog/agentic-ai-inference-cost-2026/)、[Gartner Predicts Over 40% of Agentic AI Projects Will Be Canceled by End of 2027 (公式)](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)、[Copilot Studio Pricing in 2026: What Credits Actually Cost - Coworker](https://coworker.ai/blog/copilot-studio-pricing)

### 2026-07-25: 初版執筆
- **内容**: トークン課金の基本構造(シート課金と従量課金の違い)、ChatGPT Business/Enterprise・Microsoft 365 Copilot・Claude Team/Enterprise・Gemini for Workspaceの2026年7月時点の価格帯、部門別予算配分・社内チャージバック(ショーバック→チャージバックの段階的導入、OpenAI Projects・Anthropic Workspaces・Azure Cost Managementタグ付けによる可視化)、AIエージェントの多重呼び出しによるコスト増大リスク(Gartnerのトークン消費倍率・プロジェクト中止予測)、無制限APIキー配布や公開APIキー流出による請求書ショックの実例を整理
- **出典**: [ChatGPT Enterprise Pricing - Coworker](https://coworker.ai/blog/chatgpt-enterprise-pricing)、[ChatGPT for Work Pricing - eesel AI](https://www.eesel.ai/blog/chatgpt-work-pricing)、[Microsoft 365 Copilot Pricing (公式)](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing)、[Microsoft 365 Copilot Studio Pricing (公式)](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing/copilot-studio)、[Claude Enterprise Pricing - tl;dv](https://tldv.io/blog/claude-enterprise-pricing/)、[Google includes Gemini in Workspace with new pricing model - AppXite](https://www.appxite.com/blog/google-includes-gemini-ai-into-workspace-with-new-pricing-model)、[Gemini Enterprise Pricing - Coworker](https://coworker.ai/blog/gemini-enterprise-pricing)、[FinOps for AI Overview - FinOps Foundation](https://www.finops.org/wg/finops-for-ai-overview/)、[FinOps X 2026 Day 1 Keynote - FinOps Foundation](https://www.finops.org/insights/finops-x-2026-day-1-keynote/)、[LLM Cost Management: AI Showback and Chargeback - Kong](https://konghq.com/blog/enterprise/llm-cost-management-ai-showback-and-chargeback)、[OpenAI Spend Limit: How to Cap Your API Bill - Alephant](https://blog.alephant.io/openai-spend-limit-how-to-cap-your-api-bill-2026/)、[Creating and Managing Workspaces in the Claude Console - Claude Help Center](https://support.claude.com/en/articles/9796807-creating-and-managing-workspaces-in-the-claude-console)、[Managing Azure OpenAI Costs with the FinOps Toolkit and FOCUS - Microsoft Tech Community](https://techcommunity.microsoft.com/blog/finopsblog/managing-azure-openai-costs-with-the-finops-toolkit-and-focus-turning-tokens-int/4413886)、[Microsoft Copilot Usage Reports - Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-copilot-usage)、[AI Agent Token Sprawl - Tentoro](https://tentoro.ai/blog/ai-agent-token-sprawl/)、[Agentic AI Costs at Scale - Cockroach Labs](https://www.cockroachlabs.com/blog/agentic-ai-costs-at-scale/)、[Uber CTO Shows Claude Code Can Blow AI Budgets - The Information](https://www.theinformation.com/newsletters/applied-ai/uber-cto-shows-claude-code-can-blow-ai-budgets)、[Uber Burns Its 2026 AI Budget In Four Months On Claude Code - Forbes](https://www.forbes.com/sites/janakirammsv/2026/05/17/uber-burns-its-2026-ai-budget-in-four-months-on-claude-code/)、[Claude AI Costs Climb: Company Spent Half a Billion Dollars in a Single Month - Fast Company](https://www.fastcompany.com/91550884/claude-ai-costs-climb-company-spent-half-a-billion-dollars-in-a-single-month-report)、[The Agentic AI Tax: Why Your Token Budget Is About To Explode - VamsiTalksTech](https://www.vamsitalkstech.com/ai/the-agentic-ai-tax-why-your-token-budget-is-about-to-explode/)、[Google Cloud Customer Wakes Up to $18,000 Bill Despite $7 Budget - Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/google-cloud-customer-wakes-up-to-usd18-000-bill-despite-usd7-budget-thanks-to-forgotten-public-api-key-attacker-put-in-60-000-requests-and-blasted-through-usd1-400-spending-cap)
