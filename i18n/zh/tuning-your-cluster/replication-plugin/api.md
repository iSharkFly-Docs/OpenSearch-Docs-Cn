---
layout: default
title: API
nav_order: 50
parent: 跨集群复制
redirect_from:
  - /replication-plugin/api/
---

# 跨集群复制 API

使用这些复制操作以编程方式管理跨集群复制。

#### 目录
- TOC
{:toc}

## 启动复制
1.1 版本引入
{: .label .label-purple }

启动从领导者集群到跟随者集群的索引复制。将此请求发送到跟随者集群。


#### 请求

```json
PUT /_plugins/_replication/<follower-index>/_start
{
   "leader_alias":"<connection-alias-name>",
   "leader_index":"<index-name>",
   "use_roles":{
      "leader_cluster_role":"<role-name>",
      "follower_cluster_role":"<role-name>"
   }
}
```

指定以下选项：

选项 | 描述 | 类型 | 必需
:--- | :--- |:--- |:--- |
`leader_alias` | 跨集群连接的名称。你在[设置跨集群连接]({{site.url}}{{site.baseurl}}/replication-plugin/get-started/#set-up-a-cross-cluster-connection)时定义此别名。 | `string` | 是
`leader_index` | 你想要复制的领导者集群上的索引。 | `string` | 是
`use_roles` | 用于索引之间所有后续后端复制任务的角色。指定 `leader_cluster_role` 和 `follower_cluster_role`。请参阅[映射领导者和跟随者集群角色]({{site.url}}{{site.baseurl}}/replication-plugin/permissions/#map-the-leader-and-follower-cluster-roles)。 | `string` | 如果启用了安全插件

#### 示例响应

```json
{
   "acknowledged": true
}
```

## 停止复制
1.1 版本引入
{: .label .label-purple }

终止复制并将跟随者索引转换为标准索引。将此请求发送到跟随者集群。

#### 请求

```json
POST /_plugins/_replication/<follower-index>/_stop
{}
```

#### 示例响应

```json
{
   "acknowledged": true
}
```

## 暂停复制
1.1 版本引入
{: .label .label-purple }

暂停领导者索引的复制。将此请求发送到跟随者集群。

#### 请求

```json
POST /_plugins/_replication/<follower-index>/_pause 
{}
```

复制暂停超过 12 小时后无法恢复。你必须[停止复制]({{site.url}}{{site.baseurl}}/replication-plugin/api/#stop-replication)、删除跟随者索引并重新启动领导者的复制。

#### 示例响应

```json
{
   "acknowledged": true
}
```

## 恢复复制
1.1 版本引入
{: .label .label-purple }

恢复领导者索引的复制。将此请求发送到跟随者集群。

#### 请求

```json
POST /_plugins/_replication/<follower-index>/_resume
{}
```

#### 示例响应

```json
{
   "acknowledged": true
}
```

## 获取复制状态
1.1 版本引入
{: .label .label-purple }

获取索引复制的状态。可能的状态包括 `SYNCING`、`BOOTSTRAPING`、`PAUSED` 和 `REPLICATION NOT IN PROGRESS`。使用同步详细信息来测量复制延迟。将此请求发送到跟随者集群。

#### 请求

```json
GET /_plugins/_replication/<follower-index>/_status
```

#### 示例响应

```json
{
  "status" : "SYNCING",
  "reason" : "User initiated",
  "leader_alias" : "my-connection-name",
  "leader_index" : "leader-01",
  "follower_index" : "follower-01",
  "syncing_details" : {
    "leader_checkpoint" : 19,
    "follower_checkpoint" : 19,
    "seq_no" : 0
  }
}
```
要在响应中包含分片复制详细信息，请添加 `&verbose=true` 参数。

领导者和跟随者检查点值以负整数开始，反映分片数量（一个分片为 -1，五个分片为 -5，依此类推）。这些值随着每次更改而向正整数递增。例如，当你在领导者索引上进行更改时，`leader_checkpoint` 变为 `0`。`follower_checkpoint` 最初仍然是 `-1`，直到跟随者索引从领导者拉取更改，此时它递增到 `0`。如果值相同，则表示索引已完全同步。

## 获取领导者集群统计信息
1.1 版本引入
{: .label .label-purple }

获取有关指定集群上复制的领导者索引的信息。

#### 请求

```json
GET /_plugins/_replication/leader_stats
```

#### 示例响应

```json
{
   "num_replicated_indices": 2,
   "operations_read": 15,
   "translog_size_bytes": 1355,
   "operations_read_lucene": 0,
   "operations_read_translog": 15,
   "total_read_time_lucene_millis": 0,
   "total_read_time_translog_millis": 659,
   "bytes_read": 1000,
   "index_stats":{
      "leader-index-1":{
         "operations_read": 7,
         "translog_size_bytes": 639,
         "operations_read_lucene": 0,
         "operations_read_translog": 7,
         "total_read_time_lucene_millis": 0,
         "total_read_time_translog_millis": 353,
         "bytes_read":466
      },
      "leader-index-2":{
         "operations_read": 8,
         "translog_size_bytes": 716,
         "operations_read_lucene": 0,
         "operations_read_translog": 8,
         "total_read_time_lucene_millis": 0,
         "total_read_time_translog_millis": 306,
         "bytes_read": 534
      }
   }
}
```

## 获取跟随者集群统计信息
1.1 版本引入
{: .label .label-purple }

获取有关指定集群上跟随者（同步）索引的信息。

#### 请求

```json
GET /_plugins/_replication/follower_stats
```

#### 示例响应

```json
{
   "num_syncing_indices": 2,
   "num_bootstrapping_indices": 0,
   "num_paused_indices": 0,
   "num_failed_indices": 0,
   "num_shard_tasks": 2,
   "num_index_tasks": 2,
   "operations_written": 3,
   "operations_read": 3,
   "failed_read_requests": 0,
   "throttled_read_requests": 0,
   "failed_write_requests": 0,
   "throttled_write_requests": 0,
   "follower_checkpoint": 1,
   "leader_checkpoint": 1,
   "total_write_time_millis": 2290,
   "index_stats":{
      "follower-index-1":{
         "operations_written": 2,
         "operations_read": 2,
         "failed_read_requests": 0,
         "throttled_read_requests": 0,
         "failed_write_requests": 0,
         "throttled_write_requests": 0,
         "follower_checkpoint": 1,
         "leader_checkpoint": 1,
         "total_write_time_millis": 1355
      },
      "follower-index-2":{
         "operations_written": 1,
         "operations_read": 1,
         "failed_read_requests": 0,
         "throttled_read_requests": 0,
         "failed_write_requests": 0,
         "throttled_write_requests": 0,
         "follower_checkpoint": 0,
         "leader_checkpoint": 0,
         "total_write_time_millis": 935
      }
   }
}
```

## 获取自动跟随统计信息
1.1 版本引入
{: .label .label-purple }

获取有关自动跟随活动以及在指定集群上配置的任何复制规则的信息。

#### 请求

```json
GET /_plugins/_replication/autofollow_stats
```

#### 示例响应

```json
{
   "num_success_start_replication": 2,
   "num_failed_start_replication": 0,
   "num_failed_leader_calls": 0,
   "failed_indices":[
      
   ],
   "autofollow_stats":[
      {
         "name":"my-replication-rule",
         "pattern":"movies*",
         "num_success_start_replication": 2,
         "num_failed_start_replication": 0,
         "num_failed_leader_calls": 0,
         "failed_indices":[
            
         ]
      }
   ]
}
```

## 更新设置
1.1 版本引入
{: .label .label-purple }

更新跟随者索引上的设置。

#### 请求

```json
PUT /_plugins/_replication/<follower-index>/_update
{
   "settings":{
      "index.number_of_shards": 4,
      "index.number_of_replicas": 2
   }
}
```

#### 示例响应

```json
{
   "acknowledged": true
}
```

## 创建复制规则
1.1 版本引入
{: .label .label-purple }

自动开始复制与指定模式匹配的索引。如果领导者集群上的新索引与该模式匹配，OpenSearch 会自动创建一个跟随者索引并开始复制。你也可以使用此 API 更新现有复制规则。

将此请求发送到跟随者集群。

确保在创建后记录所有自动跟随模式的名称。复制插件目前不包括检索现有模式列表的 API 操作。
{: .tip }

#### 请求

```json
POST /_plugins/_replication/_autofollow
{
   "leader_alias" : "<connection-alias-name>",
   "name": "<auto-follow-pattern-name>",
   "pattern": "<pattern>",
   "use_roles":{
      "leader_cluster_role": "<role-name>",
      "follower_cluster_role": "<role-name>"
   }
}
```

指定以下选项：

选项 | 描述 | 类型 | 必需
:--- | :--- |:--- |:--- |
`leader_alias` | 跨集群连接的名称。你在[设置跨集群连接]({{site.url}}{{site.baseurl}}/replication-plugin/get-started/#set-up-a-cross-cluster-connection)时定义此别名。 | `string` | 是
`name` | 自动跟随模式的名称。 | `string` | 是
`pattern` | 用于匹配指定领导者集群中索引的索引模式数组。支持通配符字符。例如，`leader-*`。 | `string` | 是
`use_roles` | 用于索引之间所有后续后端复制任务的角色。指定 `leader_cluster_role` 和 `follower_cluster_role`。请参阅[映射领导者和跟随者集群角色]({{site.url}}{{site.baseurl}}/replication-plugin/permissions/#map-the-leader-and-follower-cluster-roles)。 | `string` | 如果启用了安全插件

#### 示例响应

```json
{
   "acknowledged": true
}
```

## 删除复制规则
1.1 版本引入
{: .label .label-purple }

删除指定的复制规则。此操作会阻止任何新索引被复制，但不会停止规则已启动的现有复制。复制的索引仍然是只读的，直到你停止复制。

将此请求发送到跟随者集群。

#### 请求

```json
DELETE /_plugins/_replication/_autofollow
{
   "leader_alias" : "<connection-alias-name>",
   "name": "<auto-follow-pattern-name>",
}
```

指定以下选项：

选项 | 描述 | 类型 | 必需
:--- | :--- |:--- |:--- |
`leader_alias` | 跨集群连接的名称。你在[设置跨集群连接]({{site.url}}{{site.baseurl}}/replication-plugin/get-started/#set-up-a-cross-cluster-connection)时定义此别名。 | `string` | 是
`name` | 模式的名称。 | `string` | 是

#### 示例响应

```json
{
   "acknowledged": true
}
```
