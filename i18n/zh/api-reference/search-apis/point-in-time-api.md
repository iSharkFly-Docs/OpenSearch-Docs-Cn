---
layout: default
title: Point in Time
nav_order: 25
has_children: false
parent: Search APIs
redirect_from:
  - /opensearch/point-in-time-api/
  - /search-plugins/point-in-time-api/
  - /search-plugins/searching-data/point-in-time-api/
---

# Point in Time API

使用 [Point in Time (PIT)]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/point-in-time/) API 来管理 PIT。 

---

#### 目录
- TOC
{:toc}

---

## 创建 PIT
**引入版本 2.4**
{: .label .label-purple }

创建一个 PIT。`keep_alive` 查询参数是必需的；它指定保持 PIT 的时间长度。

每个节点可以保存有限数量的开放 PIT，由 `search.max_open_pit_context` 设置设置（默认为 `300`）。有关更多信息，请参阅 [PIT 设置]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/point-in-time/#pit-settings)。

### 端点

```json
POST /{target_indexes}/_search/point_in_time
```

### 路径参数

参数 | 数据类型 | 描述 
:--- | :--- | :---
`target_indexes` | String | PIT 的目标索引的名称。可以包含逗号分隔的列表或通配符索引模式。

### 查询参数

参数 | 数据类型 | 描述
:--- | :--- | :---
`keep_alive` | Time | 保持 PIT 的时间量。每次搜索使用 PIT 时都会重新启动倒计时。如果搜索指定了 `keep_alive` 值，PIT 的 keep-alive 变为当前值和新值中的较大值，因此较短的值不会缩短它。最大值由 `point_in_time.max_keep_alive` 集群设置设置（默认为 `24h`）。必需。
`preference` | String | 用于执行搜索的节点或分片。可选。
`routing` | String | 将 PIT 路由到指定路由值的分片。可选。默认情况下，使用所有分片。
`expand_wildcards` | String | 可以匹配通配符模式的索引类型。支持逗号分隔的值。有效值为以下值：<br>- `all`：匹配任何索引或数据流，包括隐藏索引或数据流。<br>- `open`：匹配开放的非隐藏索引或非隐藏数据流。<br>- `hidden`：匹配隐藏索引或数据流。必须与 `open` 组合。<br>- `none`：不接受通配符模式。<br>关闭的索引不能是 PIT 目标，因此不支持 `closed` 值。可选。默认值为 `open`。
`ignore_unavailable` | Boolean | 创建 PIT 时是否忽略缺失或关闭的索引。如果为 `false`，当任何目标索引缺失或关闭时，请求失败。可选。默认值为 `false`。
`allow_partial_pit_creation` | Boolean | 指定是否创建具有部分故障的 PIT。如果为 `false`，当任何分片不可用时请求失败。可选。默认值为 `true`。

#### 示例请求

<!-- spec_insert_start
component: example_code
rest: POST /my-index-1/_search/point_in_time?keep_alive=100m
-->
{% capture step1_rest %}
POST /my-index-1/_search/point_in_time?keep_alive=100m
{% endcapture %}

{% capture step1_python %}


response = client.create_pit(
  index = "my-index-1",
  params = { "keep_alive": "100m" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

#### 示例响应

```json
{
    "pit_id": "o463QQEPbXktaW5kZXgtMDAwMDAxFnNOWU43ckt3U3IyaFVpbGE1UWEtMncAFjFyeXBsRGJmVFM2RTB6eVg1aVVqQncAAAAAAAAAAAIWcDVrM3ZIX0pRNS1XejE5YXRPRFhzUQEWc05ZTjdyS3dTcjJoVWlsYTVRYS0ydwAA",
    "_shards": {
        "total": 1,
        "successful": 1,
        "skipped": 0,
        "failed": 0
    },
    "creation_time": 1658146050064
}
```

### 响应正文字段

字段 | 数据类型 | 描述 
:--- | :--- | :---  
`pit_id` | [Base64 编码的二进制]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/binary/) | PIT ID。
`_shards` | Object | 有关创建 PIT 的分片的信息。
`creation_time` | `long` | 创建 PIT 的时间（自 epoch 以来的毫秒数）。 

`_shards` 对象包含以下字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`total` | Integer | PIT 针对的分片总数。
`successful` | Integer | 成功创建 PIT 的分片数量。
`skipped` | Integer | 跳过的分片数量。
`failed` | Integer | 无法创建 PIT 的分片数量。

## 扩展 PIT 时间

要使用 PIT 进行搜索，请在搜索请求的 `pit` 对象中提供 PIT ID。不要在请求路径中指定索引，因为 PIT 已经确定了目标索引；同时指定索引和 PIT 的搜索将被拒绝。有关更多信息，请参阅[使用 PIT 和 search_after 进行分页]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/point-in-time/#pagination-with-pit-and-search_after)。

您可以在执行搜索时通过在 `pit` 对象中提供 `keep_alive` 参数来扩展 PIT 时间：

```json
GET /_search
{
  "size": 10000,
  "query": {
    "match" : {
      "user.id" : "elkbee"
    }
  },
  "pit": {
    "id":  "46ToAwMDaWR5BXV1aWQyKwZub2RlXzMAAAAAAAAAACoBYwADaWR4BXV1aWQxAgZub2RlXzEAAAAAAAAAAAEBYQADaWR5BXV1aWQyKgZub2RlXzIAAAAAAAAAAAwBYgACBXV1aWQyAAAFdXVpZDEAAQltYXRjaF9hbGw_gAAAAA==", 
    "keep_alive": "100m"
  },
  "sort": [ 
    {"@timestamp": {"order": "asc"}}
  ],
  "search_after": [  
    "2021-05-20T05:30:04.832Z"
  ]
}
```

搜索请求中的 `keep_alive` 参数是可选的。每次使用 PIT 的搜索都会重新启动 keep-alive 倒计时。如果指定 `keep_alive`，PIT 的 keep-alive 变为当前值和新值中的较大值。
{: .note}

## 列出所有 PIT
**引入版本 2.4**
{: .label .label-purple }

返回 OpenSearch 集群中的所有 PIT。

### 跨集群行为

List All PITs API 仅返回本地 PIT 或混合 PIT（在本地和远程集群中创建的 PIT）。它不返回完全远程的 PIT。 

#### 示例请求

<!-- spec_insert_start
component: example_code
rest: GET /_search/point_in_time/_all
-->
{% capture step1_rest %}
GET /_search/point_in_time/_all
{% endcapture %}

{% capture step1_python %}

response = client.get_all_pits()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

#### 示例响应

```json
{
    "pits": [
        {
            "pit_id": "o463QQEPbXktaW5kZXgtMDAwMDAxFnNOWU43ckt3U3IyaFVpbGE1UWEtMncAFjFyeXBsRGJmVFM2RTB6eVg1aVVqQncAAAAAAAAAAAEWcDVrM3ZIX0pRNS1XejE5YXRPRFhzUQEWc05ZTjdyS3dTcjJoVWlsYTVRYS0ydwAA",
            "creation_time": 1658146048666,
            "keep_alive": 6000000
        },
        {
            "pit_id": "o463QQEPbXktaW5kZXgtMDAwMDAxFnNOWU43ckt3U3IyaFVpbGE1UWEtMncAFjFyeXBsRGJmVFM2RTB6eVg1aVVqQncAAAAAAAAAAAIWcDVrM3ZIX0pRNS1XejE5YXRPRFhzUQEWc05ZTjdyS3dTcjJoVWlsYTVRYS0ydwAA",
            "creation_time": 1658146050064,
            "keep_alive": 6000000
        }
    ]
}
```

### 响应正文字段

字段 | 数据类型 | 描述 
:--- | :--- | :---  
`pits` | Array of JSON objects | 所有 PIT 的列表。 

每个 PIT 对象包含以下字段。

字段 | 数据类型 | 描述 
:--- | :--- | :---  
`pit_id` | [Base64 编码的二进制]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/binary/) | PIT ID。
`creation_time` | `long` | 创建 PIT 的时间（自 epoch 以来的毫秒数）。 
`keep_alive` | `long` |  保持 PIT 的时间量（以毫秒为单位）。

## 删除 PIT
**引入版本 2.4**
{: .label .label-purple }

删除一个、多个或所有 PIT。当 `keep_alive` 时间段过去时，PIT 会自动删除。但是，要释放资源，您可以使用 Delete PIT API 删除 PIT。Delete PIT API 支持按 ID 删除 PIT 列表或一次删除所有 PIT。

### 跨集群行为

Delete PITs by ID API 完全支持删除跨集群 PIT。 

Delete All PITs API 仅删除本地 PIT 或混合 PIT（在本地和远程集群中创建的 PIT）。它不删除完全远程的 PIT。 

#### 示例请求：删除所有 PIT

Delete All PITs API 删除集群中的每个 PIT，包括其他用户和应用程序创建的 PIT。使用已删除 PIT 的搜索将失败。
{: .warning}

<!-- spec_insert_start
component: example_code
rest: DELETE /_search/point_in_time/_all
-->
{% capture step1_rest %}
DELETE /_search/point_in_time/_all
{% endcapture %}

{% capture step1_python %}

response = client.delete_all_pits()
{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

如果您想删除一个或多个 PIT，请在请求正文中指定它们的 PIT ID。

### 请求正文字段

字段 | 数据类型 | 描述  
:--- | :--- | :---
`pit_id` | [Base64 编码的二进制]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/binary/)或二进制数组 | 要删除的 PIT 的 PIT ID。必需。

#### 示例请求：按 ID 删除 PIT

<!-- spec_insert_start
component: example_code
rest: DELETE /_search/point_in_time
body: |
{
    "pit_id": [
        "o463QQEPbXktaW5kZXgtMDAwMDAxFkhGN09fMVlPUkVPLXh6MUExZ1hpaEEAFjBGbmVEZHdGU1EtaFhhUFc4ZkR5cWcAAAAAAAAAAAEWaXBPNVJtZEhTZDZXTWFFR05waXdWZwEWSEY3T18xWU9SRU8teHoxQTFnWGloQQAA",
        "o463QQEPbXktaW5kZXgtMDAwMDAxFkhGN09fMVlPUkVPLXh6MUExZ1hpaEEAFjBGbmVEZHdGU1EtaFhhUFc4ZkR5cWcAAAAAAAAAAAIWaXBPNVJtZEhTZDZXTWFFR05waXdWZwEWSEY3T18xWU9SRU8teHoxQTFnWGloQQAA"
    ]
}
-->
{% capture step1_rest %}
DELETE /_search/point_in_time
{
  "pit_id": [
    "o463QQEPbXktaW5kZXgtMDAwMDAxFkhGN09fMVlPUkVPLXh6MUExZ1hpaEEAFjBGbmVEZHdGU1EtaFhhUFc4ZkR5cWcAAAAAAAAAAAEWaXBPNVJtZEhTZDZXTWFFR05waXdWZwEWSEY3T18xWU9SRU8teHoxQTFnWGloQQAA",
    "o463QQEPbXktaW5kZXgtMDAwMDAxFkhGN09fMVlPUkVPLXh6MUExZ1hpaEEAFjBGbmVEZHdGU1EtaFhhUFc4ZkR5cWcAAAAAAAAAAAIWaXBPNVJtZEhTZDZXTWFFR05waXdWZwEWSEY3T18xWU9SRU8teHoxQTFnWGloQQAA"
  ]
}
{% endcapture %}

{% capture step1_python %}


response = client.delete_pit(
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

#### 示例响应

对于每个 PIT，响应包含一个带有 PIT ID 和 `successful` 字段的 JSON 对象，该字段指定删除是否成功。部分失败被视为失败。 

```json
{
    "pits": [
        {
            "successful": true,
            "pit_id": "o463QQEPbXktaW5kZXgtMDAwMDAxFkhGN09fMVlPUkVPLXh6MUExZ1hpaEEAFjBGbmVEZHdGU1EtaFhhUFc4ZkR5cWcAAAAAAAAAAAEWaXBPNVJtZEhTZDZXTWFFR05waXdWZwEWSEY3T18xWU9SRU8teHoxQTFnWGloQQAA"
        },
        {
            "successful": false,
            "pit_id": "o463QQEPbXktaW5kZXgtMDAwMDAxFkhGN09fMVlPUkVPLXh6MUExZ1hpaEEAFjBGbmVEZHdGU1EtaFhhUFc4ZkR5cWcAAAAAAAAAAAIWaXBPNVJtZEhTZDZXTWFFR05waXdWZwEWSEY3T18xWU9SRU8teHoxQTFnWGloQQAA"
        }
    ]
}
```

### 响应正文字段

字段 | 数据类型 | 描述  
:--- | :--- | :---
`successful` | Boolean | 删除操作是否成功。
`pit_id` | [Base64 编码的二进制]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/binary/)  | 要删除的 PIT 的 PIT ID。

## 安全模型

本节描述在启用 Security 插件的情况下运行 OpenSearch 时使用 PIT API 操作所需的权限。

您可以使用 `point_in_time_full_access` 角色访问所有 PIT API 操作。如果此角色不能满足您的需求，请混合和匹配单个 PIT 权限以适应您的用例。每个操作对应于 REST API 中的一个操作。例如，`indices:data/read/point_in_time/create` 权限允许您创建 PIT。以下是可能的权限：

- `indices:data/read/point_in_time/create` &ndash; Create API
- `indices:data/read/point_in_time/delete` &ndash; Delete API
- `indices:data/read/point_in_time/readall` &ndash; List All PITs API
- `indices:data/read/search` &ndash; Search API
- `indices:monitor/point_in_time/segments` &ndash; PIT Segments API

对于 `all` API 操作，例如 list all 和 delete all，用户需要所有索引 (*) 权限。对于 API 操作（如 search、create PIT 或 delete list），用户只需要单个索引权限。

PIT ID 在保存时始终包含底层（已解析）索引。以下部分描述别名和数据流所需的权限。

### 别名权限

对于别名，用户必须对任何 PIT 操作具有索引**或**别名权限。

### 数据流权限

对于数据流，用户必须对任何 PIT 操作同时具有数据流**和**数据流的后备索引权限。例如，用户必须对 `data-stream-11` 数据流及其后备索引 `.ds-my-data-stream11-000001` 具有权限。

如果用户仅具有数据流权限，他们将能够创建 PIT，但如果没有后备索引权限，他们将无法将 PIT ID 用于其他操作（如搜索）。
