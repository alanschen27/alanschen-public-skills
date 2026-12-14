# Prefactor Decomposition Playbook (`PR → P₁..Pₙ + B`)

Tactics for peeling a large Java or Kotlin PR into the maximum number of machine-verifiable pure prefactors (`P₁..Pₙ`) so the human-reviewed behavioral diff (`B`) is as small as possible.

---

## 1. Hunk Classification Matrix (Java & Kotlin)

| Change Pattern | Destination | Certificate | Watch-Outs |
| :--- | :--- | :--- | :--- |
| Formatting, whitespace, comments, import sorting | `Pᵢ` | `tool-replay` or `bytecode-identity` | Keep tool pinned (`google-java-format`, `ktfmt`) |
| Local variable renames, `final` on locals, expression-body `=` | `Pᵢ` | `bytecode-identity` | Do not rename public parameters if reflection/named-arg ABI matters |
| Extracting `private static final` primitive/String (Java) or `private const val` (Kotlin) | `Pᵢ` | `bytecode-identity` | Must be compile-time constant (no method calls / `new`) |
| Adding new unused `private`/`internal` helper class, interface, or extension fun | `Pᵢ` | `dead-code-only` (`additive`) | Zero `static {}`, zero `object`/`companion init {}`, zero non-const top-level `val` |
| Removing unreferenced `private`/`internal` helper | `Pᵢ` | `dead-code-only` (`subtractive`) | Must have zero remaining references in `after` |
| Changing conditionals, thresholds, nullability fallback, I/O, logging | Final `B` | *(human review)* | Never sneak into `Pᵢ` |
| Changing public method signatures, `data class` property order, `@Serializable`/`@JsonProperty` wire names | Final `B` | *(human review)* | Blocked by verifier escape-hatch guards |

---

## 2. The 3-Step Dead-Code Bridge

When a PR replaces an internal implementation `OldHelper` with `NewHelper` and also changes behavior:

1. **`P₁` (`dead-code-only`, `additive`):** Add `NewHelper` as `private` / `internal` / package-private with **zero** call sites and **zero** static/companion initializers.
2. **`B` (or `P₂` if IR-identical):** Switch the call site from `OldHelper` to `NewHelper` and apply the minimal behavioral delta.
3. **`P₃` (`dead-code-only`, `subtractive`):** Delete the now-unreferenced `OldHelper` (can also be applied after `B` as a post-cleanup pure commit).

---

## 3. Stack Directory Convention (for `verify_stack.py`)

When staging a decomposed PR for verification or evaluation, lay out `--stack <stack-dir>` as:

```text
stack/
├── P1/                  # Full source tree after prefactor 1
├── P1.proof.json        # Proof manifest for base -> P1
├── P2/                  # Full source tree after prefactor 2
├── P2.proof.json        # Proof manifest for P1 -> P2
└── B/                   # Final source tree (must equal target/)
```

`scripts/verify_stack.py` verifies each transition `prev → Pᵢ` via `pure-refactor-verifier`, verifies `B == target`, and reports the exact **Human-Review Diff Reduction %**.

---

## 4. Preventing Pure-Refactor Slop (Anti-Slop Gates)

**Behavioral equivalence ≠ good design.** Even when every `Pᵢ` is certified `CERTIFIED_PURE`, `P₁..Pₙ` must not drift the codebase into wrapper soup, layer violations, or orphaned dead code:

1. **Enforce "No Orphaned Scaffolding" across the stack**
   - The biggest slop vector in `dead-code-only` prefactors is landing `P₁` (adds `NewHelper`) and then abandoning or pivoting `B`, leaving dead code behind.
   - **Rule:** Every symbol added by an additive `dead-code-only` prefactor in `P₁..Pₙ` **must be referenced by `B`** (verified at stack merge time). Do not land additive scaffolding independently of `B` unless it is standalone cleanup (e.g., deleting dead code or formatting).
2. **Pair Purity with Deterministic Anti-Slop Gates**
   - Purity only proves *"this cannot break runtime behavior."*
   - Require **both** `CERTIFIED_PURE` and deterministic architecture/quality checks:
     - Layer-boundary rules (e.g., ArchUnit / Konsist / Detekt)
     - Complexity & indirection budgets (no trivial pass-through wrappers, no new `@Suppress`)
     - Zero net dead code after `B` lands
3. **Separate "Correctness Review" from "Design Review"**
   - **Mechanical refactors** (formatting, `tool-replay` renames, deleting dead code, extracting constants) can safely be **0-human-review**.
   - **Structural refactors** (new classes, new abstractions, moving modules) still benefit from either:
     - **Upfront plan alignment** (human approves the target shape before generating `P₁..Pₙ`), or
     - **Fast architectural skim** (human only checks class/file shape in seconds because the verifier already proved zero behavioral bugs).
4. **Strict Minimal-Churn Scope**
   - Only include prefactors **directly required** to make `B` clean—no drive-by reformatting, speculative helpers, or unrelated renames just to inflate "diff reduction %".
5. **Proof-Carrying Squash (Optional Clean History)**
   - Because pure refactors compose transitively (`S₀ ≡ S₁ ≡ ... ≡ Sₙ ⇒ S₀ ≡ Sₙ`), `P₁..Pₙ` can be squashed into a single pure-refactor CL `P_all` paired with the step-by-step proof bundle (`S₀ → S₁ → ... → Sₙ`) so CI certifies `P_all` without polluting git history.
