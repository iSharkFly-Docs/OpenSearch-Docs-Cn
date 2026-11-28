---
layout: default
title: 悬空索引
parent: 索引 API
nav_order: 30
---

# 悬空索引 API
**1.0 版本引入**
{: .label .label-purple }

节点加入集群后，如果节点本地目录中存在集群中尚不存在的任何分片，就会出现悬空索引。悬空索引可以被列出、删除或导入。

## 路径和 HTTP 方法

列出悬空索引：

```
GET /_dangling
```

导入悬空索引：

```
POST /_dangling/<index-uuid>
```

删除悬空索引：

```
DELETE /_dangling/<index-uuid>
```

## 路径参数

路径参数是必需的。

路径参数 | 描述
:--- | :---
index-uuid | 索引的 UUID。

## 查询参数

查询参数是可选的。

查询参数 | 数据类型 | 描述
:--- | :--- | :---
accept_data_loss | 布尔值 | 对于 `import` 或 `delete` 必须设置为 `true`，因为 OpenSearch 不知道悬空索引数据来自何处。
timeout | 时间单位 | 等待响应的时间量。如果在定义的时间段内未收到响应，则返回错误。默认为 `30` 秒。
cluster_manager_timeout | 时间单位 | 等待连接到集群管理器的时间量。如果在定义的时间段内未收到响应，则返回错误。默认为 `30` 秒。

## 示例

以下是示例请求和示例响应。

#### 列表示例

````bash
GET /_dangling
````
{% include copy-curl.html %}

#### 导入示例

````bash
POST /_dangling/msdjernajxAT23RT-BupMB?accept_data_loss=true
````
{% include copy-curl.html %}
 
#### 删除示例

````bash
DELETE /_dangling/msdjernajxAT23RT-BupMB?accept_data_loss=true
````

#### 响应正文示例

````json
{
    "_nodes": {
        "total": 1,
        "successful": 1,
        "failed": 0
    },
    "cluster_name": "opensearch-cluster",
    "dangling_indices": [msdjernajxAT23RT-BupMB]
}
````
