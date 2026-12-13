---
title: "GitHub Copilotの基本(コーディング支援AI)"
part: 8
chapter: 第2章 コーディング支援AI
tags: [GitHub Copilot, コーディング支援AI, AIエディタ, 開発生産性]
created: 2026-07-06
updated: 2026-12-13
---

# GitHub Copilotの基本(コーディング支援AI)

## これは何か

GitHub Copilot(ギットハブ・コパイロット)は、Microsoft傘下のGitHubが提供するAIコーディング支援ツールである。もともとは「次に書きそうなコードを予測して自動補完する」機能だけだったが、対話しながらコードを書く「Chat」、指示を出すと複数ファイルを自律的に編集する「Agent Mode」、GitHub上のIssue(課題管理チケット)を丸ごと任せられる「Copilot cloud agent(旧称 Copilot coding agent)」まで機能が広がり、今では「開発チームのAIプラットフォーム」と呼べる規模になっている。

非エンジニアの決裁者にとっての困りごとは、「エンジニアが当たり前のように使っているCopilotやCursorが何をするツールで、いくらかかり、他社製品と何が違うのか判断材料がない」ことだ。本ページはコードが書けなくても、価値・料金・選定基準がわかることを目的にする。

## 仕組み・背景

### 機能進化の経緯

1. **コード補完(2021年10月 一般提供開始)**: エディタでコードを書いていると、次の1行〜数行をグレーの薄字で提案し、Tabキーで確定する。OpenAIのCodexモデルをベースにスタートした。
2. **Copilot Chat(2023年)**: エディタ内のサイドパネルでAIと対話しながら、コードの説明・バグ修正・テスト生成などを依頼できるようになった。ChatGPTのコーディング版をエディタに埋め込んだイメージ。
3. **Agent Mode(2024〜2025年)**: 「このAPIを使うようにログイン機能を実装して」のような大きな指示を出すと、AIが複数ファイルを横断して編集し、ターミナルコマンドを実行し、エラーが出れば自分で修正するというループを自律的に回す。人間は都度の細かい指示ではなく、最終確認とレビューに専念できる。
4. **Copilot cloud agent(自律型コーディングエージェント)**: GitHub上のIssue(不具合報告や機能要望のチケット)に人間の代わりに「Copilot」をアサインすると、クラウド上のサンドボックス環境で自律的に調査・実装し、プルリクエスト(コード変更の提出物)を作成する。2026年に「Copilot coding agent」から「Copilot cloud agent」へ名称が変わり、プルリクエスト作成以外の調査・計画にも使えるようになった。
5. **マルチエージェント化(2025年後半〜)**: GitHub上でCopilot自身のエージェントだけでなく、Anthropic の Claude Code や OpenAI の Codex など**サードパーティのエージェントも同じ画面から呼び出して働かせられる**ようになった(2026年12月時点、Pro以上でパブリックプレビュー)。進捗管理用の「Copilot アプリ(デスクトップアプリ)」は2026年7月にFreeを含む全プランで利用可能になり、BYOK(Bring Your Own Key、自分のAPIキーを持ち込む)で自前のモデルを使うこともできる。
6. **クラウド体験の一本化(2026年10月〜)**: 2026年10月28日から、Copilot cloud agent・github.com上のCopilot Chat・GitHub MobileのCopilotが「1つのつながったクラウド体験」に統合され、有料プラン向けに順次展開されている。タスクはgithub.com、GitHub Mobile、Copilot CLI、Copilotアプリ、VS Code、Slack・Microsoft Teams(@GitHubとメンション)のどこからでも始められ、同じセッションを別の端末から引き継げる。管理者側ではCopilot設定の「Copilot in the cloud」ポリシーで利用可否を制御する。なお、クラウドのサンドボックス実行は2026年11月23日から課金対象になり、GitHub Actionsの金額ベースの共有枠から差し引かれる。Freeユーザーは従来どおりgithub.comとモバイルでCopilot Chatを使える。

### 使えるAIモデルと「Copilot Fusion」

Copilotは自社専用モデルに縛られず、複数社のモデルから用途に応じて選べる「モデル選択」の仕組みを持つ。2026年12月時点の公式モデル一覧には、OpenAI(GPT-6系・GPT-5.x系)、Anthropic(Claude Opus 5.5、Claude Sonnet 5.5、Claude Haiku 4.5/5.5、Claude Fable 5系など)、Google(Gemini 4系・Gemini 3.8 Flash)、Microsoft(MAI Code 2など)、xAI(Grok 4.x系)、Moonshot AI(オープンウェイトモデルのKimi K3)が並ぶ。オープンウェイトモデル(重みが公開されており自由に検証・改変できるモデル)のKimi K3は2026年8月に一般提供となり、入力100万トークンあたり3ドル・出力100万トークンあたり15ドルの低コストな選択肢として位置づけられている。Business/Enterpriseでは、新しく一般提供されたモデルは既定で有効化される一方、オープンウェイトモデルとデータ保持が必要なモデルは管理者が手動でオプトインするまで無効のままという扱いになっている。

モデルの入れ替わりは速い。2026年9月1日には Gemini 3.1 Pro、Claude Opus 4.5/4.6、Claude Sonnet 4.5/4.6、Raptor Mini が非推奨化された(Claude Sonnet 4.6は個人向け年間契約者のみ例外的に継続)。具体的なモデルの有無は、利用直前に公式のモデル一覧ページ(GitHub Docsの「Supported AI models in Copilot」)で確認するのが確実である。

**Copilot Fusion(2026年10月28日 一般提供)**: 「どのモデルを使うか」を人が選ぶ代わりに、**努力レベル(Standard / High / Max)を選ぶとCopilotがタスクごとにモデルを選び、組み合わせて処理する**仕組み。従来の「Auto(自動モデル選択)」と研究プレビュー「HydraFusion」を統合したもので、1つのモデルで直接解く/安価なモデルの下書きを品質チェックして必要なら強いモデルに引き上げる/別モデルがレビューして書き直す、といった流れを自動で使い分ける。料金は使われた各モデルの通常単価で課金され、有料プランには期間限定の割引がある(期間は公式ページで確認)。対応面はVS Code・Copilotアプリ・Copilot CLI・JetBrains IDEに加え、2026年11月にgithub.com・Visual Studio・GitHub Mobileのベータ版に広がった。管理者はFusionが使うモデルを組織のモデルポリシーで制限でき、既定モデルとしてFusionを設定することもできる。

### 料金の仕組み(2026年6月から従量課金)

Copilotは2026年6月1日から、それまでの「プレミアムリクエスト(高性能モデルを使うたびに1回分を消費する権利)」制度を廃止し、**AI Credits(AIクレジット)による従量課金**に全面移行した。1クレジット=0.01米ドルで、利用したモデルと消費したトークン数に応じてクレジットが差し引かれる。コード補完とNext Edit Suggestions(次の編集箇所の提案)は有料プランでは無制限で、クレジットを消費しない。

2026年12月時点の個人向けプランでは、付属クレジットが「ベース(月額と同額)」と「フレックス(上乗せ分)」の2段構えになっている。フレックス分は公式に「時期により変動しうる」と明記されているため、付属量を前提に予算を組む場合は定期的に公式ページを確認したい。付属分を使い切った後は、ドル建ての予算上限を設定して追加利用(1クレジット=0.01ドル)できる。組織向けプランでは管理者が利用上限と追加課金の可否を決める。

なお、2026年6〜8月にBusiness/Enterprise向けに実施されていた販促クレジット(通常より多い付与)は2026年9月1日で終了し、現在は通常付与量に戻っている。Agentモードでの大規模な自律編集やOpusなど上位モデルの多用はクレジット消費が大きいため、管理者は組織設定でユーザーごとの利用上限(スペンドリミット)を設定しておくことが望ましい。利用状況は、GitHub本体の「Billing settings(請求設定)」内の「AI usage」ページで、グループ化・フィルタ・エクスポートして確認できる(専用アプリ「Copilot Billing Preview」は2026年8月に廃止)。

## 使いどころ・使い分け

### そもそも導入すべきか

| 状況 | 判断の目安 |
|---|---|
| 定型的なコードを書く量が多い(CRUD処理、テストコード等) | 補完だけでも効果が出やすい。まずFree/Proで様子見 |
| 仕様が曖昧な大きな機能を任せたい | Agent Mode・cloud agentが有効。ただしレビュー体制が前提 |
| 社内に複数のIDE・エディタが混在 | Copilotは対応範囲が広く、統一しやすい |
| 特定モデル・特定エージェント(Claude Codeなど)への強いこだわりがある | Copilot経由でも呼び出せるが、専用ツールの方が最適化されている場合がある |
| モデル選びに時間をかけたくない | Copilot Fusionに任せ、難しいタスクだけ努力レベルを上げる |
| セキュリティ・監査要件が厳しい(金融・官公庁等) | Business/Enterpriseの管理機能やIP補償を確認してから判断 |

### 料金プラン(個人向け、2026年12月時点)

| プラン | 月額(1人あたり) | 含まれるAI Credits(ベース+フレックス) | 主な機能 |
|---|---|---|---|
| Free | 0ドル | 限定的なチャット・エージェント利用枠(数値非公表) | コード補完は月2,000件まで。モデルは自動選択(Copilot Fusion Standard)中心。Agent Mode・Copilot CLI・Copilotアプリは利用可。クラウドのエージェントは対象外(コードレビューはVS Codeの「選択範囲のレビュー」のみ) |
| Pro | 10ドル | 1,500クレジット(15ドル分=ベース10ドル+フレックス5ドル) | 補完無制限。モデル選択可。Copilot in the cloud(cloud agent)・コードレビュー。Claude Code・Codexなど外部エージェント(パブリックプレビュー) |
| Pro+ | 39ドル | 7,000クレジット(70ドル分=ベース39ドル+フレックス31ドル) | Opusなど上位モデル。監査ログ。Copilot Fusion の High・Max レベル。Proの4倍超の利用枠 |
| Max | 100ドル | 20,000クレジット(200ドル分=ベース100ドル+フレックス100ドル) | 新モデル・新機能への優先アクセス。Pro+の2.9倍超の利用枠 |

認証済みの学生向けには無料の「Copilot Student」もある。Freeは組織・企業経由でCopilotを付与されていない個人だけが使える。

### 料金プラン(組織向け、2026年12月時点)

| プラン | 月額(1席あたり) | 含まれるAI Credits | 特徴 |
|---|---|---|---|
| Business | 19ドル | 1ユーザーあたり月1,900クレジット | 組織メンバーへの一元管理とCopilotポリシー制御。IP(知的財産)補償あり |
| Enterprise | 39ドル | 1ユーザーあたり月3,900クレジット(GitHub Enterprise Cloud向け) | Businessの全機能に加え、より大きなクレジット枠と追加のエンタープライズ向け機能。上位モデルへの優先アクセス |

付属分の超過は1クレジット=0.01ドルで従量課金される(管理者が上限と追加課金の可否を設定)。GitHub Enterprise Cloudの契約企業向けには、付属クレジットを持たず利用分だけ課金する「Copilot access」という形態もある。また、クレジットカード/PayPal払いの組織は2026年10月1日以降、請求サイクルの開始時に割り当て席数分を前払いする方式に変わった。Copilotは2026年12月時点でGitHub Enterprise Server(自社運用版)では利用できない。価格・クレジット付与量は変更が入りやすいため、契約前に必ず公式ページ(github.com/features/copilot/plans)で最新値を確認すること。

### 対応IDE・利用場所

エディタではVisual Studio Code、Visual Studio、JetBrains系IDE(IntelliJ IDEA等)など主要な開発環境に対応しており、エディタの外でもCopilot CLI(ターミナル)、Copilotアプリ、github.com、GitHub Mobile、Slack・Microsoft Teamsから使える。社内のエディタが統一されていなくても導入しやすいのが強みである。IDEごとに使える機能には差があるため、細部は公式の「Copilot feature matrix」で確認する。

### 競合ツールとの違い

| ツール | 提供元 | 位置づけ | 特徴 |
|---|---|---|---|
| GitHub Copilot | GitHub(Microsoft) | 既存IDEへの後付け拡張機能+クラウドのエージェント | GitHub本体(Issue・PR)との統合が深い。複数モデル・複数エージェントを横断管理でき、Copilot Fusionでモデル選びも自動化できる。企業導入実績・ガバナンス機能が豊富 |
| Cursor | Anysphere(SpaceX傘下) | AI専用に作られた独立エディタ(VS Codeから派生) | エディタ全体がAI前提で設計されており、複数ファイル編集の完成度が高い。個人開発者の評価が高い。2026年8月14日にSpaceXによる買収(約600億ドル規模)が完了し、SpaceXの完全子会社になった。今後の製品・ブランド方針は公式発表を確認したい |
| Devin Desktop(旧Windsurf) | Cognition | AI専用の独立エディタ | 2026年6月にCognitionの「Devin」ブランドへ統合。外部エージェント(Codex、Claude Agent等)を同一エディタ内で動かせる共通規格「ACP(Agent Client Protocol)」を採用 |
| Cline | オープンソースコミュニティ | VS Code拡張機能(OSS) | 無料・オープンソースで、好きなAIモデルを自分で接続できる(BYOM = Bring Your Own Model)。コスト重視・カスタマイズ重視の開発者に支持される |

いずれも「自律的にコードを編集するAgent」を持つ点は共通しており、差は「既存IDEへの後付けか専用エディタか」「自社モデルか複数モデル選択か」「GitHub本体との統合の深さ」にある。社内で複数ツールを併用しているケースも多い。なお、AI専用エディタ勢は2026年に買収・ブランド統合が相次いでおり(Cursor→SpaceX、Windsurf→Cognition/Devin)、業界再編の途上にあることも選定時の判断材料になる。

## 実務での使い方

### エンジニアがCopilotを使う典型的な場面

- 定型的なコード(APIのエンドポイント、テストコード、設定ファイル)を書く時間を削減する
- 使ったことのないライブラリの使い方をChatで聞きながら実装する
- バグ報告のIssueをそのままCopilot cloud agentにアサインし、調査・修正・PR作成まで任せて、人間はレビューだけ行う。外出先ではGitHub MobileやSlack・Teamsからタスクを投げ、続きをPCで確認する
- プルリクエストの自動コードレビュー。2026年9月28日から、設定が「Default」のリポジトリ・組織ではレビューの努力レベルの既定値が「Lite」から「Balanced」に変わった(従来どおりLiteを使いたい場合はリポジトリ・組織設定で明示的に選ぶ)

### 導入判断のポイント(非エンジニアの管理職向け)

- **生産性向上のエビデンス**: GitHub自身の調査ではタスク完了速度が最大55%向上したとの報告がある一方、独立した第三者調査(2025年時点)では、AIが関与したコードでコードクローン(重複コード)が増加した、AIが関与したPRでレビュー指摘が多くなったといった報告もある。効果はコードベースの複雑さやレビュー体制の有無に大きく左右されるため、「導入すれば必ず生産性が上がる」と単純化せず、自社での試験導入(パイロット)で効果を測ることが望ましい
- **セキュリティ・ライセンス面の懸念**: AIが生成したコードは、人間が書いたコードと同等かそれ以上の頻度で脆弱性を含みうるとの研究がある。生成コードをレビューせずにそのままマージする運用はリスクが高い。Business/EnterpriseではIP(知的財産)補償が提供されるが、**組織設定で「Suggestions matching public code(公開コードと一致する提案)」を「Block」にしていることが条件**である(組織の設定→Copilot→Features→Privacy)
- **データの扱い(個人プランは要注意)**: 2026年4月24日から、Free/Pro/Pro+の個人ユーザーの利用データ(入力・出力・コード片・関連文脈)は、オプトアウトしない限りGitHubのAIモデル学習に使われる。Business/Enterpriseはこの変更の対象外で、データ保護契約(DPA)に従う。業務コードを扱うのに個人プランを使わせるなら、github.com/settings/copilot の「Privacy」欄で学習利用をオフにするよう周知する
- **コード品質への影響**: 「早く書けるが、後から読みにくい・保守しにくいコードが増える」というのが実務上よく指摘される懸念点である。コードレビューのルールやAI生成コードの検証プロセスを、導入と同時に整備することが重要
- **組織の管理機能**: 利用状況の可視化、利用モデルの制限、監査ログ、IP補償、クラウドで動くCopilotの可否(「Copilot in the cloud」ポリシー)など、組織として統制を効かせたい場合はBusiness以上を検討する

## 注意点・よくある誤解

- **「Copilot=コード補完ツール」という理解は古い**: 現在はAgent Modeやcloud agentにより、仕様の一部を丸ごと任せられる「自律型の開発パートナー」に近づいている。導入検討時は補完機能だけでなくAgent機能の価値も評価対象に入れるべき
- **料金プランの前提が2026年6月に大きく変わった**: 「プレミアムリクエスト◯回まで」という従来の説明は既に古く、現在は「AI Credits(トークン消費に応じた従量課金)」が基準になっている。さらに個人向けの付属クレジットのうちフレックス分は変動しうる。古い記事やスライドの料金説明を鵜呑みにしない
- **「付属クレジット分だけ」と油断しない**: Agentモードや上位モデル(Opusなど)の多用、Copilot Fusionの High・Max レベルは複数モデルを呼ぶぶんクレジット消費が大きくなりやすい。管理者は利用上限(スペンドリミット)を設定しておく。クラウドのサンドボックス実行(2026年11月23日〜)はGitHub Actionsの枠から差し引かれる点も見落としやすい
- **無料プランでも侮れないが、業務利用ならProから検討**: Freeは月2,000件の補完と限られたチャット・エージェント枠で、クラウドのエージェントも使えない。個人の業務利用ならProが最低ライン
- **個人プランの学習利用は既定でオン**: Free/Pro/Pro+では、オプトアウトしない限り利用データがモデル学習に使われる(2026年4月24日〜)。会社の機密コードを扱うなら組織プラン(Business/Enterprise)を使うか、少なくとも学習利用をオフにする
- **生成コードのレビューを省略しない**: Agent機能が「自律的に動く」ことと「レビュー不要」であることはイコールではない。特にセキュリティに関わる部分(認証・権限・外部通信)は人間のレビューを必須にする
- **Cursor等の専用エディタとは共存できる**: 「会社としてCopilotを契約している=他のツールを使ってはいけない」ではない。エンジニアが個人の裁量でCursorやClineを併用しているケースは多い。管理職としては「なぜそのツールを使っているか」を一度エンジニアに聞いてみると実態がつかみやすい
- **モデルは短期間で非推奨化・入れ替わる**: 2026年9月1日にも主要モデルが一括で非推奨化された。社内手順書に「このモデルを使う」と固定的に書くと、モデル終了のたびに陳腐化する。Copilot Fusion(自動選択)に任せるか、モデル一覧ページを定期的に確認する運用にしておくとよい

## 最初の一歩

まずはGitHubアカウントで無料プランを有効化し(クレジットカード不要)、社内エンジニアに「Agent Modeを実際の小さなタスクで試し、モデルを『Copilot Fusion』にした場合の体感を1分で共有してもらう」ことから始めるとよい。個人アカウントで試す場合は、先に github.com/settings/copilot の「Privacy」で学習利用をオフにしておく。

## 関連トピック

- [MCP(Model Context Protocol)の基本](../part09-api-development/mcp-basics.md)
- [ローカルLLMの基本(自社PC・サーバーで動かす生成AI)](local-llm-basics.md)

## 更新履歴

### 2026-12-13: Copilot Fusion・クラウド体験統合・料金表・データ利用を最新化
- **内容**: 2026年12月時点の料金表に更新(個人向けのベース+フレックス構成とクレジット数、Copilot Student・Copilot access、Business/Enterpriseの前払い化、GHES非対応)。Copilot Fusion(努力レベル制のモデル自動選択・組み合わせ、10月GA・11月の対応拡大)、coding agentのcloud agentへの改称と10月28日のクラウド体験統合(Copilot in the cloudポリシー、Slack/Teams起点、11月23日からのサンドボックス課金)、9月1日のモデル非推奨化の確定内容、最新モデル一覧、コードレビュー既定値のBalanced化、個人プランの学習利用(4月24日〜・オプトアウト方法)とIP補償の条件を追記。Freeの「月50リクエスト」、販促クレジットの予告表現、Kimi K3展開時の障害、Cursorのブランド統合観測を削除・修正し、Cursor買収完了(8月14日)を反映
- **出典**: [GitHub Copilot Plans & pricing](https://github.com/features/copilot/plans), [Plans for GitHub Copilot - GitHub Docs](https://docs.github.com/en/copilot/get-started/plans), [Supported AI models in Copilot - GitHub Docs](https://docs.github.com/en/copilot/reference/ai-models/supported-models), [Route and orchestrate models with GitHub Copilot Fusion - GitHub Changelog](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion), [GitHub Copilot Fusion updates: more availability, benchmarks, and models - GitHub Changelog](https://github.blog/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models), [Work from anywhere with a new connected Copilot cloud experience - GitHub Changelog](https://github.blog/changelog/2026-10-28-work-from-anywhere-with-a-new-connected-copilot-cloud-experience/), [Upcoming changes to GitHub Copilot policies and billing - GitHub Changelog](https://github.blog/changelog/2026-08-28-upcoming-changes-to-github-copilot-policies-and-billing/), [Upcoming August 2026 model deprecations in GitHub Copilot - GitHub Changelog](https://github.blog/changelog/2026-07-31-upcoming-august-2026-model-deprecations-in-github-copilot/), [Updates to our Privacy Statement and Terms of Service: How we use your data - GitHub Changelog](https://github.blog/changelog/2026-03-25-updates-to-our-privacy-statement-and-terms-of-service-how-we-use-your-data/), [GitHub Copilot in IDEs - GitHub Docs](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-in-ides), [Explore contractual protections in GitHub Copilot - Microsoft Learn](https://learn.microsoft.com/en-us/training/modules/github-copilot-management-and-customizations/3-github-copilot-contractual-protections-disabling-matching-public-code), [SpaceX completes acquisition of Cursor - Techzine](https://www.techzine.eu/news/devops/143619/spacex-completes-acquisition-of-cursor/)

### 2026-08-09: モデル・料金管理・競合動向を最新化
- **内容**: オープンウェイトモデル「Kimi K3」の一般提供開始(価格・GitHub Actions障害による一時停止と復旧)、2026年9月1日予告の複数モデル一斉非推奨化(個人年間契約者向けClaude Sonnet系の例外措置)、Business/Enterprise向け「新GAモデルは既定で有効化」ポリシーの導入(オープンウェイトモデルは対象外で引き続きオプトイン)、Business/Enterprise販促クレジット(3,000/7,000クレジット)の2026年9月1日での期限確定、請求管理の窓口が専用アプリ「Copilot Billing Preview」廃止後は本体のBilling settings内「AI usage」ページに一本化されたこと、SpaceXによるCursor買収が2026年8月中の成立見込みまで進み今後のブランド統合(Grokブランドへの統合報道)が具体化してきたことを反映して本文を更新
- **出典**: [Kimi K3 is now available in GitHub Copilot - GitHub Changelog](https://github.blog/changelog/2026-08-06-kimi-k3-is-now-available-in-github-copilot/), [Upcoming August 2026 model deprecations in GitHub Copilot - GitHub Changelog](https://github.blog/changelog/2026-07-31-upcoming-august-2026-model-deprecations-in-github-copilot/), [Default model enablement for Copilot Business and Enterprise - GitHub Changelog](https://github.blog/changelog/2026-07-29-default-model-enablement-for-copilot-business-and-enterprise/), [Retiring the Copilot Billing Preview app - GitHub Changelog](https://github.blog/changelog/2026-08-04-retiring-the-copilot-billing-preview-app/), [Updates to GitHub Copilot billing and plans - GitHub Changelog](https://github.blog/changelog/2026-06-01-updates-to-github-copilot-billing-and-plans/), [GitHub Actions Outage Breaks Workflows, Pages and Copilot - Windows Forum](https://windowsforum.com/windows-news.4/github-actions-outage-breaks-workflows-pages-and-copilot.441916/), [SpaceX Reportedly Nears $60B Cursor Acquisition — AI Startup Outlines Rebranding Plans - Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/spacex-reportedly-nears-60b-cursor-220153276.html)

### 2026-07-20: モデル・料金・競合動向を最新化
- **内容**: オープンウェイトモデル「Kimi K2.7 Code」のモデル選択肢への追加、Copilotデスクトップアプリの全プラン無料化とBYOK対応、Business/Enterprise向け販促クレジット(2026年6〜8月)と超過課金リスクの注意点、CursorのSpaceXによる買収発表・WindsurfのDevin Desktopへのブランド統合という競合動向を反映して本文を更新
- **出典**: [Kimi K2.7 Code is generally available in GitHub Copilot - GitHub Changelog](https://github.blog/changelog/2026-07-01-kimi-k2-7-is-now-available-in-github-copilot/), [Kimi K2.7 now available for Copilot Business and Enterprise - GitHub Changelog](https://github.blog/changelog/2026-07-07-kimi-k2-7-now-available-for-copilot-business-and-enterprise/), [GitHub Copilot app available to all - GitHub Changelog](https://github.blog/changelog/2026-07-07-github-copilot-app-available-to-all/), [SpaceX to acquire the AI coding startup Cursor for $60 billion - CNBC](https://www.cnbc.com/2026/06/16/spacex-spcx-cursor-acquisition-ipo.html), [Windsurf is now Devin Desktop - Devin(Cognition公式ブログ)](https://devin.ai/blog/windsurf-is-now-devin-desktop), [GitHub Copilot is moving to usage-based billing - The GitHub Blog](https://github.blog/news-insights/company-news/github-copilot-is-moving-to-usage-based-billing/)

### 2026-07-06: 初版執筆
- **内容**: GitHub Copilotの機能進化(コード補完→Chat→Agent Mode→自律型coding agent)、2026年6月の従量課金(AI Credits)移行後の最新料金プラン、Cursor/Windsurf/Clineとの比較、非エンジニア向けの導入判断ポイントをまとめた初版を執筆
- **出典**: [GitHub Copilot Plans & pricing](https://github.com/features/copilot/plans), [GitHub Copilot is moving to usage-based billing - The GitHub Blog](https://github.blog/news-insights/company-news/github-copilot-is-moving-to-usage-based-billing/), [Does GitHub Copilot improve code quality? - The GitHub Blog](https://github.blog/news-insights/research/does-github-copilot-improve-code-quality-heres-what-the-data-says/), [AI Coding Agents 2026 comparison - Lushbinary](https://lushbinary.com/blog/ai-coding-agents-comparison-cursor-windsurf-claude-copilot-kiro-2026/)
