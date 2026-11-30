---
layout: default
title: 重大变更
nav_order: 5
permalink: /breaking-changes/
---

# 重大变更

OpenSearch 使用[语义化版本控制](https://semver.org/)，这意味着重大变更仅在主要版本发布之间引入。以下部分列出了 OpenSearch 中引入的重大变更，按版本组织。

<!-- vale off -->
## 1.x
<!-- vale on -->

以下重大变更在 OpenSearch 1.x 中引入。

### 迁移到 OpenSearch 和嵌套 JSON 对象数量限制

当集群包含任何跨所有字段包含超过 10,000 个嵌套 JSON 对象的文档时，从 Elasticsearch OSS 6.8 版本迁移到 OpenSearch 1.x 版本将失败。Elasticsearch 7.0 版本引入了 `index.mapping.nested_objects.limit` 设置以防止内存溢出错误，并将该设置的默认值设为 `10000`。OpenSearch 在其初始版本中采用了此设置并强制执行对嵌套 JSON 对象的限制。但是，由于该设置在 Elasticsearch 6.8 中不存在且不被此版本识别，因此当任何文档中的嵌套 JSON 对象数量超过默认限制时，迁移到 OpenSearch 1.x 可能会导致不兼容问题，从而阻止 Elasticsearch 6.8 和 OpenSearch 1.x 版本之间的分片重新分配。

因此，我们建议在尝试从 Elasticsearch 6.8 迁移之前评估您的数据是否存在这些限制。


## 2.0.0

以下重大变更在 OpenSearch 2.0.0 中引入。

### 移除映射类型参数

`type` 参数已从所有 OpenSearch API 端点中移除。相反，索引可以按文档类型进行分类。有关更多详细信息，请参阅问题 [#1940](https://github.com/opensearch-project/opensearch/issues/1940)。

### 弃用非包容性术语

非包容性术语在 2.x 版本中已弃用，并将在 OpenSearch 3.0 中永久移除。我们使用以下替代术语：

<!-- vale off -->
- "Whitelist" 现在是 "Allow list"
- "Blacklist" 现在是 "Deny list"
- "Master" 现在是 "Cluster Manager"
<!-- vale on -->

<!-- vale off -->
### 添加 OpenSearch Notifications 插件
<!-- vale on -->

在 OpenSearch 2.0 中，Alerting 插件现在与新的 Notifications 插件集成。如果您想继续在 Alerting 插件中使用通知操作，请安装新的后端插件 `notifications-core` 和 `notifications`。如果您想在 OpenSearch Dashboards 中管理通知，请使用新的 `notificationsDashboards` 插件。有关更多信息，请参阅 OpenSearch 文档页面上的 [Notifications]({{site.url}}{{site.baseurl}}/observing-your-data/notifications/index/)。

### 停止支持 JDK 8

Lucene 升级迫使 OpenSearch 停止支持 JDK 8。因此，Java 高级 REST 客户端不再支持 JDK 8。恢复 JDK 8 支持目前是 `opensearch-java` 提案 [#156](https://github.com/opensearch-project/opensearch-java/issues/156)，并且需要从 Java 客户端中移除 OpenSearch 核心作为依赖项（问题 [#262](https://github.com/opensearch-project/opensearch-java/issues/262)）。


## 2.5.0

以下重大变更在 OpenSearch 2.5.0 中引入。

### 文本字段的通配符查询行为

OpenSearch 2.5 包含一个错误修复，该修复纠正了文本字段上 `wildcard` 查询的 `case_insensitive` 参数的行为。因此，在错误修复之前忽略大小写敏感性并错误地返回结果的文本字段上的通配符查询将不会返回相同的结果。有关更多信息，请参阅问题 [#8711](https://github.com/opensearch-project/OpenSearch/issues/8711)。

## 2.18.0

以下重大变更在 OpenSearch 2.18.0 中引入。

### 默认 k-NN 引擎更改

默认 k-NN 引擎从 NMSLIB 更改为 Faiss。如果您使用 `space_type: "cosinesimil"` 而没有明确指定引擎，您的向量现在会在索引期间自动归一化为单位长度。这是因为 Faiss 本身不支持余弦相似度，而是对归一化向量使用内积。因此，存储的向量值将与输入值不同，这可能会影响检索和比较向量的代码。如果您的向量已经归一化，请考虑将 `space_type` 设置为 `innerproduct` 而不是 `cosinesimil`，以获得数学上等效的结果并显式控制归一化。有关更多信息，请参阅拉取请求 [#2221](https://github.com/opensearch-project/k-NN/pull/2221)。

## 2.19.0

以下重大变更在 OpenSearch 2.19.0 中引入。

### 文本嵌入处理器中的嵌套值支持
`text_embedding` 处理器在评估类似 `title_tmp:_ingest._value.title_embedding` 的字段时不再替换嵌套值（如 `_ingest._value`）。相反，您必须直接将嵌套键指定为 `books.title:title_embedding` 以实现所需的输出。有关更多信息，请参阅问题 [#1243](https://github.com/opensearch-project/neural-search/issues/1243)。

## 3.0.0

以下重大变更在 OpenSearch 3.0.0 中引入。

### JDK 要求

支持的最低 JDK 版本是 JDK 21。

### 版本兼容性设置

`compatibility.override_main_response_version` 设置已被移除。此功能在 OpenSearch 1.x 中已弃用，不再受支持。

有关更多信息，请参阅问题 [#18228](https://github.com/opensearch-project/OpenSearch/issues/18228)。

有关替代方法，请参阅 [Agents and ingestion tools]({{site.url}}{{site.baseurl}}/tools/#agents-and-ingestion-tools)。

### 索引版本

不支持在早于 `2.x.x` 的版本中创建的索引（包括系统索引）。这些索引必须在**升级之前**重新索引。有关重新索引的信息，请参阅 [Reindex data]({{site.url}}{{site.baseurl}}/im-plugin/reindex-data/)。

有关更多信息，请参阅问题 [#18717](https://github.com/opensearch-project/OpenSearch/issues/18717)。

### 系统索引访问

不再通过 REST API 提供对系统索引的访问。此功能自 OpenSearch 1.x 以来已被弃用。有关更多信息，请参阅问题 [#7936](https://github.com/opensearch-project/OpenSearch/issues/7936)。

### 文档 ID 长度限制

现在所有 API（包括 Bulk API）都一致地强制执行 512 字节的文档 ID 长度限制。以前，Bulk API 允许文档 ID 超过 512 字节。有关更多信息，请参阅问题 [#6595](https://github.com/opensearch-project/OpenSearch/issues/6595)。

### 节点角色配置

使用环境变量配置空节点角色已得到修复。使用环境变量设置 `node.roles=` 现在可以正确配置仅协调节点，与 `opensearch.yml` 配置一致。有关更多信息，请参阅问题 [#3412](https://github.com/opensearch-project/OpenSearch/issues/3412)。

### JSON 处理限制

在整个 OpenSearch 中引入了用于 JSON 处理（使用 Jackson 库）的新默认限制：

- JSON 对象和数组的最大嵌套深度限制为 1,000 层。
- JSON 属性名称的最大长度限制为 50,000 个单位（字节或字符，取决于输入源）。

这些限制有助于防止潜在的内存问题和拒绝服务攻击。有关更多信息，请参阅问题 [#11278](https://github.com/opensearch-project/OpenSearch/issues/11278)。

### 嵌套查询深度

引入了新的 `index.query.max_nested_depth` 设置，默认值为 `20`，最小值为 `1`，限制 `nested` 查询的最大嵌套层数。有关更多信息，请参阅问题 [#3268](https://github.com/opensearch-project/OpenSearch/issues/3268)。

### 线程池设置

以下已弃用的线程池设置已被移除：
- `thread_pool.test.max_queue_size`
- `thread_pool.test.min_queue_size`
有关更多信息，请参阅问题 [#2595](https://github.com/opensearch-project/OpenSearch/issues/2595)。

### 索引存储设置

作为改进 `hybridfs` 文件处理的一部分，`index.store.hybrid.mmap.extensions` 设置已被移除。有关更多信息，请参阅拉取请求 [#9392](https://github.com/opensearch-project/OpenSearch/pull/9392)。

### Transport NIO 插件

`transport-nio` 插件已被移除。Netty 仍然是节点到节点和客户端到服务器通信的标准网络框架。有关更多信息，请参阅问题 [#16887](https://github.com/opensearch-project/OpenSearch/issues/16887)。

### Nodes API 响应格式

Nodes API 响应中的索引缓冲区值格式已更改：

- `total_indexing_buffer_in_bytes` 现在显示原始字节（例如，`53687091`）。
- `total_indexing_buffer` 现在显示可读格式（例如，`51.1mb`）。

有关更多信息，请参阅拉取请求 [#17070](https://github.com/opensearch-project/OpenSearch/pull/17070)。

### PathHierarchy 分词器

驼峰式 `PathHierarchy` 分词器名称已被弃用，改为使用蛇形式 `path_hierarchy`。有关更多信息，请参阅拉取请求 [#10894](https://github.com/opensearch-project/OpenSearch/pull/10894)。

### Security 插件

Blake2b 哈希实现现在正确使用盐参数，这将导致与以前版本相比产生不同（尽管正确）的哈希值。有关更多信息，请参阅拉取请求 [#5089](https://github.com/opensearch-project/security/pull/5089)。

### k-NN 插件

以下已弃用的设置已从 k-NN 插件中移除：

- `knn.plugin.enabled` 设置
- `index.knn.algo_param.ef_construction` 索引设置
- `index.knn.algo_param.m` 索引设置
- `index.knn.space_type` 索引设置

NMSLIB 引擎现已弃用。我们建议改用 Faiss 或 Lucene 引擎。

有关更多信息，请参阅拉取请求 [#2564](https://github.com/opensearch-project/k-NN/pull/2564)。

### Performance Analyzer 插件

`performance-analyzer-rca` 代理已被移除。该代理在端口 9600 上提供 Performance Analyzer API 服务，因此指标、批量指标和根本原因分析 (RCA) API 以及 PerfTop 仪表板不再可用。Performance Analyzer 插件默认保持安装，并且可以使用[指标框架]({{site.url}}{{site.baseurl}}/tuning-your-cluster/monitoring/telemetry/metrics/)发布其指标，该框架使用 OpenTelemetry 导出指标。有关更多信息，请参阅 [Performance Analyzer]({{site.url}}{{site.baseurl}}/tuning-your-cluster/monitoring/telemetry/performance-analyzer/) 和问题 [#591](https://github.com/opensearch-project/performance-analyzer-rca/issues/591)。

### SQL 插件

- OpenSearch 查询领域特定语言 (DSL) 响应格式已被移除。
- `DELETE` 语句支持已被移除。
- `plugins.sql.delete.enabled` 设置已被移除。
- 旧版 Spark Connector 模块已被弃用。有关连接到 Spark 的信息，请参阅 [`async-query-core`](https://github.com/opensearch-project/sql/blob/main/async-query-core/README.md)。
- 已移除已弃用的 OpenDistro 端点和带有 `opendistro` 前缀的旧版设置。
- `plugins.sql.pagination.api` 已被移除，Scroll API 已被弃用。分页现在默认使用 Point in Time。

有关更多信息，请参阅问题 [#3248](https://github.com/opensearch-project/sql/issues/3248)。

### OpenSearch Dashboards

- Discover 体验：

    - `discover:newExperience` 设置已被移除。
    - DataGrid 表格功能已被移除。

    有关更多信息，请参阅拉取请求 [#9511](https://github.com/opensearch-project/OpenSearch-Dashboards/pull/9511)。

- 可视化：`dashboards-visualizations` 插件（包括甘特图可视化）已被移除。我们建议过渡到：

    - Vega 可视化用于灵活的可视化需求。
    - 追踪分析用于追踪相关的用例。

    有关更多信息，请参阅问题 [#430](https://github.com/opensearch-project/dashboards-visualizations/issues/430)。

### Dashboards Observability 插件

旧版笔记本功能已从 `dashboards-observability` 中移除。主要变更包括：

- 旧版笔记本（以前存储在 `.opensearch-observability` 索引中）不再受支持。
- 仅支持存储在 `.kibana` 索引中的笔记本（在 2.17 版本中引入）。
- 您必须在升级到 3.0 版本之前将笔记本迁移到新的存储系统。

有关更多信息，请参阅问题 [#2350](https://github.com/opensearch-project/dashboards-observability/issues/2350)。

### 可搜索快照节点角色

使用可搜索快照的节点必须具有 `warm` 节点角色。主要变更包括：

- `search` 角色不再支持可搜索快照。
- 处理可搜索快照分片的节点必须分配 warm 角色。
- 如果您的集群使用可搜索快照，则必须在升级到 3.0 版本之前更新节点角色配置。

有关更多信息，请参阅拉取请求 [#17573](https://github.com/opensearch-project/OpenSearch/pull/17573)。

### 查询组

查询组已重命名为**工作负载组**。主要变更包括：

- `wlm/query_group` 端点现在是 `wlm/workload_group` 端点。
- API 响应使用 `workloadGroupID` 而不是 `queryGroupID`。
- 所有工作负载管理集群设置现在都以 `wlm.workload_group` 为前缀。

有关更多信息，请参阅拉取请求 [#9813](https://github.com/opensearch-project/OpenSearch/pull/17901)。

### ML Commons 插件

- `CatIndexTool` 已被移除，改用 `ListIndexTool`。
- 异步批量摄取 API（`POST /_plugins/_ml/_batch_ingestion`）已被移除。要获得类似功能，请使用 [OpenSearch Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/)。有关更多信息，请参阅拉取请求 [#3688](https://github.com/opensearch-project/ml-commons/pull/3688)。

### 罗马尼亚语分析

`romanian` 分析器现在支持现代 Unicode 形式的罗马尼亚语，并将带下加符的字符归一化为基于逗号的等效字符。由于这两种形式仍在使用，我们建议重新索引现有的罗马尼亚语文档以确保一致的分析和搜索行为。

## 3.10.0

以下重大变更在 OpenSearch 3.10.0 中引入。

### ML Commons 插件

私有和内部 IP 地址的验证已更新如下：

- 链路本地地址（`169.254.0.0/16` 和 `fe80::/10`）和云实例元数据地址（`fd00:ec2::/32`、`fd20:ce::254` 和 `100.100.100.200`）始终被拒绝，无论 `plugins.ml_commons.connector.private_ip_enabled` 设置如何。对这些地址的请求将失败，并显示错误 `Remote inference host name has restricted ip address: <host>`。任何使用此类端点的连接器都需要使用不同的端点。
- IPv6 唯一本地地址（`fc00::/7`）和本地使用 NAT64 范围（`64:ff9b:1::/48`）是私有地址。使用它们的连接器需要将 `plugins.ml_commons.connector.private_ip_enabled` 设置为 `true`，如果 `plugins.ml_commons.trusted_connector_private_endpoints_regex` 不为空，则需要在该列表中有匹配的表达式。
- `plugins.ml_commons.connector.private_ip_enabled`、`plugins.ml_commons.trusted_connector_private_endpoints_regex` 和 `plugins.ml_commons.connector.restricted_ip_patterns` 设置也适用于使用 `openai/v1/chat/completions` 或 `gemini/v1beta/generatecontent` 接口的流式预测请求。这些请求直接连接，不使用 JVM 范围的 HTTP 代理，也不遵循重定向。

有关更多信息，请参阅 [Connector endpoint settings]({{site.url}}{{site.baseurl}}/ml-commons-plugin/cluster-settings/#connector-endpoint-settings) 和拉取请求 [#5204](https://github.com/opensearch-project/ml-commons/pull/5204) 和 [#5206](https://github.com/opensearch-project/ml-commons/pull/5206)。
