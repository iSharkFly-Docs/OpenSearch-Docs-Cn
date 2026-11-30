---
layout: default
title: Sort（排序）
parent: 摄取处理器
nav_order: 250
---

# Sort 摄取处理器

`sort` 处理器按升序或降序对项目数组进行排序。数值数组按数值排序，而字符串或混合数组（字符串和数字）按字典顺序排序。如果输入不是数组，处理器会抛出错误。

以下是 `sort` 处理器的语法：

```json
{
  "description": "Sort an array of items",
  "processors": [
    {
      "sort": {
        "field": "my_array_field",
        "order": "desc"
      }
    }
  ]
}
```
{% include copy.html %}

## 参数

下表列出了 `sort` 处理器的必需和可选参数。

| 参数  | 必需/可选  | 描述  |
|---|---|---|
`field`  | 必需 | 要排序的字段。必须是一个数组。
`order`  | 可选 | 要应用的排序顺序。接受 `asc` 表示升序或 `desc` 表示降序。默认为 `asc`。
`target_field` | 可选 | 存储已排序数组的字段名称。如果未指定，则已排序的数组存储在与原始数组相同的字段中（`field` 变量）。
`description`  | 可选  | 处理器用途或配置的描述。
`if` | 可选 | 指定有条件地执行处理器。
`ignore_failure` | 可选 | 指定忽略处理器失败。请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`on_failure` | 可选 | 指定在处理器执行期间失败时要运行的处理器列表。这些处理器按指定的顺序执行。
`tag` | 可选 | 处理器的标识符标签。用于调试，以便区分相同类型的处理器。有关更多信息，请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。

## 使用处理器

按照以下步骤在管道中使用该处理器。

### 步骤 1：创建管道

以下查询创建一个名为 `sort-pipeline` 的管道，该管道使用 `sort` 处理器按降序对 `my_field` 进行排序，并将排序后的值存储在 `sorted_field` 中：

```json
PUT _ingest/pipeline/sort-pipeline
{
  "description": "Sort an array of items in descending order",
  "processors": [
    {
      "sort": {
        "field": "my_array_field",
        "order": "desc",
        "target_field": "sorted_array"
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
POST _ingest/pipeline/sort-pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "my_array_field": [3, 1, 4, 1, 5, 9, 2, 6, 5]
      }
    }
  ]
}
```
{% include copy-curl.html %}

以下示例响应确认管道按预期工作：

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "sorted_array": [
            9,
            6,
            5,
            5,
            4,
            3,
            2,
            1,
            1
          ],
          "my_array_field": [
            3,
            1,
            4,
            1,
            5,
            9,
            2,
            6,
            5
          ]
        },
        "_ingest": {
          "timestamp": "2024-05-30T22:10:13.405692128Z"
        }
      }
    }
  ]
}
```

### 步骤 3：摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
POST testindex1/_doc?pipeline=sort-pipeline
{
  "my_array_field": [3, 1, 4, 1, 5, 9, 2, 6, 5]
}
```
{% include copy-curl.html %}

该请求将文档索引到 `testindex1` 索引中，然后将所有文档的 `my_array_field` 按降序排序，如以下响应所示：

```json
{
  "_index": "testindex1",
  "_id": "no-Py48BwFahnwl9KZzf",
  "_version": 1,
  "result": "created",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 9,
  "_primary_term": 2
}
```

### 步骤 4（可选）：检索文档

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/no-Py48BwFahnwl9KZzf
```
{% include copy-curl.html %}

响应包含已摄取的文档，如步骤 2 中的响应所示进行转换。
