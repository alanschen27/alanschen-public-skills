# Workshop Layout Patterns & Implementation Reference

Concrete spatial blueprints, CSS Grid tokens, and archetypes for implementing `default-workshop-design`.

---

## 1. Three-Pane Workbench Wireframe

```text
+------------------------------------------------------------------------------+
| TOP BAR (48px): [App / Workspace]   [Global Search / Cmd+K]   [Freshness][⟳] |
+------------------+----------------------------------------+------------------+
| LEFT PANE        | CENTER PANE (Fluid Main Stage)         | RIGHT PANE       |
| (240px–280px)    |                                        | (360px–480px)    |
| Collapsible      | +------------------------------------+ | Toggleable /     |
|                  | | BLUF Summary Strip / KPI Pills     | | Resizable        |
| • Views          | +------------------------------------+ |                  |
| • Saved Filters  | | Filter Bar / View Switcher         | | Selected Item    |
| • Agent Runs     | +------------------------------------+ | Header & Status  |
|   - Run #42 (✓)  |                                        |                  |
|   - Run #41 (•)  | [ Primary Visual Medium:             ] | [Summary]        |
|                  | [ Table / Cards / Matrix / Timeline  ] | [Evidence/Links] |
| • Entities       | [ / Diff / Graph / Action Console    ] | [Raw Payload]    |
|   - Item A       |                                        |                  |
|   - Item B       |                                        | +--------------+ |
|                  |                                        | | Primary CTA  | |
|                  |                                        | | Approve/Edit | |
|                  |                                        | +--------------+ |
+------------------+----------------------------------------+------------------+
```

---

## 2. CSS Grid Shell & Responsive Breakpoints

Use a viewport-locked (`100dvh`) CSS Grid shell with independent vertical scrolling per pane:

```css
.workshop-shell {
  display: grid;
  height: 100dvh;
  grid-template-rows: 48px minmax(0, 1fr);
  grid-template-columns: var(--left-w, 260px) minmax(0, 1fr) var(--right-w, 400px);
  overflow: hidden;
}

.workshop-shell[data-left-collapsed="true"] {
  --left-w: 0px;
}

.workshop-shell[data-right-open="false"] {
  --right-w: 0px;
}

.workshop-topbar {
  grid-column: 1 / -1;
}

.workshop-pane {
  min-width: 0;
  min-height: 0;
  overflow-y: auto;
}

/* Tablet (<= 1100px): Right Inspector overlays as a slide-over drawer */
@media (max-width: 1100px) {
  .workshop-shell {
    grid-template-columns: var(--left-w, 240px) minmax(0, 1fr);
  }
  .workshop-inspector {
    position: fixed;
    inset: 48px 0 0 auto;
    width: min(440px, 92vw);
    z-index: 30;
    transition: transform 0.2s ease;
  }
  .workshop-shell[data-right-open="false"] .workshop-inspector {
    transform: translateX(100%);
    pointer-events: none;
  }
}

/* Mobile (<= 768px): Left Sidebar also becomes a slide-over drawer */
@media (max-width: 768px) {
  .workshop-shell {
    grid-template-columns: minmax(0, 1fr);
  }
  .workshop-sidebar {
    position: fixed;
    inset: 48px auto 0 0;
    width: min(280px, 85vw);
    z-index: 30;
    transition: transform 0.2s ease;
  }
  .workshop-shell[data-left-collapsed="true"] .workshop-sidebar {
    transform: translateX(-100%);
    pointer-events: none;
  }
}
```

---

## 3. Common Workshop Archetypes

Pick the closest archetype when scaffolding a new internal tool:

1. **Triage & Review Queue** *(e.g., PR/diff auditor, bug triager, alert digest)*
   - **Left:** Queues & severity filters (`Needs Review`, `Flagged`, `Approved`).
   - **Center:** Dense sortable table with inline status badges and keyboard `j`/`k` selection.
   - **Right:** Diff/details + agent rationale + `Approve` / `Reject` / `Request Re-run` actions.
2. **Research Synthesis Hub** *(e.g., competitor brief, codebase survey, vendor comparison)*
   - **Left:** Topics, briefs, and saved queries.
   - **Center:** Executive summary strip + comparison matrix or grouped takeaway cards.
   - **Right:** Source excerpts, citations, confidence notes, and raw retrieved documents.
3. **Agent Run & Pipeline Monitor** *(e.g., batch jobs, eval runs, multi-agent workflows)*
   - **Left:** Run history with status icons and timestamps.
   - **Center:** Step timeline / DAG + pass/fail breakdown + artifact previews.
   - **Right:** Step logs, tool call trace, latency/token metrics, and retry controls.
4. **Entity Dossier / Command Center** *(e.g., customer health, service overview, project hub)*
   - **Left:** Entity switcher with health indicators.
   - **Center:** Tabbed visual views (`Overview`, `Timeline`, `Dependencies`, `Actions`).
   - **Right:** Live activity feed, contextual agent Q&A, or quick-edit inspector.

---

## 4. Agent-to-UI Data Contract Pattern

Have agents emit structured payloads alongside optional human summaries so the UI never has to scrape markdown:

```ts
export interface WorkshopItem<TPayload = unknown> {
  id: string;
  title: string;
  summary: string;                // 1-2 sentence glanceable takeaway
  status: "ready" | "needs_review" | "approved" | "flagged" | "stale";
  confidence?: "high" | "medium" | "low";
  updatedAt: string;              // ISO-8601 timestamp for freshness badge
  tags: string[];
  sources: Array<{
    label: string;
    href?: string;
    excerpt?: string;
  }>;
  payload: TPayload;              // Domain-specific structured fields for visual rendering
}
```
