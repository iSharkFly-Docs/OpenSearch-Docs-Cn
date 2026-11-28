---
layout: default
title: 删除任务
parent: 任务 API
grand_parent: ML Commons API
nav_order: 20
---

# 删除任务

根据 `task_id` 删除任务。

ML Commons 在运行删除请求时不检查任务状态。存在当前正在运行的任务在完成之前被删除的风险。要检查任务状态，请在删除任务之前运行 `GET /_plugins/_ml/tasks/<task_id>`。
{: .note}

### 路径和 HTTP 方法

```json
DELETE /_plugins/_ml/tasks/<task_id>
```

#### 示例请求

```json
DELETE /_plugins/_ml/tasks/xQRYLX8BydmmU1x6nuD3
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "_index" : ".plugins-ml-task",
  "_id" : "xQRYLX8BydmmU1x6nuD3",
  "_version" : 4,
  "result" : "deleted",
  "_shards" : {
    "total" : 2,
    "successful" : 2,
    "failed" : 0
  },
  "_seq_no" : 42,
  "_primary_term" : 7
}
```
