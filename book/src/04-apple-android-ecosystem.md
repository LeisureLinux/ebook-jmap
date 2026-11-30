# 苹果与安卓生态

> 苹果与安卓的邮件生态不是「另一个 IMAP 客户端」那么简单。它们同时在标准协议（IMAP/SMTP/CalDAV/CardDAV）、厂商协议（EAS/EWS/Graph）和自有生态（iCloud、Gmail、推送服务）之间做取舍。本章从服务端与客户端两侧观察这个生态，并说明 JMAP 在其中的位置。

## Apple Mail 的多协议人生

Apple Mail（macOS 邮件）与 iOS Mail 是地球上最广泛使用的邮件客户端之一。它们支持的标准与专有协议包括：

- IMAP4rev1 / IMAP4rev2；
- POP3；
- SMTP 提交；
- Exchange ActiveSync（尤其 iOS）；
- EWS（macOS 历史上深度使用）；
- Microsoft Graph（Apple 已宣布 macOS 未来版本迁移）；
- CalDAV、CardDAV、WebDAV；
- OAuth 2.0；
- S/MIME；
- PACC 自动配置（Apple 生态中的新型自动发现规范）。

### 4.1.1 macOS：从 EWS 到 Graph

Apple 2026 年的部署文档写明：

- iOS/iPadOS/visionOS 的 Exchange Online 集成使用 EAS 16.1；
- macOS Mail/Calendar/Contacts/Notes/Reminders 正迁移到 Microsoft Graph API；
- 过渡期内，Exchange Online 管理员需要启用 EWS，并将 Apple Internet Accounts 的 App ID 加入白名单。

Apple Internet Accounts 的 App ID 是：

```text
f8d98a96-0999-43f5-8af3-69971c7bb423
```

这个细节非常有代表性：一个看似简单的「在 macOS 系统设置里添加 Exchange 账号」，背后涉及微软的 EWS 退役计划、App ID 白名单、OAuth 授权与 Apple 自己的迁移节奏。

### 4.1.2 iOS：EAS 与「直接推送」

iOS Mail 对 Exchange 主要使用 EAS 16.1。EAS 的 Direct Push 让新邮件、日历与联系人能几乎实时到达设备，同时配合设备策略（密码策略、远程擦除）。

在 iOS 上配置 Exchange 账号时，用户体验是：

1. 输入邮箱和密码；
2. 系统尝试 Autodiscover；
3. 若成功，自动获得服务器、协议、策略；
4. 用户可选择同步邮件、日历、联系人、提醒等。

这与过去手动填写服务器地址、端口、SSL 选项的体验完全不同。

### 4.1.3 iCloud Mail：封闭生态里的标准协议

iCloud Mail 对外提供：

- IMAP；
- SMTP；
- CardDAV / CalDAV；
- 网页版；
- Apple 推送。

但对普通用户，iCloud Mail 更像「Apple ID 的一部分」。配置、推送、存储、反垃圾、邮箱别名都由 Apple 托管。第三方客户端要接入，仍走 IMAP/SMTP。

值得注意的是，JMAP 属于 IETF 开放标准，而 iCloud Mail 并没有公开以 JMAP 作为主要第三方接口。这是生态选择问题，不是协议能力问题。

## Android 生态：开放与碎片化并存

Android 的邮件体验非常多样：

- **Gmail App**：主要面向 Gmail，也支持 Outlook、Yahoo 等账户；
- **Android 原生 Email 客户端**：历史上支持 IMAP/POP3/EAS，但不同厂商版本差异很大；
- **Outlook for Android**：微软官方客户端，走 Graph/EAS 等后端；
- **Foxmail 移动版、QQ 邮箱、网易邮箱大师**：中国用户常用的多邮箱聚合客户端；
- **K-9 Mail / Thunderbird for Android**：开源客户端，支持 IMAP/POP3、OpenPGP，后来成为 Thunderbird 移动版基础；
- **FairEmail**：隐私导向，支持 IMAP/POP3、autoconfig。

### 4.2.1 Gmail 与推送

Gmail 的「即时推送」并不依赖标准 IMAP IDLE，而是 Google 自有推送通道。第三方客户端通过 IMAP 访问 Gmail 时，体验往往不如 Gmail 官方 App：

- 推送延迟；
- 标签与 Gmail 分类映射复杂；
- 配额与 API 限制；
- 应用专用密码或 OAuth 的要求。

这说明一个重要事实：**标准协议定义了互操作底座，但最好的用户体验常常由厂商协议与推送平台提供**。JMAP 试图用标准化的 push 与统一数据模型缩小这个差距。

### 4.2.2 中国安卓客户端生态

在中国市场，Foxmail、QQ 邮箱、网易邮箱大师等客户端承载了大量用户。它们的共同特点：

- 支持多邮箱聚合；
- 对 163/126/QQ/企业微信邮箱有专门适配；
- 自动配置往往依赖厂商私有接口或内置规则；
- 推送多走厂商长连接，而非标准 IMAP IDLE；
- 附件、邮件会话、通讯录与本地化体验优先。

这类生态对 autoconfig/autodiscover 的支持不一定完整，但会通过「邮箱后缀 → 内置服务器配置表」实现类似效果。

## 服务端视角：苹果和安卓需要什么

对 UUMail 这样的服务器来说，服务 Apple/Android 客户端意味着：

1. **IMAP/SMTP 稳定**：仍是跨平台基础；
2. **EAS/EWS/Graph 兼容**：服务 iOS 与 Outlook 生态；
3. **CalDAV/CardDAV/WebDAV**：日历、通讯录、文件；
4. **OAuth 2.0 / OIDC**：现代认证；
5. **Autodiscover/autoconfig**：减少配置成本；
6. **推送**：让移动端及时收到变化；
7. **全文搜索与附件预览**：移动端体验；
8. **TLS 与证书**：公网客户端的硬性要求。

UUMail README 列出的能力几乎正好对应这份清单：SMTP/IMAP/POP3/JMAP、EWS/EAS/MAPI、CalDAV/CardDAV/WebDAV、OIDC/OAuth2/LDAP/Passkey、PACC/autoconfig/autodiscover、全文搜索与 17 语言索引、ACME TLS 等。

## JMAP 在苹果与安卓生态中的位置

JMAP 目前在这些主流生态里的位置比较特殊：

- Apple iCloud Mail 没有把 JMAP 作为主要公开协议；
- Gmail 官方 App 走 Google 自有生态；
- Android 开源客户端（K-9 / FairEmail）以 IMAP 为主；
- Fastmail 等邮件服务商是 JMAP 的主要推动者和部署者；
- UUMail/Stalwart 这类现代服务器把 JMAP 与 IMAP、Exchange 协议并列提供。

这意味着 JMAP 的现实定位不是「立刻取代 IMAP」，而是：

1. 为 Webmail 与新客户端提供更高效的 API；
2. 为自托管服务器提供统一数据模型；
3. 为 AI Agent、集成应用与自动化工具提供 JSON 接口；
4. 与 Exchange 协议族一起，构成多生态兼容层。

## 协议选择建议

| 场景 | 推荐协议 |
|---|---|
| 通用跨平台邮件客户端 | IMAP + SMTP |
| 企业 Outlook Windows | MAPI over HTTP |
| macOS 企业邮箱（过渡期） | EWS → Graph |
| iOS 企业邮箱 | EAS 16.1 |
| 现代 Web / 移动 App | JMAP |
| 第三方自动化 / Agent | JMAP 或 Graph |
| 老设备/监控/财务软件 | POP3 + SMTP |
| 中国多邮箱聚合 | 客户端私有适配 + IMAP/SMTP |

## 小结

苹果与安卓生态告诉我们：协议不是只由技术优劣决定，还受厂商策略、推送能力、设备管理和既有生态影响。JMAP 在开放标准世界里提供了统一数据模型与高效同步，但要与传统生态长期共存。

接下来我们离开客户端，讨论一个非常现实的问题：邮件怎么从云服务器发出去，尤其是国内 25 端口被封时怎么办。
