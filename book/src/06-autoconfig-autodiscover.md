# 自动发现与自动配置：autoconfig / autodiscover / SRV

> 用户在客户端里只输入 `alice@example.com` 和密码，为什么 Thunderbird、Outlook、Apple Mail 就能自动填好服务器地址、端口和加密方式？本章梳理 DNS SRV、Mozilla autoconfig XML、Microsoft Autodiscover、PACC 与 JMAP SRV 发现。

## 为什么需要自动发现

手动配置邮件客户端需要至少知道：

- 收件协议：IMAP / POP3 / EAS / EWS / JMAP；
- 收件主机：`imap.example.com`；
- 收件端口与加密：993 SSL、143 STARTTLS；
- 发件主机：`smtp.example.com`；
- 发件端口与加密：465 SSL、587 STARTTLS；
- 用户名形式：完整邮箱还是本地部分；
- 认证方式：密码、OAuth 2.0、证书；
- 特殊设置：超时、同步选项、身份设置。

让用户填这些字段，会产生大量支持工单和错误配置。自动发现的目标就是：**只凭邮箱地址与凭据，找到全部配置**。

不同生态给出了不同答案：

| 生态 | 机制 | 主要格式 |
|---|---|---|
| IETF | SRV records（RFC 6186） | DNS SRV |
| Mozilla | autoconfig XML | `config-v1.1.xml` |
| Microsoft | Autodiscover | XML (POX/SOAP)、JSON v2 |
| Apple | 配置描述文件 / PACC | plist / 新规范 |
| JMAP | SRV + `/.well-known/jmap` | DNS SRV + JSON Session |

## DNS SRV 与 RFC 6186

DNS SRV 记录格式（RFC 2782）：

```text
_Service._Proto.Name TTL Class SRV Priority Weight Port Target
```

RFC 6186 为邮件客户端定义了标准服务名：

| 服务 | 记录名 | 常见端口 | 含义 |
|---|---|---:|---|
| IMAP | `_imap._tcp` | 143 | 明文/STARTTLS IMAP |
| IMAPS | `_imaps._tcp` | 993 | 隐式 TLS IMAP |
| POP3 | `_pop3._tcp` | 110 | 明文/STARTTLS POP3 |
| POP3S | `_pop3s._tcp` | 995 | 隐式 TLS POP3 |
| Submission | `_submission._tcp` | 587 | 邮件提交 |
| Submissions | `_submissions._tcp` | 465 | 隐式 TLS 提交 |

示例：

```dns
_imaps._tcp.example.com.      3600 IN SRV 0 1 993  mail.example.com.
_submissions._tcp.example.com. 3600 IN SRV 0 1 465  mail.example.com.
_submission._tcp.example.com.  3600 IN SRV 0 1 587  mail.example.com.
_pop3._tcp.example.com.        3600 IN SRV 0 0 0    .
```

目标为 `.` 表示该服务**明确不提供**，避免客户端猜测。

查询：

```bash
dig +short SRV _imaps._tcp.example.com
dig +short SRV _submissions._tcp.example.com
```

局限：

- SRV 只能告诉主机名和端口，无法表达用户名格式、OAuth、认证方式；
- 依赖 DNS，未 DNSSEC 时可能被篡改；
- 客户端支持不一致。

所以它通常是自动发现链条中的一环，而不是全部。

## Thunderbird autoconfig XML

Mozilla 的 autoconfig 格式被 Thunderbird、Evolution、KMail、Kontact、K-9 Mail、FairEmail 等客户端使用（或参考）。

Thunderbird 的典型查找顺序：

1. `https://autoconfig.<domain>/mail/config-v1.1.xml?emailaddress=user@<domain>`
2. `https://<domain>/.well-known/autoconfig/mail/config-v1.1.xml?emailaddress=...`
3. Mozilla ISPDB（中央数据库）；
4. 根据 MX 主机名再次查 ISPDB；
5. 猜测常见主机名：`imap.<domain>`、`mail.<domain>`、`smtp.<domain>` 等。

XML 示例：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<clientConfig version="1.1">
  <emailProvider id="example.com">
    <domain>example.com</domain>
    <displayName>Example Mail</displayName>
    <displayShortName>Example</displayShortName>

    <incomingServer type="imap">
      <hostname>mail.example.com</hostname>
      <port>993</port>
      <socketType>SSL</socketType>
      <authentication>password-cleartext</authentication>
      <username>%EMAILLOCALPART%</username>
    </incomingServer>

    <outgoingServer type="smtp">
      <hostname>mail.example.com</hostname>
      <port>465</port>
      <socketType>SSL</socketType>
      <authentication>password-cleartext</authentication>
      <username>%EMAILADDRESS%</username>
    </outgoingServer>
  </emailProvider>
</clientConfig>
```

关键字段：

- `socketType`：`plain`、`SSL`、`STARTTLS`；
- `authentication`：`password-cleartext`、`CRAM-MD5`、`OAuth2`、`client-certificate`；
- 占位符：`%EMAILADDRESS%`、`%EMAILLOCALPART%`、`%USERNAME%`；
- 多个 `incomingServer` / `outgoingServer` 按优先级排列；
- OAuth2 可指定 `authURL`、`tokenURL`、`issuer`、`scope`。

最新版 IETF 草案 `draft-ietf-mailmaint-autoconfig` 正在把这套格式标准化。草案明确说明：不直接依赖 SRV 作为唯一配置来源，因为 SRV 表达不了用户名形式、认证方式等完整参数。

## Microsoft Autodiscover

Outlook 的发现链条更复杂：

1. `https://<domain>/Autodiscover/Autodiscover.xml`；
2. `https://autodiscover.<domain>/Autodiscover/Autodiscover.xml`；
3. HTTP 重定向；
4. DNS SRV：`_autodiscover._tcp.<domain>`；
5. 某些版本还会尝试 HTTP 回退与本地配置。

典型 SRV：

```dns
_autodiscover._tcp.example.com. 3600 IN SRV 0 0 443 mail.example.com.
```

请求（POX）：

```xml
<?xml version="1.0" encoding="utf-8"?>
<Autodiscover xmlns="http://schemas.microsoft.com/exchange/autodiscover/outlook/requestschema/2006">
  <Request>
    <EMailAddress>alice@example.com</EMailAddress>
    <AcceptableResponseSchema>
      http://schemas.microsoft.com/exchange/autodiscover/outlook/responseschema/2006a
    </AcceptableResponseSchema>
  </Request>
</Autodiscover>
```

响应中会给出：

- `EwsUrl`：EWS endpoint；
- `MapiHttpUrl` / `RpcProxy`；
- `ActiveSyncUrl`；
- `OWAUrl`；
- 用户显示名与邮箱 DN。

### 安全注意事项

Autodiscover 曾被用于凭据窃取攻击，常见手法：

- 非 HTTPS 回退；
- 恶意 CNAME；
- 重定向到攻击者控制的端点；
- 利用客户端自动携带凭据。

防护建议：

- 客户端只接受 HTTPS，拒绝证书错误；
- 服务端不要配置不安全的重定向；
- 域名管理员监控 `autodiscover.*` 相关 DNS 记录；
- 尽量用 SRV 指向固定主机；
- 企业客户端可下发策略限制发现域名。

UUMail 与 CHANGELOG 表明它支持 POX、SOAP、JSON v2 Autodiscover，并供 EWS、MAPI over HTTP、ActiveSync 客户端使用。

## Apple 与 PACC：把三家自动配置放在一起看

前面已经看过两种自动配置：Mozilla 的 **autoconfig** 用 XML 文件（第 3 节），微软的 **Autodiscover** 用 POX/SOAP/JSON（第 4 节）。Apple 生态传统上用**配置描述文件（Configuration Profile）**由 MDM 批量下发邮箱配置，但近年来 Apple 也参与推动一个开放标准——**PACC**。

### PACC 是什么

PACC 全称 **Automatic Configuration of Email, Calendar, and Contact Server Settings**，是 IETF mailmaint 工作组的草案（`draft-ietf-mailmaint-pacc`，2026 年 10 月已到 -04 版）。作者包括 Apple 的 Daniel Eggert、Matt Diephouse 与 Ben Bucksch。它要解决的是同一个老问题：**用户只输入邮箱地址和密码，客户端就能完成全部配置**——但要用一套跨厂商、标准化的方式。

### 与 autoconfig / Autodiscover 的对比

| 维度 | Mozilla autoconfig | Microsoft Autodiscover | PACC |
|---|---|---|---|
| 格式 | XML（`config-v1.1.xml`） | POX/SOAP XML、JSON v2 | JSON |
| 发现方式 | `autoconfig.<domain>` 与 well-known URI | 多个 URL 回退 + DNS SRV | 早期草案用 DNS SRV，最新草案用 well-known URI |
| 覆盖范围 | 主要 IMAP/POP/SMTP | EWS/MAPI/EAS/OWA 等 | 邮件 + 日历 + 通讯录一次覆盖 |
| 标准化 | Mozilla 格式，正在 IETF 标准化（`draft-ietf-mailmaint-autoconfig`） | 微软专有规范 | IETF 草案，目标 Proposed Standard |
| 安全要求 | 建议 SSL/STARTTLS | 强调 HTTPS | **强制 Direct TLS**（隐式 TLS 端口） |
| OAuth | 可声明 OAuth2 参数 | 支持 Modern Auth | 用 OIDC + 动态客户端注册 |

### 工作原理

1. 客户端从邮箱地址取出域名部分；
2. 按 RFC 8615 访问 well-known URI：`https://example.com/.well-known/user-agent-configuration.json`（早期草案曾走 DNS SRV 指向一个 JSON 文档）；
3. 返回一个 JSON 文档，列出服务商元信息与各协议端点，例如：

```json
{
  "servers": {
    "jmap":  { "url": "https://jmap.example.net/session", "authentication": ["OAuth2", "http-basic"] },
    "imap":  { "url": "imaps://imap.example.net", "authentication": ["OAuth2", "sasl-plain"] },
    "smtp":  { "url": "submissions://smtp.example.net", "authentication": ["OAuth2", "sasl-plain"] },
    "caldav":{ "url": "https://sync.example.net/calendar/", "authentication": ["OAuth2", "http-basic"] },
    "carddav":{ "url": "https://sync.example.net/contacts/", "authentication": ["OAuth2", "http-basic"] }
  }
}
```

4. 客户端按自己支持的协议挑选端点，完成设置。

**关键改进**：一次查询同时拿到邮件、日历、通讯录配置，不再需要像传统方案那样分别猜 JMAP/IMAP/SMTP/CalDAV/CardDAV 的地址；强制隐式 TLS 避免降级；OAuth2 通过 OIDC 与动态客户端注册实现真正免密。这也是第 4 章说 Apple 生态「支持 PACC 自动配置」的含义。

UUMail 同时支持 PACC、Mozilla autoconfig 与 Microsoft Autodiscover 三套机制。这反映出一个趋势：跨生态自动配置正在从「各家私有」逐步向开放规范收敛。

## JMAP 的发现

JMAP 的发现相对简洁：

1. 若用户名是邮箱地址，可用域名构造 SRV 查询：
   ```dns
   _jmap._tcp.example.com. 3600 IN SRV 0 1 443 api.example.com.
   ```
2. 在目标主机上访问 well-known 路径：
   ```text
   GET https://api.example.com/.well-known/jmap
   Authorization: Bearer <token>
   ```
3. 服务器返回 Session 对象，其中包含 `apiUrl`、`downloadUrl`、`uploadUrl`、`eventSourceUrl`、`accounts`、`capabilities` 等。

RFC 8620 要求所有 JMAP HTTP 请求使用 HTTPS，并要求认证。Session 本身就是能力发现入口：客户端不需要猜端口、协议版本或数据类型，只需读取 capability URI。

这与传统自动发现的对比：

| 维度 | autoconfig/autodiscover | JMAP |
|---|---|---|
| 主要目的 | 配置 MUA 的服务器参数 | 获取 API 能力与 Session |
| 格式 | XML/JSON 配置 | JSON Session |
| 认证 | 通常不需认证即可发现配置 | 必须认证后返回能力 |
| 覆盖 | IMAP/SMTP/EWS/EAS | JMAP 数据类型 |
| 动态性 | 低 | 高（capabilities 按账户返回） |

## 一个完整 DNS 配置示例

假设域名 `example.com`，邮件主机 `mail.example.com`，同时服务 Thunderbird、Outlook 与 JMAP：

```dns
; 基础邮件路由
example.com.                   MX  10 mail.example.com.
example.com.                   TXT "v=spf1 a mx -all"

; DKIM（示例）
default._domainkey.example.com. TXT "v=DKIM1; k=rsa; p=..."

; DMARC
_dmarc.example.com.            TXT "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com"

; 客户端自动发现（RFC 6186）
_imaps._tcp.example.com.       SRV 0 1 993  mail.example.com.
_submissions._tcp.example.com. SRV 0 1 465  mail.example.com.
_submission._tcp.example.com.  SRV 0 1 587  mail.example.com.

; Outlook
_autodiscover._tcp.example.com. SRV 0 0 443 mail.example.com.

; JMAP
_jmap._tcp.example.com.        SRV 0 1 443  mail.example.com.

; A/AAAA
mail.example.com.              A    203.0.113.10
autoconfig.example.com.        CNAME mail.example.com.
autodiscover.example.com.      CNAME mail.example.com.
```

Web 端点：

```text
https://autoconfig.example.com/mail/config-v1.1.xml
https://example.com/.well-known/autoconfig/mail/config-v1.1.xml
https://autodiscover.example.com/Autodiscover/Autodiscover.xml
https://mail.example.com/.well-known/jmap
```

## 验证清单

```bash
# DNS
dig +short MX example.com
dig +short SRV _imaps._tcp.example.com
dig +short SRV _submissions._tcp.example.com
dig +short SRV _autodiscover._tcp.example.com
dig +short SRV _jmap._tcp.example.com

# Web 端点
curl -I https://autoconfig.example.com/mail/config-v1.1.xml
curl -I https://autodiscover.example.com/Autodiscover/Autodiscover.xml
curl -i https://mail.example.com/.well-known/jmap

# TLS
openssl s_client -connect mail.example.com:993 -servername mail.example.com
openssl s_client -connect mail.example.com:465 -servername mail.example.com
```

检查要点：

- 证书覆盖所有使用的主机名；
- 端口与 socketType 匹配；
- autoconfig XML 与 SRV 不矛盾；
- Autodiscover 不返回 HTTP 重定向到不可信域；
- JMAP Session 需要认证后返回；
- SPF/DKIM/DMARC 与外发实际路径一致。

## 小结

自动发现不是一个协议，而是一组生态机制：

- RFC 6186 SRV 提供标准化的服务位置；
- Mozilla autoconfig XML 提供丰富而直观的客户端配置；
- Microsoft Autodiscover 服务 Outlook 与 Exchange 生态；
- PACC 代表新一代自动配置努力；
- JMAP 用 SRV + well-known + Session 完成能力发现。

UUMail 把这些机制放在同一服务器中，使得同一个邮箱能被不同生态的客户端「自解释」地接入。

下一章进入全书核心：JMAP 完整介绍。
