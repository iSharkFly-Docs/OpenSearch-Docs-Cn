---
layout: default
title: Grok
parent: 处理器
grand_parent: 管道
nav_order: 54
---

# Grok

Grok 处理器使用模式匹配从非结构化数据中提取和结构化重要的键。

## 配置

下表描述了可以与 Grok 处理器一起使用的选项，以结构化你的数据并使数据更易于查询。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
break_on_match | 否 | 布尔值 | 指定是匹配所有模式还是在找到第一个成功匹配后停止。默认值为 `true`。
grok_when | 否 | 字符串 | 指定 `Grok` 处理器应在什么条件下执行匹配。默认为无条件。
keep_empty_captures | 否 | 布尔值 | 启用保留 `null` 捕获。默认值为 `false`。
keys_to_overwrite | 否 | 列表 | 指定如果存在具有相同键值的捕获，哪些现有键将被覆盖。默认值为 `[]`。
match | 否 | 映射 | 指定哪些键要与特定模式进行匹配。默认值为空主体。
named_captures_only | 否 | 布尔值 | 指定是否仅保留命名捕获。默认值为 `true`。
pattern_definitions | 否 | 映射 | 允许内联使用自定义模式。默认值为空主体。
patterns_directories | 否 | 列表 | 指定包含客户模式文件的目录路径。默认值为空列表。
pattern_files_glob | 否 | 字符串 | 指定要从 `pattern_directories` 指定的目录中使用哪些模式文件。默认值为 `*`。
target_key | 否 | 字符串 | 指定用于存储所有捕获的父级键。默认值为 `null`。
timeout_millis | 否 | 整数 | 匹配期间的最大时间量。设置为 `0` 禁用超时。默认值为 `30,000`。

<!---## Configuration

Content will be added to this section.--->

## 条件 grok

可以通过使用 `grok_when` 选项配置 Grok 处理器以条件方式运行。以下是使用 `grok_when` 的 Grok 处理器配置示例：
```
processor:
  - grok:
      grok_when: '/type == "ipv4"'
        match:
          message: ['%{IPV4:clientip} %{WORD:request} %{POSINT:bytes}']
  - grok:
      grok_when: '/type == "ipv6"'
        match:
          message: ['%{IPV6:clientip} %{WORD:request} %{POSINT:bytes}']
```
`grok_when` 选项可以接受条件表达式。此表达式在[表达式语法](https://opensearch.org/docs/latest/data-prepper/pipelines/expression-syntax/)文档中有详细说明。

## 指标

下表描述了常见的 [Abstract processor](https://github.com/opensearch-project/data-prepper/blob/main/data-prepper-api/src/main/java/org/opensearch/dataprepper/model/processor/AbstractProcessor.java) 指标。

| 指标名称 | 类型 | 描述 |
| ------------- | ---- | -----------|
| `recordsIn` | 计数器 | 表示进入管道组件的记录的指标。 |
| `recordsOut` | 计数器 | 表示从管道组件输出的记录的指标。 |
| `timeElapsed` | 计时器 | 表示管道组件执行期间经过时间的指标。 |

Grok 处理器包括以下自定义指标。

### 计数器

* `grokProcessingMismatch`：记录与 match 字段中指定的任何模式都不匹配的记录数。
* `grokProcessingMatch`：记录与 `match` 字段中至少一个模式匹配的记录数。
* `grokProcessingErrors`：记录处理错误的总数。
* `grokProcessingTimeouts`：记录匹配期间超时的记录总数。

### 计时器

* `grokProcessingTime`：单个记录与 `match` 模式匹配所花费的时间。`avg` 指标是此计时器最有用的指标，因为它提供了匹配记录所花费的平均时间。
