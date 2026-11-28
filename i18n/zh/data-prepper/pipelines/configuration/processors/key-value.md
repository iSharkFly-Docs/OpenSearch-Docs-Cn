---
layout: default
title: key_value
parent: 处理器
grand_parent: 管道
nav_order: 56
---

# key_value


你可以使用 `key_value` 处理器将指定字段解析为键值对。你可以使用以下选项自定义 `key_value` 处理器以解析字段信息。以下每个选项的类型都是 `string`。

| 选项 | 描述 | 示例 |
| :--- | :--- | :--- |
| source | 要解析的消息字段。可选。默认值为 `message`。 | 如果 `source` 是 `"message1"`，`{"message1": {"key1=value1"}, "message2": {"key2=value2"}}` 解析为 `{"message1": {"key1=value1"}, "message2": {"key2=value2"}, "parsed_message": {"key1": "value1"}}`。 |
| destination | 解析后源的目标字段。解析后的源会覆盖该键的现有数据。可选。如果 `destination` 设置为 `null`，解析后的字段将写入事件的根目录。默认值为 `parsed_message`。 | 如果 `destination` 是 `"parsed_data"`，`{"message": {"key1=value1"}}` 解析为 `{"message": {"key1=value1"}, "parsed_data": {"key1": "value1"}}`。 |
| field_delimiter_regex | 指定分隔键值对的分隔符的正则表达式。特殊正则表达式字符（如 `[` 和 `]`）必须使用 `\\` 转义。不能与 `field_split_characters` 同时定义。可选。如果未定义此选项，则使用 `field_split_characters`。 | 如果 `field_delimiter_regex` 是 `"&\\{2\\}"`，`{"key1=value1&&key2=value2"}` 解析为 `{"key1": "value1", "key2": "value2"}`。 |
| field_split_characters | 指定分隔键值对的分隔符的字符串。特殊正则表达式字符（如 `[` 和 `]`）必须使用 `\\` 转义。不能与 `field_delimiter_regex` 同时定义。可选。默认值为 `&`。 | 如果 `field_split_characters` 是 `"&&"`，`{"key1=value1&&key2=value2"}` 解析为 `{"key1": "value1", "key2": "value2"}`。 |
| key_value_delimiter_regex | 指定分隔键值对中键和值的分隔符的正则表达式。特殊正则表达式字符（如 `[` 和 `]`）必须使用 `\\` 转义。此选项不能与 `value_split_characters` 同时定义。可选。如果未定义此选项，则使用 `value_split_characters`。 | 如果 `key_value_delimiter_regex` 是 `"=\\{2\\}"`，`{"key1==value1"}` 解析为 `{"key1": "value1"}`。 |
| value_split_characters | 指定分隔键值对中键和值的分隔符的字符串。特殊正则表达式字符（如 `[` 和 `]`）必须使用 `\\` 转义。不能与 `key_value_delimiter_regex` 同时定义。可选。默认值为 `=`。 | 如果 `value_split_characters` 是 `"=="`，`{"key1==value1"}` 解析为 `{"key1": "value1"}`。 |
| non_match_value | 当键值对无法成功拆分时，键值对放置在 `key` 字段中，指定的值放置在 `value` 字段中。可选。默认值为 `null`。 | `key1value1&key2=value2` 解析为 `{"key1value1": null, "key2": "value2"}`。 |
| prefix | 要附加在所有键前面的前缀。可选。默认值为空字符串。 | 如果 `prefix` 是 `"custom"`，`{"key1=value1"}` 解析为 `{"customkey1": "value1"}`。|
| delete_key_regex | 指定要从键中删除的字符的正则表达式。特殊正则表达式字符（如 `[` 和 `]`）必须使用 `\\` 转义。不能为空字符串。可选。无默认值。 | 如果 `delete_key_regex` 是 `"\s"`，`{"key1 =value1"}` 解析为 `{"key1": "value1"}`。 |
| delete_value_regex | 指定要从值中删除的字符的正则表达式。特殊正则表达式字符（如 `[` 和 `]`）必须使用 `\\` 转义。不能为空字符串。可选。无默认值。 | 如果 `delete_value_regex` 是 `"\s"`，`{"key1=value1 "}` 解析为 `{"key1": "value1"}`。 |
| include_keys | 指定应添加用于解析的键的数组。默认情况下，将添加所有键。 | 如果 `include_keys` 是 `["key2"]`，`key1=value1&key2=value2` 将解析为 `{"key2": "value2"}`。 |
| exclude_keys | 指定不应添加到事件的已解析键的数组。默认情况下，不排除任何键。 | 如果 `exclude_keys` 是 `["key2"]`，`key1=value1&key2=value2` 将解析为 `{"key1": "value1"}`。 |
| default_values | 指定默认键及其值的映射，如果这些键在正在解析的源字段中不存在，则应添加到事件中。如果默认键已存在于消息中，则不更改该值。`include_keys` 过滤器将在 `default_values` 之前应用于消息。 | 如果 `default_values` 是 `{"defaultkey": "defaultvalue"}`，`key1=value1` 将解析为 `{"key1": "value1", "defaultkey": "defaultvalue"}`。<br /> 如果 `default_values` 是 `{"key1": "abc"}`，`key1=value1` 将解析为 `{"key1": "value1"}`。<br /> 如果 `include_keys` 是 `["key1"]` 且 `default_values` 是 `{"key2": "value2"}`，`key1=value1&key2=abc` 将解析为 `{"key1": "value1", "key2": "value2"}`。 |
| transform_key | 何时将键转换为小写、大写或首字母大写。 | 如果 `transform_key` 是 `lowercase`，`{"Key1=value1"}` 将解析为 `{"key1": "value1"}`。<br /> 如果 `transform_key` 是 `uppercase`，`{"key1=value1"}` 将解析为 `{"KEY1": "value1"}`。<br /> 如果 `transform_key` 是 `capitalize`，`{"key1=value1"}` 将解析为 `{"Key1": "value1"}`。 |
| whitespace | 指定对配置的值分隔序列周围不必要空白的接受是宽松还是严格。默认为 `lenient`。 | 如果 `whitespace` 是 `"lenient"`，`{"key1  =  value1"}` 将解析为 `{"key1  ": "  value1"}`。如果 `whitespace` 是 `"strict"`，`{"key1  =  value1"}` 将解析为 `{"key1": "value1"}`。 |
| skip_duplicate_values | 用于删除重复键值对的布尔选项。设置为 `true` 时，只保留一个唯一的键值对。默认为 `false`。 | 如果 `skip_duplicate_values` 是 `false`，`{"key1=value1&key1=value1"}` 将解析为 `{"key1": ["value1", "value1"]}`。如果 `skip_duplicate_values` 是 `true`，`{"key1=value1&key1=value1"}` 将解析为 `{"key1": "value1"}`。 |
| remove_brackets | 指定是否将方括号、尖括号和圆括号视为应从值中删除的值"包装器"。默认为 `false`。 | 如果 `remove_brackets` 是 `true`，`{"key1=(value1)"}` 将解析为 `{"key1": value1}`。如果 `remove_brackets` 是 `false`，`{"key1=(value1)"}` 将解析为 `{"key1": "(value1)"}`。 |
| recursive | 指定是否递归地从值中获取额外的键值对。额外的键值对将存储为根键的子键。默认为 `false`。递归解析的级别必须由不同的括号定义每个级别：`[]`、`()` 和 `<>`，按此顺序。指定的任何其他配置将仅应用于最外层的键。<br />当 `recursive` 为 `true` 时：<br /> `remove_brackets` 不能同时为 `true`；<br />`skip_duplicate_values` 将始终为 `true`；<br />`whitespace` 将始终为 `"strict"`。 | 如果 `recursive` 为 true，`{"item1=[item1-subitem1=item1-subitem1-value&item1-subitem2=(item1-subitem2-subitem2A=item1-subitem2-subitem2A-value&item1-subitem2-subitem2B=item1-subitem2-subitem2B-value)]&item2=item2-value"}` 将解析为 `{"item1": {"item1-subitem1": "item1-subitem1-value", "item1-subitem2" {"item1-subitem2-subitem2A": "item1-subitem2-subitem2A-value", "item1-subitem2-subitem2B": "item1-subitem2-subitem2B-value"}}}`。 |
| overwrite_if_destination_exists | 指定当将解析后的字段写入事件时是否覆盖存在键冲突的现有字段。默认为 `true`。 | 如果 `overwrite_if_destination_exists` 为 `true` 且 destination 为 `null`，`{"key1": "old_value", "message": "key1=new_value"}` 将解析为 `{"key1": "new_value", "message": "key1=new_value"}`。 |
| tags_on_failure | 当 `kv` 操作在处理器内导致运行时异常时，操作会安全停止而不会使处理器崩溃，并且事件会被标记上提供的标签。 | 如果 `tags_on_failure` 设置为 `["keyvalueprocessor_failure"]`，在运行时异常的情况下，`{"tags": ["keyvalueprocessor_failure"]}` 将添加到事件的元数据中。 |



<!--- ## Configuration

Content will be added to this section.

## Metrics

Content will be added to this section. --->
