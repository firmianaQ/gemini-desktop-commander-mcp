# ARCHITECTURE.md — 架构设计详情

## 组件分层

| 层级 | 组件 | 监听地址 | 职责 |
|---|---|---|---|
| MCP 服务器 | Desktop Commander（`npx -y @wonderwhy-er/desktop-commander`，stdio） | — | 提供文件读写、搜索、终端执行等 25 个工具 |
| 协议桥接 | supergateway（转为 Streamable HTTP） | 仅 `127.0.0.1:8010` | stdio ⇄ HTTP 转换 |
| 认证代理 | `proxy/server.py`（仅用 Python 标准库，零第三方依赖） | `127.0.0.1:8020` | OAuth 2.0 授权服务器 + Bearer 校验 + `/mcp` 反向代理 |
| 公网入口 | Tailscale Funnel / Cloudflare Tunnel 等 | 公开域名端口根路径 | HTTPS 终结，仅向外暴露认证代理 |

## 为什么必须挂载在端口根路径

包括 Gemini 在内的所有 RFC 9728 客户端，都会根据 MCP 服务器 URL 去请求**同源根路径的 `/.well-known/oauth-protected-resource`** 来发现授权服务器。如果挂载在 `https://host/some/path/mcp` 这类子路径且根路径未响应发现端点，客户端会直接发现失败。因此原则上公开域名应专用于本代理并部署在根路径。

## OAuth 流程

实现的端点：

- `GET /.well-known/oauth-protected-resource`（RFC 9728）
- `GET /.well-known/oauth-authorization-server`（RFC 8414）
- `POST /oauth/register` — 动态客户端注册（DCR，RFC 7591）。要求 `redirect_uri` 必须为 `https`（仅 loopback 允许 `http`），拒绝跳转到未注册 URI。
- `GET /oauth/authorize` — 授权表单页。拒绝未注册的 `client_id`（不会在 GET 时自动注册）。
- `POST /oauth/authorize` — 校验 `owner_code`（或有效登录 Cookie + CSRF Token）后签发授权码（10 分钟有效、单次使用）。
- `POST /oauth/token` — 仅支持 `authorization_code`（校验 PKCE S256，public 客户端强制要求 S256）和 `refresh_token` 两种授权模式；已废除会绕过 `owner_code` 审批的 `client_credentials` 模式。

## Token 生命周期设计（本仓库核心取舍）

| 对象 | 默认值 | 环境变量 | 设计目的 |
|---|---|---|---|
| Access Token | 30 天 | `MCP_ACCESS_TTL`（秒） | 避免客户端刷新实现不完善时频繁掉线 |
| Refresh Token | 永久有效・**不轮换** | `MCP_REFRESH_TTL`（秒，0=永久）/ `MCP_REFRESH_ROTATE=1` | 防止客户端刷新轮换失败导致连接彻底失效；同一 Refresh Token 可反复刷新 |
| 授权码（Code） | 10 分钟・单次使用 | — | 按标准保持短时效 |
| 登录 Cookie | 30 天 | `MCP_OWNER_COOKIE_TTL`（秒） | 使已登录浏览器的后续重新授权变为一键批准 |

不轮换 Refresh Token 在严格教科书标准下偏宽松，但在「个人机器 + 本人客户端」的场景下，连接断开需要重新绑定的代价远高于此风险。如需严格模式，可设置 `MCP_REFRESH_ROTATE=1`。

## 登录 Cookie 机制

- 批准成功后下发 `mcp_owner=<exp>.<HMAC-SHA256(exp)>`（`HttpOnly; Secure; SameSite=Lax; Path=/oauth`）。
- 签名密钥为配置目录中的 `cookie_secret`（`0600`），Cookie 本身不包含 `owner_code`。
- 展示表单和提交表单时均会校验 Cookie：仅当 Cookie 有效 **且 `redirect_uri` 主机名精确命中受信任列表（`MCP_TRUSTED_REDIRECT_HOSTS`，默认 `oauth-redirect.googleusercontent.com,gemini.google.com`）时**，才允许免输密码一键批准。列表外的任何域名即使有 Cookie 也必须输入 `owner_code` 并显示红色安全警告（防止恶意客户端通过开放的 DCR 接口诱导一键批准）。

## 持久化存储

- 配置目录（默认 `~/.config/mcp-auth-proxy`，Windows 安装脚本默认置于同级 `runtime\conf\`）保存 `store.json`（`0600`），记录客户端注册、授权码、Access Token 与 Refresh Token，服务或机器重启后 Gemini 关联依然保留。
- 写入采用「临时文件 + `os.replace`」原子替换，读取时清理过期条目。
- `owner_code` 与 `master_bearer` 每次请求时实时读取文件，修改后无需重启代理即可生效。

## `/mcp` 代理行为

- Bearer 校验：接受已签发的 Access Token 或长期 `master_bearer`（供本地脚本调用）。
- 未认证返回 `401` 并附带 `WWW-Authenticate: Bearer resource_metadata="..."` 引导客户端走 OAuth 发现流程。
- 请求与响应按流式透传（兼容 SSE），上游固定指向 `supergateway` 的 `/mcp`。
- 日志脱敏：不在日志中记录授权码、Token 或密钥（相关行对敏感字段做掩码处理）。

## 安全模型

- 信任边界止于认证代理之前。由于 Desktop Commander 具备任意命令执行能力，上游两层绝不能离开 `127.0.0.1`。
- 核心门禁为 `owner_code`：即使第三方知道公开域名并完成了 DCR 注册，没有 `owner_code` 也无法通过授权页。针对暴力破解设置了失败限流（默认 5 分钟失败 5 次返回 `429`，基于 `time.monotonic()` 单调时钟，可通过 `MCP_AUTH_FAIL_WINDOW` / `MCP_AUTH_FAIL_MAX` 调整）；且已持有效 Cookie 面向受信任域名的一键批准优先判定，不会被外部恶意刷错锁定。
- `POST /oauth/register`（DCR）设有时间窗限流（默认每小时 30 次，`MCP_DCR_WINDOW` / `MCP_DCR_MAX_PER_WINDOW`）与客户端数量上限（默认 200 个，`MCP_DCR_MAX_CLIENTS`，超限自动淘汰最久未持有效 Token 的客户端），防止 `store.json` 膨胀。
- 一键批准强制校验与当前 `mcp_owner` Cookie SHA-256、`client_id`、`redirect_uri` 绑定的签名短时 CSRF Token（15 分钟有效），并配合 `frame-ancestors 'none'`、`X-Frame-Options: DENY` 与显式展示完整 `redirect_uri`。
- 秘密文件（`owner_code` / `master_bearer` / `cookie_secret` / `store.json`）通过 `os.open(..., 0o600)` + `fsync` 写入，且未认证 `/mcp` 请求不会触发磁盘写入。
- 完整具备 `redirect_uri` 精确匹配、拒绝 fragment/userinfo、仅允许 PKCE S256、授权码单次失效、拒绝同时出现 `Content-Length` 与 `Transfer-Encoding`、拒绝负分块长度及不向上游透传 `Cookie` 等标准防护。
