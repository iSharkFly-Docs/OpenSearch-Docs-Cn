---
layout: default
title: 热点分片识别
parent: 根因分析
grand_parent: 性能分析器
nav_order: 30
---

# 热点分片识别

热点分片识别根因分析（RCA）让你可以识别索引中的热点分片。热点分片是消耗比其他分片更多资源的异常分片，可能导致索引和搜索性能不佳。热点分片识别 RCA 监控以下指标：

- CPU 利用率
- 堆分配率

由于工作负载的性质，分片可能会变热。当你使用 `_routing` 参数或自定义文档 ID 时，集群中的特定分片或多个分片会频繁接收更新，消耗比其他分片更多的 CPU 和堆资源。

热点分片识别 RCA 将 CPU 利用率和堆分配率与其阈值进行比较。如果任一指标的使用量大于阈值，则该分片被视为_热点_。

有关热点分片识别 RCA 实现的更多信息，请参阅 [Hot Shard RCA](https://github.com/opensearch-project/performance-analyzer-rca/blob/main/src/main/java/org/opensearch/performanceanalyzer/rca/store/rca/hotshard/docs/README.md)。

#### 示例请求

以下查询请求热点分片识别：

```bash
GET _plugins/_performanceanalyzer/rca?name=HotShardClusterRca
```
{% include copy-curl.html %}

#### 示例响应

响应包含不健康分片的列表：

```json
"HotShardClusterRca": [{
  "rca_name": "HotShardClusterRca",
  "timestamp": 1680721367563,
  "state": "unhealthy",
  "HotClusterSummary": [
    {
      "number_of_nodes": 3,
      "number_of_unhealthy_nodes": 1,
      "HotNodeSummary": [
        {
          "node_id": "7kosAbpASsqBoHmHkVXxmw",
          "host_address": "192.168.80.4",
          "HotResourceSummary": [
            {
              "resource_type": "cpu usage",
              "resource_metric": "cpu usage(num of cores)",
              "threshold": 0.027397981341796683,
              "value": 0.034449630200405396,
              "time_period_seconds": 60,
              "meta_data": "ssZw1WRUSHS5DZCW73BOJQ index9 4"
            },
            {
              "resource_type": "heap",
              "resource_metric": "heap alloc rate(heap alloc rate in bytes per second)",
              "threshold": 7605441.367010161,
              "value": 10872119.748328414,
              "time_period_seconds": 60,
              "meta_data": "ssZw1WRUSHS5DZCW73BOJQ index9 4"
            },
            {
              "resource_type": "heap",
              "resource_metric": "heap alloc rate(heap alloc rate in bytes per second)",
              "threshold": 7605441.367010161,
              "value": 8019622.354388569,
              "time_period_seconds": 60,
              "meta_data": "QRF4rBM7SNCDr1g3KU6HyA index9 0"
            }
          ]
        }
      ]
    }
  ]
}]
```

## 响应字段

下表列出了响应字段。

字段 | 类型 | 描述
:--- | :--- | :---
rca_name | String | RCA 的名称。在这种情况下，"HotShardClusterRca"。
timestamp | Integer | RCA 的时间戳。
state | Object | RCA 确定的集群状态。`state` 可以是 `healthy`、`unhealthy` 或 `unknown`。
HotClusterSummary.HotNodeSummary.number_of_nodes | Integer | 集群中的节点数。
HotClusterSummary.HotNodeSummary.number_of_unhealthy_nodes | Integer | 发现处于 `unhealthy` 状态的节点数。
HotClusterSummary.HotNodeSummary.HotResourceSummary.resource_type | Object | 导致不健康状态的资源类型，可以是 "cpu usage" 或 "heap"。
HotClusterSummary.HotNodeSummary.HotResourceSummary.resource_metric | String | resource_type 的定义。可以是 "cpu usage(num of cores)" 或 "heap alloc rate(heap alloc rate in bytes per second)"。
HotClusterSummary.HotNodeSummary.HotResourceSummary.threshold | Float | 确定资源是否有争用的值。
HotClusterSummary.HotNodeSummary.HotResourceSummary.value | Float | 资源的当前值。
HotClusterSummary.HotNodeSummary.HotResourceSummary.time_period_seconds | Time | 在声明分片状态为健康或不健康之前监控分片的时间量。
HotClusterSummary.HotNodeSummary.HotResourceSummary.meta_data | String | 与 resource_type 关联的元数据。

在前面的示例响应中，`meta_data` 是 `QRF4rBM7SNCDr1g3KU6HyA index9 0`。`meta_data` 字符串由三个字段组成：

- 节点名称：`QRF4rBM7SNCDr1g3KU6HyA`
- 索引名称：`index9`
- 分片 ID：`0`

这意味着节点 `QRF4rBM7SNCDr1g3KU6HyA` 上索引 `index9` 的分片 `0` 是热点。
