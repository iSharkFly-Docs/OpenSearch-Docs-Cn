---
layout: default
title: 源协调
nav_order: 35
parent: 管理 Data Prepper
---

# 源协调

_源协调_是在多节点环境中协调和分配 Data Prepper 数据源之间工作的概念。某些数据源，如 Amazon Kinesis 或 Amazon Simple Queue Service (Amazon SQS)，原生处理协调。其他数据源，如 OpenSearch、Amazon Simple Storage Service (Amazon S3)、Amazon DynamoDB 和 JDBC/ODBC，不支持源协调。

Data Prepper 源协调决定 Data Prepper 集群中的每个节点执行哪个工作分区，并防止重复的工作分区。

受 [Kinesis Client Library](https://docs.aws.amazon.com/streams/latest/dev/shared-throughput-kcl-consumers.html) 启发，Data Prepper 利用租约形式的分布式存储来处理工作的分发和去重。

## 格式化分区

源协调将源分成"工作分区"。例如，S3 对象将是 Amazon S3 的工作分区，或者 OpenSearch 索引将是 OpenSearch 的工作分区。

Data Prepper 获取源选择的每个工作分区，并在 Data Prepper 用于源协调的分布式存储中创建相应的项。这些项中的每一个都有以下标准格式，可以由分布式存储实现进行扩展。

| 值 | 类型 | 描述 |
| :--- | :--- | :--- |
| `sourceIdentifier` | 字符串  | Data Prepper 管道在此分区上工作的标识符。默认情况下，`sourceIdentifier` 以子管道名称为前缀，但可以在 data-prepper-config.yaml 文件中使用 `partition_prefix` 配置额外的前缀。 |
| `sourcePartitionKey` | 字符串  | 与此项关联的工作分区的标识符。例如，对于具有扫描功能的 `s3` source，此标识符是 S3 存储桶的 `objectKey` 组合。
| `partitionOwner` | 字符串   | 主动拥有并正在处理此分区的节点的标识符。此 ID 包含节点的主机名，但当此分区未被拥有时为 `null`。 |
| `partitionProgressState` | 字符串  | 表示在工作分区上取得的进度或在另一个节点在崩溃期间停止的地方恢复时源可能需要的任何其他元数据的 JSON 字符串对象。  |
| `partitionOwnershipTimeout` | 时间戳  | 每当 Data Prepper 节点获取分区时，会给分区所有者 10 分钟的超时时间来处理节点崩溃的事件。当所有者保存分区状态时，所有权会再延长 10 分钟。  |
| `sourcePartitionStatus` | 枚举 | 表示分区的当前状态：`ASSIGNED` 表示分区当前正在处理，`UNASSIGNED` 表示分区正在等待处理，`CLOSED` 表示分区正在等待稍后处理，`COMPLETED` 表示分区已经处理完成。 |           
| `reOpenAt` | 时间戳  | 表示 CLOSED 分区重新打开并被视为可用于处理的时间。仅适用于 CLOSED 分区。 |
| `closedCount` | 长整数 | 跟踪分区被标记为 `CLOSED` 的次数。|


## 获取分区

分区按照源提供的 `List<PartitionIdentifer>` 中返回的顺序获取。当节点尝试获取分区时，Data Prepper 执行以下步骤：

1. Data Prepper 查询 `ASSIGNED` 分区以检查是否有任何 `ASSIGNED` 分区的分区所有者已过期。这旨在优先处理在处理过程中节点崩溃的分区，这可以允许使用可能时间敏感的分区状态。
2. 查询 `ASSIGNED` 分区后，Data Prepper 查询 `CLOSED` 分区以确定是否有任何分区的 `reOpenAt` 时间戳已到达。
3. 如果没有可用的 `ASSIGNED` 或 `CLOSED` 分区，则 Data Prepper 查询 `UNASSIGNED` 分区，直到其中一个分区被 `ASSIGNED`。

如果此流程发生且节点未获取任何分区，则 `SourceCoordinator` 的 `getNextPartition` 方法中提供的分区供应函数将创建新分区。供应函数完成后，Data Prepper 再次查询 `ASSIGNED`、`CLOSED` 和 `UNASSIGNED` 的分区。

## 全局状态

传递给 `getNextPartition` 方法的任何函数都会创建具有 `Map<String, Object>` 全局状态的新分区。此状态在集群中的所有节点之间共享，并且一次只由单个节点运行，由源确定。

## 配置

下表提供 `source_coordination` 的可选配置值。

| 值 | 类型 | 描述 |
| :--- | :--- | :--- |
| `partition_prefix` | 字符串 | 用于区分共享同一分布式存储的 Data Prepper 集群的 `sourceIdentifier` 前缀。 |
| `store` | 对象  | 包含要使用的存储配置的对象，其中键是存储的名称，如 `in_memory` 或 `dynamodb`，值是该存储类型上可用的任何配置。 |

### 支持的存储
截至 Data Prepper 2.4，仅支持 `in_memory` 和 `dynamodb` 存储：

- 当 `data-prepper-config.yaml` 文件中未配置 `source_coordination` 设置时，`in_memory` 存储是默认值，应仅用于单节点配置。
- `dynamodb` 存储用于多节点 Data Prepper 环境。`dynamodb` 存储可以在需要使用源协调的一个或多个 Data Prepper 集群之间共享。

#### DynamoDB 存储

Data Prepper 将在启动时尝试创建 `dynamodb` 表，除非 `skip_table_creation` 标志配置为 `true`。可选地，你可以在表上配置[生存时间](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) (`ttl`)，这会导致存储随时间清理项。某些源依赖源协调进行数据去重，因此请确保为管道持续时间配置足够大的 `ttl`。

如果表上未配置 `ttl`，则必须手动清理表中不再需要的任何项。

以下显示了 Data Prepper 创建表、启用 `ttl` 和与表交互所需的完整权限集：

```json
{
  "Sid": "ReadWriteSourceCoordinationDynamoStore",
  "Effect": "Allow",
  "Action": [
    "dynamodb:DescribeTimeToLive",
    "dynamodb:UpdateTimeToLive",
    "dynamodb:DescribeTable",
    "dynamodb:CreateTable",
    "dynamodb:GetItem",
    "dynamodb:PutItem",
    "dynamodb:Query"
  ],
  "Resource": [
    "arn:aws:dynamodb:${REGION}:${AWS_ACCOUNT_ID}:table/${TABLE_NAME}",
    "arn:aws:dynamodb:${REGION}:${AWS_ACCOUNT_ID}:table/${TABLE_NAME}/index/source-status"
  ]
}
```


| 值 | 是否必需 | 类型 | 描述 |
| :--- | :--- | :--- | :--- | 
| `table_name` | 是 | 字符串  | 用于源协调的表的名称。 |
| `region` | 是 | 字符串 | DynamoDB 表的区域。 |
| `sts_role_arn` | 否  | 字符串  |  包含表权限的 `sts` 角色。未提供时使用默认凭证。 |
| `sts_external_id` | 否 | 字符串  | 在假设 `sts_role_arn` 的 API 调用中使用的外部 ID。 |
| `skip_table_creation` | 否 | 布尔值  | 如果在使用现有存储时设置为 `true`，则跳过创建存储的尝试。默认为 `false`。 |
| `provisioned_write_capacity_units` | 否 | 整数 |  要在表上配置的写入容量单位数。默认为 `10`。 |
| `provisioned_read_capacity_units`  | 否 | 整数 | 要在表上配置的读取容量单位数。默认为 `10`。 |
| `ttl` | 持续时间 | 可选。表中项的 TTL 持续时间。当对项进行更新时，TTL 会延长此持续时间。默认为不在表上使用 TTL。 |
  
以下示例显示了 `dynamodb` 存储：

```yaml
source_coordination:
  store:
     dynamodb:
       table_name: "DataPrepperSourceCoordinationStore"
       region: "us-east-1"
       sts_role_arn: "arn:aws:iam::##########:role/SourceCoordinationTableRole"
       ttl: "P7D"
       skip_table_creation: true
```

#### 内存存储（默认）

以下示例显示了 `in_memory` 存储，最适合与单节点集群一起使用：


```yaml
source_coordination:
  store:
    in_memory:
```


## 指标

源协调指标根据配置的源而有不同的解释。源协调指标的格式为 `<sub-pipeline-name>_source_coordinator_<metric-name>`。你可以使用子管道名称来识别这些指标的源，因为每个子管道对于每个源都是唯一的。

### 进度指标

以下是与分区进度相关的指标：

* `partitionsCreatedCount`：已创建的分区项数。对于 S3 扫描，这是已为其创建分区的对象数。
* `partitionsCompleted`：已完全处理并标记为 `COMPLETED` 的分区数。对于 S3 扫描，这是已处理的对象数。
* `noPartitionsAcquired`：节点尝试获取要执行工作的分区但在存储中未找到可用分区的次数。使用此指标来指示源中不再有数据传入。
* `partitionsAcquired`：已被节点获取以执行工作的分区数。在非错误场景中，这应该等于创建的分区数。
* `partitionsClosed`：已标记为 `CLOSED` 的分区数。这仅适用于使用 CLOSED 功能的源。

以下是与分区错误相关的指标：

* `partitionNotFoundErrors`：指示由节点主动拥有的分区项在存储中没有对应项。这只应在表中的项被手动删除时发生。
* `partitionNotOwnedErrors`：指示拥有分区的节点由于分区所有权超时过期而失去所有权。除非源能够使用 `saveState` 检查点分区，否则此错误会导致重复项处理。
* `partitionUpdateErrors`：当此分区项的存储更新失败时收到的错误数。以 `saveState`、`close` 或 `complete` 为前缀以指示哪个更新操作失败。
