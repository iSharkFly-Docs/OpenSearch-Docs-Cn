---
layout: default
title: redline-test
nav_order: 85
parent: 命令参考
grand_parent: 参考
---

# 红线测试

`--redline-test` 命令使 OpenSearch Benchmark 能够在增加负载的情况下自动确定 OpenSearch 集群可以处理的最大请求吞吐量。它根据实时集群性能动态调整活动客户端的数量,有助于容量规划和识别性能回归。

使用 `--redline-test` 标志时,OpenSearch Benchmark 执行以下步骤:

1. **客户端初始化**:OpenSearch Benchmark 初始化大量客户端(默认:1,000)。您可以使用可选的 `--redline-max-clients=<int>` 标志覆盖此设置。
2. **反馈机制**:OpenSearch Benchmark 增加活动客户端的数量。FeedbackActor 监控实时请求失败并相应地调整客户端数量。
3. **共享状态协调**:OpenSearch Benchmark 使用 Python 的多进程库来管理用于进程间通信的共享字典和队列:
   - **工作进程**创建并与 WorkerCoordinatorActor 共享客户端状态映射。
   - **WorkerCoordinatorActor** 聚合客户端状态并将其转发给 FeedbackActor。
   - **FeedbackActor** 增加客户端数量,直到检测到请求错误,然后暂停客户端,等待 30 秒,并恢复测试。

下图提供了红线测试架构的可视化概述。

![红线概述]({{site.url}}{{site.baseurl}}/images/benchmark/osb-actor-system.png){: width="600" }


## 用法

要执行红线测试,请使用带有 `--redline-test` 标志和定时测试程序的 `run` 命令。

此测试程序使用 keyword-terms 操作定义定时工作负载。它分两个阶段运行:

- **预热阶段**:测试开始时有一个预热期(`warmup-time-period`),以在开始测量之前稳定性能指标。这有助于避免冷启动效应扭曲结果。
- **测量阶段**:在 `time-period` 期间,OpenSearch Benchmark 使用指定数量的客户端以 `target-throughput`(每秒请求数)发送请求。红线测试逻辑将从此基线扩展活动客户端的数量,以确定集群的最大可持续负载。

以下示例定时测试程序用作红线测试的输入,然后动态调整客户端负载以找到集群在没有错误的情况下可以处理的最大请求吞吐量:

```json
{
  "name": "timed-mode-test-procedure",
  "schedule": [
    {
       "operation": "keyword-terms",
       "warmup-time-period": {% raw %}{{ warmup_time | default(300) | tojson }}{% endraw %},
       "time-period": {% raw %}{{ time_period | default(900) | tojson }}{% endraw %},
       "target-throughput": {% raw %}{{ target_throughput | default(20) | tojson }}{% endraw %},
       "clients": {% raw %}{{ search_clients | default(20) }}{% endraw %}
    }
  ]
}
```
{% include copy.html %}

运行以下命令以使用针对 OpenSearch 集群的定时测试程序启动红线测试:

```bash
opensearch-benchmark run \
  --pipeline=benchmark-only \
  --target-hosts=<your-opensearch-cluster> \
  --workload=<workload> \
  --test-procedure=timed-mode-test-procedure \
  --redline-test
```
{% include copy.html %}

## 基于延迟或 CPU 的反馈

OpenSearch Benchmark 支持每个请求的 `timeout` 值,如果请求超过指定的持续时间,则会取消该请求。您可以使用 `--client-options=timeout:<int>` 标志设置此值。默认值为 10 秒。

您可以调整此值以定义 OpenSearch Benchmark 在红线测试期间应容忍的最大请求延迟。例如,要确定集群在不超过 15 秒延迟的情况下可以处理的最高负载,请将客户端选项中的超时设置为 `15`。

除了延迟和请求错误监控之外,红线测试还支持基于 CPU 的反馈。这有助于防止超过集群的安全利用率限制。

### 要求

要在红线测试期间使用基于 CPU 的反馈,您的设置必须满足以下要求:

- 必须配置指标存储。使用内存存储会导致以下错误:

  ```bash
  [ERROR] Cannot run. Error in worker_coordinator (CPU-based feedback requires a metrics store. You are using an in-memory metrics store)
  ```

- 需要 `--redline-cpu-max-usage` 标志。此标志设置测试期间每个节点允许的最大 CPU 使用率(百分比)。
- 当基于 CPU 的反馈处于活动状态时,会自动启用 `node-stats` 遥测设备。

### 行为

红线 CPU 反馈循环具有以下行为:

- `FeedbackActor` 定期查询指标存储以检索每个节点的平均 CPU 使用率。
- 如果任何节点超过 `--redline-cpu-max-usage` 设置的阈值,系统会启动缩减。
- 缩减后,参与者会在尝试再次扩展之前等待。


## 结果

在红线测试期间,OpenSearch Benchmark 提供详细的日志,记录测试期间的扩展决策和请求失败。在红线测试结束时,OpenSearch Benchmark 会记录集群支持的最大客户端数量,而不会出现请求错误。

以下示例日志输出表明红线测试检测到 keyword-terms 操作的 `15%` 错误率,并确定集群在出现错误之前的最大稳定客户端负载为 `410`:

```
[WARNING] Error rate is 15.0 for operation 'keyword-terms'. Please check the logs.
Redline test finished. Maximum stable client number reached: 410
```

## 配置提示和测试行为

使用以下可选命令标志可更好地理解和自定义红线测试运行:

- `--redline-scale-step`:指定每次扩展迭代中要恢复的客户端数。
- `--redline-scaledown-percentage`:指定发生错误时要暂停的客户端百分比。
- `--redline-post-scaledown-sleep`:指定反馈参与者在缩减后启动扩展之前等待的秒数。
- `--redline-max-clients`:指定红线测试期间允许的最大客户端数。如果未设置,OpenSearch Benchmark 默认为测试程序中定义的客户端数。

### 对于基于 CPU 的反馈

使用以下附加标志来配置基于 CPU 的反馈:

- `--redline-cpu-max-usage`:(必需)每个节点允许的最大 CPU 负载(百分比),超过该值将触发缩减。
- `--redline-cpu-window-seconds`:平均每个节点 CPU 使用率的持续时间(以秒为单位)。默认为 30 秒。
- `--redline-cpu-check-interval`:CPU 使用率检查之间的间隔(以秒为单位)。默认为 30 秒。
