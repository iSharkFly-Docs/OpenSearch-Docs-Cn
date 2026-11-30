---
layout: default
title: 土耳其语
parent: 语言分析器
grand_parent: 分析器
nav_order: 330
---

# 土耳其语分析器

可以使用以下命令将内置的 `turkish` 分析器应用于文本字段：

```json
PUT /turkish-index
{
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "analyzer": "turkish"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 词干排除

您可以使用以下命令将 `stem_exclusion` 与此语言分析器一起使用：

```json
PUT index_with_stem_exclusion_turkish_analyzer
{
  "settings": {
    "analysis": {
      "analyzer": {
        "stem_exclusion_turkish_analyzer": {
          "type": "turkish",
          "stem_exclusion": ["otorite", "onay"]
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

## 土耳其语分析器 internals

`turkish` 分析器使用以下组件构建：

- 分词器： `standard`

- 词元过滤器：
  - apostrophe
  - lowercase (Turkish)
  - stop (Turkish)
  - keyword
  - stemmer (Turkish)

## 自定义土耳其语分析器

您可以使用以下命令创建自定义土耳其语分析器：

```json
PUT /turkish-index
{
  "settings": {
    "analysis": {
      "filter": {
        "turkish_stop": {
          "type": "stop",
          "stopwords": "_turkish_"
        },
        "turkish_stemmer": {
          "type": "stemmer",
          "language": "turkish"
        },
        "turkish_lowercase": {
          "type":       "lowercase",
          "language":   "turkish"
        },
        "turkish_keywords": {
          "type": "keyword_marker",
          "keywords": []
        }
      },
      "analyzer": {
        "turkish_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": [
            "apostrophe",
            "turkish_lowercase",
            "turkish_stop",
            "turkish_keywords",
            "turkish_stemmer"
          ]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "analyzer": "turkish_analyzer"
      }
    }
  }
}
```
{% include copy-curl.html %}

## 生成的词元

使用以下请求检查使用该分析器生成的词元：

```json
POST /turkish-index/_analyze
{
  "field": "content",
  "text": "Öğrenciler Türk üniversitelerinde öğrenim görüyor. Numara 123456."
}
```
{% include copy-curl.html %}

响应包含生成的词元：

```json
{
  "tokens": [
    {"token": "öğrenci","start_offset": 0,"end_offset": 10,"type": "<ALPHANUM>","position": 0},
    {"token": "türk","start_offset": 11,"end_offset": 15,"type": "<ALPHANUM>","position": 1},
    {"token": "üniversite","start_offset": 16,"end_offset": 33,"type": "<ALPHANUM>","position": 2},
    {"token": "öğre","start_offset": 34,"end_offset": 41,"type": "<ALPHANUM>","position": 3},
    {"token": "görüyor","start_offset": 42,"end_offset": 49,"type": "<ALPHANUM>","position": 4},
    {"token": "numar","start_offset": 51,"end_offset": 57,"type": "<ALPHANUM>","position": 5},
    {"token": "123456","start_offset": 58,"end_offset": 64,"type": "<NUM>","position": 6}
  ]
}
```