---
layout: default
title: 索引存在
parent: 索引 API
nav_order: 50
redirect_from:
  - /opensearch/rest-api/index-apis/exists/
---

# 索引存在
**1.0 版本引入**
{: .label .label-purple }

索引存在 API 操作返回索引是否已存在。

## 示例

```json
HEAD /sample-index
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
HEAD /<index-name>
```

## URL 参数

所有参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
allow_no_indices | 布尔值 | 是否忽略不匹配任何索引的通配符。默认为 true。
expand_wildcards | 字符串 | 将通配符表达式扩展到不同的索引。用逗号组合多个值。可用值为 all（匹配所有索引）、open（匹配打开的索引）、closed（匹配关闭的索引）、hidden（匹配隐藏索引）和 none（不接受通配符表达式）。默认为 open。
flat_settings | 布尔值 | 是否以平面形式返回设置，这可以提高可读性，特别是对于深度嵌套的设置。例如，"index": { "creation_date": "123456789" } 的平面形式是 "index.creation_date": "123456789"。
include_defaults | 布尔值 | 是否将默认设置作为响应的一部分包含。此参数对于识别要更新的设置的名称和当前值很有用。
ignore_unavailable | 布尔值 | 如果为 true，OpenSearch 不搜索缺失或关闭的索引。默认为 false。
local | 布尔值 | 是否仅从本地节点而不是从集群管理器节点返回信息。默认为 false。


## 响应

索引存在 API 操作仅返回两个可能的响应代码之一：`200` -- 索引存在，`404` -- 索引不存在。
