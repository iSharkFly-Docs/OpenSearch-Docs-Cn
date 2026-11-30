---
layout: default
title: 索引维护
nav_order: 10
redirect_from:
  - /dashboards/im-dashboards/forcemerge/
  - /dashboards/im-dashboards/rollover/
  - /dashboards/admin-ui-index/forcemerge/
  - /dashboards/admin-ui-index/rollover/
---

# 索引维护

OpenSearch 在后台刷新索引、刷写事务日志并合并段，因此大多数集群从不需要手动运行这些操作。当您需要在特定时刻获得结果时手动运行它们：在索引文档后立即使其可搜索、在快照之前从已删除的文档中回收磁盘空间，或更改已超出其原始布局的索引的分片数。

每个操作都可以通过[索引操作 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/index-operations/) 和（除克隆外）OpenSearch Dashboards 中的**索引管理**页面使用。

有关生命周期操作（例如创建、打开、关闭和删除索引），请参阅[索引操作]({{site.url}}{{site.baseurl}}/im-plugin/index-operations/)。

本页上的示例对名为 `logs-2026` 的索引进行操作，该索引具有两个主分片，您可以使用以下请求创建：

```json
PUT /logs-2026
{
  "settings": {
    "index.number_of_shards": 2,
    "index.number_of_replicas": 0
  }
}
```
{% include copy-curl.html %}

## 刷新索引

刷新将内存缓冲区中的文档写入新段，使它们对搜索可见。OpenSearch 默认每秒刷新每个索引一次，因此文档在索引后大约一秒钟后变得可搜索。当测试或客户端需要在写入文档后立即搜索它时，手动刷新索引：

```json
POST /logs-2026/_refresh
```
{% include copy-curl.html %}

刷新每次运行时都会创建一个段，因此在批量加载期间频繁刷新会减慢索引速度。当您加载大量数据时，在加载期间将 `index.refresh_interval` 设置为 `-1`，并在结束时刷新一次。有关更多信息，请参阅[刷新索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/refresh/)。

刷新仅适用于打开的索引。

## 刷写索引

刷写执行 Lucene 提交，将文件系统缓存中的段写入磁盘并启动新的事务日志。这使索引数据在节点重启后持久化。OpenSearch 根据事务日志大小和年龄自动刷写：

```json
POST /logs-2026/_flush
```
{% include copy-curl.html %}

在关闭节点进行维护之前手动刷写，以便恢复不必重放大型事务日志。有关更多信息，请参阅[刷写]({{site.url}}{{site.baseurl}}/api-reference/index-apis/flush/)。

刷写仅适用于打开的索引。

## 清除索引缓存

OpenSearch 缓存字段数据、查询结果和请求级聚合结果以加快重复搜索。清除这些缓存会释放堆内存，但会使下一次搜索变慢，直到缓存重新填充：

```json
POST /logs-2026/_cache/clear
```
{% include copy-curl.html %}

要清除一个缓存而不是全部，请使用 `fielddata`、`query` 或 `request` 查询参数。有关更多信息，请参阅[清除缓存]({{site.url}}{{site.baseurl}}/api-reference/index-apis/clear-index-cache/)。

清除缓存仅适用于打开的索引。

## 强制合并索引

OpenSearch 将索引存储为一组不可变段，并在后台将较小的段合并为较大的段。已删除的文档仅被标记为已删除；其空间在包含它的段被合并时回收。强制合并立即运行该合并，减少段数并清除已删除的文档：

```json
POST /logs-2026/_forcemerge?max_num_segments=1
```
{% include copy-curl.html %}

强制合并在 I/O 方面开销很大，并且可能产生自动合并策略永远不会再次合并的段。仅在不再接收写入的索引上运行它，例如滚动过的时间序列索引。有关更多信息，请参阅[强制合并]({{site.url}}{{site.baseurl}}/api-reference/index-apis/force-merge/)。

## 收缩索引

收缩将索引复制到具有更少主分片的新索引中。收缩创建时分片数量超过其最终大小所需的索引，因为无法就地更改现有索引的主分片数。

首先，阻止源索引上的写入操作。收缩仍然接受写入的索引会失败，返回 `illegal_state_exception`：

```json
PUT /logs-2026/_settings
{
  "index.blocks.write": true
}
```
{% include copy-curl.html %}

然后收缩索引：

```json
POST /logs-2026/_shrink/logs-2026-shrunk
{
  "settings": {
    "index.number_of_shards": 1
  }
}
```
{% include copy-curl.html %}

源索引必须满足以下条件：

- 索引是只读的，设置了写入块。请参阅[块]({{site.url}}{{site.baseurl}}/api-reference/index-apis/blocks/)。
- 每个分片的副本（主分片或副本分片）都驻留在同一节点上。使用[分片分配过滤]({{site.url}}{{site.baseurl}}/api-reference/index-apis/shard-allocation/)将副本移动到一起。
- 源索引的每个分片都已分配，即索引健康不是红色。
- 目标索引尚不存在。
- 源索引的主分片多于目标索引，并且目标分片数是源分片数的因子。例如，具有 8 个主分片的索引可以收缩为 4、2 或 1。具有质数个分片的索引（例如 7）只能收缩为 1。
- 单个目标分片接收的文档不超过 2,147,483,519 个，这是 Lucene 分片可以容纳的最大值。
- 执行收缩的节点有足够的可用磁盘空间用于索引的第二个副本。

有关更多信息，请参阅[收缩索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/shrink-index/)。

## 拆分索引

拆分将索引复制到具有更多主分片的新索引中，将每个源分片划分为多个目标分片。拆分已超出其原始分片数并需要更多容量来处理数据量或查询负载的索引。拆分还需要对源索引设置写入块：

```json
PUT /logs-2026/_settings
{
  "index.blocks.write": true
}
```
{% include copy-curl.html %}

然后拆分索引：

```json
POST /logs-2026/_split/logs-2026-split
{
  "settings": {
    "index.number_of_shards": 4
  }
}
```
{% include copy-curl.html %}

源索引必须满足以下条件：

- 索引是只读的，设置了写入块。请参阅[块]({{site.url}}{{site.baseurl}}/api-reference/index-apis/blocks/)。
- 源索引的每个分片都已分配，即索引健康不是红色。
- 目标索引尚不存在。
- 源索引的主分片少于目标索引，并且目标分片数是源分片数的倍数。例如，具有 2 个主分片的索引可以拆分为 4、6 或 8。具有 1 个主分片的索引可以拆分为任意数量的分片。
- 执行拆分的节点有足够的可用磁盘空间用于索引的第二个副本。

有关更多信息，请参阅[拆分索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/split/)。

## 克隆索引

克隆将索引复制到具有相同数量主分片、映射和设置的新索引中。克隆索引以针对真实数据测试映射或设置更改，而不触及原始数据。与收缩和拆分一样，克隆需要对源索引设置写入块：

```json
PUT /logs-2026/_settings
{
  "index.blocks.write": true
}
```
{% include copy-curl.html %}

然后克隆索引：

```json
POST /logs-2026/_clone/logs-2026-copy
```
{% include copy-curl.html %}

完成后，通过将 `index.blocks.write` 设置为 `false` 来删除写入块。

有关更多信息，请参阅[克隆索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/clone/)。克隆仅通过 API 可用。

## 滚动索引

滚动创建一个新索引并将写入别名或数据流重定向到它，以便写入继续针对新索引，而前一个索引变为只读。这使各个时间序列索引保持在可管理的大小，并允许您通过删除整个索引来删除或归档旧数据。

滚动目标必须是[数据流]({{site.url}}{{site.baseurl}}/im-plugin/data-streams/)或具有指定写入索引的[索引别名]({{site.url}}{{site.baseurl}}/im-plugin/index-alias/)。创建一个名称以数字结尾的索引，并将写入别名指向它：

```json
PUT /logs-000001
{
  "aliases": {
    "logs": {
      "is_write_index": true
    }
  }
}
```
{% include copy-curl.html %}

以下请求在 `logs` 别名的写入索引达到 50 GB、1000 万个文档或 7 天时滚动它：

```json
POST /logs/_rollover
{
  "conditions": {
    "max_size": "50gb",
    "max_docs": 10000000,
    "max_age": "7d"
  }
}
```
{% include copy-curl.html %}

在新索引上没有满足任何条件，因此响应报告 `"rolled_over": false`。有关更多信息，请参阅[滚动索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/rollover/)。

要按计划滚动而不是在满足条件时调用 API，请定义一个带有 `rollover` 操作的 [Index State Management 策略]({{site.url}}{{site.baseurl}}/im-plugin/ism/index/)。ISM 为您评估条件并在满足条件时滚动索引。

## OpenSearch Dashboards 中的索引维护

要导航到**索引管理**页面，请在顶部菜单上转到**管理 > 索引管理**。所选索引的维护操作在**索引**页面上的**操作**菜单中，如下图所示。

![索引页面上的操作菜单]({{site.url}}{{site.baseurl}}/images/admin-ui-index/index-actions-menu.png)

这些过程作用于已存在的索引。要创建索引，请参阅[创建索引]({{site.url}}{{site.baseurl}}/im-plugin/index-operations/#creating-an-index-1)。

### 刷新、刷写或清除缓存

1. 在**索引管理**中，选择**索引**、**数据流**或**别名**。
1. 可选地，选择您希望操作应用于的每个项目旁边的复选框。如果您不选择任何项目，则操作将应用于所有项目。
1. 选择**操作**，然后选择**刷新**、**刷写**或**清除缓存**。
1. 在确认对话框中选择相同的选项。

对于别名和数据流，这些操作应用于打开的后备索引。

### 强制合并索引

1. 在**索引管理**中，选择**索引**、**数据流**或**别名**。
1. 选择**操作**，然后选择**强制合并**。
1. 在**配置源索引**中，选择要合并的索引、数据流或别名。
1. 可选地，展开**高级设置**并设置以下任何选项：

   - 要合并到特定数量的段，请在**索引段**中选择**手动设置段数**并输入数字。输入 `1` 将每个分片合并为一个段。
   - 要在合并完成后刷写索引，请选择**刷写索引**。
   - 要清除标记为已删除的文档，请选择**删除已删除的文档**。

1. 可选地，在**通知**中，选择**已失败/超时**、**已完成**或两者以接收有关结果的通知。
1. 选择**强制合并**。

### 收缩索引

1. 在**索引管理**中，选择**索引**。
1. 选择要收缩的索引，然后选择**操作 > 收缩**。
1. 在**配置目标索引**中，在**目标索引名称**中输入名称。
1. 在**主分片数**中输入新的分片数，在**副本数**中输入副本数。
1. 可选地，在**索引别名**中为目标索引选择或输入一个或多个别名。
1. 可选地，展开**高级设置**以添加通知。请参阅[发送附加通知]({{site.url}}{{site.baseurl}}/im-plugin/notifications-settings/#sending-additional-notifications)。
1. 选择**收缩**。

如果源索引不满足[收缩条件](#shrinking-an-index)，界面会提示您解决它们，包括在索引上设置写入块。

### 拆分索引

1. 在**索引管理**中，选择**索引**。
1. 选择要拆分的索引，然后选择**操作 > 拆分**。
1. 在**配置目标索引**中，在**目标索引名称**中输入名称。
1. 在**主分片数**中输入新的分片数，在**副本数**中输入副本数。
1. 可选地，在**索引别名**中为目标索引选择或输入一个或多个别名。
1. 可选地，展开**高级设置**以添加通知。请参阅[发送附加通知]({{site.url}}{{site.baseurl}}/im-plugin/notifications-settings/#sending-additional-notifications)。
1. 选择**拆分**。

### 滚动数据流

1. 在**索引管理**中，选择**数据流**。
1. 选择**操作**，然后选择**滚动**。
1. 在**配置源**中，选择要滚动的数据流。
1. 选择**滚动**。

### 滚动别名

1. 在**索引管理**中，选择**别名**。
1. 选择**操作**，然后选择**滚动**。
1. 在**配置源**中，选择要滚动的别名。如果别名没有写入索引，系统会提示您指定一个。
1. 在**定义索引**中，输入新索引的名称，以及可选的别名。
1. 在**索引设置**中，输入主分片数、副本数和刷新间隔。
1. 选择**滚动**。

### 检查长时间运行操作的状态

重新索引、收缩和拆分操作可能需要数十秒到数小时，具体取决于所涉及的数据量。由于每个操作都是一次性的非递归操作，因此您可以跟踪它直到完成：

1. 在**索引管理**中，选择**索引**。
1. 找到操作应用于的索引。
1. 在**状态**列中读取操作的状态。

## 相关文档

- [索引操作 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/index-operations/)
- [索引操作]({{site.url}}{{site.baseurl}}/im-plugin/index-operations/)
- [索引状态管理]({{site.url}}{{site.baseurl}}/im-plugin/ism/index/)
- [长时间运行操作通知]({{site.url}}{{site.baseurl}}/im-plugin/notifications-settings/)
