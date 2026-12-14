---
name: ide-plugin-preferences
description: >-
  Create, package, add side-pane/inline MCP UI, review plugin PRs, or
  add/update/audit preferences for plugins, MCP servers/Apps, skills, rules, and
  hooks.
---

# IDE Plugin Preferences

Tagged guidelines for building IDE/agent plugins, applied alongside official host docs (`plugin`, `mcp-app-development`, `agy-customizations`, `ui-plugin-navigation`).

## Tags

| Tag | Meaning | How to apply |
| :--- | :--- | :--- |
| `plugin-best-practices` | Backed by platform behavior/docs; ignoring causes bugs or broken UX. | Follow unless platform docs say otherwise. |
| `personal-preference` | Author's taste among valid options. | Default to it; defer to repo conventions or user instruction. |
| `antipatterns` | Known-bad patterns. | Avoid by default & flag in review. Only an explicit user instruction or host docs can override one. |

Tag by **substance**, record once (a hard platform requirement is `plugin-best-practices` even if phrased as "never"; a merely risky habit is `antipatterns`). **Precedence:** user instruction > host docs > `antipatterns` > `plugin-best-practices` > `personal-preference`. Verify host-specific claims against current docs/validator.

---

Read [references/detailed-guidelines.md](references/detailed-guidelines.md) for full rationales, edge-case notes, and examples.

## 1. Scope & packaging

- `plugin-best-practices` — **One coherent purpose per plugin.**
- `plugin-best-practices` — **Pick a unique plugin `name`.**
- `plugin-best-practices` — **Keep plugin & MCP server keys short; don't repeat plugin name in server key** (64-char tool-name limit).
- `plugin-best-practices` — **Only create subdirectories you use.**
- `plugin-best-practices` — **Validate manifest** via `agy plugin validate <dir> --strict`.
- `plugin-best-practices` — **Keep `description` honest and current.**
- `personal-preference` — **Author shareable plugins in their source repo**, symlinked into `~/.gemini/config/`.
- `personal-preference` — **Ship exactly 3 `suggestedPrompts`** showing concrete workflows.

## 2. Side pane & UI surfaces

- `plugin-best-practices` — **Use `ui://` resources with `text/html;profile=mcp-app`** for MCP App UIs.
- `plugin-best-practices` — **Make all arguments optional on `aux_pane`/`global` entrypoint tools** (handle `{}`).
- `plugin-best-practices` — **Declare every external origin in `_meta.ui.csp`.**
- `personal-preference` — **Ship app as one self-contained HTML file** (e.g., Vite + `vite-plugin-singlefile`).
- `plugin-best-practices` — **Use `@modelcontextprotocol/ext-apps`** over hand-rolled `postMessage`.
- `plugin-best-practices` — **Return `content` and `structuredContent`**; serve >1 MiB via `visibility: ["app"]` (not a secrecy boundary).
- `personal-preference` — **Prefer `aux_pane` entrypoint** for dashboards/visualizers (`global` only if common).
- `personal-preference` — **Give every entrypoint a short `title` (1–2 words).**
- `personal-preference` — **Theme from host style variables** (`useHostStyles` / `applyHostStyleVariables`).
- `antipatterns` — **Putting secrets or answers the model should never see in any tool result** (`content` or `structuredContent`).

## 3. Skills, rules & hooks inside plugins

- `plugin-best-practices` — **Write `description` stating what it does + when to use it** (with trigger phrases).
- `plugin-best-practices` — **Keep `rules/AGENTS.md` short and always true.**
- `personal-preference` — **Keep `SKILL.md` lean; move bulk to `references/`.**
- `personal-preference` — **Use tagged, scannable lists** over long prose.
- `antipatterns` — **Duplicating platform docs inside a skill** (link/name official skills).

## 4. Lifecycle & safety

- `plugin-best-practices` — **Mutate install/enable/disable/uninstall via supported paths only** (host UI or `agy plugin ...`; never edit `config.json`).
- `plugin-best-practices` — **Default delegated/external tools to read-only** (opt-in for edits/shell).
- `plugin-best-practices` — **Link plugin pages with `customization://<dir>`, never `plugin://`.**
- `antipatterns` — **Hard-coding absolute, user-specific paths** in shipped plugin files.

---

## Maintaining this skill

1. Tag by substance (`plugin-best-practices`, `personal-preference`, `antipatterns`); ask if unclear and avoid duplicates.
2. Add under the closest section as ``- `<tag>` — **Short imperative rule.** One-line reason.`` (update `references/detailed-guidelines.md` too).
3. Keep **public-safe** (no internal names, private URLs, or employer jargon).
4. In reviews, report findings grouped by tag, `antipatterns` first.
