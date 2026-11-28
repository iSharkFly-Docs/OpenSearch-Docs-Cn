---
layout: default
title: Dashboards 查询语言 (DQL)
nav_order: 130
redirect_from:
  - /dashboards/dql/
  - /dashboards/discover/dql/
---

# Dashboards 查询语言 (DQL)

Dashboards 查询语言 (DQL) 是一种简单的基于文本的查询语言，用于在 OpenSearch Dashboards 中过滤数据。例如，要显示美国主机的网站访客数据，你可以在搜索字段中输入 `geo.dest:US`，如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/dql-interface.png" alt="在 Dashboard 中使用 DQL 工具栏的搜索词" width="500">

DQL 和查询字符串查询 (Lucene) 语言是 Discover 和 Dashboards 中的两种搜索栏语言选项。要比较这些语言选项，请参阅 [Discover 和 Dashboard 搜索栏]({{site.url}}{{site.baseurl}}/dashboards/index/#discover-and-dashboard-search-bar)。
{: .tip}

## 设置

要在 OpenSearch Dashboards 中按照本教程操作，请展开以下设置步骤。

<details markdown="block">
  <summary>
    设置
  </summary>
  {: .text-delta}

使用以下步骤准备用于查询的示例数据。

**步骤 1：为索引设置映射**

在主菜单上，选择 **管理** > **开发工具** 以打开[开发工具]({{site.url}}{{site.baseurl}}/dashboards/dev-tools/run-queries/)。发送以下请求以创建索引映射：

```json
PUT testindex
{
  "mappings" : {
    "properties" :  {
      "date" : {
        "type" : "date",
        "format" : "yyyy-MM-dd"
      }
    }
  }
}
```
{% include copy-curl.html %}

**步骤 2：将文档摄取到索引中**

在 **开发工具** 中，将以下文档摄取到索引中：

```json
PUT /testindex/_doc/1
{
  "title": "The wind rises",
  "description": "A biographical film",
  "media_type": "film",
  "date": "2013-07-20",
  "page_views": 100
}
```
{% include copy-curl.html %}

```json
PUT /testindex/_doc/2
{
  "title": "Gone with the wind",
  "description": "A well-known 1939 American epic historical film",
  "media_type": "film",
  "date": "1939-09-09",
  "page_views": 200
}
```
{% include copy-curl.html %}

```json
PUT /testindex/_doc/3
{
  "title": "Chicago: the historical windy city",
  "media_type": "article",
  "date": "2023-07-29",
  "page_views": 300
}
```
{% include copy-curl.html %}

```json
PUT /testindex/_doc/4
{
  "article title": "Wind turbines",
  "media_type": "article",
  "format": "2*3"
}
```
{% include copy-curl.html %}

**步骤 3：创建索引模式**

按照以下步骤为你的索引创建索引模式：

1. 在主菜单上，选择 **管理** > **Dashboards 管理**。
1. 选择 **索引模式**，然后选择 **创建索引模式**。
1. 在 **索引模式名称** 中，输入 `testindex*`。选择 **下一步**。
1. 在 **时间字段** 中，选择 `我不想使用时间过滤器`。
1. 选择 **创建索引模式**。

有关索引模式的更多信息，请参阅[索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)。

**步骤 4：导航到 Discover 并选择索引模式**

在主菜单上，选择 **Discover**。在左上角，从 **索引模式** 下拉列表中选择 `testindex*`。主面板显示索引中的文档，你现在可以尝试本页面描述的 DQL 查询。

[对象字段](#对象字段)和[嵌套字段](#嵌套字段)部分提供了尝试这些部分查询所需的额外设置链接。
{: .note}
</details>

## 搜索词条

默认情况下，DQL 在索引上设置为默认字段的字段中搜索。如果未设置默认字段，DQL 会搜索所有字段。例如，以下查询搜索任何字段中包含单词 `rises` 或 `wind` 的文档：

```python
rises wind
```
{% include copy.html %}

上述查询匹配任何搜索词出现的文档，无论顺序如何。默认情况下，DQL 使用 `or` 组合搜索词。要了解如何创建包含搜索词的布尔表达式，请参阅[布尔运算符](#布尔运算符)。

要搜索短语（有序的单词序列），请用引号将文本括起来。例如，以下查询搜索确切的文本"wind rises"：

```python
"wind rises"
```
{% include copy.html %}

连字符是 Lucene 中的保留字符，因此如果你的搜索词包含连字符，DQL 可能会提示你切换到 Lucene 语法。为避免这种情况，请在短语搜索中用引号将搜索词括起来，或在常规搜索中省略连字符。
{: .tip}

## 保留字符

以下是 DQL 中的保留字符列表：

`\`, `(`, `)`, `:`, `<`, `>`, `"`, `*`

使用反斜杠 (`\`) 转义保留字符。例如，要搜索表达式 `2*3`，请将查询指定为 `2\*3`：

```plaintext
2\*3
```
{% include copy.html %}

## 在字段中搜索

要在特定字段中搜索文本，请在冒号前指定字段名称：

```python
title: rises wind
```
{% include copy.html %}

你正在搜索的字段的分析器会将查询文本解析为标记，并匹配任何标记出现的文档。

DQL 忽略空白字符，因此 `title:rises wind` 和 `title: rises wind` 是相同的。
{: .tip}

使用通配符引用包含空格的字段名称。例如，`article*title` 匹配 `article title` 字段。
{: .tip}

## 字段名称

在冒号前指定字段名称。下表包含带字段名称的示例查询。

查询 | 文档匹配的条件 | `testindex` 索引中的匹配文档
:--- | :--- | :---
`title: wind` | `title` 字段包含单词 `wind`。 | 1, 2
`title: (wind OR windy)` | `title` 字段包含单词 `wind` 或单词 `windy`。 | 1, 2, 3
`title: "wind rises"` | `title` 字段包含短语 `wind rises`。 | 1
`title.keyword: The wind rises` | `title.keyword` 字段精确匹配 `The wind rises`。 | 1
`title*: wind` | 以 `title` 开头的任何字段（例如 `title` 和 `title.keyword`）包含单词 `wind` | 1, 2
`article*title: wind` | 以 `article` 开头并以 `title` 结尾的字段包含单词 `wind`。匹配字段 `article title`。 | 4
`description:*` | 存在 `description` 字段的文档。 | 1, 2

## 通配符

DQL 支持在搜索词和字段名称中使用通配符（仅 `*`），例如：

```python
t*le: *wind and rise*
```
{% include copy.html %}

## 范围

DQL 支持使用 `>`、`<`、`>=` 和 `<=` 运算符的数值不等式，例如：

```python
page_views > 100 and page_views <= 300
```
{% include copy.html %}

你可以在日期上使用范围运算符。例如，以下查询搜索包含 2013-2023 范围内日期的文档，包括边界值：

```python
date >= "2013-01-01" and date < "2024-01-01"
```
{% include copy.html %}

你可以通过使用 `not` 和字段名称查询"不等于"，例如：

```python
not page_views: 100
```
{% include copy.html %}

请注意，上述查询返回 `page_views` 字段不包含 `100` 或该字段不存在的文档。要按那些包含 `page_views` 字段的文档过滤，请使用以下查询：

```python
page_views:* and not page_views: 100
```
{% include copy.html %}

## 布尔运算符

DQL 支持 `and`、`or` 和 `not` 布尔运算符。DQL 不区分大小写，因此 `AND` 和 `and` 相同。例如，以下查询是两个布尔子句的合取：

```python
title: wind and description: epic
```
{% include copy.html %}

布尔运算符遵循 `not`、`and` 和 `or` 的逻辑优先顺序，因此在以下示例中，`title: wind and description: epic` 首先被计算：

```python
media_type: article or title: wind and description: epic
```
{% include copy.html %}

要指定计算顺序，请将布尔子句分组在括号中。例如，在以下查询中，括号中的表达式首先被计算：

```python
(media_type: article or title: wind) and description: epic
```
{% include copy.html %}

字段前缀指的是紧跟冒号后面的标记。例如，以下查询搜索 `title` 字段包含 `windy` 的文档，或在任何字段中包含单词 `historical` 的文档：

```python
title: windy or historical
```
{% include copy.html %}

要搜索 `title` 字段包含 `windy` 或 `historical` 的文档，请将词条分组在括号中：

```python
title: (windy or historical)
```
{% include copy.html %}

上述查询等效于 `title: windy or title: historical`。

要否定查询，请使用 `not` 运算符。例如，以下查询搜索 `title` 字段中包含单词 `wind`、`media_type` 不是 `article`、且 `description` 字段中不包含 `epic` 的文档：

```python
title: wind and not (media_type: article or description: epic)
```
{% include copy.html %}

查询可以包含多个分组级别，例如：

```python
title: ((wind or windy) and not rises)
```
{% include copy.html %}

## 对象字段

要引用对象的内部字段，请列出字段的点路径。

要索引包含对象的文档，请按照[对象字段类型示例]({{site.url}}{{site.baseurl}}/field-types/supported-field-types/object/#example)中的步骤操作。要搜索 `patient` 对象的 `name` 字段，请使用以下语法：

```python
patient.name: john
```
{% include copy.html %}

## 嵌套字段

要引用嵌套对象，请列出字段的 JSON 路径。

要索引包含对象的文档，请按照[嵌套字段类型示例]({{site.url}}{{site.baseurl}}/field-types/supported-field-types/nested/#nested-field-type-1)中的步骤操作。

要搜索 `patients` 对象的 `name` 字段，请使用以下语法：

```python
patients: {name: john}
```
{% include copy.html %}

要检索匹配多个字段的文档，请指定所有字段。例如，考虑以下文档中的一个额外 `status` 字段：

```json
{ 
  "status": "Discharged",
  "patients": [ 
    {"name" : "John Doe", "age" : 56, "smoker" : true},
    {"name" : "Mary Major", "age" : 85, "smoker" : false}
  ] 
}
```

要搜索名为 John 的已出院患者，请在查询中指定 `name` 和 `status`：

```python
patients: {name: john} and status: discharged
```
{% include copy.html %}

你可以组合多个布尔和范围查询来创建更精细的查询，例如：

```python
patients: {name: john and smoker: true and age < 57} 
```
{% include copy.html %}

## 双重嵌套字段

考虑一个具有双重嵌套字段的文档。在此文档中，`patients` 和 `names` 字段都是 `nested` 类型：

```json
{
  "patients": [
    {
      "names": [
        { "name": "John Doe", "age": 56, "smoker": true },
        { "name": "Mary Major", "age": 85, "smoker": false}
      ]
    }
  ]
}
```

要搜索 `patients` 对象的 `name` 字段，请使用以下语法：

```python
patients: {names: {name: john}}
```
{% include copy.html %}

相比之下，考虑一个 `patients` 字段是 `object` 类型但 `names` 字段是 `nested` 类型的文档：

```json
{
  "patients": 
  {
    "names": [
      { "name": "John Doe", "age": 56, "smoker": true },
      { "name": "Mary Major", "age": 85, "smoker": false}
    ]
  }
}
```

要搜索 `patients` 对象的 `name` 字段，请使用以下语法：

```python
patients.names: {name: john}
```
{% include copy.html %}
