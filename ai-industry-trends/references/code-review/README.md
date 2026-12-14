# AI Code Review — Industry Consensus & Build-vs-Buy Verdict

> **Last Verified:** 2026-12-11

## The Verdict

Because AI coding agents made generating code cheap, **code review is now the primary engineering bottleneck**. The industry consensus on *build vs. buy* is largely settled: **buy or adopt the review harness for production; don't build a custom PR bot from scratch.**

Treat AI code review like CI/CD or observability—spend engineering hours on product differentiation, not maintaining internal bot plumbing and prompt tuning, unless you are doing it to learn or have a dedicated DevEx/AI-platform team.

---

## Four Core Industry Patterns

### 1. Almost everyone buys (or adopts) the harness—few build from scratch
- Anyone can vibe-code a PR review bot in a weekend, so many teams tried it—and most abandoned it.
- The hard part isn't calling an LLM; it's the **maintenance tail**: keeping false positives low so engineers don't mute the bot, indexing cross-file context, handling force-pushes/incremental diffs, and re-tuning prompts every time a new model drops.
- Only large companies with dedicated DevEx/AI-platform teams (or proprietary languages/compliance rules) justify building and maintaining a fully custom harness.

### 2. Deterministic checks first, AI second
- Mature teams **never** ask an LLM to catch formatting, lint, type errors, or basic SAST issues. Those are enforced deterministically in CI.
- The AI reviewer is strictly scoped to **high-signal bugs, security/auth flaws, edge cases, and team-specific architectural rules** (usually encoded in `AGENTS.md`, `CLAUDE.md`, or custom rulebooks).

### 3. "Don't grade your own homework" (cross-model / fresh-context review)
- Teams increasingly pair a different model or fresh harness for review than the one that wrote the code (e.g., authoring with Claude Code or Cursor, reviewing with Codex, Greptile, or a dedicated skeptic/verifier pass) to avoid shared blind spots.
- Within a custom harness, the highest-leverage technique for cutting noise is a **two-pass pattern**: Pass 1 finds candidate issues; Pass 2 acts as a strict skeptic trying to disprove each finding before posting.

### 4. Risk-based triage instead of reviewing every line equally
- With AI-authored PR volume skyrocketing, human line-by-line review of every diff no longer scales.
- Teams use review bots as a first-pass filter—fast-tracking routine/low-risk PRs and routing high-risk diffs (auth, payments, schema changes, concurrency) to senior humans.

---

## Decision Framework

| Team / Context | Recommended Approach |
| :--- | :--- |
| **Personal / side project / learning agent design** | Use an off-the-shelf Action (`claude-code-action`, `codex-action`, `PR-Agent`) or a thin LiteLLM/OpenRouter script—skip GitHub bot plumbing while keeping full control of prompts and verification passes. Optionally run 1 SaaS alongside it as an A/B benchmark. |
| **Product startup / standard engineering team** | **Buy SaaS** (Greptile, CodeRabbit, Cursor BugBot, Graphite Reviewer, or bundled Copilot/Codex). Don't burn product engineering time maintaining a review bot. |
| **Regulated / strict data or model-agnostic (BYOK/BYOM)** | **Buy a BYOK / self-hostable harness** (e.g., Kodus, Qodo Enterprise) so you swap models freely without owning the GitHub plumbing. |
| **Big tech / dedicated DevEx team** | Build an internal harness (multi-pass + custom repo graph + internal evals) only when proprietary stacks or strict compliance make off-the-shelf tools fail. |

---

## Tooling Landscape Snapshot

### Dedicated SaaS Reviewers (Opinionated, Managed Harnesses)
- **Greptile** — Full-repo indexing; strong on cross-file and architectural bugs in larger codebases.
- **CodeRabbit** — Popular general-purpose reviewer; strong PR summaries, inline comments, linter integration, and reply-based learning. *(Free for public OSS repos.)*
- **Cursor BugBot** — Multi-pass bug finder with one-click handoff to fix findings in Cursor.
- **Graphite Reviewer** — Tailored for teams shipping stacked PRs on GitHub.
- **Qodo (Merge)** — Enterprise-focused review, multi-repo context, and test generation; offers BYOK/gateway routing at enterprise tiers.

### Native & Model-Provider Options
- **GitHub Copilot Code Review** — Native to GitHub UI; zero setup if already on Copilot paid tiers.
- **Claude Code Action (`anthropics/claude-code-action`)** — Official agentic GitHub Action; reads surrounding repo files and `CLAUDE.md`. Works with pay-as-you-go `ANTHROPIC_API_KEY`, Bedrock/Vertex, or a Claude Pro OAuth token (`CLAUDE_CODE_OAUTH_TOKEN`, shares plan quota).
- **OpenAI Codex** — Tuned for high-signal P0/P1 bugs and security. Native GitHub app (`@codex review` / auto-review) works with ChatGPT Plus/Pro; custom `openai/codex-action` workflows require `OPENAI_API_KEY`.
- **Antigravity (`agy`)** — Headless CLI (`agy -p "..." --output-format json`) + `gh pr comment` (best on self-hosted runners or local scripts due to cached auth), or programmatic harnesses via the Python SDK (`google-antigravity`).

### Model-Agnostic / Open-Source Options
- **Kodus (`kodustech/kodus-ai`)** — Open-source and managed cloud; natively BYOM/BYOK across Claude, OpenAI, Gemini, Llama, or any OpenAI-compatible endpoint.
- **PR-Agent (Qodo / The-PR-Agent)** — Mature open-source GitHub Action backed by LiteLLM (100+ models) with slash commands (`/review`, `/describe`, `/improve`, `/ask`).
- **Thin Custom Action + Router** — Small Python/TS workflow backed by **LiteLLM** or **OpenRouter** + `gh api` when you want full ownership of a model-agnostic agent loop (~150 lines) for learning or custom evals.
