# パターン集

すべて `assets/tokens.css` の変数を前提にしている。クラス名は BEM 風、値は変数で。
完成例は `examples/sample.html`。

---

## 1. ヒーロー: 写真＋縦書きキャッチ

写真を左に大きく、右の余白に縦書きコピー。下に小さな欧文コピー。

```html
<section class="hero">
  <figure class="hero__photo photo">
    <img src="hero.jpg" alt="…">
  </figure>
  <div class="hero__copy">
    <h1 class="hero__catch tategaki">季節を、<br>ひと口に<br>包む。</h1>
    <p class="hero__sub label">Wrapping the season<br>into a single bite.</p>
  </div>
</section>
```

```css
.hero {
  display: grid;
  grid-template-columns: 7fr 5fr;
  align-items: center;
  min-block-size: 100svh;
  padding-inline: var(--gutter);
  column-gap: var(--space-6);
}
.hero__photo { aspect-ratio: 4 / 5; }
.hero__copy { display: grid; justify-items: center; row-gap: var(--space-5); }
.hero__sub { text-transform: none; line-height: 1.8; }

@media (max-width: 767px) {
  .hero { grid-template-columns: 1fr; row-gap: var(--space-5); padding-block: var(--space-6); }
  .hero__copy { order: -1; }
}
```

バリエーション:
- 老舗: 写真を全幅にし、キャッチを `background: var(--color-paper); padding: 1.2em 0.8em;` の白矩形で右に重ねる
- 編集的: 写真の代わりに欧文の大見出し `Slow Craft.` を左下に置き、和文コピーは明朝の小さな横書き

## 2. セクション見出し（和文＋欧文ラベル）

```html
<header class="sec-head">
  <p class="sec-head__label label">Features</p>
  <h2 class="sec-head__title">私たちのこだわり</h2>
</header>
```

```css
.sec-head { display: grid; row-gap: var(--space-2); margin-block-end: var(--space-5); }
.sec-head__label::before {
  content: ""; display: inline-block; inline-size: 6px; block-size: 6px;
  margin-inline-end: 0.8em; vertical-align: middle;
  border-radius: 50%; background: currentColor;
}
.sec-head__title {
  font-family: var(--font-display);
  font-size: var(--h2-size);
  letter-spacing: var(--h2-tracking);
  font-weight: 500;
  line-height: 1.6;
}
```

縦書き版: `.sec-head__title` に `.tategaki` を足し、`.sec-head` を `grid-auto-flow: column; justify-content: end;` にする。

## 3. 3カラム紹介（ラベル / 見出し / 本文）

```html
<section class="intro section container layout-3col">
  <p class="label">About Us,</p>
  <h2 class="intro__title">手間を惜しまず、<br>長く使えるものを。</h2>
  <div class="prose">
    <p>…</p>
    <p>…</p>
  </div>
</section>
```

```css
.layout-3col {
  display: grid;
  grid-template-columns: 2fr 3fr 5fr;
  column-gap: var(--space-5);
  align-items: start;
  border-block-start: var(--line-width) solid var(--color-line);
  padding-block-start: var(--space-4);
}
.intro__title { font-family: var(--font-display); font-size: var(--h2-size); font-weight: 500; letter-spacing: var(--h2-tracking); line-height: 1.7; }
@media (max-width: 767px) { .layout-3col { grid-template-columns: 1fr; row-gap: var(--space-3); } }
```

## 4. 特徴（ナンバリング＋写真の段違い）

```html
<ol class="features">
  <li class="feature">
    <figure class="feature__photo photo"><img src="…" alt="…"></figure>
    <div class="feature__body">
      <p class="feature__num">01</p>
      <h3 class="feature__title">一つずつ、手で仕上げる。</h3>
      <p class="feature__text">…</p>
    </div>
  </li>
</ol>
```

```css
.features { display: grid; row-gap: var(--space-7); }
.feature { display: grid; grid-template-columns: 6fr 5fr; column-gap: var(--space-6); align-items: end; }
.feature:nth-child(even) .feature__photo { order: 2; }
.feature:nth-child(even) { grid-template-columns: 5fr 6fr; }
.feature__photo { aspect-ratio: 3 / 4; }
.feature__num { font-family: var(--font-latin); font-size: 40px; letter-spacing: 0.04em; line-height: 1; color: var(--color-ink-mute); }
.feature__title { margin-block: var(--space-3); font-family: var(--font-display); font-size: 22px; letter-spacing: 0.1em; font-weight: 500; line-height: 1.7; }
.feature__text { color: var(--color-ink-sub); max-inline-size: 26em; }
```

## 5. お知らせ一覧（罫線区切り）

```html
<ul class="news">
  <li><a class="news__item" href="…">
    <time class="news__date" datetime="2026-11-21">2026.11.21</time>
    <span class="news__cat">Info</span>
    <span class="news__title">年末年始の休業日について</span>
  </a></li>
</ul>
```

```css
.news { border-block-start: var(--line-width) solid var(--color-line); }
.news__item {
  display: grid; grid-template-columns: 8em 6em 1fr; align-items: baseline; column-gap: var(--space-3);
  padding-block: var(--space-3);
  border-block-end: var(--line-width) solid var(--color-line);
  transition: opacity var(--dur-hover) var(--ease-out);
}
.news__item:hover { opacity: 0.6; }
.news__date, .news__cat { font-family: var(--font-latin); font-size: 13px; letter-spacing: 0.08em; color: var(--color-ink-sub); }
@media (max-width: 767px) { .news__item { grid-template-columns: auto 1fr; } .news__title { grid-column: 1 / -1; } }
```

## 6. 商品グリッド（老舗・EC）

```css
.products { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: var(--space-5) var(--space-3); }
.product__photo { aspect-ratio: 1; }
.product__name { margin-block-start: var(--space-2); font-size: 15px; letter-spacing: 0.08em; }
.product__meta { font-size: 13px; color: var(--color-ink-sub); }
.product__price small { font-size: 0.8em; margin-inline-start: 0.2em; }
```

## 7. CTA（線のボタン）

```html
<a class="btn" href="…">私たちについて <span class="arrow" aria-hidden="true">→</span></a>
```
（CSS は `details.md` の「ボタン・リンク」）

## 8. フッター

- 背景を `--color-paper-2` に切り替え、上下 `--space-7`
- 左にロゴと住所（13px、行間 2）、右に英字サイトマップ（縦並び、13px、字間 0.1em）
- 最下部に 1px 罫線＋ `© 2026 …`（11px、`--color-ink-mute`）

## 9. スクロール出現（JS）

```js
const io = new IntersectionObserver((entries) => {
  for (const e of entries) {
    if (!e.isIntersecting) continue;
    e.target.classList.add('is-in');
    io.unobserve(e.target);
  }
}, { rootMargin: '0px 0px -10% 0px' });
document.querySelectorAll('.reveal').forEach((el) => io.observe(el));
```
