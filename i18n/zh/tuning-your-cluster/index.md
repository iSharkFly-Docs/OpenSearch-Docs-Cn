---
layout: default
title: 创建集群
nav_order: 1
nav_exclude: true
permalink: /tuning-your-cluster/
redirect_from: 
  - /opensearch/cluster/
  - /tuning-your-cluster/cluster/
  - /tuning-your-cluster/index/
---

# 创建集群

在深入了解 OpenSearch 并搜索和聚合数据之前，你首先需要创建一个 OpenSearch 集群。

OpenSearch 可以作为单节点或多节点集群运行。配置两者的步骤大致相似。本页演示如何创建和配置多节点集群，但只需进行一些小的调整，你可以按照相同的步骤创建单节点集群。

要根据你的需求创建和部署 OpenSearch 集群，了解节点发现和集群形成的工作原理以及哪些设置控制它们非常重要。

有很多方法可以设计集群。下图展示了一个基本架构，包括一个四节点集群，其中有一个专用的集群管理器节点、一个专用的协调节点和两个数据节点，这两个数据节点具有集群管理器资格，同时也用于摄取数据。

  主节点的命名现在称为集群管理器节点。
   {: .note }

![多节点集群架构图]({{site.url}}{{site.baseurl}}/images/cluster.png)

### 节点

下表简要描述了节点类型：

节点类型 | 描述 | 生产环境最佳实践
:--- | :--- | :-- |
集群管理器 | 管理集群的整体操作并跟踪集群状态。包括创建和删除索引、跟踪加入和离开集群的节点、检查集群中每个节点的健康状况（通过运行 ping 请求）以及将分片分配给节点。| 在三个不同区域部署三个专用集群管理器节点几乎适用于所有生产用例。此配置确保你的集群永远不会失去法定人数。除了一个节点宕机或需要维护时，其他两个节点大部分时间处于空闲状态。
集群管理器候选 | 通过投票过程在它们之间选举一个节点作为集群管理器节点。| 对于生产集群，确保你有专用的集群管理器节点。实现专用节点类型的方法是将所有其他节点类型标记为 false。在这种情况下，你必须将所有其他节点标记为非集群管理器候选。
数据 | 存储和搜索数据。在本地分片上执行所有与数据相关的操作（索引、搜索、聚合）。这些是集群的工作节点，比任何其他节点类型需要更多的磁盘空间。| 添加数据节点时，保持它们在各区域之间平衡。例如，如果你有三个区域，以三的倍数添加数据节点，每个区域一个。我们建议使用存储和内存密集型节点。
摄取 | 在将数据存储到集群之前对其进行预处理。运行摄取管道，在将数据添加到索引之前对其进行转换。| 如果你计划摄取大量数据并运行复杂的摄取管道，我们建议你使用专用的摄取节点。你还可以选择将索引从数据节点卸载，以便数据节点专门用于搜索和聚合。
协调 | 将客户端请求委托给数据节点上的分片，收集并聚合结果为一个最终结果，然后将此结果发送回客户端。| 对于搜索密集型工作负载，几个专用的协调节点可以防止瓶颈。我们建议使用尽可能多核心的 CPU。
动态 | 为自定义工作（如机器学习 (ML) 任务）分配特定节点，防止消耗数据节点的资源，因此不会影响任何 OpenSearch 功能。
搜索 | 提供对[可搜索快照]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/snapshots/searchable_snapshot/)的访问。采用诸如频繁缓存使用的段和删除最少使用的数据段等技术来访问可搜索快照索引（存储在远程长期存储源中，例如 Amazon S3 或 Google Cloud Storage）。| 搜索节点包含作为快照缓存分配的索引。因此，我们建议专用节点的设置具有更多的计算能力（CPU 和内存）而不是存储容量（硬盘）。

默认情况下，每个节点都是集群管理器候选、数据、摄取和协调节点。决定节点数量、分配节点类型以及为每种节点类型选择硬件取决于你的用例。你必须考虑诸如数据保留时间、文档的平均大小、典型工作负载（索引、搜索、聚合）、预期的性价比、风险承受能力等因素。

在评估所有这些需求后，我们建议你使用像 [OpenSearch Benchmark](https://github.com/opensearch-project/opensearch-benchmark) 这样的基准测试工具来配置一个小型示例集群，并使用不同的工作负载和配置运行测试。比较和分析这些测试的系统和查询指标，以设计最佳架构。

本页演示如何使用不同的节点类型。假设你有一个类似于上图的四节点集群。

## 先决条件

在开始之前，你必须在所有节点上安装和配置 OpenSearch。有关可用选项的信息，请参阅[安装和配置 OpenSearch]({{site.url}}{{site.baseurl}}/opensearch/install/)。

完成后，使用 SSH 连接到每个节点，然后打开 `config/opensearch.yml` 文件。你可以在此文件中设置集群的所有配置。

## 步骤 1：命名集群

为集群指定一个唯一的名称。如果不指定集群名称，默认设置为 `opensearch`。设置描述性的集群名称很重要，特别是如果你想在单个网络中运行多个集群。

要指定集群名称，请更改以下行：

```yml
#cluster.name: my-application
```

为

```yml
cluster.name: opensearch-cluster
```

在所有节点上进行相同的更改，以确保它们将加入形成一个集群。

## 步骤 2：为集群中的每个节点设置节点属性

命名集群后，为集群中的每个节点设置节点属性。

#### 集群管理器节点

为你的集群管理器节点命名。如果不指定名称，OpenSearch 会分配一个机器生成的名称，使节点难以监控和排除故障。

```yml
node.name: opensearch-cluster_manager
```

你还可以显式指定此节点是集群管理器节点，尽管默认情况下已设置为 true。将节点角色设置为 `cluster_manager` 以便更容易识别集群管理器节点。

```yml
node.roles: [ cluster_manager ]
```

#### 数据节点

分别将两个节点的名称更改为 `opensearch-d1` 和 `opensearch-d2`：

```yml
node.name: opensearch-d1
```

```yml
node.name: opensearch-d2
```

你可以将它们设置为集群管理器候选的数据节点，同时也用于摄取数据：

```yml
node.roles: [ data, ingest ]
```

你还可以为数据节点指定任何其他你想设置的属性。

#### 协调节点

将协调节点的名称更改为 `opensearch-c1`：

```yml
node.name: opensearch-c1
```

每个节点默认都是协调节点，因此要使此节点成为专用协调节点，请将 `node.roles` 设置为空列表：

```yml
node.roles: []
```

## 步骤 3：将集群绑定到特定的 IP 地址

`network.bind_host` 定义用于绑定节点的 IP 地址。默认情况下，OpenSearch 监听本地主机，这将集群限制为单个节点。你还可以使用 `_local_` 和 `_site_` 绑定到任何回环或站点本地地址，无论是 IPv4 还是 IPv6：

```yml
network.bind_host: [_local_, _site_]
```

要形成多节点集群，请指定节点的 IP 地址：

```yml
network.bind_host: <IP address of the node>
```

确保在所有节点上配置这些设置。

## 步骤 4：为集群配置发现主机和初始集群管理器节点

现在你已经配置了网络主机，你需要配置发现主机并为初始集群选举指定集群管理器节点。

例如，设置如下所示：

```yml
cluster.initial_cluster_manager_nodes: ["opensearch-cluster_manager"]
```

Zen Discovery 是内置的默认机制，使用[单播](https://en.wikipedia.org/wiki/Unicast)来查找集群中的其他节点。

你通常可以将所有集群管理器候选节点添加到 `discovery.seed_hosts` 数组中。当节点启动时，它会找到其他集群管理器候选节点，确定哪个是集群管理器，并请求加入集群。

例如，对于 `opensearch-cluster_manager`，该行看起来像这样：

```yml
discovery.seed_hosts: ["<private IP of opensearch-d1>", "<private IP of opensearch-d2>", "<private IP of opensearch-c1>"]
```

## 步骤 5：启动集群

设置配置后，在所有节点上启动 OpenSearch：

```bash
sudo systemctl start opensearch.service
```

从 tar 存档安装 OpenSearch 不会自动使用 `systemd` 创建服务。有关如何创建和启动服务的说明，请参阅[使用 systemd 将 OpenSearch 作为服务运行]({{site.url}}{{site.baseurl}}/opensearch/install/tar/#run-opensearch-as-a-service-with-systemd)，如果你收到类似 `Failed to start opensearch.service: Unit not found.` 的错误。
{: .tip}

然后转到日志文件查看集群的形成：

```bash
less /var/log/opensearch/opensearch-cluster.log
```

在任何节点上执行以下 `_cat` 查询以查看形成集群的所有节点：

```bash
curl -XGET https://<private-ip>:9200/_cat/nodes?v -u 'admin:<custom-admin-password>' --insecure
```

```
ip             heap.percent ram.percent cpu load_1m load_5m load_15m node.role cluster_manager name
x.x.x.x           13          61   0    0.02    0.04     0.05 mi        *      opensearch-cluster_manager
x.x.x.x           16          60   0    0.06    0.05     0.05 md        -      opensearch-d1
x.x.x.x           34          38   0    0.12    0.07     0.06 md        -      opensearch-d2
x.x.x.x           23          38   0    0.12    0.07     0.06 md        -      opensearch-c1
```

要更好地了解和监控你的集群，请使用 [CAT API]({{site.url}}{{site.baseurl}}/opensearch/catapis/)。

## （高级）步骤 6：配置分片分配感知或强制感知

### 分片分配感知

如果你的节点分布在多个地理区域，你可以配置分片分配感知，将所有副本分片分配到与其主分片不同的区域。

通过分片分配感知，如果你的某个区域中的节点发生故障，你可以确保副本分片分布在其他区域。它增加了一层容错能力，确保你的数据在区域故障时存活，而不仅仅是单个节点故障。

要配置分片分配感知，请分别向 `opensearch-d1` 和 `opensearch-d2` 添加区域属性：

```yml
node.attr.zone: zoneA
```

```yml
node.attr.zone: zoneB
```

更新集群设置：

```json
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.awareness.attributes": "zone"
  }
}
```

你可以使用 `persistent` 或 `transient` 设置。我们建议使用 `persistent` 设置，因为它在集群重启后仍然有效。临时设置在集群重启后不会保留。

分片分配感知尝试将主分片和副本分片分开到多个区域。但是，如果只有一个区域可用（例如在区域故障后），OpenSearch 会将副本分片分配到唯一剩余的区域。

### 强制感知

另一个选项是要求主分片和副本分片永远不分配到同一区域。这称为强制感知。

要配置强制感知，请指定区域属性的所有可能值：

```json
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.awareness.attributes": "zone",
    "cluster.routing.allocation.awareness.force.zone.values":["zoneA", "zoneB"]
  }
}
```

现在，如果数据节点发生故障，强制感知不会将副本分配到同一区域中的节点。相反，集群进入黄色状态，仅当另一个区域的节点上线时才分配副本。

在我们的两区域架构中，如果 `opensearch-d1` 和 `opensearch-d2` 的利用率低于 50%，我们可以使用分配感知，以便它们都有存储容量在同一区域中分配副本。
如果不是这种情况，`opensearch-d1` 和 `opensearch-d2` 没有容量包含所有主分片和副本分片，我们可以使用强制感知。这种方法有助于确保在发生故障时，OpenSearch 不会过载你最后剩余的区域，并因存储不足而锁定你的集群。

选择分配感知还是强制感知取决于你在每个区域中可能需要多少空间来平衡主分片和副本分片。

### 副本数量强制执行

为了确保分片在所有区域均匀分布并避免热点，你可以将 `routing.allocation.awareness.balance` 属性设置为 `true`。此设置可以在 opensearch.yml 文件中配置，并使用集群更新设置 API 动态更新：

```json
PUT _cluster/settings
{
  "persistent": {
    "cluster": {
      "routing.allocation.awareness.balance": "true"
    }
  }
}
```

`routing.allocation.awareness.balance` 设置默认为 false。当设置为 `true` 时，索引的分片总数必须是任何感知属性最高计数的倍数。例如，考虑一个具有两个感知属性的配置——区域和机架 ID。假设有两个区域和三个机架 ID。区域数量或机架 ID 数量的最高计数是三。因此，分片数量必须是三的倍数。如果不是，OpenSearch 会抛出验证异常。

`routing.allocation.awareness.balance` 仅在设置了 `cluster.routing.allocation.awareness.attributes` 和 `cluster.routing.allocation.awareness.force.zone.values` 时生效。
{: .note}

`routing.allocation.awareness.balance` 适用于创建或更新索引的所有操作。例如，假设你正在运行一个具有三个节点和三个区域的区域感知设置的集群。如果你尝试创建一个具有一个副本的索引或将索引的设置更新为一个副本，该尝试将因验证异常而失败，因为分片数量必须是三的倍数。同样，如果你尝试创建一个具有一个分片且没有副本的索引模板，该尝试也会因同样的原因而失败。但是，在所有这些操作中，如果你将分片数量设置为一个，副本数量设置为两个，则分片总数为三，尝试将成功。

## （高级）步骤 7：设置热-温架构

你可以设计一个热-温架构，首先将数据索引到热节点——快速且昂贵——然后在一定时间后将它们移动到温节点——慢速且便宜。

如果你分析很少更新的时间序列数据，并希望将较旧的数据放到更便宜的存储上，这种架构可能是一个很好的选择。

这种架构有助于节省存储成本。与其增加热节点数量并使用快速、昂贵的存储，不如为不经常访问的数据添加温节点。

要配置热-温存储架构，请分别向 `opensearch-d1` 和 `opensearch-d2` 添加 `temp` 属性：

```yml
node.attr.temp: hot
```

```yml
node.attr.temp: warm
```

只要对所有热节点和温节点保持一致，你可以将属性名称和值设置为任何你想要的值。

要将索引 `newindex` 添加到热节点：

```json
PUT newindex
{
  "settings": {
    "index.routing.allocation.require.temp": "hot"
  }
}
```

查看 `newindex` 的以下分片分配：

```json
GET _cat/shards/newindex?v
index     shard prirep state      docs store ip         node
new_index 2     p      STARTED       0  230b 10.0.0.225 opensearch-d1
new_index 2     r      UNASSIGNED
new_index 3     p      STARTED       0  230b 10.0.0.225 opensearch-d1
new_index 3     r      UNASSIGNED
new_index 4     p      STARTED       0  230b 10.0.0.225 opensearch-d1
new_index 4     r      UNASSIGNED
new_index 1     p      STARTED       0  230b 10.0.0.225 opensearch-d1
new_index 1     r      UNASSIGNED
new_index 0     p      STARTED       0  230b 10.0.0.225 opensearch-d1
new_index 0     r      UNASSIGNED
```

在此示例中，所有主分片都分配给 `opensearch-d1`，这是我们的热节点。所有副本分片都未分配，因为我们强制此索引仅分配到热节点。

要将索引 `oldindex` 添加到温节点：

```json
PUT oldindex
{
  "settings": {
    "index.routing.allocation.require.temp": "warm"
  }
}
```

`oldindex` 的分片分配：

```json
GET _cat/shards/oldindex?v
index     shard prirep state      docs store ip        node
old_index 2     p      STARTED       0  230b 10.0.0.74 opensearch-d2
old_index 2     r      UNASSIGNED
old_index 3     p      STARTED       0  230b 10.0.0.74 opensearch-d2
old_index 3     r      UNASSIGNED
old_index 4     p      STARTED       0  230b 10.0.0.74 opensearch-d2
old_index 4     r      UNASSIGNED
old_index 1     p      STARTED       0  230b 10.0.0.74 opensearch-d2
old_index 1     r      UNASSIGNED
old_index 0     p      STARTED       0  230b 10.0.0.74 opensearch-d2
old_index 0     r      UNASSIGNED
```

在这种情况下，所有主分片都分配给 `opensearch-d2`。同样，所有副本分片都未分配，因为我们只有一个温节点。

一种流行的方法是配置你的[索引模板]({{site.url}}{{site.baseurl}}/opensearch/index-templates/)将 `index.routing.allocation.require.temp` 值设置为 `hot`。这样，OpenSearch 将你最新的数据存储在热节点上。

然后，你可以使用[索引状态管理 (ISM)]({{site.url}}{{site.baseurl}}/im-plugin/) 插件定期检查索引的年龄并指定要对其执行的操作。例如，当索引达到特定年龄时，将 `index.routing.allocation.require.temp` 设置更改为 `warm`，以自动将你的数据从热节点移动到温节点。

## 下一步

如果你正在使用安全插件，之前对 `_cat/nodes?v` 的请求可能因初始化错误而失败。有关使用安全插件的完整指导，请参阅[安全配置]({{site.url}}{{site.baseurl}}/security/configuration/index/)。
