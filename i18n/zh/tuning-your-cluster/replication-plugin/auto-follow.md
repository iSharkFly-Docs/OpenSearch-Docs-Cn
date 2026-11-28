---
layout: default
title: 自动跟随
nav_order: 20
parent: 跨集群复制
redirect_from:
  - /replication-plugin/auto-follow/
---

# 跨集群复制的自动跟随

自动跟随允许你根据匹配模式自动复制在领导者集群上创建的索引。当你在领导者集群上创建名称与指定模式（例如 `index-01*`）匹配的索引时，会在跟随者集群上自动创建相应的跟随者索引。

你可以为单个集群配置多个复制规则。这些模式目前仅支持通配符匹配。

## 前提条件

你需要在两个集群之间[设置跨集群连接]({{site.url}}{{site.baseurl}}/replication-plugin/get-started/#set-up-a-cross-cluster-connection)才能启用自动跟随。

## 权限

如果启用了安全插件，请确保非管理员用户映射到适当的权限，以便他们可以执行复制操作。有关索引和集群级别的权限要求，请参阅[跨集群复制权限]({{site.url}}{{site.baseurl}}/replication-plugin/permissions/)。

## 自动跟随入门

复制规则是你针对单个跟随者集群创建的模式集合。创建复制规则时，它首先自动复制与该模式匹配的任何*现有*索引。然后它将继续复制你创建的与该模式匹配的任何*新*索引。

在跟随者集群上创建复制规则：

```bash
curl -XPOST -k -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9200/_plugins/_replication/_autofollow?pretty' -d '
{
   "leader_alias" : "my-connection-alias",
   "name": "my-replication-rule",
   "pattern": "movies*",
   "use_roles":{
      "leader_cluster_role": "all_access",
      "follower_cluster_role": "all_access"
   }
}'
```

如果禁用了安全插件，可以省略 `use_roles` 参数。但是，如果启用了安全插件，你需要指定 OpenSearch 用于验证请求的领导者和跟随者集群角色。此示例为简单起见使用 `all_access`，但我们建议在每个集群上创建复制用户并[进行相应映射]({{site.url}}{{site.baseurl}}/replication-plugin/permissions/#map-the-leader-and-follower-cluster-roles)。
{: .tip }

要测试规则，请在领导者集群上创建一个匹配的索引：

```bash
curl -XPUT -k -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9201/movies-0001?pretty'
```

并确认其副本出现在跟随者集群上：

```bash
curl -XGET -u 'admin:<custom-admin-password>' -k 'https://localhost:9200/_cat/indices?v'
```

索引可能需要几秒钟才能出现。

```bash
health status index        uuid                     pri rep docs.count docs.deleted store.size pri.store.size
yellow open   movies-0001  kHOxYYHxRMeszLjTD9rvSQ     1   1          0            0       208b           208b
```

## 检索复制规则

要检索集群上配置的现有复制规则列表，请发送以下请求：

```bash
curl -XGET -u 'admin:<custom-admin-password>' -k 'https://localhost:9200/_plugins/_replication/autofollow_stats'

{
   "num_success_start_replication": 1,
   "num_failed_start_replication": 0,
   "num_failed_leader_calls": 0,
   "failed_indices":[
      
   ],
   "autofollow_stats":[
      {
         "name":"my-replication-rule",
         "pattern":"movies*",
         "num_success_start_replication": 1,
         "num_failed_start_replication": 0,
         "num_failed_leader_calls": 0,
         "failed_indices":[
            
         ]
      }
   ]
}
```

## 删除复制规则

要删除复制规则，请向跟随者集群发送以下请求：

```bash
curl -XDELETE -k -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9200/_plugins/_replication/_autofollow?pretty' -d '
{
   "leader_alias" : "my-conection-alias",
   "name": "my-replication-rule"
}'
```

删除复制规则时，OpenSearch 会停止复制与该模式匹配的*新*索引，但规则先前创建的现有索引仍然是只读的并继续复制。如果你需要停止现有的复制活动并打开索引以进行写入，请使用[停止复制 API 操作]({{site.url}}{{site.baseurl}}/replication-plugin/api/#stop-replication)。
