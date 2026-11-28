---
layout: default
title: list_to_map 
parent: 处理器
grand_parent: 管道
nav_order: 58
---

# list_to_map

`list_to_map` 处理器将事件中的对象列表（其中每个对象包含一个 `key` 字段）转换为目标键的映射。

## 配置

下表描述了用于生成映射目标键的配置选项。

选项 | 是否必需 | 类型 | 描述
:--- | :--- | :--- | :---
`key` | 是 | 字符串 | 要提取为生成映射中键的字段的键。
`source` | 是 | 字符串 | 包含 `key` 字段的对象列表，将被转换为生成映射的键。
`target` | 否 | 字符串 | 生成映射的目标。未指定时，生成的映射将放置在根节点中。
`value_key` | 否 | 字符串 | 指定时，源列表中包含的对象中具有 `value_key` 的值将被提取，并根据生成的映射转换为此选项指定的值。未指定时，源列表中包含的对象在映射时保留其原始值。
`flatten` | 否 | 布尔值 | 当为 `true` 时，生成的映射输出中的值根据 `flattened_element` 展平为单个项目。否则，映射到生成映射值的对象显示为列表。
`flattened_element` | 条件性 | 字符串 | 当 `flatten` 设置为 `true` 时要保留的元素，可以是 `first` 或 `last`。

## 用法

以下示例展示了如何在自己的源上使用处理器之前测试 `list_to_map` 处理器的用法。

创建一个名为 `logs_json.log` 的源文件。因为 `file` 源将 `.log` 文件中的每一行读取为一个事件，所以即使对象列表包含多个对象，它也显示为一行：

```json
{"mylist":[{"name":"a","value":"val-a"},{"name":"b","value":"val-b1"},{"name":"b",  "value":"val-b2"},{"name":"c","value":"val-c"}]}
```
{% include copy.html %}

接下来，创建一个 `pipeline.yaml` 文件，通过指向 `.log` 文件的正确路径，使用 `logs_json.log` 文件作为 `source`：

```yaml
pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - list_to_map:
        key: "name"
        source: "mylist"
        value_key: "value"
        flatten: true
  sink:
    - stdout:
```
{% include copy.html %}

运行管道。如果成功，处理器返回生成的映射，其中对象根据其 `value_key` 进行映射。与原始源类似（包含一行因此一个事件），处理器返回以下 JSON 作为一行。为了可读性，以下示例和所有后续 JSON 示例已调整为跨多行：

```json
{
  "mylist": [
    {
      "name": "a",
      "value": "val-a"
    },
    {
      "name": "b",
      "value": "val-b1"
    },
    {
      "name": "b",
      "value": "val-b2"
    },
    {
      "name": "c",
      "value": "val-c"
    }
  ],
  "a": "val-a",
  "b": "val-b1",
  "c": "val-c"
}
```

### 示例：映射设置为 `target`

以下示例 `pipeline.yaml` 文件展示了设置为指定目标 `mymap` 的 `list_to_map` 处理器：

```yaml
pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - list_to_map:
        key: "name"
        source: "mylist"
        target: "mymap"
        value_key: "value"
        flatten: true
  sink:
    - stdout:
```
{% include copy.html %}

生成的映射显示在目标键下：

```json
{
  "mylist": [
    {
      "name": "a",
      "value": "val-a"
    },
    {
      "name": "b",
      "value": "val-b1"
    },
    {
      "name": "b",
      "value": "val-b2"
    },
    {
      "name": "c",
      "value": "val-c"
    }
  ],
  "mymap": {
    "a": "val-a",
    "b": "val-b1",
    "c": "val-c"
  }
}
```

### 示例：未指定 `value_key`

以下示例 `pipeline.yaml` 文件展示了未指定 `value_key` 的 `list_to_map` 处理器。因为 `key` 设置为 `name`，处理器提取对象名称用作映射中的键。

```yaml
pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - list_to_map:
        key: "name"
        source: "mylist"
        flatten: true
  sink:
    - stdout:
```
{% include copy.html %}

生成映射的值显示为来自 `.log` 源的原始对象，如以下示例响应所示：

```json
{
  "mylist": [
    {
      "name": "a",
      "value": "val-a"
    },
    {
      "name": "b",
      "value": "val-b1"
    },
    {
      "name": "b",
      "value": "val-b2"
    },
    {
      "name": "c",
      "value": "val-c"
    }
  ],
  "a": {
    "name": "a",
    "value": "val-a"
  },
  "b": {
    "name": "b",
    "value": "val-b1"
  },
  "c": {
    "name": "c",
    "value": "val-c"
  }
}
```

### 示例：`flattened_element` 设置为 `last`

以下示例 `pipeline.yaml` 文件将 `flattened_element` 设置为 last，因此根据每个值的最后一个元素展平处理器输出：

```yaml
pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - list_to_map:
        key: "name"
        source: "mylist"
        target: "mymap"
        value_key: "value"
        flatten: true
        flattened_element: "last"
  sink:
    - stdout:
```
{% include copy.html %}

处理器将对象 `b` 映射到值 `val-b2`，因为 `val-b2` 是对象 `b` 中的最后一个元素，如以下输出所示：

```json
{
  "mylist": [
    {
      "name": "a",
      "value": "val-a"
    },
    {
      "name": "b",
      "value": "val-b1"
    },
    {
      "name": "b",
      "value": "val-b2"
    },
    {
      "name": "c",
      "value": "val-c"
    }
  ],
  "a": "val-a",
  "b": "val-b2",
  "c": "val-c"
}
```


### 示例：`flatten` 设置为 false

以下示例 `pipeline.yaml` 文件将 `flatten` 设置为 `false`，导致处理器将生成映射的值输出为列表：

```yaml
pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - list_to_map:
        key: "name"
        source: "mylist"
        target: "mymap"
        value_key: "value"
        flatten: false
  sink:
    - stdout:
```
{% include copy.html %}

响应中的某些对象的值可能有多个元素，如以下响应所示：

```json
{
  "mylist": [
    {
      "name": "a",
      "value": "val-a"
    },
    {
      "name": "b",
      "value": "val-b1"
    },
    {
      "name": "b",
      "value": "val-b2"
    },
    {
      "name": "c",
      "value": "val-c"
    }
  ],
  "a": [
    "val-a"
  ],
  "b": [
    "val-b1",
    "val-b2"
  ],
  "c": [
    "val-c"
  ]
}
```
