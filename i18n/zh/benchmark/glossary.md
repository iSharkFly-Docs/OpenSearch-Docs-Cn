---
layout: default
title: 术语表
nav_order: 100
---

# OpenSearch Benchmark 术语表

以下术语在 OpenSearch Benchmark 中常用：

- **语料库 (Corpora)**：文档集合。
- **延迟 (Latency)**：如果禁用 `target-throughput`（没有值或值为 `0`），则延迟等于服务时间。如果启用 `target-throughput`（值为 1 或更大），则延迟等于服务时间加上请求在发送前在队列中等待的时间。
- **指标键 (Metric keys)**：OpenSearch Benchmark 存储的指标，基于[指标记录]({{site.url}}{{site.baseurl}}/benchmark/metrics/metric-records/)中的配置。
- **操作 (Operations)**：在工作负载中，由工作负载执行的 API 操作列表。
- **管道 (Pipeline)**：在运行工作负载之前和之后发生的一系列步骤，这些步骤决定基准测试结果。
- **调度 (Schedule)**：在运行工作负载时按照出现顺序执行的两个或多个操作的列表。
- **服务时间 (Service time)**：OpenSearch Benchmark 的主要客户端 `opensearch-py` 发送请求并从 OpenSearch 集群接收响应所花费的时间。它包括服务器处理请求所花费的时间以及网络延迟、负载均衡器开销和反序列化/序列化的时间。
- **摘要报告 (Summary report)**：基于工作负载中定义的指标键在测试结束时生成的报告。
- **测试 (Test)**：一次 OpenSearch Benchmark 二进制文件的调用。
- **吞吐量 (Throughput)**：在给定时间段内完成的操作数量。
- **工作负载 (Workload)**：一个或多个基准测试的集合，使用特定的文档语料库对集群执行基准测试。文档语料库包含在工作负载运行时调用的任何索引、数据文件或操作。
