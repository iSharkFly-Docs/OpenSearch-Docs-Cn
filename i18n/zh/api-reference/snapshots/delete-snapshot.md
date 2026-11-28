---
title: 删除快照
---

## 删除快照
<Badge type="tip" text="1.0 版本引入" />

从存储库中删除快照。

* 要了解有关快照的更多信息，请参阅[快照](/tuning-your-cluster/availability-and-recovery/snapshots/)。

* 要查看存储库列表，请参阅 [cat repositories](/api-reference/cat/cat-repositories)。

* 要查看快照列表，请参阅 [cat snapshots](/api-reference/cat/cat-snapshots)。

## 路径参数

参数 | 数据类型 | 描述
:--- | :--- | :---
repository | 字符串 | 包含快照的存储库。 |
snapshot | 字符串 | 要删除的快照。 |

#### 示例请求

以下请求从 `my-opensearch-repo` 存储库中删除名为 `my-first-snapshot` 的快照：

```json
DELETE _snapshot/my-opensearch-repo/my-first-snapshot
```

#### 示例响应

成功后，响应返回以下 JSON 对象：

```json
{
  "acknowledged": true
}
```

::: info NOTE
要验证快照已删除，请使用[获取快照](/api-reference/snapshots/get-snapshot) API，将快照名称作为 `snapshot` 路径参数传递。
:::
