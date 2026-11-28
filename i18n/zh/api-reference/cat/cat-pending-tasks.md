---
layout: default
title: CAT 待处理任务
parent: CAT API

nav_order: 45
has_children: false
redirect_from:
- /opensearch/rest-api/cat/cat-pending-tasks/
---

# CAT 待处理任务
**1.0 版本引入**
{: .label .label-purple }

CAT 待处理任务操作列出所有待处理任务的进度，包括任务优先级和在队列中的时间。

## 示例

```
GET _cat/pending_tasks?v
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET _cat/pending_tasks
```

## URL 参数

所有 CAT 节点 URL 参数都是可选的。

除了[通用 URL 参数]({{site.url}}{{site.baseurl}}/api-reference/cat/index)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
local | 布尔值 | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认为 false。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。
time | 时间 | 指定时间单位。例如，`5d` 或 `7h`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。

## 响应

```json
insertOrder | timeInQueue | priority | source
  1786      |    1.8s     |  URGENT  | shard-started
```
