---
layout: default
title: rename_keys
parent: 处理器
grand_parent: 管道
nav_order: 85
---

# rename_keys

`rename_keys` 处理器重命名事件中的键。

## 配置

你可以使用以下选项配置 `rename_keys` 处理器。

| 选项 | 是否必需 | 描述 |
| :--- | :--- | :--- |
| `entries` | 是 | 要重命名的事件条目列表。 |
| `from_key` | 是 | 要重命名的条目的键。 |
| `to_key` | 是 | 条目的新键。 |
| `overwrite_if_to_key_exists` | 否 | 设置为 `true` 时，如果事件中已存在 `key`，则覆盖现有值。默认值为 `false`。 |

## 用法

要开始使用，请创建以下 `pipeline.yaml` 文件：

```yaml
pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - rename_keys:
        entries:
        - from_key: "message"
          to_key: "newMessage"
          overwrite_if_to_key_exists: true
  sink:
    - stdout:
```
{% include copy.html %}


接下来，创建一个名为 `logs_json.log` 的日志文件，并将 `pipeline.yaml` 文件中文件源的 `path` 替换为该文件路径。有关更多信息，请参阅[配置 Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/getting-started/#2-configuring-data-prepper)。

例如，在运行 `rename_keys` 处理器之前，如果 `logs_json.log` 文件包含以下事件记录：

```json
{"message": "hello"}
```

当你运行 `rename_keys` 处理器时，它将消息解析为以下 "newMessage" 输出：

```json
{"newMessage": "hello"}
```

> 如果 `newMessage` 已存在，其现有值将被 `value` 覆盖。



## 特别注意事项

重命名操作按照 `pipeline.yaml` 文件中键值对条目的列出顺序进行。这意味着链式操作（键值对按顺序重命名）在 `rename_keys` 处理器中是隐式的。请参见以下示例 `pipeline.yaml` 文件：

```yaml
pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - rename_keys:
        entries:
        - from_key: "message"
          to_key: "message2"
        - from_key: "message2"
          to_key: "message3"
  sink:
    - stdout:
```

将以下内容添加到 `logs_json.log` 文件：

```json
{"message": "hello"}
```
{% include copy.html %}

`rename_keys` 处理器运行后，将出现以下输出：

```json
{"message3": "hello"}
```
