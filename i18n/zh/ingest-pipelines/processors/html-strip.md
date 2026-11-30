---
layout: default
title: HTML strip 处理器
parent: 摄取处理器
nav_order: 140
---

# HTML strip 处理器

`html_strip` 处理器从传入文档中的字符串字段中删除 HTML 标签。此处理器在索引来自网页或其他可能包含 HTML 标记的来源的数据时非常有用。块级标签,如 `<p>`、`<div>`、`<br>` 和 `<li>`,会被替换为换行符(`\n`)。内联标签,如 `<b>`、`<span>` 和 `<a>`,会被删除。例如,`<p>Hello <b>world</b></p>` 变为 `\nHello world\n`。对于数组字段,处理器从每个字符串元素中剥离标签。

以下是 `html_strip` 处理器的语法:

```json
{  
  "html_strip": {  
    "field": "webpage"  
  }  
}  
```
{% include copy.html %}

## 参数

下表列出了 `html_strip` 处理器的必需和可选参数。

参数 | 必需/可选 | 描述 |
|-----------|-----------|-----------|
`field` | 必需 | 要从中删除 HTML 标签的字符串字段。
`target_field` | 可选 | 在剥离 HTML 标签后接收纯文本版本的字段。如果未指定,则就地更新字段。
`ignore_missing` | 可选 | 指定处理器是否应忽略不包含指定字段或字段为 `null` 的文档。默认值为 `false`。
`description` | 可选 | 处理器用途或配置的描述。
`if` | 可选 | 指定有条件地执行处理器。
`ignore_failure` | 可选 | 指定忽略处理器失败。请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`on_failure` | 可选 | 指定如果处理器在执行期间失败要运行的处理器列表。这些处理器按指定的顺序执行。请参阅[处理管道失败]({{site.url}}{{site.baseurl}}/ingest-pipelines/pipeline-failures/)。
`tag` | 可选 | 处理器的标识符标签。对于调试以区分相同类型的处理器很有用。有关更多信息,请参阅[使用处理器标签进行监控和调试]({{site.url}}{{site.baseurl}}/ingest-pipelines/create-ingest/#using-processor-tags-for-monitoring-and-debugging)。

## 使用处理器

按照以下步骤在管道中使用处理器。

### 步骤 1:创建管道

以下查询创建名为 `strip-html-pipeline` 的管道,该管道使用 `html_strip` 处理器从 description 字段中删除 HTML 标签,并将处理后的值存储在名为 `cleaned_description` 的新字段中:

```json
PUT _ingest/pipeline/strip-html-pipeline
{
  "description": "从 description 字段中剥离 HTML 的管道",
  "processors": [
    {
      "html_strip": {
        "field": "description",
        "target_field": "cleaned_description"
      }
    }
  ]
}
```
{% include copy-curl.html %}

### 步骤 2(可选):测试管道

建议在摄取文档之前测试管道。
{: .tip}

要测试管道,请运行以下查询:

```json
POST _ingest/pipeline/strip-html-pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "description": "This is a <b>test</b> description with <i>some</i> HTML tags."
      }
    }
  ]
}
```
{% include copy-curl.html %}

以下示例响应确认管道按预期工作:

```json
{
  "docs": [
    {
      "doc": {
        "_index": "_index",
        "_id": "_id",
        "_source": {
          "description": "This is a <b>test</b> description with <i>some</i> HTML tags.",
          "cleaned_description": "This is a test description with some HTML tags."
        },
        "_ingest": {
          "timestamp": "2024-05-22T21:46:11.227974965Z"
        }
      }
    }
  ]
}
```

### 步骤 3:摄取文档

以下查询将文档摄取到名为 `products` 的索引中:

```json
PUT products/_doc/1?pipeline=strip-html-pipeline
{
  "description": "This is a <b>test</b> description with <i>some</i> HTML tags."
}
```
{% include copy-curl.html %}

响应显示请求已将文档索引到 `products` 索引中,并将索引所有包含 HTML 标签的 `description` 字段的文档,同时将纯文本版本存储在 `cleaned_description` 字段中:

```json
{
  "_index": "products",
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

### 步骤 4(可选):检索文档

要检索文档,请运行以下查询:

```json
GET products/_doc/1
```
{% include copy-curl.html %}

响应包含摄取的文档,已按步骤 2 中的响应所示进行转换。
