---
layout: default
title: 指标记录
nav_order: 30
parent: 指标参考
grand_parent: OpenSearch Benchmark 参考
redirect_from: /benchmark/metrics/metric-records/
---

# 指标记录

OpenSearch Benchmark 将指标存储在 `benchmark-metrics-*` 索引中。每月创建一个新索引。以下是存储在 `benchmark-metrics-2023-08` 索引中的示例指标记录：

```json
{
  "_index": "benchmark-metrics-2023-08",
  "_id": "UiNY4YkBpMtdJ7uj2rUe",
  "_version": 1,
  "_score": null,
  "_source": {
    "@timestamp": 1691702842821,
    "relative-time-ms": 65.90720731765032,
    "test-execution-id": "8c43ee4c-cb34-494b-81b2-181be244f832",
    "test-execution-timestamp": "20230810T212711Z",
    "environment": "local",
    "workload": "geonames",
    "test_procedure": "append-no-conflicts",
    "provision-config-instance": "external",
    "name": "service_time",
    "value": 607.8001195564866,
    "unit": "ms",
    "sample-type": "normal",
    "meta": {
      "source_revision": "unknown",
      "distribution_version": "1.1.0",
      "distribution_flavor": "oss",
      "index": "geonames",
      "took": 13,
      "success": true,
      "success-count": 125,
      "error-count": 0
    },
    "task": "index-append",
    "operation": "index-append",
    "operation-type": "bulk"
  },
  "fields": {
    "@timestamp": [
      "2023-08-10T21:27:22.821Z"
    ],
    "test-execution-timestamp": [
      "2023-08-10T21:27:11.000Z"
    ]
  },
  "highlight": {
    "workload": [
      "@opensearch-dashboards-highlighted-field@geonames@/opensearch-dashboards-highlighted-field@"
    ],
    "meta.index": [
      "@opensearch-dashboards-highlighted-field@geonames@/opensearch-dashboards-highlighted-field@"
    ]
  },
  "sort": [
    1691702831000
  ]
}
```

以下是在 `opensearch-benchmarks-metrics-*` 文件中可配置的指标记录的 `_source` 部分中的字段。

<!-- vale off -->
## @timestamp
<!-- vale on -->

自纪元以来采集样本的时间戳（以毫秒为单位）。对于与请求相关的指标，如 `latency` 或 `service_time`，这是 OpenSearch Benchmark 发出请求时的时间戳。

<!-- vale off -->
## relative-time-ms
<!-- vale on -->

自基准测试开始以来的相对时间（以毫秒为单位）。这对于跨多个测试比较时间序列图很有用。例如，你可以跨多个测试比较索引吞吐量随时间的变化。

<!-- vale off -->
## test-execution-id
<!-- vale on -->

每次调用工作负载时都会更改的 UUID。它用于将基准测试运行的所有样本分组在一起。

<!-- vale off -->
## test-execution-timestamp
<!-- vale on -->

调用工作负载时的时间戳（始终为 UTC）。

<!-- vale off -->
## environment
<!-- vale on -->

`environment` 描述指标记录的来源。这是在初始[配置]({{site.url}}{{site.baseurl}}/benchmark/configuring-benchmark/) OpenSearch Benchmark 时定义的。你可以为不同的基准测试使用不同的环境，但将指标记录存储在同一索引中。

<!-- vale off -->
## workload、test_procedure、provision-config-instance
<!-- vale on -->

生成指标的工作负载、测试过程和配置实例。

<!-- vale off -->
## name、value、unit
<!-- vale on -->

实际的指标名称和值，带有可选单位。根据指标的性质，它要么由 OpenSearch Benchmark 定期采样（例如 CPU 利用率或查询延迟），要么只测量一次（例如索引的最终大小）。

<!-- vale off -->
## sample-type
<!-- vale on -->

通过将其设置为 `warmup` 或 `normal` 来确定是否配置基准测试以预热模式运行。只有 `normal` 样本被考虑用于报告的结果。

<!-- vale off -->
## meta
<!-- vale on -->

每个指标记录的元信息，包括以下内容：

- CPU 信息：物理和逻辑核心数量以及型号名称。
- OS 信息：操作系统的名称和版本。
- 主机名。
- 节点名称：当 OpenSearch Benchmark 配置集群时给每个节点的唯一名称。
- 源修订版：正在进行基准测试的 OpenSearch 版本的 Git 哈希。
- 发行版本：正在进行基准测试的 OpenSearch 发行版本。
- 自定义标签：你可以使用命令行标志 `--user-tags` 定义自定义标签。标签以 `tag_` 为前缀，以避免与 OpenSearch Benchmark 内部标签意外冲突。
- 操作特定：操作的可选子结构。对于批量请求，这可能是文档数量；对于搜索，是命中数量。

根据指标记录，某些元信息可能会缺失。

## 后续步骤

- 有关如何访问 OpenSearch Benchmark 指标的更多信息，请参阅[指标]({{site.url}}{{site.baseurl}}/benchmark/metrics/index/)。
- 有关 OpenSearch Benchmark 中存储的指标的更多信息，请参阅[指标键]({{site.url}}{{site.baseurl}}/benchmark/metrics/metric-keys/)。
