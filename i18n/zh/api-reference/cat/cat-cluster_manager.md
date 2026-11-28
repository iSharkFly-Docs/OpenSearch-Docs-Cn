---
layout: default
title: CAT 集群管理器
parent: CAT API
redirect_from:
 - /opensearch/rest-api/cat/cat-master/
nav_order: 30
has_children: false
---

# CAT 集群管理器
**1.0 版本引入**
{: .label .label-purple }

CAT 集群管理器操作列出帮助识别选举的集群管理器节点的信息。

## 示例

```
GET _cat/cluster_manager?v
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET _cat/cluster_manager
```

## URL 参数

所有 CAT 集群管理器 URL 参数都是可选的。

除了[通用 URL 参数]({{site.url}}{{site.baseurl}}/api-reference/cat/index)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。

## 响应

```json
id                     |   host     |     ip     |   node
ZaIkkUd4TEiAihqJGkp5CA | 172.18.0.3 | 172.18.0.3 | opensearch-node2
```
