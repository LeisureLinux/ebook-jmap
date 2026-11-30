# 附录 D：Debian 邮件软件包名录（按功能分类） {.unnumbered}

> 本附录整理自本机 Debian GNU/Linux 的 `apt list '~smail'` 输出（375 个去重包名），按邮件功能分类，并标注**近 5 年是否仍有更新**。判断依据是 Debian stable 中的版本号与上游发布节奏：版本号带 2021–2026 年份、或主版本明显较新的，视为活跃；上游多年未发新版但仍在发行版中维护的，单独标注「上游停滞」。这里列的是**类别代表**，不是 375 个包的逐条流水账。

## D.1 MTA：邮件传输代理 {.unnumbered}

| 软件包 | 版本（本机 stable） | 状态 | 说明 |
|---|---|---|---|
| `exim4` / `exim4-daemon-light` / `exim4-daemon-heavy` | 4.100.1 | 活跃 | Debian 默认 MTA，配置语言强大；`heavy` 版含 LDAP/SQL/SASL 等 |
| `postfix` | 3.10.13 | 活跃 | 最流行的 Linux MTA；配套 `postfix-ldap/mysql/pgsql/sqlite/pcre/lmdb/mongodb` 等后端模块 |
| `sendmail-bin` / `sendmail-base` / `sendmail-cf` | 8.18.1 | 活跃 | 老牌 MTA，仍在维护；`sendmail-cf` 是经典配置生成器 |
| `opensmtpd` | 7.6.0p1 | 活跃 | OpenBSD 团队的简洁安全 MTA，配置语法极为友好；配套 `opensmtpd-filter-dkimsign`、`opensmtpd-table-*` |
| `courier-mta` | 1.4.1 | 维护中 | Courier 套件 MTA，与 `courier-imap/pop/authlib` 配套 |
| `chasquid` | 1.15.0 | 活跃 | Go 编写的现代 SMTP 服务器，内置 DKIM/SPF/DMARC |
| `nullmailer` | 2.2 | 活跃 | 轻量级 relay-only MTA，适合「本机应用发信→转发到上游」 |
| `qpsmtpd` | 0.94 | 维护中 | Perl 可扩展 SMTP 服务器，插件体系 |
| `dma` | 0.13 | 维护中 | DragonFly Mail Agent，极简 MTA |
| `ssmtp` | 2.64 | 上游停滞 | 曾是最简单的 relay-only MTA，多年未更新；新系统建议 `msmtp` 或 `nullmailer` |
| `esmtp` / `esmtp-run` | 1.2 | 上游停滞 | 同上，历史上的轻量提交代理 |
| `msmtp` / `msmtp-mta` | 1.8.28 | 活跃 | SMTP 客户端，常作本地 MTA 的 relay 前端（见 D.2） |
| `uumail` | — | 活跃 | 本书主角，Debian 源中已收录 |

**Exim4 专项说明**：Exim 是 Debian 的默认 MTA，配置集中在 `/etc/exim4/`，`update-exim4.conf.conf` 把宏展开成 `exim4.conf`。`exim4-daemon-heavy` 比 light 版多出 LDAP、SQL、SASL、内容扫描等接口，企业场景常用。`eximon4` 是配套的队列监控 GUI。

## D.2 MSA / 提交与中继客户端 {.unnumbered}

| 软件包 | 状态 | 说明 |
|---|---|---|
| `msmtp` / `msmtp-mta` | 活跃 | 从本机向 MSA 提交邮件，支持 TLS 与多账户；`msmtp-mta` 提供 `/usr/sbin/sendmail` 兼容 |
| `nullmailer` | 活跃 | 只转发不本地投递，适合容器/应用服务器 |
| `ssmtp` | 上游停滞 | 老牌轻量提交工具 |
| `esmtp` | 上游停滞 | 同上 |
| `sendemail` | 活跃 | Perl 命令行发信工具，支持 TLS/AUTH，脚本里常用 |
| `swaks` | 活跃 | SMTP 事务测试工具（Swiss Army Knife for SMTP），排查 25/587/465 与认证问题必备 |
| `checkpw` | 维护中 | 小型 POP/IMAP 认证转发守护进程 |

## D.3 MRA：IMAP / POP3 服务端 {.unnumbered}

| 软件包 | 版本 | 状态 | 说明 |
|---|---|---|---|
| `dovecot-core` / `dovecot-imapd` / `dovecot-pop3d` | 2.4.1 | 活跃 | Linux 上最主流的 IMAP/POP3 服务器；模块化包：`dovecot-lmtpd`、`dovecot-sieve`、`dovecot-managesieved`、`dovecot-submissiond`（MSA）、`dovecot-fts-xapian`（全文搜索）、`dovecot-solr`、`dovecot-ldap/mysql/pgsql/sqlite`、`dovecot-gssapi` |
| `cyrus-imapd` / `cyrus-pop3d` / `cyrus-caldav` / `cyrus-murder` / `cyrus-replication` | 3.12.3 | 活跃 | 高性能邮箱服务器，Fastmail 使用并贡献 JMAP；`cyrus-murder` 是集群前端 |
| `courier-imap` / `courier-pop` / `courier-authlib` | 1.4.1 | 维护中 | Courier 套件的 IMAP/POP3 |
| `popa3d` | — | 维护中 | DJB 风格的微型 POP3 服务器 |
| `solid-pop3d` | — | 停滞/维护中 | 支持虚拟域的 POP3 服务器 |
| `perdition` | — | 维护中 | IMAP/POP3 代理，可把不同域名路由到不同后端 |
| `imapproxy` | — | 维护中 | IMAP 连接代理，减少后端连接数 |
| `sogo` / `sogo-activesync` | 5.12.1 | 活跃 | 协作服务器，提供 Webmail、CalDAV、CardDAV 与 ActiveSync 兼容 |

## D.4 MDA / 本地投递与过滤 {.unnumbered}

| 软件包 | 状态 | 说明 |
|---|---|---|
| `procmail` / `procmail-lib` | 上游停滞 | 经典本地 MDA，`.procmailrc` 规则语言；已有多年无上游发布，但仍被广泛使用 |
| `maildrop` | 活跃 | Courier 生态的 MDA，支持过滤与配额 |
| `sensible-mda` | 维护中 | Debian 的「合理默认 MDA」选择工具 |
| `mailutils-mda` / `mailutils` | 活跃 | GNU Mailutils 套件，含 `mail`、`imap4d`、`pop3d`、MDA 等 |
| `dot-forward` | 维护中 | qmail 风格 `.forward` 支持 |
| `fastforward` | 维护中 | 从别名文件生成 sendmail/postfix 映射 |
| `vacation` | 维护中 | 经典自动回复程序（Sieve `vacation` 之前的方式） |
| `grepmail` / `mboxgrep` / `mairix` | 维护中 | mbox/Maildir 搜索与归档工具 |
| `maildirsync` / `larch` / `imapcopy` | 维护中 | 邮箱迁移与同步工具 |

## D.5 反垃圾邮件（Antispam） {.unnumbered}

| 软件包 | 版本 | 状态 | 说明 |
|---|---|---|---|
| `spamassassin` / `spamd` / `spamc` / `sa-compile` | 4.0.1 | 活跃 | 规则+贝叶斯+DNSBL 的经典框架，2025 年发布 4.0 |
| `rspamd` | 3.12.1 | 活跃 | 现代高性能反垃圾系统，Lua 规则，正则/统计/信誉，速度快 |
| `bogofilter` / `bogofilter-bdb/sqlite/tokyocabinet` | 1.2.5 | 维护中 | 经典贝叶斯过滤器 |
| `crm114` | 20100106 | 上游停滞 | 统计学习分类器，版本年份即 2010 |
| `pyzor` | 1.1.2 | 维护中 | 基于摘要的协同过滤，UUMail 内置同类能力 |
| `razor` | 2.85 | 维护中 | 分布式垃圾签名网络客户端 |
| `bsfilter` | 1.0.20rc6 | 维护中 | Bayesian 过滤器的另一实现 |
| `greylistd` / `postgrey` / `sqlgrey` / `milter-greylist` | — | 活跃/维护中 | 多种灰名单实现 |
| `policyd-weight` / `policyd-rate-limit` / `postfwd` | — | 活跃/维护中 | Postfix 策略服务器：按权重、频率、规则限流 |
| `spampd` / `clamassassin` | — | 维护中 | SMTP 代理式扫描器 |
| `fuzzyocr` | — | 维护中 | 图像垃圾邮件（OCR）检测 |

## D.6 邮件认证与 DKIM/SPF/DMARC（Milter 与策略） {.unnumbered}

| 软件包 | 状态 | 说明 |
|---|---|---|
| `opendkim` / `opendkim-tools` | 活跃 | 最常见的 DKIM 签名/验证 Milter；工具含密钥生成与管理 |
| `opendmarc` | 活跃 | DMARC 验证与报告 |
| `dkimpy-milter` | 活跃 | Python 实现的 DKIM Milter |
| `pyspf-milter` | 活跃 | Python SPF Milter |
| `dkim-rotate` | 维护中 | DKIM 密钥轮换工具 |
| `spfquery` / `spf-tools-perl` / `spf-tools-python` | 维护中 | SPF 查询与测试工具 |
| `postsrsd` | 活跃 | SRS（Sender Rewriting Scheme），转发时改写信封发件人以保持 SPF 通过 |
| `srs` | 维护中 | 另一 SRS 实现 |
| `postfix-policyd-spf-perl` / `postfix-policyd-spf-python` | 活跃 | Postfix 的 SPF 策略服务 |
| `postfix-mta-sts-resolver` | 活跃 | MTA-STS 策略解析，配合 DANE/TLS 强制 |
| `mtpolicyd` / `hapolicy` | 维护中 | 策略守护进程 |

## D.7 防病毒与内容扫描对接 {.unnumbered}

| 软件包 | 状态 | 说明 |
|---|---|---|
| `amavisd-new` | 活跃 | 内容扫描框架，串联 ClamAV + SpamAssassin，常通过 Milter 或 SMTP 代理接入 |
| `amavisd-milter` | 活跃 | 把 amavisd-new 接到 Milter 接口 |
| `clamsmtp` | 维护中 | ClamAV 的 SMTP 扫描代理 |
| `claws-mail-clamd-plugin` | 活跃 | Claws Mail 的 ClamAV 插件 |
| `altermime` | 活跃 | 修改 MIME 内容（加免责声明、剥离附件），常用于出站策略 |
| `mimedefang` | 活跃 | Perl 邮件过滤框架，可调用 AV/自定义逻辑 |
| `proxsmtp` | 维护中 | SMTP 代理式过滤框架 |
| `milter-greylist` | 活跃 | 灰名单 Milter（也列在 D.5） |
| `spamass-milter` | 活跃 | SpamAssassin 的 Milter 接口 |

## D.8 MUA：图形化与终端客户端 {.unnumbered}

| 软件包 | 版本 | 状态 | 说明 |
|---|---|---|---|
| `thunderbird` | 153.x ESR | 活跃 | Mozilla 客户端，autoconfig/OpenPGP |
| `kmail` | 24.12.3 | 活跃 | KDE PIM 邮件组件，配合 `akonadi-import-wizard` |
| `geary` | 46.0 | 活跃 | GNOME 轻量邮件客户端 |
| `claws-mail` + 大量插件 | 4.4.0 | 活跃 | 轻量 GTK 客户端，插件极多（PGP/SMIME/SpamAssassin/ManageSieve/日历等） |
| `alpine` | 2.26 | 活跃 | pine 的现代版，终端客户端 |
| `mutt` | 2.2.13 | 活跃 | 终端邮件客户端，密钥驱动 |
| `neomutt` | 20260616 | 活跃 | mutt 的现代 fork，日期版本号体现高频发布 |
| `astroid` | 20240629 | 活跃 | 基于 notmuch 的 GTK 客户端 |
| `alot` | 0.11 | 维护中 | 基于 notmuch 的终端客户端 |
| `meli` | 0.8.11 | 活跃 | Rust 编写的终端邮件客户端 |
| `sylpheed` | — | 维护中 | 经典轻量 GTK 客户端 |
| `bsd-mailx` / `s-nail` / `mailutils` | — | 活跃 | 命令行 `mail` 的现代实现 |
| `nmh` | — | 维护中 | MH 消息系统 |
| `biff` / `gnubiff` / `mailnag` / `birdtray` | — | 活跃/维护中 | 新邮件通知工具 |
| `abook` / `lbdb` / `bbdb3` | — | 维护中 | 地址簿与邮箱查询 |

## D.9 基于 Maildir/标签的现代化邮件工具 {.unnumbered}

这一类体现了 Unix 哲学：「邮件是文件，让工具组合」。

| 软件包 | 版本 | 状态 | 说明 |
|---|---|---|---|
| `notmuch` / `notmuch-mutt` / `notmuch-vim` / `notmuch-git` | 0.40 | 活跃 | 基于 Xapian 的快速邮件索引与标签系统，不依赖文件夹 |
| `lei` | 1.9.0 | 活跃 | public-inbox 的邮件搜索/归档 CLI |
| `public-inbox` | 1.9.0 | 活跃 | 邮件归档与 NNTP/IMAP 网关，开源项目邮件列表存档常用 |
| `maildir-utils` (mu) / `mu-cite` | — | 活跃 | Maildir 索引与搜索工具 |
| `mbsync` (来自 `isync`) / `offlineimap3` / `getmail6` / `fetchmail` | — | 活跃 | 从远端 IMAP/POP3 抓取邮件到本地 Maildir |
| `mutt-wizard` / `lieer` / `gmailieer` / `muchsync` | — | 活跃 | 围绕 notmuch/Maildir 的自动化工作流 |
| `sup-mail` / `meli` | — | 活跃/维护中 | 标签式邮件客户端 |

## D.10 邮件列表与归档 {.unnumbered}

| 软件包 | 版本 | 状态 | 说明 |
|---|---|---|---|
| `mailman3` / `mailman3-full` | 3.3.10 | 活跃 | GNU 邮件列表管理器现代版（Python 3） |
| `sympa` | — | 活跃 | 开源邮件列表管理器，Web 界面与 LDAP 支持 |
| `mlmmj` / `mlmmj-php-web` | — | 活跃 | 轻量邮件列表管理器 |
| `smartlist` | — | 上游停滞 | procmail 驱动的早期列表软件 |
| `mhonarc` | — | 维护中 | 邮件列表归档为 HTML |
| `schleuder` / `schleuder-cli` | — | 活跃 | 加密邮件列表（OpenPGP） |

## D.11 工具与实用程序 {.unnumbered}

| 软件包 | 说明 |
|---|---|
| `swaks` | SMTP 事务测试瑞士军刀 |
| `mailutils` / `mailutils-mda` / `mailutils-mh` | GNU 邮件工具集 |
| `mailscripts` / `elpa-mailscripts` / `elpa-notmuch` | Emacs 邮件脚本生态 |
| `sendemail` | 命令行发信（TLS/AUTH） |
| `hashcash` | 反垃圾工作量证明工具 |
| `urlscan` | 从邮件中提取 URL（安全分析常用） |
| `altermime` / `mime-construct` / `mpack` / `ripmime` | MIME 构造与拆解 |
| `mailcheck` / `biff` / `gnubiff` | 新邮件提醒 |
| `grepmail` / `mboxgrep` | 邮件全文搜索 |
| `email-reminder` / `rss2email` | 提醒与 RSS 转邮件 |
| `c-sig` / `t-prot` / `fullquottel` | 签名与引用清理 |

## D.12 上游停滞但仍常见的包 {.unnumbered}

| 软件包 | 说明 |
|---|---|
| `ssmtp`、`esmtp` | 老牌轻量 MTA，已被 `msmtp`/`nullmailer` 取代 |
| `procmail` | 经典 MDA，规则语言仍在使用，但上游多年无新版本 |
| `crm114` | 统计分类器，版本号停留在 2010 |
| `biff`、`compface` | 早期 Unix 邮件通知与面部图标工具 |
| `solid-pop3d`、`pop3browser` | 老一代 POP3 工具 |
| `smartlist` | 早期邮件列表软件 |

> 说明：这些包在 Debian stable 中依然存在（有的只是被其它包依赖），但上游开发活跃度低。新部署不建议作为首选。

## D.13 说明与免责声明 {.unnumbered}

- 本附录基于**本机 Debian 软件源**中 `apt list '~smail'` 的结果整理，包名与版本会随发行版与架构变化；
- 「活跃 / 上游停滞」是根据版本号与公开发布节奏做的粗略判断，不是官方支持状态；
- 同一软件常有多个包（如 `dovecot-core` + `dovecot-imapd` + `dovecot-sieve`），表中按套件归类；
- 这里列出的只是**类别代表**；完整的 375 个包名还包括大量 `-dev`、`-doc`、语言绑定与插件，可按函数名自行探索。
