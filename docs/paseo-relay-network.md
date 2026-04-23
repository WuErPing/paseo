# Paseo Relay 网络链路拓扑

> 生成时间：2026-04-23
> 环境：本地 Mac → 腾讯云主机 (tencent_gz_6)

---

## 网络拓扑图（ASCII）

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         远程设备（用户手机）                                  │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        Paseo Mobile App                              │   │
│  │                     (iOS / Android / Expo)                           │   │
│  │                                                                      │   │
│  │   1. 通过 relay 发现 daemon (serverId)                               │   │
│  │   2. 建立 wss:// 连接到 paseo.up2ai.top                               │   │
│  │   3. Nginx 转发到 relay                                              │   │
│  │   4. relay 根据 serverId 将数据路由到本地 daemon                       │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                              │
│                              │ 移动网络 / Wi-Fi                             │
│                              │ wss:// paseo.up2ai.top:443                   │
└──────────────────────────────┼──────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              公网 / 互联网                                    │
│                                                                             │
│   DNS: paseo.up2ai.top → 106.52.40.152                                      │
│   TLS: Let's Encrypt 证书 (paseo.up2ai.top)                                 │
└─────────────────────────────────────────────────────────────────────────────┘
                               │
                               │ wss:// (WebSocket Secure)
                               │ 端口 443
                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         腾讯云主机 (tencent_gz_6)                             │
│                            106.52.40.152                                     │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                           Nginx (v1.18)                              │   │
│  │                        监听 0.0.0.0:443                               │   │
│  │                                                                      │   │
│  │  ┌────────────────────────────────────────────────────────────────┐  │   │
│  │  │  server_name paseo.up2ai.top;                                  │  │   │
│  │  │  ssl_certificate /etc/letsencrypt/.../fullchain.pem;          │  │   │
│  │  │  ssl_certificate_key /etc/letsencrypt/.../privkey.pem;        │  │   │
│  │  │                                                                  │  │   │
│  │  │  location / {                                                    │  │   │
│  │  │    proxy_pass http://127.0.0.1:8080;  ◄── ws:// (明文)         │  │   │
│  │  │    proxy_set_header Upgrade $http_upgrade;                      │  │   │
│  │  │    proxy_set_header Connection "upgrade";                       │  │   │
│  │  │    proxy_read_timeout 86400;                                    │  │   │
│  │  │  }                                                             │  │   │
│  │  └────────────────────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                        │
│                                    │ ws:// (本地回环)                        │
│                                    ▼                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Paseo Relay Server (Node.js)                      │   │
│  │                        监听 127.0.0.1:8080                            │   │
│  │                                                                      │   │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────────┐  │   │
│  │  │  Control    │◄──►│   Session   │◄──►│      Data Sockets       │  │   │
│  │  │  Channel    │    │   Manager   │    │  (per-connectionId)     │  │   │
│  │  └─────────────┘    └─────────────┘    └─────────────────────────┘  │   │
│  │                                                                      │   │
│  │  协议: v2 (serverId + connectionId 路由)                              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
                               │
                               │ wss:// (WebSocket Secure)
                               │ 端口 443
                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              公网 / 互联网                                    │
└─────────────────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              本地 Mac (用户电脑)                              │
│                                                                             │
│  ┌─────────────┐     ┌─────────────────────────────────────────────────────┐ │
│  │  Paseo CLI  │     │         Paseo Daemon (PID 89754)                    │ │
│  │  (命令行)   │◄────┤              Node.js 进程                            │ │
│  └─────────────┘     │                                                     │ │
│         ▲            │  ┌─────────────────────────────────────────────┐    │ │
│         │            │  │         WebSocket Server                      │    │ │
│         │            │  │         localhost:6767                        │    │ │
│         │            │  └─────────────────────────────────────────────┘    │ │
│         │            │                          │                            │ │
│         │            │  ┌─────────────────────────────────────────────┐    │ │
│         │            │  │         Relay Transport                       │    │ │
│         │            │  │         wss://paseo.up2ai.top:443             │    │ │
│         │            │  │         custom DNS resolve4                   │    │ │
│         │            │  └─────────────────────────────────────────────┘    │ │
│         │            └─────────────────────────────────────────────────────┘ │
│         │                                                    │               │
│         │                                                    │               │
│         │                                          ┌─────────────────┐       │
│         │                                          │   /etc/hosts    │       │
│         └──────────────────────────────────────────│ 106.52.40.152   │       │
│                                                    └─────────────────┘       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 网络拓扑图（SVG）


![网络拓扑图](paseo-relay-network.svg)


---

## 链路说明

| 链路 | 协议 | 加密 | 说明 |
|------|------|------|------|
| CLI ↔ Daemon | `ws://` | ❌ 本地明文 | localhost:6767，同一台 Mac |
| Mobile App → Relay | `wss://` | ✅ TLS 1.2/1.3 | 经公网到云主机 Nginx |
| Daemon → Relay | `wss://` | ✅ TLS 1.2/1.3 | 经公网到云主机 Nginx |
| Nginx → Relay | `ws://` | ❌ 本地明文 | 127.0.0.1 回环，同一主机内 |

---

## 组件状态

```
本地 Daemon    🟢 运行中 (PID 89754)
本地 CLI       🟢 可用 (localhost:6767)
本地 DNS 解析   🟡 待修复 (/etc/hosts 未添加)
云主机 Nginx    🟢 运行中 (443 端口)
云主机 Relay    🟢 运行中 (8080 端口)
TLS 证书       🟢 Let's Encrypt 有效
端到端连接      🔴 阻塞 (DNS 解析失败)
```

---

## 配置信息

### 本地 Paseo 配置 (`~/.paseo/config.json`)

```json
{
  "daemon": {
    "relay": {
      "enabled": true,
      "endpoint": "paseo.up2ai.top:443"
    }
  }
}
```

### 云主机 Nginx 配置 (`/etc/nginx/sites-available/paseo-relay`)

```nginx
server {
    listen 443 ssl;
    server_name paseo.up2ai.top;

    ssl_certificate /etc/letsencrypt/live/paseo.up2ai.top/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/paseo.up2ai.top/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 86400;
    }
}

server {
    listen 80;
    server_name paseo.up2ai.top;
    return 301 https://$server_name$request_uri;
}
```

### 云主机 Relay 服务

- **路径**: `/opt/paseo-relay/dist/nodejs-adapter.js`
- **监听**: `127.0.0.1:8080`
- **进程**: Node.js (PID 3651951)

---

## 修复步骤（待执行）

在本地 Mac 终端执行以下命令恢复连接：

```bash
# 1. 添加 hosts 记录
sudo sh -c 'echo "106.52.40.152 paseo.up2ai.top" >> /etc/hosts'

# 2. 验证解析
ping -c 1 paseo.up2ai.top

# 3. 重启 daemon
kill 89754
sleep 2
cd ~/code/wuerping/paseo
nohup node packages/server/dist/scripts/supervisor-entrypoint.js > /dev/null 2>&1 &

# 4. 验证连接
sleep 3
tail -20 ~/.paseo/daemon.log | grep -E "relay_control_connected|relay_data_connected"
```

执行完成后，端到端连接状态应从 🔴 变为 🟢。
