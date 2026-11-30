---
layout: default
title: 在跨集群搜索中使用可观测性应用
nav_order: 180
redirect_from:
  - /observing-your-data/cross-cluster-replication/
---

# 在跨集群搜索中使用可观测性应用

使用跨集群搜索，您可以从[事件分析]({{site.url}}{{site.baseurl}}/observing-your-data/event-analytics/)或可观测性工作空间中的日志页面查询远程 OpenSearch 集群中的索引。您在本地集群上运行管道处理语言（PPL）查询，本地集群将其转发到远程集群并返回合并的结果。

## 先决条件

在查询远程集群之前，请确保满足以下先决条件：

- 本地集群可以访问远程集群中至少一个节点的传输端口（默认为 `9300`）。
- 如果启用了 Security 插件，则用户在本地集群上具有 PPL 权限，并在远程集群上对查询的索引具有读取权限。有关更多信息，请参阅[设置权限]({{site.url}}{{site.baseurl}}/search-plugins/cross-cluster-search/#setting-permissions)。

## 连接到远程集群

在本地集群上，通过为其提供名称和一个或多个节点的地址来注册远程集群：

```json
PUT _cluster/settings
{
  "persistent": {
    "cluster.remote": {
      "my-remote-cluster": {
        "seeds": ["<remote-node-address>:9300"]
      }
    }
  }
}
```
{% include copy-curl.html %}

要验证连接，请发送以下请求：

```json
GET _remote/info
```
{% include copy-curl.html %}

当连接成功时，响应包含远程集群的 `"connected": true`。有关响应的更多信息，请参阅[远程集群信息]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/remote-info/)。

有关连接集群的更多信息，包括节点角色要求以及 Docker、Kubernetes 和代理设置示例，请参阅[跨集群搜索]({{site.url}}{{site.baseurl}}/search-plugins/cross-cluster-search/)。

## 查询远程集群

在 PPL 查询中，将远程索引指定为 `<remote-cluster-name>:<index-name>`。您可以在单个查询中查询多个集群，如下表所示。

| 查询 | 搜索 |
|:---|:---|
| `source = my-remote-cluster:application-logs` | `my-remote-cluster` 中的 `application-logs` 索引 |
| `source = *:application-logs` | 每个连接的远程集群中的 `application-logs` 索引 |
| `source = application-logs, my-remote-cluster:application-logs` | 本地集群和 `my-remote-cluster` 中的 `application-logs` 索引 |

### 使用事件分析

要在事件分析中查询远程集群，请按照以下步骤操作：

1. 在顶部菜单上，转到 **Observability** > **Logs**，然后选择 **Event Explorer**。
1. 在查询栏中，输入指定远程索引的 PPL 查询。例如，以下查询返回 `my-remote-cluster` 中 `application-logs` 索引的服务器错误：

   ```sql
   source = my-remote-cluster:application-logs | where status >= 500 | fields @timestamp, service, status, message
   ```
   {% include copy.html %}

1. 选择时间范围，然后选择 **Run**。

### 使用可观测性工作空间

在可观测性工作空间中，您可以在[日志]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/discover-logs/)页面上查询远程集群。数据集不能包含远程索引，因此您需要在查询中指定远程索引。

要在可观测性工作空间中查询远程集群，请按照以下步骤操作：

1. 在您的可观测性工作空间中，转到 **Logs**。
1. 选择一个数据集。
1. 在查询编辑器中，将 `source` 替换为远程索引，例如，`source = my-remote-cluster:application-logs | where status >= 500`。
1. 选择时间范围，然后运行查询。

## 常见问题

本节描述常见问题及其解决方案。

### 查询失败并显示 `no such index` 错误

如果远程索引上的 PPL 查询失败并显示 `no such index` 错误，即使该索引在远程集群上存在，请在本地集群上创建一个与远程索引具有相同名称和映射的空索引。查询将返回远程集群的文档，而不是本地索引的文档。

## 相关文档

- 有关设置示例和安全配置，请参阅[跨集群搜索]({{site.url}}{{site.baseurl}}/search-plugins/cross-cluster-search/)。
- 有关 PPL 限制和跨集群查询的身份验证详细信息，请参阅 [SQL 插件文档中的跨集群搜索](https://github.com/opensearch-project/sql/blob/main/docs/user/ppl/admin/cross_cluster_search.md)。
