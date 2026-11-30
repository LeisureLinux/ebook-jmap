# 附录 C：邮件产品名录（历史与现代） {.unnumbered}

> 本附录按角色分类，列出邮件史上值得记住的开源与商业产品。目的是让读者在读到「MTA」「milter」「贝叶斯过滤」这些词时，能对应到真实产品。以 Wikipedia 通行条目与项目官网为准；标注「已退役」的产品仍常见于遗留系统。

## C.1 MUA：邮件用户代理（客户端）

### 图形化客户端

| 产品 | 作者/公司 | 年代 | 协议/特点 | 状态 |
|---|---|---|---|---|
| Outlook Express | Microsoft | 1997–2006 | POP3/IMAP/SMTP，随 IE/Windows 分发 | 退役，被 Windows Mail / Outlook 取代 |
| The Bat! | Ritlabs | 1996– | POP3/IMAP/SMTP，强大规则与多账户 | 活跃（商业） |
| Foxmail | 张小龙 / 腾讯 | 1997– | 中文用户经典客户端，多邮箱聚合 | 活跃（腾讯） |
| Pegasus Mail | David Harris | 1990– | DOS/Windows 老牌客户端，轻量 | 活跃/维护 |
| Eudora | Qualcomm | 1988–2006 | 早期 Mac/Win 图形客户端 | 退役，开源化未成功 |
| Netscape Mail / Communicator | Netscape | 1994–2000s | 早期图形邮件 | 退役 |
| Thunderbird | Mozilla Foundation | 2004– | IMAP/POP3/SMTP，autoconfig，OpenPGP | 活跃（开源） |
| Microsoft Outlook | Microsoft | 1997– | Exchange MAPI/EWS/Graph、IMAP/POP3 | 活跃（商业） |
| Apple Mail | Apple | 2001– | macOS/iOS，IMAP/EAS/EWS→Graph | 活跃 |
| K-9 Mail / Thunderbird Android | 开源社区 | 2008– | Android IMAP/POP3、OpenPGP | 活跃（开源） |
| Evolution | GNOME | 2000– | Linux 邮件/日历，Exchange 支持 | 活跃（开源） |
| GEOS / Claris Emailer 等 | 各家 | 1990s | 早期 Mac 客户端 | 退役 |

### 终端客户端

| 产品 | 说明 |
|---|---|
| `mail` / `Mail` | Unix 最古老的命令行邮件程序 |
| `elm` | 1980s–90s 全屏终端客户端 |
| `pine` / `alpine` | University of Washington 开发，易用的终端客户端 |
| `mutt` | 高度可定制，密钥绑定，邮件列表文化常用 |
| `neomutt` | mutt 的现代 fork |
| Emacs Gnus / vm / rmail | Emacs 生态的邮件与新闻阅读器 |

## C.2 MTA：邮件传输代理（服务器到服务器）

| 产品 | 作者/组织 | 年代 | 许可 | 说明 |
|---|---|---|---|---|
| sendmail | Eric Allman | 1983– | 开源 | 最经典的 Unix MTA，配置语言 `sendmail.cf` 出了名复杂 |
| Postfix | Wietse Venema | 1997– | 开源 | 安全、模块化，事实上的 Linux 默认 MTA |
| Exim | Philip Hazel | 1995– | 开源 | Debian 默认，配置灵活 |
| qmail | Daniel J. Bernstein | 1997– | 开源 | 安全设计著名，作者与 DJB 生态，多年未更新 |
| Microsoft Exchange | Microsoft | 1996– | 商业 | 协同平台，包含 MTA 角色；本地版与 Exchange Online |
| Lotus Domino / Notes | IBM/HCL | 1989– | 商业 | NRPC 协议，协同与邮件一体 |
| Novell GroupWise | Novell/Micro Focus | 1980s– | 商业 | 企业协同套件 |
| Zimbra | Zimbra / Synacor | 2005– | 开源+商业 | 邮件+协作套件，内置 Postfix/ClamAV/SpamAssassin |
| Cyrus IMAP | Carnegie Mellon / Fastmail | 1990s– | 开源 | 严格说是 MRA/邮箱服务器，Fastmail 与 JMAP 的重要实现 |
| Courier Mail Server | Sam Varshavchik | 1990s– | 开源 | 早期 Linux 邮件套件 |
| UUMail / Stalwart | Stalwart Labs / LeisureLinux | 2022– | AGPL / 商业 | Rust 单二进制全栈服务器，内置 MTA 与多协议 |
| CommuniGate Pro | CommuniGate Systems | 1990s– | 商业 | 多协议企业邮件服务器 |

## C.3 MSA：邮件提交代理

MSA 常与 MTA 同进程，单独产品较少；以下产品在「用户提交」环节扮演角色：

| 产品 | 说明 |
|---|---|
| Postfix `submission` 端口 | 在 `master.cf` 里以 587 端口监听，启用 SASL 与 TLS，充当 MSA |
| sendmail | 早期直接用 25 端口提交，后来支持 587 |
| Exchange Front End / CAS | 接收客户端提交并转交 Hub Transport |
| Dovecot Submission | Dovecot 3 自带的 SMTP 提交代理（轻量 MSA） |
| UUMail / Stalwart | 同一进程内区分 587 提交与 25 中继 |
| Gmail SMTP / 云中继 | 用户提交给云服务商，再由后者中继 |

> 历史上 MSA 与 MTA 的拆分由 RFC 2476 / 4409 / 6409 推动，主要目的是把「用户提交」与「服务器中继」的策略分开。

## C.4 MDA / MRA：投递与检索

| 产品 | 说明 |
|---|---|
| procmail | 经典本地 MDA，用 `.procmailrc` 过滤，历史悠久但已停更 |
| maildrop | Courier 生态的 MDA，支持过滤 |
| Dovecot | 主流 IMAP/POP3 服务器，也提供 LMTP 投递与 Pigeonhole Sieve |
| Cyrus IMAP | 高性能邮箱服务器，Fastmail 使用并贡献 JMAP |
| Courier-IMAP | 早期开源 IMAP 服务器 |
| UW IMAP | University of Washington 的 IMAP 实现，许多发行版曾用 |
| Zimbra / iRedMail / Mailcow | 邮件套件，整合 MTA + MDA + MRA + Webmail |

## C.5 Antivirus：邮件防病毒

| 产品 | 公司/组织 | 许可 | 说明 |
|---|---|---|---|
| ClamAV | Cisco/Talos | 开源 | 最著名的开源防病毒引擎，邮件网关标配；`clamd` 守护进程 |
| Sophos Anti-Virus | Sophos | 商业 | 邮件与端点防病毒 |
| Kaspersky Secure Mail Gateway | Kaspersky | 商业 | 邮件网关防病毒/反垃圾 |
| Trend Micro ScanMail | Trend Micro | 商业 | Exchange/ Domino 防病毒 |
| McAfee / Trellix Email Security | Trellix | 商业 | 邮件安全网关 |
| Symantec / Broadcom | Broadcom | 商业 | 邮件防病毒 + DLP + 网关 |
| AVG / Avast / Avira | 各家 | 商业/免费 | 端点为主，部分有邮件网关版本 |
| F-Prot Antivirus | F-PROT | 商业 | 早期 Unix 邮件网关常用 |

**对接方式**：Milter（clamav-milter）、Amavisd-new 串联、ICAP、SMTP 代理、云 API。详见第 9 章。

## C.6 Antispam：反垃圾邮件

| 产品 | 作者/组织 | 许可 | 说明 |
|---|---|---|---|
| SpamAssassin | Apache Software Foundation | 开源 | 规则+贝叶斯+DNSBL 的经典反垃圾框架，Perl 编写 |
| Rspamd | Rspamd 项目 | 开源 | 现代高性能反垃圾系统，Lua 规则，正则/统计/信誉，UUMail/Stalwart 可集成生态常用 |
| SpamBayes | 开源社区 | 开源 | Python 贝叶斯过滤器 |
| bogofilter | 开源社区 | 开源 | 快速贝叶斯过滤器 |
| CRM114 | 开源社区 | 开源 | 统计学习分类器 |
| Pyzor | 开源社区 | 开源 | 基于摘要的协同过滤（UUMail 内置） |
| Greylisting（灰名单） | 概念/多种实现 | 开源 | 临时拒收未知发件人，合法 MTA 会重试 |
| DNSBL / RBL | Spamhaus、SURBL 等 | 服务 | 实时黑名单，按 IP/域名查询 |
| Symantec Brightmail | Symantec/Broadcom | 商业 | 早期反垃圾引擎品牌，后并入 Messaging Gateway |
| Cisco IronPort / SenderBase | Cisco | 商业 | 发件人信誉与网关反垃圾 |
| Proofpoint / Mimecast | 各家 | 商业 | 云邮件安全与反垃圾 |

## C.7 Milter：邮件过滤接口

Milter（Mail Filter）是 Sendmail 引入的协议，Postfix 等 MTA 也支持，允许外部程序在 SMTP 会话过程中检查/修改邮件。

| 产品/框架 | 说明 |
|---|---|
| libmilter | Sendmail 官方 Milter API |
| clamav-milter | 把 ClamAV 扫描接入 MTA（UUMail 提供 milter 集成点） |
| spamass-milter | 把 SpamAssassin 接入 MTA |
| milter-greylist | 灰名单 Milter |
| milter-regex | 正则过滤 Milter |
| OpenDKIM | DKIM 签名/验证 Milter，最常见的 DKIM 实现之一 |
| OpenSPF / spf-milter | SPF 检查 Milter |
| Amavisd-new | 严格说是内容扫描框架，常通过 Milter 或 SMTP 代理串联 AV/反垃圾 |
| Rspamd Milter | Rspamd 可作为 Milter 接入 |

## C.8 其它值得记住的名字

| 名称 | 类别 | 说明 |
|---|---|---|
| eDiscovery | 合规能力 | 法律发现：对全员邮箱做搜索、采集、审查、导出；Exchange/Purview 有内置功能 |
| Veritas Enterprise Vault | 归档 | 企业邮件归档与合规存储产品（Veritas 被 Symantec 收购后几经易手） |
| Symantec Enterprise Vault | 归档 | 同上，曾是企业邮件归档的事实标准 |
| Mailman | 邮件列表 | GNU 邮件列表管理器，开源社区标准 |
| Mailchimp | EDM | 营销邮件与自动化平台 |
| OpenPGP / GnuPG | 加密 | 端到端加密标准与实现 |
| S/MIME | 加密 | 基于 PKI 的邮件签名/加密标准 |

> 注：Veritas Enterprise Vault 历史上的所有权几经变化（Veritas → Symantec → 再次独立），这里按通行称呼列出。

## C.9 分类速查

```text
MUA:  Outlook Express, The Bat!, Foxmail, Pegasus, Eudora,
      Thunderbird, Outlook, Apple Mail, K-9, mutt, pine, alpine
MTA:  sendmail, Postfix, Exim, qmail, Exchange, Domino, Zimbra,
      Cyrus IMAP, UUMail/Stalwart
MSA:  Postfix submission(587), Dovecot Submission, Exchange CAS
MDA:  procmail, maildrop, Dovecot LMTP, Cyrus
MRA:  Dovecot, Cyrus IMAP, Courier-IMAP, UW IMAP
AV:   ClamAV, Sophos, Kaspersky, Trend Micro, Symantec/Broadcom
AS:   SpamAssassin, Rspamd, bogofilter, Pyzor, DNSBL, Brightmail, IronPort
Milter: libmilter, clamav-milter, spamass-milter, OpenDKIM,
        milter-greylist, Rspamd
```
