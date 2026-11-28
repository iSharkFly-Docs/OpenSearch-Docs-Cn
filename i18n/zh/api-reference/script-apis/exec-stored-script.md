---
layout: default
title: 执行 Painless 存储脚本
parent: 脚本 API
nav_order: 2
---

# 执行 Painless 存储脚本
**1.0 版本引入**
{: .label .label-purple }

运行用 Painless 语言编写的存储脚本。

OpenSearch 提供多种运行脚本的方式；以下部分展示如何通过在 `GET <index>/_search` 请求的请求正文中传递脚本信息来运行脚本。

## 请求字段

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| query | 对象 | 指定要处理的文档的过滤器。 |
| script_fields | 对象 | 要包含在输出中的字段。 | 
| script | 对象 | 为字段生成值的脚本 ID。 |

#### 示例请求

以下请求运行在[创建或更新存储脚本]({{site.url}}{{site.baseurl}}/api-reference/script-apis/create-stored-script/)中创建的存储脚本。该脚本对每本书的评分求和并在输出的 `total_ratings` 字段中显示总和。

* 脚本的目标是 `books` 索引。

* `"match_all": {}` 属性值是一个空对象，表示处理索引中的每个文档。

* `total_ratings` 字段值是 `my-first-script` 执行的结果。请参阅[创建或更新存储脚本]({{site.url}}{{site.baseurl}}/api-reference/script-apis/create-stored-script/)。

````json
GET books/_search
{
   "query": {
    "match_all": {}
  },
  "script_fields": {
    "total_ratings": {
      "script": {
        "id": "my-first-script" 
      }
    }
  }
}
````
{% include copy-curl.html %}

#### 示例响应

`GET books/_search` 请求返回以下字段：

````json
{
  "took" : 2,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 3,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "books",
        "_id" : "1",
        "_score" : 1.0,
        "fields" : {
          "total_ratings" : [
            12
          ]
        }
      },
      {
        "_index" : "books",
        "_id" : "2",
        "_score" : 1.0,
        "fields" : {
          "total_ratings" : [
            15
          ]
        }
      },
      {
        "_index" : "books",
        "_id" : "3",
        "_score" : 1.0,
        "fields" : {
          "total_ratings" : [
            8
          ]
        }
      }
    ]
  }
}
````

## 响应字段

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| took | 整数 | 操作耗时（以毫秒为单位）。 |
| timed_out | 布尔值 | 操作是否超时。 |
| _shards | 对象 | 处理的分片总数以及成功、跳过和未处理的分片总数。 |
| hits | 对象 | 包含有关已处理文档的高级信息和 `hits` 对象数组。请参阅 [Hits 对象](#hits-对象)。 | 

#### Hits 对象

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| total | 对象 | 处理的文档总数及其与 `match` 请求字段的关系。 |
| max_score | 双精度 | 所有命中返回的最高相关性分数。 |
| hits | 数组 | 有关处理的每个文档的信息。请参阅[文档对象](#文档对象)。 |

#### 文档对象

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| _index | 字符串 | 包含文档的索引。 |
| _id | 字符串 | 文档 ID。 |
| _score | 浮点数 | 文档的相关性分数。 |
| fields | 对象 | 从脚本返回的字段及其值。 |

## 使用参数运行 Painless 存储脚本

要在每次运行查询时向脚本传递不同的参数，请在 `script_fields` 中定义 `params`。

#### 示例

以下请求运行在[创建或更新存储脚本]({{site.url}}{{site.baseurl}}/api-reference/script-apis/create-stored-script/)中创建的存储脚本。该脚本对每本书的评分求和，将求和值乘以 `multiplier` 参数，并在输出中显示结果。

* 脚本的目标是 `books` 索引。

* `"match_all": {}` 属性值是一个空对象，表示它处理索引中的每个文档。

* `total_ratings` 字段值是 `multiplier-script` 执行的结果。请参阅[创建或更新带参数的存储脚本]({{site.url}}{{site.baseurl}}/api-reference/script-apis/create-stored-script/)。

* `params` 字段中的 `"multiplier": 2` 是传递给存储脚本 `multiplier-script` 的变量：

```json
GET books/_search
{
   "query": {
    "match_all": {}
  },
  "script_fields": {
    "total_ratings": {
      "script": {
        "id": "multiplier-script", 
        "params": {
          "multiplier": 2
        }        
      }
    }
  }
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "took" : 12,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 3,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "books",
        "_id" : "3",
        "_score" : 1.0,
        "fields" : {
          "total_ratings" : [
            16
          ]
        }
      },
      {
        "_index" : "books",
        "_id" : "2",
        "_score" : 1.0,
        "fields" : {
          "total_ratings" : [
            30
          ]
        }
      },
      {
        "_index" : "books",
        "_id" : "1",
        "_score" : 1.0,
        "fields" : {
          "total_ratings" : [
            24
          ]
        }
      }
    ]
  }
}
```

**使用 Painless 存储脚本排序结果
你可以使用 Painless 存储脚本对结果进行排序。**

#### 示例请求

```json
GET books/_search
{
   "query": {
    "match_all": {}
  },
  "script_fields": {
    "total_ratings": {
      "script": {
        "id": "multiplier-script",
        "params": {
          "multiplier": 2
        }
      }
    }
  },
  "sort": {
    "_script": {
       "type": "number",
       "script": {
         "id": "multiplier-script",
         "params": {
           "multiplier": 2
          }
       },
       "order": "desc"
    }
  }
}
```

#### 示例响应

```json
{
  "took" : 90,
  "timed_out" : false,
  "_shards" : {
    "total" : 5,
    "successful" : 5,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 3,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [
      {
        "_index" : "books",
        "_id" : "2",
        "_score" : null,
        "fields" : {
          "total_ratings" : [
            30
          ]
        },
        "sort" : [
          30.0
        ]
      },
      {
        "_index" : "books",
        "_id" : "1",
        "_score" : null,
        "fields" : {
          "total_ratings" : [
            24
          ]
        },
        "sort" : [
          24.0
        ]
      },
      {
        "_index" : "books",
        "_id" : "3",
        "_score" : null,
        "fields" : {
          "total_ratings" : [
            16
          ]
        },
        "sort" : [
          16.0
        ]
      }
    ]
  }
}
```
