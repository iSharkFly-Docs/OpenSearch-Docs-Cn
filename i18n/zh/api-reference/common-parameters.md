---
layout: default
title: 通用 REST 参数
nav_order: 93
redirect_from:
  - /opensearch/common-parameters/
---

# 通用 REST 参数
**1.0 版本引入**
{: .label .label-purple }

OpenSearch 支持以下所有 REST 操作的参数：

## 人类可读输出

要将输出单位转换为人类可读的值（例如，`1h` 表示 1 小时，`1kb` 表示 1,024 字节），请在请求 URL 中添加 `?human=true`。

#### 示例请求

以下请求要求响应值采用人类可读格式：

```json

GET <index_name>/_search?human=true
```

## 美化结果

要以可读格式获取 JSON 响应，请在请求 URL 中添加 `?pretty=true`。

#### 示例请求

以下请求要求响应以美化的 JSON 格式显示：

```json

GET <index_name>/_search?pretty=true
```

## 内容类型

要指定请求正文中的内容类型，请在请求标头中使用 `Content-Type` 键名。大多数操作支持 JSON、YAML 和 CBOR 格式。

#### 示例请求

以下请求为请求正文指定 JSON 格式：

```json

curl -H "Content-type: application/json" -XGET localhost:9200/_scripts/<template_name>
```

## 查询字符串中的请求正文

如果客户端库不接受非 POST 请求的请求正文，请使用 `source` 查询字符串参数传递请求正文。此外，使用支持的媒体类型（如 `application/json`）指定 `source_content_type` 参数。


#### 示例请求

以下请求搜索 `shakespeare` 索引中的文档以查找特定字段和值：

```json

GET shakespeare/search?source={"query":{"exists":{"field":"speaker"}}}&source_content_type=application/json
```

## 堆栈跟踪

要在引发异常时在响应中包含错误堆栈跟踪，请在请求 URL 中添加 `error_trace=true`。

#### 示例请求

以下请求将 `error_trace` 设置为 `true`，以便响应返回异常触发的错误：

```json

GET <index_name>/_search?error_trace=true
```

## 过滤响应

要减小响应大小，请使用 `filter_path` 参数过滤返回的字段。此参数接受逗号分隔的过滤器列表。它支持使用通配符匹配任何字段或字段名称的一部分。你还可以使用 `-` 排除字段。

#### 示例请求

以下请求指定过滤器以限制响应中返回的字段：

```json

GET _search?filter_path=<field_name>.*,-<field_name>
```
