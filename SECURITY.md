# SECURITY.md — 安全设计与保护范围

本仓库通过将 `supergateway`（`127.0.0.1:8010`）与 Desktop Commander（stdio）隔离在仅通过 HTTPS 暴露的认证代理（`proxy/server.py`）之后，来保护个人电脑的 MCP 远程接入安全。

## 已实现的安全防护

### 1. 网络隔离与 OAuth 2.0 认证

| 威胁 / 目标 | 已实现的防御措施 |
| :--- | :--- |
| **MCP 本体直接暴露** | `supergateway` 固定 `--host 127.0.0.1`，公网仅通过认证代理（`127.0.0.1:8020`）访问 |
| **秘密值时序攻击** | `owner_code` / `master_bearer` / `client_secret` / HMAC 签名全部通过 `hmac.compare_digest` 恒定时间比对 |
| **绕过审批 / 非法客户端** | 废除 `client_credentials` 模式；拒绝未注册 `client_id` 直接请求 `GET /oauth/authorize` |
| **授权码劫持与重放** | 授权码为 24 字节随机值、10 分钟过期、单次使用（换取 Token 时立即删除）；PKCE **仅允许 `S256`**（拒绝 `plain`，public 客户端强制要求 PKCE） |
| **开放重定向（Open Redirect）** | `redirect_uri` 必须与注册记录精确匹配，拒绝非 `https`（loopback 除外）、fragment（`#`）、userinfo 及控制字符 |

### 2. 浏览器授权页与会话保护

| 威胁 / 目标 | 已实现的防御措施 |
| :--- | :--- |
| **Cookie 窃取与篡改** | `mcp_owner` Cookie 带 HMAC-SHA256 签名，属性为 `HttpOnly; Secure; SameSite=Lax; Path=/oauth`（Cookie 中不包含 `owner_code` 本身） |
| **一键批准的 CSRF 攻击** | 仅靠 Cookie 提交 `POST /oauth/authorize` 时，必须提供与 `mcp_owner` Cookie SHA-256、`client_id`、`redirect_uri` 绑定的短时签名 CSRF Token（15 分钟有效） |
| **点击劫持与 XSS** | 设置 `Content-Security-Policy`（`default-src 'none'; style-src 'unsafe-inline'; base-uri 'none'; frame-ancestors 'none'`；注：为避免 Chromium 对 OAuth 多跳 `302` 重定向链触发 `form-action` 静默拦截而省略 `form-action`，由无脚本策略保障表单提交安全）、`X-Frame-Options: DENY`、`X-Content-Type-Options: nosniff`、`Referrer-Policy: no-referrer`，所有动态内容 HTML 转义 |
| **授权页钓鱼欺诈** | 授权页明确标注客户端名称未校验，并突出显示完整 `redirect_uri` 与目标主机；`/oauth/authorize` 不返回 CORS 放行头 |
| **恶意注册客户端诱导一键批准** | 仅当 `redirect_uri` 主机名精确命中 `MCP_TRUSTED_REDIRECT_HOSTS`（默认 `oauth-redirect.googleusercontent.com,gemini.google.com`）时才允许 Cookie 一键批准；其余域名即使已登录也强制要求输入 `owner_code` 并展示警告 |
| **非 ASCII 字符导致比对崩溃** | 所有秘密比对统一转为 UTF-8 bytes 后做 `hmac.compare_digest`（`_ct_eq`），非 ASCII 字符也能安全返回 401/403 而不异常崩溃 |

### 3. 暴力破解、DoS 与 HTTP 代理层防护

| 威胁 / 目标 | 已实现的防御措施 |
| :--- | :--- |
| **`owner_code` 暴力破解** | 失败限流（默认 5 分钟内失败 5 次返回 `429` + `Retry-After`，基于 `time.monotonic()` 单调时钟）；对受信任域名的已登录 Cookie 一键批准优先校验，防止外部刷错锁死本人 |
| **DCR 注册滥用与存储膨胀** | `POST /oauth/register` 限制每小时最多 30 次、总保存客户端上限 200 个（超限时自动清理最久未持有效 Token 的旧客户端） |
| **未认证 `/mcp` 触发磁盘 I/O DoS** | `_check_mcp_auth` 仅在确实清理了过期记录时才回写 `store.json`，普通或失败请求不写盘 |
| **HTTP 请求走私 / OOM / 信息泄露** | 拒绝同时包含 `Transfer-Encoding` 与 `Content-Length` 或多个 `CL` 的请求；严格十六进制校验 chunk 大小（防止负数 OOM）；限制请求体上限 4MB、分块与 trailer 数量及 socket 超时（默认 30 秒）；不向上游透传 `Cookie`；`502` 不泄露内部异常细节；日志对 `bearer` / `code=` / `secret` 自动掩码 |

### 4. 秘密文件与服务端兜底脚本

- **秘密文件权限**：配置目录 `0700`，`owner_code` / `master_bearer` / `cookie_secret` / `store.json` 通过 `os.open(..., 0o600)` + `fsync` 创建，更新时原子替换（Windows 下依赖用户目录默认 NTFS ACL 权限隔离）。
- **一次性跳转服务（`proxy/approve_redirect.py`）**：使用 192bit 随机路径 token，首次返回 302 后或 180 秒到期即自动退出，并附带 `Cache-Control: no-store` 与 `Referrer-Policy: no-referrer`。

## 设计权衡与保护范围外

以下事项属于便利性权衡或超出认证代理自身职责边界，使用前请充分知悉：

- **默认长效 Token**：为防止频繁掉线，Access Token 默认 30 天、Refresh Token 默认永久且不轮换。如需收紧，请配置 `MCP_ACCESS_TTL`、`MCP_REFRESH_TTL` 与 `MCP_REFRESH_ROTATE=1`。
- **认证通过后的命令执行权限**：Desktop Commander 本身拥有本机文件读写与终端执行权限；一旦请求持有合法 Token，代理层不会对具体工具调用内容或提示词注入做语义拦截。
- **同源 Nginx 共用**：若与现有 Web 应用共用同一个域名，一旦原应用存在 XSS，同源下可能影响 `mcp_owner` Cookie 安全性；对安全性要求高时建议独立域名部署。
- **手动输入 `owner_code` 批准陌生客户端**：即使是受信任列表以外的客户端，只要输入正确 `owner_code` 也会批准，务必核对授权页显示的重定向域名。
- **全局共享限流配额**：因经过 Tailscale Funnel 无法区分公网客户端真实 IP，DCR 与失败次数限流为全局共享，若被外部扫描打满配额可能会暂时影响新注册或密码授权。
- **`owner_code` 强度**：强烈建议保留自动生成的 32 字节随机值，不要改为简单弱密码。

## 令牌或 Cookie 疑似泄露时的紧急吊销

仅修改 `owner_code` **不会**使已经签发的 Access Token、Refresh Token、`mcp_owner` Cookie 或 `master_bearer` 失效。怀疑泄露时请按以下顺序操作：

1. 停止认证代理（Windows：`Stop-ScheduledTask -TaskName McpAuthProxy`；Linux：`systemctl --user stop mcp-auth-proxy.service`）
2. 删除配置目录（Windows 默认为 `runtime\conf\`，Linux/macOS 为 `~/.config/mcp-auth-proxy/`）下的 `store.json`、`owner_code`、`master_bearer`、`cookie_secret`
3. 重启认证代理（会自动重新生成全新的随机密钥）
4. 在 Gemini「应用关联」中删除旧应用并重新添加绑定
