---
layout: default
title: CAT 段复制
parent: CAT API
nav_order: 53
has_children: false
---

# CAT 段复制
**2.7 版本引入**
{: .label .label-purple }

CAT 段复制操作返回有关每个副本分片上活动和上次完成的[段复制]({{site.url}}{{site.baseurl}}/opensearch/segment-replication/index)事件的信息，包括相关的分片级别指标。这些指标提供有关副本落后主分片多远的信息。

仅对启用了段复制的索引调用 CAT 段复制 API。
{: .note}

## 路径和 HTTP 方法

```json
GET /_cat/segment_replication
GET /_cat/segment_replication/<index>
```

## 路径参数

下表列出了可用的可选路径参数。

参数 | 类型 | 描述
:--- | :--- | :---
`index` | 字符串 | 索引名称，或用于过滤结果的索引名称的逗号分隔列表或通配符表达式。如果未提供此参数，响应将包含有关集群中所有索引的信息。

## 查询参数

CAT 段复制 API 操作支持以下可选查询参数。

参数 | 数据类型 | 描述
:--- |:----------- | :---
`active_only` | 布尔值 | 如果为 `true`，响应仅包含活动的段复制。默认为 `false`。
[`detailed`](#其他详细响应指标) | 字符串 | 如果为 `true`，响应包含段复制事件每个阶段的其他指标。默认为 `false`。
`shards` | 字符串 | 要显示的分片的逗号分隔列表。
`bytes` | 字节单位 | 用于显示字节大小值的[单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。
`format` | 字符串 | HTTP accept 标头的简短版本。有效值包括 `JSON` 和 `YAML`。
`h` | 字符串 | 要显示的列名的逗号分隔列表。
`help` | 布尔值 | 如果为 `true`，响应包含帮助信息。默认为 `false`。
`time` | 时间单位 | 用于显示时间值的[单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。
`v` | 布尔值 | 如果为 `true`，响应包含列标题。默认为 `false`。
`s` | 字符串 | 指定对结果进行排序。例如，`s=shardId:desc` 按 shardId 降序排序。

## 示例

以下示例说明了各种段复制响应。

#### 示例 1：没有活动的段复制事件

以下查询请求所有索引的段复制指标及列标题：

```json
GET /_cat/segment_replication?v=true
```
{% include copy-curl.html %}

响应包含上述请求的指标：

```bash
shardId target_node target_host checkpoints_behind bytes_behind current_lag last_completed_lag rejected_requests
[index-1][0] runTask-1 127.0.0.1 0 0b 0s 7ms 0
```

#### 示例 2：指定分片 ID

以下查询请求索引 `index1` 和 `index2` 中 ID 为 `0` 的分片的段复制指标及列标题：

```json
GET /_cat/segment_replication/index1,index2?v=true&shards=0
```
{% include copy-curl.html %}

响应包含上述请求的指标。列标题对应于指标名称：

```bash
shardId target_node target_host checkpoints_behind bytes_behind current_lag last_completed_lag rejected_requests
[index-1][0] runTask-1 127.0.0.1 0 0b 0s 3ms 0
[index-2][0] runTask-1 127.0.0.1 0 0b 0s 5ms 0
```

#### 示例 3：详细响应

以下查询请求所有索引的详细段复制指标及列标题：

```json
GET /_cat/segment_replication?v=true&detailed=true
```
{% include copy-curl.html %}

响应包含有关段复制事件的文件和阶段的其他指标：

```bash
shardId target_node target_host checkpoints_behind bytes_behind current_lag last_completed_lag rejected_requests stage time files_fetched files_percent bytes_fetched bytes_percent start_time stop_time files files_total bytes bytes_total replicating_stage_time_taken get_checkpoint_info_stage_time_taken file_diff_stage_time_taken get_files_stage_time_taken finalize_replication_stage_time_taken
[index-1][0] runTask-1 127.0.0.1 0 0b 0s 3ms 0 done 10ms 6 100.0% 4753 100.0% 2023-03-16T13:46:16.802Z 2023-03-16T13:46:16.812Z 6 6 4.6kb 4.6kb 0s 2ms 0s 3ms 3ms
[index-2][0] runTask-1 127.0.0.1 0 0b 0s 5ms 0 done 7ms 3 100.0% 3664 100.0% 2023-03-16T13:53:33.466Z 2023-03-16T13:53:33.474Z 3 3 3.5kb 3.5kb 0s 1ms 0s 2ms 2ms
```

#### 示例 4：对结果进行排序

以下查询请求所有索引的段复制指标及列标题，按分片 ID 降序排序：

```json
GET /_cat/segment_replication?v&s=shardId:desc
```
{% include copy-curl.html %}

响应包含排序后的结果：

```bash
shardId    target_node  target_host checkpoints_behind bytes_behind current_lag last_completed_lag rejected_requests
[test6][1] runTask-2   127.0.0.1   0                  0b           0s          5ms                0
[test6][0] runTask-2   127.0.0.1   0                  0b           0s          4ms                0
```

#### 示例 5：使用指标别名

在请求中，你可以使用指标的完整名称或其别名之一。以下查询与上一个查询相同，但使用别名 `s` 而不是 `shardID` 进行排序：

```json
GET /_cat/segment_replication?v&s=s:desc
```
{% include copy-curl.html %}

## 响应指标

下表列出了所有请求返回的响应指标。在查询参数中引用指标时，你可以提供指标的完整名称或其任何别名，如前面的[示例](#示例-5使用指标别名)所示。

指标 | 别名 | 描述
:--- | :--- | :---
`shardId` | `s` | 特定分片的 ID。
`target_host` | `thost` | 目标主机 IP 地址。
`target_node` | `tnode` | 目标节点名称。
`checkpoints_behind` | `cpb` | 副本分片落后主分片的检查点数。
`bytes_behind` | `bb` | 副本分片落后主分片的字节数。
`current_lag` | `clag` | 等待副本分片赶上主分片所经过的时间。
`last_completed_lag` | `lcl` | 副本分片赶上最新主分片刷新所花费的时间。
`rejected_requests` | `rr` | 复制组被拒绝的请求数。

### 其他详细响应指标

下表列出了当 `detailed` 设置为 `true` 时返回的其他响应字段。

指标 | 别名 | 描述
:--- |:--- |:---
`stage` | `st` | 段复制事件的当前阶段。
`time` | `t`, `ti` | 段复制事件完成所花费的时间量，以毫秒为单位。
`files_fetched` | `ff` | 段复制事件到目前为止获取的文件数。
`files_percent` | `fp` | 段复制事件到目前为止获取的文件百分比。
`bytes_fetched` | `bf` | 段复制事件到目前为止获取的字节数。
`bytes_percent` | `bp` | 段复制事件到目前为止获取的字节数百分比。
`start_time` | `start` | 段复制开始时间。
`stop_time` | `stop` | 段复制停止时间。
`files` | `f` | 段复制事件需要获取的文件数。
`files_total` | `tf` | 此恢复中包含的文件总数，包括重用和恢复的文件。
`bytes` | `b` | 段复制事件需要获取的字节数。
`bytes_total` | `tb` | 分片中的总字节数。
`replicating_stage_time_taken` | `rstt` | 段复制事件的 `replicating` 阶段完成所花费的时间量。
`get_checkpoint_info_stage_time_taken` | `gcistt` | 段复制事件的 `get checkpoint info` 阶段完成所花费的时间量。
`file_diff_stage_time_taken` | `fdstt` | 段复制事件的 `file diff` 阶段完成所花费的时间量。
`get_files_stage_time_taken` | `gfstt` | 段复制事件的 `get files` 阶段完成所花费的时间量。
`finalize_replication_stage_time_taken` | `frstt` | 段复制事件的 `finalize replication` 阶段完成所花费的时间量。
