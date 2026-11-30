---
layout: default
title: Delete task
parent: Tasks APIs
nav_order: 30
---

# 删除任务 API
**引入版本 3.9**
{: .label .label-purple }

使用删除任务 API 删除已完成任务的存储结果。例如，当您运行受支持的操作并设置 `wait_for_completion=false` 时，OpenSearch 会存储任务结果，以便您稍后可以使用[获取任务 API]({{site.url}}{{site.baseurl}}/api-reference/tasks/get-tasks/) 检索它。当您不再需要该结果时，请将其删除以释放相关存储空间。

删除任务 API 不会取消或删除正在运行的任务。要停止正在运行的任务，请使用[取消任务 API]({{site.url}}{{site.baseurl}}/api-reference/tasks/cancel-tasks/)。
{: .important }

<!-- spec_insert_start
api: tasks.delete
component: endpoints
-->
## 端点
```json
DELETE /_tasks/{task_id}
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: tasks.delete
component: path_parameters
-->
## 路径参数

下表列出了可用的路径参数。

| 参数 | 必需 | 数据类型 | 描述 |
| :--- | :--- | :--- | :--- |
| `task_id` | **必需** | String | 要删除的已存储的已完成任务结果的 ID（`node_id:task_number`）。 |

<!-- spec_insert_end -->

## 示例请求

以下请求删除任务 `JzrCxdtFTCO_RaINw8ckNA:54321` 的存储结果：

<!-- spec_insert_start
component: example_code
rest: DELETE /_tasks/JzrCxdtFTCO_RaINw8ckNA:54321
-->
{% capture step1_rest %}
DELETE /_tasks/JzrCxdtFTCO_RaINw8ckNA:54321
{% endcapture %}

{% capture step1_python %}


response = client.tasks.delete(
  task_id = "JzrCxdtFTCO_RaINw8ckNA:54321"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

OpenSearch 在删除存储的结果后返回确认：

```json
{
  "acknowledged": true
}
```

成功删除后，获取任务 API 对该任务返回 `404 Not Found` 响应。

## 父任务和子任务

在任务具有正在运行的子任务或已存储的子任务结果时，您无法删除已存储的任务结果。在已存储任务结果的层次结构中，从叶子向根删除结果。例如，在删除其父结果之前删除孙结果，然后删除根结果。

如果任务具有正在运行的子任务或已存储的子任务结果，OpenSearch 将返回 `409 Conflict` 响应。

## 响应代码

下表列出了常见的响应代码。

| HTTP 状态码 | 描述 |
| :--- | :--- |
| `200 OK` | 已存储的已完成任务结果已删除。 |
| `404 Not Found` | 任务未运行且没有存储的结果。 |
| `409 Conflict` | 任务仍在运行、未标记为已完成、具有正在运行的子任务或具有已存储的子任务结果。 |

## 所需权限

如果您使用 Security 插件，请确保您具有适当的权限：`cluster:admin/tasks/delete`。
