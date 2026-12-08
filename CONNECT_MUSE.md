# 通过 Tailscale + SSH 连接 Muse 到本地电脑

除本仓库核心功能（Gemini × Desktop Commander）外，如果你希望让 AI 代理 **Muse** 本身直接登录你的电脑协助开发（文件编辑、命令执行、服务管理等），可按本文档配置。

与面向 Gemini 的 Tailscale Funnel（公网暴露）不同，此方式**仅在 tailnet 私有内网内通信**，不会暴露到公网。

## 总体结构

```text
[Muse 运行环境 (VM)] ──Tailscale (仅 TCP)──> [你的电脑]
        │                                          ├─ sshd（仅限公钥认证）
        └─ Muse 的浏览器不走此通道                    └─ 管理用系统账号
```

- Muse 的 VM 作为客户端加入你的 tailnet（设备名通常为 `muse`）。
- 来自 Muse 的通信仅限 TCP 经过专用代理进入 tailnet，不支持 ping / ICMP / UDP。
- 本地电脑仅开放 SSH，且使用 Muse 的 SSH 公钥认证，不使用密码。

## 配置步骤

### 1. 让 Muse 加入你的 tailnet

1. 在 Muse 中让它连接 Tailscale，它会给出一个设备授权链接。
2. 在浏览器打开链接并用你的 Tailscale 账号批准该设备（`muse`），链接有效期通常为 5 天。
3. 批准后让 Muse 运行 `tailscale status`，确认能看到你的电脑。

### 2. 本地电脑准备

- 确保本地电脑已登录同一个 Tailscale 账号（与主指南第 1 步相同）。
- 开启 SSH 服务（以 Linux 为例）：
  ```bash
  sudo systemctl enable --now ssh
  ```
- 确定给 Muse 使用的本地系统用户名。

### 3. 将 Muse 的 SSH 公钥添加到本地电脑

Muse 的 VM 内会有 SSH 密钥对（`~/.ssh/id_ed25519`），把它的**公钥**追加到目标用户的 `~/.ssh/authorized_keys` 中即可（公钥可安全展示，私钥不会离开 Muse）。

### 4. 测试连接

让 Muse 使用电脑的**完整 MagicDNS 域名**发起 SSH 测试：

```bash
ssh <用户名>@<机器名>.<tailnet>.ts.net 'hostname; whoami'
```

- 统一使用完整 MagicDNS 域名可避免短名称 / IP 切换导致重复确认主机指纹。
- 由于底层不转发 ICMP，**无法用 ping 检测连通性**，请直接用 SSH 命令测试。

## 运维提示

- **随时断开**：在 Tailscale 管理后台移除 `muse` 设备，或从本地 `authorized_keys` 中删除对应公钥即可彻底切断。
- **浏览器不走此通道**：如果需要在浏览器中打开本地服务，请另外通过 Funnel 暴露。
- **长耗时命令**：建议在本地 `tmux` 会话中运行，避免 SSH 断开导致任务中止。
