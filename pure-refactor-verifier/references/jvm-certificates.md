# JVM Pure Refactor Certificates & Escape Hatches (Java & Kotlin)

This reference defines the exact proof manifest schema, verification rules, and mandatory escape-hatch guards for Java and Kotlin.

---

## 1. Proof Manifest Schema (`proof.json`)

```json
{
  "certificate": "bytecode-identity",
  "language": "java",
  "allow_public_abi_change": false,
  "notes": "Rename local variables and apply formatting",
  "tool_replay": {
    "command": ["ktfmt", "--google-style", "."],
    "tool_version": "0.52"
  },
  "dead_code": {
    "mode": "additive",
    "symbols": ["com.example.Helper"]
  }
}
```

Fields:
- `certificate` (required): `"bytecode-identity"` | `"dead-code-only"` | `"tool-replay"`
- `language` (required): `"java"` | `"kotlin"`
- `allow_public_abi_change` (optional, default `false`): Must remain `false` for zero-human-review certification.
- `tool_replay` (required for `tool-replay`): Exact command + pinned version.
- `dead_code` (required for `dead-code-only`): `mode` (`"additive"` or `"subtractive"`) and declared `symbols`.

---

## 2. Mandatory JVM Escape-Hatch Guards (Always-On)

Before *any* certificate can return `CERTIFIED_PURE`, the static guardrail pass must confirm **none** of the following hazards were introduced or modified:

1. **Reflection & Wire-Serialization Hazards**
   - Java: Renaming/reordering fields or getters on classes annotated with `@JsonProperty`, `@JsonIgnoreProperties`, `@JsonAutoDetect`, `@SerializedName`, `@Entity`, `@Table`, `@Column`, `@XmlElement`, `@XmlRootElement`, or `implements Serializable` (unless explicit wire-name annotations preserve the exact serialized name).
   - Kotlin: Renaming properties on `@Serializable` (`kotlinx.serialization`) or `@JsonClass` (Moshi) classes without an unchanged `@SerialName("...")` / `@Json(name = "...")`.
   - Any diff touching `java.lang.reflect`, `Class.forName`, `getDeclaredField`, `getDeclaredMethod`, or Kotlin `::class.memberProperties` / `KClass`.

2. **Kotlin `data class` ABI & Destructuring Hazards**
   - Reordering primary constructor properties on a `data class` silently swaps `component1()`, `component2()`, ... and positional constructor/copy semantics even if all property types match.
   - Adding/removing/reordering properties on a `data class` is **always rejected** as a pure refactor.

3. **Static Initializers & Module Side Effects**
   - Java: Adding, removing, or modifying `static { ... }` blocks, or adding `static` fields whose initializer is not a compile-time constant expression (e.g., `static final Logger LOG = ...`, `static List<String> X = new ArrayList<>()`).
   - Kotlin: Adding, removing, or modifying `init { ... }` inside `object` or `companion object`, or adding top-level / `object` `val`/`var` properties that are not `const val` (e.g., `val x = compute()` or `by lazy`).

4. **Public / Protected ABI Surface**
   - Any change to `public` or `protected` class names, method signatures, field types/names, superclass/interfaces, or Kotlin `public` (default visibility) declarations—including Kotlin default-parameter `$default` synthetic methods and `@JvmName`/`@JvmOverloads` annotations.

5. **Source-Location & Runtime Introspection Intrinsics**
   - Changes to code inspecting `Thread.currentThread().getStackTrace()`, `StackWalker`, or line-number-dependent assertions.

---

## 3. Certificate Specifications

### A. `bytecode-identity`
1. Compile `before/` and `after/` into separate output directories:
   - Java: `javac -g:none` (omits `LineNumberTable` and `LocalVariableTable` directly at compile time).
   - Kotlin: `kotlinc` (JVM target).
2. Assert the set of emitted `.class` files is identical (or only differs by allowed private/synthetic names if explicitly mapped).
3. Disassemble every `.class` file with `javap -p -c -constants <ClassFile>`.
4. Normalize non-semantic metadata:
   - Strip `Compiled from "..."` header (`SourceFile` attribute).
   - Strip `SourceDebugExtension` / Kotlin `@Metadata` line/debug noise (while **keeping** Kotlin `@Metadata` ABI flags or verifying public signatures separately).
   - Keep **all** bytecode instructions, branch targets, exception tables, method descriptors, field descriptors, and access flags intact.
5. Compare normalized disassembly byte-for-byte. If identical → `CERTIFIED_PURE`.

### B. `dead-code-only`
- **Additive mode (`mode: "additive"`):**
  1. Existing files/classes must have **zero** edits (or only adding new `private` / `internal` methods/classes with zero changes to existing method bodies).
  2. Every newly added class/method/field must have **zero** static initializers or top-level side effects.
  3. Every newly added class/method must be `private` or `internal` (not part of public ABI) and have **zero** references from any pre-existing code (verified via static symbol/call-graph scan and, when compiled, bytecode constant-pool reference scan).
- **Subtractive mode (`mode: "subtractive"`):**
  1. Only deletes `private` / `internal` symbols that had **zero** references in `before/` and no static initializers.
  2. No remaining method bodies are altered.

### C. `tool-replay`
1. Verify the declared tool is on the repository's **allowlist** of trusted deterministic tools (e.g., `google-java-format`, `ktfmt`, `spotless`, pinned OpenRewrite/LSP scripts).
2. Copy `before/` to a temp directory, execute the exact command, and assert the resulting tree matches `after/` byte-for-byte.
