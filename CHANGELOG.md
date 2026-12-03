# Nexora 更新日志（Changelog）

本文件记录 [Nexora](https://github.com/MokitaStark/nexora-releases) 各公开版本的重点功能与修复改进。

---

## [v0.2.0] - 2026-12-03

### ✨ 核心协议、传输插件与自动多跳
- 新增 **XHTTP（SplitHTTP）**、**SSH 代理**（支持连接池复用与空闲/关闭清理）、**Shadowsocks `simple-obfs`（HTTP/TLS）与 `v2ray-plugin`** 传输插件及 **TLS ClientHello Fragment 分片**，全面对齐 12 大原生协议与传输栈。
- 新增节点级 **`underlying-proxy` / `dialer-proxy` 自动多跳链路**（兼容链式节点 Fragment 与 `skip-cert-verify`）、`udp-relay=false` 策略控制与 Clash YAML 传输字段兼容。

### 🎯 复合规则引擎与纯 Go MMDB 离线识别
- 对齐 Shadowrocket **`AND` / `OR` / `NOT` 复合逻辑规则**，以及 `url-test` / `fallback` / `load-balance` / 正则过滤策略组扩展。
- 内置纯 Go MaxMind DB 解析器，原生支持 **`GEOIP` 国家代码**与 **`IP-ASN` ASN 号识别**（含节点指针边界与溢出防护），并完善规则层 **`REJECT-TINYGIF` / `REJECT-NO-DROP` / `REJECT-DROP`** 响应策略。

### 🧩 高级 DNS、MITM CA 与脚本运行时
- 新增 DNS **`always-real-ip`** 选项与 MITM **`hostname-disabled`** 排除列表；支持 **RSA / ECDSA MITM CA `.p12` 导入导出**，配置热重载时自动清理 `leafCache`。
- `[Script]` JS 引擎新增 **二进制请求/响应体（`$request.bodyBytes` / `$response.bodyBytes`）**、脚本事件类型分派与 **原生系统通知**。

### 📊 可观测性与界面体验
- 新增 **持久化流量统计、连接方案快照与节点流量排行**，优化模块参数内联编辑、高级节点参数面板及多配置方案切换体验。

---

## [v0.1.0] - 2026-12-02

### ✨ 核心协议与传输层（11 大原生协议）
- 新增 **TUIC v5** 完整支持：QUIC + TLS + ALPN `h3`、ExportKeyingMaterial 认证、流式 Connect、Native Datagram / QUIC Stream 分片重组 UDP 中继与连接复用。
- 新增 **WireGuard（含 Cloudflare WARP 兼容）**：内置用户态 wireguard-go + gVisor 协议栈隧道，无需系统特权即可作为出站代理转发 TCP/UDP，并支持 3 字节 `reserved` 字段改写。
- 新增 **Shadowsocks 2022（SIP022 / SIP023）**：支持 `2022-blake3-aes-128-gcm`、`2022-blake3-aes-256-gcm`、`2022-blake3-chacha20-poly1305`，含请求盐防重放、UDP 独立头加密与多用户 EIH。
- 新增 **AnyTLS** 完整客户端：连接池复用、uTLS 指纹伪装、SHA-256 证书指纹固定与 SagerNet UoT v2 隧道。
- 完善 **VLESS REALITY / XTLS Vision**、**Hysteria2（QUIC + mport + Salamander）**、**VMess（补齐 UDP CMD=0x02）**、**Trojan**、**gRPC / HTTPUpgrade** 传输层以及原生多跳代理链（串联 / 故障转移 / 均衡）。

### 🧩 Shadowrocket 插件生态与抓包调试
- 新增 **`[Script]` JS 脚本运行时**（基于 goja）：支持 `http-request`、`http-response` 与 `cron` 定时任务，完整注入 `$request`、`$response`、`$done`、`$persistentStore`、`$httpClient`、`$notification`、`setTimeout` 与 `$argument`。
- 新增 **`[Map Local]` 本地文件与内联响应映射**，支持状态码、响应头、Content-Type 与 Base64 / Data URL 负载。
- 升级 **双向重写矩阵**：支持 Shadowrocket `[Header Rewrite]`（含 `header-replace-regex`）、`[Body Rewrite]`（透明解压 gzip/deflate/br 并重写请求/响应体）与 `[URL Rewrite] ... header` 透明改写。
- 新增 **抓包 HAR 1.2 导出**：支持一键导出标准 `.har` 归档至下载目录，配合 cURL 复制与本地重放完成全链路调试。

### 🌐 高级 DNS、规则集与节点体验
- 新增 **DoQ（DNS over QUIC, `quic://`, RFC 9250）** 支持，补齐 DoH / DoT / DoQ / UDP 四协议竞速与逐域名策略分流（兼容 Shadowrocket `[Host] *.domain = server:...` 与 Clash `dns.nameserver-policy`）。
- 升级 **本地 Hosts**：支持 `*.dev.local` 通配符、CNAME 递归解析（含防环保护）与一键清空 DNS 缓存。
- 新增 **Mihomo `.mrs` 原生二进制规则集解码引擎**、`Clash type: inline` 规则展开、Shadowrocket `RULE-SET` / `DOMAIN-SET` / `bypass-tun` / `policy-regex-filter` / `include-other-group` 与 `REJECT-*` 动作规范化。
- 新增 **节点二维码图片识别导入**（PNG / JPG / GIF 扫码导入）与 **自定义节点参数内联编辑**；优化仪表盘一屏紧凑布局（连通性并排显示、策略组卡内独立滚动）。
