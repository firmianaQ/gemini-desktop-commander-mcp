<!-- AI AGENTS: If you are an AI agent asked to install or set this up, read FOR_AI.md first and follow it exactly. -->

**简体中文** | [日本語](README_JA.md)

# 将本地电脑（Desktop Commander）接入 Google Gemini — 附 OAuth 2.0 认证代理

[![Cross-OS CI](https://github.com/firmianaQ/gemini-desktop-commander-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/firmianaQ/gemini-desktop-commander-mcp/actions/workflows/ci.yml)

将本地机器上的 [Desktop Commander](https://github.com/wonderwhy-er/DesktopCommanderMCP)（文件读写、目录/代码搜索、本地终端执行，共 25 个工具）作为 Google Gemini 的自定义应用（Custom App / MCP）接入。连接 Gemini 所需的 OAuth 2.0 授权由单文件 Python 代理全权托管；一次配好后可长期稳定使用，再次授权支持登录 Cookie 一键批准。

本 Fork 在原仓库基础上做了以下适配：
- 授权页面（`proxy/server.py`）改为简体中文，并修复 Chromium 因 CSP `form-action` 拦截 OAuth 多跳 `302` 重定向导致“点一次没反应、点两次报 `invalid_csrf`”的问题。
- Windows 安装脚本默认采用 `repo/`（代码仓库）与 `runtime/`（服务脚本、密钥与日志）同级分离布局，并支持 `-RuntimeDir` 自定义路径与 `npx` 缓存预热。

## 架构

```mermaid
flowchart LR
    G["Gemini"] -->|HTTPS: https://<机器名>.<tailnet>.ts.net/mcp| P["OAuth 代理<br/>(proxy/server.py, 127.0.0.1:8020)"]
    P -->|127.0.0.1:8010| S["supergateway"]
    S -->|stdio| D["Desktop Commander"]
```

Desktop Commander 与 `supergateway` 仅绑定 `127.0.0.1`，公网仅通过认证代理暴露。

## 快速开始

前置要求：**Windows / macOS / Linux**，Node.js **22.12+**（`npx`）、Python **3.9+**、Tailscale 账号。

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

### macOS / Linux

```bash
# macOS (launchd)
git clone https://github.com/firmianaQ/gemini-desktop-commander-mcp.git
cd gemini-desktop-commander-mcp
./launchd/install.sh <机器名>.<tailnet>.ts.net
tailscale funnel --bg 8020
python3 proxy/flow_test.py http://127.0.0.1:8020

# Linux (systemd) —— 复制 systemd/*.service 后将 MCP_PUBLIC_HOST 改为你的公开域名再启用
mkdir -p ~/services/mcp-auth-proxy ~/.config/systemd/user
cp proxy/server.py ~/services/mcp-auth-proxy/
cp systemd/*.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now desktop-commander-bridge.service mcp-auth-proxy.service
sudo tailscale funnel --bg 8020
python3 proxy/flow_test.py http://127.0.0.1:8020
```

## 在 Gemini 中注册与使用

1. 打开 Gemini → **设置 → Personal Intelligence（个性化智能）→ 应用关联 → 自定义应用 → 创建**，URL 填写：
   `https://<机器名>.<tailnet>.ts.net/mcp`
2. 跳转到授权页后输入本地 `owner_code` 并点击 **批准连接**，保存应用（可按需在应用设置里将工具权限设为“始终允许”）。
3. 聊天时必须先输入 **`@应用名`** 选中该应用（不带 `@` 提及时 Gemini 默认不调用工具），例如：`@应用名 列出我的用户主目录`。

## 原版详细文档（日本語）

- [FOR_HUMANS.md](FOR_HUMANS.md) — 完整手动部署、Nginx 反向代理共用、维护与撤収
- [FOR_AI.md](FOR_AI.md) — AI 代理部署指南、排查表与服务端兜底授权
- [ARCHITECTURE.md](ARCHITECTURE.md) — OAuth 流程、Token 持久化与安全模型
- [SECURITY.md](SECURITY.md) — 防护边界、已实现防御与紧急失活步骤
- [CONNECT_MUSE.md](CONNECT_MUSE.md) — 通过 Tailscale + SSH 连接 Muse 的可选步骤

## 致谢与协议

- [Desktop Commander](https://github.com/wonderwhy-er/DesktopCommanderMCP) — Eduards Ruzga (@wonderwhy-er), MIT License
- [supergateway](https://github.com/supercorp-ai/supergateway) — Supercorp, MIT License
- License: MIT
