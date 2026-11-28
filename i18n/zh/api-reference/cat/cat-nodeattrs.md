---
layout: default
title: CAT 节点属性
parent: CAT API
nav_order: 35
has_children: false
redirect_from:
- /opensearch/rest-api/cat/cat-nodeattrs/
---

# CAT 节点属性
**1.0 版本引入**
{: .label .label-purple }

CAT 节点属性操作列出自定义节点的属性。

## 示例

```
GET _cat/nodeattrs?v
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET _cat/nodeattrs
```

## URL 参数

所有 CAT 节点属性 URL 参数都是可选的。

除了[通用 URL 参数]({{site.url}}{{site.baseurl}}/api-reference/cat/index)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
local | 布尔值 | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认为 false。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。


## 响应

```json
node | host | ip | attr | value
odfe-node2 | 172.18.0.3 | 172.18.0.3 | testattr | test
```
