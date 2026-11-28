---
layout: default
title: parse_json 
parent: 处理器
grand_parent: 管道
nav_order: 80
---

# parse_json

`parse_json` 处理器为事件解析 JSON 数据，包括任何嵌套字段。处理器提取 JSON 指针数据并将输入事件添加到提取的字段中。


## 配置

你可以使用以下选项配置 `parse_json` 处理器。

| 选项 | 是否必需 | 类型 | 描述 |
| :--- | :--- | :--- | :--- | 
| `source` | 否 | 字符串 | `event` 中将被解析的字段。默认值为 `message`。 |
| `destination` | 否 | 字符串 | 解析后 JSON 的目标字段。默认为 `event` 的根目录。不能是 `""`、`/` 或任何仅包含空白的 `string`，因为这些不是有效的 `event` 字段。 |
| `pointer` | 否 | 字符串 | 指向要解析的字段的 JSON 指针。默认没有 `pointer`，这意味着整个 `source` 都会被解析。`pointer` 也可以访问 JSON 数组索引。如果 JSON 指针无效，则整个 `source` 数据将被解析到输出 `event` 中。如果指向的键已存在于 `event` 中且 `destination` 是根目录，则指针使用键的完整路径。 |

## 用法

要开始使用，请创建以下 `pipeline.yaml` 文件：

```yaml
parse-json-pipeline:
  source:
    ...
  ....  
  processor:
    - parse_json:
```

### 基本示例

要使用前面的配置测试 `parse_json` 处理器，请运行管道并将以下行粘贴到控制台中，然后在新行上输入 `exit`：

```
{"outer_key": {"inner_key": "inner_value"}}
```
{% include copy.html %}

`parse_json` 处理器将消息解析为以下格式：

```
{"message": {"outer_key": {"inner_key": "inner_value"}}", "outer_key":{"inner_key":"inner_value"}}}
```

### 使用 JSON 指针的示例

你可以通过在配置中指定 `pointer` 选项来使用 JSON 指针解析 JSON 数据的选择。要开始使用，请创建以下 `pipeline.yaml` 文件：

```yaml
parse-json-pipeline:
  source:
    ...
  ....  
  processor:
    - parse_json:
        pointer: "outer_key/inner_key"
```

要使用 pointer 选项测试 `parse_json` 处理器，请运行管道，将以下行粘贴到控制台中，然后在新行上输入 `exit`：

```
{"outer_key": {"inner_key": "inner_value"}}
```
{% include copy.html %}

处理器将消息解析为以下格式：

```
{"message": {"outer_key": {"inner_key": "inner_value"}}", "inner_key": "inner_value"}
```
