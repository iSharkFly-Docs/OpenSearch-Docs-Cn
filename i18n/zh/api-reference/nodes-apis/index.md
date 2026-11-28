---
layout: default
title: 节点 API
has_children: true
nav_order: 50
---

# 节点 API
**1.0 版本引入**
{: .label .label-purple }

节点 API 可以检索集群中各个节点的信息。

## 节点过滤器

使用 `<node-filters>` 参数过滤 API 响应中的目标节点集。

<style>
table th:first-of-type {
    width: 25%;
}
table th:nth-of-type(2) {
    width: 10%;
}
table th:nth-of-type(3) {
    width: 65%;
}
</style>

参数 | 类型 | 描述
:--- |:-------| :---
`<node-filters>` | 字符串 | OpenSearch 用于识别集群节点的解析机制的逗号分隔列表。

节点过滤器支持多种节点解析机制：

- 预定义常量：`_local`、`_cluster_manager` 或 `_all`。
- `nodeID` 的精确匹配
- `node-name`、`host-name` 或 `host-IP-address` 的简单区分大小写通配符模式匹配。
- 节点角色，其中 `<bool>` 值设置为 `true` 或 `false`：
  - `cluster_manager:<bool>` 指所有符合集群管理器条件的节点。
  - `data:<bool>` 指所有数据节点。
  - `ingest:<bool>` 指所有摄取节点。
  - `voting_only:<bool>` 指所有仅投票节点。
  - `ml:<bool>` 指所有机器学习（ML）节点。
  - `coordinating_only:<bool>` 指所有仅协调节点。
- 节点属性的简单区分大小写通配符模式匹配：`<node attribute*>:<attribute value*>`。通配符匹配模式可以同时在键和值中使用。

解析机制按客户端指定的顺序依次应用。每个机制规范可以添加或删除节点。

要仅从当选的集群管理器节点获取统计信息，请使用以下查询：

```json
GET /_nodes/_cluster_manager/stats
```
{% include copy-curl.html %}

要从仅数据节点获取统计信息，请使用以下查询：

```json
GET /_nodes/data:true/stats
```
{% include copy-curl.html %}

### 解析机制顺序

解析机制的顺序依次应用，每个都可以添加或删除节点。以下示例产生不同的结果。

要从除集群管理器节点之外的所有节点获取统计信息，请使用以下查询：

```json
GET /_nodes/_all,cluster_manager:false/stats
```
{% include copy-curl.html %}

但是，如果你切换解析机制，结果将包括所有集群节点，包括集群管理器节点：

```json
GET /_nodes/cluster_manager:false,_all/stats
```
{% include copy-curl.html %}
