---
layout: default
title: 入门
nav_order: 15
parent: 跨集群复制
redirect_from:
  - /replication-plugin/get-started/
---

# 跨集群复制入门

使用跨集群复制，你将数据索引到领导者索引，OpenSearch 将该数据复制到一个或多个只读跟随者索引。对领导者的所有后续操作都会复制到跟随者，例如创建、更新或删除文档。

## 前提条件

跨集群复制有以下前提条件：
- 领导者和跟随者集群都必须安装复制插件。
- 如果你在跟随者集群上的 `opensearch.yml` 中覆盖了 `node.roles`，请确保它还包括 `remote_cluster_client` 角色：

   ```yaml
   node.roles: [<other_roles>, remote_cluster_client]
   ```

## 权限

确保安全插件在两个集群上都启用或都禁用。如果你禁用了安全插件，可以跳过此部分。但是，我们强烈建议在生产场景中启用安全插件。

如果启用了安全插件，请确保非管理员用户映射到适当的权限，以便他们可以执行复制操作。有关索引和集群级别的权限要求，请参阅[跨集群复制权限]({{site.url}}{{site.baseurl}}/replication-plugin/permissions/)。

此外，验证并将每个跟随者集群节点的可分辨名称 (DN) 添加到领导者集群，以允许从跟随者到领导者的连接。

首先，从每个跟随者集群获取节点的 DN：

  ```bash
curl -XGET -k -u 'admin:<custom-admin-password>' 'https://localhost:9200/_opendistro/_security/api/ssl/certs?pretty'

{
   "transport_certificates_list": [
      {
         "issuer_dn" : "CN=Test,OU=Server CA 1B,O=Test,C=US",
         "subject_dn" : "CN=follower.test.com", # 要添加到领导者的 nodes_dn 配置下
         "not_before" : "2021-11-12T00:00:00Z",
         "not_after" : "2022-12-11T23:59:59Z"
      }
   ]
}
  ```

然后验证它是否是 `opensearch.yml` 中领导者集群配置的一部分。否则，将其添加到以下设置下：

  ```yaml
plugins.security.nodes_dn:
  - "CN=*.leader.com, OU=SSL, O=Test, L=Test, C=DE" # 已是配置的一部分
  - "CN=follower.test.com" # 来自上面跟随者的响应
  ```
## 示例设置

要在同一网络上启动两个单节点集群，请将此示例文件另存为 `docker-compose.yml` 并运行 `docker-compose up`：

```yml
version: '3'
services:
  replication-node1:
    image: opensearchproject/opensearch:{{site.opensearch_version}}
    container_name: replication-node1
    environment:
      - cluster.name=leader-cluster
      - discovery.type=single-node
      - bootstrap.memory_lock=true
      - "OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - opensearch-data2:/usr/share/opensearch/data
    ports:
      - 9201:9200
      - 9700:9600 # Performance Analyzer 需要
    networks:
      - opensearch-net
  replication-node2:
    image: opensearchproject/opensearch:{{site.opensearch_version}}
    container_name: replication-node2
    environment:
      - cluster.name=follower-cluster
      - discovery.type=single-node
      - bootstrap.memory_lock=true
      - "OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - opensearch-data1:/usr/share/opensearch/data
    ports:
      - 9200:9200
      - 9600:9600 # Performance Analyzer 需要
    networks:
      - opensearch-net

volumes:
  opensearch-data1:
  opensearch-data2:

networks:
  opensearch-net:
```

集群启动后，验证每个集群的名称：

```bash
curl -XGET -u 'admin:<custom-admin-password>' -k 'https://localhost:9201'
{
  "cluster_name" : "leader-cluster",
  ...
}

curl -XGET -u 'admin:<custom-admin-password>' -k 'https://localhost:9200'
{
  "cluster_name" : "follower-cluster",
  ...
}
```

对于此示例，使用端口 9201（`replication-node1`）作为领导者，使用端口 9200（`replication-node2`）作为跟随者集群。

要获取领导者集群的 IP 地址，首先确定其容器 ID：

```bash
docker ps
CONTAINER ID    IMAGE                                       PORTS                                                      NAMES
3b8cdc698be5    opensearchproject/opensearch:{{site.opensearch_version}}   0.0.0.0:9200->9200/tcp, 0.0.0.0:9600->9600/tcp, 9300/tcp   replication-node2
731f5e8b0f4b    opensearchproject/opensearch:{{site.opensearch_version}}   9300/tcp, 0.0.0.0:9201->9200/tcp, 0.0.0.0:9700->9600/tcp   replication-node1
```

然后获取该容器的 IP 地址：

```bash
docker inspect --format='{% raw %}{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}{% endraw %}' 731f5e8b0f4b
172.22.0.3
```

## 设置跨集群连接

跨集群复制遵循"拉取"模型，因此大多数更改发生在跟随者集群上，而不是领导者集群上。

在跟随者集群上，添加每个种子节点的 IP 地址（带端口 9300）。因为这是单节点集群，你只有一个种子节点。为连接提供一个描述性名称，你将在启动复制的请求中使用它：

```bash
curl -XPUT -k -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9200/_cluster/settings?pretty' -d '
{
  "persistent": {
    "cluster": {
      "remote": {
        "my-connection-alias": {
          "seeds": ["172.22.0.3:9300"]
        }
      }
    }
  }
}'
```

## 启动复制

要开始，请在领导者集群上创建一个名为 `leader-01` 的索引：

```bash
curl -XPUT -k -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9201/leader-01?pretty'
```

然后从跟随者集群启动复制。在请求正文中，提供你想要复制的连接名称和领导者索引，以及你想要使用的安全角色：

```bash
curl -XPUT -k -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9200/_plugins/_replication/follower-01/_start?pretty' -d '
{
   "leader_alias": "my-connection-alias",
   "leader_index": "leader-01",
   "use_roles":{
      "leader_cluster_role": "all_access",
      "follower_cluster_role": "all_access"
   }
}'
```

如果禁用了安全插件，请省略 `use_roles` 参数。但是，如果启用了安全插件，你必须指定 OpenSearch 用于验证请求的领导者和跟随者集群角色。此示例为简单起见使用 `all_access`，但我们建议在每个集群上创建复制用户并[进行相应映射]({{site.url}}{{site.baseurl}}/replication-plugin/permissions/#map-the-leader-and-follower-cluster-roles)。
{: .tip }

此命令在跟随者集群上创建一个名为 `follower-01` 的相同只读索引，该索引会持续与领导者集群上 `leader-01` 索引的更改保持同步。启动复制会从头开始创建一个跟随者索引——你无法将现有索引转换为跟随者索引。

## 确认复制

复制开始后，获取状态：

```bash
curl -XGET -k -u 'admin:<custom-admin-password>' 'https://localhost:9200/_plugins/_replication/follower-01/_status?pretty'

{
  "status" : "SYNCING",
  "reason" : "User initiated",
  "leader_alias" : "my-connection-alias",
  "leader_index" : "leader-01",
  "follower_index" : "follower-01",
  "syncing_details" : {
    "leader_checkpoint" : -1,
    "follower_checkpoint" : -1,
    "seq_no" : 0
  }
}
```

可能的状态包括 `SYNCING`、`BOOTSTRAPPING`、`PAUSED` 和 `REPLICATION NOT IN PROGRESS`。

领导者和跟随者检查点值以负数开始，反映分片数量（一个分片为 -1，五个分片为 -5，依此类推）。这些值随着每次更改而递增，说明跟随者落后于领导者多少更新。如果索引完全同步，则值相同。

要确认复制确实正在发生，请向领导者索引添加一个文档：

```bash
curl -XPUT -k -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9201/leader-01/_doc/1?pretty' -d '{"The Shining": "Stephen King"}'
```

然后验证跟随者索引上的复制内容：

```bash
curl -XGET -k -u 'admin:<custom-admin-password>' 'https://localhost:9200/follower-01/_search?pretty'

{
  ...
  "hits": [{
    "_index": "follower-01",
    "_id": "1",
    "_score": 1.0,
    "_source": {
      "The Shining": "Stephen King"
    }
  }]
}
```
### `.replication-metadata-store` 索引

`.replication-metadata-store` 索引是集群内复制相关元数据和自动跟随规则的持久数据存储。它存储从领导者集群复制到跟随者集群的每个索引的复制元数据。

在第一次复制 API 触发后，`.replication-metadata-store` 索引会在跟随者集群内创建。对复制作业或规则的任何更新或添加也会在索引中更新。这使插件能够维护跨集群复制状态和规则的全面记录。
   
 `.replication-metdata-store` 是一个隐藏索引。
 {: .note}

## 暂停和恢复复制

如果你需要修复问题或减少领导者集群的负载，可以临时暂停索引的复制：

```bash
curl -XPOST -k -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9200/_plugins/_replication/follower-01/_pause?pretty' -d '{}'
```

要确认复制已暂停，获取状态：

```bash
curl -XGET -k -u 'admin:<custom-admin-password>' 'https://localhost:9200/_plugins/_replication/follower-01/_status?pretty'

{
  "status" : "PAUSED",
  "reason" : "User initiated",
  "leader_alias" : "my-connection-alias",
  "leader_index" : "leader-01",
  "follower_index" : "follower-01"
}
```

完成更改后，恢复复制：

```bash
curl -XPOST -k -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9200/_plugins/_replication/follower-01/_resume?pretty' -d '{}'
```

恢复复制时，跟随者索引会获取复制暂停期间对领导者索引所做的任何更改。

请注意，复制暂停超过 12 小时后无法恢复。你必须[停止复制]({{site.url}}{{site.baseurl}}/replication-plugin/api/#stop-replication)、删除跟随者索引并重新启动领导者的复制。

## 停止复制

当你不再需要复制索引时，从跟随者集群终止复制：

```bash
curl -XPOST -k -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9200/_plugins/_replication/follower-01/_stop?pretty' -d '{}'
```

停止复制时，跟随者索引不再跟随领导者并成为可以写入的标准索引。停止复制后无法重新启动复制。

获取状态以确认索引不再被复制：

```bash
curl -XGET -k -u 'admin:<custom-admin-password>' 'https://localhost:9200/_plugins/_replication/follower-01/_status?pretty'

{
  "status" : "REPLICATION NOT IN PROGRESS"
}
```

你可以通过修改领导者索引并确认它们不会出现在跟随者索引上来进一步确认复制已停止。
