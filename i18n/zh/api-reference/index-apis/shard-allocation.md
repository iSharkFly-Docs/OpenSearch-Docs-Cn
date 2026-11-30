---
layout: default
title: 分片分配
parent: 索引块和分配
grand_parent: 索引 API
nav_order: 20
---

# 分片分配过滤
**引入版本 1.0**
{: .label .label-purple }

分片分配过滤允许您通过匹配节点属性来约束索引分片的放置位置。您可以使用它将分片固定到某些节点、避开节点或要求特定的硬件或区域。分片仅分配给满足所有活动过滤器的节点，包括索引级分片分配过滤和[集群级路由感知]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-awareness/)。

## 端点

```json
PUT /{index}/_settings
GET /{index}/_settings
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

参数 | 数据类型 | 描述
:--- | :--- | :---
`index` | String | 要更新或读取设置的一个或多个逗号分隔的索引。使用 `_all` 或 `*` 定位所有索引。 |

## 内置和自定义属性

您可以过滤内置属性或您定义的任何自定义节点属性。例如，可以通过在 `opensearch.yml` 中添加 `node.attr.zone: zone-a` 来定义自定义属性。支持以下内置属性。

属性 | 描述
:--- | :---
`_name` | 按节点名称匹配。
`_host_ip` | 按主机 IP 地址匹配。
`_publish_ip` | 按发布 IP 地址匹配。
`_ip` | 匹配 `_host_ip` 或 `_publish_ip`。
`_host` | 按主机名匹配。
`_id` | 按节点 ID 匹配。
`_tier` | 按数据层角色匹配节点。

## 过滤器类型

使用以下索引设置。

设置 | 效果
:--- | :---
`index.routing.allocation.include.<attr>` | 将分片分配给匹配**任何**提供的值的节点。
`index.routing.allocation.exclude.<attr>` | **不**将分片分配给匹配**任何**提供的值的节点。
`index.routing.allocation.require.<attr>` | **仅**将分片分配给匹配**所有**提供的值的节点。

## 示例请求

以下示例展示了使用分片分配过滤器的不同方式。

### 仅将索引分配给特定区域

使用以下命令将索引分配给 `zone-a` 中的节点：

```json
PUT /test-index/_settings
{
  "index.routing.allocation.require.zone": "zone-a"
}
```
{% include copy-curl.html %}

### 按 IP 分配给节点子集

```json
PUT /test-index/_settings
{
  "index.routing.allocation.include._ip": "10.0.0.12,10.0.0.13"
}
```
{% include copy-curl.html %}

### 从节点中排除索引

以下命令从节点 `data-node-3` 中排除索引：

```json
PUT /test-index/_settings
{
  "index.routing.allocation.exclude._name": "data-node-3"
}
```
{% include copy-curl.html %}

### 组合过滤器

以下命令配置所需的机架但排除节点 `data-node-7`：

```json
PUT /test-index/_settings
{
  "index": {
    "routing.allocation.require.rack": "r1",
    "routing.allocation.exclude._name": "data-node-7"
  }
}
```
{% include copy-curl.html %}

### 清除过滤器

要清除过滤器，将其值设置为 `null` 或空字符串 `""`：

```json
PUT /test-index/settings
{
  "persistent": {
    "index.routing.allocation.exclude._host_ip": null
  }
}
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "acknowledged": true
}
```


