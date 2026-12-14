# IDE Plugin Preferences — Detailed Guidelines & Rationales

Full rationales, edge-case notes, and examples for the tagged rule index in [SKILL.md](../SKILL.md).

---

## 1. Scope & packaging

- `plugin-best-practices` — **One coherent purpose per plugin.** Group by external service, artifact/file type, or recurring role. Bundling unrelated capabilities (a kitchen-sink `utils` plugin) forces an all-or-nothing toggle.
- `plugin-best-practices` — **Pick a unique plugin `name`.** Plugin names share one global namespace; check installed plugins for collisions before settling on one.
- `plugin-best-practices` — **Keep plugin and MCP server keys short, and don't repeat the plugin name in the server key.** Antigravity already namespaces bundled servers as `<plugin>_<server-key>`, and the generated tool-name prefix counts toward a 64-character tool-name limit. Long prefixes silently stop longer tool names from loading.
- `plugin-best-practices` — **Only create the subdirectories you use** (`skills/`, `agents/`, `rules/AGENTS.md`, `mcp_config.json`, `hooks.json`, `assets/`).
- `plugin-best-practices` — **Validate the manifest instead of guessing fields.** Use only fields from the host's published `plugin.json` schema, and run `agy plugin validate <dir> --strict` so ignored fields, skipped files, and name-length problems surface before shipping.
- `plugin-best-practices` — **Keep `description` honest and current.** It is what users read before installing and what Marketplace search matches.
- `personal-preference` — **Author shareable plugins in their source repo**, then symlink them into the host's config directory, rather than editing copies under `~/.gemini/config/`.
- `personal-preference` — **Ship exactly 3 `suggestedPrompts`** that show concrete, distinct workflows rather than generic "help me with X".

---

## 2. Side pane & UI surfaces

- `plugin-best-practices` — **Use `ui://` resources with MIME type `text/html;profile=mcp-app`** for MCP App UIs. Any other `resourceUri` scheme gets the UI metadata dropped.
- `plugin-best-practices` — **Make every argument optional on tools with an `aux_pane` or `global` entrypoint.** Manual launches from the side pane `+` menu or the sidebar call the tool with `{}`, so return a sensible default view for empty input. (Other entrypoint types, such as file-based ones, receive their own payload.)
- `plugin-best-practices` — **Declare every external origin in `_meta.ui.csp`.** The default CSP blocks external scripts and styles, and an undeclared CDN load renders a blank pane with no obvious error.
- `personal-preference` — **Ship the app as one self-contained HTML file** (for example Vite + `vite-plugin-singlefile`) rather than declaring CDN origins, so the UI's own scripts and styles load without CDN dependencies or CSP exceptions. (Runtime calls to external origins still need CSP declarations.)
- `plugin-best-practices` — **Use the MCP Apps SDK** (`@modelcontextprotocol/ext-apps`) instead of a hand-rolled `postMessage` bridge.
- `plugin-best-practices` — **Return both `content` (for the model) and `structuredContent` (for the app).** In the Antigravity app, persisted tool results are capped at ~1 MiB, so serve large data from an app-only tool (`visibility: ["app"]`). Not every host honors `visibility` (the `agy` CLI may expose app-only tools to the model), so never rely on it for secrecy.
- `personal-preference` — **Prefer a side-pane (`aux_pane`) entrypoint** for any plugin with a persistent dashboard or visualizer, so it can be opened directly from the side pane's `+` menu and re-driven by later tool calls. Add a `global` entrypoint only if full-page use is genuinely common.
- `personal-preference` — **Give every entrypoint an explicit, short `title`** (1–2 words) instead of falling back to the raw tool name.
- `personal-preference` — **Theme from host style variables** (`useHostStyles` / `applyHostStyleVariables`) so the pane matches light and dark modes, then layer the plugin's own design system on top.
- `antipatterns` — **Putting secrets or answers in any tool result** (`content` *or* `structuredContent`) you don't want the model to see. `structuredContent` is not a privacy boundary.

---

## 3. Skills, rules & hooks inside plugins

- `plugin-best-practices` — **Write a skill `description` that says both what it does and when to use it**, including trigger phrases. Agents choose skills from the description alone, so vague names or descriptions (`helper`, "useful utilities") never trigger, or trigger on everything.
- `plugin-best-practices` — **Keep `rules/AGENTS.md` short and always true.** Rules are always on while the plugin is enabled and cost context on every turn.
- `personal-preference` — **Keep `SKILL.md` lean and move bulk to `references/`** (tables, recipes, long examples) so the agent loads detail only when it needs it.
- `personal-preference` — **Use tagged, scannable lists** (like this file) over long prose for preference- or rule-style skills.
- `antipatterns` — **Duplicating platform docs inside a skill.** Link to or name the official skill instead. Copies drift.

---

## 4. Lifecycle & safety

- `plugin-best-practices` — **Change install/enable/disable/uninstall state through supported paths only:** the host UI (Customizations page, Marketplace card) or the documented CLI (`agy plugin install | enable | disable | uninstall`). Never hand-edit the host's `config.json` or call state-mutation RPCs from a shell: that bypasses live reload and can overwrite settings and permission grants.
- `plugin-best-practices` — **Default delegated or external tools to read-only.** Require explicit opt-in for file edits or shell execution.
- `plugin-best-practices` — **Link to a plugin's page with `customization://<dir>`, never `plugin://`.** `plugin://` links aren't handled and render as dead text.
- `antipatterns` — **Hard-coding absolute, user-specific paths** (home directories, usernames) in shipped plugin files. Resolve paths relative to the plugin root or from the environment.
