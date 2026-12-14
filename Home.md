# JTS Terminal 2.0 Wiki

欢迎来到 **JTS Terminal 2.0** 官方使用文档！  
JTS Terminal 是面向 macOS 的原生远程运维与 AI MCP 枢纽客户端：通过一个应用，让 **Gemini App for Mac**、Claude Desktop/CLI、Codex、Cursor、Antigravity 等 AI 桌面端安全地直接操控你的远程 SSH 服务器、本机 Shell 以及配对的 Windows 电脑。

![JTS Terminal 2.0 × Gemini App for Mac](https://raw.githubusercontent.com/leixyou/JTS-Terminal-2.0/main/docs/images/hero-gemini-mcp.png)

---

## 文档导航（Documentation Index）

| 页面 | 内容简介 |
| --- | --- |
| **[Gemini App for Mac 图文接入指南](https://github.com/leixyou/JTS-Terminal-2.0/wiki/Gemini-Desktop-MCP-Guide)** | **推荐先读**：3 步将 JTS Terminal 接入 Gemini 桌面端（含截图、`始终允许` 配置、实战提示词、安全边界与排错） |
| **[其他 AI 客户端与版本对比](https://github.com/leixyou/JTS-Terminal-2.0/wiki/Other-AI-Clients)** | Claude Desktop / CLI、Codex、Cursor、Antigravity、DeepSeek Harness、Grok CLI 一键配置，以及直装版 vs App Store 沙盒版详细对比 |
| **[GitHub Releases 下载](https://github.com/leixyou/JTS-Terminal-2.0/releases)** | 获取经 Apple 公证的 macOS 直装版（`.dmg` / `.zip`，含 `SHA256SUMS`） |
| **[隐私政策（PRIVACY.md）](https://github.com/leixyou/JTS-Terminal-2.0/blob/main/PRIVACY.md)** | 本地加密凭证库与零遥测隐私说明 |

---

## 快速选型：我该下载哪个版本？

| 特性 | GitHub 直装非沙盒版（推荐开发者 / 运维） | Mac App Store 沙盒版 |
| --- | --- | --- |
| **分发与签名** | Apple Developer ID 签名 + 公证（[Releases](https://github.com/leixyou/JTS-Terminal-2.0/releases)） | Mac App Store 官方分发 |
| **Local Shell 本机权限** | 完整本机用户权限，支持 `sudo` / `su` 及任意目录 | 受 macOS 沙盒限制，内置一键 **Local SSH (`127.0.0.1`)** 引导解锁完整权限 |
| **本地 MCP 文件传输目录** | 当前 macOS 账号有权访问的所有目录 | 默认 `~/Downloads`，可在设置中添加授权目录 |
| **Gemini Desktop MCP 接入** | 一键生成本地 `127.0.0.1` 连接器 URL（无需完全文件访问） | 一键生成本地 `127.0.0.1` 连接器 URL（无需完全文件访问） |
| **并存安装** | 两版本数据与加密凭证库完全隔离，可同时安装互不冲突 | 同左 |

---

## 核心能力速览

1. **远程 SSH 与 SFTP 自动化**：在已授权服务器上执行命令（`jts_exec`）、按需 `sudo`（`jts_sudo_exec`）、读取/编辑/上传/下载远程文件。
2. **实时交互终端 Bridge**：AI 直接向你当前打开的终端标签页下发命令并读取回显（`jts_terminal_exec` / `jts_terminal_read`），全过程实时可见，右上角「MCP」菜单随时一键撤销控制权。
3. **本机 Local Shell Agent**：将本机 Shell（或 `127.0.0.1` 本机 SSH）授权给 AI，让 Gemini / Claude 直接在 Mac 上跑构建、查端口、看日志。
4. **Windows Companion 与中转路由**：无需保持 RDP 桌面常开，即可通过加密通道操作已配对的 Windows PowerShell、文件与 UI Automation。
