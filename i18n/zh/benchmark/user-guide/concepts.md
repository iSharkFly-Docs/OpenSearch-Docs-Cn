---
layout: default
title: 概念
nav_order: 3
parent: 用户指南
---

# 概念

在使用 OpenSearch Benchmark 之前，请熟悉以下概念。

## 核心概念和定义

- **工作负载**：一个或多个基准测试场景的描述，使用特定的文档语料库对你的集群执行基准测试。文档语料库包含工作流程运行时调用的任何索引、数据文件和操作。你可以使用 `opensearch-benchmark list workloads` 列出可用的工作负载，或在 [OpenSearch Benchmark 工作负载仓库](https://github.com/opensearch-project/opensearch-benchmark-workloads/)中查看任何包含的工作负载。有关工作负载元素的更多信息，请参阅[工作负载解析]({{site.url}}{{site.baseurl}}/benchmark/user-guide/understanding-workloads/anatomy-of-a-workload/)。有关构建自定义工作负载的信息，请参阅[创建自定义工作负载]({{site.url}}{{site.baseurl}}/benchmark/creating-custom-workloads/)。

- **管道**：在工作负载运行之前和之后发生的一系列步骤，确定基准测试结果。OpenSearch Benchmark 支持三种管道：
  - `from-sources`：构建和配置 OpenSearch，运行基准测试，然后发布结果。
  - `from-distribution`：下载 OpenSearch 发行版，配置它，运行基准测试，然后发布结果。
  - `benchmark-only`：默认管道。假设已有运行的 OpenSearch 实例，在该实例上运行基准测试，然后发布结果。

- **测试**：OpenSearch Benchmark 二进制文件的单次调用。

工作负载是一个或多个基准测试场景的规范。工作负载通常包括以下内容：

- 一个或多个被摄取到索引中的数据流。
- 作为基准测试的一部分调用的一组查询和操作。

## 吞吐量和延迟

在每次测试结束时，OpenSearch Benchmark 生成一个总结以下内容的表格：

- [服务时间](#服务时间)
- 吞吐量
- [延迟](#延迟)
- 每个已完成任务或 OpenSearch 操作的错误率。

虽然_吞吐量_的定义与其他客户端-服务器系统保持一致，但 `服务时间` 和 `延迟` 的定义在 OpenSearch Benchmark 的上下文中与大多数客户端-服务器系统不同。下表比较了 OpenSearch Benchmark 对服务时间和延迟的定义与客户端-服务器系统的常见定义。

| 指标 | 常见定义 | **OpenSearch Benchmark 定义**	|
| :--- | :--- |:--- |
| **吞吐量** | 给定时间段内完成的操作数。	| 给定时间段内完成的操作数。 |
| **服务时间**	| 服务器处理请求所需的时间，从接收请求的时刻到返回响应的时刻。</br></br>它包括在服务器端队列中等待的时间，但_不包括_网络延迟、负载均衡器开销和反序列化/序列化。 | `opensearch-py` 发送请求并从 OpenSearch 集群接收响应所需的时间。</br></br>它包括服务器处理请求所需的时间，也_包括_网络延迟、负载均衡器开销和反序列化/序列化。 |
| **延迟** | 总时间，包括服务时间和请求在响应之前等待的时间。 | 基于用户设置的 `target-throughput`，请求在收到响应之前等待的总时间，以及请求发送之前发生的任何其他延迟。 |

有关 OpenSearch Benchmark 中服务时间和延迟的更多信息，请参阅[服务时间](#服务时间)和[延迟](#延迟)部分。


### 服务时间

OpenSearch Benchmark 无法了解 OpenSearch 处理请求需要多长时间，除了提取请求的 `took` 时间。在 OpenSearch 中，**服务时间**跟踪 OpenSearch 发出请求和收到响应之间的时间。

OpenSearch Benchmark 调用 `opensearch-py` 函数与 OpenSearch 集群通信。OpenSearch Benchmark 跟踪 `opensearch-py` 客户端发送请求和从 OpenSearch 集群收到响应之间的时间，并将其视为服务时间。与传统的服务时间定义不同，OpenSearch Benchmark 的服务时间定义包括网络延迟、负载均衡器开销或反序列化/序列化等开销。下图突出显示了传统服务时间定义与 OpenSearch Benchmark 服务时间定义之间的差异。

<img src="{{site.url}}{{site.baseurl}}/images/benchmark/service-time.png" alt="">

### 延迟

目标吞吐量是理解 OpenSearch Benchmark **延迟**定义的关键。目标吞吐量是 OpenSearch Benchmark 发出请求的速率，假设响应将立即返回。`target-throughput` 是可以为每个测试设置的常见工作负载参数之一，以每秒操作数为单位。

OpenSearch Benchmark 始终为单个客户端线程一次发出一个请求，在工作负载参数中指定为 `search-clients`。如果 `target-throughput` 设置为 `0`，OpenSearch Benchmark 会在收到前一个请求的响应后立即发出请求。如果 `target-throughput` 未设置为 `0`，OpenSearch Benchmark 会发出下一个请求以匹配 `target-throughput`，假设响应立即返回。

#### 示例 A

以下图表说明了如何计算延迟，预期请求响应时间为 200ms，使用以下设置：

- `search-clients` 设置为 `1`。
- `target-throughput` 设置为每秒 `1` 个操作。

<img src="{{site.url}}{{site.baseurl}}/images/benchmark/latency-explanation-1.png" alt="">

当请求花费的时间超过 200ms 时，例如请求花费 1110ms 而不是 400ms，OpenSearch Benchmark 在 4.10s 发送原本应该在 4.00s（基于 `target-throughput`）发生的下一个请求。4.10s 请求之后的所有后续请求都会尝试与 `target-throughput` 设置重新同步。

<img src="{{site.url}}{{site.baseurl}}/images/benchmark/latency-explanation-2.png" alt="">

在测量整体延迟时，OpenSearch Benchmark 包括所有执行的请求。除以下两个请求外，所有请求的延迟为 200ms：

- 持续 1100ms 的请求。
- 原本应该在 4:00s 开始的后续请求。此请求延迟了 100ms（下图中的橙色区域表示），响应时间为 200ms。在计算此请求的延迟时，OpenSearch Benchmark 会考虑延迟的开始时间并将其与响应时间结合。因此，此请求的延迟为 **300ms**。

<img src="{{site.url}}{{site.baseurl}}/images/benchmark/latency-explanation-3.png" alt="">

#### 示例 B

在此示例中，OpenSearch Benchmark 假设延迟为 200ms 并使用以下延迟设置：

- `search_clients` 设置为 `1`。
- `target-throughput` 设置为每秒 `10` 个操作。

下图显示了 OpenSearch Benchmark 使用预期响应时间构建的计划。

<img src="{{site.url}}{{site.baseurl}}/images/benchmark/b-latency-explanation-1.png" alt="">

但是，如果假设所有响应都需要 200ms，则每秒 10 个操作是不可能的。因此，OpenSearch Benchmark 可以达到的最高吞吐量是每秒 5 个操作，如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/benchmark/b-latency-explanation-2.png" alt="">

OpenSearch Benchmark 不考虑这一点，继续尝试达到每秒 10 个操作的 `target-throughput`。因此，每个请求的延迟开始级联，如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/benchmark/b-latency-explanation-3.png" alt="">

将服务时间与每个操作的延迟结合起来，提供每个操作的以下延迟测量：

- 操作 1 为 200 ms
- 操作 2 为 300 ms
- 操作 3 为 400 ms
- 操作 4 为 500 ms
- 操作 5 为 600 ms

这种延迟级联继续，每个后续请求的延迟增加 100ms。

### 建议

如前面的示例所示，你应该了解每个任务的平均服务时间，并提供考虑服务时间的 `target-throughput`。OpenSearch Benchmark 延迟是根据用户设置的 `target-throughput` 计算的，即延迟可以重新定义为"基于吞吐量的延迟"。
