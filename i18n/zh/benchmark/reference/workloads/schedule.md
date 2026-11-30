---
layout: default
title: schedule
parent: 工作负载详解
nav_order: 40
---

<!-- vale off -->
# schedule 元素
<!-- vale on -->

`schedule` 元素包含在基准测试期间按指定顺序运行的任务列表。每个任务都是 OpenSearch 基准测试支持的操作。

您可以在以下任一位置定义 `schedule`：

- 在 `workload.json` 的顶层。当工作负载定义单个基准测试场景时使用此形式。OpenSearch 基准测试将调度视为隐式默认测试程序。
- 在测试程序内部，在 [`test_procedures`]({{site.url}}{{site.baseurl}}/benchmark/reference/workloads/test-procedures/) 元素中。当工作负载定义多个场景时使用此形式，每个场景都有自己的名称、描述和调度。

## 示例

以下 `schedule` 创建索引，等待集群变为健康，批量索引文档，然后运行 `match_all` 查询：

```json
  "schedule": [
    {
      "operation": {
        "operation-type": "create-index"
      }
    },
    {
      "operation": {
        "operation-type": "cluster-health",
        "request-params": {
          "wait_for_status": "green"
        },
        "retry-until-success": true
      }
    },
    {
      "operation": {
        "operation-type": "bulk",
        "bulk-size": 5000
      },
      "warmup-time-period": 120,
      "clients": 8
    },
    {
      "operation": {
        "name": "query-match-all",
        "operation-type": "search",
        "body": {
          "query": {
            "match_all": {}
          }
        }
      },
      "iterations": 1000,
      "target-throughput": 100
    }
  ]
```

根据此 `schedule`，操作按以下顺序运行：

1. `create-index` 操作创建索引。索引保持为空，直到 `bulk` 操作添加包含基准测试数据的文档。
2. `cluster-health` 操作在运行工作负载之前评估集群的健康状况。在此示例中，工作负载等待直到集群的健康状态为 `green`。
   - `bulk` 操作运行 `bulk` API 以同时索引 `5000` 个文档。
   - 在基准测试之前，工作负载等待直到指定的 `warmup-time-period` 过去。在此示例中，预热期为 `120` 秒。
3. `clients` 字段定义并发运行批量索引操作的客户端数量，在此示例中为 8 个。
4. `search` 操作在文档使用指定的客户端通过 `bulk` API 索引后运行 `match_all` 查询以匹配所有文档。
   - `iterations` 字段定义每个客户端运行 `search` 操作的次数。基准测试报告会根据此数字自动调整百分位数。要生成精确的百分位数，基准测试需要至少运行 1,000 次迭代。
   - `target-throughput` 字段定义每个客户端每秒执行的请求数。此设置可以帮助降低基准测试延迟。例如，100 个请求的 `target-throughput` 除以 8 个客户端意味着每个客户端每秒发出 12 个请求。有关如何在 OpenSearch 基准测试中定义目标吞吐量的更多信息，请参阅[目标吞吐量]({{site.url}}{{site.baseurl}}/benchmark/target-throughput/)。

## 定义任务

`schedule` 元素使用本节中描述的方法定义任务。

### 使用 operations 元素

以下示例使用 `operations` 元素定义 `force-merge` 和 `match-all` 查询任务。`force-merge` 操作不使用任何参数，因此只需要 `name` 和 `operation-type`。`match-all-query` 参数需要查询 `body` 和 `operation-type`。

在 `operations` 元素中定义的操作可以在调度中重用多次：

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

有关可用操作类型的完整列表，请参阅 [`operations`]({{site.url}}{{site.baseurl}}/benchmark/reference/workloads/operations/)。

### 内联定义操作

如果您不想在调度中重用操作，可以在 `schedule` 元素内部定义操作，如以下示例所示：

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

## 任务选项

每个任务都包含以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`operation` | 是 | 列表 | 引用在 `operations` 元素中定义的操作的名称，或内联包含整个操作。
`name` | 否 | 字符串 | 当多个任务使用同一操作时，指定任务的唯一名称。
`tags` | 否 | 字符串 | 可用于在 `tasks.clients` 或应同时执行任务的客户端数之间进行筛选的唯一标识符。默认为 1。
`clients` | 否 | 整数 | 指定将同时运行任务的客户端数。默认为 `1`。

## 目标选项

OpenSearch 基准测试在运行任务时需要以下选项之一。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`target-throughput` | 否 | 整数 | 定义基准测试模式。未定义时，OpenSearch 基准测试假定它是吞吐量基准测试，并尽可能快地运行任务。这对于批处理操作很有用，在批处理操作中，实现更好的吞吐量优于更好的延迟。定义后，目标指定所有客户端每秒的请求数。例如，如果您指定 `target-throughput: 1000` 和 8 个客户端，每个客户端每秒发出 125（= 1000 / 8）个请求。
`target-interval` | 否 | 间隔 | 当 `target-throughput` 小于每秒 1 次操作时，定义 1 除以 `target-throughput`（以秒为单位）的间隔。定义 `target-throughput` 或 `target-interval` 中的一个，但不能同时定义两者，否则 OpenSearch 基准测试会引发错误。
`ignore-response-error-level` | 否 | 布尔值 | 控制当使用 `on-error=abort` 命令标志运行基准测试时是否忽略任务期间遇到的错误。

## 基于迭代的选项

基于迭代的选项确定操作应运行的次数。它们还可以在任务[并行](#parallel-tasks)运行时定义迭代运行的次数。要配置基于迭代的调度，请使用以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`iterations` | 否 | 整数 | 指定客户端应执行操作的次数。所有迭代都包含在测量结果中。默认为 `1`。
`warmup-iterations` | 否 | 整数 | 指定客户端应执行操作的次数，以便预热基准测试候选。`warmup-iterations` 不会出现在测量结果中。默认为 `0`。

## 基于时间的选项

基于时间的选项确定操作应运行的持续时间（以秒为单位）。这对于批处理样式的操作非常理想，这些操作可能需要额外的预热期。

要配置基于时间的调度，请使用以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`time-period` | 否 | 整数 | 指定 OpenSearch 基准测试考虑用于测量的时间段（以秒为单位）。这对于批量索引不是必需的，因为 OpenSearch 基准测试批量索引所有文档，并自然地在指定的 `warmup-time-period` 之后测量所有样本。
`ramp-up-time-period` | 否 | 整数 | 指定 OpenSearch 基准测试逐渐添加客户端并达到为操作指定的客户端总数的时间段（以秒为单位）。
`warmup-time-period` | 否 | 整数 | 指定预热基准测试候选的时间量（以秒为单位）。预热期间捕获的响应数据都不会出现在测量结果中。

## 并行任务

`parallel` 元素同时运行包装在元素内的任务。

并行运行任务时，每个任务都需要 `client` 选项，以确保为该任务保留基准测试中的客户端。否则，当在 `parallel` 元素内部指定 `client` 选项而没有连接到任务时，基准测试将该数量的客户端用于所有任务。

在以下示例中，`parallel-task-1` 和 `parallel-task-2` 同时执行 `bulk` 操作：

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

`parallel` 元素支持所有 `schedule` 参数，以及以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`tasks` | 是 | 数组 | 定义应同时执行的任务列表。
`completed-by` | 否 | 字符串 | 允许您定义任务列表中一个任务的名称或值 `any`。如果 `completed-by` 设置为列表中一个任务的名称，则 `parallel-task` 结构在该特定任务完成后即被视为完成。如果 `completed-by` 设置为 `any`，则 `parallel-task` 结构在列表中的任何一个任务完成后即被视为完成。如果未显式定义 `completed-by`，则 `parallel-task` 结构在列表中的所有任务完成后即被视为完成。
