---
layout: default
title: 远程集群信息
nav_order: 67
redirect_from: 
 - /opensearch/rest-api/remote-info/
---

# 远程集群信息
**1.0 版本引入**
{: .label .label-purple }

此操作为你为本地集群配置的任何远程 OpenSearch 集群提供连接信息，例如远程集群别名、连接模式（`sniff` 或 `proxy`）、种子节点的 IP 地址和超时设置。

响应比调用 `_cluster/settings` 更全面和有用，后者仅包括集群别名和种子节点。


## 路径和 HTTP 方法

```
GET _remote/info
```
{% include copy-curl.html %}

## 响应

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
