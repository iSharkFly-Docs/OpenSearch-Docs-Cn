---
title: CAT 节点属性
---

# CAT 节点属性
<Badge type="tip" text="1.0 版本引入" />

CAT 节点属性操作列出自定义节点的属性。

## 示例

```
GET _cat/nodeattrs?v
```

## 路径和 HTTP 方法

```
GET _cat/nodeattrs
```

## URL 参数

所有 CAT 节点属性 URL 参数都是可选的。

除了[通用 URL 参数](/api-reference/cat/)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
local | 布尔值 | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认为 false。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。

## 响应

```json
node | host | ip | attr | value
odfe-node2 | 172.18.0.3 | 172.18.0.3 | testattr | test
```
