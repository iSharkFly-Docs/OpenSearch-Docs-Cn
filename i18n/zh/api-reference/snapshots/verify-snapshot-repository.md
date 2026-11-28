---
layout: default
title: 验证快照存储库
parent: 快照 API

nav_order: 4
---

# 验证快照存储库
**1.0 版本引入**
{: .label .label-purple }

验证快照存储库是否正常工作。在集群中的每个节点上验证存储库。

如果验证成功，验证快照存储库 API 返回连接到快照存储库的节点列表。如果验证失败，API 返回错误。

如果你使用安全插件，你必须拥有 `manage cluster` 权限。
{: .note}

## 路径参数

路径参数是可选的。

| 参数 | 数据类型 | 描述 | 
:--- | :--- | :---
| repository | 字符串 | 要验证的存储库名称。 |

## 查询参数

| 参数 | 数据类型 | 描述 | 
:--- | :--- | :---
| cluster_manager_timeout | 时间 | 等待连接到主节点的时间量。可选，默认为 `30s`。 |
| timeout | 时间 | 等待响应的时间段。如果在超时值之前未收到响应，请求将失败并返回错误。默认为 `30s`。 |

#### 示例请求

以下请求验证 my-opensearch-repo 是否正常工作：

````json
POST /_snapshot/my-opensearch-repo/_verify?timeout=0s&cluster_manager_timeout=50s
````

#### 示例响应

以下示例对应于上面[示例请求](#示例请求)部分中的请求。

`POST /_snapshot/my-opensearch-repo/_verify?timeout=0s&cluster_manager_timeout=50s` 请求返回以下字段：

````json
{
  "nodes" : {
    "by1kztwTRoeCyg4iGU5Y8A" : {
      "name" : "opensearch-node1"
    }
  }
}
````

在前面的示例中，一个节点连接到快照存储库。如果有更多连接，你将在响应中看到它们。示例：

````json
{
  "nodes" : {
    "lcfL6jv2jo6sMEtp4idMvg" : {
      "name" : "node-1"
    },
    "rEPtFT/B+cuuOHnQn0jy4s" : {
      "name" : "node-2"
  }
}
````

## 响应字段

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| nodes | 对象 | 连接到快照存储库的节点列表（不是数组）。每个节点本身是一个属性，其中节点 ID 是键，名称有一个 ID（对象）和一个名称（字符串）。 |
