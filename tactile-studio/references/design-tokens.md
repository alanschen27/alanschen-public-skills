# Tactile Studio — Canonical Design Tokens

Every color accent has **three paired tokens**: base face, darker 3D `-ledge`, and translucent `-soft` tint.

For copy-pasteable CSS variables, see [web-tokens.css](web-tokens.css). For full CSS preset overrides, see [palettes.md](palettes.md).

---

## Surface & Neutral Tokens

| Token | Light Mode (Warm Paper) | Dark Mode (Midnight Slate) | Role |
| :--- | :--- | :--- | :--- |
| `--bg` | `#faf8f4` | `#12151f` | Page / main workspace canvas |
| `--sidebar-bg` | `#f1ede4` | `#171b27` | Navigation rail / drawer background |
| `--surface` | `#f5f1e8` | `#1b2030` | Recessed trays, toolbars, segmented tracks, stat wells |
| `--card-bg` | `#ffffff` | `#22283a` | Elevated cards, topbar, interactive keycap faces |
| `--text` | `#1c1917` | `#f3f1ec` | Primary ink |
| `--muted` | `#6b645c` | `#9aa3ba` | Secondary text, labels, icons |
| `--border` | `#e1dbd0` | `#303750` | `2px` structural outlines & dividers |
| `--ledge` | `#cbc3b5` | `#10131e` | Hard 3D bottom extrusion for neutral controls |

---

## Semantic & Accent Tokens

| Role | Base (Light / Dark) | Ledge | Soft Tint (Light / Dark) | Text on Soft (Light / Dark) |
| :--- | :--- | :--- | :--- | :--- |
| **Accent (Indigo)** | `#4f46e5` / `#818cf8` | `#3730a3` / `#4f46e5` | `rgba(79,70,229,0.11)` / `rgba(129,140,248,0.16)` | `#312e81` / `#e0e7ff` |
| **Success / CTA (Teal)** | `#0d9488` / `#14b8a6` | `#0f766e` | `rgba(13,148,136,0.12)` / `rgba(20,184,166,0.16)` | `#0f766e` / `#5eead4` |
| **Warn / Momentum (Tangerine)** | `#ea580c` / `#fb923c` | `#c2410c` | `rgba(234,88,12,0.12)` / `rgba(251,146,60,0.16)` | `#ea580c` / `#fb923c` |
| **Danger (Rose)** | `#e11d48` / `#fb7185` | `#be123c` | `rgba(225,29,72,0.11)` / `rgba(251,113,133,0.16)` | `#be123c` / `#fda4af` |
| **Highlight (Amber)** | `rgba(251,191,36,0.30)` / `0.22` | `rgba(217,119,6,0.65)` | — | `--text` |

---

## Categorical Spectrum (6 Jewel Tones for Tags, Levels, Series)

- **Teal**: `#0d9488` (ledge `#0f766e`)
- **Sky**: `#0284c7` (ledge `#0369a1`)
- **Indigo**: `#4f46e5` (ledge `#3730a3`)
- **Amber**: `#d97706` (ledge `#b45309`)
- **Rose**: `#e11d48` (ledge `#be123c`)
- **Violet**: `#7c3aed` (ledge `#5b21b6`)

---

## Theme Presets

Always keep the canonical Warm Paper (`#faf8f4`) and Midnight Slate (`#12151f`) surfaces intact. To give an app a distinct domain personality, swap the primary `--accent` and CTA `--success` triads using these curated presets (full CSS overrides in [palettes.md](palettes.md)):

| Preset | Best For | Primary `--accent` (Light / Dark) | Accent Ledge | Secondary / CTA (Light / Dark) | CTA Ledge |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Stationery Indigo** *(Default)* | IDEs, dev tools, general apps | `#4f46e5` / `#818cf8` | `#3730a3` / `#4f46e5` | `#0d9488` / `#14b8a6` (Teal) | `#0f766e` |
| **Botanical Matcha** | Study labs, notes, knowledge bases | `#0d9488` / `#14b8a6` | `#0f766e` | `#d97706` / `#f59e0b` (Amber) | `#b45309` |
| **Terracotta Studio** | Habit trackers, momentum, streaks | `#ea580c` / `#fb923c` | `#c2410c` | `#0d9488` / `#14b8a6` (Teal) | `#0f766e` |
| **Violet Press** | Design tools, creative & media apps | `#7c3aed` / `#a78bfa` | `#5b21b6` / `#7c3aed` | `#e11d48` / `#fb7185` (Rose) | `#be123c` |

*Rule:* Use **Stationery Indigo** unless the user requests a different mood or domain theme. Every custom accent MUST define all three paired tokens (`base`, darker `ledge`, translucent `soft`) for both light and dark modes.
