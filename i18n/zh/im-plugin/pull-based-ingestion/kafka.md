---
title: Kafka 源
---

# 用于拉取式摄取的 Kafka 源
<Badge type="tip" text="3.0 版本引入" />

`kafka` 源允许索引从 Apache Kafka 主题消费消息。每个 OpenSearch 分片从主题的一个分区读取。有关更多信息，请参阅[流分区](/im-plugin/pull-based-ingestion/#stream-partitioning)。

## 先决条件

在创建使用 Kafka 源的索引之前，请在每个节点上使用 `bin/opensearch-plugin install ingestion-kafka` 安装 `ingestion-kafka` 插件。

## 创建索引

以下请求创建一个在分段复制模式下从 Kafka 主题拉取数据的索引。有关其他可用模式，请参阅[摄取模式](/im-plugin/pull-based-ingestion/#ingestion-modes)：

```json
PUT /my-index
{
  "settings": {
    "ingestion_source": {
      "type": "kafka",
      "pointer.init.reset": "earliest",
      "param": {
        "topic": "test",
        "bootstrap_servers": "localhost:49353"
      }
    },
    "index.number_of_shards": 1,
    "index.number_of_replicas": 1,
    "index": {
      "replication.type": "SEGMENT"
    }
  },
  "mappings": {
    "properties": {
      "name": {
        "type": "text"
      },
      "age": {
        "type": "integer"
      }
    }
  }
}
```

有关所有 `ingestion_source` 设置，请参阅[摄取源设置](/im-plugin/pull-based-ingestion/#ingestion-source-settings)。

## 源参数

下表列出了源参数。在 `ingestion_source` 的 `param` 对象中指定它们。

| 参数 | 必需 | 描述 |
| :--- | :--- | :--- |
| `topic` | 是 | 要消费的 Kafka 主题。 |
| `bootstrap_servers` | 是 | Kafka 服务器地址。 |

可选地，您可以提供额外的标准 Kafka 消费者参数（例如 `fetch.min.bytes`）。这些参数直接传递给 Kafka 消费者。

## 相关文档

* [拉取式摄取](/im-plugin/pull-based-ingestion/)
* [拉取式摄取管理 API](/api-reference/index-apis/pull-based-ingestion-management)
