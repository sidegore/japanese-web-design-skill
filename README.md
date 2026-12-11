# Japanese Web Design Skill

日本らしい繊細さ、たっぷりの余白、細部へのこだわり。
「これぞ日本の丁寧なウェブデザイン」を AI コーディングアシスタントが再現できるようにするための [Claude Code](https://claude.com/claude-code) スキルです。

[English](./README.en.md)

![サンプルページ（PC）](./docs/sample-pc.png)

## 特徴

- **縦書きのキャッチコピー**: `writing-mode` を使った見出し・キャッチの組み方と、使いどころのルール
- **間（ま）としての余白**: セクション間 160〜300px を基準にした余白スケール
- **カチッと揃った角と細く淡い罫線**: 角は 0〜3px、罫線は 1px の淡色
- **和文タイポグラフィ**: 行間 1.9〜2.2、字間 0.05〜0.1em、和文と欧文の書体の組み合わせ
- **墨と紙の配色**: 純黒・純白を避けた墨色と生成り、低彩度の和色アクセント
- **写真の見せ方**: 大きく、角を丸めず、縦長も使う
- **5つのトーン**: 老舗 / 静寂 / 編集的 / やさしい / 遊び
- **実装用の CSS トークン**と、ヒーロー・見出し・お知らせ・商品グリッドなどのコード雛形

## インストール

### プラグインとして（推奨）

Claude Code で次を実行します。

```
/plugin marketplace add sidegore/japanese-web-design-skill
/plugin install japanese-web-design@japanese-web-design-skill
```

### 手動で

```bash
git clone https://github.com/sidegore/japanese-web-design-skill.git
cp -r japanese-web-design-skill/skills/japanese-web-design ~/.claude/skills/
```

プロジェクト単位で使う場合は `~/.claude/skills/` の代わりに `<project>/.claude/skills/` に置きます。

## 使い方

インストール後は、デザインに関する依頼をすると自動で読み込まれます。

```
和菓子屋のトップページを、日本らしい余白多めのデザインで作って
```

```
このLPを縦書きキャッチと細い罫線で、もっと上品な和モダンにして
```

スキルは次の流れで作業します。

1. 依頼内容からトーンを選ぶ
2. `assets/tokens.css` を置き、トーンの値で上書きする
3. グリッドと余白スケールで骨組みを作る
4. パターン集のコードを当てる
5. 罫線・写真・モーションなどのディテールを詰める
6. チェックリストで確認する

## 構成

```
skills/japanese-web-design/
├── SKILL.md               原則・手順・判断の優先順位
├── assets/
│   └── tokens.css         CSS カスタムプロパティとベーススタイル
├── references/
│   ├── tones.md           5つのトーンとトークン値
│   ├── typography.md      書体・行間・字間・縦書き・約物
│   ├── color.md           墨と紙、和色アクセント
│   ├── layout.md          グリッドと余白スケール
│   ├── details.md         罫線・角・写真・質感・モーション
│   ├── patterns.md        コンポーネント別の HTML/CSS
│   └── checklist.md       納品前チェックとアンチパターン
└── examples/
    └── sample.html        スキルで作ったサンプルページ
```

## カスタマイズ

数値やトーンはすべて Markdown と CSS 変数なので、自分の好みに合わせて書き換えられます。
`assets/tokens.css` の `:root` を変えれば、サンプルを含めた全体の雰囲気が変わります。

## ライセンス

[MIT](./LICENSE)
