---
layout: default
title: 指标参考
nav_order: 25
has_children: true
parent: OpenSearch Benchmark 参考
redirect_from: /benchmark/metrics/index/
---

# 指标

工作负载完成后，OpenSearch Benchmark 将所有指标记录存储在其指标存储中。这些指标可以保存在内存中或 OpenSearch 集群中。

## 存储指标

你可以在运行基准测试时通过在 `benchmark.ini` 文件中设置 [`datastore.type`](https://opensearch.org/docs/latest/benchmark/configuring-benchmark/#results_publishing) 参数来指定指标是存储在内存中还是在指标存储中。

### 内存中

如果你想在运行基准测试时将指标存储在内存中，请在 `benchmark.ini` 的 `results_publishing` 部分提供以下设置：

```ini
[results_publishing]
datastore.type = in-memory
datastore.host = <host-url>
datastore.port = <host-port>
datastore.secure = False
datastore.ssl.verification_mode = <ssl-verification-details>
datastore.user = <username>
datastore.password = <password>
```

### OpenSearch

如果你想在运行基准测试时将指标存储在外部 OpenSearch 内存存储中，请在 `benchmark.ini` 的 `results_publishing` 部分提供以下设置：

```ini
[results_publishing]
datastore.type = opensearch
datastore.host = <opensearch endpoint>
datastore.port = 443
datastore.secure = true
datastore.ssl.verification_mode = none
datastore.user = <opensearch basic auth username>
datastore.password = <opensearch basic auth password>
datastore.number_of_replicas = 
datastore.number_of_shards = 
```
当既没有提供 `datastore.number_of_replicas` 也没有提供 `datastore.number_of_shards` 时，OpenSearch 使用默认值：副本数为 `0`，分片数为 `1`。如果在创建数据存储集群后更改这些设置，新的副本和分片设置将仅在月底创建新的结果索引时应用。

在运行配置为使用 OpenSearch 作为数据存储的 OpenSearch Benchmark 后，OpenSearch Benchmark 创建三个索引：

- `benchmark-metrics-YYYY-MM`：保存粒度指标和遥测数据。
- `benchmark-results-YYYY-MM`：保存基于最终结果的数据。
- `benchmark-test-executions-YYYY-MM`：保存有关 `execution-ids` 的数据。

你可以在 OpenSearch Dashboards 中可视化这些索引中的数据。


## 后续步骤

- 有关如何设计指标存储的更多信息，请参阅[指标记录]({{site.url}}{{site.baseurl}}/benchmark/metrics/metric-records/)。
- 有关存储哪些指标的更多信息，请参阅[指标键]({{site.url}}{{site.baseurl}}/benchmark/metrics/metric-keys/)。
