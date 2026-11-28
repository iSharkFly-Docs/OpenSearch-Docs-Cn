---
layout: default
title: 遥测设备
nav_order: 45
parent: OpenSearch Benchmark 参考
---

# 遥测设备

遥测设备为你提供基准测试结果的额外洞察。要查看可用遥测设备的列表，请使用命令 `opensearch-benchmark list telemetry`。

所有带有 `--stats` 的遥测设备都可以与非 OpenSearch Benchmark 配置的集群一起使用。这些设备被称为**运行时级别遥测设备**。另外，**设置级别遥测设备**包括只能在 OpenSearch Benchmark 配置集群时使用的设备。

本页列出了 OpenSearch Benchmark 支持的遥测设备。

<!-- vale off -->
## jfr
<!-- vale on -->

`jfr` 遥测设备在基准测试候选上启用 [Java Flight Recorder (JFR)](https://docs.oracle.com/javacomponents/jmc-5-5/jfr-runtime-guide/index.html)。在 Java Development Kit (JDK) 11 之前，JFR 仅随 Oracle JDK 提供。OpenSearch Benchmark 假设使用 Oracle JDK 进行基准测试。如果你在 JDK 11 或更高版本上运行基准测试，[JFR](https://jdk.java.net/jmc/) 也可在 OpenJDK 上使用。

要启用 `jfr`，请使用命令 `opensearch-benchmark workload --workload=pmc --telemetry jfr` 调用 **Workload**。然后 `jfr` 将写入一个可以在 Java Mission Control 中打开的飞行记录文件。OpenSearch Benchmark 在命令行上打印飞行记录文件的位置。

`jfr` 设备支持以下参数：


- `recording-template`：自定义飞行记录模板的名称。你有责任在每台目标机器上正确安装这些记录模板。如果未指定，将使用默认的 JFR 记录模板。
- `jfr-delay`：开始记录前等待的时间。可选。
- `jfr-duration`：记录的时长。可选。

<!-- vale off -->
## jit
<!-- vale on -->

`jit` 遥测设备为基准测试候选启用 JIT 编译器日志。如果 HotSpot 反汇编器库可用，日志将包含反汇编的 JIT 编译器输出，可用于低级别分析。

<!-- vale off -->
## gc
<!-- vale on -->

`gc` 遥测设备为基准测试候选启用垃圾收集器（GC）日志。你可以使用 GCViewer 等工具分析 GC 日志。

如果运行时 JDK 是 Java 9 或更高版本，你可以指定 `gc-log-config` 参数。GC 日志配置由标签和级别列表组成，例如默认值 `gc*=info,safepoint=info,age*=trace`。运行 `java -Xlog:help` 查看可用级别和标签的列表。

<!-- vale off -->
## heapdump
<!-- vale on -->

`heapdump` 遥测设备在基准测试完成后和节点关闭前捕获堆转储。

<!-- vale off -->
## node-stats
<!-- vale on -->

`node-stats` 遥测设备定期调用集群 [Node Stats API]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/nodes-stats/) 并记录以下统计信息及其关联键的指标：

- 索引统计：`indices`
- 线程池统计：`thread_pool`
- JVM 缓冲池统计：`jvm.buffer_pools`
- JVM gc 统计：`jvm.gc`
- OS 内存统计：`os.mem`
- OS cgroup 统计：`os.cgroup`
- JVM 内存统计：`jvm.mem`
- 断路器统计：`breakers`
- 网络相关统计：`transport`
- 进程 CPU 统计：`process.cpu`

`node-stats` 设备支持以下参数：

- `node-stats-sample-interval`：大于零的正数，表示采样间隔（以秒为单位）。默认为 `1`。
- `node-stats-include-indices`：布尔值，指示是否应包含索引统计。默认为 `false`。
- `node-stats-include-indices-metrics`：逗号分隔的字符串，指定要包含的索引统计指标。这很有用，例如用于限制收集的索引统计指标。指定此参数隐式启用索引统计的收集，因此你不需要同时指定 `node-stats-include-indices: true`。例如，`--telemetry-params="node-stats-include-indices-metrics:'docs'"` 将从索引统计中收集 docs 指标。如果要使用多个字段，请将 JSON 文件传递给 `telemetry-params`。默认为 `docs,store,indexing,search,merges,query_cache,fielddata,segments,translog,request_cache`。
- `node-stats-include-thread-pools`：布尔值，指示是否应包含线程池统计。默认为 `true`。
- `node-stats-include-buffer-pools`：布尔值，指示是否应包含缓冲池统计。默认为 `true`。
- `node-stats-include-breakers`：布尔值，指示是否应包含断路器统计。默认为 `true`。
- `node-stats-include-gc`：布尔值，指示是否应包含 JVM GC 统计。默认为 `true`。
- `node-stats-include-mem`：布尔值，指示是否应包含 JVM 堆和 OS 内存统计。默认为 `true`。
- `node-stats-include-cgroup`：布尔值，包含操作系统 cgroup 统计。内存统计被省略，因为 OpenSearch 将它们输出为字符串值。请改用 `os_mem_*` 字段。默认为 `true`。
- `node-stats-include-network`：布尔值，指示是否应包含网络相关统计。默认为 `true`。
- `node-stats-include-process`：布尔值，指示是否应包含进程 CPU 统计。默认为 `true`。
- `node-stats-include-indexing-pressure`：布尔值，指示是否应包含索引压力统计。默认为 `true`。

<!-- vale off -->
## recovery-stats
<!-- vale on -->

`recovery-stats` 遥测设备定期调用 [CAT Recovery API]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-recovery/) 并为每个分片记录一个指标文档。

此遥测设备支持以下参数：

- `searchable-snapshots-stats-indices`：一个包含索引模式或索引模式列表的字符串，指定应额外从中收集可搜索快照统计的索引。如果未设置，将只收集集群级别的统计。默认为 `None`。
- `searchable-snapshots-stats-sample-interval`：大于零的正数，表示采样间隔（以秒为单位）。默认为 `1`。

<!-- vale off -->
## shard-stats
<!-- vale on -->

`shard-stats` 遥测设备使用 `level=shard` 集群参数定期调用集群 [Node Stats API]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/nodes-stats/) 并为每个分片记录一个指标文档。

此设备支持 `shard-stats-sample-interval` 参数，定义采样间隔（以秒为单位）。默认为 `60`。

<!-- vale off -->
## data-stream-stats
<!-- vale on -->

`data-stream-stats` 遥测设备定期调用 [Data Stream Stats API]({{site.url}}{{site.baseurl}}/im-plugin/data-streams/#step-2-create-a-data-stream) 并为集群级别统计（`_all`）记录一个指标文档，为每个数据流记录一个指标文档。

以下是给定集群中两个数据流的记录文档示例：

```json
{
  "data_streams" : [
    {
      "name" : "logs-nginx",
      "timestamp_field" : {
        "name" : "request_time"
      },
      "indices" : [
        {
          "index_name" : ".ds-logs-nginx-000001",
          "index_uuid" : "-VhmuhrQQ6ipYCmBhn6vLw"
        }
      ],
      "generation" : 1,
      "status" : "GREEN",
      "template" : "logs-template-nginx"
    }
  ]
},
{
  "name": "data-stream-stats",
  "data_stream": "my-data-stream-1",
  "backing_indices": 1,
  "store_size_bytes": 439137,
  "maximum_timestamp": 1579936446448
},
{
  "name": "data-stream-stats",
  "data_stream": "my-data-stream-2",
  "backing_indices": 1,
  "store_size_bytes": 439199,
  "maximum_timestamp": 1579936446448
}
```

此遥测设备支持 `data-stream-stats-sample-interval` 参数，定义采样间隔（以秒为单位）。默认为 `10`。

<!-- vale off -->
## ingest-pipeline-stats
<!-- vale on -->

`ingest-pipeline-stats` 遥测设备在基准测试开始和结束时调用 Node Stats API，并以以下文档形式记录差异：

- 每个集群三个结果文档：`ingest_pipeline_cluster_count`、`ingest_pipeline_cluster_time`、`ingest_pipeline_cluster_failed`
- 每个节点各自统计的一个指标文档：`ingest_pipeline_node_count`、`ingest_pipeline_node_time`、`ingest_pipeline_node_failed`
- 每个管道各自统计的一个指标文档：`ingest_pipeline_pipeline_count`、`ingest_pipeline_pipeline_time`、`ingest_pipeline_pipeline_failed`
- 每个管道处理器各自统计的一个指标文档：`ingest_pipeline_processor_count`、`ingest_pipeline_processor_time`、`ingest_pipeline_processor_failed`


以下示例显示了给定单个集群、单个节点和单个管道的每个文档记录：

```json
{
    "name": "ingest_pipeline_cluster_count",
    "value": 1001,
    "meta": {
      "cluster_name": "docker-cluster"
    }
},
{
    "name": "ingest_pipeline_node_count",
    "value": 1001,
    "meta": {
      "cluster_name": "docker-cluster",
      "node_name": "node-001"
    }
},
{
    "name": "ingest_pipeline_pipeline_count",
    "value": 1001,
    "meta": {
      "cluster_name": "docker-cluster",
      "node_name": "node-001",
      "ingest_pipeline": "test-pipeline-1"
    }
},
{
    "name": "ingest_pipeline_processor_count",
    "value": 1001,
    "meta": {
      "cluster_name": "docker-cluster",
      "node_name": "node-001",
      "ingest_pipeline": "test-pipeline-1",
      "processor_name": "uppercase_1",
      "type": "uppercase"
    }
}
```
