---
layout: default
title: 集群停用
nav_order: 30
parent: 集群 API
has_children: false
redirect_from: 
  - /api-reference/cluster-decommission/
  - /opensearch/rest-api/cluster-decommission/
---

# 集群停用
**1.0 版本引入**
{: .label .label-purple }

集群停用操作增加了基于感知的停用支持。它对多区域部署非常有益，其中感知属性（如 `zones`）可以帮助以受控方式将新升级应用于集群。这在中断期间特别有用，在这种情况下，你可以停用不健康的区域以防止复制请求停滞并防止请求积压变得过大。

有关分配感知的更多信息，请参阅[分片分配感知]({{site.url}}{{site.baseurl}}//opensearch/cluster/#shard-allocation-awareness)。


## HTTP 和路径方法

```
PUT  /_cluster/decommission/awareness/{awareness_attribute_name}/{awareness_attribute_value}
GET  /_cluster/decommission/awareness/{awareness_attribute_name}/_status
DELETE /_cluster/decommission/awareness
```

## URL 参数

参数 | 类型 | 描述
:--- | :--- | :---
awareness_attribute_name | 字符串 | 感知属性的名称，通常为 `zone`。
awareness_attribute_value | 字符串 | 感知属性的值。例如，如果你在两个不同的区域中分配了分片，你可以给每个区域一个 `zone-a` 或 `zoneb` 的值。集群停用操作会停用方法中列出的区域。


## 示例：停用和重新启用区域

你可以使用以下示例请求来停用和重新启用区域：

#### 请求

以下示例请求停用 `zone-a`：

```json
PUT /_cluster/decommission/awareness/<zone>/<zone-a>
```
{% include copy-curl.html %}

如果你想重新启用已停用的区域，你可以使用 `DELETE` 方法：

```json
DELETE /_cluster/decommission/awareness
```
{% include copy-curl.html %}

#### 响应


```json
{
      "acknowledged": true
}
```

## 示例：获取区域停用状态

以下示例请求返回所有区域的停用状态。

#### 请求

```json
GET /_cluster/decommission/awareness/zone/_status
```
{% include copy-curl.html %}

#### 响应

```json
{
     "zone-1": "INIT | DRAINING | IN_PROGRESS | SUCCESSFUL | FAILED"
}
```


## 后续步骤

- 有关区域感知和权重的更多信息，请参阅[集群感知]({{site.url}}{{site.baseurl}}/api-reference/cluster-awareness/)。
- 有关分配感知的更多信息，请参阅[集群形成]({{site.url}}{{site.baseurl}}/opensearch/cluster/#advanced-step-6-configure-shard-allocation-awareness-or-forced-awareness)。
