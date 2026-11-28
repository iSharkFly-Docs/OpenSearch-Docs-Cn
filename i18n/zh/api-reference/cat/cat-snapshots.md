---
title: CAT 快照
---

# CAT 快照
<Badge type="tip" text="1.0 版本引入" />

CAT 快照操作列出仓库的所有快照。

## 示例

```
GET _cat/snapshots?v
```

## 路径和 HTTP 方法

```
GET _cat/snapshots
```

## URL 参数

所有 CAT 快照 URL 参数都是可选的。

除了[通用 URL 参数](/api-reference/cat/)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。
time | 时间 | 指定时间单位。例如，`5d` 或 `7h`。有关更多信息，请参阅[支持的单位](/api-reference/units)。

## 响应

```json
index | shard | prirep | state   | docs | store | ip |       | node
plugins | 0   |   p    | STARTED |   0  |  208b | 172.18.0.4 | odfe-node1
plugins | 0   |   r    | STARTED |   0  |  208b | 172.18.0.3 |  odfe-node2          
```
