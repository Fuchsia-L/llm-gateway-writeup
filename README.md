# llm-gateway-writeup

> 自建多模型 LLM 服务反向代理网关 · 系统设计文档

记录将多个本地运行的 LLM API 接入服务通过 VPS 上的统一反向代理 + 鉴权 + 限流层暴露到公网的设计与实践。

> ⚠️ 本仓库**只包含系统设计文档与配置片段**，不包含完整可执行代码。

---

## 背景

希望从公网安全访问本地运行的 LLM API 服务，需要解决：

1. **单一可信入口**：HTTPS + 域名分配
2. **鉴权机制**：防止公网未授权访问
3. **限流**：防 abuse / accidental loop / 单 IP 滥用
4. **反向连接通道**：本地 PC 通常无公网 IP，需要从 PC 主动连出到 VPS 建立 tunnel

---

## 架构

```
[ Client ]
    │ HTTPS
    ▼
[ Cloud VPS ]
  ├─ nginx (per-domain HTTPS via Let's Encrypt)
  │    ├─ reverse proxy
  │    ├─ rate limit (limit_req_zone)
  │    └─ access log → fail2ban filter
  │
  ├─ fail2ban (banned IP cache, custom jail per 401/403 spike)
  │
  └─ SSH server (port 22 / 2222)
       │
       │ port forward (ssh -R reverse tunnel)
       ▼
[ Local PC / private network ]
  └─ LLM API services (各自跑在不同本地端口)
```

---

## 关键设计

### 1. 子域分离每个 endpoint

每个 LLM 服务对应一个子域（例如 `service-a.api.example.com` / `service-b.api.example.com`），便于：
- 独立 Let's Encrypt 证书
- 独立 rate limit 配置
- 独立 access log
- 后期单独迁移 / 下线某个服务不影响其他

### 2. SSH 反向隧道连接本地

本地 PC 通过 `ssh -R` 把本地端口反向暴露到 VPS：

```bash
ssh -R 9000:127.0.0.1:8765 vps-user@your-vps.example.com -p 22
```

VPS nginx 反代到 `127.0.0.1:9000` → 流量经 SSH tunnel → 落到 PC 的 `127.0.0.1:8765`。

配合 Windows Task Scheduler / Linux systemd 自动重连脚本，实现长稳隧道。

### 3. fail2ban + rate limit 双层防护

- nginx `limit_req_zone` 应用层限流（防短时间高频请求）
- fail2ban 监控 access log，封禁触发 401 / 403 的恶意 IP
- 自定义 jail 规则匹配 nginx error 日志

### 4. 鉴权

- 通过 `Authorization: Bearer <key>` 头
- nginx 配置层校验，错误返回 401
- key 通过 `.env` 管理，**不入代码 / 不入 nginx 配置文件 hardcode**

---

## 部署清单

详见 [ARCHITECTURE.md](./ARCHITECTURE.md) 与 [`configs/`](./configs/) 目录的具体配置片段。

- nginx site config（reverse proxy + HTTPS + rate limit）
- fail2ban filter + jail
- SSH reverse tunnel 守护脚本（PowerShell + systemd 双版本）
- Let's Encrypt certbot 自动续期

---

## 运维要点

| 关注点 | 实现 |
|---|---|
| **隧道断开自动重连** | Windows Task Scheduler + retry script (back-off) |
| **证书续期** | `certbot --nginx` 自动 |
| **Log 轮转** | logrotate 默认 |
| **健康监控** | 定期 health check + 失败告警（chat bot） |
| **滥用响应** | nginx 401/403 → fail2ban 封 IP |

---

## 状态

长期稳定运行 · 系统服务自动重连 · 恶意请求自动封禁

---

## License

Architecture description for personal reference, no code license attached.
