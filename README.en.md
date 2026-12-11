# Japanese Web Design Skill

A [Claude Code](https://claude.com/claude-code) skill that teaches AI coding assistants the quiet, careful style of Japanese web design: generous whitespace, vertical (tategaki) headlines, hairline borders, square-cornered photography, and refined Japanese typography.

[日本語](./README.md)

![Sample page (desktop)](./docs/sample-pc.png)

## What it covers

- **Vertical headlines** with `writing-mode`, and rules for when to use them
- **Whitespace as *ma***: a spacing scale built around 160–300px section gaps
- **Square corners and hairline borders**: 0–3px radius, 1px light rules
- **Japanese typography**: line-height 1.9–2.2, tracking 0.05–0.1em, Japanese/Latin font pairings
- **Ink and paper colors**: soft blacks, off-white paper tones, one muted traditional accent
- **Photography**: large, no rounded corners, portrait ratios welcome
- **Five tones**: shinise (heritage), seijaku (calm), editorial, yasashii (gentle), asobi (playful)
- **CSS tokens** and ready-to-use patterns for hero, section headings, news lists, product grids and more

## Install

As a plugin (recommended), in Claude Code:

```
/plugin marketplace add sidegore/japanese-web-design-skill
/plugin install japanese-web-design@japanese-web-design-skill
```

Or manually:

```bash
git clone https://github.com/sidegore/japanese-web-design-skill.git
cp -r japanese-web-design-skill/skills/japanese-web-design ~/.claude/skills/
```

## Usage

Once installed, the skill loads automatically for design requests such as:

```
Build a landing page for a Japanese tea shop with lots of whitespace and a vertical headline.
```

The reference documents are written in Japanese; Claude reads them fine either way.

## License

[MIT](./LICENSE)
