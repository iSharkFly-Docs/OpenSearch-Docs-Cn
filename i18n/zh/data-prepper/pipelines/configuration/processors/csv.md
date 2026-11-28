---
layout: default
title: csv 
parent: 处理器
grand_parent: 管道
nav_order: 49
---

# csv

`csv` 处理器将事件中的逗号分隔值 (CSV) 解析为列。

## 配置

下表描述了可用于配置 `csv` 处理器的选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
source | 否 | 字符串 | 事件中将被解析的字段。默认值为 `message`。
quote_character | 否 | 字符串 | 用作单列数据文本限定符的字符。默认值为 `"`。
delimiter | 否 | 字符串 | 分隔每列的字符。默认值为 `,`。
delete_header | 否 | 布尔值 | 如果指定，事件标题（`column_names_source_key`）在事件解析后被删除。如果没有事件标题，则不执行任何操作。默认值为 true。
column_names_source_key | 否 | 字符串 | 事件中指定 CSV 列名的字段，将自动检测。如果需要额外的列名，列名将根据其索引自动生成。如果也定义了 `column_names`，`column_names_source_key` 中的标题也可用于生成事件字段。如果此字段中指定的列太少，剩余的列名将自动生成。如果此字段中指定的列名太多，CSV 处理器将省略额外的列名。
column_names | 否 | 列表 | 用户指定的 CSV 列名。如果 CSV 记录中没有数据列且未定义 `column_names_source_key`，默认值为 `[column1, column2, ..., columnN]`。如果定义了 `column_names_source_key`，`column_names_source_key` 中的标题将生成事件字段。如果此字段中指定的列太少，剩余的列名将自动生成。如果此字段中指定的列名太多，CSV 处理器将省略额外的列名。

## 用法

根据 CSV 列的格式，将以下示例添加到你的 `pipelines.yaml` 文件中。

### 用户指定的列名

以下示例 `pipelines.yaml` 配置指向名为 `ingest.csv` 的文件作为源。然后，`csv` 处理器使用 `column_names` 设置中指定的列名从 `.csv` 文件解析数据，如以下示例所示：

```yaml
csv-pipeline:
  source:
    file:
      path: "/full/path/to/ingest.csv"
      record_type: "event"
  processor:
    - csv:
        column_names: ["col1", "col2"]
  sink:
    - stdout:
```
{% include copy.html %}


运行时，处理器将解析消息。虽然处理器设置中只指定了两个列名，但第三个列名会自动生成，因为 `ingest.csv` 中包含的数据包括三列 `1,2,3`：

```
{"message": "1,2,3", "col1": "1", "col2": "2", "column3": "3"}
```
### 自动检测列名

以下配置自动检测通过 [`s3 source`]({{site.url}}{{site.baseurl}}//data-prepper/pipelines/configuration/sources/s3/) 摄取的 CSV 文件的标题：

```yaml
csv-s3-pipeline:
  source:
    s3:
      notification_type: "sqs"
      codec:
        newline:
          skip_lines: 1
          header_destination: "header"
      compression: none
      sqs:
        queue_url: "https://sqs.<region>.amazonaws.com/<account id>/<queue name>"
      aws:
        region: "<region>"
  processor:
    - csv:
        column_names_source_key: "header"
  sink:
    - stdout:
```
{% include copy.html %}


例如，如果 Amazon Simple Queue Service (Amazon SQS) 队列附加到的 Amazon Simple Storage Service (Amazon S3) 存储桶中的 `ingest.csv` 文件包含以下数据：

```
Should,skip,this,line
a,b,c
1,2,3
```

那么 `csv` 处理器将采用以下事件：

```json
{"header": "a,b,c", "message": "1,2,3"}
```

然后，处理器将事件解析为以下输出。因为 `delete_header` 默认为 `true`，标题 `a,b,c` 将从输出中删除：
```json
{"message": "1,2,3", "a": "1", "b": "2", "c": "3"}
```

## 指标

下表描述了常见的 [Abstract processor](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-api/src/main/java/org/opensearch/dataprepper/model/processor/AbstractProcessor.java) 指标。

| 指标名称 | 类型 | 描述 |
| ------------- | ---- | -----------|
| `recordsIn` | 计数器 | 表示进入管道组件的记录的指标。 |
| `recordsOut` | 计数器 | 表示从管道组件输出的记录的指标。 |
| `timeElapsed` | 计时器 | 表示管道组件执行期间经过时间的指标。 |

`csv` 处理器包括以下自定义指标。

**计数器**

`csv` 处理器包括以下计数器指标：

* `csvInvalidEvents`：无效事件的数量，通常由事件本身中未闭合的引号引起。Data Prepper 在解析无效事件时会抛出异常。
