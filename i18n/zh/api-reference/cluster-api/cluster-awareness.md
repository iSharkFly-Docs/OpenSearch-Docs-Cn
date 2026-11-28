---
layout: default
title: 集群路由和感知
nav_order: 20
parent: 集群 API
has_children: false
redirect_from:
  - /api-reference/cluster-awareness/
  - /opensearch/rest-api/cluster-awareness/
---

# 集群路由和感知
**1.0 版本引入**
{: .label .label-purple }

要控制搜索或 HTTP 流量的分布，你可以使用每个感知属性的权重来控制搜索或 HTTP 流量跨区域的分布。这通常用于区域部署、异构实例以及在区域故障期间将流量路由到其他区域。

## 路径和 HTTP 方法

```
PUT /_cluster/routing/awareness/<attribute>/weights
GET /_cluster/routing/awareness/<attribute>/weights?local
GET /_cluster/routing/awareness/<attribute>/weights
```

## 路径参数

参数 | 类型 | 描述
:--- | :--- | :---
attribute | 字符串 | 感知属性的名称，通常为 `zone`。属性名称必须与在为区域分配权重时请求正文中列出的值匹配。

## 请求正文参数

参数 | 类型 | 描述
:--- | :--- | :---
weights | JSON 对象 | 在 PUT 请求的请求正文中为属性分配权重。权重可以设置为任何比例，例如 2:3:5。在 3 个区域的 2:3:5 比例中，对于发送到集群的每 100 个请求，每个区域将以随机顺序接收 20、30 或 50 个搜索请求。当分配的权重为 `0` 时，该区域不会接收任何搜索流量。
_version | 字符串 | 通过版本控制实现乐观并发控制（OCC）。该参数使用简单版本控制，如 `1`，并根据每次后续修改向上递增。这允许发起请求的任何服务器验证区域是否已被修改。


在以下示例请求正文中，`zone_1` 和 `zone_2` 各接收 50 个请求，而 `zone_3` 被阻止接收请求：

```
{ 
      "weights":
      {
        "zone_1": "5", 
        "zone_2": "5", 
        "zone_3": "0"
      }
      "_version" : 1
}
```

## 示例：加权轮询搜索

以下示例请求使用未定义的比例为搜索流量创建轮询分片分配：

#### 请求

```json
PUT /_cluster/routing/awareness/zone/weights
{ 
      "weights":
      {
        "zone_1": "1", 
        "zone_2": "1", 
        "zone_3": "0"
      }
      "_version" : 1
}
```
{% include copy-curl.html %}

#### 响应

```
{
     "acknowledged": true
}
```


## 示例：获取所有区域的权重

以下示例请求获取所有区域的权重。

#### 请求

```json
GET /_cluster/routing/awareness/zone/weights
```
{% include copy-curl.html %}

#### 响应

OpenSearch 返回每个区域的权重：

```json
{
      "weights":
      {
      
        "zone_1": "1.0", 
        "zone_2": "1.0", 
        "zone_3": "0.0"
      },
      "_version":1
}
```

## 示例：删除权重

你可以使用 `DELETE` 方法删除每个区域的权重比例。

#### 请求

```json
DELETE /_cluster/routing/awareness/zone/weights
```
{% include copy-curl.html %}

#### 响应

```json
{
   "_version":1
}
```

## 后续步骤

- 有关区域停用的更多信息，请参阅[集群停用]({{site.url}}{{site.baseurl}}/api-reference/cluster-decommission/)。
- 有关分配感知的更多信息，请参阅[集群形成]({{site.url}}{{site.baseurl}}/opensearch/cluster/#advanced-step-6-configure-shard-allocation-awareness-or-forced-awareness)。
