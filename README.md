# alanschen-public-skills

A collection of open-source agent skills designed to work across AI coding agents (Antigravity, Claude Code, Codex, etc.).

## Skills

### [`anti-slop-engineering`](./anti-slop-engineering/SKILL.md)
Enforces deterministic, low-slop agentic engineering practices combining **Forward Pressure** (plan-before-build, visual alignment, effort-asymmetry discipline) and **Back Pressure** (Trust Pyramid, corrections-as-code, codebase gardening, no rationalization comments, evidence-based verification, and localized feature maps).

- [SKILL.md](./anti-slop-engineering/SKILL.md) — Core principles, Forward/Back Pressure rules, hardening procedure, and cited sources
- [references/guardrail-recipes.md](./anti-slop-engineering/references/guardrail-recipes.md) — Recipes for turning prose rules into types, linters, boundary checks, tests, feature flags, evals, and feature maps

### [`tactile-studio`](./tactile-studio/SKILL.md)
Enforces the **Tactile Studio** UI design system across **Web**, **iOS (SwiftUI)**, and **Android (Jetpack Compose)** — featuring warm paper-linen light surfaces, midnight-slate dark surfaces, crisp `2px` structural borders, hard zero-blur 3D keycap bottom ledges with physical press depression, vibrant jewel-tone semantic accents, and snappy spring micro-interactions.

- [SKILL.md](./tactile-studio/SKILL.md) — Core design laws, canonical tokens, component rules, and QA checklist
- [references/web-tokens.css](./tactile-studio/references/web-tokens.css) — CSS custom properties and primitives
- [references/ios-swiftui.md](./tactile-studio/references/ios-swiftui.md) — SwiftUI implementation tokens and button styles
- [references/android-compose.md](./tactile-studio/references/android-compose.md) — Jetpack Compose tokens and modifiers

### [`ide-plugin-preferences`](./ide-plugin-preferences/SKILL.md)
Opinionated guidelines for building and reviewing IDE/agent plugins (Antigravity plugins, MCP servers, MCP Apps, side-pane UIs, skills, rules, hooks). Every guideline is tagged as **`plugin-best-practices`**, **`personal-preference`**, or **`antipatterns`**.

- [SKILL.md](./ide-plugin-preferences/SKILL.md) — Tag definitions, precedence, tagged guidelines by area, and maintenance procedure

## Installation

Clone this repository and symlink (or copy) any skill folder into your agent's skills directory:

```bash
git clone https://github.com/alanschen27/alanschen-public-skills.git

# Example: Antigravity / Gemini
ln -s "$(pwd)/alanschen-public-skills/tactile-studio" ~/.gemini/config/skills/tactile-studio
```

## License

[MIT](./LICENSE)
