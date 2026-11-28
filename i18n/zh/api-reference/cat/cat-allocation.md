---
title: CAT 分配
---

# CAT 分配
<Badge type="tip" text="1.0 版本引入" />

CAT 分配操作列出索引的磁盘空间分配以及每个节点上的分片数量。

## 示例

```json
GET _cat/allocation?v
```

要将信息限制为特定节点，请在查询后添加节点名称：

```json
GET _cat/allocation/<node_name>
```

如果你想获取多个节点的信息，请用逗号分隔节点名称：

```json
GET _cat/allocation/node_name_1,node_name_2,node_name_3
```

## 路径和 HTTP 方法

```
GET _cat/allocation?v
GET _cat/allocation/<node_name>
```

## URL 参数

所有 CAT 分配 URL 参数都是可选的。

除了[通用 URL 参数](/api-reference/cat/)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
bytes | 字节大小 | 指定字节大小的单位。例如，`7kb` 或 `6gb`。有关更多信息，请参阅[支持的单位](/api-reference/units)。
local | 布尔值 | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认为 false。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。

## 响应

以下响应显示八个分片分配给两个可用节点中的每一个：

```json
shards | disk.indices | disk.used | disk.avail | disk.total | disk.percent host | ip          | node
  8    |   989.4kb    |   25.9gb  |   32.4gb   |   58.4gb   |   44 172.18.0.4   | 172.18.0.4  | odfe-node1
  8    |   962.4kb    |   25.9gb  |   32.4gb   |   58.4gb   |   44 172.18.0.3   | 172.18.0.3  | odfe-node2
```
