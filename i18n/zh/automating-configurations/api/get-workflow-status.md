---
layout: default
title: 获取工作流状态
parent: 工作流 API
nav_order: 40
---

# 获取工作流状态

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
{: .warning}

[预配工作流]({{site.url}}{{site.baseurl}}/automating-configurations/api/provision-workflow/)可能需要相当长的时间，特别是当操作与 OpenSearch 索引操作相关联时。Get Workflow State API 允许监控预配部署状态直到完成。

## 路径和 HTTP 方法

```json
GET /_plugins/_flow_framework/workflow/<workflow_id>/_status
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `workflow_id` | String | 要获取状态的工作流的 ID。`PUT` 方法必需。 |

## 查询参数

`all` 参数指定响应是否应返回所有字段。

设置为 `false`（默认值）时，响应包含以下字段：

- `workflow_id`
- 任何 `error` 状态
- `state`
- `resources_created` 列表

设置为 `true` 时，响应包含以下附加字段：

- `provisioning_progress`
- `provision_start_time`
- `provision_end_time`
- `user`
- `user_outputs`

要在响应中接收所有可用字段，请将 `all` 设置为 `true`：

```json
GET /_plugins/_flow_framework/workflow/8xL8bowB8y25Tqfenm50/_status?all=true
```
{% include copy-curl.html %}

#### 示例请求

```json
GET /_plugins/_flow_framework/workflow/8xL8bowB8y25Tqfenm50/_status
```
{% include copy-curl.html %}


#### 示例响应

OpenSearch 响应预配状态摘要和已创建资源列表。

在预配开始之前，OpenSearch 不返回任何资源：

```json
{
  "workflow_id" : "8xL8bowB8y25Tqfenm50",
  "state": "NOT_STARTED"
}
```

在预配进行中时，OpenSearch 返回部分资源列表：

```json
{
  "workflow_id" : "8xL8bowB8y25Tqfenm50",
  "state": "PROVISIONING",
  "resources_created": [
    {
      "workflow_step_name": "create_connector",
      "workflow_step_id": "create_connector_1",
      "resource_type": "connector_id",
      "resource_id": "NdjCQYwBLmvn802B0IwE"
    }
  ]
}
```

预配完成后，OpenSearch 返回完整资源列表：

```json
{
  "workflow_id" : "8xL8bowB8y25Tqfenm50",
  "state": "COMPLETED",
  "resources_created": [
    {
      "workflow_step_name": "create_connector",
      "workflow_step_id": "create_connector_1",
      "resource_type": "connector_id",
      "resource_id": "NdjCQYwBLmvn802B0IwE"
    },
    {
      "workflow_step_name": "register_remote_model",
      "workflow_step_id": "register_model_2",
      "resource_type": "model_id",
      "resource_id": "N9jCQYwBLmvn802B0oyh"
    }
  ]
}
```
