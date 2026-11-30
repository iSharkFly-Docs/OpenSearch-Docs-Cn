---
layout: default
title: Foreach 处理器
parent: 摄取处理器
nav_order: 110
---

<!-- vale off -->
# Foreach 处理器
<!-- vale on -->

`foreach` 处理器用于遍历输入文档中的值列表,并对每个值应用转换。这对于一致地处理数组中的所有元素的任务很有用,例如将数组中的所有元素转换为小写或大写。

以下是 `foreach` 处理器的语法:

```json
{
  "foreach": {
    "field": "<field_name>",
    "processor": {
      "<processor_type>": {
        "<processor_config>": "<processor_value>"
      }
    }
  }
}
```
{% include copy.html %}

## 参数

下表列出了 `foreach` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述 |
|-----------|-----------|-----------|
`field` | 必需 | 要遍历的数组字段。
`processor` | 必需 | 要为数组的每个元素运行的处理器。
`ignore_missing` | 可选 | 如果为 `true` 且指定的字段不存在或为 null,则处理器将安静退出而不修改文档。默认值为 `false`。
`description` | 可选 | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 指定处理器是否在遇到错误时继续执行。如果设置为 `true`,则忽略失败。默认值为 `false`。
`on_failure` | 可选 | 如果处理器失败则运行的处理器列表。
`tag` | 可选 | 处理器的标识符标签。对于调试以区分相同类型的处理器很有用。有关更多信息,请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。

## 访问数组元素

对于每个数组元素,`foreach` 处理器将元素存储在 `_ingest._value` 摄取元数据字段中,然后运行内部处理器。要读取或修改当前元素,请将内部处理器的字段设置为 `_ingest._value`。如果元素是对象,则使用点表示法访问其字段,例如 `_ingest._value.name`。

内部处理器还可以读取和修改文档中的任何其他字段。

当 `foreach` 处理器运行时,`_ingest._value` 始终保存当前数组元素,这会隐藏较早的处理器存储在 `_ingest._value` 中的任何值。当循环结束时,OpenSearch 将较早的值放回,因此管道后面的处理器仍然可以读取它。

## 使用处理器

按照以下步骤在管道中使用处理器。

### 步骤 1: 创建管道

以下查询创建一个名为 `test-foreach` 的管道,该管道使用 `foreach` 处理器遍历 `protocols` 字段中的每个元素:

```json
PUT _ingest/pipeline/test-foreach  
{  
  "description": "Lowercase all the elements in an array",  
  "processors": [  
    {  
      "foreach": {  
        "field": "protocols",  
        "processor": {  
          "lowercase": {  
            "field": "_ingest._value"  
          }  
        }  
      }  
    }  
  ]  
}  
```
{% include copy-curl.html %}

### 步骤 2(可选): 测试管道

建议您在摄取文档之前测试管道。
{: .tip}

要测试管道,请运行以下查询:

```json
POST _ingest/pipeline/test-foreach/_simulate  
{  
  "docs": [  
    {  
      "_index": "testindex1",  
      "_id": "1",  
      "_source": {  
        "protocols": ["HTTP","HTTPS","TCP","UDP"]  
      }  
    }  
  ]  
} 
```
{% include copy-curl.html %}

以下示例响应确认管道按预期工作,显示四个元素已转换为小写:

```json
{  
  "docs": [  
    {  
      "doc": {  
        "_index": "testindex1",  
        "_id": "1",  
        "_source": {  
          "protocols": [  
            "http",  
            "https",  
            "tcp",  
            "udp"  
          ]  
        },  
        "_ingest": {  
          "_value": null,  
          "timestamp": "2024-05-23T02:44:10.8201Z"  
        }  
      }  
    }  
  ]  
}  

```

### 步骤 3: 摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中:

```json
POST testindex1/_doc/1?pipeline=test-foreach  
{  
  "protocols": ["HTTP","HTTPS","TCP","UDP"]  
}  
```
{% include copy-curl.html %}

该请求将文档索引到 `testindex1` 索引中,并在索引之前应用管道:

```json
{  
  "_index": "testindex1",  
  "_id": "1",  
  "_version": 6,  
  "result": "created",  
  "_shards": {  
    "total": 2,  
    "successful": 1,  
    "failed": 0  
  },  
  "_seq_no": 5,  
  "_primary_term": 67  
}  
```

### 步骤 4(可选): 检索文档

要检索文档,请运行以下查询:

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}

响应包含摄取的文档,已按步骤 2 中响应所示进行转换。

## 处理对象数组

以下请求从 `products` 数组中的每个对象中删除 `internal_sku` 字段:

```json
POST _ingest/pipeline/_simulate
{
  "pipeline": {
    "processors": [
      {
        "foreach": {
          "field": "products",
          "processor": {
            "remove": {
              "field": "_ingest._value.internal_sku"
            }
          }
        }
      }
    ]
  },
  "docs": [
    {
      "_source": {
        "order_id": "A-1001",
        "products": [
          { "name": "Wireless mouse", "price": 24.99, "internal_sku": "WM-4471" },
          { "name": "USB-C cable", "price": 9.99, "internal_sku": "UC-2210" }
        ]
      }
    }
  ]
}
```
{% include copy-curl.html %}

响应显示 `internal_sku` 字段已从两个对象中删除:

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "order_id": "A-1001",
          "products": [
            {
              "name": "Wireless mouse",
              "price": 24.99
            },
            {
              "name": "USB-C cable",
              "price": 9.99
            }
          ]
        },
        "_ingest": {
          "_value": null,
          "timestamp": "2026-10-14T19:40:29.753456004Z"
        }
      }
    }
  ]
}
```

## 处理数组元素的失败

如果内部处理器对某个元素失败且未定义 `on_failure`,则 `foreach` 处理器将停止处理数组并失败。

要处理单个元素的失败,请在内部处理器中指定 `on_failure`。在以下请求中,`products` 数组中的第二个对象不包含 `internal_sku` 字段,因此 `remove` 处理器对该元素失败。`on_failure` 处理器将文档发送到 `failed-orders` 索引:

```json
POST _ingest/pipeline/_simulate
{
  "pipeline": {
    "processors": [
      {
        "foreach": {
          "field": "products",
          "processor": {
            "remove": {
              "field": "_ingest._value.internal_sku",
              "on_failure": [
                {
                  "set": {
                    "field": "_index",
                    "value": "failed-orders"
                  }
                }
              ]
            }
          }
        }
      }
    ]
  },
  "docs": [
    {
      "_index": "orders",
      "_source": {
        "order_id": "A-1002",
        "products": [
          { "name": "Wireless mouse", "price": 24.99, "internal_sku": "WM-4471" },
          { "name": "USB-C cable", "price": 9.99 }
        ]
      }
    }
  ]
}
```
{% include copy-curl.html %}

响应显示目标索引更改为 `failed-orders`。由于 `on_failure` 块处理了失败,`foreach` 处理器继续处理其余元素,成功处理的元素保留了它们的更改:

```json
{
  "docs": [
    {
      "doc": {
        "_index": "failed-orders",
        "_id": "_id",
        "_source": {
          "order_id": "A-1002",
          "products": [
            {
              "name": "Wireless mouse",
              "price": 24.99
            },
            {
              "name": "USB-C cable",
              "price": 9.99
            }
          ]
        },
        "_ingest": {
          "_value": null,
          "timestamp": "2026-10-14T19:40:29.808936921Z"
        }
      }
    }
  ]
}
```
