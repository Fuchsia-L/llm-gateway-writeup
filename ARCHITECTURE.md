# Architecture

详细架构与配置说明。

## 组件清单

### Cloud VPS

| 组件 | 用途 |
|---|---|
| **nginx** | HTTPS 反向代理 + 限流 + access log |
| **fail2ban** | 监控 access log，按规则封 IP |
| **certbot** | Let's Encrypt 证书签发与续期 |
| **sshd** | 接受本地 PC 的反向隧道连接 |

### Local PC

| 组件 | 用途 |
|---|---|
| **LLM 接入服务** | 各自的 API server，监听 localhost 端口 |
| **SSH 客户端** | 主动建立到 VPS 的反向隧道 |
| **重连守护** | Task Scheduler / systemd 脚本，断线自动重启 SSH |

---

## 数据流

```
1. Client → HTTPS request → service-a.api.example.com
                              │
                              ▼
2. VPS nginx 接收
   ├─ HTTPS 终止
   ├─ rate limit 检查（limit_req_zone）
   ├─ Authorization 头校验
   └─ proxy_pass → 127.0.0.1:9001
                              │
                              ▼
3. VPS 本机 9001 端口 = SSH reverse tunnel 落点
                              │
                              ▼
4. SSH tunnel 把流量转发到 PC 的本地端口
                              │
                              ▼
5. PC 上的 LLM 接入服务处理请求
                              │
                              ▼
6. 响应原路返回
```

---

## nginx 配置片段（参考）

```nginx
limit_req_zone $binary_remote_addr zone=llm_api:10m rate=10r/s;

server {
    listen 443 ssl http2;
    server_name service-a.api.example.com;

    ssl_certificate     /etc/letsencrypt/live/service-a.api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/service-a.api.example.com/privkey.pem;

    # Authorization check (deny unauthorized early)
    if ($http_authorization !~ "^Bearer\s+\w+") {
        return 401;
    }

    location / {
        limit_req zone=llm_api burst=20 nodelay;
        proxy_pass http://127.0.0.1:9001;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_read_timeout 600s;   # LLM 长流式响应
        proxy_buffering off;       # SSE 兼容
    }

    access_log /var/log/nginx/service-a.access.log;
    error_log  /var/log/nginx/service-a.error.log;
}
```

---

## fail2ban 配置片段

`/etc/fail2ban/filter.d/nginx-401.conf`：

```
[Definition]
failregex = ^<HOST>.*"(GET|POST|PUT|DELETE|PATCH).*" 401
ignoreregex =
```

`/etc/fail2ban/jail.local` 加 jail：

```
[nginx-401]
enabled  = true
filter   = nginx-401
logpath  = /var/log/nginx/*.access.log
maxretry = 5
findtime = 600
bantime  = 3600
action   = iptables-multiport[name=nginx-401, port="http,https", protocol=tcp]
```

---

## SSH 反向隧道脚本（Windows Task Scheduler）

PowerShell 守护脚本核心逻辑：

```powershell
# tunnel.ps1
$VPS_HOST = "vps-user@your-vps.example.com"
$VPS_PORT = "22"
$LOCAL_PORT = "8765"
$REMOTE_PORT = "9001"

while ($true) {
    Write-Host "$(Get-Date) - starting SSH tunnel..."
    ssh -N `
        -o ServerAliveInterval=30 `
        -o ServerAliveCountMax=3 `
        -o ExitOnForwardFailure=yes `
        -p $VPS_PORT `
        -R "${REMOTE_PORT}:127.0.0.1:${LOCAL_PORT}" `
        $VPS_HOST
    Write-Host "$(Get-Date) - tunnel exited, retrying in 10s..."
    Start-Sleep -Seconds 10
}
```

注册为 Task Scheduler 任务，开机启动 + 失败重试。

---

## Linux systemd 版本

`/etc/systemd/system/llm-tunnel.service`：

```ini
[Unit]
Description=Reverse SSH tunnel to VPS for LLM service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=youruser
ExecStart=/usr/bin/ssh -N \
  -o ServerAliveInterval=30 \
  -o ServerAliveCountMax=3 \
  -o ExitOnForwardFailure=yes \
  -p 22 \
  -R 9001:127.0.0.1:8765 \
  vps-user@your-vps.example.com
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

---

## 关键约束

- **本地服务监听 127.0.0.1**（不要 0.0.0.0）—— 公网入口只能走 VPS nginx，PC 端口不直接暴露
- **VPS 上 9001 等内部端口监听 127.0.0.1**（同理）
- **SSH key 而非密码**登录 VPS
- **rate limit 不要太严**导致正常使用被拒，但要严到挡住 abuse
- **fail2ban bantime 不要太长**防误封自己

---

## 不在本仓库讨论的事

- 各 LLM 接入服务本身的实现（属于各自的私人项目）
- 具体 secrets（token / API key）—— 全部走 .env，不入 git
- VPS 选型 / 域名注册流程
