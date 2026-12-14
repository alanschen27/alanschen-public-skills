---
name: use-my-ubiquitous-language
description: >-
  Apply and manage the user's ubiquitous language glossary when naming concepts,
  writing specs/UI copy, or auditing terms, respecting codebase and industry
  names.
---

# Use My Ubiquitous Language

Maintains and applies a living, category-organized glossary of the user's preferred general terminology so conversations, design docs, specs, and new tools stay consistent and immediately intuitive.

---

## 1. Precedence Hierarchy (Override Rules)

The personal glossary is the **default vocabulary**, not an override for established naming. Always resolve terminology using this strict precedence order (highest to lowest):

1. **Specific Codebase Entity Reference** *(Highest)*
   Exact class names, database tables, API fields, modules, or domain entities already defined in the active repository. Never rename or obscure real code symbols in code, PRs, or debugging.
2. **Internal Team Terminology**
   Agreed-upon terms from team RFCs, architecture docs, product specs, or organizational glossaries.
3. **Established Industry Standard**
   Canonical technical, protocol, or domain terminology where diverging would cause ambiguity or break interoperability (e.g., HTTP methods, OAuth flows, standard design-pattern names).
4. **Personal Ubiquitous Language** *(Default Fallback)*
   Terms documented under [references/glossary/](./references/glossary/). Use these by default in design discussions, new specs, internal tools, UI labels, and greenfield naming whenever none of levels 1–3 supersede them.

### Bridging Rule
When a user's preferred term maps to a higher-precedence codebase, team, or industry term, **bridge the two explicitly once** (e.g., *"the Workshop view (`ConsoleLayout` in this repo)"*) and then use the authoritative term for technical precision while keeping explanations aligned with the user's mental model.

---

## 2. Category Index

Load only the category file(s) relevant to the current task:

| Category | File | Scope |
| :--- | :--- | :--- |
| **UI & Layouts** | [ui-and-layouts.md](./references/glossary/ui-and-layouts.md) | Interface patterns, panes, navigation, visual mediums, interaction terms |
| **Architecture & Systems** | [architecture-and-systems.md](./references/glossary/architecture-and-systems.md) | System components, services, data flows, infrastructure, sandboxes |
| **AI & Agent Workflows** | [ai-and-agent-workflows.md](./references/glossary/ai-and-agent-workflows.md) | Agents, orchestration, prompts, skills, evals, human-in-the-loop patterns |
| **Product & Process** | [product-and-process.md](./references/glossary/product-and-process.md) | Planning, specs, reviews, milestones, operational workflows |
| **Deprecated / Superseded** | [deprecated.md](./references/glossary/deprecated.md) | Retired or renamed terms across all categories, with pointers to replacements |

---

## 3. Applying the Glossary

Before writing a design doc, UI spec, architecture proposal, or new greenfield module:

1. Identify the relevant category file(s) from the Category Index above and read them.
2. Prefer the **Canonical Term** over loose synonyms when describing concepts covered by the glossary.
3. Avoid terms listed under **Instead Of** unless quoting an external source or referring to a higher-precedence entity.
4. Do **not** proactively refactor existing codebases to match the glossary unless the user explicitly asks to rename them.

---

## 4. Managing the Glossary

When the user says something like *"I prefer calling this X"*, *"add X to my glossary"*, *"what do I call Y?"*, or *"update my ubiquitous language"*:

### Add a Term
1. Pick the matching category file in `references/glossary/` (or create a new `references/glossary/<category-slug>.md` file using the same table format and register it in the Category Index in this `SKILL.md`).
2. Read the target category file to check for duplicates or overlapping concepts.
3. Confirm or infer the key fields:
   - **Term:** The preferred canonical name.
   - **Definition:** Crisp 1–2 sentence meaning.
   - **Instead Of:** Generic or overloaded synonyms this term replaces in general discussion.
   - **Superseded By / Notes:** Known industry, team, or codebase equivalents where external naming takes precedence.
4. Insert the term in alphabetical order within the category file and update its `Last Updated` date.

### Update or Deprecate a Term
- **Refine:** Edit the definition, synonyms, or notes in place within its category file.
- **Move Category:** Move the row to the better-fitting category file.
- **Rename / Retire:** Remove the row from its active category file and append it to [deprecated.md](./references/glossary/deprecated.md) with the former category and a pointer to the replacement term.

### Audit or Query
- **Lookup:** Check the relevant category file(s) (or grep `references/glossary/`) and return the exact definition, preferred usage, and any precedence caveats.
- **Document Audit:** Scan a spec, UI copy, or prompt against the relevant category file(s) and suggest replacements that respect the Section 1 precedence hierarchy.
