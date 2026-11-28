---
layout: default
title: split_string
parent: 处理器
grand_parent: 管道
nav_order: 100
---

# split_string


`split_string` 处理器使用分隔符将字段拆分为数组，是一个[变更字符串](https://github.com/opensearch-project/data-prepper/tree/main/data-prepper-plugins/mutate-string-processors#mutate-string-processors)处理器。下表描述了可用于配置 `split_string` 处理器的选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
entries | 是 | 列表 | 条目列表。有效值为 `source`、`delimiter` 和 `delimiter_regex`。
source | 不适用 | 不适用 | 要拆分的键。
delimiter | 否 | 不适用 | 负责拆分的分隔符。不能与 `delimiter_regex` 同时定义。必须定义 `delimiter` 或 `delimiter_regex` 其中之一。
delimiter_regex | 否 | 不适用 | 负责拆分的正则表达式字符串。不能与 `delimiter` 同时定义。必须定义 `delimiter` 或 `delimiter_regex` 其中之一。

<!---## Configuration

Content will be added to this section.

## Metrics

Content will be added to this section.--->
