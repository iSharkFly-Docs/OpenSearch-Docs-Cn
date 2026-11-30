---
layout: default
title: 获取别名
parent: 别名 API
grand_parent: 索引 API
nav_order: 20
---

# 获取索引别名 API
**1.0 版本引入**
{: .label .label-purple }

返回有关一个或多个别名的信息。

## 端点

```json
GET /_alias
GET /_alias/{alias}
GET /{index}/_alias/{alias}
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `<alias>` | String | 要检索的别名名称的逗号分隔列表或通配符表达式。要检索所有索引别名的信息，请使用 `_all` 或 `*`。 |
| `<index>` | String | 用于限制请求的索引名称的逗号分隔列表或通配符表达式。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `allow_no_indices` | Boolean | 是否忽略与任何索引都不匹配的通配符。默认值为 `true`。 |
| `expand_wildcards` | String | 通配符表达式可以匹配的索引类型。支持逗号分隔的值。有效值为 `all`、`open`、`closed`、`hidden` 和 `none`。默认值为 `all`。 |
| `ignore_unavailable` | Boolean | 是否忽略不可用的索引。默认值为 `false`。 |
| `local` | Boolean | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认值为 `false`。 |

## 示例请求：获取索引的所有别名

您可以在索引创建期间使用创建索引 API 请求添加索引别名。

以下创建索引 API 请求创建 `logs_20302801` 索引，并带有两个别名：

- `current_day`
- `2030`，它仅返回 `logs_20302801` 索引中 `year` 字段值为 `2030` 的文档

<!-- spec_insert_start
component: example_code
rest: PUT /logs_20302801
body: |
{
  "aliases" : {
    "current_day" : {},
    "2030" : {
      "filter" : {
          "term" : {"year" : 2030 }
      }
    }
  }
}
-->
{% capture step1_rest %}
PUT /logs_20302801
{
  "aliases": {
    "current_day": {},
    "2030": {
      "filter": {
        "term": {
          "year": 2030
        }
      }
    }
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.create(
  index = "logs_20302801",
  body =   {
    "aliases": {
      "current_day": {},
      "2030": {
        "filter": {
          "term": {
            "year": 2030
          }
        }
      }
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

以下获取索引别名 API 请求返回索引 `logs_20302801` 的所有别名：

<!-- spec_insert_start
component: example_code
rest: GET /logs_20302801/_alias/*
-->
{% capture step1_rest %}
GET /logs_20302801/_alias/*
{% endcapture %}

{% capture step1_python %}


response = client.indices.get_alias(
  name = "*",
  index = "logs_20302801"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例请求：获取特定别名

以下索引别名 API 请求返回 `2030` 别名：

<!-- spec_insert_start
component: example_code
rest: GET /_alias/2030
-->
{% capture step1_rest %}
GET /_alias/2030
{% endcapture %}

{% capture step1_python %}


response = client.indices.get_alias(
  name = "2030"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例请求：基于通配符获取别名

以下索引别名 API 请求返回以 `20` 开头的任何别名：

<!-- spec_insert_start
component: example_code
rest: GET /_alias/20*
-->
{% capture step1_rest %}
GET /_alias/20*
{% endcapture %}

{% capture step1_python %}


response = client.indices.get_alias(
  name = "20*"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

```json
{
 "logs_20302801" : {
   "aliases" : {
    "current_day" : {
    },
     "2030" : {
       "filter" : {
         "term" : {
           "year" : 2030
         }
       }
     }
   }
 }
}
```

## 响应体字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `<index>` | Object | 包含索引的别名。 |
| `<index>.aliases` | Object | 包含索引的别名信息。 |
| `<index>.aliases.<alias>` | Object | 包含别名的配置。 |
| `<index>.aliases.<alias>.filter` | Object | 用于限制别名可以访问的文档的查询。 |
| `<index>.aliases.<alias>.index_routing` | String | 用于索引操作的路由值。 |
| `<index>.aliases.<alias>.search_routing` | String | 用于搜索操作的路由值。 |
| `<index>.aliases.<alias>.is_write_index` | Boolean | 该索引是否是别名的写入索引。 |

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/aliases/get`。

## 相关文档

有关索引别名的更多信息，请参阅[索引别名]({{site.url}}{{site.baseurl}}/im-plugin/index-alias/)。
