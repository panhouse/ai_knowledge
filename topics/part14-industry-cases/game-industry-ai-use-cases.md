---
title: ゲーム業界における生成AI活用事例
part: 14
chapter: "第12章 その他・未分類"
tags: [ゲーム業界, 生成AI活用事例, NPC対話生成, プロシージャル生成, QAテスト自動化, ローカライズ, Steam開示ルール]
created: 2026-07-18
updated: 2026-12-14
---

# ゲーム業界における生成AI活用事例

## これは何か

ゲーム業界は、キャラクター対話・背景美術・レベルデザイン・膨大な脇役セリフといった「コンテンツ量産」の負荷が特に大きい一方、生成物がそのままプレイヤー体験の質を左右し、IP(知的財産)を毀損する発言や不具合が直接炎上につながるという特殊なリスクを抱える業種である。加えて2026年に入り、任天堂・カプコンのように生成AIのコンテンツ実装を明確に控える企業と、ソニーのように全PlayStationスタジオで生成AI活用を開発の中核に据えると宣言した企業とで業界内のスタンスが分裂しており、「どこまで使うか・どう公表するか」自体が経営判断・広報判断の対象になっている。本ページは、[メディア・広告・エンタメにおける生成AI活用事例](media-entertainment-ai-use-cases.md)がUbisoftの対話生成AI「Ghostwriter」を1事例として触れているのに対し、NPC対話・プロシージャル生成(手続き型生成、アルゴリズムでコンテンツを自動生成する手法)・QAテスト自動化・ローカライズという4つの業務領域と、企業スタンスの分岐やSteamの開示ルールといった対外コミュニケーションの論点について、ゲーム業界に特化して掘り下げる事例カタログである。

## 仕組み・背景

ゲーム開発における生成AIの活用は、大きく5つの観点に分かれる。

1. **NPC対話生成**: プレイヤーとの会話に応じてNPC(Non-Player Character、プレイヤーが操作しないキャラクター)がリアルタイムで応答を生成する仕組み。スクウェア・エニックスとGoogle Cloudは2026年3月、『ドラゴンクエストX オンライン』に対話型AIバディ「おしゃべりスラミィ」を導入すると発表し、Gemini 2.5 FlashとリアルタイムAPIの「Gemini Live API」を組み合わせて音声対話を実現する仕組みを公開した([Game*Spark](https://www.gamespark.jp/article/2026/03/21/164183.html))。クローズドβテストは2026年4月20日〜5月20日に実施され、8月時点では品質向上を経た正式実装の時期は未発表のままである([目覚めし冒険者の広場](https://hiroba.dqx.jp/sc/topics/detail/47257279d0b4f033e373b16e65f8f089/))。海外ではUbisoft ParisがInworld AIの「Character Engine」でNPCの背景設定・知識・会話スタイルを構築し、NVIDIA ACE内の「Audio2Face」でリアルタイム表情アニメーションを生成する「NEO NPC」プロトタイプを開発している([GamesBeat](https://gamesbeat.com/ubisoft-neo-npcs-nvidia-inworldai-gdc/))。日本語での対話品質は英語圏に比べ発展途上で、意図しない発言によるIPリスクを防ぐセーフティフィルタが必須とされ、AAAタイトル(大規模開発予算のトップクラス作品)での本格導入は2027年以降という見方が主流である([AI革命株式会社メディア](https://ai-revolution.co.jp/media/ai-in-gaming/))。
2. **プロシージャル生成・アセット制作**: レベル(ステージ)や3Dアセット・テクスチャを、AIが手続き的に大量生成する手法。ある海外インディースタジオの事例では、50〜100個の手作りレベルを、Scenario.ggによるアセット生成・LLMによるNPCストーリー・適応的難易度エンジンを組み合わせたAIプロシージャルシステムに置き換え、200回以上プレイしても内容が反復しない設計を実現し、開発費を約5,000ドル(同等の手作りコンテンツでは50,000ドル以上)に抑えたと報告されている([Jenova AI](https://www.jenova.ai/en/resources/ai-generated-game))。AAA向けでは、スタジオが持つ既存アセットライブラリの中から「1980年代のオフィス家具で雑然とした雰囲気に」といった自然言語指示でレベルに配置していく「Promethean AI」のような資産管理型ツールも実務利用が進んでおり、ある大規模スタジオでは50環境・4,000時間・20万ドル相当だった手作業を大幅に圧縮した事例が報告されている([Whimsy Games](https://whimsygames.co/blog/mastering-ai-powered-procedural-content-generation-for-games/))。
3. **QAテスト自動化**: 国内ではAIQVE ONEの「Playable!」やmonoAIの「monoQA」が、Unity・Unrealなど主要ゲームエンジンに対応した自動テストサービスを提供している。Cygamesは強化学習(AIが試行錯誤を通じて最適な行動を学習する手法)でゲームを自動プレイさせ、バランス調整とデバッグへの応用を研究している([AI革命株式会社メディア](https://ai-revolution.co.jp/media/ai-in-gaming/))。海外のmodl.aiは、SDKやコード連携なしに画面を人間のテスターのように視覚的・文脈的に操作してグラフィックの不具合・アセット欠落・進行不能バグを検出する「AIアナリスト」と、暴力的に探索する/社会的に振る舞うなど異なるプレイヤー傾向を再現してテストする「Procedural Personas」機能を提供しており、2026年時点でQA自動化はゲームスタジオの約47%でテストコストを30〜40%削減したと報告されている([WeTest](https://www.wetest.net/blog/game-ai-automated-testing-technology-evolution-market-analysis-1171.html))。ソニーも2026年5月、全PlayStationスタジオでのQA工程加速に生成AIを活用する方針を発表した([TweakTown](https://www.tweaktown.com/news/112457/sony-declares-ai-as-core-part-of-future-game-development-at-playstation/index.html))。
4. **ローカライズ**: 多言語展開が前提の大作タイトルでは、膨大な脇役セリフを人力で全て翻訳する負担が大きい。AIで下書きを作り、シナリオライター・翻訳者が磨き上げる分業体制が実務的な落としどころとして広がっている。
5. **生成AI活用に対する企業スタンスの分岐**: 2026年に入り、大手ゲーム企業の生成AIに対する姿勢が明確に分かれ始めた。任天堂は「将来のビデオゲーム制作に生成AIを利用する予定はない」と表明し、「遊び」を人にしかできない創造的行為と位置づける([アラブニュース](https://www.arabnews.jp/article/features/article_123956/))。カプコンも2026年3月の個人投資家向け説明会で「生成AIで生み出した素材をゲームコンテンツには実装しない」と明言する一方、Google Cloudと連携して確認・調整・共有といった開発現場の負荷軽減(ポスター・ステッカーのアイデア出しにGeminiやImagen 2を使うなど)には活用する、実装物と業務効率化を切り分ける方針を取っている([Game*Spark](https://www.gamespark.jp/article/2026/03/23/164228.html))。これに対しソニーは2026年5月の経営方針説明で、QA・3Dモデリング・パフォーマンスキャプチャからのフェイシャルアニメーション生成(Naughty Dog・San Diego Studioなどが利用)まで、全PlayStationスタジオで生成AIを開発の中核に据えると宣言し、開発中の仮素材(音声・アートのプレースホルダー)にも生成AIを使うと明らかにした([TweakTown](https://www.tweaktown.com/news/112457/sony-declares-ai-as-core-part-of-future-game-development-at-playstation/index.html)、[PC Gamer](https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/))。セガは社内のローカルAI活用を進め、オンラインゲームの不適切発言チェックなどに応用している([ITmedia](https://www.itmedia.co.jp/aiplus/articles/2507/31/news087_2.html))。海外でもLarian Studios(新作のアート制作に生成AI不使用を表明)やManor Lordsのパブリッシャーのように、不使用を打ち出すスタジオが存在する。

## 使いどころ・使い分け

| 業務 | AI活用が向く | 向かない/慎重にすべき理由 |
|---|---|---|
| 脇役NPCの大量セリフの下書き | 向く(下書き作成の高速化) | 主要キャラの決め台詞・IP上重要な発言は必ず人が磨く |
| プロシージャルなレベル・アセット生成 | 向く(インディー開発での工数削減効果が大きい) | AAAタイトルの中核アセットは品質基準が厳しく人手の仕上げが前提 |
| QAテストの反復作業(回帰テスト・バランス調整) | 向く(強化学習エージェントによる自動プレイ) | プレイヤー体験の「面白さ」の最終判断はテストプレイヤー・ディレクターが行う |
| 脇役セリフ・フレーバーテキストのローカライズ下訳 | 向く | キャッチコピー・ダジャレ・文化的ニュアンスは翻訳者の仕上げが必須 |
| リアルタイムNPC対話(プレイヤーとの自由会話) | 限定的(セーフティフィルタ必須) | 意図しない発言によるIP毀損・炎上リスクが高く、本格導入は発展途上 |
| 開発中の仮アセット・仮音声(プレースホルダー) | 向く(ソニーが全スタジオで採用する方針) | 最終的にプレイヤーへ届く素材は差し替え・人によるチェックを前提にする |
| パッケージイラスト・キーアート等、IP上重要な最終アセット | 慎重にすべき(任天堂・カプコンは実装への使用を明確に控える) | ブランドイメージ・訴訟リスクへの配慮から不使用を対外表明する企業もある |

## 実務での使い方

### ツール横断の対応表

| 用途 | ツール例 |
|---|---|
| NPC対話生成(リアルタイム) | NVIDIA ACE(Audio2Face)、Inworld AI「Character Engine」、Google Cloud Gemini Live API(スクウェア・エニックス「おしゃべりスラミィ」の基盤) |
| QAテスト自動化 | AIQVE ONE「Playable!」、monoAI「monoQA」、modl.ai(AIアナリスト・Procedural Personas) |
| アセット・レベルのプロシージャル生成 | Scenario.gg、Unity Muse、Promethean AI(既存アセットの自動レイアウト) |
| セリフ下書き・ローカライズ下訳 | ChatGPT/Gemini/Claude/Copilot(汎用チャットAI) |

### SteamでのAI利用開示ルールへの対応手順(2026年1月改定)

Valve(Steamの運営会社)は2026年1月16日、AI関連の開示ルールを「プレイヤーが直接触れるコンテンツ」に焦点を絞る形に改定した。開発ツールとしての利用(コード補完・下書き支援など、プレイヤーの目に触れない範囲)は開示対象外となり、代わりに次の2階層(Tier)で区別する([Game Developer](https://www.gamedeveloper.com/business/valve-tweaks-and-clarifies-ai-disclosure-rules-for-steam)、[PC Gamer](https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/))。

1. **Tier 1(事前生成コンテンツ)**: ゲームに同梱されて配布されるアセット(グラフィック・音声・ナレーション・ローカライズ文言・ストアページの販促素材等)に生成AIを使った場合はチェックし、使用範囲を開示する
2. **Tier 2(ライブ生成コンテンツ)**: プレイ中にAIがリアルタイムで新しいコンテンツ(NPC対話など)を生成する場合は追加のチェックが必要で、不適切・違法な表現を防ぐセーフティガードレールの実装が前提となる

手順: Steamworks(パートナー向け管理サイト、`partner.steamgames.com`)にログイン → 対象タイトルの「Store Page」設定 → 「Content Survey」内のAI関連の設問で回答する。2026年3月時点でSteam上の7,300以上のタイトルがAIコンテンツを開示している([BigGo Finance](https://finance.biggo.com/news/202601171220_Steam_AI_Disclosure_Update_Focuses_on_Player_Content))。

## 導入事例カタログ

上の「実務での使い方」は読者向けの汎用的な活用パターンとプロンプト例である。本節は実名組織の事例を、共通カード書式で集める。

### スクウェア・エニックス(国内大手ゲーム会社) — 対象業務: 社内ゲームエンジンの問い合わせ対応(開発者向けAIチャット「ひすいちゃん」)
- **導入形態**: 内製(Azure OpenAI Service等で自社開発)
- **段階**: 部門展開(2024年2月にリリース、同年6月にゲームエンジンへ統合)
- **やったこと**: 社内ドキュメントを検索して回答するRAG(検索拡張生成。AIが社内資料を調べてから答える方式)のチャットボットをSlack連携で構築した。機密性の高い質問向けには、内容をRAGに使わず直接AIへ送るローカルアプリも用意し、ゲームデータ(JSON)を生成するPythonコードの自動生成もエンジンに組み込んだ
- **効果**: 2025年1月のMicrosoft導入事例記事で、構築期間は約3日、利用者は100人超、対象ドキュメントは6,000ページ超、GPT-4の利用料は月額5万円程度(周辺サービスを含めても月10万円未満)(ベンダー公表)。質問のハードルが下がり、エンジン担当者の負担が軽減され、ドキュメントを書く意欲も高まったと報告されている(CEDEC＋KYUSHU 2024の講演を報じたゲームビジネスジャーナルも同趣旨。第三者取材)
- **学べること**: 質問に答えるほどドキュメントが充実するという好循環が生まれる。ゲームの中身ではなく、開発者向けの社内問い合わせから始めると低コスト・低リスクで効果が見えやすい
- **出典**: [スクウェア・エニックスがゲームエンジン活用支援に Azure OpenAI Service を活用(Microsoft)](https://www.microsoft.com/ja-jp/customers/story/20976-square-enix-co-ltd-azure-ai-search)、[「ひすいちゃん」が業務をサポート(ゲームビジネスジャーナル)](https://www.gamebusiness.jp/article/2025/01/15/23791.html) / 最終確認日: 2026-10-08

### バンダイナムコ研究所(バンダイナムコグループの研究開発組織) — 対象業務: LLMで話すAIキャラクターのライブ配信・実況
- **導入形態**: 内製
- **段階**: 部門展開(YouTubeでの配信を継続運用。CEDEC 2024での解説時点)
- **やったこと**: LLM(大規模言語モデル)と音声合成を組み合わせ、視聴者のコメントに答えながら麻雀などを実況するAIキャラクターを運用している。応答の遅れを避けるため、複数のAIで想定される話題の発言を先に生成して蓄えておく工夫をした。次の取り組みとして、ゲーム内テキストの生成にLLMを使う構想を示した
- **効果**: 数値公表なし。CEDEC 2024(2024年8月)の講演を伝えるITmedia(2024年9月13日付)で、LLMの出力がキャラクター名の取り違えやゲーム設定との矛盾を起こす品質面の落とし穴が挙げられ、対策として多段階のチェックの導入が紹介された(第三者取材)
- **学べること**: 生成AIで作った文章は設定と矛盾することが起きる。プレイヤーに見せる前に、設定との整合を確認する段階を複数置くことが前提になる
- **出典**: [“AIキャラクターによるゲーム実況”の裏側 バンダイナムコ研究所が解説(ITmedia)](https://www.itmedia.co.jp/aiplus/articles/2409/13/news049.html) / 最終確認日: 2026-10-08

### セガ(国内大手ゲーム会社) — 対象業務: 社内の生成AI利用ガバナンス(利用可否の審査・ホワイトリスト運用)
- **導入形態**: 内製(社内ルールと審査体制の整備。ツールは企業間契約のAzure・OpenAIなどを承認済みとして運用)
- **段階**: 全社展開(2024年4月にガイドライン公開、CEDEC 2025で運用を紹介)
- **やったこと**: 「生成AIは見える化して使おう」を方針に、使用状況の可視化・利用ログの記録・権利関係の判断支援を柱とした。2024年4月に禁止事項などを1ページにまとめたガイドラインを公開し、IT・法務・セキュリティなど横断メンバーの「セガAIタスクフォース」が新しいツールを審査する。審査は、問い合わせ→規約の調査→試験環境での検証→打ち合わせ→コンプライアンスチェック→回答の6段階で進める。著作物の権利がベンダーに移る場合や、学習へのオプトアウト(自社データを学習に使わせない設定)ができない場合などは利用不可としている
- **効果**: 数値公表なし(利用者数・問い合わせ件数などは記事に記載なし)。CEDEC 2025(2025年7月22日)の講演を報じた4Gamerの記事(2025年8月)による(第三者取材)
- **学べること**: 禁止事項を1ページにまとめて先に出し、審査の手順と承認済みツール一覧を決めておくと、現場が迷わず使える。ゲーム会社に特有の権利・IPの論点は審査項目に最初から入れておく
- **出典**: [CEDEC 2025「安心安全に生成AIを使おう!」セガのガバナンス(4Gamer)](https://www.4gamer.net/games/991/G999104/20250808042/) / 最終確認日: 2026-10-08

### Cygames(国内大手ゲーム会社) — 対象業務: QAのバグチケット作成・SNS投稿の感情分析(社内LLMツール)
- **導入形態**: 内製(社内AIチャット「Taurus」を自社開発。あわせてChatGPT Enterprise・Geminiも全社で利用)
- **段階**: 全社展開(2023年4月に情報システム部門などが参加する「生成AI活用委員会」を発足し、利用ルールの文書化・ツールの利用可否判断を担う。個別ツールはタイトル単位で展開)
- **やったこと**: QA(品質保証)のバグ報告では、過去のバグチケットの書き方をLLMに参照させてチケット文面を自動作成するツールを内製した。過去チケット約11万行をRAGで検索させる案も検討したが、約2,300行を例としてプロンプトに入れるだけで十分な品質が出たため、RAGは使わなかった。SNS分析では、感情ラベル付きの投稿100件を例としてプロンプトに入れ、ファンの投稿を全体・話題別に分類させた。マルチモーダルLLM(画像も読めるLLM)で、イラストが地域によって不適切になり得るかを判定する倫理チェックも検証している
- **効果**: CEDEC 2025(2025年7月)の講演を報じたITmedia(2025年7月29日付)によると、バグチケット作成は2025年1〜5月に4タイトルで計283件使われ、1件あたりの作成時間が5分から2分に短縮。SNS分析は38,750件の投稿を対象に分類精度が全体86.5%・話題別81.5%で、手作業に換算して約33時間分の作業を削減。2025年5月時点の月間利用回数はTaurus 53,664回・ChatGPT 70,551回・Gemini 27,136回(ChatGPT Enterpriseは1,000アカウント)(自社公表を第三者取材で報道)。画像の倫理チェックは検証段階で、定量的な結果は未公表
- **学べること**: RAGを組む前に「良い例を数千行プロンプトに入れるだけ」で足りないかを試すと、低コストで実用水準に届くことがある。削減時間を1件単位で測って公表すると、社内展開の説得材料になる
- **出典**: [削減工数も丸裸──Cygames、LLM活用の最新状況を公開(ITmedia)](https://www.itmedia.co.jp/aiplus/spv/2507/29/news033.html)、[CEDEC 2025 講演資料(Cygames / Speaker Deck)](https://speakerdeck.com/cygames/cygames_202507_cedec2025_01) / 最終確認日: 2026-12-14

### カプコン(国内大手ゲーム会社) — 対象業務: ゲーム内オブジェクト(小道具)のアイデア出し
- **導入形態**: 内製(Google CloudのVertex AI上でGemini Pro/Gemini Flash・Imagen・Cloud Runを組み合わせて構築)
- **段階**: PoC(2025年1月時点で試験運用中)
- **やったこと**: 1タイトルにつき数千〜万単位あるゲーム内のオブジェクト(ポスター・ステッカー・お菓子のパッケージなど)について、比較用の複数案を出すため、最終的に数十万件のアイデアが必要になっていた。テキスト・画像・表からなる設定資料をマルチモーダル生成AIに読み込ませ、アイデアの説明文と図版を自動出力させる。出力が要件を満たさない場合は、AIが修正プロンプトを自動で作って再出力させる評価・リトライの仕組みも組み込んだ。カプコンは生成AIで作った素材をゲームに実装しない方針を示しており、本件もアーティストに渡す案出し資料づくりの用途である
- **効果**: Google Cloudの導入事例(2025年1月17日公開)によると、担当者1人で着手し1か月弱で性能評価できる段階に到達。設定資料の解析から出力までが数秒で済む。アイデア出しのコストは人力の頃に比べ「大幅に低減できる見込み」(試験運用段階の見込みで、本番展開後の数値ではない。削減率の数値公表なし)(ベンダー公表)
- **学べること**: 量が膨大で最終成果物にはならない「案出し」の工程は、IP保護の方針を守ったまま生成AIを入れやすい。品質評価と自動リトライを最初から組み込むと、人が見る前に低品質な案を落とせる
- **出典**: [カプコン、生成AIでゲーム開発のアイデア出しを効率化(Google Cloud ブログ)](https://cloud.google.com/blog/ja/topics/customers/capcom-generating-ideas-with-generative-ai?hl=ja) / 最終確認日: 2026-12-14

### コロプラ(国内スマートフォンゲーム大手) — 対象業務: 画像生成AIをゲーム体験の中核に組み込んだ新作開発
- **導入形態**: 内製(2024年12月にStable Diffusionを提供するStability AIとパートナーシップを締結)
- **段階**: 部門展開(全社向けの「画像生成AI利用ガイドライン」を策定したうえで、2025年5月に商用タイトルへ実装)
- **やったこと**: 2024年12月、Stability AIとの提携と同時に、法的・倫理的リスクや著作権侵害を踏まえた社内ルール「画像生成AI利用ガイドライン」を策定した。2025年5月7日にリリースしたローグライクカードゲーム『神魔狩りのツクヨミ』では、イラストレーター金子一馬氏の過去作品を学習させた「AIカネコ」が、プレイヤーの行動ログからオリジナルのカードを生成する。プレイヤーの投票で人気を集めたAI生成カードを金子氏本人が仕上げてゲームに採用するイベントも設けた
- **効果**: 数値公表なし(開発工数や売上への効果は記事に記載なし)。リリース時の説明会を報じたゲームビジネスジャーナル(2025年5月8日付)では、同社CIOが「AIは主観を持たない。最後に責任を持つのは人」と述べている(第三者取材)。ストア評価はITmedia(2025年8月1日付)が2025年7月時点でApp Store 星4.7・Google Play 星4.5、Steamは「賛否両論」と報じている(第三者取材)
- **学べること**: 生成AIをプレイヤーに見せる形で使うなら、原作者本人の監修と「人が最終責任を持つ」仕組みをゲームデザインに組み込むことが受け入れられる条件になる。プラットフォームによって評価が分かれる点も織り込んでおく
- **出典**: [コロプラ、Stability AIとパートナーシップ(gamebiz)](https://gamebiz.jp/news/397357)、[生成AI活用の『神魔狩りのツクヨミ』がついにリリース(ゲームビジネスジャーナル)](https://www.gamebusiness.jp/article/2025/05/08/24211.html)、[“生成AI活用”を明らかにし始めたゲーム企業たち(ITmedia)](https://www.itmedia.co.jp/aiplus/articles/2507/31/news087.html) / 最終確認日: 2026-12-14

### レベルファイブ(国内ゲーム会社) — 対象業務: 制作工程の案出し・仮素材づくり(画像生成AI・ChatGPT)
- **導入形態**: 汎用チャットAI活用(Stable Diffusion・ChatGPT・GitHub Copilot・VOICEVOXなど既存ツールを工程ごとに利用)
- **段階**: 部門展開(2023年12月に活用事例を公開)
- **やったこと**: 2023年12月、内閣府の「AI時代の知的財産権検討会」で活用事例を公表した。「メガトン級ムサシ」「イナズマイレブン」などの開発で、タイトル画面のレイアウト案・3Dの質感イメージ・背景美術の案出しや大観衆・建物群の背景素材生成にStable Diffusion、キャラクター設定やクエスト案の大量生成にChatGPT、仮ボイスの生成にVOICEVOX、プロモーション用Webサイトのコーディング補助にChatGPTとGitHub Copilotを使った。用途は「基礎データの作成」「案出し」「クオリティアップ」の3つに整理されている
- **効果**: 数値公表なし(窓の杜 2023年12月18日付。第三者取材)。2026年9月の新作発表会でAI生成映像を多用したところ、視聴者から「不自然」「内容よりAIが気になる」と批判が相次ぎ、日野晃博社長が謝罪した。同社長は、発売するゲームのシナリオ・キャラクターデザイン・基礎設定は人の手で作り、AIは原画の3Dデータ化など人が作った素材のデジタル化工程に限っていると説明し、大型タイトルの開発期間を約5年から最終的に2年へ縮めることを目指すと述べた(ITmedia 2026年9月14日付。第三者取材。目標値であり実績ではない)
- **学べること**: 社内の制作工程では受け入れられていた生成AIでも、プレイヤーの目に触れる場で多用すると「ゲーム本編にも使うのか」という不安を招く。対外的に見せる場面ほど、どの工程に限って使っているかを先に説明しておく
- **出典**: [生成AIを「イナズマイレブン」「メガトン級ムサシ」等で活用、レベルファイブのAI利用事例が公開(窓の杜)](https://forest.watch.impress.co.jp/docs/news/1555383.html)、[レベルファイブ発表会のAI演出が物議(ITmedia)](https://www.itmedia.co.jp/news/article/2609/14/2000001440/) / 最終確認日: 2026-12-14

## 事例から見える傾向

- **社内業務・開発支援から入り、プレイヤー向けコンテンツには慎重**: 7件中、スクウェア・エニックス(社内問い合わせ)、Cygames(バグチケット・SNS分析)、カプコン(案出し)、セガ(ガバナンス)、レベルファイブ(案出し・仮素材)の5件は、プレイヤーに直接届かない工程での活用である。プレイヤー向けに生成物を出しているのは、コロプラ(AI生成カード)とバンダイナムコ研究所(AIキャラクター配信)に限られる
- **「実装物には使わない、案出しには使う」という線引きが国内大手の主流**: カプコンは実装しない方針のまま案出しを自動化し、レベルファイブも本編の素材は人が作ると説明している。Steamの開示ルール(Tier 1/Tier 2)と同じく、「プレイヤーが触れるか」で使い方を分ける考え方が定着しつつある
- **効果を数字で出している例はまだ少ない**: 1件あたりの時間を公表しているのはCygames(5分→2分)などに限られ、カプコンは「見込み」、コロプラ・レベルファイブは数値公表なしである。社内で展開を広げるには、Cygamesのように1件単位の削減時間を測っておくと説明しやすい
- **ガバナンス整備が先行している**: セガ(1ページのガイドラインと6段階審査)、Cygames(生成AI活用委員会)、コロプラ(画像生成AI利用ガイドライン)のように、権利・IPの論点を含むルールを先に作ってから展開している
- **対外的な見え方が経営リスクになる**: レベルファイブの発表会への批判のように、社内での利用範囲が限定的でも、見せ方次第で炎上する。どの工程で何のために使っているかを先に説明しておくことが、ゲーム業界では他業種以上に重要になる

## 注意点・よくある誤解

- **プレイヤーの否定的な受け止め方を軽視しない**: GDC 2026の調査では、ゲーム業界従事者の生成AIへの否定的な見方が2025年の約30%から2026年に約52%へ上昇し、Quantic Foundryの調査ではプレイヤーの85%がゲームにおけるAIに否定的な見方を持つと報告されている([Jenova AI](https://www.jenova.ai/en/resources/ai-generated-game))。AI活用を公表する際は、クリエイティブへの影響について慎重なコミュニケーションが求められる。
- **リアルタイムNPC対話は「セーフティフィルタなし」で本番投入しない**: プレイヤーの自由入力に対してAIが応答する設計は、意図しない発言・差別的表現・IP設定と矛盾する発言を生成するリスクを常に伴う。フィルタリングと人によるレビュー体制なしに公開しない。
- **プロシージャル生成の効果はジャンル・規模による**: インディー開発における工数削減効果は大きいが、AAAタイトルの中核アセットにそのまま適用できるとは限らない。品質基準・ブランドイメージに応じて適用範囲を見極める。
- **ローカライズの「下訳」と「最終稿」を混同しない**: AIによる翻訳下書きはスピードを大きく向上させるが、キャッチコピーやダジャレなど文化的ニュアンスの再現は翻訳者の仕上げが前提。
- **業界内で企業スタンスが分裂している前提でコミュニケーションを設計する**: 任天堂・カプコンは実装物への生成AI不使用を明言する一方、ソニーは全PlayStationスタジオでの活用を公式に宣言しており、「生成AIを使っている/使っていない」のどちらであっても、それ単独が業界標準ではない。自社の活用方針を対外発表する際は、上記のGDC調査が示すプレイヤー・開発者の否定的反応を踏まえ、「どの工程で・何のために使っているか」を具体的に説明する。
- **Steam開示は「開発ツール」と「配布物」を区別する**: 2026年1月の改定後も、社内のコード補完や下書き支援ツールの利用は開示不要だが、最終的にプレイヤーに届くアセット(グラフィック・音声・ローカライズ文言等)に生成AIを使った場合はTier 1、プレイ中にAIがリアルタイム生成する場合はTier 2の開示が必要という区別を誤解しないこと。

## 最初の一歩

自社タイトルの脇役NPCセリフや、QAテストの異常系シナリオ洗い出しなど「量が多く、下書きで十分価値が出る」業務を1つ選び、チャットAIに下書きを作らせて工数削減効果を試してみる。Steamでタイトルを配信している場合は、Steamworksの「Content Survey」で自社の生成AI利用状況が現行ルール(Tier 1/Tier 2)に沿って正しく開示されているかを合わせて確認する。

## 関連トピック

- [メディア・広告・エンタメにおける生成AI活用事例](media-entertainment-ai-use-cases.md)
- [動画生成AIの基本(Sora・Runway・Luma Dream Machine・Klingなどの選び方)](../part08-specialized-ai-tools/video-generation-ai-basics.md)
- [画像生成AIの基本(Midjourney・Stable Diffusion・GPT Image/DALL-E 3などの選び方)](../part08-specialized-ai-tools/image-generation-ai-basics.md)

## 更新履歴

### 2026-12-14: 導入事例カタログに4件を追加し、「事例から見える傾向」節を新設
- **内容**: Cygames(QAのバグチケット作成・SNS感情分析)、カプコン(Vertex AI/Geminiによるオブジェクトのアイデア出し)、コロプラ(Stability AI提携と『神魔狩りのツクヨミ』のAI生成カード)、レベルファイブ(画像生成AI・ChatGPTによる案出しと2026年9月の発表会AI演出への批判)をカード書式で追加。7件を踏まえた傾向節を新設
- **出典**: [ITmedia: Cygames LLM活用](https://www.itmedia.co.jp/aiplus/spv/2507/29/news033.html)、[Cygames CEDEC 2025講演資料](https://speakerdeck.com/cygames/cygames_202507_cedec2025_01)、[Google Cloud ブログ: カプコン](https://cloud.google.com/blog/ja/topics/customers/capcom-generating-ideas-with-generative-ai?hl=ja)、[gamebiz: コロプラ×Stability AI](https://gamebiz.jp/news/397357)、[ゲームビジネスジャーナル: 神魔狩りのツクヨミ](https://www.gamebusiness.jp/article/2025/05/08/24211.html)、[ITmedia: ゲーム企業の生成AI活用](https://www.itmedia.co.jp/aiplus/articles/2507/31/news087.html)、[窓の杜: レベルファイブのAI利用事例](https://forest.watch.impress.co.jp/docs/news/1555383.html)、[ITmedia: レベルファイブ発表会のAI演出](https://www.itmedia.co.jp/news/article/2609/14/2000001440/)

### 2026-10-08: 導入事例カタログを新設し、事例3件を追加
- **内容**: スクウェア・エニックス(社内エンジン向けAIチャット「ひすいちゃん」)、バンダイナムコ研究所(AIキャラクターの配信・実況)、セガ(社内生成AIガバナンス)の3件をカード書式で追加
- **出典**: [Microsoft](https://www.microsoft.com/ja-jp/customers/story/20976-square-enix-co-ltd-azure-ai-search)、[ゲームビジネスジャーナル](https://www.gamebusiness.jp/article/2025/01/15/23791.html)、[ITmedia](https://www.itmedia.co.jp/aiplus/articles/2409/13/news049.html)、[4Gamer](https://www.4gamer.net/games/991/G999104/20250808042/)

### 2026-08-12: 企業スタンスの分裂・Steam開示ルール・最新事例を反映して最新化・増強
- **内容**: NPC対話生成(DQX「おしゃべりスラミィ」のβテスト終了とGemini 2.5 Flash/Live API、Ubisoft NEO NPCのInworld AI/NVIDIA Audio2Face構成)、プロシージャル生成(Promethean AIのAAA事例)、QAテスト自動化(modl.aiのProcedural Personas、業界のコスト削減率)を最新化。生成AIへの企業スタンスが分裂している状況(任天堂・カプコンの不使用方針とソニーの全PlayStationスタジオ活用宣言、セガのローカルAI活用)を新設し、Steamの2026年1月AI開示ルール改定(Tier 1/Tier 2)への対応手順とコピペ用開示文を実務セクションに追加
- **出典**: [Game*Spark: ドラクエX AIバディ発表](https://www.gamespark.jp/article/2026/03/21/164183.html)、[目覚めし冒険者の広場: おしゃべりスラミィβテストレポート](https://hiroba.dqx.jp/sc/topics/detail/47257279d0b4f033e373b16e65f8f089/)、[GamesBeat: Ubisoft NEO NPCs](https://gamesbeat.com/ubisoft-neo-npcs-nvidia-inworldai-gdc/)、[Whimsy Games: AI Procedural Content Generation](https://whimsygames.co/blog/mastering-ai-powered-procedural-content-generation-for-games/)、[WeTest: Game AI Automated Testing](https://www.wetest.net/blog/game-ai-automated-testing-technology-evolution-market-analysis-1171.html)、[アラブニュース: 任天堂 生成AI不使用](https://www.arabnews.jp/article/features/article_123956/)、[Game*Spark: カプコンの生成AI方針](https://www.gamespark.jp/article/2026/03/23/164228.html)、[TweakTown: ソニーPlayStation AI戦略](https://www.tweaktown.com/news/112457/sony-declares-ai-as-core-part-of-future-game-development-at-playstation/index.html)、[ITmedia: セガ・コロプラ・カプコンの生成AI活用](https://www.itmedia.co.jp/aiplus/articles/2507/31/news087_2.html)、[Game Developer: Steam AI開示ルール改定](https://www.gamedeveloper.com/business/valve-tweaks-and-clarifies-ai-disclosure-rules-for-steam)、[PC Gamer: Steam AI開示フォーム更新](https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/)、[BigGo Finance: Steam AI Disclosure Update](https://finance.biggo.com/news/202601171220_Steam_AI_Disclosure_Update_Focuses_on_Player_Content)

### 2026-07-18: 初版執筆
- **内容**: ゲーム業界における生成AI活用事例として、NPC対話生成(スクウェア・エニックス「おしゃべりスラミィ」)、プロシージャル生成によるインディー開発コスト削減事例、QAテスト自動化(Playable!、monoQA、Cygames)、ローカライズの分業体制を整理。GDC 2026調査によるゲーム業界・プレイヤーの否定的な受け止め方の増加にも言及
- **出典**: [AI革命株式会社メディア: ゲーム業界のAI活用事例](https://ai-revolution.co.jp/media/ai-in-gaming/)、[モリカトロンAIラボ: AI駆動型NPC、ゲーム画面生成AI、世界シミュレーターから見るGTC 2026](https://morikatron.ai/2026/04/gtc2026/)、[Jenova AI: AI Generated Game: The Complete 2026 Guide](https://www.jenova.ai/en/resources/ai-generated-game)
