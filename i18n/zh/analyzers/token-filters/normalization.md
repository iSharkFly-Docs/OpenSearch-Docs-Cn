---
title: 规范化
---

# Normalization token filter

The `normalization` token filter is designed to adjust and simplify text in a way that reduces variations, particularly variations in special characters. It is primarily used to handle variations in writing by standardizing characters in specific languages.

The following `normalization` token filters are available:

- [arabic_normalization](https://lucene.apache.org/core/9_9_2/analysis/common/org/apache/lucene/analysis/ar/ArabicNormalizationFilter.html)
- [german_normalization](https://lucene.apache.org/core/9_9_2/analysis/common/org/apache/lucene/analysis/de/GermanNormalizationFilter.html)
- [hindi_normalization](https://lucene.apache.org/core/9_9_2/analysis/common/org/apache/lucene/analysis/hi/HindiNormalizationFilter.html)
- [indic_normalization](https://lucene.apache.org/core/9_9_2/analysis/common/org/apache/lucene/analysis/in/IndicNormalizationFilter.html)
- [sorani_normalization](https://lucene.apache.org/core/9_9_2/analysis/common/org/apache/lucene/analysis/ckb/SoraniNormalizationFilter.html)
- [persian_normalization](https://lucene.apache.org/core/9_9_2/analysis/common/org/apache/lucene/analysis/fa/PersianNormalizationFilter.html)
- [scandinavian_normalization](https://lucene.apache.org/core/9_9_2/analysis/common/org/apache/lucene/analysis/miscellaneous/ScandinavianNormalizationFilter.html)
- [scandinavian_folding](https://lucene.apache.org/core/9_9_2/analysis/common/org/apache/lucene/analysis/miscellaneous/ScandinavianFoldingFilter.html)
- [serbian_normalization](https://lucene.apache.org/core/9_9_2/analysis/common/org/apache/lucene/analysis/sr/SerbianNormalizationFilter.html)

## 示例

The following example request creates a new index named `german_normalizer_example` and configures an analyzer with a `german_normalization` filter:

```json
PUT /german_normalizer_example
{
  "settings": {
    "analysis": {
      "filter": {
        "german_normalizer": {
          "type": "german_normalization"
        }
      },
      "analyzer": {
        "german_normalizer_analyzer": {
          "tokenizer": "standard",
          "filter": [
            "lowercase", 
            "german_normalizer"
          ]
        }
      }
    }
  }
}
```

## 生成的词元

使用以下请求检查使用该分析器生成的词元：

```json
POST /german_normalizer_example/_analyze
{
  "text": "Straße München",
  "analyzer": "german_normalizer_analyzer"
}
```

响应包含 the generated tokens:

```json
{
  "tokens": [
    {
      "token": "strasse",
      "start_offset": 0,
      "end_offset": 6,
      "type": "<ALPHANUM>",
      "position": 0
    },
    {
      "token": "munchen",
      "start_offset": 7,
      "end_offset": 14,
      "type": "<ALPHANUM>",
      "position": 1
    }
  ]
}
```
