# Preview Craft: Asset Harvesting, Versioning, and Stable-Stage Layout

## 1. Asset Harvesting & Baseline Preservation

Before writing any HTML, inspect the codebase around the target UI:
- **Real icons & SVGs:** Copy the project's actual SVG icons (e.g., `icons.ts`, `assets/`, provider/file-type badges) rather than drawing generic placeholder boxes or emoji.
- **Real geometry & typography:** Match the app's actual border radii, border widths, ledges, pill styles, spacing, and tabular numbers (e.g., `styles.css`).
- **Real domain data & copy:** Use realistic labels, model names, token counts, timestamps, and error/empty copy from the actual product—never lorem ipsum.
- **Preserve the existing UI baseline:** Never rebuild an existing screen or component as a flat, generic Tailwind wireframe. Clone the app's actual structural markup, card/table chrome, tactile borders/ledges, existing header controls (e.g., switches/filters), and interaction patterns (e.g., chevron-free expandable rows)—mapping colors to host semantic tokens—and layer **only** the proposed change on top so the user evaluates the delta in real context.

---

## 2. Artifact Versioning & Responsive Sizing

- **Artifact semver versioning:** Version draft preview artifacts starting at `v0.1.1` (e.g., `launch-options-v0.1.1.html` and a subtle `v0.1.1` badge). Bump the patch version (`0.1.2`, `0.1.3`) for minor adjustments and the minor version (`0.2.1`) for major overhauls. Reserve `1.0` strictly for breaking/finalized milestones explicitly authorized by a human (such as "approved and submitted" artifacts).
- **Responsive fat-asset sizing:** For wide/panoramic or mixed-aspect assets, adapt to container width—render a compact vertical list with letterboxed thumbnails when the surface is narrow or a side pane is open, and expand to a multi-column grid only when the surface is genuinely wide—while capping total widget height (`<= 450px`) so the preview never pushes the conversation out of view.

---

## 3. Single-Axis Variants & Stable `.preview-stage` Layout

- **Single-purpose options (one design axis per preview):** Each preview must focus on **one** design decision at a time (e.g., expanded-row details *or* progress-bar treatment—never two orthogonal option toggle groups in the same control bar). Keep unrelated UI pinned to the existing design until the current axis is locked in.
- **Include baseline + user's proposal + alternatives, and park secondary details below:** When workshopping copy or micro-UI changes, put the current state (`Today`), the user's proposed copy/idea, and 2–3 concrete alternatives in the single top toggle bar, keep an unchanged sibling row/element pinned as visual context, and surface secondary details (such as hover tooltip copy or trade-off notes) in a compact footer below the preview for follow-up rather than adding a second toggle group.
- **Toggle bar markup:** Include **at most one compact top toggle bar** using `<button type="button" aria-pressed="...">` to switch between **Layout variants** (e.g., `Inline Prefix` vs. `Own Line`) or **UI states** (e.g., `Live`, `High Load`, `Empty`, `Fallback`).
- **Wire up micro-interactions directly in inline JS** (expand/collapse detail rows, hover tooltips, selection states) so the user can test the UX in chat without reading code.
- **Preserve user-supplied copy verbatim (typo-fixed only):** When the user provides specific UI text and asks to preview it (e.g., *"Try this"*), render their exact wording—fixing only obvious typos like duplicate words (`"is is"` → `"is"`)—as the default **`Your exact wording`** option. Never silently rewrite or editorialize their copy; put any suggested improvements in separate, clearly labeled alternative toggle tabs.
- **Use a captionless `.preview-stage` canvas for hover overlays and variable-height views:** Wrap any preview whose variants change height (e.g., toggles with different row counts, expandable detail rows/trees, or hover popovers/tooltips) inside a subtle preview canvas backdrop (`.preview-stage` with a dashed border, light dot-grid, and a reserved `min-height` sized for the tallest state—with no text inside the canvas) so clicking toggles or expanding details never shifts the surrounding chat layout. Keep hover-tested overlays closed at rest so they open naturally on `:hover` / `:focus-within`.

---

## 4. Iteration, Asset Sheets, and Ticket Handoff

- **Recommend visual assets with same-turn `ask_question`:** When asking the user to choose among visual options, emit the inline `<agent-embed>` in the **same turn** as `ask_question` with a clear `(Recommended)` choice, concise selection options (or simple yes/no), and write-in feedback always available (never suppress the free-text "Other" write-in option). After the user answers, confirm their pick in plain text rather than re-rendering a redundant highlighted copy of the widget.
- **Standalone side-pane Asset Sheet for multi-pick sessions:** When a session locks in visual selections across one or more rounds, record agreed picks in a single versioned standalone side-pane HTML artifact (e.g., `asset-sheet-v0.1.1.html` using `bg-[var(--background)]`, a width-responsive grid ↔ compact vertical list, and capped preview heights). Link the file in chat so it opens in the side pane rather than re-embedding it inline, and bump to `v1.0` only when the human explicitly authorizes it as approved and submitted.
- **Do not edit application UI code** while iterating on the mock—refine the HTML widget in chat until the user explicitly approves a variant.
- **Once approved:**
  - If implementing directly, match the approved mock's layout, copy, and interactions.
  - If filing a downstream implementation ticket (e.g., a GitHub issue), record the exact locked-in decisions (chosen variant, edge-case behavior, exact formatting/color values) and optionally attach/link a standalone mock so downstream implementers build it verbatim.
