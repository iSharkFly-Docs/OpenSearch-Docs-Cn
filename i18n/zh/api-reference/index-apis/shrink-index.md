---
layout: default
title: 收缩索引
parent: 索引 API
nav_order: 65
redirect_from:
  - /opensearch/rest-api/index-apis/shrink-index/
---

# 收缩索引
**1.0 版本引入**
{: .label .label-purple }

收缩索引 API 操作将现有索引中的所有数据移动到具有更少主分片的新索引中。

## 示例

```json
POST /my-old-index/_shrink/my-new-index
{
  "settings": {
    "index.number_of_replicas": 4,
    "index.number_of_shards": 3
  },
  "aliases":{
    "new-index-alias": {}
  }
}
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
POST /<index-name>/_shrink/<target-index>
PUT /<index-name>/_shrink/<target-index>
```

使用此操作创建新索引时，请记住 OpenSearch 索引具有以下命名限制：

- 所有字母必须小写。
- 索引名称不能以下划线（`_`）或连字符（`-`）开头。
- 索引名称不能包含空格、逗号或以下字符：

  `:`、`"`、`*`、`+`、`/`、`\`、`|`、`?`、`#`、`>` 或 `<`

## URL 参数

收缩索引 API 操作要求你指定源索引和目标索引。所有其他参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
&lt;index-name&gt; | 字符串 | 要收缩的索引。
&lt;target-index&gt; | 字符串 | 要将源索引收缩到的目标索引。
wait_for_active_shards | 字符串 | 指定 OpenSearch 处理请求之前必须可用的活动分片数。默认为 1（仅主分片）。设置为 all 或正整数。大于 1 的值需要副本。例如，如果你指定值为 3，则索引必须在两个额外节点上分布有两个副本才能使请求成功。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间。默认为 `30s`。
timeout | 时间 | 等待请求返回响应的时间。默认为 `30s`。
wait_for_completion | 布尔值 | 设置为 `false` 时，请求立即返回而不是在操作完成后返回。要监控操作状态，请使用[任务 API]({{site.url}}{{site.baseurl}}/api-reference/tasks/)和请求返回的任务 ID。默认为 `true`。
task_execution_timeout | 时间 | 显式任务执行超时。仅在 wait_for_completion 设置为 `false` 时有用。默认为 `1h`。

## 请求正文

你可以使用请求正文为目标索引配置一些索引设置。所有字段都是可选的。

字段 | 类型 | 描述
:--- | :--- | :---
alias | 对象 | 设置目标索引的别名。可以包含字段 `filter`、`index_routing`、`is_hidden`、`is_write_index`、`routing` 或 `search_routing`。请参阅[索引别名]({{site.url}}{{site.baseurl}}/api-reference/alias/#request-body)。
settings | 对象 | 可应用于目标索引的索引设置。请参阅[索引设置]({{site.url}}{{site.baseurl}}/im-plugin/index-settings/)。
[max_shard_size](#max_shard_size-参数) | 字节 | 指定目标索引中主分片的最大大小。由于 `max_shard_size` 与 `index.number_of_shards` 设置冲突，你不能同时设置两者。

### `max_shard_size` 参数

`max_shard_size` 参数指定目标索引中主分片的最大大小。OpenSearch 使用 `max_shard_size` 和源索引中所有主分片的总存储来计算目标索引中主分片的数量及其大小。

目标索引的主分片数是源索引主分片数的最小因子，使得分片大小不超过 `max_shard_size`。例如，如果源索引有 8 个主分片，它们占用总共 400 GB 的存储，且 `max_shard_size` 等于 150 GB，OpenSearch 使用以下算法计算目标索引中的主分片数：

1. 将最小主分片数计算为 400/150，四舍五入到最接近的整数。最小主分片数为 3。
1. 将主分片数计算为大于 3 的 8 的最小因子。主分片数为 4。

目标索引的最大主分片数等于源索引中的主分片数，因为收缩操作用于减少主分片数。例如，考虑一个具有 5 个主分片、占用总共 600 GB 存储的源索引。如果 `max_shard_size` 是 100 GB，最小主分片数是 600/100，即 6。但是，由于源索引中的主分片数小于 6，目标索引中的主分片数设置为 5。

目标索引的最小主分片数为 1。
{: .note}

## 索引编解码器注意事项

有关索引编解码器注意事项，请参阅[索引编解码器]({{site.url}}{{site.baseurl}}/im-plugin/index-codecs/#splits-and-shrinks)。
