---
layout: default
title: 删除别名
parent: 别名 API
grand_parent: 索引 API
nav_order: 30
---

# 删除索引别名 API
**1.0 版本引入**
{: .label .label-purple }

删除现有别名。

## 端点

```json
DELETE /{index}/_alias/{alias}
DELETE /{index}/_aliases/{alias}
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是必需的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `<index>` | String | 用于限制请求的索引名称的逗号分隔列表或通配符表达式。要包含集群中的所有索引，请使用 `_all` 或 `*`。 |
| `<alias>` | String | 要删除的别名名称的逗号分隔列表或通配符表达式。要删除所有别名，请使用 `_all` 或 `*`。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `cluster_manager_timeout` | Time | 等待集群管理器节点响应的时间。默认值为 `30s`。 |
| `timeout` | Time | 等待集群响应的时间。默认值为 `30s`。 |

## 示例请求

以下请求从 `logs_20302801` 索引中删除 `alias1` 别名：

<!-- spec_insert_start
component: example_code
rest: DELETE /logs_20302801/_alias/alias1
-->
{% capture step1_rest %}
DELETE /logs_20302801/_alias/alias1
{% endcapture %}

{% capture step1_python %}


response = client.indices.delete_alias(
  index = "logs_20302801",
  name = "alias1"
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

## 响应体字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `acknowledged` | Boolean | 是否收到请求。 |

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/aliases`。

## 相关文档

有关索引别名的更多信息，请参阅[索引别名]({{site.url}}{{site.baseurl}}/im-plugin/index-alias/)。
