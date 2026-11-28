---
layout: default
title: 可搜索快照
parent: 快照
nav_order: 40
grand_parent: 可用性和恢复
redirect_from: 
  - /opensearch/snapshots/searchable_snapshot/
---

# 可搜索快照

可搜索快照索引在实时（搜索时）按需从[快照仓库]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore/#register-repository)读取数据，而不是在恢复时将所有索引数据下载到集群存储。因为索引数据仍以快照格式保留在仓库中，所以可搜索快照索引本质上是只读的。任何尝试写入可搜索快照索引的操作都会导致错误。

可搜索快照功能结合了诸如在集群节点中缓存常用数据段以及从集群节点中删除最少使用的数据段以为常用数据段腾出空间等技术。从块存储上的快照下载的数据段与集群节点的常规索引一起驻留。因此，集群节点的计算能力在索引、本地搜索和位于较低成本对象存储（如 Amazon Simple Storage Service (Amazon S3)）上的快照数据段之间共享。虽然集群节点资源的利用效率更高，但大量任务会导致快照搜索变慢和时间延长。节点的本地存储也用于缓存快照数据。

## 配置节点以使用可搜索快照

要配置可搜索快照功能，请在 opensearch.yml 文件中创建一个节点并将节点角色定义为 `search`：

```yaml
node.name: snapshots-node
node.roles: [ search ]
```

如果你使用 Docker，可以通过在 `docker-compose.yml` 文件中添加 `- node.roles=search` 行来创建具有 `search` 节点角色的节点：

```yaml
version: '3'
services:
  opensearch-node1:
    image: opensearchproject/opensearch:2.7.0
    container_name: opensearch-node1
    environment:
      - cluster.name=opensearch-cluster
      - node.name=opensearch-node1
      - node.roles=search
```

## 创建可搜索快照索引

可搜索快照索引是通过使用[恢复快照 API]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore/#restore-snapshots) 指定 `remote_snapshot` 存储类型来创建的。

请求字段 | 描述
:--- | :---
`storage_type` | `local` 表示所有快照元数据和索引数据都将下载到本地存储。<br /><br > `remote_snapshot` 表示快照元数据将下载到集群，但远程仓库将保持作为索引数据的权威存储。数据将根据需要下载和缓存以服务查询。集群中至少有一个节点必须配置 `search` 节点角色才能使用 `remote_snapshot` 类型恢复快照。<br /><br > 默认为 `local`。

#### 示例请求

以下请求将索引 `my-index` 从快照 `my-snapshot` 作为可搜索快照恢复：

````json
POST /_snapshot/my-repository/my-snapshot/_restore
{
  "storage_type": "remote_snapshot",
  "indices": "my-index"
}
````

与所有快照恢复请求类似，你可以包含或排除某些索引或指定其他快照设置。有关更多信息，请参阅[恢复快照 API]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore/#restore-snapshots)。


## 列出索引

要确定索引是否为可搜索快照索引，请查找存储类型值为 `remote_snapshot` 的索引：

```
GET /my-index/_settings?pretty
```

```json
{
  "my-index": {
    "settings": {
      "index": {
        "store": {
          "type": "remote_snapshot"
        }
      }
    }
  }
}
```

## 潜在用例

以下是可搜索快照功能的潜在用例：

- 能够从基于集群的存储中卸载索引，但保留搜索它们的能力。
- 能够在较低成本介质中拥有大量可搜索索引。

## 已知限制

以下是可搜索快照功能的已知限制：

- 从远程仓库访问数据比本地磁盘读取慢，因此预期搜索查询会有更高的延迟。
- 许多远程对象存储按请求收取检索费用，因此用户应密切监控产生的任何成本。
- 搜索远程数据可能会影响在同一节点上运行的其他查询的性能。我们建议用户为性能关键型应用程序配置具有 `search` 角色的专用节点。
