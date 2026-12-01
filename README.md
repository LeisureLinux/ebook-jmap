# 邮件协议演化史：从 UUCP 到 JMAP

> **JMAP Explained** — 一本免费开源的中文电子书，沿着邮件系统的真实演化路径，讲清楚 MTA/MSA/MUA、SMTP/POP3/IMAP、微软 Exchange 协议族、苹果与安卓生态、25 端口封锁与发信通道、自动发现、以及 JMAP（RFC 8620/8621）与相关 RFC。
>
> 以 [悠邮 UUMail](https://github.com/LeisureLinux/UUMail-Server) README 中列举的多协议能力为贯穿案例。

by [LeisureLinux](https://github.com/LeisureLinux) · MIT License

---

## 在线阅读 / 下载

| 格式 | 入口 |
|---|---|
| 🌐 HTML 在线版 | <https://leisurelinux.github.io/ebook-jmap/> |
| 📄 PDF | [Releases](../../releases) 或 [直接下载](https://leisurelinux.github.io/ebook-jmap/JMAP%E9%82%AE%E4%BB%B6%E5%8D%8F%E8%AE%AE%E4%BB%8B%E7%BB%8D%EF%BC%88v1.0.10).pdf) |
| 📱 ePub | [Releases](../../releases) 或 [直接下载](https://leisurelinux.github.io/ebook-jmap/JMAP%E9%82%AE%E4%BB%B6%E5%8D%8F%E8%AE%AE%E4%BB%8B%E7%BB%8D%EF%BC%88v1.0.10).epub) |

---

## 为什么写这本书

关于电子邮件的书，多数只讲「怎么搭 Postfix / Dovecot」；关于 JMAP 的材料，多数又直接进入 RFC 的 JSON 字段细节。结果是两个断层：

1. 很多运维与开发者并不清楚 **MTA、MSA、MDA、MRA、MUA** 这些角色是怎么从 Unix `sendmail`、UUCP、拨号网络一路演化到今天的；
2. 很多人知道 IMAP/POP3/SMTP，却不知道 Outlook 为什么需要 Autodiscover、MAPI over HTTP、EWS、ActiveSync，也不知道 Thunderbird 为什么会去找 `autoconfig.<domain>`，更不理解为什么国内云服务器 25 端口发不出去信。

本书试图把这两条线接起来：

- **横向**：把邮件系统的角色、协议、客户端生态、云发信通道铺开成一张地图；
- **纵向**：以 JMAP 为主线，解释为什么会出现一种基于 HTTPS + JSON、面向批处理与增量同步的邮件协议；
- **落地**：所有抽象概念尽量落到 [UUMail-Server README](https://github.com/LeisureLinux/UUMail-Server#readme) 中列出的实际功能上——SMTP、IMAP、POP3、JMAP、Exchange 协议族、CalDAV/CardDAV、autoconfig/autodiscover、SPF/DKIM/DMARC/ARC、TLS、Sieve 等。

## 本书不是什么

- 不是 Postfix/Dovecot 安装手册；
- 不是 RFC 原文的替代品；
- 也不是安全加固专著（姊妹篇见 [ebook-email-hardening](https://github.com/LeisureLinux/ebook-email-hardening)）。

它是一本**协议演化与系统认知地图**：读完你应该能回答——「一封邮件从写到收，中间经过了哪些角色？为什么需要这么多协议？JMAP 到底解决了什么问题？」

---

## 目录

| 章节 | 标题 | 关键内容 |
|---|---|---|
| 第 1 章 | [邮件系统的基本概念与演化史](book/src/01-basic-concepts-and-history.md) | MTA/MSA/MDA/MRA/MUA、UUCP、Unix→Windows→移动端、邮件文化 |
| 第 2 章 | [传统协议：SMTP、POP3、IMAP 与 STARTTLS](book/src/02-traditional-protocols.md) | 25/587/465、110/995、143/993、SASL、MIME、IMAP IDLE 与同步 |
| 第 3 章 | [微软协议族：Exchange 完整图景](book/src/03-microsoft-protocols.md) | Exchange 版本史、MAPI/RPC/EWS/ActiveSync/Autodiscover、Graph 迁移 |
| 第 4 章 | [苹果与安卓生态](book/src/04-apple-android-ecosystem.md) | Apple Mail/iOS/macOS、EAS/EWS/Graph、Gmail/Foxmail/QQ 邮箱、Android 客户端 |
| 第 5 章 | [云端发信与现实世界：Cloudflare、Resend 与国内云](book/src/05-cloud-sending-and-port25.md) | 25 端口封锁、465/587/API relay、SPF/DKIM/DMARC、域名声誉 |
| 第 6 章 | [自动发现与自动配置：autoconfig / autodiscover / SRV](book/src/06-autoconfig-autodiscover.md) | RFC 6186 SRV、Thunderbird XML、Outlook Autodiscover、UUMail 配置 |
| 第 7 章 | [JMAP 完整介绍](book/src/07-jmap-complete-guide.md) | Session、capabilities、方法调用、批处理、引用、state/changes、push、WebSocket、blob、邮件数据模型 |
| 第 8 章 | [相关 RFC 简要指南](book/src/08-rfc-guide.md) | RFC 编号索引、按主题分组、UUMail 中出现的 RFC 速查 |
| 第 9 章 | [企业安全能力版图：JMAP 之外的全栈组件](book/src/09-enterprise-capabilities.md) | SEG（Symantec/Cisco）、EDM（Mailchimp）、邮件列表（Mailman）、DLP、防病毒对接、IRM/RMS 权限管理 |
| 第 10 章 | [Sieve 邮件过滤语言](book/src/10-sieve-deep-dive.md) | RFC 5228 基础、扩展体系、ManageSieve、JMAP Sieve（RFC 9661） |
| 第 11 章 | [反垃圾邮件机制深入](book/src/11-antispam-deep-dive.md) | Rspamd 符号/阈值、DNSBL、信誉、灰名单、限流，以及 UUMail/Stalwart 的关系 |
| 附录 A | [缩略词汇总](book/src/98-abbreviations.md) | 200+ 术语速查 |
| 附录 B | [参考材料](book/src/99-references.md) | RFC、官方规范、项目文档与延伸阅读 |
| 附录 C | [邮件产品名录](book/src/99z-appendix-c-product-catalog.md) | MUA/MTA/MSA/MDA/Antivirus/Antispam/Milter 分类 |
| 附录 D | [Debian 邮件软件包名录](book/src/99zz-appendix-debian.md) | 按功能分类的 apt 包，含 Exim4 与近 5 年活跃度标注 |

---

## 一条主线：UUMail 支持哪些协议

UUMail 的 README 列出它支持：

- **邮件接入**：SMTP、IMAP4rev2 / IMAP4rev1、POP3、JMAP；
- **微软兼容**：MAPI over HTTP、EWS、Exchange ActiveSync 14.1 / 16.1、Autodiscover；
- **协同**：CalDAV、CardDAV、WebDAV、JMAP 日历/通讯录/文件扩展；
- **自动配置**：PACC、autoconfig、Outlook Autodiscover；
- **安全与反垃圾**：STARTTLS/隐式 TLS、SPF/DKIM/DMARC/ARC、DNSBL、贝叶斯、灰名单；
- **存储与认证**：RocksDB/PostgreSQL/MySQL/SQLite/FoundationDB/S3、OIDC/OAuth2/LDAP/Passkey/2FA。

本书把这些名词放回它们本来所属的历史位置——这正是本书的结构。第 9 章进一步补全企业场景：商业安全网关（Symantec Messaging Gateway / Cisco Secure Email Gateway）、EDM（Mailchimp）、邮件列表（Mailman）、DLP、防病毒对接与 IRM/RMS 权限管理，说明一个完整服务端产品除了协议之外还需要哪些能力。

---

## 仓库结构

```
.
├── book/
│   ├── src/             # Pandoc 输入：每章一个 Markdown
│   ├── metadata.yml     # Pandoc 元数据
│   ├── cover.svg        # 封面源图
│   ├── theme/           # HTML / ePub / LaTeX 主题
│   └── (构建产物 dist/ 不入仓)
├── scripts/             # 构建辅助脚本
├── llms.txt             # LLM 爬虫摘要
├── .github/workflows/   # GitHub Actions：PDF + ePub + HTML + Pages
├── LICENSE              # MIT
└── README.md
```

## 本地构建

需要 `pandoc` 3.x、`texlive-xetex` + `texlive-lang-chinese` + `fonts-noto-cjk`、`librsvg2-bin`。

```bash
# Debian/Ubuntu
sudo apt-get install -y pandoc texlive-xetex texlive-lang-chinese \
  fonts-noto-cjk fonts-noto-cjk-extra librsvg2-bin

# 渲染封面并构建三种格式
cd book
rsvg-convert -w 1200 -h 1600 cover.svg -o cover.png

pandoc --pdf-engine=xelatex --metadata-file=metadata.yml \
  --include-in-header=theme/latex-header.tex \
  --toc --toc-depth=3 --number-sections --from=markdown+smart+footnotes+raw_attribute \
  --resource-path=src:. src/*.md -o "../JMAP邮件协议介绍（v1.0.10).pdf"

pandoc --to=epub3 --metadata-file=metadata.yml --css=theme/epub.css \
  --toc --toc-depth=3 --number-sections --from=markdown+smart+footnotes+raw_attribute \
  --resource-path=src --epub-cover-image=cover.png src/*.md -o "../JMAP邮件协议介绍（v1.0.10).epub"

pandoc --to=html5 --standalone --metadata-file=metadata.yml \
  --toc --toc-depth=3 --number-sections --from=markdown+smart+footnotes+raw_attribute \
  --resource-path=src --css=theme/html.css --self-contained src/*.md -o ../jmap.html
```

## 发布流程

| 触发 | 行为 |
|---|---|
| Push 到 `main` | 构建 PDF / ePub / HTML；更新 GitHub Pages |
| `git tag v*` 并 push | 上述 + 附加到 GitHub Release |
| `workflow_dispatch` | 手动触发 |

## 关键词标签

`jmap` `rfc8620` `rfc8621` `email` `smtp` `imap` `pop3` `exchange` `ews` `mapi-over-http` `activesync` `autodiscover` `autoconfig` `thunderbird` `outlook` `apple-mail` `android` `cloudflare-email` `resend` `aliyun-directmail` `tencentcloud-ses` `port25` `uumail` `stalwart` `seg` `symantec` `brightmail` `cisco-ironport` `mailchimp` `mailman` `dlp` `irm` `rms`

## License

MIT — see [LICENSE](./LICENSE).
