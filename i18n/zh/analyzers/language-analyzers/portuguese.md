---
layout: default
title: 葡萄牙语
parent: 语言分析器
grand_parent: 分析器
nav_order: 260
---

# 葡萄牙语分析器

可以使用以下命令将内置的 `portuguese` 分析器应用于文本字段：

```json
PUT /portuguese-index
{
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "analyzer": "portuguese"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 词干排除

您可以使用以下命令将 `stem_exclusion` 与此语言分析器一起使用：

```json
PUT index_with_stem_exclusion_portuguese_analyzer
{
  "settings": {
    "analysis": {
      "analyzer": {
        "stem_exclusion_portuguese_analyzer": {
          "type": "portuguese",
          "stem_exclusion": ["autoridade", "aprovação"]
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

## 葡萄牙语分析器 internals

`portuguese` 分析器使用以下组件构建：

- 分词器： `standard`

- 词元过滤器：
  - lowercase
  - stop (Portuguese)
  - keyword
  - stemmer (Portuguese)

## 自定义葡萄牙语分析器

您可以使用以下命令创建自定义葡萄牙语分析器：

```json
PUT /portuguese-index
{
  "settings": {
    "analysis": {
      "filter": {
        "portuguese_stop": {
          "type": "stop",
          "stopwords": "_portuguese_"
        },
        "portuguese_stemmer": {
          "type": "stemmer",
          "language": "light_portuguese"
        },
        "portuguese_keywords": {
          "type": "keyword_marker",
          "keywords": []
        }
      },
      "analyzer": {
        "portuguese_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": [
            "lowercase",
            "portuguese_stop",
            "portuguese_keywords",
            "portuguese_stemmer"
          ]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "analyzer": "portuguese_analyzer"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 生成的词元

使用以下请求检查使用该分析器生成的词元：

```json
POST /portuguese-index/_analyze
{
  "field": "content",
  "text": "Os estudantes estudam nas universidades brasileiras. Seus números são 123456."
}
```
{% include copy-curl.html %}

响应包含生成的词元：

```json
{
  "tokens": [
    {
      "token": "estudant",
      "start_offset": 3,
      "end_offset": 13,
      "type": "<ALPHANUM>",
      "position": 1
    },
    {
      "token": "estudam",
      "start_offset": 14,
      "end_offset": 21,
      "type": "<ALPHANUM>",
      "position": 2
    },
    {
      "token": "universidad",
      "start_offset": 26,
      "end_offset": 39,
      "type": "<ALPHANUM>",
      "position": 4
    },
    {
      "token": "brasileir",
      "start_offset": 40,
      "end_offset": 51,
      "type": "<ALPHANUM>",
      "position": 5
    },
    {
      "token": "numer",
      "start_offset": 58,
      "end_offset": 65,
      "type": "<ALPHANUM>",
      "position": 7
    },
    {
      "token": "123456",
      "start_offset": 70,
      "end_offset": 76,
      "type": "<NUM>",
      "position": 9
    }
  ]
}
```