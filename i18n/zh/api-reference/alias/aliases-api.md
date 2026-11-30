---
layout: default
title: 管理别名
parent: 别名 API
grand_parent: 索引 API
nav_order: 50
redirect_from:
 - /api-reference/index-apis/alias/
---

# 管理别名 API
**1.0 版本引入**
{: .label .label-purple }

管理别名 API 在单个原子事务中执行多个索引别名操作。当您需要添加或删除多个别名、将别名从一个索引切换到另一个索引，或在管理别名的同时删除索引时，请使用此 API。此 API 接受操作数组，非常适合必须以原子方式执行的复杂别名操作。

此 API 与[创建或更新别名 API]({{site.url}}{{site.baseurl}}/api-reference/alias/create-alias/) 不同，后者一次操作单个别名并使用不同的请求参数。对于涉及多个别名或索引的批量操作和原子事务，请使用管理别名 API。

有关索引别名的概念信息（包括用例和示例），请参阅[索引别名]({{site.url}}{{site.baseurl}}/im-plugin/index-alias/)。


## 端点

```json
POST _aliases
```

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

参数 | 数据类型 | 描述
:--- | :--- | :---
`cluster_manager_timeout` | Time | 等待集群管理器节点响应的时间。默认值为 `30s`。
`timeout` | Time | 等待集群响应的时间。默认值为 `30s`。

## 请求体字段

下表列出了可用的请求体字段。

字段 | 数据类型 | 描述 | 必需
:--- | :--- | :--- | :---
`actions` | Array | 您想要在索引上执行的操作集。有效选项为：`add`、`remove` 和 `remove_index`。数组中必须至少有一个操作。 | 是
`add` | N/A | 向指定索引添加别名。 | 否
`remove` | N/A | 从指定索引删除别名。 | 否
`remove_index` | N/A | 删除索引。 | 否
`index` | String | 您想要与别名关联的索引名称。支持通配符表达式。 | 如果您在请求体中不提供 `indices` 字段，则为必需。
`indices` | Array | 您想要与别名关联的索引名称数组。 | 如果您在请求体中不提供 `index` 字段，则为必需。
`alias` | String | 别名的名称。 | 如果您在请求体中不提供 `aliases` 字段，则为必需。
`aliases` | Array | 别名名称数组。 | 如果您在请求体中不提供 `alias` 字段，则为必需。
`filter` | Object | 要与别名一起使用的过滤器，使别名指向索引的过滤部分。 | 否
`is_hidden` | Boolean | 指定别名是否应从包含通配符表达式的结果中隐藏 | 否
`must_exist` | Boolean | 指定要删除的别名是否必须存在。 | 否
`is_write_index` | Boolean | 指定索引是否应为写入索引。别名一次只能有一个写入索引。如果将写入请求提交到链接到多个索引的别名，OpenSearch 仅在写入索引上执行该请求。**重要提示**：未明确为索引设置 `is_write_index: true` 且仅引用一个索引的别名将使该索引作为写入索引，直到引用另一个索引。此时，将没有写入索引，写入将被拒绝。 | 否
`routing` | String | 用于将自定义值分配给特定操作的分片。 | 否
`index_routing` | String | 仅为索引操作将自定义值分配给分片。 | 否
`search_routing` | String | 仅为搜索操作将自定义值分配给分片。 | 否

## 示例：添加别名

以下请求创建一个名为 `logs_current` 的别名，指向 `application_logs_2024` 索引：

<!-- spec_insert_start
component: example_code
rest: POST /_aliases
body: |
{
  "actions": [
    {
      "add": {
        "index": "application_logs_2024",
        "alias": "logs_current"
      }
    }
  ]
}
-->
{% capture step1_rest %}
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "application_logs_2024",
        "alias": "logs_current"
      }
    }
  ]
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.update_aliases(
  body =   {
    "actions": [
      {
        "add": {
          "index": "application_logs_2024",
          "alias": "logs_current"
        }
      }
    ]
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例：删除别名

以下请求从 `application_logs_2024` 索引中删除 `logs_current` 别名：

<!-- spec_insert_start
component: example_code
rest: POST /_aliases
body: |
{
  "actions": [
    {
      "remove": {
        "index": "application_logs_2024",
        "alias": "logs_current"
      }
    }
  ]
}
-->
{% capture step1_rest %}
POST /_aliases
{
  "actions": [
    {
      "remove": {
        "index": "application_logs_2024",
        "alias": "logs_current"
      }
    }
  ]
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.update_aliases(
  body =   {
    "actions": [
      {
        "remove": {
          "index": "application_logs_2024",
          "alias": "logs_current"
        }
      }
    ]
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例：重命名别名

您可以通过在同一请求中从一个索引删除别名并将其添加到另一个索引来原子地重命名别名。以下示例将 `primary_data` 别名从 `dataset_v1` 移动到 `dataset_v2`：

```json
POST /_aliases
{
  "actions": [
    {
      "remove": {
        "index": "dataset_v1",
        "alias": "primary_data"
      }
    },
    {
      "add": {
        "index": "dataset_v2",
        "alias": "primary_data"
      }
    }
  ]
}
```
{% include copy-curl.html %}

别名操作是原子的，这意味着 `primary_data` 不会同时指向两个索引或不指向任何索引。
{: .important}

## 示例：向多个索引添加别名

您可以使用单独的 `add` 操作将单个别名与多个索引关联：

```json
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "products_electronics",
        "alias": "all_products"
      }
    },
    {
      "add": {
        "index": "products_clothing",
        "alias": "all_products"
      }
    },
    {
      "add": {
        "index": "products_books",
        "alias": "all_products"
      }
    }
  ]
}
```
{% include copy-curl.html %}


<!-- vale off -->
## 示例：使用 indices 数组
<!-- vale on -->

或者，您可以使用 `indices` 数组在单个操作中指定多个索引：

```json
POST /_aliases
{
  "actions": [
    {
      "add": {
        "indices": ["products_electronics", "products_clothing", "products_books"],
        "alias": "all_products"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 示例：使用通配符模式

您可以使用通配符模式添加与命名模式匹配的多个索引。以下示例为所有以 `sales_2024` 开头的索引创建别名：

```json
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "sales_2024_*",
        "alias": "current_year_sales"
      }
    }
  ]
}
```
{% include copy-curl.html %}

这将创建一个时间点别名，该别名包含创建时与模式匹配的所有索引。它不会自动包含稍后创建的与模式匹配的新索引。
{: .note}

写入指向多个索引的别名是错误的，除非您指定写入索引。
{: .important}

## 示例：索引交换

您可以原子地用新索引替换索引而无需停机。这对于重新索引操作很有用：

```json
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "customer_data_new",
        "alias": "customer_data"
      }
    },
    {
      "remove_index": {
        "index": "customer_data_old"
      }
    }
  ]
}
```
{% include copy-curl.html %}

此操作在单个原子操作中将新索引添加到别名并删除旧索引。

## 示例：过滤别名

过滤别名使您能够通过应用查询过滤器来分割索引中的数据。这允许您创建可通过单独的别名名称访问的数据的集中子集。首先，确保您的索引具有必要的字段映射：

```json
PUT /user_activity
{
  "mappings": {
    "properties": {
      "user_type": {
        "type": "keyword"
      },
      "timestamp": {
        "type": "date"
      },
      "action": {
        "type": "keyword"
      }
    }
  }
}
```
{% include copy-curl.html %}

然后创建过滤别名以分割您的数据：

```json
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "user_activity",
        "alias": "premium_users",
        "filter": {
          "term": {
            "user_type": "premium"
          }
        }
      }
    },
    {
      "add": {
        "index": "user_activity",
        "alias": "recent_activity",
        "filter": {
          "range": {
            "timestamp": {
              "gte": "now-7d"
            }
          }
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

这些别名会自动将指定的过滤器应用于所有搜索、计数和按查询删除操作。

## 示例：基本路由

路由允许您将操作定向到特定分片，通过减少需要查询的分片数量来提高性能。

以下示例创建一个具有路由值的别名：

```json
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "customer_orders",
        "alias": "region_east_orders",
        "routing": "east"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 示例：为索引和搜索操作分别设置路由

您可以为索引和搜索指定不同的路由值：

```json
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "user_sessions",
        "alias": "mobile_sessions",
        "index_routing": "mobile",
        "search_routing": "mobile,tablet"
      }
    }
  ]
}
```
{% include copy-curl.html %}

在此示例中，通过别名索引的所有文档都将进入"mobile"分片，但搜索可以查询"mobile"和"tablet"分片。

当您使用别名路由和路由参数执行搜索时，OpenSearch 使用两个值的交集。例如，如果您搜索 `GET /mobile_sessions/_search?routing=tablet,mobile`，则只会使用"mobile"路由值，因为它是别名路由（`mobile,tablet`）和搜索参数（`tablet,mobile`）的交集。
{: .note}

## 示例：设置写入索引

当别名指向多个索引时，您必须指定哪个索引应处理写入操作。

```json
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "logs_2024_01",
        "alias": "active_logs",
        "is_write_index": true
      }
    },
    {
      "add": {
        "index": "logs_2024_02",
        "alias": "active_logs",
        "is_write_index": false
      }
    }
  ]
}
```
{% include copy-curl.html %}

现在您可以写入别名，所有写入操作都将进入 `logs_2024_01`：

```json
POST /active_logs/_doc
{
  "timestamp": "2024-01-15T10:30:00",
  "level": "INFO",
  "message": "Application started successfully"
}
```
{% include copy-curl.html %}

## 示例：切换写入索引

您可以原子地切换哪个索引充当写入索引：

```json
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "logs_2024_01",
        "alias": "active_logs",
        "is_write_index": false
      }
    },
    {
      "add": {
        "index": "logs_2024_02",
        "alias": "active_logs",
        "is_write_index": true
      }
    }
  ]
}
```
{% include copy-curl.html %}

> 在使用写入索引时，请记住以下重要注意事项：
> - 别名一次只能有一个写入索引。
> - 如果别名指向多个索引而没有指定的写入索引，写入操作将被拒绝。
> - 对于指向单个索引的别名，该索引会自动充当写入索引。
{: .important}

## 示例：使用 must_exist 参数

OpenSearch 为删除操作提供了 `must_exist` 参数，该参数控制删除不存在的别名时的错误处理：

```json
POST /_aliases
{
  "actions": [
    {
      "remove": {
        "index": "application_logs_2024",
        "alias": "logs_current",
        "must_exist": true
      }
    }
  ]
}
```
{% include copy-curl.html %}

- `must_exist: true` - 如果别名不存在，则抛出错误
- `must_exist: false` - 即使别名不存在也会静默成功
- `must_exist: null`（默认）- 仅当所有指定的别名都不存在时才抛出错误

## 示例响应

所有成功的别名操作都返回相同的响应格式：

```json
{
    "acknowledged": true
}
```

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/aliases/get`。

## 相关文档

有关索引别名的更多信息，请参阅[索引别名]({{site.url}}{{site.baseurl}}/im-plugin/index-alias/)。
