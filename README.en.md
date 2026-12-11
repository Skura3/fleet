# Fleet — Cross-Platform Multi-Agent Orchestration Plugin for Antigravity

[简体中文](./README.md) · [Changelog](./CHANGELOG.md) · [Security](./SECURITY.md) · [Contributing](./CONTRIBUTING.md)

**Fleet (`v1.1.0`)** is a zero-dependency, cross-platform multi-agent orchestration plugin for Antigravity IDE. Built on a **Brain · Cerebellum · Limbs** architecture, it offloads heavy coding, refactoring, testing, long-document work, and independent reviews to local model CLIs and custom direct APIs—saving host quota while keeping strict workspace safety.

> **Zero external npm dependencies**: powered exclusively by Node.js (`>= 22.13.0`) built-in modules (`node:sqlite`, `node:http`, `node:crypto`, `node:test`) across **Windows 10/11, Ubuntu 22.04+ / Linux, and macOS**.

---

## Key Features

- **Zero-Host-Quota Direct Cockpit**: Built-in sidecar chat panel in Antigravity that automatically inherits left-pane conversation context and executes tasks via local CLIs or custom APIs without consuming host cloud quota.
- **Multi-Provider Routing & CC-Switch Compatibility**:
  - Supports OpenAI, Anthropic, Gemini, DeepSeek, Ollama, and local `doubao` CLI pools;
  - Inline routing overrides such as `@doubao:5102#high` or `@custom:<id>/<model>#low`;
  - Quota protection guardrail: `codex` and `claude` CLIs stay disabled by default unless explicitly enabled in the console.
- **Cerebellum DAG Orchestrator & Verification Gates**:
  - Multi-wave DAG execution, Git Worktree concurrency isolation, hidden checkpoints, and automatic `verifyCmd` self-repair;
  - Persistent per-project session slot reuse (`sessionMode: "auto"`) with elastic concurrency expansion;
  - Health Ledger with EWMA latency tracking, 429 cooldown windows, and same-family automatic fallback.
- **Dual-Layer Shared Memory**:
  - **L1 SQLite Blackboard** for transactional run state, task contracts, and structured notes;
  - **L2 MemoryNest** with offline local cache and private-repo Git sync (blocks public remote pushes).
- **ACP / Companion CLI Bridge & Security Policy**: Workspace path sandboxing, high-risk command guardrails, secret redaction, and local `.docx` / `.pdf` document rendering.

---

## Prerequisites

- **Antigravity IDE**
- **Node.js `>= 22.13.0`** (v22.13+ or v24 LTS recommended)
- **Git**

---

## Quick Start

### Windows 10 / 11 (PowerShell)

```powershell
git clone https://github.com/Skura3/fleet.git "$env:USERPROFILE\Agent_collaboration\fleet"
cd "$env:USERPROFILE\Agent_collaboration\fleet"
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

### Ubuntu 22.04+ / Linux / macOS

```bash
git clone https://github.com/Skura3/fleet.git "$HOME/Agent_collaboration/fleet"
cd "$HOME/Agent_collaboration/fleet"
bash ./install.sh
```

---

## Running Tests

```bash
node --no-warnings --test "tests/*.test.mjs"
```

---

## License

[MIT](./LICENSE)
