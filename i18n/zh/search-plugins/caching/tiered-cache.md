---
layout: default
title: 分层缓存
parent: 缓存
grand_parent: 改进搜索性能
nav_order: 10
---

# 分层缓存

分层缓存是一个多级缓存，其中每一层都有自己的特性和性能级别。通过组合不同的层，您可以在缓存性能和大小之间实现平衡。

## 分层缓存的类型

OpenSearch 提供了一种分层溢出缓存的实现。它被称为 `tiered_spillover`，其实现存储在 `cache-common` 模块中。它有两层：上层和下层。虽然每一层可以使用任何可插拔缓存实现，但通常上层将是较小且更快的堆内层，例如 `opensearch_onheap`，下层将是较大且较慢的磁盘层，例如 `ehcache_disk`。可以使用设置 `indices.requests.cache.tiered_spillover.disk.store.enabled` 动态启用和禁用此下层。

进入缓存的项目首先会进入上层（堆内层）。一旦上层满了，它就会驱逐项目（通常按 LRU 顺序，尽管缓存实现可以按任何顺序驱逐项目）。这些被驱逐的项目会进入下层（磁盘层）。当磁盘层满时，它驱逐的项目会完全从缓存中删除。如果下层被禁用，从上层驱逐的项目将离开缓存。

请注意，给定的键一次只能在一层中；上层不包含下层的子集。获取键时，会依次检查每一层。

您可以使用 `tiered_spillover` 使磁盘层非常大——比在内存中时可能的更大。这允许您缓存更多项目而不使用额外的堆空间。

## 安装所需插件

要使用分层缓存，请安装 `cache-ehcache` 插件。此插件提供磁盘缓存实现 `ehcache_disk`，可用作分层缓存中的磁盘层。有关安装非捆绑插件的更多信息，请参阅[附加插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/#additional-plugins)。

如果未安装 `cache-ehcache` 插件或未设置磁盘缓存属性，分层缓存将无法初始化。
{: .warning}

## 分层缓存设置

在 OpenSearch 2.14 及更高版本中，请求缓存可以使用 `tiered_spillover` 缓存或任何其他可插拔缓存实现。首先，在 `opensearch.yml` 文件中配置以下设置。

### 缓存存储名称

要使用 OpenSearch 提供的分层溢出缓存实现，请将缓存存储名称设置为 `tiered_spillover`，如以下示例所示：

```yaml
indices.requests.cache.store.name: tiered_spillover
```
{% include copy.html %}

### 设置堆内和磁盘存储层

将堆内和磁盘存储层设置为 `opensearch_onheap` 和 `ehcache_disk`，如以下示例所示：

```yaml
indices.requests.cache.tiered_spillover.onheap.store.name: opensearch_onheap
indices.requests.cache.tiered_spillover.disk.store.name: ehcache_disk
```
`opensearch_onheap` 设置使用 OpenSearch 中可用的内置堆内缓存。

`ehcache_disk` 设置是基于 [Ehcache](https://www.ehcache.org/) 的磁盘缓存实现，需要安装 `cache-ehcache` 插件。

{% include copy.html %}

### 配置堆内和磁盘存储

下表列出了 `opensearch_onheap` 存储的缓存存储设置。

设置 | 数据类型 | 默认值 | 描述
:--- | :--- | :--- | :---
`indices.requests.cache.opensearch_onheap.size` | 百分比 | 堆大小的 1% | 堆内缓存的大小。可选。
`indices.requests.cache.opensearch_onheap.expire` | 时间单位 | `MAX_VALUE`（禁用） | 指定缓存结果的生存时间（TTL）。可选。

下表列出了 `ehcache_disk` 存储的磁盘缓存存储设置。

设置 | 数据类型 | 默认值 | 描述
:--- | :--- | :--- | :---
`indices.requests.cache.ehcache_disk.max_size_in_bytes` | 长整型 | `1073741824`（1 GB）  | 定义磁盘缓存的大小。可选。
`indices.requests.cache.ehcache_disk.storage.path` | 字符串 | `{data.paths}/nodes/{node.id}/request_cache` | 定义磁盘缓存的存储路径。可选。
`indices.requests.cache.ehcache_disk.expire_after_access` | 时间单位 | `MAX_VALUE`（禁用） | 指定缓存结果的 TTL。可选。
`indices.requests.cache.ehcache_disk.alias` | 字符串 | `ehcacheDiskCache#INDICES_REQUEST_CACHE` | 指定磁盘缓存的别名。可选。
`indices.requests.cache.ehcache_disk.segments` | 整数 | `16` | 定义磁盘缓存分成的段数。用于并发。可选。
`indices.requests.cache.ehcache_disk.concurrency` | 整数 | `1` | 定义为磁盘存储创建的不同写入队列数，其中一组段共享一个写入队列。可选。
`indices.requests.cache.ehcache_disk.min_threads` | 整数 | `2`  | 定义池的 Ehcache 磁盘线程的最小数量。可选。
`indices.requests.cache.ehcache_disk.max_threads` | 整数 | CPU 核心数  | 定义池的 Ehcache 磁盘线程的最大数量。允许的最大值为 `10 * num_cpu_cores`。磁盘操作通常是 I/O 绑定而不是 CPU 绑定，因此您可以将此值设置为大于 CPU 核心数的数字。可选。

### `tiered_spillover` 存储的附加设置

下表列出了 `tiered_spillover` 存储设置的附加设置。

设置 | 数据类型 | 默认值 | 描述
:--- | :--- | :--- | :---
`indices.requests.cache.tiered_spillover.policies.took_time.threshold` | 时间单位 | `0ms` | 用于根据查询阶段执行时间确定是否将查询缓存到缓存中的策略。这是一个动态设置。可选。
`indices.requests.cache.tiered_spillover.disk.store.policies.took_time.threshold` | 时间单位 | `10ms` | 用于根据查询阶段执行时间确定是否将查询缓存到缓存的磁盘层中的策略。这是一个动态设置。可选。
`indices.requests.cache.tiered_spillover.disk.store.enabled` | 布尔值 | `True` | 在分层溢出缓存中动态启用或禁用磁盘缓存。注意：禁用磁盘缓存后，条目不会自动删除，需要手动清除缓存。可选。
`indices.requests.cache.tiered_spillover.onheap.store.size` | 百分比 | 堆大小的 1% | 定义分层缓存中堆内缓存的大小。此设置会覆盖堆内缓存实现本身的任何大小设置，例如 `indices.requests.cache.opensearch_onheap.size`。可选。
`indices.requests.cache.tiered_spillover.disk.store.size` | 长整型 | `1073741824`（1 GB） | 定义分层缓存中磁盘缓存的大小。此设置会覆盖磁盘缓存实现本身的任何大小设置，例如 `indices.requests.cache.ehcache_disk.max_size_in_bytes`。可选。
`indices.requests.cache.tiered_spillover.segments` | 整数 | `2 ^ (ceil(log2(CPU_CORES * 1.5)))` | 这决定了分层缓存中的段数，每个段都由可重入读/写锁保护。这些锁使多个并发读取者能够无争用地访问，而分段允许多个写入者同时操作，从而实现更高的写入吞吐量。可选。

### 删除过时条目设置

下表列出了与从缓存中删除过时条目相关的设置。

设置 | 数据类型 | 默认值 | 描述
:--- | :--- |:--------| :---
`indices.requests.cache.cleanup.staleness_threshold` | 字符串 | `0%`    | 定义识别后缓存中过时键的百分比。识别后，所有过时的缓存条目都将被删除。可选。
`indices.requests.cache.cleanup.interval` | 时间单位 | `1m`  | 定义删除请求缓存的过时条目的频率。可选。

## 获取 `tiered_spillover` 存储的统计信息

要评估使用分层溢出缓存的影响，请使用[节点统计 API]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/nodes-stats/#caches)，如以下示例所示：

```json
GET /_nodes/stats/caches/request_cache?level=tier
```

`tier` 级别仅在使用 `tiered_spillover` 缓存时有效，它按上层和下层缓存层聚合统计信息。
