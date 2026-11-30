---
layout: default
title: 目标吞吐量
nav_order: 60
redirect_from:
  - /benchmark/user-guide/target-throughput/
  - /benchmark/user-guide/optimizing-benchmarks/target-throughput/
---

# 目标吞吐量

目标吞吐量是理解 OpenSearch Benchmark 对*延迟*定义的关键。目标吞吐量是 OpenSearch Benchmark 发出请求的速率,假设响应会立即返回。`target-throughput` 是一个常见的工作负载参数,可以为每个测试设置,以每秒操作数为单位进行测量。

OpenSearch Benchmark 有两种测试模式,它们都与吞吐量、延迟和服务时间相关:

- [基准测试模式](#benchmarking-mode):延迟的测量方式与服务时间相同。
- [吞吐量限制模式](#throughput-throttled-mode):延迟测量为服务时间加上请求在队列中等待的时间。

## 基准测试模式

当 `target-throughput` 设置为 `0` 时,OpenSearch Benchmark 延迟测试以*基准测试模式*执行。在此模式下,OpenSearch 客户端尽可能快地向 OpenSearch 集群发送请求。在集群从上一个请求收到响应后,OpenSearch Benchmark 会立即向 OpenSearch 客户端发送下一个请求。在此测试模式下,延迟与服务时间相同。

OpenSearch Benchmark 一次为单个客户端发出一个请求。客户端数量由工作负载参数中的 `search-clients` 设置确定。

## 吞吐量限制模式

如果 `target-throughput` 未设置为 `0`,则 OpenSearch Benchmark 会根据 `target-throughput` 发出下一个请求,假设响应会立即返回。

**吞吐量**测量 OpenSearch Benchmark 发出请求的速率,假设响应会立即返回。要配置请求速率,您可以将 `target-throughput` 工作负载参数设置为每个测试所需的每秒操作数。

当您想要模拟部署生产集群时可能遇到的流量类型时,请将基准测试中的 `target-throughput` 设置为与您估计生产集群可能接收的请求数相匹配。以下示例展示了 `target-throughput` 设置如何影响延迟测量。

### 示例 A

以下图表说明了如何计算延迟,预期请求响应时间为 200 毫秒,并具有以下设置:

- `search-clients` 设置为 `1`。
- `target-throughput` 设置为每秒 `1` 次操作。

![显示每秒 1 次操作时预期 200 毫秒响应时间的请求调度]({{site.url}}{{site.baseurl}}/images/benchmark/latency-explanation-1.png)

当请求花费的时间超过 200 毫秒时,例如当请求花费 1110 毫秒而不是 400 毫秒时,OpenSearch Benchmark 会发送原本应该在 4.00 秒时基于 `target-throughput` 发生的下一个请求,改为在 4.10 秒时发送。4.10 秒请求之后的所有后续请求都会尝试重新与 `target-throughput` 设置同步,如下图所示:

![显示延迟请求与目标吞吐量重新同步的请求调度]({{site.url}}{{site.baseurl}}/images/benchmark/latency-explanation-2.png)

在测量总体延迟时,OpenSearch Benchmark 包括所有执行的请求。所有请求的延迟都为 200 毫秒,除了以下两个请求:

- 持续 1100 毫秒的请求。
- 应该在 4.00 秒开始的后续请求。此请求延迟了 100 毫秒,在下图中用橙色区域表示,响应时间为 200 毫秒。在计算此请求的延迟时,OpenSearch Benchmark 考虑了延迟的开始时间并将其与响应时间相结合。此请求的延迟为 **300 毫秒**。

![显示延迟请求的延迟计算,包含等待时间和响应时间]({{site.url}}{{site.baseurl}}/images/benchmark/latency-explanation-3.png)

### 示例 B

在此示例中,OpenSearch Benchmark 假设延迟为 200 毫秒,并使用以下延迟设置:

- `search_clients` 设置为 `1`。
- `target-throughput` 设置为每秒 `10` 次操作。

下图显示了 OpenSearch Benchmark 使用预期响应时间构建的调度。

![目标吞吐量为每秒 10 次操作和预期 200 毫秒响应时间的请求调度]({{site.url}}{{site.baseurl}}/images/benchmark/b-latency-explanation-1.png)

但是,如果假设所有响应的延迟都为 200 毫秒,那么每秒 10 次操作是不可能的。因此,OpenSearch Benchmark 可以达到的最高吞吐量是每秒 5 次操作,如下图所示。

![由于 200 毫秒响应时间,实际吞吐量限制为每秒 5 次操作]({{site.url}}{{site.baseurl}}/images/benchmark/b-latency-explanation-2.png)

OpenSearch Benchmark 不考虑此限制,继续尝试达到每秒 10 次操作的 `target-throughput`。因此,每个请求的延迟开始级联,如下图所示。

![OpenSearch Benchmark 尝试维持超出容量的目标吞吐量时的级联延迟]({{site.url}}{{site.baseurl}}/images/benchmark/b-latency-explanation-3.png)

通过组合每个操作的服务时间和延迟,为每个操作提供以下延迟测量:

- 操作 1 为 200 毫秒
- 操作 2 为 300 毫秒
- 操作 3 为 400 毫秒
- 操作 4 为 500 毫秒
- 操作 5 为 600 毫秒

这种延迟级联持续下去,每个后续请求的延迟增加 100 毫秒。

### 建议

如前面的示例所示,您应该了解每个任务的平均服务时间,并提供考虑服务时间的 `target-throughput`。OpenSearch Benchmark 延迟是根据用户设置的 `target-throughput` 计算的;因此,*延迟*可以重新定义为*基于吞吐量的延迟*。


