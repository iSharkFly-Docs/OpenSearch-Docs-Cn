---
title: CAT 健康状况
---

# CAT 健康状况
<Badge type="tip" text="1.0 版本引入" />

CAT 健康状况操作列出集群的状态、集群运行时间、节点数量以及其他有助于分析集群健康状况的有用信息。

## 示例

```json
GET _cat/health?v
```

## 路径和 HTTP 方法

```
GET _cat/health?v
```

## URL 参数

所有 CAT 健康状况 URL 参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
time | 时间 | 指定时间单位。例如，`5d` 或 `7h`。有关更多信息，请参阅[支持的单位](/api-reference/units)。
ts | 布尔值 | 如果为 true，则返回 HH:MM:SS 和 Unix 纪元时间戳。默认为 true。

## 响应

```json
GET _cat/health?v&time=5d

epoch | timestamp | cluster | status | node.total | node.data | shards | pri | relo | init | unassign | pending_tasks | max_task_wait_time | active_shards_percent
1624248112 | 04:01:52 | odfe-cluster | green | 2 | 2 | 16 | 8 | 0 | 0 | 0 | 0 | - | 100.0%
```
