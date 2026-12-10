# alanschen-public-skills

A collection of open-source agent skills designed to work across AI coding agents (Antigravity, Claude Code, Codex, etc.).

## Skills

### [`tactile-studio`](./tactile-studio/SKILL.md)
Enforces the **Tactile Studio** UI design system across **Web**, **iOS (SwiftUI)**, and **Android (Jetpack Compose)** — featuring warm paper-linen light surfaces, midnight-slate dark surfaces, crisp `2px` structural borders, hard zero-blur 3D keycap bottom ledges with physical press depression, vibrant jewel-tone semantic accents, and snappy spring micro-interactions.

- [SKILL.md](./tactile-studio/SKILL.md) — Core design laws, canonical tokens, component rules, and QA checklist
- [references/web-tokens.css](./tactile-studio/references/web-tokens.css) — CSS custom properties and primitives
- [references/ios-swiftui.md](./tactile-studio/references/ios-swiftui.md) — SwiftUI implementation tokens and button styles
- [references/android-compose.md](./tactile-studio/references/android-compose.md) — Jetpack Compose tokens and modifiers

## Installation

Clone this repository and symlink (or copy) any skill folder into your agent's skills directory:

```bash
git clone https://github.com/alanschen27/alanschen-public-skills.git

# Example: Antigravity / Gemini
ln -s "$(pwd)/alanschen-public-skills/tactile-studio" ~/.gemini/config/skills/tactile-studio
```

## License

[MIT](./LICENSE)
