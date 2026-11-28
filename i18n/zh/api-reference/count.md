---
layout: default
title: 计数
nav_order: 21
redirect_from:
 - /opensearch/rest-api/count/
---

# 计数
**1.0 版本引入**
{: .label .label-purple }

计数 API 让你可以快速访问与查询匹配的文档数量。
你也可以使用它来检查索引、数据流或集群的文档计数。

## 示例

要查看与查询匹配的文档数量：

```json
GET opensearch_dashboards_sample_data_logs/_count
{
  "query": {
    "term": {
      "response": "200"
    }
  }
}
```
{% include copy-curl.html %}

以下对搜索 API 的调用会产生等效的结果：

```json
GET opensearch_dashboards_sample_data_logs/_search
{
  "query": {
    "term": {
      "response": "200"
    }
  },
  "size": 0,
  "track_total_hits": true
}
```
{% include copy-curl.html %}

要查看索引中的文档数量：

```json
GET opensearch_dashboards_sample_data_logs/_count
```
{% include copy-curl.html %}

要检查[数据流]({{site.url}}{{site.baseurl}}/opensearch/data-streams/)中的文档数量，请将索引名称替换为数据流名称。

要查看集群中的文档数量：

```json
GET _count
```
{% include copy-curl.html %}

或者，你可以使用 [cat indexes]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-indices/) 和 [cat count]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-count/) API 来查看每个索引或数据流的文档数量。
{: .note }


## 路径和 HTTP 方法

```
GET <target>/_count/<id>
POST <target>/_count/<id>
```


## URL 参数

所有计数参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
`allow_no_indices` | 布尔值 | 如果为 false，当任何通配符表达式或索引别名指向任何已关闭或缺失的索引时，请求将返回错误。默认为 false。
`analyzer` | 字符串 | 在查询字符串中使用的分析器。
`analyze_wildcard` | 布尔值 | 指定是否分析通配符和前缀查询。默认为 false。
`default_operator` | 字符串 | 指示字符串查询的默认运算符应该是 AND 还是 OR。默认为 OR。
`df` | 字符串 | 在查询字符串中未提供字段前缀时的默认字段。
`expand_wildcards` | 字符串 | 指定通配符表达式可以匹配的索引类型。支持逗号分隔的值。有效值为 `all`（匹配任何索引）、`open`（匹配打开的非隐藏索引）、`closed`（匹配已关闭的非隐藏索引）、`hidden`（匹配隐藏索引）和 `none`（拒绝通配符表达式）。默认为 `open`。
`ignore_unavailable` | 布尔值 | 指定是否在响应中包含缺失或已关闭的索引。默认为 false。
`lenient` | 布尔值 | 指定如果查询有格式错误（例如，查询文本字段的整数），OpenSearch 是否应接受请求。默认为 false。
`min_score` | 浮点数 | 仅在结果中包含 `_score` 值最小的文档。
`routing` | 字符串 | 用于将操作路由到特定分片的值。
`preference` | 字符串 | 指定 OpenSearch 应在哪个分片或节点上执行计数操作。
`terminate_after` | 整数 | OpenSearch 在终止请求之前应处理的最大文档数。

## 响应

```json
{
  "count" : 14074,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  }
}
```
