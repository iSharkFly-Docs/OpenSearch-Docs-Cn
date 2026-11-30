---
title: Kinesis 源
---

# 用于拉取式摄取的 Kinesis 源
<Badge type="tip" text="3.0 版本引入" />

::: danger WARNING
这是一个实验性功能，不建议在生产环境中使用。有关该功能进展的更新或如果您想留下反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/)上的讨论。
:::

`kinesis` 源允许索引从 Amazon Kinesis 数据流消费记录。每个 OpenSearch 分片从一个 Kinesis 分片读取。有关更多信息，请参阅[流分区](/im-plugin/pull-based-ingestion/#stream-partitioning)。

## 先决条件

在创建使用 Kinesis 源的索引之前，请在每个节点上使用 `bin/opensearch-plugin install ingestion-kinesis` 安装 `ingestion-kinesis` 插件。

## 创建索引

以下请求创建一个在分段复制模式下从 Kinesis 流拉取数据的索引。有关其他可用模式，请参阅[摄取模式](/im-plugin/pull-based-ingestion/#ingestion-modes)：

```json
PUT /my-index
{
  "settings": {
    "ingestion_source": {
      "type": "kinesis",
      "pointer.init.reset": "earliest",
      "param": {
        "stream": "test",
        "region": "us-east-1",
        "access_key": "<access_key>",
        "secret_key": "<secret_key>"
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
| `stream` | 是 | Kinesis 流名称。 |
| `region` | 是 | AWS 区域。 |
| `access_key` | 是 | AWS 访问密钥。 |
| `secret_key` | 是 | AWS 秘密密钥。 |
| `endpoint_override` | 否 | Kinesis 服务的自定义端点。 |

当您按偏移量重置 Kinesis 消费者时，请提供 Kinesis 序列号作为偏移量。有关更多信息，请参阅[恢复摄取 API](/api-reference/index-apis/resume-ingestion)。

## 相关文档

* [拉取式摄取](/im-plugin/pull-based-ingestion/)
* [拉取式摄取管理 API](/api-reference/index-apis/pull-based-ingestion-management)
