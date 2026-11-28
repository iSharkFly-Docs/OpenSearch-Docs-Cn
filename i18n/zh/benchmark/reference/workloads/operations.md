---
layout: default
title: operations
parent: 工作负载参考
grand_parent: OpenSearch Benchmark 参考
nav_order: 100
---

<!-- vale off -->
# operations
<!-- vale on -->

`operations` 元素包含用于指定计划的所有可用操作的列表。

<!-- vale off -->
## bulk
<!-- vale on -->

`bulk` 操作类型允许你将 [bulk](/api-reference/document-apis/bulk/) 请求作为任务运行。

### 用法

以下示例显示了一个 `bulk-size` 为 `5000` 个文档的 `bulk` 操作类型：

```yml
{
  "name": "index-append",
  "operation-type": "bulk",
  "bulk-size": 5000
}
```

### 在客户端之间拆分文档

当你有多个 `clients` 时，OpenSearch Benchmark 根据设置的客户端数量拆分每个文档。有多个 `clients` 可以并行化批量索引操作，但不保留每个文档的摄取顺序。例如，如果 `clients` 设置为 `2`，一个客户端从开头开始索引文档，而另一个客户端从中间开始索引文档。

如果有多个文档或语料库，OpenSearch Benchmark 尝试以两种方式并行索引所有文档：

1. 每个客户端从语料库中的不同点开始。例如，在具有 2 个语料库和 5 个客户端的工作负载中，客户端 1、3 和 5 从第一个语料库开始，而客户端 2 和 4 从第二个语料库开始。
2. 每个客户端被分配到多个文档。客户端 1 从第一个语料库的第一个文档的第一个拆分开始。然后它移动到第二个语料库的第一个文档的第一个拆分，依此类推。

### 配置选项

使用以下选项自定义 `bulk` 操作。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`bulk-size` | 是 | 数字 | 指定要在批量请求中摄取的文档数量。
`ingest-percentage` | 否 | 范围 [0, 100] | 定义要索引的文档语料库部分。有效值是 0 到 100 之间的数字。
`corpora` | 否 | 列表 | 定义批量操作应该针对哪些文档语料库名称。仅当 `corpora` 部分包含多个文档语料库且你不想在批量请求期间索引所有这些语料库时才需要。
`indices` | 否 | 列表 | 定义在批量索引操作中应该使用哪些索引。OpenSearch Benchmark 仅选择具有匹配 `target-index` 的文档文件。
`batch-size` | 否 | 数字 | 定义 OpenSearch Benchmark 同时读取多少个文档。这是一个专家设置，仅用于避免非常小的批量大小的意外瓶颈。如果你想使用 `bulk-size` 为 `1` 进行基准测试，应该设置更高的 `batch-size`。
`pipeline` | 否 | 字符串 | 定义要使用哪个现有摄取管道。
`conflicts` | 否 | 字符串 | 定义要模拟的索引 `conflicts` 类型。如果未指定，则不模拟任何冲突。有效值为 'sequential'，它将文档 ID 替换为顺序递增的文档 ID，以及 'random'，它将文档 ID 替换为随机文档 ID。
`conflict-probability` | 否 | 百分比 | 定义存在冲突时有多少文档被替换。结合 `conflicts=sequential` 和 `conflict-probability=0` 使 OpenSearch Benchmark 自己生成索引 ID，而不是使用 OpenSearch 的自动 ID 生成。有效值是 0 到 100 之间的数字。默认为 `25%`。
`on-conflict` | 否 | 字符串 | 确定 OpenSearch 应该对 ID 冲突使用操作 `index` 还是 `update` 索引。默认为 `index`，它在 ID 冲突期间创建新索引。
`recency` | 否 | 数字 | 使用 0 到 1 之间的数字来指示新近度。新近度越接近 `1`，冲突的 ID 越偏向更近的 ID。新近度越接近 0，考虑所有 ID 进行 ID 冲突。
`detailed-results` | 否 | 布尔值 | 记录批量请求的更详细[元数据](#元数据)。由于 OpenSearch Benchmark 更详细地分析相应的批量响应，可能会产生额外的开销，这可能会扭曲测量结果。此属性必须设置为 `true`，以便 OpenSearch Benchmark 记录单个批量请求失败。
`timeout` | 否 | 持续时间 | 定义 OpenSearch 等待每个操作直到完成以下操作处理的时间量（以分钟为单位）：自动索引创建、动态映射更新和等待活动分片。默认为 `1m`。
`refresh` | 否 | 字符串 | 控制使用 `refresh` 批量 API 查询参数的批量请求的 OpenSearch 刷新行为。有效值为 `true`，在后台刷新目标分片；`wait_for`，阻塞批量请求直到受影响的分片被刷新；以及 `false`，使用默认刷新行为。

### 元数据

`bulk` 操作始终返回以下元数据：

- `index`：受影响索引的名称。如果无法派生索引，则返回 `null`。
- `weight`：批量大小的操作无关表示，由 `units` 表示。
- `unit`：用于解释 `weight` 的单位。
- `success`：指示 `bulk` 请求是否成功的布尔值。
- `success-count`：请求成功处理的批量项目数。当存在错误或在文档中指定了 `bulk-size` 时确定此值。
- `error-count`：请求失败的批量项目数。
- `took`：批量响应中 `took` 属性的值。

如果 `detailed-results` 为 `true`，则返回以下元数据：

- `ops`：一个嵌套文档，以操作名称作为其键，如 `index`、`update` 或 `delete`，以及各种计数作为值。`item-count` 包含此键的项目总数。此外，OpenSearch Benchmark 为每个结果返回单独的计数器，例如创建项目数或删除项目数的结果。
- `shards_histogram`：一个哈希数组，每个哈希有两个键。`item-count` 键包含分片分布适用的项目数。`shards` 键包含一个哈希，其中包含 `total`、`successful` 和 `failed` 分片的实际分布。
- `bulk-request-size-bytes`：批量请求正文的总大小（以字节为单位）。
- `total-document-size-bytes`：批量请求正文中所有文档的总大小（以字节为单位）。

<!-- vale off -->
## create-index
<!-- vale on -->

`create-index` 操作运行 [Create Index API](/api-reference/index-apis/create-index/)。它支持以下两种索引创建模式：

- 创建工作负载 `indices` 部分中指定的所有索引
- 创建在操作本身中定义的一个特定索引

### 用法

以下示例创建工作负载 `indices` 部分中定义的所有索引。它使用工作负载中定义的所有索引设置，但覆盖分片数：

```yml
{
  "name": "create-all-indices",
  "operation-type": "create-index",
  "settings": {
    "index.number_of_shards": 1
  },
  "request-params": {
    "wait_for_active_shards": "true"
  }
}
```

以下示例创建一个新索引，所有索引设置都在操作正文中指定：

```yml
{
  "name": "create-an-index",
  "operation-type": "create-index",
  "index": "people",
  "body": {
    "settings": {
      "index.number_of_shards": 0
    },
    "mappings": {
      "docs": {
        "properties": {
          "name": {
            "type": "text"
          }
        }
      }
    }
  }
}
```

### 配置选项

从工作负载的 `indices` 部分创建所有索引时，请使用以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`settings` | 否 | 数组 | 指定要与工作负载 `indices` 部分中指定的索引设置合并的其他索引设置。
`request-params` | 否 | 设置列表 | 包含 Create Index API 允许的任何请求参数。OpenSearch Benchmark 不尝试序列化参数，而是以其当前状态传递它们。

在操作中创建单个索引时，请使用以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`index` | 是 | 字符串 | 索引名称。
`body` | 否 | 请求正文 | Create Index API 的请求正文。有关更多信息，请参阅 [Create Index API](/api-reference/index-apis/create-index/)。
`request-params` | 否 | 设置列表 | 包含 Create Index API 允许的任何请求参数。OpenSearch Benchmark 不尝试序列化参数，而是以其当前状态传递它们。

### 元数据

`create-index` 操作返回以下元数据：

`weight`：操作创建的索引数。
`unit`：始终为 `ops`，表示工作负载内的操作数。
`success`：指示操作是否成功的布尔值。

<!-- vale off -->
## delete-index
<!-- vale on -->

`delete-index` 操作运行 [Delete Index API](api-reference/index-apis/delete-index/)。与 [`create-index`](#create-index) 操作类似，你可以删除工作负载 `indices` 部分中找到的所有索引，或根据 `index` 设置中传递的字符串删除一个或多个索引。

### 用法

以下示例删除工作负载 `indices` 部分中找到的所有索引：

```yml
{
  "name": "delete-all-indices",
  "operation-type": "delete-index"
}
```

以下示例删除所有 `logs_*` 索引：

```yml
{
  "name": "delete-logs",
  "operation-type": "delete-index",
  "index": "logs-*",
  "only-if-exists": false,
  "request-params": {
    "expand_wildcards": "all",
    "allow_no_indices": "true",
    "ignore_unavailable": "true"
  }
}
```

### 配置选项

删除工作负载 `indices` 部分中指示的所有索引时，请使用以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`only-if-exists` | 否 | 布尔值 | 决定是否应该删除现有索引。默认为 `true`。
`request-params` | 否 | 设置列表 | 包含 Create Index API 允许的任何请求参数。OpenSearch Benchmark 不尝试序列化参数，而是以其当前状态传递它们。

如果你想根据 `index` 选项中指示的模式删除一个或多个索引，请使用以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`index` | 是 | 字符串 | 你要删除的索引。
`only-if-exists` | 否 | 布尔值 | 决定当索引存在时是否应该删除索引。默认为 `true`。
`request-params` | 否 | 设置列表 | 包含 Create Index API 允许的任何请求参数。OpenSearch Benchmark 不尝试序列化参数，而是以其当前状态传递它们。

### 元数据

`delete-index` 操作返回以下元数据：

`weight`：操作创建的索引数。
`unit`：始终为 `ops`，表示工作负载内的操作数。
`success`：指示操作是否成功的布尔值。

<!-- vale off -->
## cluster-health
<!-- vale on -->

`cluster-health` 操作运行 [Cluster Health API](api-reference/cluster-api/cluster-health/)，它检查集群健康状态并根据为 `request-params` 设置的参数返回预期状态。如果返回意外的集群健康状态，操作报告失败。你可以使用 OpenSearch Benchmark `execute-test` 命令中的 `--on-error` 选项来控制健康检查失败时 OpenSearch Benchmark 的行为。


### 用法

以下示例创建一个 `cluster-health` 操作，检查任何 `log-*` 索引上的 `green` 健康状态：

```yml
{
  "name": "check-cluster-green",
  "operation-type": "cluster-health",
  "index": "logs-*",
  "request-params": {
    "wait_for_status": "green",
    "wait_for_no_relocating_shards": "true"
  },
  "retry-until-success": true
}

```

### 配置选项

使用以下选项配置 `cluster-health` 操作。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`index` | 是 | 字符串 | 你要评估的索引。
`request-params` | 否 | 设置列表 | 包含 Cluster Health API 允许的任何请求参数。OpenSearch Benchmark 不尝试序列化参数，而是以其当前状态传递它们。

### 元数据

`cluster-health` 操作返回以下元数据：

`weight`：`cluster-health` 操作评估的索引数。始终为 `1`，因为操作每个索引运行一次。
`unit`：始终为 `ops`，表示工作负载内的操作数。
`success`：指示操作是否成功的布尔值。
- `cluster-status`：当前集群状态。
- `relocating-shards`：当前正在重新定位到不同节点的分片数。

<!-- vale off -->
## refresh
<!-- vale on -->

`refresh` 操作运行 Refresh API。`operation` 不返回任何元数据。

### 用法

以下示例刷新所有 `logs-*` 索引：

```yml
{
 "name": "refresh",
 "operation-type": "refresh",
 "index": "logs-*"
}
```

### 配置选项

`refresh` 操作使用以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`index` | 否 | 字符串 | 要刷新的索引或数据流的名称。

<!-- vale off -->
## search
<!-- vale on -->

`search` 操作运行 [Search API](/api-reference/search/)，你可以使用它在 OpenSearch Benchmark 索引中运行查询。

### 用法

以下示例在 `search` 操作内运行 `match_all` 查询：

```yml
{
  "name": "default",
  "operation-type": "search",
  "body": {
    "query": {
      "match_all": {}
    }
  },
  "request-params": {
    "_source_include": "some_field",
    "analyze_wildcard": "false"
  }
}
```

### 配置选项

`search` 操作使用以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`index` | 否 | 字符串 | 查询针对的索引或数据流。仅当 `indices` 部分包含两个或更多索引时才需要此选项。否则，OpenSearch Benchmark 会自动派生要使用的索引或数据流。指定 `"index": "_all"` 以针对工作负载中的所有索引进行查询。
`cache` | 否 | 布尔值 | 指定是否使用查询请求缓存。OpenSearch Benchmark 不定义任何值。默认值取决于基准测试候选设置和 OpenSearch 版本。
`request-params` | 否 | 设置列表 | 包含 Search API 允许的任何请求参数。
`body` | 是 | 请求正文 | 指示要使用的查询和查询参数。
`detailed-results` | 否 | 布尔值 | 记录有关查询的更详细元数据。当设置为 `true` 时，可能会产生额外的开销，这可能会扭曲测量结果。此选项不适用于 `scroll` 查询。
`results-per-page` | 否 | 整数 | 指定每页检索的文档数。这映射到 Search API `size` 参数，可用于滚动和非滚动搜索。默认为 `10`。

### 元数据

始终返回以下元数据：

- `weight`：操作的"权重"。对于常规查询始终为 `1`，对于滚动查询为检索的页数。
- `unit`：用于解释权重的单位，对于常规查询为 `ops`，对于滚动查询为 `pages`。
- `success`：指示查询是否成功的布尔值。

如果 `detailed-results` 设置为 `true`，则还返回以下元数据：

- `hits`：查询的命中总数。
- `hits_relation`：命中数是准确的 (eq) 还是实际命中数的下限 (gte)。
- `timed_out`：查询是否已超时。对于滚动查询，如果任何发出的查询的标志为 `true`，则此标志为 `true`。
 - `took`：查询响应中 `took` 属性的值。对于滚动查询，该值是所有查询响应中所有 `took` 值的总和。
