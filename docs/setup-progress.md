# 立ち上げの進み具合（こうぐラボ / kougu-lab）

最終更新: 2026-12-01

## できたこと
- [x] site-template から sites/kougu-lab を作成、npm install
- [x] src/lib/config.mjs: サイト名「こうぐラボ」、tagline・description・genre・url（https://kougu-lab.github.io、base は空）、owner（こうぐラボ編集部・個人運営・ouchicloudlab@gmail.com・2026年12月開設）、カテゴリ4つ（impact-drill / saw-cutting / sander-polish / battery-series、intro は各380〜450字・2段落）。amazonTag は空のまま
- [x] docs/editorial-policy.md: 読者像・評価軸6つ・数字の前提・必須要素（安全の節）・書かないこと・紹介料率
- [x] 固定ページ: about.md に「1台目の総額とバッテリーの使い回しで比べる理由」「安全に関する情報」、disclaimer.md に「電動工具の安全な使用」「充電式工具のバッテリー」を加筆
- [x] scripts/topics.txt: 27本（うち3本は [done]、残り24本）
- [x] Amazon 商品確認 16件（ASIN確認済み16件、記事で使用14件、不採用1件）→ docs/product-verification.md
- [x] メーカー公式で仕様確認（マキタ TD173D/TD111D/MTD002D/DF333D/18V電池/ライトバッテリ、HiKOKI WH36DD/FWH18DA/FDS18DA/WHP12DB/BSL36B18X/BSL1820M/UC18DA）
- [x] 記事3本（npm run build 成功、本文はいずれも5,000字以上）
  1. impact-driver-osusume（インパクトドライバーおすすめ比較・6機種）6,463字
  2. impact-driver-drill-driver-chigai（インパクトとドリルドライバーの違い）5,105字
  3. battery-series-erabikata（バッテリー互換とシリーズの選び方）5,930字
- [x] 紹介料率: 料率表の「工具・機械」4.0%（パンくず DIY・工具・ガーデン › 電動工具・エア工具）

## 未確認事項・注意
- 紹介料率: 一部商品ページのタイトル末尾の分類名がパンくずと違う（WH36DD「門扉・ゲート」、DS18DD「楽器・音響機器」、BSL36B18X「家電＆カメラ」、WHP12DB「ハンマードリル」）。実際の計上カテゴリは注文レポートで確認する
- 価格はブラックフライデー期間中（FWH18DA・FDS18DA・WH36DD・BSL36B18X・UC18DA はセール表示あり）。セール終了後に価格を再確認し、記事の価格・総額・図版の数字を更新する
- 第三者販売元の出品: TD173DZ・TD111DSHXB・DF333DZ・BL1860B・DC18RF（価格変動・在庫切れが起きやすい）
- HiKOKI WH36DD(XPLSZ) は Amazon 限定セットで、付属電池の型番・容量を公式で確認できていない（記事では「購入前に商品ページで確認」と記載）
- FWH18DA のコーススレッド対応長さは公式で確認できず（記事では「—」とし注記）
- HiKOKI の騒音値は WHP12DB（70dB、メーカー調べ）以外は未公表。マキタ機の騒音値も未確認
- HiKOKI 互換一覧の PDF（compatible.pdf）は未取得（各製品ページの「使用可能蓄電池」欄で互換を確認した）
- カテゴリ saw-cutting は2本、sander-polish は1本。審査前に各3本以上が目標
- 保護具（山本光学 SN-770・3M 8205-DS2）の仕様はメーカー公式で未確認（記事では Amazon 商品名の表記として記載）
- HiKOKI マルチボルトの18V非対応製品の一覧（compatible.pdf）は未取得。記事では「一部の18V製品を除く」と記載
- HiKOKI FC6MA3 のコード長: 公式5m／Amazon商品名2.5mで食い違い（記事に両方記載）
- マキタ MDF003DSX は公式で「在庫僅少品」
- 京セラ BID-1805 は型番の食い違いで不採用。京セラ・パナソニックのシリーズ互換は未調査
- public/favicon.svg・styles.css の色はテンプレートのまま

## 2026-12-01 第2弾の分担
- レビュー（docs/review-2026-12-01.md）の指摘はすべて修正済み
- 執筆済み（この担当、build 成功）: 候補1 marunoko-osusume（丸ノコおすすめ比較）/ 候補5 marunoko-anzen-tsukaikata（丸ノコの安全な使い方と必要なもの）/ 候補2 sander-osusume（電動サンダーおすすめ比較）/ 候補4 drill-driver-osusume（ドリルドライバーおすすめ比較）。ASIN は第2弾で19件確認（記事使用18件）し product-verification.md に追記
- カテゴリ別の本数: impact-drill 3 / saw-cutting 2 / sander-polish 1 / battery-series 1
- 別の社員が担当: 候補3 マキタとHiKOKIどっち / 候補6 静音インパクト比較 / 候補7 ジグソー比較

## 次に書く7本の候補（優先順）
1. 丸ノコおすすめ比較（DIY・充電式とコード式、刃径・切込み深さ・1台目の総額）→ saw-cutting
2. 電動サンダーおすすめ比較（オービタル／ランダムオービット、集じん）→ sander-polish
3. マキタとHiKOKIどっちを選ぶ（DIY 18V、シリーズ・総額・工具の幅）→ battery-series
4. ドリルドライバーおすすめ比較（10.8V／18V、クラッチ・チャック・穴あけ能力）→ impact-drill
5. 丸ノコの安全な使い方と必要なもの（キックバック・保護具・クランプ）→ saw-cutting
6. マンションで使える静音インパクトドライバー比較（WHP12DB・WHP18DA・マキタのソフトインパクト等、メーカー公表dB）→ impact-drill
7. ジグソーおすすめ比較（曲線切り、DIY）→ saw-cutting

## 公開前に社長がやること
- GitHub リポジトリ作成・Pages 設定（README ⑤）
- Amazon アソシエイトにサイト追加・トラッキングID作成 → config.mjs の affiliate.amazonTag に記入（README ⑦）

## 2026-12-01 第3弾（候補3・6・7、別の社員が担当）
- 執筆済み（build 成功・⚠️なし）:
  - makita-hikoki-dochira（マキタとHiKOKIどっち、battery-series）本文 約7,200字
  - seion-impact-driver（マンション向け静音インパクト比較、impact-drill）本文 約6,900字
  - jigsaw-osusume（ジグソーおすすめ比較、saw-cutting）本文 約6,850字
- ASIN: 新規に12件を確認（確認済み10件・search 1件〈JV184DZK、カートなし〉・不採用1件〈FCJ65V3、新品なし〉）。既存の確認済み ASIN を13件再利用。結果と公式スペックの出どころは product-verification.md の「第3弾」に追記
- カテゴリ別の本数: impact-drill 4 / saw-cutting 3 / sander-polish 1 / battery-series 2
- scripts/topics.txt の該当3行に [done] を付けた
- 未確認・注意:
  - 騒音値は公式の公表値のみ（WHP12DB・WHP18DA 70dB、TS141D 約77dB、TS131D 約75dB）。測定条件は公式ページに記載がなく、メーカー間の単純比較はできない旨を記事に書いた。通常インパクト・ジグソーの騒音値は未公表
  - TS141D・JV101D の1充電作業量は電池条件が公式に明記されていない（記事では条件を公式で確認するよう注記）
  - CJ18DA(NN) の Amazon 販売元表示が2通り（Amazon.co.jp／shaora）。記事では販売元に触れていない
  - HiKOKI の「初回修理保証(1年間)」（Amazon 商品名の表記）の条件は未確認
  - HiKOKI DIY の互換一覧 PDF（/products/diy/compartible/compatible.pdf）の所在を見つけたが未読。マルチボルトは引き続き「一部の18V製品を除く」と記載
  - 価格はブラックフライデー期間中（WHP18DA(NN)・CJ90VST2・CJ18DA(NN) ほか HiKOKI 品はセール表示）。セール終了後に再確認が必要
