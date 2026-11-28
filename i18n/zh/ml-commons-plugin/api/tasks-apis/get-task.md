---
layout: default
title: 获取任务
parent: 任务 API
grand_parent: ML Commons API
nav_order: 10
---

# 获取任务

您可以使用 `task_id` 检索有关任务的信息。

## 路径和 HTTP 方法

```json
GET /_plugins/_ml/tasks/<task_id>
```

#### 示例请求

```json
GET /_plugins/_ml/tasks/MsBi1YsB0jLkkocYjD5f
```
{% include copy-curl.html %}

#### 示例响应

响应包含有关任务的信息。

```json
{
  "model_id" : "l7lamX8BO5w8y8Ra2oty",
  "task_type" : "TRAINING",
  "function_name" : "KMEANS",
  "state" : "COMPLETED",
  "input_type" : "SEARCH_QUERY",
  "worker_node" : "54xOe0w8Qjyze00UuLDfdA",
  "create_time" : 1647545342556,
  "last_update_time" : 1647545342587,
  "is_async" : true
}
```
