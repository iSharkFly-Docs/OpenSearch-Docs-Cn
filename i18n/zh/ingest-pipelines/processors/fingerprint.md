---
layout: default
title: Fingerprint
parent: 摄取处理器
nav_order: 105
---

# Fingerprint 处理器
2.16 版本引入
{: .label .label-purple }

`fingerprint` 处理器用于为某些指定字段或文档中的所有字段生成哈希值。哈希值可用于对索引内的文档进行去重和折叠搜索结果。

对于每个字段，字段名称、字段值的长度和字段值本身被连接并由管道字符 `|` 分隔。例如，如果字段名称为 `field1`，值为 `value1`，则连接的字符串将是 `|field1|3:value1|field2|10:value2|`。对于对象字段，字段名称通过用句点 `.` 连接嵌套字段名称来扁平化。例如，如果对象字段是 `root_field`，其子字段 `sub_field1` 的值为 `value1`，另一个子字段 `sub_field2` 的值为 `value2`，则连接的字符串将是 `|root_field.sub_field1|1:value1|root_field.sub_field2|100:value2|`。

以下是 `fingerprint` 处理器的语法：

```json
{
  "community_id": {
    "fields": ["foo", "bar"],
    "target_field": "fingerprint",
    "hash_method": "SHA-1@2.16.0"
  }
}
```
{% include copy.html %}

## 参数

下表列出了 `fingerprint` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述 |
|-----------|-----------|-----------|
`fields`  | 可选  | 用于生成哈希值的字段列表。  |
`exclude_fields`  | 可选  | 指定要从哈希值生成中排除的字段。它与 `fields` 参数互斥；如果 `exclude_fields` 和 `fields` 都为空或 null，则哈希值计算中包含所有字段。 |
`hash_method`  | 可选  | 指定要使用的哈希算法，选项包括 `MD5@2.16.0`、`SHA-1@2.16.0`、`SHA-256@2.16.0` 或 `SHA3-256@2.16.0`。默认为 `SHA-1@2.16.0`。附加版本号以确保跨 OpenSearch 版本的一致哈希，新版本将支持新的哈希方法。 |
`target_field`  | 可选  | 指定存储生成的哈希值的字段名称。如果未提供，则默认情况下哈希值存储在 `fingerprint` 字段中。 |
`ignore_missing`  | 可选  | 指定如果缺少必需字段之一，处理器是否应静默退出。默认为 `false`。 |
`description`  | 可选  | 处理器的简要描述。  |
`if` | 可选 | 运行处理器的条件。 |
`ignore_failure` | 可选 | 如果设置为 `true`，则忽略失败。默认为 `false`。 |
`on_failure` | 可选 | 如果处理器失败，要运行的处理器列表。 |
`tag` | 可选 | 处理器的标识符标签。对于调试以区分相同类型的处理器很有用。有关更多信息，请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。 |

## 使用处理器

按照以下步骤在管道中使用处理器。

### 步骤 1：创建管道

以下查询创建一个名为 `fingerprint_pipeline` 的管道，该管道使用 `fingerprint` 处理器为文档中的指定字段生成哈希值：

```json
PUT /_ingest/pipeline/fingerprint_pipeline
{
  "description": "generate hash value for some specified fields the document",
  "processors": [
    {
      "fingerprint": {
        "fields": ["foo", "bar"]
     }
    }
  ]
}
```
{% include copy-curl.html %}

### 步骤 2（可选）：测试管道

建议您在摄取文档之前测试管道。
{: .tip}

要测试管道，请运行以下查询：

```json
POST _ingest/pipeline/fingerprint_pipeline/_simulate
{
  "docs": [
    {
      "_index": "testindex1",
      "_id": "1",
      "_source": {
        "foo": "foo",
        "bar": "bar"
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
        "_index": "testindex1",
        "_id": "1",
        "_source": {
          "foo": "foo",
          "bar": "bar",
          "fingerprint": "SHA-1@2.16.0:fYeen7hTJ2zs9lpmUnk6nvH54sM="
        },
        "_ingest": {
          "timestamp": "2024-03-11T02:17:22.329823Z"
        }
      }
    }
  ]
}
```

### 步骤 3：摄取文档

以下查询将文档摄取到名为 `testindex1` 的索引中：

```json
PUT testindex1/_doc/1?pipeline=fingerprint_pipeline
{
  "foo": "foo",
  "bar": "bar"
}
```
{% include copy-curl.html %}

该请求将文档索引到 `testindex1` 索引中：

```json
{
  "_index": "testindex1",
  "_id": "1",
  "_version": 1,
  "result": "created",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 0,
  "_primary_term": 1
}
```

### 步骤 4（可选）：检索文档

要检索文档，请运行以下查询：

```json
GET testindex1/_doc/1
```
{% include copy-curl.html %}

响应包含已摄取的文档，如步骤 2 中的响应所示进行转换。
