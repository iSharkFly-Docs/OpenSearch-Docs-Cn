---
layout: default
title: CAT PIT 分段
parent: CAT API
nav_order: 46
---

# CAT Pit Segments API
**2.4 版本引入**
{: .label .label-purple }

CAT 时间点（Point in Time，PIT）分段操作通过描述其 Lucene 分段来提供有关 PIT 磁盘利用率的低级信息。PIT Segments API 支持通过 ID 列出特定 PIT 的分段信息，或一次列出所有 PIT 的分段信息。

## 端点

<!-- spec_insert_start
api: cat.pit_segments
component: endpoints
omit_header: true
-->
```json
GET /_cat/pit_segments
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: cat.all_pit_segments
component: endpoints
omit_header: true
-->
```json
GET /_cat/pit_segments/_all
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: cat.pit_segments
component: query_parameters
columns: Parameter, Data type, Description, Default
include_deprecated: false
-->
## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 | 默认值 |
| :--- | :--- | :--- | :--- |
| `bytes` | String | 用于显示字节值的单位。<br> 有效值为：`b`、`kb`、`k`、`mb`、`m`、`gb`、`g`、`tb`、`t`、`pb` 和 `p`。 | N/A |
| `format` | String | `Accept` 头的简短版本，例如 `json` 或 `yaml`。<br> 有效值为：`cbor`、`json`、`smile`、`text` 和 `yaml`。 | `text` |
| `h` | List | 要显示的列名的逗号分隔列表。 | N/A |
| `help` | Boolean | 返回帮助信息。 | `false` |
| `limit` | Integer | 返回的最大行数。必须大于 0。在排序（`s`）之后应用。 | N/A |
| `s` | List | 用于排序的列名或列别名的逗号分隔列表。 | N/A |
| `v` | Boolean | 启用详细模式，显示列标题。 | `false` |

<!-- spec_insert_end -->

## 请求正文字段

字段 | 数据类型 | 描述  
:--- | :--- | :---
`pit_id` | [Base64 编码的二进制]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/binary/)或二进制数组 | 要列出其分段的 PIT 的 PIT ID。必需。

## 示例请求：所有 PIT 的 PIT 分段

<!-- spec_insert_start
component: example_code
rest: GET /_cat/pit_segments/_all
-->
{% capture step1_rest %}
GET /_cat/pit_segments/_all
{% endcapture %}

{% capture step1_python %}

response = client.cat.all_pit_segments()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

如果没有分段（没有存储的数据），API 不会返回任何信息。

## 示例请求：通过 ID 列出 PIT 的 PIT 分段

要列出一个或多个 PIT 的分段，请在请求正文中指定它们的 PIT ID：

<!-- spec_insert_start
component: example_code
rest: GET /_cat/pit_segments
body: |
{
    "pit_id": [
        "o463QQEPbXktaW5kZXgtMDAwMDAxFkhGN09fMVlPUkVPLXh6MUExZ1hpaEEAFjBGbmVEZHdGU1EtaFhhUFc4ZkR5cWcAAAAAAAAAAAEWaXBPNVJtZEhTZDZXTWFFR05waXdWZwEWSEY3T18xWU9SRU8teHoxQTFnWGloQQAA",
        "o463QQEPbXktaW5kZXgtMDAwMDAxFkhGN09fMVlPUkVPLXh6MUExZ1hpaEEAFjBGbmVEZHdGU1EtaFhhUFc4ZkR5cWcAAAAAAAAAAAIWaXBPNVJtZEhTZDZXTWFFR05waXdWZwEWSEY3T18xWU9SRU8teHoxQTFnWGloQQAA"
    ]
}
-->
{% capture step1_rest %}
GET /_cat/pit_segments
{
  "pit_id": [
    "o463QQEPbXktaW5kZXgtMDAwMDAxFkhGN09fMVlPUkVPLXh6MUExZ1hpaEEAFjBGbmVEZHdGU1EtaFhhUFc4ZkR5cWcAAAAAAAAAAAEWaXBPNVJtZEhTZDZXTWFFR05waXdWZwEWSEY3T18xWU9SRU8teHoxQTFnWGloQQAA",
    "o463QQEPbXktaW5kZXgtMDAwMDAxFkhGN09fMVlPUkVPLXh6MUExZ1hpaEEAFjBGbmVEZHdGU1EtaFhhUFc4ZkR5cWcAAAAAAAAAAAIWaXBPNVJtZEhTZDZXTWFFR05waXdWZwEWSEY3T18xWU9SRU8teHoxQTFnWGloQQAA"
  ]
}
{% endcapture %}

{% capture step1_python %}


response = client.cat.pit_segments(
  body =   {
    "pit_id": [
      "o463QQEPbXktaW5kZXgtMDAwMDAxFkhGN09fMVlPUkVPLXh6MUExZ1hpaEEAFjBGbmVEZHdGU1EtaFhhUFc4ZkR5cWcAAAAAAAAAAAEWaXBPNVJtZEhTZDZXTWFFR05waXdWZwEWSEY3T18xWU9SRU8teHoxQTFnWGloQQAA",
      "o463QQEPbXktaW5kZXgtMDAwMDAxFkhGN09fMVlPUkVPLXh6MUExZ1hpaEEAFjBGbmVEZHdGU1EtaFhhUFc4ZkR5cWcAAAAAAAAAAAIWaXBPNVJtZEhTZDZXTWFFR05waXdWZwEWSEY3T18xWU9SRU8teHoxQTFnWGloQQAA"
    ]
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

```json
index  shard prirep ip            segment generation docs.count docs.deleted  size size.memory committed searchable version compound
index1 0     r      10.212.36.190 _0               0          4            0 3.8kb        1364 false     true       8.8.2   true
index1 1     p      10.212.36.190 _0               0          3            0 3.7kb        1364 false     true       8.8.2   true
index1 2     r      10.212.74.139 _0               0          2            0 3.6kb        1364 false     true       8.8.2   true
```
