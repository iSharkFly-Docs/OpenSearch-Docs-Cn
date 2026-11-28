---
layout: default
title: 执行 Painless 脚本
parent: 脚本 API
nav_order: 7
---

# 执行 Painless 脚本
**1.0 版本引入**
{: .label .label-purple }

执行 Painless 脚本 API 允许你运行未存储的脚本。

## 路径和 HTTP 方法

```json
GET /_scripts/painless/_execute
POST /_scripts/painless/_execute
```

## 请求字段

| 字段 | 描述 | 
:--- | :---
| script | 要运行的脚本。必需|
| context | 脚本的上下文。可选。默认为 `painless_test`。 |
| context_setup | 指定上下文的附加参数。可选。| 

#### 示例请求

以下请求对脚本使用默认的 `painless_context`：

```json
GET /_scripts/painless/_execute
{
  "script": {
    "source": "(params.x + params.y)/ 2",
    "params": {
      "x": 80,
      "y": 100
    }
  }
}
```
{% include copy-curl.html %}

#### 示例响应

响应包含两个脚本参数的平均值：

```json
{
  "result" : "90"
}
```

## 响应字段

| 字段 | 描述 | 
:--- | :--- 
| result | 脚本结果。|


## 脚本上下文

选择不同的上下文来控制脚本可用的变量以及结果的返回类型。默认上下文是 `painless_test`。

## Painless 测试上下文

`painless_test` 上下文是默认脚本上下文，仅向脚本提供 `params` 变量。返回的结果始终转换为字符串。有关用法示例，请参阅前面的示例请求。

## 过滤器上下文

`filter` 上下文像在脚本查询内运行脚本一样运行脚本。你必须在上下文中提供测试文档。`_source`、存储字段和 `_doc` 变量将可供脚本使用。

你可以在 `context_setup` 中为过滤器上下文指定以下参数。

参数 | 描述
:--- | :---
document | 临时在内存中索引并可供脚本使用的文档。
index | 包含文档映射的索引名称。

例如，首先创建一个具有测试文档映射的索引：

```json
PUT /testindex1
{
  "mappings": {
    "properties": {
      "grad": {
        "type": "boolean"
      },
      "gpa": {
        "type": "float"
      }
    }
  }
}
```
{% include copy-curl.html %}

运行脚本以确定学生是否有资格以优异成绩毕业：

```json
POST /_scripts/painless/_execute
{
  "script": {
    "source": "doc['grad'].value == true && doc['gpa'].value >= params.min_honors_gpa",
    "params": {
      "min_honors_gpa": 3.5
    }
  },
  "context": "filter",
  "context_setup": {
    "index": "testindex1",
    "document": {
      "grad": true,
      "gpa": 3.79
    }
  }
}
```
{% include copy-curl.html %}

响应包含结果：

```json
{
  "result" : true
}
```

## 分数上下文

`score` 上下文像在 `function_score` 查询中的 `script_score` 函数内一样运行脚本。

你可以在 `context_setup` 中为分数上下文指定以下参数。

参数 | 描述
:--- | :---
document | 临时在内存中索引并可供脚本使用的文档。
index | 包含文档映射的索引名称。
query | 如果脚本使用 `_score` 参数，查询可以指定使用 `_score` 字段来计算分数。

例如，首先创建一个具有测试文档映射的索引：

```json
PUT /testindex1
{
  "mappings": {
    "properties": {
      "gpa_4_0": {
        "type": "float"
      }
    }
  }
}
```
{% include copy-curl.html %}

运行脚本将 4.0 分制的 GPA 转换为作为参数提供的不同分制：

```json
POST /_scripts/painless/_execute
{
  "script": {
    "source": "doc['gpa_4_0'].value * params.max_gpa / 4.0",
    "params": {
      "max_gpa": 5.0
    }
  },
  "context": "score",
  "context_setup": {
    "index": "testindex1",
    "document": {
      "gpa_4_0": 3.5
    }
  }
}
```
{% include copy-curl.html %}

响应包含结果：

```json
{
  "result" : 4.375
}
```
