---
title: 宇宙・衛星産業における生成AIの活用事例
part: 14
chapter: 第12章 その他・未分類
tags: [宇宙産業, 衛星, SAR, リモートセンシング, 衛星データ解析, 軌道上デブリ, 衝突回避, 地球観測]
created: 2026-09-14
updated: 2026-12-07
---

# 宇宙・衛星産業における生成AIの活用事例

## これは何か

宇宙・衛星産業とは、衛星の製造・打上げ・運用と、そこから得られる衛星データ(画像・位置情報など)の解析・提供サービスを指す。SAR(合成開口レーダー、電波を使い夜間・悪天候でも地表を撮影できるレーダー技術)衛星や光学衛星のコンステレーション(多数機を連携運用する衛星群)が急拡大し、1つの地域を撮影できる頻度が数時間〜数十分単位まで上がったことで、人間が目で見て確認できる量をはるかに超える画像データが日々生成されるようになった。加えて、稼働中の衛星・機能を失った衛星(デブリ)の数が急増し、衝突を避けるための軌道計算・意思決定も人手の限界に近づいている。本ページは「衛星データを解析する」「衛星の運用・軌道管理を支援する」という2つの切り口で、生成AI・AI技術が宇宙・衛星産業でどう使われているかを、日本国内の実例を中心に整理した事例カタログである。なお、衛星データを取得・解析する側の企業(Synspective、iQPS、アクセルスペース、Ridge-iなど)の一覧・比較は、[国内衛星・地球観測AI企業マップ](../part16-japan-ai-companies/satellite-earth-observation-ai-companies-japan.md)を参照してほしい。本ページはその企業群が「実際にどんな業務でAIを使っているか」に絞って扱う。

## 仕組み・背景

### 衛星データの2系統: SAR(レーダー)と光学

衛星から地表を観測する手段は大きく「光学衛星」と「SAR衛星」の2系統に分かれる。光学衛星はカメラで地表を撮影するため直感的に理解しやすい画像が得られるが、夜間や雲がかかっている場合は撮影できない。SAR衛星は電波(マイクロ波)を地表に照射し、その反射を受信して画像化するため、天候や昼夜を問わず観測できる点が最大の強みである([リモート・センシング技術センター](https://www.restec.or.jp/knowledge/column/20250715.html))。日本のSynspectiveやiQPS(旧QPS研究所)は小型SAR衛星のコンステレーション化を進めており、Synspectiveは2026年時点で7機体制、2030年までに30機体制への拡張を計画している([宙畑](https://sorabatake.jp/41687/)、[SPACE CONNECT](https://space-connect.jp/synspective-2026q1/))。iQPSも2028年5月までに24機体制を目指し、将来的には特定地域を平均10分間隔で観測できる「準リアルタイムデータ提供」を掲げている([iQPS公式](https://i-qps.net/))。衛星機数が増えるほど再訪頻度(同じ場所を再び観測できる間隔)は上がるが、同時に生成される画像データの総量も跳ね上がるため、人手による目視確認では処理が追いつかなくなり、AIによる自動解析が前提の運用になっている。

### 画像・データを「解析する」AI: 変化検知・異常検知・オンボードAI

衛星画像へのAI活用は、大きく次の3つに整理できる。

1. **変化検知(Change Detection)**: 同じ地点を撮影した過去画像と最新画像を比較し、建物の新設・崩壊、浸水域の拡大、森林伐採といった「変化した箇所」だけを自動抽出する。ディープラーニングを用いた画像認識AI(教材ページ[認識系AIの応用](../part01-ai-basics/recognition-ai-applications.md)参照)が主体であり、生成AI(LLM)そのものではない点検・監視系AIの一種である
2. **異常検知**: 通常時の画像パターンから外れる箇所(不審な建造物・車両の集積、インフラの損傷など)を検出する。安全保障・防災の文脈で使われることが多い
3. **オンボードAI(衛星搭載AI)**: 衛星に高性能計算機を搭載し、地上にデータを送る前に軌道上でAIによる検出・推論を済ませてしまう方式。全データを地上に送信する帯域・時間を節約でき、必要な情報だけを優先的に地上へ届けられる。iQPSはJAXAとの共同研究で、SAR衛星にAI搭載オンボード計算機を載せ、軌道上で検出・推論を行う実証を進めている([宙畑](https://sorabatake.jp/en/tag/qps%E7%A0%94%E7%A9%B6%E6%89%80/))

### 「衛星データに聞く」ための生成AIインターフェース

上記の変化検知・異常検知が「画像から特徴を検出する」認識系AIの仕事であるのに対し、2025年前後から広がっているのが、生成AI(LLM)を「衛星データベース・地図データベースへの自然言語インターフェース」として使う動きである。JAXA(宇宙航空研究開発機構)は衛星データを取得・可視化できる「JAXA Earth API」を公開しており(2022年6月にプロトタイプ版を公開)、2026年1月(Python版)・2月(JavaScript版)にはMCP(生成AIから外部ツールを呼び出すための共通規格)に対応して、生成AIから呼び出せるようにした([JAXA EORC](https://earth.jaxa.jp/en/earthview/2022/06/09/7024/index.html)、[JAXA Earth API](https://data.earth.jaxa.jp/en)、[@IT](https://atmarkit.itmedia.co.jp/ait/articles/2602/27/news078.html))。Ridge-i(リッジアイ)は2025年3月、JAXAとの共同研究で、生成AI(GPT-3.5/4)がJAXA Earth API・Google Earth Engine APIなど複数の外部衛星データプラットフォームを呼び出し、ユーザーの自然言語での質問(例:「この地域の森林面積はどう変化したか」)に答えるプロトタイプ「地球デジタルツイン研究に向けたAI」を実証している([Ridge-iプレスリリース PDF](https://ridge-i.com/cms/wp-content/uploads/2025/03/%E2%96%A0PR_250324_%E3%83%AA%E3%83%83%E3%82%B8%E3%82%A2%E3%82%A4%E3%80%81JAXA%E3%81%A8%E5%9C%B0%E7%90%83%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E3%83%84%E3%82%A4%E3%83%B3%E7%A0%94%E7%A9%B6%E3%81%AB%E5%90%91%E3%81%91%E3%81%9FAI%E3%82%92%E5%AE%9F%E8%A8%BC.pdf))。海外でもGoogleが2025年10月に「Google Earth AI」を発表し、衛星画像・人口動態・気象データを統合した複数の基盤モデルと、Gemini(Google製LLM)による地理空間推論エージェントを組み合わせている。自然言語による複雑な問い合わせに対し、Gemini自身が複数のデータソースを横断して推論・分析する計画を立てて実行する仕組みで、Q&Aベンチマークでは通常のGemini 2.5 Pro(正答率0.50)を上回る0.82の正答率を達成したという([Google Research](https://research.google/blog/google-earth-ai-unlocking-geospatial-insights-with-foundation-models-and-cross-modal-reasoning/))。つまり「画像から異常を検出する」のは従来型の認識系AIの仕事のままだが、「検出結果や地理空間データを自然言語で問い合わせ・要約する」窓口としてLLMが新たに使われ始めている、という役割分担で理解するとよい。

### 軌道上の混雑と衝突回避AI

衛星・デブリ(運用を終えた衛星やロケット部品の破片)が急増し、軌道上の衝突リスク管理(コンジャンクション・アセスメント、接近する2物体の衝突可能性を評価すること)の負荷が急拡大している。SpaceXの報告によれば、2025年6月〜11月の半年間にStarlink衛星群は148,696回の衝突回避マニューバ(軌道変更操作)を実施しており、衛星群全体で1.8分に1回のペースで回避行動を取っている計算になる([arXiv](https://arxiv.org/pdf/2512.09643))。この規模になると人間が個別に判断するのは非現実的であり、AIによる自動化が実務上不可欠になっている。米国のKayhan Spaceは2026年、あらかじめ衛星の特性・運用者の方針に基づく合意ルールを組み込み、対応時間を「時間単位」から「秒単位」に短縮する自動コンジャンクション・アセスメントの拡張を進めている。米国では商務省の宇宙交通調整システム(TraCSS)が2024〜2025年にかけて民間事業者への衝突警告(CDM)配信を担う体制に移行した([arXivまとめ検索結果](https://amostech.com/TechnicalPapers/2025/ConjunctionRPO/Mashiku.pdf))。日本ではJAXAが光学望遠鏡・レーダーでデブリを観測して軌道を計算する宇宙状況把握(SSA)システムを運用し、JAXA衛星への接近を検知した場合に衝突回避の軌道制御情報を提供している。JAXAはこの知見をツール化した「RABBIT」(デブリ接近時の衝突確率に基づくリスク回避支援ツール)を無償公開している([JAXA公式](https://www.jaxa.jp/projects/ssa/)、[宙畑](https://sorabatake.jp/33237/))。

## 使いどころ・使い分け

宇宙・衛星産業でのAI活用は「何を」「誰のために」自動化するかで技術・向き不向きが大きく変わる。

| 用途 | 主なAI技術 | 向いている場面 | 向かない/限界がある場面 |
|---|---|---|---|
| 変化検知(建物・地形・森林) | 画像認識AI(CNN等のディープラーニング) | 広域を定点観測し、変化した箇所だけ抽出したい(防災・環境モニタリング) | 微細な変化や雲・影による誤検知の排除には人によるダブルチェックが必要 |
| 異常検知(安全保障・インフラ監視) | 画像認識AI + 高頻度観測データ | 短時間での変化(不審な集積・損傷)を早期に発見したい | 検出結果の「意図」の解釈(なぜ変化したか)はAI単体では担えない |
| 自然言語での衛星データ照会 | 生成AI(LLM)+ 外部API連携(RAG的な構成) | 非専門家が「この地域の変化を教えて」と自然言語で問いたい、複数データソースを横断したい | 位置情報・数値の正確性はAPI側のデータ精度に依存し、LLMが数値を創作(ハルシネーション)するリスクがある |
| オンボードAI(衛星搭載) | 軽量化した推論モデル | 通信帯域が限られる中で、必要な情報を優先的に地上に送りたい | 衛星側の計算資源・電力に制約があり、大規模モデルは搭載できない |
| 衝突回避・軌道管理 | 機械学習による軌道予測・強化学習 | メガコンステレーション規模で高頻度・大量の回避判断を自動化したい | 最終的なマニューバ実行の承認や、重大インシデント時の判断は人間の運用者が担う体制が基本 |

**判断の軸**: 自社が衛星データを「使う側」(保険・農業・インフラ監視などの需要側産業)なのか、衛星データを「作る・解析する側」(衛星運用会社・解析専業ベンダー)なのかで検討すべき内容が変わる。使う側の業種別の実例は、[金融・保険における生成AI活用事例](finance-insurance-ai-use-cases.md)(水災の被害査定)や[農業における生成AI活用事例](agriculture-ai-use-cases.md)(生育モニタリング)にまとめているので、そちらを参照するとよい。本ページは「作る・解析する側」の宇宙・衛星産業自体の生産性向上に焦点を当てている。

## 導入事例カタログ

宇宙・衛星産業(宇宙機関・衛星データ事業者・衛星データ解析ベンダー)で、生成AI(LLM・画像生成AI)の利用が出典で明記された実名事例を共通カード書式で集めた(2026年12月時点)。変化検知・物体検出などの従来型の画像認識AIだけの事例や、「AI」とだけ書かれ生成AIかどうかを確認できない事例(例: 衛星の軌道保持業務へのAI活用PoC)は含めていない。衛星の打上げ・軌道運用そのものに生成AIを使った実名事例は確認できず、現時点では「衛星データを自然言語で引き出す・読み解く」用途に集中している。海外事例はその旨を見出しに明記した。

### JAXA(宇宙航空研究開発機構。日本の宇宙機関) — 対象業務: 地球観測衛星データの検索・取得・解説
- **導入形態**: 内製(公開API「JAXA Earth API」を自ら開発。対話型AIの試作は一般競争入札で採択したRidge-iに委託)
- **段階**: PoC(Ridge-iによるプロトタイプの実証。API側は生成AIから呼び出すためのMCP用サンプルコードを公開した段階)
- **やったこと**: 「地球デジタルツイン研究に向けたAIの予備検討」(2023年11月にRidge-iが受託)で、利用者が自然言語で質問すると、生成AI(GPT-3.5/4)が JAXA Earth API・Google Earth Engine API・JAXAのWebサイトから必要なデータを呼び出し、解釈して回答を生成する対話型プロトタイプを作った(2025年3月発表。災害対策・農林水産業での利用を想定)。その後、JAXA Earth API に MCP(Model Context Protocol、生成AIから外部ツールを呼び出すための共通規格)対応を加え、Python版 v0.1.5(2026年1月)・JavaScript版 v2.0.0(2026年2月)で、Claude Desktop などの生成AIから衛星データの表示・統計計算を行えるようにした
- **効果**: 数値公表なし(2025年3月の試作はRidge-i公表の回答例のみ。API の MCP 対応は2026年1〜2月の自社公表で機能説明のみ)
- **学べること**: 衛星データを生成AIに「読ませる」のではなく、APIやMCPで正規のデータを都度取りに行かせる構成にすると、非専門家でも自然言語で使え、数値の根拠もたどれる
- **出典**: [Ridge-i プレスリリース(2025年3月24日)](https://ridge-i.com/cms/wp-content/uploads/2025/03/%E2%96%A0PR_250324_%E3%83%AA%E3%83%83%E3%82%B8%E3%82%A2%E3%82%A4%E3%80%81JAXA%E3%81%A8%E5%9C%B0%E7%90%83%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E3%83%84%E3%82%A4%E3%83%B3%E7%A0%94%E7%A9%B6%E3%81%AB%E5%90%91%E3%81%91%E3%81%9FAI%E3%82%92%E5%AE%9F%E8%A8%BC.pdf) / [JAXA Earth API 公式サイト(お知らせ欄)](https://data.earth.jaxa.jp/en) / [@IT(2026年2月27日)](https://atmarkit.itmedia.co.jp/ait/articles/2602/27/news078.html) / 最終確認日: 2026-12-07

### スペースシフト(衛星データ解析AIのスタートアップ。2009年設立) — 対象業務: 衛星データの時系列変化検知と報告書作成
- **導入形態**: 専用SaaS導入(自社の解析AIを、利用者が使う生成AIアシスタントから呼び出せるMCPツールとして提供)
- **段階**: PoC(2025年8月に Claude 向けのβ版を無償で提供開始。2026年5月に ChatGPT 対応と BI ツール連携を発表)
- **やったこと**: 利用者が「この地点の衛星データを解析して」と自然言語で頼むと、指定地点の Sentinel-1(欧州のSAR衛星)データを自動取得して時系列の変化を検知し、変化した日時を生成AIに返す。生成AIはその結果をもとにニュースなどを調べて理由を説明し、報告書にまとめられる。2025年8月時点で Claude Pro のコネクタ機能で動作確認済み。2026年5月には衛星データ解析ブランド「SateAIs」を MCP 経由で ChatGPT からも使えるようにし、Tableau・Power BI・Looker などBIツールへの取り込みにも対応した
- **効果**: 数値公表なし(2025年8月・2026年5月、自社公表。一般登録者の解析期間は最大6か月という利用条件のみ公表)
- **学べること**: 専門的な衛星解析を「生成AIの道具」として差し出すと、変化の検知(解析AI)と理由の調査・報告書化(生成AI)を1つの会話でつなげられる。機密情報の入力可否は利用者側で判断が必要
- **出典**: [スペースシフト プレスリリース(2025年8月19日、エキサイトニュース転載)](https://www.excite.co.jp/news/article/Prtimes_2025-08-19-6437-60/) / [PR TIMES(2026年5月20日)](https://prtimes.jp/main/html/rd/p/000000086.000006437.html) / 最終確認日: 2026-12-07

### デジオン(ソフトウェア開発会社。衛星データ活用ソリューション「DiXiM Imaging AI」を展開) — 対象業務: 衛星画像の高精細化と自治体の農地調査
- **導入形態**: 専用SaaS導入(自治体向けサービス「イナリス」として提供。経済産業省の2024年度 宇宙産業技術情報基盤整備研究開発事業で開発を開始)
- **段階**: 部門展開(2026年4月に正式提供開始。効果の数値は提供開始前の実証によるもの)
- **やったこと**: 独自の生成AIモデルで、SAR衛星画像を人が読み取りやすい光学画像風に変換する技術と、中分解能の衛星画像を高精細化する超解像技術を開発した(2024年7月〜2025年2月)。超解像技術は、中分解能の衛星画像を最大4倍(62.5cm相当)に高精細化した地図画像を使う農地調査支援サービス「イナリス」として2026年4月に提供を始め、作付け状況や耕作放棄地の判定(リモート・センシング技術センターの解析アルゴリズム)と組み合わせて「現地調査が必要な農地」を絞り込む
- **効果**: 福岡県飯塚市との実証(2025年8月〜2026年2月)で、紙地図を使う従来手法と比べて調査対象者全体の作業時間を81%削減、評価対象農地の57.6%で現地確認を省略できると判定(ベンダー公表、2026年4月。実証段階の数値で、本番展開後の数値ではない。計測主体の記載なし)
- **学べること**: 生成AIは文章だけでなく「衛星画像を人が読める画質に作り直す」用途にも使える。ただし生成された画像は実在しない細部を描き込みうるため、判定の根拠は元データ側の解析に置く設計が要る
- **出典**: [デジオン プレスリリース(2025年5月19日、PC Watch転載)](https://pc.watch.impress.co.jp/docs/release/atpress/2015085.html) / [@Press(2026年4月3日)](https://www.atpress.ne.jp/news/585337) / 最終確認日: 2026-12-07

### Planet Labs(米国の地球観測衛星事業者。毎日全球を撮影する衛星群を運用。海外事例) — 対象業務: 衛星画像アーカイブの検索・変化分析・レポート作成
- **導入形態**: 内製(2025年3月に Anthropic との提携を発表。自社プラットフォームに LLM を組み込んで提供)
- **段階**: 全社展開(2026年11月に「Planet AI App」を一般公開。MCPサーバーは2026年1月に実験的なβ版として公開)
- **やったこと**: 2025年3月、自社の衛星データの解析に Anthropic の Claude を使う提携を発表した。2026年1月には、Claude for Desktop などのAIエージェントから自然言語で画像カタログ検索・プレビュー・発注を行えるMCPサーバー(β、オープンソース)を公開。2026年11月5日には、地図とチャットを組み合わせた「Planet AI App」を誰でも無料で使える形で公開し、約10年分の画像から条件に合う場所を探す、過去画像と並べて変化を見る、Deep Research でエージェントに複雑な分析をさせる、定期レポートを組むといった操作をできるようにした(アプリの基盤モデル名は非公表で、「LLMが依頼を解釈する」とのみ説明)
- **効果**: 数値公表なし(2026年夏のベータ版を「数百人」が試したとの記載のみ。2026年11月、自社公表)
- **学べること**: 「AIが見つけた結果は、元の衛星画像を自分で確認して検証できる」ことを製品の前提に置いている。生成AIの回答を一次データにひも付けて見せる設計は、衛星データ以外の社内データ活用にも応用できる
- **出典**: [Business Wire(Planet・Anthropic 共同発表、2025年3月6日)](https://www.businesswire.com/news/home/20250306606139/en/Planet-and-Anthropic-Partner-to-Use-Claudes-Advanced-AI-Capabilities-to-Turn-Geospatial-Satellite-Imagery-into-Actionable-Insights) / [Via Satellite(2025年3月6日)](https://www.satellitetoday.com/imagery-and-sensing/2025/03/06/planet-labs-uses-anthropics-claude-ai-model-for-geospatial-satellite-imagery) / [Planet Community(2026年1月12日)](https://community.planet.com/product-updates/beta-planet-mcp-server-for-ai-agents-6403) / [Planet Pulse(2026年11月5日)](https://www.planet.com/pulse/introducing-the-planet-ai-app-search-explore-act/) / 最終確認日: 2026-12-07

### NASA(米国航空宇宙局。地球科学データを100ペタバイト超保有。海外事例) — 対象業務: 地球科学データの検索・取得
- **導入形態**: 内製(NASA IMPACT が Microsoft と共同開発。Azure OpenAI Service を使ったカスタムコパイロット)
- **段階**: PoC(2024年11月時点で、NASAの科学者・研究者に限定して試験中)
- **やったこと**: 「ハリケーン・イアンはサニベル島にどんな影響を与えたか」「新型コロナは米国の大気質にどう影響したか」といった日常の言葉の質問から、関連する地球科学データセットを探し出すAIアシスタント「Earth Copilot」を開発した。NASAのデータ分析基盤 VEDA に統合する計画で、まず社内の科学者が機能とリスクを評価している。データや出力が悪用されないよう、厳格な評価を経てから展開する方針を示している
- **効果**: 数値公表なし(2024年11月、ベンダー公表:Microsoft 公式ブログ)
- **学べること**: 巨大なデータ資産の「入口」に生成AIを置く場合、一般公開の前に専門家だけで誤答・悪用リスクを評価する期間を設けるのが公的機関の進め方
- **出典**: [Microsoft 公式ブログ(2024年11月14日)](https://blogs.microsoft.com/blog/2024/11/14/from-questions-to-discoveries-nasas-new-earth-copilot-brings-microsoft-ai-capabilities-to-democratize-access-to-complex-data/) / 最終確認日: 2026-12-07

### ESA(欧州宇宙機関。海外事例) — 対象業務: 地球観測・地球科学の知識に関する質問応答
- **導入形態**: 内製(ESA Φ-lab が主導し、Pi School・Mistral AI・Imperative Space・Wiley と開発)
- **段階**: 全社展開(2026年10月に一般利用者向けに公開。モデル・コード・学習データ・評価用ベンチマークも公開)
- **やったこと**: 地球観測・地球科学向けに調整したLLMを使う質問応答プラットフォーム「EVE(Earth Virtual Expert)」を公開した。ESA・NASA・Copernicus のWebサイトや査読論文などテキスト情報を参照し、RAG(検索拡張生成。関連文書を検索して回答の根拠にする仕組み)で最新情報を取り込み、「LLM-as-a-judge」(別のLLMで回答を審査する仕組み)で応答を点検する。研究者・政策担当者・記者・一般の人を対象とする。2026年9月から第2フェーズに入り、地球観測データそのものの取得・分析や複数手順の作業への対応を進め、衛星画像の検索は2027年に予定している
- **効果**: 数値公表なし(2026年10月、自社公表)
- **学べること**: 専門分野のAIアシスタントは、まず「テキストの知識の質問応答」で公開し、画像・データの分析は段階的に足す進め方ができる。現時点では衛星画像を直接読み解くものではない点に注意
- **出典**: [ESA「Introducing ESA's Earth Virtual Expert」(2026年10月8日)](https://www.esa.int/Applications/Observing_the_Earth/FutureEO/Introducing_ESA_s_Earth_Virtual_Expert) / 最終確認日: 2026-12-07

### 事例から見える傾向

- 宇宙・衛星産業の生成AIの実名事例は、衛星データの「入口」に LLM を置き、非専門家が自然言語で検索・取得・解説を受けられるようにする用途に集中している(JAXA・スペースシフト・Planet Labs・NASA・ESA)。衛星の打上げや軌道運用の判断に生成AIを使った実名事例は確認できなかった
- 2026年に入って、MCP で生成AIアシスタントから衛星データやその解析AIを呼び出せるようにする動きが官民で相次いだ(JAXA Earth API・スペースシフト・Planet Labs)。自社でチャット画面を作り込まず、利用者が普段使う Claude・ChatGPT などから使える形にするのが主流になりつつある
- 変化の検知そのものは従来型の解析AIが担い、生成AIはその結果の解釈・調査・報告書化を担う役割分担が共通している。生成AIで画像そのものを作る事例(デジオンの超解像)も出てきたが、判定の根拠は元データ側の解析に置いている
- 公表されている数値は実証段階のもの(デジオンの作業時間81%削減)に限られ、本番運用後の効果を数値で示した事例はまだない

## 実務での使い方

### 1. 衛星データ解析の外部委託・API活用: Ridge-i「Ridge SAT Image Analyzer」

Ridge-iは衛星画像・ドローン画像の変化検知・異常検知を専門とするAI企業で、内閣府「宇宙開発利用大賞」を3年連続で受賞している。同社の「Ridge SAT Image Analyzer(RSIA)」は、専門知識がなくても衛星画像の解析タスクをワンコマンドで実行できるツールとして提供されており、低解像度の光学衛星画像と高解像度画像を組み合わせて変化検知・物体検出を行う「RIDGE DUAL AI」も展開している([Ridge-i公式](https://ridge-i.com/business/satellite/)、[PR TIMES](https://prtimes.jp/main/html/rd/p/000000083.000026963.html))。自社で衛星データ解析の内製化が難しい場合、こうした専業ベンダーのAPI・SaaS型サービスを使うのが現実的な選択肢になる。

### 2. JAXAの生成AI対応: JAXA Earth API・Earth Dashboard

JAXAは、非専門家でもブラウザ上で衛星データを閲覧できる「JAXA Earth Dashboard」と、プログラムからデータを取得できる「JAXA Earth API」を無償で公開している。JAXA Earth APIは2026年1月(Python版)・2月(JavaScript版)にMCP対応し、Claude Desktopなどの生成AIから自然言語で衛星データの表示・統計計算を行えるようになった([JAXA第一宇宙技術部門](https://www.satnavi.jaxa.jp/ja/news/2026/03/30/12090/index.html)、[@IT](https://atmarkit.itmedia.co.jp/ait/articles/2602/27/news078.html))。事例の詳細は上記「導入事例カタログ」のJAXAのカードを参照。自社の業務(防災・農業・インフラ監視など)で衛星データ活用を検討する場合、まずはこの無償公開データ・APIで試作(PoC)してから、Synspective・iQPS・アクセルスペースなど商用ベンダーの高頻度・高解像度データへの切り替えを検討する、という段階的な進め方が現実的である。

### 3. 防衛・安全保障領域での需要: Synspectiveの防衛省契約

Synspectiveは2026年3月末時点で1,243.9億円の受注残高を抱えており、その中心には防衛省の「衛星コンステレーションの整備・運営等事業」に関する画像データ取得業務委託契約がある(2026年4月からサービス提供開始)。同社はSpectee(SNS情報解析企業)との協業により、衛星画像のAI解析結果と、SNS(交流サイト)情報の分析結果を組み合わせ、災害の被害範囲・深刻度を広域(俯瞰)と個別地点の両方の粒度で把握できる体制を構築している([SPACE CONNECT](https://space-connect.jp/synspective-2026q1/)、[宙畑](https://sorabatake.jp/41687/))。安全保障・防災用途では、AI解析結果に加えて別の情報源(SNS・現地報告)と突き合わせるマルチソース運用が定着しつつある点が実務上の示唆になる。

### 4. 打上げ・軌道運用の自動化: メガコンステレーション運用の現実

SpaceXはStarlinkで9,600機規模(2026年3月時点)の衛星を運用しており、打上げ・軌道制御・寿命管理・退役衛星の安全な廃棄までを含む一連の運用自動化技術を蓄積してきた([SPACE CONNECT](https://space-connect.jp/spacex/))。前述の通り、半年間で約15万回の衝突回避マニューバを実施する規模になると、個別の人間判断では対応しきれず、AIによる自動判断・自動実行の比重が増していく。日本国内ではこの規模の商用メガコンステレーションはまだ運用されていないが、JAXAのSSAシステムや、Kayhan Space・LeoLabsなど海外の宇宙状況把握(SSA)専業企業のサービスを利用する形で、同様の自動化の恩恵を受けられる。

### 料金・投資規模の目安

| 項目 | 目安 |
|---|---|
| 衛星データ解析AIサービス(Ridge-i等)のPoC・トライアル | 案件ごとの個別見積もりが基本。まずは無償公開データ(JAXA Earth API等)での検証から始めるのが現実的 |
| 商用SAR・光学衛星データの購入 | 撮影範囲・解像度・再訪頻度により数十万円〜数百万円/件規模で変動(Synspective・iQPS・アクセルスペース等へ個別見積もり) |
| 宇宙状況把握(SSA)・衝突回避支援サービス | 衛星運用者向けのサブスクリプション型が一般的(Kayhan Space等、海外サービス中心) |

## 注意点・よくある誤解

- **「衛星画像の異常検知」と「生成AI」は別物であることが多い**: 変化検知・異常検知の中心は画像認識AI(従来型のディープラーニング)であり、生成AI(LLM)が担うのは自然言語での問い合わせ・要約・報告書化といった補助的な役割である。「生成AIで衛星画像を全部解析している」という単純化は実態とずれる
- **SAR/光学の使い分けを誤ると精度が出ない**: 夜間・悪天候下の観測が必要な防災・安全保障用途にはSAR、色・質感の識別が必要な農業・環境モニタリングには光学、というように観測目的に応じた衛星選定が前提になる
- **衝突回避AIの最終責任は運用者にある**: メガコンステレーション規模ではAIによる自動マニューバが実務上不可欠だが、重大なインシデント判断や近傍運用(RPO、他の衛星に接近する運用)の最終承認は依然として人間の運用者・管制官が担う体制が基本である
- **生成AIによる衛星データ照会はハルシネーションのリスクがある**: 自然言語インターフェース経由で得られる数値・面積・座標は、元の衛星データ・APIの値と必ず突き合わせて確認する。特に意思決定(保険金支払い・災害対応の優先順位付けなど)に使う場合は、この確認作業を省略しない
- **安全保障用途のデータ・技術は輸出管理・機密性の規制対象になりうる**: 防衛・安全保障領域の衛星データ・AI技術は、外国為替及び外国貿易法(外為法)などの規制対象となる場合があるため、一般業務のAI活用とは別の管理体制(アクセス制御・輸出管理)が必要になる

## 最初の一歩

自社の業務で衛星データ活用の可能性を検討したい場合は、まずJAXAが無償公開している「JAXA Earth Dashboard」でブラウザから衛星データを閲覧し、自社の対象エリア(工場・物流拠点・農地・災害リスクエリアなど)がどの頻度・解像度で観測されているかを確認することから始めるとよい。

## 関連トピック

- [国内衛星・地球観測AI企業マップ](../part16-japan-ai-companies/satellite-earth-observation-ai-companies-japan.md)
- [金融・保険における生成AI活用事例](finance-insurance-ai-use-cases.md)
- [農業における生成AI活用事例](agriculture-ai-use-cases.md)
- [測量・ドローン点検業界における生成AI活用事例](surveying-drone-inspection-industry-ai-use-cases.md)
- [認識系AIの応用(画像認識・音声認識・従来型自然言語処理)](../part01-ai-basics/recognition-ai-applications.md)

## 更新履歴

### 2026-12-07: 導入事例カタログを新設し、本文の出典・時期を訂正
- **内容**: 導入事例カタログを新設し、JAXA(Ridge-iの対話型プロトタイプとJAXA Earth APIのMCP対応、PoC)・スペースシフト(MCPツール、PoC)・デジオン(生成AIによる衛星画像の超解像、飯塚市実証で81%削減・ベンダー公表)・Planet Labs(海外、Planet AI App)・NASA(海外、Earth Copilot、PoC)・ESA(海外、EVE)の6件を追加し、「事例から見える傾向」を新設。本文のJAXA Earth APIの公開時期(2022年にプロトタイプ版を公開)と生成AI対応の中身(MCP対応)を訂正し、Google Earth AIの数値の出典を正しい記事(2025年10月23日)に差し替え
- **出典**: [Ridge-i プレスリリース(2025年3月24日)](https://ridge-i.com/cms/wp-content/uploads/2025/03/%E2%96%A0PR_250324_%E3%83%AA%E3%83%83%E3%82%B8%E3%82%A2%E3%82%A4%E3%80%81JAXA%E3%81%A8%E5%9C%B0%E7%90%83%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E3%83%84%E3%82%A4%E3%83%B3%E7%A0%94%E7%A9%B6%E3%81%AB%E5%90%91%E3%81%91%E3%81%9FAI%E3%82%92%E5%AE%9F%E8%A8%BC.pdf) / [JAXA Earth API](https://data.earth.jaxa.jp/en) / [JAXA EORC(2022年6月9日)](https://earth.jaxa.jp/en/earthview/2022/06/09/7024/index.html) / [@IT(2026年2月27日)](https://atmarkit.itmedia.co.jp/ait/articles/2602/27/news078.html) / [スペースシフト(エキサイトニュース転載、2025年8月19日)](https://www.excite.co.jp/news/article/Prtimes_2025-08-19-6437-60/) / [スペースシフト(PR TIMES、2026年5月20日)](https://prtimes.jp/main/html/rd/p/000000086.000006437.html) / [デジオン(PC Watch転載)](https://pc.watch.impress.co.jp/docs/release/atpress/2015085.html) / [デジオン(@Press、2026年4月3日)](https://www.atpress.ne.jp/news/585337) / [Business Wire(Planet・Anthropic、2025年3月6日)](https://www.businesswire.com/news/home/20250306606139/en/Planet-and-Anthropic-Partner-to-Use-Claudes-Advanced-AI-Capabilities-to-Turn-Geospatial-Satellite-Imagery-into-Actionable-Insights) / [Planet Community(2026年1月12日)](https://community.planet.com/product-updates/beta-planet-mcp-server-for-ai-agents-6403) / [Planet Pulse(2026年11月5日)](https://www.planet.com/pulse/introducing-the-planet-ai-app-search-explore-act/) / [Microsoft 公式ブログ(2024年11月14日)](https://blogs.microsoft.com/blog/2024/11/14/from-questions-to-discoveries-nasas-new-earth-copilot-brings-microsoft-ai-capabilities-to-democratize-access-to-complex-data/) / [ESA(2026年10月8日)](https://www.esa.int/Applications/Observing_the_Earth/FutureEO/Introducing_ESA_s_Earth_Virtual_Expert) / [Google Research: Google Earth AI(2025年10月23日)](https://research.google/blog/google-earth-ai-unlocking-geospatial-insights-with-foundation-models-and-cross-modal-reasoning/)

### 2026-09-14: 初版執筆
- **内容**: Part14(業種別 生成AI活用事例)第12章「その他・未分類」に、宇宙・衛星産業における生成AI・AI活用事例を新規執筆。SAR/光学衛星の違い、変化検知・異常検知・オンボードAI、JAXA Earth API×生成AI(Ridge-i実証)、Google Earth AI、Synspective・iQPSの衛星コンステレーション拡張と防衛省契約、Starlinkの衝突回避マニューバ規模、JAXAのSSA・「RABBIT」ツールなどを整理し、Part16の衛星企業一覧ページとは「業種としての活用事例」という視点で棲み分けた
- **出典**:
  [Synspectiveの決算内容を解説・考察｜2026年12月期Q1決算(SPACE CONNECT)](https://space-connect.jp/synspective-2026q1/)、
  [Synspective、衛星打上げの多角化とAI防災連携でビジョンの実現に向けて着実に前進(宙畑)](https://sorabatake.jp/41687/)、
  [小型SAR衛星コンステレーションが拓くレジリエントな未来：Synspectiveの挑戦(リモート・センシング技術センター)](https://www.restec.or.jp/knowledge/column/20250715.html)、
  [iQPS公式サイト](https://i-qps.net/)、
  [QPS研究所タグ一覧(宙畑)](https://sorabatake.jp/en/tag/qps%E7%A0%94%E7%A9%B6%E6%89%80/)、
  [JAXA地球観測データ利用30年を振り返る(JAXA第一宇宙技術部門)](https://www.satnavi.jaxa.jp/ja/news/2026/03/30/12090/index.html)、
  [リッジアイ、JAXAと地球デジタルツイン研究に向けたAIを実証(Ridge-iプレスリリースPDF)](https://ridge-i.com/cms/wp-content/uploads/2025/03/%E2%96%A0PR_250324_%E3%83%AA%E3%83%83%E3%82%B8%E3%82%A2%E3%82%A4%E3%80%81JAXA%E3%81%A8%E5%9C%B0%E7%90%83%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E3%83%84%E3%82%A4%E3%83%B3%E7%A0%94%E7%A9%B6%E3%81%AB%E5%90%91%E3%81%91%E3%81%9FAI%E3%82%92%E5%AE%9F%E8%A8%BC.pdf)、
  [人工衛星データAI解析サービス(Ridge-i公式)](https://ridge-i.com/business/satellite/)、
  [リッジアイ、衛星画像のデータ解析をワンコマンドで行える「Ridge SAT Image Analyzer」を提供開始(PR TIMES)](https://prtimes.jp/main/html/rd/p/000000083.000026963.html)、
  [Geospatial Reasoning: Unlocking insights with generative AI and multiple foundation models(Google Research)](https://research.google/blog/geospatial-reasoning-unlocking-insights-with-generative-ai-and-multiple-foundation-models/)、
  [An Orbital House of Cards: Frequent Satellite Close Conjunctions(arXiv)](https://arxiv.org/pdf/2512.09643)、
  [NASA Conjunction Assessment Risk Analysis (CARA) Compendium(AMOS Technical Papers)](https://amostech.com/TechnicalPapers/2025/ConjunctionRPO/Mashiku.pdf)、
  [JAXA｜宇宙状況把握（SSA）システム(JAXA公式)](https://www.jaxa.jp/projects/ssa/)、
  [SSA(宇宙状況把握)とは(宙畑)](https://sorabatake.jp/33237/)、
  [｢圏外｣を救うStarlinkが稼ぐ巨額マネー(東洋経済オンライン)](https://toyokeizai.net/articles/-/946308?display=b)、
  [【世界最大級の宇宙企業】SpaceXの事業内容・収益構造・競争優位性を徹底解説(SPACE CONNECT)](https://space-connect.jp/spacex/)
