---
layout: default
title: add_entries
parent: 处理器
grand_parent: 管道
nav_order: 40
---

# add_entries

`add_entries` 处理器向事件添加条目。

### 配置

你可以使用以下选项配置 `add_entries` 处理器。

| 选项 | 是否必需 | 描述 |
| :--- | :--- | :--- |
| `entries` | 是 | 要添加到事件的条目列表。 |
| `key` | 是 | 要添加的新条目的键。键的一些示例包括 `my_key`、`myKey` 和 `object/sub_Key`。 |
| `metadata_key` | 是 | 新元数据属性的键。参数必须是字面字符串键，而不是 JSON 指针。需要一个字符串键或 `metadata_key`。 |
| `format` | 否 | 用作新条目值的格式字符串，例如 `${key1}-${key2}`，其中 `key1` 和 `key2` 是事件中的现有键。如果未指定 `value` 或 `value_expression`，则此项必需。 |
| `value_expression` | 否 | 用作新条目值的表达式字符串。例如，`/key` 是事件中类型为数字、字符串或布尔值的现有键。表达式还可以包含返回数字/字符串/整数的函数。例如，当键是字符串时，`length(/key)` 将返回事件中键的长度。有关键的更多信息，请参阅[表达式语法](https://opensearch.org/docs/latest/data-prepper/pipelines/expression-syntax/)。 |
| `add_when` | 否 | [条件表达式](https://opensearch.org/docs/latest/data-prepper/pipelines/expression-syntax/)，例如 `/some-key == "test"'`，将被评估以确定是否对事件运行处理器。 |
| `value` | 是 | 要添加的新条目的值。你可以使用以下数据类型：字符串、布尔值、数字、null、嵌套对象和数组。 |
| `overwrite_if_key_exists` | 否 | 设置为 `true` 时，如果事件中已存在 `key`，则覆盖现有值。默认值为 `false`。 |

### 用法

要开始使用，请创建以下 `pipeline.yaml` 文件：

```yaml
pipeline:
  source:
    ...
  ....  
  processor:
    - add_entries:
        entries:
        - key: "newMessage"
          value: 3
          overwrite_if_key_exists: true
        - metadata_key: myMetadataKey
          value_expression: 'length("newMessage")'
          add_when: '/some_key == "test"'
  sink:
```
{% include copy.html %}


例如，当你的源包含以下事件记录时：

```json
{"message": "hello"}
```

然后使用示例管道运行 `add_entries` 处理器，它会向现有事件 `{"message": "hello"}` 添加新条目 `{"newMessage": 3}`，以便最终输出中的新事件包含两个条目：

```json
{"message": "hello", "newMessage": 3}
```

> 如果 `newMessage` 已存在，其现有值将被覆盖为 `3`。
