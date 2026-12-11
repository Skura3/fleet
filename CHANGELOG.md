# Changelog

All notable changes to **Fleet** are documented in this file.

## [1.1.0] - 2026-12-10

### Added
- **P1 Reliability & Security Hardening**:
  - Health Ledger (`lib/health-ledger.mjs`) with EWMA latency tracking, `Retry-After` / Chinese cooldown parsing, automatic cooldown after 3 consecutive transient errors, and same-family fallback routing.
  - Security Policy (`lib/security-policy.mjs`) with workspace boundary enforcement, high-risk command approval gates, and secret redaction.
  - Built-in zero-dependency Web Fetch & Search tools (`lib/web-tools.mjs`).
- **P2 Custom Providers & Direct Cockpit**:
  - CC-Switch JSON / `.env` provider importer with OpenAI, Anthropic, and Gemini protocol adapters (`lib/adapters/custom-api-adapter.mjs`).
  - Zero-host-quota Direct Cockpit (`lib/direct-cockpit.mjs`) with automatic left-pane Antigravity conversation handoff and persistent session slot pooling.
- **P3 ACP / Companion & Native Picker Integration**:
  - ACP & template CLI adapter (`lib/adapters/acp-cli-adapter.mjs`) and Powertools companion bridge (`lib/powertools-companion.mjs`).
  - Optional opt-in CDP chat picker injector (`lib/cdp-chat-injector.mjs`).
- **Cross-Platform Open-Source Infrastructure**:
  - Hardened Windows 10/11 (`install.ps1`) and Ubuntu 22.04+ / macOS (`install.sh`) installers with multi-version Node discovery (`fnm`, `nvm`, `Volta`, `Scoop`, `FLEET_BIN_NODE`).
  - Pure LF line endings, MIT license, GitHub Actions CI matrix (Ubuntu + Windows × Node 22.13 & 24), and 12 cross-platform automated test suites.

## [1.0.0] - 2026-12-09

### Added
- Initial Brain · Cerebellum · Limbs orchestration framework for Antigravity.
- L1 SQLite blackboard, L2 Git MemoryNest, Git Worktree guard, local `.docx`/`.pdf` multimodal engine, and sidecar Console UI.
