---
layout: default
title: 删除工作流
parent: 工作流 API
nav_order: 80
---

# 删除工作流

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
{: .warning}

当你不再需要工作流模板时，可以通过调用 Delete Workflow API 来删除它。

请注意，删除工作流仅删除存储的模板，但不会取消预配其资源。

## 路径和 HTTP 方法

```json
DELETE /_plugins/_flow_framework/workflow/<workflow_id>
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `workflow_id` | String | 要检索的工作流的 ID。必需。 |

#### 示例请求

```
DELETE /_plugins/_flow_framework/workflow/8xL8bowB8y25Tqfenm50
```
{% include copy-curl.html %}

#### 示例响应

如果工作流存在，删除响应包含删除状态，其中 `result` 字段在成功时设置为 `deleted`，如果工作流不存在（可能已被删除）则设置为 `not_found`：

```json
{
  "_index": ".plugins-flow_framework-templates",
  "_id": "8xL8bowB8y25Tqfenm50",
  "_version": 2,
  "result": "deleted",
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 2,
  "_primary_term": 1
}
```
