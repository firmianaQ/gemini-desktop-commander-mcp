# 人工部署手册 — 从零到一手动配置完整流程

本文档面向不借助 AI Agent、希望亲自完成全部安装与配置步骤的用户。若交给 AI Agent 自动部署，请让其阅读 [FOR_AI.md](FOR_AI.md)。

预计耗时 30–45 分钟；遇到问题可同时参考 [FOR_AI.md](FOR_AI.md) 中的「故障排查表」。

## 总体流程

部署主要分为以下 5 个阶段（对应本文第 1–5 节，第 6–10 节为 Gemini 注册、权限、验证、维护与卸载）：

1. 安装 Tailscale 并获取电脑的公网域名
2. 在本地启动 Desktop Commander 与认证代理
3. 通过 Tailscale Funnel 仅对外暴露认证代理
4. 运行全流程测试确认本地与公网均正常
5. 在 Google Gemini 中添加自定义应用并完成授权

前置要求：Windows / macOS / Linux，Node.js **22.12+**（`npx`），Python **3.9+**，Google 账号（Gemini），Tailscale 账号。

## 1. 安装并登录 Tailscale

- **Linux**：
  ```bash
  curl -fsSL https://tailscale.com/install.sh | sh
  sudo tailscale up   # 在浏览器打开提示的链接完成登录
  ```
- **macOS / Windows**：前往 [Tailscale 官网](https://tailscale.com/download) 下载客户端安装并登录（Windows 也可执行 `winget install Tailscale.Tailscale`；macOS App Store 版 CLI 位于 `/Applications/Tailscale.app/Contents/MacOS/Tailscale`）。

登录成功后确认完整域名（普通的 `tailscale status` 只显示短名称）：

```bash
# Linux / macOS
tailscale status --self --json | grep DNSName

# Windows (PowerShell)
tailscale status --self --json | Select-String DNSName
```

记下形如 `<机器名>.<tailnet>.ts.net` 的完整域名，后续步骤会多次用到。

## 2. 启动 Desktop Commander（桥接层）与认证代理

先获取代码仓库：

```bash
git clone https://github.com/firmianaQ/gemini-desktop-commander-mcp.git
cd gemini-desktop-commander-mcp
```

### Windows（PowerShell / 任务计划程序）

在 PowerShell 中运行仓库自带脚本（需要 `-ExecutionPolicy Bypass`），会自动预热 `npx` 缓存、将服务脚本与配置部署到同级 `runtime\` 目录（可通过 `-RuntimeDir` 自定义），并注册登录自启任务 `DesktopCommanderBridge` 与 `McpAuthProxy`：

```powershell
# 如希望把代码放在 repo\、运行文件放在同级 runtime\：
mkdir gemini-desktop-commander-mcp; cd gemini-desktop-commander-mcp
git clone https://github.com/firmianaQ/gemini-desktop-commander-mcp.git repo
powershell -ExecutionPolicy Bypass -File .\repo\windows\install-tasks.ps1 -PublicHost <机器名>.<tailnet>.ts.net
Invoke-RestMethod http://127.0.0.1:8020/healthz   # 返回 "ok" 即表示启动成功
```

### macOS（launchd）

执行内置脚本即可完成部署、`MCP_PUBLIC_HOST` 写入与 LaunchAgent 启动：

```bash
./launchd/install.sh <机器名>.<tailnet>.ts.net
curl -s http://127.0.0.1:8020/healthz   # 返回 "ok" 即表示启动成功
```

### Linux（systemd）

复制服务文件并启动桥接层：

```bash
mkdir -p ~/services/mcp-auth-proxy ~/.config/systemd/user
cp proxy/server.py ~/services/mcp-auth-proxy/
cp systemd/*.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now desktop-commander-bridge.service
```

桥接 unit 中包含 `--host 127.0.0.1`，**切勿删掉该参数**，否则 Desktop Commander 会绕过 OAuth 代理直接暴露。

补充：如果 Node.js 是通过 nvm / fnm / volta 安装的，除了修改 `ExecStart` 为 `which npx` 的路径外，还需在 unit 中添加 `Environment=PATH=<node 的 bin 目录>:/usr/local/bin:/usr/bin:/bin`；若希望 SSH 断开后保持运行，执行一次 `loginctl enable-linger $USER`。

## 3. 配置与启动认证代理（Linux 需手动修改；Windows/macOS 已自动完成）

修改 `~/.config/systemd/user/mcp-auth-proxy.service` 中的 `MCP_PUBLIC_HOST` 为第 1 步获取的公开域名（不含 `https://`）：

```ini
Environment=MCP_PUBLIC_HOST=<机器名>.<tailnet>.ts.net
```

重载并启动：

```bash
systemctl --user daemon-reload
systemctl --user enable --now mcp-auth-proxy.service
curl -s http://127.0.0.1:8020/healthz   # 返回 "ok" 即表示启动成功
```

首次启动时会在配置目录（Windows 为 `runtime\conf\`，Linux/macOS 为 `~/.config/mcp-auth-proxy/`）自动生成 4 个秘密文件：

| 文件名 | 用途 |
|---|---|
| `owner_code` | 授权页面上输入的密码。**建议保持自动生成的随机字符串**；若需修改，直接覆盖写入即可（无需重启，即时生效） |
| `master_bearer` | 脚本或 `curl` 直接访问 `/mcp` 时使用的长期 Bearer Token |
| `cookie_secret` | 浏览器登录 Cookie 的 HMAC 签名密钥（勿手动修改） |
| `store.json` | 已注册客户端与授权令牌的持久化存储（勿手动修改） |

查看 / 修改 `owner_code` 示例：

```bash
cat ~/.config/mcp-auth-proxy/owner_code                    # Windows: Get-Content .\runtime\conf\owner_code
printf 'my-password' > ~/.config/mcp-auth-proxy/owner_code  # 自定义密码（请使用足够复杂的长密码）
```

## 4. 使用 Tailscale Funnel 对外暴露

Gemini 需要由 Google 服务器主动回调本地 MCP 服务，因此必须通过公网 HTTPS 地址访问：

```bash
sudo tailscale funnel --bg 8020   # Windows / macOS 无需 sudo
```

- 首次启用若提示未在 tailnet 开启 Funnel，请打开命令行给出的管理链接启用 Funnel（并在 DNS 设置中开启 HTTPS Certificates），然后再重新执行上面命令。
- 完成后，`https://<机器名>.<tailnet>.ts.net/`（443 端口）会被转发到本机 `127.0.0.1:8020`。Funnel 仅支持 443 / 8443 / 10000 端口，建议默认使用 443。
- 原则上该域名应专用于本 MCP 代理；查看状态用 `tailscale funnel status`，关闭暴露用 `tailscale funnel reset`。

### 与现有公网服务共用域名

如果该公开域名（443 端口）上已经跑了其他 Web 服务，可在前置 Nginx 仅将 `/.well-known/`、`/oauth/`、`/mcp` 三条路径转给认证代理：

```nginx
location /.well-known/ { proxy_pass http://127.0.0.1:8020; proxy_set_header Host $host; }
location /oauth/       { proxy_pass http://127.0.0.1:8020; proxy_set_header Host $host; }
location /mcp          { proxy_pass http://127.0.0.1:8020; proxy_set_header Host $host; proxy_http_version 1.1; proxy_buffering off; }
```

使用条件：
- 现有服务不能占用上述三条路径，且不能对它们做重定向或路径重写。
- Tailscale Funnel 需指向前置 Nginx（而不是直接指向 8020），且 `MCP_PUBLIC_HOST` 保持不变。

## 5. 连通性与全流程测试

先验证公网地址是否可达：

```bash
curl https://<机器名>.<tailnet>.ts.net/.well-known/oauth-protected-resource
curl https://<机器名>.<tailnet>.ts.net/healthz
```

随后在本机运行端到端流程测试（涵盖 DCR 注册 → 授权页与表单提交 → Token 签发 → MCP 初始化/工具列表/工具调用 → 令牌重复刷新 → Cookie 一键批准及安全边界校验）：

```bash
python3 proxy/flow_test.py http://127.0.0.1:8020   # Windows: python .\repo\proxy\flow_test.py http://127.0.0.1:8020
```

看到 `ALL PASS` 即表示服务端完全就绪。

> 首次启动时 `npx` 下载 `supergateway` 与 `@wonderwhy-er/desktop-commander` 可能会耗时较久，若出现短暂 `502` 或超时，稍等片刻待依赖缓存完成再试即可（Windows 版 `install-tasks.ps1` 已自动预热缓存）。

## 6. 在 Gemini 中注册

1. 打开 Gemini（https://gemini.google.com），进入 **设置 → Personal Intelligence（个性化智能）→ 应用关联**。
2. 点击 **创建自定义应用**，MCP 服务器 URL 填入 `https://<机器名>.<tailnet>.ts.net/mcp`，点击下一步。
3. 勾选风险提示并点击 **连接**，在 Google 授权确认页点击 **同意并继续**。
4. 跳转到本机代理的 **「MCP 连接授权」** 页面后，输入 `owner_code` 并点击 **批准连接**。
5. 弹出保存对话框后填写应用名称（如 `我的电脑`）并保存。

保存后在应用列表可以看到「已连接」状态以及约 25 个可用工具。

### 授权若遇异常

- **每次都需要输入 `owner_code`，无法一键批准**：一键批准仅对 `MCP_TRUSTED_REDIRECT_HOSTS`（默认 `oauth-redirect.googleusercontent.com,gemini.google.com`，精确匹配）中的回调域名生效。如 Gemini 使用了其他回调域名，可在 `proxy.log` 的 `approved ... redirect_host=` 中查看并追加到环境变量后重启代理。
- **输入正确密码仍报 `access_denied`**：可能是浏览器密码自动填充或输入法干预，清空后手动输入再试；或参考 [FOR_AI.md](FOR_AI.md) 使用 `proxy/approve_latest.py`。
- **保存时提示连接服务器出错**：在 Gemini 中删除半成品应用后从第 6 节第 1 步重试一次。

## 7. 工具权限设置

在 Gemini 自定义应用详情页中，可逐个或全部设置工具权限：
- **默认（每次询问）**：安全性更高，每次操作需在对话中点击确认。
- **全部设为「始终允许」**：体验最流畅，但意味着 Gemini 对话可在当前系统用户权限下直接读写文件和执行命令，请务必理解风险后再开启。

## 8. 实机对话测试

新建 Gemini 对话，在输入框中**先输入 `@` 选中你保存的应用名称**，再发送指令：

```text
@我的电脑 列出我的用户主目录下有哪些文件夹
```

**注意：不带 `@` 提及时 Gemini 不会触发 MCP 工具**。返回真实本地目录内容即大功告成。

## 9. 日常维护

- **令牌有效期**：Access Token 默认 30 天，Refresh Token 默认永久且不轮换，客户端会自动续期；`store.json` 持久化保存，电脑或服务重启后无需在 Gemini 重新绑定。
- **修改 `owner_code`**：直接替换配置目录中的 `owner_code` 文件内容即可即时生效。
- **查看日志**：
  - Windows：`Get-Content .\runtime\conf\proxy.log -Wait`
  - macOS：`tail -f ~/Library/Logs/mcp-auth-proxy.log`
  - Linux：`journalctl --user -u mcp-auth-proxy.service -f`
- **令牌或 Cookie 疑似泄露时的紧急吊销**（仅修改 `owner_code` 不会使已签发 Token 失效）：
  1. 停止认证代理（Windows：`Stop-ScheduledTask -TaskName McpAuthProxy`；Linux：`systemctl --user stop mcp-auth-proxy.service`）
  2. 删除配置目录下的 `store.json`、`owner_code`、`master_bearer`、`cookie_secret`
  3. 重启认证代理（会自动重新生成全新随机密钥）
  4. 在 Gemini 中删除旧应用并重新添加

## 10. 停用与卸载

1. 在 Gemini「应用关联」中删除该自定义应用。
2. 执行 `tailscale funnel reset`（Linux 需加 `sudo`）关闭公网转发。
3. 停止并移除常驻服务：
   - Windows：`powershell -ExecutionPolicy Bypass -File .\repo\windows\uninstall-tasks.ps1`
   - macOS：`./launchd/uninstall.sh`
   - Linux：`systemctl --user disable --now mcp-auth-proxy.service desktop-commander-bridge.service`
