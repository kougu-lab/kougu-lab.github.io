# 読みやすさの部品 導入の進み具合（こうぐラボ・2026-12-01）

試作（承認済み）: desk-lab/src/content/articles/standing-desk-comparison.md
やること: quickPicks / flow（比較記事）/ :::note・point・details・warning・check / 長い段落の分割 / updated: 2026-12-01
1本ごとに `npm run build` で ⚠️ なしを確認してから追記する。

| # | 記事 | 状態 | flow | メモ |
|---|---|---|---|---|
| 1 | battery-series-erabikata | 完了・ビルド⚠️なし | あり（2問） | 結論の1つ（セット品）は商品カードにないためボタンなし |
| 2 | drill-driver-osusume | 完了・ビルド⚠️なし | あり（3問） | 2台目の試算表は価格の留保（セール中）を含むため折りたたまず |
| 3 | impact-driver-drill-driver-chigai | 完了・ビルド⚠️なし | あり（2問） | quickPicks の2行は工具の種類（name）で、商品ボタンなし |
| 4 | impact-driver-osusume | 完了・ビルド⚠️なし | あり（3問） | 騒音の節は :::note（公表値のみ）で囲んだ |
| 5 | jigsaw-osusume | 完了・ビルド⚠️なし | あり（2問・電池シリーズは3択） | 総額の計算式を :::details に |
| 6 | makita-hikoki-dochira | 完了・ビルド⚠️なし | あり（3問） | 「この差をどう読むか」の前提は折りたたまず :::note に |
| 7 | marunoko-anzen-tsukaikata | 完了・ビルド⚠️なし | なし（使い方ガイドで、選ぶ記事ではないため） | quickPicks は保護具2行。キックバック表・手順・刃の点検・保管を :::warning、作業前チェック表を :::check |
| 8 | marunoko-osusume | 完了・ビルド⚠️なし | あり（2問・電池は3択） | 安全の節の箇条書きを :::warning に |
| 9 | sander-osusume | 完了・ビルド⚠️なし | あり（最大3問・電池は3択） | 作業別の粒度表を :::details に |
| 10 | seion-impact-driver | 完了・ビルド⚠️なし | あり（2問・電池は3択） | 騒音の前提を :::note、従来電池の注記を :::point、計算式を :::details に |

全10本完了（2026-12-01）。最終の `npm run build` で ⚠️ なし。commit/push は未実施（社長レビュー待ち）。
