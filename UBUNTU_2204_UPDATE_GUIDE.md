# Fleet v1.1.0 — Ubuntu 22.04 升级与安装指南

本压缩包（`fleet-ubuntu22.04-v1.1.0.zip`）已完成 **Ubuntu 22.04 LTS 原生适配与 v1.0 → v1.1.0 无损平滑升级加固**，包括：

- **纯 Unix LF (`\n`) 换行与 POSIX `0755` 执行权限内置**：彻底避免 Windows 跨机传输导致的 `/usr/bin/env: 'bash\r': No such file or directory` 报错；
- **Ubuntu 22.04 多版本 Node `>= 22.13` 智能筛选闸门**：自动绕过 Ubuntu 22.04 `apt` 自带的旧版 `/usr/bin/node`（v12/v18），按优先级从 `fnm`、`nvm`、`Volta`、`mise`、`asdf`、`/usr/local/bin`、`/snap/bin` 中实测挑选具备内置 `node:sqlite` 的 Node 22.13+ / Node 24 持久化路径写入 MCP 与生命周期钩子；
- **Linux 全局 CLI 搜索路径补齐**：即使从 GNOME 桌面图标启动 Antigravity（无 `~/.bashrc` 交互式 `PATH`），也能稳定识别 `~/.npm-global/bin`、`~/.local/share/pnpm`、`fnm`、`nvm`、`/snap/bin` 下的 `doubao`、外部 ACP Agent 与 LibreOffice；
- **无损平滑热升级**：保留已有 `~/.gemini/antigravity/plugin_data/fleet/settings.json`（API Key、自定义渠道、角色路由）、`fleet.sqlite` 历史记录与 `~/Agent_collaboration/memory-nest` 记忆巢，自动补齐 v1.1.0 新增配置项、升级 SQLite 健康账本/审批表、同步安装 `agy-powertools-mods-fleet` 桥接模块并热重启右侧 `Fleet` 控制台。

---

## 一、Ubuntu 22.04 前置条件（通常你已具备）

1. **Node.js >= 22.13**（推荐通过 `fnm` 或 `nvm` 安装 Node 22 LTS 或 Node 24）；
2. **`doubao` CLI 已登录**（可选运行 `doubao auth status` 确认 19 个飞书模型在线）；
3. **`git` 与 `python3`**（Ubuntu 22.04 默认自带 Python 3.10，零第三方依赖即可运行文档渲染引擎）。

---

## 二、一键升级：把下面这段提示词直接发给 Ubuntu 22.04 里的 Antigravity

将 **`fleet-ubuntu22.04-v1.1.0.zip`** 传到你的 Ubuntu 22.04 电脑（例如放到 `~/Downloads/` 或 `~/Desktop/`），然后把下面整段提示词发给 Ubuntu 上的 Antigravity（**只需把第 1 条的压缩包路径改成你实际存放的位置**）：

```markdown
请帮我将本机的跨平台多智能体协同插件 `fleet` 平滑升级到 `v1.1.0` 并完成全量验证：

1. 新版插件压缩包位置在：`~/Downloads/fleet-ubuntu22.04-v1.1.0.zip`（若放到桌面或其他目录，请按该实际路径读取）。
2. 在覆盖源码前，如果 `"$HOME/Agent_collaboration/fleet"` 已存在旧版源码目录，请先将其备份或清空旧文件（**注意：严禁删除或清空 `"$HOME/Agent_collaboration/memory-nest"` 和 `"$HOME/.gemini/antigravity/plugin_data/fleet"`，以完整保留我的记忆巢、API Key 和历史配置**），然后将压缩包解压到 `"$HOME/Agent_collaboration/fleet"`（确保该目录下直接包含 `plugin.json` 和 `install.sh`，不要多套一层目录；若系统未装 `unzip`，可用 `python3 -m zipfile -e` 解压）。
3. 检查并确保使用 `>= v22.13.0` 的 Node（若本机有 `fnm` / `nvm` 多版本 Node，请加载或切换到 v22.13+ / v24），进入 `"$HOME/Agent_collaboration/fleet"` 执行升级安装脚本：
   `chmod +x ./install.sh && bash ./install.sh`
4. 安装完成后，使用该 Node (>=22.13) 运行全部 12 个跨平台自动化测试套件，确认所有模块在 Ubuntu 22.04 下 100% 通过：
   `node --no-warnings --test tests/*.test.mjs`
5. 运行状态自检与伴生桥接检查，确认插件版本已升至 `1.1.0`、本机 `doubao` CLI（19 个飞书模型）与 Powertools 桥接均就绪：
   `node --no-warnings ./bin/fleet.mjs status`
6. 全部通过后，向我汇报当前版本号、检测到的 `doubao` 模型数量、保留的 `settings.json` 与记忆巢路径，并给出打开右侧控制台的快捷入口 `[Fleet](sidecar://fleet/console/)`。
```
