---
layout: default
title: 修改数据流
parent: 数据流 API
nav_order: 40
redirect_from:
  - /api-reference/index-apis/modify-data-stream/
---

# 修改数据流 API
**3.8 版本引入**
{: .label .label-purple }

这是一项实验性功能，不建议在生产环境中使用。有关该功能进展的更新或如果您想留下反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/OpenSearch/issues/8271)。
{: .warning}

修改数据流 API 添加或删除[数据流]({{site.url}}{{site.baseurl}}/im-plugin/data-streams/)的后备索引。使用此 API 将预先存在的常规索引迁移到数据流中，或在不删除其数据的情况下分离后备索引。

添加或删除后备索引时，以下行为和限制适用：

- 添加和删除操作仅更改数据流元数据；索引及其数据保持不变。不会创建、删除、恢复或重新定位分片。
- 您可以在单个请求中包含多个添加和删除操作。所有操作都在单个集群状态更新中原子应用，结果与操作顺序无关。
- 数据流代数源自其后备索引（最高的后备索引计数器是写入索引），不能直接设置。
- 不能删除写入索引，删除最后一个后备索引会被拒绝。
- 添加的索引必须将数据流的时间戳字段映射为 `date` 或 `date_nanos`。添加的索引被标记为隐藏；删除的索引再次变为可见。
- 添加的索引不需要遵循 `.ds-<data_stream>-NNNNNN` 命名约定，这允许您将预先存在的常规索引迁移到数据流中。
- 索引不能是多个数据流的后备索引。

## 端点

```json
POST /_data_stream/_modify
```

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `cluster_manager_timeout` | Time | 等待集群管理器节点响应的时间。默认值为 `30s`。 |
| `timeout` | Time | 等待集群响应的时间。默认值为 `30s`。 |

## 请求体字段

下表列出了可用的请求体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `actions` | Array | 要执行的操作列表。您必须提供至少一个操作。必需。 |

`actions` 数组中的每个元素都是一个单键对象，指定一个操作。下表列出了可用的操作字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `add_backing_index.data_stream` | String | 要修改的数据流的名称。必需。 |
| `add_backing_index.index` | String | 要添加为后备索引的索引的名称。必需。 |
| `remove_backing_index.data_stream` | String | 要修改的数据流的名称。必需。 |
| `remove_backing_index.index` | String | 要删除的后备索引的名称。必需。 |
| `add_backing_index` | Object | 将现有索引添加到数据流作为后备索引。可选。 |
| `remove_backing_index` | Object | 从数据流中删除后备索引。可选。 |

## 示例请求

以下请求从 `logs-foo` 数据流中删除一个后备索引，并在单个原子操作中将预先存在的 `legacy-logs-2023` 索引添加到其中：

```json
POST /_data_stream/_modify
{
  "actions": [
    {
      "remove_backing_index": {
        "data_stream": "logs-foo",
        "index": ".ds-logs-foo-000001"
      }
    },
    {
      "add_backing_index": {
        "data_stream": "logs-foo",
        "index": "legacy-logs-2023"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "acknowledged": true
}
```

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/data_stream/modify`。

## 相关文档

- [数据流]({{site.url}}{{site.baseurl}}/im-plugin/data-streams/)
- [数据流统计信息 API]({{site.url}}{{site.baseurl}}/api-reference/data-stream/data-stream-stats/)
