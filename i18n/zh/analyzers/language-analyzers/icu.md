---
layout: default
title: ICU
parent: 语言分析器
grand_parent: 分析器
nav_order: 205
---

# ICU 分析器

`icu_analyzer` 使用国际化 Unicode 组件（ICU）库为多语言内容提供高级文本分析。通过 `analysis-icu` 插件提供，此分析器擅长处理具有复杂书写系统的语言，包括中文、日文、韩文、泰语、阿拉伯语和希伯来语。

与标准分析器不同，`icu_analyzer` 应用 Unicode 感知的文本分割，可以识别不使用空格作为分隔符的语言中的单词边界。该分析器将 ICU 分词与字符规范化和大小写折叠相结合，以在不同语言家族中生成一致的、可搜索的词元。

## 安装 ICU 插件

在使用 `icu_analyzer` 之前，您必须安装 `analysis-icu` 插件：

```bash
bin/opensearch-plugin install analysis-icu
```
{% include copy.html %}

安装后，重新启动您的 OpenSearch 集群以使插件生效。

有关安装插件的更多信息，请参阅[管理 OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/)。

## ICU 插件组件

`analysis-icu` 插件提供多个组件，可以独立使用或组合在自定义分析器中。内置的 `icu_analyzer` 使用这些组件的组合。

### 分词器

- [`icu_tokenizer`]({{site.url}}{{site.baseurl}}/analyzers/tokenizers/icu-tokenizer/)：使用 ICU Unicode 文本分割规则对文本进行分词。对于单词之间没有空格的语言，比标准分词器更准确。

### 字符过滤器

- [`icu_normalizer`]({{site.url}}{{site.baseurl}}/analyzers/character-filters/icu-normalization/)：将字符规范化为其规范的 Unicode 形式。可以配置不同的规范化模式（NFC、NFD、NFKC、NFKD）。

### 词元过滤器

- `icu_normalizer`：将词元规范化为规范的 Unicode 形式（与字符过滤器相同，但对词元进行操作）。
- [`icu_folding`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/icu-folding/)：执行 Unicode 规范化和大小写折叠，包括删除变音符号。比 `asciifolding` 过滤器更全面。
- [`icu_transform`]({{site.url}}{{site.baseurl}}/analyzers/token-filters/icu-transform/)：应用 ICU 转换进行音译，例如在脚本之间转换（例如，从西里尔字母到拉丁字母）。

### 字段类型

- [`icu_collation_keyword`]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/icu-collation-keyword/)：为排序和范围查询提供特定语言的排序规则。


## ICU 分析器的工作原理

`icu_analyzer` 对输入文本应用一系列转换：

- **分词**：使用 ICU Unicode 文本分割算法将文本分解为词元。这种方法可以准确识别中文、日文、韩文和泰语等语言中的单词边界，这些语言不使用空格分隔单词。
- **规范化**：将字符转换为规范的 Unicode 形式，解决变音符号、连字和复合字符表示方式的变化。
- **大小写折叠**：应用全面的大小写转换，比基本的小写转换更有效地处理特定语言的规则，例如土耳其语的 İ/i 区分。
- **字符过滤**：标准化等效的 Unicode 表示并从词元流中删除非文本元素。

## 何时使用 ICU 分析器

考虑在以下用例中使用 `icu_analyzer`：

- **CJK 内容**：中文、日文和韩文文本受益于 ICU 单词分割功能，它比二元分词方法更准确地识别自然单词边界。
- **东南亚语言**：泰语、高棉语、老挝语和类似需要基于词典或基于规则的单词边界检测的语言。
- **从右到左的脚本**：阿拉伯语、希伯来语和其他 RTL 书写系统，其中正确的字符规范化至关重要。
- **变音符号**：包含重音字符、元音变音或其他需要一致规范化的变音符号的内容。
- **多语言应用程序**：包含需要统一文本处理的多种语言的搜索索引。
- **Unicode 密集内容**：包含特殊 Unicode 字符、连字或组合标记的文档。

与 `cjk` 分析器的二元分词方法相比，`icu_analyzer` 为 CJK 文本提供了更好的单词边界检测。
{: .note}

## 与其他分析器的比较

下表将 ICU 分析器与其他分析器进行比较。

| 分析器 | 最适合 | 分词方法 |
|:---------|:---------|:-------------------|
| `standard` | 通用、欧洲语言 | Unicode 文本分割（基于空格） |
| `cjk` | 中文、日文、韩文 | 二元分词（重叠的 2 字符序列） |
| `icu_analyzer` | 多语言、复杂脚本、CJK | ICU Unicode 文本分割（语言感知） |

## 性能注意事项

由于其复杂的 Unicode 处理和语言感知分词，`icu_analyzer` 比基本分析器使用更多的计算资源。与 `standard` 或 `cjk` 分析器相比，该分析器需要额外的内存来存储 ICU 数据表，并且在文本分析期间消耗更多的 CPU 周期。

对于大多数搜索应用程序，准确性改进证明了性能开销是合理的，特别是在处理非拉丁脚本或多语言内容时。影响在索引期间最为明显；查询时分析对搜索延迟的影响很小。

使用您用例中的代表性数据评估 `icu_analyzer`，以验证性能是否满足您的要求。
{: .tip}


## 示例：使用 ICU 分析器

创建索引时，您可以将 `icu_analyzer` 分配给文本字段：

```json
PUT /multilingual-index
{
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "analyzer": "icu_analyzer"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 示例：使用 ICU 分析器分析文本

使用以下请求查看 `icu_analyzer` 如何处理多语言文本：

```json
POST /_analyze
{
  "analyzer": "icu_analyzer",
  "text": "東京は日本の首都です。OpenSearch supports advanced Unicode processing with café and naïve!"
}
```
{% include copy-curl.html %}

分析器在自然单词边界处对日文字符进行分词，并规范化带重音的拉丁字符。在此示例中，`café` 通过 Unicode 大小写折叠变为 `cafe`，`naïve` 变为 `naive`。响应演示了日文和英文文本的正确分割：

```json
{
  "tokens": [
    {
      "token": "東京",
      "start_offset": 0,
      "end_offset": 2,
      "type": "<IDEOGRAPHIC>",
      "position": 0
    },
    {
      "token": "は",
      "start_offset": 2,
      "end_offset": 3,
      "type": "<IDEOGRAPHIC>",
      "position": 1
    },
    {
      "token": "日本",
      "start_offset": 3,
      "end_offset": 5,
      "type": "<IDEOGRAPHIC>",
      "position": 2
    },
    {
      "token": "の",
      "start_offset": 5,
      "end_offset": 6,
      "type": "<IDEOGRAPHIC>",
      "position": 3
    },
    {
      "token": "首都",
      "start_offset": 6,
      "end_offset": 8,
      "type": "<IDEOGRAPHIC>",
      "position": 4
    },
    {
      "token": "てす",
      "start_offset": 8,
      "end_offset": 10,
      "type": "<IDEOGRAPHIC>",
      "position": 5
    },
    {
      "token": "opensearch",
      "start_offset": 11,
      "end_offset": 21,
      "type": "<ALPHANUM>",
      "position": 6
    },
    {
      "token": "supports",
      "start_offset": 22,
      "end_offset": 30,
      "type": "<ALPHANUM>",
      "position": 7
    },
    {
      "token": "advanced",
      "start_offset": 31,
      "end_offset": 39,
      "type": "<ALPHANUM>",
      "position": 8
    },
    {
      "token": "unicode",
      "start_offset": 40,
      "end_offset": 47,
      "type": "<ALPHANUM>",
      "position": 9
    },
    {
      "token": "processing",
      "start_offset": 48,
      "end_offset": 58,
      "type": "<ALPHANUM>",
      "position": 10
    },
    {
      "token": "with",
      "start_offset": 59,
      "end_offset": 63,
      "type": "<ALPHANUM>",
      "position": 11
    },
    {
      "token": "cafe",
      "start_offset": 64,
      "end_offset": 68,
      "type": "<ALPHANUM>",
      "position": 12
    },
    {
      "token": "and",
      "start_offset": 69,
      "end_offset": 72,
      "type": "<ALPHANUM>",
      "position": 13
    },
    {
      "token": "naive",
      "start_offset": 73,
      "end_offset": 78,
      "type": "<ALPHANUM>",
      "position": 14
    }
  ]
}
```

## 自定义 ICU 分析器

您可以使用具有特定配置的 ICU 组件创建自定义分析器：

```json
PUT /custom-icu-index
{
  "settings": {
    "analysis": {
      "analyzer": {
        "my_icu_analyzer": {
          "type": "custom",
          "tokenizer": "icu_tokenizer",
          "filter": [
            "icu_normalizer",
            "icu_folding"
          ]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "analyzer": "my_icu_analyzer"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 相关文档

- [ICU 分词器]({{site.url}}{{site.baseurl}}/analyzers/tokenizers/icu-tokenizer/) -- Unicode 文本分割
- [ICU 规范化字符过滤器]({{site.url}}{{site.baseurl}}/analyzers/character-filters/icu-normalization/) -- 字符级 Unicode 规范化
- [ICU 折叠词元过滤器]({{site.url}}{{site.baseurl}}/analyzers/token-filters/icu-folding/) -- 大小写折叠和变音符号删除
- [ICU 转换词元过滤器]({{site.url}}{{site.baseurl}}/analyzers/token-filters/icu-transform/) -- 音译和文本转换
- [ICU 排序规则关键字字段]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/icu-collation-keyword/) -- 特定语言的排序
- [CJK 分析器]({{site.url}}{{site.baseurl}}/analyzers/language-analyzers/cjk/) -- CJK 文本的替代方案
- [管理 OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/#installing-plugins) -- 插件安装指南
