---
layout: default
title: 远程支持存储
nav_order: 40
has_children: true
parent: 可用性和恢复
redirect_from: 
  - /opensearch/remote/
  - /tuning-your-cluster/availability-and-recovery/remote/
---

# 远程支持存储

2.10 版本引入
{: .label .label-purple }


远程支持存储为 OpenSearch 用户提供了一种新的数据丢失保护方式，通过自动创建所有索引事务的备份并将其发送到远程存储。为了使用此功能，还必须启用段复制。有关更多信息，请参阅[段复制]({{site.url}}{{site.baseurl}}/opensearch/segment-replication/)。

使用远程支持存储时，当写入请求到达主分片时，请求仅在主分片上索引到 Lucene。然后相应的 translog 被上传到远程存储。OpenSearch 不会将写入请求发送到副本，而是执行主任期验证以确认请求发起分片仍然是主分片。主任期验证确保如果当前的主分片被隔离且不知道集群管理器选举了新的主分片，则该主分片会失败。

在刷新、落盘和合并流程中，当段在主分片上创建后，这些段被上传到远程段存储，副本分片从同一远程段存储获取副本。这避免了主分片执行任何写入操作。

## 配置远程支持存储

远程支持存储是集群级别的设置。它只能在引导到集群时启用。引导完成后，远程支持存储无法启用或禁用。这在集群级别提供了持久性。

与配置的远程集群的通信在 Repository 插件接口中进行。所有现有的 Repository 插件实现，如 Azure Blob Storage、Google Cloud Storage 和 Amazon Simple Storage Service (Amazon S3)，都与远程支持存储兼容。

确保远程存储设置在集群中的所有节点上配置相同。如果不同，属性与选举的集群管理器节点不同的节点将引导失败。
{: .note}

要为给定集群启用远程支持存储，请在 `opensearch.yml` 中将远程存储仓库详细信息作为节点属性提供，如以下示例所示：

```yml
# 仓库名称
node.attr.remote_store.segment.repository: my-repo-1
node.attr.remote_store.translog.repository: my-repo-2

# 段仓库设置
node.attr.remote_store.repository.my-repo-1.type: s3
node.attr.remote_store.repository.my-repo-1.settings.bucket: <Bucket Name 1>
node.attr.remote_store.repository.my-repo-1.settings.base_path: <Bucket Base Path 1>
node.attr.remote_store.repository.my-repo-1.settings.region: us-east-1

# Translog 仓库设置
node.attr.remote_store.repository.my-repo-2.type: s3
node.attr.remote_store.repository.my-repo-2.settings.bucket: <Bucket Name 2>
node.attr.remote_store.repository.my-repo-2.settings.base_path: <Bucket Base Path 2>
node.attr.remote_store.repository.my-repo-2.settings.region: us-east-1

```
{% include copy-curl.html %}

有关配置远程集群状态设置的更多信息，请参阅[远程集群状态]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/remote-store/remote-cluster-state/)。这是使集群元数据持久化到远程存储所必需的。

你不必为段、translog 和状态使用三个不同的远程存储仓库。这三个存储可以共享同一个仓库。

在引导过程中，`opensearch.yml` 中列出的远程支持仓库会自动注册。在使用 `remote_store` 设置创建集群后，该集群中创建的所有索引将开始将数据上传到配置的远程存储。

## 相关集群设置

你可以使用以下[集群设置]({{site.url}}{{site.baseurl}}//api-reference/cluster-api/cluster-settings/)来调整远程支持集群处理每个工作负载的方式。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| cluster.default.index.refresh_interval | 时间单位 | 当未提供 `index.refresh_interval` 设置时，设置刷新间隔。当你想在集群中的所有索引上设置默认刷新间隔并同时支持 `searchIdle` 设置时，此设置很有用。你不能将间隔设置为低于 `cluster.minimum.index.refresh_interval` 设置的值。 |
| cluster.minimum.index.refresh_interval | 时间单位 | 设置最小刷新间隔并将其应用于集群中的所有索引。`cluster.default.index.refresh_interval` 设置应高于此设置的值。如果在创建索引时，`index.refresh_interval` 设置低于最小值，则索引创建失败。 |
| cluster.remote_store.translog.buffer_interval | 时间单位 | 执行定期 translog 更新时使用的 translog 缓冲间隔的默认值。此设置仅在索引设置 `index.remote_store.translog.buffer_interval` 不存在时有效。 |


## 从备份恢复

要从远程备份恢复索引，例如在节点故障的情况下，使用以下选项之一：

**仅恢复未分配的分片**

```bash
curl -X POST "https://localhost:9200/_remotestore/_restore" -H 'Content-Type: application/json' -d'
{
  "indices": ["my-index-1", "my-index-2"]
}
'
```

**恢复给定索引的所有分片**

```bash
curl -X POST "https://localhost:9200/_remotestore/_restore?restore_all_shards=true" -ku admin:<custom-admin-password> -H 'Content-Type: application/json' -d'
{
  "indices": ["my-index"]
}
'
```

如果启用了安全插件，用户必须具有 `cluster:admin/remotestore/restore` 权限。有关配置用户权限的信息，请参阅[访问控制](/security-plugin/access-control/index/)。
{: .note}

## 潜在用例

你可以使用远程支持存储来：

- 恢复红色集群或索引。
- 如果 `index.translog.durability` 设置为 `request`，则无论副本数量如何，都可以恢复到最后确认写入的所有数据。

## 基准测试

OpenSearch 项目使用 [OpenSearch Benchmark](https://opensearch.org/docs/latest/benchmark/index/) 工具中提供的多个工作负载选项运行了远程存储。本节总结了以下工作负载的基准测试结果：

- [StackOverflow](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/so)
- [HTTP logs](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/http_logs)
- [NYC taxis](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/nyc_taxis)

每个工作负载都针对多个批量索引客户端配置进行了测试，以模拟不同程度的请求并发。

你的结果可能因集群拓扑、硬件、分片数量和合并设置而异。

### 集群、分片和测试配置

对于这些基准测试，我们使用了以下集群、分片和测试配置：

* 节点：三个节点，每个使用数据、摄取和集群管理器角色
* 节点实例：Amazon EC2 r6g.xlarge
* OpenSearch Benchmark 主机：单个 Amazon EC2 m5.2xlarge 实例
* 分片配置：三个分片，一个副本
* 安装了 `repository-s3` 插件，使用默认 S3 设置

### StackOverflow

下表列出了 `so` 工作负载的基准测试结果，远程 translog 缓冲间隔为 250 毫秒。

|	|	| 8 个批量索引客户端（默认）	| | | 16 个批量索引客户端	| | | 24 个批量索引客户端	| | |
|---	|---	|---	|---	|---	| --- | --- | --- | --- | --- | --- |
|	|	| 文档复制	| 远程启用	| 百分比差异	| 文档复制	| 远程启用	| 百分比差异	| 文档复制	| 远程启用	| 百分比差异	|
|索引吞吐量	|平均值	|29582.5	| 40667.4	|37.47	|31154.9	|47862.3	|53.63	|31777.2	|51123.2	|60.88	|
|索引吞吐量	|P50	|28915.4	|40343.4	|39.52	|30406.4	|47472.5	|56.13	|30852.1	|50547.2	|63.84	|
|索引延迟	|P90	|1716.34	|1469.5	|-14.38	|3709.77	|2799.82	|-24.53	|5768.68	|3794.13	|-34.23	|

### HTTP logs

下表列出了 `http_logs` 工作负载的基准测试结果，远程 translog 缓冲间隔为 200 毫秒。

|	|	| 8 个批量索引客户端（默认）	| | | 16 个批量索引客户端	| | | 24 个批量索引客户端	| | |
|---	|---	|---	|---	|---	| --- | --- | --- | --- | --- | --- |
|	|	| 文档复制	| 远程启用	|百分比差异	| 文档复制	| 远程启用	| 百分比差异	|文档复制	| 远程启用	| 百分比差异	|
|索引吞吐量	|平均值	|149062	|82198.7	|-44.86	|134696	|148749	|10.43	|133050	|197239	|48.24	|
|索引吞吐量	|P50	|148123	|81656.1	|-44.87	|133591	|148859	|11.43	|132872	|197455	|48.61	|
|索引延迟	|P90	|327.011	|610.036	|86.55	|751.705	|669.073	|-10.99	|1145.19	|817.185	|-28.64	|

### NYC taxis

下表列出了 `http_logs` 工作负载的基准测试结果，远程 translog 缓冲间隔为 250 毫秒。

|	|	| 8 个批量索引客户端（默认）	| | | 16 个批量索引客户端	| | | 24 个批量索引客户端	| | |
|---	|---	|---	|---	|---	| --- | --- | --- | --- | --- | --- |
|	|	| 文档复制	| 远程启用	|百分比差异	| 文档复制	| 远程启用	| 百分比差异	|文档复制	| 远程启用	| 百分比差异	|
|索引吞吐量	|平均值	|93383.9	|94186.1	|0.86	|91624.8	|125770	|37.27	|93627.7	|132006	|40.99	|
|索引吞吐量	|P50	|91645.1	|93906.7	|2.47	|89659.8	|125443	|39.91	|91120.3	|132166	|45.05	|
|索引延迟	|P90	|995.217	|1014.01	|1.89	|2236.33	|1750.06	|-21.74	|3353.45	|2472	|-26.28	|

如结果所示，在索引延迟大于平均远程上传时间的情况下，存在一致的收益。当增加批量索引客户端数量时，启用远程的配置可提供高达 60--65% 的索引吞吐量增益。有关更详细的结果，请参阅 [Issue #9790](https://github.com/opensearch-project/OpenSearch/issues/9790)。

## 后续步骤

要跟踪远程支持存储的未来增强功能，请参阅 [Issue #10181](https://github.com/opensearch-project/OpenSearch/issues/10181)。
