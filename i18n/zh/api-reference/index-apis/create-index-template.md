---
layout: default
title: 创建或更新索引模板
parent: 索引模板
grand_parent: 索引 API
nav_order: 10
---

# 创建或更新索引模板 API
**引入版本 1.0**
{: .label .label-purple }

使用创建或更新索引模板 API 创建具有预定义映射和设置的索引以及更新现有索引模板。

## 端点

```json
PUT _index_template/{template-name}
POST _index_template/{template-name}
```

## 路径参数

参数 | 数据类型 | 描述
:--- | :--- | :---
`template-name` | String | 索引模板的名称。

## 查询参数

支持以下可选查询参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`create` | Boolean | 当为 true 时，API 不能替换或更新任何现有索引模板。默认为 `false`。
`cause` | String | 创建或更新索引模板的原因。默认为 `api`。
`cluster_manager_timeout` | Time | 等待与集群管理器节点连接的时间量。默认为 `30s`。

## 请求正文字段

以下选项可用于请求正文中以自定义索引模板。


参数 | 类型 | 描述
:--- | :--- | :---
`index_patterns` | String 数组 | 用于在创建数据流和索引时匹配其名称的通配符表达式数组。必需。
`composed_of` | String 数组 | 组件模板名称的有序列表。这些模板使用指定的顺序合并。有关更多信息，请参阅[使用多个组件模板](#使用多个组件模板)。可选。
`data_stream` | Object | 指定后，索引模板将成为数据流模板，并且可以使用它创建具有匹配名称的数据流。数据流后备索引始终是隐藏的。该对象可以包含 `timestamp_field` 对象，其 `name` 字段指定数据流的时间戳字段。默认 `name` 为 `@timestamp`。可选。
`_meta` | Object | 提供有关索引模板的详细信息的可选元数据。可选。
`priority` | Long | 确定在创建新索引或数据流期间哪些索引模板优先的数字。OpenSearch 选择具有最高优先级的模板。当未给出优先级时，模板被分配为 `0`，表示最低优先级。必须为 `0` 或更大。具有重叠索引模式的索引模板不能具有相同的优先级。可选。
`template` | Object | 包含索引的 `aliases`、`mappings` 或 `settings` 的模板。有关更多信息，请参阅[模板](#模板)。可选。
`version` | Long | 用于管理索引模板的版本号。版本号不会由 OpenSearch 自动设置。可选。
`context` | Object | （实验性）`context` 参数提供可应用于索引的用例特定的预定义模板。在为模板声明的所有设置和映射中，上下文模板具有最高优先级。需要将 `cluster.application_templates.enabled` 设置为 `true`。该对象包含上下文的 `name`（String，必需）、上下文模板 `version`（String，默认 `_latest`）和可选 `params`（Object）。有关更多信息，请参阅[索引上下文]({{site.url}}{{site.baseurl}}/im-plugin/index-context/)。可选。

### 模板

您可以在请求正文的 `template` 选项中使用以下对象。

#### `aliases`

要与模板关联的别名名称作为键。此选项支持多个别名。别名名称可以包含 `{index}`，在创建索引时将替换为索引的名称。

对象正文包含以下可选别名参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`filter` | Query DSL 对象 | 限制别名可以访问的文档数量的查询。
`index_routing` | String | 将索引操作路由到特定分片的值。指定后，会覆盖索引操作的 `routing` 值。
`is_hidden` | Boolean | 当为 `true` 时，别名是隐藏的。默认为 `false`。所有别名索引必须对此设置具有匹配的值。
`is_write_index` | Boolean | 当为 `true` 时，索引是别名的写入索引。默认为 `false`。
`routing` | String | 用于将索引和搜索操作路由到特定分片的值。
`search_routing` | String | 用于将搜索操作路由到特定分片的值。指定后，此选项会覆盖搜索操作的 `routing` 值。

#### `mappings`

索引中存在的字段映射。有关更多信息，请参阅[映射和字段类型]({{site.url}}{{site.baseurl}}/mappings/)。可选。

#### `settings`

索引的任何配置选项。有关更多信息，请参阅[索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/)。

## 示例请求

以下示例展示如何使用创建或更新索引模板 API。

### 包含索引别名的索引模板

以下示例请求在模板中包含索引别名：

<!-- spec_insert_start
component: example_code
rest: PUT /_index_template/alias-template
body: |
{
  "index_patterns" : ["sh*"],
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
PUT /_index_template/alias-template
{
  "index_patterns": [
    "sh*"
  ],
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


response = client.indices.put_index_template(
  name = "alias-template",
  body =   {
    "index_patterns": [
      "sh*"
    ],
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

### 使用多个匹配模板

当多个索引模板与新索引或数据流的名称匹配时，使用具有最高优先级的模板。例如，以下两个请求创建具有不同优先级的索引模板。

第一个请求创建优先级为 `0` 的模板，该模板匹配以 `h` 开头的索引名称：

```json
PUT /_index_template/template_one
{
  "index_patterns" : ["h*"],
  "priority" : 0,
  "template": {
    "settings" : {
      "number_of_shards" : 1,
      "number_of_replicas": 0
    },
    "mappings" : {
      "_source" : { "enabled" : false }
    }
  }
}
```
{% include copy-curl.html %}

第二个请求创建优先级为 `1` 的模板，该模板匹配以 `ha` 开头的更窄的索引名称集：

```json
PUT /_index_template/template_two
{
  "index_patterns" : ["ha*"],
  "priority" : 1,
  "template": {
    "settings" : {
      "number_of_shards" : 2
    },
    "mappings" : {
      "_source" : { "enabled" : true }
    }
  }
}
```
{% include copy-curl.html %}

对于以 `ha` 开头的索引，`_source` 被启用。因为仅应用 `template_two`，索引将有两个主分片和一个副本。

不允许具有相同优先级的重叠索引模式。尝试创建与现有索引模板具有相同优先级的匹配索引模板时会发生错误。
{: .note}

### 添加模板版本控制

以下示例请求向索引模板添加 `version` 号，这简化了外部系统的模板管理：

<!-- spec_insert_start
component: example_code
rest: PUT /_index_template/versioned-template
body: |
{
  "index_patterns" : ["mac", "cheese"],
  "priority" : 0,
  "template": {
    "settings" : {
        "number_of_shards" : 1
    }
  },
  "version": 1
}
-->
{% capture step1_rest %}
PUT /_index_template/versioned-template
{
  "index_patterns": [
    "mac",
    "cheese"
  ],
  "priority": 0,
  "template": {
    "settings": {
      "number_of_shards": 1
    }
  },
  "version": 1
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.put_index_template(
  name = "versioned-template",
  body =   {
    "index_patterns": [
      "mac",
      "cheese"
    ],
    "priority": 0,
    "template": {
      "settings": {
        "number_of_shards": 1
      }
    },
    "version": 1
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->


### 添加模板元数据

以下示例请求使用 `_meta` 参数向索引模板添加元数据。所有元数据都存储在集群状态中：

<!-- spec_insert_start
component: example_code
rest: PUT /_index_template/metadata-template
body: |
{
  "index_patterns": ["rom", "juliet"],
  "template": {
    "settings" : {
        "number_of_shards" : 2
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
PUT /_index_template/metadata-template
{
  "index_patterns": [
    "rom",
    "juliet"
  ],
  "template": {
    "settings": {
      "number_of_shards": 2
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


response = client.indices.put_index_template(
  name = "metadata-template",
  body =   {
    "index_patterns": [
      "rom",
      "juliet"
    ],
    "template": {
      "settings": {
        "number_of_shards": 2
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

### 数据流定义

包含 `data_stream` 对象以将索引模板用于数据流，如以下示例请求所示：

<!-- spec_insert_start
component: example_code
rest: PUT /_index_template/logs-template
body: |
{
  "index_patterns": ["logs-*"],
  "data_stream": { }
}
-->
{% capture step1_rest %}
PUT /_index_template/logs-template
{
  "index_patterns": [
    "logs-*"
  ],
  "data_stream": {}
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.put_index_template(
  name = "logs-template",
  body =   {
    "index_patterns": [
      "logs-*"
    ],
    "data_stream": {}
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 使用多个组件模板

当使用带有 `composed_of` 字段的多个组件模板时，组件模板按指定顺序合并。索引模板自己的 `template` 对象中的设置、映射和别名在组件模板之后合并并覆盖它们。创建索引请求中指定的设置会覆盖两者。

在以下示例中，匹配 `my-index-*` 的索引具有两个合并的主分片。如果 `composed_of` 数组中的顺序相反，则索引将具有一个主分片。

首先，创建设置一个主分片的组件模板：

```json
PUT /_component_template/template_with_1_shard
{
  "template": {
    "settings": {
      "index.number_of_shards": 1
    }
  }
}
```
{% include copy-curl.html %}

接下来，创建设置两个主分片的组件模板：

```json
PUT /_component_template/template_with_2_shards
{
  "template": {
    "settings": {
      "index.number_of_shards": 2
    }
  }
}
```
{% include copy-curl.html %}

最后，创建一个按顺序组合两个组件模板的索引模板：

```json
PUT /_index_template/composed-template
{
  "index_patterns": ["my-index-*"],
  "composed_of": ["template_with_1_shard", "template_with_2_shards"]
}
```
{% include copy-curl.html %}


递归合并用于映射定义和根选项（例如 `dynamic_templates` 和 `meta`），这意味着当较早的组件包含 `meta` 块时，新的 `meta` 条目将添加到索引元数据的末尾。包含预先存在的键的任何条目都会被覆盖。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/index_template/put`。
