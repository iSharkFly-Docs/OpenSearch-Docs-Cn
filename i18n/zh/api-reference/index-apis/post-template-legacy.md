---
layout: default
title: 发布模板（已弃用）
parent: 索引模板
grand_parent: 索引 API
nav_order: 70
---

# 发布模板
**引入版本 1.0**
{: .label .label-purple }

发布模板 API 已被弃用。请使用新的[创建或更新索引模板]({{site.url}}{{site.baseurl}}/api-reference/index-apis/create-index-template/) API。
{: .warning}

发布模板 API 操作用于创建或更新索引模板。模板定义在创建匹配索引时自动应用的设置、映射和别名。

## 端点

```json
POST /_template/{template-name}
```

## 路径参数

所有路径参数都是必需的。

| 参数       | 类型   | 描述                                     |
| :-------------- | :----- | :---------------------------------------------- |
| `template-name` | String | 要创建或更新的索引模板的名称。 |

## 查询参数

所有查询参数都是可选的。

| 参数        | 类型    | 描述                                                                                                       |
| :--------------- | :------ | :---------------------------------------------------------------------------------------------------------------- |
| `order` | Integer | 如果多个模板匹配时应用模板的顺序。较高的值最后应用。默认为 `0`。 |
| `create` | Boolean | 如果为 `true`，则如果已存在同名模板，操作将失败。默认为 `false`。             |
| `cluster_manager_timeout` | Time | 指定等待与集群管理节点连接的时间。默认为 `30s`。                                        |

## 请求正文

请求正文必须定义以下组件中的一个或多个。

| 字段            | 类型   | 描述                                                          |
| :--------------- | :----- | :------------------------------------------------------------------- |
| `index_patterns` | Array | 模板应用的索引名称模式列表。必需。 |
| `settings` | Object | 应用于匹配索引的索引设置。                         |
| `mappings` | Object | 索引中字段的映射。                                    |
| `aliases` | Object | 分配给匹配索引的别名。                               |
| `version` | Integer | 用于标识模板的可选版本号。                   |

## 示例请求

<!-- spec_insert_start
component: example_code
rest: POST /_template/logs_template
body: |
{
  "index_patterns": ["logs-*"],
  "settings": {
    "number_of_shards": 1
  },
  "mappings": {
    "properties": {
      "@timestamp": { "type": "date" },
      "message": { "type": "text" }
    }
  },
  "aliases": {
    "logs": {}
  }
}
-->
{% capture step1_rest %}
POST /_template/logs_template
{
  "index_patterns": [
    "logs-*"
  ],
  "settings": {
    "number_of_shards": 1
  },
  "mappings": {
    "properties": {
      "@timestamp": {
        "type": "date"
      },
      "message": {
        "type": "text"
      }
    }
  },
  "aliases": {
    "logs": {}
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.put_template(
  name = "logs_template",
  body =   {
    "index_patterns": [
      "logs-*"
    ],
    "settings": {
      "number_of_shards": 1
    },
    "mappings": {
      "properties": {
        "@timestamp": {
          "type": "date"
        },
        "message": {
          "type": "text"
        }
      }
    },
    "aliases": {
      "logs": {}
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
