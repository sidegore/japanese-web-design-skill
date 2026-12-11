# タイポグラフィ

## 書体の組み合わせ（Google Fonts で揃うもの）

| 用途 | 和文（本文） | 和文（見出し・縦書き） | 欧文 | 合うトーン |
|---|---|---|---|---|
| 格・伝統 | Zen Old Mincho | Zen Old Mincho 600 | Lora / Cormorant Garamond | shinise |
| 静か・清潔 | Noto Sans JP 400 | Zen Kaku Gothic New 500 | Inter | seijaku |
| 知的・編集的 | Zen Kaku Gothic New | Shippori Mincho | Cormorant Garamond / DM Sans | editorial |
| やさしい | Zen Maru Gothic | Zen Maru Gothic 500 | Inter / DM Sans | yasashii |
| 手書き・遊び | Zen Kaku Gothic New | Darumadrop One / Klee One | Freckle Face | asobi |

商用フォント（Adobe Fonts 等）が使えるなら: リュウミン / 秀英明朝 / A1ゴシック / 中ゴシックBBB / 見出ゴMB31 / FOT-セザンヌ / 游明朝。

ルール:
- 和文は2書体まで（ゴシック＋明朝）。欧文は1書体（＋必要なら数字用に1つ）
- 欧文を `font-family` の先頭に置き、和文を後ろに置くと、英数字だけ欧文書体になる
  `font-family: "Inter", "Zen Kaku Gothic New", sans-serif;`
- 太字は見出しでも 500〜600 まで。700 以上は避ける（繊細さが消える）

## 本文の組み

| 項目 | 値 |
|---|---|
| 文字サイズ | 14〜16px（SP 14〜15px）|
| 行間 | 1.9〜2.2 |
| 字間 | 0.05〜0.1em |
| 1行の長さ | 25〜35字（`max-width: 32em` 前後）|
| 段落間 | 1.5〜2em |

```css
.prose {
  font-size: var(--body-size);
  line-height: var(--body-leading);
  letter-spacing: var(--body-tracking);
  max-inline-size: 32em;
  text-align: justify;
  text-justify: inter-character;
  line-break: strict;
  word-break: normal;
  overflow-wrap: anywhere;
  hanging-punctuation: allow-end;
}
.prose > p + p { margin-block-start: 1.8em; }
```

## 見出し

- 和文見出しは大きくしすぎない（PC 24〜32px）。大きさより余白で目立たせる
- 字間は広め（0.1〜0.15em）
- 欧文ラベルを添える: 和文見出しの上か横に、11〜13px・字間 0.1〜0.2em・淡色の英字
  - 例: `特徴` + `● FEATURES` / `About Us,`（末尾カンマは編集的な遊び）
- 欧文の大見出し（ヒーロー用）は 48〜80px・字間 -0.02〜-0.04em・細め（300〜400）

## 縦書き

```css
.tategaki {
  writing-mode: vertical-rl;
  text-orientation: mixed;
  font-family: var(--font-display);
  font-size: clamp(28px, 3.6vw, 48px);
  letter-spacing: 0.1em;
  line-height: 1.6;      /* 縦書きの「行間」は列の間隔 */
  font-feature-settings: normal; /* 縦書きでは palt を外す */
}
.tategaki .tcy { text-combine-upright: all; } /* 2桁数字は縦中横 */
```

使いどころ:
- ヒーローのキャッチコピー（2〜3列）
- セクション見出し（「おすすめ」「定番商品」「私たちのこだわり」）
- 欧文の小さな縦ラベル（`Feature 01 - 03`）— 欧文は `text-orientation: mixed` で横倒しにする

避ける:
- 5列以上の縦書き本文
- SP 幅（< 768px）での縦書き長文。SP ではキャッチのみ縦、もしくは横書きに切り替える
- 縦書きの中の半角英数字の放置（縦中横か全角に）

## 約物・細部

- 欧文の大見出しやナビには `font-feature-settings: "palt"` を使ってよいが、和文本文には使わない
- 「」（）の前後の空きが気になる見出しは `"palt"` か `text-spacing-trim: trim-start;`
- 日付は欧文で `2026.11.21` 形式
- 価格は `¥1,200` + 小さく `（税込）`
- 改行位置を `<br>` か `<wbr>` で制御し、単語の途中で折れないようにする（`word-break: auto-phrase;` も有効）
