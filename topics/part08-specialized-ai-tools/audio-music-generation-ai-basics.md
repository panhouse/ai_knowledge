---
title: "音声・音楽生成AIの基本(Suno・ElevenLabs・Google Lyriaなどの選び方)"
part: 8
chapter: 第3章 画像・動画・音声の生成AI
tags: [音楽生成AI, 音声合成, Suno, Udio, ElevenLabs, Google Lyria, 音声クローン, ナレーション]
created: 2026-07-06
updated: 2026-12-31
---

# 音声・音楽生成AIの基本(Suno・ElevenLabs・Google Lyriaなどの選び方)

## これは何か

音声・音楽生成AIは、文章の指示から**曲**や**読み上げ音声**を作るAIである。研修動画のナレーション、店内や展示会のBGM、記事の音声版などを、収録や作曲の手配なしで用意できる。

困りごとは「作るのは簡単なのに、会社で使ってよいのかがわからない」こと。このジャンルでは、**有料プランに入っていても、会社の規模や用途によっては使えない**ことがある。本ページは「誰が・何に使えるか」を中心に、2026年12月31日時点の条件で整理する。

## 仕組み・背景

### 2つの種類

| 種類 | 渡すもの | 出てくるもの | 代表 |
|---|---|---|---|
| 音楽生成 | 曲の雰囲気、歌詞 | 歌入りの曲、BGM | Suno、Udio、Google Lyria、ElevenLabs Music |
| 音声合成・音声クローン | 読み上げる原稿、声の見本 | ナレーション、本人に似た声、吹き替え | ElevenLabs |

音声クローンは、録音した声の特徴を学ばせ、別の原稿をその声で読ませる機能である。

### なぜ権利の話が避けられないか

音楽生成AIの多くは、既存の曲を学習している。許可を得ずに学習させたかどうかをめぐり、各国で裁判が続いている。

- **Suno**: ワーナーとは2025年11月に和解し、ライセンス契約を結んだ。ユニバーサルとソニーとは争いが続き、2026年9月18日には約6万曲を対象とする2件目の訴訟も起こされた。学習が公正利用(米国法で、許可なく使える例外)に当たるかの判断は、2027年以降になる見通し
- **ドイツ**: 2026年7月31日、ミュンヘンの地方裁判所が著作権管理団体GEMAの訴えを認め、Sunoに差し止めなどを命じた(判決は未確定)
- **Udio**: ユニバーサルとの和解に伴い、2025年10月29日から曲のダウンロードを停止した。2026年10月時点でも再開しておらず、予告されている新サービスの開始日も示されていない

## 使いどころ・使い分け

### 用途から選ぶ

| やりたいこと | 第一候補 | 理由・条件 |
|---|---|---|
| 研修動画・マニュアルのナレーション | ElevenLabsなどの音声合成 | 原稿を直せば録り直せる。会社での利用条件は契約前に確認する |
| 社内イベント・試作のBGM | Suno(Pro以上) | 有料会員がダウンロードした曲は商用利用が可能 |
| 広告や企業公式の動画など、広く公開するBGM | 著作権フリー音源・作曲家への依頼も含めて比べる | 裁判が続いているサービスの曲は、差し替えが必要になる可能性を見込む |
| 自社サービスに作曲機能を組み込む | Google Lyria 4(API) | 1回0.10ドル。編集1回ごとにも同額かかる |
| 社長や社員の声を使った多言語動画 | 音声クローン | 本人の書面での同意と、使う範囲・期限の取り決めが前提 |
| 曲を書き出して使いたい | **Udioは選ばない** | ダウンロードできない |

### サービス別の条件(2026年12月31日時点)

| | Suno | ElevenLabs Music | Google Lyria 4 |
|---|---|---|---|
| 公開・現行モデル | v6 / v6.1系(無料はv6-mini) | Eleven Music | 2026年12月15日公開 |
| 会社で使えるか | 有料会員がダウンロードした曲は商用利用が可能 | **Starter・Creator・Proは個人のみ**。Scaleは従業員10人未満、Businessは50人未満の組織まで。それ以上はEnterprise | 利用する窓口の規約で確認 |
| ダウンロード | Pro 月20曲、Premier 月60曲、Platinum 月120曲 | 無料は不可。有料は月の分数に上限 | 可能 |
| 使えない用途 | 規約で確認 | Business以下では映画・テレビ・ラジオ・大手のゲームに使えない | 規約で確認 |
| 曲の長さ | — | — | 45秒〜5分 |
| AI生成の印 | — | — | 音の中に電子透かし(SynthID)が入る |

「—」は、今回確認した公式情報に記載がなかった項目。

## 実務での使い方

### 料金

**Suno(税別)**

| プラン | 月払い | 年払い(1か月あたり) | 作れる量 | 商用利用 |
|---|---|---|---|---|
| Free | 0ドル | — | 1日50クレジット | 不可 |
| Pro | 10ドル | 8ドル | 月2,500クレジット | 可 |
| Premier | 30ドル | 24ドル | 月1万クレジット | 可 |
| Platinum | 120ドル | 100ドル | 月1.5万クレジット(ほかに映像用2万) | 可 |

ダウンロードの上限は、上限の開始日(2026年9月3日)より前に作った曲にも適用される。使い残しは翌月に持ち越せない。同じ曲の再ダウンロードは数に入らない。

**ElevenLabs(税別)**

| プラン | 月払い | クレジット | 声の複製 |
|---|---|---|---|
| Free | 0ドル | 1万 | 不可(商用利用も不可) |
| Starter | 6ドル(初月1ドル) | 3万 | 簡易版 |
| Creator | 22ドル(初月11ドル) | 12.1万 | 簡易版・高精度版 |
| Pro | 99ドル | 60万 | 簡易版・高精度版 |
| Scale / Business | 299ドル / 990ドル | 180万 / 600万 | 複数人で共有 |

読み上げは1文字1クレジットが基本。日本語の原稿は1分あたり300文字前後が目安なので、10分のナレーション(約3,000文字)なら約3,000クレジットで、作り直しを3回見込んでも約9,000クレジットに収まる。

**注意**: 上の「個人のみ」という条件は音楽(ElevenLabs Music)の規約によるもの。読み上げを会社で使う条件は別の規約なので、分けて確認する。

### ナレーションを作る手順

1. **原稿を耳で聞く文に直す**: 1文を短くし、数字・固有名詞・英略語の読みを決める
2. **声を選ぶ**: ElevenLabsの「Text to Speech」で原稿の冒頭だけを入れ、3つの声で聞き比べる
3. **段落ごとに作る**: 全文を一度に作ると、1か所の読み間違いで全部やり直しになる
4. **読み間違いを直す**: 漢字をひらがなにする、読点で間を作る
5. **原稿を見ながら通して聞く**: 数字・社名・製品名を1つずつ確かめる
6. **記録する**: 使ったサービス・プラン・声の名前・作成日・原稿の版を残す

### コピペで使える例

**原稿を読み上げ用に直す指示(ChatGPT・Gemini・Claudeなどに貼る)**

```
次の原稿を、音声で聞いて理解できるナレーション原稿に直してください。

- 1文は40字以内。「です・ます」で統一する
- 「前述の」「以下の」など、見ないとわからない言葉は言い換える
- 数字・英略語・固有名詞は、直後に(読み:〇〇)を付ける
- 読み方に自信がないものは直さず、最後に「要確認」として一覧にする
- 内容を足したり削ったりしない

原稿:
(ここに貼り付け)
```

**BGMの指示(Sunoなど)**

```
展示会ブースで流すBGM。歌なし、約2分。
明るく落ち着いた雰囲気、テンポは中くらい(100 BPM前後)。
ピアノとアコースティックギターが中心、打楽器は控えめ。
会話の邪魔にならないよう、急な盛り上がりは入れない。
特定の曲やアーティストには似せない。
```

**声を使わせてもらうときの同意書に入れる項目**

```
1. 使う声:(氏名)の録音音声と、それをもとにAIで作る音声
2. 目的:(例)社内研修動画のナレーション
3. 公開する範囲:(例)社内限定
4. 期間:〇年〇月〇日まで
5. 言わせないこと:本人が確認していない意見表明、契約・送金に関する指示
6. 確認:公開前に本人が全文を確認する
7. やめるとき:退職時・本人の申し出があったときは、声のデータを削除する
8. 対価:(有・無と金額)
```

## 注意点・よくある誤解

- **「有料=会社で使える」ではない**: ElevenLabs Musicのように、会社の人数や用途で必要なプランが変わるものがある。契約の前に「誰が・どこで・何に」を規約と照らす
- **無料で作った曲を後から仕事に使わない**: Sunoの無料会員のダウンロードは個人利用に限られる。仕事で使う曲は、有料プランに入ってから作る
- **AIだけで作った曲は、自社の著作物として守れないことがある**: JASRACのガイドライン(2026年3月30日更新)は、簡単な指示でAIが自律的に作った歌詞や曲を著作物に当たらないとし、管理の対象にしていない。社歌やCMソングのように長く使う曲は、人が作る部分を残す
- **声にも保護が広がっている**: 法務省は2026年8月7日公表の指針で、声も肖像と同じく保護の対象になると整理した。東京地裁も9月30日の判決で、声が保護の対象に含まれるとの考えを示している(請求自体は棄却)。経済産業省は不正競争防止法で声や肖像を守る改正を検討中で、10月13日の会合で方向性の案が示された。有名人や声優に似せた声は使わない
- **社長の声をまねた詐欺に備える**: 声だけの指示で送金や情報の開示をしない。電話を切り、登録済みの番号へかけ直す手順を決めておく
- **日本語の読み間違いは残る**: 人名・地名・数字は必ず人が聞いて確かめる
- **曲は差し替えられるようにしておく**: 裁判の結果やサービスの変更に備え、動画の編集データでは音楽を別の層に分けて保存する

## 最初の一歩

社内マニュアルの1ページ(300文字ほど)を選び、上の指示で読み上げ用の原稿に直してから、無料プランで音声にして聞いてみる(無料プランの音声は仕事に使わず、試すだけにとどめる)。

## 関連トピック

- [動画生成AIの基本](video-generation-ai-basics.md)
- [画像生成AIの基本](image-generation-ai-basics.md)
- [生成AIの著作権リスクと実務での注意点](../part04-risk-security/copyright-risks-in-generative-ai.md)
- [リアルタイム音声API(ボイスエージェント構築)の基本](../part09-api-development/realtime-voice-api-basics.md)

## 更新履歴

### 2026-12-31: 「誰が・何に使えるか」を軸に全面改訂し、現行の料金・規約に差し替え
- **内容**: Suno v6系とPlatinum、Google Lyria 4、ElevenLabs Musicの規約(会社の人数による制限)、JASRACのガイドライン、声の保護をめぐる法務省・東京地裁・経済産業省の動きを反映。原稿を直す指示と声の同意書の項目を追加。旧版の「ElevenLabs Musicは商用利用がすべて認められる」という趣旨の説明を訂正
- **出典**: [Suno 料金(公式)](https://suno.com/pricing), [Suno ダウンロードと規約のFAQ(公式)](https://help.suno.com/en/articles/13614785), [ElevenLabs 料金(公式)](https://elevenlabs.io/pricing), [ElevenLabs Music Terms(公式、2026年10月9日更新)](https://elevenlabs.io/music-terms), [Google「Lyria 4」(公式)](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/), [Mubert(Lyria 4のAPI料金)](https://mubert.com/blog/google-lyria-4-music-model-gemini-api-price), [JASRAC「AIを利用した作品の取り扱い(ガイドライン)」](https://www.jasrac.or.jp/aboutus/ai/pdf/ai-guideline.pdf), [The Music Tech(Sunoの訴訟一覧)](https://themusic.tech/news/suno-lawsuits-every-case-2026), [LOOP(Udioの状況、2026年10月12日)](https://music.loop.fans/ai/what-happened-to-udio), [伊藤海法律事務所(声の保護)](https://kai-law.jp/news/unfair-competition-act-amendment-voice/), [NHK(経済産業省の検討)](https://news.web.nhk/newsweb/na/nd-20261018de61309)

### 2026-09-05: Udioのダウンロード停止長期化・Suno新ダウンロード上限・GEMA勝訴・Sony新訴訟・Lyria/ElevenLabs Musicの新規参入を反映
- **内容**: 「仕組み・背景」の著作権訴訟タイムラインを全面更新。Udioが2025年10月末から
  全プランでダウンロード機能を停止したまま2026年9月時点でも復旧していないこと、
  ソニーがUdioに対し対象30,117曲・請求額最大45億ドルの新訴訟(2026年7月20日)を
  起こしたこと、ドイツGEMAがSunoに勝訴した欧州初の判決(2026年7月31日、ミュンヘン地裁)、
  米国音楽家組合(AFM)の修正訴状(2026年7月)を追記。Sunoのダウンロード上限・新ToS
  (2026年9月3日施行)を「実務での使い方」「注意点」に反映。GoogleのLyria 3.5
  (Gemini/AI Studio/Flow/Vidsに統合、2026年9月4日)とElevenLabs Music v2
  (ライセンス済みデータのみで学習、2026年5月)を新規ツールとして追加し、
  「使いどころ・使い分け」「ツール横断の対応付け」を再構成した
- **出典**: [Sony Music Files New Lawsuit(MBW)](https://www.musicbusinessworldwide.com/sony-music-files-new-lawsuit-against-ai-platform-udio-asserting-over-30000-sound-recordings-a-judge-barred-it-from-adding-to-its-original-case/) / [Sony sues Udio again(Variety)](https://variety.com/2026/music/news/sony-music-new-lawsuit-udio-ai-music-generator-1236817746/) / [Munich Court Rules GEMA v Suno(Bird & Bird)](https://www.twobirds.com/en/insights/2026/germany/munich-district-court-rules-on-ai-generated-music-gema-v-suno) / [AFM amended lawsuit(MBW)](https://www.musicbusinessworldwide.com/us-musicians-union-files-amended-lawsuit-against-universal-and-warner-over-suno-and-udio-ai-deals/) / [Udio downloads disabled(Digital Music News)](https://www.digitalmusicnews.com/2025/10/31/udio-downloads-disabled-umg-deal/) / [Suno download limits FAQ](https://help.suno.com/en/articles/13614785) / [Where's V6?(MBW)](https://www.musicbusinessworldwide.com/wheres-v6/) / [ElevenLabs Music v2](https://elevenlabs.io/blog/introducing-music-v2) / [Lyria 3 in Gemini app(Google Blog)](https://blog.google/innovation-and-ai/products/gemini-app/lyria-3/) / [Lyria 3.5 pricing/access(FindSkill)](https://findskill.ai/blog/google-lyria-3-pro-ai-music-gemini/)

### 2026-07-27: 著作権訴訟の進展とSuno/ElevenLabsの新機能を反映
- **内容**: 「仕組み・背景」「使いどころ・使い分け」「注意点」を最新化。UdioがUMG・ワーナー・
  Merlin・Kobaltと和解し生成物のダウンロード不可な会員制プラットフォームへ移行予定であること、
  SunoはUMG・ソニーと訴訟継続中(対象曲が約61,000曲に拡大、2026年7月にフェアユースを
  争うサマリージャッジメント審理)であること、米国音楽家組合(AFM)がレーベル側を
  提訴した経緯を追記。あわせてSuno v5.5(Voices/Custom models/My Taste)や
  ElevenLabsのStudio 3.0・Agents・Dubbing v2・Lipsync Video Synthesisなど
  2026年前半の新機能を反映した
- **出典**: [Suno faces verdicts in Munich and Boston(TechTimes)](https://www.techtimes.com/articles/320139/20260710/ai-music-training-hits-two-courts-july-suno-faces-verdicts-munich-boston.htm) / [UMG-Udio Deal FAQ(Billboard)](https://www.billboard.com/pro/umg-udio-ai-deal-faq-artist-payments-user-downloads-lawsuit/) / [Musicians union sues UMG and Warner(MBW)](https://www.musicbusinessworldwide.com/musicians-union-sues-umg-and-warner-music-alleging-member-recordings-were-licensed-to-suno-and-udio-without-compensation-or-credit/) / [Suno v5.5 blog](https://suno.com/blog/v5-5) / [ElevenLabs News July 2026](https://blog.mean.ceo/elevenlabs-news-july-2026/)

### 2026-07-06: 初版執筆
- **内容**: 音楽生成AI(Suno・Udio)と音声合成・音声クローンAI(ElevenLabs)の違い、
  各ツールの2026年7月時点の料金プラン・機能比較表、社内研修ナレーション・広告BGM・
  多言語吹き替えといった業務での使いどころ、著作権(RIAA訴訟の現況)・
  音声なりすまし詐欺の注意点をまとめた
- **出典**: [Suno Pricing](https://suno.com/pricing) / [Udio Pricing解説(eesel AI)](https://www.eesel.ai/blog/udio-pricing) / [ElevenLabs Pricing解説(BIGVU)](https://bigvu.tv/blog/elevenlabs-pricing-2026-plan-worth/) / [Suno review 2026(eesel AI, RIAA訴訟の経緯)](https://www.eesel.ai/blog/suno-review) / [ElevenLabs Prohibited Use Policy](https://elevenlabs.io/use-policy) / [ディープフェイク音声詐欺の事例(PSI CyberSecurity Insight)](https://www.psi.co.jp/topics/2026/nl_20260225_1.html) / [Suno AIの日本語対応](https://n1-inc.co.jp/suno-ai-nihongo/)
