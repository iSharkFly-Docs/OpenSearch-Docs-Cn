---
layout: default
title: 编解码器处理器组合
parent: 常见用例
nav_order: 10
---

# 编解码器处理器组合

在摄取时，[`s3` source]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/s3/) 接收的数据可以通过[编解码器]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/s3#codec)进行解析。编解码器在通过 Data Prepper 管道 [processor]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/processors/) 摄取之前，以特定格式压缩和解压缩大型数据集。

虽然大多数编解码器可以与大多数 processor 一起使用，但以下编解码器处理器组合在与以下输入类型一起使用时可以使你的管道更加高效。

## JSON 数组

[JSON 数组](https://json-schema.org/understanding-json-schema/reference/array)用于对不同类型的元素进行排序。由于 JSON 中需要数组，数组中包含的数据必须是表格形式的。

JSON 数组不需要 processor。

## NDJSON

与 JSON 数组不同，[NDJSON](https://www.npmjs.com/package/ndjson) 允许每行数据由换行符分隔，这意味着数据是按行处理而不是按数组处理。

NDJSON 输入类型使用 [newline]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/s3#newline-codec) 编解码器进行解析，该编解码器将每一行解析为单个日志事件。然后 [parse_json]({{site.url}}{{site.baseurl}}data-prepper/pipelines/configuration/processors/parse-json/) processor 将每行输出为单个事件。

## CSV

CSV 数据类型以表格形式输入数据。它可以不使用编解码器或 processor，但需要其中之一，例如，要么只使用 `csv` processor，要么只使用 `csv` 编解码器。

CSV 输入类型在与以下编解码器处理器组合一起使用时最有效。

### `csv` 编解码器

当 [`csv` 编解码器]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/s3#csv-codec)不使用 processor 时，它会自动从 CSV 检测标题并将其用于索引映射。

### `newline` 编解码器

[`newline` 编解码器]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/s3#newline-codec)将每行解析为单个日志事件。只有在配置了 `header_destination` 时，编解码器才会检测标题。然后 [csv]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/csv/) processor 将事件输出到列中。在 `newline` 编解码器中从 `header_destination` 检测到的标题可以在 `csv` processor 的 `column_names_source_key` 下使用。

## Parquet

[Apache Parquet](https://parquet.apache.org/docs/overview/) 是为 Hadoop 构建的列式存储格式。不使用编解码器时效率最高。但是，当与 [S3 Select]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sources/s3#using-s3_select-with-the-s3-source) 配置使用时可以获得良好的结果。

## Avro

[Apache Avro] 有助于简化流数据管道。当在 `s3` sink 中使用 [`avro` 编解码器]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/sinks/s3#avro-codec)时效率最高。
