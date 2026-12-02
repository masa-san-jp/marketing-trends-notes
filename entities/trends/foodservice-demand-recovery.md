---
id: trend/foodservice-demand-recovery
uri: urn:mtn:trend/foodservice-demand-recovery
type: trend
kind: demand-shift
stage: growing
market: food-beverage
geo: japan
label_ja: 外食・飲食サービス需要の回復
label_en: Recovery of foodservice demand
authority:
  wikidata: null
  none_reason: "「外食・飲食サービス需要の回復」「foodservice demand recovery Japan」で検索したが、この日本の飲食サービス需要の変化そのもののWikidata項目は確認できない（2026-08-11検索実施）"
time:
  start: "2022~"
  end: ".."
  display: "コロナ禍後に飲食店・飲食サービス業が上昇し、フード・ビジネス全体が3年連続で上昇した局面"
naming:
  self_identified: false
  named_by: null
  named_when: null
  original_label: 飲食店・飲食サービス業の回復と単価上昇
  note: "「外食・飲食サービス需要の回復」は、経済産業省のフード・ビジネス指数分析を要約する記述的なラベル"
freshness:
  valid_as_of: "2026-12-02"
  recheck_by: "2027-03-02"
evidence:
  - {field: kind, source: "https://www.meti.go.jp/statistics/toppage/report/archive/kako/20250722_1.html", certainty: independent, retrieved: primary, as_of: "2024", tense: completed}
  - {field: stage, source: "https://www.meti.go.jp/statistics/toppage/report/archive/kako/20250722_1.html", certainty: independent, retrieved: primary, as_of: "2022-2024", tense: completed}
  - {field: time, source: "https://www.meti.go.jp/statistics/toppage/report/archive/kako/20250722_1.html", certainty: independent, retrieved: primary, as_of: "2022-2024", tense: completed}
  - {field: prediction, source: "https://www.meti.go.jp/statistics/toppage/report/archive/kako/20260527_1.html", certainty: independent, retrieved: primary, as_of: "2025", tense: completed}
  - {field: current-status, source: "https://www.fuji-keizai.co.jp/press/detail.html?cid=25077&la=ja&la=ja", certainty: vendor, retrieved: primary, as_of: "2025", tense: intended}
  - {field: current-status, source: "https://www.fuji-keizai.co.jp/press/detail.html?cid=26089&la=ja&la=en", certainty: vendor, retrieved: primary, as_of: "2026", tense: intended}
predictions:
  - {claim: "2025年のフード・ビジネス指数が2024年の96.3を下回らない", by: "2027-12", resolved: "2026-08-12", outcome: miss}
  - {claim: "富士経済の予測どおり、2026年の外食産業国内市場規模が2019年実績（26兆2,687億円）を上回る", by: "2027-06", resolved: null, outcome: null}
channel_scope:
  status: not-applicable
  note: >-
    店舗、テイクアウト、配達、予約、外食モール、インバウンド、ファーストフード、レストラン、居酒屋など複数の接点がある。業態別の来店・注文経路の因果は未確認である。
channels: []
relations: []
sources:
  - https://www.meti.go.jp/statistics/toppage/report/archive/kako/20250722_1.html
  - https://www.meti.go.jp/statistics/toppage/report/archive/kako/20260527_1.html
  - https://www.fuji-keizai.co.jp/press/detail.html?cid=26089&la=ja&la=en
status: verified
updated: 2026-12-02
---

# 外食・飲食サービス需要の回復

## 見出している未来（何に向かって動いているか）

外食産業の市場規模は、コロナ禍前の水準を2026年に上回るとの見通しが示されている。富士経済
「外食産業マーケティング便覧2025 総市場分析編」（2025年2〜7月に13カテゴリー118業態を
調査）は、2025年の外食産業国内市場が35兆7,116億円の見込みで、コロナ禍前の2019年の規模
（26兆2,687億円、既存の足元の根拠参照）に近づき、「2026年には上回る」と予測している。
背景として、インバウンド需要の高さとアイドルタイム（客足の少ない時間帯）の需要開拓が挙げ
られている。

これは富士経済という市場調査会社自身の予測であり（`vendor`）、既存の足元の根拠にある
フード・ビジネス指数（FBI、経済産業省の独立集計）とは異なる調査・定義に基づく。FBIは
2025年に94.1へ低下（4年ぶりの低下、predictions参照）しており、富士経済の楽観的な予測と
経産省の実績指数の間には方向性の違いがある点に注意が必要である。

2026年12月2日、富士経済の2026年8月19日付プレスリリース「外食産業の国内市場を調査」
（「外食産業マーケティング便覧 2026 総市場分析編」、2026年4月から2回調査、13カテゴリー117業態、
https://www.fuji-keizai.co.jp/press/detail.html?cid=26089&la=ja&la=en ）を実読した。2025年の外食産業
国内市場は35兆7,487億円（前年比3.5％増）で、前年版の見込35兆7,116億円から改められている。2026年は
36兆4,582億円（前年比2.0％増）の見込で、新型コロナ流行前の2019年の規模を上回るとみている。要因として
食材価格・人件費上昇を受けた価格転嫁を挙げる一方、景況感の悪化で西洋料理やアジア・エスニック料理が
伸び悩んだこと、2025年11月以降の中国政府による渡航自粛の呼びかけや中東情勢による主要ハブ空港の利用制限で
中国・ヨーロッパからのインバウンド需要の減少が懸念されることも記している（いずれも富士経済調べ・vendor）。

## 足元の根拠（完了した事実）

飲食店・飲食サービス業を含むフード・ビジネスが、コロナ禍の落ち込みから回復した後の高水準にある。経済産業省の2025年分析では、フード・ビジネス指数（FBI）は94.1で前年比2.3％低下し、4年ぶりの低下となった。2024年の96.3を下回ったため、「2025年も96.3以上」という予測はmissと判定した。一方、飲食店・飲食サービス業は上昇しており、食料品流通業・食料品工業の低下と動きが分かれている。

2026年12月2日、経済産業省の2025年分析（https://www.meti.go.jp/statistics/toppage/report/archive/kako/20260527_1.html ）を実読した。FBIは94.1・前年比2.3％低下で4年ぶりの低下。飲食店、飲食サービス業は前年比3.2％上昇で4年連続の上昇となり、コロナ禍前の2019年以来初めて指数値が100を超えた。一方、食料品流通業は前年比7.0％低下（7年連続の低下、2.7ポイントの低下寄与）、食料品工業は0.7％低下（2年ぶりの低下）で、小売業の減少要因として節約志向による買上点数の減少が挙げられている。2024年分析（https://www.meti.go.jp/statistics/toppage/report/archive/kako/20250722_1.html ）では、FBIは96.3・前年比0.3％上昇で3年連続の上昇、飲食店、飲食サービス業は3.5％上昇で、「食堂、レストラン、専門店」2.6、「パブレストラン、居酒屋」0.5、「ファーストフード店」0.3の各％ポイントの上昇寄与だった。持ち帰り・配達の飲食サービス業は2022年以降低下が続いている。

分析では、食堂・レストラン・専門店、パブ・居酒屋、ファーストフードなど業態による寄与が異なり、インバウンド需要や物価上昇も影響している。指数上昇を実質的な来店者数の増加や全業態の繁盛と同一視しない。

## kind と stage の判定

**kind: demand-shift とした。** 変化しているのは飲食サービスの活動指数と売上・需要の結果であり、特定店舗の広告施策ではない。

**stage: growing とした。** 2022年以降の回復を経て、2024年までFBIが3年連続で上昇したためである。ただし、価格上昇と客数の寄与、業態・地域差が残るため、実利用が一方向に増えたとは判定しない。

## 時間

同じ分析で回復と2024年の上昇が確認できる2022年以降を `2022~` とした。終点は `..`（継続中）。

## チャネルと伝播

店舗、テイクアウト、配達、予約、外食モール、インバウンド、ファーストフード、レストラン、居酒屋など複数の接点がある。業態別の来店・注文経路の因果は未確認である。

## 反証（これが偽なら何が観測されるか）

- 次回の同じ指数でFBIが低下し、飲食店・飲食サービス業も複数業態で下落する
- 指数上昇が物価・客単価だけで、来店者数、注文数、稼働店舗が増えていないと分かる
- インバウンドや一部業態を除くと、外食・飲食サービスの回復が再現されない

## 未着手

- 2026-12-02 再確認: 経済産業省の2025年分析 https://www.meti.go.jp/statistics/toppage/report/archive/kako/20260527_1.html と2024年分析 https://www.meti.go.jp/statistics/toppage/report/archive/kako/20250722_1.html を WebFetch で開いて読めた（11-17 時点のWAFによる未確認はこれで解消）。原文どおりだった数字は、2025年FBI 94.1（前年比2.3％低下、4年ぶりの低下）、2024年FBI 96.3（前年比0.3％上昇、3年連続の上昇）。新たに記録したのは、2025年の飲食店、飲食サービス業 3.2％上昇（4年連続、2019年以来初の100超え）、食料品流通業 7.0％低下・食料品工業 0.7％低下、2024年の業態別寄与（食堂・レストラン・専門店2.6、パブレストラン・居酒屋0.5、ファーストフード0.3ポイント）。富士経済 https://www.fuji-keizai.co.jp/press/detail.html?cid=25077&la=ja&la=ja （読めた）は2025年見込35兆7,116億円（2024年比3.5％増）・2026年に2019年規模超えの見通しが原文どおり。新しい版 https://www.fuji-keizai.co.jp/press/detail.html?cid=26089&la=ja&la=en （読めた、2026年8月19日）で2025年35兆7,487億円（3.5％増）、2026年見込36兆4,582億円（2.0％増）を記録した。未確認のまま残るのは、2019年の外食産業国内市場26兆2,687億円（cid=25077・26089 とも本文テキストに金額がなく、図は画像で読めない）、経産省の2025年分析ページでの業態別寄与・インバウンドへの言及（ページ本文に記載が見つからない）、両ページの公表日（本文に記載なし、URL上の日付のみ）、FBIと富士経済の乖離の理由
- 2026年9月20日、富士経済のプレスリリースを実読して見出している未来を追記した。FBI（経産省・独立集計）が2025年に低下した一方、富士経済（vendor・別定義）は2025年拡大・2026年コロナ前超えを予測しており、両者の乖離の理由（対象範囲・算出方法の違い）はまだ確認できていない
- 2026年11月17日、再検証を試みたが未確認が残る。経産省の2025年分析（https://www.meti.go.jp/statistics/toppage/report/archive/kako/20260527_1.html）はWAFで取得できず、Internet Archiveにも保存がなく未確認。2024年分析（.../20250722_1.html）もWAFで直接取得できず、保存版は見出しの「３年連続の上昇」しか読めず、96.3の数値は今回読めていない（未確認）。富士経済（cid=25077）は開いて確認済みで、2025年の外食産業国内市場35兆7,116億円（2024年比3.5％増）、2026年は2019年の規模を上回る見込み、は変わらない。このため freshness は更新していない
- 客数、客単価、店舗数、業態、地域、価格要因を分解する
- 店舗、テイクアウト、配達、予約、外食ECの利用経路を同じ期間で比較する
- 2025年の指数で予測を答え合わせし、94.1（96.3未満）のmissを記録した
