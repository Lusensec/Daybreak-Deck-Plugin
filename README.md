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
```

每个子目录对应一个插件，根目录直接放可导入的 `.zip` 包。仓库只托管 zip 文件，插件源码（`main.py`、`plugin.json`、`selftest.py` 等）仅本地保留，不随仓库上传。

## 插件列表

| 插件 | 目录 | 直接下载 | 说明 |
|---|---|---|---|
| RSSHub 订阅读取 | [RSSHub-plugin/](RSSHub-plugin/) | [RSSHub-plugin.zip](RSSHub-plugin/RSSHub-plugin.zip) | 通过 RSSHub 路由抓取订阅源，输出结构化条目列表 |
| 企业微信机器人 | [WeCom-plugin/](WeCom-plugin/) | [WeCom-plugin.zip](WeCom-plugin/WeCom-plugin.zip) | 通过群机器人 Webhook 推送文本或 Markdown 消息 |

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

输入输出参数概览，完整说明见 [WeCom-plugin/README.md](WeCom-plugin/README.md)。

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `webhook` | string | **是** | 群机器人 Webhook 地址，或其中的 `key` 值 |
| `msgtype` | enum | 否 | `text`（默认）/ `markdown` / `markdown_v2` |
| `content` | string | **是** | 消息内容，text 最长 2048 字节，markdown 最长 4096 字节 |
| `mentioned_list` | string | 否 | 提醒成员 userid，逗号分隔，`@all` 全员；仅 text |
| `mentioned_mobile_list` | string | 否 | 提醒成员手机号，逗号分隔；仅 text |

输出：`errcode`（返回码）、`errmsg`（返回信息）、`success`（是否成功）。每个机器人限 20 条/分钟。
