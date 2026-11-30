---
layout: default
title: 词干提取
nav_order: 140
---

# 词干提取

词干提取是将单词简化为其词根或基本形式（称为_词干_）的过程。此技术确保在搜索操作期间匹配单词的不同变体。例如，单词"running"、"runner"和"ran"都可以简化为词干"run"，从而允许对这些术语中的任何一个的搜索返回相关结果。

在自然语言中，由于变位、复数化或派生，单词通常以各种形式出现。词干提取通过以下方式改进搜索操作：

- **提高搜索召回率**：通过将不同的单词形式匹配到共同的词干，词干提取增加了检索到的相关文档数量。
- **减少索引大小**：仅存储单词的词干版本可以减少搜索索引的总体大小。

词干提取是使用[分析器]({{site.url}}{{site.baseurl}}/analyzers/#analyzers)中的词元过滤器配置的。分析器包含以下组件：

1. **字符过滤器**：在分词之前修改字符流。
2. **分词器**：将文本拆分为词元（通常是单词）。
3. **词元过滤器**：在分词后修改词元，例如，通过应用词干提取。

## 使用内置词元过滤器的词干提取示例

要实现词干提取，您可以配置内置词元过滤器，例如 [`porter_stem`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/porter-stem/) 或 [`kstem`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/kstem/) 过滤器。

[Porter 词干提取算法](https://snowballstem.org/algorithms/porter/stemmer.html)是用于英语的常见算法词干提取器。

### 创建带有自定义分析器的索引

以下示例请求创建名为 `my_stemming_index` 的新索引，并使用 [`porter_stem`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/porter-stem/) 词元过滤器配置分析器：

```json
PUT /my_stemming_index
{
  "settings": {
    "analysis": {
      "analyzer": {
        "my_stemmer_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": [
            "lowercase",
            "porter_stem"
          ]
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

此配置包括以下内容：

- [`standard`]({{site.url}}{{site.baseurl}}/analyzers/tokenizers/standard/) 分词器根据单词边界将文本拆分为术语。
- [`lowercase`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/lowercase/) 过滤器将所有词元转换为小写。
- [`porter_stem`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/porter-stem/) 过滤器将单词简化为其词根形式。

### 测试分析器

要检查词干提取操作，请使用之前配置的自定义分析器分析示例文本：

```json
POST /my_stemming_index/_analyze
{
  "analyzer": "my_stemmer_analyzer",
  "text": "The runners are running swiftly."
}
```
{% include copy-curl.html %}

响应包含生成的词元：

```json
{
  "tokens": [
    {
      "token": "the",
      "start_offset": 0,
      "end_offset": 3,
      "type": "<ALPHANUM>",
      "position": 0
    },
    {
      "token": "runner",
      "start_offset": 4,
      "end_offset": 11,
      "type": "<ALPHANUM>",
      "position": 1
    },
    {
      "token": "ar",
      "start_offset": 12,
      "end_offset": 15,
      "type": "<ALPHANUM>",
      "position": 2
    },
    {
      "token": "run",
      "start_offset": 16,
      "end_offset": 23,
      "type": "<ALPHANUM>",
      "position": 3
    },
    {
      "token": "swiftli",
      "start_offset": 24,
      "end_offset": 31,
      "type": "<ALPHANUM>",
      "position": 4
    }
  ]
}
```

## 词干提取器类别

您可以配置属于以下两个类别的词干提取器：

- [算法词干提取器]({{site.url}}{{site.baseurl}}/analyzers/stemming/#algorithmic-stemmers)
- [词典词干提取器]({{site.url}}{{site.baseurl}}/analyzers/stemming/#dictionary-stemmers)

### 算法词干提取器

算法词干提取器应用预定义的规则来系统地去除单词的词缀（前缀和后缀），将它们简化为词干。以下词元过滤器使用算法词干提取器：

- [`porter_stem`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/porter-stem/)：应用 Porter 词干提取算法来去除常见后缀并将单词简化为其词干。例如，"running"变成"run"。

- [`kstem`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/kstem/)：为英语设计的轻量级词干提取器，将算法词干提取与内置词典相结合。它将复数形式简化为单数形式，将动词时态转换为其基本形式，并去除常见的派生词尾。


- [`stemmer`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/stemmer/)：为各种语言（包括英语）提供算法词干提取，并为不同的词干提取算法（如 `light_english`、`minimal_english` 和 `porter2`）提供选项。


- [`snowball`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/snowball/)：应用 Snowball 算法为多种语言（包括英语、法语、德语和其他语言）提供高效准确的词干提取。

### 词典词干提取器

词典词干提取器依赖于广泛的词典将单词映射到其词根形式，从而有效地对不规则单词进行词干提取。它们在预编译的列表中查找每个单词以找到其相应的词干。此操作更消耗资源，但对于不规则单词以及可能看起来具有相似词干但含义非常不同的单词，通常会产生更好的结果。

词典词干提取器最突出的例子是 [`hunspell`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/hunspell/) 词元过滤器，它使用 Hunspell——一个在许多开源应用程序中使用的拼写检查引擎。

### 注意事项
在选择词干提取器时，请注意以下注意事项：

- 当处理速度和内存效率是优先事项且语言具有相对规则的形态模式时，算法词干提取器是合适的。
- 当准确处理不规则单词形式至关重要且有资源支持增加的内存使用量和处理时间时，词典词干提取器是理想的。


### 其他词干提取配置

尽管"organize"和"organic"共享一个共同的语言词根，导致词干提取器对两者都产生"organ"，但它们的概念差异是显著的。在实际搜索场景中，这个共享的词根可能导致搜索结果中返回不相关的匹配项。

您可以使用以下方法解决这些挑战：

- **显式词干提取覆盖**：您可以定义特定的词干提取规则，而不是仅依赖于算法词干提取。使用 [`stemmer_override`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/stemmer-override/) 可以确保"organize"保持不变，而"organic"则简化为"organ"。这提供了对术语最终形式的细粒度控制。

- **关键词保留**：为了保持重要术语的完整性，您可以使用 [`keyword_marker`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/keyword-marker/) 词元过滤器。此过滤器将特定单词指定为关键词，防止后续词干提取器过滤器更改它们。在此示例中，您可以将"organize"标记为关键词，确保它按其显示方式精确索引。

- **条件词干提取控制**：[condition]({{site.url}}{{site.baseurl}}/analyzers/token-filters/condition/) 词元过滤器使您能够建立规则来确定是否应对术语进行词干提取。这些规则可以基于各种标准，例如术语在预定义列表中的存在。

- **特定语言的术语排除**：对于内置语言分析器，[`stem_exclusion`]({{site.url}}{{site.baseurl}}/analyzers/language-analyzers/english/#stem-exclusion) 参数提供了一种指定应免于词干提取的单词的方法。例如，您可以将"organize"添加到 `stem_exclusion` 列表中，防止分析器对其进行词干提取。这对于在给定语言中保留特定术语的不同含义很有用。
