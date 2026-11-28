---
layout: default
title: 按集群指标监控器
nav_order: 15
parent: 监控器
grand_parent: 告警
has_children: false
---

# 按集群指标监控器

_按集群指标监控器_是一种告警监控器，从单个集群收集和分析指标，提供对集群性能和健康状况的洞察。你可以设置告警来监控某些条件，例如：

- 集群健康状态达到黄色或红色。
- 集群级指标——例如 CPU 使用率和 JVM 内存使用率——达到指定阈值。
- 节点级指标——例如可用磁盘空间、JVM 内存使用率和 CPU 使用率——达到指定阈值。
- 存储的文档总数达到指定阈值。

## 创建集群指标监控器

要创建集群指标监控器，请按照以下步骤操作：

1. 选择 **告警** > **监控器** > **创建监控器**。
2. 选择 **按集群指标监控器** 选项。
3. 在查询部分，从下拉列表中选择 **请求类型**。
4. （可选）如果你想过滤 API 响应以仅使用某些路径参数，请在 **查询参数** 下输入这些参数。大多数可用于监控集群状态的 API 都支持其文档中描述的路径参数（例如，逗号分隔的索引名称列表）。
5. 在[触发器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/triggers/)部分，指示哪些条件将触发告警。触发条件自动填充 `painless ctx` 变量。例如，监视集群统计信息的集群监控器使用触发条件 `ctx.results[0].indices.count <= 0`，该条件根据查询返回的索引数量触发告警。要获得更多特异性，请添加 API 支持的任何其他 Painless 条件。要查看条件响应的示例，请选择 **预览条件响应**。
6. 在操作部分，指示当触发条件满足时你希望如何通知用户。
7. 选择 **创建**。你的新监控器出现在 **监控器** 列表中。

以下示例显示了集群指标监控器的配置。

<img src="{{site.url}}{{site.baseurl}}/images/cluster-metrics.png" alt="集群指标监控器" width="700"/>

## 支持的 API

触发条件使用以下 API 端点的响应。大多数可用于监控集群状态的 API 都支持路径参数（例如，逗号分隔的索引名称列表）。它们不支持查询参数。

- [_cluster/health]({{site.url}}{{site.baseurl}}/api-reference/cluster-health/)
- [_cluster/stats]({{site.url}}{{site.baseurl}}/api-reference/cluster-stats/)
- [_cluster/settings]({{site.url}}{{site.baseurl}}/api-reference/cluster-settings/)
- [_nodes/stats]({{site.url}}{{site.baseurl}}/opensearch/popular-api/#get-node-statistics)
- [_cat/indices]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-indices/)
- [_cat/pending_tasks]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-pending-tasks/)
- [_cat/recovery]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-recovery/)
- [_cat/shards]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-shards/)
- [_cat/snapshots]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-snapshots/)
- [_cat/tasks]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-tasks/)

## 限制 API 字段

如果你想从 API 响应中隐藏字段而不将它们公开用于告警，请重新配置告警插件内的 [supported_json_payloads.json](https://github.com/opensearch-project/alerting/blob/main/alerting/src/main/resources/org/opensearch/alerting/settings/supported_json_payloads.json) 文件。该文件作为你想在告警中使用的 API 字段的允许列表。默认情况下，所有 API 及其参数都可用于监控器和触发条件。

但是，你可以修改该文件，使集群指标监控器只能为引用的 API 创建。此外，只有在支持的文件中引用的字段才能创建触发条件。此 `supported_json_payloads.json` 允许为 `_cluster/stats` API 创建集群指标监控器，并为 `indices.shards.total` 和 `indices.shards.index.shards.min` 字段创建触发条件。

```json
"/_cluster/stats": {
  "indices": [
    "shards.total",
    "shards.index.shards.min"
  ]
}
```

## Painless 触发器

Painless 脚本定义集群指标监控器的触发器，类似于使用提取查询定义选项定义的按查询或按桶监控器。Painless 脚本由至少一个语句和你希望运行的任何其他函数组成。

集群指标监控器最多支持 **十个** 触发器。

在以下示例中，监控器配置为为两个集群 `cluster-1` 和 `cluster-2` 调用集群健康 API。当任一集群的 `status` 不是 `green` 时，触发条件将创建告警。

`script` 参数将 `source` 指向 Painless 脚本 `for (cluster in ctx.results[0].keySet()) if (ctx.results[0][cluster].status != \"green\") return true`。有关更多 `painless ctx` 变量选项，请参阅[触发器变量]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/triggers/#trigger-variables)。

```json
{
  "name": "集群健康监控器",
  "type": "monitor",
  "monitor_type": "query_level_monitor",
  "enabled": true,
  "schedule": {
    "period": {
      "unit": "MINUTES",
      "interval": 1
    }
  },
  "inputs": [
    {
      "uri": {
        "api_type": "CLUSTER_HEALTH",
        "path": "_cluster/health/",
        "path_params": "",
        "url": "http://localhost:9200/_cluster/health/",
        "cluster": ["cluster-1", "cluster-2"]
      }
    }
  ],
  "triggers": [
    {
      "query_level_trigger": {
        "id": "Tf_L_nwBti6R6Bm-18qC",
        "name": "黄色状态触发器",
        "severity": "1",
        "condition": {
          "script": {
            "source": "for (cluster in ctx.results[0].keySet()) if (ctx.results[0][cluster].status != \"green\") return true",
            "lang": "painless"
          }
        },
        "actions": []
      }
    }
  ]
}
```
仪表板界面支持选择要监控的集群和所需的 API。界面视图如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/alerting/cross-cluster-cluster-metrics-monitors.png" alt="集群指标监控器" width="700"/>

### 限制

按集群指标监控器有以下限制：

- OpenSearch 集群必须处于可以监控索引条件并可以针对索引执行操作的状态。
- 从用户删除资源权限不会阻止该用户为该资源预先存在的监控器执行。
- 有权限创建监控器的用户不会被阻止为他们没有权限的资源创建监控器；但是，这些监控器不会运行。
