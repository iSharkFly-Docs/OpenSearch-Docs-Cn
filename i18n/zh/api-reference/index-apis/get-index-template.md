---
layout: default
title: 获取索引模板
parent: 索引模板
grand_parent: 索引 API
nav_order: 30
---

# 获取索引模板 API
**引入版本 1.0**
{: .label .label-purple }

获取索引模板 API 返回有关一个或多个索引模板的信息。

## 端点

```json
GET /_index_template
GET /_index_template/{template-name}
HEAD /_index_template/{template-name}
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

参数 | 数据类型 | 描述
:--- | :--- | :---
`template-name` | String | 要返回的索引模板的名称。支持通配符表达式（`*`）。不支持逗号分隔的名称列表。如果省略，则返回所有索引模板。

## 查询参数

支持以下可选查询参数。

参数 | 类型 | 描述
:--- | :--- | :---
`cluster_manager_timeout` | Time | 等待与集群管理器节点连接的时间量。默认为 `30s`。
`local` | Boolean | 是否仅从本地节点而不是从集群管理器节点返回信息。默认为 `false`。

## 示例请求

以下请求为名称以 `hotels-` 开头的索引创建名为 `hotels-template` 的索引模板：

```json
PUT /_index_template/hotels-template
{
  "index_patterns": ["hotels-*"],
  "priority": 50,
  "version": 1,
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1
    },
    "mappings": {
      "properties": {
        "name": { "type": "text" },
        "city": { "type": "keyword" },
        "rating": { "type": "float" }
      }
    },
    "aliases": {
      "hotels": {}
    }
  },
  "_meta": {
    "description": "Template for hotel listing indexes"
  }
}
```
{% include copy-curl.html %}

以下示例请求使用通配符表达式获取有关索引模板的信息。如果没有索引模板与指定名称匹配，API 将返回 `404` 状态码：

<!-- spec_insert_start
component: example_code
rest: GET /_index_template/h*
-->
{% capture step1_rest %}
GET /_index_template/h*
{% endcapture %}

{% capture step1_python %}


response = client.indices.get_index_template(
  name = "h*"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

以下示例请求获取有关所有索引模板的信息：

<!-- spec_insert_start
component: example_code
rest: GET /_index_template
-->
{% capture step1_rest %}
GET /_index_template
{% endcapture %}

{% capture step1_python %}

response = client.indices.get_index_template()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

以下响应是针对 `GET /_index_template/h*` 请求返回的：

```json
{
  "index_templates": [
    {
      "name": "hotels-template",
      "index_template": {
        "index_patterns": [
          "hotels-*"
        ],
        "template": {
          "settings": {
            "index": {
              "number_of_shards": "1",
              "number_of_replicas": "1"
            }
          },
          "mappings": {
            "properties": {
              "city": {
                "type": "keyword"
              },
              "name": {
                "type": "text"
              },
              "rating": {
                "type": "float"
              }
            }
          },
          "aliases": {
            "hotels": {}
          }
        },
        "composed_of": [],
        "priority": 50,
        "version": 1,
        "_meta": {
          "description": "Template for hotel listing indexes"
        }
      }
    }
  ]
}
```

## 响应正文字段

下表列出了所有响应正文字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`index_templates` | 对象数组 | 与请求匹配的索引模板。数组中的每个对象都包含 `name` 和 `index_template` 字段。

`index_templates` 数组中的每个对象都包含以下字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`name` | String | 索引模板的名称。
`index_template` | Object | 索引模板定义。

`index_template` 对象包含以下字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`index_patterns` | 字符串数组 | 模板应用到的索引名称模式。
`template` | Object | 应用于匹配索引的设置、映射和别名。包含 `settings`、`mappings` 和 `aliases` 对象。仅返回模板中定义的对象。仅在设置时返回。
`composed_of` | 字符串数组 | 用于组成此索引模板的组件模板的名称。如果设置或如果索引模板包含 `template` 对象，则返回。在后一种情况下，它可以是空数组。
`priority` | Long | 模板的优先级。当多个模板与索引匹配时，应用具有最高优先级的模板。仅在设置时返回。
`version` | Long | 模板的版本号。仅在设置时返回。
`_meta` | Object | 与模板一起存储的自定义元数据。仅在设置时返回。
`data_stream` | Object | 数据流配置，例如 `timestamp_field`。仅在模板创建数据流时返回。
`context` | Object | 用于将附加设置应用于匹配索引的上下文。仅在设置时返回。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/index_template/get`。
