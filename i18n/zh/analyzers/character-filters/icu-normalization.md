---
layout: default
title: ICU 规范化
parent: 字符过滤器
nav_order: 110
---

# ICU 规范化字符过滤器

`icu_normalizer` 字符过滤器通过应用 [Unicode 标准附件 #15](http://unicode.org/reports/tr15/) 中定义的规范化模式之一，将文本转换为规范的 Unicode 形式。此过程在分词之前标准化字符表示，确保等效字符被一致地处理。

## 安装

`icu_normalizer` 字符过滤器需要 `analysis-icu` 插件。有关安装说明，请参阅 [ICU 分析器]({{site.url}}{{site.baseurl}}/analyzers/language-analyzers/icu/)。

## 规范化模式

该字符过滤器支持以下 Unicode 规范化形式：

- `nfc`（规范分解，然后规范组合）：分解组合字符，然后按标准顺序重新组合它们。这是最常见的规范化形式。
- `nfd`（规范分解）：将组合字符分解为其组成部分。例如，`é` 变成 `e` + 组合尖音符。
- `nfkc`（兼容性分解，然后规范组合）：应用兼容性分解（将视觉上相似的字符转换为标准形式），然后规范组合。
- `nfkc_cf`（默认）：应用带有大小写折叠的 NFKC 规范化。此模式规范化字符表示和大小写。

## 参数

下表列出了 `icu_normalizer` 字符过滤器的参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`name` | 字符串 | 要应用的 Unicode 规范化形式。有效值为 `nfc`、`nfd`、`nfkc` 和 `nfkc_cf`。默认值为 `nfkc_cf`。
`mode` | 字符串 | 规范化模式。有效值为 `compose`（默认）和 `decompose`。当指定 `decompose` 时，`nfc` 变为 `nfd`，`nfkc` 变为 `nfkd`。
`unicode_set_filter` | 字符串 | 指定要规范化哪些字符的 [UnicodeSet](https://unicode-org.github.io/icu/userguide/strings/unicodeset.html) 表达式。可选。如果未指定，则规范化所有字符。

## 示例：默认规范化

以下示例演示使用默认的 `nfkc_cf` 规范化：

```json
PUT /icu-norm-default
{
  "settings": {
    "analysis": {
      "analyzer": {
        "default_icu_normalizer": {
          "tokenizer": "keyword",
          "char_filter": ["icu_normalizer"]
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

使用包含连字和大小写变体的文本测试规范化器：

```json
POST /icu-norm-default/_analyze
{
  "analyzer": "default_icu_normalizer",
  "text": "ﬁnancial AFFAIRS"
}
```
{% include copy-curl.html %}

响应显示规范化和大小写折叠：

```json
{
  "tokens": [
    {
      "token": "financial affairs",
      "start_offset": 0,
      "end_offset": 16,
      "type": "word",
      "position": 0
    }
  ]
}
```

## 示例：NFD（分解）规范化

以下示例通过将 `mode` 设置为 `decompose` 来配置 NFD 规范化：

```json
PUT /icu-norm-nfd
{
  "settings": {
    "analysis": {
      "char_filter": {
        "nfd_normalizer": {
          "type": "icu_normalizer",
          "name": "nfc",
          "mode": "decompose"
        }
      },
      "analyzer": {
        "nfd_analyzer": {
          "tokenizer": "keyword",
          "char_filter": ["nfd_normalizer"]
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

使用重音字符测试：

```json
POST /icu-norm-nfd/_analyze
{
  "analyzer": "nfd_analyzer",
  "text": "café"
}
```
{% include copy-curl.html %}

NFD 规范化分解重音字符：

```json
{
  "tokens": [
    {
      "token": "café",
      "start_offset": 0,
      "end_offset": 4,
      "type": "word",
      "position": 0
    }
  ]
}
```

注意：虽然视觉表示看起来相同，但底层字符编码已从单个预组合字符更改为单独的基本字符和组合字符。
{: .note}

## 示例：使用 unicode_set_filter 的选择性规范化

您可以使用 `unicode_set_filter` 参数将规范化限制为特定字符范围：

```json
PUT /icu-norm-selective
{
  "settings": {
    "analysis": {
      "char_filter": {
        "latin_only_normalizer": {
          "type": "icu_normalizer",
          "name": "nfkc_cf",
          "unicode_set_filter": "[\\u0000-\\u024F]"
        }
      },
      "analyzer": {
        "selective_normalizer": {
          "tokenizer": "keyword",
          "char_filter": ["latin_only_normalizer"]
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

此配置仅规范化拉丁字符（Unicode 范围 U+0000 至 U+024F），使其他脚本保持不变。

## 相关文档

- [ICU 分析器]({{site.url}}{{site.baseurl}}/analyzers/language-analyzers/icu/)
- [ICU 分词器]({{site.url}}{{site.baseurl}}/analyzers/tokenizers/icu-tokenizer/)
- [ICU 折叠词元过滤器]({{site.url}}{{site.baseurl}}/analyzers/token-filters/icu-folding/)
