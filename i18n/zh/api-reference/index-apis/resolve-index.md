---
layout: default
title: 解析索引
parent: 核心索引 API
grand_parent: 索引 API
nav_order: 70
---

# 解析索引 API
**引入版本 1.0**
{: .label .label-purple }

解析索引 API 帮助您了解 OpenSearch 如何解析匹配指定名称或通配符表达式的别名、数据流和具体索引。

## 端点

```json
GET /_resolve/index/{name}
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是必需的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `name` | String | 要解析的名称、别名、数据流或通配符表达式。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `expand_wildcards` | String | 控制通配符表达式如何扩展到匹配的索引。可以使用逗号组合多个值。有效值为：<br>• `all` – 扩展到打开和关闭的索引，包括隐藏的索引。<br>• `open` – 仅扩展到打开的索引。<br>• `closed` – 仅扩展到关闭的索引。<br>• `hidden` – 包括隐藏的索引（必须与 `open`、`closed` 或两者一起使用）。<br>• `none` – 不接受通配符表达式。<br>**默认值**：`open`。 |

## 示例请求

以下部分提供了解析 API 请求的示例。


### 解析具体索引


<!-- spec_insert_start
component: example_code
rest: GET /_resolve/index/my-index-001
-->
{% capture step1_rest %}
GET /_resolve/index/my-index-001
{% endcapture %}

{% capture step1_python %}


response = client.indices.resolve_index(
  name = "my-index-001"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 使用通配符解析索引


<!-- spec_insert_start
component: example_code
rest: GET /_resolve/index/my-index-*
-->
{% capture step1_rest %}
GET /_resolve/index/my-index-*
{% endcapture %}

{% capture step1_python %}


response = client.indices.resolve_index(
  name = "my-index-*"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 解析数据流或别名

如果存在名为 `logs-app` 的别名或数据流，使用以下请求解析它：

<!-- spec_insert_start
component: example_code
rest: GET /_resolve/index/logs-app
-->
{% capture step1_rest %}
GET /_resolve/index/logs-app
{% endcapture %}

{% capture step1_python %}


response = client.indices.resolve_index(
  name = "logs-app"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 在远程集群中使用通配符解析隐藏索引

以下示例显示使用通配符、远程集群和配置为 `hidden` 的 `expand_wildcards` 的 API 请求：

<!-- spec_insert_start
component: example_code
rest: GET /_resolve/index/my-index-*,remote-cluster:my-index-*?expand_wildcards=hidden
-->
{% capture step1_rest %}
GET /_resolve/index/my-index-*,remote-cluster:my-index-*?expand_wildcards=hidden
{% endcapture %}

{% capture step1_python %}


response = client.indices.resolve_index(
  name = "my-index-*,remote-cluster:my-index-*",
  params = { "expand_wildcards": "hidden" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

```json
{
  "indices": [
    {
      "name": "my-index-001",
      "attributes": [
        "open"
      ]
    }
  ],
  "aliases": [],
  "data_streams": []
}
```

## 响应正文字段

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `indices` | Array | 已解析的具体索引列表。 |
| `aliases` | Array | 已解析的索引别名列表。 |
| `data_streams` | Array | 匹配的数据流列表。 |

## 所需权限

如果您使用安全插件，运行这些查询的用户需要对已解析的索引至少具有 `read` 权限。
