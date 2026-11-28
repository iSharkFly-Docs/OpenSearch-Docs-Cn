---
layout: default
title: 节点重新加载安全设置
parent: 节点 API
nav_order: 50
---

# 节点重新加载安全设置
**1.0 版本引入**
{: .label .label-purple }

节点重新加载安全设置端点允许你更改节点上的安全设置并重新加载安全设置，而无需重新启动节点。

## 路径和 HTTP 方法

```
POST _nodes/reload_secure_settings
POST _nodes/<nodeId>/reload_secure_settings
```

## 路径参数

你可以在请求中包含以下可选路径参数。

参数 | 类型 | 描述
:--- | :--- | :---
nodeId | 字符串 | 用于过滤结果的 nodeId 的逗号分隔列表。支持[节点过滤器]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/index/#节点过滤器)。默认为 `_all`。

## 请求字段

请求可能包含一个可选对象，其中包含 OpenSearch 密钥库的密码。

```json
{
  "secure_settings_password": "keystore_password"
}
```

#### 示例请求

以下是一个示例 API 请求：

```
POST _nodes/reload_secure_settings
```
{% include copy-curl.html %}

#### 示例响应

以下是一个示例响应：

```json
{
  "_nodes" : {
    "total" : 1,
    "successful" : 1,
    "failed" : 0
  },
  "cluster_name" : "opensearch-cluster",
  "nodes" : {
    "t7uqHu4SSuWObK3ElkCRfw" : {
      "name" : "opensearch-node1"
    }
  }
}
```

## 所需权限

如果你使用安全插件，请确保设置以下权限：`cluster:manage/nodes`。
