---
title: ChatGPTのプラン比較
part: 3
chapter: 第1章 プラン・モデルの選び方
tags: [ChatGPT, 料金プラン, Go, Plus, Pro, Business, Enterprise, Edu]
created: 2026-07-04
updated: 2026-12-20
---

# ChatGPTのプラン比較

## これは何か

ChatGPTには無料のFreeから法人向けのEnterpriseまで複数のプランがあり、使えるモデル・利用量の上限・管理機能が大きく異なる。「とりあえずPlusにしておけばよい」と考えて契約すると、業務利用に必要なガバナンス機能(入力データを学習に使わない既定設定やSSO)が個人向けプランには無いことに後から気づく。逆に、日常の文章作成だけなら無料でも足りる場面が増えている。自分・自社の使い方に見合ったプランを選ぶための整理をしておく。

## 仕組み・背景

### 2026年12月時点の全体像

プランは大きく**個人向け(Free/Go/Plus/Pro)**と**法人向け(Business/Enterprise/Edu)**に分かれる。2026年後半の改定で、プラン間の差は「使える・使えない」から「**どのモデルを、どれだけの量(利用枠)使えるか**」に移った。

**個人向け(2026年12月時点、公式料金ページの米ドル表示)**

| プラン | 月額 | チャットのモデル | 利用量の考え方 | 位置づけ |
|---|---|---|---|---|
| Free | $0 | GPT-6 Luna(モデルは選べない) | 日常のテキストチャットは無制限(乱用防止の制限はあり)。アップロード・画像生成・音声・Deep Research・Codexは少なめの上限 | お試し〜日常の文章作成。広告表示の対象 |
| Go | $8 | GPT-6 Luna(GPT-5.6 Solや旧モデルは対象外) | テキストは無制限。画像生成・アップロード・データ分析・音声の上限がFreeより高く、文脈(記憶)も長い | 画像やファイルをFreeより多く使いたい個人。広告表示の対象。月払いのみ |
| Plus | $20 | GPT-6 Sol(Instant/Medium/High)、会話向けのGPT-6.2、GPT-6.3 Astra(Light/Medium) | 「5時間ごと」と「週ごと」の2つの枠を共有。Instantのテキスト返信は枠を消費しない | 業務で日常的に使う個人の標準。dots(常時稼働型エージェント)、Codex、Deep Research、プロジェクト、スケジュールタスク |
| Pro | $100/$200/$500の3段階 | Plusの全モデルに加え、GPT-6 Pro・最上位の推論レベル「Pro」 | 週ごとの枠のみ(5時間枠なし)。段階が上がるほど週の枠が大きい | 利用枠を頻繁に使い切るヘビーユーザー。月払いのみ |

**法人向け(2026年12月時点)**

| プラン | 料金 | 利用量の考え方 | 主な管理・ガバナンス機能 |
|---|---|---|---|
| Business(旧Team) | **Standard席**: 1ユーザーあたり年払い$20/月払い$25。**Premium席**: 年払い$100/月払い$125 | Standardは5時間枠+週枠、Premiumは週枠のみでStandardより多い。超過分はワークスペースのクレジット購入(フレキシブルプライシング)で補える | 1〜200席。SAML SSO、ワークスペースのデータを学習に使わない、分析ダッシュボード、一括請求。SCIM・RBAC・データレジデンシーは非対応 |
| Enterprise | 個別見積もり(営業窓口経由。トークン課金型の契約も選べる) | ワークスペース・グループ・ユーザー単位で管理者が上限を設定 | SAML SSO、SCIM、RBAC(役割ベースのアクセス制御)、データレジデンシー(日本を含む10地域)、保持期間のカスタム設定、EKM(顧客管理の暗号鍵)、監査用のCompliance API、請求書払い |
| Edu | 非公開(大学向け、要問い合わせ) | Enterpriseと同じく管理者が利用上限を設定 | 強化されたセキュリティ・プライバシー管理と管理者機能 |

なお米国の認定K-12教員向けには、2027年6月まで無料の「ChatGPT for Teachers」もある。

### 「Team」→「Business」と、GPTsの退役

- 「Team」プランは2025年8月29日に「Business」へ名称変更された(プランの中身は同じ)。古い資料の「Team」は現在のBusinessと読み替える。
- **カスタムGPT(GPTs)は2026年12月11日に提供終了した**。FedRAMP環境と、延期を承認されたEnterpriseワークスペースだけは2027年2月28日まで使える。個人アカウント(Free/Go/Plus/Pro)では新しいGPTの作成・公開もできない。以前は「GPTsを作れるのは有料プラン」がプラン選びの論点だったが、今は**プラグイン(Plugins)とプロジェクト(Projects)**が移行先になっている(詳細は[GPTsの作り方](../part06-custom-ai/gpts-creation-basics.md))。

### 2026年12月に入った大きな変更: チャットとWorkの統合

2026年12月14日から、Plus・Pro・Businessで「チャット」と「Work(成果物づくりのエージェント)」の2つのタブが1つにまとまる改定が順次提供されている(Enterpriseはベータ)。統合後は、チャット・Work・Codexが**1つの利用枠を共有**し、上限に達してもInstantのテキストチャットは続けられる。モデルの選び方は「Default」スライダーに一本化され、Instantから始めて、必要に応じてGPT-6.2 SolやGPT-6.3 Astraまで上げていく形になった(段階・モデル名の詳細は[ChatGPTのモデル一覧と使い分け](chatgpt-model-lineup.md))。

## 使いどころ・使い分け

| 利用者像 | 向いているプラン |
|---|---|
| まず試したい、日常のメール・要約が中心 | Free |
| 画像生成やファイル添付をFreeより多く使いたいが、高度な推論は不要 | Go |
| 業務で毎日使う。分析・長文精読・Codex・Deep Researchも使う | Plus |
| Plusの5時間枠・週枠に頻繁に当たる、最上位のProモデルで検証したい | Pro($100から。足りなければ$200・$500へ) |
| 会社の情報を扱う数名〜200名規模のチームで、SSOと「学習に使わない」既定が必要 | Business(Standard席) |
| Businessの中に、上限に頻繁に当たるヘビーユーザーが一部いる | その人だけPremium席に切り替える |
| SCIMによるアカウント自動管理、RBAC、日本国内へのデータ保存、監査ログが必要 | Enterprise |
| 大学・教育機関 | Edu |

判断の軸は次の3つで足りる。

1. **会社の情報を入れるか**: 入れるならBusiness以上。個人向けプランは既定で入力内容が学習に使われ得る(設定でオフにできる)
2. **どれだけ重く使うか**: 推論の深い回答・Work・Codex・Deep Researchをどれだけ回すかで、Plus→Pro、Standard席→Premium席を決める
3. **管理要件**: SSOだけならBusiness、SCIM・データレジデンシー・監査ログまで要るならEnterprise

## 実務での使い方

### プランごとの機能差(2026年12月時点)

| 機能 | Free | Go | Plus | Pro | Business | Enterprise/Edu |
|---|---|---|---|---|---|---|
| テキストチャット | 無制限 | 無制限 | Instantは枠を消費しない | Instantは枠を消費しない | Instantは枠を消費しない | ワークスペース設定次第 |
| 推論の深い回答 | 「Think」で1通ずつ | 「Think」で1通ずつ | Highまで | 最上位「Pro」まで | StandardはGPT-6.3 AstraのLight/Mediumまで、PremiumはExtra Highも | 管理者設定次第 |
| Deep Research | 制限あり | Freeと同等以上 | 拡張 | 最大 | あり | 役割ごとの権限次第 |
| Codex | デスクトップで制限付き | Freeと同等以上 | デスクトップ・Web・モバイル | Plusと同じ(利用枠が大きい) | あり | あり |
| dots(常時稼働型エージェント) | ― | ― | あり(対応地域) | あり(より多く) | あり | 一部機能は対象外 |
| Skydive(Mac上でのコンピュータ操作) | ― | ― | ― | あり | Premium席のみ | ― |
| カスタム指示の文字数 | 1,500字 | 1,500字 | 5,000字 | 5,000字 | 5,000字 | 5,000字 |
| チャットの文脈長(Instant/推論) | 約27K/変動 | 約54K/256K | 約54K/256K | 約128K/400K | ― | ― |
| 広告 | 表示あり得る | 表示あり得る | なし | なし | なし | なし |

※「―」は公式ページで明記がないもの。Deep Researchの具体的な回数は公表されておらず、製品内のカウンターや「設定→Usage」の残量表示で確認する。文脈長の「K」は千トークン(トークンはAIが文章を数える単位)。公式料金ページ・ヘルプセンターの記載に基づく。

### 利用枠の仕組み(2026年12月時点)

- **Plus・Business Standard**: 「5時間ごと」と「週ごと」の両方の枠が残っていないと使えない。5時間枠を先に使い切った場合は、5時間のリセット後に週の残りを使える
- **Pro・Business Premium**: 週ごとの枠だけ。5時間の制限はない
- **Free・Go**: 日常のテキストチャットは無制限。画像・アップロード・データ分析はそれぞれ別の上限があり、上限に達したらその機能のリセットを待つ
- 残量は「設定→Usage」で確認できる。表示は%で、「あと何回」という回数には直結しない(モデル・推論の深さ・速度・入力の大きさで消費量が変わる)
- 上限に達したとき、Pro・Business・Enterpriseなどではクレジットを使って対象のリクエストを続けられる(クレジットを使えないモデル・機能もある)

### Pro 3段階の違い

| 段階 | 月額 | 週の利用枠 | Ultrafast(高速応答) | APIクレジット |
|---|---|---|---|---|
| Pro 100 | $100 | 3段階で最小 | なし | 月$100分 |
| Pro 200 | $200 | Pro 100より多い | WorkのGPT-6.2 Solのみ | 月$200分 |
| Pro 500 | $500 | 最大 | WorkのGPT-6.2 Solに加え最大3モデル | 月$500分 |

APIクレジットは開発者向けAPIの利用料に充てられる特典で、利用開始の手続き・条件があり、使い残しは請求期間の終わりに失効する。Proは月払いのみで、年払いや複数月の前払いはできない。クレジットを買ってもPro 100でUltrafastが使えるようにはならない。

### Business: 2種類の座席とAPIクレジット

- **座席の混在**: 1つのワークスペースでStandard席とPremium席を混ぜられ、管理者がユーザーごとに切り替えられる。1席から始められ、上限は1契約あたり200席
- **APIクレジット**: Standard席1つあたり月$20、Premium席1つあたり月$100のAPIクレジットがワークスペースにプールされる(上限は月$500。年払いは1年分を先に付与、未使用分は失効)。Enterpriseにはこの月次APIクレジットはない
- **セルフサーブでできないこと**: 請求書払い・発注書・支払サイトの調整、ゼロデータ保持(ZDR)、BAA(米国医療情報の取扱契約)はBusinessでは使えず、契約型のプラン(Enterprise等)が必要
- **非営利団体**: 最大75%の割引がある

### 自分のプランを確認・変更する手順

1. 画面左下のアカウント名(アイコン)→「設定」を開く
2. 「Usage」で残りの利用枠とリセット時刻を確認する(Proは週の残量)
3. Web版で購入した個人プランの管理・解約は「設定→Billing」から。iPhone/Androidアプリで購入した場合は、各ストアのアカウントで管理する(アプリを削除しても解約にはならない)

### コピペで使える社内向けプラン選定メモ

```
## ChatGPTのプラン選定メモ(2026年12月時点の公式料金ページに基づく)
- 対象業務: (例: 提案書の下書き、議事録の要約、売上データの集計)
- 社外秘・個人情報を入力するか: はい / いいえ
  → 「はい」の場合は Business 以上(学習に使わない既定・SSO)
- 1日の利用イメージ: 軽い文章作成中心 / 分析・資料作成を毎日 / コード・長時間のエージェント作業
  → 軽い: Free/Go、毎日: Plus または Business Standard、重い: Pro または Business Premium
- 管理要件: SSO のみ / SCIM・監査ログ・日本でのデータ保存が必要
  → SSO のみ: Business、それ以上: Enterprise(要見積もり)
- 試用期間: 2週間、各メンバーが「設定→Usage」で上限到達の頻度を記録
- 見直し時期: 3か月後(料金・モデルの改定が頻繁なため)
```

## 注意点・よくある誤解

- **「無料版は制限だらけ」ではない**: Free・Goは日常のテキストチャットが無制限。ただし画像・ファイル・音声などの機能には上限があり、推論の深いモデルを選ぶことはできない(「Think」で1通ずつ深く考えさせるのみ)
- **「Plusなら使い放題」ではない**: Plusには5時間枠と週枠があり、推論の深い回答・Work・Codex・Deep Researchは同じ枠を消費する。Instantのテキスト返信だけは枠を消費しない
- **個人向けプランと法人向けプランはガバナンスが別物**: Plus・ProにはSSOや管理コンソールがなく、既定では入力内容が学習に使われ得る(設定でオフにできる。手順は[ChatGPTの初期設定とデータ利用のオプトアウト](chatgpt-initial-setup-and-opt-out.md))。会社の情報を扱うならBusiness以上を検討する
- **Businessは「座席料金だけで青天井」ではない**: 含まれる利用枠を超えた分はクレジット購入で補う仕組み。Premium席に切り替えるか、クレジットで補うかを、上限到達の頻度で判断する
- **全員をPremium席にする必要はない**: まずStandard席で運用し、上限に頻繁に当たる人だけPremium席に切り替えるのがコスト効率がよい
- **GPTsを前提にしたプラン選びは古い**: カスタムGPTは2026年12月11日に退役済み(一部Enterpriseは2027年2月28日まで)。同じ使い方はプラグインやプロジェクトで置き換える
- **広告はFree・Goが対象**: OpenAIは2026年8月11日に日本でのChatGPT広告の開始を告知している。Plus以上・法人プランには広告は表示されない
- **Enterpriseの価格は非公開**: ネット上の「1席あたり◯ドル」は第三者の推計で、契約条件(トークン課金型か座席型か等)で大きく変わる。必ず営業窓口で見積もりを取る
- **日本円の価格は公式料金ページに出ていない**: 公式料金ページは米ドル表示で、一部の国では現地通貨で請求される。円建ての金額はアプリ内の購入画面や請求書で確認する
- **料金・モデル・上限は頻繁に変わる**: 2026年だけでもPro $100の新設(4月)、Business Premium席(8月)、Free・GoのGPT-6世代化(10月)、チャットとWorkの統合(12月)が続いた。契約前に[公式料金ページ](https://chatgpt.com/pricing)を確認する

## 最初の一歩

ChatGPTの「設定→Usage」を開き、今週どれだけ利用枠を使っているかを確認する。上限に一度も近づいていなければ今のプランで十分、毎週使い切っているなら上位プラン(またはBusinessのPremium席)を検討する。

## 関連トピック

- [ChatGPTのモデル一覧と使い分け](chatgpt-model-lineup.md)
- [主要AIチャットツールのプラン・料金・モデル横断比較](ai-chat-tools-plan-model-comparison.md)
- [ChatGPTのエージェント機能(ChatGPT Work・dots)とスケジュールタスク](chatgpt-agent-mode-feature.md)
- [ChatGPTの初期設定とデータ利用のオプトアウト](chatgpt-initial-setup-and-opt-out.md)
- [ChatGPTのデータ分析機能](../part07-data-analysis/chatgpt-advanced-data-analysis.md)
- [GPTsの作り方](../part06-custom-ai/gpts-creation-basics.md)
- [生成AI利用における情報漏洩対策](../part04-risk-security/information-leakage-prevention.md)

## 更新履歴

### 2026-12-20: 2026年12月時点の公式料金ページ・ヘルプセンターに合わせて全面改訂
- **内容**: Free/GoのモデルをGPT-6 Lunaに、Plus・Pro・Businessのモデルと利用枠(5時間枠+週枠/週枠のみ)を現行に更新。Pro 3段階($100/$200/$500)とUltrafast・APIクレジット、Businessの1〜200席・席あたりAPIクレジット・セルフサーブ非対応事項、Enterpriseのデータレジデンシー10地域(日本含む)・EKM・Compliance API・トークン課金、Edu、チャットとWorkの統合(12月14日〜)、GPTsの退役(12月11日)、カスタム指示5,000字のPlusへの拡大、文脈長を追加。日本円価格・Enterpriseの第三者推計額・Deep Researchの回数・GPT-5.6世代の記述など、公式で確認できない/古くなった記述を削除
- **出典**: [ChatGPT Plans | OpenAI](https://chatgpt.com/pricing)、[ChatGPT Business & Enterprise pricing | OpenAI](https://openai.com/business/chatgpt-pricing/)、[About ChatGPT Pro tiers | OpenAI Help Center](https://help.openai.com/en/articles/9793128)、[ChatGPT Business overview | OpenAI Help Center](https://help.openai.com/en/articles/8792828)、[What is ChatGPT Go? | OpenAI Help Center](https://help.openai.com/en/articles/11989085)、[ChatGPT Free Tier FAQ | OpenAI Help Center](https://help.openai.com/en/articles/9275245)、[Choosing a model in ChatGPT | OpenAI Help Center](https://help.openai.com/en/articles/20001354)、[Deep research FAQ | OpenAI Help Center](https://help.openai.com/en/articles/10500283)、[ChatGPT Custom Instructions | OpenAI Help Center](https://help.openai.com/en/articles/8096356)、[Custom GPT retirement and migration FAQ | OpenAI Help Center](https://help.openai.com/en/articles/20001519)、[ChatGPT — Release Notes | OpenAI Help Center](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)、[Model Release Notes | OpenAI Help Center](https://help.openai.com/en/articles/9624314)、[Manage usage limits and overages in ChatGPT Enterprise and Edu | OpenAI Help Center](https://help.openai.com/en/articles/20001001)、[Testing ads in ChatGPT | OpenAI](https://openai.com/index/testing-ads-in-chatgpt/)
- **注記**: Free FAQ・Go FAQの一部には旧名「GPT-5.6 Luna」の表記が残っているが、モデル解説ページ(Choosing a model in ChatGPT)と料金ページの記載(Free/GoはGPT-6 Luna、「Unlimited text chats with GPT-6」)を採用した

### 2026-09-04: Businessの座席がStandard/Premiumの2種類に分かれた点を反映
- **内容**: 2026年8月10日にOpenAIが発表し8月25日に一般提供が始まった「ChatGPT Business Premium seats」を追記。Businessは従来のStandard座席(年払い$20/月払い$25)に加え、5倍の利用枠と高度機能の5時間上限撤廃を特徴とするPremium座席(年払い$100/月払い$125)を選べるようになり、同一ワークスペース内での混在運用も可能になった。法人向け比較表・使いどころの表・法人プラン特有の機能・注意点の各セクションを更新。GPT-5.6(Sol/Terra/Luna)世代やFree/Go/Plus/Proの料金・仕様に変更は確認されず、既存記述を維持した
- **出典**: [OpenAI公式: Premium seats are coming to ChatGPT Business](https://openai.com/index/premium-seats-chatgpt-business/)、[TechTimes: ChatGPT Business Adds $125 Premium Seat for Power Users Hitting Five-Hour Cap](https://www.techtimes.com/articles/323905/20260811/chatgpt-business-adds-125-premium-seat-power-users-hitting-five-hour-cap.htm)、[PYMNTS: OpenAI Courts Business Users With Premium ChatGPT](https://www.pymnts.com/news/artificial-intelligence/2026/openai-courts-business-users-with-premium-chatgpt/)、[note(高梨洋平): ChatGPT Businessに「プレミアムシート」が登場](https://note.com/takanashi_ai/n/n8a5ff61aa407)、[AIの学校 AI Crew: ChatGPT Businessプレミアムシートとは](https://www.ai-crew-school.jp/blog/chatgpt-business-premium-seats/)
- **注記**: OpenAI公式ヘルプページ(help.openai.com)・料金ページ(chatgpt.com/pricing)には直接アクセスできず、公式ブログ記事と複数の第三者媒体(英語・日本語)のクロスチェックに基づく。正確な最新値は[公式料金ページ](https://chatgpt.com/pricing)で要確認

### 2026-08-16: Free・Goの無制限化、ChatGPT Workの全プラン展開、Enterprise価格帯の精緻化を反映
- **内容**: 2026年8月6日の改定でFree・GoがGPT-5.6 Lunaに切り替わりテキストチャットが無制限になった点(画像・ファイル等の上限は継続)、ChatGPT Workが当初のPro/Business/Enterprise/Edu先行公開からFree・Goを含む全プランへ展開された点(Free・Goは軽量モデルTerraのみ)、Businessが2026年8月6日以降クレジットプールからの従量課金(フレキシブルプライシング)に移行した点、Enterprise料金を「$40〜60程度」から「$45〜75(平均$60前後)・最少150ユーザー・年間契約下限約$108,000」に精緻化、Deep Researchの回数をPlus(フル10回+軽量15回)・Pro(月250回程度)の具体値に更新、カスタム指示の文字数上限拡張(Pro/Business/Enterprise/Edu、1,500→5,000字)を追記
- **出典**: [TechCrunch: ChatGPT brings unlimited text chats to free users](https://techcrunch.com/2026/08/06/openai-brings-unlimited-chatgpt-text-chats-to-free-users/)、[MacRumors: Free ChatGPT Users Get Unlimited Text Chats and GPT-5.6 Luna](https://www.macrumors.com/2026/08/06/chatgpt-free-unlimited-text-chats/)、[窓の杜: 無料版「ChatGPT」にも「GPT-5.6 Luna」が開放、テキストチャットは無制限へ](https://forest.watch.impress.co.jp/docs/news/2131367.html)、[Impress Watch: ChatGPT、日本で広告表示開始](https://www.watch.impress.co.jp/docs/news/2118443.html)、[Coworker AI: ChatGPT Enterprise Pricing in 2026](https://coworker.ai/blog/chatgpt-enterprise-pricing)、[cryptobriefing: OpenAI raises ChatGPT custom instructions limit to 5,000 characters](https://cryptobriefing.com/openai-chatgpt-custom-instructions-5000-characters/)
- **注記**: Deep ResearchやEnterprise料金の数値は公式ヘルプページへの直接アクセスができず、複数の第三者情報のクロスチェックに基づく目安。正確な最新値は[公式料金ページ](https://chatgpt.com/pricing)で要確認

### 2026-07-19: モデル世代交代(GPT-5.6)とChatGPT Work、日本での広告展開を反映
- **内容**: 2026年7月9日のGPT-5.6(Sol/Terra/Luna)投入に伴うプラン別モデル対応表の更新(Free/GoはGPT-5.5系に据え置き、Plus以上がGPT-5.6 Solに対応)、新エージェント「ChatGPT Work」の追加、広告表示が日本でも試験導入されたことを反映
- **出典**: [OpenAI公式: GPT-5.6](https://openai.com/index/gpt-5-6/)、[OpenAI公式: Previewing GPT-5.6 Sol](https://openai.com/index/previewing-gpt-5-6-sol/)、[OpenAI公式: ChatGPT Work](https://openai.com/chatgpt-work/)、[The Japan Times: OpenAI to introduce ads to ChatGPT in Japan](https://www.japantimes.co.jp/business/2026/06/19/companies/openai-chatgpt-advertisements/)
- **注記**: Deep Researchの月間回数や日本円建ての料金は媒体により表記の揺れがあり、複数の第三者情報のクロスチェックに基づく目安。正確な最新値は[公式料金ページ](https://chatgpt.com/pricing)で要確認

### 2026-07-04: 初版執筆
- **内容**: ChatGPTの個人向け(Free/Go/Plus/Pro)・法人向け(Business/Enterprise)プランの料金・機能差、利用者像ごとの選び方を整理
- **出典**: [OpenAI公式ブログ: Introducing ChatGPT Go](https://openai.com/index/introducing-chatgpt-go/)、[OpenAI公式ブログ: Introducing GPT-5.5](https://openai.com/index/introducing-gpt-5-5/)、[TechCrunch: ChatGPT finally offers $100/month Pro plan](https://techcrunch.com/2026/04/09/chatgpt-pro-plan-100-month-codex/)、[MacRumors: ChatGPT Now Has Ads](https://www.macrumors.com/2026/02/09/chatgpt-now-has-ads/)
- **注記**: OpenAI公式ヘルプページへの直接アクセスができなかったため、一部の利用回数上限などの数値は複数の第三者情報のクロスチェックに基づく目安。正確な最新値は[公式料金ページ](https://chatgpt.com/pricing)で要確認
