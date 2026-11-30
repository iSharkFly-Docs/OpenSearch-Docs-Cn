---
layout: default
title: UBI 查询 DSL 查询示例
parent: 用户行为洞察
grand_parent: 优化搜索质量
has_children: false
nav_order: 15
---

# UBI 查询 DSL 查询示例

您可以使用 OpenSearch 搜索查询语言 [查询 DSL]({{site.url}}{{site.baseurl}}/opensearch/query-dsl/) 来编写用户行为洞察（UBI）查询。以下示例返回每个 `action_name` 事件发生的次数。
有关更广泛的分析查询，请参阅 [UBI SQL 查询示例]({{site.url}}{{site.baseurl}}/search-plugins/ubi/sql-queries/)。
#### 示例请求
```json
GET ubi_events/_search
{
  "size":0, 
  "aggs":{ 
    "event_types":{
      "terms": {
        "field":"action_name", 
        "size":10
      }
    }
  }
}
```
{% include copy.html %}

#### 示例响应

```json
{
  "took": 1,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 10000,
      "relation": "gte"
    },
    "max_score": null,
    "hits": []
  },
  "aggregations": {
    "event_types": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
        {
          "key": "brand_filter",
          "doc_count": 3084
        },
        {
          "key": "product_hover",
          "doc_count": 3068
        },
        {
          "key": "button_click",
          "doc_count": 3054
        },
        {
          "key": "product_sort",
          "doc_count": 3012
        },
        {
          "key": "on_search",
          "doc_count": 3010
        },
        {
          "key": "type_filter",
          "doc_count": 2925
        },
        {
          "key": "login",
          "doc_count": 2433
        },
        {
          "key": "logout",
          "doc_count": 1447
        },
        {
          "key": "new_user_entry",
          "doc_count": 207
        }
      ]
    }
  }
}
```
{% include copy.html %}

您可以在 OpenSearch Dashboards [开发工具]({{site.url}}{{site.baseurl}}/dashboards/dev-tools/index/)控制台中运行上述查询。
