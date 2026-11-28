---
layout: default
title: 取消预配工作流
parent: 工作流 API
nav_order: 70
---

# 取消预配工作流

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
{: .warning}

当你不再需要工作流时，可以取消预配其资源。大多数创建资源的工作流步骤都有相应的工作流步骤来撤销该操作。要检索当前为工作流创建的所有资源，请调用 [Get Workflow Status API]({{site.url}}{{site.baseurl}}/automating-configurations/api/get-workflow-status/)。当你调用 Deprovision Workflow API 时，Get Workflow Status API 响应的 `resources_created` 字段中包含的资源将使用与预配它们的步骤相对应的工作流步骤被移除。

工作流以相反的顺序执行预配工作流步骤。如果由于资源依赖关系而发生失败，例如防止删除仍处于部署状态的已注册模型，工作流会尝试重试。

## 路径和 HTTP 方法

```json
POST /_plugins/_flow_framework/workflow/<workflow_id>/_deprovision
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `workflow_id` | String | 要取消预配的工作流的 ID。必需。 |

### 示例请求

```json
POST /_plugins/_flow_framework/workflow/8xL8bowB8y25Tqfenm50/_deprovision
```
{% include copy-curl.html %}

### 示例响应

如果取消预配成功，OpenSearch 响应与请求中使用的相同 `workflow_id`：

```json
{
  "workflow_id" : "8xL8bowB8y25Tqfenm50"
}
```

如果取消预配未完全移除所有资源，OpenSearch 响应 `202 (ACCEPTED)` 状态并标识未取消预配的资源：

```json
{
    "error": "Failed to deprovision some resources: [connector_id Lw7PX4wBfVtHp98y06wV]."
}
```

在某些情况下，失败是因为另一个依赖资源需要一些时间才能被移除。在这种情况下，你可以尝试再次发送相同的请求。
{: .tip}

要获取比错误响应摘要提供的更详细的取消预配状态，请查询 [Get Workflow Status API]({{site.url}}{{site.baseurl}}/automating-configurations/api/get-workflow-status/)。

成功后，工作流返回到 `NOT_STARTED` 状态。如果某些资源尚未被移除，它们会在响应中提供。
