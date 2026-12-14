---
name: ai-industry-trends
description: >-
  Curated, dated engineering reference of AI industry consensus, build-vs-buy
  verdicts, and practical tooling trade-offs across agentic software development
  domains (starting with AI code review). Use when making architecture or
  build-vs-buy decisions for AI developer tooling, comparing SaaS vs. open-source
  vs. custom agent harnesses, or documenting new industry trend verdicts.
---

# AI Industry Trends

A living, domain-organized reference of **current AI engineering consensus**—focused on what teams actually keep in production after the hype cycle, build-vs-buy verdicts, and concrete tooling trade-offs.

## How to Use This Skill

1. **Load only the relevant domain** from the index below (progressive disclosure).
2. **Check the `Last Verified` date** at the top of each domain doc. AI tooling moves quickly—if a doc is older than ~60–90 days and the user is making a purchasing or architecture decision, re-verify tool capabilities and pricing online before recommending.
3. **Prefer decision frameworks over hype:** Always map recommendations to the team's actual scale, maintenance budget, and constraints (solo/learning vs. product team vs. regulated enterprise vs. dedicated DevEx).

## Domains

- **[`code-review/`](./references/code-review/README.md)** — AI code review bots & harnesses: build-vs-buy verdict, the 4 core industry patterns (buy the harness, deterministic checks first, cross-model review, risk-based triage), model-agnostic/BYOK trade-offs, and tooling landscape.

## Adding or Updating a Domain

When documenting a new domain or updating an existing one:
- Create a dedicated subfolder `references/<domain>/README.md` (and split out subtopics into sibling `.md` files as the domain grows).
- Include `Last Verified: YYYY-MM-DD` at the top.
- Capture:
  1. **The Verdict** (what teams actually keep vs. abandon)
  2. **Observed Industry Patterns** (concrete operational practices)
  3. **Decision Framework** (table mapping team context → recommended approach)
  4. **Tooling Snapshot** (SaaS, native/provider, open-source/BYOK)
- Keep entries concise, opinionated, and grounded—avoid generic vendor marketing copy.
