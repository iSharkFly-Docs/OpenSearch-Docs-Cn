---
layout: default
title: 按查询和按桶监控器
nav_order: 5
parent: 监控器
grand_parent: 告警
has_children: false
---

# 按查询和按桶监控器

按查询监控器是一种告警监控器，可用于识别和告警针对 OpenSearch 索引运行的特定查询；例如，检测和响应特定查询中异常的查询。按查询监控器一次只能触发一个告警。

按桶监控器是一种告警监控器，可用于识别和告警由针对 OpenSearch 索引的查询创建的特定数据桶。

两种监控器类型都支持使用与[跨集群搜索](https://opensearch.org/docs/latest/security/access-control/cross-cluster-search/)相同的 `cluster-name:index-name` 模式或使用 OpenSearch Dashboards 2.12 或更高版本查询远程索引。

<img src="{{site.url}}{{site.baseurl}}/images/alerting/cross-cluster-per-query-per-bucket-monitors.png" alt="集群指标监控器" width="700"/>

## 创建按查询或按桶监控器

要创建按查询监控器，请按照以下步骤操作：

**步骤 1.** 定义查询和[触发器]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/triggers/)。你可以使用以下任何方法：可视化编辑器、查询编辑器或异常检测器。

   - 可视化定义适用于可以定义为"某个值在某段时间内高于或低于某个阈值"的监控器。它也适用于大多数监控器。

   - 查询定义在查询（使用 [OpenSearch 查询 DSL]({{site.url}}{{site.baseurl}}/opensearch/query-dsl/full-text/index)）和评估查询结果的方式（Painless 脚本）方面提供了灵活性。

以下示例对 `cpu_usage` 字段求平均值：

```json
     {
       "size": 0,
       "query": {
         "match_all": {}
       },
       "aggs": {
         "avg_cpu": {
           "avg": {
             "field": "cpu_usage"
           }
         }
       }
     }
```

你也可以使用 `{% raw %}{{period_start}}{% endraw %}` 和 `{% raw %}{{period_end}}{% endraw %}` 过滤查询结果：

```json
     {
       "size": 0,
       "query": {
         "bool": {
           "filter": [{
             "range": {
               "timestamp": {
                 "from": "{% raw %}{{period_end}}{% endraw %}||-1h",
                 "to": "{% raw %}{{period_end}}{% endraw %}",
                 "include_lower": true,
                 "include_upper": true,
                 "format": "epoch_millis",
                 "boost": 1
               }
             }
           }],
           "adjust_pure_negative": true,
           "boost": 1
         }
       },
       "aggregations": {}
     }
```

"开始"和"结束"指的是监控器运行的间隔。请参阅[监控器变量]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/monitors/#monitor-variables)。

要以可视化方式定义监控器，请选择 **可视化编辑器**。然后选择源索引、时间范围、聚合（例如，`count()` 或 `average()`）、数据过滤器（如果你想监控源索引的子集）以及分组字段（如果你想在查询中包含聚合字段）。如果你正在定义按桶监控器，则至少需要一个分组字段。

可视化定义适用于大多数监控器。
{: .tip }

如果你使用安全插件，只能选择你有权访问的索引。有关详细信息，请参阅[告警安全]({{site.url}}{{site.baseurl}}/security/)。

要使用查询，选择 **提取查询编辑器**，添加你的查询（使用 [OpenSearch 查询 DSL]({{site.url}}{{site.baseurl}}/opensearch/query-dsl/full-text/index)），并使用 **运行** 按钮测试它。

监控器按计划指定的频率向 OpenSearch 发出此查询；检查 **查询性能** 部分，确保你对性能影响感到满意。

异常检测仅在你定义按查询监控器时可用。
{: .warning}

要使用异常检测器，选择 **异常检测器** 并选择你的 **检测器**。

异常检测选项用于与异常检测插件配对。请参阅[异常检测]({{site.url}}{{site.baseurl}}/monitoring-plugins/ad/)。

对于异常检测器，根据检测器间隔为监控器选择适当的计划。否则，告警监控器可能会错过读取结果。例如，假设你将监控器间隔和检测器间隔都设置为 5 分钟，并在 12:00 启动检测器。如果在 12:05 检测到异常，由于写入异常和它可供查询之间的延迟，它可能在 12:06 才可用。监控器读取 12:00 到 12:05 之间的异常结果，因此它不会获得 12:06 可用的异常结果。

为避免此问题，确保告警监控器至少是检测器间隔的两倍。当你使用 OpenSearch Dashboards 创建监控器时，异常检测插件会生成一个默认监控器计划，是检测器间隔的两倍。

每当你更新检测器的间隔时，确保更新关联的监控器间隔，因为异常检测插件不会自动执行此操作。

**步骤 2.** 选择运行监控器的频率，例如，按时间间隔（分钟、小时、天）或按计划。如果你按时间间隔或自定义[自定义 cron 表达式]({{site.url}}{{site.baseurl}}/monitoring-plugins/alerting/cron/)运行，则必须提供时区。

**步骤 3.** 向监控器添加触发器。
