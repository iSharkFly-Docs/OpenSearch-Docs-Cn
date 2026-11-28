---
title: CAT 待处理任务
---

# CAT 待处理任务
<Badge type="tip" text="1.0 版本引入" />

CAT 待处理任务操作列出所有待处理任务的进度，包括任务优先级和在队列中的时间。

## 示例

```
GET _cat/pending_tasks?v
```

## 路径和 HTTP 方法

```
GET _cat/pending_tasks
```

## URL 参数

所有 CAT 节点 URL 参数都是可选的。

除了[通用 URL 参数](/api-reference/cat/)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
local | 布尔值 | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认为 false。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。
time | 时间 | 指定时间单位。例如，`5d` 或 `7h`。有关更多信息，请参阅[支持的单位](/api-reference/units)。

## 响应

```json
insertOrder | timeInQueue | priority | source
  1786      |    1.8s     |  URGENT  | shard-started
```
