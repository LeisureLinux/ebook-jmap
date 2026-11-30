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

### 关键端口：25、587、465

| 端口 | 用途 | 加密方式 | 典型使用者 |
|---|---|---|---|
| 25 | MTA 间中继（也曾是早期提交端口） | 明文或 opportunistic STARTTLS | 服务器到服务器 |
| 587 | 邮件提交（Submission，RFC 6409） | STARTTLS + AUTH | MUA → MSA |
| 465 | 隐式 TLS 提交（SMTPS，历史惯例，RFC 8314 认可） | 连接即 TLS + AUTH | MUA → MSA |

一个好记的区分：

- **25 是「服务器之间」**；
- **587/465 是「用户提交邮件」**。

现代客户端不应把 25 当作提交端口，云厂商也通常封锁 25 的出站。

### ESMTP 扩展与 EHLO

早期 SMTP（RFC 821）用 `HELO` 打招呼，客户端单方面声明自己的主机名，服务器回答一行 `250 OK`。随着功能增加，这种一行响应不够用了。ESMTP（RFC 1869，后并入 RFC 5321）引入 `EHLO`：服务器用**多行 250 响应**列出自己支持的扩展，客户端据此决定后续能用哪些命令。

一次完整的 EHLO 交互：

```text
C: EHLO client.example.net
S: 250-mail.example.com Hello client.example.net
S: 250-PIPELINING
S: 250-SIZE 52428800
S: 250-8BITMIME
S: 250-STARTTLS
S: 250-AUTH PLAIN LOGIN
S: 250-ENHANCEDSTATUSCODES
S: 250-DSN
S: 250 SMTPUTF8          ← 最后一行无连字符，表示响应结束
```

每行 `250-` 是中间行，`250 `（250 后直接空格）是最后一行。客户端必须逐行解析，收集扩展名与参数。

**常见扩展**：

| 扩展 | 作用 |
|---|---|
| `STARTTLS` | 明文连接升级到 TLS；升级后**必须重新 EHLO**，因为扩展集可能改变（AUTH 通常在 TLS 后才出现） |
| `AUTH` | 列出支持的认证机制（PLAIN、LOGIN、CRAM-MD5、XOAUTH2、GSSAPI 等） |
| `SIZE` | 服务器接受的最大邮件尺寸，避免传输到一半才被拒 |
| `8BITMIME` / `SMTPUTF8` | 8 位内容与国际化邮件地址（中文域名/邮箱） |
| `PIPELINING` | 客户端可连续发多条命令而不等逐条响应，降低高延迟链路的往返次数 |
| `DSN` / `ENHANCEDSTATUSCODES` | 投递状态通知与结构化状态码（如 `5.1.1 User unknown`） |
| `ETRN` / `ATRN` | 按需触发队列投递（拨号时代遗留） |

**与 JMAP capability 的对照**：EHLO 是「命令级」的能力声明——服务器列出命令名与参数；JMAP 的 Session 里 `capabilities` 是「数据模型级」的声明——用 URI 标识能力（如 `urn:ietf:params:jmap:mail`），并附带结构化参数（如 `maxSizeUpload`）。两者解决同一类问题：客户端不需要猜服务器支持什么。区别在于表达能力和结构化程度——JMAP 可以直接告诉你「每次请求最多 16 个方法调用」，而 EHLO 只能说 `SIZE 52428800`。

> 排障提示：用 `swaks --server mail.example.com:587 -tls` 可以直接看到 EHLO 响应；如果 AUTH 没出现在 STARTTLS **之后**的 EHLO 里，客户端就不会尝试认证。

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

### POP3 的历史价值与局限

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

### IMAP 的扩展生态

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

### 为什么 IMAP 在移动端吃力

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

RFC 5322 定义的是「文本消息框架」，它假设邮件是 7 位 ASCII 文本。真正让邮件承载附件、HTML、多语言内容的，是 **MIME（Multipurpose Internet Mail Extensions，RFC 2045–2049）**。理解 MIME，也就理解了email乱码这个最古老、最持久的问题。

### MIME 的基本结构

MIME 引入：

- `Content-Type`：text/plain、text/html、multipart/alternative、multipart/mixed、application/pdf；
- `Content-Transfer-Encoding`：7bit、8bit、quoted-printable、base64、binary；
- `Content-Disposition`：inline、attachment；
- `boundary`：分隔 multipart 各部分；
- `charset`：字符集（UTF-8、GB2312、ISO-8859-1、Big5）。

一封带附件和 HTML 的邮件：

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
Content-Transfer-Encoding: quoted-printable

=E4=BD=A0=E5=A5=BD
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

### 乱码的根源：charset 与 Content-Transfer-Encoding 是两件事

这是邮件乱码最常见的误解。Two different concepts：

1. **charset（字符集）**：定义「字节如何变成文字」。GB2312 里两个字节是一个汉字，UTF-8 里同一个汉字是三个字节。它写在 `Content-Type: text/plain; charset=...` 里；
2. **Content-Transfer-Encoding（传输编码）**：定义「如何把任意字节安全塞进 7 位 SMTP 通道」。Base64 把 3 字节变成 4 个 ASCII 字符；Quoted-Printable 把非 ASCII 字节写成 `=XX`。

乱码通常来自：

- **charset 声明错误或缺失**：发件人用 GBK 编码却标 `charset=utf-8`，收件人按 UTF-8 解读 → 出现「锘匡豢」这类乱码；
- **收件端猜错 charset**：早期客户端不遵守声明，按本地系统默认编码猜；
- **双重编码**：同一段文字被编码两次，只解码一次；
- **SMTP 服务器改写了正文**：中途网关重新编码或换行，破坏 base64/QP；
- **主题头没编码**：RFC 2047 要求主题里的非 ASCII 用 `=?utf-8?B?...?=` 编码，漏了就乱码。

> 经验：看到 `æ–‡å—å†…å®¹` 这类「UTF-8 被当 Latin-1 读」的乱码，基本可以断定是 charset 声明/识别问题，而不是传输编码问题。

### 上古时代：uuencode / uudecode

在 MIME 普及之前，Unix 世界用 **uuencode / uudecode**（Unix-to-Unix encoding）把二进制文件转成 ASCII 文本，通过邮件发送：

```text
begin 644 photo.jpg
M_]C_X  02D9)1@ ! 0$ 2 8  !_...
...
end
```

- uuencode 把 3 字节编码成 4 个可打印字符（范围 33–95），输出以 `begin <权限> <文件名>` 开头、`end` 结尾；
- 收件人复制整段文本，存成 `.uue` 文件，运行 `uudecode` 还原二进制；
- 它在 UUCP 时代和早期 Usenet 上非常普遍，至今偶尔还能在老邮件归档里看到；
- 缺点：格式没有标准化为邮件头，客户端不会自动识别，必须手工解码；对非 Unix 系统不友好。

MIME 的 base64 可以看作 uuencode 的标准化继任者：同样把二进制映射成 ASCII，但有了统一的头字段与 multipart 结构，客户端能自动解码并展示附件。

### Base64 与 Quoted-Printable 怎么选

| 编码 | 原理 | 适合 | 缺点 |
|---|---|---|---|
| base64 | 3 字节 → 4 个 ASCII 字符（64 字符集） | 二进制附件、任意字节 | 体积膨胀约 33%，不可读 |
| quoted-printable | 非 ASCII 字节写成 `=XX`，可打印字符保留 | 以 ASCII 为主、夹少量非 ASCII 的文本 | 需正确处理软换行 `=` |
| 7bit / 8bit | 不编码，直接传输 | 纯 ASCII / 支持 8 位的通道 | 依赖通道能力 |

中文邮件正文若用 quoted-printable，UTF-8 的三个字节会变成 `=E4=BD=A0` 这种形式——它不是乱码，只是编码后的样子，客户端会还原。

### 8BITMIME 与 SMTPUTF8

- **8BITMIME**（RFC 1652）：SMTP 扩展，允许正文直接传 8 位字节，不必 base64；
- **SMTPUTF8**（RFC 6531）：允许邮件地址与头部字段直接使用 UTF-8，解决中文邮箱名/域名问题；
- 两者都要在 EHLO 里声明、双方都支持才生效（回看第 2 章的 EHLO 一节）。

### 与 JMAP 的关系

JMAP 的 `Email` 对象不直接把 MIME 当 JSON 暴露，而是提供结构化属性：`hasAttachment`、`attachments`、`textBody`、`htmlBody`、`bodyStructure`，每个 body part 带 `blobId`、`size`、`charset`、`disposition`。客户端用 `blobId` 从 `downloadUrl` 取原始字节。这是「Web 友好」与「兼容历史邮件格式」之间的折中——底层仍是 MIME，上层给了干净的对象模型。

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

传统 SMTP 设计时没有强身份概念：任何人都可以声称自己是 `From: alice@example.com`。后来形成一层「外挂式」身份验证体系。用**纸质信件（snail mail）**来类比，最容易理解。

想象你收到一封挂号信：

- **信封上的寄件人地址**：相当于 SMTP 信封的 `MAIL FROM`（Return-Path）；
- **信纸落款的署名**：相当于邮件头的 `From:`；
- 邮递员只看信封地址决定退信往哪寄，收信人只看信纸署名判断「谁写的信」。

骗子可以随便在信纸上写「张三」，也可以随便在信封上写「李四」——两者可以不一致。电子邮件身份校验做的，就是给这套「谁说自己是 who」加上可验证的证据。

### SPF：核对信封上的寄件地址

**SPF**（RFC 7208）相当于：一个小区在物业处登记了「本小区的信件只能由这几辆邮车送出」。收件方邮局查信封上的发件域名，去 DNS 问：这个域名的授权发信 IP 列表里，有没有眼前这辆邮车（连接 IP）？

- 有 → SPF Pass；没有 → Fail。
- 查的是**信封地址**，不是信纸署名。

局限：邮件转发时，新的邮车不是原域名授权的，SPF 会失败；信封地址也容易被伪造。

### DKIM：信封上的防拆封火漆印

**DKIM**（RFC 6376，DKIM2 草案中）相当于：发件人在信封封口盖了一个**独特的火漆印**，印章图案用只有发件人有的模具压出来，任何人拆封都会破坏印记。技术上：发件域名用私钥对邮件的部分头与正文做签名，签名放在 `DKIM-Signature` 头里；收件方从 DNS 取该域名的公钥验证签名。

- 验签通过 → 这封信确实由该域名签过，且传输途中未被改动；
- 签名覆盖的是**内容**，与走哪辆邮车无关，所以转发后依然有效（只要内容没改）。

局限：只证明「域名签过」，不保证这个域名和信纸署名是同一个域名。

### DMARC：要求信封与署名对齐

**DMARC**（RFC 7489）相当于物业规定：「信纸署名是 example.com 的信，信封寄件地址或火漆印也必须属于 example.com，否则按假货处理」。技术上：把 SPF/DKIM 的验证结果与邮件头 `From:` 的域名做**对齐（alignment）**检查，并要求至少一项通过且对齐；再按域名发布的策略执行 `none`（只记录）/`quarantine`（进垃圾箱）/`reject`（拒收），并发送报告。

这正是纸质信件世界里最缺的一环：既看信封，也看署名，还要求两者对得上。

### ARC：转发时的信任接力

**ARC**（RFC 8617）解决 mailing list 与转发的困境：一封信经过list服务器转发，信封 IP 变了（SPF 失败），正文被加了页眉页脚（DKIM 签名失效），DMARC 就判成假货。ARC 相当于每一道中转都在信封背面签一行：「我是第 N 手转发，收到时前手的印章验证结果如下」。收件方看到完整的接力签名链，就能判断这封信是合法转发的，而不是伪造。

### 一图总结

| 机制 | 纸质信件类比 | 检查对象 | 回答的问题 |
|---|---|---|---|
| SPF | 授权邮车名单 | 信封 `MAIL FROM` + 连接 IP | 这辆车有权送这个域名的信吗？ |
| DKIM | 防拆火漆印 | 签名头 + 部分正文 | 信被改过吗？是谁签的？ |
| DMARC | 信封与署名必须同属一个域名 | `From:` 与 SPF/DKIM 对齐 | 署名和证据对得上吗？ |
| ARC | 中转接力签名 | 转发链 | 转发导致的校验失败是可信的吗？ |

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
