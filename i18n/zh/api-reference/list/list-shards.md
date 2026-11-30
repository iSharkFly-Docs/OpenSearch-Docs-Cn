---
layout: default
title: List shards
parent: List API
nav_order: 20
---

# List Shards API
**2.18 版本引入**
{: .label .label-purple }

列出分片操作以分页格式输出所有主分片和副本分片的状态及其分布方式。

## 端点

```json
GET _list/shards
GET _list/shards/{index}
```

## 查询参数

所有参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
`bytes` | 字节大小 | 指定字节大小单位，例如 `7kb` 或 `6gb`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/api-reference/units/)。
`local` | 布尔值 | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认为 `false`。
`cluster_manager_timeout` | 时间 | 等待连接到集群管理器节点的时间量。默认为 `30s`。
`cancel_after_time_interval` | 时间 | 分片请求取消后的时间量。默认为 `-1`（无超时）。
`time` | 时间 | 指定时间单位，例如 `5d` 或 `7h`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/api-reference/units/)。
`next_token` | 字符串 | 获取下一页索引。当为 `null` 时，仅提供第一页索引。默认为 `null`。
`size` | 整数 | 单个页面上显示的最大索引数。响应单页上的索引数不总是等于指定的 `size`。默认和最小值为 `2000`。最大值为 `20000`。
`sort` | 字符串 | 显示索引的顺序。如果为 `desc`，则首先显示最近创建的索引。如果为 `asc`，则首先显示最旧的索引。默认为 `asc`。

使用 `next_token` 查询参数时，使用响应生成的令牌来查看下一页索引。在 API 返回 `null` 后，API 中包含的所有索引都已返回。
{: .tip }

## 示例请求

要获取所有索引和分片的信息，请发送以下请求：

```json
GET /_list/shards?v
```

要获取下一页分片，请传递上一个响应中的 `next_token` 值。重复此请求，直到响应返回 `null` 的 `next_token`：

```json
GET /_list/shards?v&next_token=<next_token>
```

要将信息限制为特定索引，请在查询后添加索引名称，如以下示例所示：

<!-- spec_insert_start
component: example_code
rest: GET /_list/shards/<index>?v
-->
{% capture step1_rest %}
GET /_list/shards/<index>?v
{% endcapture %}

{% capture step1_python %}


response = client.list.shards(
  index = "<index>",
  params = { "v": "true" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

如果您想要获取多个索引的信息，请用逗号分隔索引，如以下示例所示：

<!-- spec_insert_start
component: example_code
rest: GET /_list/shards/index1,index2,index3?v
-->
{% capture step1_rest %}
GET /_list/shards/index1,index2,index3?v
{% endcapture %}

{% capture step1_python %}


response = client.list.shards(
  index = "index1,index2,index3",
  params = { "v": "true" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

**纯文本格式**

```json
index | shard | prirep | state   | docs | store | ip |       | node
plugins | 0   |   p    | STARTED |   0  |  208b | 172.18.0.4 | odfe-node1
plugins | 0   |   r    | STARTED |   0  |  208b | 172.18.0.3 |  odfe-node2
....
....
next_token MTcyOTE5NTQ5NjM5N3wub3BlbnNlYXJjaC1zYXAtbG9nLXR5cGVzLWNvbmZpZw==   
```

**JSON 格式**

```json
{
  "next_token": "MTcyOTE5NTQ5NjM5N3wub3BlbnNlYXJjaC1zYXAtbG9nLXR5cGVzLWNvbmZpZw==",
  "shards": [
    {
      "index": "plugins",
      "shard": "0",
      "prirep": "p",
      "state": "STARTED",
      "docs": "0",
      "store": "208B",
      "ip": "172.18.0.4",
      "node": "odfe-node1"
    },
    {
      "index": "plugins",
      "shard": "0",
      "prirep": "r",
      "state": "STARTED",
      "docs": "0",
      "store": "208B",
      "ip": "172.18.0.3",
      "node": "odfe-node2"
    }
  ]
}
```
