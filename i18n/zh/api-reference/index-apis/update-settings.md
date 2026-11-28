---
layout: default
title: 更新设置
parent: 索引 API
nav_order: 75
redirect_from:
  - /opensearch/rest-api/index-apis/update-settings/
---

# 更新设置
**1.0 版本引入**
{: .label .label-purple }

你可以使用更新设置 API 操作来更新索引级别的设置。你可以随时更改动态索引设置，但静态设置在索引创建后无法更改。有关静态和动态索引设置的更多信息，请参阅[创建索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/create-index/)。

除了静态和动态索引设置外，你还可以更新各个插件的设置。要获取可更新设置的完整列表，请运行 `GET <target-index>/_settings?include_defaults=true`。

## 示例

```json
PUT /sample-index1/_settings
{
  "index.plugins.index_state_management.rollover_skip": true,
  "index": {
    "number_of_replicas": 4
  }
}
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
PUT /<target-index>/_settings
```

## 查询参数

所有更新设置参数都是可选的。

参数 | 数据类型 | 描述
:--- | :--- | :---
allow_no_indices | 布尔值 | 是否忽略不匹配任何索引的通配符。默认为 `true`。
expand_wildcards | 字符串 | 将通配符表达式扩展到不同的索引。用逗号组合多个值。可用值为 `all`（匹配所有索引）、`open`（匹配打开的索引）、`closed`（匹配关闭的索引）、`hidden`（匹配隐藏索引）和 `none`（不接受通配符表达式），none 必须与 `open`、`closed` 或两者一起使用。默认为 `open`。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间。默认为 `30s`。
preserve_existing | 布尔值 | 是否保留现有索引设置。默认为 false。
timeout | 时间 | 等待连接返回的时间。默认为 `30s`。

## 请求正文

请求正文必须包含你要更新的所有索引设置。

```json
{
  "index.plugins.index_state_management.rollover_skip": true,
  "index": {
    "number_of_replicas": 4
  }
}
```

## 响应

```json
{
    "acknowledged": true
}
```
