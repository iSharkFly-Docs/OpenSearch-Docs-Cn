---
layout: default
title: 指标键
nav_order: 35
parent: 指标参考
grand_parent: OpenSearch Benchmark 参考
redirect_from: /benchmark/metrics/metric-keys/
---

# 指标键

指标键是 OpenSearch Benchmark 根据[指标记录]({{site.url}}{{site.baseurl}}/benchmark/metrics/metric-records/)中的配置存储的指标。OpenSearch Benchmark 存储以下指标：


- `latency`：从提交请求到接收完整响应之间的时间段。这也包括等待时间，例如请求等待直到准备好被 OpenSearch Benchmark 服务的时间。
- `service_time`：从发送请求到接收相应响应之间的时间段。此指标与延迟类似，但不包括等待时间。
- `processing_time`：从开始处理请求到接收完整响应之间的时间段。与服务时间不同，此指标还包括 OpenSearch Benchmark 客户端端的处理开销。服务时间和处理时间之间的大差异表明客户端开销很高，因此可能指向需要调查的潜在客户端瓶颈。
- `throughput`：OpenSearch Benchmark 在特定时间段内（通常是每秒）可以执行的操作数。有关操作类型的定义，请参阅[工作负载参考]({{site.url}}{{site.baseurl}}/benchmark/workloads/index/)。
- `disk_io_write_bytes`：基准测试期间写入磁盘的字节数。在 Linux 上，此指标仅对应于 OpenSearch Benchmark 写入的字节。在 Mac OS 上，它包括所有进程写入的字节数。
- `disk_io_read_bytes`：基准测试期间从磁盘读取的字节数。在 MacOS 上，这包括所有进程写入的字节数。
- `node_startup_time`：从进程启动到节点运行的时间量（以秒为单位）。
- `node_total_young_gen_gc_time`：整个集群中年轻代垃圾收集器的总运行时间，由 Nodes Stats API 报告。
- `node_total_young_gen_gc_count`：整个集群中年轻代垃圾收集的总次数，由 Nodes Stats API 报告。
- `node_total_old_gen_gc_time`：整个集群中老年代垃圾收集器的总运行时间，由 Nodes Stats API 报告。
- `node_total_old_gen_gc_count`：整个集群中老年代垃圾收集的总次数，由 Nodes Stats API 报告。
- `node_total_zgc_cycles_gc_time`：整个集群中 Z 垃圾收集器（ZGC）用于垃圾收集的总时间，由 Nodes Stats API 报告。
- `node_total_zgc_cycles_gc_count`：整个集群中 ZGC 执行的垃圾收集总次数，由 Nodes Stats API 报告。
- `node_total_zgc_pauses_gc_time`：整个集群中 ZGC 在 Stop-The-World 暂停中花费的总时间，由 Nodes Stats API 报告。
- `node_total_zgc_pauses_gc_count`：整个集群中 ZGC 执行期间 Stop-The-World 暂停的总次数，由 Nodes Stats API 报告。
- `segments_count`：打开的段总数，由 Index Stats API 报告。
- `segments_memory_in_bytes`：所有打开段使用的总字节数，由 Index Stats API 报告。
- `segments_doc_values_memory_in_bytes`：用于文档值的字节数，由 Index Stats API 报告。
- `segments_stored_fields_memory_in_bytes`：用于存储字段的字节数，由 Index Stats API 报告。
- `segments_terms_memory_in_bytes`：用于词项的字节数，由 Index Stats API 报告。
- `segments_norms_memory_in_bytes`：用于规范的字节数，由 Index Stats API 报告。
- `segments_points_memory_in_bytes`：用于点的字节数，由 Index Stats API 报告。
- `merges_total_time`：主分片合并的累计运行时间，由 Index Stats API 报告。请注意，此时间不是挂钟时间。如果 M 个合并线程运行了 N 分钟，Benchmark 将报告时间量为 M * N 分钟，而不是 N 分钟。这些指标记录有一个额外的 per-shard 属性，包含数组中跨主分片的时间。
- `merges_total_count`：主分片合并的累计次数，由 Index Stats API 在 `_all/primaries` 下报告。
- `merges_total_throttled_time`：已被节流的合并的累计时间，由 Index Stats API 报告。请注意，此时间不是挂钟时间。这些指标记录有一个额外的 per-shard 属性，包含数组中跨主分片的时间。
- `indexing_total_time`：用于主分片索引的累计时间，由 Index Stats API 报告。请注意，这不是挂钟时间。这些指标记录有一个额外的 per-shard 属性，包含数组中跨主分片的时间。
- `indexing_throttle_time`：索引被节流的累计时间，由 Index Stats API 报告。请注意，这不是挂钟时间。这些指标记录有一个额外的 per-shard 属性，包含数组中跨主分片的时间。
- `refresh_total_time`：用于主分片索引刷新的累计时间，由 Index Stats API 报告。请注意，这不是挂钟时间。这些指标记录有一个额外的 per-shard 属性，包含数组中跨主分片的时间。
- `refresh_total_count`：主分片刷新的累计次数，由 Index Stats API 在 `_all/primaries` 下报告。
- `flush_total_time`：用于主分片索引 flush 的累计时间，由 Index Stats API 报告。请注意，这不是挂钟时间。这些指标记录有一个额外的 per-shard 属性，包含数组中跨主分片的时间。
- `flush_total_count`：主分片 flush 的累计次数，由 Index Stats API 在 `_all/primaries` 下报告。
- `final_index_size_bytes`：基准测试结束时所有节点关闭后文件系统上的最终索引大小（以字节为单位）。它包括节点数据目录中的所有文件，如索引文件和事务日志。
- `store_size_in_bytes`：索引的大小，不包括事务日志，由 Index Stats API 报告（以字节为单位）。
- `translog_size_in_bytes`：事务日志的大小，由 Index Stats API 报告（以字节为单位）。
- `ml_processing_time`：一个对象，包含每个机器学习作业的最小、平均、中位数和最大桶处理时间（以毫秒为单位）。这些指标仅在相应基准测试中创建了机器学习作业时可用。
