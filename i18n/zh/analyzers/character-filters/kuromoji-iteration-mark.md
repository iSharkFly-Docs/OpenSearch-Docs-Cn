---
layout: default
title: Kuromoji 迭代标记
parent: 字符过滤器
nav_order: 115
---

# Kuromoji 迭代标记字符过滤器

`kuromoji_iteration_mark` 字符过滤器通过用每个标记重复的字符替换标记来规范化日文水平迭代标记（odoriji）。日文书写使用迭代标记作为重复字符的简写：

- 々（汉字迭代标记）-- 不加更改地重复前面的汉字字符，因此 佐々木 变成 佐佐木。
- ゝ（平假名迭代标记）-- 不加更改地重复前面的平假名字符，因此 かゝ 变成 かか。
- ゞ（平假名浊音迭代标记）-- 重复前面的平假名字符并应用浊音（浊点）。前面的字符必须是清音，因此 みすゞ 变成 みすず，其中 す 被浊化为 ず。
- ヽ（片假名迭代标记）-- 不加更改地重复前面的片假名字符，因此 コヽア 变成 ココア。
- ヾ（片假名浊音迭代标记）-- 重复前面的片假名字符并应用浊音（浊点）。前面的字符必须是清音，因此 カヾ 变成 カガ。

在分词之前扩展这些标记可确保生成的词元是一致的，无论原始文本使用迭代标记还是拼写出重复的字符。

## 安装

`kuromoji_iteration_mark` 字符过滤器需要 `analysis-kuromoji` 插件。有关安装说明，请参阅 [Kuromoji 分析器]({{site.url}}{{site.baseurl}}/analyzers/language-analyzers/kuromoji/)。

## 参数

下表列出了 `kuromoji_iteration_mark` 字符过滤器的参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`normalize_kanji` | 布尔值 | 当为 `true` 时，规范化汉字迭代标记（々）。默认值为 `true`。
`normalize_kana` | 布尔值 | 当为 `true` 时，规范化假名迭代标记（ゞ、ヾ、ゝ 和 ヽ）。默认值为 `true`。

## 示例

以下示例创建一个带有使用 `kuromoji_iteration_mark` 字符过滤器的自定义分析器的索引：

```json
PUT /iteration-mark-index
{
  "settings": {
    "analysis": {
      "char_filter": {
        "iteration_mark_filter": {
          "type": "kuromoji_iteration_mark",
          "normalize_kanji": true,
          "normalize_kana": true
        }
      },
      "analyzer": {
        "iteration_mark_analyzer": {
          "type": "custom",
          "char_filter": ["iteration_mark_filter"],
          "tokenizer": "kuromoji_tokenizer"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

使用包含汉字迭代标记的文本测试分析器。名称 佐々木（Sasaki）使用 々 重复前面的汉字 佐：

```json
POST /iteration-mark-index/_analyze
{
  "analyzer": "iteration_mark_analyzer",
  "text": "佐々木さんは元気です"
}
```
{% include copy-curl.html %}

字符过滤器在分词之前将 佐々木 扩展为 佐佐木：

```json
{
  "tokens": [
    {
      "token": "佐佐木",
      "start_offset": 0,
      "end_offset": 3,
      "type": "word",
      "position": 0
    },
    {
      "token": "さん",
      "start_offset": 3,
      "end_offset": 5,
      "type": "word",
      "position": 1
    },
    {
      "token": "は",
      "start_offset": 5,
      "end_offset": 6,
      "type": "word",
      "position": 2
    },
    {
      "token": "元気",
      "start_offset": 6,
      "end_offset": 8,
      "type": "word",
      "position": 3
    },
    {
      "token": "です",
      "start_offset": 8,
      "end_offset": 10,
      "type": "word",
      "position": 4
    }
  ]
}
```

## 相关文档

- [Kuromoji 分析器]({{site.url}}{{site.baseurl}}/analyzers/language-analyzers/kuromoji/)
- [Kuromoji 分词器]({{site.url}}{{site.baseurl}}/analyzers/tokenizers/kuromoji/)
