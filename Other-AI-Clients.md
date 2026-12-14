# 其他 AI 客户端接入与版本选择

除 **Gemini App for Mac** 外，JTS Terminal 2.0 内置了面向所有主流 AI 客户端的一键 MCP 注册向导。

---

## 支持的 AI 客户端一览

在 JTS Terminal 顶部菜单栏点击 **`MCP`**，或进入 **`设置 > MCP`**，即可一键配置、更新或撤销以下客户端：

| 客户端 | 接入方式 | 配置文件 / 说明 |
| --- | --- | --- |
| **Gemini App for Mac** | 本地 `127.0.0.1` Streamable HTTP | 见 [Gemini App for Mac 图文接入指南](https://github.com/leixyou/JTS-Terminal-2.0/wiki/Gemini-Desktop-MCP-Guide) |
| **Claude Desktop** | 原生 MCP Bridge（stdio） | 自动写入 `claude_desktop_config.json`，支持预览 diff 后保存 |
| **Claude CLI (`claude`)** | 原生 MCP Bridge（stdio） | 自动注册到 Claude Code，并可在 MCP 设置页一键授予工具免确认规则 |
| **Codex Desktop & Codex CLI** | 原生 MCP Bridge（stdio） | 自动更新 Codex 配置中的 `jts-terminal` 条目 |
| **Cursor** | 原生 MCP Bridge（stdio） | 自动更新 Cursor MCP 配置 |
| **Antigravity** | 原生 MCP Bridge（stdio） | 自动更新 Antigravity MCP 配置 |
| **DeepSeek Harness** | 原生 MCP Bridge（stdio） | 自动更新 DeepSeek Harness MCP 配置 |
| **Grok CLI** | 原生 MCP Bridge（stdio） | 自动更新 Grok CLI MCP 配置 |

> JTS Terminal 只读写属于自身的 `jts-terminal` 配置条目，**不会覆盖或破坏你已有的其他 MCP 服务器配置**，且在保存前会展示改动内容。

---

## 暴露的核心 MCP 工具分组

接入后，AI 客户端默认可发现并按权限调用以下 4 组工具（所有只读工具均标注 `readOnlyHint: true` 与 `destructiveHint: false`）：

1. **SSH 与 SFTP 工具**：`jts_list_servers`、`jts_exec`、`jts_sudo_exec`、`jts_list_dir`、`jts_read_file`、`jts_write_file`、`jts_upload_file`、`jts_download_file`、`jts_stat`、`jts_mkdir`、`jts_rename`、`jts_remove`
2. **实时终端 Bridge 工具**：`jts_list_open_terminals`、`jts_open_terminal`、`jts_terminal_exec`、`jts_terminal_read`
3. **Windows 桌面与 UI Automation 工具**：`jts_list_targets`、`jts_open_desktop`、`jts_close_desktop`、`jts_desktop_status`、`jts_desktop_observe`、`jts_desktop_uia`、`jts_desktop_action`、`jts_windows_exec`、`jts_windows_files`、`jts_windows_task`
4. **独立中转（Relay）与无值守 Windows 设备工具**：`jts_device_status`、`jts_device_exec`、`jts_device_task`、`jts_device_files`、`jts_companion_pairing`

---

## GitHub 直装版 vs Mac App Store 沙盒版详细对比

两个版本基于完全相同的核心代码构建，你可以根据日常运维习惯选择，甚至同时安装在同一台 Mac 上（数据目录与加密 SQLite 凭证库完全独立，互不干扰）：

| 维度 | GitHub Releases 直装版（非沙盒） | Mac App Store 沙盒版 |
| --- | --- | --- |
| **获取方式** | [GitHub Releases](https://github.com/leixyou/JTS-Terminal-2.0/releases)（Developer ID 签名 + Apple 公证） | Mac App Store |
| **Local Shell 本机权限** | 原生完整权限：支持 `sudo`/`su`、Homebrew、Docker、任意工作目录 | 受 macOS App Sandbox 约束；内置一键 **Local SSH (`127.0.0.1`)** 引导解锁完整权限 |
| **本地文件上传/下载** | 无需手动授权，支持账号有权访问的任意本地目录 | 默认支持 `~/Downloads`，可在 `设置 > MCP > 本地传输文件夹` 按需授权额外目录 |
| **`ssh-agent` 兼容** | 原生 macOS `ssh-agent` + 第三方代理（1Password、Secretive 等） | 原生 macOS `launchd` `ssh-agent` |
| **RDP / Relay XPC Helper** | 独立进程沙盒化（纵深防御） | 独立进程沙盒化 |
| **Gemini / Claude / Codex MCP** | 完整支持 | 完整支持 |
