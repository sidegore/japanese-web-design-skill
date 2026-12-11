# トーン定義

依頼の業種・空気感から1つ選ぶ。混ぜるときは「ベース1つ＋もう1つから1要素だけ借りる」。
各トーンの値は `assets/tokens.css` の変数を上書きする形で書いてある。

---

## shinise（老舗）
和菓子・旅館・酒蔵・工芸。重み・格・歴史。

```css
:root {
  --font-body: "Zen Old Mincho", "Yu Mincho", serif;
  --font-display: "Zen Old Mincho", serif;
  --font-latin: "Lora", serif;
  --color-ink: #1a1a1a;
  --color-paper: #eeeeee;
  --color-paper-2: #f3f1ee;
  --color-line: #cccccc;
  --radius: 3px;
  --body-size: 15px;
  --body-leading: 2;
  --section-space: 200px;
}
```
- 縦書きキャッチを白い矩形に乗せて、全幅写真の上に重ねる（30px / 字間 0.12em）
- 写真は全幅・大きな円弧マスクも可。スライドは opacity 4s + scale 8s のゆっくりしたクロスフェード
- 商品一覧は正方形サムネイル、価格は「¥1,200（税込）」と小さく

## seijaku（静寂）
クリニック・士業・住宅・ホテル。清潔・信頼・落ち着き。

```css
:root {
  --font-body: "Noto Sans JP", sans-serif;
  --font-display: "A1 Gothic", "Zen Kaku Gothic New", sans-serif;
  --font-latin: "Inter", sans-serif;
  --color-ink: #1c1b1a;
  --color-ink-sub: #888780;
  --color-paper: #f7f6f3;
  --radius: 1px;
  --body-size: 16px;
  --body-leading: 2.2;
  --body-tracking: 0.06em;
}
```
- ヒーローは「写真左・縦書きキャッチ右」。キャッチは 48px / 字間 0.08em / 行間 1.1
- 縦書きキャッチの下に、小さな英文コピー（13px グレー）を横書きで添える
- 和紙風のごく薄い紙テクスチャを背景に
- ボタンは 1px 枠＋右向き矢印「→」

## editorial（編集的）
コーポレート・採用・デザインスタジオ。知的・洗練・余裕。

```css
:root {
  --font-body: "Zen Kaku Gothic New", sans-serif;
  --font-display: "Shippori Mincho", serif;
  --font-latin: "Cormorant Garamond", serif;
  --color-ink: #161718;
  --color-paper: #fbfaf8;
  --color-line: rgb(22 23 24 / 0.3);
  --radius: 0;
  --body-size: 15px;
  --body-leading: 2;
  --body-tracking: 0.05em;
}
```
- 3カラム: 左に英字ラベル（`About Us,`）、中央に和文見出し、右に本文
- 欧文の大見出し（50px 以上・字間 -0.04em）と、和文の小さな明朝コピーの対比
- 写真は縦長・横長を混在させ、画面外にはみ出させる
- アクセント面は低彩度アースカラー（`#B4BCA4` `#CBC7AF` `#D6CCA0`）

## yasashii（やさしい）
食品・暮らしの道具・D2C。柔らかさ・安心・ていねいな暮らし。

```css
:root {
  --font-body: "Zen Maru Gothic", sans-serif;
  --font-display: "Zen Maru Gothic", sans-serif;
  --font-latin: "Neue Haas Grotesk", "Inter", sans-serif;
  --color-ink: #666666;
  --color-paper: #ffffff;
  --color-paper-2: #f6f1eb;
  --color-line: #cccccc;
  --radius: 0;   /* 写真は角あり。装飾の有機的な線だけで柔らかさを出す */
  --body-size: 14px;
}
```
- 1px の手描き風の有機的な輪郭（SVG）で情報を囲む。塗りは使わない
- 見出しは縦書き 30px、横に「特徴 / ● FEATURES」の小さなラベル
- ナビは画面下に浮かぶ小さなピル型（ここだけ角丸 OK）

## asobi（遊び）
イラストレーター・作家・ポートフォリオ。個性・あたたかさ。

```css
:root {
  --font-body: "Zen Kaku Gothic New", sans-serif;
  --font-display: "Darumadrop One", sans-serif;
  --color-ink: #3d3d3d;
  --color-paper: #fed311;
  --radius: 0;
}
```
- 作品（イラスト・写真）が主役。UI は最小限で、作品の世界観の色を背景にする
- ローディングやナビにも作品のキャラクターを使う
- 「日本らしさ」は余白と細い文字で担保し、色は大胆でもよい
