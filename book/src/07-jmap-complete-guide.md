# JMAP 完整介绍

> JMAP（JSON Meta Application Protocol）不是「把 IMAP 命令翻译成 JSON」这么简单。它是一套面向 Web 与移动互联网的通用数据同步协议：HTTPS 传输、JSON 序列化、批处理调用、能力协商、增量同步、推送通知与统一数据模型。本章从 RFC 8620 核心协议讲到 RFC 8621 邮件模型，再到主要扩展与 UUMail 的实现。

## Fastmail：JMAP 背后的公司

要理解 JMAP 为什么长成今天这样，绕不开 Fastmail。

Fastmail 是一家澳大利亚的付费邮件服务商，1999 年由 Jeremy Howard 与 Rob Mueller 等人创办。创办时的目标是填补一个空白：在「ISP 提供的免费 POP 邮箱」「满是广告的免费 Webmail（Hotmail、RocketMail）」与「笨重的企业系统」之间，为小企业和高要求个人用户提供**付费、无广告、快速、开放（支持 POP/IMAP）**的专业邮件服务。2002 年开始收费，用户增长几乎全靠口碑与 emaildiscussions.com 论坛。

几个关键节点：

- **2010 年**：Fastmail 被 Opera Software 收购；
- **2013 年**：Opera 战略调整后，几名员工把公司买回，重新独立；
- **2015 年**：收购了历史更久的邮件服务商 Pobox，并在之后多年完成整合；
- **2012 年**：Webmail 界面从 HTML 页面升级为 AJAX 应用；
- **2014 年 12 月**：Fastmail 博客宣布 JMAP，最初是自家专有协议；
- **2018 年**：Fastmail 把界面迁移到基于 JMAP 的实现；
- **2019 年**：RFC 8620 / 8621 作为 IETF 标准发布。

Fastmail 有一位核心人物值得记住：**Bron Gondwana**，现任 CEO，Cyrus IMAP 开源邮件服务器董事会成员，IETF JMAP 与 EXTRA 工作组联合主席。JMAP 早期叫「JSON Mail Access Protocol」，Fastmail 用 Perl 写了服务端框架，还做了一个 JMAP 代理；RFC 8620/8621 的主要作者 **Neil Jenkins** 也是 Fastmail 的规范编辑。

Fastmail 把 JMAP 交给 IETF 是有意为之。官方博客说得很清楚：他们担心邮件世界变得「越来越封闭，现代邮件访问的开放标准缺失，专有协议成为唯一选择，形成围墙花园」。JMAP 在 IETF 经历了一次大改造——认证部分被移除（改为依赖 HTTP 层）、方法名拆成 `对象/动作` 形式——才成为今天的中立标准。Fastmail 自己运行 Cyrus IMAP 服务器，并与 Cyrus 团队合作让开源服务端完整支持 JMAP。

**Fastmail 的商业模式也解释了 JMAP 的气质**：靠订阅收费、不卖用户数据、不做广告，因此它愿意投入开放标准，把「高效同步、多设备、可迁移」做成协议能力，而不是靠私有协议锁定用户。

## JMAP 的诞生与目标

JMAP 由 Fastmail 发起，2019 年由 IETF 发布为核心标准：

- **RFC 8620**：The JSON Meta Application Protocol (JMAP)，核心协议；
- **RFC 8621**：The JSON Meta Application Protocol (JMAP) for Mail，邮件数据模型。

RFC 8621 的摘要说得很直接：它定义了通过 JMAP 同步邮件数据的模型，让客户端高效地搜索、访问、整理和发送邮件，并在新邮件到达或其他客户端修改时获得推送通知，以便快速重新同步。

设计目标可以概括为：

1. **高效**：减少网络往返，支持批处理与增量同步；
2. **移动友好**：省电、省流量，适应高延迟与频繁断线；
3. **Web 友好**：HTTPS、JSON、标准认证、易与浏览器/前端集成；
4. **统一数据模型**：邮件、日历、通讯录、文件、Sieve 脚本共享一套协议范式；
5. **能力可扩展**：通过 capability URI 渐进式扩展；
6. **可靠同步**：用 `state` 令牌与 `/changes` 做精确增量同步。

## 与 IMAP 的架构对比

| 维度 | IMAP4rev2（RFC 9051） | JMAP（RFC 8620/8621） |
|---|---|---|
| 传输 | 专用 TCP 长连接（993/143） | HTTPS（443） |
| 编码 | 行式命令 + 括号结构 | JSON |
| 交互 | 命令—响应，多次往返 | 单次请求多方法调用 |
| 状态同步 | UID、FLAGS、MODSEQ 扩展 | `state` + `/changes` |
| 推送 | IDLE 长连接 | SSE / WebSocket / PushSubscription |
| 二进制 | 单独 FETCH/BODY 结构 | blob 上传/下载 URL |
| 数据类型 | 邮件为主 | Mail/Contacts/Calendar/File/Sieve 统一 |
| 认证 | SASL 多种机制 | HTTP Authorization |
| 扩展 | IMAP extension 与 ENABLE | capability URI |
| 负载均衡 | 长连接 sticky | 标准 HTTP LB/CDN 友好 |

注意：JMAP 没有「取代 SMTP」。邮件发送在 JMAP 里以 `EmailSubmission` 表示，但真正投递仍由服务器端 SMTP/MTA 后端完成。UUMail 正是把 JMAP 提交与 SMTP 队列放在同一进程里。

## 连接与 Session 资源

JMAP 客户端需要两个东西：

1. Session 资源 URL；
2. 凭据（如 Bearer token）。

发现方式：

- 用户直接提供；
- DNS SRV `_jmap._tcp.<domain>`；
- 约定路径 `/.well-known/jmap`。

```bash
curl -s https://mail.example.com/.well-known/jmap \
  -H "Authorization: Bearer $TOKEN"
```

服务器返回一个 Session 对象（简化）：

```json
{
  "capabilities": {
    "urn:ietf:params:jmap:core": {
      "maxSizeUpload": 50000000,
      "maxConcurrentUpload": 4,
      "maxSizeRequest": 10000000,
      "maxConcurrentRequests": 4,
      "maxCallsInRequest": 16,
      "maxObjectsInGet": 500,
      "maxObjectsInSet": 500,
      "collationAlgorithms": ["i;ascii-numeric", "i;unicode-casemap"]
    },
    "urn:ietf:params:jmap:mail": {
      "maxMailboxesPerEmail": 10,
      "maxMailboxDepth": 10,
      "emailQuerySortOptions": ["receivedAt", "sentAt", "subject", "size"]
    },
    "urn:ietf:params:jmap:submission": {},
    "urn:ietf:params:jmap:vacationresponse": {},
    "urn:ietf:params:jmap:websocket": {
      "url": "wss://mail.example.com/jmap/ws/",
      "supportsPush": true
    }
  },
  "accounts": {
    "A1": {
      "name": "alice@example.com",
      "isPersonal": true,
      "isReadOnly": false,
      "accountCapabilities": {
        "urn:ietf:params:jmap:mail": {},
        "urn:ietf:params:jmap:submission": {}
      }
    }
  },
  "primaryAccounts": {
    "urn:ietf:params:jmap:mail": "A1",
    "urn:ietf:params:jmap:contacts": "A1"
  },
  "username": "alice@example.com",
  "apiUrl": "https://mail.example.com/.well-known/jmap",
  "downloadUrl": "https://mail.example.com/jmap/download/{accountId}/{blobId}/{name}?type={type}",
  "uploadUrl": "https://mail.example.com/jmap/upload/{accountId}/",
  "eventSourceUrl": "https://mail.example.com/jmap/eventsource/?types={types}&closeafter={closeafter}&ping={ping}",
  "state": "session-state-123"
}
```

关键字段：

- `capabilities`：服务器全局支持的能力；
- `accounts`：当前凭据可访问的账户；
- `primaryAccounts`：某能力默认使用哪个账户；
- `apiUrl`：POST 方法调用的地址；
- `uploadUrl` / `downloadUrl`：URI Template（RFC 6570）形式的 blob 端点；
- `eventSourceUrl`：SSE 推送地址；
- `state`：Session 状态，用于发现账户变化。

所有 HTTP 请求必须使用 HTTPS，且必须认证（RFC 8620 明确要求）。

## Capabilities：能力协商

JMAP 用 URI 标识能力，例如：

| Capability URI | 含义 | 规范 |
|---|---|---|
| `urn:ietf:params:jmap:core` | 核心方法、blob 基础、push | RFC 8620 |
| `urn:ietf:params:jmap:mail` | 邮件数据模型 | RFC 8621 |
| `urn:ietf:params:jmap:submission` | 邮件提交 | RFC 8621 |
| `urn:ietf:params:jmap:vacationresponse` | 自动回复 | RFC 8621 |
| `urn:ietf:params:jmap:websocket` | WebSocket 绑定 | RFC 8887 |
| `urn:ietf:params:jmap:blob` | Blob 扩展方法 | RFC 9404 |
| `urn:ietf:params:jmap:quota` | 配额 | RFC 9425 |
| `urn:ietf:params:jmap:contacts` | 通讯录 | RFC 9610 |
| `urn:ietf:params:jmap:sieve` | Sieve 脚本管理 | RFC 9661 |
| `urn:ietf:params:jmap:mdn` | MDN 处理 | RFC 9007 |
| `urn:ietf:params:jmap:smime` | S/MIME 签名验证 | RFC 9219 |
| `urn:ietf:params:jmap:share` | 共享 | RFC 9670 |

客户端在请求的 `using` 中声明本次要使用的能力；服务器只处理这些能力定义的方法与参数。若客户端不认识服务器返回的某项能力，应忽略。

这与 IMAP 的 `CAPABILITY` + `ENABLE` 相比，表达更结构化，也更易于 IANA 注册。

## 方法调用：请求与响应

JMAP 的核心是一个 POST 请求，包含一组有序的方法调用。

```http
POST /.well-known/jmap HTTP/1.1
Host: mail.example.com
Authorization: Bearer $TOKEN
Content-Type: application/json
```

```json
{
  "using": [
    "urn:ietf:params:jmap:core",
    "urn:ietf:params:jmap:mail"
  ],
  "methodCalls": [
    ["Mailbox/query", {
      "accountId": "A1",
      "filter": { "role": "inbox" }
    }, "c1"],
    ["Email/query", {
      "accountId": "A1",
      "filter": {
        "inMailbox": { "resultOf": "c1", "path": "/ids/0" }
      },
      "sort": [{ "property": "receivedAt", "isAscending": false }],
      "limit": 10
    }, "c2"],
    ["Email/get", {
      "accountId": "A1",
      "ids": { "resultOf": "c2", "path": "/ids" },
      "properties": ["id", "subject", "from", "receivedAt", "preview"]
    }, "c3"]
  ]
}
```

每个方法调用是一个三元组：

```text
[ methodName, argumentsObject, callId ]
```

响应：

```json
{
  "sessionState": "session-state-123",
  "methodResponses": [
    ["Mailbox/query", {
      "accountId": "A1",
      "ids": ["MBX_INBOX"],
      "total": 1,
      "state": "mailbox-state-9"
    }, "c1"],
    ["Email/query", {
      "accountId": "A1",
      "ids": ["E1", "E2", "E3"],
      "total": 342,
      "state": "email-state-42"
    }, "c2"],
    ["Email/get", {
      "accountId": "A1",
      "state": "email-state-42",
      "list": [ /* Email 对象 */ ],
      "notFound": []
    }, "c3"]
  ]
}
```

要点：

- 服务端按顺序处理调用；
- 响应顺序与处理顺序一致；
- 后续调用可通过 `resultOf` 引用前面调用的返回；
- `sessionState` 若变化，客户端应重新拉取 Session。

## 引用、createdIds 与本地 Id

JMAP 允许在一个请求里 chaining：

```json
["Email/query", {...}, "q"],
["Email/get", {
  "ids": { "resultOf": "q", "path": "/ids/*" }
}, "g"]
```

`resultOf` 结构：

```json
{
  "resultOf": "callId",
  "path": "/ids/0",
  "default": null
}
```

创建时可用 `createdIds` 引用同一请求中刚创建的对象：

```json
{
  "using": ["urn:ietf:params:jmap:mail"],
  "createdIds": {},
  "methodCalls": [
    ["Mailbox/set", {
      "accountId": "A1",
      "create": {
        "m1": { "name": "Projects" }
      }
    }, "c1"],
    ["Email/set", {
      "accountId": "A1",
      "create": {
        "e1": {
          "mailboxIds": { "#m1": true },
          "subject": "Draft",
          "bodyValues": { "b1": { "value": "Hello" } },
          "textBody": [{ "partId": "b1", "type": "text/plain" }]
        }
      }
    }, "c2"]
  ]
}
```

`#m1` 是客户端给的本地 Id 引用。服务端在响应里返回 `createdIds` 映射，把 `#m1` 对应到真实 Id。

## 标准方法族

RFC 8620 定义了通用方法模式，RFC 8621 把它们应用到 Email、Mailbox 等数据类型：

### `/get`

返回指定 Id 的对象：

```json
["Email/get", {
  "accountId": "A1",
  "ids": ["E1", "E2"],
  "properties": ["id", "subject", "from", "receivedAt"],
  "bodyProperties": ["partId", "blobId", "size", "name"]
}, "g1"]
```

响应包含 `list`、`notFound`、`state`。

### `/changes`

增量同步核心：

```json
["Email/changes", {
  "accountId": "A1",
  "sinceState": "email-state-42",
  "maxLength": 100
}, "ch1"]
```

响应：

```json
["Email/changes", {
  "accountId": "A1",
  "oldState": "email-state-42",
  "newState": "email-state-43",
  "hasMoreChanges": false,
  "created": ["E4"],
  "updated": ["E2"],
  "destroyed": ["E3"]
}, "ch1"]
```

如果 `hasMoreChanges` 为 true，客户端继续用 `newState` 请求下一批。

这是 JMAP 相对 IMAP 的关键优势：客户端缓存 state，只取差异，而不是反复枚举邮箱。

### `/set`

创建、更新、删除对象：

```json
["Email/set", {
  "accountId": "A1",
  "update": {
    "E1": { "keywords": { "$seen": true } }
  },
  "destroy": ["E2"]
}, "s1"]
```

响应分为 `created`、`updated`、`destroyed`、`notCreated`、`notUpdated`、`notDestroyed`。每个错误带 `type` 与描述，例如 `invalidPatch`、`stateMismatch`、`overQuota`。

### `/query` 与 `/queryChanges`

`/query` 返回匹配过滤与排序条件的 Id 列表：

```json
["Email/query", {
  "accountId": "A1",
  "filter": {
    "and": [
      { "inMailbox": "MBX_INBOX" },
      { "hasKeyword": "$unseen" },
      { "from": "boss@example.com" }
    ]
  },
  "sort": [{ "property": "receivedAt", "isAscending": false }],
  "limit": 50
}, "q1"]
```

`/queryChanges` 返回相对于旧 state 的 Id 增减，避免全量重排。

### `/copy`

跨账户复制对象（如把邮件从共享账户复制到个人账户）。

### `Blob/copy`

在账户间复制二进制对象。

## 错误模型

方法级错误放在响应的 `notCreated` / `notUpdated` 等结构中，并带类型：

- `invalidArguments`；
- `invalidResultReference`；
- `unknownMethod`；
- `unknownCapability`；
- `stateMismatch`；
- `notFound`；
- `overQuota`；
- `forbidden`；
- `rateLimit`；
- `serverFail`。

错误类型也可注册为 URN。与 IMAP 的 `NO [ALERT]`/`BAD` 相比，JMAP 错误更结构化，客户端能精确决定重试、提示或降级。

## 邮件数据模型（RFC 8621）

RFC 8621 定义了以下主要数据类型：

| 类型 | 说明 |
|---|---|
| Mailbox | 文件夹，支持角色、层级、共享 |
| Thread | 会话线程 |
| Email | 邮件对象 |
| EmailDelivery | 投递状态 |
| SearchSnippet | 搜索摘要 |
| Identity | 发件身份 |
| EmailSubmission | 提交发送请求 |
| VacationResponse | 自动回复设置 |

### Mailbox

Mailbox 不是简单的名字：

```json
{
  "id": "MBX_INBOX",
  "name": "INBOX",
  "parentId": null,
  "role": "inbox",
  "sortOrder": 0,
  "totalEmails": 342,
  "unreadEmails": 7,
  "totalThreads": 210,
  "unreadThreads": 5,
  "myRights": {
    "mayReadItems": true,
    "mayAddItems": true,
    "mayRemoveItems": true,
    "maySetSeen": true,
    "maySetKeywords": true,
    "mayCreateChild": true,
    "mayRename": true,
    "mayDelete": true,
    "maySubmit": true
  },
  "isSubscribed": true
}
```

`role` 是特殊用途标识：`inbox`、`sent`、`drafts`、`trash`、`junk`、`archive`、`flagged`。这比 IMAP 的 `SPECIAL-USE` 更统一。

### Email 与多邮箱归属

JMAP 中 Email 的 Id 在邮箱间移动时不变，且可同时属于多个 Mailbox（`mailboxIds` 是 Id→boolean 映射）。这使「标签」模型成为一等公民，而不是 Gmail 私有扩展。

重要属性：

- `id`、`blobId`、`threadId`；
- `mailboxIds`、`keywords`；
- `from`、`to`、`cc`、`bcc`、`replyTo`、`sender`；
- `subject`、`sentAt`、`receivedAt`；
- `hasAttachment`、`size`；
- `bodyStructure`、`bodyValues`；
- `attachments`、`attachedMessages`；
- `headers`、`header:...`；
- `textBody`、`htmlBody`。

系统关键字包括：

- `$seen`；
- `$flagged`；
- `$answered`；
- `$draft`；
- `$forwarded`；
- `$junk`；
- `$notjunk`；
- `$phishing`；
- `$important`；
- `$deleted`。

### 正文与附件

JMAP 把 MIME 结构拆解为 JSON 描述的 `bodyStructure`：

```json
{
  "partId": "p1",
  "type": "text/plain",
  "subtype": null,
  "name": null,
  "charset": "UTF-8",
  "disposition": "inline",
  "cid": null,
  "language": ["zh-CN"],
  "location": null,
  "size": 123,
  "blobId": "blob-abc",
  "copies": null
}
```

客户端通过 `Email/get` 的 `bodyProperties` 请求正文元信息，再通过 `downloadUrl` 下载 blob，或在请求中直接取 `bodyValues.value`。

### 发送邮件：EmailSubmission

JMAP 发信分两步：

1. 创建/保存 Email（通常在 Drafts）；
2. 创建 EmailSubmission。

```json
[
  ["Email/set", {
    "accountId": "A1",
    "create": {
      "draft1": {
        "mailboxIds": { "MBX_DRAFTS": true },
        "from": [{ "name": "Alice", "email": "alice@example.com" }],
        "to": [{ "name": "Bob", "email": "bob@example.net" }],
        "subject": "Hello from JMAP",
        "bodyValues": { "body1": { "value": "Hi Bob!" } },
        "textBody": [{ "partId": "body1", "type": "text/plain" }]
      }
    }
  }, "c1"],
  ["EmailSubmission/set", {
    "accountId": "A1",
    "create": {
      "send1": {
        "emailId": "#draft1",
        "identityId": "ID1",
        "envelope": {
          "from": "alice@example.com",
          "to": [{ "email": "bob@example.net" }]
        }
      }
    }
  }, "c2"]
]
```

服务器随后创建 `EmailDelivery` 对象记录投递状态。UUMail 的 SMTP 队列、DKIM 签名、DMARC 检查与重试机制在 JMAP 后端执行。

### Identity 与 VacationResponse

- `Identity`：用户的发件身份（姓名、地址、回复地址、HTML 签名、BCC）；
- `VacationResponse`：自动回复（启用、起止时间、主题、文本/HTML）。

这两个类型让客户端可以用统一 API 管理「我是谁」和「我不在时怎么回」。

## 推送与实时同步

JMAP 提供三种推送机制。

### Server-Sent Events（RFC 8620）

客户端连接 Session 中的 `eventSourceUrl`：

```text
GET /jmap/eventsource/?types=Email,Mailbox&closeafter=no&ping=300
Accept: text/event-stream
Authorization: Bearer $TOKEN
```

服务器推送：

```text
event: state
data: {"changed":{"A1":{"Email":"email-state-43","Mailbox":"mailbox-state-10"}}}

event: ping
data: {}
```

客户端收到 state 变化后，对变化的每类数据调用 `/changes` 拉取差异。

### WebSocket（RFC 8887）

Session 中声明：

```json
"urn:ietf:params:jmap:websocket": {
  "url": "wss://mail.example.com/jmap/ws/",
  "supportsPush": true
}
```

WebSocket 绑定的好处：

- 同一连接双向通信；
- 更低延迟；
- 减少 HTTP 连接开销；
- 可在连接上推送 state 事件。

UUMail 明确列出 WebSocket（RFC 8887）支持。

### PushSubscription

适合客户端不在线的场景：

1. 客户端向 JMAP 服务器注册一个 HTTPS URL（通常是 Web Push 服务商 URL）；
2. 服务器先发送 `PushVerification`；
3. 客户端用验证码确认订阅；
4. 之后服务器在状态变化时向该 URL POST 通知；
5. 通知可用 Web Push 加密（RFC 8291）保护。

RFC 9749 又增加了 VAPID 支持，让服务器可以声明自己是合法的 Web Push 发送方。

UUMail 文档说明其 JMAP 推送支持 SSE、WebSocket 与 PushSubscription 三种机制。

## Blob 管理（RFC 9404）

RFC 8620 基础协议已有 `Blob/copy` 与 HTTP 上传/下载端点。RFC 9404 扩展了：

- `Blob/upload`：在 JMAP 方法调用中内联上传；
- `Blob/get`：按偏移读取 blob；
- 反向查找：找出哪些数据类型引用了某 blob。

capability：

```json
"urn:ietf:params:jmap:blob": {
  "maxSizeBlobSet": 50000000,
  "supportedTypeNames": ["Mailbox", "Thread", "Email"],
  "supportedDigestAlgorithms": ["sha", "sha-256"]
}
```

这对附件管理、去重、扫描与迁移非常有用。

## 配额（RFC 9425）

RFC 9425 定义 `Quota` 对象，让客户端读取账户、邮箱或域的存储配额：

```json
["Quota/get", {
  "accountId": "A1",
  "ids": ["Q1"]
}, "q1"]
```

返回：

```json
{
  "id": "Q1",
  "name": "Storage",
  "used": 123456789,
  "limit": 1048576000
}
```

这让客户端能像 IMAP 的 `QUOTA` 扩展一样展示容量，但数据结构统一。

## 通讯录（RFC 9610）与 JSContact（RFC 9553）

RFC 9610 定义 JMAP Contacts 数据模型，使用 JSContact（RFC 9553）作为卡片格式。JSContact 是 JSON 结构，目标是成为比 vCard 更无歧义、可扩展的通讯录数据模型。

UUMail 列出“通讯录 JMAP（RFC 9610）”，同时也支持 CardDAV（RFC 6352）。这意味着同一份联系人数据可以通过 JMAP 或 CardDAV 访问。

## 日历 JMAP（草案）与 CalDAV

JMAP Calendars 目前仍是 IETF 草案（如 `draft-ietf-jmap-calendars-32`），但 UUMail 已列出实现。它定义：

- Calendar；
- CalendarEvent；
- 提醒与参与者和 iTIP 日程安排；
- 与 CalDAV 数据互操作。

CalDAV（RFC 4791）与日程扩展（RFC 6638）仍是主流标准。JMAP 日历的价值在于统一 API 与 push/增量同步。

## 为什么还有 WebDAV：文件存储与权限

邮件、日历、通讯录都有了 JSON 时代的协议，为什么还需要一个基于 XML 的老协议 **WebDAV（RFC 4918）**？因为有一类需求 JMAP 核心规范没有覆盖：**把文件当作可共享、可锁定、可设置权限的远程资源**。

WebDAV 是 HTTP 的扩展，把 HTTP 从「读/写网页」变成「远程文件系统」：

- `PROPFIND`：查询资源属性（作者、大小、修改时间）；
- `GET` / `PUT`：下载/上传文件；
- `MKCOL`：创建集合（目录）；
- `COPY` / `MOVE`：复制/移动；
- `LOCK` / `UNLOCK`：深度 0/无限锁定，防止多人同时编辑冲突；
- `REPORT`：批量查询。

**与 CalDAV / CardDAV 的关系**：CalDAV（RFC 4791）与 CardDAV（RFC 6352）本身就是 WebDAV 的扩展——它们用 WebDAV 的资源模型存 `.ics` 日历和 `.vcf` 联系人。所以一台服务器同时支持 WebDAV/CalDAV/CardDAV，可以共用一套资源与权限基础设施。这也是 UUMail 把它们放在同一个进程里的原因。

**安全如何保障**：

- **传输**：WebDAV 必须跑在 HTTPS 上（Basic 认证在明文下等于裸奔）；
- **认证**：复用 OAuth 2.0 / OIDC、LDAP 或内置账户体系，不再依赖 HTTP Basic 明文密码；
- **授权**：**WebDAV ACL（RFC 3744）** 定义细粒度权限——谁可以读、写、锁定、创建子资源、管理权限；私有资源用 principal（用户/组）与 ACE（访问控制项）表达；
- **锁机制**：`LOCK` 防止并发写冲突，服务端管理锁令牌；
- **与邮箱权限统一**：UUMail 里 WebDAV 资源与 JMAP 共享（RFC 9670）共享同一套 ACL，避免「邮箱权限一套、文件权限另一套」的割裂。

**与 JMAP 文件扩展的关系**：JMAP 有 `draft-ietf-jmap-filenode` 草案（UUMail 也列出支持），用统一 JSON 模型表达文件节点；但目前成熟度和客户端支持都不如 WebDAV。现实做法是两者共存：老客户端（macOS Finder、Windows 网络文件夹、DAV 客户端）走 WebDAV，新客户端走 JMAP 文件模型。

## Sieve 脚本（RFC 9661）

RFC 9661 定义了 `SieveScript` 对象，让客户端通过 JMAP 管理服务器端的 Sieve 脚本：

- `SieveScript/get`；
- `SieveScript/set`；
- `SieveScript/query`；
- `SieveScript/validate`。

UUMail 同时支持 ManageSieve（RFC 5804）与 JMAP Sieve（RFC 9661），还提供所有已注册的 Sieve 扩展。CHANGELOG 提到 JMAP 报告无效脚本为 `invalidSieve`，说明实现相当细致。

## 共享（RFC 9670）与 MDN / S/MIME

- **RFC 9670（JMAP Sharing）**：定义可复用的共享数据模型，支持把邮箱、日历等共享给其他用户，并带权限；
- **RFC 9007（MDN with JMAP）**：`MDN/send` 与 `MDN/parse`，处理已读回执；
- **RFC 9219（S/MIME Signature Verification）**：服务器返回 S/MIME 签名验证状态；
- **RFC 9661**：Sieve 管理；
- **RFC 9219 / 9936 / 9980**：S/MIME 与 OpenPGP 的后量子相关扩展（UUMail 提及）。

## Stalwart：从开源项目到 UUMail

JMAP 要落地，必须有服务端实现。除了 Fastmail 自己使用的 Cyrus IMAP，另一个重要角色是 **Stalwart**。

### Stalwart Labs 与 Stalwart 项目

- **公司**：Stalwart Labs 成立于 **2019 年 7 月**，创始人此前有三十多年邮件与企业软件经验；
- **开发**：Stalwart 邮件服务器始于 **2021 年 9 月**，**2022 年 9 月**首次公开发布；
- **定位**：一个用 **Rust** 编写的「单体式邮件与协作服务器」，把 JMAP、IMAP4、POP3、SMTP、CalDAV、CardDAV、WebDAV 放进同一个产品，内置反垃圾与反钓鱼过滤，强调安全默认值与从一开始设计的集群能力；
- **采用**：官方称用户包括政府、大学、托管服务商、邮件服务商与各类企业；
- **热度**：GitHub 上星标过万的邮件服务器项目之一。

### 许可证：AGPL 社区版 + 商业企业版

上游 Stalwart 采用**双许可**：

| 版本 | 许可 | 特点 |
|---|---|---|
| Community | AGPL-3.0 | 自由使用/修改/分发，修改版对外提供网络服务须开放源码 |
| Enterprise | SELv2（专有） | 商业授权，免 AGPL 义务，含多租户、SCIM、AI 垃圾过滤、仪表盘、实时追踪、分片/只读副本等 |

源码仓库中每个文件都带 SPDX 许可标记，默认编译包含 `enterprise` feature。

### UUMail（悠邮）从哪里来

**UUMail 是 Stalwart 社区版的独立 fork**，由 LeisureLinux 维护：

- 克隆点：上游 v1.2.1（2026-11-25）；
- 目标：得到一份**完全开源、无商业授权依赖**的邮件服务器；
- 做法：删除 66 个纯 SEL 专有源文件、2123 个 SEL 代码片段、32 个 WebUI 企业功能文件，统一 SPDX 为 `AGPL-3.0-only`，默认 feature 改为 `["rocks", "keep", "exchange"]`；
- 增强：内置简体中文 WebUI（676 条文案），移除 Docker 部署，改为单二进制 + 一键安装脚本；
- 结果：保留全协议支持、反垃圾、加密、搜索、Web 管理等社区版能力，同时新增 Exchange 协议族支持。

UUMail 里那些 JMAP 能力（RFC 8621/9661、WebSocket、Blob、Quota、Contacts、Sieve、Sharing）都是从 Stalwart 社区版继承而来。理解这条血缘，就能理解为什么 UUMail 的协议覆盖面这么广、又为什么它没有 license key 与 AI 垃圾过滤等企业功能——那是有意移除的。

## UUMail 中的 JMAP 实现全景

根据 UUMail，其 JMAP 支持包括：

- 邮件 JMAP（RFC 8621）；
- Sieve 脚本 JMAP（RFC 9661）；
- JMAP 对象元数据草案（覆盖邮件、邮箱、日历、通讯录、文件、Sieve）；
- WebSocket（RFC 8887）；
- Blob 管理（RFC 9404）；
- 配额（RFC 9425）；
- 日历 JMAP 草案；
- 通讯录 JMAP（RFC 9610）；
- 文件存储 JMAP 草案；
- JMAP 共享（RFC 9670）。

CHANGELOG 中还能看到细节层面的持续打磨：

- `/get` 方法对重复 Id 去重；
- `Mailbox/set` 拒绝同级同名邮箱；
- `Email/set` 用 `invalidPatch` 拒绝过深或冲突的 patch；
- JMAP 将无效 Sieve 脚本报告为 `invalidSieve`；
- `MDN/send`、`MDN/parse` 与 capability `urn:ietf:params:jmap:mdn`；
- `x:MailRule`、`x:CalendarSettings` 等扩展对象。

这些内容说明：现代 JMAP 服务器不只是实现两个 RFC，而是一个围绕统一数据模型持续扩展的生态。

## JMAP 的优势、局限与适用边界

### 优势

- 减少往返，弱网环境下更快；
- 增量同步精确高效；
- JSON/Web 原生，前端与自动化工具友好；
- 邮件、日历、通讯录统一模型；
- 推送机制完整；
- capability 扩展清晰。

### 局限

- 客户端生态仍不如 IMAP 广泛；
- 很多老设备、企业软件只认 POP3/IMAP/EAS/EWS；
- 大附件与原始 MIME 仍需 blob 与标准格式配合；
- 服务器端实现复杂，需要同时保留 SMTP/DAV/Exchange 后端；
- 运维排障工具链不如 IMAP 成熟。

### 现实定位

JMAP 最适合：

- 新建的 Webmail / 移动 App；
- 自托管现代邮件服务器；
- 需要统一邮件/日历/通讯录 API 的产品；
- AI Agent、自动化脚本、集成平台；
- 弱网、高延迟、高 RTT 场景。

它不必、也不太可能在短期内消灭 IMAP。更现实的架构是共存：UUMail 在一个后端数据模型上同时暴露 IMAP、POP3、JMAP、EWS、EAS 与 DAV。

## 小结

JMAP 的本质是「把邮箱变成一套现代化 API」：

- Session 负责发现；
- capability 负责协商；
- methodCalls 负责批处理；
- state + `/changes` 负责增量同步；
- SSE/WebSocket/PushSubscription 负责推送；
- blob URL 负责二进制；
- 统一数据类型负责邮件、联系人、日历、文件与规则。

下一章我们把全书中出现的 RFC 整理成索引，方便查阅。
