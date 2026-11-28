---
layout: default
title: test_procedures
parent: 工作负载参考
grand_parent: OpenSearch Benchmark 参考
nav_order: 110
---

<!-- vale off -->
# test_procedures
<!-- vale on -->

如果你的工作负载只定义了一个基准测试场景，请在顶层指定计划。使用 `test-procedures` 元素指定其他属性，如名称或描述。测试过程类似于基准测试场景。如果你有多个测试过程，可以定义各种挑战。

下表列出了此数据集中基准测试场景的测试过程。测试过程可以引用 operations 部分中定义的所有操作。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`name` | 是 | 字符串 | 测试过程的名称。命名测试过程时，不要使用空格；这确保可以在命令行上轻松输入名称。
`description` | 否 | 字符串 | 以人类可读的格式描述测试过程。
`user-info` | 否 | 字符串 | 在测试开始时输出消息，通知你有关重要的测试相关信息，例如弃用。
`default` | 否 | 布尔值 | 当设置为 `true` 时，如果你没有在命令行上指定测试过程，则选择默认测试过程。如果工作负载只定义了一个测试过程，它将被隐式选择为默认值。否则，你必须在恰好一个挑战上定义 `"default": true`。
[`schedule`](#schedule) | 是 | 数组 | 定义工作负载任务运行的顺序。

<!-- vale off -->
## schedule
<!-- vale on -->

`schedule` 元素包含任务列表，这些任务是 OpenSearch Benchmark 支持的操作，在基准测试期间由工作负载运行。

### 用法

`schedule` 元素使用本节描述的方法定义任务。

#### 使用 operations 元素

以下示例使用 `operations` 元素定义 `force-merge` 和 `match-all` 查询任务。`force-merge` 操作不使用任何参数，因此只需要 `name` 和 `operation-type`。`match-all-query` 参数需要查询 `body` 和 `operation-type`。

在 `operations` 元素中定义的操作可以在计划中多次重用：

```yml
{
  "operations": [
    {
      "name": "force-merge",
      "operation-type": "force-merge"
    },
    {
      "name": "match-all-query",
      "operation-type": "search",
      "body": {
        "query": {
          "match_all": {}
        }
      }
    }
  ],
  "schedule": [
    {
      "operation": "force-merge",
      "clients": 1
    },
    {
      "operation": "match-all-query",
      "clients": 4,
      "warmup-iterations": 1000,
      "iterations": 1000,
      "target-throughput": 100
    }
  ]
}
```

#### 内联定义操作

如果你不想在计划中重用操作，可以在 `schedule` 元素内部定义操作，如以下示例所示：

```yml
{
  "schedule": [
    {
      "operation": {
        "name": "force-merge",
        "operation-type": "force-merge"
      },
      "clients": 1
    },
    {
      "operation": {
        "name": "match-all-query",
        "operation-type": "search",
        "body": {
          "query": {
            "match_all": {}
          }
        }
      },
      "clients": 4,
      "warmup-iterations": 1000,
      "iterations": 1000,
      "target-throughput": 100
    }
  ]
}
```

### 任务选项

每个任务包含以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`operation` | 是 | 列表 | 引用 `operations` 元素中定义的操作名称，或包含整个内联操作。
`name` | 否 | 字符串 | 当多个任务使用相同操作时，为任务指定唯一名称。
`tags` | 否 | 字符串 | 可用于在 `tasks.clients` 或应并发执行任务的客户端数量之间进行过滤的唯一标识符。默认为 1。
`clients` | 否 | 整数 | 指定将并发运行任务的客户端数量。默认为 `1`。

### 目标选项

运行任务时，OpenSearch Benchmark 需要以下选项之一：

`target-throughput` | 否 | 整数 | 定义基准测试模式。未定义时，OpenSearch Benchmark 假设它是吞吐量基准测试，并尽可能快地运行任务。这对于批量操作很有用，其中实现更好的吞吐量优于更好的延迟。定义时，目标指定所有客户端每秒的请求数。例如，如果你指定 `target-throughput: 1000` 和 8 个客户端，每个客户端每秒发出 125（= 1000 / 8）个请求。
`target-interval` | 否 | 间隔 | 当 `target-throughput` 小于每秒 1 个操作时，定义 1 除以 `target-throughput`（以秒为单位）的间隔。定义 `target-throughput` 或 `target-interval` 之一，但不能同时定义两者，否则 OpenSearch Benchmark 会引发错误。
`ignore-response-error-level` | 否 | 布尔值 | 控制在使用 `on-error=abort` 命令标志运行基准测试时，是否忽略任务期间遇到的错误。

### 基于迭代的选项

基于迭代的选项确定操作应该运行的次数。它还可以在[并行](#并行任务)运行任务时定义迭代运行的次数。要配置基于迭代的计划，请使用以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`iterations` | 否 | 整数 | 指定客户端应该执行操作的次数。所有迭代都包含在测量结果中。默认为 `1`。
`warmup-iterations` | 否 | 整数 | 指定客户端为了预热基准测试候选应该执行操作的次数。`warmup-iterations` 不会出现在测量结果中。默认为 `0`。

### 并行任务

`parallel` 元素并发运行包装在元素内的任务。

并行运行任务时，每个任务都需要 `client` 选项，以确保基准测试中的客户端为该任务保留。否则，当在 `parallel` 元素内指定 `client` 选项而没有连接到任务时，基准测试将使用该数量的客户端用于所有任务。

#### 用法

在以下示例中，`parallel-task-1` 和 `parallel-task-2` 并发执行 `bulk` 操作：

```yml
{
  "name": "parallel-any",
  "description": "Workload completed-by property",
  "schedule": [
    {
      "parallel": {
        "tasks": [
          {
            "name": "parellel-task-1",
            "operation": {
              "operation-type": "bulk",
              "bulk-size": 1000
            },
            "clients": 8
          },
          {
            "name": "parellel-task-2",
            "operation": {
              "operation-type": "bulk",
              "bulk-size": 500
            },
            "clients": 8
          }
        ]
      }
    }
  ]
}
```

#### 选项

`parallel` 元素支持所有 `schedule` 参数，以及以下选项。

`tasks` | 是 | 数组 | 定义应该并发执行的任务列表。
`completed-by` | 否 | 字符串 | 允许你定义任务列表中一个任务的名称或值 `any`。如果 `completed-by` 设置为列表中一个任务的名称，则当该特定任务完成时，`parallel-task` 结构被视为完成。如果 `completed-by` 设置为 `any`，则当列表中的任何一个任务完成时，`parallel-task` 结构被视为完成。如果未明确定义 `completed-by`，则当列表中的所有任务都完成时，`parallel-task` 结构被视为完成。

### 基于时间的选项

基于时间的选项确定操作应该运行的持续时间（以秒为单位）。这对于批量式操作非常理想，这些操作可能需要额外的预热期。

要配置基于时间的计划，请使用以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`time-period` | 否 | 整数 | 指定 OpenSearch Benchmark 考虑用于测量的时间段（以秒为单位）。这对于批量索引不是必需的，因为 OpenSearch Benchmark 会批量索引所有文档，并在指定的 `warmup-time-period` 后自然测量所有样本。
`ramp-up-time-period` | 否 | 整数 | 指定 OpenSearch Benchmark 逐渐添加客户端并达到为操作指定的客户端总数的时间段（以秒为单位）。
`warmup-time-period` | 否 | 整数 | 指定预热基准测试候选的时间量（以秒为单位）。预热期间捕获的响应数据都不会出现在测量结果中。
