---
layout: default
title: copy_values 
parent: 处理器
grand_parent: 管道
nav_order: 48
---

# copy_values

`copy_values` 处理器在事件内复制值，是一个[变更事件]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/mutate-event/)处理器。

## 配置

你可以使用以下选项配置 `copy_values` 处理器。

| 选项 | 是否必需 | 描述 |
:--- | :--- | :---
| `entries` | 是 | 要在事件中复制的条目列表。 |
| `from_key` | 是 | 要复制的条目的键。 |
| `to_key` | 是 | 要添加的新条目的键。 |
| `overwrite_if_to_key_exists` | 否 | 设置为 `true` 时，如果事件中已存在 `key`，则覆盖现有值。默认值为 `false`。 |

## 用法

要开始使用，请创建以下 `pipeline.yaml` 文件：

```yaml
pipeline:
  source:
    ...
  ....  
  processor:
    - copy_values:
        entries:
        - from_key: "message"
          to_key: "newMessage"
          overwrite_if_to_key_exists: true
  sink:
```
{% include copy.html %}

接下来，创建一个名为 `logs_json.log` 的日志文件，并将 `pipeline.yaml` 文件中文件源的 `path` 替换为该文件路径。有关更多信息，请参阅[配置 Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/getting-started/#2-configuring-data-prepper)。

例如，在运行 `copy_values` 处理器之前，如果 `logs_json.log` 文件包含以下事件记录：

```json
{"message": "hello"}
```

当你运行此处理器时，它将消息解析为以下输出：

```json
{"message": "hello", "newMessage": "hello"}
```

如果 `newMessage` 已存在，其现有值将被 `value` 覆盖。
