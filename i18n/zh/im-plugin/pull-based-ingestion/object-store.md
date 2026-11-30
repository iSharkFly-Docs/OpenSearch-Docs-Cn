---
layout: default
title: 对象存储源
parent: 拉取式摄取
has_children: false
nav_order: 30
redirect_from:
  - /api-reference/document-apis/pull-based-ingestion-object-store/
---

# 用于拉取式摄取的对象存储源
**3.10 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关该功能进展的更新或如果您想留下反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/)上的讨论。
{: .warning}

`object_store` 源允许索引直接从对象存储（如 Amazon Simple Storage Service (Amazon S3)、Google Cloud Storage、Azure Blob Storage 或共享文件系统）拉取换行符分隔的 JSON (NDJSON) 文件。每个分片读取其自己的文件部分，因此您不需要单独的流式系统或加载工具进行一次性加载。

源通过注册的[快照存储库]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/snapshots/snapshot-restore/)读取对象，因此存储桶、端点和凭据存储在存储库配置中，不会出现在索引设置中。

## 先决条件

在创建使用对象存储源的索引之前，请确保满足以下先决条件：

* 在每个节点上使用 `bin/opensearch-plugin install ingestion-object-store` 安装 `ingestion-object-store` 插件。
* 注册类型为 `s3`、`gcs`、`azure` 或 `fs` 的存储库，并将 `readonly` 设置为 `true`。源拒绝非只读的存储库，因此它无法修改或删除存储中的对象。
* 在创建索引之前将文件放入存储库。文件在摄取期间不得更改。

以下请求注册一个只读 S3 存储库：

```json
PUT /_snapshot/ingest-repo
{
  "type": "s3",
  "settings": {
    "bucket": "my-bucket",
    "base_path": "exports",
    "readonly": true
  }
}
```
{% include copy-curl.html %}

## 创建索引

以下请求创建一个读取五个 NDJSON 文件的索引，将每个文件分配给三个分片中的一个：

```json
PUT /events
{
  "settings": {
    "index.number_of_shards": 3,
    "index.number_of_replicas": 0,
    "index.replication.type": "SEGMENT",
    "index.ingestion_source.type": "object_store",
    "index.ingestion_source.pointer.init.reset": "earliest",
    "index.ingestion_source.mapper_type": "raw_payload",
    "index.ingestion_source.param.repository": "ingest-repo",
    "index.ingestion_source.param.shard_split": "whole_files",
    "index.ingestion_source.param.source_prefix": "events/part-",
    "index.ingestion_source.param.manifest": "[{\"key\":\"events/part-0001.ndjson\",\"size\":76},{\"key\":\"events/part-0002.ndjson\",\"size\":50},{\"key\":\"events/part-0003.ndjson\",\"size\":52},{\"key\":\"events/part-0004.ndjson\",\"size\":26},{\"key\":\"events/part-0005.ndjson\",\"size\":50}]"
  },
  "mappings": {
    "properties": {
      "name": { "type": "keyword" },
      "age": { "type": "integer" }
    }
  }
}
```
{% include copy-curl.html %}

对象存储源要求以下 `ingestion_source` 设置具有非默认值：

* `pointer.init.reset` 设置必须为 `earliest` 或 `none`。默认值 `latest` 在数据末尾开始读取，因此源会拒绝它。源还拒绝 `reset_by_timestamp`，并且仅对单分片索引接受 `reset_by_offset`。有关更多信息，请参阅[流位置]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/index/#stream-position)。
* `mapper_type` 设置必须为 `raw_payload`。文件的每一行都作为一个文档索引，使用该行作为文档主体。有关更多信息，请参阅[消息格式]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/index/#message-format)。

## 源参数

下表列出了源参数。将每个参数指定为 `index.ingestion_source.param.<name>`。

| 参数 | 必需 | 默认值 | 描述 |
| :--- | :--- | :--- | :--- |
| `repository` | 是 | | 注册的只读 `s3`、`gcs`、`azure` 或 `fs` 存储库的名称。如果存储库未注册，分片每 10 秒重试一次，因此您可以在创建索引后注册存储库。 |
| `source_url` | 条件性 | | 单个对象的键，相对于存储库基路径。`source_url` 或 `source_prefix` 二选一必需。当 `shard_split` 为 `equal_bytes` 时必需。 |
| `source_prefix` | 条件性 | | 要读取的对象的键前缀，相对于存储库基路径。`source_url` 或 `source_prefix` 二选一必需。当 `shard_split` 为 `whole_files` 或 `shard_prefixes` 时必需。 |
| `shard_split` | 是 | | 用于在分片之间划分对象的方法。有效值为 `whole_files`、`shard_prefixes` 和 `equal_bytes`。有关更多信息，请参阅[在分片之间划分对象](#dividing-objects-among-shards)。 |
| `discovery` | 否 | `manifest` | 分片用于查找对象的方法。有效值为 `manifest` 和 `list`。有关更多信息，请参阅[查找对象](#finding-objects)。 |
| `manifest` | 条件性 | | 对象及其确切大小（以字节为单位）的列表，以字符串形式提供 JSON 数组：`[{"key":"<key>","size":<size>}, ...]`。当 `discovery` 为 `manifest` 时必需。最大大小为 1 MB。 |
| `format` | 否 | `ndjson` | 文件格式。仅支持 `ndjson`。 |
| `max_record_bytes` | 否 | `10485760` (10 MB) | 最大记录大小（以字节为单位）。超过此大小的行会暂停分片。 |
| `max_objects` | 否 | `1000000` | 清单可以列出或分片可以发现的最大对象数。 |
| `max_list_requests` | 否 | 无限制 | 分片可以向对象存储发送的最大列表请求数。 |
| `max_get_requests` | 否 | 无限制 | 分片可以向对象存储发送的最大读取请求数。 |
| `max_bytes` | 否 | 无限制 | 分片可以从对象存储读取的最大字节数。 |

所有键都相对于存储库基路径。键不能以 `/` 开头；包含 `//`、`*` 或 `?`；或包含 `.` 或 `..` 路径段。

对象存储提供商可以按请求和传输的字节收费。如果 `max_list_requests`、`max_get_requests` 或 `max_bytes` 是无限制的，OpenSearch 会记录警告。限制按分片计算，并在分片重启或重新定位时重置。
{: .note}

## 查找对象

`discovery` 参数确定每个分片如何查找要读取的对象。它支持 `manifest` 和 `list` 方法。

### 清单

当 `discovery` 为 `manifest`（默认值）时，您在 `manifest` 参数中列出每个对象及其确切大小。每个分片读取相同的列表，因此源不会向对象存储发送列表请求。每个键必须以 `source_prefix` 值开头。由于清单存储在集群状态中，因此它限制为 1 MB。对于更大的对象集，请使用 `list` 方法。

在创建索引后添加到对象存储的对象不会被读取。如果在完全读取对象之前删除、截断或扩大对象，分片将暂停。

### 列表

当 `discovery` 为 `list` 时，每个分片在启动时列出其自己文件夹中的对象。此方法需要将 `shard_split` 设置为 `shard_prefixes` 并省略 `manifest` 参数。分片 `N` 读取 `<source_prefix>/N/` 中的对象。例如，如果 `source_prefix` 为 `listed/` 并且索引有两个分片，则分片 0 读取 `listed/0/`，分片 1 读取 `listed/1/`。列表包括嵌套文件夹，最多 64 级深。

分片每次启动时都会列出其文件夹，包括重启、重新定位或设置更新后。在创建索引之前将所有对象放入文件夹中，并且在摄取期间不要更改它们。如果对象在列表之间发生更改，分片会按以下方式处理它们：

* 在上一次列表之后添加的对象仅在其名称排序在分片正在读取的对象之后时才会被读取。
* 未读取的已删除对象会被跳过。
* 调整大小的对象会读取到其新大小。
* 如果分片正在读取的对象被删除且文件夹中还有其他对象，则分片暂停。
* 如果文件夹中没有对象，则分片不读取任何内容并报告延迟为 `0`。

不在任何分片文件夹中的对象不会被读取。

## 在分片之间划分对象

每个分片从相同的设置确定其自己的对象部分，因此每个记录恰好被一个分片读取。`shard_split` 参数支持以下值：

* `whole_files`：每个对象根据其键的哈希分配给一个分片。此方法平衡每个分片的对象数量，不考虑对象大小。
* `shard_prefixes`：`<source_prefix>/N/` 中的对象分配给分片 `N`。
* `equal_bytes`：在 `source_url` 中指定的单个对象被划分为每个分片一个字节范围。每个范围边界向前移动到下一行的开头，以便没有记录在分片之间拆分。清单必须恰好包含这一个对象，并且其大小必须大于 0。

## 一次性摄取

每个文档 ID 由分片号、对象键和记录开始的字节偏移量构建。如果在崩溃或重启后再次读取记录，它会接收相同的 ID 并覆盖早期的副本，因此每个记录恰好产生一个文档。

## 监控摄取进度

`consumer_stats.pointer_based_lag` 指标报告分片尚未读取的字节数。当此指标在每个分片上为 `0` 时，摄取完成。有关更多信息，请参阅[拉取式摄取指标]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/index/#pull-based-ingestion-metrics)。

## 错误

以下错误会暂停分片：

* 配置错误。原因会写入日志。
* 读取错误，例如缺少对象或达到成本限制。
* 对象大小不匹配。源验证每个对象具有其声明的大小。如果对象比声明的短或长，或者声明为空但包含数据，则分片暂停，以免索引部分数据。

无法解析的行根据 `error_strategy` 设置处理。有关更多信息，请参阅[更新错误策略]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/index/#updating-the-error-policy)。

## 限制

对象存储源具有以下限制：

* 不支持压缩文件，例如 gzip 文件。
* 您无法在现有索引上更改 `manifest`、`source_url`、`source_prefix`、`shard_split` 或 `discovery` 参数。要更改这些参数，请创建一个新索引。

## 相关文档

* [拉取式摄取]({{site.url}}{{site.baseurl}}/im-plugin/pull-based-ingestion/index/)
* [拉取式摄取管理 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/pull-based-ingestion-management/)
