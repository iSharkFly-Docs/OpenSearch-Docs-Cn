---
layout: default
parent: 提升搜索性能
title: 搜索分片路由
nav_order: 30
---

# 搜索分片路由

为了确保冗余性并提升搜索性能，OpenSearch 将索引数据分布在多个主分片上，每个主分片有一个或多个副本分片。当执行搜索查询时，OpenSearch 将请求路由到包含主分片或副本索引分片的节点。这种技术被称为_搜索分片路由_。


## 自适应副本选择

为了改善延迟，搜索请求使用_自适应副本选择_进行路由，该方法根据以下因素选择节点：

- 特定节点运行先前请求所花费的时间。
- 协调节点和所选节点之间的延迟。
- 节点搜索线程池的队列大小。

OpenSearch 仅对未指定 [`preference`](#搜索期间的节点和分片选择) 值的搜索使用自适应副本选择。如果配置了加权分片路由或设置了分片分配感知属性且 `cluster.search.ignore_awareness_attributes` 设置为 `false`，则也不会使用自适应副本选择。在这些情况下，OpenSearch 根据路由权重或感知属性路由搜索。有关更多信息，请参阅[集群级搜索设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/cluster-settings/#cluster-level-search-settings)。

如果您有权限调用 OpenSearch REST API，可以关闭搜索分片路由。有关 REST API 用户访问的更多信息，请参阅 [REST 管理 API 设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/security-settings/#rest-management-api-settings)。要禁用搜索分片路由，请按如下方式更新集群设置：

```json
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.use_adaptive_replica_selection": false
  }
}
```
{% include copy-curl.html %}

如果关闭搜索分片路由，OpenSearch 将使用轮询路由，这可能会对搜索延迟产生负面影响。
{: .note}

## 搜索期间的节点和分片选择

OpenSearch 使用所有节点来为搜索请求选择最佳路由。但是，在某些情况下，您可能希望手动选择搜索请求发送到的节点或分片，包括以下情况：

- 使用缓存的先前搜索。
- 将特定硬件专用于搜索。
- 仅使用本地节点进行搜索。

将搜索路由到特定分片副本可能会造成热点，因为搜索负载不再均匀分布在集群中。仅当缓存使用等优势超过此成本时才使用 `preference` 参数。

您可以在搜索查询中使用 `preference` 参数来指示搜索目的地。以下是可用选项的完整列表：

1. `_primary`：强制搜索仅在主分片上执行。

    ```json
    GET /my-index/_search?preference=_primary
    ```
    {% include copy-curl.html %}

2. `_primary_first`：优先使用主分片，但如果主分片不可用则使用副本分片。

    ```json
    GET /my-index/_search?preference=_primary_first
    ```
    {% include copy-curl.html %}

3. `_replica`：强制搜索仅在副本分片上执行。

    ```json
    GET /my-index/_search?preference=_replica
    ```
    {% include copy-curl.html %}

4. `_replica_first`：优先使用副本分片，但如果没有副本分片可用则使用主分片。

    ```json
    GET /my-index/_search?preference=_replica_first
    ```
    {% include copy-curl.html %}

5. `_only_nodes:<node-id>,<node-id>`：限制搜索仅在特定节点上执行。您可以使用任何[节点规范]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/index/#node-filters)指定节点，例如节点 ID、节点名称、通配符模式如 `data-node-*` 或节点属性如 `zone:us-east-1a`。如果指定的节点都不包含分片副本，搜索将失败。

    ```json
    GET /my-index/_search?preference=_only_nodes:node-1,node-2
    ```
    {% include copy-curl.html %}

6. `_prefer_nodes:<node-id>,<node-id>`：优先在特定节点上执行搜索，但如果首选节点不可用则使用其他节点。

    ```json
    GET /my-index/_search?preference=_prefer_nodes:node-1,node-2
    ```
    {% include copy-curl.html %}

7. `_shards:<shard-id>,<shard-id>`：限制搜索到特定分片。您可以通过用管道字符（`|`）分隔来将 `_shards` 与另一个偏好值组合，例如 `_shards:0,1|_local`。`_shards` 值必须放在最前面。

    ```json
    GET /my-index/_search?preference=_shards:0,1
    ```
    {% include copy-curl.html %}

8. `_local`：如果可能，在本地节点上执行搜索，这可以减少延迟。

    ```json
    GET /my-index/_search?preference=_local
    ```
    {% include copy-curl.html %}

9. `_only_local`：仅在分配给本地节点的分片副本上执行搜索。

    ```json
    GET /my-index/_search?preference=_only_local
    ```
    {% include copy-curl.html %}

10. `_search_replica`：仅在[搜索副本]({{site.url}}{{site.baseurl}}/tuning-your-cluster/performance-tuning/separate-index-and-search-workloads/)上执行搜索，这些副本托管在具有 `search` 角色的节点上。如果索引没有搜索副本，搜索将失败。

    ```json
    GET /my-index/_search?preference=_search_replica
    ```
    {% include copy-curl.html %}

11. 自定义字符串：您可以使用任何自定义字符串作为偏好值。OpenSearch 将包含相同字符串的请求路由到相同的分片副本，这对于缓存很有用。字符串不能以下划线（`_`）开头。会话 ID 或用户名是不错的选择，这样每个用户的搜索都使用相同的分片副本。只有在集群状态不变的情况下，路由才保持一致：如果分片被重新定位或节点失败，相同的字符串可能会被路由到不同的分片副本。

    ```json
    GET /my-index/_search?preference=custom_string
    ```
    {% include copy-curl.html %}

`_only_local` 值保证搜索仅使用本地节点上的分片副本，这使其对于特定节点的故障排除很有用。其他 `preference` 值不能完全保证哪些分片副本服务于搜索。由于分片副本可能处于不同的刷新状态，对正在更新的索引重复搜索可能会返回不同的结果，如果搜索由不同的副本服务。
{: .note}

## 索引和搜索期间的自定义路由

您可以在索引和搜索操作期间指定路由。

### 索引期间的路由

当您索引文档时，OpenSearch 计算路由值的哈希值，并使用此哈希值确定文档将存储在哪个分片上。如果您不指定路由值，OpenSearch 使用文档 ID 来计算哈希值。

以下是带有路由值的索引操作示例：

```json
POST /index1/_doc/1?routing=user1
{
  "name": "John Doe",
  "age": 20
}
```
{% include copy-curl.html %}

在此示例中，ID 为 `1` 的文档使用路由值 `user1` 进行索引。所有具有相同路由值的文档都将存储在同一分片上。

### 搜索期间的路由

当您搜索文档时，指定相同的路由值可确保搜索请求被路由到适当的分片。这可以通过减少需要查询的分片数量来显著提高性能。

以下示例请求使用特定路由值进行搜索：

```json
GET /index1/_search?routing=user1
{
  "query": {
    "match": {
      "name": "John Doe"
    }
  }
}
```
{% include copy-curl.html %}

在此示例中，搜索查询被路由到包含使用路由值 `user1` 索引的文档的分片。

使用自定义路由时需要谨慎，以防止热点和数据倾斜：

 - _热点_发生在不成比例数量的文档被路由到单个分片时。这可能导致该分片成为瓶颈，因为它必须处理比其他分片更多的读写操作。因此，该分片可能会经历更高的 CPU、内存和 I/O 使用率，导致性能下降。

 - _数据倾斜_是指数据在分片之间分布不均。如果路由值分布不均匀，某些分片最终可能存储的数据比其他分片多得多。这可能导致存储使用不平衡，某些节点的磁盘利用率比其他节点高得多。

## 并发分片请求

在搜索期间同时命中大量分片可能会显著影响 CPU 和内存消耗。默认情况下，OpenSearch 不会拒绝这些请求。但是，您可以使用多种方法来减轻此风险。以下部分描述了这些方法。

### 限制可以并发查询的分片数量

您可以使用搜索请求中的 `max_concurrent_shard_requests` 参数来限制可以并发查询的分片数量。例如，以下请求将并发分片请求数量限制为 `12`：

```json
GET /index1/_search?max_concurrent_shard_requests=12
{
  "query": {
    "match_all": {}
  }
}
```
{% include copy-curl.html %}


### 定义搜索分片计数限制

您可以在 `opensearch.yml` 文件中或使用 REST API 定义动态 `action.search.shard_count.limit` 设置。任何超过此限制的搜索请求都将被拒绝并抛出错误。这有助于防止单个搜索请求消耗过多资源，从而降低整个集群的性能。以下示例请求使用 API 更新此集群设置：

```json
PUT /_cluster/settings
{
  "transient": {
    "action.search.shard_count.limit": 1000
  }
}
```
{% include copy-curl.html %}

### 配置搜索线程池

OpenSearch 使用线程池来管理各种任务的执行，包括搜索操作。搜索线程池专门用于搜索请求。您可以通过在 `opensearch.yml` 中添加以下设置来调整搜索线程池的大小和队列容量：

```yaml
thread_pool.search.size: 100
thread_pool.search.queue_size: 1000
```

此设置是静态的。有关如何配置动态和静态设置的更多信息，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

#### 线程池状态

以下三种状态描述了线程池操作：

 - _线程分配_：如果搜索线程池中有可用线程，则请求会立即分配给线程并开始处理。

 - _排队_：如果搜索线程池中的所有线程都忙碌，则请求被放入队列。

 - _拒绝_：如果队列已满（例如，排队请求数量达到队列大小限制），则额外的传入搜索请求将被拒绝，直到队列中有可用空间。

您可以通过运行以下请求检查搜索线程池的当前配置：

```json
GET /_cat/thread_pool/search?v&h=id,name,active,rejected,completed,size,queue_size
```
{% include copy-curl.html %}
