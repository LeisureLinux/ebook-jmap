# 邮件系统的基本概念与演化史

> 本章建立全书的基础坐标系：一封邮件从作者手中到收件人邮箱，究竟经过哪些角色？为什么会有 MTA、MSA、MDA、MRA、MUA 这些听起来像星座缩写的名词？它们又如何从 Unix 与 UUCP 时代一步步演化到 Windows、互联网和手机时代？

## DNS 与 MX：邮件投递的第一步

在讨论任何角色之前，先回答一个最基础也最常被误解的问题：**发件服务器怎么知道该把邮件送到哪台机器？**答案是 DNS 的 MX 记录。

### MX 记录长什么样

```dns
example.com.          MX  10 mail1.example.com.
example.com.          MX  20 mail2.example.com.
example.com.          MX  30 backup.example.net.
```

一条 MX 记录包含两个关键部分：**优先级（preference / priority）**和**目标主机名（exchange）**。

### 优先级怎么定

RFC 5321 规定：**数字越小越优先**。

- 发件方先按 preference 从小到大排序；
- 优先尝试 10 的 `mail1`，成功就投递；
- 若 `mail1` 不可达，再试 20 的 `mail2`，再试 30；
- 如果有**多条相同优先级**的 MX，发件方**必须随机化顺序**来分散负载（RFC 5321 明确要求）；
- 选定 MX 主机名后，再查它的 A/AAAA 记录得到 IP，逐个尝试连接。

几个常见误区：

- 优先级不是「1 最优先、数字越大越优先」——**反过来，0 才是最高**；
- MX 的目标必须是**主机名**，不能写成 IP 地址；
- MX 目标不应是 CNAME（RFC 2181 §10.3），要直接指向 A/AAAA；
- 多条 MX 不必手动配成不同数字，相同优先级 + 多个 A 记录也能做负载均衡；
- 优先级只在「同一组 MX」内部有效，不同域名之间没有比较意义。

### 没有 MX 记录怎么办

RFC 5321 §5.1 定义了**隐式 MX（implicit MX）**规则：

> 如果 DNS 返回空的 MX 列表，就把该域名当作有一条 preference 为 0、指向该域名本身的隐式 MX。

也就是说：**没有 MX 记录并不等于不能收邮件**。发件方会退而求其次，尝试连接 `example.com` 这个域名自己的 A/AAAA 地址上的邮件服务。很多小网站把网站和邮箱放在同一台主机上，就没配 MX。

但要注意两条边界：

1. 隐式 MX **只在完全没有 MX 记录时生效**。如果域名有 MX 但全都不可用，发件方**不得**回退到 A 记录，必须报错；
2. 有 A 记录不代表那台机器开着 25 端口、跑着 MTA——隐式 MX 只是「会去试」，不保证能投到。

### 明确声明「本域不收邮件」

如果域名根本不想收邮件，又不想让别人误用 A 记录投递，应发布 **Null MX**（RFC 7505）：

```dns
example.com.   MX  0 .
```

单条 MX、优先级 0、目标是根标签 `.`。因为 `.` 不是合法主机名，不会和普通 MX 混淆；发布 Null MX 的域名**不能再有其它 MX 记录**。发件方遇到它应立即失败（建议 556 / 5.1.10），而不是排队重试几天。

### 如果目标服务器没开 25 端口

结论很直接：**从互联网直接投递过来的邮件就到不了**。

- 服务器到服务器的 SMTP 投递使用 **25 端口**，这是 SMTP 中继的唯一标准端口；
- 若目标 MX 主机的 25 端口被防火墙关闭、被 ISP 封堵，或根本没监听，连接会超时或被拒绝；
- 发件方 MTA 会把邮件放入队列反复重试，最终通常退信（DSN）；
- 587/465 是**邮件提交端口**，需要认证，只对客户端开放，别人不能用它向你投递；
- 这解释了第 5 章的场景：国内云服务器默认封禁**出站 25**，影响的是「你的服务器向外投递」；而本域 MX 主机的**入站 25** 必须开放，否则全世界都给你发不进来。

> 一句话记忆：**MX 决定「送到哪台机器」，25 端口决定「能不能送进去」，两者缺一不可。**

## 邮件不是「一个系统」，而是一组角色

对普通用户来说，邮件似乎是「一个软件」：Outlook、Foxmail、Thunderbird 或 Gmail 网页。但对工程师来说，邮件是一组**松散耦合的角色**。这些角色可以跑在同一台机器、同一个进程里，也可以分布在全世界不同数据中心。

RFC 5598 把这些角色规范化为：

| 角色 | 全称 | 中文 | 主要职责 | 典型协议/端口 |
|---|---|---|---|---|
| MUA | Mail User Agent | 邮件用户代理 | 撰写、阅读、整理邮件 | SMTP 提交、IMAP/POP3/JMAP/Exchange |
| MSA | Mail Submission Agent | 邮件提交代理 | 接收用户提交、认证、规范化 | SMTP 587/465 |
| MTA | Mail Transfer Agent | 邮件传输代理 | 域名间中继与路由 | SMTP 25 |
| MDA | Mail Delivery Agent | 邮件投递代理 | 将邮件写入收件人邮箱 | LMTP、本地投递、Sieve |
| MRA | Mail Retrieval Agent | 邮件检索代理 | 让客户端读取邮箱 | IMAP 143/993、POP3 110/995、JMAP 443 |

UUMail 这类单二进制邮件服务器之所以特殊，就在于它把这些角色（以及反垃圾、存储、Web 管理、Exchange 兼容层）都塞进了一个可执行文件里。

### 一条典型的发送链

```text
MUA（Thunderbird）
  │  SMTP SUBMISSION，587/465，认证
  ▼
MSA（提交代理）：检查认证、补全头、限制收件人
  │
  ▼
MTA（传输代理）：查 MX，DNS，队列，重试
  │  SMTP，25，服务器到服务器
  ▼
接收方 MTA：反垃圾、SPF/DKIM/DMARC/ARC
  │
  ▼
MDA：LMTP/本地投递，Sieve 过滤，写入邮箱
  │
  ▼
MRA / JMAP：IMAP、POP3、JMAP、EWS、ActiveSync
  │
  ▼
收件人的 MUA
```

这里最重要的区分是：

- **提交（Submission）**：用户把邮件交给「自己这边的服务器」，端口通常是 587 或 465，需要认证；
- **中继（Relay/Transfer）**：服务器把邮件交给「对方域名的服务器」，端口是 25，通常基于 MX 记录，不一定需要认证；
- **检索（Retrieval）**：用户从邮箱读取邮件，协议可以是 IMAP、POP3、JMAP 或 Exchange 协议族。

很多配置错误，根源就是把这三种场景混为一谈。例如把 25 端口当作「客户端发信端口」，或者幻想用 465 端口直接向对方 MX 投递。

### 信封与内容：两封「邮件」

SMTP 里有两个容易混淆的层次：

- **信封（Envelope）**：`MAIL FROM:<sender@example.com>`、`RCPT TO:<rcpt@example.net>`，是路由用的；
- **内容（RFC 5322 消息）**：`From:`、`To:`、`Subject:`、正文、MIME 附件，是给用户看的。

二者可以不同。邮件列表、转发、别名、反弹邮件都会让它们不一致。反垃圾与身份校验（SPF/DKIM/DMARC/ARC）大多围绕信封域、签名域与对齐关系展开。

这也是为什么 RFC 5321（SMTP）与 RFC 5322（Internet Message Format）是两个不同的标准。

## UUCP：没有互联网时的「存储—转发」

在 TCP/IP 普及之前，Unix 世界已经有了电子邮件。UUCP（Unix-to-Unix Copy）最初是让两台 Unix 机器通过电话线复制文件的协议套件，后来成为早期电子邮件的主干。

典型场景是：

1. 你在机器 A 上用 `mail` 或 `elm` 写邮件；
2. UUCP 根据目标地址中的 `!` 路径（如 `hostB!hostC!user`）决定下一跳；
3. 拨号程序在夜间电话费率低时呼叫下一台机器；
4. 邮件以文件形式被复制到目标机器；
5. 目标机器最终投递给本地用户。

这就是经典的**存储—转发（store-and-forward）**思想。它和 SMTP 的分层队列有亲缘关系：不要求收发双方同时在线，机器之间一段段接力。

UUCP 地址里的 `!` 路径、bang path，是早期互联网文化的一部分。后来随着 DNS 与 MX 普及，`user@example.com` 才成为主流。但「异步、队列、重试、多跳」的思维模型，一直保留到今天的 MTA 队列里。

## Unix 时代：sendmail、mbox、MDA 与本地邮件文化

ARPANET 之后，SMTP 逐渐取代 UUCP。Unix 上最有影响力的实现是 **sendmail**。它强大、灵活、配置语言出了名地难懂，但奠定了许多概念：

- `/var/spool/mqueue`：邮件队列；
- `aliases`：系统级别名；
- `.forward`：用户级转发；
- `mbox` / `Maildir`：本地邮箱格式；
- `local` / `smtp` mailer：本地投递与远程投递的分工。

那个时代的「邮件客户端」往往是终端程序：

- `mail` / `Mail`；
- `elm`；
- `pine` / `alpine`；
- `mutt`（后来）；
- Emacs 的 `vm`、`rmail`、`gnus`。

邮件文化也很「文本化」：

- 签名档（signature）；
- `.mailrc`；
- quote 与 top-posting 之争；
- Usenet 新闻组与邮件列表；
- 「Don't feed the trolls」；
- PGP 签名与加密邮件；
- 「message-id」「In-Reply-To」构成的邮件线程。

很多今天看似古老的习惯——邮件列表、纯文本引用、PGP 指纹、脚注式签名——都来自那个年代。

## 从局域网到 Windows 95：POP3 与 Outlook Express

当个人电脑进入办公室和家庭，邮件不再只在小型机和终端之间流动。PC 通常不是 7×24 在线，也没有固定 IP 和 DNS 名称。于是出现了「服务器替你保管邮箱，PC 上去取」的模式。

### POP3 的年代

POP3（Post Office Protocol v3，RFC 1939）的工作方式很朴素：

1. 客户端连接服务器 110 端口；
2. 认证；
3. `LIST` 看有哪些邮件；
4. `RETR` 下载邮件；
5. `DELE` 删除服务器上的邮件（默认行为）。

POP3 假设「一台 PC 就是你的邮箱终点」。这在当年很合理：电话线拨号、硬盘有限、服务器存储昂贵。但它带来几个问题：

- 多设备访问困难；
- 服务器与客户端状态不同步；
- 已读、标记、文件夹结构难以共享；
- 只能在下载时处理邮件。

后来 POP3 有了 UIDL、TOP、STLS、SASL、APOP 等扩展，也支持 `RETR` 后不删除（`leave mail on server`），但它的基本模型没有改变。

### Outlook Express 与 Foxmail

Windows 95 时代的经典客户端包括：

- **Outlook Express**：随 IE 一起分发，几乎成为一代人的邮件启蒙；
- **Eudora**：更早的图形化邮件客户端；
- **Netscape Mail**；
- **Pegasus Mail**：小巧、 fast、以 DOS/Windows 时代著名的独立客户端；
- **The Bat!**：以强大规则与多账户著称；
- **Foxmail**：中国用户极其熟悉的客户端，张小龙早年作品，后来被腾讯收购；
- **Becky! Internet Mail**：日语社区里很有影响力的客户端。

这些客户端多数使用 POP3 与 SMTP，后来支持 IMAP。它们把「邮件」带进普通用户的日常，也把「通讯录、签名、规则、邮件模板、离线存储」变成 GUI 产品的一部分。

Foxmail 在中国的意义尤其特殊：它是许多用户第一次接触「电子邮件客户端」的入口，也让 `.eml`、附件、通讯录、反垃圾等概念进入中文互联网语境。

## IMAP：邮箱留在服务器上

IMAP（Internet Message Access Protocol）从一开始就假设邮箱在服务器上，客户端只是一个「视图」。

这一点带来了根本差异：

| 维度 | POP3 | IMAP |
|---|---|---|
| 邮件存放 | 主要下载到本地 | 主要保存在服务器 |
| 多设备 | 困难 | 原生支持 |
| 文件夹 | 本地为主 | 服务器文件夹 |
| 状态同步 | 弱 | 标记/已读/标志可同步 |
| 搜索 | 本地下载后搜索 | 服务端搜索 |
| 离线 | 强（本地有完整副本） | 依赖缓存与同步 |

IMAP 把邮件系统从「下载并删除」推进到「同步与协作」。它也是 Gmail、Exchange IMAP、Modern Outlook 与各种手机邮件客户端的基础之一。

但 IMAP 是命令—响应协议，设计于网络昂贵、客户端简单的年代。它有很多扩展（IDLE、CONDSTORE、QRESYNC、ENABLE、LITERAL+、SASL、COMPRESS 等），每个扩展都要客户端和服务端分别实现。这就是后来 JMAP 试图解决的问题之一。

## 交换与协同：MAPI、Exchange 与「不只是邮件」

1990 年代的企业市场里，Microsoft Exchange 与 Lotus Notes/Domino 代表了另一种思路：邮件不只是文本消息，而是**协同数据平台**——日历、通讯录、任务、会议、共享文件夹、权限、委托访问都要同步。

Outlook 不只是 MUA，它还是：

- 日历客户端；
- 通讯录客户端；
- 任务与便笺客户端；
- 企业目录（GAL）浏览器；
- 规则与自动回复管理器。

这类需求催生了 MAPI、RPC over HTTP、MAPI over HTTP、EWS、ActiveSync 和 Autodiscover 等协议。它们共同的特点是：**状态丰富、数据模型复杂、客户端体验优先**。

相比之下，IMAP/POP3/SMTP 只解决「邮件」，Calendar 与 Contacts 要靠 CalDAV/CardDAV 或厂商专有协议补齐。JMAP 后来做的事，某种意义上是在开放标准世界里重新实现「协同数据平台」的统一接口。

## 移动时代：从 BlackBerry 到 iPhone 与 Android

手机邮件经历了几个阶段：

1. **WAP / 短信式邮件**：早期功能机，只能看标题或极简文本；
2. **BlackBerry Push Mail**：企业设备与 BES，强调实时推送与安全管理；
3. **Exchange ActiveSync（EAS）**：微软为移动设备设计的同步协议，WBXML 编码，省流量，支持策略管理；
4. **iPhone / Android 原生邮件**：支持 IMAP、POP3、EAS、Exchange；
5. **Gmail App 与推送生态**：IMAP 不再是唯一的「同步」方式，厂商 API 与推送平台介入；
6. **统一客户端时代**：Outlook for iOS/Android、Spark、Airmail、Foxmail 移动版等同时支持多家邮箱。

移动网络的特点是高延迟、频繁切换、电量敏感、NAT 与防火墙多。IMAP 的多个长连接、反复命令往返、IDLE 心跳，在这种环境下并不理想。JMAP 的批处理、增量同步与 Web Push 正是针对这些痛点。

## 邮件文化：从 RFC 到「网络礼仪」

邮件不只有协议，还有文化。

- **RFC 822 / RFC 5322**：定义了邮件头与正文格式；
- **Netiquette（网络礼仪）**：1980 年代形成的行为规范；
- **邮件列表文化**：订阅、退订、主题标签 `[announce]`、`[OT]`；
- **Usenet 引用风格**：行首 `>` 引用、裁剪引用、bottom posting；
- **PGP / S/MIME**：签名与加密；
- **邮件归档与可检索性**：mbox、Maildir、IMAP SEARCH、全文搜索；
- **反垃圾与声誉**：SPF/DKIM/DMARC、DNSBL、灰名单、贝叶斯；
- **灰名单（Greylisting）**：未知发件人先临时拒收，合法 MTA 会重试，垃圾程序往往不会；
- ** abuse / postmaster 邮箱**：RFC 要求的标准邮箱角色。

这些文化决定了邮件系统的很多「怪规矩」：为什么一定有 `postmaster@`，为什么退信格式那么复杂，为什么主题里不要全大写，为什么营销邮件必须给退订链接。

## 现代全栈邮件服务器：角色合并的回归

早期 Unix 邮件系统里，MTA、MDA、MRA 常在同一台机器。后来互联网规模扩大，这些角色被拆开、专业化。今天，UUMail、Stalwart、Mailcow、iRedMail、Zimbra 等又把它们重新整合：

| 层次 | 能力 | 对应协议 / 组件 |
|---|---|---|
| 接入层 | 邮件收发与协同 | SMTP 25/587/465；JMAP、IMAP、POP3；EWS、EAS、MAPI over HTTP；CalDAV、CardDAV、WebDAV |
| 认证层 | 身份与授权 | OIDC、OAuth 2.0、LDAP、SQL、Passkey、2FA-TOTP |
| 安全层 | 反垃圾与加密 | SPF、DKIM、DMARC、ARC、DNSBL、贝叶斯过滤、灰名单；OpenPGP、S/MIME |
| 存储层 | 持久化与检索 | RocksDB（默认）、PostgreSQL、MySQL、SQLite、FoundationDB、S3、Redis；全文搜索 |
| 运维层 | 管理与可观测 | Web 管理后台、ACME 证书、Prometheus / OpenTelemetry 指标 |

Internet 侧的连接进入最上面的接入层，其余各层在同一进程内协作。

这不是简单的复古，而是因为现代硬件与软件架构已经能在一个进程里安全、可靠地承担多个角色。UUMail 的 README 明确列出：单二进制、无需外部组件、默认 RocksDB，同时也支持 PostgreSQL/MySQL/SQLite/FoundationDB/S3/Redis；协议层同时覆盖 IETF 标准与微软生态。

这种整合带来的直接好处是：

- 部署简单；
- 数据模型统一（同一封邮件可通过 IMAP、JMAP、EWS 访问）；
- 策略统一（认证、ACL、反垃圾、审计）；
- 适合中小企业与自托管场景。

## 小结

本章的核心结论：

1. 邮件系统不是单一软件，而是 MUA、MSA、MTA、MDA、MRA 等角色的组合；
2. UUCP 的存储—转发思想是理解 MTA 队列的历史钥匙；
3. POP3 代表「下载到本地」，IMAP 代表「邮箱在服务器」；
4. Outlook Express、Foxmail、Pegasus 等客户端塑造了一代人的邮件习惯；
5. Exchange 把邮件扩展成协同平台，催生了复杂的微软协议族；
6. 移动网络暴露了 IMAP 的架构局限，为 JMAP 铺平了道路；
7. 现代单二进制服务器（如 UUMail）是角色整合的一次回归。

下一章我们进入协议细节：SMTP、POP3、IMAP 与 STARTTLS。
