---
layout: default
title: 获取存储脚本上下文
parent: 脚本 API
nav_order: 5
---

# 获取存储脚本上下文
**1.0 版本引入**
{: .label .label-purple }

检索存储脚本的所有上下文。

#### 示例请求

````json
GET _script_context
````
{% include copy-curl.html %}

#### 示例响应

`GET _script_context` 请求返回以下字段：

````json
{
  "contexts" : [
    {
      "name" : "aggregation_selector",
      "methods" : [
        {
          "name" : "execute",
          "return_type" : "boolean",
          "params" : [ ]
        },
        {
          "name" : "getParams",
          "return_type" : "java.util.Map",
          "params" : [ ]
        }
      ]
    },
    {
      "name" : "aggs",
      "methods" : [
        {
          "name" : "execute",
          "return_type" : "java.lang.Object",
          "params" : [ ]
        },
        {
          "name" : "getDoc",
          "return_type" : "java.util.Map",
          "params" : [ ]
        },
        {
          "name" : "getParams",
          "return_type" : "java.util.Map",
          "params" : [ ]
        },
        {
          "name" : "get_score",
          "return_type" : "java.lang.Number",
          "params" : [ ]
        },
        {
          "name" : "get_value",
          "return_type" : "java.lang.Object",
          "params" : [ ]
        }
      ]
    }
  ]
}
````

## 响应字段

`GET _script_context` 请求返回以下响应字段：

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| contexts | 列表 | 所有上下文的列表。请参阅[脚本上下文](#脚本上下文)。  |

#### 脚本上下文

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| name | 字符串 | 上下文名称。 |
|  methods | 列表 | 上下文允许的方法列表。请参阅[上下文方法](#上下文方法)。 |

#### 上下文方法

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| name | 字符串 | 方法名称。 |
| name | 字符串 | 方法返回的类型（`boolean`、`object`、`number` 等）。 |
| params | 列表 | 方法接受的参数列表。请参阅[方法参数](#方法参数)。 |

#### 方法参数

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| type | 字符串 | 参数数据类型。 | 
| name | 字符串 | 参数名称。 |
