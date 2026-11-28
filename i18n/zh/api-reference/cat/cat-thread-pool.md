---
layout: default
title: CAT 线程池
parent: CAT API
nav_order: 75
has_children: false
redirect_from:
- /opensearch/rest-api/cat/cat-thread-pool/
---

# CAT 线程池
**1.0 版本引入**
{: .label .label-purple }

CAT 线程池操作列出每个节点上不同线程池的活动、排队和被拒绝的线程。

## 示例

```
GET _cat/thread_pool?v
```
{% include copy-curl.html %}

如果你想获取多个线程池的信息，请用逗号分隔线程池名称：

```
GET _cat/thread_pool/thread_pool_name_1,thread_pool_name_2,thread_pool_name_3
```
{% include copy-curl.html %}

如果你想将信息限制为特定线程池，请在查询后添加线程池名称：

```
GET _cat/thread_pool/<thread_pool_name>?v
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET _cat/thread_pool
```

## URL 参数

所有 CAT 线程池 URL 参数都是可选的。

除了[通用 URL 参数]({{site.url}}{{site.baseurl}}/api-reference/cat/index)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
local | 布尔值 | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认为 false。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。


## 响应

```json
node_name  name                      active queue rejected
odfe-node2 ad-batch-task-threadpool    0     0        0
odfe-node2 ad-threadpool               0     0        0
odfe-node2 analyze                     0     0        0s
```
