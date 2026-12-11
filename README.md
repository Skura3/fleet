# Fleet — Cross-Platform Multi-Agent Orchestration Plugin for Antigravity

[English](./README.en.md) · [Windows 安装指南](./WINDOWS_INSTALL_GUIDE.md) · [Ubuntu / Linux 安装指南](./UBUNTU_2204_UPDATE_GUIDE.md) · [更新日志](./CHANGELOG.md) · [安全策略](./SECURITY.md)

**Fleet (`v1.1.0`)** 是一款零外部 `node_modules` 依赖的跨平台 Antigravity 多智能体协同插件，基于 **大脑 · 小脑 · 手脚（Brain · Cerebellum · Limbs）** 三层架构，把繁重的编码、测试、长文档与复核工作安全分流给本地多模型 CLI 与第三方直连 API，显著节省宿主云端额度与 Token 消耗。

> **架构原则**：纯 Node.js（`>= 22.13.0`）内置模块驱动，零外部 npm 依赖，原生支持 **Windows 10/11、Ubuntu 22.04+ / Linux、macOS**。

---

## 核心特性

- **零宿主额度直连舱（Emergency Direct Cockpit）**：右侧 [Fleet](sidecar://fleet/console/) 控制台内置独立对话舱，自动继承左侧 Antigravity 对话上下文，可在不消耗宿主额度的前提下直接调用本地 CLI 或第三方 API 继续推进开发。
- **多厂商模型池与热切路由（CC-Switch 兼容）**：
  - 原生识别 `doubao` CLI（多模型池）、DeepSeek、Kimi、OpenAI / Anthropic / Gemini 兼容第三方直连 API 及 Ollama 本地模型；
  - 支持 `@doubao:5102#high`、`@custom:<id>/<model>#low` 等行内点名与推理强度透传；
  - 额度安全铁律：`codex` 与 `claude` CLI 默认保持休眠关闭，绝不未经允许消耗额度。
- **小脑并发编排与自愈门禁**：
  - 支持多阶段 DAG 编排、Git Worktree 并发隔离、隐藏检查点（Checkpoint）与失败自动回滚；
  - 同项目持久会话槽位复用（`sessionMode: "auto"`），并发波次按需扩容；
  - 健康账本（Health Ledger）支持 429/超时自动冷却与同家族模型降级切换。
- **双层共享记忆（L1 黑板 + L2 共享记忆巢）**：
  - L1 SQLite 事务黑板实时记录任务契约、事件与阶段产物；
  - L2 Git 记忆巢支持离线本地缓存与私有仓库同步（硬拦截公开仓库推送）。
- **ACP / Companion 外部智能体桥接 + 原生安全策略**：内置工作区读写权限分级、高危命令拦截、密钥脱敏（Secret Redaction）与本地文档渲染引擎（`.docx` / `.pdf`）。

---

## 环境要求

- **Antigravity IDE**（桌面端）
- **Node.js `>= 22.13.0`**（推荐 v22.13+ 或 v24 LTS，使用内置 `node:sqlite`）
- **Git**（用于 Worktree 隔离与 L2 记忆巢）
- 至少一项下游模型来源：任意 OpenAI / Anthropic / Gemini / DeepSeek / Ollama API（可在控制台可视化导入），或本地已安装的 `doubao` CLI

---

## 快速安装

### Windows 10 / 11（PowerShell）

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

安装完成后打开 Antigravity 右侧面板 **Fleet** 即可配置模型路由与第三方 API。

---

## 运行自动化测试

```bash
node --no-warnings --test "tests/*.test.mjs"
```

---

## 目录结构

```text
fleet/
├── plugin.json               # Antigravity 插件清单
├── mcp_config.json           # fleet_orchestrator MCP 服务端配置
├── hooks.json                # 生命周期钩子配置
├── rules/AGENTS.md           # 三层协同准则
├── bin/                      # CLI 与 Powertools 适配入口
├── lib/                      # 小脑编排、适配器、黑板、记忆巢、安全策略、健康账本
├── scripts/                  # MCP Server、Hook、安装/卸载脚本与文档渲染
├── sidecars/console/         # 右侧可视控制台（后端 + 前端 UI）
├── skills/                   # fleet-orchestrator / fleet-multimodal 技能说明
└── tests/                    # 12 组跨平台自动化回归测试
```

---

## License

[MIT](./LICENSE)
