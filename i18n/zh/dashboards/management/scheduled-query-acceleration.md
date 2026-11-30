---
layout: default
title: 计划查询加速
parent: 连接数据源
nav_order: 50
has_children: false
---

# 计划查询加速
2.17 版本引入
{: .label .label-purple }

计划查询加速 (SQA) 旨在优化从 OpenSearch 直接发送到外部数据源(如 Amazon Simple Storage Service (Amazon S3))的查询。它使用自动化来解决管理和刷新索引、视图和数据时常见的问题。

查询加速通过二级索引(如[跳跃索引]({{site.url}}{{site.baseurl}}/dashboards/management/accelerate-external-data/#skipping-indexes)、[覆盖索引]({{site.url}}{{site.baseurl}}/dashboards/management/accelerate-external-data/#covering-indexes)或[物化视图]({{site.url}}{{site.baseurl}}/dashboards/management/accelerate-external-data/#materialized-views))来实现。当查询运行时，它们使用这些索引而不是直接查询 Amazon S3。

二级索引需要定期刷新以保持与 Amazon S3 数据同步。可以使用内部调度程序(在 Spark 内)或外部调度程序来安排此刷新操作。

SQA 提供以下优势:

- **通过优化资源使用降低成本**: SQA 减少了驱动节点上的操作负载，降低了维护索引和视图自动刷新的相关成本。

- **改进刷新操作的可观测性**: SQA 提供索引状态和刷新时间的可见性，提供对数据处理和当前系统状态的洞察。

- **更好地控制刷新调度**: SQA 允许灵活调度刷新间隔，帮助您根据特定要求管理资源使用和刷新频率。

- **简化索引管理**: SQA 允许在单个查询中更新索引设置(如刷新间隔)，从而简化工作流程。

## 概念

在配置 SQA 之前，请熟悉以下主题:

- [使用 OpenSearch 索引优化查询性能]({{site.url}}{{site.baseurl}}/dashboards/management/accelerate-external-data/)
- [Flint 索引刷新](https://github.com/opensearch-project/opensearch-spark/blob/main/docs/index.md#flint-index-refresh)
- [索引状态管理](https://github.com/opensearch-project/opensearch-spark/blob/main/docs/index.md#index-state-transition-1)

## 前提条件

在配置 SQA 之前，请验证是否满足以下要求:

- 确保您正在运行 OpenSearch 2.17 或更高版本。
- 确保已安装 SQL 插件。大多数 OpenSearch 发行版都包含 SQL 插件。有关更多信息，请参阅[管理 OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/)。
- 确保已配置数据源(在此示例中为 Amazon S3): 配置跳跃索引、覆盖索引或物化视图。这些二级数据源是额外的数据结构，通过优化发送到外部数据源(如 Amazon S3)的查询来提高查询性能。有关更多信息，请参阅[使用 OpenSearch 索引优化查询性能]({{site.url}}{{site.baseurl}}/dashboards/management/accelerate-external-data/)。
- 配置 Amazon EMR Serverless(访问 Apache Spark 需要)。

## 配置 SQA 设置

如果您想覆盖默认配置值，请更改以下集群设置:

-  **启用异步查询执行**: 将 `plugins.query.executionengine.async_query.enabled` 设置为 `true`(默认值):
    ```json
    PUT /_cluster/settings
    {
      "transient": {
        "plugins.query.executionengine.async_query.enabled": "true"
      }
    }
    ```
    {% include copy-curl.html %}

    有关更多信息，请参阅[设置](https://github.com/opensearch-project/sql/blob/main/docs/user/admin/settings.rst#pluginsqueryexecutionengineasync_queryenabled)。

- **配置异步查询的外部调度程序间隔**: 此设置定义外部调度程序检查任务的频率，允许自定义刷新频率。此设置没有默认值: 如果此值为空，默认值来自 `opensearch-spark`，为 `5 minutes`。根据工作负载量调整间隔可以帮助您优化资源和管理成本:
    ```json
    PUT /_cluster/settings
    {
      "transient": {
        "plugins.query.executionengine.async_query.external_scheduler.interval": "10 minutes"
      }
    }
    ```
    {% include copy-curl.html %}

    有关更多信息，请参阅[设置](https://github.com/opensearch-project/sql/blob/main/docs/user/admin/settings.rst#pluginsqueryexecutionengineasync_queryexternal_schedulerinterval)。

## 运行加速查询

您可以在[查询工作台]({{site.url}}{{site.baseurl}}/dashboards/query-workbench/)中运行加速查询。要运行加速查询，请使用以下语法:

```sql
CREATE SKIPPING INDEX example_index
WITH (
    auto_refresh = true,
    refresh_interval = '15 minutes'
);
```
{% include copy.html %}

默认情况下，查询使用外部调度程序。要使用内部调度程序，请将 `scheduler_mode` 设置为 `internal`:

```sql
CREATE SKIPPING INDEX example_index
WITH (
    auto_refresh = true,
    refresh_interval = '15 minutes',
    scheduler_mode = 'internal'
);
```
{% include copy.html %}

## 参数

使用加速查询创建索引时，您可以在 `WITH` 子句中指定以下参数来控制刷新行为、调度和时间。

| 参数  | 描述  | 
|:--- | :--- | 
| `auto_refresh`      | 为索引启用自动刷新。如果为 `true`，索引会按指定间隔自动刷新。如果为 `false`，必须使用 `REFRESH` 语句手动触发刷新操作。默认为 `false`。|
| `refresh_interval`  | 定义索引刷新操作之间的时间量，这决定了新数据摄取到索引的频率。这仅在启用 `auto_refresh` 时适用。间隔决定新数据集成的频率，可以指定为 `1 minute` 或 `10 seconds` 等格式。有关有效的时间单位，请参阅[时间单位](#时间单位)。| 
| `scheduler_mode`    | 指定自动刷新的调度模式(内部或外部调度)。外部调度程序需要 `checkpoint_location`(刷新作业检查点的路径)进行状态管理。有关更多信息，请参阅[启动流式查询](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html#starting-streaming-queries)。有效值为 `internal` 和 `external`。| 

有关更多信息和其他可用参数，请参阅 [Flint 索引刷新](https://github.com/opensearch-project/opensearch-spark/blob/main/docs/index.md#flint-index-refresh)。

## 时间单位

您可以在定义时间间隔时指定以下时间单位:

- 毫秒: `ms`、`millisecond` 或 `milliseconds`
- 秒: `s`、`second` 或 `seconds`
- 分钟: `m`、`minute` 或 `minutes`
- 小时: `h`、`hour` 或 `hours`
- 天: `d`、`day` 或 `days`

## 监控索引状态

要监控索引状态，请使用以下语句:

```sql
SHOW FLINT INDEXES IN spark_catalog.default;
```
{% include copy.html %}

## 管理计划作业

使用以下命令管理计划作业。

### 启用作业

要使用内部或外部调度程序禁用自动刷新，请将 `auto_refresh` 设置为 `false`:

```sql
ALTER MATERIALIZED VIEW myglue_test.default.count_by_status_v9 WITH (auto_refresh = false);
```
{% include copy.html %}

### 更新计划

要更新计划并修改刷新设置，请在 `WITH` 子句中指定 `refresh_interval`:

```sql
ALTER INDEX example_index
WITH (refresh_interval = '30 minutes');
```
{% include copy.html %}

### 切换调度程序模式

要切换调度程序模式，请在 `WITH` 子句中指定 `scheduler_mode`:

```sql
ALTER MATERIALIZED VIEW myglue_test.default.count_by_status_v9 WITH (scheduler_mode = 'internal');
```
{% include copy.html %}

### 检查调度程序元数据

要检查调度程序元数据，请使用以下请求:

```json
GET /.async-query-scheduler/_search
```
{% include copy-curl.html %}

## 最佳实践

我们建议在使用 SQA 时遵循以下最佳实践。

### 性能优化

- **推荐的刷新间隔**: 选择正确的刷新间隔对于平衡资源使用和系统性能至关重要。在设置间隔时，请考虑您的工作负载要求和所需数据的新鲜度。

- **并发作业限制**: 限制并发运行作业的数量以避免系统资源过载。监控系统容量并相应调整作业限制以确保最佳性能。

- **资源使用**: 高效的资源分配是最大化性能的关键。根据工作负载和运行的查询类型适当分配内存、CPU 和 I/O。

### 成本管理

- **使用外部调度程序**: 外部调度程序卸载刷新操作，减少对核心驱动节点的需求。

- **为您的用例配置刷新间隔**: 较长的刷新间隔可降低成本，但可能影响数据新鲜度。

- **优化刷新计划**: 根据工作负载模式调整刷新间隔，以减少不必要的刷新操作。

- **监控成本**: 定期监控与计划查询和刷新操作相关的成本。使用可观测性工具可以帮助您深入了解资源使用和随时间变化的成本。

## 验证设置

您可以通过运行测试查询并验证调度程序配置来验证您的设置:

```sql
SHOW FLINT INDEXES EXTENDED
```
{% include copy.html %}

有关更多信息，请参阅 [OpenSearch Spark 文档](https://github.com/opensearch-project/opensearch-spark/blob/main/docs/index.md#all-indexes)。

## 故障排除

如果刷新操作未按预期触发，请确保已启用 `auto_refresh` 设置并正确配置了刷新间隔。
