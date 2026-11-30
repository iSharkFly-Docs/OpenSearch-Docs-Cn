---
layout: default
title: 语言分析器
nav_order: 140
parent: 分析器
has_children: true
has_toc: true
redirect_from:
  - /query-dsl/analyzers/language-analyzers/
  - /analyzers/language-analyzers/
---

# 语言分析器

OpenSearch 支持以下语言分析器：
`arabic`、`armenian`、`basque`、`bengali`、`brazilian`、`bulgarian`、`catalan`、`czech`、`danish`、`dutch`、`english`、`estonian`、`finnish`、`french`、`galician`、`german`、`greek`、`hindi`、`hungarian`、`indonesian`、`irish`、`italian`、[`kuromoji`]({{site.url}}{{site.baseurl}}/analyzers/language-analyzers/kuromoji/)（日语分析器；需要插件）、`latvian`、`lithuanian`、`norwegian`、`persian`、[`polish`]({{site.url}}{{site.baseurl}}/analyzers/language-analyzers/polish/)（需要插件）、`portuguese`、`romanian`、`russian`、`sorani`、`spanish`、`swedish`、`thai`、`turkish` 和 [`ukrainian`]({{site.url}}{{site.baseurl}}/analyzers/language-analyzers/ukrainian/)（需要插件）。

对于具有高级 Unicode 支持的多语言文本处理，OpenSearch 还提供 [`icu_analyzer`]({{site.url}}{{site.baseurl}}/analyzers/language-analyzers/icu/)，它为具有复杂脚本的语言（例如中文、日语、韩语、泰语和阿拉伯语）提供卓越的文本分割（需要 `analysis-icu` 插件）。

要在映射索引时使用分析器，请在查询中指定值。例如，要使用法语分析器映射索引，请在分析器字段中指定 `french` 值：

```json
 "analyzer": "french"
```

#### 示例请求

以下查询指定一个索引 `my-index`，其中 `content` 字段配置为多字段，子字段名为 `french`，并使用 `french` 语言分析器配置：

```json
PUT my-index
{
  "mappings": {
    "properties": {
      "content": { 
        "type": "text",
        "fields": {
          "french": { 
            "type": "text",
            "analyzer": "french"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

也可以使用以下查询为整个索引配置默认 `french` 分析器：

```json
PUT my-index
{
  "settings": {
    "analysis": {
      "analyzer": {
        "default": {
          "type": "french"
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "content": {
        "type": "text"
      },
      "title": {
        "type": "text"
      },
      "description": {
        "type": "text"
      }
    }
  }
}
```
{% include copy-curl.html %}

要搜索用多种语言编写的文档，您可以在摄取期间检测每个文档的语言，并将其文本复制到使用匹配语言分析器的字段。有关完整示例，请参阅[识别多语言搜索的文档语言]({{site.url}}{{site.baseurl}}/tutorials/language-identification/)。

## 词干排除

您可以通过提供应从词干提取中排除的小写单词列表，将词干排除应用于任何语言分析器。在内部，OpenSearch 使用 `keyword_marker` 词元过滤器将这些单词标记为关键词，确保它们不会被词干提取。

## 词干排除示例

使用以下请求配置 `stem_exclusion`：

```json
PUT index_with_stem_exclusion_english_analyzer
{
  "settings": {
    "analysis": {
      "analyzer": {
        "stem_exclusion_english_analyzer":{
          "type":"english",
          "stem_exclusion": ["manager", "management"]
        }
      }
    }
  }
}
```
{% include copy-curl.html %}


## 自定义分析器的词干排除

所有语言分析器都由特定于特定语言的分词器和词元过滤器组成。如果您想实现带有词干排除的语言分析器的自定义版本，则需要配置 `keyword_marker` 词元过滤器，并在 `keywords` 参数中列出从词干提取中排除的单词：

```json
PUT index_with_keyword_marker_analyzer
{
  "settings": {
    "analysis": {
      "filter": {
        "protected_keywords_filter": {
          "type": "keyword_marker",
          "keywords": ["Apple", "OpenSearch"]
        }
      },
      "analyzer": {
        "custom_english_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": [
            "lowercase",
            "protected_keywords_filter",
            "english_stemmer"
          ]
        }
      }
    }
  }
}
```
{% include copy-curl.html %}
