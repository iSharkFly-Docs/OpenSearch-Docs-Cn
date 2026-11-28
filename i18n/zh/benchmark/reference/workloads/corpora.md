---
layout: default
title: corpora
parent: 工作负载参考
grand_parent: OpenSearch Benchmark 参考
nav_order: 70
redirect_from: /benchmark/workloads/corpora/
---

<!-- vale off -->
# corpora
<!-- vale on -->

`corpora` 元素包含工作负载使用的所有文档语料库。你可以通过复制和粘贴任何语料库定义在工作负载之间使用文档语料库。

## 示例

以下示例定义了一个名为 `movies` 的单一语料库，包含 `11658903` 个文档和 `1544799789` 未压缩字节：

```json
  "corpora": [
    {
      "name": "movies",
      "documents": [
        {
          "source-file": "movies-documents.json",
          "document-count": 11658903, # 从命令行获取文档数量
          "uncompressed-bytes": 1544799789 # 从命令行获取未压缩字节数
        }
      ]
    }
  ]
```

## 配置选项

使用以下选项配置 `corpora`。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`name` | 是 | 字符串 | 文档语料库的名称。由于 OpenSearch Benchmark 在其目录中使用此名称，请仅使用不带空格的小写名称。
`documents` | 是 | JSON 数组 | 文档文件数组。
`meta` | 否 | 字符串 | 包含语料库附加元数据的键值对映射。


`documents` 数组中的每个条目包含以下选项。

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`source-file` | 是 | 字符串 | 包含工作负载相应文档的文件名。在本地使用 OpenSearch Benchmark 时，文档包含在 JSON 文件中。提供 `base_url` 时，使用压缩文件格式：`.zip`、`.bz2`、`.gz`、`.tar`、`.tar.gz`、`.tgz` 或 `.tar.bz2`。压缩文件必须包含一个包含名称的 JSON 文件。
`document-count` | 是 | 整数 | `source-file` 中的文档数量，它决定哪个客户端索引与文档语料库的哪些部分相关。每个第 N 个客户端接收文档语料库的第 N 部分。当使用包含具有父子关系的文档的源时，请指定父文档的数量。
`base-url` | 否 | 字符串 | 指向根路径的 http(s)、Amazon Simple Storage Service（Amazon S3）或 Google Cloud Storage URL，OpenSearch Benchmark 可以从中获取相应的源文件。
`source-format` | 否 | 字符串 | 定义 OpenSearch Benchmark 用于解释 `source-file` 中指定数据文件的格式。仅支持 `bulk`。
`compressed-bytes` | 否 | 整数 | 压缩源文件的大小（以字节为单位），指示 OpenSearch Benchmark 下载多少数据。
`uncompressed-bytes` | 否 | 整数 | 解压缩后源文件的大小（以字节为单位），指示解压缩的源文件需要多少磁盘空间。
`target-index` | 否 | 字符串 | 定义 `bulk` 操作应该针对的索引名称。当 `indices` 元素中只定义了一个索引时，OpenSearch Benchmark 会自动派生此值。当 `includes-action-and-meta-data` 设置为 `true` 时，`target-index` 的值将被忽略。
`target-type` | 否 | 字符串 | 定义批量操作中目标索引的文档类型。当 `indices` 元素中只定义了一个索引且该索���只有一种类型时，OpenSearch Benchmark 会自动派生此值。当 `includes-action-and-meta-data` 设置为 `true` 时，`target-type` 的值将被忽略。
`includes-action-and-meta-data` | 否 | 布尔值 | 当设置为 `true` 时，表示文档的文件已经包含 `action` 行和 `meta-data` 行。当为 `false` 时，表示文档的文件仅包含文档。默认为 `false`。
`meta` | 否 | 字符串 | 包含语料库附加元数据的键值对映射。
