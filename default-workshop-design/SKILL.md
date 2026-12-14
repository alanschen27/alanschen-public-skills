---
name: default-workshop-design
description: >-
  Design, scaffold, or refine internal workshop/workbench web apps, review
  consoles, research hubs, and three-pane UIs surfacing agent-gathered data.
---

# Default Workshop Design

Blueprint for building high-signal **internal tools** and **workbench ("workshop") web apps** where AI agents gather, synthesize, and verify information in the background, and humans consume, inspect, and act on it through structured visual mediums rather than scrolling through chat logs.

---

## 1. Core Philosophy: Beyond the Chat Wall

Chat is effective for **expressing intent and steering**, but poor for **scanning, comparing, triaging, and verifying** multi-part information.

1. **Promote Agent Outputs to Visual Mediums:** Never dump long walls of markdown prose when a table, diff, timeline, comparison matrix, or status grid communicates the answer in 3 seconds.
2. **Design for the Human Decision Loop:** Every screen should answer three questions immediately:
   - *What is the current state / bottom line?*
   - *What needs my attention or decision right now?*
   - *Why should I trust this (where did the agent get it)?*
3. **Direct Manipulation Over Re-Prompting:** Routine actions (filter, sort, group, approve, reject, dismiss, pin, compare, re-run) must be 1-click UI controls—never force the user to type a chat message to perform a structured operation.
4. **Chat as a Companion, Not the Container:** If chat or agent steering is included, keep it scoped (e.g., an inline command bar, a center console mode, or a contextual action) while structured visual artifacts remain the primary surface.

---

## 2. Canonical Spatial Architecture: Three-Pane Workbench

Default to a **Three-Pane Workbench Layout** (Navigation–Canvas–Inspector) with independent pane scrolling and collapsible side panes. See [references/layout-patterns.md](./references/layout-patterns.md) for wireframes, dimensions, CSS Grid tokens, and responsive collapse rules.

| Pane | Role | Typical Contents |
| :--- | :--- | :--- |
| **Left Pane** *(Navigation / Scope Sidebar)* | Orientation & switching | Workspaces, agent runs/jobs, entity lists, saved views, status counts, global filters |
| **Center Pane** *(Primary Workspace / Console)* | Main work & visual synthesis | Structured views (tables, cards, timelines, matrices, diffs, canvases) or hybrid interactive console |
| **Right Pane** *(Inspector / Detail Drawer)* | Contextual deep-dive | Selected item details, source citations, raw agent payloads/traces, diffs, metadata, approval/edit controls |

### Key Structural Rules
- **Preserve Center Context:** Clicking an item in the center opens or updates the Right Inspector without navigating away or losing scroll position.
- **Independent Scrolling:** Each pane scrolls independently inside a `100vh` application shell (no whole-page scroll trapping).
- **URL-Synced State:** Persist active view, filters, and selected item ID in URL query parameters so views are shareable and reload-safe.
- **Collapsible Chrome:** Allow collapsing Left and/or Right panes (and auto-collapsing the Right Inspector when nothing is selected) to maximize canvas space.

---

## 3. Visual Medium Selection Matrix

Match the shape of the agent-gathered data to the highest-signal visual representation:

| Information Shape | Preferred Visual Medium | Avoid |
| :--- | :--- | :--- |
| **Multi-item findings, triage, issues** | Dense sortable/filterable table or status-grouped card grid with severity/status pills | Numbered markdown bullet lists |
| **Options, vendors, PRs, approaches** | Side-by-side comparison matrix with highlighted deltas and a recommendation badge | Sequential prose paragraphs |
| **Code, config, or document revisions** | Split or unified diff viewer with inline annotations | Full before/after text blocks |
| **Chronology, agent runs, pipelines** | Timeline, stepper, or directed workflow graph (DAG) with duration & status per step | Raw timestamped log dumps |
| **Health, coverage, rollups** | Compact KPI summary strip (3–5 metrics max) + sparklines or progress bars | Oversized decorative dashboards |
| **Entity deep-dive (repo, user, ticket)** | Structured dossier card + tabbed detail sections in the Right Inspector | Unstructured summary blobs |
| **Agent evidence & citations** | Clickable inline source chips opening exact excerpts/links in the Right Inspector | Unsourced claims or footnotes buried at bottom |

---

## 4. Digestibility & Trust Patterns

1. **BLUF Summary Strip (Top of Center Pane):**
   Start every view with a compact summary bar: key verdict/takeaway, item counts by status, blockers needing action, and data freshness (`Synced 2m ago` + manual refresh/re-run button).
2. **Three-Layer Progressive Disclosure:**
   - **Layer 1 (Glance — <3s):** Status pill, headline metric, 1-line takeaway.
   - **Layer 2 (Scan — <15s):** Structured table rows, grouped cards, or visual timeline.
   - **Layer 3 (Verify — On Demand):** Full text, raw JSON/logs, agent reasoning trace, and original source links in the Right Inspector.
3. **Explicit Provenance & Freshness:**
   Every AI-synthesized insight should surface:
   - **Freshness:** Timestamp or relative age of the last agent gather.
   - **Confidence / State:** `Verified`, `Inferred`, `Stale`, `Needs Review`, or `Failed`.
   - **Source Jump:** 1-click link to the underlying file, URL, query, or tool output.
4. **First-Class Empty, Loading, Stale, and Partial States:**
   - Show skeleton loaders matching the target visual layout (not generic spinners).
   - When an agent job is still running, stream partial structured results incrementally with a live progress indicator rather than blocking the whole screen.
   - Visually flag stale data and make re-running a single click.
5. **Power-User Ergonomics:**
   - Keyboard navigation (`j`/`k` or arrows for list selection, `Esc` to close inspector, `/` to focus filter, `Cmd+K` command palette).
   - Saved filter presets (e.g., `Needs Review`, `High Priority`, `Updated Today`).

---

## 5. Build Procedure

When asked to create or refactor a workshop/internal tool website:

1. **Clarify the Human Decision Loop:** Identify who uses the tool, what information agents collect, and what 2–4 concrete actions the human takes.
2. **Design the Data Contract First:** Define typed JSON schemas for agent outputs (structured entities, statuses, timestamps, source references) so the UI renders structured data rather than parsing freeform prose.
3. **Choose the Visual Mediums:** Pick the primary Center Pane view(s) from Section 3 and define what appears in the Right Inspector when a row/node/card is selected.
4. **Scaffold the Three-Pane Shell:** Implement the layout using [references/layout-patterns.md](./references/layout-patterns.md). If the user has an active aesthetic/design-system skill (e.g., `tactile-studio`), compose it for colors, typography, borders, and surfaces while keeping this skill's spatial and information architecture.
5. **Wire Actions & Provenance:** Add inline filters, status/review actions, refresh triggers, and source links in the Right Inspector.
6. **Run the Workshop QA Checklist:**
   - [ ] Can a user understand the current state in under 5 seconds without reading paragraphs?
   - [ ] Are all primary agent findings rendered in structured visual mediums (not chat bubbles or raw markdown walls)?
   - [ ] Does selecting an item populate the Right Inspector while preserving Center Pane scroll position?
   - [ ] Does every AI-generated finding show freshness and a path to verify its source?
   - [ ] Are loading, empty, error, and stale states cleanly handled?
   - [ ] Does the layout degrade gracefully on narrower viewports (inspector becomes slide-over drawer)?
