---
layout: default
title: 删除快照
parent: 快照 API
nav_order: 7
---

## 删除快照
**1.0 版本引入**
{: .label .label-purple }

从存储库中删除快照。

* 要了解有关快照的更多信息，请参阅[快照]({{site.url}}{{site.baseurl}}/opensearch/snapshots/index)。

* 要查看存储库列表，请参阅 [cat repositories]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-repositories)。

* 要查看快照列表，请参阅 [cat snapshots]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-snapshots)。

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
{% include copy-curl.html %}

#### 示例响应

成功后，响应返回以下 JSON 对象：

```json
{
  "acknowledged": true
}
```

要验证快照已删除，请使用[获取快照]({{site.url}}{{site.baseurl}}/api-reference/snapshots/get-snapshot) API，将快照名称作为 `snapshot` 路径参数传递。
{: .note}
