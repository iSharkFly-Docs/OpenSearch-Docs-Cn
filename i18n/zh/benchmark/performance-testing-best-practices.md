---
layout: default
title: 性能测试最佳实践
nav_order: 70
redirect_from:
  - /benchmark/user-guide/optimizing-benchmarks/performance-testing-best-practices/
  - /benchmark/user-guide/optimizing-benchmarks/
---

# 性能测试最佳实践

在使用 OpenSearch Benchmark 进行性能测试时，遵循一些关键的最佳实践以确保准确、可靠和有意义的结果至关重要。这些实践有助于创建真实的测试场景，最小化可能影响结果的外部因素，并生成可比较和可重现的基准测试。通过遵循这些指南，您可以获得有关集群性能的宝贵见解，包括识别瓶颈并就集群配置和优化做出明智的决策。

## 环境设置

性能测试需要仔细注意测试环境。正确配置的环境对于获得可靠和可重现的结果至关重要。

在设置测试环境时，使用与生产环境密切匹配的硬件至关重要。使用开发或性能不足的硬件将无法提供可转换为生产性能的有意义结果。本地机器通常具有有限的硬件，本地开发库可能会与工作负载的库冲突，从而阻止基准测试有效运行。

为了获得最佳结果，请确保您的负载生成主机或运行 OpenSearch Benchmark 的机器遵循最低硬件要求：

- CPU：8+ 核心
- RAM：32+ GB
- 存储：固态硬盘 (SSD)/NVMe
- 网络：10 Gbps


我们建议配置测试集群并配置其设置以反映您最有可能在生产中部署的内容。


## 测试配置

正确的测试配置包括为测试场景设置适当的参数，并确保您的集群已优化配置。

### 基本设置

以下示例显示了基本的基准测试配置文件。此配置包括基本参数，例如预热时间、测试持续时间和客户端数量：

```json
     {
      "name": "my-benchmark-test-procedure",
      "description": "This test procedure runs term query against a cluster. It includes a 300-second warm-up, followed by a 3600-second benchmark using 8 concurrent clients.",
      "schedule": [
        {
          "operation": "term",
          "warmup-time=period": 300,
          "time-period": 3600,
          "clients": 8
        }
      ]
    }
```
{% include copy.html %}

### 索引设置

您的 OpenSearch 索引设置应针对您的特定用例进行优化。尝试设置每个索引的分片数量以匹配您的生产集群。但是，如果您是希望专注于单个分片性能并限制影响性能的变量的开发人员，请使用单个主分片，如以下示例 `index_settings` 所示：

```json
{
  "index_settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0,
    "refresh_interval": "30s"
  }
}
```

这些设置为您的文档和测试结果提供了充足的存储空间，每个索引有 3 个分片和 1 个副本。


## 运行测试

运行基准测试涉及在测试期间监控系统并确保测试运行之间的条件一致。

虽然您可以运行基本测试，但您也可以使用其他[基准测试命令选项]({{site.url}}{{site.baseurl}}/benchmark/reference/commands/index/)自定义测试运行。以下示例运行针对特定主机的 `geonames` 工作负载测试，并将测试结果输出为 `csv`，可用于进一步分析基准测试的指标：

```bash
opensearch-benchmark run \
  --workload=geonames \
  --target-hosts=localhost:9200 \
  --pipeline=benchmark-only \
  --test-procedure=default \
  --report-format=csv \
  --report-file=benchmark-results.csv
```
{% include copy.html %}

### 测试期间的监控

在测试运行期间，监控各种系统指标以确保测试正确运行并识别任何潜在的瓶颈至关重要。以下命令可帮助您监控系统性能的不同方面：

```bash
# 监控系统资源
vmstat 1

# 监控 OpenSearch 指标
curl localhost:9200/_cat/nodes?v
curl localhost:9200/_cat/indices?v

# 监控集群健康状况
curl localhost:9200/_cluster/health?pretty
```
{% include copy.html %}

## 收集指标

收集和存储适当的指标对于分析测试结果和就性能优化做出明智决策非常重要。

### 基本指标

配置您的基准测试以收集全面的指标。以下示例配置向您展示如何使用文件存储设置指标收集：

```json
{
  "metrics": {
    "store_metrics": true,
    "detailed": true,
    "metrics_store": {
      "type": "file",
      "location": "/path/to/metrics"
    }
  }
}
```
{% include copy.html %}

### 要跟踪的示例指标

以下 Python 结构可用作模板，包括在性能测试期间应跟踪的指标列表：

```python
metrics_to_track = {
    'latency': {
        'mean': 'ms',
        'median': 'ms',
        'p95': 'ms',
        'p99': 'ms'
    },
    'throughput': {
        'ops/sec': 'count',
        'mb/sec': 'bytes'
    },
    'system': {
        'cpu_usage': '%',
        'memory_used': 'bytes',
        'disk_io': 'iops'
    }
}
```
{% include copy.html %}

### 计算指标

OpenSearch Benchmark 计算指标的方式与传统的客户端-服务器系统不同。有关如何计算指标的详细信息，请参阅 [OpenSearch Benchmark 与传统客户端-服务器系统之间的差异]({{site.url}}{{site.baseurl}}/benchmark/user-guide/concepts/#differences-between-opensearch-benchmark-and-a-traditional-client-server-system)。

## 与 OpenSearch Dashboards 集成

要将 OpenSearch Benchmark 结果与 OpenSearch Dashboards 集成，请使用以下步骤：

1. [配置 OpenSearch Benchmark]({{site.url}}{{site.baseurl}}/benchmark/user-guide/install-and-configure/configuring-benchmark/) 以将结果存储在 OpenSearch 中。
2. 在 OpenSearch Dashboards 中为基准测试结果创建索引模式。
3. 创建可视化和仪表板以分析基准测试数据。


## 常见陷阱

在使用 OpenSearch Benchmark 进行性能测试时，了解一些可能导致不准确或误导性结果的常见陷阱非常重要。

### 预热间隔

适当的预热对于准确的性能测试至关重要。如果没有足够的预热期，您的测试结果可能会因初始系统不稳定性或缓存效应而产生偏差。

不要在没有预热期的情况下运行测试。

相反，始终在测试中包括充分的预热期。这使系统在开始测量之前达到稳定状态。在以下示例中，`geonames` 运行被赋予 `300s` 的预热期：

```python
opensearch-benchmark run --workload=geonames --workload-params="warmup_time_period:300"
```

适当的预热期可能因您的特定工作负载和系统配置而异。从至少 5 分钟（300 秒）开始，并根据您的观察进行调整。

### 比较来自不同环境的结果

性能测试中最常见的错误之一是比较来自不同环境的结果。由于硬件、网络条件和其他环境因素的差异，从笔记本电脑或开发机器获得的结果与生产服务器的结果不可比。

相反，确保所有比较都使用相同或相同的环境进行。如果您需要比较不同的配置，请确保一次只更改一个变量，同时保持环境一致。

### 记录测试环境

正确记录测试环境对于可重现性和准确分析至关重要。如果没有详细的环境信息，很难解释结果或在未来重现测试。

不要在测试报告中省略环境详细信息。

相反，始终全面记录测试环境的详细信息。这应该包括硬件规格、软件版本和任何相关的配置设置。以下示例向您展示如何在使用 Python 脚本运行 OpenSearch Benchmark 时添加环境详细信息：

```python
# DO: Document environment details
def run_benchmark():
    environment = {
        'hardware': 'AWS m5.2xlarge',
        'os': 'Ubuntu 20.04',
        'kernel': '5.4.0-1018-aws',
        'opensearch': '2.0.0',
        'java': 'OpenJDK 11.0.11',
        'benchmark_version': '1.0.0'
    }
    results = opensearch_benchmark.run()
    return {'environment': environment, 'results': results}
```
{% include copy.html %}

通过记录这些详细信息，您可以确保正确解释测试结果，并且在必要时可以重现测试。

### 使用日志进行故障排除

遇到问题或意外结果时，OpenSearch Benchmark 日志可以提供有价值的见解。以下是如何有效使用日志进行故障排除：

1. 导航到日志文件。主日志文件通常位于 `~/.osb/logs/benchmark.log`。

2. 查找错误消息。搜索包含"ERROR"或"WARNING"的行以识别潜在问题。

3. 检查性能瓶颈。查找指示操作缓慢或资源限制的条目。

4. 检查配置详细信息，例如日志。日志通常包含有关测试配置的信息，可以帮助验证您的预期设置是否正确应用。

5. 注意基准测试不同阶段的持续时间，包括预热和测量期。

通过仔细检查这些日志，您通常可以确定性能问题或意外基准测试结果的根本原因。如果您遇到无法识别的日志错误，请在 [OpenSearch Benchmark 存储库](https://github.com/opensearch-project/opensearch-benchmark)中创建问题。

## 安全注意事项

在大多数情况下，基本的身份验证协议应该足以进行测试。但是，您可以使用 SSL 在基准测试期间进行安全通信，如以下示例 `opensearch.yml` 配置所示：

```yaml
security:
  ssl: true
  verification_mode: full
  certificate_authorities:
    - /path/to/ca.crt
  client_certificate: /path/to/client.crt
  client_key: /path/to/client.key
```
{% include copy.html %}

## 维护

定期维护基准测试环境和工具对于长期保持一致和可靠的测试至关重要。

使用以下命令使您的基准测试工具和工作负载保持最新：

```bash
# 更新 OpenSearch Benchmark
pip install --upgrade opensearch-benchmark

# 更新工作负载
opensearch-benchmark update-workload geonames

# 清理旧数据
opensearch-benchmark clean
```
{% include copy.html %}

## Amazon OpenSearch Serverless 注意事项

在使用 Amazon OpenSearch Serverless 进行测试时，请注意并非所有测试过程都可能受支持。始终检查您正在使用的[工作负载](https://github.com/opensearch-project/opensearch-benchmark-workloads)的 `README.md` 文件，以确认它是否与 OpenSearch Serverless 兼容。如果未提供兼容性信息，您可能需要单独测试这些过程以确定哪些受支持。
