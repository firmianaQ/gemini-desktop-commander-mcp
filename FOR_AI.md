# FOR_AI.md — AI Agent 部署指南

本文档用于指导 AI Agent 在目标机器上部署本仓库（将本地 Desktop Commander 通过 OAuth 代理接入 Google Gemini）。仅在用户明确要求部署时执行。

## 硬性规则

1. **严禁输出或记录任何密钥信息。** 不得将 `owner_code`、`master_bearer`、`cookie_secret`、`store.json` 的文件内容写入聊天回复、日志、Git 提交或持久化记忆中。检查文件存在性时只查看文件名和权限（0600），可核对哈希前几位，绝不读取原文内容。
2. **`owner_code` 必须由用户本人输入。** 到达 Gemini 注册流程的授权页面时应暂停，把输入框交由用户本人填写。服务端兜底脚本 `proxy/approve_latest.py` **每次使用前都必须向用户明确询问“是否允许在服务端自动解决本次授权？”并获得明确同意后才能执行**，不得沿用过去的同意或自行猜测（详见下文「授权自动解决流程」）。
3. **禁止将 Desktop Commander / supergateway 绑定到 localhost 以外的地址。** supergateway 的 `--host 127.0.0.1` 是强制要求，对外只能通过认证代理暴露。
4. **不得擅自停止机器上正在运行的其他服务。** 若默认端口（代理 `8020`、上游 `8010`）已被占用，应修改端口配置或先向用户确认。
5. **不得将公开域名、用户名等特定环境信息写入 Git 跟踪文件。**（应仅写入系统服务配置或独立运行时目录中。）

## 部署步骤

前置条件：Linux（systemd，实机 + CI 验证）/ macOS（E2E 通过 CI 验证）/ Windows（PowerShell + 任务计划程序，实机 + CI 验证），Node.js **22.12+**（`npx` 可用），Python **3.9+**，Tailscale（公网暴露使用 Funnel；若未安装需先安装并登录）。

先确认目标机器的操作系统，按对应系统执行第 1–3 步：

- **Windows**：在 PowerShell 执行 `powershell -ExecutionPolicy Bypass -File .\repo\windows\install-tasks.ps1 -PublicHost <公开域名>` 即可完成 `npx` 缓存预热、文件部署到同级 `runtime\`（`service\` 与 `conf\`，支持 `-RuntimeDir` 自定义）、保存 `public_host` 以及注册并启动计划任务。随后运行 `Invoke-RestMethod http://127.0.0.1:8020/healthz` 确认返回 `ok`，进入第 4 步（日志位于 `runtime\conf\proxy.log`）。
- **macOS**：克隆仓库后执行 `./launchd/install.sh <公开域名>` 即可完成文件部署、`MCP_PUBLIC_HOST` 配置、LaunchAgent 注册与启动。运行 `curl -s http://127.0.0.1:8020/healthz` 确认返回 `ok`，进入第 4 步（日志位于 `~/Library/Logs/mcp-auth-proxy.log`）。
- **Linux**：按以下第 1–3 步执行：

1. 部署文件（如尚未克隆仓库，请先 `git clone` 并进入仓库目录）：
   ```bash
   mkdir -p ~/services/mcp-auth-proxy ~/.config/systemd/user
   cp proxy/server.py ~/services/mcp-auth-proxy/
   cp systemd/*.service ~/.config/systemd/user/
   ```
2. 修改 `~/.config/systemd/user/mcp-auth-proxy.service` 中的 `MCP_PUBLIC_HOST` 为公开域名（不带 `https://`）。如需调整端口，需同步修改 `MCP_PROXY_PORT` / `MCP_UPSTREAM_PORT` 与 bridge 的 `--port`。
3. 启动服务：
   ```bash
   systemctl --user daemon-reload
   systemctl --user enable --now desktop-commander-bridge.service mcp-auth-proxy.service
   systemctl --user is-active desktop-commander-bridge.service mcp-auth-proxy.service
   curl -s http://127.0.0.1:8020/healthz   # -> ok
   ```
   首次启动时会在 `~/.config/mcp-auth-proxy/` 生成密钥文件，请确认权限为 `0600`（不要查看内容）。
   若 bridge 启动失败，请检查 Node.js 路径：unit 文件中 `ExecStart` 默认为 `/usr/bin/npx`，在 nvm / fnm / volta 环境下仅替换 `which npx` 还不够，内层的 `npx`/`node` 在 systemd 用户会话的 `PATH` 中找不到同样会退出。此时需在 bridge 的 unit 中补充 `Environment=PATH=<node 的 bin 目录>:/usr/local/bin:/usr/bin:/bin`。此外若需 SSH 退出后继续保持运行，请执行一次 `loginctl enable-linger $USER`。
4. **公网暴露（Tailscale Funnel）**：由于 Gemini 由 Google 服务器发起回调连接，必须具备公网可达的 HTTPS URL（仅 tailnet 内网地址无效）。公开域名格式为 `<机器名>.<tailnet>.ts.net`，需与 `MCP_PUBLIC_HOST` 完全一致。普通的 `tailscale status` 仅显示短主机名，完整域名需通过 `tailscale status --self --json` 查看 `DNSName`。原则上该公开域名应专用于本服务；若 443 端口已被原有公网服务占用，不要强制抢占，可参考 [FOR_HUMANS.md](FOR_HUMANS.md) 第 4 节的「与现有公网服务共用域名」方案，在前置 Nginx 仅转发 `/.well-known/`、`/oauth/`、`/mcp` 三条路径。
   ```bash
   sudo tailscale funnel --bg 8020   # 首次运行需打开输出的链接启用 Funnel（并确认管理后台开启了 HTTPS 证书）后再执行
   tailscale funnel status           # 确认显示 https://<机器名>.<tailnet>.ts.net (Funnel on)
   ```
   随后验证外部可达性：
   ```bash
   curl https://<公开域名>/.well-known/oauth-protected-resource   # 应返回 JSON
   curl -X POST https://<公开域名>/oauth/register -H 'Content-Type: application/json' \
     -d '{"redirect_uris":["https://example.com/cb"],"client_name":"probe"}'  # 应返回 201
   ```
5. **全流程测试**：
   ```bash
   python3 proxy/flow_test.py http://127.0.0.1:8020   # Windows: python proxy\flow_test.py http://127.0.0.1:8020
   ```
   确认输出 `ALL PASS`。`flow_test.py` 在本机直接读取 `owner_code`，密钥不会离开本机。
6. **在 Gemini 中注册（引导用户完成）**：
   - Gemini → 设置 → Personal Intelligence（个性化智能）→ 应用关联 → 自定义应用 → 创建 → 填写 `https://<公开域名>/mcp` → 连接并同意
   - 跳转到授权页后**暂停**，由用户自行输入 `owner_code`（硬性规则 2）
   - 在保存弹窗中命名并保存后，确认关联页面显示「已连接」及约 25 个可用工具
   - 在 Gemini 聊天框中输入 **`@应用名`** 并发送测试指令（例如“列出用户主目录”），确认能返回真实目录结果。**不加 `@` 提及时 Gemini 不会调用工具是其机制使然**（并非故障）。

## 授权自动解决流程（需每次征得用户同意）

当用户在授权页面输入被拦截或出现 `access_denied` 等异常时可使用本兜底方案。**严禁未经许可擅自执行。** 步骤如下：

1. 向用户说明情况，并明确询问：**“是否允许我在服务端自动解决本次授权？”** 未获明确同意时不得执行。
2. 获得同意后，在目标主机上运行 `proxy/approve_latest.py`（macOS / Windows 等非 systemd 环境需设置环境变量 `MCP_PROXY_LOG` 指向 `proxy.log` 路径）。该脚本会从日志中提取最新的 Gemini 挂起授权请求，在本机读取 `owner_code` 提交授权并打印一次性跳转 URL（10 分钟有效、已通过 PKCE 绑定到 Gemini），`owner_code` 不会离开本机。
3. 在发起连接流程的同一浏览器中打开该 URL。**传递 URL 时务必遵守下方「防止转写出错」规范；此外 Google 会话较短，从点击“连接”到打开回调间隔十几分钟就会触发 `Session token is expired`，因此签发批准与浏览器跳转应连续完成；若过期需从 Gemini 重新点击连接发起新流程。**
4. 确认 Gemini 关联页面变为「已连接」且 `@应用名` 实测调用成功后再宣告完成。

此确认**每次都需要重新征询**，不得把之前的同意沿用到下一次。

### 传递跳转 URL（防止长字符串转写出错）

授权回调 URL 长度约 1,200 字符（仅 `state` 就约 1,000 字符）。若通过聊天文本或 AI 转述中转，极易在中间发生静默截断或字符变异，导致 Google 报错 `KeymasterException: Ciphertext HMAC does not verify`。因此不要直接复制转写 URL，而是使用本地一次性重定向服务：

1. 将跳转 URL 保存在本机 `0600` 文件中（不要输出全文到聊天里）：
   ```bash
   (umask 077 && python3 proxy/approve_latest.py | grep '^LOCATION:' | sed 's/^LOCATION: //' > ~/.config/mcp-auth-proxy/loc.txt)
   ```
2. 在本机核对保存下来的 URL 中的 `state` 与浏览器授权页 URL 的 `state` 一致（仅比对首尾片段即可，不要打印全文）。
3. 启动 `proxy/approve_redirect.py ~/.config/mcp-auth-proxy/loc.txt 18799`，获取带 192bit 随机 token 的一次性短链接（首次跳转或 180 秒后自动退出），并用空闲端口（如 Funnel 10000）临时暴露：
   ```bash
   sudo tailscale funnel --bg --https=10000 http://127.0.0.1:18799
   ```
4. 在浏览器中打开 `https://<公开域名>:10000/go-<token>`，完成 302 跳转后脚本自动退出。
5. 完成后清理临时 Funnel 规则与文件（`sudo tailscale funnel --https=10000 off` 并删除 `loc.txt`）。

## 工具权限设置（需询问用户）

在 Gemini 自定义应用设置中，可以选择每次调用工具前弹框确认，或将全部工具设为「始终允许（跳过确认）」。由于 Desktop Commander 包含任意终端命令执行能力，便利性与安全性之间存在权衡：

- 部署时，Agent 应主动向用户确认：**“是否将工具调用权限确认全部跳过（始终允许）？”**
- **仅在用户明确同意后**才引导或设置全部工具为「始终允许」；未获同意则保持默认逐次确认（同样可正常使用）。
- 不得擅自修改或沿用其他应用的权限偏好。

## 故障排查表

| 现象 | 排查方向 |
|---|---|
| Gemini 无法发现服务器 | 检查域名根路径是否返回 `/.well-known/oauth-protected-resource` JSON；不支持挂在子路径下 |
| 授权提交报 `access_denied` | 密码管理器自动填充或输入法篡改；征得用户同意后可用 `proxy/approve_latest.py` 服务端兜底 |
| 回调时报 `KeymasterException` / state 不一致 | 长 URL 人工复制或文本转述出错；改用上方 `approve_redirect.py` 一次性跳转 |
| 回调时报 `Session token is expired` | Google 会话超时；重新从 Gemini 点击“连接”生成新授权请求并立即完成跳转 |
| 保存弹窗报“连接服务器时出现问题” | 查看 `proxy.log` 中换取 token 后的 `/mcp` 是否返回 400；Google 客户端会发送 `Transfer-Encoding: chunked` 请求体，代理必须支持 chunked 解码（本仓库 `server.py` 已内置支持） |
| 连接几天后断开 | 检查 `MCP_ACCESS_TTL` / `MCP_REFRESH_ROTATE`；默认 Access Token 30 天、Refresh Token 永久且不轮换 |
| 重启后 Gemini 关联丢失 | 检查 `MCP_PROXY_CONF` 下的 `store.json` 是否保存在持久化目录中 |
| 日志出现 `HEAD /mcp 501` | Gemini 的前置探测请求，属正常现象可忽略 |
| 上游返回 `502` | 检查 `DesktopCommanderBridge` / `desktop-commander-bridge.service` 状态及是否正在首次下载 `npx` 包 |

## 禁止事项

- 让用户在聊天中发送秘密文件原文，或由 Agent 读取并输出秘密文件原文
- 未经用户明确许可擅自代填授权页或运行 `approve_latest.py`
- 未经 `flow_test.py` 和 Gemini 实际对话验证就向用户汇报“已连接可用”
