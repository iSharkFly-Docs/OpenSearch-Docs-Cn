---
layout: default
title: 文本处理
parent: 常见用例
nav_order: 55
---

# 文本处理

Data Prepper 通过 [`grok processor`]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/grok/) 提供文本处理功能。`grok` processor 基于 [`java-grok`](https://mvnrepository.com/artifact/io.krakens/java-grok) 库，支持所有兼容的模式。`java-grok` 库是使用 [`java.util.regex`](https://docs.oracle.com/javase/8/docs/api/java/util/regex/package-summary.html) 正则表达式库构建的。

你可以使用 `patterns_definitions` 选项向管道添加自定义模式。在调试自定义模式时，[Grok Debugger](https://grokdebugger.com/) 会很有帮助。

## 基本用法

要开始进行文本处理，请创建以下管道：

```json
patten-matching-pipeline:
  source
    ...
  processor:
    - grok:
        match:
          message: ['%{IPORHOST:clientip} \[%{HTTPDATE:timestamp}\] %{NUMBER:response_status:int}']
  sink:
    - opensearch:
        # 提供 OpenSearch 集群端点
```
{% include copy-curl.html %}

传入消息可能包含以下内容：

```json
{"message": "127.0.0.1 198.126.12 [10/Oct/2000:13:55:36 -0700] 200"}
```
{% include copy-curl.html %}

在每个传入事件中，管道将定位 `message` 键中的值并尝试匹配模式。关键字 `IPORHOST`、`HTTPDATE` 和 `NUMBER` 内置于插件中。

当传入记录匹配模式时，它会生成一个内部事件，如以下所示，其中包含从原始消息中提取的标识键：

```json
{ 
  "message":"127.0.0.1 198.126.12 [10/Oct/2000:13:55:36 -0700] 200",
  "response_status":200,
  "clientip":"198.126.12",
  "timestamp":"10/Oct/2000:13:55:36 -0700"
}
```
{% include copy-curl.html %}

`grok` processor 的 `match` 配置指定要将哪些记录键与哪些模式进行匹配。

在以下示例中，`match` 配置检查传入日志的 `message` 键。如果键存在，它将键值与 `SYSLOGBASE` 模式匹配，然后与 `COMMONAPACHELOG` 模式匹配。然后它检查日志的 `timestamp` 键。如果该键存在，它尝试将键值与 `TIMESTAMP_ISO8601` 模式匹配。

```json
processor:
  - grok:
      match:
        message: ['%{SYSLOGBASE}', "%{COMMONAPACHELOG}"]
        timestamp: ["%{TIMESTAMP_ISO8601}"]  
```
{% include copy-curl.html %}

默认情况下，插件会继续直到找到成功的匹配。例如，如果 `message` 键中的值成功匹配 `SYSLOGBASE` 模式，插件不会尝试匹配其他模式。如果你想将日志与每个模式匹配，请包含 `break_on_match` 选项。

## 包含命名和空捕获

在管道配置中包含 `keep_empty_captures` 选项以包含空捕获，或包含 `named_captures_only` 选项以仅包含命名捕获。命名捕获遵循模式 `%{SYNTAX:SEMANTIC}`，而未命名捕获遵循模式 `%{SYNTAX}`。

例如，你可以修改上述 Grok 配置以从 `%{IPORHOST}` 模式中删除 `clientip`：

```json
processor:
  - grok:
      match:
        message: ['%{IPORHOST} \[%{HTTPDATE:timestamp}\] %{NUMBER:response_status:int}']
```
{% include copy-curl.html %}

生成的 grok 日志将如下所示：

```json
{
  "message":"127.0.0.1 198.126.12 [10/Oct/2000:13:55:36 -0700] 200",
  "response_status":200,
  "timestamp":"10/Oct/2000:13:55:36 -0700"
}
```
{% include copy-curl.html %}

请注意，`clientip` 键不再存在，因为 `%{IPORHOST}` 模式现在是未命名捕获。

但是，如果你将 `named_captures_only` 设置为 `false`：

```json
processor:
  - grok:
      match:
        named_captures_only: false
        message: ['%{IPORHOST} \[%{HTTPDATE:timestamp}\] %{NUMBER:message:int}']
```
{% include copy-curl.html %}

那么生成的 grok 日志将如下所示：

```json
{
  "message":"127.0.0.1 198.126.12 [10/Oct/2000:13:55:36 -0700] 200",
  "MONTH":"Oct",
  "YEAR":"2000",
  "response_status":200,
  "HOUR":"13",
  "TIME":"13:55:36",
  "MINUTE":"55",
  "SECOND":"36",
  "IPORHOST":"198.126.12",
  "MONTHDAY":"10",
  "INT":"-0700",
  "timestamp":"10/Oct/2000:13:55:36 -0700"
}
```
{% include copy-curl.html %}

请注意，`IPORHOST` 捕获现在作为新键出现，以及一些内部未命名捕获，如 `MONTH` 和 `YEAR`。`HTTPDATE` 关键字目前使用这些模式，你可以在默认模式文件中看到。

## 覆盖键

包含 `keys_to_overwrite` 选项以指定如果有相同键值的捕获，要覆盖哪些现有记录键。

例如，你可以修改上述 Grok 配置以将 `%{NUMBER:response_status:int}` 替换为 `%{NUMBER:message:int}` 并将 `message` 添加到要覆盖的键列表中：

```json
processor:
  - grok:
      match:
        keys_to_overwrite: ["message"]
        message: ['%{IPORHOST:clientip} \[%{HTTPDATE:timestamp}\] %{NUMBER:message:int}']
```
{% include copy-curl.html %}

在生成的 grok 日志中，原始消息被数字 `200` 覆盖：

```json
{ 
  "message":200,
  "clientip":"198.126.12",
  "timestamp":"10/Oct/2000:13:55:36 -0700"
}
```
{% include copy-curl.html %}

## 使用自定义模式

在 Grok 配置中包含 `pattern_definitions` 选项以指定自定义模式。

以下配置创建名为 `CUSTOM_PATTERN-1` 和 `CUSTOM_PATTERN-2` 的自定义正则表达式模式。默认情况下，插件会继续直到找到成功的匹配。

```json
processor:
  - grok:
      pattern_definitions:
        CUSTOM_PATTERN_1: 'this-is-regex-1'
        CUSTOM_PATTERN_2: '%{CUSTOM_PATTERN_1} REGEX'
      match:
        message: ["%{CUSTOM_PATTERN_2:my_pattern_key}"]
```
{% include copy-curl.html %}

如果你将 `break_on_match` 指定为 `false`，管道将尝试匹配所有模式并从传入事件中提取键：

```json
processor:
  - grok:
      pattern_definitions:
        CUSTOM_PATTERN_1: 'this-is-regex-1'
        CUSTOM_PATTERN_2: 'this-is-regex-2'
        CUSTOM_PATTERN_3: 'this-is-regex-3'
        CUSTOM_PATTERN_4: 'this-is-regex-4'
      match:
        message: [ "%{PATTERN1}", "%{PATTERN2}" ]
        log: [ "%{PATTERN3}", "%{PATTERN4}" ]
        break_on_match: false
```
{% include copy-curl.html %}

你可以定义自己的自定义模式用于管道模式匹配。在前面的示例中，`my_pattern` 将在匹配自定义模式后被提取。

## 使用父键存储捕获

在 Grok 配置中包含 `target_key` 选项以将所有记录捕获包装在额外的外部键值中。

例如，你可以修改上述 Grok 配置以添加名为 `grokked` 的目标键：

```json
processor:
   - grok:
       target_key: "grokked"
       match:
         message: ['%{IPORHOST} \[%{HTTPDATE:timestamp}\] %{NUMBER:response_status:int}']
```

生成的 grok 日志将如下所示：

```json
{ 
  "message":"127.0.0.1 198.126.12 [10/Oct/2000:13:55:36 -0700] 200",
  "grokked": {
     "response_status":200,
     "clientip":"198.126.12",
     "timestamp":"10/Oct/2000:13:55:36 -0700"
  }
}
```
