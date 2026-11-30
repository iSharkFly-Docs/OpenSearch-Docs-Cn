---
layout: default
title: 索引的集群设置
parent: 配置 OpenSearch
nav_order: 60
---

# 索引的集群设置

以下集群设置适用于集群中的所有索引。有关适用于单个索引的设置，请参阅[索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/)。

要了解如何应用这些设置，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

## 静态设置

OpenSearch 支持以下静态集群索引设置：

- `indices.cache.cleanup_interval`（静态，时间单位）：安排一个定期后台任务，以指定的间隔清理缓存中的过期条目。默认值为 `1m`（1 分钟）。有关更多信息，请参阅[索引请求缓存]({{site.url}}{{site.baseurl}}/search-plugins/caching/request-cache/)。

- `indices.requests.cache.size`（静态，字符串）：缓存大小占堆大小的百分比（例如，要使用堆的 1%，指定 `1%`）。默认值为 `1%`。有关更多信息，请参阅[索引请求缓存]({{site.url}}{{site.baseurl}}/search-plugins/caching/request-cache/)。

- `indices.analysis.hunspell.dictionary.ignore_case`（静态，布尔值）：控制 Hunspell 字典匹配是否对所有区域设置全局忽略大小写。启用后，字典匹配变为不区分大小写。此设置可以在多个级别配置：节点级别（此设置）、使用 `indices.analysis.hunspell.dictionary.<locale>.ignore_case`（例如 `indices.analysis.hunspell.dictionary.en_US.ignore_case`）的每个区域设置，或在每个字典目录中的字典特定 `settings.yml` 文件中。每个区域设置和字典特定的设置会覆盖全局设置。默认值为 `false`。

- `indices.analysis.hunspell.dictionary.lazy`（静态，布尔值）：控制何时加载 Hunspell 字典。如果为 `true`，则字典加载将延迟到实际使用字典时，从而减少启动时间，但可能会增加首次使用时的延迟。如果为 `false`，则在节点启动时检查字典目录并自动加载所有字典。默认值为 `false`。

- `indices.analysis.hunspell.dictionary.<locale>.strict_affix_parsing`（静态，布尔值）：控制在读取 Hunspell 词缀规则文件时遇到的错误是引发异常还是静默忽略。设置为 `true` 时，词缀文件中的解析错误将引发异常并阻止字典加载。设置为 `false` 时，解析错误被忽略，字典继续加载。可以通过将 `<locale>` 替换为特定的区域设置代码（例如 `indices.analysis.hunspell.dictionary.en_US.strict_affix_parsing`）来为每个区域设置配置此设置。默认值为 `true`。

- `indices.memory.index_buffer_size`（静态，字符串）：控制为节点上所有分片的索引操作分配的堆内存量。接受百分比（如 `10%`）或字节大小值（如 `512mb`）。此缓冲区在所有分片之间共享，用于在写入磁盘之前批处理索引操作。默认值为总堆的 `10%`。

- `indices.memory.min_index_buffer_size`（静态，字节单位）：当 `indices.memory.index_buffer_size` 指定为百分比时，设置索引缓冲区的绝对最小大小。这确保了在内存有限的节点上索引缓冲区永远不会变得太小。默认值为 `48mb`。

- `indices.memory.max_index_buffer_size`（静态，字节单位）：当 `indices.memory.index_buffer_size` 指定为百分比时，设置索引缓冲区的绝对最大大小。这可以防止索引缓冲区在具有大堆的节点上消耗过多内存。默认值为无界（无限制）。

- `indices.queries.cache.size`（静态，字符串）：控制每个数据节点上为查询缓存（过滤器缓存）分配的内存大小。查询缓存存储常用过滤器的结果以提高搜索性能。接受百分比值（如 `5%`）或精确字节值（如 `512mb`）。默认值为堆内存的 `10%`。

- `indices.queries.cache.all_segments`（静态，布尔值）：是否跨所有段缓存查询还是仅缓存经常访问的段。

- `indices.queries.cache.count`（静态，整数）：要缓存的最大查询数。

- `index.store.hybrid.nio.extensions`（静态，列表）：**专家设置。** 要使用 NIO 而不是内存映射加载的 Lucene 文件扩展名。默认包括常见的扩展名，如 `segments_N`、`write.lock`、`si` 和 `cfe`。

- `indexing_pressure.memory.limit`（静态，字节大小）：控制索引操作的内存限制，以防止在繁重的索引工作负载期间出现内存耗尽。当索引操作超过此阈值时，可能会拒绝或限制它们以保护集群稳定性。接受百分比值（如堆的 `10%`）或字节大小值（如 `512mb`）。默认值为总堆内存的 `10%`。

- `indices.query.query_string.allowLeadingWildcard`（静态，布尔值）：控制查询字符串查询中是否允许前导通配符。启用后，允许像 `*term` 或 `?term` 这样的查询，但可能会影响性能，因为它们需要扫描索引中的所有术语。禁用后，前导通配符查询将被拒绝以提高查询性能。默认值为 `true`。

- `indices.query.query_string.analyze_wildcard`（静态，布尔值）：控制查询字符串查询中的通配符术语是否使用配置的分析器进行分析。启用后，通配符查询经过分析（标记化、过滤），可以改善匹配，但可能会影响性能。禁用后，通配符术语按原样使用，不进行分析。默认值为 `false`。

- `indices.time_series_index.default_index_merge_policy`（静态，字符串）：设置集群中时间序列索引的默认合并策略。此设置控制 Lucene 段如何合并时间序列数据，这可能会显著影响索引性能和存储效率。有效值包括 `default`、`tiered` 和 `log_byte_size`。默认值为 `default`。

- `cluster.remote_store.translog.path.prefix`（静态，字符串）：控制启用远程存储的集群上事务日志数据的固定路径前缀。此设置仅在 `cluster.remote_store.index.path.type` 设置为 `HASHED_PREFIX` 或 `HASHED_INFIX` 时适用。默认值为空字符串 `""`。

- `cluster.remote_store.segments.path.prefix`（静态，字符串）：控制启用远程存储的集群上段数据的固定路径前缀。此设置仅在 `cluster.remote_store.index.path.type` 设置为 `HASHED_PREFIX` 或 `HASHED_INFIX` 时适用。默认值为空字符串 `""`。

- `cluster.snapshot.shard.path.prefix`（静态，字符串）：控制快照分片级 blob 的固定路径前缀。此设置仅在存储库 `shard_path_type` 设置为 `HASHED_PREFIX` 或 `HASHED_INFIX` 时适用。默认值为空字符串 `""`。

## 动态设置

OpenSearch 支持以下动态集群索引设置：

- `action.auto_create_index`（动态，布尔值）：如果索引不存在，则自动创建索引。还应用配置的任何索引模板。默认值为 `true`。

- `action.destructive_requires_name`（动态，布尔值）：当为 `true` 时，必须指定索引名称才能删除索引。您不能删除所有索引或使用通配符。默认值为 `false`。

- `cluster.default.index.refresh_interval`（动态，时间单位）：在未提供 `index.refresh_interval` 设置时设置刷新间隔。当您想要在集群中的所有索引上设置默认刷新间隔并支持 `searchIdle` 设置时，此设置很有用。您不能将间隔设置得低于 `cluster.minimum.index.refresh_interval` 设置。

- `cluster.minimum.index.refresh_interval`（动态，时间单位）：设置最小刷新间隔并将其应用于集群中的所有索引。`cluster.default.index.refresh_interval` 设置应该高于此设置的值。如果在索引创建期间 `index.refresh_interval` 设置低于设置的最小值，则索引创建失败。

- `cluster.indices.close.enable`（动态，布尔值）：在 OpenSearch 中启用关闭打开的索引。默认值为 `true`。

- `indices.recovery.max_bytes_per_sec`（动态，字符串）：限制每个节点的总入站和出站恢复流量。这适用于对等恢复和快照恢复。默认值为 `40mb`。如果将恢复流量值设置为小于或等于 `0mb`，则禁用速率限制，这会导致恢复数据以尽可能高的速率传输。

- `indices.recovery.max_concurrent_file_chunks`（动态，整数）：每个恢复操作并行发送的文件块数。默认值为 `2`。

- `indices.recovery.max_concurrent_operations`（动态，整数）：每个恢复操作并行发送的操作数。默认值为 `1`。

- `indices.recovery.max_concurrent_remote_store_streams`（动态，整数）：恢复远程存储索引时可以并行打开到远程存储库的流数。默认值为 `20`。

- `indices.replication.max_bytes_per_sec`（动态，字符串）：限制每个节点的总入站和出站复制流量。如果未在配置的值中指定值，则使用 `indices.recovery.max_bytes_per_sec` 设置，默认为 40 Mb。如果将复制流量值设置为小于或等于 0 Mb，则禁用速率限制，这会导致复制数据以尽可能高的速率传输。

- `indices.fielddata.cache.size`（动态，字符串）：字段数据缓存的最大大小。可以指定为绝对值（例如 `8GB`）或节点堆的百分比（例如 `50%`）。此设置是动态的。如果不指定此设置，最大大小为 `35%`。此值应小于 `indices.breaker.fielddata.limit`。有关更多信息，请参阅[字段数据断路器]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/circuit-breaker/#field-data-circuit-breaker-settings)。

- `indices.query.bool.max_clause_count`（动态，整数）：定义可以同时搜索的字段和术语的最大乘积。在 OpenSearch 2.16 之前，需要重新启动集群才能应用此静态设置。现在是动态的，现有搜索线程池可能最初使用旧的静态值，导致 `TooManyClauses` 异常。新线程池使用更新的值。默认值为 `1024`。

- `cluster.remote_store.index.path.type`（动态，字符串）：存储在远程存储中的数据的路径策略。此设置仅对启用远程存储的集群有效。此设置支持以下值：
  - `fixed`：将数据存储在路径结构 `<repository_base_path>/<index_uuid>/<shard_id>/` 中。
  - `hashed_prefix`：将数据存储在路径结构 `hash(<shard-data-idenitifer>)/<repository_base_path>/<index_uuid>/<shard_id>/` 中。
  - `hashed_infix`：将数据存储在路径结构 `<repository_base_path>/hash(<shard-data-idenitifer>)/<index_uuid>/<shard_id>/` 中。
  `shard-data-idenitifer` 由 index_uuid、shard_id、数据类型（事务日志、段）和数据类型（数据、元数据、lock_files）来表征。
  默认值为 `fixed`。

- `cluster.remote_store.index.path.hash_algorithm`（动态，字符串）：当 `cluster.remote_store.index.path.type` 设置为 `hashed_prefix` 或 `hashed_infix` 时用于派生哈希值的哈希函数。此设置仅对启用远程存储的集群有效。此设置支持以下值：
  - `fnv_1a_base64`：使用 FNV1a 哈希函数并生成 url 安全的 20 位 Base64 编码哈希值。
  - `fnv_1a_composite_1`：使用 FNV1a 哈希函数并生成一个自定义编码的哈希值，该值可以很好地适应大多数远程存储选项。FNV1a 函数生成 64 位值。自定义编码使用最高 6 位创建 URL 安全的 Base64 字符，接下来的 14 位创建二进制字符串。默认值为 `fnv_1a_composite_1`。

- `cluster.remote_store.translog.transfer_timeout`（动态，时间单位）：控制在同步到远程存储期间上传事务日志和检查点文件时的超时值。此设置仅适用于启用远程存储的集群。默认值为 `30s`。

- `cluster.remote_store.index.segment_metadata.retention.max_count`（动态，整数）：控制要在远程存储的段存储库中保留的元数据文件的最小数量。低于 `1` 的值会禁用过时段元数据文件的删除。默认值为 `10`。

- `cluster.remote_store.segment.transfer_timeout`（动态，时间单位）：控制在刷新到远程存储后等待所有新段更新的最长时间。如果上传未在指定的时间内完成，则抛出 `SegmentUploadFailedException` 错误。默认值为 `30m`。最小约束为 `10m`。

- `cluster.default_number_of_replicas`（动态，整数）：控制集群中索引的默认副本数。如果未配置，索引级别的 `index.number_of_replicas` 设置将默认为此值。默认值为 `1`。
