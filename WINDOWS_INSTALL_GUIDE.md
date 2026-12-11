# Fleet 插件 Windows 11 安装与双机同步指南

本压缩包（`fleet-windows-bundle.zip`）已完成 **Windows 11 原生适配**，包括：
- 自动查找 Windows 下 `%APPDATA%\npm\doubao.cmd`、`fnm`、`nvm-windows`、`Volta`、`Program Files\nodejs` 与 Antigravity 环境；
- 自动将 `.cmd` 包装器解包为 `node.exe` 直连调用（彻底规避 Windows Node 22/24 `spawn EINVAL` 报错与 `cmd.exe` 多行提示词转义截断）；
- 生命周期钩子针对 Windows `cmd /c` 单对引号规则专门加固（完美兼容 `C:\Program Files\nodejs\node.exe` 及含空格用户名路径）；
- 校验命令与工作区命令在 Windows 上自动切换为无弹窗 `PowerShell` 执行，超时回收自动使用 `taskkill /T /F` 清理进程树；
- Python 文档渲染引擎兼容 Python 3.8 ~ 3.14+（移除已废弃的 `imghdr`、自动跳过 `WindowsApps` 0 字节存根、规范化 JSON 反斜杠转义）。

---

## 一、Windows 11 前置检查（只需确认 2 项）

1. **Node.js >= 22.13**（推荐 Node 22 LTS 或 Node 24，因内置 `node:sqlite`）：
   - 在终端运行 `node -v` 查看版本；若低于 `v22.13.0`，用 `fnm install 24` / `nvm install 24` 或前往 nodejs.org 升级即可。
2. **豆包工作 CLI 已登录**（你已安装）：
   - 可在终端运行 `doubao auth status` 确认处于已登录状态。
3. **Git for Windows**（推荐安装，用于并发 Worktree 隔离与双机记忆巢同步）。

---

## 二、最省心装法：把下面这段提示词直接发给 Windows 11 里的 Antigravity

1. 把打包好的 **`fleet-windows-bundle.zip`** 复制到你的 Windows 11 电脑上（例如放到桌面或 `D:\Agent_collaboration\`、`C:\Users\<你的用户名>\Agent_collaboration\`）。
2. 打开 Windows 11 上的 **Antigravity**，将下面整段提示词复制粘贴发给它（**只需把第一行的压缩包路径改成你实际放的位置**）：

```markdown
请帮我安装并验证我自己开发的跨平台多智能体协同插件 `fleet`：

1. 插件压缩包位置在：`C:\Users\<你的用户名>\Desktop\fleet-windows-bundle.zip`（如果我已经解压到了当前工作区目录，请直接使用解压后的 `fleet` 文件夹）。
2. 请将它解压到一个固定源码目录：`"$env:USERPROFILE\Agent_collaboration\fleet"`（确保解压后该目录下直接能看到 `plugin.json` 和 `install.ps1`，不要多套一层目录）。
3. 检查本机 `node -v` 是否 `>= v22.13.0`（如本机装有 `fnm` / `nvm` 多版本 Node，请切换到 v22.13+ 或 v24），然后在 `"$env:USERPROFILE\Agent_collaboration\fleet"` 目录执行安装脚本：
   `powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1`
4. 安装完成后，请运行全套跨平台自动化测试验证功能正常：
   `node --no-warnings --test tests/binary-and-settings.test.mjs tests/custom-providers.test.mjs tests/direct-cockpit.test.mjs tests/memory-and-blackboard.test.mjs tests/e2e-orchestration.test.mjs`
5. 再运行一次状态自检确认 Windows 本机的 `doubao` CLI（19 个模型）已被识别：
   `node --no-warnings .\bin\fleet.mjs status`
6. 全部通过后，把检测到的 `doubao` 模型数量、记忆巢路径汇报给我，并给我打开右侧面板的快捷入口链接 `[Fleet](sidecar://fleet/console/)`。
```

> **提示**：首次在 Windows 11 安装完成后，如果右侧边栏还没有立刻出现 **Fleet** 图标，重启一次 Windows 上的 Antigravity 客户端即可自动挂载自启动（后续每次打开 Antigravity 都会自动运行，无需再输入命令）。

---

## 三、（可选）打通 Linux 与 Windows 11 双机「L2 共享记忆巢」云端自动同步

因为 `Fleet` 内置了类似 `agent-memory-nest` 的双模 Git 记忆巢，你可以创建一个**私有** GitHub / GitLab / Gitee 空仓库（例如 `git@github.com:<你的账号>/fleet-memory-nest.git`，**切记设为 Private 私有仓库**）：

1. **在当前 Linux 电脑执行一次**：
   ```bash
   cd ~/Agent_collaboration/memory-nest
   git remote add origin <你的私有仓库地址>
   git push -u origin main
   ```
2. **在 Windows 11 电脑（或直接让 Windows 的 Antigravity 帮你执行）**：
   ```powershell
   cd "$env:USERPROFILE\Agent_collaboration\memory-nest"
   git remote add origin <你的私有仓库地址>
   git pull --rebase origin main
   git push -u origin main
   ```

配置完成后：
- **有网时**：Linux 和 Windows 11 两台电脑打开对话结束任务时都会自动双向同步 `memory-nest`（各自按主机名隔离 `agents/<host>/`，共享 `projects/` 与 `shared/`）；
- **无网时**：自动退回本地提交 + `plugin_data/fleet/memory-cache` 离线镜像，绝不卡死报错。
