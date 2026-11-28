---
layout: default
title: 打开索引
parent: 索引 API
nav_order: 55
redirect_from:
  - /opensearch/rest-api/index-apis/open-index/
---

# 打开索引
**1.0 版本引入**
{: .label .label-purple }

打开索引 API 操作打开已关闭的索引，让你可以向索引添加数据或搜索索引中的数据。

## 示例

```json
POST /sample-index/_open
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
POST /<index-name>/_open
```

## URL 参数

所有参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
&lt;index-name&gt; | 字符串 | 要打开的索引。可以是多个索引名称的逗号分隔列表。使用 `_all` 或 * 打开所有索引。
allow_no_indices | 布尔值 | 是否忽略不匹配任何索引的通配符。默认为 true。
expand_wildcards | 字符串 | 将通配符表达式扩展到不同的索引。用逗号组合多个值。可用值为 all（匹配所有索引）、open（匹配打开的索引）、closed（匹配关闭的索引）、hidden（匹配隐藏索引）和 none（不接受通配符表达式）。默认为 open。
ignore_unavailable | 布尔值 | 如果为 true，OpenSearch 不搜索缺失或关闭的索引。默认为 false。
wait_for_active_shards | 字符串 | 指定 OpenSearch 处理请求之前必须可用的活动分片数。默认为 1（仅主分片）。设置为 all 或正整数。大于 1 的值需要副本。例如，如果你指定值为 3，则索引必须在两个额外节点上分布有两个副本才能使请求成功。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间。默认为 `30s`。
timeout | 时间 | 等待集群响应的时间。默认为 `30s`。
wait_for_completion | 布尔值 | 设置为 `false` 时，请求立即返回而不是在操作完成后返回。要监控操作状态，请使用[任务 API]({{site.url}}{{site.baseurl}}/api-reference/tasks/)和请求返回的任务 ID。默认为 `true`。
task_execution_timeout | 时间 | 显式任务执行超时。仅在 wait_for_completion 设置为 `false` 时有用。默认为 `1h`。


## 响应
```json
{
  "acknowledged": true,
  "shards_acknowledged": true
}
```
