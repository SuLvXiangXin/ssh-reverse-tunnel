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

### Step 1：配置跳板机 sshd

从内网服务器把仓库提供的 drop-in 上传到跳板机并安装：

```bash
scp jump-host-sshd.conf <USER>@<JUMP_HOST_IP>:/tmp/
ssh <USER>@<JUMP_HOST_IP> '
    sudo install -m 0644 /tmp/jump-host-sshd.conf \
        /etc/ssh/sshd_config.d/90-ssh-reverse-tunnel.conf &&
    sudo sshd -t &&
    (sudo systemctl reload ssh || sudo systemctl reload sshd)
'
```

确认配置确实生效：

```bash
ssh <USER>@<JUMP_HOST_IP> "sudo sshd -T | grep -E \
    '^(gatewayports|tcpkeepalive|clientaliveinterval|clientalivecountmax) '"
```

预期关键值：

```text
gatewayports yes
tcpkeepalive yes
clientaliveinterval 30
clientalivecountmax 3
```

`GatewayPorts yes` 允许隧道端口监听在 `0.0.0.0`。服务端保活会在客户端失联约 90 秒后释放旧监听，既能容忍短暂丢包，也能避免新隧道因旧端口长期未释放而持续报 `remote port forwarding failed`。

### Step 2：开放跳板机安全组端口

在云控制台的**安全组**中，添加入方向规则：

| 协议 | 端口 | 来源 |
|------|------|------|
| TCP  | `<PORT>` | `0.0.0.0/0` |

### Step 3：测试隧道（手动验证）

在内网服务器执行：

```bash
ssh \
    -o BatchMode=yes \
    -o StrictHostKeyChecking=accept-new \
    -o ServerAliveInterval=30 \
    -o ServerAliveCountMax=3 \
    -o ExitOnForwardFailure=yes \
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
After=network-online.target
Wants=network-online.target

[Service]
User=<YOUR_USER>
ExecStart=/usr/bin/ssh \
    -o BatchMode=yes \
    -o StrictHostKeyChecking=accept-new \
    -o ServerAliveInterval=30 \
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

`StrictHostKeyChecking=accept-new` 只会自动接受首次连接的主机密钥，不会静默接受已经变更的密钥。如果跳板机重装或轮换 host key，应先通过可信渠道核对新指纹，再更新内网服务器的 `known_hosts`。

### Step 5：可选的端到端健康检查

`systemd` 只能知道 SSH 进程是否退出，无法发现“进程仍在、端口也在监听，但新连接卡住”的假活状态。健康检查会从内网服务器访问公网 `<JUMP_HOST_IP>:<PORT>`，读取隧道终点的 SSH host key，并与内网服务器自身的 host key 比较。检查每 30 秒运行一次，连续三轮失败才重启隧道；任意一轮成功都会立即清零失败计数，因此短暂丢包不会反复重启所有现有会话。此检查不需要额外的登录私钥。

先取得内网服务器的 ED25519 host key：

```bash
sudo awk '{print $1 " " $2}' /etc/ssh/ssh_host_ed25519_key.pub
```

安装并填写配置：

```bash
sudo install -m 0755 ssh-tunnel-healthcheck /usr/local/sbin/
sudo install -m 0644 ssh-tunnel-healthcheck.service \
    ssh-tunnel-healthcheck.timer /etc/systemd/system/
sudo install -m 0600 ssh-tunnel-healthcheck.conf.example \
    /etc/default/ssh-tunnel-healthcheck
sudoedit /etc/default/ssh-tunnel-healthcheck
```

先手动确认检查成功，再启用 timer：

```bash
sudo systemctl daemon-reload
sudo systemctl start ssh-tunnel-healthcheck.service
sudo systemctl enable --now ssh-tunnel-healthcheck.timer
systemctl list-timers ssh-tunnel-healthcheck.timer
```

如果内网服务器无法访问跳板机的公网隧道端口，请不要启用此 timer，应从另一台能访问该端口的机器执行健康检查。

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
| `ServerAliveInterval=30` + `ServerAliveCountMax=3` | 客户端连续约 90s 收不到跳板机响应时退出 |
| `ClientAliveInterval=30` + `ClientAliveCountMax=3` | 跳板机连续约 90s 收不到客户端响应时释放旧监听 |
| `ExitOnForwardFailure=yes` | 端口绑定失败时退出（配合 `Restart=always` 自动重试） |
| `GatewayPorts yes` | 允许远程转发端口对外监听，而不仅限 `127.0.0.1` |
| `Restart=always` + `RestartSec=10` | 断线后 10s 自动重连 |
