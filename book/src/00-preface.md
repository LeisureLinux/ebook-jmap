# 前言 {.unnumbered}

## 一本「把邮件协议串起来」的书

电子邮件是互联网上最古老、最成功、也最被误解的应用之一。它诞生于 ARPANET 的实验室文化，成长于 Unix 的小型机和拨号网络时代，在 Windows 95 与 Outlook Express 年代进入千家万户，又在 iPhone、Gmail、Exchange Online 和企业云盘中不断被重新发明。

今天，一个看起来只是「发封邮件」的动作，背后可能同时涉及：

- SMTP 提交与中继；
- SPF/DKIM/DMARC/ARC 身份验证；
- IMAP 或 POP3 收信，或 JMAP 批处理同步；
- Exchange Autodiscover、MAPI over HTTP、EWS、ActiveSync；
- CalDAV/CardDAV/WebDAV 协同数据；
- OAuth 2.0 / OIDC、Passkey、应用专用密码；
- 云服务商的 25 端口封锁与 465/587/API 中继；
- DNS 中的 MX、SPF、DKIM、DMARC、TLSA、SRV、CNAME 记录。

面对这样的复杂性，很多人的学习路径是碎片化的：查一次「25 端口被封怎么办」，查一次「Thunderbird 自动配置 XML 怎么写」，查一次「JMAP 和 IMAP 有什么区别」。这些知识单独看都对，但放在一起往往彼此矛盾，因为它们是不同时代、不同生态对同一个问题给出的不同答案。

本书想做的，就是把这些碎片串成一条时间线和一个坐标系。

## 为什么以 JMAP 为主线

JMAP（JSON Meta Application Protocol）常被简单描述为「IMAP 的替代品」。这个说法不算错，但太浅了。JMAP 真正的意义在于，它第一次用一套统一的、面向 Web 与移动互联网的设计范式，去描述邮件、日历、通讯录、文件、Sieve 脚本等数据：

- 用 **HTTPS + JSON** 替代专有文本协议；
- 用 **方法调用批处理** 替代命令—响应式的往返；
- 用 **state 令牌 + /changes** 实现增量同步；
- 用 **push / WebSocket / SSE** 替代长连接轮询；
- 用 **capability URI** 做协议能力协商；
- 用统一的数据模型处理 Mail、Contacts、Calendar、FileNode 与 Sieve。

因此，JMAP 不只是一个新协议，它是一张地图的终点——理解了 MTA/MSA/MUA 的分工、SMTP/IMAP 的局限、Exchange 与移动客户端的历史包袱，才能真正理解 JMAP 为什么这样设计。

## UUMail 作为贯穿案例

本书大量引用 [UUMail-Server](https://github.com/LeisureLinux/UUMail-Server) 的 README 材料。UUMail（悠邮）是从 Stalwart 社区版 fork 而来的单二进制全栈邮件服务器，纯 AGPL-3.0 授权。它在一个可执行文件里同时提供：

- SMTP、IMAP4rev2/IMAP4rev1、POP3、JMAP；
- Microsoft Exchange 协议族：MAPI over HTTP、EWS、EAS 14.1/16.1、Autodiscover；
- CalDAV、CardDAV、WebDAV；
- SPF/DKIM/DMARC/ARC、DNSBL、贝叶斯过滤、灰名单；
- ACME TLS、OIDC/OAuth2/LDAP/Passkey/2FA；
- autoconfig、autodiscover、PACC 自动配置；
- RocksDB / PostgreSQL / MySQL / SQLite / FoundationDB / S3 等存储后端。

这种「把所有协议放在一个进程里」的设计，使 UUMail 成为观察邮件协议生态的绝佳样本：你可以在同一套账户、同一份邮箱数据上，看到 Outlook、Thunderbird、Apple Mail、Android 客户端和 JMAP 客户端分别如何访问它。

## 谁应该读这本书

- **运维工程师 / SysAdmin**：想理解邮件系统中各种协议、端口和角色的分工；
- **开发者**：要集成邮件发送、收件、自动发现或 JMAP API；
- **架构师**：评估 Exchange 迁移、云发信通道或自建邮件服务器；
- **安全工程师**：理解邮件身份校验、TLS 与国内网络环境的现实约束；
- **好奇的 Linux / Windows 老用户**：想知道从 UUCP、Foxmail、Outlook Express 到今天发生了什么。

## 本书结构

- **第 1 章** — 邮件系统的基本概念与演化史：MTA/MSA/MDA/MRA/MUA、UUCP、Unix→Windows→移动端、邮件文化；
- **第 2 章** — 传统协议：SMTP、POP3、IMAP 与 STARTTLS；
- **第 3 章** — 微软协议族：Exchange 完整图景；
- **第 4 章** — 苹果与安卓生态；
- **第 5 章** — 云端发信与现实世界：Cloudflare、Resend 与国内云；
- **第 6 章** — 自动发现与自动配置：autoconfig / autodiscover / SRV；
- **第 7 章** — JMAP 完整介绍；
- **第 8 章** — 相关 RFC 简要指南；
- **第 9 章** — 企业安全能力版图：JMAP 之外的全栈组件（SEG、EDM、邮件列表、DLP、防病毒对接、IRM/RMS）；
- **第 10 章** — Sieve 邮件过滤语言：RFC 5228、扩展体系、ManageSieve 与 JMAP Sieve；
- **第 11 章** — 反垃圾邮件机制深入：Rspamd、DNSBL、信誉、灰名单、限流与 UUMail 的对接；
- **附录 A / B / C / D** — 缩略词汇总、参考材料、邮件产品名录、Debian 邮件软件包名录。

## 阅读建议

如果你只关心一个具体问题，可以直接跳到对应章节：

- 「国内服务器怎么发信」→ 第 5 章；
- 「Thunderbird / Outlook 怎么自动配置」→ 第 6 章；
- 「JMAP 到底是什么」→ 第 7 章；
- 「某个 RFC 编号是什么意思」→ 第 8 章与附录 B；
- 「企业还需要哪些安全与合规能力」→ 第 9 章；
- 「Sieve 规则怎么写、有哪些 RFC」→ 第 10 章；
- 「Rspamd/DNSBL/灰名单/限流怎么工作」→ 第 11 章；
- 「某个历史产品属于 MUA 还是 MTA」→ 附录 C；
- 「Debian 里有哪些邮件包、Exim4 怎么用」→ 附录 D。

如果你想建立完整认知，建议按章节顺序读。邮件协议的历史不是一堆漂泊的名词，它们之间有强烈的因果关系。

<div class="signature">

—— LeisureLinux

2026 年 11 月
