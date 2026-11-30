# 企业安全能力版图：JMAP 之外的全栈组件

> 前面几章讲的是「邮件如何到达」。但一个企业邮件系统还要回答另一组问题：如何防钓鱼、防病毒、防数据泄露？如何管理邮件列表与营销邮件？如何做到「发出去的邮件即使被转发也不能再传播」？这些能力大多不属于 JMAP 协议本身，而是服务端产品或外围设备的职责。本章给出一张完整地图。

## 9.1 为什么 JMAP 覆盖不了这些

JMAP 是一个**客户端与邮箱服务器之间的数据同步协议**。它擅长的是：

- 查询、读取、修改邮件/日历/联系人；
- 批处理与增量同步；
- 推送通知；
- 提交邮件（EmailSubmission）。

但下列能力，JMAP 规范里几乎没有定义：

- 入站反垃圾、反钓鱼、沙箱检测；
- 出站内容审查与合规扫描（DLP）；
- 防病毒引擎对接；
- 邮件加密与权限管理（IRM/RMS）；
- 邮件列表与 EDM 营销；
- 归档与 eDiscovery；
- 审计与 SIEM 联动。

原因很简单：这些发生在**邮件流转管道的不同位置**，很多甚至发生在客户端和邮箱服务器之外的网关上。要理解企业邮件系统，必须把视野从「MUA 到 Mailbox Server」扩展到整条管道：

```text
Internet
   │
   ▼
[SEG 安全邮件网关] ← 反垃圾 / 反病毒 / 沙箱 / DLP / 加密
   │  SMTP 25
   ▼
[MTA / MSA] ← 路由 / 队列 / SPF/DKIM/DMARC/ARC
   │
   ▼
[过滤管道] ← Milter / Sieve / 分类器 / 规则引擎
   │
   ▼
[Mailbox Server] ← IMAP / POP3 / JMAP / EWS / EAS
   │
   ▼
[MUA] ← Outlook / Thunderbird / Apple Mail / 手机
```

商业安全网关通常放在最前面；DLP 与加密可能在网关上、MTA 上或客户端上；邮件列表与 EDM 是独立系统；权限管理贯穿内容生命周期。

## 9.2 商业安全邮件网关（SEG）

安全邮件网关（Secure Email Gateway，SEG）是企业邮件系统的「前门」。它位于 Internet 与内部邮件服务器之间，所有入站邮件先经过它过滤，出站邮件也可经它审查。

### 9.2.1 Symantec Brightmail / Symantec Email Security

「Brightmail」是 Symantec 早年收购的反垃圾技术品牌（Brightmail AntiSpam），后来融入 Symantec 邮件安全产品线。今天（Broadcom 收购 Symantec 企业业务后）产品格局是：

| 产品 | 形态 | 定位 |
|---|---|---|
| Symantec Email Security.cloud | 云服务 | 面向 Microsoft 365 / Google Workspace 的云交付防护 |
| Symantec Messaging Gateway（SMG，原 Brightmail Gateway） | 物理/虚拟设备 | 本地或私有云部署的邮件安全网关 |

SMG 的能力：

- 反垃圾、反钓鱼、反 BEC（商业邮件欺诈）、反冒充；
- 反恶意软件、勒索软件检测；
- 内置 DLP 与基于策略的加密；
- URL 扫描（发送时与点击时）；
- 与 Symantec Content Analysis（沙箱）、Symantec DLP、Symantec Content Encryption 联动；
- 审计与 SIEM 集成。

历史上运维圈常说的「Brightmail 规则」「Brightmail 反垃圾引擎」，如今主要以 Messaging Gateway 的形式存在。

### 9.2.2 Cisco IronPort → Cisco Secure Email Gateway

Cisco 2007 年收购 IronPort，IronPort Email Security Appliance（ESA）后来改名为 Cisco Email Security Appliance，现在叫 **Cisco Secure Email Gateway**。名字几经变化，但内核仍是 AsyncOS。

| 旧名 | 现名 |
|---|---|
| IronPort ESA | Cisco Secure Email Gateway |
| IronPort SMA | Cisco Secure Email and Web Manager |
| Cisco Cloud Email Security | Cisco Secure Email Cloud Gateway |

Cisco Secure Email Gateway 的能力：

- 发件人信誉与 Talos 威胁情报（SenderBase）；
- 反垃圾、反恶意软件、爆发过滤器（Outbreak Filters）；
- 沙箱（与 AMP / Secure Email Threat Defense 联动）；
- DLP、加密、DMARC 检查；
- 部署形态：物理设备、虚拟设备（Azure/AWS/GCP）、云网关，或混合；
- 集中管理：Secure Email and Web Manager 负责多网关的报表、隔离区与策略统一下发。

IronPort 品牌虽已退役，但许多企业里还在跑旧设备，「IronPort 规则」「AsyncOS」这些词至今仍在运维口语中。

### 9.2.3 其它商业与开源 SEG

| 类别 | 代表 |
|---|---|
| 商业云/设备 | Proofpoint、Mimecast、Trend Micro、Forcepoint、Sophos、Kaspersky Secure Mail Gateway |
| 开源/自建 | Rspamd + Postfix、SpamAssassin、MailScanner、Maia Mailguard、ClearOS |
| 开源网关套件 | iRedMail、Mailcow、Mail-in-a-Box（内置 Rspamd/ClamAV） |
| UUMail 内置 | DMARC/DKIM/SPF/ARC、DNSBL、Pyzor、贝叶斯、灰名单、钓鱼防护、发件人信誉、垃圾邮件陷阱 |

UUMail 这类方案把传统 SEG 的许多基础能力内置到邮件服务器里，适合中小企业；大型企业在合规与高级威胁防护上往往仍会外加商业 SEG。

## 9.3 EDM 与邮件列表

「发邮件」有两种截然不同的业务形态：

- **事务邮件（Transactional）**：验证码、订单确认、密码重置——一对一、事件触发；
- **批量/营销邮件（EDM, Electronic Direct Mail）**： Newsletter、促销、会员关怀——一对多、批量。

第 5 章讲的 Cloudflare/Resend/阿里云/腾讯云既发事务邮件也支持批量，但 EDM 领域还有专门的产品。

### 9.3.1 Mailchimp

Mailchimp 是典型的 EDM/营销自动化平台：

- 受众（Audience）与订阅者管理；
- 模板与拖拽式邮件编辑；
- 营销自动化流程（自动化旅程）；
- A/B 测试、打开率与点击率分析；
- 细分（Segmentation）与个性化；
- 落地页、广告集成；
- 合规：退订处理、GDPR/CAN-SPAM 支持。

它与事务邮件 API 的差别在于：** Mailchimp 管理「人」和「活动」，Resend/SES 管理「消息投递」**。企业常把营销邮件交给 Mailchimp，把验证码交给 Resend/SES，避免营销声誉污染事务邮件通道。

其它同类：SendGrid Marketing Campaigns、Mailerlite、HubSpot、Constant Contact；国内有网易云信、腾讯企鹅邮、SendCloud、极光推送邮件等。

### 9.3.2 Mailman：经典邮件列表

Mailman 是 GNU 的邮件列表管理软件，与 EDM 平台气质完全不同：

- 以「列表（list）」为单位，用户通过订阅加入；
- 支持邮件驱动的管理（用户发 `subscribe` 命令到 `-request` 地址）与 Web 管理界面；
- 自动处理退订、退回邮件（bounces）与审批队列；
- 归档（ Pipermail / HyperKitty）；
- 支持摘要、摘要邮、摘要/单封模式；
- 强调「双向讨论」而非单向营销。

Mailman 3 是当前主线版本（Python 3 重写）。开源社区、技术邮件列表、自由软件项目至今大量使用 Mailman。

与 EDM 的关键区别：

| 维度 | Mailman | Mailchimp 类 EDM |
|---|---|---|
| 交互 | 双向讨论 | 单向营销 |
| 订阅 | 用户主动订阅并确认（double opt-in） | 导入名单/表单收集 |
| 发送 | 成员投稿 → 列表广播 | 营销活动批量发送 |
| 归档 | 公开/私有归档，线程化 | 一般无归档 |
| 典型场景 | 开源项目、技术社区 | 商业营销、Newsletter |

UUMail README 提到支持「邮件列表」和别名、子地址、catch-all 地址，但作为通用邮件服务器，它提供的是列表投递基础，而不是 Mailman 那样的订阅/退订/归档全生命周期管理。两者可组合：UUMail 作 MTA，Mailman 作列表管理器。

### 9.3.3 反垃圾与列表卫生

无论 EDM 还是邮件列表，都逃不开：

- 双确认订阅（double opt-in）；
- 一封里只有一个退订链接且真实生效；
- 硬退信（hard bounce）立即移除；
- 投诉率（spam complaint）监控；
- SPF/DKIM/DMARC 对齐；
- IP 与域名预热；
- 与商业 SEG 的信誉联动。

## 9.4 DLP：数据防泄露如何工作

DLP（Data Loss Prevention，数据防泄露）的目标：防止敏感数据通过邮件等通道外泄。

### 9.4.1 DLP 的三个位置

| 位置 | 名称 | 检查对象 | 代表产品 |
|---|---|---|---|
| 端点 | Endpoint DLP | 本地文件、剪贴板、USB、打印 | Symantec DLP Endpoint、Purview Endpoint DLP |
| 网络 | Network DLP | 出站 SMTP/HTTP/HTTPS 流量 | Symantec DLP、Forcepoint、Trellix |
| 存储 | Storage DLP | 共享盘、数据库、邮件归档 | Purview、Symantec DLP |

邮件 DLP 通常部署在**出站路径**（MTA 之后、网关上，或 Purview 的 DLP 策略里）。

### 9.4.2 检测技术

DLP 判定「敏感」的手段从粗到细：

1. **关键字与正则**：身份证号、银行卡号、手机号、源代码标记；
2. **词典与分类**：法律、财务、医疗术语词典；
3. **指纹（Document Fingerprinting）**：对已知敏感文档生成指纹，检测改写/摘录；
4. **机器学习分类**：基于样本训练分类器；
5. **元数据与上下文**：发件人部门、收件人域、附件类型、大小；
6. **精确数据匹配（EDM）**：对数据库记录做哈希匹配（如客户名单）。

### 9.4.3 策略动作

匹配到策略后，DLP 可执行：

- **Block**：直接阻断；
- **Quarantine**：进隔离区，等管理员审批；
- **Encrypt**：自动加密后放行（与 IRM/RMS 联动）；
- **Modify**：移除附件、替换敏感字段；
- **Justify**：要求用户填写业务理由；
- **Alert / Audit**：只告警与记录。

### 9.4.4 与邮件服务器对接

邮件 DLP 的对接点：

| 对接方式 | 说明 |
|---|---|
| MTA 前置/后置 | 网关作为 SMTP 代理，邮件先送到 DLP 扫描再继续投递 |
| Milter（Sendmail/Postfix） | 通过 Milter 协议在 DATA 阶段检查邮件，决定接受/拒绝/修改 |
| ICAP | 使用 ICAP 协议把内容交给扫描服务（常见于代理与网关） |
| SMTP 代理（STARTTLS 终止） | DLP 作为透明 SMTP 代理，解密后扫描 |
| API 集成 | 服务器调用 DLP 引擎的 REST API 提交内容并检查 |
| 服务端插件 | 如 UUMail 的 milter 集成、Sieve 脚本、规则引擎 |

UUMail README 提到「细粒度配置规则、Sieve 脚本、MTA 钩子和 milter 集成实现入站限流与过滤」，以及「信封改写与邮件内容修改」——这些能力可以承载 DLP 的对接点。但对于完整 DLP，仍然需要外部策略引擎与分类器。

## 9.5 与防病毒产品对接

邮件防病毒有两层：

1. **网关层**：在邮件进入邮箱前扫描附件；
2. **投递后**：邮箱服务器或端点再次扫描，防止漏网。

### 9.5.1 扫描管道

```
入站 SMTP → 网关 AV 扫描 → MTA → milter/AV 钩子 → MDA → 邮箱
                                      │
                                      └→ ClamAV / 商业 AV 引擎
```

常见对接方式：

| 方式 | 说明 | 例子 |
|---|---|---|
| Milter | 邮件在 SMTP DATA 阶段交给 AV 扫描，可按结果拒绝/标记 | clamav-milter、Postfix + ClamAV |
| ClamAV clamd 协议 | 本地/远程守护进程，扫描文件流 | UUMail、MailScanner、Amavis |
| Amavisd-new | 内容扫描框架，串联 ClamAV + SpamAssassin | Postfix + Amavis |
| ICAP | 标准内容适配协议，商业 AV 常用 | Symantec、Kaspersky、Trend Micro |
| 沙箱联动 | 可疑附件提交到沙箱做行为分析 | Cisco AMP、Symantec Content Analysis |
| API | 调用云 AV 引擎 | 厂商 SDK |

### 9.5.2 UUMail 的位置

UUMail README 没有列出内置 ClamAV，但提供了：

- MTA 钩子与 milter 集成；
- Sieve 脚本；
- 反垃圾过滤与贝叶斯分类；
- 信封改写与内容修改。

这意味着它可以作为「策略执行点」，把邮件交给外部 AV 网关/引擎扫描后，再根据结果执行隔离、标记或拒绝。对于中小企业，常见组合是：

```text
Internet → UUMail（过滤/规则）→ milter → ClamAV → 邮箱
```

商业产品则把 AV、沙箱、URL 重写、DLP 打包在同一个 SEG 里。

### 9.5.3  Virus 扫描的工程要点

- 大附件与超时处理；
- 加密/压缩文档的扫描策略；
- 多引擎结果冲突的处理；
- 隔离区与误报恢复；
- 扫描结果缓存，避免重复扫描；
- 沙箱与 AV 的情报联动；
- 扫描失败时的 fail-open / fail-closed 策略。

## 9.6 Rights Management：权限管理如何工作

IRM/RMS（Information Rights Management / Rights Management Service）解决的不是「传输加密」，而是**内容级别的持续保护**：邮件发出去后，即使收件人转发、复制、保存，权限依然生效。

### 9.6.1 核心思想

传统 PGP/S-MIME 保护的是「传输内容的保密性与完整性」，一旦收件人解密，内容就完全失控。IRM 则把**使用策略与内容绑定**：

- 谁可以读；
- 是否可以转发、回复、打印、复制；
- 何时过期；
- 是否可离线访问；
- 谁可以撤销访问。

策略随内容走，而不是随存储位置走。

### 9.6.2 微软体系

| 组件 | 说明 |
|---|---|
| AD RMS | Windows Server 上的本地权限管理服务（旧） |
| Azure Rights Management / Microsoft Purview Information Protection | 云服务，主流方向 |
| Microsoft Purview Message Encryption | 基于 Azure RMS 的邮件加密 |
| IRM in Exchange / Exchange Online | 把 RMS 模板应用到邮件 |
| 传输规则（Transport Rules） | 按条件自动加密 |

工作机制（以 Azure RMS 为例）：

1. 客户端生成随机的**内容密钥（content key）**，用 AES 加密邮件/附件；
2. 创建一个包含**使用策略**（谁能访问、有哪些权限、过期时间）的证书，用发布者的公钥加密；
3. 内容密钥用服务的公钥加密后嵌入文件；
4. 收件人打开时，客户端向 RMS 服务认证，获取**使用许可证（use license）**；
5. RMS 验证身份与策略，返回解密后的内容密钥与权限；
6. 客户端（Outlook/Office）在界面层**执行权限**：禁止转发、禁止打印、到期失效。

Exchange 的 **Prelicense Agent** 会预先为受保护邮件附加使用许可证，支持离线查看与 OWA 查看。

### 9.6.3 与 JMAP 的关系

JMAP 本身不定义 IRM/RMS。如果一封邮件是 IRM 保护的：

- JMAP 客户端拿到的通常是**加密后的消息或附件**（如 `message.vrm` 或受保护附件）；
- 真正的解密与权限执行发生在支持 RMS 的客户端（Outlook/Office）或加密门户里；
- JMAP 的 `S/MIME Signature Verification`（RFC 9219）能报告 S/MIME 签名状态，但不是 IRM 的替代品。

UUMail README 列出了 OpenPGP / S/MIME 加密、静态加密、加密网关（为远程收件人加密外发邮件）、邮件头保护（RFC 9788）。这些是**传输与存储加密**，与 IRM 的**持续使用控制**是互补关系，不是同一件事。

### 9.6.4 其它权限体系

- **PGP / S/MIME**：端到端加密，密钥掌握在用户手里，权限由收件人自己控制；
- **企业 DRM**：文档级权限，常与 AD/IdP 绑定；
- **IRM 模板**：「仅内部」「禁止转发」「机密—7 天过期」等预定义策略；
- **敏感度标签（Sensitivity Labels）**：Purview 中给内容打标签并自动应用加密。

## 9.7 归档、审计与 eDiscovery

企业还有一类「不显眼但必须」的能力：把邮件长期保存、可检索、可作为法律证据。

| 能力 | 说明 |
|---|---|
| 归档（Archiving） | 把旧邮件移到长期存储，减轻主邮箱压力 |
| 合规保留（Retention / Hold） | 按法规或诉讼要求，禁止删除某些邮件 |
| eDiscovery | 对全员邮箱做搜索、采集、审查、导出 |
| 审计日志 | 谁在什么时候访问/删除了什么 |
| SIEM/SOAR 联动 | 把邮件安全事件送进 SOC 平台 |

Exchange Online 有 In-Place Hold / eDiscovery；开源侧有 Mailcow、iRedMail 配合归档方案，或专门的归档产品。UUMail README 提到 Prometheus/OpenTelemetry 指标、Webhook 与日志追踪，可与 SIEM 对接，但完整的 eDiscovery 通常仍需专业产品。

## 9.8 把能力映射到 UUMail 的现有与缺失

| 能力 | UUMail README 中的现状 | 补齐方式 |
|---|---|---|
| 反垃圾 / 反钓鱼 | 内置 DNSBL、Pyzor、贝叶斯、灰名单、信誉 | 可外加商业 SEG |
| 防病毒 | 无内置 AV 引擎 | Milter / milter 钩子接 ClamAV 或商业 AV |
| DLP | 规则、Sieve、milter、内容改写 | 外部 DLP 引擎 + 策略执行 |
| 加密 | OpenPGP / S/MIME、静态加密、网关加密 | IRM 需 Outlook/Purview 生态 |
| 权限管理 | ACL、角色、共享权限 | 邮箱级权限不等于内容级 IRM |
| 邮件列表 | 支持列表投递基础 |Mailman 做订阅/归档 |
| EDM | 事务/批量发送基础 |Mailchimp/Resend 做活动管理 |
| 归档/eDiscovery | 日志、指标、Webhook | 外部归档/eDiscovery 产品 |
| 审计/SIEM | OpenTelemetry、Prometheus、Webhook | 对接 SIEM/SOAR |

这张表说明：**现代邮件服务器不是靠一个协议打天下，而是协议 + 安全 + 合规 + 运营能力的组合**。JMAP 负责「怎么说」，这些企业能力负责「说什么、给谁说、说了算不算数」。

## 9.9 小结

- SEG（Symantec Messaging Gateway / Cisco Secure Email Gateway 等）是企业邮件的第一道防线；
- EDM（Mailchimp）与邮件列表（Mailman）服务不同业务形态，别混用；
- DLP 通过关键字、指纹、分类与上下文检测敏感数据，可在网关/MTA/端点执行；
- 防病毒通过 Milter、clamd、ICAP、沙箱等与邮件管道对接；
- IRM/RMS 把使用权限与内容绑定，是传输加密之外的持续保护；
- JMAP 只定义同步接口，这些企业能力由服务端产品与外围系统补齐；
- UUMail 提供协议与策略执行点，完整企业能力需与商业/开源组件组合。
