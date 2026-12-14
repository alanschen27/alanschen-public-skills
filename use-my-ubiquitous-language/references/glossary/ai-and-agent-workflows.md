# AI & Agent Workflows Glossary

**Last Updated:** 2026-12-12

> **Precedence:** Default general vocabulary for agents, orchestration, prompts, skills, evals, and human-in-the-loop patterns. Superseded by (1) specific codebase entities, (2) internal team terminology, and (3) established industry standards.

| Term | Definition | Instead Of | Superseded By / Notes |
| :--- | :--- | :--- | :--- |
| **HITL** *(Human-in-the-Loop)* | Oversight mode where an agent must pause for explicit human approval before executing or landing a change. Reserved for ambiguous requirements, product/UX judgment, or high-risk gates to avoid approval fatigue. | manual approval, interactive gate, asking permission | Industry standard abbreviation; pairs with **HOTL**. |
| **HOTL** *(Human-on-the-Loop)* | Oversight mode where an agent executes and verifies bounded changes autonomously (e.g., passing tests, linters, and artifact criteria), while humans monitor asynchronously and intervene only on exceptions. | semi-autonomous, supervised automation, fire-and-forget | Industry standard abbreviation; pairs with **HITL**. |
| **QTU** *(Quota Token Units)* | Normalized subscription-quota unit where `1 QTU` equals `1` baseline-model input token, weighted by token type (output, cache write, cache read) and model tier (e.g., Opus vs. Sonnet vs. Haiku) so quota caps remain stable across model mixes. | weighted tokens, effective tokens, normalized tokens, quota credits | Used for multi-model quota budgeting and telemetry. |
| **Raw Tokens** | Unweighted literal token count (`input + output + cache_read + cache_write`) processed by a model, used for volume and throughput reporting rather than subscription quota capacity. | tokens *(when ambiguous with quota units)*, total tokens *(in UI copy)* | Pairs with **QTU** when distinguishing literal token volume from weighted quota spend. |
| **Safe/Low-risk Auto-Apply** | Category of reversible, deterministically verifiable changes or review comments (renames, nits, small behavior-preserving refactors, formatting/lint fixes) that an AI agent should immediately address, verify, rebase, and resolve without involving a human in the loop. | auto-fixable nit, trivial cleanup, mechanical housekeeping | Used in review comment categorization and end-to-end delivery workflows. |
| **Zero-Touch** | End-to-end automated execution path requiring zero human actions or clicks on the happy path (e.g., edit → verify → rebase → auto-merge → resolve thread), guarded by deterministic tests, CI, or artifact criteria. | hands-off, no-click, fully automated merge | Complements **HOTL** (which describes the human's supervisory role) and **Safe/Low-risk Auto-Apply** (which classifies eligible changes). |
