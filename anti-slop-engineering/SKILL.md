---
name: anti-slop-engineering
description: >-
  Enforces deterministic, low-slop agentic engineering practices combining
  Forward Pressure (plan-before-build, visual alignment, effort-asymmetry
  discipline) and Back Pressure (Trust Pyramid, corrections-as-code, codebase
  gardening, no rationalization comments, evidence-based verification, and
  localized feature maps). Use when designing code changes, planning non-trivial
  features, auditing or hardening a repository for AI agents, converting
  recurring agent mistakes into lint/type/test guardrails, or reviewing and
  delivering agent-written code.
---

# Anti-Slop Engineering

Core thesis: **slop is an environment and discipline problem, not a model problem.** Models left unattended degrade codebases over time; scaling agent output on a weak inner loop only multiplies slop faster. Prevent slop by pairing strong **Forward Pressure** (clear human-owned intent before coding) with deterministic **Back Pressure** (checks the model cannot rationalize around).

## Anti-Slop Principle (Effort Asymmetry)

> *"Slop is when we put less effort into producing something than we ask the consumer to spend understanding it."* — [The Anti-Slop Manifesto](https://slopmanifesto.com)

Optimize for **outcomes over output**, **understanding over speed**, **improving the system over patching the output**, and **human ownership of design and intent**. Never hand off raw, bloated, unverified first drafts or giant diffs and push the comprehension burden onto the reviewer.

## Forward Pressure (Before Writing Code)

### 1. Plan Before You Build
For non-trivial changes, price the cost of changing your mind upfront. Draft a concise, human-verifiable spec or plan (goals, invariants, non-goals, verification strategy) and align before writing implementation code. Keep decisions close to the code.

### 2. Align Visually
When work touches UI, user flows, or state transitions, align visually—using live previews, screenshots, or compact state/flow diagrams—so both human and agent verify the same concrete behavior instead of debating prose.

## Back Pressure: The Trust Pyramid (Push Constraints Down)

Always enforce rules at the **lowest (strongest)** layer possible. Never rely on a weaker layer when a stronger one can catch the issue:

1. **Architecture & Type System (Strongest):** Design APIs, module boundaries, and types so invalid states and illegal calls are impossible to express.
2. **Static Analysis & Custom Lint Rules:** Turn recurring anti-patterns into hard build/lint errors (e.g., banned APIs/hooks in product code, forbidden cross-layer imports, disallowed escape hatches).
3. **Executable Verification & Safe Rollout:** Unit/integration tests, property-based tests, runtime assertions, automated UI/browser verification, evals, and feature flags for risky production changes.
4. **Prose & Human Review (Last Resort):** `AGENTS.md`, `GEMINI.md`, skill prose, and manual diff reading. Models rationalize around prose under pressure; reserve prose strictly for judgment calls that cannot be encoded deterministically.

## Mandatory Operating Rules

### 3. Corrections-as-Code (Anti-Prose-Bloat)
When a human corrects a mistake or catches a recurring anti-pattern:
- **Do not** default to appending another warning paragraph to `AGENTS.md` / `GEMINI.md`.
- First propose and implement a **deterministic check** (type constraint, API refactor, custom lint rule, boundary rule, or regression test) that mechanically blocks the mistake.
- Only add prose if the rule is genuinely non-deterministic—and keep it to one crisp line.

### 4. Tend the Codebase Like a Garden
The repository itself is the agent's largest prompt, and models faithfully mimic nearby patterns—including bad ones.
- When introducing a better pattern or fixing a workaround, **excise or quarantine the bad precedent** in the touched area instead of leaving deprecated examples around.
- Never leave "temporary" hacks without a failing check, linked invariant, or immediate cleanup plan—leftover hacks become templates for future slop.

### 5. Eliminate Escape Hatches & Rationalization Comments
Models use verbose comments to justify weak code or workarounds.
- **No narrative/defensive comments:** Do not explain *what* the code does, narrate edits, or apologize for workarounds in comments. Make the code and naming self-evident.
- **No silent lint/type suppressions:** Never add `eslint-disable`, `@ts-ignore`, `# type: ignore`, or `#[allow(...)]` unless explicitly justified by a concrete invariant and narrowly scoped.

### 6. Evidence-Based Delivery
Shift effort from generating code to **proving** it works.
- Before claiming a task is complete, run the repo's deterministic inner loop (typecheck, lint, relevant tests, and runtime/UI verification where applicable).
- Report **concrete evidence** (exact commands run, pass/fail results, verified behaviors, or UI screenshots/assertions) rather than asking the user to trust a diff.
- If no automated verification exists for the changed behavior, add a minimal, high-signal test or verification check before finishing.

### 7. Materialized Feature Maps Over Monolithic Docs
For complex or frequently modified feature areas, avoid sprawling wikis that waste context. Prefer short, localized feature-map Markdown files (one per feature area) answering only:
- What exists and where its entry points live
- How to navigate to or invoke it
- How to drive/verify it automatically
- Non-obvious invariants and pitfalls

### 8. Inner Loop Before Outer Loop
Do **not** recommend or spin up parallel multi-agent swarms or automated PR factories on a repository until its inner loop (types + lint + fast tests + verification harness) reliably rejects regressions on its own.

## Hardening / Audit Procedure

When asked to harden a repo or turn a mistake into a guardrail:
1. **Identify the failure mode:** Name the exact recurring mistake or slop pattern.
2. **Climb down the Trust Pyramid:** Pick the strongest layer that can catch it (Architecture/Types → Static Analysis/Lint → Runtime/Test Verification → Minimal Prose).
3. **Implement the check:** Add the type, lint rule, boundary config, or test (see [guardrail-recipes.md](./references/guardrail-recipes.md) for concrete patterns).
4. **Prove it fails on bad code:** Verify the new check actually rejects the anti-pattern (red) and passes once cleaned up (green).
5. **Prune stale prose:** Delete any `AGENTS.md` / `GEMINI.md` prose lines now made redundant by the deterministic check.

## Sources

Primary talks and references behind this skill (preserved for re-crawling and deeper study):

- **Lauren Tan**, *"All Code Is Slop (Except Mine)"* (AI Engineer CODE Summit):
  - Video: https://www.youtube.com/watch?v=O_zcc6Xl12g
- **Dex Horthy** (Factory), *"12 Rules for a Software Factory That Doesn't Ship Slop"* (AI Engineer):
  - Video: https://www.youtube.com/watch?v=-NFMsM2y0Vk
  - Official Talk Page & Transcript: https://ai.engineer/talks/-NFMsM2y0Vk-12-rules-software-factory-that-doesnt-ship
- **The Anti-Slop Manifesto** (AIE Code Summit):
  - Manifesto: https://slopmanifesto.com
