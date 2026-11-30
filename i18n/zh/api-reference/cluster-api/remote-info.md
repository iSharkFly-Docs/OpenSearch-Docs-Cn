---
layout: default
title: 远程集群信息
parent: 集群 API
nav_order: 67
redirect_from: 
 - /opensearch/rest-api/remote-info/
 - /api-reference/remote-info/
---

# 远程集群信息 API
**1.0 版本引入**
{: .label .label-purple }

远程集群信息 API 检索在本地集群上配置的所有远程 OpenSearch 集群的连接详细信息。使用此 API 验证连接状态、检查连接模式（`sniff` 或 `proxy`）以及查看跨集群搜索配置的超时设置。

响应提供的详细信息比调用 `_cluster/settings` 更多，后者仅返回集群别名和种子节点地址。此 API 还报告活动连接数、连接模式以及在跨集群搜索期间是否跳过不可用的集群。

<!-- spec_insert_start
api: cluster.remote_info
component: endpoints
-->
## 端点
```json
GET /_remote/info
```
<!-- spec_insert_end -->

## 示例请求

以下示例检索有关所有已配置远程集群的信息：

<!-- spec_insert_start
component: example_code
rest: GET /_remote/info
-->
{% capture step1_rest %}
GET /_remote/info
{% endcapture %}

{% capture step1_python %}

response = client.cluster.remote_info()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

当没有配置远程集群时，响应为空对象：

```json
{ }
```

当在 `sniff` 模式下配置一个或多个远程集群时，响应包括由集群别名键入的连接详细信息：

```json
{
  "opensearch-cluster2": {
    "connected": true,
    "mode": "sniff",
    "seeds": [
      "172.28.0.2:9300"
    ],
    "num_nodes_connected": 1,
    "max_connections_per_cluster": 3,
    "initial_connect_timeout": "30s",
    "skip_unavailable": false
  }
}
```

当远程集群配置为 `proxy` 模式时，响应包括代理特定字段，而不是种子节点信息：

```json
{
  "opensearch-cluster3": {
    "connected": true,
    "mode": "proxy",
    "proxy_address": "192.168.1.50:9443",
    "num_proxy_sockets_connected": 5,
    "max_proxy_socket_connections": 18,
    "initial_connect_timeout": "30s",
    "skip_unavailable": true
  }
}
```

## 响应体字段

响应是一个 JSON 对象，其中每个键都是远程集群别名。下表描述了每个集群条目中的字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `connected` | Boolean | 指示是否至少存在一个到远程集群的活动连接。 |
| `mode` | String | 为远程集群配置的连接模式。有效值为 `sniff`（通过种子地址发现节点）和 `proxy`（通过单个代理地址路由所有请求）。 |
| `initial_connect_timeout` | String | 建立到远程集群的初始连接的超时时间。 |
| `skip_unavailable` | Boolean | 指示在跨集群搜索请求期间远程集群不可访问时是否跳过它。当为 `true` 时，搜索仅从可用集群返回结果。当为 `false` 时，如果此集群不可用，则整个搜索请求失败。 |

以下字段仅在 `mode` 为 `sniff` 时出现。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `seeds` | Array of strings | 用于发现远程集群中节点的初始种子传输地址。 |
| `num_nodes_connected` | Integer | 本地集群当前与远程集群打开连接的节点数。 |
| `max_connections_per_cluster` | Integer | 本地集群维护到远程集群的最大连接数。 |

以下字段仅在 `mode` 为 `proxy` 时出现。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `proxy_address` | String | 路由所有到远程集群的连接的地址（主机和端口）。 |
| `num_proxy_sockets_connected` | Integer | 当前打开到代理地址的套接字连接数。 |
| `max_proxy_socket_connections` | Integer | 允许到代理地址的最大套接字连接数。 |
