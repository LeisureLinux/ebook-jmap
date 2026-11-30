# Sieve 邮件过滤语言：从收信规则到 JMAP 管理

> Sieve 是邮件系统里最容易被低估的组件。它决定了「邮件到达后发生什么」——归档、打标、转发、自动回复、拒收。本章展开 Sieve 语言、扩展体系、管理协议 ManageSieve 与 JMAP Sieve（RFC 9661），并给出 RFC 清单。

## 10.1 Sieve 是什么

Sieve（RFC 5228，2008）是一种**在最终投递时过滤邮件的语言**。RFC 摘要特别强调它的设计约束：

- 简单、可扩展；
- 与访问协议、邮件架构、操作系统无关；
- 可在客户端或服务端实现；
- **基础语言没有变量、循环、不能调用外部程序**——因为服务器往往不允许用户执行任意代码。

最后一条是关键：Sieve 不是编程语言，而是一种**声明式规则语言**。它故意限制能力，让邮件服务器可以安全地运行用户写的脚本，而不必担心用户把机器搞坏。

Sieve 工作在数据投递路径上：

```text
入站邮件 → MTA → MDA/LMTP → Sieve 脚本 → 邮箱（或丢弃/转发/隔离）
```

它与 MTA 阶段的过滤（SPF/DKIM/反垃圾）互补：MTA 决定「要不要收」，Sieve 决定「收了之后放哪、怎么办」。

## 10.2 一个最小脚本

```sieve
require ["fileinto", "imap4flags"];

# 把老板的邮件放进单独文件夹并打星标
if address :is "from" "boss@example.com" {
    fileinto "INBOX/Boss";
    setflag "\\Flagged";
    stop;
}

# 广告邮件直接进垃圾箱
elsif header :contains "subject" ["广告", "ADV"] {
    fileinto "INBOX/Junk";
    stop;
}

# 其余邮件保留在收件箱（implicit keep）
```

要点：

- `require` 声明用到的扩展；
- `if / elsif / else` 条件分支；
- 测试：`address`、`header`、`envelope`、`size`、`exists`、`body` 等；
- 动作：`keep`、`fileinto`、`redirect`、`discard`、`reject`、`ereject`、`stop`、`vacation`；
- **implicit keep（隐式保留）**：如果脚本结束时没有任何动作取消它，邮件自动进入收件箱。这是 Sieve 最容易踩的坑——写了 `fileinto` 后若不加 `stop`，邮件可能既归档又留在收件箱。

## 10.3 核心扩展与 RFC

基础 RFC 5228 只定义了最小能力。真正好用的功能来自扩展（IANA 有专门注册表：<https://www.iana.org/assignments/sieve-extensions>）。

| 扩展 | RFC | 作用 |
|---|---|---|
| `fileinto` | RFC 5228 | 投递到指定邮箱 |
| `fileinto :create` | RFC 5490 | 邮箱不存在时自动创建；另有 `mailboxexists` 测试 |
| `fileinto :copy` | RFC 3894 | 复制投递而不取消 implicit keep |
| `imap4flags` | RFC 5232 | 设置/测试 IMAP 标志（`\Seen`、`\Flagged` 等） |
| `variables` | RFC 5229 | 变量与字符串操作 |
| `vacation` | RFC 5230 | 自动回复（休假） |
| `vacation-seconds` | RFC 6131 | 以秒为单位的回复间隔 |
| `subaddress` | RFC 5233 | 解析 `user+detail@domain` 的子地址 |
| `envelope` | RFC 5228/5233 | 按信封收发件人判断 |
| `body` | RFC 5173 | 检查正文内容 |
| `include` | RFC 6609 | 脚本复用与全局变量 |
| `index` | RFC 5260 | 多值头字段按位置测试 |
| `ihave` | RFC 5463 | 仅在扩展可用时使用它 |
| `enotify` | RFC 5435 | 发送通知（短信、IM 等） |
| `extlists` | RFC 6134 | 引用外部地址列表 |
| `foreverypart` | RFC 5703 | 遍历 MIME 各部分 |
| `extracttext` | RFC 5703 | 把 MIME 文本存入变量 |
| `reject` | RFC 5429 | 拒收并生成 DSN/MDN |
| `ereject` | RFC 5429 | 协议级拒绝（发送方 MTA 收到错误） |
| `imapsieve` | RFC 6785 | 对 IMAP 事件触发脚本（如标记垃圾后自动学习） |
| `mailboxid` | RFC 9042 | 用对象 ID 指定邮箱，不受重命名影响 |
| `special-use` | RFC 8579 | 识别特殊用途邮箱（Sent/Drafts/Junk…） |
| `spamtest` / `virustest` | RFC 5235 | 检查垃圾分数/病毒可能性 |
| `spamtestplus` | RFC 5447 | 更丰富的垃圾分数测试 |
| `relational` | RFC 5231 | 数值/字符串关系比较 |
| `comparator-i;ascii-numeric` | RFC 2244 | 数字比较器 |
| `editheader` | RFC 5293 | 增删邮件头 |
| `replace` | RFC 5703 | 替换邮件内容 |
| `enclose` | RFC 5703 | 用新邮件包裹转发 |
| `duplicate` | RFC 7352 | 检测重复投递（邮件列表去重） |
| `convert` | RFC 6558 | 内容转换框架 |
| `date` / `index` | RFC 5260 | 日期测试与多值头字段定位 |
| `redirect-dsn` / `redirect-deliverby` / `envelope-dsn` | RFC 6009 | 重定向时的 DSN 与限时投递 |
| `IANA Registry for Sieve Actions` | RFC 9122 | 注册所有动作及其相互影响 |

> 语法检查（check script）不是单独的 Sieve 扩展，而是由 ManageSieve 的 `CHECKSCRIPT` 命令或 JMAP Sieve 的验证能力提供。

### 10.3.1 UUMail 的 Sieve 支持

UUMail README 明确说支持**所有已注册的 Sieve 扩展**，同时通过 ManageSieve 与 JMAP Sieve 管理脚本。CHANGELOG 里还能看到细节打磨：

- JMAP 把无效脚本报告为 `invalidSieve`；
- `require` 不支持的扩展会被拒绝；
- 测试中非法头名不再导致编译失败；
- `imap4flags` 变量名要求先 `require "variables"`；
- `redirect` 保留空信封发送者（`MAIL FROM:<>`）；
- `reject` 生成 MDN 失败通知，而 `ereject` 生成协议级 DSN；
- 邮件规则现在用 `ereject`（协议级拒绝）而不是 `reject`。

这些细节说明 Sieve 不是「写几条规则」那么简单，扩展之间的交互（如 `fileinto` 与 implicit keep 的取消关系、`vacation` 与 `reject` 互斥）需要服务端精确实现。

## 10.4 ManageSieve：远程管理脚本

ManageSieve（RFC 5804）是一个专用协议，通常运行在 **4190 端口**：

```text
C: CAPABILITY
S: "IMPLEMENTATION" "Dovecot Pigeonhole"
S: "SIEVE" "fileinto reject envelope vacation imapflags notify subaddress relational regex"
S: OK
C: PUTSCRIPT "spam" {...}
C: SETACTIVE "spam"
C: LISTSCRIPTS
```

能力：

- `PUTSCRIPT` / `GETSCRIPT`：上传/下载脚本；
- `LISTSCRIPTS`：列出脚本；
- `SETACTIVE`：激活某个脚本；
- `DELETESCRIPT`；
- `CHECKSCRIPT`：语法检查；
- `STARTTLS` 与 SASL 认证。

ManageSieve 的问题是它又是一个专有端口、专有协议，与 Web/移动端不友好。JMAP Sieve 就是来解决这个问题的。

## 10.5 JMAP Sieve（RFC 9661）

RFC 9661（2024 年 9 月，作者 Ken Murchison / Fastmail）定义了 `SieveScript` 数据类型，让客户端用 JMAP 管理脚本：

- capability：`urn:ietf:params:jmap:sieve`；
- 方法：`SieveScript/get`、`/set`、`/query`、`/queryChanges`；
- 属性：`id`、`name`、`blobId`、`isActive`；
- 解析错误：`invalidSieve`；
- capability 对象里暴露服务器支持的 Sieve 扩展列表、通知方式、外部列表类型等。

示例：

```json
["SieveScript/set", {
  "accountId": "A1",
  "create": {
    "s1": {
      "name": "spam-rules",
      "isActive": true,
      "blobId": "blob-abc"
    }
  }
}, "c1"]
```

它不改变 Sieve 脚本本身的语法——脚本仍按 RFC 5228 及扩展编写——只是把「管理脚本」这件事变成标准 JSON API。UUMail 同时提供 ManageSieve（老客户端）和 JMAP Sieve（新客户端/Web 管理）。

## 10.6 Sieve 的典型用途

| 场景 | 实现 |
|---|---|
| 垃圾分类 | `fileinto "Junk"` + `spamtest` 分数判断 |
| 多设备规则统一 | 脚本在服务器执行，与客户端无关 |
| 自动回复 | `vacation` 扩展（区别于 Exchange 的 OOF） |
| 邮件规则 | 转发、打标、移到文件夹、拒绝 |
| 列表邮件归档 | `header :contains "List-Id" ...` + `fileinto` |
| 垃圾邮件训练 | `imapsieve`：用户拖到 Junk 后触发学习 |
| 安全自动化 | 配合 DLP/AV：检测到敏感内容时隔离并通知 |
| 子地址路由 | `subaddress`：`shop+amazon@domain` 自动归类 |

## 10.7 Sieve 与其它规则体系的关系

- **Outlook 规则**：客户端/服务器端规则，Exchange 里存为 `x:MailRule`（UUMail 把 Outlook 与 EWS 规则存为 `x:MailRule`，并与 Sieve 协同）；
- **Gmail 过滤器**：Google 私有体系；
- **MDaemon / Domino 规则**：厂商私有；
- **Sieve**：开放标准，跨服务端可移植；
- **JMAP Sieve**：Sieve 脚本的管理接口标准化。

UUMail 的实现里，服务器把 `x:MailRule` 规则与 vacation 响应**编译成一份只读的 `managed` Sieve 脚本**——这体现了 Sieve 作为「规则执行层」的枢纽地位：上层可以是 JMAP 对象、Outlook 规则或 WebUI 配置，底层统一落到 Sieve。

## 10.8 小结

- Sieve 是投递阶段的声明式过滤语言，基础规范 RFC 5228；
- 扩展体系庞大，IANA 注册表是权威来源；
- ManageSieve（RFC 5804）是传统远程管理协议，4190 端口；
- JMAP Sieve（RFC 9661）把脚本管理带进 JSON/HTTPS 世界；
- UUMail 同时支持两者，并把邮件规则编译成 Sieve 执行；
- 自动回复在 Sieve 里叫 `vacation`，在 Exchange 里叫 OOF——附录 A 已收录这两个缩写。
