---
name: pure-refactor-decomposer
description: >-
  Decompose a large or mixed PR (or feature task) into a stack of N
  machine-verifiable 100% pure prefactor commits (P1..PN) plus a minimal
  behavioral diff (B), verifying every prefactor against the sibling
  pure-refactor-verifier CLI. Initially focused on Java and Kotlin. Use when
  asked to split a big PR into auto-approvable pure prefactors, reduce human
  review diff size, or build a proof-carrying prefactor stack.
---

# Pure Refactor Decomposer (PR → `P₁..Pₙ + B`)

Transform a large mixed change (`base → target`) into a sequence of atomic steps:
- **`P₁..Pₙ`**: Pure prefactors, each paired with a `proof.json` and certified `CERTIFIED_PURE` by the trusted deterministic verifier (`pure-refactor-verifier`).
- **`B`**: The minimal remaining behavioral diff for human review.

## Core Priorities

1. **Top Priority — Tractable, 100% Sound Proof by Composition:** Checking `(S₀, Sₙ)` in one shot is hard/undecidable (the verifier will often return `UNKNOWN`), whereas checking each atomic step `(S₀, S₁)`, `(S₁, S₂)`, ..., `(Sₙ₋₁, Sₙ)` is cheap and 100% sound. Because pure refactors compose transitively (`S₀ ≡ S₁ ≡ ... ≡ Sₙ ⇒ S₀ ≡ Sₙ`), the chain `P₁..Pₙ` *is* the machine-checkable proof—and can even be squashed into a single `P_all` PR carrying the step-by-step proof bundle.
2. **Secondary Benefit — Easier Anti-Slop Review:** Isolating `P₁..Pₙ` makes each structural change small and transparent, making it far easier for automated anti-slop gates and fast human design skims to catch architectural drift.

> **Trust Boundary:** This skill is the **untrusted producer**. It may edit code, split commits, and propose `proof.json` manifests, but it **never self-certifies**. Every `Pᵢ` must pass `pure-refactor-verifier/scripts/verify_pure_refactor.py` (or `scripts/verify_stack.py`).

---

## Anti-Slop Guardrails (Behavioral Equivalence ≠ Good Design)

A 100% pure refactor can still drift the codebase into slop (wrapper soup, bad naming, layer violations, orphaned dead code). Enforce these four rules on every decomposition (full details in [references/prefactor-playbook.md](./references/prefactor-playbook.md)):

- **No Orphaned Scaffolding:** Every symbol added by an additive `dead-code-only` prefactor in `P₁..Pₙ` **must be referenced by `B`**; never land unused scaffolding independently of `B`.
- **Pair Purity with Deterministic Anti-Slop Gates:** Auto-approval requires both `CERTIFIED_PURE` and quality/architecture gates (layer boundaries like ArchUnit/Konsist/Detekt, complexity/indirection budgets, no new `@Suppress`, zero net dead code after `B`).
- **Separate Correctness Review from Design Review:** Mechanical refactors (formatting, `tool-replay` renames, dead-code deletion, constant extraction) can be 0-human-review; structural refactors (new classes/abstractions/module moves) still get upfront plan alignment or a fast architectural skim.
- **Strict Minimal-Churn Scope:** Only include prefactors strictly required to make `B` clean—no drive-by reformatting, speculative helpers, or padding to inflate diff-reduction %.

---

## Workflow: Decomposing a PR in N Loops

Read [references/prefactor-playbook.md](./references/prefactor-playbook.md) for detailed Java/Kotlin decomposition tactics (dead-code bridge, constant extraction, escape-hatch avoidance).

1. **Inspect the Target Delta (`base → target`):**
   - Classify every hunk in the diff into:
     - **Pure structural prep** (`dead-code-only`, `bytecode-identity`, or `tool-replay`), vs.
     - **Behavioral / ABI / serialization delta** (must go in final `B`).
2. **Plan the Prefactor Queue (`P₁..Pₙ`):**
   - Order prefactors so each step is small, atomic, and targets a single certificate:
     1. Formatting / local renames / compile-time constant extraction (`bytecode-identity` or `tool-replay`).
     2. New unused `private`/`internal` helpers, interfaces, or classes with zero static/companion `init` side effects (`dead-code-only`, `additive`).
     3. Internal wiring that compiles identically (`bytecode-identity`).
     4. Deletion of now-unreachable `private`/`internal` helpers (`dead-code-only`, `subtractive`).
3. **Execute the N-Loop Verification Cycle:**
   - For each `Pᵢ`, apply only `Pᵢ` on top of the previous verified state, write `Pᵢ.proof.json`, and run the trusted verifier:
     ```bash
     python3 ~/.gemini/config/skills/pure-refactor-verifier/scripts/verify_pure_refactor.py \
       --before <prev> --after <P_i> --proof <P_i.proof.json> --pretty
     ```
   - If `REJECTED`: inspect `reasons`, fix any accidental ABI/escape-hatch leak, or split `Pᵢ` smaller until `CERTIFIED_PURE` (or move the non-pure piece to `B`).
4. **Emit Final Behavioral Step (`B`) & Verify the Whole Stack:**
   - Apply only the remaining delta so `B` matches `target` byte-for-byte.
   - Run the stack verifier to confirm every `Pᵢ` is certified, `B == target`, and measure the human-review diff reduction ratio:
     ```bash
     python3 ~/.gemini/config/skills/pure-refactor-decomposer/scripts/verify_stack.py \
       --base <base-dir> \
       --target <target-dir> \
       --stack <stack-dir> \
       --pretty
     ```
