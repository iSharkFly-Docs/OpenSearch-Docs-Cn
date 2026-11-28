---
layout: default
title: CAT 节点
parent: CAT API
nav_order: 40
has_children: false
redirect_from:
- /opensearch/rest-api/cat/cat-nodes/
---

# CAT 节点
**1.0 版本引入**
{: .label .label-purple }

CAT 节点操作列出节点级别的信息，包括节点角色和负载指标。

一些重要的节点指标包括 `pid`、`name`、`cluster_manager`、`ip`、`port`、`version`、`build`、`jdk`，以及 `disk`、`heap`、`ram` 和 `file_desc`。

## 示例

```
GET _cat/nodes?v
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET _cat/nodes
```

## URL 参数

所有 CAT 节点 URL 参数都是可选的。

除了[通用 URL 参数]({{site.url}}{{site.baseurl}}/api-reference/cat/index)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
bytes | 字节大小 | 指定字节大小的单位。例如，`7kb` 或 `6gb`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。
full_id | 布尔值 | 如果为 true，返回完整的节点 ID。如果为 false，返回缩短的节点 ID。默认为 false。
local | 布尔值 | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认为 false。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。
time | 时间 | 指定时间单位。例如，`5d` 或 `7h`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。
include_unloaded_segments | 布尔值 | 是否包含未加载到内存中的段的信息。默认为 false。


## 响应

```json
ip       |   heap.percent | ram.percent | cpu load_1m | load_5m | load_15m | node.role | node.roles |     cluster_manager |  name
10.11.1.225  |         31   |    32  | 0  |  0.00  |  0.00   | di  | data,ingest,ml  | - |  data-e5b89ad7
```
