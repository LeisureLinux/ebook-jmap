# 附录 B：参考材料 {.unnumbered}

```{=latex}
\markboth{附录 B：参考材料}{附录 B：参考材料}
\renewcommand{\sectionmark}[1]{\markright{附录 B：参考材料}}
```

> 本附录列出本书写作时使用与推荐的材料。链接以官方规范与项目文档为主，按主题分组。

## B.1 项目与背景 {.unnumbered}

- UUMail-Server README（本书贯穿案例）：<https://github.com/LeisureLinux/UUMail-Server#readme>
- UUMail Fork 说明与许可分析：<https://github.com/LeisureLinux/UUMail-Server/blob/main/UUMAIL-LICENSE-AND-FORK.md>
- UUMail CHANGELOG：<https://github.com/LeisureLinux/UUMail-Server/blob/main/CHANGELOG.md>
- 上游 Stalwart：<https://github.com/stalwartlabs/stalwart>
- 姊妹篇《邮件系统纵深加固》：<https://github.com/LeisureLinux/ebook-email-hardening>

## B.2 RFC 与 IETF 标准 {.unnumbered}

### 基础邮件 {.unnumbered}

- RFC 5321 — Simple Mail Transfer Protocol：<https://www.rfc-editor.org/rfc/rfc5321>
- RFC 5322 — Internet Message Format：<https://www.rfc-editor.org/rfc/rfc5322>
- RFC 5598 — Internet Mail Architecture：<https://www.rfc-editor.org/rfc/rfc5598>
- RFC 6409 — Message Submission for Mail：<https://www.rfc-editor.org/rfc/rfc6409>
- RFC 8314 — Cleartext Considered Obsolete（Implicit TLS）：<https://www.rfc-editor.org/rfc/rfc8314>

### POP3 / IMAP {.unnumbered}

- RFC 1939 — POP3：<https://www.rfc-editor.org/rfc/rfc1939>
- RFC 2449 — POP3 Extension Mechanism：<https://www.rfc-editor.org/rfc/rfc2449>
- RFC 2595 — Using TLS with IMAP/POP3/ACAP：<https://www.rfc-editor.org/rfc/rfc2595>
- RFC 5034 — POP3 SASL：<https://www.rfc-editor.org/rfc/rfc5034>
- RFC 3501 — IMAP4rev1：<https://www.rfc-editor.org/rfc/rfc3501>
- RFC 9051 — IMAP4rev2：<https://www.rfc-editor.org/rfc/rfc9051>
- RFC 7162 — CONDSTORE/QRESYNC：<https://www.rfc-editor.org/rfc/rfc7162>

### 身份与传输安全 {.unnumbered}

- RFC 7208 — SPF：<https://www.rfc-editor.org/rfc/rfc7208>
- RFC 6376 — DKIM：<https://www.rfc-editor.org/rfc/rfc6376>
- RFC 7489 — DMARC：<https://www.rfc-editor.org/rfc/rfc7489>
- RFC 8617 — ARC：<https://www.rfc-editor.org/rfc/rfc8617>
- RFC 6698 — DANE TLSA：<https://www.rfc-editor.org/rfc/rfc6698>
- RFC 8460 — SMTP TLS Reporting：<https://www.rfc-editor.org/rfc/rfc8460>
- RFC 8461 — MTA-STS：<https://www.rfc-editor.org/rfc/rfc8461>

### JMAP 核心与扩展 {.unnumbered}

- RFC 8620 — JMAP Core：<https://www.rfc-editor.org/rfc/rfc8620>
- RFC 8621 — JMAP for Mail：<https://www.rfc-editor.org/rfc/rfc8621>
- RFC 8887 — JMAP over WebSocket：<https://www.rfc-editor.org/rfc/rfc8887>
- RFC 9007 — JMAP MDN：<https://www.rfc-editor.org/rfc/rfc9007>
- RFC 9219 — JMAP S/MIME Signature Verification：<https://www.rfc-editor.org/rfc/rfc9219>
- RFC 9404 — JMAP Blob Management：<https://www.rfc-editor.org/rfc/rfc9404>
- RFC 9425 — JMAP Quotas：<https://www.rfc-editor.org/rfc/rfc9425>
- RFC 9553 — JSContact：<https://www.rfc-editor.org/rfc/rfc9553>
- RFC 9610 — JMAP Contacts：<https://www.rfc-editor.org/rfc/rfc9610>
- RFC 9661 — JMAP Sieve Scripts：<https://www.rfc-editor.org/rfc/rfc9661>
- RFC 9670 — JMAP Sharing：<https://www.rfc-editor.org/rfc/rfc9670>
- RFC 9749 — VAPID for JMAP Push：<https://www.rfc-editor.org/rfc/rfc9749>

### 协同与自动配置 {.unnumbered}

- RFC 4791 — CalDAV：<https://www.rfc-editor.org/rfc/rfc4791>
- RFC 6638 — CalDAV Scheduling：<https://www.rfc-editor.org/rfc/rfc6638>
- RFC 6352 — CardDAV：<https://www.rfc-editor.org/rfc/rfc6352>
- RFC 4918 — WebDAV：<https://www.rfc-editor.org/rfc/rfc4918>
- RFC 3744 — WebDAV ACL：<https://www.rfc-editor.org/rfc/rfc3744>
- RFC 5804 — ManageSieve：<https://www.rfc-editor.org/rfc/rfc5804>
- RFC 1035 — DNS（MX 记录定义）：<https://www.rfc-editor.org/rfc/rfc1035>
- RFC 2181 — DNS 澄清（MX 不得指向 CNAME）：<https://www.rfc-editor.org/rfc/rfc2181>
- RFC 7505 — Null MX（本域不收邮件）：<https://www.rfc-editor.org/rfc/rfc7505>
- RFC 2782 — DNS SRV：<https://www.rfc-editor.org/rfc/rfc2782>
- RFC 6186 — Mail Service SRV：<https://www.rfc-editor.org/rfc/rfc6186>
- RFC 6570 — URI Template：<https://www.rfc-editor.org/rfc/rfc6570>
- draft-ietf-mailmaint-autoconfig：<https://datatracker.ietf.org/doc/draft-ietf-mailmaint-autoconfig/>
- draft-ietf-mailmaint-pacc（PACC）：<https://datatracker.ietf.org/doc/draft-ietf-mailmaint-pacc/>
- Stalwart Autoconfig 文档（PACC / Autoconfig / Autodiscover 对照）：<https://stalw.art/docs/server/autoconfig>

## B.3 JMAP 在线资源 {.unnumbered}

- jmap.io 规范索引：<https://jmap.io/spec>
- JMAP Crash Course：<https://jmap.io/crash-course>
- IETF JMAP 工作组文档：<https://datatracker.ietf.org/wg/jmap/documents/>
- Stalwart JMAP 文档：<https://stalw.art/docs/email/jmap/>
- Stalwart Push 文档：<https://stalw.art/docs/email/jmap/push>

## B.4 微软 Exchange 材料 {.unnumbered}

- MAPI over HTTP in Exchange Server：<https://learn.microsoft.com/en-us/exchange/clients/mapi-over-http/mapi-over-http>
- [MS-OXCMAPIHTTP] 规范：<https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oxcmapihttp/>
- [MS-ASHTTP] Exchange ActiveSync HTTP 协议：<https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-ashttp/>
- Autodiscover for Exchange：<https://learn.microsoft.com/en-us/exchange/client-developer/exchange-web-services/autodiscover-for-exchange>
- Exchange Autodiscover 服务：<https://learn.microsoft.com/en-us/exchange/architecture/client-access/autodiscover>
- EWS client design overview：<https://learn.microsoft.com/en-us/exchange/client-developer/exchange-web-services/ews-client-design-overview-for-exchange>
- Deprecation of EWS in Exchange Online：<https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-ews-exchange-online>
- Migrate EWS apps to Microsoft Graph：<https://learn.microsoft.com/en-us/graph/migrate-exchange-web-services-overview>
- Exchange Online EWS, Your Time is Almost Up：<https://techcommunity.microsoft.com/blog/exchange/exchange-online-ews-your-time-is-almost-up/4492361>

## B.5 苹果与安卓生态 {.unnumbered}

- Integrate Apple devices with Microsoft Exchange：<https://support.apple.com/guide/deployment/integrate-with-microsoft-exchange-dep158966b23/web>
- If you can no longer sign in with a Microsoft Exchange account on macOS：<https://support.apple.com/en-us/149092>
- Thunderbird Autoconfiguration 文件格式（MDN）：<https://developer.mozilla.org/en-US/docs/Mozilla/Thunderbird/Autoconfiguration/FileFormat/Definition>
- MozillaWiki Thunderbird Autoconfiguration：<https://wiki.mozilla.org/Thunderbird:Autoconfiguration:ConfigFileFormat>
- K-9 Mail：<https://github.com/k9mail/k-9>

## B.6 云发信与端口策略 {.unnumbered}

- Cloudflare Email Service：<https://developers.cloudflare.com/email-service/>
- Cloudflare SMTP 端点：<https://developers.cloudflare.com/email-service/api/send-emails/smtp/>
- Cloudflare Workers TCP Sockets（端口 25 限制）：<https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets>
- Resend 文档：<https://resend.com/docs>
- 阿里云邮件推送 SMTP 服务地址：<https://help.aliyun.com/zh/direct-mail/smtp-endpoints>
- 阿里云 TCP 25 端口解封申请：<https://help.aliyun.com/zh/document_detail/56130.html>
- 阿里云邮件发送 FAQ：<https://help.aliyun.com/zh/direct-mail/email-sending-faqs>
- 腾讯云解封 25 端口：<https://cloud.tencent.com/document/product/213/40436>
- 腾讯云使用 465 端口发送邮件：<https://cloud.tencent.com/document/product/213/106640>
- 腾讯云邮件推送 SMTP 服务地址：<https://cloud.tencent.com/document/product/1288/65750>

## B.7 企业安全、EDM 与权限管理 {.unnumbered}

- Broadcom Symantec Email Security：<https://www.broadcom.com/products/cybersecurity/email>
- Symantec Messaging Gateway：<https://www.broadcom.com/products/cybersecurity/email/gateway>
- Cisco Secure Email Gateway（原 IronPort ESA）：<https://www.cisco.com/c/en/us/support/security/email-security-appliance/series.html>
- Cisco Secure Email and Web Manager（原 SMA）：<https://community.cisco.com/t5/security-knowledge-base/introduction-to-cisco-web-and-email-security-solutions/ta-p/5241232>
- Mailchimp：<https://mailchimp.com/>
- GNU Mailman：<https://www.list.org/>
- Microsoft Purview Message Encryption：<https://learn.microsoft.com/en-us/purview/ome>
- Information Rights Management in Exchange：<https://learn.microsoft.com/en-us/exchange/policy-and-compliance/information-rights-management>
- How Azure Rights Management works (technical details)：<https://learn.microsoft.com/en-us/purview/rights-management-how-does-it-work>
- ClamAV：<https://www.clamav.net/>
- Amavisd-new：<https://www.ijs.si/software/amavisd/>

## B.8 延伸阅读 {.unnumbered}

- 《Email System Architecture》（RFC 5598）
- Fastmail 博客关于 JMAP 的设计文章
- Stalwart 文档：<https://stalw.art/docs/>
- Postfix / Dovecot 官方文档（传统 MTA/MRA 参考）
- IANA 注册表：<https://www.iana.org/assignments/>

## B.9 Sieve、Fastmail 与 Stalwart {.unnumbered}

- RFC 5228 — Sieve 基础语言：<https://www.rfc-editor.org/rfc/rfc5228>
- RFC 5804 — ManageSieve：<https://www.rfc-editor.org/rfc/rfc5804>
- RFC 9661 — JMAP Sieve：<https://www.rfc-editor.org/rfc/rfc9661>
- IANA Sieve Extensions 注册表：<https://www.iana.org/assignments/sieve-extensions>
- Fastmail 历史（25 周年）：<https://www.fastmail.com/blog/twenty-five-years-of-fastmail/>
- Fastmail：Ten years of JMAP：<https://www.fastmail.com/blog/ten-years-of-jmap/>
- IETF 博客：JMAP — A modern, open email protocol：<https://www.ietf.org/blog/jmap/>
- Stalwart Labs 简介：<https://stalw.art/about>
- Stalwart 项目：<https://github.com/stalwartlabs/stalwart>
- evolution-ews（GNOME）：<https://gitlab.gnome.org/GNOME/evolution-ews>
- Evolution EWS OAuth2 配置说明：<https://gitlab.gnome.org/GNOME/evolution/-/wikis/EWS-OAuth2>
- Red Hat：以 AD 作为 SSSD 身份提供者：<https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/windows_integration_guide/sssd-ad>

## B.10 产品名录参考（Wikipedia） {.unnumbered}

- <https://en.wikipedia.org/wiki/Email_client>
- <https://en.wikipedia.org/wiki/Mail_transfer_agent>
- <https://en.wikipedia.org/wiki/ClamAV>
- <https://en.wikipedia.org/wiki/SpamAssassin>
- <https://en.wikipedia.org/wiki/Sieve_(mail_filtering_language)>
- <https://en.wikipedia.org/wiki/Outlook_Express>
- <https://en.wikipedia.org/wiki/Qmail>
- <https://en.wikipedia.org/wiki/Mailman>
- <https://en.wikipedia.org/wiki/Mutt_(email_client)>
- <https://en.wikipedia.org/wiki/Blue_Coat_Systems>
- Blue Coat DLP 产品概述：<https://www.techtarget.com/cybersecurity/feature/Blue-Coat-DLP-Data-loss-prevention-product-overview>
- Spamhaus Blocklists：<https://www.spamhaus.org/blocklists>
- Spamhaus DNSBL Fair Use Policy：<https://www.spamhaus.org/blocklists/dnsbl-fair-use-policy>
- SURBL：<https://www.surbl.org/>
- SpamCop Blocking List：<https://www.spamcop.net/bl.shtml>
- 亚信安全邮件产品：<https://www.asiainfo-sec.com/product/detail-24.html>
- 奇安信邮件威胁感知系统：<https://www.qianxin.com/product/detail/pid/441>
- 天融信产品中心：<https://www.topsec.com.cn/productx.html>

## B.11 Debian 邮件软件包 {.unnumbered}

- Debian Package Tracker（可按包名查上游版本与维护状态）：<https://tracker.debian.org/>
- Exim 官方文档：<https://www.exim.org/docs.html>
- Dovecot 文档：<https://doc.dovecot.org/>
- Cyrus IMAP 文档：<https://www.cyrusimap.org/imap/>
- OpenSMTPD：<https://www.opensmtpd.org/>
- Claws Mail：<https://www.claws-mail.org/>
- notmuch：<https://notmuchmail.org/>
- public-inbox：<https://public-inbox.org/>

## B.12 反垃圾邮件机制 {.unnumbered}

- Rspamd 官方文档：<https://docs.rspamd.com/>
- Rspamd 架构：<https://docs.rspamd.com/developers/architecture>
- Rspamd Actions and scores：<https://docs.rspamd.com/configuration/metrics>
- Rspamd Reputation 模块：<https://docs.rspamd.com/modules/reputation>
- Rspamd Greylisting 模块：<https://docs.rspamd.com/modules/greylisting>
- Rspamd Rate limiting 模块：<https://docs.rspamd.com/modules/ratelimit>
