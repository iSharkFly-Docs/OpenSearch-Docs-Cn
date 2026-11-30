---
layout: default
title: 描述集群设置
nav_order: 52
parent: 集群 API
---

# 描述集群设置 API
**3.10 版本引入**
{: .label .label-purple }

返回指定集群设置的定义。对于每个设置，响应说明该设置是动态的还是静态的、其默认值以及值类型和边界。动态设置可以在运行的集群上更新。静态设置需要重新启动节点才能更改。有关更多信息，请参阅[静态设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/#static-settings)和[动态设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/#dynamic-settings)。

该 API 不返回配置值，因此不会暴露来自 `opensearch.yml`、密钥库或集群状态的值。

由于响应源自设置定义，并且在每个节点上都是相同的，因此任何节点都可以处理该请求。请求不会路由到当选的集群管理器节点。

## 端点

```json
GET /_cluster/settings/_describe
```

## 查询参数

下表列出了可用的查询参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `settings` | String | 要描述的设置名称的逗号分隔列表。每个条目要么是精确名称，例如 `cluster.max_shards_per_node`，要么是以 `.*` 结尾的前缀，例如 `cluster.routing.allocation.*`，它描述该前缀下任意深度的每个已注册设置。精确名称和前缀可以在一个请求中混合使用。前缀仅扩展到具有固定名称的设置。它不扩展到安全（密钥库）设置或名称包含可变部分的设置，例如 `cluster.remote.<alias>.seeds`。要描述这些设置，请按精确名称请求它们，例如 `cluster.remote.alpha.seeds`。必需。 |

## 示例请求

以下请求描述 `cluster.max_shards_per_node`、`cluster.blocks.read_only` 和 `cluster.name` 设置：

```json
GET /_cluster/settings/_describe?settings=cluster.max_shards_per_node,cluster.blocks.read_only,cluster.name
```
{% include copy-curl.html %}

## 示例响应

`cluster.name` 设置是静态的，不声明可读值类型，因此其响应不包含 `validation` 对象：

```json
{
  "settings": {
    "cluster.blocks.read_only": {
      "dynamic": true,
      "default": "false",
      "validation": {
        "type": "boolean"
      }
    },
    "cluster.max_shards_per_node": {
      "dynamic": true,
      "default": "1000",
      "validation": {
        "type": "integer",
        "min": "1"
      }
    },
    "cluster.name": {
      "dynamic": false,
      "default": "opensearch"
    }
  }
}
```

## 响应体字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `settings` | Object | 设置名称到其定义的映射。设置名称按排序顺序返回。 |

响应会省略任何未知或已过滤的请求设置。已过滤的设置（例如凭据）会从设置 API 中隐藏。包含已知和未知名称的请求返回 `200 OK`，仅描述已知名称。

`settings` 中的每个对象包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `dynamic` | Boolean | 如果为 `true`，则可以使用[集群设置 API]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-settings/) 在运行的集群上更新该设置。如果为 `false`，则该设置是静态的，只能在节点启动前在 `opensearch.yml` 中设置。此字段仅描述设置定义。它不表示调用用户是否有权更新该设置。此字段始终存在。 |
| `default` | String | 设置定义中声明的默认值，采用集群设置 API 接受的字符串形式，例如 `"30s"`、`"85%"` 或 `"[]"` 表示空列表。对于安全（密钥库）设置和声明空默认值的设置，此字段将被省略。某些默认值由响应请求的节点计算。例如，`node.processors` 默认为该节点的处理器计数。 |
| `validation` | Object | 声明的值类型和边界。仅当使用下表中列出的类型之一定义设置时才存在。使用自定义解析的设置（例如字符串、列表或枚举设置）没有 `validation` 对象。 |
| `description` | String | 设置定义中声明的描述。当定义不包含描述时省略。 |

`validation` 对象包含以下字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `type` | String | 值类型。有效值为 `boolean`、`integer`、`long`、`float`、`double`、`time`、`byte_size` 和 `memory_size`。此字段始终存在于 `validation` 对象中。 |
| `min` | String | 接受的最小值，采用与 `default` 相同的字符串形式。当定义对值没有下限时省略。 |
| `max` | String | 接受的最大值，采用与 `default` 相同的字符串形式。当定义对值没有上限时省略。 |

对于 `memory_size` 设置，`min` 和 `max` 描述值的百分比形式（0--100%）。这些设置还接受绝对字节大小，例如 `10gb`，这些边界不会约束它。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:monitor/settings/describe`。

## 相关文档

- [集群设置 API]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-settings/)
- [配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)
