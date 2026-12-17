---
title: "Perplexityの基本"
part: 8
chapter: 第1章 検索・リサーチ特化
tags: [Perplexity, 検索特化型AI, 引用, ファクトチェック, 情報収集]
created: 2026-07-06
updated: 2026-12-17
---

# Perplexityの基本

## これは何か

昔ながらのGoogle検索は「10本の青いリンク」を並べるだけで、答えを組み立てるのは自分自身の作業になる。一方ChatGPTやGeminiのような汎用チャットAIは、質問すればすぐ答えをくれるが、根拠となる出典が明示されないことが多く、事実と異なる内容を自信満々に答える「幻覚(ハルシネーション、AIが事実でないことをもっともらしく生成してしまう現象)」のリスクが常に付きまとう。

Perplexityは、この2つの弱点を橋渡しする**「アンサーエンジン(answer engine)」**、すなわち検索特化型AI(ライブのWeb検索を行い、回答のたびに出典を明示するタイプの生成AI)である。質問を投げると、その場でWebを検索し、根拠となったページへのリンクを回答文中に番号付きで示してくれる。「検索結果を自分で読む手間」と「AIの回答を信じるしかない不安」の両方を、検証可能な形で減らすのがPerplexityの価値である。本ページは、この第1章「検索・リサーチ特化」の最初のトピックとして、Perplexityを軸にこのカテゴリの考え方を整理する。

なお2026年のPerplexityは、検索に加えて「Perplexity Computer」というタスク代行エージェントを第2の柱に育てている。本ページは**検索・調査ツールとしての使い方**を主軸にし、エージェント機能は概要と使い分けにとどめる。

## 仕組み・背景

Perplexityの回答は、基本的に次の流れで作られる。

1. 質問(プロンプト)を受け取り、検索に適したクエリに分解する
2. リアルタイムでWebを検索し、複数のページを取得・要約する
3. 取得した内容をもとに回答文を生成し、根拠となったページを文中に `[1][2]` のような番号で引用として明示する
4. 回答の下に参照元サイトの一覧を表示する

この「毎回のトークン生成の裏で必ずWeb検索を行い、出典を紐付ける」設計は、いわゆるRAG(Retrieval-Augmented Generation、検索で得た外部情報を根拠に回答を生成する手法)を検索エンジンの形で実装したものと理解すると分かりやすい。標準検索の裏側では、Perplexity自身が開発した高速モデル「Sonar」が使われている(2025年2月の発表時点では、Meta社のLlama 3.3をベースに事実の正確さと読みやすさを重視して追加学習したモデルと説明されていた)。

**検索対象の選び方は自動化された。** 以前は検索窓の「Focus(フォーカス)」で対象を「Web/学術/SNS」などに絞り込めたが、2026年12月時点ではFocusモードとソース選択はホームの検索窓から削除され、Perplexityが質問内容を自動分類して適切な情報源を選ぶ方式になっている。学術文献に絞りたい場合は、左サイドバーの「More → Academic」(または perplexity.ai/academic)を使うか、プロンプトに「学術的な情報源のみを使って」と書く。

有料プランでは「Pro Search」(質問の複雑さに応じて複数回の検索・推論を行うモード)が使え、回答に使うAIモデルをユーザーが選択できる(「Best」を選べば質問内容に応じて自動選択)。2026年12月13日時点の公式ヘルプでは、検索で選べるモデルは次のとおり。

| 提供元 | Pro・Enterprise Proで選べるモデル | Max・Enterprise Maxのみで選べるモデル |
|---|---|---|
| OpenAI | GPT-6.2 Sol | GPT-6.3 Astra |
| Anthropic | Claude Sonnet 5.5 | Claude Opus 5.5、Claude Fable 5.2 |
| Google | Gemini 4 Hydrogen、Gemini 4 Neon | — |
| その他 | Kimi K3(Moonshot AI)、GLM 5.3(Z.ai)、Grok 4.7(xAI)、Nemotron 3.5 Super VL(NVIDIA) | — |

無料プランでは「Best」と限られた回数のPro Searchは使えるが、モデルを手動で選ぶことはできない。Enterpriseでは管理者が特定モデルを無効化・役割限定できるため、表より少なくなる場合がある。モデルの入れ替わりは非常に速く、公式も「アカウントのモデル選択欄が正」としている。

調査・作業系の機能は次のように整理されている(2026年12月時点)。

- **Deep Research(Research)**: 通常のPro Searchより踏み込んで、自律的に大量の情報源を巡回・統合して長文レポートを作るモード。2026年後半からはPerplexity Computerの「スキル」の1つとしても組み込まれ、Web版のPro/Maxではブラウジング・コネクタ・ファイル作成などComputerの道具を使いながら調査し、同じセッションでレポートをスライドに変換するといった続きの作業までできる
- **Create files and apps(旧Labs)**: ダッシュボード・表計算・プレゼン資料・簡易Webアプリなどを直接生成する機能。Pro以上で月間上限付き
- **Projects(旧Spaces)**: 2026年7月30日に「Spaces」が「Projects」に改称・刷新された。ファイル共有領域、プロジェクト指示、スキル、400以上のツールと連携するコネクタ(Google Drive、Notion、GitHubなど)、セッションやファイルから文脈を学習し続けるメモリ「Brain」を持つ。既存のSpacesは自動で移行された
- **Model Council(モデル評議会)**: 1つの質問を複数のフロンティアモデルに同時に投げ、各モデルの見解が一致する点・割れる点を統合して示す機能。2026年2月にMax向けに登場し、Enterprise Maxにも含まれる。Computer内のスキルとして呼び出した場合は、月間のModel Council枠ではなくクレジットを消費する

### Comet(AIブラウザ)

Chromiumベースの無料AIブラウザ「Comet」は、2026年12月時点でMac・Windows・iOS・Androidに対応する。ブラウザ自体は無料だが、内蔵AIがページをまたいで操作を代行する「ブラウザエージェント(Comet Assistant)」は、公式のプラン比較表では無料プランでは利用不可、Pro/Maxで月間上限付き(Maxは最上位の「Max Assistant」モードと最大の利用枠)という扱いになっている。組織向けには、管理者が権限を設定できる「Comet Enterprise」もある。

### Perplexity Computer と Teammates(エージェント機能)

2026年2月に登場した「Perplexity Computer」は、検索の枠を超えて複数ステップの業務を代行するクラウド型のエージェント製品。タスクに応じて20以上の高度なモデルを自動で使い分け、スキル(再利用できる手順)と数百のコネクタを通じて外部アプリとも連携する。当初はMax限定だったが、**2026年3月12日にPro契約者にも開放**され(WebとiOSアプリの新しいタブ)、同時期にEnterprise版とSlack連携(DMやチャンネルでのメンションで分析・コード生成・定期ワークフローを実行)も提供された。利用はクレジット制で、Maxには毎月のクレジットとより高い利用上限が付く。

2026年11月には、Computerの中で**継続的な仕事を受け持つAIエージェント「Teammates」**が登場した(Max限定。発表時点ではWebとiOSで提供)。Teammatesはそれぞれ役割を持ち、バックグラウンドで24時間動き続け、判断が必要なときだけ利用者に通知する。2026年12月9日には、複数のTeammatesと同僚が1つのProjectで共同作業できる「マルチプレイヤー」機能も追加された(当初はWeb版のMax向け)。

ローカル環境との連携では、Mac・Windowsのデスクトップアプリからローカルファイルを Project に接続できる(アップロードした本人だけが見える)。また、専用のMac mini上で常時稼働する「Personal Computer」も2026年3月に発表され、Max契約者とウェイトリスト登録者に順次展開されている(重要な操作は明示的な承認が必要で、監査ログと緊急停止スイッチを備える)。こうした自律実行の基盤として、安全にコードを実行・Web操作させるためのサンドボックス環境「SPACE」も2026年7月に発表されている(裏側の技術であり、利用者が直接操作するものではない)。

### その他の機能

- **Buy with Pro**: Pro以上のプランで、PayPal・Venmoと連携して商品検索から購入までをチャット内で完結できる機能(2025年5月のPayPal提携発表時点の内容)
- **Comet Plus**: 報道機関からの無断利用批判を受け、2025年8月に発表された月額$5の追加サブスクリプション。提携メディアの記事にAIアシスタント経由でアクセスでき、収益の8割をパブリッシャーに還元する。発表時点ではPro/Max契約者には追加費用なしで含まれるとされた

## 使いどころ・使い分け

### 検索特化型AI(アンサーエンジン)というカテゴリの位置づけ

| | 従来の検索エンジン(Google等) | 汎用チャットAI(ChatGPT・Geminiアプリ等) | 検索特化型AI(Perplexity等) |
|---|---|---|---|
| 出すもの | リンクの一覧 | 文章としての回答 | 出典付きの文章としての回答 |
| 根拠の見えやすさ | リンク先を自分で読めば分かる | 出典が示されないことが多い | 回答中に引用番号でリンクが埋め込まれる |
| 得意なこと | 網羅的な一覧性、専門検索(画像・地図等) | 発想の壁打ち、文章作成、コーディングなど汎用タスク | 「調べて根拠を示す」ことに特化した一問一答 |
| ハルシネーションへの耐性 | 該当しない(AIが生成しないため) | 相対的に低い(出典なしで断定しがち) | 出典が見えるため検証しやすい(ゼロにはならない) |

### Perplexity vs ChatGPT・Geminiの「Web検索」機能

ChatGPTやGeminiアプリにも検索連携(グラウンディング)機能があり、質問に応じて自動でWeb検索し出典を示すことができる。違いは「主戦場がどこか」にある。

| | Perplexity | ChatGPT・Geminiアプリの検索機能 |
|---|---|---|
| 主な用途 | 検索・調査そのものが本業 | チャット・文章作成・コーディングなどが本業で、検索はその一部機能 |
| 引用の一貫性 | 毎回の回答にほぼ確実に出典リンクが付く | 質問内容によって出典が付く/付かないがあり、ばらつきが大きい |
| 情報源の選び方 | 質問内容から自動選択。学術文献はAcademicページで絞り込める | 自動判定が中心 |
| 発想・創作・コーディングへの強さ | 相対的に弱い(検索特化。ただしComputerでエージェント作業は可能) | 強い(汎用モデルとしての作り込みが深い) |

判断の目安は、「事実確認・出典付きの調べもの」が目的ならPerplexity、「文章作成・企画立案・コーディングなど汎用タスク」が目的ならChatGPTやGeminiアプリ、という住み分けになる。

### Perplexity内での使い分け

| 場面 | 向いている機能 |
|---|---|
| 単発の事実確認・簡単な調べもの | 標準検索(無料でも利用可) |
| 学術的な裏付けが欲しい | Academic(左サイドバー「More → Academic」) |
| やや複雑な質問で、モデルを選んで精度を上げたい | Pro Search(有料) |
| 競合比較・市場調査など、大量の情報源を横断してレポート化したい | Deep Research(Research) |
| 調べた結果を表・スライド・ダッシュボードにしたい | Create files and apps |
| 案件単位で資料・指示・過去の調べものをまとめて管理したい | Projects(旧Spaces) |
| 重要な判断の裏取りで、複数モデルの見解の一致・不一致まで確認したい | Model Council(Max/Enterprise Max) |
| ブラウザ内で複数タブを横断した調べもの・フォーム入力などを自動でやらせたい | Comet(ブラウザエージェントはPro以上) |
| 複数ステップの業務(調査→資料作成など)を丸ごと任せたい | Perplexity Computer(Pro以上、クレジット制) |
| 定例の調査・監視など継続的な仕事をエージェントに持たせたい | Teammates(Max限定) |

**Deep Researchについては、ChatGPT・Gemini・Claudeの同種機能との比較を[生成AIによる情報収集・リサーチの実務活用(Deep Research機能)](../part12-business-practice/ai-research-and-information-gathering.md)で詳しく整理しているので、そちらを参照。本ページではPerplexity単体の基本機能に絞る。**

### 向かない使い方

- 創作・ブレインストーミング(検索を経由しない自由な発想には不向き)
- コーディング・複雑なコード生成(汎用LLMや専用のコーディング支援ツールの方が向く)
- 社外秘資料「だけ」を根拠にした質問(Projectsに資料を置けば「Webと並べて」検索できるが、社内資料限定の用途ならNotebookLMなどの方がシンプルな場合も多い。組織で使うならEnterprise契約が前提)

## 実務での使い方

### 想定シーン

- 競合他社の最新の料金・機能・ニュースを、出典付きでさっと確認する
- 自分やチームが書いた原稿・提案書の数値や主張を、実際に裏付けが取れるかファクトチェックする
- 市場調査・トレンド調査のとっかかりとして、複数の記事を横断的に要約させる
- レポートや記事に載せる出典リンクの候補を、テーマを渡して収集する
- 調べた内容をそのまま比較表やスライドの叩き台に変換する(Create files and apps / Computer)

### 基本の操作手順(画面の場所)

1. ブラウザで perplexity.ai にアクセス(アカウント登録なしでも基本検索は利用可能。Pro機能を使うには登録が必要)
2. 検索窓に質問を日本語で入力して送信すると、回答文中に `[1][2]` のような引用番号付きで回答が返り、回答の下に参照元サイトの一覧が表示される(情報源は自動で選ばれる)
3. 学術文献に絞りたい場合は、左サイドバーの「More → Academic」を開いて質問する
4. 有料プランでは検索窓のモデル選択欄から使用するAIモデルを選べる(「Best」を選ぶと自動選択)
5. 連携済みアプリ(Google Drive等)の情報も使いたい場合は、検索窓の「+」から「Use a plugin」を選ぶか、プロンプト内で「@」を付けてプラグイン名を指定する
6. さらに踏み込んで調査したい場合は、Web版で検索窓の「+」メニュー(または検索窓で「/」を入力)から「Deep Research」スキルを選んで質問を送る。数分かけて多数の情報源を横断した長文レポートが生成され、同じセッションで「これをスライドにして」と続けられる
7. 複数の調べものを案件単位でまとめたい場合は、Computer内でProjectを新規作成する(既存のセッションをProjectに変換することもできる)。プロジェクト指示・既定のモードとモデル・Brain(メモリ)の設定ができ、Project内で始めたセッションではアップロード済みファイルもWebと並べて検索される
8. Max/Enterprise Maxで複数モデルの見解を突き合わせたい場合は、「+」メニューまたは「/」から「Model Council」を選んで質問を送る
9. ブラウザで自動操作までさせたい場合は、Cometブラウザ(perplexity.ai/cometから無料ダウンロード)をインストールし、内蔵アシスタントに「このページを要約して」「このタブとこのタブを比較して」のように指示する(エージェント操作はPro以上)
10. 業務の代行を任せたい場合は、Perplexity Computer(iOSアプリでは専用タブ)を開き、「このExcelの数値をもとにPowerPointの資料を作って」のようにタスクを渡す。クレジットを消費するため、最初は小さなタスクで消費量を確かめる
11. プランの変更は「Settings → Account → Subscription」から行う

### コピペで使える質問例(ファクトチェック)

```
以下は自社レポートに書いた文章です。数値や固有名詞に誤りがないか、
出典付きで確認してください。裏付けが取れない主張には「未確認」と明記してください。

「国内の会議室予約SaaS市場は2025年時点で約120億円規模とされ、
主要3社が合計シェアの6割を占めている」
```

### コピペで使える質問例(競合比較の下調べ)

```
会議室予約SaaSの国内主要5社について、以下を出典付きで整理してください。
1. 各社の料金プラン(初期費用・月額)
2. 直近1年の新機能リリース・価格改定
3. 導入企業のレビューで頻出する不満点
表形式で、各項目に参照元URLを明記してください。
公式サイト・プレスリリースなど一次情報を優先してください。
```

Focusモードが廃止された現在は、「公式サイト・一次情報を優先」「学術的な情報源のみ」のように**情報源の条件をプロンプトに書く**のが絞り込みの基本になる。

### ツール横断の対応付け

| 概念 | Perplexity | ChatGPT | Gemini |
|---|---|---|---|
| 出典付きWeb検索 | 標準検索(常時) | 「検索」トグル・質問内容による自動判定 | 「Web検索でグラウンディング」機能 |
| 本格リサーチモード | Deep Research(Research) | deep research | Deep Research |
| 学術文献への絞り込み | Academic(サイドバー) | 明確な同等機能は薄い | 明確な同等機能は薄い |
| プロジェクト単位の整理 | Projects(旧Spaces) | プロジェクト機能・GPTs | Gem・ノートブック機能 |
| 専用ブラウザ | Comet(Chromiumベース、無料) | Atlas | Chrome統合(拡張機能等) |
| 複数モデルの回答を突き合わせる機能 | Model Council(Max/Enterprise Max) | 明確な同等機能は薄い | 明確な同等機能は薄い |
| 業務を丸ごと任せるエージェント | Perplexity Computer(Pro以上)/Teammates(Max) | ChatGPT Agent | Gemini in Chrome / Workspace連携(範囲は異なる) |
| チャット内での商品購入 | Buy with Pro(PayPal/Venmo連携) | ショッピング機能(範囲は異なる) | 明確な同等機能は薄い |
| 社内資料とWeb検索の横断検索 | Projectsのファイル・コネクタ、Internal Knowledge Search(Enterprise) | コネクタ機能(範囲は異なる) | Gemini Enterpriseのデータ連携(範囲は異なる) |

### 料金プラン(2026年12月時点の目安)

| プラン | 料金 | 主な内容 |
|---|---|---|
| Free(Standard) | ¥0 | 標準検索、Pro Searchは1日3回、Researchは月1回。モデルの手動選択・画像生成・ブラウザエージェント・ファイル/アプリ作成は不可 |
| Pro | 月額$20(年払いの場合は月あたり$17) | Pro Search・Research・ファイル/アプリ作成・ブラウザエージェントがそれぞれ週間/月間上限付きで利用可能(上限は「平均的な利用」向けの水準)、主要モデルの選択、画像生成、限定的な動画生成、Perplexity Computer(クレジット制)、AI学習へのデータ利用のオプトアウト |
| Max | 月額$200(年払い$2,000、年払いは新規契約時のWebからのみ) | Proの全機能を「高度な利用」向けの上限で提供。上位モデル(GPT-6.3 Astra・Claude Opus 5.5・Claude Fable 5.2など)、Teammates、Model Council、CometのMax Assistant、Computerの毎月のクレジットとより高い利用上限 |
| Enterprise Pro | 1シートあたり月額$40(年払い$400) | Pro Search 週400回、Research 月50回、ブラウザエージェント 月80回、ファイル/アプリ作成 月50回、ファイルアップロード 週100回、Computerクレジット 月500。シート管理、組織データは学習に使われない |
| Enterprise Max | 1シートあたり月額$325(年払い$3,250) | Pro Search 週4,000回、Research 月500回、ブラウザエージェント 月800回、ファイル/アプリ作成 月500回、動画生成 月15本、Computerクレジット 月15,000(加入時ボーナスあり)、Model Council、Brain、SCIM・監査ログ・データ保持期間の設定など。Enterprise Proのシートと混在可 |
| Education Pro | 月額$10 | 学生・教職員向けの割引プラン(SheerIDによる本人確認が必要) |

- 教育機関・非営利団体・政府機関は、Enterprise Pro/Maxのシートが25%割引になる
- **日本のソフトバンク系回線の利用者**は、「Perplexity Pro for SoftBank」としてProを契約できる。2025年6月19日から終了時期未定のキャンペーンで、初めて加入する人は6か月間無料、7か月目以降は月額2,950円(ソフトバンク・ワイモバイル・LINEMOなどの対象回線契約が必要。過去に同特典や以前の「1年間無料」キャンペーンを使った人は対象外)。2026年12月時点の条件

料金・上限は変更が非常に頻繁で、2026年前半には一部Proユーザーの利用上限が予告なく引き下げられて反発を招く出来事もあった(Perplexity側は「プロモーションコードの不正利用対策で一部アカウントが対象になった」と説明している)。契約前には必ず[Perplexity公式の料金ページ](https://www.perplexity.ai/pro)、[Perplexity Enterprise料金ページ](https://www.perplexity.ai/enterprise/pricing)、[Perplexityヘルプセンター「どのプランが自分に合っているか」](https://www.perplexity.ai/help-center/en/articles/11187416-which-perplexity-subscription-plan-is-right-for-you)で最新の数値を確認すること。

## 注意点・よくある誤解

- **「出典が付いている」=「正しい」ではない**: Perplexityは根拠となったページを示すが、そのページの内容自体が間違っている場合や、AIがページの内容を誤読・要約しすぎて原文の意味を変えてしまう場合がある。重要な数値・固有名詞は、引用リンクを実際に開いて元の文脈と一致するか確認する
- **参照元の質にばらつきがある**: 引用元にはSNSやまとめサイトなど、一次情報とは言えないサイトが混じることがある。Focusモードが廃止され情報源は自動選択になったため、ビジネス文書に使う場合は「公式サイト・一次情報を優先して」とプロンプトで指定し、引用元のドメインを目視で確認する習慣を持つ(Perplexityは一部の引用元に「Government」「Academic」などのラベルを付けて表示する)
- **創作・コーディングには向かない**: 検索特化型のため、アイデア発想の自由度やコード生成の精度はChatGPT・Gemini・Claudeなど汎用LLMに劣る場面が多い。用途によってツールを切り替える
- **無料版の上限は厳しい**: 2026年12月時点で、無料版はPro Search 1日3回、Research 月1回。頻繁に高度な検索を使う業務利用ではPro以上の契約が前提になる
- **「無制限」を鵜呑みにしない**: Pro/Maxの上限は公式表でも「週間/月間上限」と書かれており、具体的な回数は個人プランでは公開されていない。2026年前半には一部の長期Proユーザーが予告なく利用上限を大きく引き下げられた経緯もある。業務で恒常的に大量利用する予定なら、契約前後で実際の上限を自分のアカウントで確認する
- **Computerはクレジットを消費する**: Perplexity Computerや、Computer内でのモデル手動選択・Model Councilはクレジット制で、月額料金とは別に「使った分だけ減る」。大きなタスクを任せる前に、小さなタスクで消費量の感覚をつかむ
- **Max・Enterprise Maxは高額**: Max($200/月)やEnterprise Max(1シート$325/月)は個人の一般的な利用には過剰な場合が多い。まずはPro($20/月)で十分か検討し、Teammates・Model Council・大量のComputer利用が業務上どれだけ必要かで判断する
- **データの学習利用はプランで異なる**: 公式のプラン比較では、無料版は「標準」の扱い、Pro/Maxは「AI学習へのデータ利用をオプトアウト可能」、Enterprise Pro/Maxは「組織のデータは学習に使われない」(OpenAI・Anthropicなどモデル提供元との契約でも学習を禁止)とされている。業務で社内情報を扱うなら、少なくとも個人プランでオプトアウトを設定し、組織的にはEnterprise契約を検討する。Enterpriseではセッションに添付したファイルは7日後に削除される
- **ソフトバンク経由の契約は個人回線向けの特典**: 「Perplexity Pro for SoftBank」は回線契約に紐づく特典で、会社として導入・管理する仕組みではない。業務利用する場合は会社のAI利用ルールと照らし合わせる
- **ブラウザ・エージェントの自律操作には実証済みのリスクがある**: 2026年3月にセキュリティ企業Zenity Labsが、Cometの「PleaseFix」「PerplexedComet」と呼ばれる脆弱性を公表した。会議招待やWebページに埋め込んだ悪意ある指示(プロンプトインジェクション)によって、ユーザーが気づかないうちにエージェントを乗っ取り、ローカルファイルを外部に送信させたり、ブラウザ拡張機能(1Passwordなど)のセッションを悪用したりできる、というものだった。Perplexity側は修正済みだが、Comet・Perplexity Computer・Teammatesのような自律操作機能全般に共通するリスクとして、決済・機密情報の入力を伴う操作は自動化させず、自分の目で最終確認する習慣を持つ

## 最初の一歩

最近自分が書いた資料やSNSで見かけた数値の主張を1つ選び、Perplexityの検索窓に貼って「公式サイト・一次情報を優先して、出典付きで裏付けを確認して」と聞いてみる。返ってきた回答の引用リンクを実際に1つ開き、記載内容と元記事が一致しているかを確認する。

## 関連トピック

- [生成AIによる情報収集・リサーチの実務活用(Deep Research機能)](../part12-business-practice/ai-research-and-information-gathering.md)
- [Google Geminiの基本](../part03-ai-chat-tools/google-gemini-basics.md)
- [NotebookLMの基本](notebooklm-basics.md)

## 更新履歴

### 2026-12-17: モデル一覧・料金と上限・Projects/Computer/Teammates・Focus廃止・データ方針・ソフトバンク特典を最新化
- **内容**: 検索で選べるモデルを公式ヘルプの2026年12月13日時点一覧(GPT-6.2 Sol/6.3 Astra、Claude Sonnet 5.5/Opus 5.5/Fable 5.2、Gemini 4 Hydrogen/Neon、Kimi K3、GLM 5.3、Grok 4.7、Nemotron 3.5 Super VL)に更新。Focusモード廃止(情報源は自動選択、学術はAcademicページ)に合わせて仕組み・使い分け・操作手順・対応表を書き換え。SpacesのProjects改称(2026年7月30日)、Labsの「Create files and apps」への改称、Deep Research・Model CouncilのComputerスキル化を反映。Perplexity Computerが2026年3月12日にPro開放済み(旧記述「Max限定」を訂正)、Max限定の「Teammates」(2026年11月)とマルチプレイヤー機能(12月9日)、Personal Computerを追記。料金表を公式値で更新(Free: Pro Search 1日3回・Research 月1回、Pro 年払い月$17、Max $200/$2,000、Enterprise Pro/Maxの具体的な上限とComputerクレジット、教育・NPO・政府の25%割引)。プラン別のデータ学習方針、Cometのブラウザエージェントは無料プラン対象外である点、日本の「Perplexity Pro for SoftBank」(6か月無料・以降月額2,950円)を追加。根拠を確認できなかったMaxの「Sora 2 Pro」記述、Computerの発表時のモデル振り分け例、Deep Researchの基盤モデル名は削除し、Buy with Pro・Comet Plusは発表時点の情報と明記
- **出典**: [What advanced AI models are included in my subscription? | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/10354919-what-advanced-ai-models-are-included-in-my-subscription)、[Which Perplexity Subscription Plan is right for you? | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/11187416-which-perplexity-subscription-plan-is-right-for-you)、[Perplexity Max | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/11680686-perplexity-max)、[What is Enterprise Max? | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/12310544-what-is-enterprise-max)、[What is Perplexity Pro? | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/10352901-what-is-perplexity-pro)、[Perplexity Pricing | Perplexity](https://www.perplexity.ai/enterprise/pricing)、[Why can't I see focus mode on my search bar? | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/10354759-why-can-t-i-see-focus-mode-on-my-search-bar)、[Deep Research and Model Council in Computer | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/2026102603-deep-research-and-model-council-in-computer)、[Spaces are now Projects | Perplexity](https://www.perplexity.ai/hub/blog/spaces-are-now-projects)、[Computer for Pro subscribers, Computer for Slack | Perplexity Changelog](https://www.perplexity.ai/changelog/what-we-shipped---march-13-2026)、[Teammates now work together, and with your whole team | Perplexity](https://www.perplexity.ai/hub/blog/multiplayer-teammates)、[Work with teammates on mobile with voice mode | Perplexity](https://www.perplexity.ai/hub/blog/work-with-teammates-on-mobile-with-voice-mode)、[Perplexity's 'teammates' are the company's AI agents for daily work tasks | Engadget](https://www.engadget.com/2308870/perplexity-teammates-ai-agents-for-ongoing-work/)、[Comet | Perplexity](https://www.perplexity.ai/comet)、[Perplexity Pro | ソフトバンク](https://www.softbank.jp/mobile/service/perplexity-ai/)
- **注記**: Proの月払い$20は公式料金ページ(年払い表示の月$17のみ掲載)では直接確認できず、従来記載と複数の第三者記事に基づく。Buy with Pro・Comet Plusの現在の提供条件は公式の最新ページで確認できなかったため発表時点の情報として残した

### 2026-08-19: モデル・エージェント機能・料金・セキュリティを最新化

- **内容**: 利用可能モデルをGPT-5.2・Claude Opus 4.6・Gemini・Grok・Kimi K3(オープンウェイト)に更新し、Deep ResearchがClaude Opus 4.5ベースに強化されプレゼン・表計算・ダッシュボードを直接生成できるようになったこと(旧Labsを統合)を追記。2026年2月に登場したMax限定の新エージェント製品「Perplexity Computer」(19モデルを自動編成し、Microsoft 365ファイルやMacのローカルファイル・アプリまで横断してタスク代行)を新規に追加。PayPal/Venmo連携の「Buy with Pro」(チャット内でのワンクリック購入)と、報道機関への収益還元プログラムとして始まった追加サブスクリプション「Comet Plus」(月額$5、Pro/Maxには追加費用なしで付帯)を追記。Cometの無料化タイムラインをWindows/Mac(2025年10月)→Android(2025年11月)→iOS(2026年3月)に精緻化。セキュリティ面では、2026年3月にZenity Labsが公表したCometの脆弱性「PleaseFix/PerplexedComet」(会議招待経由のゼロクリック乗っ取りでローカルファイル窃取や拡張機能セッション悪用が可能だった具体的事例、Perplexity側で修正済み)を注意点に反映。料金プランのFree枠の回数目安、Education Proの「12か月無料」キャンペーン終了(2026年1月)も更新
- **出典**: [Introducing Perplexity Computer | Perplexity](https://www.perplexity.ai/hub/blog/introducing-perplexity-computer)、[Perplexity launches 'Computer' AI agent that coordinates 19 models | VentureBeat](https://venturebeat.com/technology/perplexity-launches-computer-ai-agent-that-coordinates-19-models-priced-at)、[Perplexity's new Computer is another bet that users need many AI models | TechCrunch](https://techcrunch.com/2026/02/27/perplexitys-new-computer-is-another-bet-that-users-need-many-ai-models)、[Perplexity Pricing in 2026 for Individuals, Orgs & Developers | Finout](https://www.finout.io/blog/perplexity-pricing-in-2026)、[What advanced AI models are included in my subscription? | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/10354919-what-advanced-ai-models-are-included-in-my-subscription)、[Perplexity Selects PayPal to Power Agentic Commerce](https://www.nasdaq.com/press-release/perplexity-selects-paypal-power-agentic-commerce-2025-05-14)、[Perplexity has cooked up a new way to pay publishers for their content | Engadget](https://www.engadget.com/ai/perplexity-has-cooked-up-a-new-way-to-pay-publishers-for-their-content-204255019.html)、[Perplexity's Comet Plus – Legal Peace Offering Or New Dawn For Publishers In The AI Era? | Forbes](https://www.forbes.com/sites/anishasircar/2025/08/28/perplexitys-comet-plus--legal-peace-offering-or-new-dawn-for-publishers-in-the-ai-era/)、[Zenity Labs discloses PleaseFix/PerplexedComet vulnerability](https://zenity.io/company-overview/newsroom/company-news/zenity-labs-discloses-pleasefix-perplexedagent-vulnerability)、[Researchers Trick Perplexity's Comet AI Browser Into Phishing Scam | The Hacker News](https://thehackernews.com/2026/03/researchers-trick-perplexitys-comet-ai.html)、[Perplexity Comet became free in 2025, but agent risks remain | Windows Forum](https://windowsforum.com/windows-news.4/perplexity-comet-became-free-in-2025-but-agent-risks-remain.441399/)、[Perplexity Student Discount 2026 | glbGPT](https://www.glbgpt.com/hub/perplexity-student-discount-how-to-get-perplexity-pro-free-in-2025/)
- **注記**: perplexity.ai配下の公式ページの多くは本セッションから直接アクセスできず(egress制限)、検索エンジンのスニペットと複数の第三者記事の突き合わせに基づく記述を含む。Comet各プラットフォームの無料化日、モデルの細かいバージョン番号、Free枠の具体的回数は情報源間で若干の食い違いがあり、契約・運用前には必ず公式サイトで最新値を確認すること

### 2026-07-20: 仕組み・料金・注意点を最新化
- **内容**: Cometブラウザが2025年10月に無料開放され全プラットフォーム(Windows/Mac/Android/iOS)に展開されたこと、Comet Assistantが自律操作(エージェント)機能に強化されたこととその基盤サンドボックス「SPACE」(2026年7月発表)、Maxプラン限定の新機能「Model Council」(複数モデルの回答を突き合わせる機能)、Enterprise向け「Internal Knowledge Search」(社内ファイルとWeb検索の横断)を追記。料金プランの記述を「Pro Search無制限」から「フェアユース上限あり」に修正し、2026年前半に一部Proユーザーの利用上限が予告なく引き下げられた騒動を注意点に追加。プロンプトインジェクションなど自律操作特有のリスクも追記
- **出典**: [Perplexity Pricing | Perplexity](https://www.perplexity.ai/enterprise/pricing)、[The Internet is Better on Comet | Perplexity](https://www.perplexity.ai/hub/blog/comet-is-now-available-to-everyone-worldwide)、[Comet for Android is Here | Perplexity](https://www.perplexity.ai/hub/blog/comet-for-android-is-here)、[Perplexity Launches Comet AI Browser for Iphone With Built-In Assistant | MacRumors](https://www.macrumors.com/2026/03/18/perplexity-comet-browser-iphone/)、[Perplexity launches secure sandbox to make its AI agents secure and powerful | SiliconANGLE](https://siliconangle.com/2026/07/15/perplexity-launches-secure-sandbox-make-ai-agents-secure-powerful/)、[Perplexity Pro users claim usage limits have been drastically cut (Updated: Statement) | Android Authority](https://www.androidauthority.com/perplexity-pro-advanced-ai-limits-reduced-3667942/)、[Perplexity confirms reduced limits for some users following promo code crackdown | Android Authority](https://www.androidauthority.com/perplexity-usage-limits-promo-code-crackdown-3668441/)、[Introducing Internal Knowledge Search and Spaces | Perplexity](https://www.perplexity.ai/hub/blog/introducing-internal-knowledge-search-and-spaces)、[What is Internal Knowledge Search for Enterprise? | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/10352958-what-is-internal-knowledge-search-for-enterprise)、[Introducing Model Council | Perplexity](https://www.perplexity.ai/hub/blog/introducing-model-council)、[What is Model Council? | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/13641704-what-is-model-council)
- **注記**: perplexity.ai配下の公式ページの多くは本セッションから直接アクセスできず(403エラー)、検索エンジンのスニペットと複数の第三者記事(一部はSEO目的のまとめサイトを含む)の突き合わせに基づく記述を含む。特にモデルの細かいバージョン番号や利用上限の具体的な回数は情報源間で食い違いがあり本文では概数・傾向にとどめた。契約・運用前には必ず公式サイトで最新値を確認すること

### 2026-07-06: 初版執筆
- **内容**: 検索特化型AI(アンサーエンジン)というカテゴリの位置づけ、Perplexityの仕組み(Sonarモデル・引用付き回答・Pro Search・Focus・Deep Research・Spaces・Cometブラウザ)、従来検索/汎用チャットAIとの使い分け、基本操作手順、ファクトチェック・競合比較のプロンプト例、料金プラン(Free/Pro/Max/Enterprise Pro/Enterprise Max/Education Pro)、注意点を整理
- **出典**: [Perplexity Pro | Perplexity](https://www.perplexity.ai/pro)、[Perplexity Enterprise Pricing](https://www.perplexity.ai/enterprise/pricing)、[Which Perplexity Subscription Plan is right for you? | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/11187416-which-perplexity-subscription-plan-is-right-for-you)、[Perplexity Max | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/11680686-perplexity-max)、[Perplexity Pricing in 2026 for Individuals, Orgs & Developers | Finout](https://www.finout.io/blog/perplexity-pricing-in-2026)、[Perplexity Pricing 2026: Pro $20/mo, Enterprise $40/user & Sonar API Costs | ScreenApp](https://screenapp.io/blog/perplexity-pricing)、[Perplexity Pricing 2026: Free, Pro, Max, Enterprise & API | ToolColumn](https://www.toolcolumn.com/pricing/perplexity-pricing)、[Introducing Perplexity Deep Research](https://www.perplexity.ai/hub/blog/introducing-perplexity-deep-research)、[Introducing Perplexity Labs](https://www.perplexity.ai/hub/blog/introducing-perplexity-labs)、[Perplexity's new tool can generate spreadsheets, dashboards, and more | TechCrunch](https://techcrunch.com/2025/05/29/perplexitys-new-tool-can-generate-spreadsheets-dashboards-and-more/)、[Meet New Sonar | Perplexity](https://www.perplexity.ai/hub/blog/meet-new-sonar)、[All Perplexity models available in 2025 | Datastudios](https://www.datastudios.org/post/all-perplexity-models-available-in-2025-complete-list-with-sonar-family-gpt-5-claude-gemini-and)、[Comet (browser) - Wikipedia](https://en.wikipedia.org/wiki/Comet_(browser))、[A Complete How-To Guide to Perplexity AI | Learn Prompting](https://learnprompting.org/blog/guide-perplexity)、[Perplexity Comet とは？AIブラウザの新機能、料金プラン、使い方、ChatGPT Atlasとの比較 | アイスマイリー](https://aismiley.co.jp/ai_news/perplexity-comet-chatgpt-atlas/)
- **注記**: perplexity.ai配下のヘルプセンター・公式ブログの一部は本セッションから直接アクセスできず(403エラー)、検索エンジンのスニペットおよび複数の第三者記事の突き合わせに基づく記述を含む。プラン名・料金・利用上限は変更が非常に頻繁なため目安とし、契約・運用前には必ず公式サイトで最新値を確認すること
