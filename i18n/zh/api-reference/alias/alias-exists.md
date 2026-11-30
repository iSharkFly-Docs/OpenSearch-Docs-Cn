---
layout: default
title: 别名是否存在
parent: 别名 API
grand_parent: 索引 API
nav_order: 40
---

# 索引别名是否存在 API
**1.0 版本引入**
{: .label .label-purple }

检查别名是否存在。

## 端点

```json
HEAD /_alias/{alias}
HEAD /{index}/_alias/{alias}
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是必需的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `<alias>` | String | 要检查的别名名称的逗号分隔列表或通配符表达式。 |
| `<index>` | String | 用于限制请求的索引名称的逗号分隔列表或通配符表达式。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `expand_wildcards` | String | 通配符表达式可以匹配的索引类型。支持逗号分隔的值。有效值为 `all`、`open`、`closed`、`hidden` 和 `none`。默认值为 `all`。 |
| `ignore_unavailable` | Boolean | 是否忽略不可用的索引。默认值为 `false`。 |
| `local` | Boolean | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认值为 `false`。 |

## 响应代码

API 返回以下响应代码之一。

| 响应代码 | 描述 |
| :--- | :--- |
| `200` | 表示所有指定的别名都存在。 |
| `404` | 表示一个或多个指定的别名不存在。 |

## 示例请求

<!-- spec_insert_start
component: example_code
rest: HEAD /_alias/2030
-->
{% capture step1_rest %}
HEAD /_alias/2030
{% endcapture %}

{% capture step1_python %}


response = client.indices.exists_alias(
  name = "2030"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/aliases/get`。

## 相关文档

有关索引别名的更多信息，请参阅[索引别名]({{site.url}}{{site.baseurl}}/im-plugin/index-alias/)。
