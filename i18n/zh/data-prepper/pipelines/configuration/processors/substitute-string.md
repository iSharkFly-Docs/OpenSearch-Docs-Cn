---
layout: default
title: substitute_string
parent: 处理器
grand_parent: 管道
nav_order: 110
---

# substitute_string

`substitute_string` 处理器将键的值与正则表达式进行匹配，并用替换字符串替换所有匹配项。`substitute_string` 是一个[变更字符串](https://github.com/opensearch-project/data-prepper/tree/main/data-prepper-plugins/mutate-string-processors#mutate-string-processors)处理器。

## 配置

下表描述了可用于配置 `substitute_string` 处理器的选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
entries | 是 | 列表 | 条目列表。有效值为 `source`、`from` 和 `to`。
source | 不适用 | 不适用 | 要修改的键。
from | 不适用 | 不适用 | 要替换的正则表达式字符串。使用双引号时，特殊正则表达式字符（如 `[` 和 `]`）必须使用 `\\` 转义；使用单引号时使用 `\` 转义。有关更多信息，请参阅 [Java Patterns](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/regex/Pattern.html)。
to | 不适用 | 不适用 | 替换每个 `from` 匹配项的字符串。
