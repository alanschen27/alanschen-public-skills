---
name: agent-sandbox-management
description: >-
  Design, operate, and troubleshoot AI agent sandboxes, evaluate SaaS providers
  (E2B, Daytona, Modal), and build tiered Firecracker-to-GPU/BYOC harnesses.
---

# Agent Sandbox Management

**Last Verified:** 2026-12-11

Reference and architecture guide for managing standalone, preconfigured VM/microVM environments ("agent sandboxes") used by autonomous AI agents.

---

## 1. Core Concepts & Terminology

### Environment Types
- **Agent Sandbox:** An isolated, preconfigured execution environment (microVM, VM, or container) where an agent runs untrusted code, shell commands, or browsers safely.
- **MicroVM:** Lightweight VM architecture (e.g., Firecracker, Cloud Hypervisor, Kata Containers) providing hardware-level kernel isolation with sub-second boot times.
- **Ephemeral VM / CDE:** Disposable, pre-baked VM spun up on demand for a task and torn down afterward.
- **Computer-Use Environment / Virtual Desktop:** Full OS with a display server, GUI, and desktop apps for vision/GUI agents.

### Lifecycle & Latency
- **Cold Start (Boot Latency):** Time from requesting a sandbox to running the first command (~250–800 ms for microVMs; seconds for full VMs).
- **Warm Pool:** Pre-booted, idle sandboxes kept ready in the background for instant assignment.
- **TTL (Time-to-Live) / Idle Timeout:** Max inactivity window before a sandbox auto-pauses or auto-terminates. Essential for cost control.
- **Pause / Resume & Snapshotting:** Freezing disk (and optionally RAM) while idle so compute can be shut down and resumed later with state intact.
- **Forking:** Cloning a live sandbox's state into parallel branches to test multiple approaches simultaneously.

### Concurrency, Locking & State
- **Session Locking / Lease:** A timed distributed mutex preventing parallel agent turns from mutating the same sandbox simultaneously. If an agent crashes, the lease expires to avoid deadlocks.
- **Zombie / Orphaned Sandboxes:** VMs left running after an agent crashes or disconnects before calling `destroy()`. Mitigated via strict TTLs and lease sweeps.
- **Ephemeral vs. Persistent Volumes:** Whether disk state is wiped on teardown or survives across restarts via attached storage.
- **Idempotency:** Ensuring retried `create()` or `exec()` calls safely reuse existing state rather than spawning duplicate sandboxes.

### Reliability & Security
- **Uptime / SLA:** Guaranteed availability of the sandbox control plane and compute.
- **Provisioning Availability / Quota:** Ability to fulfill sandbox requests during traffic spikes without hitting vCPU, GPU, or rate limits.
- **Isolation Boundary (Blast Radius):** Strength of tenant/host separation: **Hardware Hypervisor / MicroVM** (strongest) > **User-space Kernel** (gVisor) > **Shared-Kernel Containers** (weakest).
- **Egress Policy / Network Filtering:** Restricting which external domains/IPs a sandbox can reach to prevent secret exfiltration or internal network scanning.

---

## 2. SaaS Provider Landscape

| Feature | E2B | Daytona | Modal (`modal.Sandbox`) |
| :--- | :--- | :--- | :--- |
| **Isolation** | Firecracker MicroVMs (dedicated kernel) | OCI Containers, Linux/Windows/macOS VMs | gVisor (default) or Cloud Hypervisor VMs |
| **Cold Start** | ~250–300 ms | ~700–800 ms | ~900 ms+ |
| **GPU Support** | CPU-only (managed tier) | Yes (RTX 4090 to enterprise GPUs) | Native serverless GPUs (H100, etc.) |
| **Persistence** | Memory-preserving pause/resume & forking | Persistent workspaces & snapshots | Ephemeral by default; explicit volumes/snapshots |
| **Desktop / GUI** | `E2B Desktop` SDK | Windows/macOS VMs + VNC streaming | Headless / custom |
| **Deployment** | Managed Cloud, BYOC, Open Source | Managed SaaS or self-attached compute | Managed serverless |

---

## 3. Architecture: Tiered Sandbox Harness (E2B + Daytona)

Use a provider-agnostic harness that defaults to **E2B** for speed and low cost, and escalates to **Daytona** only when workload requirements exceed E2B's boundaries.

### Unified Provider Interface

Wrap all providers behind a single internal contract:

```text
SandboxProvider
├── create(spec: { os, gpu, cpu, ram, image, ttlSeconds }) -> SandboxHandle
├── exec(id, command, { timeout, cwd }) -> ExecResult
├── readFile(id, path) / writeFile(id, path, content)
├── checkpoint(id) -> ArtifactRef   # git push or tar -> object storage
├── pause(id) / resume(id)
└── destroy(id)
```

### Routing & Escalation Rules

1. **Default Tier — E2B (Auto-Spin-Up):**
   - Standard Linux code execution, unit tests, repo edits, shell tasks, and lightweight browser/desktop tasks.
   - Leverage ~250 ms cold starts, `pause/resume`, and `fork()` for parallel agent exploration.

2. **Escalation Tier — Daytona (Scale-Up Triggers):**
   - **GPU required:** CUDA, local model inference/fine-tuning, heavy rendering.
   - **Non-Linux OS:** Windows or macOS build/test targets.
   - **Resource / Infra limits:** Exceeds E2B CPU/RAM caps, requires long-lived persistent workspaces, or needs self-attached compute on custom cloud/on-prem hosts outside E2B's managed/BYOC tier.

### Two Modes of Scaling Up

1. **Upfront Routing (Preferred):**
   Inspect task metadata *before* provisioning (e.g., repo requires CUDA, target OS is macOS, or user requested GPU/high-RAM). Spin up Daytona directly to avoid migration overhead.

2. **Mid-Session Handoff:**
   Live RAM/processes **cannot** be migrated from an E2B Firecracker microVM to Daytona. To escalate mid-task:
   1. **Checkpoint disk state:** Commit and push to a temporary Git branch, or archive the workspace to object storage (S3/R2).
   2. **Provision Daytona:** Spin up the upgraded Daytona sandbox and restore the Git branch / archive.
   3. **Resume agent:** Pass the existing conversation history and inform the agent it is now running in the upgraded environment.
   4. **Teardown source:** Explicitly `destroy()` (or `pause()`) the E2B sandbox so it does not leak.

### Implementation Guardrails

- **Externalize durable state:** Never treat sandbox disk as the source of truth; keep code in Git and large artifacts in object storage.
- **Image parity:** Keep base tooling (Python, Node, git, CLI tools, env vars) identical between E2B templates and Daytona images so commands behave consistently across tiers.
- **Centralized lease & TTL manager:** Track leases and idle timeouts in the harness across *both* providers to prevent zombie sandboxes after crashes or handoffs.
- **Enforce egress policies:** Apply outbound network allowlists/blocks consistently on both tiers.
