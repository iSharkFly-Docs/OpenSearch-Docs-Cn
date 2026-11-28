---
layout: default
title: 强制合并
parent: 索引 API
nav_order: 37
---

# 强制合并
**1.0 版本引入**
{: .label .label-purple }

强制合并 API 操作强制合并一个或多个索引的分片。对于数据流，API 强制合并流的后备索引的分片。

## 合并操作

在 OpenSearch 中，分片是一个 Lucene 索引，由_段_（或段文件）组成。段存储索引数据。较小的段会定期合并成较大的段，较大的段变得不可变。合并减少了每个分片上的总段数并释放磁盘空间。

OpenSearch 执行后台段合并，产生的段不大于 `index.merge.policy.max_merged_segment`（默认为 5 GB）。

## 已删除文档

当从 OpenSearch 索引中删除文档时，文档不会从 Lucene 段中删除，而只是标记为删除。当段文件合并时，已删除的文档被移除（或_清除_）。因此，合并还释放了被标记为删除的文档占用的空间。

## 强制合并 API

除了定期合并外，你还可以使用强制合并 API 强制进行段合并。

仅在所有发送到索引的写入请求完成后才对索引使用强制合并 API。强制合并操作可能产生非常大的段。如果仍有写入请求发送到索引，则合并策略不会合并这些段，直到它们主要由已删除文档组成。这可能增加磁盘空间使用并导致性能下降。
{: .warning}

当你调用强制合并 API 时，调用会阻塞直到合并完成。如果在此期间连接丢失，强制合并操作将在后台继续。发送到同一索引的新强制合并请求将被阻塞，直到当前正在运行的合并操作完成。

## 强制合并多个索引

要强制合并多个索引，你可以对以下索引组合调用强制合并 API：

- 多个索引
- 包含多个后备索引的一个或多个数据流
- 指向多个索引的一个或多个索引别名
- 集群中的所有数据流和索引

当你强制合并多个索引时，合并操作在节点的每个分片上按顺序执行。当强制合并操作进行中时，分片的存储会临时增加，以便所有段可以重写为新段。当 `max_num_segments` 设置为 `1` 时，分片的存储会临时翻倍。

## 强制合并数据流

强制合并数据流以管理数据流的后备索引可能很有用，特别是在滚动操作之后。基于时间的索引仅在指定时间段内接收索引请求。一旦该时间段过去且索引不再接收写入请求，你可以将所有索引分片的段强制合并为一个段。对单段分片的搜索更有效，因为它们使用更简单的数据结构。

## 路径和 HTTP 方法

```json
POST /_forcemerge
POST /<index>/_forcemerge/
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `<index>` | 字符串 | 应用操作的索引、数据流或索引别名的逗号分隔列表。支持通配符表达式（`*`）。使用 `_all` 或 `*` 指定集群中的所有索引和数据流。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `allow_no_indices` | 布尔值 | 如果为 `false`，当任何通配符表达式或索引别名针对任何关闭或缺失的索引时，请求返回错误。默认为 `true`。 |
| `expand_wildcards` | 字符串 | 指定通配符表达式可以扩展到的索引类型。支持逗号分隔的值。有效值为：<br> - `all`：扩展到所有打开和关闭的索引，包括隐藏索引。<br> - `open`：扩展到打开的索引。<br> - `closed`：扩展到关闭的索引。<br> - `hidden`：扩展时包含隐藏索引。必须与 `open`、`closed` 或两者结合使用。<br> - `none`：不接受通配符表达式。<br> 默认为 `open`。 |
| `flush` | 布尔值 | 在强制合并后对索引执行刷新。刷新确保文件持久化到磁盘。默认为 `true`。 |
| `ignore_unavailable` | 布尔值 | 如果为 `true`，OpenSearch 忽略缺失或关闭的索引。如果为 `false`，当强制合并操作遇到缺失或关闭的索引时，OpenSearch 返回错误。默认为 `false`。 |
| `max_num_segments` | 整数 | 较小段合并成的较大段数量。将此参数设置为 `1` 以将所有段合并为一个段。默认行为是根据需要执行合并。 |
| `only_expunge_deletes` | 布尔值 | 如果为 `true`，合并操作仅清除包含一定百分比已删除文档的段。百分比默认为 10%，可在 `index.merge.policy.expunge_deletes_allowed` 设置中配置。在 OpenSearch 2.12 之前，`only_expunge_deletes` 忽略 `index.merge.policy.max_merged_segment` 设置。从 OpenSearch 2.12 开始，使用 `only_expunge_deletes` 不会产生大于 `index.merge.policy.max_merged_segment`（默认为 5 GB）的段。有关更多信息，请参阅[已删除文档](#已删除文档)。默认为 `false`。 |

#### 示例请求：强制合并特定索引

```json
POST /testindex1/_forcemerge
```
{% include copy-curl.html %}

#### 示例请求：强制合并多个索引

```json
POST /testindex1,testindex2/_forcemerge
```
{% include copy-curl.html %}

#### 示例请求：强制合并所有索引

```json
POST /_forcemerge
```
{% include copy-curl.html %}

#### 示例请求：将数据流的后备索引强制合并为一个段

```json
POST /.testindex-logs/_forcemerge?max_num_segments=1
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  }
}
```

## 响应字段

下表列出了所有响应字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `shards` | 对象 | 包含执行请求的分片信息。 |
| `shards.total` | 整数 | 执行操作的分片数。 |
| `shards.successful` | 整数 | 操作成功的分片数。 |
| `shards.failed` | 整数 | 操作失败的分片数。 |
