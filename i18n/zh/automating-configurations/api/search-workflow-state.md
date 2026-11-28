---
title: 搜索工作流状态
---

# 搜索工作流

::: danger WARNING
这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
:::

你可以通过将查询与字段匹配来搜索工作流创建的资源。你可以搜索的字段对应于 [Get Workflow Status API](/automating-configurations/api/get-workflow-status) 返回的字段。

## 路径和 HTTP 方法

```json
GET /_plugins/_flow_framework/workflow/state/_search
POST /_plugins/_flow_framework/workflow/state/_search
```

#### 示例请求：所有状态为 `NOT_STARTED` 的工作流

```json
GET /_plugins/_flow_framework/workflow/state/_search
{
  "query": {
    "match": {
      "state": "NOT_STARTED"
    }
  }
}
```

#### 示例请求：所有具有 `resources_created` 字段且 `workflow_step_id` 为 `register_model_2` 的工作流

```json
GET /_plugins/_flow_framework/workflow/state/_search
{
  "query": {
    "nested": {
      "path": "resources_created",
      "query": {
        "bool": {
          "must": [
            {
              "match": {
                "resources_created.workflow_step_id": "register_model_2"
              }
            }
          ]
        }
      }
    }
  }
}
```

#### 示例响应

响应包含匹配搜索参数的文档。
