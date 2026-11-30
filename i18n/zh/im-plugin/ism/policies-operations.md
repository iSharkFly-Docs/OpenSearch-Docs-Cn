---
layout: default
title: ISM 支持的操作
nav_order: 10
parent: 策略
grand_parent: 索引状态管理
has_children: false
---


# ISM 支持的操作

ISM 支持以下操作：

- [强制合并](#force-merge)
- [只读](#read-only)
- [读写](#read-write)
- [发布字段域](#publish-field-domains)
- [副本计数](#replica-count)
- [收缩](#shrink)
- [关闭](#close)
- [打开](#open)
- [删除](#delete)
- [滚动](#rollover)
- [通知](#notification)
- [快照](#snapshot)
- [将索引转换为远程](#convert-index-to-remote)
- [索引优先级](#index-priority)
- [分配](#allocation)
- [汇总](#rollup)
- [停止复制](#stop-replication)
- [仅搜索](#search-only)

## 强制合并

通过合并各个分片的段来减少 Lucene 段的数量。此操作会在开始合并过程之前尝试将索引设置为 `read-only` 状态。

参数 | 描述 | 类型 | 必需
:--- | :--- |:--- |:--- |
`max_num_segments` | 要将分片减少到的段数。 | Integer | 是

以下示例将每个分片的段合并为单个段：

```json
{
  "force_merge": {
    "max_num_segments": 1
  }
}
```
{% include copy.html %}

## 只读

将托管索引设置为只读。

`read_only` 操作不带参数：

```json
{
  "read_only": {}
}
```
{% include copy.html %}

将托管索引的索引设置 `index.blocks.write` 设置为 `true`。

`index.blocks.write` 块不会阻止索引刷新。
{: .note}

## 读写

将托管索引设置为可写。

`read_write` 操作不带参数：

```json
{
  "read_write": {}
}
```
{% include copy.html %}

## 发布字段域
**3.9 版本引入**
{: .label .label-purple }

计算托管索引的字段域并将其发布到索引元数据。OpenSearch 使用字段域进行[索引级搜索修剪]({{site.url}}{{site.baseurl}}/search-plugins/index-level-search-pruning/)。

字段域包含一个索引中字段的最小值和最大值。`date_range` 字段域类型适用于 `date` 和 `date_nanos` 字段。对于 `date` 字段，ISM 以纪元毫秒为单位存储边界；对于 `date_nanos` 字段，ISM 以纪元纳秒为单位存储边界。

在计算字段域之前，ISM 会刷新索引。然后，它计算每个配置字段的最小值和最大值，并将它们发布到索引的 `index_field_domains` 元数据。如果配置的字段在索引中没有值，ISM 不会为该字段发布字段域，如果没有生成字段域，则操作完成而不发布任何字段域。

参数 | 描述 | 类型 | 必需
:--- | :--- |:--- |:--- |
`fields` | ISM 计算和发布字段域的字段。 | Array | 是
`fields.field` | 字段名称。 | String | 是
`fields.type` | 字段域类型。有效值为 `date_range`。 | String | 是

以下示例为 `@timestamp` 字段发布 `date_range` 字段域：

```json
{
  "publish_field_domains": {
    "fields": [
      {
        "field": "@timestamp",
        "type": "date_range"
      }
    ]
  }
}
```
{% include copy.html %}

托管索引必须在此操作运行之前被写入阻止，因此在 `publish_field_domains` 之前添加 `read_only` 操作：

```json
{
  "actions": [
    {
      "read_only": {}
    },
    {
      "publish_field_domains": {
        "fields": [
          {
            "field": "@timestamp",
            "type": "date_range"
          }
        ]
      }
    }
  ]
}
```
{% include copy.html %}

仅对在发布后保持写入阻止的索引使用此操作。如果恢复写入，新文档可能超出已发布的字段域，修剪可能会跳过包含匹配文档的索引，从而静默地从搜索中删除结果。
{: .important}

如果启用了 Security 插件，ISM 执行用户必须具有使用 `indices:admin/field_domains/put` 操作发布字段域的权限。

## 副本计数

设置要分配给索引的副本数。

参数 | 描述 | 类型 | 必需
:--- | :--- |:--- |:--- |
`number_of_replicas` | 定义要分配给索引的副本数。 | Integer | 是

以下示例为索引分配两个副本：

```json
{
  "replica_count": {
    "number_of_replicas": 2
  }
}
```
{% include copy.html %}

有关设置副本的信息，请参阅[主分片和副本分片]({{site.url}}{{site.baseurl}}/intro/#primary-and-replica-shards)。

## 收缩

允许您减少索引中主分片的数量。使用此操作，您可以指定：

- 目标索引应包含的主分片数量。
- 目标索引中主分片的最大分片大小。
- 指定一个百分比来收缩目标索引中主分片的数量。

以下示例将索引收缩为一个主分片，通过将 `_shrunken` 附加到源索引名称来命名目标索引，并添加 `my-alias` 别名：

```json
"shrink": {
    "num_new_shards": 1,
    "target_index_name_template": {
        "source": "{% raw %}{{ctx.index}}{% endraw %}_shrunken"
    },
    "aliases": [
      {
        "my-alias": {}
      }
    ],
    "switch_aliases": true,
    "force_unsafe": false
}
```
{% include copy.html %}

参数 | 描述 | 类型 | 示例 | 必需
:--- | :--- |:--- |:--- |
`num_new_shards` | 收缩索引中主分片的最大数量。 | Integer | `5` | 是。但是，它不能与 `max_shard_size` 或 `percentage_of_source_shards` 一起使用。
`max_shard_size` | 目标索引的分片的最大大小（以字节为单位）。 | Keyword | `5gb` | 是，但是，它不能与 `num_new_shards` 或 `percentage_of_source_shards` 一起使用。
`percentage_of_source_shards` | 要收缩的原始主分片数量的百分比。此参数指示收缩主分片数量时要使用的最小百分比。必须在 0.0 和 1.0 之间，不包括。  | Percentage | `0.5` | 是，但不能与 `max_shard_size` 或 `num_new_shards` 一起使用
`target_index_name_template` | 收缩索引的名称。接受字符串和 Mustache 变量 `{% raw %}{{ctx.index}}{% endraw %}` 和 `{% raw %}{{ctx.indexUuid}}{% endraw %}`。 | String 或 Mustache 模板 | `{"source": "{% raw %}{{ctx.index}}_shrunken"}{% endraw %}` | 否
`aliases` | 要添加到新索引的别名。 | Object | `myalias` | 否。它必须是别名对象的数组。
`switch_aliases` | 如果为 `true`，则将别名从源索引复制到目标索引。如果与 `aliases` 字段中的别名存在名称冲突，则使用 `aliases` 字段中的别名。 | Boolean | `true` | 否。默认隐式值为 `false`，这意味着默认情况下不复制任何别名。
`force_unsafe` | 如果为 `true`，即使索引没有副本也会收缩索引。 | Boolean | `false` | 否

如果您想将 `aliases` 添加到操作中，参数必须包含一个[别名对象]({{site.url}}{{site.baseurl}}/api-reference/alias/)数组，如以下示例所示：

```json
"aliases": [
  {
    "my-alias": {}
  },
  {
    "my-second-alias": {
      "is_write_index": false,
      "filter": {
        "multi_match": {
          "query": "QUEEN",
          "fields": ["speaker", "text_entry"]
        }
      },
      "index_routing" : "1",
      "search_routing" : "1"
    }
  }
]
```
{% include copy.html %}

## 关闭

关闭托管索引。

`close` 操作不带参数：

```json
{
  "close": {}
}
```
{% include copy.html %}

关闭的索引仍保留在磁盘上，但不占用 CPU 或内存。您无法从关闭的索引读取、写入或搜索。

如果您需要保留数据的时间比需要主动搜索的时间更长，并且数据节点上有足够的磁盘空间，关闭索引是一个不错的选择。如果您需要再次搜索数据，重新打开关闭的索引比从快照恢复索引更简单。

## 打开

打开托管索引。

`open` 操作不带参数：

```json
{
  "open": {}
}
```
{% include copy.html %}

## 删除

删除托管索引。

`delete` 操作不带参数：

```json
{
  "delete": {}
}
```
{% include copy.html %}

## 滚动

当托管索引满足滚动条件之一时，将别名滚动到新索引。

<p id="important-note"></p>

> **重要**
>
>ISM 根据**设置的间隔**，在**策略的每次执行时**检查操作的条件，_而不是_连续检查。如果在执行检查时值**已达到**或_已超过_配置的限制，则将执行滚动。例如，如果 `min_size` 配置为 100 GiB 的值，ISM 可能会在 99 GiB 时检查索引并且不执行滚动。但是，如果到下一次检查时索引已超过限制（例如，到 105 GiB），则执行该操作。
{: .important}

如果您需要跳过滚动操作，可以将索引设置 `index.plugins.index_state_management.rollover_skip` 设置为 `true`。例如，如果您收到错误消息"Missing alias or not the write index..."，您可以将 `index.plugins.index_state_management.rollover_skip` 参数设置为 `true` 并重试以跳过滚动操作。

索引格式必须匹配模式：`^.*-\d+$`。例如，`(logs-000001)`。
将 `index.plugins.index_state_management.rollover_alias` 设置为要滚动的别名。

`rollover` 操作具有以下参数，所有参数都是可选的。

参数 | 描述 | 类型 | 示例
:--- | :--- |:--- |:---
`min_size` | 滚动索引所需的总主分片存储的最小大小（不计算副本）。例如，如果您将 `min_size` 设置为 100 GiB，并且您的索引有 5 个主分片和 5 个副本分片，每个分片 20 GiB，则所有主分片的总大小为 100 GiB，因此发生滚动。请参阅[**重要**说明](#important-note)。 | String | `20gb` 或 `5mb`
`min_primary_shard_size` | 滚动索引所需的**单个主分片**的最小存储大小。例如，如果您将 `min_primary_shard_size` 设置为 30 GiB，并且索引中的**一个**主分片的大小大于该条件，则发生滚动。请参阅[**重要**说明](#important-note)。 | String | `20gb` 或 `5mb`
`min_doc_count` |  滚动索引所需的最小文档数。请参阅[**重要**说明](#important-note)。 | Integer | `2000000`
`min_index_age` |  滚动索引所需的最小年龄。索引年龄是其创建时间与当前时间之间的时间。支持的单位是 `d`（天）、`h`（小时）、`m`（分钟）、`s`（秒）、`ms`（毫秒）和 `micros`（微秒）。请参阅[**重要**说明](#important-note)。 | String | `5d` 或 `7h`
`copy_alias` | 控制是否将所有别名从当前索引复制到新创建的索引。默认值为 `false`。  | Boolean | `true` 或 `false`
`prevent_empty_rollover` | 控制当索引不包含文档时是否跳过滚动。当为 `true` 时，空索引不会滚动。默认值为 `false`。 | Boolean | `true` 或 `false`
`any_of` | 条件组列表。每个组是一个包含 `min_size`、`min_primary_shard_size`、`min_doc_count` 和 `min_index_age` 中的一个或多个的对象。在组内，条件用 AND 组合；组之间用 OR 组合。与直接在 `rollover` 对象上设置的条件互斥。同时指定两者、空列表或空组会返回错误。 | Array | `[{"min_index_age": "7d"}]`

直接在 `rollover` 对象上设置的条件与逻辑 OR 组合，因此一旦满足其中一个条件，就会发生滚动。以下滚动操作在索引至少 7 天或至少 50 GiB 时滚动索引：

```json
{
  "rollover": {
    "min_index_age": "7d",
    "min_size": "50gb"
  }
}
```
{% include copy.html %}

要要求同时满足多个条件，请使用 `any_of`。此参数接受一个条件组列表。组内的条件用 AND 组合，组之间用 OR 组合，因此当至少一个组中的每个条件都满足时，就会发生滚动。

以下滚动操作在索引至少 7 天且至少 50 GiB 时，或者当它达到 100,000,000 个文档时滚动索引：

```json
{
  "rollover": {
    "any_of": [
      {
        "min_index_age": "7d",
        "min_size": "50gb"
      },
      {
        "min_doc_count": 100000000
      }
    ]
  }
}
```
{% include copy.html %}

在混合版本集群中，每个节点都必须运行 OpenSearch 3.7 或更高版本才能评估分组条件。运行早期版本的节点不处理 `any_of`。
{: .note}

## 通知

向您发送通知。

参数 | 描述 | 类型 | 必需
:--- | :--- |:--- |:--- |
`destination` | 目标 URL。 | Slack、Amazon Chime 或 webhook URL | 是
`message_template` |  消息的文本。您可以使用 [Mustache 模板](https://mustache.github.io/mustache.5.html)向消息添加变量。 | Object | 是

目标系统**必须**返回响应，否则通知操作会抛出错误。

### 示例 1：Chime 通知

以下通知操作向 Amazon Chime webhook 发送消息：

```json
{
  "notification": {
    "destination": {
      "chime": {
        "url": "<url>"
      }
    },
    "message_template": {
      "source": "the index is {% raw %}{{ctx.index}}{% endraw %}"
    }
  }
}
```
{% include copy.html %}

### 示例 2：自定义 webhook 通知

以下通知操作向自定义 webhook 发送消息：

```json
{
  "notification": {
    "destination": {
      "custom_webhook": {
        "url": "https://<your_webhook>"
      }
    },
    "message_template": {
      "source": "the index is {% raw %}{{ctx.index}}{% endraw %}"
    }
  }
}
```
{% include copy.html %}

### 示例 3：Slack 通知

以下通知操作向 Slack webhook 发送消息：

```json
{
  "notification": {
    "destination": {
      "slack": {
        "url": "https://hooks.slack.com/services/xxx/xxxxxx"
      }
    },
    "message_template": {
      "source": "the index is {% raw %}{{ctx.index}}{% endraw %}"
    }
  }
}
```
{% include copy.html %}

您可以在消息中使用 `ctx` 变量来表示基于策略过去执行的许多策略参数。例如，如果您的策略有滚动操作，您可以在消息中使用 `{% raw %}{{ctx.action.name}}{% endraw %}` 来表示滚动的名称。

以下 `ctx` 变量选项适用于每个策略：

### 保证的变量

参数 | 描述 | 类型
:--- | :--- |:--- |:--- |
`index` | 索引的名称。 | String
`index_uuid` | 索引的 UUID。 | String
`policy_id` | 策略的名称。 | String

## 快照

备份集群的索引和状态。有关快照的更多信息，请参阅[拍摄和恢复快照]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore/)。

`snapshot` 操作具有以下参数。

参数 | 描述 | 类型 | 必需 | 默认值
:--- | :--- |:--- |:--- |
`repository` | 您通过本机快照 API 操作注册的存储库名称。  | String | 是 | -
`snapshot` | 快照的名称。接受字符串和 Mustache 变量 `{% raw %}{{ctx.index}}{% endraw %}` 和 `{% raw %}{{ctx.indexUuid}}{% endraw %}`。如果 Mustache 变量无效，则快照名称默认为索引的名称。 | String 或 Mustache 模板 | 是 | -

以下示例在 `my_backup` 存储库中拍摄索引的快照，并使用索引 UUID 命名快照：

```json
{
  "snapshot": {
    "repository": "my_backup",
    "snapshot": "{% raw %}{{ctx.indexUuid}}{% endraw %}"
  }
}
```
{% include copy.html %}

## 将索引转换为远程

通过从远程快照存储库恢复现有索引，将其转换为可搜索快照。此操作通过将不经常访问的数据移动到远程存储同时保持其可搜索性来降低存储成本。将 `delete_original_index` 设置为 `true` 以在接受恢复请求后删除原始索引，这样只保留远程快照支持的索引。

`convert_index_to_remote` 操作具有以下参数。

参数 | 描述 | 类型 | 必需 | 默认值
:--- | :--- |:--- |:--- |
`repository` | 通过本机快照 API 操作注册的存储库名称。必须是远程存储库（例如，S3、Azure 或 GCS）。  | String | 是 | N/A
`snapshot` | 由快照操作创建的快照名称。  | String | 是 | N/A
`include_aliases` | 在恢复操作期间是否包含索引别名。如果为 `true`，则与原始索引关联的所有别名都将与远程索引一起恢复。如果您的应用程序使用别名访问索引，请将此参数设置为 `true`。 | Boolean | 否 | `false`
`ignore_index_settings` | 在恢复操作期间要忽略的索引设置的逗号分隔列表。例如，`index.refresh_interval,index.number_of_replicas`。当您想要对恢复的远程索引应用与原始索引中配置的不同的设置时，这很有用。 | String | 否 | 空字符串
`number_of_replicas` | 要为恢复的远程索引配置的副本数。这允许您在转换过程中控制副本分配，而无需单独的更新操作。在转换期间设置 `number_of_replicas` 有助于防止集群进入黄色状态或在副本分配期间产生不必要的负载。 | Integer | 否 | `0`
`rename_pattern` | 恢复的可搜索快照索引的命名模式。使用 `$1` 作为原始索引名称的占位符。例如，`remote_$1` 将 `my-index` 重命名为 `remote_my-index`。 | String | 否 | `$1_remote`
`delete_original_index` | 在接受恢复请求后是否删除原始索引。 | Boolean | 否 | `false`

### 先决条件

在使用 `convert_index_to_remote` 操作之前，请确保满足以下条件：

- 已注册并可访问远程存储库（S3、Azure 或 GCS）。
- 索引的快照存在于指定的存储库中，通常使用 `snapshot` 操作创建。
- 存储库名称与快照操作中使用的名称匹配。

### 使用说明

请注意以下内容，以确保在将索引恢复为可搜索快照时进行平稳且可预测的转换：

- 只有在您将 `delete_original_index` 设置为 `true` 时，才会在远程快照恢复成功接受后删除原始索引。默认情况下，原始索引与可搜索快照版本一起保留。
- `convert_index_to_remote` 操作中使用的存储库名称必须与快照操作期间指定的存储库名称匹配。
- `actions` 数组中的每个对象都包含一个操作。将 `snapshot` 和 `convert_index_to_remote` 放在同一个对象中是可以接受的，但只会存储其中一个，因此永远不会拍摄快照。将每个操作列在自己的对象中。
- 您可以使用 Mustache 变量（如 `{% raw %}{{ctx.index}}{% endraw %}` 或 `{% raw %}{{ctx.indexUuid}}{% endraw %}`）进行动态命名来引用快照。
- 设置 `number_of_replicas` 时，请考虑集群的容量。如果没有足够的符合条件的节点用于副本恢复，集群可能会进入黄色状态。

### 基本示例

以下示例显示了使用最少必需参数的基本转换。`snapshot` 操作创建快照，然后 `convert_index_to_remote` 恢复该快照，因此每个操作都是 `actions` 数组中的单独对象：

```json
"actions": [
  {
    "snapshot": {
      "repository": "my_backup",
      "snapshot": "{% raw %}{{ctx.index}}{% endraw %}"
    }
  },
  {
    "convert_index_to_remote": {
      "repository": "my_backup",
      "snapshot": "{% raw %}{{ctx.index}}{% endraw %}"
    }
  }
]
```
{% include copy.html %}

### 高级配置示例

以下示例演示了使用所有可用的配置选项。此配置包括别名，在恢复期间忽略某些索引设置，并为可搜索快照配置两个副本：

```json
{
   "convert_index_to_remote": {
      "repository": "my_backup",
      "snapshot": "daily-snapshot",
      "include_aliases": true,
      "ignore_index_settings": "index.refresh_interval,index.number_of_replicas",
      "number_of_replicas": 0,
      "rename_pattern": "remote_$1"
   }
}
```
{% include copy.html %}

### 完整的策略示例

以下策略将超过 30 天的索引移动到具有优化设置以提高成本效率的可搜索快照：

```json
{
  "policy": {
    "description": "Convert old indexes to searchable snapshots",
    "default_state": "active",
    "states": [
      {
        "name": "active",
        "actions": [],
        "transitions": [
          {
            "state_name": "archive",
            "conditions": {
              "min_index_age": "30d"
            }
          }
        ]
      },
      {
        "name": "archive",
        "actions": [
          {
            "snapshot": {
              "repository": "remote-repo",
              "snapshot": "{% raw %}{{ctx.index}}{% endraw %}"
            }
          },
          {
            "convert_index_to_remote": {
              "repository": "remote-repo",
              "snapshot": "{% raw %}{{ctx.index}}{% endraw %}",
              "include_aliases": true,
              "ignore_index_settings": "index.refresh_interval,index.number_of_replicas",
              "number_of_replicas": 0
            }
          }
        ],
        "transitions": []
      }
    ]
  }
}
```
{% include copy.html %}

## 索引优先级

在特定状态下设置索引的优先级。在可能的情况下，索引的未分配分片按其优先级的顺序恢复。具有较高优先级值的索引首先恢复，然后是具有较低优先级值的索引。

`index_priority` 操作具有以下参数。

参数 | 描述 | 类型 | 必需 | 默认值
:--- | :--- |:--- |:--- |:---
`priority` | 索引进入状态后的优先级。 | Integer | 是 | 1

以下示例将索引优先级设置为 `50`：

```json
"actions": [
  {
    "index_priority": {
      "priority": 50
    }
  }
]
```
{% include copy.html %}

## 分配

将索引分配到具有[这样]({{site.url}}{{site.baseurl}}/tuning-your-cluster/creating-a-cluster/#advanced-step-7-set-up-a-hot-warm-architecture)设置的特定属性的节点。
例如，将 `require` 设置为 `warm` 会将您的数据仅移动到"warm"节点。

`allocation` 操作具有以下参数。必须指定 `require`、`include` 或 `exclude` 中的至少一个。

参数 | 描述 | 类型 | 必需
:--- | :--- |:--- |:---
`require` | 将索引分配到具有指定属性的节点。 | Object | 否
`include` | 将索引分配到具有任何指定属性的节点。 | Object | 否
`exclude` | 不要将索引分配到具有任何指定属性的节点。 | Object | 否
`wait_for` | 在将索引分配到具有指定属性的节点之前等待策略执行。 | Boolean | 否。默认值为 `false`。

以下示例将索引分配到其 `temp` 属性设置为 `warm` 的节点：

```json
"actions": [
  {
    "allocation": {
      "require": { "temp": "warm" }
    }
  }
]
```
{% include copy.html %}

## 汇总

[索引汇总]({{site.url}}{{site.baseurl}}/im-plugin/index-rollups/index/)允许您定期通过将旧数据汇总到摘要索引中来减少数据粒度。在 `ism_rollup` 对象中定义作业。有关它接受的字段，请参阅[创建或更新索引汇总作业]({{site.url}}{{site.baseurl}}/im-plugin/index-rollups/rollup-api/#create-or-update-an-index-rollup-job)。

汇总作业可以是连续的或非连续的。使用 ISM 策略创建的汇总作业只能是非连续的。
{: .note }

以下策略将 `opensearch_dashboards_sample_data_ecommerce` 字段汇总到 `target` 索引中的每小时存储桶中：

```json
PUT _plugins/_ism/policies/sample_rollup_policy
{
    "policy": {
        "description": "Sample rollup" ,
        "default_state": "rollup",
        "states": [
            {
                "name": "rollup",
                "actions": [
                    {
                        "rollup": {
                            "ism_rollup": {
                                "description": "Creating rollup through ISM",
                                "target_index": "target",
                                "target_index_settings":{
                                    "index.number_of_shards": 1,
                                    "index.number_of_replicas": 1,
                                    "index.codec": "best_compression"
                                 },
                                "page_size": 1000,
                                "dimensions": [
                                    {
                                        "date_histogram": {
                                            "fixed_interval": "60m",
                                            "source_field": "order_date",
                                            "target_field": "order_date",
                                            "timezone": "America/Los_Angeles"
                                        }
                                    },
                                    {
                                        "terms": {
                                            "source_field": "customer_gender",
                                            "target_field": "customer_gender"
                                        }
                                    },
                                    {
                                        "terms": {
                                            "source_field": "day_of_week",
                                            "target_field": "day_of_week"
                                        }
                                    }
                                ],
                                "metrics": [
                                    {
                                        "source_field": "taxless_total_price",
                                        "metrics": [
                                            {
                                                "sum": {}
                                            }
                                        ]
                                    },
                                    {
                                        "source_field": "total_quantity",
                                        "metrics": [
                                            {
                                                "avg": {}
                                            },
                                            {
                                                "max": {}
                                            }
                                        ]
                                    }
                                ]
                            }
                        }
                    }
                ],
                "transitions": []
            }
        ]
    }
}
```
{% include copy-curl.html %}

要在 OpenSearch Dashboards 中创建汇总作业，请参阅[创建汇总作业]({{site.url}}{{site.baseurl}}/im-plugin/index-rollups/index/#creating-a-rollup-job)。

## 停止复制

停止复制并将跟随者索引转换为常规索引。

`stop_replication` 操作不带参数：

```json
{
  "stop_replication": {}
}
```
{% include copy.html %}

启用跨集群复制时，跟随者索引将变为只读，从而阻止所有写入操作。要管理跟随者集群上的复制索引，您可以在执行其他写入操作之前执行 `stop_replication` 操作。例如，您可以定义一个策略，该策略首先运行 `stop_replication`，然后通过运行 `delete` 操作删除索引。

如果启用了安全性，除了[停止复制权限]({{site.url}}{{site.baseurl}}/tuning-your-cluster/replication-plugin/permissions/#replication-permissions)之外，您还必须具有 `indices:internal/plugins/replication/index/stop` 权限才能使用 `stop_replication` 操作。
{: .note}

## 仅搜索

当索引进入 `search_only` 模式时，OpenSearch 会删除其主分片和常规副本分片，同时保留搜索副本用于查询操作。对索引的所有写入操作都被阻止。这对于日志生命周期管理很有用，其中较旧的索引不再需要写入功能，但应保持可搜索。

> 此操作需要以下先决条件：
> - 必须在集群上启用远程存储。
> - 必须在索引上启用分段复制。
> - 必须在索引上配置搜索副本。
>
> 有关仅搜索模式和读取器/写入器分离的更多信息，请参阅[分离索引和搜索工作负载]({{site.url}}{{site.baseurl}}/tuning-your-cluster/performance-tuning/separate-index-and-search-workloads/)。
{: .note}

使用以下操作将索引设置为仅搜索模式：

```json
{
  "search_only": {}
}
```
{% include copy.html %}

如果索引已处于仅搜索模式，则操作成功完成而不进行任何更改。

您可以在 ISM 策略之外手动启用或禁用 `search_only` 模式，方法是调用 [Scale API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/scale/)。
{: .tip}

以下示例策略在 7 天后将索引转换为 `search_only` 模式：

```json
PUT _plugins/_ism/policies/hot-warm-search-only
{
  "policy": {
    "description": "Move indexes to search-only mode after 7 days",
    "default_state": "hot",
    "states": [
      {
        "name": "hot",
        "actions": [],
        "transitions": [
          {
            "state_name": "warm",
            "conditions": {
              "min_index_age": "7d"
            }
          }
        ]
      },
      {
        "name": "warm",
        "actions": [
          {
            "search_only": {}
          }
        ],
        "transitions": []
      }
    ]
  }
}
```
{% include copy-curl.html %}
