# SSH Reverse Tunnel

通过 SSH 反向隧道，将内网服务器绑定到有公网 IP 的跳板机端口，实现无需 VPN 的远程访问。

## 原理

```
外部电脑 → SSH → 跳板机:<PORT> → 隧道 → 内网服务器:22
```

内网服务器主动向外建立隧道（出站流量，不受内网防火墙限制），跳板机开放一个端口作为入口。

---

## 前置条件

- 内网服务器可以通过 SSH 免密登录跳板机（已配置公钥认证）
- 跳板机有公网 IP，且安全组/防火墙允许所选端口的入站 TCP 流量

---

## 配置步骤

### Step 1：跳板机 sshd 开启 GatewayPorts

SSH 登录跳板机，编辑 `/etc/ssh/sshd_config`：

```
GatewayPorts yes
TCPKeepAlive yes
ClientAliveInterval 60
ClientAliveCountMax 3
```

重启 sshd：

```bash
sudo systemctl restart sshd
```

> `GatewayPorts yes` 允许隧道端口监听在 `0.0.0.0`（而非仅 `127.0.0.1`），外部才能访问。

### Step 2：开放跳板机安全组端口

在云控制台的**安全组**中，添加入方向规则：

| 协议 | 端口 | 来源 |
|------|------|------|
| TCP  | `<PORT>` | `0.0.0.0/0` |

### Step 3：测试隧道（手动验证）

在内网服务器执行：

```bash
ssh \
    -o StrictHostKeyChecking=no \
    -o ServerAliveInterval=60 \
    -N -R <PORT>:localhost:22 \
    <USER>@<JUMP_HOST_IP>
```

从外部验证：

```bash
ssh -p <PORT> <INNER_USER>@<JUMP_HOST_IP>
```

### Step 4：systemd 服务持久化

在内网服务器创建 `/etc/systemd/system/ssh-tunnel.service`：

```ini
[Unit]
Description=SSH Reverse Tunnel
After=network.target
Wants=network-online.target

[Service]
User=<YOUR_USER>
ExecStart=/usr/bin/ssh \
    -o StrictHostKeyChecking=no \
    -o ServerAliveInterval=60 \
    -o ServerAliveCountMax=3 \
    -o ExitOnForwardFailure=yes \
    -N -R <PORT>:localhost:22 \
    <USER>@<JUMP_HOST_IP>
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

启用并启动：

```bash
sudo systemctl daemon-reload
sudo systemctl enable ssh-tunnel
sudo systemctl start ssh-tunnel
sudo systemctl status ssh-tunnel
```

---

## 验证

```bash
# 在跳板机上确认端口监听
ss -tlnp | grep <PORT>

# 从外部连接
ssh -p <PORT> <INNER_USER>@<JUMP_HOST_IP>
```

---

## 关键参数说明

| 参数 | 作用 |
|------|------|
| `-N -R <PORT>:localhost:22` | 反向转发：跳板机 `<PORT>` → 内网机 `22` |
| `ServerAliveInterval=60` | 每 60s 发心跳，防止空闲连接被防火墙掐断 |
| `ExitOnForwardFailure=yes` | 端口绑定失败时退出（配合 `Restart=always` 自动重试） |
| `GatewayPorts yes` | 允许远程转发端口对外监听，而不仅限 `127.0.0.1` |
| `Restart=always` + `RestartSec=10` | 断线后 10s 自动重连 |
