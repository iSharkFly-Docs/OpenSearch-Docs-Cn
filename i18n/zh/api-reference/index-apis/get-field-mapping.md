---
layout: default
title: 获取字段映射
parent: 索引设置和映射
grand_parent: 索引 API
nav_order: 25
---

# 获取字段映射 API
**引入版本 1.0**
{: .label .label-purple }

获取字段映射 API 检索一个或多个特定字段的映射定义。当您需要检查特定字段的配置方式而无需检索完整索引映射时，这很有用，尤其是对于具有许多字段的索引。

## 端点

```json
GET /_mapping/field/{field}
GET /{index}/_mapping/field/{field}
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 必需/可选 | 数据类型 | 描述 |
| :--- | :--- | :--- | :--- |
| `index` | 可选 | String | 索引名称或通配符表达式的逗号分隔列表。使用 `_all` 或省略以针对所有索引。 |
| `field` | 必需 | String | 字段名称或通配符表达式的逗号分隔列表。对嵌套字段使用点符号（例如，`author.name`）。 |

## 查询参数

下表列出了可用的查询参数。

| 参数 | 必需/可选 | 数据类型 | 描述 |
| :--- | :--- | :--- | :--- |
| `include_defaults` | 可选 | Boolean | 当为 `true` 时，响应包括通常被省略的默认映射参数值。默认为 `false`。 |
| `allow_no_indices` | 可选 | Boolean | 当为 `true` 时，如果通配符表达式或 `_all` 解析为没有索引，则请求不返回错误。默认为 `true`。 |
| `expand_wildcards` | 可选 | String | 控制通配符表达式扩展到的索引类型。有效值为 `open`、`closed`、`hidden`、`none`、`all`。默认为 `open`。 |
| `ignore_unavailable` | 可选 | Boolean | 当为 `true` 时，忽略缺失或关闭的索引而不是返回错误。默认为 `false`。 |

## 示例请求

以下请求检索 `customer_gender` 字段的映射：

```json
GET /opensearch_dashboards_sample_data_ecommerce/_mapping/field/customer_gender
```
{% include copy-curl.html %}

## 示例响应

响应包含字段的完整名称及其映射配置：

```json
{
  "opensearch_dashboards_sample_data_ecommerce" : {
    "mappings" : {
      "customer_gender" : {
        "full_name" : "customer_gender",
        "mapping" : {
          "customer_gender" : {
            "type" : "keyword"
          }
        }
      }
    }
  }
}
```

## 响应正文字段

下表列出了响应正文字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `{index}.mappings` | Object | 指定索引的字段名称到其映射详细信息的映射。 |
| `{field}.full_name` | String | 完全限定的字段名称，包括任何父对象路径。 |
| `{field}.mapping` | Object | 字段的映射配置，包括其类型和任何参数。 |
