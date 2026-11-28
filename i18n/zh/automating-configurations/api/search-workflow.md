---
layout: default
title: 搜索工作流
parent: 工作流 API
nav_order: 60
---

# 搜索工作流

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
{: .warning}

你可以使用 `workflow_id` 检索已创建的工作流，或使用匹配字段的查询搜索工作流。你可以使用 `use_case` 字段搜索类似的工作流。

## 路径和 HTTP 方法

```json
GET /_plugins/_flow_framework/workflow/_search
POST /_plugins/_flow_framework/workflow/_search
```

#### 示例请求：所有已创建的工作流

```json
GET /_plugins/_flow_framework/workflow/_search
{
  "query": {
    "match_all": {}
  }
}
```
{% include copy-curl.html %}

#### 示例请求：所有 `use_case` 为 `REMOTE_MODEL_DEPLOYMENT` 的工作流

```json
GET /_plugins/_flow_framework/workflow/_search
{
  "query": {
    "match": {
      "use_case": "REMOTE_MODEL_DEPLOYMENT"
    }
  }
}
```
{% include copy-curl.html %}

#### 示例响应

OpenSearch 响应匹配搜索参数的工作流模板列表。
