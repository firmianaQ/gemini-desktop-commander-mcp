# FOR_AI.md — AI Agent 部署指南（傻瓜式完整流程）

本文档用于指导 AI Agent 在用户电脑上从零部署本仓库（将本机 Desktop Commander 通过 OAuth 代理接入 **Google Gemini 网页端/App 的自定义应用**）。仅在用户明确要求部署时执行。

## 第一步先确认用户意图（防装错）

- 本工具的用途是：**让远端 Google Gemini 网页端/App 通过公网 HTTPS + OAuth 2.0 远程控制这台电脑**（需要 Tailscale Funnel 或自有公网域名）。
- 如果用户其实是想把 Desktop Commander 接入本地 IDE / 客户端（如 Antigravity、Cursor、Claude Code），只需在本地 MCP 配置里直接跑 `npx -y @wonderwhy-er/desktop-commander` 即可，**不需要**本仓库的 OAuth 代理和 Tailscale。遇到模糊指令（例如“帮我装一下”）且本机尚未配置公网域名时，先向用户确认。

## 硬性规则

1. **严禁输出或记录任何密钥信息。** 不得将 `owner_code`、`master_bearer`、`cookie_secret`、`store.json` 的内容写入聊天、日志、Git 提交或记忆中。检查只看文件名、文件长度/权限，绝不读取原文。给用户提供 `owner_code` 时，只告诉路径或给一条本地复制到剪贴板的命令（如 `Get-Content .\runtime\conf\owner_code | Set-Clipboard`）。
2. **`owner_code` 必须由用户本人输入。** 到达授权页面时暂停并交由用户操作。服务端兜底脚本 `proxy/approve_latest.py` **每次使用前必须向用户明确询问“是否允许我在服务端自动解决本次授权？”并获得明确同意后才能运行**。
3. **禁止将 Desktop Commander / supergateway 绑定到 `127.0.0.1` 以外的地址。** `supergateway` 必须保留 `--host 127.0.0.1`，公网仅暴露认证代理（默认 `8020`）。
4. **不得擅自停止机器上的现有服务。** 若 `8010` 或 `8020` 端口已被占用，应改端口或先询问用户。
5. **不得将本机公开域名、用户名等环境信息写回 Git 跟踪文件。**

---

## 环境预检（在动手前先跑一次）

确认以下条件：
- **Node.js 22.12+**（`node -v`）及 `npx`（`npx -v`）
- **Python 3.9+**（`python --version`）
- **端口空闲**：`8010`（上游 bridge）与 `8020`（OAuth 代理）未被占用
- **Tailscale 状态**：检查是否已安装及是否已登录

---

## 部署步骤（Windows 实操标准流程）

> **目录约定（极其重要）**：`windows\install-tasks.ps1` 默认将运行时目录放在**仓库父目录下的 `runtime\`**。因此**必须先建一个父目录，再把仓库克隆到 `<父目录>\repo`**，这样代码和运行时会自动整洁地拆成 `repo\` 与 `runtime\` 两个平级目录。

### 1. 准备目录与克隆代码

```powershell
mkdir gemini-desktop-commander-mcp; cd gemini-desktop-commander-mcp
git clone https://github.com/firmianaQ/gemini-desktop-commander-mcp.git repo
```

### 2. 安装、登录 Tailscale 并获取公开域名

1. **检查安装**（Windows 下安装完 Tailscale 后当前终端的 `PATH` 通常尚未刷新，**务必同时检查绝对路径 `C:\Program Files\Tailscale\tailscale.exe`**，不要误判为未安装）：
   ```powershell
   $ts = "C:\Program Files\Tailscale\tailscale.exe"
   if (-not (Test-Path $ts)) {
       winget install --id Tailscale.Tailscale -e --accept-source-agreements --accept-package-agreements
   }
   ```
2. **检查登录状态与获取登录链接**：
   - 运行 `& $ts status --self --json`：
     - 若 `BackendState` 为 `"NeedsLogin"`，**不要**直接执行无超时的 `tailscale up`（会一直挂起阻塞终端）。应执行：
       ```powershell
       & $ts up --timeout 5s
       ```
       提取输出中的 `https://login.tailscale.com/a/...` 链接发给用户点击登录，并暂停等待用户回复“已登录”。
     - 用户登录后，重新执行 `& $ts status --self --json`，读取 `Self.DNSName` 并**去掉末尾的点 `.`**（例如 `"desktop-xxx.tailxxxx.ts.net."` → `desktop-xxx.tailxxxx.ts.net`），这就是后续所需的 `<公开域名>`。

### 3. 安装并启动 Windows 计划任务

```powershell
powershell -ExecutionPolicy Bypass -File .\repo\windows\install-tasks.ps1 -PublicHost <公开域名>
```

该脚本会自动完成：
1. 预热 `supergateway` 与 `@wonderwhy-er/desktop-commander` 的 `npx` 缓存（防止首次 MCP `initialize` 因下载几百个 npm 依赖超过 120s 超时）。
2. 将运行脚本部署到 `.\runtime\service\`，将配置/密钥/日志部署到 `.\runtime\conf\`（如需改路径，可额外传 `-RuntimeDir <路径>`）。
3. 注册并启动两个登录自动运行计划任务：`DesktopCommanderBridge`（`127.0.0.1:8010`）和 `McpAuthProxy`（`127.0.0.1:8020`）。

**等待就绪（防 502 必检）**：`McpAuthProxy`（8020）通常 1–2 秒就绪，但 `DesktopCommanderBridge`（8010）需要 5–10 秒才能开始监听。**务必确认 `8010` 和 `8020` 都在 `LISTENING` 且 `/healthz` 返回 `ok` 后再进入下一步**：

```powershell
netstat -ano | Select-String ":8010 |:8020 "
Invoke-RestMethod http://127.0.0.1:8020/healthz   # 应返回 ok
```

> **Windows 运维提示**：如果后续手动修改了 `runtime\service\server.py`，仅执行 `Stop-ScheduledTask` 可能残留子进程 `python.exe`。应先按 `CommandLine` 精准停掉对应的 `python.exe`/`py.exe`（注意过滤掉当前终端自身进程 `$PID` 与 `pwsh.exe`），再 `Start-ScheduledTask -TaskName McpAuthProxy`。

### 4. 开启 Tailscale Funnel 并验证公网可达性

执行：

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" funnel --bg 8020
```

- **首次启用卡点处理**：如果该 Tailnet 尚未启用 Funnel，命令会输出类似 `https://login.tailscale.com/f/funnel?node=...` 的链接并挂起等待。**不要将其视为失败或强行 kill**，把该链接发给用户，提醒其在网页中启用 Funnel（若提示需要启用 HTTPS Certificates 也一并点启用），完成后命令会自动退出并生效。
- **公网端点验证**：首次通过 HTTPS 访问会触发 Tailscale Funnel 现签 Let's Encrypt 证书，耗时约 5–15 秒，请务必设置足够超时（`--max-time 30`）：

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" funnel status
curl.exe -sS --max-time 30 https://<公开域名>/healthz                                  # 应返回 ok
curl.exe -sS --max-time 30 https://<公开域名>/.well-known/oauth-protected-resource     # 应返回 JSON
curl.exe -sS -o NUL -w "DCR_STATUS:%{http_code}`n" --max-time 30 -X POST https://<公开域名>/oauth/register -H "Content-Type: application/json" -d '{"redirect_uris":["https://example.com/cb"],"client_name":"probe"}'  # 应输出 DCR_STATUS:201
```

> 若 443 端口已被现有公网服务占用，不要强制抢占，可参考 [FOR_HUMANS.md](FOR_HUMANS.md) 第 4 节的 Nginx 分流方案。

### 5. 全流程端到端验证

```powershell
python .\repo\proxy\flow_test.py http://127.0.0.1:8020
```

`flow_test.py` 会自动查找同级 `.\runtime\conf\owner_code`（或 `MCP_PROXY_CONF` / `~/.config/mcp-auth-proxy`），本地验证 DCR → 授权页 → PKCE Token → MCP `initialize` / `tools/list`（约 25 个工具）/ `tools/call` → 非轮换 Refresh → Cookie 一键批准与越权防护，确认最后输出 **`ALL PASS`**。

---

## macOS / Linux 部署步骤（第 1–5 步对应做法）

- **macOS**：克隆仓库后执行 `./launchd/install.sh <公开域名>`，确认 `curl -s http://127.0.0.1:8020/healthz` 返回 `ok`（日志：`~/Library/Logs/mcp-auth-proxy.log`），然后执行 `tailscale funnel --bg 8020` 与 `python3 proxy/flow_test.py http://127.0.0.1:8020`。
- **Linux（systemd）**：
  1. 部署文件：
     ```bash
     mkdir -p ~/services/mcp-auth-proxy ~/.config/systemd/user
     cp proxy/server.py ~/services/mcp-auth-proxy/
     cp systemd/*.service ~/.config/systemd/user/
     ```
  2. 修改 `~/.config/systemd/user/mcp-auth-proxy.service` 的 `MCP_PUBLIC_HOST` 为 `<公开域名>`（无 `https://`）。
  3. 启动服务：
     ```bash
     systemctl --user daemon-reload
     systemctl --user enable --now desktop-commander-bridge.service mcp-auth-proxy.service
     curl -s http://127.0.0.1:8020/healthz
     ```
     若通过 nvm / fnm / volta 安装 Node.js，仅改 `ExecStart` 不够，需在 bridge 的 unit 中补充 `Environment=PATH=<node bin 目录>:/usr/local/bin:/usr/bin:/bin`；需在退出 SSH 后保活则执行 `loginctl enable-linger $USER`。
  4. 开启 Funnel（`sudo tailscale funnel --bg 8020`）并运行 `python3 proxy/flow_test.py http://127.0.0.1:8020` 验证 `ALL PASS`。

---

## 第 6 步：引导用户在 Gemini 注册并完成实测

1. 指导用户在 Gemini 网页端进入：**设置 → Personal Intelligence（个性化智能）→ 应用关联 → 自定义应用 → 创建**，URL 填写：
   `https://<公开域名>/mcp`
2. 告知用户如何安全复制 `owner_code`（不要让用户贴回聊天框）：
   - Windows：`Get-Content .\runtime\conf\owner_code | Set-Clipboard`
   - Linux/macOS：在终端查看 `~/.config/mcp-auth-proxy/owner_code`
3. 用户点击“批准连接”并保存应用后，引导用户在应用关联页确认显示「已连接」及约 25 个工具。
4. **询问工具权限偏好（必问）**：主动向用户确认“是否要将 Desktop Commander 的工具调用确认设为全部跳过（始终允许），还是保留每次调用确认？”（Desktop Commander 可执行任意本机命令与文件修改，务必说明风险）。提醒用户：首次在对话中调用工具时，Gemini 网页会弹出「允许一次 / 始终允许」确认卡片，按自己意愿点选，也可在应用设置中统一调整。
5. **实机对话验证**：提供几条可直接复制测试的提示词，并明确提醒**必须先输入 `@应用名` 再写指令**（不带 `@` 提及时 Gemini 不会触发工具）：
   - `@应用名 列出 D:\ai 目录下有哪些文件夹`（Windows） / `@应用名 列出我的用户主目录`
   - `@应用名 在本机执行 python --version`

完成后，可通过查看 `proxy.log` 最后几行是否出现 `POST /oauth/token 200` 与 `POST /mcp 200` 辅助确认 Gemini 服务端已真实打通。

---

## 授权自动解决流程（需每次征得用户同意）

当用户在授权页面输入被浏览器/密码管理器干扰或出现 `access_denied` 时可用此兜底方案，**严禁未经许可擅自执行**：

1. 向用户说明原因并明确询问：**“是否允许我在服务端使用 `proxy/approve_latest.py` 自动解决本次授权？”**
2. 获得明确同意后，在目标主机运行 `proxy/approve_latest.py`（Windows / macOS 需设置 `MCP_PROXY_LOG` 指向 `proxy.log` 路径）。脚本会提取最新一条 Gemini 挂起请求，在本地读取 `owner_code` 提交批准并输出一次性跳转 URL（10 分钟有效，PKCE 绑定）。
3. **防止长 URL 转写出错**：回调 URL 约 1,200 字符（`state` 约 1,000 字符），严禁通过聊天文本复制转写，否则会触发 Google 报错 `KeymasterException: Ciphertext HMAC does not verify`。应将输出保存到本地 `0600` 文件 `loc.txt`，核对 `state` 首尾片段无误后用 `proxy/approve_redirect.py loc.txt 18799` 配合临时 Funnel 端口（`tailscale funnel --bg --https=10000 http://127.0.0.1:18799`）生成一次性短链在浏览器打开。
4. 注意 Google 会话时效较短（十来分钟即报 `Session token is expired`），签发与打开跳转应连续完成；结束后立即关闭临时 Funnel 端口并删除 `loc.txt`。

## 故障排查表

| 现象 | 排查方向 |
|---|---|
| Gemini 无法发现服务器 | 确认根路径返回 `/.well-known/oauth-protected-resource` JSON；不能挂在子路径下 |
| 授权页点一次没反应、点两次报 `invalid_csrf` | Chromium 的 CSP `form-action` 会拦截 OAuth `302` 多跳重定向链（本 Fork 已在 `proxy/server.py` 移除 `form-action` 修复）；若仍发生，先刷新授权页仅单击一次并等待 3–5 秒 |
| 授权提交报 `access_denied` | 密码管理器自动填充或输入法干扰；清掉重输，或征得同意后走 `proxy/approve_latest.py` |
| 回调报 `KeymasterException` | 长 URL 转写截断；改用 `approve_redirect.py` 一次性 302 跳转 |
| 回调报 `Session token is expired` | 从点“连接”到跳转间隔过久；回 Gemini 重新点连接发起新授权 |
| 日志中大量 404（`/info.php`、`/.vite/env` 等） | 暴露在公网后常见的互联网扫描探测，代理已正常返回 404 拦截，无需处理 |
| 日志出现 `HEAD /mcp 501` | Gemini 的前置探测请求，属正常现象 |
| 上游返回 `502` | 检查 `8010` 端口是否已起、`DesktopCommanderBridge` 状态及 `bridge.log` 是否正在下载 `npx` 依赖 |

## 禁止事项

- 让用户在聊天中粘贴秘密文件，或由 Agent 读取输出 `owner_code`、`master_bearer`、`cookie_secret`、`store.json` 的内容
- 未经用户同意擅自运行 `approve_latest.py` 或修改工具权限
- 未同时完成 `flow_test.py` 与端口/公网验证就宣告“已配置完成”
