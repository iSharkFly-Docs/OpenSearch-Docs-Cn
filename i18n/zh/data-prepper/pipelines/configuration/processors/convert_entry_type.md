---
layout: default
title: convert_entry_type
parent: 处理器
grand_parent: 管道
nav_order: 47
---

# convert_entry_type

`convert_entry_type` 处理器将事件中与指定键关联的值类型转换为指定类型。它是一个类型转换处理器，可更改事件中某些字段的类型。某些数据必须转换为不同的类型，例如整数转换为双精度数，或字符串转换为整数，以便通过基于条件的处理器传递事件或执行条件路由。

## 配置

你可以使用以下选项配置 `convert_entry_type` 处理器。

| 选项 | 是否必需 | 描述 |
| :--- | :--- | :--- |
| `key`| 是 | 需要转换为不同类型的值的键。 |
| `type` | 否 | 键值对的目标类型。可能的值为 `integer`、`double`、`string` 和 `Boolean`。默认值为 `integer`。 |

## 用法

要开始使用，请创建以下 `pipeline.yaml` 文件：

```yaml
type-conv-pipeline:
  source:
    ...
  ....  
  processor:
    - convert_entry_type:
        key: "response_status"
        type: "integer"
```
{% include copy.html %}

接下来，创建一个名为 `logs_json.log` 的日志文件，并将 `pipeline.yaml` 文件中文件源的 `path` 替换为该文件路径。有关更多信息，请参阅[配置 Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/getting-started/#2-configuring-data-prepper)。

例如，在运行 `convert_entry_type` 处理器之前，如果 `logs_json.log` 文件包含以下事件记录：


```json
{"message": "value", "response_status":"200"}
```

`convert_entry_type` 处理器将收到的输出转换为以下输出，其中 `response_status` 值的类型从字符串更改为整数：

```json
{"message":"value","response_status":200}
```
