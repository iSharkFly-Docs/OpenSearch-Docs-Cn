---
layout: default
title: CAT 段
parent: CAT API

nav_order: 55
has_children: false
redirect_from:
- /opensearch/rest-api/cat/cat-segments/
---

# CAT 段
**1.0 版本引入**
{: .label .label-purple }

CAT 段操作列出每个索引的 Lucene 段级别信息。

## 示例

```
GET _cat/segments?v
```
{% include copy-curl.html %}

要仅查看特定索引的段信息，请在查询后添加索引名称。

```
GET _cat/segments/<index>?v
```
{% include copy-curl.html %}

如果你想获取多个索引的信息，请用逗号分隔索引：

```
GET _cat/segments/index1,index2,index3
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET _cat/segments
```

## URL 参数

所有 CAT 段 URL 参数都是可选的。

除了[通用 URL 参数]({{site.url}}{{site.baseurl}}/api-reference/cat/index)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
bytes | 字节大小 | 指定字节大小的单位。例如，`7kb` 或 `6gb`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。


## 响应

```json
index | shard | prirep | ip | segment | generation | docs.count | docs.deleted | size | size.memory | committed | searchable | version | compound
movies | 0 | p | 172.18.0.4 | _0 | 0 | 1 | 0 | 3.5kb | 1364 | true | true | 8.7.0 | true
movies | 0 | r | 172.18.0.3 | _0 | 0 | 1 | 0 | 3.5kb | 1364 | true | true | 8.7.0 | true
```
