---
layout: default
title: CAT 恢复
parent: CAT API

nav_order: 50
has_children: false
redirect_from:
- /opensearch/rest-api/cat/cat-recovery/
---

# CAT 恢复
**1.0 版本引入**
{: .label .label-purple }

CAT 恢复操作列出所有已完成和正在进行的索引和分片恢复。

## 示例

```
GET _cat/recovery?v
```
{% include copy-curl.html %}

要仅查看特定索引的恢复，请在查询后添加索引名称。

```
GET _cat/recovery/<index>?v
```
{% include copy-curl.html %}

如果你想获取多个索引的信息，请用逗号分隔索引：

```json
GET _cat/recovery/index1,index2,index3
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET _cat/recovery
```

## URL 参数

所有 CAT 恢复 URL 参数都是可选的。

除了[通用 URL 参数]({{site.url}}{{site.baseurl}}/api-reference/cat/index)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
active_only | 布尔值 | 是否仅包含正在进行的分片恢复。默认为 false。
bytes | 字节大小 | 指定字节大小的单位。例如，`7kb` 或 `6gb`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。
detailed | 布尔值 | 是否包含有关分片恢复的详细信息。默认为 false。
time | 时间 | 指定时间单位。例如，`5d` 或 `7h`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。

## 响应

```json
index | shard | time | type | stage | source_host | source_node | target_host | target_node | repository | snapshot | files | files_recovered | files_percent | files_total | bytes | bytes_recovered | bytes_percent | bytes_total | translog_ops | translog_ops_recovered | translog_ops_percent
movies | 0 | 117ms | empty_store | done | n/a | n/a | 172.18.0.4 | odfe-node1 | n/a | n/a | 0 | 0 | 0.0% | 0 | 0 | 0 | 0.0% | 0 | 0 | 0 | 100.0%
movies | 0 | 382ms | peer | done | 172.18.0.4 | odfe-node1 | 172.18.0.3 | odfe-node2 | n/a | n/a | 1 | 1 |  100.0% | 1 | 208 | 208 | 100.0% | 208 | 1 | 1 | 100.0%
```
