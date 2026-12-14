---
name: pure-refactor-verifier
description: >-
  Read-only, one-sided-soundness verifier that checks whether a code diff is a
  100% pure refactor (zero false positives) using JVM bytecode identity, public
  ABI checks, dead-code reachability, deterministic tool replay, and JVM
  escape-hatch guards (Java and Kotlin). Use when auditing or gating a PR to
  certify whether it is behavior-preserving without human review. For splitting
  a large PR into pure prefactors, use pure-refactor-decomposer.
---

# Pure Refactor Verifier (Read-Only Auditor)

Verify that a code change is **100% behavior-preserving** using a **one-sided soundness guarantee**:
- `CERTIFIED_PURE` → 100% guaranteed pure refactor under the declared contract (safe for zero-human-review auto-approval).
- `REJECTED` → Escape hatch triggered, ABI changed, or bytecode diverged.
- `SKIPPED_MISSING_TOOL` → Static escape-hatch guards passed, but required JVM compiler (`javac`/`javap` or `kotlinc`) is not installed locally.

> **Core Invariants:**
> 1. **0% false positives.** Never certify an impure change as pure.
> 2. **Read-only trust boundary.** This skill audits diffs using the deterministic CLI (`scripts/verify_pure_refactor.py`). It never edits product code and never relies on LLM self-judgment to grant `CERTIFIED_PURE`.
> 3. **Separation of concerns.** To decompose a large PR into `P₁..Pₙ → B`, use the sibling skill `pure-refactor-decomposer`.

---

## Proof Certificates (Java & Kotlin)

Every audited diff must be paired with a `proof.json` manifest naming one certificate:

| Certificate | ID | Best For (Java / Kotlin) | Soundness Mechanism |
| :--- | :--- | :--- | :--- |
| **Bytecode Identity** | `bytecode-identity` | Formatting, comments, local renames, `final`/`val` tweaks, compile-time constants, expression-body style | Compiles before/after (`javac -g:none` / `kotlinc`), checks public ABI equality, and asserts byte-for-byte normalized `javap -p -c -constants` equivalence. |
| **Subtractive Dead Code** | `dead-code-only` | Deleting unreachable `private`/`internal` helpers (zero new logic) | Verifies zero static initializers / side effects, unchanged public ABI, and zero references in remaining code. **Additive dead code of net-new logic is banned** (new logic must be human-reviewed). |
| **Deterministic Tool Replay** | `tool-replay` | Audited formatters/codemods (`google-java-format`, `ktfmt`, `ktlint`) | Re-runs the pinned allowlisted tool on `before` and asserts byte-for-byte match with `after`. |
| **Static Guardrails (Always-On)** | *(enforced on all)* | Blocking JVM escape hatches before any certificate runs | Rejects serialization wire-name changes (`@Serializable`, `@JsonProperty`, Gson/Jackson), Kotlin `data class` property reordering, static/companion `init` side effects, public ABI changes, and reflection/stacktrace intrinsics. |

For full schema and JVM guardrail details, see [references/jvm-certificates.md](./references/jvm-certificates.md).

---

## Verification Procedure

1. Obtain `before`, `after`, and `proof.json` for the change.
2. Run the deterministic verifier CLI:
   ```bash
   python3 ~/.gemini/config/skills/pure-refactor-verifier/scripts/verify_pure_refactor.py \
     --before <before-dir-or-file> \
     --after <after-dir-or-file> \
     --proof <proof.json> \
     --pretty
   ```
3. Report the exact JSON verdict (`verdict`, `certificate`, `reasons`, `details`) without overriding or softening a `REJECTED` or `SKIPPED_MISSING_TOOL` result.
