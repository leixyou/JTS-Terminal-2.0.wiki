# Gemini App for Mac 接入 JTS Terminal 2.0 完整图文教程

通过 JTS Terminal 2.0 内置的本地 `127.0.0.1` Streamable HTTP MCP 服务，你可以让 **Gemini App for Mac** 直接操控你的远程 Linux/macOS SSH 服务器、本机 Shell 与已配对的 Windows 设备，把桌面聊天窗口变成真正的系统级运维 Agent。

> **适用版本**：JTS Terminal 2.0（GitHub 直装公证版与 Mac App Store 沙盒版**均完整支持**，且都无需向 Gemini 授予「完全文件访问」权限）+ Gemini App for Mac（含「连接器 → + 自定义」入口的版本）。

---

## 准备工作：为目标服务器开启 AI / MCP 授权

JTS Terminal 默认**不向 AI 暴露任何服务器或终端**，只有你显式授权的目标才对 AI 可见：

1. 在 JTS Terminal 左侧服务器列表中，右键或选中任意 **SSH 服务器**或 **Local Shell** 配置，打开 **服务器属性（Server Properties）**。
2. 开启 **AI / MCP 访问（AI / MCP Access）**，并设置一个简短易记的别名（例如 `prod-api`、`staging-web`、`my-mac`）。
3. 按需决定是否允许该目标执行 `sudo` 或开放长期终端控制；之后随时可以在属性或终端顶部栏一键撤销。

---

## 步骤 1：在 JTS Terminal 中一键配置并复制连接器 URL

1. 点击顶部菜单栏 **`MCP > 配置 Gemini Desktop`**（或打开 **`设置 > MCP`**，在 AI 客户端列表中找到 **Gemini Desktop** 并点击配置）。
2. JTS Terminal 会自动完成三件事：
   - 启动仅绑定本机回环地址 `127.0.0.1` 的 **Streamable HTTP MCP 服务**；
   - 为本次注册生成独立的 **256-bit 随机能力令牌**并写入 `~/.gemini/config/mcp_config.json`；
   - 在完成弹窗与 **`管理`** 菜单中提供一键 **`复制 Gemini 连接器 URL`** 按钮（格式：`http://127.0.0.1:<端口>/mcp/t/<令牌>`）。
3. 点击 **`复制 Gemini 连接器 URL`** 将地址复制到剪贴板。

![步骤 1：在 JTS Terminal 中一键配置 Gemini Desktop 并启动本地 HTTP MCP](https://raw.githubusercontent.com/leixyou/JTS-Terminal-2.0/main/docs/images/wiki-step1-mcp-settings.png)

> **提示**：如果你使用 **GitHub 直装版**，右侧「本地传输文件夹」会显示 **`直装版（完整权限）`**，本地 MCP 上传/下载可直接访问当前 macOS 账号有权访问的所有目录；如果你使用 **Mac App Store 沙盒版**，默认可访问 `~/Downloads`，也可在该区域手动添加授权文件夹。

---

## 步骤 2：在 Gemini App「连接器」中添加本地连接器并设为「始终允许」

1. 打开 **Gemini App for Mac**，进入顶部标签页 **`关联应用`（连接器 / Connectors）**。
2. 点击右上角 **`+ 自定义`** 按钮，在弹窗中按以下清单填写：
   - **连接器类型**：选择 **`本地`（Local）**
   - **名称**：填写 `jts-terminal`
   - **URL / 命令**：直接按 `⌘V` 粘贴刚才从 JTS Terminal 复制的 URL（`http://127.0.0.1:<port>/mcp/t/<token>`）
   - **完全文件访问（Full File Access）**：**无需勾选**（因为流量通过本机 HTTP 回环直连 JTS Terminal，不依赖子进程访问文件系统）
3. 点击保存并等待连接成功，即可在已安装连接器中看到 **`jts-terminal`** 及其暴露的 31 个 MCP 工具。
4. **强烈建议设置免重复确认**：点击已安装的 **`jts-terminal`** 进入权限设置，将常用工具权限设为 **`始终允许`（Always Allow）**（JTS Terminal 已对所有只读查询工具正确标注 `readOnlyHint: true` 与 `destructiveHint: false`，可安全放行日常巡检与操作）。

![步骤 2：在 Gemini App 连接器右上角点击 + 自定义 -> 本地 粘贴连接器 URL](https://raw.githubusercontent.com/leixyou/JTS-Terminal-2.0/main/docs/images/wiki-step2-gemini-connectors.png)

> **为什么需要粘贴一次连接器 URL？**  
> Gemini App for Mac 的「连接器」面板读取其应用内部受保护的 SwiftData 数据库（`custom-local-mcp-servers.store`），而工具的「始终允许」状态保存在 Gemini 账号云端，因此外部应用无法静默篡改 Gemini 的连接器列表。通过 JTS Terminal 一键复制包含独立令牌的本地连接器 URL，在弹窗里粘贴一次即可完成长期绑定，后续重开无需重复配置。

---

## 步骤 3：在 Gemini 对话中直接 `@jts-terminal` 实战操作

保持 JTS Terminal 在后台或前台运行，打开一个新的 Gemini 对话（或任务模式），直接用 `@jts-terminal` 下达指令即可！

![步骤 3：在 Gemini 中直接 @jts-terminal，实时驱动远程服务器与本机终端](https://raw.githubusercontent.com/leixyou/JTS-Terminal-2.0/main/docs/images/wiki-step3-live-mcp-terminal.png)

打开对应服务器终端后，你会看到：
- 顶部橙色横幅清晰提示 **`MCP 可通过 prod-api · Terminal tab 1 控制这个终端`**；
- 终端内实时打印 AI 执行的开始标记、命令标准输出与退出码耗时（如 `[JTS MCP 83cbedad] exit 0 · 250 ms`）；
- 右上角 **`MCP`** 下拉菜单支持随时暂停或撤销该终端的 AI 控制权限。

### 常用实战提示词示例

```text
# 1. 列出可操作服务器并巡检资源与 Docker
@jts-terminal 先列出我已授权的服务器，然后在 prod-api 上检查 CPU、内存、磁盘空间和正在运行的 Docker 容器。

# 2. 实时排查日志并修复配置
@jts-terminal 读取 prod-api 上 /var/log/nginx/error.log 最近 100 行，帮我定位 502 原因并给出修复方案。

# 3. 上传本地文件到服务器
@jts-terminal 把我 Mac 上 ~/Downloads/nginx.conf 上传到 prod-api 的 /tmp/nginx.conf，校验配置语法无误后再提示我。

# 4. 直接驱动本机 Mac Shell 当开发 Agent
@jts-terminal 在我的 Local Shell 中检查当前有哪些进程监听 8080 端口，并帮我查看项目目录最近的 git status。

# 5. 跨系统操作已配对的 Windows 主机
@jts-terminal 查看我配对的 Windows 设备状态，用 PowerShell 查询关键服务是否正在运行。
```

---

## 安全架构说明（Security Boundaries）

JTS Terminal 的本地 HTTP MCP 服务遵循最小权限与纵深防御原则：

- **严格仅监听 `127.0.0.1`**：绝不暴露在局域网或公网网卡上。
- **反跨站与 DNS 重绑定防护**：拒绝任何携带浏览器 `Origin` 头的请求（返回 `403`），并严格校验 `Host` 必须为本机回环地址。
- **独立 256-bit 能力令牌**：支持 `Authorization: Bearer <token>` 与连接器路径令牌 `/mcp/t/<token>`（恒定时间比对，永不写入日志）。
- **一键吊销**：在 JTS Terminal 中取消注册 Gemini Desktop 或重置 MCP 客户端注册，旧令牌立即失效。
- **凭据不出本机**：SSH 私钥、密码、跳板机凭据均加密保存在本地 SQLite 凭证库中，AI 永远无法直接读取你的明文私钥或密码。

---

## 常见问题排查（Troubleshooting）

### 1. Gemini 提示「工具列表中没有 jts-terminal」或直接用了 Gemini 内置本地工具
- 确认已在 Gemini **`连接器`** 中通过 **`+ 自定义 → 本地`** 添加了 `jts-terminal` 并处于**已启用**状态（仅仅写入 `~/.gemini/config/mcp_config.json` 不会自动出现在 Gemini 桌面端的连接器 UI 中）。
- 新增或修改连接器后，**新建一个 Gemini 对话**再尝试 `@jts-terminal`。
- 确认 JTS Terminal 正在运行，且 **`设置 > MCP`** 中的 **`本地 HTTP 端点`** 为绿色在线状态。

### 2. 提示权限不足、无法执行 `sudo` 或无法读取某本机目录
- 如果你使用的是 **Mac App Store 沙盒版**：
  - 本地 Shell 中无法运行 `sudo` 属于 macOS App Sandbox 强制限制；可在 Local Shell 顶部提示栏点击一键引导，使用本机 **Local SSH (`127.0.0.1`)** 获得完整本机 Shell 权限，或直接安装 **[GitHub 直装公证版](https://github.com/leixyou/JTS-Terminal-2.0/releases)**。
  - 若是本机文件上传提示路径未授权，请到 **`设置 > MCP > 本地传输文件夹`** 添加该目录。
- 如果你希望 AI 在远程 SSH 服务器上执行 `sudo`，请在对应服务器的 **服务器属性 > AI / MCP 访问** 中显式勾选允许 `sudo`。

### 3. 连接器显示离线或连接超时
- 检查 JTS Terminal 是否已退出；重新打开 JTS Terminal 后本地 HTTP MCP 会自动监听原端口并恢复可用。
- 如果你曾点击过「重新注册」或「重置 MCP 客户端注册」，令牌会轮换为新值：请重新点击 **`复制 Gemini 连接器 URL`** 并更新 Gemini 连接器中的 URL。
