# Daybreak Deck Plugin Collection

破晓·工具箱 插件 zip 包合集。

- GitHub：<https://github.com/Lusensec/Daybreak-Deck-Plugin>
- Gitee：<https://gitee.com/lusensec/Daybreak-Deck-Plugin>

## 仓库结构

```
README.md
RSSHub-plugin/
└── RSSHub-plugin.zip
WeCom-plugin/
└── WeCom-plugin.zip
Email-plugin/
└── Email-plugin.zip
```

每个子目录对应一个插件，根目录直接放可导入的 `.zip` 包。仓库只托管 zip 文件，插件源码（`main.py`、`plugin.json`、`selftest.py` 等）仅本地保留，不随仓库上传。

## 插件列表

| 插件 | 目录 | 直接下载 | 说明 |
|---|---|---|---|
| RSSHub 订阅读取 | [RSSHub-plugin/](RSSHub-plugin/) | [RSSHub-plugin.zip](RSSHub-plugin/RSSHub-plugin.zip) | 通过 RSSHub 路由抓取订阅源，输出结构化条目列表 |
| 企业微信机器人 | [WeCom-plugin/](WeCom-plugin/) | [WeCom-plugin.zip](WeCom-plugin/WeCom-plugin.zip) | 通过群机器人 Webhook 推送文本或 Markdown 消息 |
| 邮箱操作 | [Email-plugin/](Email-plugin/) | [Email-plugin.zip](Email-plugin/Email-plugin.zip) | 通过 SMTP/IMAP 发送邮件、读取邮件、标记已读未读 |

## 使用方式

1. 下载对应子目录中的 `.zip` 文件
2. 在破晓·工具箱中：**添加节点 → 首选节点 → 插件 → 导入 zip 包**
3. 选择下载的 zip 文件即可完成安装

## 参数说明（RSSHub-plugin）

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `base_url` | string | **是** | RSSHub 实例地址，如 `https://rsshub.app` |
| `route` | string | 否 | 路由路径，如 `/github/trending` |
| `limit` | integer | 否 | 条数上限，默认 20，最大 200 |

## 参数说明（WeCom-plugin）

输入输出参数概览。

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `webhook` | string | **是** | 群机器人 Webhook 地址，或其中的 `key` 值 |
| `msgtype` | enum | 否 | `text`（默认）/ `markdown` / `markdown_v2` |
| `content` | string | 否 | 消息内容，text 最长 2048 字节，markdown 最长 4096 字节 |
| `mentioned_list` | string | 否 | 提醒成员 userid，逗号分隔，`@all` 全员；仅 text |
| `mentioned_mobile_list` | string | 否 | 提醒成员手机号，逗号分隔；仅 text |

输出：`errcode`（返回码）、`errmsg`（返回信息）、`success`（是否成功）。每个机器人限 20 条/分钟。

## 参数说明（Email-plugin）

仅使用 Python 标准库（`smtplib` / `imaplib` / `email`）。包含 `send` / `read` / `mark` 三个工具。多数邮箱服务商（QQ、163、Gmail 等）需用「授权码」而非登录密码。

### send（发送邮件，SMTP）

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `smtp_host` | string | **是** | SMTP 服务器，如 `smtp.gmail.com` |
| `smtp_port` | integer | 否 | 端口，默认 `465` |
| `ssl` | boolean | 否 | 是否走 SSL，默认 `true`（对应 465） |
| `starttls` | boolean | 否 | `ssl=false` 时是否升级 STARTTLS，默认 `false`（对应 587） |
| `username` | string | **是** | 邮箱账号 |
| `password` | string | **是** | 密码或授权码 |
| `from_address` | string | 否 | 发件人地址，默认取 `username` |
| `to` | string | **是** | 收件人，逗号分隔 |
| `cc` / `bcc` | string | 否 | 抄送 / 密送，逗号分隔 |
| `subject` | string | **是** | 主题 |
| `body` | string | 否 | 正文 |
| `content_type` | enum | 否 | `text`（默认）/ `html` |
| `attachments` | array | 否 | 附件文件路径列表 |

输出：`success`（是否成功）、`message`（结果信息）、`to`（实际收件人）、`message_id`（邮件 ID）。

### read（读取邮件，IMAP）

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `imap_host` | string | **是** | IMAP 服务器，如 `imap.gmail.com` |
| `imap_port` | integer | 否 | 端口，默认 `993` |
| `ssl` | boolean | 否 | 是否走 SSL，默认 `true` |
| `username` | string | **是** | 邮箱账号 |
| `password` | string | **是** | 密码或授权码 |
| `folder` | string | 否 | 邮箱文件夹，默认 `INBOX` |
| `limit` | integer | 否 | 读取条数，默认 10，最大 200 |
| `unseen_only` | boolean | 否 | 仅读未读，默认 `false` |
| `since` | string | 否 | 起始日期 `YYYY-MM-DD` |

输出：`emails`（列表，每项含 `uid`/`subject`/`from`/`to`/`date`/`body`/`attachments`）、`total`（数量）、`account`、`folder`。

> 说明：部分服务商（QQ / 163 等）对大邮箱会把 `SEARCH` 结果拆成多条 `* SEARCH` 分块下发。插件会**聚合全部分块**并按首次出现顺序去重，`limit` 取其中最新的若干封，因此能正常取到最新邮件；IMAP 套接字带 30 秒超时，避免大邮箱检索卡死。`SEARCH` 被服务端拒绝（返回 `NO/BAD`）时会明确报出 `status` 与检索条件。

### mark（标记已读/未读，IMAP）

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `imap_host` / `imap_port` / `ssl` / `username` / `password` / `folder` | - | **是** | 同 read |
| `uids` | string | **是** | 邮件 UID，逗号分隔 |
| `status` | enum | 否 | `read`（默认）/ `unread` |

输出：`success`（是否成功）、`message`（结果信息）、`marked`（标记数量）。
