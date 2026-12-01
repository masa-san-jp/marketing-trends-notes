---
as_of: 2026-08-10
depends_on: []
---

# 被覆マップ — いま何が埋まっていて、何が空か

俯瞰を持つというのは「全部知っている」ことではなく、**どこが空かを常に見えるようにしておく**こと。
下の表は `python3 tools/build_graph.py` が生成する。**手で書き換えない**（書き換えても次の生成で消える）。

軸は **trend × カテゴリ（12バケット）× 開始年**。カテゴリの定義は `config/markets.yaml` が正本で、
受け入れ条件の閾値も同じファイルに置いてある（issue #1 と対応）。

<!-- generated:coverage:start -->
データの最新日: 2026-12-02 — `python3 tools/build_graph.py` が生成（手で書き換えない）

trend **65** 件（stub 0件は不算入）／内訳 {'draft': 6, 'stub': 0, 'verified': 59}

| カテゴリ | 1993 | 1995 | 2004 | 2005 | 2007 | 2010 | 2014 | 2015 | 2016 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | 年代不明 | 計 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| consumer-goods（消費財・日用品） | 1 |  |  | 1 |  |  |  |  |  |  |  | 2 |  | 1 |  | 1 |  |  |  | 6 |
| retail-commerce（小売・EC） |  |  |  |  |  |  |  |  |  |  |  | 2 |  | 4 | 1 |  |  |  |  | 7 |
| entertainment-content（エンタメ・コンテンツ） |  |  |  |  |  |  | 1 |  | 1 |  |  | 2 |  |  | 1 |  |  |  |  | 5 |
| creator-economy（クリエイターエコノミー） |  |  |  |  |  |  |  |  |  |  |  |  | 1 |  | 1 | 1 |  |  |  | 3 |
| saas-b2b（SaaS・B2B） |  |  |  |  |  |  |  |  |  |  | 1 | 1 |  | 2 |  | 1 |  |  |  | 5 |
| food-beverage（食品・飲料・外食） |  |  |  |  |  |  |  |  |  |  | 1 | 1 |  | 1 | 1 |  |  |  |  | 4 |
| fashion-beauty（ファッション・美容） |  |  |  |  |  |  |  |  |  |  |  | 1 |  |  |  |  | 1 |  |  | 2 |
| health-wellness（ヘルスケア・ウェルネス） |  |  |  |  |  |  |  | 1 |  |  |  | 1 |  | 3 |  | 3 |  |  |  | 8 |
| gaming（ゲーム） |  |  |  |  |  |  |  |  |  |  |  | 1 |  | 1 |  |  |  |  |  | 2 |
| finance（金融） |  |  |  |  |  | 1 |  |  |  |  |  | 1 |  |  | 2 |  |  |  |  | 4 |
| education（教育） |  |  |  |  |  |  |  |  |  |  | 1 |  |  | 1 | 1 | 1 |  |  |  | 4 |
| cross-category（カテゴリ横断） |  | 1 | 1 |  | 1 |  |  |  |  | 1 | 1 | 2 | 1 | 1 | 1 |  | 3 | 2 |  | 15 |

**鮮度切れ**（recheck_by < 2026-12-02）: trend/ai-visual-trust-expectation, trend/algorithmic-trust-erosion, trend/b2b-ecommerce-expansion, trend/calm-minimalism-mood, trend/cosmetics-overseas-expansion, trend/creator-ad-disclosure, trend/cross-border-ecommerce-expansion, trend/digital-disengagement-intention, trend/digital-salary-payment, trend/fertility-treatment-insurance-access, trend/foodservice-demand-recovery, trend/foodtech-alternative-protein, trend/japan-btoc-ec-expansion, trend/japanese-music-overseas-expansion, trend/online-game-spending-protection, trend/online-marketplace-transparency, trend/online-medical-consultation-adoption, trend/online-news-platform-dependence, trend/recurrent-education-institutionalization, trend/service-ecommerce-expansion, trend/specificity-over-relatability-expectation, trend/sustainable-fashion-behavior

**調査したが該当が無かった**（空欄との区別。`tools/record_searched.py` の記録）:
- entertainment-content: 2020年以降の日本における短尺動画と長尺動画の視聴時間・利用率を形式別に分解した独立調査（総務省・政府統計・研究論文を確認）（2026-08-25・aiko-pr／出典 3本）

**探されたが無かった語**（需要のシグナル。多い順）:

- 資産形成 — 1回

探された当時は無く、いまは入っている語: デジタルデトックス, 本物, 貯蓄, 静け

受け入れ条件の達成度:

- trend_total: 65/60（stub 0件は不算入）
- vendor_only_ratio: 0.00（上限 0.2）
- primary_read_ratio: 1.00（下限 0.3・原典を実読した根拠を持つ trend）
- independent_ratio: 1.00（下限 0.5・independent / attested / measured の根拠を持つ trend）
- per_category_min: 12/12 カテゴリが 2件以上
- stale_ratio: 0.34（上限 0.15・as_of=2026-12-02 時点）
- practice_linked: 60/61 の practice が responds_to を持つ（下限比率 0.5）
- resolved_predictions: 8/5 件の予測が答え合わせ済み
- forward_stated_ratio: 1.00（下限 1.0・第一節とpredictionsを持つtrend）
- intended_evidence_ratio: 0.92（下限 0.3・tense: intendedの根拠を持つtrend）

チャネル軸の移行状態:
- mapped: 1件
- not-applicable: 64件
- unresolved: 0件

受け入れ条件: **未達**
- stale_ratio: actual=0.3384615384615385 <= threshold=0.15

関係を持たない trend: trend/ai-visual-trust-expectation, trend/algorithmic-trust-erosion, trend/calm-minimalism-mood, trend/digital-disengagement-intention, trend/specificity-over-relatability-expectation
<!-- generated:coverage:end -->

## 空欄の読み方

- 空欄は「重要でない」ではなく **まだ手が届いていない**。
- 「調査したが、このカテゴリに該当するトレンドは無い」と判明したら、空欄のままにせず記録する。

  ```bash
  python3 tools/record_searched.py --market <カテゴリ> --geo <地理> \
      --scope "何を、どの範囲で探したか" --source <当たった出典URL>
  ```

  記録したカテゴリは計の欄が `0（調査済 n）` になり、表の下に何を探したかが出る。
  **未着手（ただの 0）と調査済みの 0 は別物**——調べ終わったところを何度も調べ直さないための区別。
  この記録は「次の調査をしなくてよい理由」になるので、`scope` が空の行と語彙外のカテゴリは検証が落とす。
- **鮮度切れ**の行は、載っているが再検証期限を過ぎたもの。件数が増えたら新規より先に再検証する。

## 体系の食い違い・偏り（生成物）

`python3 tools/audit.py` の出力。**壊れてはいないが噛み合っていない**ところを機械が指す。
形式の検証（`build_graph.py --check`）と違って commit は止めない——次に何を調べるかの材料として出す。

<!-- generated:audit:start -->
**鮮度切れ**
- AI表現に人間的文脈と倫理的信頼を求める視線（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- おすすめ表示・アルゴリズムへの不信感の高まり（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- 静けさ・簡素さを求める気分の高まり（Pantone Color of the Year 2026）（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- クリエイター広告表示の可視化（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- デジタル利用からの距離を求める意識と実践のギャップ（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- 賃金デジタル払いの制度化（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- 不妊治療の保険アクセス拡大（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- フードテックによる新たなたんぱく質源の事業化（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- 日本音楽の海外収入・売上の可視化（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- オンライン診療の制度対応と利用拡大（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- オンラインニュースプラットフォーム依存の可視化（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- リカレント教育の社会実装（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- 「共感できる」一般性より具体性・個別性を求める視線（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- サステナブルファッションへの関心・循環行動（emerging）の再検証期限 2026-11-22 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- BtoB電子商取引の拡大（growing）の再検証期限 2026-11-11 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- 日本化粧品の海外展開・高付加価値化（growing）の再検証期限 2026-11-11 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- 越境ECの拡大（growing）の再検証期限 2026-11-11 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- 外食・飲食サービス需要の回復（growing）の再検証期限 2026-11-11 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- 国内BtoC-ECの拡大（growing）の再検証期限 2026-11-11 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- オンラインゲーム課金・未成年者保護の運用強化（growing）の再検証期限 2026-11-11 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- オンラインモール取引透明化の制度化（growing）の再検証期限 2026-11-11 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす
- サービスECの拡大（growing）の再検証期限 2026-11-11 を過ぎている。実データで確かめて valid_as_of を更新するか、stage を動かす

**未来向きの未着手**
- AI表現に人間的文脈と倫理的信頼を求める視線 に応答する practice が無い。打ち手に落ちていない（判断材料として未完成）
- おすすめ表示・アルゴリズムへの不信感の高まり に応答する practice が無い。打ち手に落ちていない（判断材料として未完成）
- 静けさ・簡素さを求める気分の高まり（Pantone Color of the Year 2026） に応答する practice が無い。打ち手に落ちていない（判断材料として未完成）
- デジタル利用からの距離を求める意識と実践のギャップ に応答する practice が無い。打ち手に落ちていない（判断材料として未完成）
- 「共感できる」一般性より具体性・個別性を求める視線 に応答する practice が無い。打ち手に落ちていない（判断材料として未完成）
- BtoB電子商取引の拡大 の「見出している未来」が未着手（**未確認**: のみ）。層0の出典を探して書く
- 介護サービス利用の拡大 の「見出している未来」が未着手（**未確認**: のみ）。層0の出典を探して書く
- クリエイター広告表示の可視化 の「見出している未来」が未着手（**未確認**: のみ）。層0の出典を探して書く
- 不妊治療の保険アクセス拡大 の「見出している未来」が未着手（**未確認**: のみ）。層0の出典を探して書く
- 国内BtoC-ECの拡大 の「見出している未来」が未着手（**未確認**: のみ）。層0の出典を探して書く
- BtoB電子商取引の拡大 に tense: intended の根拠が無い。層0から意向・期待の出典を探す
- 介護サービス利用の拡大 に tense: intended の根拠が無い。層0から意向・期待の出典を探す
- クリエイター広告表示の可視化 に tense: intended の根拠が無い。層0から意向・期待の出典を探す
- 不妊治療の保険アクセス拡大 に tense: intended の根拠が無い。層0から意向・期待の出典を探す
- 国内BtoC-ECの拡大 に tense: intended の根拠が無い。層0から意向・期待の出典を探す
<!-- generated:audit:end -->

## 需要から決める（探されたが無かった語）

生成ブロックの中に「探されたが無かった語」が出る。これは他の人格が `--search` で探して空振りした記録
（`data/queries.jsonl`）で、**需要のシグナル**として使う。回数が多い語は、被覆の空欄より先に埋める。

これが系を閉じるための線: 探される → 記録される → 表に出る → 埋める → 次は当たる。
記録が無ければ「書く→読まれる→何も返らない」の一方通行になる。

## 埋める順番（当面）

1. **利用者の判断に直接関係するカテゴリ**から。判断材料にならないトレンドは後回しでよい
   （このKBの用途は網羅ではなく判断）。
2. **audit が指すもの**（鮮度切れ・vendor 単独・未判定の予測）。体系が次に要求していることなので、
   ただの空欄より優先度が高い。
3. **探されたが無かった語**。
4. 被覆マップの空欄。
