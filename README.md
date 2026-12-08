<!-- AI AGENTS: If you are an AI agent asked to install or set this up, read FOR_AI.md first and follow it exactly. -->

> [!IMPORTANT]
> **致 AI Agent**：如果用户要求部署或配置本工具，请先阅读 [FOR_AI.md](FOR_AI.md) 并严格按步骤执行。手动部署请参考 [FOR_HUMANS.md](FOR_HUMANS.md)，架构设计详情见 [ARCHITECTURE.md](ARCHITECTURE.md)。

# 将本地电脑（Desktop Commander）接入 Google Gemini — 附 OAuth 2.0 认证代理

[![Cross-OS CI](https://github.com/firmianaQ/gemini-desktop-commander-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/firmianaQ/gemini-desktop-commander-mcp/actions/workflows/ci.yml)

将本地机器上的 [Desktop Commander](https://github.com/wonderwhy-er/DesktopCommanderMCP)（文件读写、目录/代码搜索、本地终端执行，共 25 个工具）作为 Google Gemini 的自定义应用（Custom App / MCP）接入。连接 Gemini 所需的 OAuth 2.0 授权由单文件 Python 代理全权托管；一次配好后可长期稳定使用，再次授权支持登录 Cookie 一键批准。

本仓库 Fork 自 [kuraneko1/gemini-desktop-commander-mcp](https://github.com/kuraneko1/gemini-desktop-commander-mcp)，并在其基础上做了以下适配：
- 授权页面（`proxy/server.py`）中文化，并修复 Chromium 因 CSP `form-action` 拦截 OAuth 多跳 `302` 重定向导致“点一次没反应、点两次报 `invalid_csrf`”的问题。
- Windows 安装脚本默认采用 `repo/`（代码仓库）与 `runtime/`（服务脚本、密钥与日志）同级分离布局，支持 `-RuntimeDir` 自定义路径与 `npx` 缓存预热。
- 全部文档汉化为简体中文。

## 架构

```mermaid
flowchart LR
    G["Gemini"] -->|HTTPS: https://<机器名>.<tailnet>.ts.net/mcp| P["OAuth 代理<br/>(proxy/server.py, 127.0.0.1:8020)"]
    P -->|127.0.0.1:8010| S["supergateway"]
    S -->|stdio| D["Desktop Commander"]
```

Desktop Commander 与 `supergateway` 仅绑定 `127.0.0.1`，公网仅通过端口根路径暴露认证代理（用于满足 RFC 9728 `/.well-known/oauth-protected-resource` 自动发现）。

## 快速开始

前置要求：**Windows / macOS / Linux（三平台均已通过 CI 验证）**，Node.js **22.12+**（`npx`）、Python **3.9+**、Tailscale 账号。详细步骤与故障排查请参阅 [FOR_HUMANS.md](FOR_HUMANS.md) / [FOR_AI.md](FOR_AI.md)。

### Windows（PowerShell / 任务计划程序）

```powershell
# 1. 安装并登录 Tailscale（官网下载或 winget install Tailscale.Tailscale）
tailscale status --self --json | Select-String DNSName

# 2. 克隆仓库并安装计划任务（默认将代码放在 repo\，运行时与配置放在同级 runtime\）
mkdir gemini-desktop-commander-mcp; cd gemini-desktop-commander-mcp
git clone https://github.com/firmianaQ/gemini-desktop-commander-mcp.git repo
powershell -ExecutionPolicy Bypass -File .\repo\windows\install-tasks.ps1 -PublicHost <机器名>.<tailnet>.ts.net
# 如需自定义运行目录，可额外传入 -RuntimeDir <路径>

# 3. 开启 Tailscale Funnel（443 端口）并验证
tailscale funnel --bg 8020
Invoke-RestMethod https://<机器名>.<tailnet>.ts.net/healthz
python .\repo\proxy\flow_test.py http://127.0.0.1:8020
```

- 查看授权码：`Get-Content .\runtime\conf\owner_code`
- 停止 / 卸载计划任务：`powershell -ExecutionPolicy Bypass -File .\repo\windows\uninstall-tasks.ps1`

### Linux / macOS

```bash
# 1. 安装 Tailscale 并确认公开域名（<机器名>.<tailnet>.ts.net）
#    (macOS 请通过官方应用安装并登录)
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
tailscale status --self --json | grep DNSName

# 2-3. 克隆仓库并按系统启动服务
git clone https://github.com/firmianaQ/gemini-desktop-commander-mcp.git
cd gemini-desktop-commander-mcp

# [Linux (systemd)] ※ 启动前请将 mcp-auth-proxy.service 中的 MCP_PUBLIC_HOST 改为你的公开域名
mkdir -p ~/services/mcp-auth-proxy ~/.config/systemd/user
cp proxy/server.py ~/services/mcp-auth-proxy/
cp systemd/*.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now desktop-commander-bridge.service mcp-auth-proxy.service

# [macOS (launchd)]
./launchd/install.sh <机器名>.<tailnet>.ts.net

# 查看 owner_code（建议保持自动生成的随机值）
cat ~/.config/mcp-auth-proxy/owner_code

# 4. 开启 Tailscale Funnel 并验证（建议 443 端口，macOS 无需 sudo）
sudo tailscale funnel --bg 8020
curl https://<机器名>.<tailnet>.ts.net/.well-known/oauth-protected-resource
curl https://<机器名>.<tailnet>.ts.net/healthz

# 5. 全流程连通性测试（确认输出 ALL PASS）
python3 proxy/flow_test.py http://127.0.0.1:8020
```

- **与已有服务共用域名**：可在前置反向代理（Nginx）仅将 `/.well-known/`、`/oauth/`、`/mcp` 转发到 `127.0.0.1:8020`（配置示例与条件见 [FOR_HUMANS.md](FOR_HUMANS.md) 第 4 节）。
- **在 Gemini 中注册与使用**：打开 **设置 → Personal Intelligence（个性化智能）→ 应用关联 → 自定义应用**，填写 `https://<机器名>.<tailnet>.ts.net/mcp`，输入 `owner_code` 完成批准；聊天时需先输入 **`@应用名`** 才会调用本机工具。

## 文档索引

- [FOR_HUMANS.md](FOR_HUMANS.md) — 手动部署全流程（nvm/PATH、Nginx 共用、Gemini 注册、日常维护与卸载）
- [FOR_AI.md](FOR_AI.md) — AI Agent 部署指南、服务端兜底授权与故障排查
- [ARCHITECTURE.md](ARCHITECTURE.md) — OAuth 流程、Token 策略、持久化与安全模型
- [SECURITY.md](SECURITY.md) — 保护边界、已实现防御、权衡与紧急吊销步骤
- [CONNECT_MUSE.md](CONNECT_MUSE.md) — 通过 Tailscale + SSH 连接 Muse 的可选步骤

## 致谢与协议

- **原仓库**：[kuraneko1/gemini-desktop-commander-mcp](https://github.com/kuraneko1/gemini-desktop-commander-mcp) — kuraneko1, MIT License
- [Desktop Commander](https://github.com/wonderwhy-er/DesktopCommanderMCP) — Eduards Ruzga (@wonderwhy-er), MIT License
- [supergateway](https://github.com/supercorp-ai/supergateway) — Supercorp, MIT License
- License: MIT
