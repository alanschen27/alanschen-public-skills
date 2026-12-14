# Tactile Studio — Component Grammar & Cross-Platform Mapping

## Border Radius Scale

- **Hero / Summary Cards**: `22px`
- **Standard Cards, Trays, Modals**: `18px`
- **Choice Tiles, Inputs, Primary CTAs**: `14px–16px`
- **Standard Buttons, Nav Items, Mode Switcher**: `12px–14px`
- **Compact Pills, Brand Mark, Small Tabs**: `8px–10px`
- **Keycap Hints / Badges / HUD Pills / Progress Bars**: `6px` (kbd) or `999px` (pill)

---

## Signature Component Patterns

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

## Cross-Platform Implementation Mapping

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
- [Web Tokens & Primitives](web-tokens.css)
- [Example Color Palettes](palettes.md)
- [iOS SwiftUI Guide](ios-swiftui.md)
- [Android Jetpack Compose Guide](android-compose.md)
