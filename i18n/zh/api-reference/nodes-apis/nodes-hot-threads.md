---
layout: default
title: 节点热线程
parent: 节点 API
nav_order: 30
---

# 节点热线程
**1.0 版本引入**
{: .label .label-purple }

节点热线程端点提供有关所选集群节点的繁忙 JVM 线程的信息。它提供了每个节点活动的独特视图。

#### 示例

```json
GET /_nodes/hot_threads
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```json
GET /_nodes/hot_threads
GET /_nodes/<nodeId>/hot_threads
```

## 路径参数

你可以在请求中包含以下可选路径参数。

参数 | 类型 | 描述
:--- | :--- | :---
nodeId | 字符串 | 用于过滤结果的节点 ID 的逗号分隔列表。支持[节点过滤器]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/index/#节点过滤器)。默认为 `_all`。

## 查询参数

你可以在请求中包含以下查询参数。所有查询参数都是可选的。

参数 | 类型 | 描述
:--- | :---| :---
snapshots | 整数 | 线程堆栈跟踪的样本数。默认为 `10`。
interval | 时间 | 连续样本之间的间隔。默认为 `500ms`。
threads | 整数 | 要返回信息的最繁忙线程数。默认为 `3`。
ignore_idle_threads | 布尔值 | 不显示处于已知空闲状态的线程，例如在套接字选择上等待或从空任务队列中拉取。默认为 `true`。
type | 字符串 | 支持的线程类型为 `cpu`、`wait` 或 `block`。默认为 `cpu`。
timeout | 时间 | 设置节点响应的时间限制。默认值为 `30s`。

#### 示例请求

```json
GET /_nodes/hot_threads
```
{% include copy-curl.html %}

#### 示例响应

```bash
::: {opensearch}{F-ByTQzVQ3GQeYzQJArJGQ}{GxbcLdCATPWggOuQHJAoCw}{127.0.0.1}{127.0.0.1:9300}{dimr}{shard_indexing_pressure_enabled=true}
   Hot threads at 2022-09-29T19:46:44.533Z, interval=500ms, busiestThreads=3, ignoreIdleThreads=true:
   
    0.1% (455.5micros out of 500ms) cpu usage by thread 'ScheduledMetricCollectorsExecutor'
     10/10 snapshots sharing following 2 elements
       java.base@17.0.4/java.lang.Thread.sleep(Native Method)
       org.opensearch.performanceanalyzer.collectors.ScheduledMetricCollectorsExecutor.run(ScheduledMetricCollectorsExecutor.java:100)
```

## 响应

与大多数 OpenSearch API 响应不同，此响应为文本格式。

它由响应中包含的每个集群节点的一个部分组成。

每个部分以包含以下段的单行开始：

行段 | 描述
:--- |:-------
<code>:::&nbsp;</code>  | 行开始（一个独特的视觉符号）。
`{global-eu-35}` | 节点名称。
`{uFPbKLDOTlOmdnwUlKW8sw}` | NodeId。
`{OAM8OT5CQAyasWuIDeVyUA}` | EphemeralId。
`{global-eu-35.local}` | 主机名。
`{[gdv2:a284:2acv:5fa6:0:3a2:7260:74cf]:9300}` | 主机地址。
`{dimr}` | 节点角色（d=数据，i=摄取，m=集群管理器，r=远程集群客户端）。
`{zone=west-a2, shard_indexing_pressure_enabled=true}` | 节点属性。

然后提供有关所选类型线程的信息。

```bash
::: {global-eu-35}{uFPbKLDOTlOmdnwUlKW8sw}{OAM8OT5CQAyasWuIDeVyUA}{global-eu-35.local}{[gdv2:a284:2acv:5fa6:0:3a2:7260:74cf]:9300}{dimr}{zone=west-a2, shard_indexing_pressure_enabled=true}
   Hot threads at 2022-04-01T15:15:27.658Z, interval=500ms, busiestThreads=3, ignoreIdleThreads=true:
   
    0.1% (645micros out of 500ms) cpu usage by thread 'opensearch[global-eu-35][transport_worker][T#7]'
     4/10 snapshots sharing following 3 elements
       io.netty.util.concurrent.SingleThreadEventExecutor$4.run(SingleThreadEventExecutor.java:986)
       io.netty.util.internal.ThreadExecutorMap$2.run(ThreadExecutorMap.java:74)
       java.base@11.0.14.1/java.lang.Thread.run(Thread.java:829)
```

## 所需权限

如果你使用安全插件，请确保设置以下权限：`cluster:monitor/nodes/hot_threads`。
