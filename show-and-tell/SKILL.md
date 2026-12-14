---
name: show-and-tell
description: >-
  Preview UI/UX changes, A/B layouts, visual critiques, and interactive state
  transitions (`generative_ui`) or capture evals. Not for pure backend, CLI,
  API, or non-visual tasks.
---

# Show and Tell (Interactive UI Previews Before Coding or Ticketing)

Never debate UI/UX changes in prose or ASCII boxes when you can show a live, interactive HTML preview built from the repository's real assets. Align visually in chat first, iterate until approved, and only then edit application code or file the locked-in ticket.

---

## When to Use / When NOT to Use

- **Use when:** Designing a new UI component, redesigning an existing card/table/row, comparing layout variants (A/B), tuning theme colors/contrast, previewing rendered platform/bot surfaces (e.g., GitHub PR review comments with `<details>` blocks, Slack/notification cards, status badges), or preparing a UI/UX ticket for downstream implementation.
- **Do NOT use when:** The task is pure backend, CLI, API, database, routing logic, or non-visual refactoring. Never emit an HTML widget for non-visual work.

---

## 4-Step Show-and-Tell Workflow

Read [references/preview-craft.md](references/preview-craft.md) for asset harvesting, semver versioning, responsive sizing, and stable-stage `.preview-stage` layout rules.

### 1. Harvest Real Assets First
Inspect the codebase around the target UI before writing HTML:
- Copy real SVG icons, border radii/widths/ledges, typography, and realistic domain data/copy (never lorem ipsum or generic placeholder boxes).
- **Preserve the existing UI baseline:** Clone the app's actual structural markup and interaction patterns, mapping colors to host semantic tokens, and layer **only** the proposed change on top.

### 2. Build & Embed Inline (`generative_ui`)
1. Read the `generative_ui` skill (`SKILL.md`) before writing the HTML artifact.
2. Save a self-contained `.html` file in the active conversation's artifact directory using `write_file` with `ArtifactMetadata` (`UserFacing: true`, `RequestFeedback: false`), versioned from `v0.1.1` (bump patch `0.1.2` for minor tweaks, minor `0.2.1` for overhauls; reserve `v1.0` for human-authorized finals).
3. Embed inline in chat via `<agent-embed src="file:///.../mock.html"></agent-embed>`.
4. Follow `generative_ui` constraints strictly:
   - Include `<script src="https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js"></script>`.
   - Use `<body class="bg-transparent text-[var(--foreground)] antialiased p-0 m-0">`.
   - Use host semantic tokens (`--card`, `--content`, `--foreground`, `--muted-foreground`, `--card-border`, `--primary`, `--error`).
   - **Never** declare `:root` color overrides, reference `--vscode-*` / `--app-*` tokens, or use `100vh` / `h-screen` / `min-h-screen` on top-level containers.
   - Keep inline widgets compact (`<= 450px` tall target) with no nested `overflow-y-auto` scroll boxes, adapting wide/fat assets to container width.

### 3. Make Variants & States Interactive
- **One design axis per preview:** Focus on a single design decision per preview; when workshopping copy or micro-UI, put `Today` (baseline), the user's proposal, and 2–3 alternatives in **at most one compact top toggle bar** using `<button type="button" aria-pressed="...">` (for state previews, use controls like `Live`, `Empty`, `Fallback`), and park secondary notes in a compact footer.
- **Preserve user-supplied copy verbatim** (fixing only obvious typos like `"is is"` → `"is"`) as the default **`Your exact wording`** option.
- Wire micro-interactions in inline JS; wrap variable-height views or hover overlays in a captionless `.preview-stage` canvas (dashed border, dot-grid, reserved `min-height`; hover overlays closed at rest).

### 4. Iterate, Lock, and Hand Off
- **Same-turn `ask_question`:** Emit `<agent-embed>` in the same turn as `ask_question` with a `(Recommended)` choice and write-in "Other" enabled. Confirm picks in plain text.
- **Multi-pick sessions:** Record agreed picks in a single versioned standalone side-pane artifact (`asset-sheet-v0.1.1.html` using `bg-[var(--background)]`) and link it in chat.
- **Do not edit application UI code** until the user explicitly approves a variant; then implement verbatim or file a locked-in downstream implementation ticket.

---

## Maintainer Eval Capture (Staging-Only)

When working inside the staging repository and asked to add a preview to eval cases, read `private/eval-capture.md` (excluded from public exports) and follow its 4-step **why → obfuscate → preview → approve** workflow.
