---
layout: default
title: 线程池设置
parent: 配置 OpenSearch
nav_order: 110
---

# 线程池设置

OpenSearch 使用多个线程池来管理内存消耗并有效处理不同类型的操作。可以配置线程池以根据集群的工作负载模式优化性能。

要了解如何应用这些设置，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

## 节点处理器设置

OpenSearch 自动检测可用处理器的数量并相应地配置线程池。您可以覆盖此检测：

- `node.processors`（静态，整数）：显式设置 OpenSearch 应用于线程池大小计算的处理器数量。当在同一主机上运行多个 OpenSearch 实例或自动处理器检测不正确时，这很有用。设置后，线程池大小将根据此值而不是检测到的处理器数量计算。默认值为自动检测到的处理器数量。

## 线程池类型

OpenSearch 支持以下线程池类型。每种类型支持不同的参数。

### 固定线程池

固定线程池维护恒定数量的线程，并使用队列处理待处理的请求。

OpenSearch 支持以下固定线程池：

- `get`：用于文档检索操作（固定类型）
- `analyze`：用于分析 API 请求（固定类型）
- `write`：用于索引、删除、更新和批量操作（固定类型）
- `force_merge`：用于强制合并操作（固定类型）
- `search`：用于搜索操作（固定类型）
- `search_throttled`：用于限流搜索操作（固定类型）

固定线程池支持以下设置：

- `thread_pool.<pool_name>.size`（静态，整数）：设置线程池中的线程数。线程数保持恒定，与工作负载无关。

- `thread_pool.<pool_name>.queue_size`（静态，整数）：控制当所有线程都忙时待处理请求的队列大小。设置为 `-1` 表示无界队列。当队列已满时，新请求将被拒绝。默认值因线程池类型而异。

### 伸缩线程池

伸缩线程池根据工作负载动态调整线程数。

OpenSearch 支持以下伸缩线程池：

- `generic`：用于常规后台操作，如节点发现（伸缩类型）
- `snapshot`：用于快照和恢复操作（伸缩类型）
- `warmer`：用于索引预热操作（伸缩类型）
- `refresh`：用于索引刷新操作（伸缩类型）
- `flush`：用于 `flush` 和 `fsync` 操作（伸缩类型）
- `management`：用于集群管理操作（伸缩类型）
- `fetch_shard_started`：用于分片状态操作（伸缩类型）
- `fetch_shard_store`：用于分片存储操作（伸缩类型）

伸缩线程池支持以下设置：

- `thread_pool.<pool_name>.core`（静态，整数）：设置池中保持的最小线程数，即使空闲时也是如此。

- `thread_pool.<pool_name>.max`（静态，整数）：设置池中可以创建的最大线程数。

- `thread_pool.<pool_name>.keep_alive`（静态，时间单位）：确定空闲线程在被终止之前保持在池中的时间。超过核心大小的线程在此不活动期后被终止。

### Fork-join 线程池
**3.2 版本引入**
{: .label .label-purple }

Fork-join 线程池使用 Java `ForkJoinPool` 为受益于工作窃取和任务分割的工作负载提供高效的并行性。这对于计算密集型操作很有用。在 OpenSearch 中，fork-join 线程池支持依赖于并行计算的功能，例如 [`opensearch-jvector` 插件]({{site.url}}{{site.baseurl}}/install-and-configure/additional-plugins/opensearch-jvector/)，它加速索引构建。

Fork-join 线程池支持以下设置：

- `thread_pool.<pool_name>.parallelism`（静态，整数）：设置池的目标并行度级别（工作线程数）。通常，此值与可用处理器的数量匹配，但可以针对特定工作负载进行调整。
- `thread_pool.<pool_name>.async_mode`（静态，布尔值）：如果设置为 `true`，则使用 fork-join 池调度的异步模式。
- `thread_pool.<pool_name>.queue_size`（静态，整数）：设置任务提交队列的大小。将此值设置为 `-1` 表示无界队列大小。


## 示例配置

要配置固定线程池，请按如下方式更新配置文件：

```yaml
thread_pool:
  write:
    size: 30
    queue_size: 1000
```
{% include copy.html %}

要配置伸缩线程池，请按如下方式更新配置文件：

```yaml
thread_pool:
  warmer:
    core: 1
    max: 8
    keep_alive: 2m
```
{% include copy.html %}

要配置 fork-join 线程池，请按如下方式更新配置文件：

```yaml
thread_pool:
  fork_join:
    parallelism: 8
```
{% include copy.html %}

要设置自定义处理器数量，请按如下方式更新配置文件：

```yaml
node.processors: 8
```
{% include copy.html %}

## 线程池计时设置

OpenSearch 支持以下线程池计时设置：

- `thread_pool.estimated_time_interval`（静态，时间单位）：设置更新线程池和其他时间敏感操作使用的缓存时间值的时间间隔。此设置控制 OpenSearch 更新其内部时间缓存的频率，以减少频繁系统时间调用的开销。较小的间隔提供更准确的时间测量，但会增加更频繁时间更新的 CPU 开销。将此设置为 `0` 会禁用缓存并在每个请求上直接调用系统时间（通常用于测试）。默认值为 `200ms`。最小值为 `0ms`。

## 集群级线程池设置

OpenSearch 支持集群级动态设置，允许您覆盖集群中所有节点的线程池配置：

- `cluster.thread_pool.generic.max`（动态，整数）：设置集群中所有节点的通用线程池的最大大小。这会覆盖 `opensearch.yml` 中指定的默认线程池配置。通用线程池处理轻量级操作和后台任务。使用此设置可以动态调整线程池大小，而无需重新启动节点。

- `cluster.thread_pool.snapshot.max`（动态，整数）：设置集群中所有节点的快照线程池的最大大小。这会覆盖快照操作的默认线程池配置。快照线程池处理快照创建和恢复操作。使用此设置可以在高负载期间调整快照并发性。

- `cluster.thread_pool.<fixed-threadpool>.size`（动态，整数）：控制固定和可调整大小队列线程池的大小。覆盖 `opensearch.yml` 中提供的默认值。

- `cluster.thread_pool.<scaling-threadpool>.max`（动态，整数）：设置伸缩线程池的最大大小。覆盖 `opensearch.yml` 中提供的默认值。

- `cluster.thread_pool.<scaling-threadpool>.core`（动态，整数）：指定伸缩线程池的核心大小。覆盖 `opensearch.yml` 中提供的默认值。

在动态调整线程池设置之前，请注意这些是专家级设置，可能会破坏集群的稳定性。修改线程池设置会将相同的线程池大小应用于所有节点，因此不建议用于具有相同角色的不同硬件的集群。同样，避免调整数据节点和集群管理器节点共享的线程池。进行这些更改后，我们建议监控您的集群以确保它保持稳定并按预期执行。
{: .warning}

## 最佳实践

更新线程池设置时，请遵循以下最佳实践：

- 监控线程池使用情况：使用 [Nodes Stats API]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/nodes-stats/) 监控线程池指标。
- 避免过度配置：将线程池大小设置得太高会导致内存压力和上下文切换开销。
- 考虑工作负载模式：根据集群的特定读/写模式调整线程池大小。
- 测试配置更改：始终先在非生产环境中测试线程池修改。
