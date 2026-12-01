<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/app-icon.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/app-icon-light.png" />
    <img src="assets/app-icon.png" alt="Nexora" width="128" />
  </picture>
</p>

<h1 align="center">Nexora · 跨平台原生网络代理、智能分流与抓包调试桌面端</h1>

<p align="center">
  基于 Go 与跨平台原生 GUI 构建，集全协议自研内核、Shadowrocket / Clash 生态兼容、原生 <code>.mrs</code> 规则集、多跳代理链、HTTPS MITM 抓包与 Wi-Fi 场景路由于一体。
</p>

> **仓库说明**：本仓库（[`MokitaStark/nexora-releases`](https://github.com/MokitaStark/nexora-releases)）为 **Nexora** 的官方公开发布仓库，专门用于发布 macOS / Windows 桌面客户端安装包、版本变更日志与使用指南。

- **Releases 下载页**：[前往 GitHub Releases](https://github.com/MokitaStark/nexora-releases/releases/latest)
- **更新日志**：[查看 CHANGELOG.md](CHANGELOG.md)
- **问题反馈与建议**：[提交 Issue](https://github.com/MokitaStark/nexora-releases/issues)

---

## 目录

- [核心能力全景](#核心能力全景)
- [支持平台与下载安装](#支持平台与下载安装)
- [订阅、规则与协议支持清单](#订阅规则与协议支持清单)
- [常见问题与反馈](#常见问题与反馈)

---

## 核心能力全景

### 1. 全协议内置自研代理内核（TCP + UDP）

无需外挂核心或第三方代理进程，内置原生自研引擎完整实现主流现代代理协议与传输层：

- **Shadowsocks / Shadowsocks 2022（SIP022 / SIP023）**：完整支持传统 AEAD 及 `2022-blake3-aes-128-gcm`、`2022-blake3-aes-256-gcm`、`2022-blake3-chacha20-poly1305`（含多用户扩展身份头 EIH 与 UDP 独立头加密）。
- **VLESS**：支持 TLS、`XTLS Vision`（`xtls-rprx-vision`）、WebSocket 以及 **REALITY**（X25519 + uTLS 指纹伪装）与 UDP 转发。
- **Hysteria2**：原生 QUIC 传输、Brutal 拥塞控制适配、多端口跳跃（`mport`）与 Salamander 流量混淆。
- **AnyTLS**：完整支持 TLS 指纹、证书 SHA-256 固定、连接池多路复用及 SagerNet UDP-over-TCP v2。
- **VMess / Trojan / SOCKS5 / HTTP(S)**：支持 TLS / WebSocket 传输及完整认证。
- **原生代理链编排**：支持多跳串联（`dialer-proxy` 严格串联）、故障转移（`failover`）与负载均衡（`load-balance`），订阅节点与自建节点可自由混编。

### 2. 智能分流与规则生态

- **五大模式统一切换**：分流（Rule）、代理（Proxy）、全局（Global）、TUN 虚拟网卡、直连（Direct），规则命中优先级始终严格生效。
- **双生态兼容导入**：原生解析 **Clash / Mihomo YAML**、**Shadowrocket `.conf` / `.sgmodule` 模块**、多行 URI 与 Base64 订阅链接，支持订阅列表包含分组的快捷折叠展示与自定义策略组。
- **高性能规则引擎**：
  - 原生解码 **Mihomo `.mrs` 二进制规则集**（基于 LOUDS Succinct Trie 域名集合与有序 IP CIDR 区间表，低内存、微秒级匹配）。
  - 支持 **Clash `type: inline` 内联规则提供者**、`no-resolve` 语义、GeoIP 分流与内置规则模拟器。
- **所见即所得规则配置**：在分流日志界面可直接按目标域名、`*.根域名`、目标直连/拦截或进程维度一键添加到分流规则顶部，并自动去重。

### 3. 实时可观测与抓包调试套件

- **实时连接与分流日志**：实时捕获入站连接、目标主机/URL 展示（支持异步 PTR 反解与进程归因识别）、点击条目直接展开详情并快速制定分流规则。
- **HTTP / HTTPS 抓包与 MITM 解密**：内置本地根证书管理与自定义解密主机名配置，支持按方法、域名、进程实时筛选抓包记录，支持一键生成 **cURL 命令**、本地代理 **请求重放** 与规则联动。
- **URL Rewrite 与场景路由**：对齐 Shadowrocket 全动作重写（`reject`、`302/307`、请求/响应头增删与响应体正则替换），并支持按 Wi-Fi SSID 自动切换代理模式。

### 4. 原生跨平台桌面体验

- 响应式浅色 / 深色主题（支持跟随系统自动切换）、状态栏菜单托盘快捷开关与策略组切换。
- 全页面固定顶栏 + 独立局部滚动流设计，长时间观察实时连接、日志与抓包不再整屏跳动。

---

## 支持平台与下载安装

> 首个正式签名安装包将在 Releases 中发布，敬请前往 [Releases 页面](https://github.com/MokitaStark/nexora-releases/releases) 获取最新安装包。

| 平台 | 芯片架构 | 安装格式说明 | 系统要求 |
| --- | --- | --- | --- |
| **macOS** | Apple Silicon (`arm64`) / Intel (`x64`) | `.dmg` / `.app` | macOS 13.0+ |
| **Windows** | `x64` / `ARM64` | `.exe` 安装包（含 WinTun 驱动支持） | Windows 10 / 11 |

---

## 订阅、规则与协议支持清单

| 维度 | 支持内容 |
| --- | --- |
| **导入格式** | Clash / Mihomo YAML、Shadowrocket `.conf` / `.sgmodule`、单行/批量 `ss://`、`trojan://`、`vmess://`、`vless://`、`hysteria2://`、`hy2://`、`anytls://`、`socks5://`、`http(s)://`、Base64 订阅内容 |
| **规则类型** | `DOMAIN`、`DOMAIN-SUFFIX`、`DOMAIN-KEYWORD`、`IP-CIDR`、`IP-CIDR6`、`GEOIP`、`PROCESS-NAME`、`DST-PORT`、`RULE-SET`（支持 `.mrs` 二进制与列表规则集、`type: inline`）、`MATCH` / `FINAL` |
| **网络接管** | 系统代理（HTTP/HTTPS/SOCKS5）、PAC 智能旁路、跨平台 TUN 虚拟网卡、纯内核监听模式 |

---

## 常见问题与反馈

如在使用过程中遇到协议兼容问题、订阅解析异常或界面体验建议，欢迎通过 [GitHub Issues](https://github.com/MokitaStark/nexora-releases/issues) 提交反馈。提交问题时请附带：

1. 操作系统与版本号（例如 macOS 15.x arm64 / Windows 11 x64）；
2. 问题复现步骤或规则命中截图；
3. 若涉及订阅/节点兼容，请脱敏服务器地址与密钥后再附上配置片段示例。
