---
layout: default
title: 拉取式摄取
nav_order: 33
has_children: true
has_toc: false
redirect_from:
  - /im-plugin/pull-based-ingestion/
  - /api-reference/document-apis/pull-based-ingestion/
---

# 拉取式摄取
**3.0 版本引入**
{: .label .label-purple }

拉取式摄取使 OpenSearch 能够从流式源（如 Apache Kafka 或 Amazon Kinesis）或对象存储中的文件摄取数据。与传统的摄取方法（客户端通过 REST API 主动推送数据到 OpenSearch）不同，拉取式摄取允许 OpenSearch 通过直接从源检索数据来控制数据流。这种方法提供原生的背压处理，有助于防止流量高峰期间的服务器过载。拉取式摄取保证至少一次摄取语义，并使用外部版本控制来确保数据一致性。

## 支持的源

OpenSearch 支持以下拉取式摄取源。每个源都需要自己的插件。

| 源 | 插件 | `type` 值 |
| :--- | :--- | :--- |
| [Apache Kafka]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/kafka/) | `ingestion-kafka` | `kafka` |
| [Amazon Kinesis]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/kinesis/) | `ingestion-kinesis` | `kinesis` |
| [对象存储]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/object-store/) | `ingestion-object-store` | `object_store` |

要暂停、恢复或检查摄取状态，请使用[拉取式摄取管理 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/pull-based-ingestion-management/)。

## 先决条件

在使用拉取式摄取之前，请确保满足以下先决条件：

* 使用命令 `bin/opensearch-plugin install <plugin-name>` 为您的源安装摄取插件。有关更多信息，请参阅[其他插件]({{site.url}}{{site.baseurl}}/install-and-configure/additional-plugins/index/)。
* 在[索引创建](#creating-an-index-for-pull-based-ingestion)期间配置拉取式摄取。您无法将现有的基于推送的索引转换为基于拉取的索引。

## 为拉取式摄取创建索引

要从源摄取数据，首先创建一个包含 `ingestion_source` 中拉取式摄取设置的索引。有关每个源的示例请求，请参阅[支持的源](#supported-sources)。

### 摄取源设置

`ingestion_source` 设置控制 OpenSearch 如何从源拉取数据。_轮询_是 OpenSearch 主动从源请求一批数据的操作。下表列出了 `ingestion_source` 支持的所有设置。

动态设置可以使用[更新设置 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/update-settings/) 进行更新，而无需重新启动摄取过程。静态设置在索引创建后无法更改。有关静态和动态设置的更多信息，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。
{: .note}

| 设置 | 动态 | 描述 |
| :--- | :--- | :--- |
| `type` | 否 | 源类型。必需。有效值为 `kafka`、`kinesis` 或 `object_store`。 |
| `pointer.init.reset` | 否 | 确定从哪个流位置开始读取。可选。有效值为 `earliest`、`latest`、`reset_by_offset`、`reset_by_timestamp` 或 `none`。请参阅[流位置](#stream-position)。 |
| `pointer.init.reset.value` | 否 | 仅对 `reset_by_offset` 或 `reset_by_timestamp` 必需。指定偏移值或以毫秒为单位的时间戳。请参阅[流位置](#stream-position)。 |
| `error_strategy` | 是 | 如何处理失败的消息。可选。有效值为 `DROP`（跳过失败的消息并继续摄取）和 `BLOCK`（当消息失败时，摄取停止）。默认值为 `DROP`。 |
| `poll.max_batch_size` | 是 | 每次轮询操作中检索的最大记录数。可选。 |
| `poll.timeout` | 是 | 每次轮询操作中等待数据的最长时间。可选。 |
| `num_processor_threads` | 否 | 用于处理摄取数据的线程数。可选。默认值为 1。 |
| `internal_queue_size` | 否 | 用于高级调优的内部阻塞队列的大小。有效值从 1 到 100,000（含）。可选。默认值为 100。 |
| `all_active` | 否 | 是否启用全活动摄取模式。不能为使用分段复制模式的索引启用。默认值为 `false`。请参阅[摄取模式](#ingestion-modes)。 |
| `pointer_based_lag_update_interval` | 否 | 计算基于指针的延迟的间隔。接受时间单位。默认值为 `10s`。将此值设置为 `0` 将禁用基于指针的延迟计算。 |
| `warmup.timeout` | 是 | 在节点重启或分片重新定位后的预热阶段，等待分片赶上源的最长时间。在预热完成或超时之前，分片不会提供查询。接受时间单位。可选。默认值为 `-1`（禁用）。 |
| `warmup.lag_threshold` | 是 | 预热完成的可接受的基于指针的延迟阈值。当延迟处于或低于此值时，预热完成。值 `0` 表示分片与源同步。可选。默认值为 `100`。 |
| `mapper_type` | 否 | 定义输入消息格式的映射器。有效值为 `default` 和 `raw_payload`。请参阅[消息格式](#message-format)。 |
| `param` | 是 | 源特定的配置参数。必需。有关每个源的参数，请参阅 [Kafka 源参数]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/kafka/#source-parameters)、[Kinesis 源参数]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/kinesis/#source-parameters) 或[对象存储源参数]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/object-store/#source-parameters)。 |


### 其他设置

拉取式摄取支持以下 OpenSearch 设置。

| 设置 | 动态 | 描述 |
| :--- | :--- | :--- |
| `index.periodic_flush_interval` | 是 | OpenSearch 触发刷新操作的间隔。拉取式摄取索引的默认值为 `10m`。请参阅[索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/#periodic-flush-interval)。 |

### 摄取模式

拉取式摄取支持以下模式。

#### 分段复制模式

在分段复制模式下，主分片从源摄取事件并索引文档。拉取式索引配置为使用[分段复制]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/segment-replication/index/)将段文件从主分片复制到副本分片，如下图所示。

![Pull-based ingestion segment replication mode]({{site.url}}{{site.baseurl}}/images/pull-based-ingestion/pull-based-segrep-mode.png){: width="50%" }

我们建议将此模式与[远程后端存储]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/remote-store/index/)一起使用。
{: .tip}

#### 全活动模式

启用全活动模式允许主分片和副本分片独立地从源摄取和索引事件，如下图所示。

![Pull-based ingestion all active mode]({{site.url}}{{site.baseurl}}/images/pull-based-ingestion/pull-based-all-active-mode.png){: width="50%" }

分片之间没有复制或协调，尽管在引导期间如果本地副本不可用，副本分片可能会从主分片获取段文件。此模式不支持分段复制。

### 流位置

创建索引时，您可以通过在 `ingestion_source` 参数中配置 `pointer.init.reset` 和 `pointer.init.reset.value` 设置来指定 OpenSearch 应从流的哪个位置开始读取。对于现有索引，OpenSearch 将从上次提交的位置恢复读取。

下表提供了有效的 `pointer.init.reset` 值及其对应的 `pointer.init.reset.value` 值。

| `pointer.init.reset` | 开始摄取点 | `pointer.init.reset.value` | 
| :--- | :--- | :--- | 
| `earliest`           | 流的开头 | 无 | 
| `latest`             | 流的当前结尾 | 无 | 
| `reset_by_offset`    | 流中的特定偏移量 | 正整数偏移量。必需。 | 
| `reset_by_timestamp` | 特定时间戳 | Unix 时间戳（以毫秒为单位）。必需。<br> 对于 Kafka 流，如果未找到给定时间戳的消息，则默认为 Kafka 的 `auto.offset.reset` 策略。 |
| `none`               | 现有索引的上次提交位置 | 无 | 

对象存储源仅支持其中一些值。有关更多信息，请参阅[创建索引]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/object-store/#creating-an-index)。

### 流分区

使用分区流（如 Kafka 主题或 Kinesis 分片）时，请注意流分区和 OpenSearch 分片之间的以下关系：

- OpenSearch 分片与流分区一对一映射。
- 索引分片数必须大于或等于流分区数。
- 超出分区数的额外分片保持为空。
- 文档必须发送到同一分区才能成功更新。

对象存储源以不同方式在分片之间划分对象。有关更多信息，请参阅[在分片之间划分对象]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/object-store/#dividing-objects-among-shards)。

使用拉取式摄取时，索引的传统基于 REST API 的摄取被禁用。
{: .note}

### 更新错误策略

您可以使用[更新设置 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/update-settings/) 通过将 `index.ingestion_source.error_strategy` 设置为 `DROP` 或 `BLOCK` 来动态更新错误策略。

以下示例演示如何更新错误策略：

<!-- spec_insert_start
component: example_code
rest: PUT /my-index/_settings
body: |
{
  "index.ingestion_source.error_strategy": "DROP"
}
-->
{% capture step1_rest %}
PUT /my-index/_settings
{
  "index.ingestion_source.error_strategy": "DROP"
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.put_settings(
  index = "my-index",
  body =   {
    "index.ingestion_source.error_strategy": "DROP"
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 消息格式

要由 OpenSearch 正确处理，流式源中的消息必须具有以下格式：

```json
{"_id":"1", "_version":"1", "_source":{"name": "alice", "age": 30}, "_op_type": "index"}
{"_id":"2", "_version":"2", "_source":{"name": "alice", "age": 30}, "_op_type": "delete"}
```

流式源中的每个数据单元（Kafka 消息或 Kinesis 记录）必须包含以下字段，这些字段指定如何创建或修改 OpenSearch 文档。这是拉取式摄取支持的默认格式。

| 字段 | 数据类型 | 必需 | 描述 |
| :--- | :--- | :--- | :--- |
| `_id` | String | 否 | 文档的唯一标识符。如果未提供，OpenSearch 会自动生成 ID。文档更新或删除需要。 |
| `_version` | Long | 否 | 文档版本号，必须在外部维护。如果提供，OpenSearch 会丢弃版本早于当前文档版本的消息。如果未提供，则不进行版本检查。 |
| `_op_type` | String | 否 | 要执行的操作。有效值为：<br>- `index`：创建新文档或更新现有文档。<br>- `create`：在追加模式下创建新文档。请注意，这不会更新现有文档。<br>- `delete`：软删除文档。 |
| `_source` | Object | 是 | 包含文档数据的消息负载。 |

我们建议使用文档 `_id` 字段来防止重复，因为拉取式摄取提供至少一次摄取语义。如果您的生产者无法保证事件顺序，还要设置 `_version` 字段以确保数据一致性。
{: .tip}

或者，拉取式摄取支持在仅追加模式下索引原始负载，而无需转换。要启用此行为，请将 `index.ingestion_source.mapper_type` 设置为 `raw_payload`。请注意，在此模式下，索引映射必须符合消息结构，因为不支持动态映射。使用 `raw_payload` 时，您必须提供原始 JSON 对象，就像它们在传入数据流中出现的那样，如以下示例所示：

```json
{"name": "alice", "age": 30}
{"name": "bob", "age": 30}
```

## 拉取式摄取指标

拉取式摄取提供可用于监控摄取过程的指标。`polling_ingest_stats` 指标在分片级别可用。

下表列出了可用的 `polling_ingest_stats` 指标。

| 指标 | 描述 |
| :--- | :--- |
| `message_processor_stats.total_processed_count` | 消息处理器处理的消息总数。 |
| `message_processor_stats.total_invalid_message_count` | 遇到的无效消息数。 |
| `message_processor_stats.total_version_conflicts_count` | 由于版本冲突而导致旧版本消息被丢弃的数量。 |
| `message_processor_stats.total_failed_count` | 在处理期间出错的失败消息总数。 |
| `message_processor_stats.total_failures_dropped_count` | 在耗尽重试后被丢弃的失败消息总数。请注意，只有在使用 DROP 错误策略时才会丢弃消息。 |
| `message_processor_stats.total_processor_thread_interrupt_count` | 指示处理器线程上的线程中断次数。 |
| `consumer_stats.total_polled_count` | 从流消费者轮询的消息总数。 |
| `consumer_stats.total_consumer_error_count` | 致命消费者读取错误的总数。 |
| `consumer_stats.total_poller_message_failure_count` | 轮询器上失败消息的总数。 |
| `consumer_stats.total_poller_message_dropped_count` | 轮询器上被丢弃的失败消息总数。 |
| `consumer_stats.lag_in_millis` | 以毫秒为单位的延迟，计算为自上次处理的消息时间戳以来经过的时间。 |
| `consumer_stats.pointer_based_lag` | Apache Kafka 基于偏移量的延迟，计算为最新可用偏移量与当前消息偏移量之间的差异。此指标仅在将 Apache Kafka 用作流式源时适用。对于[对象存储源]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/object-store/)，它是分片仍需要读取的字节数。 |

要检索分片级别的拉取式摄取指标，请使用[节点统计 API]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/nodes-stats/)：

<!-- spec_insert_start
component: example_code
rest: GET /_nodes/stats/indices?level=shards&pretty
-->
{% capture step1_rest %}
GET /_nodes/stats/indices?level=shards&pretty
{% endcapture %}

{% capture step1_python %}


response = client.nodes.info(
  metric = "indices",
  node_id = "stats",
  params = { "level": "shards", "pretty": "true" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->


## 限制

使用拉取式摄取时，以下限制适用：

* [摄取管道]({{site.url}}{{site.baseurl}}/ingest-pipelines/)与拉取式摄取不兼容。
* 不支持[动态映射]({{site.url}}{{site.baseurl}}/mappings/)。
* 不支持[索引滚动]({{site.url}}{{site.baseurl}}/api-reference/index-apis/rollover/)。
* 不支持操作侦听器。
