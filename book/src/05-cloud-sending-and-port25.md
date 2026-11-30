# 云端发信与现实世界：Cloudflare、Resend 与国内云

> 本章讨论一个让无数开发者头疼的现实问题：为什么代码在本地能发信，一上云就发不出去？25 端口为什么被封？465、587 与 HTTP API 分别解决什么？Cloudflare、Resend、阿里云 DirectMail、腾讯云邮件推送各自处于什么位置？

## 为什么 25 端口会被封

SMTP 中继端口 25 是服务器到服务器传递邮件的端口。它同时也是垃圾邮件的通道：

- 被入侵的云服务器可以直接向任意 MX 发信；
- 攻击者不需要认证，只要能连 25 端口；
- 大量云主机 IP 段因此被列入反垃圾黑名单；
- 云厂商的整个 IP 段声誉会被拖累。

因此，包括阿里云、腾讯云、AWS、Google Cloud、Azure 在内的主流云厂商，普遍对出站 25 端口进行限制或要求申请解封。

需要区分两个方向：

- **入站 25**：别人向你服务器投递邮件，通常需要开放；
- **出站 25**：你的服务器向别人 MX 投递邮件，云厂商常默认封禁。

很多运维事故来自把两者搞混：在云安全组里开了入站 25，却发现外发仍然失败。

## 三条常见解决路径

### 路径 A：改用提交端口 465/587 连接中继

这是最常见做法：你的应用不再自己充当最终 MTA，而是把邮件提交给一个可靠的中继服务。

```text
应用服务器 ──SMTP 465/587 + AUTH──▶ 中继服务商 ──SMTP 25──▶ 收件方 MX
```

特点：

- 不依赖出站 25；
- 中继负责 IP 声誉、队列、重试、DKIM 签名；
- 应用只需配置 host、port、用户名、密码/API token；
- 适合事务邮件、通知、验证码、系统告警。

### 路径 B：使用 HTTP API

```text
应用 ──HTTPS POST──▶ Resend / Cloudflare / 阿里云 API / 腾讯云 API ──▶ 收件方
```

特点：

- 完全绕开 SMTP 协议；
- 天然适合 Serverless、Workers、CI/CD；
- 通常有 SDK、模板、事件回调、投递日志；
- 不便于直接发送复杂 RFC 5322 原始邮件（视服务而定）。

### 路径 C：申请 25 端口解封并自建 MTA

阿里云和腾讯云都提供 25 端口解封申请流程，但限制严格：

阿里云：

- 默认封禁 ECS 出站 25；
- 可通过安全管控平台提交解封申请；
- 要求承诺仅用于连接第三方 SMTP 服务器，由第三方外发；
- 若发现直接用该 IP 通过 SMTP 对外投递，可能永久封禁。

腾讯云：

- 默认封禁出站 25；
- 仅支持包年包月实例申请解封（按量付费不支持）；
- 申请时填写用途与 rDNS；
- 建议优先使用 465 端口。

对绝大多数中小企业，推荐路径 A 或 B。自建 MTA 并要求 25 解封，适合有专门邮件运维能力与合规需求的场景。

## Cloudflare Email Service

Cloudflare 的邮件能力经历两个阶段：

1. **Email Routing**：处理入站邮件，支持转发到目标地址或交给 Worker；
2. **Email Sending**：发送事务邮件，提供 Workers binding、REST API 与认证 SMTP。

Cloudflare 文档要点：

- 发送任意收件人通常需要 Workers Paid；
- Workers Free 可向已验证的目标地址发送，适合开发测试和自己团队告警；
- 必须使用 Cloudflare DNS；
- 入站域名 onboarding 会自动设置 SPF、DKIM、DMARC 等 DNS 记录；
- Workers 的出站 TCP 连接默认禁止 25 端口，应使用 Email Workers / Email Service。

### 5.3.1 Cloudflare SMTP 端点

```text
Host: smtp.mx.cloudflare.net
Port: 465
Security: Implicit TLS
SMTP AUTH: PLAIN / LOGIN
Username: api_token
Password: Cloudflare API Token (Email Sending: Edit)
```

Cloudflare 只提供 465 隐式 TLS 提交；不支持明文 SMTP、587 STARTTLS 提交或未认证 25 中继。25 端口保留给入站 Email Routing。

curl 示例：

```bash
cat > mail.txt <<EOF
From: welcome@example.com
To: user@gmail.com
Subject: Hello

Hello from Cloudflare Email Service.
EOF

curl --ssl-reqd \
  --url "smtps://smtp.mx.cloudflare.net:465" \
  --user "api_token:<API_TOKEN>" \
  --mail-from "welcome@example.com" \
  --mail-rcpt "user@gmail.com" \
  --upload-file mail.txt
```

### 5.3.2 Workers binding

```js
export default {
  async fetch(request, env) {
    await env.EMAIL.send({
      from: "alerts@example.com",
      to: "oncall@example.net",
      subject: "Disk usage above 90%",
      text: "Disk usage on db-1 is above 90%.",
    });
    return new Response("Alert sent");
  },
};
```

这是 JMAP 之外另一种「应用层 API 化」的邮件发送方式。它不暴露 SMTP 端口，适合边缘计算与无服务器环境。

## Resend

Resend 是面向开发者的邮件发送 API，定位类似「开发者友好的事务邮件平台」。典型用法：

```ts
import { Resend } from "resend";

const resend = new Resend(process.env.RESEND_API_KEY);

await resend.emails.send({
  from: "Acme <onboarding@yourdomain.com>",
  to: ["user@example.com"],
  subject: "Welcome",
  html: "<h1>Welcome</h1>",
});
```

特点：

- HTTPS API，无需 25 端口；
- 域名验证与 DKIM；
- 发送日志与事件 Webhook；
- 适合产品通知、验证码、营销事务邮件；
- 通常提供 SMTP 兼容接口以迁移旧应用。

Resend 与 Cloudflare Email Sending 解决的是同一类问题：把「发信」从底层 SMTP 运维变成 API 调用与声誉托管。

## 阿里云 DirectMail（邮件推送）

阿里云邮件推送（DirectMail）提供三种发信方式：

1. 控制台发送（批量邮件）；
2. API / SDK；
3. SMTP 接口。

### 5.5.1 SMTP 端点

| 区域 | SMTP 主机 |
|---|---|
| 华东 1（杭州） | `smtpdm.aliyun.com` |
| 新加坡 | `smtpdm-ap-southeast-1.aliyuncs.com` |
| 美国（弗吉尼亚） | `smtpdm-us-east-1.aliyuncs.com` |
| 德国（法兰克福） | `smtpdm-eu-central-1.aliyuncs.com` |

端口：25、80、465（SSL）。阿里云文档指出：ECS 默认禁用 25，建议在 ECS 上不启用 SSL 时使用 80，启用 SSL 时使用 465；也支持在 25/80 上通过 STARTTLS 升级。

邮件类型：

- 触发邮件：注册通知、交易通知、验证码、找回密码；
- 批量邮件：订阅、会员关怀、期刊资讯，必须是收件人许可的商业邮件。

反垃圾建议来自官方文档：

- 避免垃圾邮件用词；
- 避免短链接；
- 提供真实退订；
- 醒目标明公司与产品信息；
- 逐步预热发信量；
- 清理无效地址；
- 不要频繁给多个收件人发送相同主题邮件。

## 腾讯云邮件推送

腾讯云邮件推送同样提供 API、控制台与 SMTP。

### 5.6.1 SMTP 端点

| 站点/区域 | 主机 |
|---|---|
| 中国站广州 | `gz-smtp.qcloudmail.com` |
| 中国站香港 | `smtp.qcloudmail.com` |
| 国际站 | `sg-smtp.qcloudmail.com` |

端口：465、587、25；文档指出 465 为隐式 SSL/TLS，25 为 STARTTLS，不支持 80。

注意：腾讯云文档说明，2026 年 3 月 2 日之后开通邮件推送的个人认证用户不再支持 SMTP 发信，建议升级企业认证或使用 API/控制台。这是平台策略变化的例子——设计系统时要关注服务商公告。

腾讯云 CVM 同样默认封禁出站 25，可申请解封，但限制为包年包月实例，并要求填写用途与 rDNS。官方建议优先使用 465。

## 自建 MTA 的发送策略：smart host / relay

如果你运行 UUMail 这类完整邮件服务器，但仍需要从云端发信，可以配置 **smart host（中继主机）**：

```text
本地 UUMail 队列
  │
  ├─ 本域名内部收件人：本地投递
  │
  └─ 外部域名：转发到 smtp relay（465/587 + AUTH）
```

Postfix 风格配置示意：

```text
relayhost = [smtp.example-relay.com]:465
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_tls_security_level = encrypt
smtp_tls_wrappermode = yes
```

要点：

- 出站外部邮件交给中继；
- 中继负责 DKIM 签名与声誉；
- 避免自己的云 IP 直接暴露给收件方；
- 内部邮件仍本地投递；
- 注意信封发件人与 SPF 对齐。

## 投递率与身份认证

无论用哪家服务，最终决定邮件是否进收件箱的是收件方策略：

- SPF：中继 IP 是否被发件域授权；
- DKIM：邮件是否有有效域名签名；
- DMARC：SPF/DKIM 是否与 `From` 对齐；
- ARC：转发链是否可信；
- rDNS/PTR：出站 IP 是否有反向解析；
- TLS：是否支持 STARTTLS / MTA-STS / DANE；
- 内容：是否像垃圾邮件；
- 列表卫生：硬退信、投诉率、无效地址比例；
- 预热：新域名/新 IP 不能一上来大量发信。

UUMail README 列出的 DMARC/DKIM/SPF/ARC、DANE、MTA-STS、TLS 报告、发件人信誉、灰名单等能力，正是为了在同一台服务器上覆盖这些环节。

## 端口选择速查

| 场景 | 端口 | 加密 | 认证 | 说明 |
|---|---:|---|---|---|
| MTA → MX | 25 | STARTTLS（尽力） | 通常无 | 云服务器常封 |
| MUA → MSA | 587 | STARTTLS | 必须 | 标准提交端口 |
| MUA → MSA | 465 | 隐式 TLS | 必须 | 现代推荐 |
| POP3S | 995 | 隐式 TLS | 必须 | 老客户端 |
| IMAPS | 993 | 隐式 TLS | 必须 | 主流 |
| Cloudflare SMTP | 465 | 隐式 TLS | API Token | 无 25 提交 |
| 阿里云 DirectMail | 80/465/25 | 明文/SSL/STARTTLS | 账号Credential | ECS 推荐 465 |
| 腾讯云邮件推送 | 465/587/25 | SSL/STARTTLS | 账号Credential | 不建议 25 |

## 小结

现实世界的邮件发送，不只是「协议能不能跑通」，更是「IP 声誉、端口策略、平台规则和身份认证」的综合结果。国内云 25 端口封锁不是 bug，而是反垃圾治理的一部分。工程上的答案是：

1. 用 465/587 连接中继；
2. 或用 HTTP API 彻底绕开 SMTP；
3. 只有在确有必要时申请 25 解封；
4. 始终做好 SPF/DKIM/DMARC/ARC、rDNS 与列表卫生。

下一章讨论如何让用户和客户端自动找到这些服务器配置。
