# ディテール

「これぞ日本」と感じさせるのは、ここの積み重ね。

## 罫線（ボーダー）

- 太さは常に 1px（Retina で 0.5px 相当に見せたいときは `transform: scaleY(.5)` の擬似要素）
- 色は淡く: `#E5E5E5` / `#EFEFEF` / 墨の 30%（`rgb(22 23 24 / .3)`）
- 枠で囲むより、上下どちらかの1本線で区切る
- ニュース一覧・表・フッターのリンク群は罫線区切りが似合う

```css
.rule { border-block-start: 1px solid var(--color-line); }
.list > li { border-block-end: 1px solid var(--color-line); padding-block: var(--space-3); }
```

## 角

- 写真・カード・ボタンは `border-radius: 0`（老舗は 3px まで）
- 角丸を使ってよいのは: 円形（アバター・バッジ `50%`）、浮いたピル型ナビ、asobi トーン
- 「カチッと」見せるため、写真と隣接するボックスの端を必ず揃える

## 写真

- 大きく使う: ヒーローは画面幅の 60〜100%、セクション内でも 40〜60%
- `object-fit: cover` で比率を固定。使う比率は 3〜4種類まで（`3/4` `1/1` `4/3` `16/9`）
- 縦長（3:4）を積極的に使う。横長ばかりだと日本らしさが薄れる
- 影・枠・角丸をつけない
- 色調を揃える（少し彩度を落とした、柔らかい光の写真）。必要なら `filter: saturate(.9)`
- 画面外へのはみ出し、写真同士のずらし配置（段違い）で余韻を出す
- 円弧・アーチ型のマスク（`clip-path: ellipse()` / `border-radius: 50% 50% 0 0`）は老舗・やさしいトーンで1箇所だけ

```css
.photo { aspect-ratio: 3 / 4; overflow: hidden; }
.photo > img { inline-size: 100%; block-size: 100%; object-fit: cover; display: block; }
```

## 質感

- 背景にごく薄い紙・ノイズのテクスチャ（不透明度 3〜6%）を敷くと、画面が「紙」になる

```css
body::before {
  content: "";
  position: fixed; inset: 0; z-index: -1; pointer-events: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='200'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='3'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.05'/%3E%3C/svg%3E");
}
```

## ボタン・リンク

- ボタンは 1px 枠 or テキスト＋矢印。塗りボタンは CTA に1つだけ
- 矢印は `→` か細い SVG。ホバーで矢印だけ 4px 動かす
- 「View More」「詳しく見る」は小さく、字間広め

```css
.btn {
  display: inline-flex; align-items: center; gap: 1.2em;
  padding: 1em 2em;
  border: 1px solid currentColor;
  font-size: 14px; letter-spacing: .1em;
  transition: background-color .4s var(--ease-out), color .4s var(--ease-out);
}
.btn .arrow { transition: translate .4s var(--ease-out); }
.btn:hover .arrow { translate: 4px 0; }
```

## モーション

- 速度: 0.6〜1.2s（ホバーは 0.3〜0.4s）
- イージング: 強い ease-out（`cubic-bezier(.22, 1, .36, 1)` / `cubic-bezier(.16, 1, .3, 1)`）
- 動きは「現れる」だけ。下から 20〜40px のフェードイン、文字の1字ずつの出現、写真のマスクが開く
- ヒーロー写真のスライドは opacity 2〜4s のクロスフェード＋ゆっくりした拡大（scale 1 → 1.06 を 8s）
- `prefers-reduced-motion: reduce` では全て無効化

```css
:root {
  --ease-out: cubic-bezier(.22, 1, .36, 1);
  --dur: 1.2s;
}
.reveal { opacity: 0; translate: 0 32px; transition: opacity var(--dur) var(--ease-out), translate var(--dur) var(--ease-out); }
.reveal.is-in { opacity: 1; translate: 0 0; }
@media (prefers-reduced-motion: reduce) {
  .reveal { opacity: 1; translate: none; transition: none; }
}
```

## ヘッダー・ナビ

- ロゴ左、ナビ右の極小テキスト（12〜13px、字間広め）。縦並びの英字ナビも編集的
- ハンバーガーは細い2〜3本線、線は 1px
- 電話番号や営業時間は小さな白い矩形に 1px 枠で（老舗・店舗）
