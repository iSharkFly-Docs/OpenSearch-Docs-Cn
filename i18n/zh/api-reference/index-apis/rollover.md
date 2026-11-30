---
layout: default
title: 滚动索引
parent: 索引操作
grand_parent: 索引 API
nav_order: 70
---

# 滚动索引 API
**引入版本 1.0**
{: .label .label-purple }

滚动索引 API 为数据流或索引别名创建新索引，可以是无条件的，也可以在当前写索引满足指定条件时创建。

## 端点

```json
POST /{rollover-target}/_rollover/
POST /{rollover-target}/_rollover/{target-index}
```

## 滚动类型

您可以滚动数据流、具有一个索引的索引别名或具有写索引的索引别名。

### 数据流

当您对数据流执行滚动操作时，API 为该流生成一个新的写索引。同时，流的前一个写索引转换为常规后备索引。此外，滚动过程会增加数据流的代数计数。数据流滚动不支持 `target-index` 路径参数或 `aliases`、`mappings` 和 `settings` 请求正文字段，因为数据流命名其后备索引，其索引模板配置它们。

### 具有一个索引的索引别名

当对与单个索引关联的索引别名发起滚动时，API 生成新索引并将原始索引与别名解除关联。

### 具有写索引的索引别名

当索引别名引用多个索引时，必须将一个索引指定为写索引。在滚动期间，API 创建一个新的写索引，其 `is_write_index` 属性设置为 `true`，同时更新前一个写索引，将其 `is_write_index` 属性设置为 `false`。

## 为别名递增索引名称

在索引别名滚动过程中，如果您不指定自定义名称并且当前索引的名称以连字符后跟数字结尾（例如，`my-index-000001` 或 `my-index-3`），则滚动操作将自动为新索引的名称递增该数字。例如，滚动 `my-index-000001` 将生成 `my-index-000002`。数字部分始终用前导零填充以确保一致的六个字符长度。

## 在索引滚动中使用日期数学

当将索引别名用于时间序列数据时，您可以在索引名称中使用[日期数学]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/date/)来跟踪滚动日期。例如，您可以创建一个指向 `my-index-{now/d}-000001` 的别名。如果您在 2029 年 6 月 11 日创建别名，则索引名称将为 `my-index-2029.06.11-000001`。对于 2029 年 6 月 12 日的滚动，新索引将命名为 `my-index-2029.06.12-000002`。有关实际示例，请参阅[滚动具有写索引的索引别名](#rolling-over-an-index-alias-with-a-write-index)。有关完整的日期数学索引名称语法以及必须在请求 URL 中编码的字符，请参阅[索引名称中的日期数学]({{site.url}}{{site.baseurl}}/api-reference/index-name-syntax/#date-math-in-index-names)。

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 描述 
:--- | :--- | :--- 
`rollover-target` | String | 要滚动的数据流或索引别名的名称。必需。 |
`target-index` | String | 要创建的索引的名称。支持日期数学。数据流不支持此参数。如果别名的当前写索引的名称不以 `-` 和数字结尾，例如 `my-index-000001` 或 `my-index-2`，则该参数是必需的。 

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

参数 | 数据类型 | 描述 
:--- | :--- | :--- 
`cluster_manager_timeout` | Time | 等待与集群管理节点连接的时间量。默认为 `30s`。
`dry_run` | Boolean | 如果为 `true`，OpenSearch 检查当前索引是否满足滚动条件并返回将创建的索引的名称，但不执行滚动。默认为 `false`。
`timeout` | Time | 等待响应的时间量。默认为 `30s`。
`wait_for_active_shards` | String | 在 OpenSearch 返回响应之前必须处于活动状态的新索引的分片副本数。默认为 `1`（仅主分片）。您还可以设置为 `all` 或正整数。大于 `1` 的值需要副本。例如，如果您指定值 `3`，则新索引必须有两个副本分布在两个附加节点上。无论此设置如何，都会执行滚动。如果所需的分片在 `cluster_manager_timeout` 期间内未处于活动状态，则响应包含 `"shards_acknowledged": false`。

## 请求正文字段

以下请求正文字段受支持。

### `aliases`

`aliases` 参数指定要添加到新索引的别名。它是可选的。`aliases` 对象按别名名称键控。每个别名对象支持以下可选参数。


参数 | 类型 | 描述
:--- | :--- | :---
`filter` | Query DSL object | 限制别名可以访问的文档数量的查询。
`index_routing` | String | 将索引操作路由到特定分片的值。指定时，覆盖索引操作的 `routing` 值。
`is_hidden` | Boolean | 隐藏或显示别名。当为 `true` 时，别名是隐藏的。默认为 `false`。别名的索引必须具有此设置的匹配值。
`is_write_index` | Boolean | 指定写索引。当为 `true` 时，索引是别名的写索引。默认为 `false`。
`routing` | String | 用于将索引和搜索操作路由到特定分片的值。
`search_routing` | String | 将搜索操作路由到特定分片。指定时，它覆盖搜索操作的 `routing`。

### `mappings`

`mappings` 参数指定索引字段映射。它是可选的。有关更多信息，请参阅[映射和字段类型]({{site.url}}{{site.baseurl}}/mappings/)。

### `conditions`

`conditions` 参数是一个可选对象，定义触发滚动的标准。提供时，OpenSearch 仅在当前索引满足一个或多个指定条件时滚动。如果省略，则无条件发生滚动，没有先决条件。

对象正文支持以下参数。

参数 | 数据类型 | 描述 
:--- | :--- | :--- 
`max_age` | Time units | 在达到自索引创建以来的最大经过时间后触发滚动。可选。 |
`max_docs` | Integer | 在达到指定的最大文档数后触发滚动，不包括自上次刷新以来添加的文档和副本分片中的文档。可选。 
`max_size` | Byte units  | 当索引达到指定大小时触发滚动，计算为所有主分片的总大小。不计算副本。使用 `_cat indices` API 并检查 `pri.store.size` 值以查看当前索引大小。可选。

### `settings`

`settings` 参数指定索引配置选项。有关更多信息，请参阅[索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/)。

## 示例请求

以下示例说明了使用滚动索引 API。当满足以下一个或多个指定条件时发生滚动：

- 索引是在 5 天或更早之前创建的。
- 索引包含 500 个或更多文档。
- 索引为 100 GB 或更大。

### 滚动数据流

要创建数据流，首先创建一个为匹配 `my-data-stream*` 模式的索引启用数据流的索引模板：

```json
PUT _index_template/my-data-stream-template
{
  "index_patterns": ["my-data-stream*"],
  "data_stream": {}
}
```
{% include copy-curl.html %}

然后创建数据流：

```json
PUT _data_stream/my-data-stream
```
{% include copy-curl.html %}

有关更多信息，请参阅[数据流]({{site.url}}{{site.baseurl}}/im-plugin/data-streams/)。

如果当前写索引满足任何指定条件，以下请求将滚动数据流：

<!-- spec_insert_start
component: example_code
rest: POST /my-data-stream/_rollover
body: |
{
  "conditions": {
    "max_age": "5d",
    "max_docs": 500,
    "max_size": "100gb"
  }
}
-->
{% capture step1_rest %}
POST /my-data-stream/_rollover
{
  "conditions": {
    "max_age": "5d",
    "max_docs": 500,
    "max_size": "100gb"
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.rollover(
  alias = "my-data-stream",
  body =   {
    "conditions": {
      "max_age": "5d",
      "max_docs": 500,
      "max_size": "100gb"
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 滚动具有写索引的索引别名

以下请求创建一个日期时间索引并将其设置为 `my-alias` 的写索引。索引名称必须进行 URL 编码：`%3Cmy-index-%7Bnow%2Fd%7D-000001%3E` 是 `<my-index-{now/d}-000001>` 的编码形式，`{now/d}` 解析为当前日期：

```json
PUT %3Cmy-index-%7Bnow%2Fd%7D-000001%3E
{
  "aliases": {
    "my-alias": {
      "is_write_index": true
    }
  }
}
```
{% include copy-curl.html %}

下一个请求使用别名执行滚动：

<!-- spec_insert_start
component: example_code
rest: POST /my-alias/_rollover
body: |
{
  "conditions": {
    "max_age": "5d",
    "max_docs": 500,
    "max_size": "100gb"
  }
}
-->
{% capture step1_rest %}
POST /my-alias/_rollover
{
  "conditions": {
    "max_age": "5d",
    "max_docs": 500,
    "max_size": "100gb"
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.rollover(
  alias = "my-alias",
  body =   {
    "conditions": {
      "max_age": "5d",
      "max_docs": 500,
      "max_size": "100gb"
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

### 在滚动期间指定设置

在大多数情况下，您可以使用索引模板自动配置在滚动操作期间创建的索引。但是，当滚动索引别名时，您可以使用滚动索引 API 通过发送以下请求来引入额外的索引设置或覆盖模板中定义的设置：

<!-- spec_insert_start
component: example_code
rest: POST /my-alias/_rollover
body: |
{
  "settings": {
    "index.number_of_shards": 4
  }
}
-->
{% capture step1_rest %}
POST /my-alias/_rollover
{
  "settings": {
    "index.number_of_shards": 4
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.indices.rollover(
  alias = "my-alias",
  body =   {
    "settings": {
      "index.number_of_shards": 4
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->


## 示例响应

以下数据流滚动的示例响应显示除 `max_size` 之外的所有条件都已满足。如果写索引是新创建的并且不满足任何条件，则响应包含 `"rolled_over": false`，OpenSearch 不创建新索引：

```json
{
  "acknowledged": true,
  "shards_acknowledged": true,
  "old_index": ".ds-my-data-stream-000001",
  "new_index": ".ds-my-data-stream-000002",
  "rolled_over": true,
  "dry_run": false,
  "conditions": {
    "[max_age: 5d]": true,
    "[max_docs: 500]": true,
    "[max_size: 100gb]": false
  }
}
```

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/rollover`。
