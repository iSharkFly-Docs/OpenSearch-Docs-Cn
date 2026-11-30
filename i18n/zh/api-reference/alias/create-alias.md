---
layout: default
title: 创建或更新别名
parent: 别名 API
grand_parent: 索引 API
nav_order: 10
redirect_from:
  - /api-reference/index-apis/update-alias/
---

# 创建或更新索引别名 API
**1.0 版本引入**
{: .label .label-purple }

创建或更新别名 API 将一个或多个索引添加到索引别名或更新现有别名的设置。有关索引别名的更多信息，请参阅[索引别名]({{site.url}}{{site.baseurl}}/im-plugin/index-alias/)。

创建或更新别名 API 与[管理别名 API]({{site.url}}{{site.baseurl}}/api-reference/alias/aliases-api/) 不同，后者支持添加和删除别名以及删除索引及其别名。相比之下，以下 API 仅支持添加或更新别名而不更新索引本身。每个 API 还使用不同的请求体参数。
{: .note}

## 端点

```json
POST /{target}/_alias/{alias-name}
PUT /{target}/_alias/{alias-name}
POST /_alias/{alias-name}
PUT /_alias/{alias-name}
POST /{target}/_aliases/{alias-name}
PUT /{target}/_aliases/{alias-name}
POST /_aliases/{alias-name}
PUT /_aliases/{alias-name}
PUT /{target}/_alias
PUT /{target}/_aliases
PUT /_alias
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

| 参数 | 类型 | 描述 |
:--- | :--- | :---
| `target` | String | 以逗号分隔的索引列表。支持通配符表达式（`*`）。要定位集群中的所有索引，请使用 `_all` 或 `*`。可选。 |
| `alias-name` | String | 要创建或更新的别名名称。可选。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
`cluster_manager_timeout` | Time | 等待集群管理器节点响应的时间。默认值为 `30s`。
`timeout` | Time | 等待集群响应的时间。默认值为 `30s`。

## 请求体

下表列出了可用的请求体字段。

字段 | 类型 | 描述
:--- | :--- | :--- | :---
`index` | String | 您想要与别名关联的索引的逗号分隔列表。如果设置了此字段，它将覆盖 URL 路径中指定的索引名称。
`alias` | String | 别名的名称。如果设置了此字段，它将覆盖 URL 路径中指定的别名名称。
`is_write_index` | Boolean | 指定索引是否应为写入索引。别名一次只能有一个写入索引。如果将写入请求提交到链接到多个索引的别名，则 OpenSearch 仅在写入索引上运行该请求。
`routing` | String | 为特定操作的分片分配自定义值。
`index_routing` | String | 仅为索引操作的分片分配自定义值。
`search_routing` | String | 仅为搜索操作的分片分配自定义值。
`filter` | Object | 要与别名一起使用的过滤器，使别名指向索引的过滤部分。

## 示例请求：添加简单别名

以下请求为索引创建基本别名：

<!-- spec_insert_start
component: example_code
rest: PUT /products-2024/_alias/current-products
-->
{% capture step1_rest %}
PUT /products-2024/_alias/current-products
{% endcapture %}

{% capture step1_python %}


response = client.indices.put_alias(
  name = "current-products",
  index = "products-2024"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例请求：添加基于时间的别名

以下请求为 `sales-q1-2024` 索引创建别名 `quarterly-2024`：

<!-- spec_insert_start
component: example_code
rest: PUT /sales-q1-2024/_alias/quarterly-2024
-->
{% capture step1_rest %}
PUT /sales-q1-2024/_alias/quarterly-2024
{% endcapture %}

{% capture step1_python %}


response = client.indices.put_alias(
  name = "quarterly-2024",
  index = "sales-q1-2024"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例请求：添加带有路由的过滤别名

首先，创建具有适当映射的索引：

<!-- spec_insert_start
component: example_code
rest: PUT /customer-data
body: |
{
    "mappings" : {
        "properties" : {
            "customer_id" : {"type" : "integer"},
            "region" : {"type" : "keyword"}
        }
    }
}
-->
{% capture step1_rest %}
PUT /customer-data
{
  "mappings": {
    "properties": {
      "customer_id": {
        "type": "integer"
      },
      "region": {
        "type": "keyword"
      }
    }
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.create(
  index = "customer-data",
  body =   {
    "mappings": {
      "properties": {
        "customer_id": {
          "type": "integer"
        },
        "region": {
          "type": "keyword"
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

然后为特定客户添加带有路由和过滤的索引别名：

<!-- spec_insert_start
component: example_code
rest: PUT /customer-data/_alias/customer-123
body: |
{
    "routing" : "west",
    "filter" : {
        "term" : {
            "customer_id" : 123
        }
    }
}
-->
{% capture step1_rest %}
PUT /customer-data/_alias/customer-123
{
  "routing": "west",
  "filter": {
    "term": {
      "customer_id": 123
    }
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.put_alias(
  name = "customer-123",
  index = "customer-data",
  body =   {
    "routing": "west",
    "filter": {
      "term": {
        "customer_id": 123
      }
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例请求：在索引创建期间添加别名

您可以在使用创建索引 API 创建索引时添加别名：

<!-- spec_insert_start
component: example_code
rest: PUT /inventory-2024
body: |
{
    "mappings" : {
        "properties" : {
            "category" : {"type" : "keyword"}
        }
    },
    "aliases" : {
        "current-inventory" : {},
        "electronics" : {
            "filter" : {
                "term" : {"category" : "electronics" }
            }
        }
    }
}
-->
{% capture step1_rest %}
PUT /inventory-2024
{
  "mappings": {
    "properties": {
      "category": {
        "type": "keyword"
      }
    }
  },
  "aliases": {
    "current-inventory": {},
    "electronics": {
      "filter": {
        "term": {
          "category": "electronics"
        }
      }
    }
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.create(
  index = "inventory-2024",
  body =   {
    "mappings": {
      "properties": {
        "category": {
          "type": "keyword"
        }
      }
    },
    "aliases": {
      "current-inventory": {},
      "electronics": {
        "filter": {
          "term": {
            "category": "electronics"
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

## 示例响应

```json
{
    "acknowledged": true
}
```

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/aliases`。

## 相关文档

有关索引别名的更多信息，请参阅[索引别名]({{site.url}}{{site.baseurl}}/im-plugin/index-alias/)。
