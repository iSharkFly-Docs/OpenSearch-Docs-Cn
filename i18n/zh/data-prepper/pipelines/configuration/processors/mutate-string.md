---
layout: default
title: 变更字符串
parent: 处理器
grand_parent: 管道
nav_order: 70
---

# 变更字符串处理器

你可以使用变更字符串处理器更改字符串的显示方式。例如，你可以使用 `uppercase_string` 处理器将字符串转换为大写，使用 `lowercase_string` 处理器将字符串转换为小写。以下是允许你变更字符串的处理器列表：

* [substitute_string](#substitute_string)
* [split_string](#split_string)
* [uppercase_string](#uppercase_string)
* [lowercase_string](#lowercase_string)
* [trim_string](#trim_string)

## substitute_string

`substitute_string` 处理器将键的值与正则表达式 (regex) 进行匹配，并用替换字符串替换所有返回的匹配项。

### 配置

你可以使用以下选项配置 `substitute_string` 处理器。

选项 | 是否必需 | 描述
:--- | :--- | :---
`entries` | 是 | 要添加到事件的条目列表。 |
`source` | 是 | 要修改的键。 |
`from` | 是 | 要替换的正则表达式字符串。使用双引号时，特殊正则表达式字符（如 `[` 和 `]`）必须使用 `\\` 转义；使用单引号时使用 `\` 转义。有关更多信息，请参阅 Java 文档中的 [Class Pattern](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/regex/Pattern.html)。 |
`to` | 是 | 替换每个 `from` 匹配项的字符串。 |

### 用法

要开始使用，请创建以下 `pipeline.yaml` 文件：

```yaml
pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - substitute_string:
        entries:
          - source: "message"
            from: ":"
            to: "-"
  sink:
    - stdout:
```
{% include copy.html %}

接下来，创建一个名为 `logs_json.log` 的日志文件。之后，将 `pipeline.yaml` 文件中文件源的 `path` 替换为你的文件路径。有关更多详细信息，请参阅[配置 Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/getting-started/#2-configuring-data-prepper)。

在运行 Data Prepper 之前，源以以下格式显示：

```json
{"message": "ab:cd:ab:cd"}
```

运行 Data Prepper 后，源转换为以下格式：

```json
{"message": "ab-cd-ab-cd"}
```

`from` 定义要替换的字符串，`to` 定义替换 `from` 字符串的字符串。在前面的示例中，字符串 `ab:cd:ab:cd` 变为 `ab-cd-ab-cd`。如果 `from` 正则表达式字符串没有返回匹配项，则键返回时不做任何更改。
    
## split_string

`split_string` 处理器使用分隔符将字段拆分为数组。

### 配置

你可以使用以下选项配置 `split_string` 处理器。

选项 | 是否必需 | 描述
:--- | :--- | :---
 `entries` | 是 | 要添加到事件的条目列表。 |
 `source` | 是 | 要拆分的键。 |
 `delimiter` | 否 | 负责拆分的分隔符。不能与 `delimiter_regex` 同时定义。必须定义 `delimiter` 或 `delimiter_regex` 其中之一。 |
`delimiter_regex` | 否 | 负责拆分的正则表达式字符串。不能与 `delimiter` 同时定义。必须定义 `delimiter` 或 `delimiter_regex` 其中之一。 |

### 用法

要开始使用，请创建以下 `pipeline.yaml` 文件：

```yaml
pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - split_string:
        entries:
          - source: "message"
            delimiter: ","
  sink:
    - stdout:
```
{% include copy.html %}

接下来，创建一个名为 `logs_json.log` 的日志文件。之后，将 `pipeline.yaml` 文件中文件源的 `path` 替换为你的文件路径。有关更多详细信息，请参阅[配置 Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/getting-started/#2-configuring-data-prepper)。

在运行 Data Prepper 之前，源以以下格式显示：

```json
{"message": "hello,world"}
```
运行 Data Prepper 后，源转换为以下格式：

```json
{"message":["hello","world"]}
```

## uppercase_string

`uppercase_string` 处理器将键的值（字符串）从当前大小写转换为大写。

### 配置

你可以使用以下选项配置 `uppercase_string` 处理器。

选项 | 是否必需 | 描述
:--- | :--- | :---
 `with_keys` | 是 | 要转换为大写的键列表。 |

### 用法

要开始使用，请创建以下 `pipeline.yaml` 文件：

```yaml
pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - uppercase_string:
        with_keys:
          - "uppercaseField"
  sink:
    - stdout:
```
{% include copy.html %}

接下来，创建一个名为 `logs_json.log` 的日志文件。之后，将 `pipeline.yaml` 文件中文件源的 `path` 替换为正确的文件路径。有关更多详细信息，请参阅[配置 Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/getting-started/#2-configuring-data-prepper)。

在运行 Data Prepper 之前，源以以下格式显示：

```json
{"uppercaseField": "hello"}
```
运行 Data Prepper 后，源转换为以下格式：

```json
{"uppercaseField": "HELLO"}
```

## lowercase_string

`lowercase_string` 处理器将字符串转换为小写。

### 配置

你可以使用以下选项配置 `lowercase_string` 处理器。

选项 | 是否必需 | 描述
:--- | :--- | :---
 `with_keys` | 是 | 要转换为小写的键列表。 |

### 用法

要开始使用，请创建以下 `pipeline.yaml` 文件：

```yaml
pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - lowercase_string:
        with_keys:
          - "lowercaseField"
  sink:
    - stdout:
```
{% include copy.html %}

接下来，创建一个名为 `logs_json.log` 的日志文件。之后，将 `pipeline.yaml` 文件中文件源的 `path` 替换为正确的文件路径。有关更多详细信息，请参阅[配置 Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/getting-started/#2-configuring-data-prepper)。

在运行 Data Prepper 之前，源以以下格式显示：

```json
{"lowercaseField": "TESTmeSSage"}
```

运行 Data Prepper 后，源转换为以下格式：

```json
{"lowercaseField": "testmessage"}
```

## trim_string

`trim_string` 处理器删除键开头和结尾的空白字符。

### 配置

你可以使用以下选项配置 `trim_string` 处理器。

选项 | 是否必需 | 描述
:--- | :--- | :---
 `with_keys` | 是 | 要修剪空白字符的键列表。 |

### 用法

要开始使用，请创建以下 `pipeline.yaml` 文件：

```yaml
pipeline:
  source:
    file:
      path: "/full/path/to/logs_json.log"
      record_type: "event"
      format: "json"
  processor:
    - trim_string:
        with_keys:
          - "trimField"
  sink:
    - stdout:
```
{% include copy.html %}

接下来，创建一个名为 `logs_json.log` 的日志文件。之后，将 `pipeline.yaml` 文件中文件源的 `path` 替换为正确的文件路径。有关更多详细信息，请参阅[配置 Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/getting-started/#2-configuring-data-prepper)。

在运行 Data Prepper 之前，源以以下格式显示：

```json
{"trimField": " Space Ship "}
```

运行 Data Prepper 后，源转换为以下格式：

```json
{"trimField": "Space Ship"}
```
