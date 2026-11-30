---
layout: default
title: List API
nav_order: 20
has_children: true
redirect_from:
  - /api-reference/list/
---

# List API
**2.18 版本引入**
{: .label .label-purple }

List API 以分页格式检索有关索引和分片的统计信息。这简化了处理包含许多索引的响应的任务。

List API 支持两种操作：

- [列出索引]({{site.url}}{{site.baseurl}}/api-reference/list/list-indices/)
- [列出分片]({{site.url}}{{site.baseurl}}/api-reference/list/list-shards/)

## 共享查询参数

所有 List API 操作都支持以下可选查询参数。

参数 | 描述
:--- | :--- |
`v` |  通过向列添加标题来提供详细输出。
`help` | 列出给定操作的默认和其他可用标题。
`h`  |  将输出限制为特定标题。
`format` |  返回结果的格式。有效值为 `json`、`yaml`、`cbor` 和 `smile`。
`s` | 按指定列对输出进行排序。
`next_token` | 用于获取下一页结果的令牌。每个分页响应都以 `next_token` 值结束。在下一个请求中传递此值以检索下一页。当 `next_token` 为 `null` 时，表示所有结果都已返回。
`size` | 单页返回的最大条目数。
`sort` | 基于索引创建时间返回条目的顺序。有效值为 `asc`（最旧的优先）和 `desc`（最近创建的优先）。默认为 `asc`。

`size` 的默认值和允许值因操作而异。有关更多信息，请参阅[列出索引]({{site.url}}{{site.baseurl}}/api-reference/list/list-indices/)和[列出分片]({{site.url}}{{site.baseurl}}/api-reference/list/list-shards/)。

## 示例

以下示例展示如何使用可选查询参数来自定义所有 List API 响应。


### 获取详细输出

要查询索引及其统计信息并获得包含响应中所有列标题的详细输出，请使用 `v` 查询参数，如以下示例所示。

#### 请求

<!-- spec_insert_start
component: example_code
rest: GET /_list/indices?v
-->
{% capture step1_rest %}
GET /_list/indices?v
{% endcapture %}

{% capture step1_python %}


response = client.list.indices(
  params = { "v": "true" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

#### 响应

```json
health status index          uuid                   pri rep docs.count docs.deleted store.size pri.store.size
green  open   sample-index-1 L4tj1plyQLCjGegvdEI16A   1   0          3            0      4.7kb          4.7kb
yellow open   sample-index-2 n9sq3RtJR2mMmTqJF2Xh6w   1   1          5            0      4.8kb          4.8kb
next_token null
```


### 获取所有可用标题

要查看所有可用标题，请使用 `help` 参数，语法如下：

```json
GET _list/{operation_name}?help
```
{% include copy-curl.html %}

#### 请求

以下示例列出索引操作返回所有可用标题：

<!-- spec_insert_start
component: example_code
rest: GET /_list/indices?help
-->
{% capture step1_rest %}
GET /_list/indices?help
{% endcapture %}

{% capture step1_python %}


response = client.list.indices(
  params = { "help": "true" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

#### 响应

响应列出每个可用标题，后跟其别名和描述。以下示例响应已截断：

```json
health                                 | h                                                    | current health status
status                                 | s                                                    | open/close status
index                                  | i,idx                                                | index name
uuid                                   | id,uuid                                              | index uuid
pri                                    | p,shards.primary,shardsPrimary                       | number of primary shards
rep                                    | r,shards.replica,shardsReplica                       | number of replica shards
docs.count                             | dc,docsCount                                         | available docs
docs.deleted                           | dd,docsDeleted                                       | deleted docs
creation.date                          | cd                                                   | index creation date (millisecond value)
creation.date.string                   | cds                                                  | index creation date (as string)
store.size                             | ss,storeSize                                         | store size of primaries & replicas
pri.store.size                         |                                                      | store size of primaries
```

### 获取标题子集

要将输出限制为标题子集，请使用 `h` 参数，语法如下：

```json
GET _list/{operation_name}?h={header_name_1},{header_name_2}&v
```
{% include copy-curl.html %}

对于任何操作，您可以使用 `help` 参数确定哪些标题可用，然后使用 `h` 参数将输出限制为仅标题子集。

#### 请求

以下示例将响应中的索引限制为仅索引名称和健康状态标题：

<!-- spec_insert_start
component: example_code
rest: GET /_list/indices?h=health,index
-->
{% capture step1_rest %}
GET /_list/indices?h=health,index
{% endcapture %}

{% capture step1_python %}


response = client.list.indices(
  params = { "h": "health,index" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

#### 响应

```json
green  sample-index-1
yellow sample-index-2
next_token null
```


### 按标题排序

要在单个页面上按标题对输出进行排序，请使用 `s` 参数，语法如下：

```json
GET _list/{operation_name}?s={header_name_1},{header_name_2}
```
{% include copy-curl.html %}

#### 请求

以下示例请求先按健康状态然后按索引名称对索引进行排序，并将输出限制为健康状态和索引名称标题：

<!-- spec_insert_start
component: example_code
rest: GET /_list/indices?s=h,i&h=health,index
-->
{% capture step1_rest %}
GET /_list/indices?s=h,i&h=health,index
{% endcapture %}

{% capture step1_python %}


response = client.list.indices(
  params = { "s": "h,i", "h": "health,index" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

#### 响应

```json
green  sample-index-1
yellow sample-index-2
next_token null
```

### 以 JSON 格式检索数据

默认情况下，List API 以 `text/plain` 格式返回数据。其他支持的格式有 [YAML](https://yaml.org/)、[CBOR](https://cbor.io/) 和 [Smile](https://github.com/FasterXML/smile-format-specification)。


要以 JSON 格式检索数据，请使用 `format=json` 参数，语法如下：

```json
GET _list/{operation_name}?format=json
```
{% include copy-curl.html %}

如果您使用 Security 插件，请确保您具有适当的权限。
{: .note }

#### 请求

<!-- spec_insert_start
component: example_code
rest: GET /_list/indices?format=json
-->
{% capture step1_rest %}
GET /_list/indices?format=json
{% endcapture %}

{% capture step1_python %}


response = client.list.indices(
  params = { "format": "json" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

#### 响应

响应包含 JSON 格式的数据：

```json
{
  "next_token": null,
  "indices": [
    {
      "health": "green",
      "status": "open",
      "index": "sample-index-1",
      "uuid": "L4tj1plyQLCjGegvdEI16A",
      "pri": "1",
      "rep": "0",
      "docs.count": "3",
      "docs.deleted": "0",
      "store.size": "4.7kb",
      "pri.store.size": "4.7kb"
    },
    {
      "health": "yellow",
      "status": "open",
      "index": "sample-index-2",
      "uuid": "n9sq3RtJR2mMmTqJF2Xh6w",
      "pri": "1",
      "rep": "1",
      "docs.count": "5",
      "docs.deleted": "0",
      "store.size": "4.8kb",
      "pri.store.size": "4.8kb"
    }
  ]
}
```
