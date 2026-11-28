---
layout: default
title: delete_entries
parent: 处理器
grand_parent: 管道
nav_order: 51
---

# delete_entries

`delete_entries` 处理器从事件中删除条目，例如键值对。你可以在 YAML 配置文件中 `delete_entries` 后面的 `with-keys` 字段中定义要删除的键。这些键及其值将被删除。

## 配置

你可以使用以下选项配置 `delete_entries` 处理器。

| 选项 | 是否必需 | 描述 |
:--- | :--- | :---
| `with_keys` | 是 | 要删除的条目的键数组。 |

## 用法

要开始使用，请创建以下 `pipeline.yaml` 文件：

```yaml
pipeline:
  source:
    ...
  ....  
  processor:
    - delete_entries:
        with_keys: ["message"]
  sink:
```
{% include copy.html %}

接下来，创建一个名为 `logs_json.log` 的日志文件，并将 `pipeline.yaml` 文件中文件源的 `path` 替换为该文件路径。有关更多信息，请参阅[配置 Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/getting-started/#2-configuring-data-prepper)。

例如，在运行 `delete_entries` 处理器之前，如果 `logs_json.log` 文件包含以下事件记录：

```json
{"message": "hello", "message2": "goodbye"}
```

当你运行 `delete_entries` 处理器时，它将消息解析为以下输出：

```json
{"message2": "goodbye"}
```

> 如果事件中不存在 `message`，则不执行任何操作。
