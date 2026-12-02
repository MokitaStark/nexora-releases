<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/app-icon.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/app-icon-light.png" />
    <img src="assets/app-icon.png" alt="Nexora" width="128" />
  </picture>
</p>

<h1 align="center">Nexora · 跨平台原生网络代理、智能分流与抓包调试桌面端</h1>

<p align="center">
  基于 Go + <strong>nsgo</strong> 原生桌面框架构建，集 11 大自研代理协议、Shadowrocket / Clash 全生态兼容、原生 <code>.mrs</code> 规则集、JS 脚本 / Map Local / HAR 1.2 抓包与 DoQ / 分流 DNS 于一体。
</p>

> **仓库说明**：本仓库（[`MokitaStark/nexora-releases`](https://github.com/MokitaStark/nexora-releases)）为 **Nexora** 的官方公开发布仓库，专门用于发布 macOS / Windows 桌面客户端安装包、版本变更日志与使用指南。

- **Releases 下载页**：[前往 GitHub Releases](https://github.com/MokitaStark/nexora-releases/releases/latest)
- **官方网站**：[https://nexora.usereeve.si](https://nexora.usereeve.si)
- **更新日志**：[查看 CHANGELOG.md](CHANGELOG.md)
- **问题反馈与建议**：[提交 Issue](https://github.com/MokitaStark/nexora-releases/issues)

---

## 一键安装

**macOS（Apple Silicon & Intel）：**

```sh
curl -fsSL https://github.com/MokitaStark/nexora-releases/releases/latest/download/install.sh | sh
```

**Windows（x64 & ARM64 · PowerShell）：**

```powershell
irm https://github.com/MokitaStark/nexora-releases/releases/latest/download/install.ps1 | iex
```

---

## 核心能力全景

### 1. 11 大自研代理协议与用户态隧道（TCP + UDP）

无需外挂核心或第三方代理进程，内置原生自研引擎完整实现主流现代代理协议与传输层：

- **TUIC v5**：基于 `quic-go`，支持 ALPN `h3`、ExportKeyingMaterial 认证与 Native Datagram / Stream 分片重组 UDP 中继。
- **WireGuard（含 WARP）**：内置用户态 `wireguard-go + gVisor` 网络栈隧道（免特权运行），原生支持 3 字节 `reserved` 字段改写。
- **Shadowsocks / Shadowsocks 2022（SIP022 / SIP023）**：支持传统 AEAD 及 `2022-blake3-*` 系列（含多用户扩展身份头 EIH 与 UDP 独立头加密）。
- **VLESS / VMess / Trojan**：支持 REALITY（X25519 + uTLS）、XTLS Vision、VMess AEAD + UDP `CMD=0x02`，以及 WS / HTTPUpgrade / gRPC 传输层。
- **Hysteria2 & AnyTLS**：QUIC Brutal + 多端口跳跃（`mport`）+ Salamander 混淆；AnyTLS 会话复用池 + SHA-256 证书固定 + UoT v2。
- **SOCKS5 / HTTP(S) & 原生代理链**：支持多跳严格串联（`dialer-proxy`）、故障转移与负载均衡。

### 2. 智能分流与双向插件生态

- **五大模式与规则最优先**：分流（Rule）、代理（Proxy）、全局（Global）、TUN 虚拟网卡、直连（Direct），用户规则与 `.mrs` 始终优先评估。
- **双生态无损导入**：兼容 **Clash / Mihomo YAML**、**Shadowrocket `.conf` / `.sgmodule`**（含 `RULE-SET`、`DOMAIN-SET`、`bypass-tun`、`policy-regex-filter`、`include-other-group`、`REJECT-*`）。
- **高性能规则引擎**：直接 zstd 解压解码 **Mihomo `.mrs` 二进制规则集**（LOUDS Succinct Trie 与有序 IP 区间表），支持 `type: inline` 与 `no-resolve`。
- **Shadowrocket 脚本与重写体系**：内置 `goja` JS 引擎运行 `[Script]`（`$request`/`$response`/`$done`/`$persistentStore`/`$httpClient`/`cron`）、`[Map Local]`、双向 `[Header Rewrite]`（含 regex）、`[Body Rewrite]` 与 `[URL Rewrite] ... header`。

### 3. 高级 DNS 与抓包可观测套件

- **全协议加密 DNS 与策略分流**：支持 DoH / DoT / **DoQ (`quic://`, RFC 9250)** / UDP 并发竞速、逐域名策略分流（`*.domain = server:...` / `dns.nameserver-policy`）、通配符 Hosts、CNAME 递归解析与一键清缓存。
- **MITM 抓包与 HAR 1.2 导出**：本地 CA 信任引导、请求/响应正文查看、cURL 复制、代理重放，以及一键导出标准 **HAR 1.2** 文件。
- **节点运维效率**：支持剪贴板导入、本地二维码图片识别导入（PNG/JPG/GIF）、单节点参数编辑与分享二维码生成。

---

## 支持平台与安装包格式

| 平台 | 芯片架构 | 安装包产物 | 系统要求 |
| --- | --- | --- | --- |
| **macOS** | Apple Silicon (`arm64`) / Intel (`x64`) | `nexora-0.1.0-macos-{arm64,x64}.dmg` | macOS 13.0+ |
| **Windows** | `x64` / `ARM64` | `nexora-0.1.0-windows-{x64,arm64}-setup.exe`（含 WinTun 支持） | Windows 10 / 11 |

---

## 问题反馈

如在使用过程中遇到协议兼容问题、订阅解析异常或界面体验建议，欢迎通过 [GitHub Issues](https://github.com/MokitaStark/nexora-releases/issues) 提交反馈。提交时请附带：

1. 操作系统与版本号（例如 macOS 15.x arm64 / Windows 11 x64）；
2. 问题复现步骤或规则命中截图；
3. 若涉及订阅/节点兼容，请脱敏服务器地址与密钥后再附上配置片段示例。
