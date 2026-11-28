---
layout: default
title: 重新索引文档
parent: 文档 API
nav_order: 60
redirect_from: 
  - /opensearch/reindex-data/
  - /opensearch/rest-api/document-apis/reindex/
---

# 重新索引文档
**1.0 版本引入**
{: .label .label-purple}

重新索引文档 API 操作允许你将全部或部分数据从源索引复制到目标索引。

## 示例

```json
POST /_reindex
{
   "source":{
      "index":"my-source-index"
   },
   "dest":{
      "index":"my-destination-index"
   }
}
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
POST /_reindex
```

## URL 参数

所有 URL 参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
refresh | 布尔值 | 如果为 true，OpenSearch 刷新分片以使重新索引操作可用于搜索结果。有效选项为 `true`、`false` 和 `wait_for`，它告诉 OpenSearch 在执行操作之前等待刷新。默认为 `false`。
timeout | 时间 | 等待集群响应的时间。默认为 `30s`。
wait_for_active_shards | 字符串 | 在 OpenSearch 处理重新索引请求之前必须可用的活动分片数。默认为 1（仅主分片）。设置为 `all` 或正整数。大于 1 的值需要副本。例如，如果你指定值为 3，则索引必须在两个额外节点上分布有两个副本才能使操作成功。
wait_for_completion | 布尔值 | 等待匹配的任务完成。默认为 `false`。
requests_per_second | 整数 | 指定请求的每秒子请求节流。默认为 -1，表示无节流。
require_alias | 布尔值 | 目标索引是否必须是索引别名。默认为 false。
scroll | 时间 | 保持搜索上下文打开多长时间。默认为 `5m`。
slices | 整数 | OpenSearch 应将此任务分成多少子任务。默认为 1，表示 OpenSearch 不应分割此任务。将此参数设置为 `auto` 表示 OpenSearch 应自动决定将任务分成多少切片。
max_docs | 整数 | 按查询更新操作最多应处理多少文档。默认为所有文档。

## 请求正文

你的请求正文必须包含源索引和目标索引的名称。所有其他字段都是可选的。

字段 | 描述
:--- | :---
conflicts | 指示如果按查询删除操作遇到版本冲突，OpenSearch 应该怎么做。有效选项为 `abort` 和 `proceed`。默认为 abort。
source | 要包含的源索引信息。有效字段为 `index`、`max_docs`、`query`、`remote`、`size`、`slice` 和 `_source`。
index | 要从中复制数据的源索引名称。
max_docs | 要重新索引的最大文档数。
query | 用于重新索引操作的搜索查询。
remote | 要从中复制数据的远程 OpenSearch 集群信息。有效字段为 `host`、`username`、`password`、`socket_timeout` 和 `connect_timeout`。
host | 要从中复制数据的 OpenSearch 集群的主机 URL。
username | 用于与远程集群进行身份验证的用户名。
password | 用于与远程集群进行身份验证的密码。
socket_timeout | 套接字读取的等待时间。默认为 30s。
connect_timeout | 远程连接超时的等待时间。默认为 30s。
size | 要重新索引的文档数。
slice | 是手动还是自动切片重新索引操作以使其并行执行。将此字段设置为 `auto` 允许 OpenSearch 控制要使用的切片数，即每个分片一个切片，最多 20 个。如果有多个源，使用的切片数基于分片数最少的索引或后备索引。
_source | 是否重新索引源字段。指定要重新索引的字段列表或 true 以重新索引所有字段。默认为 true。
id | 与手动切片关联的 ID。
max | 最大切片数。
dest | 有关目标索引的信息。有效值为 `index`、`version_type` 和 `op_type`。
index | 目标索引的名称。
version_type | 索引操作的版本类型。有效值为 `internal`、`external`、`external_gt`（如果指定的版本号大于文档的当前版本，则检索文档）和 `external_gte`（如果指定的版本号大于或等于文档的当前版本，则检索文档）。
op_type | 是否复制目标索引中缺失的文档。有效值为 `create`（忽略源索引中具有相同 ID 的文档）和 `index`（从源索引复制所有内容）。
script | OpenSearch 在重新索引操作期间用于对数据应用转换的脚本。
source | OpenSearch 运行的实际脚本。
lang | 脚本语言。有效选项为 `painless`、`expression`、`mustache` 和 `java`。

## 响应
```json
{
    "took": 28829,
    "timed_out": false,
    "total": 111396,
    "updated": 0,
    "created": 111396,
    "deleted": 0,
    "batches": 112,
    "version_conflicts": 0,
    "noops": 0,
    "retries": {
        "bulk": 0,
        "search": 0
    },
    "throttled_millis": 0,
    "requests_per_second": -1.0,
    "throttled_until_millis": 0,
    "failures": []
}
```

## 响应正文字段

字段 | 描述
:--- | :---
took | 操作耗时（以毫秒为单位）。
timed_out | 操作是否超时。
total | 已处理的文档总数。
updated | 在目标索引中更新的文档数。
created | 在目标索引中创建的文档数。
deleted | 已删除的文档数。
batches | 滚动响应数。
version_conflicts | 版本冲突数。
noops | OpenSearch 在操作期间忽略的文档数。
retries | 批量和搜索重试请求数。
throttled_millis | 请求期间的节流毫秒数。
requests_per_second | 操作期间每秒执行的请求数。
throttled_until_millis | OpenSearch 执行下一个节流请求之前的时间量。
failures | 操作期间发生的任何失败。
