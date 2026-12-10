---
name: tactile-studio
description: >-
  Enforce the "Tactile Studio" UI aesthetic across Web, iOS (SwiftUI), and Android
  (Jetpack Compose): warm paper-linen light surfaces and midnight-slate dark surfaces,
  crisp 2px structural borders, hard zero-blur 3D keycap bottom ledges with physical
  press depression, vibrant jewel-tone semantic accents, and snappy spring micro-interactions.
  Use when designing or building any new page, dashboard, app screen, modal, form, or
  interactive component that should look and feel like Tactile Studio.
---

# Tactile Studio Design System

**Tactile Studio** blends the warmth of Japanese stationery and editorial paper with the physical satisfaction of mechanical keycaps. Every interactive surface has real thickness, crisp 2px outlines, zero muddy blur shadows, and unmistakable press physics.

This specification is **mandatory** whenever this skill is active. Do not drift into generic SaaS/Tailwind aesthetics (flat pure-white pages, blurry drop shadows, glassmorphism, or thin 1px borders).

---

## 1. Visual Philosophy (5 Non-Negotiable Laws)

1. **Warm Paper Light / Midnight Slate Dark — Never Pure `#fff` or `#000` Canvas**
   - Light mode uses warm ivory (`#faf8f4`) for the main canvas, oat (`#f1ede4`) for rails, linen (`#f5f1e8`) for recessed trays/toolbars, and pure `#ffffff` *only* for elevated cards and keycap faces.
   - Dark mode uses deep indigo-slate (`#12151f` → `#171b27` → `#1b2030` → `#22283a`) with warm off-white ink (`#f3f1ec`).
   - Support both themes via semantic tokens (and include a theme toggle when building a full screen/app).

2. **Crisp `2px` Structural Borders**
   - All cards, buttons, inputs, pane dividers, toolbars, and drawers use `2px solid var(--border)` (`2pt` / `2dp` on mobile).
   - Compact micro-pills, badges, and keycap hints use `1.5px`. Never use `1px` hairlines on primary surfaces.

3. **Zero-Blur 3D Keycap Ledges & Physical Press Physics**
   - Interactive controls (buttons, tiles, pills, chips, active mode segments, brand marks) sit on a **hard, zero-blur bottom extrusion** (`0 Npx 0 var(--ledge)` — blur radius MUST be `0`).
   - **Hover / Focus lift**: move up `-1px`, increase ledge by `+1px`, highlight border with `--accent`.
   - **Active / Pressed**: depress down `+2px` to `+3px`, collapse ledge to `0 1px 0` (or `0 0.5px 0` for small pills).
   - **Disabled**: sits flat and recessed (`translateY(2px)`, no ledge, `--border` fill, `--muted` text).
   - Static cards and prompt boxes use a subtle hard bottom edge (`0 4px 0 var(--border)` or `0 6px 0 var(--border)` for hero cards). Only floating overlays/tooltips combine a hard ledge with an ambient shadow (`0 6px 0 var(--ledge), 0 18px 40px rgba(28,25,23,0.22)`).

4. **Bold, Scannable Typography & Micro-Chrome**
   - UI headings, buttons, pills, and tabs use **heavy weights (`700`–`800`)** with tight tracking (`-0.015em`) on titles.
   - Section labels, kickers, and stat labels are **11px uppercase, weight `800`, tracking `0.06em–0.08em`**, in `--muted` (or `--accent` on `--accent-soft` pill).
   - Indices, counts, and keyboard shortcuts (`E`, `G`, `1–4`) use **monospace `700`** in compact keycap chips.
   - Optional editorial serif (Mincho / Georgia / New York) is reserved for long-form reading prose, creating contrast against geometric sans UI chrome.

5. **Two Easing Curves, Zero Sluggishness**
   - **Crisp (`cubic-bezier(0.2, 0.8, 0.2, 1)`)**: `80–120ms` for keycap press/hover; `200–260ms` for drawer/tab/panel entrance.
   - **Spring (`cubic-bezier(0.34, 1.56, 0.64, 1)`)**: `160–420ms` for popovers, chevron rotation, progress bar fills, badge pops, and celebration cards.
   - Always respect reduced motion (on Web, include `@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; } }`).

---

## 2. Canonical Design Tokens (Exact Values)

Every color accent has **three paired tokens**: base face, darker 3D `-ledge`, and translucent `-soft` tint.

### Surface & Neutral Tokens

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

### Semantic & Accent Tokens

| Role | Base (Light / Dark) | Ledge | Soft Tint (Light / Dark) | Text on Soft (Light / Dark) |
| :--- | :--- | :--- | :--- | :--- |
| **Accent (Indigo)** | `#4f46e5` / `#818cf8` | `#3730a3` / `#4f46e5` | `rgba(79,70,229,0.11)` / `rgba(129,140,248,0.16)` | `#312e81` / `#e0e7ff` |
| **Success / CTA (Teal)** | `#0d9488` / `#14b8a6` | `#0f766e` | `rgba(13,148,136,0.12)` / `rgba(20,184,166,0.16)` | `#0f766e` / `#5eead4` |
| **Warn / Momentum (Tangerine)** | `#ea580c` / `#fb923c` | `#c2410c` | `rgba(234,88,12,0.12)` / `rgba(251,146,60,0.16)` | `#ea580c` / `#fb923c` |
| **Danger (Rose)** | `#e11d48` / `#fb7185` | `#be123c` | `rgba(225,29,72,0.11)` / `rgba(251,113,133,0.16)` | `#be123c` / `#fda4af` |
| **Highlight (Amber)** | `rgba(251,191,36,0.30)` / `0.22` | `rgba(217,119,6,0.65)` | — | `--text` |

### Categorical Spectrum (6 Jewel Tones for Tags, Levels, Series)
- **Teal**: `#0d9488` (ledge `#0f766e`)
- **Sky**: `#0284c7` (ledge `#0369a1`)
- **Indigo**: `#4f46e5` (ledge `#3730a3`)
- **Amber**: `#d97706` (ledge `#b45309`)
- **Rose**: `#e11d48` (ledge `#be123c`)
- **Violet**: `#7c3aed` (ledge `#5b21b6`)

### Example Color Palettes (Theme Presets)
Always keep the canonical Warm Paper (`#faf8f4`) and Midnight Slate (`#12151f`) surfaces intact. To give an app a distinct domain personality, swap the primary `--accent` and CTA `--success` triads using these curated presets (full CSS overrides in [references/palettes.md](references/palettes.md)):

| Preset | Best For | Primary `--accent` (Light / Dark) | Accent Ledge | Secondary / CTA (Light / Dark) | CTA Ledge |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Stationery Indigo** *(Default)* | IDEs, dev tools, general apps | `#4f46e5` / `#818cf8` | `#3730a3` / `#4f46e5` | `#0d9488` / `#14b8a6` (Teal) | `#0f766e` |
| **Botanical Matcha** | Study labs, notes, knowledge bases | `#0d9488` / `#14b8a6` | `#0f766e` | `#d97706` / `#f59e0b` (Amber) | `#b45309` |
| **Terracotta Studio** | Habit trackers, momentum, streaks | `#ea580c` / `#fb923c` | `#c2410c` | `#0d9488` / `#14b8a6` (Teal) | `#0f766e` |
| **Violet Press** | Design tools, creative & media apps | `#7c3aed` / `#a78bfa` | `#5b21b6` / `#7c3aed` | `#e11d48` / `#fb7185` (Rose) | `#be123c` |

*Rule:* Use **Stationery Indigo** unless the user requests a different mood or domain theme. Every custom accent MUST define all three paired tokens (`base`, darker `ledge`, translucent `soft`) for both light and dark modes.

---

## 3. Geometry, Elevation & Component Grammar

### Border Radius Scale
- **Hero / Summary Cards**: `22px`
- **Standard Cards, Trays, Modals**: `18px`
- **Choice Tiles, Inputs, Primary CTAs**: `14px–16px`
- **Standard Buttons, Nav Items, Mode Switcher**: `12px–14px`
- **Compact Pills, Brand Mark, Small Tabs**: `8px–10px`
- **Keycap Hints / Badges / HUD Pills / Progress Bars**: `6px` (kbd) or `999px` (pill)

### Signature Component Patterns
1. **Studio Shell**: Left rail (`260–284px`, `--sidebar-bg`, `2px` right border) + `58px` topbar (`--card-bg`, `2px` bottom border) + optional `52px` filter/progress toolbar (`--surface`, `2px` bottom border) + centered workspace (`--bg`).
2. **Brand Mark**: `30×30px` rounded-`10px` square in `--accent` with white `800`-weight glyph and `0 3px 0 var(--accent-ledge)`.
3. **3D Keycap Button**:
   - Neutral: `--card-bg`, `2px solid var(--border)`, `0 3px 0 var(--ledge)` (or `0 4px 0` for large CTAs).
   - Primary CTA: `--success` (or `--accent`), white uppercase `800`-weight label (`letter-spacing: 0.05em`), `0 4px 0 var(--success-ledge)`.
   - Hover: `translateY(-1px)`, ledge `+1px`. Active: `translateY(2px..3px)`, ledge `0 1px 0`.
4. **Segmented Mode Switcher**: Recessed `--surface` tray (`border: 2px solid var(--border)`, `padding: 3px`, `border-radius: 14px`). Inactive items are flat `--muted`; active item pops up as a **solid filled** `--accent` 3D keycap (`background: var(--accent); color: #fff; border-color: var(--accent); box-shadow: 0 3px 0 var(--accent-ledge)` — never an outlined ghost pill).
5. **Interactive Choice / Option Tiles**: `--card-bg`, `2px solid var(--border)`, `border-radius: 16px`, `0 4px 0 var(--ledge)`, optional leading `26×26px` monospace keycap badge (`1`, `2`, `A`, `B`). Selected state switches to `--accent` border, `--accent-soft` fill, `0 4px 0 var(--accent-ledge)`.
6. **Feature / Detail Cards**: `--card-bg`, `2px solid var(--border)`, `border-radius: 18px`, `0 4px 0 var(--border)`, optional **`4px` colored top accent stripe** (`border-top: 4px solid var(--accent)` or category color).
7. **Glossy Tactile Progress Bar**: `14–16px` tall `999px` track (`--border` with subtle inner shadow), spring-animated fill with a `4px` translucent white specular highlight strip (`rgba(255,255,255,0.34)`) along its top edge.
8. **Momentum HUD Pills & Status Banners**:
   - Topbar HUD pills (`999px`, `2px` border, `800` weight) in `--warn-soft` (points/streaks) or `--success-soft` (combos/live status).
   - Feedback banners/footers in `--success-soft` / `--danger-soft` / `--warn-soft` with matching `2px` border, circular `24px` solid status icon, high-contrast `--success-text` / `--danger-text` / `--text` typography (never faded opacity), and crisp slide-up entrance.
9. **Recessed Inputs**: `2px solid var(--border)`, `border-radius: 14px–16px`, `--card-bg` or `--surface`, subtle top inset shadow; on `:focus`, border turns `--accent` with a crisp `0 0 0 4px var(--accent-soft)` halo.
10. **Choice Controls & Tactile Popover Select (Never Raw `<select>`)**:
    - **2–4 short options with horizontal room**: prefer a **Segmented Mode Switcher** over a dropdown.
    - **Tight header space or 4+ options (dropdown needed)**: build a **custom ARIA listbox popover** — NEVER a raw native `<select>` (Web) or unstyled system wheel/spinner (iOS/Android):
      - *Trigger*: compact 3D keycap button (`border: 2px solid var(--border)`, `border-radius: 10px–12px`, `0 3px 0 var(--ledge)`, `font-weight: 700`, `aria-haspopup="listbox"`, `aria-expanded`) with an inline SVG chevron that rotates `180deg` with `--ease-spring` when open.
      - *Popover Menu*: `--card-bg`, `2px solid var(--border)`, **`border-top: 4px solid var(--accent)`**, `border-radius: 16px`, `box-shadow: 0 6px 0 var(--ledge), 0 18px 40px rgba(28, 25, 23, 0.22)`, spring-pop entrance (`tooltipPop 0.16s var(--ease-spring)`). **Important**: never put `overflow: hidden` on cards or headers containing a popover menu (use `overflow: visible` or portal to `body`) so the open menu is never clipped.
      - *Option Rows & Keyboard*: container MUST have `role="listbox"` and items MUST have `role="option"` + `aria-selected="true|false"` (`border-radius: 10px`, `padding: 8px 11px`, `--hover-bg` on hover, `--pill-active` + `--accent` bold + checkmark when selected). Always wire `Escape` key to close the menu, `ArrowUp`/`ArrowDown`/`Enter` to navigate, and click-outside to dismiss.
    - **Toggles & Checkboxes**: NEVER render raw browser `<input type="checkbox">` / `<input type="radio">` / `<input type="range">` — use custom tactile switches (`role="switch"`, `2px` border, keycap thumb with hard ledge) or custom keycap checkboxes.

---

## 4. Cross-Platform Implementation Mapping

| Concept | Web (CSS) | iOS (SwiftUI) | Android (Jetpack Compose) |
| :--- | :--- | :--- | :--- |
| **Tokens** | `:root` + `[data-theme="dark"]` on `<html>` (respect existing `data-theme` on load) | `Color` assets (Light/Dark) in `TactileTokens` enum | `CompositionLocalOf<TactilePalette>` (Light/Dark) |
| **3D Ledge** | `box-shadow: 0 4px 0 var(--ledge)` (0 blur!) | Background `RoundedRectangle` offset `y: +4` in `var(--ledge)` behind face | `Box` with bottom ledge `RoundedCornerShape` + `padding(bottom = 4.dp)` |
| **Press Physics** | `:active { transform: translateY(3px); box-shadow: 0 1px 0 ... }` | Custom `ButtonStyle` reading `configuration.isPressed` → `.offset(y: isPressed ? 3 : 0)` | `MutableInteractionSource` + `collectIsPressedAsState()` → `animateDpAsState` offset |
| **Borders** | `border: 2px solid var(--border)` | `.overlay(RoundedRectangle(cornerRadius: r).stroke(border, lineWidth: 2))` | `.border(2.dp, palette.border, RoundedCornerShape(r))` |
| **Motion** | `--ease-crisp` (90ms) / `--ease-spring` (260ms) | `.animation(.easeOut(duration: 0.09))` / `.spring(response: 0.32, dampingFraction: 0.68)` | `tween(90, easing = FastOutSlowInEasing)` / `spring(dampingRatio = 0.65f)` |
| **Dropdowns** | Custom ARIA `button[aria-haspopup="listbox"]` + floating `role="listbox"` popover (`border-top: 4px solid var(--accent)`, `0 6px 0 var(--ledge)`) — NEVER raw `<select>` | Custom keycap trigger + tactile popover / custom sheet (avoid `.pickerStyle(.wheel)`) | Custom `TactileDropdown` (`2.dp` border, `cardBg`, `0.dp` elevation + bottom ledge; avoid Material `Spinner`) |
| **Tactile FX** | Optional Web Audio synth + DOM particle burst | `UIImpactFeedbackGenerator(.light / .medium)` + `UINotificationFeedbackGenerator` | `LocalHapticFeedback.current.performHapticFeedback(...)` |

For copy-pasteable starter implementations, see:
- [Web Tokens & Primitives](references/web-tokens.css)
- [Example Color Palettes](references/palettes.md)
- [iOS SwiftUI Guide](references/ios-swiftui.md)
- [Android Jetpack Compose Guide](references/android-compose.md)

---

## 5. Forbidden Anti-Patterns (Instant Fail)

NEVER generate any of the following when applying Tactile Studio:
- **Pure `#ffffff` or `#f9fafb` page backgrounds** in light mode, or **`#000000` / `#0a0a0a`** in dark mode. Always use `#faf8f4` (light) and `#12151f` (dark).
- **Blurry drop shadows** (`box-shadow: 0 4px 12px rgba(0,0,0,0.1)` or `shadow-md`/`shadow-lg`) on buttons, pills, or standard cards. Ledges MUST have `0` blur.
- **Glassmorphism** (`backdrop-filter: blur(...)`), translucent frosted panels, neon glows, or decorative background gradients.
- **`1px` hairline borders** on cards, buttons, inputs, or pane dividers. Always use `2px` (or `1.5px` for tiny micro-badges).
- **Flat buttons without keycap physics** — every button, tile, and pill MUST have a visible resting bottom ledge AND an `:active` pressed state that depresses `translateY` and shrinks the ledge.
- **Raw native OS/browser form chrome** — NEVER use native `<select>` / `<option>` dropdowns, or unstyled `<input type="checkbox">`, `<input type="radio">`, `<input type="range">`. Always build custom Tactile Studio ARIA popover menus, tactile switches, and keycap checkboxes.
- **Generic Tailwind defaults** (`#3b82f6` blue, `#6366f1` without `#3730a3` ledge, thin `font-weight: 400` buttons, `border-radius: 4px–6px` sharp boxes).

---

## 6. Pre-Delivery Self-Check

Before finalizing any UI output, verify every item:
- [ ] Light mode canvas is `#faf8f4` and dark mode canvas is `#12151f` (both defined with `[data-theme="dark"]` or platform equivalent).
- [ ] Structural borders are `2px solid var(--border)` (no `1px` hairlines on cards/buttons/dividers).
- [ ] Every interactive button, pill, chip, and tile has a hard `0 Npx 0` bottom ledge (`0` blur) with hover lift and active press depression.
- [ ] Primary typography uses bold `700`–`800` weights for headings/buttons and `11px` uppercase `800` kickers/labels.
- [ ] Zero raw native `<select>` dropdowns or unstyled native checkboxes/radios/sliders; every custom dropdown has `aria-haspopup="listbox"`, `aria-expanded`, `role="listbox"`, `role="option"`, `Escape`-key close, and `overflow: visible` on ancestor cards.
- [ ] No glassmorphism, no blurry button/card shadows, and `prefers-reduced-motion: reduce` is handled.
- [ ] Keep CSS/JS lean by reusing shared token/primitive classes (avoid duplicating per-card CSS rules).
