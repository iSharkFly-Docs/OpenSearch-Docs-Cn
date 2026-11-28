---
layout: default
title: 删除索引
parent: 索引 API
nav_order: 35
redirect_from:
  - /opensearch/rest-api/index-apis/delete-index/
---

# 删除索引
**1.0 版本引入**
{: .label .label-purple }

如果你不再需要某个索引，可以使用删除索引 API 操作来删除它。

## 示例

```json
DELETE /sample-index
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
DELETE /<index-name>
```

## URL 参数

所有参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
allow_no_indices | 布尔值 | 是否忽略不匹配任何索引的通配符。默认为 true。
expand_wildcards | 字符串 | 将通配符表达式扩展到不同的索引。用逗号组合多个值。可用值为 all（匹配所有索引）、open（匹配打开的索引）、closed（匹配关闭的索引）、hidden（匹配隐藏索引）和 none（不接受通配符表达式），none 必须与 open、closed 或两者一起使用。默认为 open。
ignore_unavailable | 布尔值 | 如果为 true，OpenSearch 不在响应中包含缺失或关闭的索引。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间。默认为 `30s`。
timeout | 时间 | 等待响应返回的时间。默认为 `30s`。


## 响应
```json
{
  "acknowledged": true
}
```
