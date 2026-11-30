---
layout: default
title: 索引级搜索剪枝
parent: 改进搜索性能
nav_order: 35
has_children: false
---

# 索引级搜索剪枝
**3.9 版本引入**
{: .label .label-purple }

索引级搜索剪枝允许 OpenSearch 在向分片发送请求之前排除整个索引。

考虑一个时间序列工作负载，其中 `logs-*` 扩展为 90 个每日索引，而仪表板查询最近 5 分钟的数据。OpenSearch 最初考虑所有 90 个索引的分片。`can_match` 阶段会过滤掉不能包含匹配文档的分片，但它通过向每个分片发送请求来确定这一点，因此搜索仍然需要每个分片的往返，即使 90 个索引中只有一个可以包含匹配的文档。

索引级搜索剪枝在协调节点上做出这一决定。如果索引对查询字段有记录的范围——例如，`logs-2026-06-01` 仅包含 6 月 1 日的时间戳——OpenSearch 会从最近 5 分钟的查询中排除该索引，而无需向其任何分片发送请求。

剪枝依赖于记录的范围，称为_字段域_。字段域包含索引中 `date` 或 `date_nanos` 字段的最小值和最大值，因此它始终是一个时间范围。对于每日索引中的 `@timestamp`，字段域是该索引中最早和最晚的时间戳。OpenSearch 将每个字段域存储在集群状态中，协调节点已将其保存在内存中，因此它可以在本地比较范围。

因为字段域是索引值的快照，所以它仅在索引保持写入阻止时有效。如果索引仍然接受写入，新文档可能会落在字段域之外，剪枝会跳过包含匹配文档的索引，从搜索中静默删除结果。这使得剪枝对于时间序列数据特别有用，其中较旧的索引通常在滚动后被写入阻止。

_分片组_是搜索可以定位的一个分片的副本集，包括主分片及其副本。搜索从每个组中的一个副本读取。例如，具有 5 个主分片和每个分片 1 个副本的索引有 10 个分片副本，但有 5 个分片组。剪枝会跳过字段域完全落在查询范围之外的索引的分片组。当索引没有字段域或其字段域不可用时，OpenSearch 会搜索分片组。


## 配置搜索剪枝

要使用剪枝，首先启用集群设置。然后为要剪枝的索引发布字段域。

### 启用搜索剪枝

索引级搜索剪枝默认禁用。要启用它，请使用集群设置 API 配置剪枝设置：

```json
PUT _cluster/settings
{
  "persistent": {
    "search.index_pruning.enabled": true,
    "search.index_pruning.min_shards": 32,
    "search.index_pruning.fields": ["@timestamp"]
  }
}
```
{% include copy-curl.html %}

有关剪枝设置的更多信息，请参阅[搜索设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/search-settings/#index-pruning-settings)。

### 发布字段域

您希望 OpenSearch 剪枝的每个索引都必须对查询过滤的字段有一个字段域，并且该字段必须列在 `search.index_pruning.fields` 中。要发布一个，请在 `read_only` 操作之后，将索引状态管理（ISM）[`publish_field_domains`]({{site.url}}{{site.baseurl}}/im-plugin/ism/policies-operations/#publish-field-domains) 操作添加到策略状态。然后，ISM 会计算该索引字段的最小值和最大值并存储它们。

仅为保持写入阻止的索引发布字段域。
{: .important}

## 限制

剪枝不适用于使用时间点（PIT）的搜索或远程集群上的分片组。因此，剪枝不会减少跨集群搜索中搜索的远程分片组数量。

如果剪枝会排除每个分片组，OpenSearch 会搜索所有分片组。

## 查询约束

剪枝适用于配置字段上的 `must` 和 `filter` 子句中的 `range` 查询。可选和否定子句（例如 `should` 和 `must_not`）不会触发剪枝，因为不需要匹配的文档来满足它们。

以下查询在 `search.index_pruning.fields` 中配置了 `@timestamp` 时有资格进行剪枝。OpenSearch 解析日期数学表达式（例如 `now-2m`）一次（在请求开始时），并将该值用于它评估的每个索引：

```json
GET logs-*/_search
{
  "query": {
    "bool": {
      "filter": [
        {
          "range": {
            "@timestamp": {
              "gte": "now-2m",
              "lte": "now"
            }
          }
        }
      ]
    }
  }
}
```
{% include copy-curl.html %}
