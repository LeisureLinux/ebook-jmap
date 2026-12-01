# 附录 C：邮件产品名录（历史与现代） {.unnumbered}

```{=latex}
\markboth{附录 C：邮件产品名录（历史与现代）}{附录 C：邮件产品名录（历史与现代）}
\renewcommand{\sectionmark}[1]{\markright{附录 C：邮件产品名录（历史与现代）}}
```

> 本附录按角色分类，列出邮件史上值得记住的开源与商业产品。目的是让读者在读到「MTA」「milter」「贝叶斯过滤」这些词时，能对应到真实产品。以 Wikipedia 通行条目与项目官网为准；标注「已退役」的产品仍常见于遗留系统。

## C.1 MUA：邮件用户代理（客户端） {.unnumbered}

### 图形化客户端 {.unnumbered}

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

### 终端客户端 {.unnumbered}

| 产品 | 说明 |
|---|---|
| `mail` / `Mail` | Unix 最古老的命令行邮件程序 |
| `elm` | 1980s–90s 全屏终端客户端 |
| `pine` / `alpine` | University of Washington 开发，易用的终端客户端 |
| `mutt` | 高度可定制，密钥绑定，邮件列表文化常用；开源，至今活跃 |
| `neomutt` | mutt 的现代 fork，合并大量补丁 |
| Emacs Gnus / vm / rmail | Emacs 生态的邮件与新闻阅读器 |
| `nmh` / `mh` | 早期 MH 消息处理系统，每条邮件一个文件与命令 |
| `mailx` / `bsd-mailx` / `s-nail` | Unix `mail` 的现代实现 |
| `alpine` | pine 的官方后续维护版本 |

### 邮件列表与 EDM（非 MUA，但与邮件文化密切相关） {.unnumbered}

| 产品 | 说明 |
|---|---|
| GNU Mailman 2 / 3 | 最著名的开源邮件列表管理器，Python 编写；订阅/退订/归档/审核；Mailman 3 为现代版本 |
| Majordomo | 早期 Perl 邮件列表管理器，Mailman 的前辈，已基本退役 |
| Listserv | 商业邮件列表软件（L-Soft），学术与机构用户多 |
| ezmlm | DJB 生态的邮件列表软件，与 qmail 配套 |
| Sympa | 开源邮件列表管理器，支持 Web 界面与 LDAP |
| Mailchimp | 商业 EDM/营销自动化平台（见第 9 章） |
| phpList | 开源电子通讯/营销邮件工具 |

这些产品与 MUA 的区别：MUA 面向「我读我的信」，邮件列表管理器面向「一群人订阅与讨论」。

## C.2 MTA：邮件传输代理（服务器到服务器） {.unnumbered}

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

## C.3 MSA：邮件提交代理 {.unnumbered}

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

## C.4 MDA / MRA：投递与检索 {.unnumbered}

| 产品 | 说明 |
|---|---|
| procmail | 经典本地 MDA，用 `.procmailrc` 过滤，历史悠久但已停更 |
| maildrop | Courier 生态的 MDA，支持过滤 |
| Dovecot | 主流 IMAP/POP3 服务器，也提供 LMTP 投递与 Pigeonhole Sieve |
| Cyrus IMAP | 高性能邮箱服务器，Fastmail 使用并贡献 JMAP |
| Courier-IMAP | 早期开源 IMAP 服务器 |
| UW IMAP | University of Washington 的 IMAP 实现，许多发行版曾用 |
| Zimbra / iRedMail / Mailcow | 邮件套件，整合 MTA + MDA + MRA + Webmail |

## C.5 Antivirus：邮件防病毒 {.unnumbered}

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

## C.6 Antispam：反垃圾邮件 {.unnumbered}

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

### C.6.1 DNSBL / RBL：黑名单数据源 {.unnumbered}

反垃圾系统大量依赖第三方维护的实时黑名单。这些数据源通过 DNS 查询，把 IP 或域名编码成反向查询名，返回特定状态码表示「已列出」。

| 数据源 | 组织 | 类型 | 说明 |
|---|---|---|---|
| Spamhaus SBL | Spamhaus（非营利） | IP | 恶意网络与发垃圾 IP 段 |
| Spamhaus XBL | Spamhaus | IP | 被入侵/被利用的机器 |
| Spamhaus PBL | Spamhaus | IP | 按策略不应直接发信的终端 IP（动态 IP/宽带） |
| Spamhaus ZEN | Spamhaus | IP | SBL+XBL+PBL+CSS 合并，最常用 |
| Spamhaus DBL | Spamhaus | 域名 | 低信誉域名（钓鱼/恶意/垃圾） |
| Spamhaus DROP/EDROP | Spamhaus | 网段 | 被劫持或全天候恶意的网段，适合防火墙层 |
| SURBL | SURBL 项目 | 域名/URI | 邮件正文里出现的垃圾/钓鱼域名 |
| URIBL | URIBL 项目 | 域名/URI | URI 信誉，商业使用需订阅 |
| SpamCop Blocking List | SpamCop | IP | 由用户举报驱动的垃圾源列表 |
| Barracuda BRBL | Barracuda | IP | 商业厂商维护，公开查询 |
| SORBS | SORBS | IP | 开放代理、动态 IP 等 |
| CBL (cbl.abuseat.org) | abuse.at | IP | 被僵尸网络控制的 IP |
| Invaluement | Invaluement | IP/域名 | 商业高质量列表 |
| SenderBase / Talos | Cisco | 信誉服务 | 发件人信誉，IronPort 生态使用 |
| 国内自建 RBL | 各机构 | IP/域名 | 企业内部可按本书姊妹篇方法自建私有 RBL |

> 使用注意：Spamhaus 公共镜像有 **Fair Use Policy**，免费额度面向中小组织非商业用途，大流量/商业场景需订阅 Datafeed；查询量过大或来自共享托管环境会被拒。配置时优先使用 ZEN 一次查询代替多个列表，减少 DNS 压力。

### C.6.2 商业 SEG 的格局 {.unnumbered}

| 产品 | 现状 |
|---|---|
| Symantec Messaging Gateway（原 Brightmail Gateway） | Broadcom，设备/虚拟/私有云 |
| Cisco Secure Email Gateway（原 IronPort ESA） | AsyncOS，设备/虚拟/云 |
| Proofpoint / Mimecast | 云邮件安全龙头 |
| Trend Micro / Sophos / Kaspersky / Trellix | 各有邮件网关产品线 |
| Blue Coat | 见 C.8 特殊说明 |
| 亚信安全 IMSA + DDEI | 见 C.10 国内厂商 |
| 奇安信 邮件威胁感知/检测系统 | 见 C.10 |

## C.7 Milter：邮件过滤接口 {.unnumbered}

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

## C.8 其它值得记住的名字 {.unnumbered}

| 名称 | 类别 | 说明 |
|---|---|---|
| eDiscovery | 合规能力 | 法律发现：对全员邮箱做搜索、采集、审查、导出；Exchange/Purview 有内置功能 |
| Veritas Enterprise Vault | 归档 | 企业邮件归档与合规存储产品（Veritas 被 Symantec 收购后几经易手） |
| Symantec Enterprise Vault | 归档 | 同上，曾是企业邮件归档的事实标准 |
| Mailman | 邮件列表 | GNU 邮件列表管理器，开源社区标准（见 C.1） |
| Mailchimp | EDM | 营销邮件与自动化平台（见 C.1） |
| Blue Coat DLP | DLP | 单设备 DLP，可配置为 SMTP MTA 处理邮件流；详见下方说明 |
| Blue Coat ProxySG | Web 网关 | 安全 Web 网关，非邮件网关，但 DLP 与之联动 |

**关于 Blue Coat（蓝色海岸）是否做邮件产品**：

Blue Coat Systems（前身为 CacheFlow，1996 年成立，2002 年改名）以 **ProxySG 安全 Web 网关**闻名，产品线包括 ProxySG、SSL Visibility、PacketShaper、MACH5、K9 Web Protection 等——**没有一款独立的邮件安全网关**。它确实有 **Blue Coat DLP** 设备，可对 SMTP 邮件、Webmail、HTTP/HTTPS、FTP 等做数据防泄露监控，并能配置成 SMTP MTA 处理邮件流；但这是 DLP 能力，不是反垃圾邮件网关。

2016 年 Symantec 以 46.5 亿美元收购 Blue Coat，Blue Coat CEO Greg Clark 出任 Symantec CEO；2019 年 Symantec 企业业务（含 Blue Coat 技术）被卖给 Broadcom。因此今天看到的「邮件安全 + Web 网关 + DLP」能力，很多是 Symantec/Broadcom 整合后的产物。

> 一句话：**Blue Coat 是 Web 网关与 DLP 厂商，不是传统邮件网关厂商；它和邮件的关系主要通过 DLP 与后来的 Symantec 整合产生。**
| OpenPGP / GnuPG | 加密 | 端到端加密标准与实现 |
| S/MIME | 加密 | 基于 PKI 的邮件签名/加密标准 |

> 注：Veritas Enterprise Vault 历史上的所有权几经变化（Veritas → Symantec → 再次独立），这里按通行称呼列出。

## C.9 国内厂商：邮件安全与相关产品 {.unnumbered}

国内安全厂商的邮件产品多以「邮件安全网关」「威胁感知」「邮件 DLP」形态出现，常与本地威胁情报、沙箱和等保/信创合规绑定。

| 厂商 | 产品 | 说明 |
|---|---|---|
| 亚信安全（AsiaInfo Security，688225） | IMSA 邮件安全网关 | 反垃圾、病毒过滤、内容过滤，常与 DDEI 联动形成三层防护 |
| 亚信安全 | DDEI 深度威胁邮件网关（信桅） | 定向攻击/APT 邮件防护，恶意附件检测、URL 分析、文件与 Web 沙箱、BEC/钓鱼防护、邮件归档 |
| 奇安信（Qi-AnXin，688561） | 邮件威胁感知系统 / 邮件威胁检测系统 | 多引擎附件检测、URL 信誉库、机器学习钓鱼识别、异常登录行为分析、SPF/DKIM/DMARC 仿冒分析，可与天眼系统联动 |
| 天融信（Topsec） | 邮件数据防泄漏系统 | 依托深度内容识别，提供邮件数据泄漏监测与防护；另有昆仑系列过滤网关、网络/终端 DLP |
| 宇信安（Cellopoint） | Cellopoint Secure Email Gateway | 台湾地区厂商，邮件安全网关，含 SRL 发件人信誉、灰名单、SPF、字典攻击防护、隔离区 |
| 360 / 腾讯 / 网易 | 企业邮箱安全能力 | 以邮箱服务形态提供反垃圾与安全技术，非独立网关产品 |

> 提示：国内厂商产品线更新较快，采购时应以官网最新资料为准；本表按公开资料整理，不构成推荐。

## C.10 分类速查 {.unnumbered}

```text
MUA:  Outlook Express, The Bat!, Foxmail, Pegasus, Eudora,
      Thunderbird, Outlook, Apple Mail, K-9, mutt, neomutt,
      pine/alpine, elm, Gnus, nmh, mailx
LIST: Mailman, Majordomo, Listserv, ezmlm, Sympa, Mailchimp, phpList
MTA:  sendmail, Postfix, Exim, qmail, Exchange, Domino, Zimbra,
      Cyrus IMAP, UUMail/Stalwart
MSA:  Postfix submission(587), Dovecot Submission, Exchange CAS
MDA:  procmail, maildrop, Dovecot LMTP, Cyrus
MRA:  Dovecot, Cyrus IMAP, Courier-IMAP, UW IMAP
AV:   ClamAV, Sophos, Kaspersky, Trend Micro, Symantec/Broadcom,
      天融信/奇安信多引擎检测
AS:   SpamAssassin, Rspamd, bogofilter, Pyzor, Brightmail, IronPort
DNSBL: Spamhaus SBL/XBL/PBL/ZEN/DBL/DROP, SURBL, URIBL,
       SpamCop, Barracuda, SORBS, CBL, SenderBase/Talos
SEG:  Symantec Messaging Gateway, Cisco Secure Email Gateway,
      Proofpoint, Mimecast, 亚信 IMSA/DDEI, 奇安信邮件威胁感知
DLP:  Symantec DLP, Blue Coat DLP, 天融信邮件 DLP, Purview
Milter: libmilter, clamav-milter, spamass-milter, OpenDKIM,
        milter-greylist, Rspamd
```
