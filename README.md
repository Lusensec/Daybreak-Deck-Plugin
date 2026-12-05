# Daybreak Deck Plugin Collection

破晓·工具箱 插件 zip 包合集。

每个子目录对应一个插件，内含可直接导入的 `.zip` 文件。

## 插件列表

| 插件 | 目录 | 说明 |
|---|---|---|
| RSSHub 订阅读取 | [RSSHub-plugin/](RSSHub-plugin/) | 通过 RSSHub 路由抓取订阅源，输出结构化条目列表 |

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
