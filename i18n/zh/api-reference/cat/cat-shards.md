---
layout: default
title: CAT 分片
parent: CAT API

nav_order: 60
has_children: false
redirect_from:
- /opensearch/rest-api/cat/cat-shards/
---

# CAT 分片
**1.0 版本引入**
{: .label .label-purple }

CAT 分片操作列出所有主分片和副本分片的状态以及它们的分布情况。

## 示例

```
GET _cat/shards?v
```
{% include copy-curl.html %}

要仅查看特定索引的分片信息，请在查询后添加索引名称。

```
GET _cat/shards/<index>?v
```
{% include copy-curl.html %}

如果你想获取多个索引的信息，请用逗号分隔索引：

```
GET _cat/shards/index1,index2,index3
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET _cat/shards
```

## URL 参数

所有 CAT 分片 URL 参数都是可选的。

除了[通用 URL 参数]({{site.url}}{{site.baseurl}}/api-reference/cat/index)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
bytes | 字节大小 | 指定字节大小的单位。例如，`7kb` 或 `6gb`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。
local | 布尔值 | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认为 false。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。
time | 时间 | 指定时间单位。例如，`5d` 或 `7h`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。


## 响应

```json
index | shard | prirep | state   | docs | store | ip |       | node
plugins | 0   |   p    | STARTED |   0  |  208b | 172.18.0.4 | odfe-node1
plugins | 0   |   r    | STARTED |   0  |  208b | 172.18.0.3 |  odfe-node2          
```
