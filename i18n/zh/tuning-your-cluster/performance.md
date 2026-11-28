---
layout: default
title: 索引速度调优
nav_order: 41
has_children: false
---

# 为索引速度调优集群

以下配置在运行仅索引工作负载时显示吞吐量提高约 60%，与开箱即用的体验相比。该工作负载不包含搜索或其他场景。只有 OpenSearch 服务器进程在机器上运行，基准测试客户端托管在不同的节点上。

执行环境由 AWS 云中的 Intel EC2 实例 (r7iz.2xlarge) 组成，使用的工作负载是作为 OpenSearch Benchmark 一部分提供的 StackOverflow 数据集。

## Java 堆大小

较大的 Java 堆大小对索引有用。将 Java 最小和最大堆大小设置为 RAM 大小的 50% 在 EC2 实例上显示出更好的索引性能。

## 刷新事务日志阈值

`flush_threshold_size` 的默认值是 512 MB。这意味着当事务日志达到 512 MB 时会被刷新。索引负载的权重决定了事务日志的频率。当你增加 `index.translog.flush_threshold_size` 时，节点执行事务日志操作的频率较低。因为刷新是资源密集型操作，减少事务日志的频率可以提高索引性能。通过增加刷新阈值大小，OpenSearch 集群还会创建更少的大段，而不是多个小段。大段合并频率较低，更多线程用于索引而不是合并。

对于纯索引工作负载，考虑将 `flush_threshold_size` 增加到 Java 堆大小的 25%，例如，以提高索引性能。

增加 `index.translog.flush_threshold_size` 也可能增加事务日志完成所需的时间。如果分片失败，恢复需要更多时间，因为事务日志更大。
{: .note}

在增加 `index.translog.flush_threshold_size` 之前，调用以下 API 操作以获取当前刷新操作统计信息：

```json
curl -XPOST "os-endpoint/index-name/_stats/flush?pretty"
```
{% include copy.html %}


将 `os-endpoint` 和 `index-name` 替换为你的端点和索引名称。

在输出中，记录刷新次数和总时间。以下示例输出显示有 124 次刷新，耗时 17,690 毫秒：

```json
{
     "flush": {
          "total": 124,
          "total_time_in_millis": 17690
     }
}
```

要增加刷新阈值大小，调用以下 API 操作：

```json
curl -XPUT "os-endpoint/index-name/_settings?pretty" -d "{"index":{"translog.flush_threshold_size" : "1024MB"}}"
```
{% include copy.html %}

在此示例中，刷新阈值大小设置为 1024 MB，这对于内存超过 32 GB 的实例是理想的。

为你的集群选择适当的阈值大小。
{: .note}

再次运行统计 API 操作以查看刷新活动是否发生变化：

```json
curl -XGET "os-endpoint/index-name/_stats/flush?pretty"
```
{% include copy.html %}

最佳做法是仅为当前索引增加 `index.translog.flush_threshold_size`。确认结果后，将更改应用于索引模板。
{: .note}

## 索引刷新间隔

默认情况下，OpenSearch 每秒刷新一次索引。OpenSearch 仅刷新在过去 30 秒内至少收到一个搜索请求的索引。

当你增加刷新间隔时，数据节点进行的 API 调用更少。为防止 [429 错误](https://repost.aws/knowledge-center/opensearch-resolve-429-error)，最佳做法是增加刷新间隔。

如果你的应用程序可以容忍增加文档被索引和变得可见之间的时间量，你可以将 `index.refresh_interval` 增加到更大的值，例如 `30s`，或者甚至在纯索引场景中禁用它以提高索引速度。

## 索引缓冲区大小

如果节点正在执行大量索引，请确保索引缓冲区大小足够大。你可以将索引缓冲区大小设置为 Java 堆大小的百分比或字节数。在大多数情况下，默认值 10% 的 JVM 内存就足够了。你可以尝试将其增加到最多 25% 以进一步改进。

## 并发合并

最大并发合并数指定为 `max_merge_count`。concurrentMergeScheduler 控制需要时合并操作的执行。合并在单独的线程中运行，当达到最大线程数时，进一步的合并将等待直到合并线程可用。
在索引限流是问题的情况下，考虑将合并线程数增加到超过默认值。

## 分片分布

为确保分片均匀分布在你正在摄取的索引的数据节点上，使用以下公式确认分片均匀分布：

索引的分片数 = k *（数据节点数），其中 k 是每个节点的分片数

例如，如果索引中有 24 个分片，有 8 个数据节点，则 OpenSearch 为每个节点分配 3 个分片。

## 将副本数设置为零

如果你预计会有大量索引，考虑将 `index.number_of_replicas` 值设置为 `0`。每个副本都会复制索引过程。因此，禁用副本可以提高集群性能。大量索引完成后，重新激活复制的索引。

如果副本被禁用时节点发生故障，你可能会丢失数据。仅在你可以容忍短时间内数据丢失时才禁用副本。
{: .important }

## 实验以找到最佳批量请求大小

从 5 MiB 到 15 MiB 的批量请求大小开始。然后慢慢增加请求大小，直到索引性能停止改善。

## 使用具有 SSD 实例存储卷的实例类型（如 I3）

I3 实例提供快速和本地内存快速 (NVMe) 存储。I3 实例提供比使用通用 SSD (gp2) Amazon Elastic Block Store (Amazon EBS) 卷的实例更好的摄取性能。有关更多信息，请参阅 [Amazon OpenSearch Service 的 PB 级规模](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/petabyte-scale.html)。

## 减少响应大小

要减少 OpenSearch 响应的大小，请使用 `filter_path` 参数排除不必要的字段。确保不要过滤掉识别或重试失败请求所需的任何字段。这些字段可能因客户端而异。

在以下示例中，`index-name`、`type-name` 和 `took` 字段从响应中排除：

```json
curl -XPOST "es-endpoint/index-name/type-name/_bulk?pretty&filter_path=-took,-items.index._index,-items.index._type" -H 'Content-Type: application/json' -d'
{ "index" : { "_index" : "test2", "_id" : "1" } }
{ "user" : "testuser" }
{ "update" : {"_id" : "1", "_index" : "test2"} }
{ "doc" : {"user" : "example"} }
```
{% include copy.html %}

## 压缩编解码器

在 OpenSearch 2.9 及更高版本中，有两种新的压缩编解码器：`zstd` 和 `zstd_no_dict`。你可以选择在 `index.codec.compression_level` 设置中为这些指定压缩级别，值在 [1, 6] 范围内。[基准测试]({{site.url}}{{site.baseurl}}/im-plugin/index-codecs/#benchmarking)数据显示，与 `default` 编解码器相比，`zstd` 提供 7% 更好的写入吞吐量，`zstd_no_dict` 提供 14% 更好的吞吐量，同时存储改进 30%。有关压缩的更多信息，请参阅[索引编解码器]({{site.url}}{{site.baseurl}}/im-plugin/index-codecs/)。
