---
layout: default
title: 高级配置
parent: Logstash
nav_order: 230
redirect_from:
 - /clients/logstash/advanced-config/
---

# 高级配置

本节介绍如何为 Logstash 设置高级配置选项，如引用字段值和条件语句。

## 引用字段值

要访问字段，使用 `- field` 语法。
你也可以用方括号括住字段名 `- [field]`，这样更明确地表示你正在引用一个字段。


例如，如果你有以下事件：

```bash
{
  "request": "/products/view/123",
  "verb": "GET",
  "response": 200,
  "headers": {
  "request_path" => "/"
  }
}
```

要访问 `request` 字段，使用 `- request` 或 `- [request]`。

如果你想引用嵌套字段，使用方括号语法并指定字段的路径。每一层都用方括号括起来：`- [headers][request_path]`。

你可以使用 `sprintf` 格式引用字段。这也称为字符串扩展。你需要添加一个 % 符号，然后将字段引用用花括号括起来。

在使用条件语句时需要引用字段值。

例如，你可以使文件名动态化并包含处理事件的类型——`access` 或 `error`。`type` 选项主要用于根据处理的事件类型有条件地应用过滤器插件。

让我们添加一个 `type` 选项并指定 `access` 值。


```yml
input {
  file {
    path => ""
  start_position => "beginning"
  type => "access"
  }
  http {
    type => "access"
  }
}

filter {
  mutate {
    remove_field => {"host"}
  }
}

output {
  stdout {
    codec => rubydebug
  }
file {
  path => "%{[type]}.log"
  }
}
```

启动 Logstash 并发送 HTTP 请求。处理后的事件在终端中输出。事件现在包含一个名为 `type` 的字段。

你会看到在 Logstash 目录中创建了 `access.log` 文件。

## 条件语句

你可以使用条件语句根据某些条件控制代码执行流程。

语法：

```yml
if EXPR {
  ...
} else if EXPR {
  ...
} else {
  ...
}
```

`EXPR` 是任何计算结果为布尔值的有效 Logstash 语法。
例如，你可以检查事件类型是否设置为 `access` 或 `error` 并基于此执行某些操作：

```yml
if [type] == "access" {
...
} else if [type] == "error" {
file { .. }
} else {
...
}
```

你可以将字段值与某个任意值进行比较：

```yml
if [headers][content_length] >= 1000 {
...
}
```

你可以使用正则表达式：

```yml
if [some_field =~ /[0-9]+/ {
  //some field only contains digits
}
```

你可以使用数组：

```yml
if [some_field] in ["one", "two", "three"] {
  some field is either "one", "two", or "three"
}
```

你可以使用布尔运算符：

```yml
if [type] == "access" or [type] == "error" {
  ...
}
```


## 格式化日期

你可以使用 `sprintf` 格式或字符串扩展来格式化日期。
例如，你可能希望当前日期成为文件名的一部分。

要格式化日期，在花括号中添加加号后跟日期格式 - `%{+yyyy-MM-dd}`。

```yml
file {
  path => "%{[type]}_%{+yyyy_MM_dd}.log"
}
```

这是存储在 @timestamp 字段中的日期，即事件的时间和日期。
向管道发送请求并验证输出的文件名包含事件日期。

你也可以将日期嵌入到其他输出中，例如嵌入到 OpenSearch 的索引名称中。

## 发送时间信息

你可以设置事件的时间。

Logstash 已经在 @timestamp 字段中设置了输入插件接收事件时的时间。
在某些场景中，你可能需要使用不同的时间戳。
例如，如果你有一个电子商务商店，你每天午夜处理订单。当 Logstash 在午夜收到事件时，它将时间戳设置为当前时间。
但你希望它是下单时间，而不是 Logstash 收到事件的时间。

让我们将事件时间戳更改为 Web 服务器收到请求的日期。你可以使用名为 `dates` 的过滤器插件来做到这一点。
`dates` 过滤器从字段传递 `date` 或 `datetime` 值，并将结果用作事件时间戳。

在 `filter` 块底部添加 `date` 插件：

```yml
date {
  match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
}
```

timestamp 是 `grok` 模式创建的字段。
`Z` 是时区，即 UTC 偏移量。

启动 Logstash 并发送 HTTP 请求。

你可以看到文件名包含请求的日期而不是当前日期。

如果日期传递失败，`filter` 插件会向文本字段添加名为 `_datepassfailure` 的标签。

在将 @timestamp 字段设置为新值后，你实际上不再需要另一个 `timestamp` 字段。你可以使用 `remove_field` 选项删除它。

```yml
date {
  match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
  remove_field => [ "timestamp" ]
}
```

## 解析用户代理

用户代理是日志条目的最后部分，由浏览器名称、浏览器版本和设备的操作系统组成。

用户可能使用各种浏览器、设备和操作系统。手动执行此操作很困难。

你不能使用 `grok` 模式，因为 `grok` 模式只匹配字符串中的用法作为整体，而不会找出访问者使用了哪个浏览器。

Logstash 附带一个包含用于此目的的正则表达式的文件。这使得提取用户代理信息变得非常容易，你可以将其发送到 OpenSearch 并对其运行聚合。

要做到这一点，添加一个包含字段名称的 `source` 选项。在这种情况下，那是 `agent` 字段。
默认情况下，用户代理插件在事件的顶层添加一些字段。
由于这可能会变得相当混乱，我们可以添加一个名为 `target` 的选项，值为 `ua`，代表用户代理。这样做的作用是将字段嵌套在名为 `ua` 的对象中，使事情更有条理。

```yml
useragent {
  source => "agent"
  target => "ua"
}
```

启动 Logstash 并发送 HTTP 请求。

你可以看到一个名为 `ua` 的字段，包含多个键，包括浏览器名称和版本、操作系统和设备。

你可以使用 OpenSearch Dashboards 创建一个饼图，显示有多少访问者使用移动设备，有多少使用桌面设备。或者，你可以获得哪些浏览器版本流行的统计数据。

## 丰富地理数据

你可以获取 IP 地址并执行地理位置查找以解析用户的地理位置，使用 `geoip` 过滤器。

`geoip` 过滤器插件附带一个名为 `geolite 2` 的数据库，由一家名为 MaxMind 的公司提供。`geolite 2` 是地理数据的流行来源，可免费使用。
在 `else` 块底部添加 `geoip` 插件。

`source` 选项的值是包含 IP 地址的字段名称，在这种情况下是 `clientip`。你可以使用 `grok` 模式使此字段可用。

```yml
geoip {
  source => "clientip"
}
```

启动 Logstash 并发送 HTTP 请求。

在终端中，你会看到一个名为 `geoip` 的新字段，包含时区、国家、大陆、城市、邮政编码和纬度/经度对等信息。

如果你只需要例如国家名称，包含一个名为 `fields` 的选项，其中包含你希望 `geoip` 插件返回的字段名称数组。

某些字段（如城市名称和地区）并不总是可用，因为将 IP 地址转换为地理位置通常不太准确。如果 `geoip` 插件无法查找地理位置，它会添加名为 `geoip_lookup_failure` 的标签。

你可以将 `geoip` 插件与 OpenSearch 输出一起使用，因为 `geoip` 对象中的 `location` 对象是在 JSON 中表示地理空间数据的标准格式。这与 OpenSearch 用于其 `geo_point` 数据类型的格式相同。

你可以使用 OpenSearch 强大的地理空间查询来处理地理数据。
