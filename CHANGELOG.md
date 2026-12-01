# Nexora 更新日志（Changelog）

本文件记录 [Nexora](https://github.com/MokitaStark/nexora-releases) 各公开版本的重点功能与修复改进。

---

## [v0.1.0] - 预览版（即将发布）

### ✨ 核心协议与代理内核
- 新增 **Shadowsocks 2022（SIP022 / SIP023）** 完整支持：支持 `2022-blake3-aes-128-gcm`、`2022-blake3-aes-256-gcm`、`2022-blake3-chacha20-poly1305`，支持 TCP 流防重放/请求盐绑定、UDP 独立头加密及多用户扩展身份头（EIH）。
- 新增 **AnyTLS** 完整客户端支持：支持连接池复用、uTLS 指纹伪装、SHA-256 证书指纹固定与 SagerNet UDP-over-TCP v2 隧道。
- 新增 **VLESS REALITY / XTLS Vision** 与 **Hysteria2**（QUIC + 端口跳跃 + Salamander 混淆）。
- 新增 **原生代理链编排**：支持多跳串联、故障转移与负载均衡。

### 🎯 分流规则与订阅生态
- 新增 **Mihomo `.mrs` 原生二进制规则集解码引擎**，支持 `domain`（LOUDS Succinct Trie）与 `ipcidr`（有序 IPv4/IPv6 区间表）格式与 `no-resolve` 语义。
- 新增 **Clash `type: inline` 规则提供者**原位展开支持。
- 支持五模式统一切换（分流 / 代理 / 全局 / TUN / 直连）与 PAC 智能旁路、Windows WinTun 接管。

### 🖥 桌面界面与抓包调试
- 订阅卡片支持分组折叠展开、节点协议徽章实时区分展示及批量测速。
- 分流日志支持请求地址完整展示、展开详情，以及一键将目标域名、`*.根域名` 或进程规则置顶加入分流列表并自动去重。
- 抓包与 MITM 模块重构为三段式局部滚动布局，支持 HTTPS MITM 解密、URL Rewrite 重写、cURL 导出、请求重放与 Wi-Fi 场景自动路由。
