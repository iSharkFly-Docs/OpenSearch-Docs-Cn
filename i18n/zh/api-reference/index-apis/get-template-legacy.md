---
layout: default
title: 获取模板（已弃用）
parent: 索引模板
grand_parent: 索引 API
nav_order: 90
---

# 获取模板
**引入版本 1.0**
{: .label .label-purple }

获取模板 API 已被弃用。请使用新的[获取索引模板]({{site.url}}{{site.baseurl}}/api-reference/index-apis/get-index-template/) API。
{: .warning}

获取模板 API 操作用于检索使用旧版 `/_template` 端点创建的一个或多个索引模板。

## 端点

```json
GET /_template
GET /_template/{template-name}
```

## 路径参数

下表列出了可用的路径参数。所有参数都是可选的。

| 参数       | 类型   | 描述                                                                      |
| :-------------- | :----- | :------------------------------------------------------------------------------- |
| `template-name` | String | 要检索的索引模板的名称。接受通配符表达式。 |

## 查询参数

下表列出了可用的查询参数。所有参数都是可选的。

| 参数        | 类型    | 描述                                                                                          |
| :--------------- | :------ | :--------------------------------------------------------------------------------------------------- |
| `flat_settings` | Boolean | 如果为 true，则以扁平格式返回设置。默认为 `false`。                                       |
| `local` | Boolean | 如果为 true，则请求不从集群管理器节点检索状态。默认为 `false`。 |
| `cluster_manager_timeout` | Time | 指定等待与集群管理器节点连接的时间。默认为 `30s`。           |

## 示例请求

<!-- spec_insert_start
component: example_code
rest: GET /_template/sample-template
-->
{% capture step1_rest %}
GET /_template/sample-template
{% endcapture %}

{% capture step1_python %}


response = client.indices.get_template(
  name = "sample-template"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

```json
{
  "sample-template": {
    "order": 1,
    "index_patterns": [
      "sample-*"
    ],
    "settings": {
      "number_of_shards": "1"
    },
    "mappings": {
      "properties": {
        "timestamp": {
          "type": "date"
        }
      }
    },
    "aliases": {}
  }
}
```

## 响应字段

响应对象包含以下字段。

| 字段            | 类型             | 描述                                                                    |
| ---------------- | ---------------- | ------------------------------------------------------------------------------ |
| `order` | Integer | 一个整数，确定当多个模板匹配索引时模板的优先级。具有较高 order 值的模板具有较高的优先级并在较低 order 的模板之后应用，从而允许它们覆盖冲突的设置或映射。 |
| `index_patterns` | 字符串数组 | 模板应用到的索引名称模式列表。  |
| `settings` | Object | 模板中定义的索引级设置。 |
| `mappings` | Object | 为匹配模式的索引定义的字段映射。 |
| `aliases` | Object | 要与匹配索引关联的别名。 |

