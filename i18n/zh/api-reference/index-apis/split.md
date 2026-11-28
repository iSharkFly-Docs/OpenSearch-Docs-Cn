---
layout: default
title: 拆分索引
parent: 索引 API
nav_order: 70
redirect_from:
  - /opensearch/rest-api/index-apis/split/
---

# 拆分索引
**1.0 版本引入**
{: .label .label-purple }

拆分索引 API 操作将现有只读索引拆分为新索引，将每个主分片切分为新索引中一定数量的主分片。

## 示例

```json
PUT /sample-index1/_split/split-index1
{
  "settings": {
    "index": {
      "number_of_shards": 4,
      "number_of_replicas": 2
    }
  },
  "aliases": {
    "sample-alias1": {}
  }
}
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
POST /<source-index>/_split/<target-index>
PUT /<source-index>/_split/<target-index>
```

## 索引命名限制

OpenSearch 索引具有以下命名限制：

- 所有字母必须小写。
- 索引名称不能以下划线（`_`）或连字符（`-`）开头。
- 索引名称不能包含空格、逗号或以下字符：

  `:`、`"`、`*`、`+`、`/`、`\`、`|`、`?`、`#`、`>` 或 `<`

## URL 参数

你的请求必须包含源索引和目标索引。所有拆分索引参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
&lt;source-index&gt; | 字符串 | 要拆分的源索引。
&lt;target-index&gt; | 字符串 | 要创建的索引。
wait_for_active_shards | 字符串 | OpenSearch 处理请求之前必须可用的活动分片数。默认为 1（仅主分片）。设置为 all 或正整数。大于 1 的值需要副本。例如，如果你指定值为 3，则索引必须在两个额外节点上分布有两个副本才能使操作成功。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间。默认为 `30s`。
timeout | 时间 | 等待请求返回的时间。默认为 `30s`。
wait_for_completion | 布尔值 | 设置为 `false` 时，请求立即返回而不是在操作完成后返回。要监控操作状态，请使用[任务 API]({{site.url}}{{site.baseurl}}/api-reference/tasks/)和请求返回的任务 ID。默认为 `true`。
task_execution_timeout | 时间 | 显式任务执行超时。仅在 wait_for_completion 设置为 `false` 时有用。默认为 `1h`。

## 请求正文

拆分索引 API 操作创建新的目标索引，因此你可以指定要应用于目标索引的任何[索引设置]({{site.url}}{{site.baseurl}}/im-plugin/index-settings/)和[别名]({{site.url}}{{site.baseurl}}/opensearch/index-alias/)。

## 响应

```json
{
    "acknowledged": true,
    "shards_acknowledged": true,
    "index": "split-index1"
}
```

## 索引编解码器注意事项

有关索引编解码器注意事项，请参阅[索引编解码器]({{site.url}}{{site.baseurl}}/im-plugin/index-codecs/#splits-and-shrinks)。
