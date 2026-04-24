# Paseo 部署架构与网络拓扑

> 更新时间：2026-04-24
> 覆盖范围：全部客户端 × 全部部署节点 × 两种 Relay 模式

---

## 网络拓扑图（ASCII）

以**部署节点**为边界，展示各组件运行位置及跨节点网络连接。

```
╔═══════════════════════════════════════════════════════════════════════════════════════════════════════╗
║                                                                                                       ║
║   ┌──────────────────────────────────┐         ┌──────────────────────────────────────────────────┐   ║
║   │  📱 移动设备                      │         │  💻 本地开发机 (Mac / Linux / Windows)            │   ║
║   │  iOS · Android                   │         │                                                      │   ║
║   │                                  │         │  ┌──────────────┐  ┌────────────────────────────┐  │   ║
║   │  ┌────────────────────────────┐  │         │  │  CLI Tool    │  │  Desktop App (Electron)    │  │   ║
║   │  │  Mobile App (Expo/RN)      │  │         │  │  Commander   │  │  加载 Expo Web             │  │   ║
║   │  │                            │  │         │  │              │  │  管理 Daemon 子进程         │  │   ║
║   │  │  DaemonClient              │  │         │  │  DaemonClient│  │  DaemonClient              │  │   ║
║   │  │  ┌────────┐ ┌───────────┐  │  │         │  └──────┬───────┘  └──────────┬───────────────┘  │   ║
║   │  │  │ 直连   │ │  Relay    │  │  │         │         │                     │                    │   ║
║   │  │  │探测优先│ │  降级     │  │  │         │         │ ws://               │ ws+unix://         │   ║
║   │  │  └───┬────┘ └─────┬─────┘  │  │         │         │ localhost:6767      │ (unix socket /     │   ║
║   │  └──────┼─────────────┼───────┘  │         │         │                     │  named pipe)       │   ║
║   │         │             │          │         │         │                     │                    │   ║
║   └─────────┼─────────────┼──────────┘         │         ▼                     ▼                    │   ║
║             │             │                    │  ┌────────────────────────────────────────────────┐  │   ║
║             │ LAN: ws://  │ wss:// + E2EE      │  │              Paseo Daemon (Node.js)            │  │   ║
║             │ :6767       │                    │  │                                                  │  │   ║
║             │             │                    │  │  ┌──────────────────────────────────────────┐   │  │   ║
║             │             │                    │  │  │  HTTP + WebSocket Server                  │   │  │   ║
║             ▼             │                    │  │  │  127.0.0.1:6767 / ws+unix://             │   │  │   ║
║   ┌─────────────────────┐ │                    │  │  │  /api/health · /api/status · /ws          │   │  │   ║
║   │  🌐 浏览器           │ │                    │  │  │  /mcp/agents · /api/files/download       │   │  │   ║
║   │  app.paseo.sh        │ │                    │  │  └──────────────────┬─────────────────────┘   │  │   ║
║   │  Web App             │ │                    │  │                     │                          │  │   ║
║   │  (Cloudflare Pages)  │ │                    │  │  ┌──────────────────┴─────────────────────┐   │  │   ║
║   │                      │ │                    │  │  │  Session Manager                      │   │  │   ║
║   │  DaemonClient        │ │                    │  │  │  clientId 复用 · 90s 断线恢复         │   │  │   ║
║   │  (仅 Relay 模式)     │ │                    │  │  └───┬──────────────────────┬────────────┘   │  │   ║
║   └──────────┬───────────┘ │                    │  │      │                      │                │  │   ║
║              │             │                    │  │      ▼                      ▼                │  │   ║
║              │ wss:// +    │                    │  │  ┌──────────────┐  ┌────────────────────┐    │  │   ║
║              │ E2EE        │                    │  │  │ 直连 Socket  │  │  Relay Transport   │    │  │   ║
║              │             │                    │  │  │ accept       │  │  (出站 ws 客户端)  │    │  │   ║
║              │             │                    │  │  │ ws:// /      │  │  Control + Data    │    │  │   ║
║              │             │                    │  │  │ ws+unix://   │  │  E2EE 加密包装     │    │  │   ║
║              │             │                    │  │  └──────┬───────┘  └─────────┬──────────┘    │  │   ║
║              │             │                    │  │         │ attachExternal    │ wss:// 出站     │  │   ║
║              │             │                    │  │         ▼ Socket()          │                 │  │   ║
║              │             │                    │  │  ┌──────────────────────────┴──────────────┐  │  │   ║
║              │             │                    │  │  │         Agent Manager                   │  │  │   ║
║              │             │                    │  │  │  ┌───────────┐ ┌───────┐ ┌──────────┐  │  │  │   ║
║              │             │                    │  │  │  │Claude Code│ │ Codex │ │ OpenCode │  │  │  │   ║
║              │             │                    │  │  │  └───────────┘ └───────┘ └──────────┘  │  │  │   ║
║              │             │                    │  │  └─────────────────────────────────────────┘  │  │   ║
║              │             │                    │  └────────────────────────────────────────────────┘  │   ║
║              │             │                    │                                                      │   ║
║              │             │                    │  ┌────────────────────────────────────────────────┐  │   ║
║              │             │                    │  │  Daemon 身份                                    │  │   ║
║              │             │                    │  │  server-id: srv_{12 base64url}                  │  │   ║
║              │             │                    │  │  daemon-keypair.json: Curve25519 持久密钥对     │  │   ║
║              │             │                    │  │  $PASEO_HOME/server-id + daemon-keypair.json    │  │   ║
║              │             │                    │  └────────────────────────────────────────────────┘  │   ║
║              │             │                    └──────────────────────────────────────────────────────┘   ║
║              │             │                                          │                                    ║
╚══════════════╪═════════════╪══════════════════════════════════════════╪════════════════════════════════════╝
               │             │                                          │
               │ LAN         │ 公网 (Internet)                          │ 公网 (Internet)
               │ (同局域网)  │ wss:// (TLS 1.2/1.3)                    │ wss:// (TLS 1.2/1.3)
               │             │ + E2EE                                   │
               │             │                                          │
               │             │          ┌──── 连接 A 或 B ────┐         │
               │             │          │  (二选一，由配置决定) │         │
               │             ▼          └──────────┬───────────┘         ▼
╔═══════════════════════════════════════════════════════════════════════════════════════════════════════╗
║                                                                                                       ║
║   ┌─── 连接 A: Cloudflare 托管 ──────────────────────────────────────────────────────────────────┐   ║
║   │                                                                                                │   ║
║   │  ┌──────────────────────────────────────────────────────────────────────────────────────────┐  │   ║
║   │  │  ☁️  Cloudflare 全球边缘网络                                                             │  │   ║
║   │  │                                                                                          │  │   ║
║   │  │  ┌─────────────────────────┐   ┌──────────────────────────────────────────────────────┐  │  │   ║
║   │  │  │  Cloudflare Pages       │   │  Cloudflare Workers + Durable Objects                │  │  │   ║
║   │  │  │  app.paseo.sh           │   │  relay.paseo.sh:443                                  │  │  │   ║
║   │  │  │  (Web App 静态资源)     │   │                                                      │  │  │   ║
║   │  │  │  QR 配对链接宿主        │   │  每 serverId → 一个 Durable Object 实例              │  │  │   ║
║   │  │  └─────────────────────────┘   │  WebSocket Hibernation (空闲休眠节省资源)            │  │  │   ║
║   │  │                                │  全球边缘节点就近接入                                │  │  │   ║
║   │  │                                │                                                      │  │  │   ║
║   │  │                                │  ┌────────────────────────────────────────────────┐  │  │  │   ║
║   │  │                                │  │  Relay Protocol v2                              │  │  │  │   ║
║   │  │                                │  │  Control: sync/connected/disconnected/ping/pong │  │  │  │   ║
║   │  │                                │  │  Data: 每 connectionId 独立 socket, 200帧缓冲   │  │  │  │   ║
║   │  │                                │  │  Nudge: 10s 发sync, 15s 断开control             │  │  │  │   ║
║   │  │                                │  └────────────────────────────────────────────────┘  │  │  │   ║
║   │  │                                │                                                      │  │  │   ║
║   │  │                                │  URL: /ws?serverId=X&role=client|server&v=2          │  │  │   ║
║   │  │                                │       [&connectionId=Y]                              │  │  │   ║
║   │  │                                └──────────────────────────────────────────────────────┘  │  │   ║
║   │  └──────────────────────────────────────────────────────────────────────────────────────────┘  │   ║
║   │                                                                                                │   ║
║   └────────────────────────────────────────────────────────────────────────────────────────────────┘   ║
║                                                                                                       ║
║   ┌─── 连接 B: 自托管 (Self-hosted) ────────────────────────────────────────────────────────────┐   ║
║   │                                                                                                │   ║
║   │  ┌──────────────────────────────────────────────────────────────────────────────────────────┐  │   ║
║   │  │  🖥️  云主机 (如腾讯云 / AWS / 阿里云)                                                    │  │   ║
║   │  │      公网 IP: x.x.x.x                                                                    │  │   ║
║   │  │                                                                                          │  │   ║
║   │  │  ┌───────────────────────────┐    ┌─────────────────────────────────────────────────┐   │  │   ║
║   │  │  │  Nginx (TLS 终止)         │    │  Node.js Relay Server                           │   │  │   ║
║   │  │  │  0.0.0.0:443              │    │  127.0.0.1:8080                                 │   │  │   ║
║   │  │  │                           │    │                                                 │   │  │   ║
║   │  │  │  Let's Encrypt 证书       │───►│  ws:// 明文回环 (同主机内)                       │   │  │   ║
║   │  │  │  server_name: 自定义域名  │    │                                                 │   │  │   ║
║   │  │  │                           │    │  ┌───────────────────────────────────────────┐  │   │  │   ║
║   │  │  │  location / {             │    │  │  Relay Protocol v2 (同 Cloudflare 版本)   │  │   │  │   ║
║   │  │  │    proxy_pass 127.0.0.1   │    │  │  Control + Data channels                  │  │   │  │   ║
║   │  │  │    :8080;                 │    │  │  消息路由 · 缓冲 · Nudge                  │  │   │  │   ║
║   │  │  │    proxy_http_version 1.1;│    │  └───────────────────────────────────────────┘  │   │  │   ║
║   │  │  │    Upgrade + Connection;  │    │                                                 │   │  │   ║
║   │  │  │  }                        │    │  Docker Compose 部署 / 直接 node 运行          │   │  │   ║
║   │  │  └───────────────────────────┘    └─────────────────────────────────────────────────┘   │  │   ║
║   │  │                                                                                          │  │   ║
║   │  │  公网 DNS: relay.example.com → x.x.x.x                                                  │  │   ║
║   │  └──────────────────────────────────────────────────────────────────────────────────────────┘  │   ║
║   │                                                                                                │   ║
║   └────────────────────────────────────────────────────────────────────────────────────────────────┘   ║
║                                                                                                       ║
╚═══════════════════════════════════════════════════════════════════════════════════════════════════════╝
```

---

## 网络拓扑图（SVG）

![部署架构与网络拓扑](paseo-relay-network.svg)

---

## 跨节点链路详解

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│  场景 1: 本地开发 (同机器)                                                                │
│                                                                                           │
│  CLI / Desktop ──── ws:// / ws+unix:// ────► Daemon (localhost:6767)                     │
│  无网络延迟 · 明文传输 · 可信环境                                                         │
│                                                                                           │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│  场景 2: 局域网直连                                                                       │
│                                                                                           │
│  Mobile App ──── ws://192.168.x.x:6767/ws ────► Daemon                                  │
│  同局域网 · 明文传输 · 无需 Relay                                                         │
│                                                                                           │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│  场景 3: 远程访问 (经 Relay)                                                              │
│                                                                                           │
│  Mobile / Web / Desktop                                                                 │
│       │                                                                                   │
│       │ wss:// (TLS 1.2/1.3)                                                             │
│       ▼                                                                                   │
│  Relay (Cloudflare DO 或 自托管 Nginx+Node.js)                                           │
│       │ 路由不透明字节 (零知识)                                                           │
│       │                                                                                   │
│       │ wss:// (TLS 1.2/1.3)                                                             │
│       ▼                                                                                   │
│  Daemon Relay Transport → E2EE 解密 → Session → Agent                                   │
│                                                                                           │
│  加密: TLS (传输) + Curve25519/XSalsa20-Poly1305 (端到端)                                │
│                                                                                           │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│  场景 4: Electron Desktop (本地 + 远程混合)                                               │
│                                                                                           │
│  启动时: spawn Daemon 子进程 → ws+unix:// 本地 IPC 连接                                   │
│  同时:   Daemon 自动建立 wss:// 到 Relay (供手机远程访问)                                 │
│  手机访问: Mobile → Relay → Daemon → Agent                                               │
│           (Desktop 和 Mobile 可同时连接同一个 Daemon)                                     │
│                                                                                           │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 加密层模型

```
┌─────────────────────────────────────────────────────────────────────┐
│  Layer 1: TLS (传输层加密)                                           │
│  ─────────────────────────                                           │
│  wss:// — Cloudflare 边缘 或自托管 Nginx 终止 TLS                   │
│  保护: 防止网络窃听、中间人攻击                                      │
│  范围: 客户端 ↔ Relay 边缘节点                                      │
│  注意: 自托管模式中 Nginx → Relay 为 ws:// 明文回环 (同主机安全)     │
├─────────────────────────────────────────────────────────────────────┤
│  Layer 2: E2EE (端到端加密)                                          │
│  ─────────────────────────                                           │
│  密钥交换: Curve25519 ECDH (QR 码 / 配对链接传递 daemon 公钥)       │
│  对称加密: XSalsa20-Poly1305 (NaCl box)                              │
│  格式: [nonce 24B][ciphertext...] → base64 → WebSocket text          │
│  保护: 即使 Relay 被攻破也无法解密消息内容                           │
│  范围: 客户端 ↔ Daemon (Relay 仅看到不透明字节)                     │
├─────────────────────────────────────────────────────────────────────┤
│  信任锚点: QR 码 / 配对链接                                         │
│  内容: serverId + daemonPublicKeyB64 + relay endpoint                │
│  URL: https://app.paseo.sh/#offer=<base64url>                       │
│  初始配对是一次性操作，后续连接使用持久化的 daemonKeyPair            │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 两种 Relay 部署模式对比

| 维度 | 连接 A: Cloudflare 托管 | 连接 B: 自托管 (Self-hosted) |
|------|------------------------|------------------------------|
| Relay 域名 | `relay.paseo.sh:443` | 自定义 (如 `relay.example.com:443`) |
| Web App | `app.paseo.sh` (Cloudflare Pages) | 需自行托管静态资源 |
| TLS | Cloudflare 边缘自动管理 | Nginx + Let's Encrypt 手动配置 |
| 扩展性 | 自动扩展，DO 实例隔离 | 单机，需手动扩容 |
| 成本 | Workers 计费 (免费 100K req/day) | 云主机固定成本 |
| 部署 | `wrangler deploy` | Docker Compose + Nginx |
| 状态隔离 | 每 serverId 一个 Durable Object | 同一 Node.js 进程内路由 |
| WebSocket 休眠 | ✅ DO 休眠节省资源 | ❌ 常驻进程 |
| 架构 | Cloudflare Pages + Workers + DO | Nginx :443 → Node.js :8080 (ws:// 回环) |

---

## 连接探测与自动降级

```
App / Desktop 启动
       │
       ▼
  ┌─────────────────────────────┐
  │ 1. 直连探测 ws://localhost  │──── 2.5s 超时 ──► 成功 → 使用直连 (最优)
  │    :6767/ws                 │
  └──────────┬──────────────────┘
             │ 超时 / 失败 (远程场景)
             ▼
  ┌─────────────────────────────┐
  │ 2. Relay 连接 wss://        │──── E2EE 握手 ──► 成功 → 使用 Relay
  │    ?serverId=X&role=client  │
  │    &v=2                     │
  └──────────┬──────────────────┘
             │ 失败
             ▼
  ┌─────────────────────────────┐
  │ 3. 周期性探测 (2s → 10s)    │──── RTT 对比 ──── 自适应切换
  │    连续 3 次 ≥40ms 差异     │    直连 vs Relay 中更快者
  │    则自动切换                │
  └─────────────────────────────┘
```

---

## 端口与服务清单

| 部署节点 | 服务 | 默认端口 | 绑定地址 | 协议 |
|---------|------|---------|---------|------|
| 本地开发机 | Daemon (HTTP + WS) | 6767 | 127.0.0.1 | TCP / Unix socket / Named pipe |
| 云主机 (自托管) | Nginx (TLS 终止) | 443 | 0.0.0.0 | wss:// (TLS) |
| 云主机 (自托管) | Node.js Relay | 8080 | 127.0.0.1 | ws:// (Nginx 回环) |
| Cloudflare 边缘 | Relay (DO) | 443 | relay.paseo.sh | wss:// (TLS) |
| Cloudflare 边缘 | Web App | 443 | app.paseo.sh | https:// |

---

## 附录：腾讯云自托管 Relay 部署实战

> 记录时间：2026-04-24
> 部署节点：腾讯云广州 (tencent_gz_6)
> 公网 IP：106.52.40.152

### 部署架构

```
┌─────────────────────────────────────────────────────────────┐
│  腾讯云 CVM (Ubuntu 22.04)                                   │
│                                                              │
│  ┌──────────────────────┐     ┌──────────────────────────┐  │
│  │ Nginx                │     │ Node.js Relay            │  │
│  │ 0.0.0.0:443 (wss://) │────►│ 127.0.0.1:8080 (ws://)   │  │
│  │ 0.0.0.0:80           │     │ /opt/paseo-relay/        │  │
│  └──────────────────────┘     └──────────────────────────┘  │
│         │                                               │    │
│         ▼                                               ▼    │
│  Let's Encrypt (paseo.up2ai.top)              relay session │
│  自签名证书 (IP 直连 fallback)                                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ wss:// / ws://
                    ┌─────────────────────┐
                    │   Mobile / Desktop  │
                    │   Paseo App         │
                    └─────────────────────┘
```

### 1. Relay 服务部署

```bash
# 安装 Node.js 依赖并构建
cd /opt/paseo-relay
npm ci
npm run build

# 直接用 node 运行（比 Docker 更轻量）
nohup node /opt/paseo-relay/dist/nodejs-adapter.js > /var/log/paseo-relay.log 2>&1 &
```

**环境变量**（通过 systemd 服务或 docker-compose 传入）：

```yaml
# docker-compose.yml 参考
services:
  relay:
    build: .
    ports:
      - "127.0.0.1:8080:8080"   # 仅回环，不暴露公网
    environment:
      - PORT=8080
      - HOST=0.0.0.0
      - MAX_BUFFER=200
```

> ⚠️ **关键**：Relay 本身监听 `127.0.0.1:8080`（或 `0.0.0.0:8080` + 安全组限制），**不要直接暴露到公网**。Nginx 负责 TLS 终止和反向代理。

### 2. Nginx 配置

```nginx
# /etc/nginx/sites-enabled/paseo-relay

# 域名访问（正式证书）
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
        proxy_buffering off;
    }
}

# IP 直连 fallback（自签名证书，用于无域名场景）
server {
    listen 443 ssl default_server;
    server_name _;

    ssl_certificate /etc/nginx/certs/ip-cert.pem;
    ssl_certificate_key /etc/nginx/certs/ip-key.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 86400;
        proxy_buffering off;
    }
}

# HTTP 重定向到 HTTPS
server {
    listen 80;
    server_name paseo.up2ai.top;
    return 301 https://$server_name$request_uri;
}
```

### 3. 踩坑记录：域名备案陷阱

#### 现象

- `curl https://paseo.up2ai.top/health` → **连接重置** (`ECONNRESET`)
- `curl -k https://106.52.40.152:443/health`（无 SNI）→ **成功**（返回自签名证书）
- 服务器本地 `curl https://localhost/health` → **成功**

#### 根因

腾讯云对**未备案域名**的 HTTP/HTTPS 流量进行拦截：

```bash
$ curl -I http://paseo.up2ai.top/
HTTP/1.1 302 OK
Location: https://dnspod.qcloud.com/static/webblock.html?d=paseo.up2ai.top
```

当客户端发送 SNI = `paseo.up2ai.top` 时，腾讯云的中间设备在 TLS 握手阶段直接重置连接（无法注入证书展示拦截页，故直接 RST）。

#### 影响

| 场景 | 结果 | 原因 |
|------|------|------|
| Daemon 配 `paseo.up2ai.top:443` | ❌ 无法连接 | SNI 触发拦截 |
| Daemon 配 `106.52.40.152:443` | ❌ 证书被拒 | 返回自签名证书，Node.js 不信任 |
| 手机配 `106.52.40.152:8080` | ✅ 可连接 | 明文 ws://，无 SNI，无证书问题 |

#### 解决

**最终采用 IP + 8080（明文 WebSocket）**：

```json
// ~/.paseo/config.json
{
  "daemon": {
    "relay": {
      "enabled": true,
      "endpoint": "106.52.40.152:8080"
    }
  }
}
```

> 虽然传输层是明文 ws://，但 Paseo 的 **E2EE（端到端加密）** 已保证消息内容安全。Relay 仅看到不透明字节，无法解密。

#### 备用方案（如需域名 + TLS）

1. **完成 ICP 备案**：向腾讯云提交备案申请，解除 DNSPod 拦截
2. **使用已备案域名**：更换为其他已完成备案的域名
3. **IP + 443 + 信任自签名证书**：配置 Node.js 环境变量 `NODE_EXTRA_CA_CERTS=/path/to/ip-cert.pem`

### 4. 证书权限修复

Let's Encrypt 证书默认目录权限为 `700`，nginx worker（`www-data`）无法读取：

```bash
# 修复目录权限
sudo chmod 755 /etc/letsencrypt/archive /etc/letsencrypt/live
sudo chmod 755 /etc/letsencrypt/archive/paseo.up2ai.top
sudo chmod 755 /etc/letsencrypt/live/paseo.up2ai.top
sudo chmod 644 /etc/letsencrypt/archive/paseo.up2ai.top/*

sudo nginx -t
sudo systemctl restart nginx
```

### 5. Daemon 端配置

```bash
# 配置文件路径
~/.paseo/config.json

# 关键字段
{
  "version": 1,
  "daemon": {
    "listen": "127.0.0.1:6767",
    "relay": {
      "enabled": true,
      "endpoint": "106.52.40.152:8080"   // IP:端口，协议自动推断
    }
  }
}
```

**协议推断规则**：
- 端口 `443` → `wss://`（TLS）
- 其他端口（如 `8080`）→ `ws://`（明文）

### 6. 验证 checklist

| 检查项 | 命令 | 期望结果 |
|--------|------|----------|
| Relay 进程运行 | `ss -tlnp \| grep 8080` | `0.0.0.0:8080` 监听 |
| Nginx 运行 | `ss -tlnp \| grep 443` | `0.0.0.0:443` 监听 |
| Relay health | `curl http://106.52.40.152:8080/health` | `{"status":"ok"}` |
| Nginx → Relay | `curl -k https://localhost/health` | `{"status":"ok"}` |
| Daemon 连接 | `tail -f ~/.paseo/daemon.log` | `relay_control_connected` |

### 7. 日志定位问题

```bash
# Daemon 端（MacBook）
tail -f ~/.paseo/daemon.log | grep relay

# Relay 端（云服务器）
sudo journalctl -u paseo-relay -f
# 或直接看 node 输出
tail -f /var/log/paseo-relay.log
```

**常见错误码**：

| 日志 | 含义 | 解决 |
|------|------|------|
| `self-signed certificate` | Node.js 拒绝自签名证书 | 改用 IP:8080 或导入 CA |
| `ECONNRESET` | TLS 握手被中间设备重置 | 检查域名备案状态 |
| `Hello timeout` | 手机端未在 15s 内完成配对握手 | 刷新 App 重连 |
| `bad key share` | nginx + OpenSSL 3.0 TLS 1.3 兼容问题 | 禁用 TLS 1.3: `ssl_protocols TLSv1.2;` |
