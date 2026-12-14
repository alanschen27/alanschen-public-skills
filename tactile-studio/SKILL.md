---
name: tactile-studio
description: >-
  Apply 2px borders, 3D keycap ledges, jewel accents, and spring motion when
  designing or building Web, iOS, or Android UI that should use the Tactile Studio aesthetic.
---

# Tactile Studio Design System

**Tactile Studio** blends Japanese stationery and editorial paper with mechanical keycap physics: real thickness, crisp `2px` outlines, zero-blur ledges, and spring motion. **Mandatory** whenever active—never drift into generic SaaS/Tailwind aesthetics.

---

## 1. Visual Philosophy (5 Non-Negotiable Laws)

1. **Warm Paper Light / Midnight Slate Dark (Never Pure `#fff` or `#000` Canvas):** Light uses `#faf8f4` canvas, `#f1ede4` rail, `#f5f1e8` recessed trays, `#ffffff` *only* on elevated cards/keycaps. Dark uses `#12151f` → `#171b27` → `#1b2030` → `#22283a` with `#f3f1ec` ink. Support both via semantic tokens (include a theme toggle for full screens/apps).
2. **Crisp `2px` Structural Borders:** `2px solid var(--border)` (`2pt`/`2dp` on mobile) on all cards, buttons, inputs, dividers, toolbars, drawers (`1.5px` on tiny micro-pills/badges/kbd hints; never `1px` hairlines).
3. **Zero-Blur 3D Keycap Ledges & Press Physics:** Controls sit on a hard `0 Npx 0 var(--ledge)` (`0` blur). Hover or keyboard focus lifts `-1px` (`+1px` ledge, `--accent` border); `:active` depresses `+2px..+3px` (`0 1px 0` ledge, or `0 0.5px 0` for small pills); disabled sits flat (`translateY(2px)`, no ledge, `--border` fill, `--muted` text). Static cards and prompt boxes use a subtle hard bottom edge (`0 4px 0 var(--border)` or `0 6px 0 var(--border)` for hero cards); only floating overlays add ambient shadow (`0 6px 0 var(--ledge), 0 18px 40px rgba(28,25,23,0.22)`).
4. **Bold, Scannable Typography & Micro-Chrome:** Headings, buttons, pills, and tabs use `700`–`800` weight (`-0.015em` title tracking); kickers/labels use `11px` uppercase `800` (`0.06em–0.08em` tracking) in `--muted` (or `--accent` on `--accent-soft` pill); indices/counts/shortcuts use monospace `700` keycap chips. Optional editorial serif is for long-form prose only.
5. **Two Easing Curves, Zero Sluggishness:** **Crisp** (`cubic-bezier(0.2, 0.8, 0.2, 1)`, `80–120ms` press/hover, `200–260ms` drawer/tab/panel entrance) and **Spring** (`cubic-bezier(0.34, 1.56, 0.64, 1)`, `160–420ms` popovers, chevron rotation, progress bar fills, badge pops, and celebration cards). Always respect `prefers-reduced-motion: reduce` (see [references/web-tokens.css](references/web-tokens.css)).

---

## 2. Core Palette & Elevation Summary

- **Paired-Token Rule:** Every accent defines `base`, darker `-ledge`, and translucent `-soft` for light & dark. Default preset: **Stationery Indigo** (`#4f46e5`/`#818cf8` accent, `#0d9488`/`#14b8a6` Teal CTA) over `#faf8f4`/`#12151f` surfaces.

---

## 3. References (Read as Needed)

| File | When to Read |
| :--- | :--- |
| [references/design-tokens.md](references/design-tokens.md) | Full surface, semantic, jewel-spectrum, and theme-preset hex tables |
| [references/component-grammar.md](references/component-grammar.md) | Radius scale, 10 component recipes (incl. ARIA popover select), Web/iOS/Android mapping |
| [references/web-tokens.css](references/web-tokens.css) | Copy-pasteable CSS custom properties and core primitive classes |
| [references/palettes.md](references/palettes.md) | Full CSS overrides for Matcha, Terracotta Studio, and Violet Press |
| [references/ios-swiftui.md](references/ios-swiftui.md) | SwiftUI tokens, `ButtonStyle` press physics, and haptics |
| [references/android-compose.md](references/android-compose.md) | Jetpack Compose `CompositionLocal` palette, ledge modifiers, and haptics |

---

## 4. Forbidden Anti-Patterns (Instant Fail)

- **Pure `#ffffff`/`#f9fafb` (light) or `#000000`/`#0a0a0a` (dark) page canvases** (`#faf8f4` / `#12151f` only).
- **Blurry drop shadows** (`shadow-md`/`shadow-lg`, `0 4px 12px ...`) on buttons, pills, or standard cards (`0` blur required).
- **Glassmorphism** (`backdrop-filter: blur(...)`), frosted panels, neon glows, or decorative gradients.
- **`1px` hairline borders** on cards, buttons, inputs, or dividers (`2px` structural; `1.5px` micro-badges).
- **Flat buttons without keycap physics** (must have resting ledge + `:active` depression).
- **Raw native form chrome** — NEVER use `<select>`/`<option>` or unstyled `<input type="checkbox|radio|range">`; use custom ARIA popover menus, tactile switches, and keycap checkboxes.
- **Generic Tailwind defaults** (`#3b82f6`, `#6366f1` without `#3730a3` ledge, `400`-weight buttons, `4px–6px` sharp boxes).

---

## 5. Pre-Delivery Self-Check

- [ ] Light `#faf8f4` and dark `#12151f` canvases defined (`[data-theme="dark"]` or platform equivalent).
- [ ] `2px solid var(--border)` structural borders (no `1px` hairlines).
- [ ] Every button, pill, chip, and tile has a `0 Npx 0` (`0`-blur) ledge with hover lift and `:active` press.
- [ ] `700`–`800` headings/buttons and `11px` uppercase `800` kickers/labels.
- [ ] Zero raw `<select>` or unstyled checkboxes/radios/sliders; custom dropdowns have `aria-haspopup="listbox"`, `aria-expanded`, `role="listbox"`, `role="option"`, `Escape` close, and `overflow: visible` on ancestors.
- [ ] No glassmorphism, no blurry shadows, and `prefers-reduced-motion: reduce` handled.
- [ ] Reuse shared token/primitive classes (no duplicated per-card CSS).
