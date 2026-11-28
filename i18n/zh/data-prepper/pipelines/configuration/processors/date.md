---
layout: default
title: date
parent: 处理器
grand_parent: 管道
nav_order: 50
---

# date


`date` 处理器向事件添加默认时间戳、解析时间戳字段，并将时间戳信息转换为国际标准化组织 (ISO) 8601 格式。此时间戳信息可用作事件时间戳。

## 配置

下表描述了可用于配置 `date` 处理器的选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
match | 条件性 | 列表 | `key` 和 `patterns` 的列表，其中 patterns 是一个列表。match 列表只能有一个 `key` 和 `patterns`。没有默认值。此选项不能与 `from_time_received` 同时定义。如果需要使用两个选项，请在管道中包含多个 date 处理器。
from_time_received | 条件性 | 布尔值 | 用于从事件元数据向事件数据添加默认时间戳的布尔值，该时间戳是源接收事件的时间。默认值为 `false`。此选项不能与 `match` 同时定义。如果需要使用两个选项，请在管道中包含多个 date 处理器。
destination | 否 | 字符串 | 存储 date 处理器解析的时间戳的字段。可与 `match` 和 `from_time_received` 一起使用。默认值为 `@timestamp`。
source_timezone | 否 | 字符串 | 用于解析日期的时区。在无法从值中提取区域或偏移量的情况下使用。如果区域或偏移量是值的一部分，则忽略时区。在 **TZ database name** 列中查找所有可用时区 [数据库时区列表](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List)。
destination_timezone | 否 | 字符串 | 用于在 `destination` 字段中存储时间戳的时区。可用时区值与 `source_timestamp` 相同。
locale | 否 | 字符串 | 用于解析日期的区域设置。通常用于解析月份名称 (`MMM`)。它可以使用 IETF BCP 47 或 [Locale](https://docs.oracle.com/javase/8/docs/api/java/util/Locale.html) 对象的字符串表示形式包含语言、国家和变体字段。例如，IETF BCP 47 使用 `en-US`，Locale 的字符串表示使用 `en_US`。包含语言、国家和变体的完整区域设置字段列表可在 [语言子标签注册表](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) 中找到。默认值为 `Locale.ROOT`。

<!---## Configuration

Content will be added to this section.--->

## 指标

下表描述了常见的 [Abstract processor](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-api/src/main/java/org/opensearch/dataprepper/model/processor/AbstractProcessor.java) 指标。

| 指标名称 | 类型 | 描述 |
| ------------- | ---- | -----------|
| `recordsIn` | 计数器 | 表示进入管道组件的记录的指标。 |
| `recordsOut` | 计数器 | 表示从管道组件输出的记录的指标。 |
| `timeElapsed` | 计时器 | 表示管道组件执行期间经过时间的指标。 |

`date` 处理器包括以下自定义指标。

* `dateProcessingMatchSuccessCounter`：返回与 `match configuration` 选项指定的至少一个模式匹配的记录数。
* `dateProcessingMatchFailureCounter`：返回与 `patterns match` 配置选项指定的任何模式都不匹配的记录数。
