---
layout: default
title: CAT API
nav_order: 10
has_children: true
redirect_from:
  - /opensearch/catapis/
  - /opensearch/rest-api/cat/index/
---

# CAT API
**1.0 版本引入**
{: .label .label-purple }
你可以使用紧凑对齐文本（CAT）API 以易于理解的表格格式获取有关集群的基本统计信息。CAT API 是一个人类可读的接口，返回纯文本而不是传统的 JSON。

使用 CAT API，你可以回答诸如哪个节点是选举的主节点、集群处于什么状态、每个索引有多少文档等问题。

## 示例

要查看 CAT API 中可用的操作，请使用以下命令：

```
GET _cat
```
{% include copy-curl.html %}

## 可选查询参数

你可以在任何 CAT API 中使用以下查询参数来过滤结果。

参数 | 描述
:--- | :--- |
`v` | 通过向列添加标题来提供详细输出。它还添加一些格式以帮助对齐每个列。本节中的所有示例都包含 `v` 参数。
`help` | 列出给定操作的默认和其他可用标题。
`h` | 将输出限制为特定标题。
`format` | 以 JSON、YAML 或 CBOR 格式返回结果。
`sort` | 按指定的列对输出进行排序。

### 查询参数使用示例

你可以为任何 CAT 操作指定查询参数以获得更具体的结果。

### 获取详细输出

要查询别名并获取包含响应中所有列标题的详细输出，请使用 `v` 查询参数。

```json
GET _cat/aliases?v
```
{% include copy-curl.html %}

响应提供更多详细信息，例如响应中每列的名称。

```
alias index filter routing.index routing.search is_write_index
.kibana .kibana_1 - - - -
sample-alias1 sample-index-1 - - - -
```
如果没有详细参数 `v`，响应只返回别名名称：

```

.kibana .kibana_1 - - - -
sample-alias1 sample-index-1 - - - -
```

### 获取所有可用标题

要查看所有可用的标题，请使用 `help` 参数：

```
GET _cat/<operation_name>?help
```

### 获取标题子集

要将输出限制为标题的子集，请使用 `h` 参数：

```
GET _cat/<operation_name>?h=<header_name_1>,<header_name_2>&v
```

通常，对于任何操作，你可以使用 `help` 参数找出可用的标题，然后使用 `h` 参数将输出限制为你关心的标题。

如果你使用安全插件，请确保你有适当的权限。
{: .note }
