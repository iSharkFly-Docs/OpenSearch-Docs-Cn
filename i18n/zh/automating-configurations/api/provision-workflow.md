---
layout: default
title: 预配工作流
parent: 工作流 API
nav_order: 30
---

# 预配工作流

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
{: .warning}

预配工作流是通常由集群管理员执行的一次性设置过程，用于创建最终用户将使用的资源。

`workflows` 模板字段可以包含多个工作流。带有 `provision` 键的工作流可以使用此 API 执行。当调用 [Create or Update Workflow API]({{site.url}}{{site.baseurl}}/automating-configurations/api/create-workflow/) 并将 `provision` 参数设置为 `true` 时，也会执行此 API。

你只能在工作流尚未预配时预配它。如果需要重复预配，请先取消预配工作流。
{: .note}

## 路径和 HTTP 方法

```json
POST /_plugins/_flow_framework/workflow/<workflow_id>/_provision
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `workflow_id` | String | 要预配的工作流的 ID。必需。 |

#### 示例请求

```json
POST /_plugins/_flow_framework/workflow/8xL8bowB8y25Tqfenm50/_provision
```
{% include copy-curl.html %}

#### 示例响应

OpenSearch 响应与请求中使用的相同 `workflow_id`：

```json
{
  "workflow_id" : "8xL8bowB8y25Tqfenm50"
}
```

要获取预配状态，请查询 [Get Workflow State API]({{site.url}}{{site.baseurl}}/automating-configurations/api/get-workflow-status/)。
