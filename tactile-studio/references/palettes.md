# Tactile Studio — Example Color Palettes

All Tactile Studio palettes share the same **Warm Paper Light** (`#faf8f4` → `#f1ede4` → `#f5f1e8` → `#ffffff`) and **Midnight Slate Dark** (`#12151f` → `#171b27` → `#1b2030` → `#22283a`) neutral surfaces so borders (`2px solid var(--border)`) and neutral keycap ledges (`--ledge`) remain consistent.

To apply a preset, include `web-tokens.css` first and add `data-palette="<name>"` to `<html>`.

---

## 1. Stationery Indigo *(Canonical Default)*
**Mood:** Crisp Japanese stationery & mechanical keycaps.  
**Best for:** Developer tools, AI IDEs, productivity apps, general dashboards.

- **Light:** Accent `#4f46e5` (ledge `#3730a3`), CTA `#0d9488` (ledge `#0f766e`), Warn `#ea580c` (ledge `#c2410c`), Danger `#e11d48` (ledge `#be123c`).
- **Dark:** Accent `#818cf8` (ledge `#4f46e5`), CTA `#14b8a6` (ledge `#0f766e`), Warn `#fb923c` (ledge `#c2410c`), Danger `#fb7185` (ledge `#be123c`).

*(Built into `:root` and `[data-theme="dark"]` in `web-tokens.css` — no override needed.)*

---

## 2. Botanical Matcha *(Editorial & Study)*
**Mood:** Calm ink-on-linen notebook with teal & amber highlights.  
**Best for:** Study sheets, flashcard studios, reading apps, knowledge bases.

```css
[data-palette="matcha"] {
  --accent: #0d9488;
  --accent-ledge: #0f766e;
  --accent-soft: rgba(13, 148, 136, 0.12);
  --pill-active: #ccfbf1;
  --pill-active-text: #0f766e;
  --hover-bg: rgba(13, 148, 136, 0.08);

  --success: #d97706;
  --success-ledge: #b45309;
  --success-soft: rgba(217, 119, 6, 0.12);
  --success-text: #b45309;
}

[data-theme="dark"][data-palette="matcha"] {
  --accent: #14b8a6;
  --accent-ledge: #0f766e;
  --accent-soft: rgba(20, 184, 166, 0.16);
  --pill-active: rgba(20, 184, 166, 0.22);
  --pill-active-text: #5eead4;
  --hover-bg: rgba(20, 184, 166, 0.14);

  --success: #f59e0b;
  --success-ledge: #b45309;
  --success-soft: rgba(245, 158, 11, 0.16);
  --success-text: #fcd34d;
}
```

---

## 3. Terracotta Studio *(Momentum & Habits)*
**Mood:** Energetic tactile craft bench with warm tangerine keycaps.  
**Best for:** Habit trackers, streak counters, workout/focus timers, task boards.

```css
[data-palette="terracotta"] {
  --accent: #ea580c;
  --accent-ledge: #c2410c;
  --accent-soft: rgba(234, 88, 12, 0.12);
  --pill-active: #ffedd5;
  --pill-active-text: #9a3412;
  --hover-bg: rgba(234, 88, 12, 0.08);
}

[data-theme="dark"][data-palette="terracotta"] {
  --accent: #fb923c;
  --accent-ledge: #c2410c;
  --accent-soft: rgba(251, 146, 60, 0.16);
  --pill-active: rgba(251, 146, 60, 0.22);
  --pill-active-text: #fed7aa;
  --hover-bg: rgba(251, 146, 60, 0.14);
}
```

---

## 4. Violet Press *(Creative & Media)*
**Mood:** Bold risograph print studio with violet & rose jewel accents.  
**Best for:** Design tools, audio/video editors, creative portfolios, publishing studios.

```css
[data-palette="violet-press"] {
  --accent: #7c3aed;
  --accent-ledge: #5b21b6;
  --accent-soft: rgba(124, 58, 237, 0.11);
  --pill-active: #ede9fe;
  --pill-active-text: #4c1d95;
  --hover-bg: rgba(124, 58, 237, 0.08);

  --success: #e11d48;
  --success-ledge: #be123c;
  --success-soft: rgba(225, 29, 72, 0.11);
  --success-text: #be123c;
}

[data-theme="dark"][data-palette="violet-press"] {
  --accent: #a78bfa;
  --accent-ledge: #7c3aed;
  --accent-soft: rgba(167, 139, 250, 0.16);
  --pill-active: rgba(167, 139, 250, 0.22);
  --pill-active-text: #ede9fe;
  --hover-bg: rgba(167, 139, 250, 0.14);

  --success: #fb7185;
  --success-ledge: #be123c;
  --success-soft: rgba(251, 113, 133, 0.16);
  --success-text: #fda4af;
}
```

---

## Creating a Custom Palette
1. **Never replace the neutral surfaces** (`#faf8f4` / `#12151f` canvas, `2px` borders, hard `--ledge`).
2. **Always define triads**: every accent needs `base`, a 20–30% darker `ledge` (for zero-blur 3D extrusion), and a `0.11–0.16` alpha `soft` tint.
3. **Verify contrast in both modes**: dark-mode accents should be one shade lighter (e.g., Tailwind 400 vs 600) while keeping a rich darker ledge so keycaps stay crisp on `#22283a`.
