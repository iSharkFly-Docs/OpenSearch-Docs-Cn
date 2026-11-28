---
layout: default
title: translate
parent: 处理器
grand_parent: 管道
nav_order: 117
---

# translate

`translate` 处理器将事件中的值转换为预配置的值。

## 基本用法

要使用 `translate` 处理器，请创建以下 `pipeline.yaml` 文件：

```yaml
translate-pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - translate:
        mappings:
          - source: "status"
            targets:
              - target: "translated_result"
                map:
                  404: "Not Found"
  sink:
    - stdout:
```

然后创建一个名为 `logs_json.log` 的文件，并将 `pipeline.yaml` 文件中文件源的 `path` 替换为包含以下 JSON 数据的文件路径：

```json
{ "status": "404" }
```

`pipeline.yaml` 中的 `translate` 处理器配置从事件数据中检索 `source` 值，并将其与 `targets` 下指定的键进行比较。
当找到匹配时，处理器将相应的映射值放入配置中提供的 `target` 键中。

当你使用前面的 `pipeline.yaml` 文件运行 Data Prepper 时，你应该收到以下输出：

```json
{
  "status": "404",
  "translated_result": "Not Found"
}
```

## 高级选项

以下示例展示了 `translate` 处理器的更复杂映射和附加配置：

```yaml
processor:
  - translate:
      mappings:
        - source: "status"
          targets:
            - target: "translated_result"
              map:
                404: "Not Found"
              default: "default"
              type: "string"
              translate_when: "/response != null"
            - target: "another_translated_result"
              regex:
                exact: false
                patterns:
                  "2[0-9]{2}" : "Success" # 匹配 200-299 范围
                  "5[0-9]{2}": "Error"    # 匹配 500-599 范围
      file: 
        name: "path/to/file.yaml"
        aws:
          bucket: my_bucket
          region: us-east-1
          sts_role_arn: arn:aws:iam::123456789012:role/MyS3Role
```

在顶层，指定 `mappings` 用于内联映射配置，或 `file` 从文件中提取映射配置。`mappings` 和 `file` 选项可以一起指定，处理器会考虑来自两个来源的映射进行翻译。在管道配置和文件映射共享重复 `source` 和 `target` 对的情况下，管道配置中指定的映射优先。


## 配置

你可以使用以下选项配置 `translate` 处理器。

| 参数 | 是否必需 | 类型 | 描述 |
| :--- | :---  | :--- | :--- |
| mappings | 否 | 列表 | 定义内联映射。有关更多信息，请参阅 [mappings](#mappings)。 |
| file | 否 | 映射 | 指向包含映射配置的文件。有关更多信息，请参阅 [file](#file)。 |

### mappings

`mappings` 配置中的每个项目包含以下选项。

| 参数 | 是否必需 | 类型 | 描述 |
| :--- | :--- | :--- | :--- |
| source | 是 | 字符串或列表 | 要翻译的源字段。可以是字符串或字符串列表。 |
| targets | 是 | 列表 | 目标字段配置列表，例如目标字段键或翻译映射。 |

`targets` 配置中的每个项目包含以下选项。

| 参数 | 是否必需 | 类型 | 描述 |
| :--- | :---  | :--- | :--- |
| target | 是 | 字符串 | 指定翻译值将放置在输出中的字段的键。 |
| map | 否 | 映射 | 定义翻译的键值对列表。每个键代表源字段中的一个可能值，相应的值代表它应该被翻译成什么。有关示例，请参阅 [map 选项](#map-选项)。必须配置 `map` 和 `regex` 中的至少一个。 |
| regex | 否 | 映射 | 定义翻译映射的键映射。有关更多选项，请参阅 [regex 选项](#regex-选项)。必须配置 `map` 和 `regex` 中的至少一个。 |
| default | 否 | 字符串 | 翻译期间找不到匹配时使用的默认值。 |
| type | 否 | 字符串 | 指定目标值的数据类型。 |
| translate_when | 否 | 字符串 | 使用 [Data Prepper 表达式]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/expression-syntax/)指定执行翻译的条件。指定时，表达式仅在满足条件时才会翻译。 |

#### map 选项

使用 map 选项时，你可以使用以下键类型：

* 单个键
  ```yaml
    map:
      ok : "Success"
      120: "Found"
  ```
* 数字范围
  ```yaml
    map:
      "100-200": "Success"
      "400-499": "Error"
  ```
* 逗号分隔的键
  ```yaml
    map:
      "key1,key2,key3": "value1"
      "100-200,key4": "value2"
  ```

在 `map` 选项中配置键时，不要使用任何重叠的数字范围或重复的键。

#### regex 选项

你可以使用以下选项与 `regex` 选项。

| 参数 | 是否必需 | 类型 | 描述 |
| :--- | :---  | :--- | :--- |
| patterns | 是 | 映射 | 定义键的正则表达式模式和每个模式要翻译到的值的键值对映射。 |
| exact | 否 | 布尔值 | 是否对正则表达式模式使用完整字符串匹配或部分字符串匹配。如果为 `true`，则只有当整个键与模式匹配时才认为模式匹配。否则，当键的子字符串与模式匹配时，认为模式匹配。 |

### file

`translate` 处理器中的 `file` 选项接受包含翻译映射的本地 YAML 文件或 Amazon Simple Storage Service (Amazon S3) 对象。文件内容应采用以下格式：
```yaml
mappings:
  - source: "status"
    targets:
      - target: "result"
        map:
          "foo": "bar"
        # 其他配置
```

你可以在 `file` 配置中使用以下选项。

| 参数 | 是否必需 | 类型 | 描述 |
| :--- | :---  | :--- | :--- |
| name | 是 | 字符串 | 本地文件的完整路径或 S3 对象的键名。 |
| aws | 否 | 映射 | 当文件是 S3 对象时的 AWS 配置。有关更多信息，请参见下表。 |

你可以使用以下选项与 `aws` 配置。

| 参数 | 是否必需 | 类型 | 描述 |
| :--- | :---  | :--- | :--- |
| `bucket` | 是 | 字符串 | Amazon S3 存储桶名称。 |
| `region` | 是 | 字符串 | 用于凭证的 AWS 区域。 |
| `sts_role_arn` | 是 | 字符串 | 用于 Amazon S3 请求的 AWS Security Token Service (AWS STS) 角色。 |
