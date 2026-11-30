# 传统协议：SMTP、POP3、IMAP 与 STARTTLS

> 本章把日常最常听到的四个词——SMTP、POP3、IMAP、STARTTLS——拆成端口、会话、扩展与安全模型。理解它们之后，JMAP 的许多设计选择会变得非常自然。

## SMTP：邮件的「运输层」（应用层意义上）

SMTP（Simple Mail Transfer Protocol）定义在 RFC 5321，是邮件从 MUA 到 MSA、从 MTA 到 MTA 的传输协议。它的核心思想是简单的行式对话：

```text
S: 220 mail.example.com ESMTP ready
C: EHLO client.example.net
S: 250-mail.example.com
S: 250-STARTTLS
S: 250-AUTH PLAIN LOGIN
S: 250 SIZE 52428800
C: STARTTLS
S: 220 Ready to start TLS
   ... TLS 握手，之后继续 ESMTP ...
C: EHLO client.example.net
C: MAIL FROM:<alice@example.com> SIZE=12345
C: RCPT TO:<bob@example.net>
C: DATA
S: 354 End data with <CRLF>.<CRLF>
C: From: Alice <alice@example.com>
C: To: Bob <bob@example.net>
C: Subject: Hello
C:
C: body
C: .
S: 250 2.0.0 Ok: queued as ABC123
C: QUIT
```

### 2.1.1 关键端口：25、587、465

| 端口 | 用途 | 加密方式 | 典型使用者 |
|---|---|---|---|
| 25 | MTA 间中继（也曾是早期提交端口） | 明文或 opportunistic STARTTLS | 服务器到服务器 |
| 587 | 邮件提交（Submission，RFC 6409） | STARTTLS + AUTH | MUA → MSA |
| 465 | 隐式 TLS 提交（SMTPS，历史惯例，RFC 8314 认可） | 连接即 TLS + AUTH | MUA → MSA |

一个好记的区分：

- **25 是「服务器之间」**；
- **587/465 是「用户提交邮件」**。

现代客户端不应把 25 当作提交端口，云厂商也通常封锁 25 的出站。

### 2.1.2 ESMTP 扩展与 EHLO

`EHLO` 取代旧的 `HELO`，服务器用 250 多行响应列出扩展：

- `STARTTLS`：升级到 TLS；
- `AUTH`：认证机制；
- `SIZE`：大小限制；
- `8BITMIME`、`SMTPUTF8`：大内容与国际化地址；
- `PIPELINING`：流水线发送命令；
- `DSN` / `ENHANCEDSTATUSCODES`：投递状态通知。

这些扩展是渐进式标准化：基础协议不变，能力通过 EHLO 声明。JMAP 的 capability URI 与这种做法在思想上类似，但表达方式更结构化。

## POP3：把邮件取回本地

POP3（RFC 1939）工作在 110 端口，加密版本 POP3S 通常在 995 端口。

一个典型会话：

```text
S: +OK POP3 server ready
C: USER alice
S: +OK
C: PASS ****
S: +OK maildrop has 2 messages
C: STAT
S: +OK 2 3200
C: LIST
S: +OK 2 messages
S: 1 1600
S: 2 1600
C: RETR 1
S: +OK
... RFC 5322 消息 ...
C: DELE 1
C: QUIT
```

扩展包括：

- `UIDL`：唯一邮件 ID，避免下载状态丢失；
- `TOP`：只取邮件头或前几行；
- `APOP`：基于挑战的认证（已较少使用）；
- `STLS`（RFC 2595）：STARTTLS 扩展；
- `SASL`（RFC 5034）：更通用的认证框架；
- `CAPA`（RFC 2449）：能力查询。

UUMail README 明确列出 POP3 支持 STLS、SASL 与其它扩展。这说明它面向的不只是「最简 POP3」，而是现代客户端可能需要的完整能力集。

### 2.2.1 POP3 的历史价值与局限

POP3 的价值观是「简单」。它非常适合：

- 单设备；
- 拨号网络；
- 希望邮件全部落到本地；
- 服务器存储有限或不可信。

但在多设备时代，POP3 的问题明显：

- 下载完就删，导致手机没邮件；
- 已读状态难以共享；
- 服务端搜索与标签能力弱；
- 文件夹与线程管理基本靠本地。

今天 POP3 仍大量存在，因为很多老系统、监控设备、财务软件只会 POP3。

## IMAP：服务器端的邮箱视图

IMAP4rev1 定义于 RFC 3501，IMAP4rev2 定义于 RFC 9051。常用端口：

- 143：明文/STARTTLS；
- 993：隐式 TLS（IMAPS）。

IMAP 的关键概念：

| 概念 | 含义 |
|---|---|
| Mailbox | 服务器上的文件夹，INBOX 是特殊邮箱 |
| Message Sequence Number | 当前邮箱内消息序号，会随删除变化 |
| UID | 稳定唯一标识，客户端同步应基于 UID |
| Flags | `\Seen`、`\Answered`、`\Flagged`、关键词 |
| FETCH | 取邮件头、正文、部分内容 |
| STORE | 修改标志 |
| SEARCH | 服务端搜索 |
| IDLE | 长连接推送新邮件通知 |
| CONDSTORE / QRESYNC | 基于 MODSEQ 的增量同步扩展 |

示例：

```text
C: a1 LOGIN alice password
S: a1 OK LOGIN completed
C: a2 SELECT INBOX
S: * 2 EXISTS
S: * 1 RECENT
S: a2 OK [READ-WRITE] SELECT completed
C: a3 UID SEARCH UNSEEN
S: * SEARCH 42
S: a3 OK SEARCH completed
C: a4 UID FETCH 42 (FLAGS BODY.PEEK[HEADER.FIELDS (SUBJECT FROM)])
S: * 1 FETCH (UID 42 FLAGS (\Recent) BODY[HEADER.FIELDS (SUBJECT FROM)] {78}...)
S: a4 OK FETCH completed
```

### 2.3.1 IMAP 的扩展生态

IMAP 的灵活性来自扩展，但复杂性也来自扩展：

- `IDLE`（RFC 2177 / 9051）：推送新邮件；
- `CONDSTORE`（RFC 7162）：MODSEQ 与条件存储；
- `QRESYNC`：快速重同步；
- `ENABLE`：启用扩展；
- `SASL` / `OAUTHBEARER` / `XOAUTH2`：认证；
- `LITERAL+`、`BINARY`：大对象与二进制；
- `COMPRESS=DEFLATE`：压缩；
- `LIST-EXTENDED`、`SPECIAL-USE`：邮箱列表与特殊用途。

客户端与服务端必须同时支持某个扩展，才能真正受益。UUMail README 宣称支持 IMAP4rev2/IMAP4rev1 以及大量扩展，意义就在这里。

### 2.3.2 为什么 IMAP 在移动端吃力

IMAP 的会话是有状态的命令流。客户端要同步一个邮箱，通常要：

1. SELECT；
2. 查询 UID 集合；
3. FETCH 标志或摘要；
4. 对比本地状态；
5. 对变化项再次 FETCH；
6. 保持 IDLE 或定期轮询。

在 Wi-Fi 与有线网络里这没问题；在手机上，网络频繁切换、连接被 NAT 超时打断、无线电唤醒耗电，都会放大这些往返成本。JMAP 的批处理与 `changes` 正是为了把这些步骤压缩成更少的 HTTPS 请求。

## STARTTLS： opportunistic encryption 及其局限

STARTTLS（RFC 3207 for SMTP，RFC 2595 for IMAP/POP3）是一种**明文连接升级为 TLS**的机制：

```text
C: EHLO client.example
S: 250-... STARTTLS ...
C: STARTTLS
S: 220 Ready to start TLS
[TLS handshake]
C: EHLO client.example   ← 必须重新 EHLO，因为扩展集可能变化
```

与之相对的是**隐式 TLS**（Implicit TLS）：

- SMTPS: 465；
- IMAPS: 993；
- POP3S: 995。

隐式 TLS 的问题是老端口/老约定；STARTTLS 的问题是降级攻击风险：

- 攻击者若剥离服务器的 `STARTTLS` 能力声明，客户端可能退回明文；
- 早期一些客户端不要求 TLS 成功就继续发送凭据；
- 有些 MTA 间 STARTTLS 是 opportunistic，不验证证书或不强制加密。

改进措施包括：

- MTA-STS（RFC 8461）：用 HTTPS 发布「必须使用 TLS」策略；
- TLS-RPT（RFC 8460）：报告 TLS 失败；
- DANE TLSA（RFC 6698 / 7672）：用 DNSSEC 保护证书校验；
- SMTP TLS 强制策略（MTA-STS `enforce` 模式）；
- 客户端侧强制 STARTTLS 与证书校验。

UUMail README 提到 DANE、MTA-STS 和 SMTP TLS 报告，说明它把传输安全放在 SMTP 层统一处理。

## MIME：邮件里为什么能有附件和 HTML

RFC 5322 定义的是「文本消息框架」。真正让邮件承载附件、HTML、多语言内容的，是 MIME（Multipurpose Internet Mail Extensions，RFC 2045–2049）。

MIME 引入：

- `Content-Type`：text/plain、text/html、multipart/alternative、multipart/mixed；
- `Content-Transfer-Encoding`：7bit、quoted-printable、base64；
- `Content-Disposition`：inline、attachment；
-boundary：分隔 multipart 各部分；
- `charset`：字符编码。

一封带附件和 HTML 的邮件可能长这样：

```text
From: ...
To: ...
Subject: ...
MIME-Version: 1.0
Content-Type: multipart/mixed; boundary="outer"

--outer
Content-Type: multipart/alternative; boundary="inner"

--inner
Content-Type: text/plain; charset=utf-8

纯文本版本
--inner
Content-Type: text/html; charset=utf-8

<p>HTML 版本</p>
--inner--
--outer
Content-Type: application/pdf; name="doc.pdf"
Content-Disposition: attachment; filename="doc.pdf"
Content-Transfer-Encoding: base64

JVBERi0xLjQK...
--outer--
```

JMAP 的 `Email` 对象不是直接把 MIME 当成 JSON，而是提供结构化属性与 `hasAttachment`、`attachments`、正文相关属性，同时保留blob 与原始 MIME 的访问能力。这是「Web 友好」与「兼容历史邮件格式」之间的折中。

## 认证：从明文密码到 OAuth 2.0

SMTP/IMAP/POP3 都需要认证。常见机制：

| 机制 | 说明 |
|---|---|
| PLAIN / LOGIN | 用户名密码，必须配合 TLS |
| CRAM-MD5 | 挑战响应，避免明文密码，但已不推荐单独依赖 |
| GSSAPI / Kerberos | 企业单点登录 |
| XOAUTH2 / OAUTHBEARER | OAuth 2.0 bearer token |
| SCRAM-SHA-256 | 现代挑战响应机制 |

现代趋势是把密码收拢到 IdP（OIDC/OAuth 2.0），邮件客户端只拿 token。UUMail README 列出了 OIDC、OAuth 2.0（授权码与设备授权）、LDAP、SQL、内置认证、2FA-TOTP、Passkey 与应用专用密码。这是典型的现代认证矩阵。

## 身份校验：SPF/DKIM/DMARC/ARC

传统 SMTP 设计时没有强身份概念：任何人都可以声称自己是 `From: alice@example.com`。后来形成一层「外挂式」身份验证体系：

- **SPF**（RFC 7208）：用 DNS TXT 声明哪些 IP 可以为域名发信；
- **DKIM**（RFC 6376，DKIM2 草案中）：域名用私钥对邮件部分头/体签名，接收方用 DNS 公钥验证；
- **DMARC**（RFC 7489）：把 SPF/DKIM 结果与 `From` 域对齐，并定义拒收/隔离策略与报告；
- **ARC**（RFC 8617）：转发链签名，避免合法转发被 DMARC 破坏。

UUMail README 还提到 DKIMv2（含后量子签名）等前沿能力。这提醒我们：邮件协议仍在演进，不是「古老而冻结」的技术。

## 对比总结：传统协议与 JMAP 的出发点

| 问题 | 传统答案 | JMAP 的答案 |
|---|---|---|
| 发信 | SMTP 25/587/465 | EmailSubmission + SMTP 后端 |
| 收信 | IMAP/POP3 长连接 | HTTPS JSON 方法调用 |
| 新邮件通知 | IMAP IDLE / POP 轮询 | SSE / WebSocket / PushSubscription |
| 增量同步 | UID + CONDSTORE 扩展 | state + `/changes` |
| 多请求 | 多次命令往返 | 单次批量 methodCalls |
| 认证 | SASL 各种机制 | HTTP Authorization（Bearer 等） |
| 数据类型 | 邮件、日历、通讯录各有协议 | Mail/Contacts/Calendar/File/Sieve 统一模型 |

理解这张表，就理解了 JMAP 的动机：不是否定 SMTP（JMAP 发信仍依赖 SMTP 后端），而是重新设计**客户端与邮箱服务器之间的数据同步接口**。

下一章我们进入另一套完整生态：Microsoft Exchange 协议族。
