---
layout: default
title: 获取索引映射
parent: 索引设置和映射
grand_parent: 索引 API
nav_order: 20
---

# 获取索引映射 API
**引入版本 1.0**
{: .label .label-purple }

获取映射 API 返回一个或多个索引的映射定义。使用此 API 检查索引中字段的配置方式、验证映射更新是否已应用或在重新索引之前查看完整架构。

<!-- spec_insert_start
api: indices.get_mapping
component: endpoints
-->
## 端点
```json
GET /_mapping
GET /{index}/_mapping
```
<!-- spec_insert_end -->

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `index` | String | 要检索映射的索引名称的逗号分隔列表。支持通配符表达式。要检索所有索引的映射，请省略此参数或使用 `_all` 或 `*`。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 | 默认值 |
| :--- | :--- | :--- | :--- |
| `allow_no_indices` | Boolean | 指定是否忽略不匹配任何索引的通配符。如果为 `false`，当通配符不匹配任何索引时，请求将返回错误。 | `true` |
| `cluster_manager_timeout` | String | 等待与集群管理器节点连接的时间量。 | `30s` |
| `expand_wildcards` | String | 指定通配符表达式可以扩展到的索引类型。支持逗号分隔的值。有效值为：<br> - `all`：匹配所有索引，包括隐藏索引。<br> - `open`：匹配打开的索引。<br> - `closed`：匹配关闭的索引。<br> - `hidden`：匹配隐藏索引。必须与 `open`、`closed` 或两者结合使用。<br> - `none`：不接受通配符表达式。 | `open` |
| `ignore_unavailable` | Boolean | 指定是否忽略缺失或关闭的索引。如果为 `true`，缺失或关闭的索引不包括在响应中。 | `false` |
| `local` | Boolean | 指定是否仅从本地节点而不是从集群管理器节点检索信息。 | `false` |

## 示例：检索单个索引的映射

以下示例检索 `products` 索引的映射：

<!-- spec_insert_start
component: example_code
rest: GET /products/_mapping
-->
{% capture step1_rest %}
GET /products/_mapping
{% endcapture %}

{% capture step1_python %}


response = client.indices.get_mapping(
  index = "products"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例：检索多个索引的映射

您可以通过指定逗号分隔的列表在单个请求中检索多个索引的映射：

<!-- spec_insert_start
component: example_code
rest: GET /products,products-us/_mapping
-->
{% capture step1_rest %}
GET /products,products-us/_mapping
{% endcapture %}

{% capture step1_python %}


response = client.indices.get_mapping(
  index = "products,products-us"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例：检索所有映射

要检索集群中所有索引的映射，请省略索引名称：

<!-- spec_insert_start
component: example_code
rest: GET /_mapping
-->
{% capture step1_rest %}
GET /_mapping
{% endcapture %}

{% capture step1_python %}

response = client.indices.get_mapping()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

<details markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta}

```json
{
  "products" : {
    "mappings" : {
      "properties" : {
        "description" : {
          "type" : "text"
        },
        "item_id" : {
          "type" : "alias",
          "path" : "product_id"
        },
        "manufacturer" : {
          "properties" : {
            "country" : {
              "type" : "keyword"
            },
            "name" : {
              "type" : "text"
            }
          }
        },
        "price" : {
          "type" : "float"
        },
        "product_id" : {
          "type" : "keyword"
        },
        "product_name" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "sku" : {
          "type" : "keyword",
          "ignore_above" : 50
        },
        "weight" : {
          "type" : "integer"
        }
      }
    }
  }
}
```
</details>

## 响应正文字段

响应包含一个 JSON 对象，其中每个键都是索引名称。下表描述了每个索引条目中的字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `mappings` | Object | 索引的映射定义。 |
| `mappings.properties` | Object | 字段名称到其映射配置的映射，包括类型、参数和嵌套子字段。 |

## 所需权限

如果您使用安全插件,请确保您具有适当的权限：`indices:admin/mappings/get`。
