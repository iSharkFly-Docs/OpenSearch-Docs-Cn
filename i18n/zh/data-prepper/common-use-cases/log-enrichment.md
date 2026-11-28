---
layout: default
title: 日志丰富
parent: 常见用例
nav_order: 35
---

# 日志丰富

你可以使用 Data Prepper 执行不同类型的日志丰富，包括：

- 过滤。
- 从字符串中提取键值对。
- 修改事件。
- 修改字符串。
- 将列表转换为映射。
- 处理传入的时间戳。

## 过滤

使用 [`drop_events`]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/drop-events/) processor 在将特定日志事件发送到 sink 之前将其过滤掉。例如，如果你正在收集 Web 请求日志，只想存储不成功的请求，你可以创建以下管道，该管道会丢弃响应小于 400 的任何请求，以便只保留 HTTP 状态码为 400 及以上的日志事件。

```json
log-pipeline:
  source:
  ...
  processor:
    - grok:
        match:
          log: [ "%{COMMONAPACHELOG_DATATYPED}" ]
    - drop_events:
        drop_when: "/response < 400"
  sink:
    - opensearch:
        ...
        index: failure_logs
```
{% include copy-curl.html %}

`drop_when` 选项指定从管道中丢弃哪些事件。

## 从字符串中提取键值对

日志数据通常包含键值对的字符串。例如，如果用户查询可以分页的 URL，HTTP 日志可能包含以下 HTTP 查询字符串：

```json
page=3&q=my-search-term
```
{% include copy-curl.html %}

要使用搜索词进行分析，你可以从查询字符串中提取 `q` 的值。[`key_value`]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/key-value/) processor 为从字符串中提取键和值提供了强大的支持。

以下示例结合了 `split_string` 和 `key_value` processor 从 Apache 日志行中提取查询参数：

```json
pipeline
 ...
  processor:
    - grok:
      match:
        message: [ "%{COMMONAPACHELOG_DATATYPED}" ]
    - split_string:
      entries:
        - source: request
          delimiter: "?"
    - key_value:
      source: "/request/1"
      field_split_characters: "&"
      value_split_characters: "="
      destination: query_params
```
{% include copy-curl.html %}

## 修改事件

不同的 [mutate event]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/mutate-event/) processor 允许你重命名、复制、添加和删除事件条目。

在此示例中，如果 `debug` 键已存在于事件中，第一个 processor 将 `debug` 键的值设置为 `true`。第二个 processor 仅在键不存在于事件中时将 `debug` 键设置为 `true`，因为 `overwrite_if_key_exists` 设置为 `true`。

```json
...
processor:
  - add_entries:
    entries:
    - key: "debug"
      value: true 
...
processor:
  - add_entries:
    entries:
    - key: "debug"
      value: true 
      overwrite_if_key_exists: true
...
```
{% include copy-curl.html %}

你还可以使用格式字符串从现有事件构造新条目。例如，`${date}-${time}` 将根据现有条目 `date` 和 `time` 的值创建一个新条目。

例如，以下管道从现有事件动态添加新事件条目：

```json
processor:
  - add_entries:
    entries:
    - key: "key_three"
      format: "${key_one}-${key_two}
```
{% include copy-curl.html %}

考虑以下传入事件：

```json
{
   "key_one": "value_one",
   "key_two": "value_two"
}
```
{% include copy-curl.html %}

processor 将其转换为具有名为 `key_three` 的新键的事件，该键组合了原始事件中其他键的值，如以下示例所示：

```json
{
   "key_one": "value_one",
   "key_two": "value_two",
   "key_three": "value_one-value_two"
}
```
{% include copy-curl.html %}

## 修改字符串

各种 [mutate string]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/mutate-string/) processor 提供了可用于操作传入数据中字符串的工具。例如，如果你需要将字符串拆分为数组，可以使用 `split_string` processor：

```json
...
processor:
  - split_string:
    entries:
    - source: "message"
      delimiter: "&"
...
```
{% include copy-curl.html %}

processor 将把字符串（如 `a&b&c`）转换为 `["a", "b", "c"]`。

## 将列表转换为映射

[`list_to_map`]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/list-to-map/) processor 是 mutate event processor 之一，它将事件中的对象列表转换为映射。

例如，考虑以下 processor 配置：

```json
...
processor:
    - list_to_map:
        key: "name"
        source: "A-car-as-list"
        target: "A-car-as-map"
        value_key: "value"
        flatten: true
...
```
{% include copy-curl.html %}

以下 processor 将把包含对象列表的事件转换为这样的映射：

```json
{
  "A-car-as-list": [
    {
      "name": "make",
      "value": "tesla"
    },
    {
      "name": "model",
      "value": "model 3"
    },
    {
      "name": "color",
      "value": "white"
    }
  ]
}
```
{% include copy-curl.html %}

```json
{
  "A-car-as-map": {
    "make": "tesla",
    "model": "model 3",
    "color": "white"
  }
}
```
{% include copy-curl.html %}

再举一个例子，考虑一个具有以下结构的传入事件：

```json
{
  "mylist" : [
    {
      "somekey" : "a",
      "somevalue" : "val-a1",
      "anothervalue" : "val-a2"
    },
    {
      "somekey" : "b",
      "somevalue" : "val-b1",
      "anothervalue" : "val-b2"
    },
    {
      "somekey" : "b",
      "somevalue" : "val-b3",
      "anothervalue" : "val-b4"
    },
    {
      "somekey" : "c",
      "somevalue" : "val-c1",
      "anothervalue" : "val-c2"
    }
  ]
}
```
{% include copy-curl.html %}

你可以在 processor 配置中定义以下选项：

```json
...
processor:            
    - list_to_map:
        key: "somekey"
        source: "mylist"
        target: "myobject"
        value_key: "value"
        flatten: true
...
```
{% include copy-curl.html %}

processor 通过删除 `mylist` 并添加新的 `myobject` 对象来修改事件：

```json
{
  "myobject" : {
    "a" : [
      {
        "somekey" : "a",
        "somevalue" : "val-a1",
        "anothervalue" : "val-a2"
      }  
    ],
    "b" : [
      {
        "somekey" : "b",
        "somevalue" : "val-b1",
        "anothervalue" : "val-b2"
      },
      {
        "somekey" : "b",
        "somevalue" : "val-b3",
        "anothervalue" : "val-b4"
      }
    "c" : [
      {
        "somekey" : "c",
        "somevalue" : "val-c1",
        "anothervalue" : "val-c2"
      }  
    ]
  }
}
```
{% include copy-curl.html %}

在许多情况下，你可能希望为每个键展平数组。在这些情况下，你必须选择只保留一个对象。processor 提供 first 或 last 的选择。例如，考虑以下内容：

```json
...
processor:
    - list_to_map:
        key: "somekey"
        source: "mylist"
        target: "myobject"
        flatten: true
...
```
{% include copy-curl.html %}

传入事件结构相应地被展平：

```json
{
  "myobject" : {
    "a" : {
      "somekey" : "a",
      "somevalue" : "val-a1",
      "anothervalue" : "val-a2"
    },
    "b" : {
      "somekey" : "b",
      "somevalue" : "val-b1",
      "anothervalue" : "val-b2"
    }
    "c" : {
      "somekey" : "c",
      "somevalue" : "val-c1",
      "anothervalue" : "val-c2"
    }
  }
}
```
{% include copy-curl.html %}

## 处理传入的时间戳

[`date`]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/date/) processor 通过将传入事件的 `timestamp` 键转换为国际标准化组织（ISO）8601 格式来解析它：

```json
...
  processor:          
    - date:
        match:
          - key: timestamp
            patterns: ["dd/MMM/yyyy:HH:mm:ss"] 
        destination: "@timestamp"
        source_timezone: "America/Los_Angeles"
        destination_timezone: "America/Chicago"
        locale: "en_US"
...
```
{% include copy-curl.html %}

如果上述管道处理以下事件：

```json
{"timestamp": "10/Feb/2000:13:55:36"}
```
{% include copy-curl.html %}

它将事件转换为以下格式：

```json
{
  "timestamp":"10/Feb/2000:13:55:36",
  "@timestamp":"2000-02-10T15:55:36.000-06:00"
}
```
{% include copy-curl.html %}

### 生成时间戳

如果你为 `destination` 选项指定 `@timestamp`，`date` processor 可以为传入事件生成时间戳：

```json
...
    processor:
    - date:
        from_time_received: true
        destination: "@timestamp"
...
```
{% include copy-curl.html %}

### 派生标点模式

[`substitute_string`]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/substitute-string/) processor（它是 mutate string processor 之一）允许你从传入事件派生标点模式。在以下示例管道中，processor 将扫描传入的 Apache 日志事件并从中派生标点模式：

```json
processor:  
    - substitute_string:
        entries:
          - source: "message"
            from: "[a-zA-Z0-9_]+"
            to:""
        - source: "message"
            from: "[ ]+"
            to: "_"  
```
{% include copy-curl.html %}

以下传入 Apache HTTP 日志将生成标点模式：

```json
[{"message":"10.10.10.11 - admin [19/Feb/2015:15:50:36 -0500] \"GET /big2.pdf HTTP/1.1\" 200 33973115 0.202 \"-\" \"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/40.0.2214.111 Safari/537.36\""}]

{"message":"..._-_[//:::_-]_\"_/._/.\"_._\"-\"_\"/._(;_)_/._(,_)_/..._/.\""}
```
{% include copy-curl.html %}

你可以通过将这些生成的模式传递给带有 `count` 操作的 [`aggregate`]({{site.url}}{{site.baseurl}}/data-prepper/pipelines/configuration/processors/aggregate/) processor 来计数它们。
