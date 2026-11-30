---
layout: default
title: 组件模板 API
parent: 索引模板
grand_parent: 索引 API
nav_order: 60
---

# 组件模板 API
**引入版本 1.0**
{: .label .label-purple }

您可以使用组件模板 API 来创建、检索、更新和删除组件模板。组件模板是可重用的构建块，用于定义可在多个索引模板之间共享的设置、映射和别名。

索引模板可以使用多个组件模板构建。要将组件模板合并到索引模板中，您需要在索引模板的 `composed_of` 部分中列出它。组件模板仅应用于与索引模板中指定的条件匹配的新创建的数据流和索引。

如果任何设置或映射直接在索引模板或索引创建请求中定义，则这些设置将优先于组件模板中指定的设置或映射。

组件模板仅在索引创建过程中使用。对于数据流，这包括创建数据流本身以及创建支持该流的后备索引。对组件模板的修改不会影响现有索引，包括数据流的后备索引。

## 端点

```json
PUT _component_template/{component-template-name}
GET _component_template/{component-template-name}
DELETE _component_template/{component-template-name}
HEAD _component_template/{component-template-name}
```

- `PUT`：创建或更新组件模板。接受查询参数和请求正文。
- `GET`：检索有关现有组件模板的信息。仅接受查询参数。
- `DELETE`：删除现有组件模板。仅接受查询参数。
- `HEAD`：返回组件模板是否存在。仅返回 HTTP 状态码。

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`component-template-name` | String | 组件模板的名称。对于 PUT、HEAD 和 DELETE 操作为必需。对于 GET 操作为可选。

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

参数 | 数据类型 | 描述 | 支持的操作
:--- | :--- | :--- | :---
`create` | Boolean | 当为 true 时，API 不能替换或更新任何现有组件模板。默认为 `false`。 | PUT
`cluster_manager_timeout` | Time | 等待与集群管理器节点连接的时间量。默认为 `30s`。 | PUT、GET、DELETE

## 创建或更新组件模板

使用 PUT 操作创建新组件模板或更新现有组件模板。

### 端点

```json
PUT _component_template/{component-template-name}
```

### 请求正文字段

下表列出了可用的请求正文字段。


参数 | 数据类型 | 描述
:--- | :--- | :---
`template` | Object | 包含索引的 `aliases`、`mappings` 或 `settings` 的模板。有关更多信息，请参阅 [#template]。必需。
`version` | Integer | 用于管理索引模板的版本号。版本号不会由 OpenSearch 自动设置。可选。
`_meta` | Object | 提供有关索引模板的详细信息的元数据。可选。
`allow_auto_create` | Boolean | 当为 `true` 时，即使禁用了 `actions.auto_create_index`，也可以使用此模板自动创建索引。当为 `false` 时，无法自动创建与模板匹配的索引和数据流。可选。
`deprecated` | Boolean | 当为 `true` 时，组件模板已弃用。如果已弃用，每当引用该模板时，OpenSearch 都会输出警告。


### 模板

您可以在请求正文的 `template` 选项中使用以下对象。

#### `alias`

要与模板关联的别名名称作为键。当请求正文中存在 `template` 选项时为必需。此选项支持多个别名。

对象正文包含以下可选别名参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`filter` | Query DSL 对象 | 限制别名可以访问的文档数量的查询。
`index_routing` | String | 将索引操作路由到特定分片的值。指定后，会覆盖索引操作的 `routing` 值。
`is_hidden` | Boolean | 当为 `true` 时，别名是隐藏的。默认为 false。所有别名索引必须对此设置具有匹配的值。
`is_write_index` | Boolean | 当为 `true` 时，索引是别名的写入索引。默认为 `false`。
`routing` | String | 用于将索引和搜索操作路由到特定分片的值。
`search_routing` | String | 用于将搜索操作写入到特定分片的值。指定后，此选项会覆盖搜索操作的 `routing` 值。

#### `mappings`

索引中存在的字段映射。有关更多信息，请参阅[映射和字段类型]({{site.url}}{{site.baseurl}}/mappings/)。可选。

#### `settings`

索引的任何配置选项。有关更多信息，请参阅[索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/)。

### 示例请求：创建包含索引别名的组件模板

以下示例请求创建包含索引别名的组件模板：

<!-- spec_insert_start
component: example_code
rest: PUT /_component_template/alias_template
body: |
{
  "template": {
    "settings" : {
        "number_of_shards" : 1
    },
    "aliases" : {
        "alias1" : {},
        "alias2" : {
            "filter" : {
                "term" : {"user.id" : "hamlet" }
            },
            "routing" : "shard-1"
        },
        "{index}-alias" : {}
    }
  }
}
-->
{% capture step1_rest %}
PUT /_component_template/alias_template
{
  "template": {
    "settings": {
      "number_of_shards": 1
    },
    "aliases": {
      "alias1": {},
      "alias2": {
        "filter": {
          "term": {
            "user.id": "hamlet"
          }
        },
        "routing": "shard-1"
      },
      "{index}-alias": {}
    }
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.cluster.put_component_template(
  name = "alias_template",
  body =   {
    "template": {
      "settings": {
        "number_of_shards": 1
      },
      "aliases": {
        "alias1": {},
        "alias2": {
          "filter": {
            "term": {
              "user.id": "hamlet"
            }
          },
          "routing": "shard-1"
        },
        "{index}-alias": {}
      }
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 示例请求：添加组件版本控制

以下示例向组件模板添加 `version` 号，这简化了外部系统的模板管理：

<!-- spec_insert_start
component: example_code
rest: PUT /_component_template/version_template
body: |
{
  "template": {
    "settings" : {
        "number_of_shards" : 1
    }
  },
  "version": 3
}
-->
{% capture step1_rest %}
PUT /_component_template/version_template
{
  "template": {
    "settings": {
      "number_of_shards": 1
    }
  },
  "version": 3
}
{% endcapture %}

{% capture step1_python %}


response = client.cluster.put_component_template(
  name = "version_template",
  body =   {
    "template": {
      "settings": {
        "number_of_shards": 1
      }
    },
    "version": 3
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 示例请求：添加模板元数据

以下示例请求使用 `_meta` 参数向组件模板添加元数据。所有元数据都存储在集群状态中。

<!-- spec_insert_start
component: example_code
rest: PUT /_component_template/meta_template
body: |
{
  "template": {
    "settings" : {
        "number_of_shards" : 1
    }
  },
  "_meta": {
    "description": "Where art thou",
    "serialization": {
      "class": "MyIndexTemplate",
      "id": 12
    }
  }
}
-->
{% capture step1_rest %}
PUT /_component_template/meta_template
{
  "template": {
    "settings": {
      "number_of_shards": 1
    }
  },
  "_meta": {
    "description": "Where art thou",
    "serialization": {
      "class": "MyIndexTemplate",
      "id": 12
    }
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.cluster.put_component_template(
  name = "meta_template",
  body =   {
    "template": {
      "settings": {
        "number_of_shards": 1
      }
    },
    "_meta": {
      "description": "Where art thou",
      "serialization": {
        "class": "MyIndexTemplate",
        "id": 12
      }
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 检索组件模板

使用 GET 操作检索一个或多个组件模板及其信息。

### 端点

```
GET /_component_template/{component-template-name}
GET /_component_template
```

### 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

参数 | 数据类型 | 描述
:--- | :--- | :---
`component-template-name` | String | 要检索的组件模板的名称。支持通配符表达式（`*`）。如果未指定，则返回所有组件模板。

### 示例请求：按名称检索组件模板

<!-- spec_insert_start
component: example_code
rest: GET /_component_template/my_template
-->
{% capture step1_rest %}
GET /_component_template/my_template
{% endcapture %}

{% capture step1_python %}


response = client.cluster.get_component_template(
  name = "my_template"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 示例请求：使用通配符模式检索组件模板

<!-- spec_insert_start
component: example_code
rest: GET /_component_template/my_template*
-->
{% capture step1_rest %}
GET /_component_template/my_template*
{% endcapture %}

{% capture step1_python %}


response = client.cluster.get_component_template(
  name = "my_template*"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 示例请求：检索所有组件模板

<!-- spec_insert_start
component: example_code
rest: GET /_component_template
-->
{% capture step1_rest %}
GET /_component_template
{% endcapture %}

{% capture step1_python %}

response = client.cluster.get_component_template()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 删除组件模板

使用 DELETE 操作从集群中移除组件模板。

**重要注意事项**：
- 删除组件模板不会影响使用该模板创建的现有索引。
- 您不能删除当前被索引模板引用的组件模板。
- 该操作是不可逆的。

### 端点

```
DELETE _component_template/{component-template-name}
```

### 示例请求

<!-- spec_insert_start
component: example_code
rest: DELETE /_component_template/my_template
-->
{% capture step1_rest %}
DELETE /_component_template/my_template
{% endcapture %}

{% capture step1_python %}


response = client.cluster.delete_component_template(
  name = "my_template"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 检查组件模板是否存在

使用 HEAD 操作检查组件模板是否存在而不检索其内容。此操作仅返回 HTTP 状态码和标头，没有响应正文。

### 端点

```
HEAD _component_template/{component-template-name}
```

### 示例请求

<!-- spec_insert_start
component: example_code
rest: HEAD /_component_template/my_template
-->
{% capture step1_rest %}
HEAD /_component_template/my_template
{% endcapture %}

{% capture step1_python %}


response = client.cluster.exists_component_template(
  name = "my_template"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 响应代码

- `200`：组件模板存在。
- `404`：组件模板不存在。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限。此 API 需要以下权限：

- `cluster:admin/component_template/get`：获取组件模板所需
- `cluster:admin/component_template/put`：创建或更新组件模板所需
- `cluster:admin/component_template/delete`：删除组件模板所需
