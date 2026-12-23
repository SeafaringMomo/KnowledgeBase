---
title: DNS 污染：原理、识别与防御
tags: [技术, 网络安全, DNS]
updated: "2026-12-23"
---

# DNS 污染：原理、识别与防御

## 简介

**DNS 污染**（DNS poisoning / cache poisoning）指在域名解析过程中注入伪造应答，使解析器或客户端把域名映射到错误 IP，并把错误记录缓存下来持续生效。

根因不是某个实现有 bug，而是 **DNS 协议本身没有身份认证**：解析器只校验「事务 ID + 源端口 + 问题段是否匹配」，不校验「这个包是不是权威服务器签发的」。任何能观察到查询、又能抢先发包的位置，都可以冒充权威服务器。

它和两个相邻概念容易混：

| 概念 | 被改的东西 | 典型手法 | 影响 |
|---|---|---|---|
| **DNS 污染 / 投毒** | 解析结果（缓存） | 伪造应答、路径抢答 | 面广、可持续 |
| **DNS 劫持** | 解析配置 | 改路由器 DNS、改 hosts、劫持注册商账户 | 本地或全域名 |
| **DNS 欺骗** | 单次会话 | 局域网 ARP 欺骗 + 伪造应答 | 同网段 |

一句话区分：污染是「给你错的答案」，劫持是「让你问错的人」，欺骗是「在你旁边冒充」。

## 核心概念 / 机制

### 协议为什么可被伪造

| 设计 | 后果 |
|---|---|
| 默认 UDP 53，无连接 | 源 IP、源端口都可伪造 |
| 事务 ID 仅 16 bit | 只有 65,536 种可能 |
| 早期源端口固定为 53 | 与 ID 合计仍只有 2¹⁶ |
| 无签名、无加密 | 解析器无法区分真假 |
| 只接受最先到达的应答 | 抢答者获胜，真应答被丢弃 |

2008 年 Dan Kaminsky 公开的攻击把这个问题推到极限：查询随机子域名绕过缓存，再借 Additional Section 的 Glue Record 污染整个域，几秒内即可接管。之后的修补是**源端口随机化 + 密码学随机的事务 ID + 0x20 编码**，把盲猜空间从 2¹⁶ 提到约 2³²；DNSSEC 则从根上提供签名验证。但全球仍有大量解析器不验证 DNSSEC，所以伪造依然有效。

### 三条攻击路径

| 路径 | 位置 | 影响范围 | 持久性 |
|---|---|---|---|
| 缓存投毒 | 递归解析器 | 该解析器下所有用户 | 高（TTL 内持续） |
| 路径抢答 | 网络出口/骨干链路 | 经过该链路的查询 | 单次，但每次查询都发生 |
| 中间人伪造 | 局域网 | 同网段 | 单次 |

现实中两者常叠加：链路侧设备对明文查询抢答，国内递归解析器在向境外权威服务器查询时先收到伪造包并缓存，再返回给用户。用户端看不到抢答，拿到的却是错误结果——这叫**间接缓存污染**。这解释了「换成 114 也解析错」的现象。

### 伪造包的可观测特征

公开的抓包研究（如 DDoSolitary 对链路伪造包的分析）总结出一些指纹，可用于取证：

| 特征 | 常见表现 |
|---|---|
| 包数量 | 一次查询收到 2 个伪造包（外加 1 个真应答） |
| TTL | 一个约 5 分钟，另一个约 1 天 |
| Answer 段 | 固定单条 A 记录，TYPE 与查询类型不一致时会构造出「损坏包」 |
| 污染 IP | 保留地址、不可路由地址或无法访问的地址；也可能是其他被封锁站点的 IP |
| TCP 53 | 不是伪造应答，而是直接 RST |
| 时序 | 应答早于请求，或同一事务 ID 出现多个应答 |

这些特征会随设备版本变化，不能当作永久规则；判定的核心是**多路径结果不一致**，而不是某个固定 IP。

### 识别：三条命令就够

```bash
# 1. 多解析器对比
dig +short example.com @8.8.8.8
dig +short example.com @223.5.5.5
dig +short example.com @1.1.1.1

# 2. UDP 与 TCP 对比（TCP 被 RST 说明路径上有拦截）
dig +tcp example.com @8.8.8.8

# 3. 走 DoH 绕过 UDP 53
curl -s 'https://cloudflare-dns.com/dns-query?name=example.com&type=A' \
  -H 'accept: application/dns-json'
```

```powershell
Resolve-DnsName example.com -Server 1.1.1.1 -Type A
nslookup example.com 8.8.8.8
```

判读规则：

- **DoH 结果正确、UDP 53 结果错误** → 路径注入/抢答的可能性最大。
- **多个境外解析器都错、境内递归也错** → 上游缓存被污染，或域名本身配置错误。
- **只有某台机器错** → 先查 hosts、本地 DNS 配置、路由器劫持。
- **异常 IP 属于保留段/不可达** → 强污染信号；但 CDN 也可能返回就近的边缘 IP，需结合 ASN 判断。

### 防御手段与边界

| 手段 | 防什么 | 不防什么 | 现状 |
|---|---|---|---|
| **DNSSEC** | 应答伪造与篡改（端到端签名） | 不加密；域名未签名则无效；验证器不部署则无效 | 全球验证率约 41%，中国约 0.2%（APNIC Labs，2026-12） |
| **DoH / DoT / DoQ** | 路径上的明文注入与窥探 | DoH 服务商仍可见查询；端点可能被阻断 | 浏览器逐步默认启用 |
| **ECH** | TLS SNI 泄露 | 不解决 DNS 污染本身 | Chrome 117 / Firefox 119 起默认启用，依赖 DoH 或 HTTPS RR |
| **DNS Cookies**（RFC 7873） | 离路盲伪造（增加握手校验） | 不防在路攻击者 | BIND/Knot 等支持，部署不均 |
| **VPN / 代理** | 把解析移出受控路径 | 依赖代理可信 | 直接但成本高 |
| **自建递归 + 加密上游** | 避免使用被污染的公共缓存 | 上游仍可能被污染 | 企业常用 |
| **hosts / 固定 IP** | 单域名临时绕过 | 不 scale、IP 会变、证书可能不匹配 | 仅应急 |

关键认知：

1. **DNSSEC 保证完整性，不保证机密性**。签名链是「根 → TLD → 域名」，域名没签或解析器不验证，污染照旧。DNSSEC 的安全委派率（签名域比例）2025 年仍只有约 7%，验证率和签名率是两件事。
2. **DoH 是当前最实用的反污染手段**，因为它把查询放进 HTTPS。代价是信任集中到 DoH 服务商，且企业失去 DNS 可见性；部分网络会阻断已知 DoH 端点，需要 ECH 或自建 DoH。
3. **ECH 只隐藏 SNI**，让「访问哪个网站」不被中间设备看到；它不改变 DNS 解析结果，必须与 DoH 一起用才有意义。
4. **改 hosts 不是方案**，只是把一条记录钉死；CDN 换 IP、证书轮换都会让它失效。
5. **「换 8.8.8.8」是常见误区**：污染发生在出口时，任何境外解析器的 UDP 53 都会被同样对待。

### 企业侧加固

| 措施 | 目的 |
|---|---|
| 限制递归来源（allow-recursion / ACL） | 防止解析器成为开放递归和放大攻击跳板 |
| 源端口随机化 + 0x20 编码 | 提高盲伪造成本 |
| 启用 DNSSEC 验证并监控 SERVFAIL | 发现签名链断裂，而不是静默降级 |
| RPZ（Response Policy Zone） | 统一拦截恶意/违规域名 |
| 只允许内部解析器出网 53，阻断终端直出 | 避免终端各自被污染，集中取证 |
| 解析结果基线 + 合成探测 | 发现「同一域名突然解析到新 ASN/保留段」 |
| 注册商锁定 + 双因素 | 防域名劫持（与污染并列的更大风险） |

## 场景 / 优势 / 局限

### DNSSEC 什么时候真的有用

- 域名已签名、解析器开启验证、且信任链完整（DS 记录正确）。
- 攻击者只能伪造应答，不能篡改签名或窃取私钥。
- 典型失效场景：域名未签名；解析器不验证（中国加权验证率约 0.2%）；签名过期/时钟偏差导致 SERVFAIL；CNAME 链中某一环未签名。

### DoH 的代价

- **可见性丧失**：企业防火墙看不到内部主机访问了哪些域名，只能靠端点代理或日志补。
- **信任转移**：从「本地网络」转移到「DoH 服务商」。
- **可被阻断**：已知 DoH 域名/IP 可能被针对；Firefox 用 `use-application-dns.net` canary 域名探测是否允许 DoH。
- **排障变难**：解析不再经过系统 resolver，`/etc/resolv.conf` 与 `dig` 的结果可能不一致。

### 常见误判

| 现象 | 可能不是污染 | 如何确认 |
|---|---|---|
| 解析到 0.0.0.0 / 127.0.0.1 | hosts、广告拦截、DNS rebinding 防护 | 查 hosts、路由器、浏览器安全设置 |
| 解析结果与预期机房不同 | GeoDNS / EDNS Client Subnet | 从不同 ASN 查询对比 |
| 只有某个 App 打不开 | App 自带解析器或代理 | 对比系统 resolver 与 App 日志 |
| 改 DNS 后仍旧错误 | TTL 缓存未过期 | 查权威服务器 TTL，等待或换解析器 |
| 开启 DNSSEC 后全站 SERVFAIL | 上游签名配置错误/时钟偏差 | `dig +dnssec` 看 AD 标志与 RRSIG |

## 实践建议

1. **先取证，再下结论**：多解析器 + UDP/TCP + DoH 三方对比，记录时间、源、结果。
2. **关键域名上 DNSSEC**：签名只是第一步，还要监控 DS 链和验证率，避免「签了但没人验」。
3. **终端默认加密 DNS**：DoH 优先、DoT 兜底；企业环境用自建 DoH 保留可见性。
4. **不要把 hosts 当长期方案**：它绕过了解析，也绕过了负载均衡和故障切换。
5. **统一出口解析**：阻断终端 53 直出，所有查询走内部递归，集中缓存、日志与 RPZ。
6. **监控解析突变**：对核心域名做合成探测，解析结果落到保留段/新 ASN 时告警。
7. **同时防域名劫持**：注册商锁、双因素、NS 变更告警——域名被劫持比 DNS 污染更彻底。
8. **CDN 场景保留冗余**：多 A/AAAA 记录 + 健康检查，单点污染时仍可服务。

## 参考资料

- RFC 1034 / RFC 1035 — Domain Names: Concepts and Facilities / Implementation and Specification
- RFC 4033 / 4034 / 4035 — DNSSEC 体系结构与协议
- RFC 7873 — DNS Cookies（轻量级握手校验）
- RFC 8484 — DNS Queries over HTTPS (DoH)；RFC 7858 — DNS over TLS；RFC 9250 — DNS over QUIC
- Dan Kaminsky, "DNS 2008 and the new attack"（Black Hat Japan 2008）
- DDoSolitary, "GFW 的 DNS 包伪造的简单研究"：https://blog.ddosolitary.org/posts/research-on-dns-packet-forgery-of-gfw/
- APNIC Labs — DNSSEC Validation Metrics：https://stats.labs.apnic.net/dnssec
- APNIC Blog — DNSSEC automation（2025 年验证率 36%、安全委派 7%）：https://blog.apnic.net/2026/02/25/towards-an-industry-best-practice-for-dnssec-automation/
- Mozilla — Encrypted Client Hello：https://wiki.mozilla.org/Security/Encrypted_Client_Hello
- Cloudflare — DNS over HTTPS：https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/

*Last updated: 2026-12-23*
