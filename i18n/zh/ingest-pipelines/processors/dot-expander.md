---
layout: default
title: Dot expander
parent: 摄取处理器
nav_order: 65
---

# Dot expander

`dot_expander` 处理器是一个帮助你处理层次数据的工具。它将包含点的字段转换为对象字段，使它们可以被管道中的其他处理器访问。没有这种转换，带点的字段无法被处理。

以下是 `dot_expander` 处理器的语法：

```json
{
  "dot_expander": {
    "field": "field.to.expand" 
  }
}
```
{% include copy-curl.html %}

## 配置参数

下表列出了 `dot_expander` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述
|-----------|-----------|-----------|
`field`  | 必需  | 要扩展为对象字段的字段。
`path` | 可选 | 只有当要扩展的字段嵌套在另一个对象字段中时才需要此字段。这是因为 `field` 参数只识别叶子字段。
`description`  | 可选  | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 如果设置为 `true`，则忽略失败。默认为 `false`。
`on_failure` | 可选 | 处理器失败时要运行的处理器列表。
`tag` | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。

## 使用处理器

按照以下步骤在管道中使用处理器。

### 步骤 1：创建管道
 
以下查询创建一个 `dot_expander` 处理器，它将名为 `user.address.city` 和 `user.address.state` 的两个字段扩展为嵌套对象：

```json
PUT /_ingest/pipeline/dot-expander-pipeline
{
  "description": "Dot expander 处理器",
  "processors": [
    {
      "dot_expander": {
        "field": "user.address.city"
      }
    },
    {
      "dot_expander":{
       "field": "user.address.state"
      }
    }
  ]
}
```
{% include copy-curl.html %}

### 步骤 2（可选）：测试管道

建议在摄取文档之前测试管道。
{: .tip}

要测试管道，请运行以下查询：

```json
POST _ingest/pipeline/dot-expander-pipeline/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source": {
        "user.address.city": "New York",
        "user.address.state": "NY"
      }
    }
  ]
}
```
{% include copy-curl.html %}

#### 响应

以下示例响应确认管道按预期工作：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "testindex1",
        "_id": "1",
        "_source": {
          "user": {
            "address": {
              "city": "New York",
              "state": "NY"
            }
          }
        },
        "_ingest": {
          "timestamp": "2024-01-17T01:32:56.501346717Z"
        }
      }
    }
  ]
}
```

### 步骤 3：摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=dot-expander-pipeline
{
  "user.address.city": "Denver",
  "user.address.state": "CO"
}
```
{% include copy-curl.html %}

### 步骤 4（可选）：检索文档

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}

#### 响应

以下响应确认指定字段已扩展为嵌套字段：

```json
{
  "_index": "testindex1",
  "_id": "1",
  "_version": 1,
  "_seq_no": 3,
  "_primary_term": 1,
  "found": true,
  "_source": {
    "user": {
      "address": {
        "city": "Denver",
        "state": "CO"
      }
    }
  }
}
```

## `path` 参数

你可以使用 `path` 参数指定对象内带点字段的路径。例如，以下管道指定位于 `user` 对象内的 `address.city` 字段：

```json
PUT /_ingest/pipeline/dot-expander-pipeline
{
  "description": "Dot expander 处理器",
  "processors": [
    {
      "dot_expander": {
        "field": "address.city",
        "path": "user"
      }
    },
    {
      "dot_expander":{
       "field": "address.state",
       "path": "user"
      }
    }
  ]
}
```
{% include copy-curl.html %}

你可以按如下方式模拟管道：

```json
POST _ingest/pipeline/dot-expander-pipeline/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source": {
        "user": {
          "address.city": "New York",
          "address.state": "NY"
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

`dot_expander` 处理器将文档转换为以下结构：

```json
{
  "user": {
    "address": {
      "city": "New York",
      "state": "NY"
    }
  }
}
```

## 字段名称冲突

如果已存在与 `dot_expander` 处理器应该扩展值的路径相同的字段，处理器会将两个值合并到一个数组中。

考虑以下扩展字段 `user.name` 的管道：

```json
PUT /_ingest/pipeline/dot-expander-pipeline
{
  "description": "Dot expander 处理器",
  "processors": [
    {
      "dot_expander": {
        "field": "user.name"
      }
    }
  ]
}
```
{% include copy-curl.html %}

你可以使用包含两个具有完全相同路径 `user.name` 的值的文档模拟管道：

```json
POST _ingest/pipeline/dot-expander-pipeline/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source": {
        "user.name": "John", 
        "user": {
          "name": "Steve"
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

响应确认值已合并到一个数组中：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "testindex1",
        "_id": "1",
        "_source": {
          "user": {
            "name": [
              "Steve",
              "John"
            ]
          }
        },
        "_ingest": {
          "timestamp": "2024-01-17T01:44:57.420220551Z"
        }
      }
    }
  ]
}
```

如果字段包含相同的名称但路径不同，则需要重命名字段。例如，以下 `_simulate` 调用返回解析异常：

```json
POST _ingest/pipeline/dot-expander-pipeline/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source": {
        "user": "John",
        "user.name": "Steve"
      }
    }
  ]
}
```

为避免解析异常，首先使用 `rename` 处理器重命名字段：

```json
PUT /_ingest/pipeline/dot-expander-pipeline
{
  "processors" : [
    {
      "rename" : {
        "field" : "user",
        "target_field" : "user.name"
      }
    },
    {
      "dot_expander": {
        "field": "user.name"
      }
    }
  ]
}
```
{% include copy-curl.html %}

现在你可以模拟管道：

```json
POST _ingest/pipeline/dot-expander-pipeline/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source": {
        "user": "John",
        "user.name": "Steve"
      }
    }
  ]
}
```
{% include copy-curl.html %}

响应确认字段已合并：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "testindex1",
        "_id": "1",
        "_source": {
          "user": {
            "name": [
              "John",
              "Steve"
            ]
          }
        },
        "_ingest": {
          "timestamp": "2024-01-17T01:52:12.864432419Z"
        }
      }
    }
  ]
}
```
