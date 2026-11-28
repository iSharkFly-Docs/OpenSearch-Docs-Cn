---
layout: default
title: 恢复快照
parent: 快照 API

nav_order: 9
---

# 恢复快照
**1.0 版本引入**
{: .label .label-purple }

恢复集群或指定数据流和索引的快照。

* 有关索引和集群的信息，请参阅 [OpenSearch 简介]({{site.url}}{{site.baseurl}}/opensearch/index)。

* 有关数据流的信息，请参阅[数据流]({{site.url}}{{site.baseurl}}/opensearch/data-streams)。

如果集群中已存在与要恢复的索引同名的打开索引，你必须关闭、删除或重命名这些索引。有关重命名索引的信息，请参阅[示例请求](#示例请求)。有关关闭索引的信息，请参阅[关闭索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/close-index)。
{: .note}

## 路径参数

| 参数 | 数据类型 | 描述 |
:--- | :--- | :---
repository | 字符串 | 包含要恢复的快照的存储库。 |
| snapshot | 字符串 | 要恢复的快照。 |

## 查询参数

参数 | 数据类型 | 描述
:--- | :--- | :---
wait_for_completion | 布尔值 | 是否等待快照恢复完成后再继续。 |

### 请求字段

所有请求正文参数都是可选的。

| 参数 | 数据类型 | 描述 |
:--- | :--- | :--- 
| ignore_unavailable | 布尔值 | 如何处理缺失或关闭的数据流或索引。如果为 `false`，请求对任何缺失或关闭的数据流或索引返回错误。如果为 `true`，请求忽略缺失或关闭的数据流和索引。默认为 `false`。 |
| ignore_index_settings | 布尔值 | 不想从快照恢复的索引设置的逗号分隔列表。 |
| include_aliases | 布尔值 | 如何处理原始快照中的索引别名。如果为 `true`，恢复原始快照中的索引别名。如果为 `false`，不恢复别名及其关联的索引。默认为 `true`。 |
| include_global_state | 布尔值 | 是否恢复当前集群状态<sup>1</sup>。如果为 `false`，不恢复集群状态。如果为 `true`，恢复当前集群状态。默认为 `false`。|
| index_settings | 字符串 | 要在所有恢复的索引中添加或更改的设置的逗号分隔列表。使用此参数在快照恢复期间覆盖索引设置。对于数据流，这些索引设置应用于恢复的后备索引。 |
| indices | 字符串 | 要从快照恢复的数据流和索引的逗号分隔列表。支持多索引语法。默认情况下，恢复操作包括快照中的所有数据流和索引。如果提供此参数，恢复操作仅包括你指定的数据流和索引。 |
| partial | 布尔值 | 如果快照中的索引没有所有可用的主分片，恢复操作的行为方式。如果为 `false`，当快照中任何索引没有所有可用的主分片时，整个恢复操作失败。<br /> <br />如果为 `true`，允许恢复具有不可用分片的索引的部分快照。只有成功包含在快照中的分片才会被恢复。所有缺失的分片都会被重新创建为空。默认情况下，如果快照中包含的一个或多个索引没有所有可用的主分片，则整个恢复操作失败。要更改此行为，请将 `partial` 设置为 `true`。默认为 `false`。 |
| rename_pattern | 字符串 | 应用于恢复的数据流和索引的模式。与重命名模式匹配的数据流和索引将根据 `rename_replacement` 重命名。<br /><br />重命名模式按照支持引用原始文本的正则表达式定义应用。<br /> <br />如果两个或多个数据流或索引被重命名为相同的名称，请求失败。如果重命名恢复的数据流，其后备索引也会被重命名。例如，如果将 logs 数据流重命名为 `recovered-logs`，后备索引 `.ds-logs-1` 被重命名为 `.ds-recovered-logs-1`。<br /> <br />如果重命名恢复的流，请确保索引模板与新流名称匹配。如果没有匹配的索引模板名称，流无法滚动，新的后备索引不会被创建。|
| rename_replacement | 字符串 | 重命名替换字符串。有关更多信息，请参阅 `rename_pattern`。|
| source_remote_store_repository | 字符串 | 正在恢复的源索引的远程存储存储库名称。如果未提供，快照恢复 API 将使用创建快照时注册的存储库。
| wait_for_completion | 布尔值 | 是否在恢复操作完成后返回响应。如果为 `false`，请求在恢复操作初始化时返回响应。如果为 `true`，请求在恢复操作完成时返回响应。默认为 `false`。 |

<sup>1</sup>集群状态包括：
* 持久集群设置
* 索引模板
* 旧版索引模板
* 摄取管道
* 索引生命周期策略

#### 示例请求

以下请求从 `my-first-snapshot` 恢复 `opendistro-reports-definitions` 索引。`rename_pattern` 和 `rename_replacement` 组合导致索引被重命名为 `opendistro-reports-definitions_restored`，因为集群中不允许重复的打开索引名称。

````json
POST /_snapshot/my-opensearch-repo/my-first-snapshot/_restore
{
  "indices": "opendistro-reports-definitions",
  "ignore_unavailable": true,
  "include_global_state": false,              
  "rename_pattern": "(.+)",
  "rename_replacement": "$1_restored",
  "include_aliases": false
}
````

#### 示例响应

成功后，响应返回以下 JSON 对象：

````json
{
  "snapshot" : {
    "snapshot" : "my-first-snapshot",
    "indices" : [ ],
    "shards" : {
      "total" : 0,
      "failed" : 0,
      "successful" : 0
    }
  }
}
````
除了快照名称外，所有属性都是空或 `0`。这是因为快照生成后对卷所做的任何更改都会丢失。但是，如果你调用[获取快照]({{site.url}}{{site.baseurl}}/api-reference/snapshots/get-snapshot) API 检查快照，将返回完整填充的快照对象。

## 响应字段

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- | 
| snapshot | 字符串 | 快照名称。 |
| indices | 数组 | 快照中的索引。 |
| shards | 对象 | 创建的分片总数以及成功和失败的分片数。 |

如果快照中的打开索引已存在于集群中，并且你不删除、关闭或重命名它们，API 返回如下错误：
{: .note}

````json
{
  "error" : {
    "root_cause" : [
      {
        "type" : "snapshot_restore_exception",
        "reason" : "[my-opensearch-repo:my-first-snapshot/dCK4Qth-TymRQ7Tu7Iga0g] cannot restore index [.opendistro-reports-definitions] because an open index with same name already exists in the cluster. Either close or delete the existing index or restore the index under a different name by providing a rename pattern and replacement name"
      }
    ],
    "type" : "snapshot_restore_exception",
    "reason" : "[my-opensearch-repo:my-first-snapshot/dCK4Qth-TymRQ7Tu7Iga0g] cannot restore index [.opendistro-reports-definitions] because an open index with same name already exists in the cluster. Either close or delete the existing index or restore the index under a different name by providing a rename pattern and replacement name"
  },
  "status" : 500
}
````
