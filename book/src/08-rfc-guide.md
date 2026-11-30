# 相关 RFC 简要指南

> 本章不是 RFC 原文的替代品，而是一张「编号—主题—用途」地图。读完你可以快速判断一个 RFC 在邮件系统中处于哪一层，并知道该去哪里查原文。

## 如何读 RFC 编号

RFC（Request for Comments）是 IETF 的标准文档系列。编号只是发布顺序，不代表重要性。

常见状态：

- **Proposed Standard**：候选标准；
- **Internet Standard**：成熟标准；
- **Draft Standard**：历史状态；
- **Experimental / Informational**：实验或信息性；
- **Obsoletes / Obsoleted by**：替代关系；
- **Updates / Updated by**：修订关系；
- **Errata**：勘误。

读 RFC 时优先看：

1. Abstract；
2. Introduction 与术语；
3. 状态与更新关系；
4. 具体协议结构；
5. IANA 注册表；
6. Security Considerations。

官方入口：<https://www.rfc-editor.org/>。

## 邮件基础与格式

| RFC | 主题 | 一句话说明 |
|---|---|---|
| RFC 5321 | SMTP | 简单邮件传输协议，定义信封会话与中继 |
| RFC 5322 | Internet Message Format | 定义邮件头与正文格式（替代 RFC 2822） |
| RFC 6854 | From 更新 | 允许 `From` 含多个地址时语义更清晰 |
| RFC 2045–2049 | MIME | 多部分正文、附件、编码、字符集 |
| RFC 2231 | MIME 参数扩展 | 非 ASCII 文件名与参数 |
| RFC 6531 | SMTPUTF8 | 支持 UTF-8 邮件地址与头 |
| RFC 5598 | Internet Mail Architecture | 邮件系统角色模型：MUA/MSA/MTA/MDA/MRA |
| RFC 6409 | Message Submission | SMTP 提交端口 587 与提交角色 |
| RFC 8314 | Implicit TLS | 推荐 465/993/995 隐式 TLS |
| RFC 3461 | DSN | 投递状态通知 |
| RFC 8098 | MDN | 消息处置通知（已读回执） |

## POP3 与 IMAP

| RFC | 主题 | 说明 |
|---|---|---|
| RFC 1939 | POP3 | 基础邮局协议 |
| RFC 2449 | POP3 CAPA | 能力查询扩展 |
| RFC 2595 | STL / STARTTLS | IMAP/POP3/ACAP 的 TLS 升级 |
| RFC 5034 | POP3 SASL | POP3 的 SASL 认证 |
| RFC 3501 | IMAP4rev1 | 经典 IMAP 版本 |
| RFC 9051 | IMAP4rev2 | IMAP 的整合与现代化版本 |
| RFC 2177 | IMAP IDLE | 新邮件推送 |
| RFC 7162 | CONDSTORE/QRESYNC | MODSEQ 增量同步（QRESYNC 相关） |
| RFC 5161 | ENABLE | 能力启用 |
| RFC 6154 | SPECIAL-USE | 特殊用途邮箱 |
| RFC 5256 | SORT / THREAD | 服务端排序与线程 |
| RFC 5257 | ANNOTATE | 邮箱/邮件注释扩展 |
| RFC 5258 | LIST-EXTENDED | 增强的邮箱列表 |
| RFC 6851 | MOVE | IMAP 移动扩展 |
| RFC 7888 | IMAP SEARCHRES | 保存搜索结果 |
| — | 其它扩展 | 请查 IANA IMAP Extensions 注册表 |

## SMTP 安全、身份与传输

| RFC | 主题 | 说明 |
|---|---|---|
| RFC 3207 | SMTP STARTTLS | 25 端口上的 TLS 升级 |
| RFC 4954 | SMTP AUTH | SMTP 认证 |
| RFC 7208 | SPF | 发件人策略框架 |
| RFC 6376 | DKIM | 域名密钥识别邮件 |
| RFC 7489 | DMARC | 基于域的消息认证、报告与一致性 |
| RFC 8617 | ARC | 认证接收链，保护合法转发 |
| RFC 6698 | DANE TLSA | DNSSEC 绑定证书 |
| RFC 7672 | SMTP DANE | SMTP 的 DANE TLS 规范 |
| RFC 8460 | SMTP TLS Reporting | TLS-RPT |
| RFC 8461 | MTA-STS | 强制 TLS 策略 |
| RFC 9788 | Header Protection | 邮件头保护，可隐藏主题（UUMail README 提及） |

## JMAP 核心与扩展

| RFC | 主题 | 说明 |
|---|---|---|
| RFC 8620 | JMAP Core | Session、方法调用、push、blob 基础 |
| RFC 8621 | JMAP for Mail | Email、Mailbox、Thread、Submission、Vacation |
| RFC 8887 | JMAP over WebSocket | WebSocket 子协议绑定 |
| RFC 9007 | JMAP MDN | 已读回执/处置通知 |
| RFC 9219 | JMAP S/MIME Verification | S/MIME 签名验证状态 |
| RFC 9404 | JMAP Blob Management | 内联 blob 上传/读取与反向查找 |
| RFC 9425 | JMAP Quotas | 配额数据模型 |
| RFC 9553 | JSContact | JSON 联系人格式 |
| RFC 9610 | JMAP Contacts | 通讯录数据模型 |
| RFC 9661 | JMAP Sieve Scripts | Sieve 脚本管理 |
| RFC 9670 | JMAP Sharing | 共享数据模型 |
| RFC 9749 | VAPID for JMAP Push | Web Push 身份验证 |
| RFC 9936 | S/MIME 后量子 | UUMail README 提及的 S/MIME PQ 支持 |
| RFC 9980 | OpenPGP 后量子 | UUMail README 提及的 OpenPGP PQ 支持 |

草案（尚未全部成为 RFC）：

- `draft-ietf-jmap-calendars`：JMAP 日历；
- `draft-ietf-jmap-filenode`：JMAP 文件存储；
- `draft-ietf-jmap-metadata`：JMAP 对象元数据；
- `draft-ietf-mailmaint-autoconfig`：mail autoconfig XML 标准化；
- `draft-ietf-mailmaint-pacc`：自动配置相关规范；
- `draft-ietf-dkim-dkim2-spec`：DKIMv2。

## 协同与目录协议

| RFC | 主题 | 说明 |
|---|---|---|
| RFC 4791 | CalDAV | 基于 WebDAV 的日历访问 |
| RFC 6638 | CalDAV Scheduling | iTIP 日程安排扩展 |
| RFC 6352 | CardDAV | 基于 WebDAV 的通讯录访问 |
| RFC 4918 | WebDAV | 文件与资源访问 |
| RFC 3744 | WebDAV ACL | 访问控制 |
| RFC 5545 | iCalendar | 日历数据格式（.ics） |
| RFC 2426 / 6350 | vCard | 联系人格式（vCard 3.0 / 4.0） |
| RFC 7953 | VAVAILABILITY | 空闲/不可用时间段，UUMail CHANGELOG 提及 |
| RFC 5804 | ManageSieve | 远程管理 Sieve 脚本 |
| RFC 5228 | Sieve | 邮件过滤脚本语言 |

## 自动发现与配置

| RFC / 草案 | 主题 | 说明 |
|---|---|---|
| RFC 2782 | DNS SRV | SRV 记录通用格式 |
| RFC 6186 | Mail SRV | `_imap._tcp`、`_submission._tcp` 等邮件服务发现 |
| RFC 6570 | URI Template | JMAP Session 中 URL 模板格式 |
| draft-ietf-mailmaint-autoconfig | Mail Autoconfig | Mozilla 风格 XML 自动配置标准化 |
| draft-ietf-mailmaint-pacc | PACC | 自动配置规范（UUMail README 提及） |
| Microsoft Autodiscover | 专有规范 | Outlook/Exchange 自动发现，非 IETF RFC |

## 加密、认证与隐私

| RFC | 主题 | 说明 |
|---|---|---|
| RFC 5246 / 8446 | TLS 1.2 / 1.3 | 传输层安全 |
| RFC 3207 / 2595 | STARTTLS | SMTP/IMAP/POP3 升级 |
| RFC 4616 | SASL PLAIN | 明文认证机制，须配合 TLS |
| RFC 5802 / 7677 | SCRAM | 现代挑战响应认证 |
| RFC 6749 / 6750 | OAuth 2.0 / Bearer | 授权与 token |
| RFC 7636 | PKCE | 公共客户端授权保护 |
| RFC 8628 | Device Authorization | 设备授权流程（UUMail README 引用） |
| RFC 9580 | OpenPGP | 新版 OpenPGP 格式 |
| RFC 8551 | S/MIME 4.0 | S/MIME 消息规范 |
| RFC 8291 | Web Push Encryption | Web Push 负载加密 |
| W3C WebAuthn | Passkey | UUMail README 提及的 WebAuthn 无密码登录 |

## UUMail README 中出现的 RFC 速查

下表按 UUMail README 的原文列举，便于对照：

| 编号 | UUMail README 中的用途 |
|---|---|
| RFC 8621 | 邮件 JMAP |
| RFC 9661 | Sieve 脚本 JMAP |
| RFC 8887 | WebSocket |
| RFC 9404 | Blob 管理 |
| RFC 9425 | 配额 |
| RFC 3501 | IMAP4rev1 |
| RFC 9051 | IMAP4rev2 |
| RFC 5804 | ManageSieve |
| RFC 1939 | POP3 |
| RFC 2595 | STLS |
| RFC 5034 | SASL |
| RFC 2449 | POP3 扩展 |
| RFC 7489 | DMARC |
| RFC 6376 | DKIMv1 |
| RFC 7208 | SPF |
| RFC 8617 | ARC |
| RFC 6698 | DANE |
| RFC 8461 | MTA-STS |
| RFC 8460 | SMTP TLS 报告 |
| RFC 4791 | CalDAV |
| RFC 6638 | CalDAV 日程安排 |
| RFC 6352 | CardDAV |
| RFC 4918 | WebDAV |
| RFC 3744 | WebDAV ACL |
| RFC 9670 | JMAP 共享 |
| RFC 9610 | 通讯录 JMAP |
| RFC 8555 | ACME |
| RFC 8098 | MDN |
| RFC 9007 | JMAP MDN |
| RFC 7953 | VAVAILABILITY / 日历可用性 |
| RFC 9980 | OpenPGP 后量子 |
| RFC 9936 | S/MIME 后量子 |
| RFC 9580 | OpenPGP v4/v6 密钥与算法 |
| RFC 9788 | 邮件头保护 |

## 如何持续跟进

- **IETF Datatracker**：<https://datatracker.ietf.org/>；
- **JMAP 工作组**：<https://datatracker.ietf.org/wg/jmap/documents/>；
- **jmap.io 规范索引**：<https://jmap.io/spec>；
- **RFC Editor**：<https://www.rfc-editor.org/>；
- **IANA 注册表**：协议参数、能力 URN、Sieve 扩展等；
- **UUMail CHANGELOG**：<https://github.com/LeisureLinux/UUMail-Server/blob/main/CHANGELOG.md>。

协议标准不是静止的。UUMail CHANGELOG 中大量条目正是「RFC 能力落地到真实客户端」时暴露的边界问题。

## 小结

RFC 地图可以简化为五层：

1. **格式层**：RFC 5322、MIME、iCalendar、vCard、JSContact；
2. **传输/接入层**：SMTP、POP3、IMAP、JMAP、Exchange；
3. **安全层**：TLS、STARTTLS、SPF/DKIM/DMARC/ARC、DANE/MTA-STS；
4. **协同层**：CalDAV、CardDAV、WebDAV、JMAP Sharing；
5. **运维层**：ACME、ManageSieve、autoconfig/autodiscover、日志与报告。

接下来进入附录。
