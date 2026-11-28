---
layout: default
title: Convert
parent: 摄取处理器
nav_order: 30
redirect_from:
   - /api-reference/ingest-apis/processors/convert/
---

# Convert 处理器

`convert` 处理器将文档中的字段转换为不同的类型，例如将字符串转换为整数或将整数转换为字符串。对于数组字段，数组中的所有值都会被转换。

## 语法

以下是 `convert` 处理器的语法：

```json
{
    "convert": {
        "field": "field_name",
        "type": "type-value"
    }
}
```
{% include copy-curl.html %}

## 配置参数

下表列出了 `convert` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述
|-----------|-----------|-----------|
`field`  | 必需  | 包含要转换数据的字段名称。支持[模板片段]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#template-snippets)。
`type`  | 必需  | 要将字段值转换为的类型。支持的类型有 `integer`、`long`、`float`、`double`、`string`、`boolean` 和 `auto`。如果 `type` 为 `boolean`，当字段值是字符串 `true`（忽略大小写）时，值设置为 `true`；当字段值是字符串 `false`（忽略大小写）时，值设置为 `false`。如果值不是允许的值之一，将发生错误。
`description`  | 可选  | 处理器的简要描述。
`if` | 可选 | 运行处理器的条件。
`ignore_failure` | 可选 | 指定处理器在遇到错误时是否继续执行。如果设置为 `true`，则忽略失败。默认为 `false`。
`ignore_missing`  | 可选  | 指定处理器是否应忽略不包含指定字段的文档。如果设置为 `true`，则当字段不存在或为 `null` 时，处理器不会修改文档。默认为 `false`。
`on_failure` | 可选 | 处理器失败时要运行的处理器列表。
`tag` | 可选 | 处理器的标识符标签。用于调试以区分相同类型的处理器。
`target_field`  | 可选  | 存储解析数据的字段名称。如果未指定，值将存储在 `field` 字段中。默认为 `field`。

## 使用处理器

按照以下步骤在管道中使用处理器。

**步骤 1：创建管道**

以下查询创建一个名为 `convert-price` 的管道，它将 `price` 转换为浮点数，将转换后的值存储在 `price_float` 字段中，如果值小于 `0` 则将其设置为 `0`：

```json
PUT _ingest/pipeline/convert-price
{
  "description": "将价格转换为浮点数，如果价格小于零则设置为零的管道",
  "processors": [
    {
      "convert": {
        "field": "price",
        "type": "float",
        "target_field": "price_float"
      }
    },
    {
      "set": {
        "field": "price",
        "value": "0",
        "if": "ctx.price_float < 0"
      }
    }
  ]
}
```
{% include copy-curl.html %}

**步骤 2（可选）：测试管道**

建议在摄取文档之前测试管道。
{: .tip}

要测试管道，请运行以下查询：

```json
POST _ingest/pipeline/convert-price/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
       "_source": {
        "price": "-10.5"
      }
    }
  ]
}
```
{% include copy-curl.html %}

**响应**

以下示例响应确认管道按预期工作：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "testindex1",
        "_id": "1",
        "_source": {
          "price_float": -10.5,
          "price": "0"
        },
        "_ingest": {
          "timestamp": "2023-08-22T15:38:21.180688799Z"
        }
      }
    }
  ]
}
```

**步骤 3：摄取文档**

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=convert-price
{
  "price": "10.5"
}
```
{% include copy-curl.html %}

**步骤 4（可选）：检索文档**

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}
