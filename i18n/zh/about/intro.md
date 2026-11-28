---
layout: default
title: OpenSearch 简介
nav_order: 2
permalink: /intro/
---

# OpenSearch 简介

OpenSearch 是一个基于 [Apache Lucene](https://lucene.apache.org/) 的分布式搜索和分析引擎。将数据添加到 OpenSearch 后，你可以对其执行全文搜索，并使用你可能期望的所有功能：按字段搜索、搜索多个索引、提升字段权重、按分数对结果排名、按字段对结果排序以及聚合结果。

毫不意外，人们经常使用像 OpenSearch 这样的搜索引擎作为搜索应用程序的后端——想想 [Wikipedia](https://en.wikipedia.org/wiki/Wikipedia:FAQ/Technical#What_software_is_used_to_run_Wikipedia?) 或在线商店。它提供出色的性能，可以随着应用程序需求的增长或缩减而扩展或收缩。

一个同样流行但不太明显的用例是日志分析，你可以获取应用程序的日志，将它们导入 OpenSearch，并使用丰富的搜索和可视化功能来识别问题。例如，一个故障的 Web 服务器可能在 0.5% 的时间内抛出 500 错误，除非你有一个实时图表显示服务器在过去四小时内抛出的所有 HTTP 状态代码，否则很难注意到这一点。你可以使用 [OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/dashboards/index/) 从 OpenSearch 中的数据构建这类可视化。


## 集群和节点

其分布式设计意味着你与 OpenSearch *集群*进行交互。每个集群是一个或多个*节点*的集合，节点是存储数据和处理搜索请求的服务器。

你可以在笔记本电脑上本地运行 OpenSearch——它的系统要求很低——但你也可以将单个集群扩展到数据中心中数百台强大的机器。

在单节点集群中，例如笔记本电脑，一台机器必须完成所有工作：管理集群状态、索引和搜索数据，以及在索引之前对数据进行任何预处理。然而，随着集群的增长，你可以细分职责。具有快速磁盘和大量 RAM 的节点可能非常适合索引和搜索数据，而具有大量 CPU 能力和小磁盘的节点可以管理集群状态。有关设置节点类型的更多信息，请参见[集群组建]({{site.url}}{{site.baseurl}}/opensearch/cluster/)。


## 索引和文档

OpenSearch 将数据组织成*索引*。每个索引是 JSON *文档*的集合。如果你有一组原始百科全书文章或日志行想要添加到 OpenSearch，你必须首先将它们转换为 [JSON](https://www.json.org/)。一个简单的电影 JSON 文档可能如下所示：

```json
{
  "title": "The Wind Rises",
  "release_date": "2013-07-20"
}
```

当你将文档添加到索引时，OpenSearch 会添加一些元数据，例如唯一的文档 *ID*：

```json
{
  "_index": "<index-name>",
  "_type": "_doc",
  "_id": "<document-id>",
  "_version": 1,
  "_source": {
    "title": "The Wind Rises",
    "release_date": "2013-07-20"
  }
}
```

索引还包含映射和设置：

- *映射*是索引中文档拥有的*字段*集合。在本例中，这些字段是 `title` 和 `release_date`。
- 设置包括索引名称、创建日期和分片数量等数据。

## 主分片和副本分片

OpenSearch 将索引拆分为*分片*，以便在集群中的节点之间均匀分布。例如，400 GB 的索引可能对于集群中的任何单个节点来说太大而无法处理，但拆分为十个分片，每个 40 GB，OpenSearch 可以将分片分布在十个节点上，并单独处理每个分片。

默认情况下，OpenSearch 为每个*主分片*创建一个*副本*分片。例如，如果你将索引拆分为十个分片，OpenSearch 也会创建十个副本分片。这些副本分片在节点故障时充当备份——OpenSearch 将副本分片分布到与其对应主分片不同的节点上——但它们也提高了集群处理搜索请求的速度和频率。你可以为搜索密集型工作负载的索引指定多个副本。

尽管是 OpenSearch 索引的一部分，每个分片实际上是一个完整的 Lucene 索引——我们知道这很令人困惑。但这个细节很重要，因为每个 Lucene 实例都是一个消耗 CPU 和内存的运行进程。分片越多不一定越好。例如，将 400 GB 的索引拆分为 1,000 个分片会给你的集群带来不必要的压力。一个好的经验法则是将分片大小保持在 10-50 GB 之间。


## REST API

你使用 REST API 与 OpenSearch 集群进行交互，这提供了很大的灵活性。你可以使用像 [curl](https://curl.se/) 这样的客户端或任何可以发送 HTTP 请求的编程语言。要将 JSON 文档添加到 OpenSearch 索引（即索引文档），你发送一个 HTTP 请求：

```json
PUT https://<host>:<port>/<index-name>/_doc/<document-id>
{
  "title": "The Wind Rises",
  "release_date": "2013-07-20"
}
```

要运行搜索以查找文档：

```json
GET https://<host>:<port>/<index-name>/_search?q=wind
```

要删除文档：

```json
DELETE https://<host>:<port>/<index-name>/_doc/<document-id>
```

你可以使用 REST API 更改大多数 OpenSearch 设置、修改索引、检查集群的健康状况、获取统计信息——几乎所有操作。

## 高级概念

以下部分描述了更高级的 OpenSearch 概念。

### 事务日志

任何索引更改，例如文档索引或删除，都会在 Lucene 提交期间写入磁盘。但是，Lucene 提交是昂贵的操作，因此不能在每次索引更改后执行。相反，每个分片将每个索引操作记录在称为 _translog_ 的事务日志中。当文档被索引时，它会被添加到内存缓冲区并记录在 translog 中。在进程或主机重启后，内存缓冲区中的任何数据都会丢失。将文档记录在 translog 中确保了持久性，因为 translog 被写入磁盘。

频繁的刷新操作将内存缓冲区中的文档写入段，然后清除内存缓冲区。定期，[刷写](#刷写)执行 Lucene 提交，包括使用 `fsync` 将段写入磁盘、清除旧的 translog 并启动新的 translog。因此，translog 包含所有尚未刷写的操作。

### 刷新

OpenSearch 定期执行 _刷新_ 操作，将文档从内存中的 Lucene 索引写入文件。这些文件不保证是持久的，因为不执行 `fsync`。刷新使文档可供搜索。

### 刷写

_刷写_ 操作使用 `fsync` 将文件持久化到磁盘，确保持久性。刷写确保只存储在 translog 中的数据被记录在 Lucene 索引中。OpenSearch 根据需要执行刷写以确保 translog 不会变得太大。

### 合并

在 OpenSearch 中，分片是一个 Lucene 索引，由 _段_（或段文件）组成。段存储索引数据且是不可变的。定期，较小的段会合并成较大的段。合并减少每个分片上的总段数，释放磁盘空间，并提高搜索性能。最终，段达到合并策略中指定的最大大小，不再合并成更大的段。合并策略还指定合并执行的频率。
