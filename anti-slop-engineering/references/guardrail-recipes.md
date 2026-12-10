# Guardrail Recipes (Turning Prose Into Deterministic Checks)

Use these patterns when converting a recurring agent mistake or `AGENTS.md` prose rule into a machine-enforced check.

## 1. Architecture & Type-Level Constraints
- **Illegal states:** Replace loose booleans/optional bag-of-fields (`isLoading`, `error`, `data`) with discriminated unions / tagged enums so invalid combinations fail to compile.
- **Primitive obsession:** Wrap domain IDs, units, or validated strings in branded/newtype wrappers instead of bare `string`/`number`.
- **Safe defaults:** Expose a single blessed wrapper (e.g., `fetchAuthed`, `useSafeQuery`) and make the unsafe primitive non-exported or lint-banned outside the framework/internal folder.

## 2. Static Analysis & Lint Rules
- **Ban anti-patterns in product code (ESLint / Biome):**
  - Use `no-restricted-imports` / `no-restricted-syntax` to ban raw primitives (e.g., raw `useEffect` in product UI, direct `fetch`, `console.log`, or `as any`), with an explicit override only for `src/lib/` or `src/internal/`.
- **Enforce module boundaries & platform guardrails:**
  - **Android / Kotlin (Detekt & Compose):**
    - State & types: Replace boolean-soup UI state (`isLoading`, `error`, `data`) with `sealed interface` hierarchies rendered via exhaustive `when`; wrap raw IDs in `@JvmInline value class`.
    - Coroutines & safety: Enable `GlobalCoroutineUsage`, `InjectDispatcher`, `SuspendFunSwallowedCancellation`, `SwallowedException`, and `EmptyCatchBlock` in `detekt.yml`; always rethrow `CancellationException` before `catch (e: Exception)`.
    - Layer boundaries & suppressions: Use `ForbiddenImport` (e.g. block `*.core.database.*` in `feature/**/ui/**`), `ForbiddenMethodCall` (ban `kotlinx.coroutines.runBlocking` in UI), and `ForbiddenSuppress` to block silent `@Suppress` escape hatches.
  - **TypeScript / JS:** `eslint-plugin-boundaries`, `dependency-cruiser`, or Biome/ESLint `no-restricted-imports` to block cross-layer imports (e.g., renderer importing main-process code, UI importing DB clients).
  - **Python:** `import-linter` or `ruff` (`TID251` banned-api, `BLE`, `FBT`, `B`).
  - **Rust:** Workspace crate boundaries + `clippy.toml` `disallowed-methods` / `disallowed-types`.
- **Ban comment/suppression escape hatches:**
  - Require descriptions on suppressions or disallow broad disables (`@typescript-eslint/ban-ts-comment`, `eslint-comments/no-unlimited-disable`).

## 3. Executable Verification & Safe Rollout
- **Regression test first:** Reproduce the agent's bug in a failing test before fixing, so future edits cannot silently reintroduce it.
- **Invariant / property tests:** For state machines, parsers, or serializers, assert invariants across randomized inputs (e.g., `fast-check`, `hypothesis`, `proptest`) rather than only happy-path examples.
- **Runtime / UI proof:** Capture automated assertions, DOM state, or screenshots against a real running instance rather than relying on static code inspection.
- **Feature flags & evals:** Gate risky behavior changes behind feature flags so rollouts are reversible without emergency reverts, and pair agentic/LLM workflows with repeatable evals rather than manual spot-checks.

## 4. Localized Feature Map Template

Keep each feature map under ~60 lines and colocated near the feature (or under `docs/feature-maps/<feature>.md`):

```markdown
# Feature: <Name>

## Entry Points
- UI / Route: `path/to/route`
- Core Logic: `path/to/service`
- State / Schema: `path/to/schema`

## How to Drive & Verify
- Fast check: `<test command>`
- Live flow: `<exact URL / CLI command / fixture>`
- Expected observable state: `<concrete assertion>`

## Invariants & Pitfalls
- <Invariant 1 (prefer linking to the lint rule or test that enforces it)>
- <Pitfall 1>
```

## 5. Sources
- Lauren Tan — *"All Code Is Slop (Except Mine)"*: https://www.youtube.com/watch?v=O_zcc6Xl12g
- Dex Horthy — *"12 Rules for a Software Factory That Doesn't Ship Slop"*: https://www.youtube.com/watch?v=-NFMsM2y0Vk (Transcript: https://ai.engineer/talks/-NFMsM2y0Vk-12-rules-software-factory-that-doesnt-ship)
- The Anti-Slop Manifesto: https://slopmanifesto.com
