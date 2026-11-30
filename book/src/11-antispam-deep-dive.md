# 反垃圾邮件机制深入：Rspamd、DNSBL、信誉、灰名单与限流

> 前面几章把反垃圾当作「一组功能」列过。本章把它拆开：一封邮件进来，DNSBL 怎么查、信誉怎么算、灰名单为什么有用、速率限制防的是什么、Rspamd 的符号与动作如何决策，以及 UUMail/Stalwart 与 Rspamd 到底是什么关系。

## 11.1 Rspamd 是什么

Rspamd 是一个高性能的开源邮件过滤系统与**邮件处理框架**。它作为独立守护进程运行在 MTA 旁边：

```text
Internet → MTA（Postfix/Sendmail/Exim/UUMail）
              │  Milter / HTTP JSON
              ▼
           Rspamd workers → DNS / Redis / Bayes / Lua 规则
              │  返回 score + action
              ▼
        MTA 执行：reject / greylist / add header / rewrite subject
```

关键设计：

- **事件驱动、非阻塞**：每个 worker 可并发扫描大量邮件；
- **完整的 Lua 脚本框架**：规则、模块、自定义逻辑都能用 Lua 写；
- **多 worker 架构**：normal worker（扫描）、proxy worker（Milter 桥接与负载均衡）、controller（WebUI/API）；
- **结果通过 HTTP/JSON 或 Milter 返回**，Rspamd 自己不投递邮件——决策由 MTA 执行。

Rspamd 和 SpamAssassin 是两代产品：SpamAssassin 用 Perl、规则文本配置、串行处理；Rspamd 用 C + Lua、Hyperscan 正则、异步 DNS，速度与并发能力显著更强。

## 11.2 处理流水线：五个阶段

Rspamd 把一封邮件分成五个阶段处理：

1. **Pre-filters（预过滤）**：最先运行，可做白名单短路、加载用户/域设置、DNS/rDNS/ASN 查询，配合 Redis 做限流与灰名单检查。Lua 里可 `task:set_pre_result("accept", "Trusted IP")` 提前结束；
2. **Filters（主规则）**：SPF/DKIM/DMARC 验证、正则匹配、内容规则、RBL 查询、fuzzy hash 检查；异步规则并发执行；
3. **Classifiers 与 Composites**：贝叶斯分类器给出统计分数，composites 把多个符号组合成元符号（meta-symbol）；
4. **Post-filters**：神经网络、灰名单决策、最终动作调整；
5. **Action decision**：按总分决定 `no action`、`greylist`、`add header`、`rewrite subject`、`reject`、`quarantine`、`discard`。

### 11.2.1 符号（Symbol）与权重

Rspamd 的每个规则命中后产生一个 **symbol**，带浮点权重（可正可负）：

```lua
symbol "RWL_SPAMHAUS_WL_IND" {
  weight = -0.7,
  description = "Sender listed at Spamhaus whitelist"
}
```

- 正数：垃圾倾向；负数：正常邮件倾向（白名单、DKIM 通过等）；
- `group`：符号分组（如 `dnsbl`、`dkim`、`bayes`），WebUI 按组展示；
- `one_shot`：同一规则多次命中只取最大权重，防止重复放大；
- `grow_factor`：同一规则重复命中时逐次放大权重，默认 1.0。

### 11.2.2 动作阈值

默认阈值（`local.d/actions.conf`）：

```lua
reject     = 15;   -- 直接拒绝
add_header = 6;    -- 标记 X-Spam，仍投递
greylist   = 4;    -- 灰名单（临时拒收）
```

模块可以用 `task:set_pre_result("soft reject", ...)` 强制动作，不受分数阈值约束——灰名单与限流就是这么工作的。

> 调优经验：误报多就调高 `add_header`；垃圾漏得多就调低，但保持 `greylist < add_header`。

## 11.3 DNSBL：实时黑名单如何工作

DNSBL（DNS-based Blackhole List / RBL）把「黑名单查询」变成 DNS 查询：

1. 取发件 IP，例如 `192.0.2.25`；
2. 反转字节并拼接黑名单域名：`25.2.0.192.sbl.spamhaus.org`；
3. 发起 A 记录查询；
4. 若返回 `127.0.0.x`，表示**已列出**，不同的末位代表不同原因；
5. 若 NXDOMAIN，表示未列出。

Rspamd 的 RBL 模块特点：

- **并行查询** 50+ 预配置列表，异步 I/O，不阻塞其它规则；
- 可按目标类型分别查询：**IP**（连接 IP、Received 头里的 IP）、**域名**（HELO、Mail From、rDNS）、**URL**（正文与 HTML 里的链接）、**邮件地址**；
- 每个列表可单独配置权重；
- 查询结果缓存，减少 DNS 压力。

常用列表（见附录 C.6.1）：Spamhaus ZEN/SBL/XBL/PBL/DBL、SURBL、URIBL、SpamCop、SORBS、Barracuda、CBL。

**注意合规**：Spamhaus 公共镜像有 Fair Use Policy，大流量或商业用途需订阅 Datafeed。配置时优先用 ZEN 一次查询代替 SBL+XBL+PBL 多次查询。

## 11.4 信誉（Reputation）如何工作

Rspamd 的 reputation 模块监控各类对象的历史行为，动态调整分数：

- 对象可以是 **IP、DKIM 签名域、SPF 域、URL、通用选择器**；
- 用 Redis 保存计数与分数，随用户标记（spam/ham）学习；
- **指数衰减**：旧数据逐渐失效，避免「一次 bad 永远 bad」；
- 高信誉对象自动白名单（`DKIM_ALLOW` 符号变得更负），低信誉对象加分；
- 已整合旧的 `ip_score` 模块。

示例配置片段：

```lua
-- local.d/groups.conf
group "reputation" {
  symbols = {
    "SENDER_REP_HAM"  { weight = -1.0; },
    "SENDER_REP_SPAM" { weight =  4.0; },
    "DKIM_REPUTATION" { weight =  1.0; },
  }
}
```

直观理解：DNSBL 回答「这个 IP 在不在坏名单」，信誉回答「这个对象长期的口碑怎么样」。前者是静态黑名单，后者是动态评分。

## 11.5 灰名单（Greylisting）如何工作

灰名单基于一个简单观察：**合法 MTA 遇到临时失败会自动重试；垃圾邮件机器人通常一次失败就放弃**。

Rspamd 的灰名单模块用 Redis 存两个哈希：

| 哈希 | 组成 |
|---|---|
| meta hash | SMTP envelope from + 排序后的所有收件人 + 掩码后的发件 IP |
| data hash | 正文前 `max_data_len`（默认 10KB）+ 主题 + 收件人 + MIME From |

IP 做掩码（IPv4 `/19`，IPv6 `/64`），避免同一 ISP 的下一跳被当成新发件人。

默认参数：

```lua
-- local.d/greylist.conf
expire  = 86400;  -- 哈希 24 小时后过期
timeout = 300;    -- 5 分钟内重试则放行
```

流程：

1. 首次来信：保存哈希，返回 `soft reject`（4xx 临时拒绝，如 451）；
2. 合法 MTA 几分钟后重试：哈希匹配且超过 timeout → 放行，并把三元组加入白名单；
3. 垃圾机器人不重试 → 永远进不来。

优点：对垃圾机器人极其有效，几乎零误报。缺点：引入几分钟延迟，对验证码/交易邮件不友好；可配 `whitelisted_ip` / `whitelist_domains_url` 跳过可信来源。

与服务端的「灰名单」概念对应：Exchange 没有内置灰名单，Postfix 常用 `postgrey`/`sqlgrey`，UUMail 内置灰名单（配置 `greylist_for` 与 `grey_list_expiry`），Rspamd 用 Redis 实现。

## 11.6 速率限制（Rate Limiting）

限流防的不是垃圾邮件，而是**账号被盗后疯狂发信**和**暴力枚举收件人**。

Rspamd 的 ratelimit 模块使用**令牌桶算法**，按选择器（IP、认证用户、收件人、自定义 selector）计数，用 Redis 存桶状态：

```lua
-- local.d/ratelimit.conf
rates {
  user = {
    bucket = {
      burst = 100;        -- 桶容量
      rate = "10 / 1m";   -- 每分钟补充 10 个
    }
  }
}
```

超过阈值时返回 `soft reject`，并可在 pre-filter 阶段短路。Rspamd 还支持多层阈值（soft/hard）。

与 MTA 层限流的区别：

| 层次 | 手段 | 防什么 |
|---|---|---|
| 连接层 | Postfix `smtpd_client_connection_rate_limit`、防火墙 | 连接洪泛 |
| 会话层 | Rspamd ratelimit、policyd-weight、postfwd | 认证用户发信过快、收件人枚举 |
| 内容层 | 分数阈值、灰名单 | 垃圾内容 |

UUMail 侧：README 提到「入站限流与过滤」「速率限制」与自动封禁扫描/攻击 IP，属于连接层与服务层；更细的按用户令牌桶可交给 Rspamd 或 MTA 策略服务。

## 11.7 Rspamd 的核心规则模块

| 模块 | 类型 | 作用 |
|---|---|---|
| `spf` / `dkim` / `dmarc` / `arc` | C | 邮件认证 |
| `bayes` | C | OSB-Bayes 贝叶斯统计分类 |
| `neural` | C | 神经网络分类 |
| `fuzzy_check` | C | 模糊哈希（已知垃圾的近似匹配） |
| `regexp` | C | Hyperscan 高性能正则 |
| `multimap` | Lua | 通用映射规则（IP/域名/邮箱/主题等） |
| `rbl` | Lua | DNS 黑名单查询 |
| `surbl` | Lua | URL 黑名单 |
| `phishing` | Lua | 钓鱼 URL 与同形异义域名 |
| `reputation` | Lua | IP/域/URL 信誉 |
| `greylist` | Lua | 灰名单 |
| `ratelimit` | Lua | 速率限制 |
| `mime_types` / `html` | C | MIME 结构与 HTML/文本比例 |
| `language` | C | 60+ 语言识别、混合字符集、CJK 支持 |
| `antivirus` | Lua | 调用 ClamAV 等外部 AV |
| `force_actions` | Lua | 按符号强制动作（如钓鱼直达 reject） |
| `composites` | 配置 | 把多个符号组合成元符号 |

中文邮件场景要特别关注 `language` 与 `bayes` 的 CJK 支持，以及把国内常见发信源加进白名单/黑名单映射。

## 11.8 UUMail / Stalwart 与 Rspamd 的关系（重要澄清）

这是本章最容易误解的地方。根据 UUMail 源码（包括 `crates/spam-filter/` 整个模块与 `crates/common/src/config/mailstore/spamfilter.rs`）核实：

**UUMail/Stalwart 并没有使用 Rspamd 的规则，也没有内置 Rspamd 集成。** 它用的是自己用 Rust 写的反垃圾引擎，能力包括：

- `analysis/`：from、replyto、received、headers、subject、mime、html、url、date、domain、ip、dmarc、messageid、rules、score 等分析器；
- `modules/`：dnsbl、pyzor、bayes classifier、expression（表达式规则）、html、sanitize；
- 配置层：`DnsBlConfig`、`PyzorConfig`、`grey_list_expiry`、`score`、`规则` 等。

这与 Rspamd 是**两套独立实现**，只是功能集合相似（都有 DNSBL、贝叶斯、灰名单、规则打分）。源码中没有任何 rspamd 引用。

### 那怎么把 Rspamd 接进来

UUMail 支持 **Milter 客户端**（`crates/common/src/config/smtp/session.rs` 中的 `Milter` 配置：host、port、TLS、连接/命令/DATA 超时、`tempfail_on_error` 等），因此可以：

```text
Internet → UUMail SMTP（内置过滤 + Milter 阶段）
                  │
                  ├── 内置 spam-filter：DNSBL/Pyzor/贝叶斯/规则/灰名单
                  │
                  └── Milter → Rspamd proxy worker（11332）
                                   │
                                   └── Rspamd 规则/RBL/信誉/灰名单/限流
```

配置要点：

- Rspamd proxy worker 以 milter 模式监听（默认 `localhost:11332`）；
- UUMail 的 `milter` 对象指向该地址，启用 TLS 或限制在本地网络；
- `temp_fail_on_error = true`：Rspamd 不可用时返回 4xx 让对方重试，而不是直接放行（fail-closed 倾向）；
- 注意两道过滤的**分数与动作不要冲突**：Rspamd 返回 reject 时 MTA 直接拒绝；UUMail 内置规则也在同一阶段运行。

所以准确表述是：**UUMail 提供了对接 Rspamd 的通道（Milter），而不是「利用 Rspamd 规则」——规则引擎各跑各的**。如果你的组织已经有一套成熟的 Rspamd 规则/训练数据，可以通过 Milter 把它接到 UUMail 前面；如果从零开始，UUMail 内置过滤器已经覆盖大部分常见需求。

## 11.9 典型部署组合

| 场景 | 推荐组合 |
|---|---|
| 中小企业自建 | UUMail 内置过滤（DNSBL + 贝叶斯 + 灰名单） |
| 已有 Rspamd 规则资产 | UUMail Milter → Rspamd proxy，规则复用 |
| 高性能网关 | Postfix + Rspamd（milter）+ ClamAV（ICAP/av） |
| 企业合规 | SEG（Symantec/Cisco）+ 内部 UUMail/Exchange，DLP 在 SEG |
| 研发/测试 | Rspamd WebUI 调规则，`rspamc` 命令行扫描样本 |

## 11.10 小结

- Rspamd 用「符号 + 权重 + 动作阈值」做决策，MTA 负责执行；
- DNSBL 是 DNS 查询式的实时黑名单，注意查询对象类型与 Fair Use Policy；
- 信誉是基于历史行为的动态评分，带指数衰减；
- 灰名单用「合法 MTA 会重试」这一特性过滤机器人，代价是几分钟延迟；
- 限流用令牌桶防账号被盗后滥发；
- Rspamd 核心模块覆盖认证、统计、模糊哈希、正则、RBL、信誉、灰名单、限流与 AV 对接；
- UUMail/Stalwart 用自研 Rust 反垃圾引擎，通过 Milter **可以对接** Rspamd，但不依赖它的规则。
