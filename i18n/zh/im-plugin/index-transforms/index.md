---
layout: default
title: 索引转换
nav_order: 20
has_children: true
redirect_from: /im-plugin/index-transforms/
has_toc: false
---

# 索引转换

索引滚动作业让你可以通过将旧数据滚动到压缩索引中来降低数据粒度，而转换作业让你可以创建围绕某些字段的不同汇总数据视图，以便以不同的方式可视化或分析数据。

例如，假设你有分散在多个字段和类别中的航空公司数据，你想查看按航空公司、季度然后价格组织的数据汇总。你可以使用转换作业创建一个新的汇总索引，该索引按这些特定类别组织。

你可以通过两种方式使用转换作业：

1. 使用 OpenSearch Dashboards UI 指定要转换的索引和任何可选的数据过滤器以过滤原始索引。然后选择要转换的字段和在转换中使用的聚合。最后，为你的作业定义一个计划。
1. 使用转换 API 指定你作业的所有详细信息：要转换的索引、你希望转换后的索引具有的目标组、任何用于分组列的聚合，以及你的作业要遵循的计划。

OpenSearch Dashboards 提供了你创建的作业及其相关信息的详细摘要，例如关联的索引和作业状态。你可以在创建之前审查和编辑作业的详细信息和选择，甚至可以在选择要转换的字段时预览转换后的索引数据。但是，你也可以使用 REST API 创建转换作业并预览转换作业结果，但你必须知道所有必要的设置和参数以将它们作为 HTTP 请求体的一部分提交。将转换作业配置作为 JSON 脚本提交为你提供了更多的可移植性，允许你共享和复制转换作业，使用 OpenSearch Dashboards 更难做到这一点。

你的用例将帮助你决定使用哪种方法来创建转换作业。

## 创建转换作业

如果你的集群中没有任何数据，你可以使用 OpenSearch Dashboards 中的示例航班数据来尝试转换作业。否则，启动 OpenSearch Dashboards 后，选择**索引管理**。选择**转换作业**，然后选择**创建转换作业**。

### 步骤 1：选择索引

1. 在**作业名称和描述**部分，为你的作业指定一个名称和一个可选描述。
2. 在**索引**部分，选择源索引和目标索引。你可以选择现有的目标索引，也可以通过输入新索引的名称来创建新索引。如果你只想转换源索引的子集，请选择**编辑数据过滤器**，并使用 OpenSearch 查询 DSL 指定源索引的子集。有关 OpenSearch 查询 DSL 的更多信息，请参阅[查询 DSL]({{site.url}}{{site.baseurl}}/opensearch/query-dsl/)。
3. 选择**下一步**。

### 步骤 2：选择要转换的字段

指定索引后，你可以选择要在转换作业中使用的字段，以及是使用分组还是聚合。

你可以使用分组将数据放入转换后的索引中的单独桶中。例如，如果你想对示例航班数据中的所有机场目的地进行分组，你可以将 `DestAirportID` 字段分组到 `DestAirportID_terms` 字段的目标字段中，转换作业完成后，你可以在转换后的索引中找到分组的机场 ID。

另一方面，聚合让你可以执行简单的计算。例如，你可以在转换作业中包含一个聚合来定义一个新字段 `sum_of_total_ticket_price`，它计算所有机票的总和，然后在转换后的索引中分析新汇总的数据。

1. 在数据表中，选择要转换的字段，并展开列标题内的下拉菜单以选择要使用的分组或聚合。

    目前，转换作业支持 histogram、date_histogram 和 terms 分组。有关分组的更多信息，请参阅[桶聚合]({{site.url}}{{site.baseurl}}/opensearch/bucket-agg/)。在聚合方面，你可以从 `sum`、`avg`、`max`、`min`、`value_count`、`percentiles` 和 `scripted_metric` 中选择。有关聚合的更多信息，请参阅[指标聚合]({{site.url}}{{site.baseurl}}/opensearch/metric-agg/)。

1. 对你要转换的任何其他字段重复步骤 1。
1. 选择要转换的字段并验证转换后，选择**下一步**。

### 步骤 3：指定计划

你可以配置转换作业运行一次或按计划运行多次。转换作业默认启用。

1. 选择作业是否应为**连续**。连续作业在每个**转换执行间隔**执行，并增量转换新修改的桶，这可以包括添加到源索引的新数据。非连续作业只执行一次。
1. 对于**转换执行间隔**，以分钟、小时或天指定转换间隔。这个间隔决定了连续作业应该多久执行一次，非连续作业在间隔结束后执行一次。
1. 在**高级**下，指定可选的**每次执行的页数**。较大的数字意味着在每个搜索请求中处理更多数据，但也会使用更多内存并导致更高的延迟。超过允许的内存限制可能导致异常和错误发生。
1. 选择**下一步**。

### 步骤 4：审查和确认详细信息

确认转换作业的详细信息正确后，选择**创建转换作业**。如果要编辑作业的任何部分，请选择要更改的部分的**编辑**，然后进行必要的更改。创建作业后，你无法更改聚合或分组。

### 步骤 5：搜索转换后的索引。

转换作业完成后，你可以使用 `_search` API 操作搜索目标索引。

```json
GET <target_index>/_search
```

例如，在运行一个基于 `DestAirportID` 字段转换航班数据的转换作业后，你可以运行以下请求，该请求返回值为 `SFO` 的所有字段。

**示例请求**

```json
GET finished_flight_job/_search
{
  "query": {
    "match": {
      "DestAirportID_terms" : "SFO"
    }
  }
}
```

**示例响应**

```json
{
  "took" : 3,
  "timed_out" : false,
  "_shards" : {
    "total" : 5,
    "successful" : 5,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 4,
      "relation" : "eq"
    },
    "max_score" : 3.845883,
    "hits" : [
      {
        "_index" : "finished_flight_job",
        "_id" : "dSNKGb8U3OJOmC4RqVCi1Q",
        "_score" : 3.845883,
        "_source" : {
          "transform._id" : "sample_flight_job",
          "transform._doc_count" : 14,
          "Carrier_terms" : "Dashboards Airlines",
          "DestAirportID_terms" : "SFO"
        }
      },
      ...
    ]
  }
}
```

## 索引编解码器注意事项

有关索引编解码器注意事项，请参阅[索引编解码器]({{site.url}}{{site.baseurl}}/im-plugin/index-codecs/#index-rollups-and-transforms)。
