---
layout: default
title: CAT 任务
parent: CAT API

nav_order: 70
has_children: false
redirect_from:
- /opensearch/rest-api/cat/cat-tasks/
---

# CAT 任务
**1.0 版本引入**
{: .label .label-purple }

CAT 任务操作列出集群上当前运行的所有任务的进度。

## 示例

```
GET _cat/tasks?v
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET _cat/tasks
```

## URL 参数

所有 CAT 任务 URL 参数都是可选的。

除了[通用 URL 参数]({{site.url}}{{site.baseurl}}/api-reference/cat/index)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
nodes | 列表 | 逗号分隔的节点 ID 或名称列表，用于限制返回的信息。使用 `_local` 返回你正在连接的节点的信息，指定节点名称以获取特定节点的信息，或保持参数为空以获取所有节点的信息。
detailed | 布尔值 | 返回详细的任务信息。（默认：false）
parent_task_id | 字符串 | 返回具有指定父任务 ID（node_id:task_number）的任务。保持为空或设置为 -1 以返回所有任务。
time | 时间 | 指定时间单位。例如，`5d` 或 `7h`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。


## 响应

```json
action | task_id | parent_task_id | type | start_time | timestamp | running_time | ip | node
cluster:monitor/tasks/lists | 1vo54NuxSxOrbPEYdkSF0w:168062 | - | transport | 1624337809471 | 04:56:49 | 489.5ms | 172.18.0.4 | odfe-node1     
```
