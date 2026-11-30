# 微软协议族：Exchange 完整图景

> 本章梳理 Microsoft Exchange 从 1990 年代到 Exchange Online 的协议演化：MAPI、RPC over HTTP、MAPI over HTTP、EWS、Exchange ActiveSync、Autodiscover，以及正在进行的 Microsoft Graph 迁移。UUMail 对这些协议的兼容实现，是本章的贯穿例子。

## Exchange 不只是邮件服务器

讨论 Exchange 时，最常见的误解是把它等同于「Windows 上的 SMTP + IMAP」。这严重低估了它。

Exchange 从一开始就是**消息与协同平台**：

- 邮件；
- 日历与会议；
- 联系人与全局地址列表（GAL）；
- 任务、便笺、提醒；
- 共享邮箱与委托访问；
- 收件箱规则、自动回复、外出 (OOF) 状态；
- 空闲/忙碌 (Free/Busy)；
-  移动设备策略（MDM / EAS Policy）；
- 归档、合规、审计；
- 高可用数据库与复制。

因此 Outlook 客户端需要的不是「读邮件」，而是「访问一整套半结构化对象并保持多端同步」。IMAP 能读邮件，但无法原生表达会议邀请、GAL、委托权限、规则等对象。微软协议族就是为解决这些问题而逐层长出来的。

## 版本简史

| 版本 | 年代 | 关键变化 |
|---|---|---|
| Exchange Server 4.0 / 5.0 / 5.5 | 1996–1999 | 早期 MAPI 客户端/服务器架构 |
| Exchange 2000 / 2003 | 2000–2003 | Active Directory 深度集成，OWA，RPC over HTTP 开始出现 |
| Exchange 2007 | 2006 | Client Access Server 角色，EWS 引入，Outlook Anywhere (RPC over HTTP) 普及 |
| Exchange 2010 | 2009 | MAPI over HTTP 前身能力、数据库可用性组 DAG，EWS 成为主流 API |
| Exchange 2013 | 2013 | MAPI over HTTP 引入，CAS 角色简化 |
| Exchange 2016 / 2019 | 2015–2018 | MAPI over HTTP 成为默认/推荐，Modern Auth 增强 |
| Exchange Subscription Edition | 2021+ | 现代生命周期版本 |
| Exchange Online / Microsoft 365 | 2010+ | 云邮箱，EWS 正迁移到 Microsoft Graph |

几个关键转折点：

1. **RPC over HTTP / Outlook Anywhere**：让 Outlook 能从公网通过 443 访问内网 Exchange；
2. **EWS**（Exchange 2007+）：给第三方应用一个相对干净的 SOAP API；
3. **MAPI over HTTP**（Exchange 2013+）：把 Outlook 的 RPC 会话搬到 HTTP 上，改善移动网络切换与重连；
4. **ActiveSync**：为手机提供省流量的 WBXML 同步协议；
5. **Autodiscover**：让用户只需输入邮箱地址和密码；
6. **Microsoft Graph**：统一 REST API，EWS 在 Exchange Online 中逐步退役。

## MAPI：Outlook 的原生对象模型

MAPI（Messaging Application Programming Interface）是 Outlook 与 Exchange 交互的原生 Windows API。它不是网络协议，而是一套 COM 风格的对象接口：

- `IMessage`；
- `IMAPIFolder`；
- `IMsgStore`；
- `IAddrBook`；
- `IMAPIProp`；
- 属性标签（property tags，如 `PR_SUBJECT`、`PR_BODY`）；
- 表视图（contents table、recipient table）。

早期 Outlook 局域网模式直接使用 MAPI RPC 访问 Exchange 服务器。互联网时代，RPC over HTTP（Outlook Anywhere）把 RPC 包封装到 HTTPS 里。

### 3.3.1 MAPI over HTTP

MAPI over HTTP（[MS-OXCMAPIHTTP]）用 HTTP 请求承载 MAPI 操作，主要端点包括：

- `/mapi/emsmdb`：邮箱数据操作（消息、文件夹、规则、OAL）；
- `/mapi/nspi`：名称服务与地址簿（NSPI，Name Service Provider Interface）；
- `/mapi/emsmdb` 中的会话上下文通过 `X-MapiHttp-Code`、cookie 等维护。

优点：

- 连接与会话解耦，网络切换后可恢复；
- 基于 HTTP，负载均衡与反向代理更友好；
- 认证更容易演进到 OAuth 2.0；
- 缓存模式（OST）在线同步更可靠。

UUMail README 明确说支持 MAPI over HTTP，并提到“Outlook for Windows 的缓存与在线模式”。这意味着它不是只提供一个 IMAP 后端，而是在尝试替代 Exchange 对经典 Windows Outlook 的后端角色。

## EWS：SOAP 时代的 Exchange API

EWS（Exchange Web Services）从 Exchange 2007 开始提供，端点是：

```text
https://mail.example.com/EWS/Exchange.asmx
```

它是 SOAP/XML over HTTP：

```xml
POST /EWS/Exchange.asmx HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://schemas.microsoft.com/exchange/services/2006/messages/FindItem"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <m:FindItem xmlns:m="http://schemas.microsoft.com/exchange/services/2006/messages"
                Traversal="Shallow">
      <m:ItemShape>
        <t:BaseShape xmlns:t="http://schemas.microsoft.com/exchange/services/2006/types">
          IdOnly
        </t:BaseShape>
      </m:ItemShape>
      <m:ParentFolderIds>
        <t:DistinguishedFolderId Id="inbox" />
      </m:ParentFolderIds>
    </m:FindItem>
  </soap:Body>
</soap:Envelope>
```

EWS 操作覆盖：

- `FindItem` / `GetItem` / `CreateItem` / `UpdateItem` / `DeleteItem`；
- `FindFolder` / `CreateFolder`；
- `SyncFolderItems`：增量同步；
- `Subscribe` / `GetEvents`：通知；
- `ResolveNames`：名称解析；
- `GetUserAvailability`：忙闲查询；
- `SetUserOofSettings`；
- `GetAttachment`；
- `SendItem`。

EWS 的设计目标是「跨平台 API」，因此被大量第三方客户端与备份软件采用。Apple Mail 在 macOS 上多年也依赖 EWS 支持 Exchange 邮箱。

### 3.4.1 EWS 在 Exchange Online 的退役

Microsoft 已宣布：

- 2018 年：EWS 不再增加功能；
- 2023 年：计划在 2026 年禁用 Exchange Online EWS；
- 2026 年 10 月起：分阶段禁用；
- 2027 年 4 月：完全停用。

重要限定：这说的是 **Exchange Online / Microsoft 365**，不是本地 Exchange Server。迁移方向是 Microsoft Graph（REST + JSON + OAuth）。

Apple 在 2026 年的支持文档中也说明，macOS Mail/Calendar/Contacts 等正转向 Graph API；在过渡期，管理员可通过 `EWSAllowedAppIDs` 白名单保留 Apple Internet Accounts 的 EWS 访问。

这对自托管生态有两个含义：

1. 微软生态正在从 SOAP/XML 转向 REST/JSON；
2. 兼容 Exchange 的开源服务器（如 UUMail）保留 EWS 仍有现实价值——尤其是本地部署、旧 Outlook、旧 macOS 客户端，以及不迁移到 Graph 的场景。

## Exchange ActiveSync：为手机而生的 WBXML 同步

EAS（Exchange ActiveSync）是微软为移动设备设计的同步协议。UUMail README 提到支持 EAS 14.1 与 16.1。

特点：

- 基于 HTTP/HTTPS；
- 请求/响应使用 **WBXML**（WAP Binary XML），把 XML 标签 token 化，省流量；
- 支持策略（密码复杂度、远程擦除、设备锁）；
- 支持 Direct Push（长 HTTP 请求等待变化）；
- 设备通过 `MS-ASProtocolVersion` 头声明版本。

常见命令：

| 命令 | 作用 |
|---|---|
| `FolderSync` | 同步文件夹树 |
| `Sync` | 增量同步邮件、日历、联系人 |
| `SendMail` | 发送邮件 |
| `SmartReply` / `SmartForward` | 回复/转发 |
| `ItemOperations` | 获取附件、操作项目 |
| `MeetingResponse` | 接受/拒绝会议 |
| `ResolveRecipients` | 收件人解析 |
| `Provision` | 获取设备策略 |
| `Ping` | 等待新变化 |
| `Search` | 搜索，现代版本使用 KQL |

EAS 是 iOS Mail 与企业 Exchange 同步的重要历史协议。Apple 文档显示 iOS/iPadOS 的 Exchange Online 集成使用 EAS 16.1；macOS 端历史上更多使用 EWS。

### 3.5.1 14.1 与 16.1

- 14.1 对应 Exchange 2010 时代，仍被很多设备与服务器兼容；
- 16.0/16.1 对应 Exchange 2013/2016 与 Exchange Online，增加更多日历、搜索、策略能力。

UUMail 支持这两个版本，是为了覆盖老设备与新设备的混合环境。README 的 CHANGELOG 还提到 iOS Mail 的 KQL 搜索、Outlook for iOS/Android 的原始 `message/rfc822` 发送、空 `Recurrence` 的处理等细节——这些正是 EAS 兼容服务器的「真实世界」难点。

## Autodiscover：输入邮箱地址就能配置

Autodiscover 是微软的自动发现服务。目标：用户只输入邮箱地址与密码，Outlook/EAS 客户端自动获得：

- EWS endpoint；
- MAPI over HTTP endpoint（`RpcProxy` / `ExternalEwsUrl` 等）；
- ActiveSync 主机；
- OWA URL；
- 认证方式；
- 用户显示名与邮箱 DN。

发现顺序大致是：

1. 查询 `https://<domain>/Autodiscover/Autodiscover.xml`；
2. 查询 `https://autodiscover.<domain>/Autodiscover/Autodiscover.xml`；
3. HTTP 重定向；
4. DNS SRV：`_autodiscover._tcp.<domain>`，常见目标 443 端口；
5. 某些客户端还会尝试 HTTP 回退与本地 XML 文件。

服务器响应有 POX（明文 XML）、SOAP 和 JSON v2 等形式。UUMail README 提到支持 Autodiscover，CHANGELOG 提到 POX、SOAP、JSON v2，意味着它可以服务 Outlook 的多种发现路径。

> 安全提示：Autodiscover 历史上出现过通过 HTTP 回退、CNAME 与 DNS 劫持进行凭据窃取的攻击。客户端应只接受 HTTPS，服务端应避免不安全的重定向。第 6 章会详细展开。

## 全局地址列表与离线通讯录

企业 Outlook 不只显示「我的联系人」，还要显示整个组织的通讯录：

- GAL（Global Address List）；
- OAB（Offline Address Book）；
- NSPI 名称解析；
- 房间与设备资源账户。

MAPI over HTTP 的 `/mapi/nspi` 端点负责地址簿查询；OAB 可缓存到 Outlook 客户端，离线时仍能搜人。UUMail README 提到“全局地址列表和离线通讯录”，CHANGELOG 还提到 EWS 返回 `PR_ENTRYID`、`PR_ATTR_HIDDEN` 等 Apple Mail 需要的扩展属性。这些都是 Exchange 兼容的完整体验细节。

## 共享、委托与权限

Exchange 的对象模型允许：

- 共享日历；
- 委托邮箱（delegate access）；
- 代理发送（Send As / Send on Behalf）；
- 共享邮箱；
- 房间自动预订；
- 文件夹级权限。

JMAP 在 RFC 9670 中也定义了 Sharing 数据模型，但 Exchange 的权限体系更深地绑定在 AD、MAPI ACL 与具体客户端行为里。UUMail 通过共享数据与 Exchange 兼容层的组合来覆盖这部分需求。

## 认证：Basic、NTLM、Kerberos、OAuth 2.0

Exchange 认证也经历了演进：

- Basic：早期，浏览器与 EWS 常用；
- NTLM / Windows Integrated：内网 SSO；
- Kerberos：域环境强认证；
- OAuth 2.0 / Modern Auth：云与 MFA 的现在；
- FIDO2 / Certificate-based auth：无密码与高安全场景。

UUMail README 明确说明 Exchange 协议支持 Basic 与 OAuth，不支持 NTLM 与 Kerberos。这是一个重要的边界：兼容 Exchange 客户端，不等于实现所有 Windows 域认证机制。

## Microsoft Graph：统一 API 的未来

Microsoft Graph 用一个 REST API 暴露 Microsoft 365 的数据：

```text
GET https://graph.microsoft.com/v1.0/me/messages
GET https://graph.microsoft.com/v1.0/me/events
GET https://graph.microsoft.com/v1.0/me/contacts
POST https://graph.microsoft.com/v1.0/me/sendMail
```

特点：

- REST + JSON；
- OAuth 2.0 与细粒度 scope；
- 单一 endpoint 覆盖邮箱、日历、联系人、OneDrive、Teams、用户、组；
- Delta Query 用于增量同步；
- Webhooks / Change Notifications 用于推送。

虽然 Graph 不是 JMAP，但两者在设计精神上有明显共鸣：JSON、REST/HTTPS、批处理、增量同步、细粒度权限、推送通知。

## 小结

| 协议 | 年代 | 主要服务对象 | 数据格式 | 当前状态 |
|---|---|---|---|---|
| MAPI RPC | 1990s | 局域网 Outlook | MAPI RPC | 遗留 |
| Outlook Anywhere (RPC over HTTP) | 2000s | 公网 Outlook | HTTP 封装 RPC | 遗留 |
| MAPI over HTTP | 2013+ | Windows Outlook | HTTP + MAPI | 活跃 |
| EWS | 2007+ | 第三方/Apple/旧客户端 | SOAP/XML | Exchange Online 退役中 |
| EAS | 2000s+ | 手机/平板 | WBXML | 活跃（尤其 iOS 企业邮箱） |
| Autodiscover | 2007+ | 所有客户端 | XML/JSON | 活跃 |
| Microsoft Graph | 2015+ | 云应用 | REST/JSON | 未来主线 |

微软协议族是一棵不断长枝的大树：老枝没有立刻枯死，新枝不断嫁接。UUMail 等开源服务器选择支持 MAPI over HTTP、EWS、EAS 与 Autodiscover，本质上是在提供一个「不绑定 Microsoft 云」的 Exchange 兼容后端。

下一章我们看苹果和安卓生态如何在这套协议世界里取舍。
