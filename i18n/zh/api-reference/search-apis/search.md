---
layout: default
title: 搜索
parent: 搜索 API
nav_order: 10
redirect_from:
  - /opensearch/rest-api/search/
  - /api-reference/search/
---

# 搜索 API
**引入版本 1.0**
{: .label .label-purple }

搜索 API 操作允许您搜索集群中的数据。

## 端点

```json
GET /{index}/_search
GET /_search

POST /{index}/_search
POST /_search
```

## 查询参数

许多参数仅在您使用 URL `q=` 参数或 `query_string` 查询时适用。有关更多信息，请参阅[查询字符串查询]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/)。
{: .note}

下表列出了可用的查询参数。所有查询参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
`allow_no_indices` | 布尔值 | 是否忽略不匹配任何索引的通配符。默认为 `true`。示例：`GET test-index-*/_search?allow_no_indices=true`。有关更多信息，请参阅[定位多个索引]({{site.url}}{{site.baseurl}}/api-reference/index-name-syntax/#targeting-multiple-indexes)。|
`allow_partial_search_results` | 布尔值 | 如果请求遇到错误或超时，是否返回部分结果。默认为 `true`。示例：`GET test-index/_search?allow_partial_search_results=false`。|
`analyzer` | 字符串 | 在查询字符串中使用的分析器。需要 `q=` 或 `query_string` 体。示例：`GET test-index/_search?q=title:test&analyzer=standard`。有关更多信息，请参阅[文本分析]({{site.url}}{{site.baseurl}}/analyzers/)。|
`analyze_wildcard` | 布尔值 | 是否分析查询字符串中的通配符和前缀查询。默认为 `false`。需要 `q=` 或 `query_string`。示例：`GET test-index/_search?q=title:te*&analyze_wildcard=true`。|
`batched_reduce_size` | 整数 | 在返回最终搜索结果之前，协调节点上将多少个分片结果组合成一个批次的数量。限制一起处理的分片结果数量，有助于在搜索请求跨越许多分片时减少内存使用。默认为 `512`。示例：`GET test-index/_search?batched_reduce_size=2`。|
`cancel_after_time_interval` | 时间 | 搜索请求将被取消的时间。请求级参数优先于 `cancel_after_time_interval` [集群设置]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-settings/)。默认为 `-1`。示例：`GET test-index/_search?cancel_after_time_interval=10ms`。|
`ccs_minimize_roundtrips` | 布尔值 | 是否最小化节点和远程集群之间的往返次数。默认为 `true`。示例：`GET test-index/_search?ccs_minimize_roundtrips=true`。|
`default_operator` | 字符串 | 字符串查询的默认运算符。有效值为 `AND` 和 `OR`。默认为 `OR`。需要 `q=` 或 `query_string`。示例：`GET test-index/_search?q=title:test one&default_operator=AND`。|
`df` | 字符串 | 如果查询字符串中没有提供字段前缀，则使用的默认字段。需要 `q=` 或 `query_string`。示例：`GET test-index/_search?q=test&df=title`。|
`docvalue_fields` | 字符串 | 应从其文档值表示形式返回其值的字段的逗号分隔列表。文档值是一种优化的列式格式，可提高聚合、排序和脚本编写的性能。示例：`GET test-index/_search?docvalue_fields=ts,views`。有关更多信息，请参阅[使用文档值字段搜索]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#searching-with-doc-value-fields)。|
`expand_wildcards` | 字符串 | 指定通配符表达式可以匹配的索引类型。支持逗号分隔的值。<br> 有效值为：<br> - `all`：匹配任何索引，包括隐藏索引。<br> - `closed`：匹配关闭的非隐藏索引。<br> - `hidden`：匹配隐藏索引。必须与 `open`、`closed` 或两者结合使用。<br> - `none`：不接受通配符表达式。<br> - `open`：匹配开放的非隐藏索引。<br> 默认为 `open`。示例：`GET test-index-*/_search?expand_wildcards=open`。有关更多信息，请参阅[定位多个索引]({{site.url}}{{site.baseurl}}/api-reference/index-name-syntax/#targeting-multiple-indexes)。|
`explain` | 布尔值 | 如果为 `true`，则返回有关 OpenSearch 如何计算每个文档的相关性得分的详细信息。默认为 `false`。仅在搜索响应中包含 `hits` 时适用。示例：`GET test-index/_search?explain=true&size=1&q=title:test`。有关更多信息，请参阅 [Explain API]({{site.url}}{{site.baseurl}}/api-reference/search-apis/explain/)。|
`from` | 整数 | 返回结果之前要跳过的命中数。与 `size` 一起使用以对结果进行分页。默认为 `0`。示例：`GET test-index/_search?from=5&size=5`。有关更多信息，请参阅 [from 和 size 参数]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/paginate/#the-from-and-size-parameters)。|
`ignore_throttled` | 布尔值 | 如果它们被冻结，是否忽略具体索引、扩展索引或具有别名的索引。默认为 `true`。示例：`GET test-index/_search?ignore_throttled=true`。|
`ignore_unavailable` | 布尔值 | 如果为 `true`，OpenSearch 在搜索期间会忽略缺失或关闭的索引以及不可用的分片。如果为 `false`，则在定位缺失或关闭的索引时请求返回错误。默认为 `false`。示例：`GET test-index-*/_search?ignore_unavailable=true`。有关更多信息，请参阅[定位多个索引]({{site.url}}{{site.baseurl}}/api-reference/index-name-syntax/#targeting-multiple-indexes)。|
`include_named_queries_score` | 布尔值 | 是否为每个命中返回命名查询（使用 `_name` 的查询）的得分贡献。默认为 `false`。需要使用 `_name` 命名的查询。示例：`POST test-index/_search?include_named_queries_score=true {"size":1,"query":{"match":{"title":{"query":"test","_name":"q1"}}}}`。有关更多信息，请参阅[命名查询]({{site.url}}{{site.baseurl}}/query-dsl/named-queries/)。|
`lenient` | 布尔值 | OpenSearch 是否应该接受具有格式错误的查询的请求（例如，使用文本查询数字字段）而不是返回错误。默认为 `false`。需要 `q=` 或 `query_string`。示例：`GET test-index/_search?q=views:abc&lenient=true`。|
`max_concurrent_shard_requests` | 整数 | 此请求应在每个节点上执行的最大并发分片请求数。默认为 `5`。示例：`GET test-index/_search?max_concurrent_shard_requests=2`。|
`node_level_query_fanout` | 布尔值 | 是否对此搜索请求使用节点级查询扇出，在提供时覆盖 `search.node_level_query_fanout.enabled` 集群设置。节点级查询扇出按目标数据节点对分片级 `query_then_fetch` 查询和 `can_match` 请求进行分组。默认为 `false`。示例：`POST index1/_search?node_level_query_fanout=true`。|
`phase_took` | 布尔值 | 是否在响应中返回阶段级 `took` 时间值。默认为 `false`。示例：`GET test-index/_search?phase_took=true`。|
`pre_filter_shard_size` | 整数 | 触发搜索分片上的预过滤操作的预过滤大小阈值。如果搜索请求扩展到的分片数超过此值，OpenSearch 会执行预过滤操作，以根据查询重写消除无法匹配文档的分片。默认为 `128`。示例：`GET test-index/_search?pre_filter_shard_size=1`。|
`preference` | 字符串 | 指定 OpenSearch 应在哪些分片或节点上执行搜索。示例：`GET test-index/_search?preference=_local`。有关有效值，请参阅 [preference 查询参数]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search/#the-preference-query-parameter)。|
`q` | 字符串 | Lucene 查询字符串查询。启用查询字符串助手。优先于请求体中的 `query` 参数。如果同时指定了两者，则只返回匹配此参数的文档；忽略请求体中的查询。示例：`GET test-index/_search?q=title:test&size=5`。有关更多信息，请参阅[查询字符串查询]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/)。|
`request_cache` | 布尔值 | 如果指定了 `size=0`，OpenSearch 是否应该对请求使用搜索结果缓存。默认为索引级 `request_cache` 设置。示例：`GET test-index/_search?request_cache=true`。有关更多信息，请参阅[索引请求缓存]({{site.url}}{{site.baseurl}}/search-plugins/caching/request-cache/)。|
`rest_total_hits_as_int` | 布尔值 | 是否将 `hits.total` 作为整数返回。否则返回对象。默认为 `false`。与 `track_total_hits` 设置为 `true` 一起使用。示例：`GET test-index/_search?track_total_hits=true&rest_total_hits_as_int=true`。|
`routing` | 字符串 | 用于将搜索路由到特定分片的自定义值。示例：`GET test-index/_search?routing=user-42`。有关更多信息，请参阅[路由]({{site.url}}{{site.baseurl}}/mappings/metadata-fields/routing/)。|
`scroll` | 时间 | 保持搜索上下文打开的时间量。需要 `size` 大于 `0` 以及后续的 `_search/scroll`。示例：`GET test-index/_search?scroll=1m&size=2`。有关更多信息，请参阅[滚动搜索]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/paginate/#scroll-search)。|
`search_type` | 字符串 | OpenSearch 在计算相关性分数时是否应该使用全局词项和文档频率。有效值为 `query_then_fetch` 和 `dfs_query_then_fetch`。`query_then_fetch` 使用分片的本地词项和文档频率对文档进行评分。它通常更快但不太准确。`dfs_query_then_fetch` 使用所有分片的全局词项和文档频率对文档进行评分。它通常较慢但更准确。默认为 `query_then_fetch`。示例：`GET test-index/_search?search_type=dfs_query_then_fetch`。|
`seq_no_primary_term` | 布尔值 | 是否返回每个文档命中的最后一次操作的序列号和主词项。示例：`GET test-index/_search?seq_no_primary_term=true&size=1&q=title:test`。|
`size` | 整数 | 要返回的最大结果数。与 `from` 一起使用以对结果进行分页。默认为 `10`。示例：`GET test-index/_search?size=3`。有关更多信息，请参阅 [from 和 size 参数]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/paginate/#the-from-and-size-parameters)。|
`sort` | 列表 | 要排序的 `<field>:<direction>` 对的逗号分隔列表。如果您在按非分数字段排序时想要分数，请使用 `track_scores=true`。示例：`GET test-index/_search?sort=views:desc&track_scores=true&size=3`。有关更多信息，请参阅[排序结果]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/sort/)。|
`_source` | 字符串或布尔值 | 控制响应中提供的 `_source` 字段。有效值为 `true`（返回文档源）、`false`（不返回文档源）和 `<string>`（要返回的源中的字段或字段，作为列表或通配符模式提供）。示例：`GET test-index/_search?_source=false&size=1`、`GET test-index/_search?_source=titl*&size=1`、`GET test-index/_search?_source=title,description&size=1`。有关更多信息，请参阅[源过滤](#source-filtering)。|
`_source_excludes` | 列表 | 要从响应中排除的源字段的逗号分隔列表。如果 `_source` 参数为 `false`，则忽略此参数。示例：`GET test-index/_search?_source_excludes=title&size=1`。有关更多信息，请参阅[源过滤](#source-filtering)。|
`_source_includes` | 列表 | 要包含在响应中的源字段的逗号分隔列表。如果 `_source` 参数为 `false`，则忽略此参数。示例：`GET test-index/_search?_source_includes=title&size=1`。有关更多信息，请参阅[源过滤](#source-filtering)。|
`stats` | 字符串 | 与请求关联的[搜索统计组](#search-stats-groups)的逗号分隔列表。示例：`GET test-index/_search?stats=group1`。|
`stored_fields` | 列表 | 为每个命中返回的存储字段的逗号分隔列表。示例：`GET test-index-stored/_search?stored_fields=note&size=1`。有关更多信息，请参阅[使用存储字段搜索]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#searching-with-stored-fields)。|
`suggest_field` | 字符串 | 用于词项建议的字段。需要 `suggest_mode` 和 `suggest_text` 或 `q`。要在请求体中配置建议，请使用 `suggest` 字段。有关更多信息，请参阅 [Did-you-mean]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/did-you-mean/)。
`suggest_mode` | 字符串 | 搜索时使用的模式。有效值为 `always`（根据 `suggest_text` 中的词项提供建议）、`popular`（提供在分片上比搜索词项出现在更多文档中的建议）和 `missing`（为分片上不存在的词项提供建议）。当您使用 `suggest_field` 时需要。
`suggest_size` | 整数 | 要返回的建议数。需要 `suggest_field` 和 `suggest_mode`。
`suggest_text` | 字符串 | OpenSearch 应该为其返回建议的输入文本。需要 `suggest_field` 和 `suggest_mode`。如果省略，OpenSearch 使用 `q` 的值。
`terminate_after` | 整数 | OpenSearch 在终止请求之前应处理的最大匹配文档数（命中数）。默认为 `0`（无最大值）。示例：`GET test-index/_search?terminate_after=1&size=10`。|
`timeout` | 时间 | 操作应该等待活动分片响应的时间。默认为 `1m`（1 分钟）。示例：`GET test-index/_search?timeout=10ms`。|
`track_scores` | 布尔值 | 是否返回文档分数。默认为 `false`。与 `sort` 一起使用。示例：`GET test-index/_search?sort=views:desc&track_scores=true&size=3`。有关更多信息，请参阅[跟踪分数]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/sort/#tracking-scores)。|
`track_total_hits` | 布尔值或整数 | 要计数的匹配文档数。默认为 `10000`。示例：`GET test-index/_search?track_total_hits=2`。有关更多信息，请参阅[跟踪总命中数](#track-total-hits)。|
`typed_keys` | 布尔值 | 返回的聚合和建议词项是否应在响应中包含其类型。默认为 `false`。仅适用于聚合或建议器。示例：`POST test-index/_search?typed_keys=true {"size":0,"aggs":{"a":{"terms":{"field":"views"}}}}`。有关更多信息，请参阅[在响应中包含建议器类型]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/did-you-mean/#including-suggester-types-in-the-response)。|
`version` | 布尔值 | 是否将文档版本作为匹配包含。示例：`GET test-index/_search?version=true&size=1&q=title:test`。|

### `preference` 查询参数

`preference` 查询参数指定 OpenSearch 应在哪些分片或节点上执行搜索。以下是有效值：

- `_primary`：仅在主分片上执行搜索。
- `_replica`：仅在副本分片上执行搜索。
- `_primary_first`：在主分片上执行搜索，但如果主分片不可用，则故障转移到其他可用分片。
- `_replica_first`：在副本分片上执行搜索，但如果副本分片不可用，则故障转移到其他可用分片。
- `_local`：如果可能，在本地节点的分片上执行搜索。
- `_prefer_nodes:<node-id-1>,<node-id-2>`：如果可能，在指定的节点上执行搜索。使用逗号分隔的列表指定多个节点。
- `_shards:<shard-id-1>,<shard-id-2>`：仅在指定的分片上执行搜索。使用逗号分隔的列表指定多个分片。与其他首选项结合使用时，`_shards` 首选项必须首先列出。例如，`_shards:1,2|_replica`。
- `_only_nodes:<node-id-1>,<node-id-2>`：仅在指定的节点上执行搜索。使用逗号分隔的列表指定多个节点。
- `<string>`：指定用于搜索的自定义字符串。字符串不能以下划线字符 (`_`) 开头。具有相同自定义字符串的搜索被路由到相同的分片。

## 请求体

下表列出了可用的请求体字段。所有请求体字段都是可选的。

字段 | 类型 | 描述
:--- | :--- | :---
`aggregations`、`aggs` | 对象 | 在可选的 `aggregations` 参数（或其简写形式 `aggs`）中，您可以定义任意数量的聚合。每个聚合由其名称和 OpenSearch 支持的聚合类型之一定义。有关更多信息，请参阅[聚合]({{site.url}}{{site.baseurl}}/aggregations/)。
`collapse` | 对象 | 折叠搜索结果，以便仅返回指定字段的每个值的顶部文档。有关更多信息，请参阅[折叠搜索结果]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/collapse-search/)。
`derived` | 对象 | 定义派生字段，这些字段在搜索时由脚本计算，并且可以像索引字段一样被查询、聚合和返回。有关更多信息，请参阅[派生字段]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/derived/)。
`docvalue_fields` | 对象数组 | 要以其 `doc_values` 形式返回的字段。您可以为返回的值包含格式（例如，日期格式）。对于 `knn_vector` 字段，支持的格式为 `binary`（默认，Base64 编码）和 `array`（JSON 数字数组）。有关更多信息，请参阅[使用 `docvalue_fields` 检索向量字段]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#retrieving-vector-fields-using-docvalue_fields)。
`explain` | 布尔值 | 是否返回有关 OpenSearch 如何计算文档得分的详细信息。默认为 `false`。
`ext` | 对象 | 插件使用的设置，例如搜索管道处理器。有关更多信息，请参阅 [ext 对象](#the-ext-object)。
`fields` | 数组 | 要在每个命中的 `fields` 对象中返回的字段。您可以使用通配符模式并为日期字段指定格式。有关更多信息，请参阅[检索特定字段]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/)。
`from` | 整数 | 返回结果之前要跳过的结果数。与 `size` 一起使用以对结果进行分页。默认为 `0`。有关更多信息，请参阅 [from 和 size 参数]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/paginate/#the-from-and-size-parameters)。
`highlight` | 对象 | 返回突出显示搜索词项的匹配文本片段。有关更多信息，请参阅[突出显示查询匹配]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/highlight/)。
`include_named_queries_score` | 布尔值 | 是否返回命名查询的分数。
`indices_boost` | 对象数组 | 提升来自特定索引的文档的 `_score`。每个条目以 `<index>: <boost-multiplier>` 格式指定索引和提升因子。大于 `1.0` 的提升会增加分数，而 `0` 和 `1.0` 之间的提升会降低分数。
`min_score` | 浮点数 | 文档必须具有的最低分数才能在结果中返回。
`pit` | 对象 | 要搜索的时间点 (PIT)。当您搜索 PIT 时，不要在请求路径中指定索引。有关更多信息，请参阅[时间点]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/point-in-time/)。
`post_filter` | 对象 | 在计算聚合后过滤结果的查询。聚合包括匹配 `query` 的所有文档，而结果仅包括也匹配 `post_filter` 的文档。有关更多信息，请参阅[过滤搜索结果]({{site.url}}{{site.baseurl}}/search-plugins/filter-search/#narrowing-results-using-post-filter-while-preserving-aggregation-visibility)。
`profile` | 布尔值 | 是否返回有关查询的每个部分如何执行的详细时间信息。默认为 `false`。有关更多信息，请参阅 [Profile API]({{site.url}}{{site.baseurl}}/api-reference/search-apis/profile/)。
`query` | 对象 | 请求中使用的 [DSL 查询]({{site.url}}{{site.baseurl}}/query-dsl/)。
`rescore` | 对象或对象数组 | 使用第二个通常更昂贵的查询重新排序 `query` 返回的顶部结果。有关更多信息，请参阅 [Rescore]({{site.url}}{{site.baseurl}}/query-dsl/rescore/)。
`script_fields` | 对象 | 其值由脚本为每个命中计算并在 `fields` 对象中返回的字段。有关更多信息，请参阅[使用脚本字段]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#using-scripted-fields)。
`search_after` | 数组 | 上一页上最后一次命中的排序值。返回排序顺序中跟在它后面的结果。需要 `sort`。有关更多信息，请参阅 [search_after 参数]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/paginate/#the-search_after-parameter)。
`search_pipeline` | 对象 | 仅应用于此请求的临时搜索管道。有关更多信息，请参阅[搜索管道]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/index/)。
`seq_no_primary_term` | 布尔值 | 是否返回每个文档命中的最后一次操作的序列号和主词项。
`size` | 整数 | 要返回的最大结果数。与 `from` 一起使用以对结果进行分页。默认为 `10`。有关更多信息，请参阅 [from 和 size 参数]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/paginate/#the-from-and-size-parameters)。
`slice` | 对象 | 将滚动或 PIT 搜索拆分为可以独立处理的切片。有关更多信息，请参阅[滚动搜索]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/paginate/#scroll-search)。
`sort` | 对象或字符串数组 | 指定如何排序结果。可以是字段名称、具有字段和排序选项的对象或这些的数组。请参阅[排序结果]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/sort/)。
`_source` | 布尔值、字符串、字符串数组或对象 | 要在每个命中中返回的文档源字段。默认为 `true`（返回完整文档）。有关更多信息，请参阅[源过滤](#source-filtering)。
`stats` | 字符串数组 | 与请求关联的[搜索统计组](#search-stats-groups)列表。
`stored_fields` | 字符串数组 | 为每个命中返回的存储字段。如果指定 `stored_fields`，则不返回 `_source`，除非您请求它。有关更多信息，请参阅[使用存储字段搜索]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#searching-with-stored-fields)。
`suggest` | 对象 | 返回与提供的文本相似的建议词项或短语。有关更多信息，请参阅 [Did-you-mean]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/did-you-mean/)。
`terminate_after` | 整数 | OpenSearch 在终止请求之前应处理的最大匹配文档数（命中数）。默认为 0。
`timeout` | 时间 | 等待响应的时间。默认为无超时。
`track_scores` | 布尔值 | 在按 `_score` 以外的字段排序时是否计算和返回文档分数。默认为 `false`，在这种情况下，排序结果中的 `_score` 为 `null`。
`track_total_hits` | 布尔值或整数 | 要准确计数的匹配文档数。默认为 `10000`。有关更多信息，请参阅[跟踪总命中数](#track-total-hits)。
`verbose_pipeline` | 布尔值 | 是否返回有关为请求运行的每个搜索管道处理器的信息。默认为 `false`。有关更多信息，请参阅[调试搜索管道]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/debugging-search-pipeline/)。
`version` | 布尔值 | 是否在响应中包含文档版本。

### 搜索统计组

您可以通过在请求体的 `stats` 字段中指定组名称或作为查询参数，将搜索请求与一个或多个统计组关联。OpenSearch 维护每组搜索统计信息，您可以使用[索引统计 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/stats/#specific-search-groups) 检索。

以下示例将搜索请求与两个组关联：

```json
POST /my-index/_search
{
  "query": {
    "match_all": {}
  },
  "stats": ["group1", "group2"]
}
```
{% include copy-curl.html %}

要检索特定组的搜索统计信息，请使用索引统计 API 的 `groups` 查询参数：

```json
GET /my-index/_stats/search?groups=group1,group2
```
{% include copy-curl.html %}

要返回所有组的统计信息，请使用 `_all`：

```json
GET /my-index/_stats/search?groups=_all
```
{% include copy-curl.html %}

## 示例请求

<!-- spec_insert_start
component: example_code
rest: GET /movies/_search
body: |
{
  "query": {
    "match": {
      "director": "Christopher Nolan"
    }
  }
}
-->
{% capture step1_rest %}
GET /movies/_search
{
  "query": {
    "match": {
      "director": "Christopher Nolan"
    }
  }
}
{% endcapture %}

{% capture step1_python %}


response = client.search(
  index = "movies",
  body =   {
    "query": {
      "match": {
        "director": "Christopher Nolan"
      }
    }
  }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->


## 示例响应

以下示例响应显示了搜索响应的结构：

```json
{
  "took": 14,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 0.42727602,
    "hits": [
      {
        "_index": "movies",
        "_id": "1",
        "_score": 0.42727602,
        "_source": {
          "title": "The Dark Knight",
          "director": "Christopher Nolan",
          "year": 2008,
          "genre": "Action"
        }
      },
      {
        "_index": "movies",
        "_id": "2",
        "_score": 0.42727602,
        "_source": {
          "title": "Inception",
          "director": "Christopher Nolan",
          "year": 2010,
          "genre": "Science Fiction"
        }
      }
    ]
  }
}
```

## 响应体字段

下表列出了顶级响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `took` | 整数 | OpenSearch 运行搜索所花费的时间（以毫秒为单位）。这是从协调节点接收请求到它准备发送响应的时刻测量的，因此它包括协调节点和数据节点之间的通信、在 `search` 线程池中排队的时间以及搜索本身。它不包括通过网络传输请求或响应所花费的时间。|
| `phase_took` | 对象 | 在每个搜索阶段（`can_match`、`dfs_pre_query`、`query`、`dfs_query`、`fetch` 和 `expand`）中花费的时间（以毫秒为单位）。仅当 `phase_took` 查询参数为 `true` 时返回。|
| `timed_out` | 布尔值 | 搜索在完成之前是否超时。如果为 `true`，返回的结果可能是部分的或空的。|
| `terminated_early` | 布尔值 | OpenSearch 是否在收集了 `terminate_after` 中指定的文档数后提前停止搜索。仅当设置了 `terminate_after` 时返回。|
| `_shards` | 对象 | 搜索运行的分片数以及每组分片的结果。|
| `hits` | 对象 | 匹配的文档及其元数据。|
| `aggregations` | 对象 | 聚合结果，按聚合名称键入。仅当请求体包含 `aggs` 对象时返回。|
| `suggest` | 对象 | 建议结果，按建议器名称键入。仅当请求体包含 `suggest` 对象时返回。|
| `profile` | 对象 | 查询和获取阶段的每分片时间详细信息。仅当请求体将 `profile` 设置为 `true` 时返回。有关更多信息，请参阅 [Profile API]({{site.url}}{{site.baseurl}}/api-reference/search-apis/profile/)。|
| `_scroll_id` | 字符串 | 标识搜索上下文的滚动 ID。将此值传递给[滚动 API]({{site.url}}{{site.baseurl}}/api-reference/search-apis/scroll/) 以检索下一批结果。仅当请求包含 `scroll` 查询参数时返回。|
| `pit_id` | 字符串 | 标识搜索上下文的时间点 (PIT) ID。仅当请求搜索 PIT 时返回。有关更多信息，请参阅[时间点 API]({{site.url}}{{site.baseurl}}/api-reference/search-apis/point-in-time-api/)。|
| `_clusters` | 对象 | 跨集群搜索运行的集群数以及每组集群的结果。仅对跨集群搜索返回。|
| `num_reduce_phases` | 整数 | OpenSearch 为了将部分分片结果组合到最终结果集中而执行的归约阶段数。仅当搜索使用多个归约阶段时返回。|

下表列出了 `_shards` 对象中的字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `total` | 整数 | 搜索需要查询的分片数，包括未分配的分片。|
| `successful` | 整数 | 成功运行搜索的分片数。|
| `skipped` | 整数 | 跳过搜索的分片数，因为初步检查确定分片上没有文档可以匹配。这通常发生在搜索包含范围过滤器且分片上的所有值都在该范围之外时。|
| `failed` | 整数 | 未能运行搜索的分片数。未分配的分片既不计为成功也不计为失败，因此如果 `successful` 和 `failed` 加起来小于 `total`，则某些分片未分配。|

下表列出了 `hits` 对象中的字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `total` | 对象 | 匹配文档的数量。包含计数的 `value` 字段和在计数精确时为 `eq` 或在计数为下限时为 `gte` 的 `relation` 字段。当 `track_total_hits` 为 `false` 时省略。|
| `max_score` | 浮点数 | 匹配文档中最高的 `_score`。当搜索不按 `_score` 排序时为 `null`。|
| `hits` | 对象数组 | 匹配的文档，按相关性或指定的排序顺序排序。|

下表列出了 `hits.hits` 数组中每个对象的字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `_index` | 字符串 | 包含文档的索引的名称。|
| `_id` | 字符串 | 文档 ID。此 ID 仅在返回的索引内是唯一的。|
| `_score` | 浮点数 | 文档的相关性分数。当搜索不按 `_score` 排序时为 `null`。|
| `_source` | 对象 | 索引时提供的原始 JSON 文档。要省略此字段或仅返回特定字段，请参阅[源过滤](#source-filtering)。|
| `fields` | 对象 | 由 `docvalue_fields` 或 `stored_fields` 检索的字段值。仅当请求指定这两个参数之一时返回。|
| `sort` | 数组 | 文档的排序值。仅当请求体包含 `sort` 数组时返回。将最后一个命中的值作为 `search_after` 传递以检索下一页结果。|
| `highlight` | 对象 | 突出显示的片段，按字段名称键入。仅当请求体包含 `highlight` 对象时返回。|
| `matched_queries` | 字符串数组 | 文档匹配的命名查询的名称。仅当搜索使用 `_name` 参数时返回。|
| `inner_hits` | 对象 | 匹配的嵌套、子或父文档。仅当请求体包含 `inner_hits` 对象时返回。|
| `_explanation` | 对象 | OpenSearch 如何计算文档相关性分数的分解。仅当 `explain` 为 `true` 时返回。|
| `_shard` | 字符串 | 返回文档的分片。仅当 `explain` 为 `true` 时返回。|
| `_node` | 字符串 | 返回文档的节点。仅当 `explain` 为 `true` 时返回。|

## 源过滤

响应中的每个命中都包含一个 `_source` 对象，其中包含原始 JSON 文档。为每个命中返回完整文档会传输比大多数应用程序所需更多的数据。源过滤限制 OpenSearch 在 `_source` 中返回的字段。

下表列出了 `_source` 请求体参数的接受值。

| 值 | 描述 |
| :--- | :--- |
| `true` | 返回完整文档。这是默认值。|
| `false` | 从每个命中中省略 `_source` 对象。|
| 字符串 | 字段名称或通配符模式，例如 `details.*`。OpenSearch 仅返回匹配的字段。|
| 字符串数组 | 字段名称或通配符模式的列表，例如 `["name", "details.*"]`。|
| 对象 | 包含 `includes` 和 `excludes` 列表的对象。在两个列表中都匹配模式的字段不会返回，因为 `excludes` 优先。|

要在请求 URL 而不是请求体中过滤源，请使用 `_source`、`_source_includes` 和 `_source_excludes` 查询参数。

有关示例和限制，请参阅[使用源过滤]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#using-source-filtering)。

## 跟踪总命中数

准确计数匹配文档需要访问每个匹配，这对于匹配许多文档的查询来说很昂贵。`track_total_hits` 参数限制 OpenSearch 计数的匹配数。将其指定为查询参数或在请求体中。

默认情况下，OpenSearch 准确计数匹配，最多 `10000`。当有更多文档匹配时，`hits.total.value` 报告 `10000`，`hits.total.relation` 为 `gte`，表示查询至少匹配了那么多文档。

下表列出了 `track_total_hits` 的接受值。

| 值 | 描述 |
| :--- | :--- |
| `true` | 计数每个匹配的文档。`hits.total.relation` 始终为 `eq`。|
| `false` | 禁用命中计数。响应不包含 `hits.total` 对象。|
| 整数 | 准确计数匹配文档，最多指定的数量。当有更多文档匹配时，`hits.total.value` 报告阈值，`hits.total.relation` 为 `gte`。|

计数每个匹配会减慢匹配许多文档的搜索。一旦计数达到阈值，OpenSearch 可以跳过无法进入顶部结果的文档，这使得按相关性排序的搜索更快。仅当您的应用程序需要精确计数时才增加阈值，并在您根本不显示计数时将 `track_total_hits` 设置为 `false`。

`rest_total_hits_as_int` 查询参数需要精确计数。OpenSearch 拒绝将 `rest_total_hits_as_int` 设置为 `true` 并将 `track_total_hits` 设置为整数的请求。

### 示例：默认命中计数

以下示例搜索包含 10,500 个文档的 `logs` 索引，而不指定 `track_total_hits`：

```json
GET /logs/_search
{
  "size": 0,
  "query": {
    "match_all": {}
  }
}
```
{% include copy-curl.html %}

因为 `relation` 为 `gte`，索引至少包含 10,000 个匹配文档：

```json
{
  "hits": {
    "total": {
      "value": 10000,
      "relation": "gte"
    },
    "max_score": null,
    "hits": []
  }
}
```

### 示例：计数每个匹配的文档

要计数每个匹配，请将 `track_total_hits` 设置为 `true`：

```json
GET /logs/_search
{
  "size": 0,
  "track_total_hits": true,
  "query": {
    "match_all": {}
  }
}
```
{% include copy-curl.html %}

因为 `relation` 为 `eq`，`value` 是匹配文档的确切数量：

```json
{
  "hits": {
    "total": {
      "value": 10500,
      "relation": "eq"
    },
    "max_score": null,
    "hits": []
  }
}
```

### 示例：计数到自定义阈值

整数阈值在较少文档匹配时返回精确计数，否则返回下限。在 `logs` 索引中，35 个文档的 `level` 值为 `error`，其余文档的值为 `info`。以下请求计数 `error` 文档，阈值为 50：

```json
GET /logs/_search
{
  "size": 0,
  "track_total_hits": 50,
  "query": {
    "term": {
      "level": "error"
    }
  }
}
```
{% include copy-curl.html %}

少于 50 个文档匹配，因此计数是精确的：

```json
{
  "hits": {
    "total": {
      "value": 35,
      "relation": "eq"
    },
    "max_score": null,
    "hits": []
  }
}
```

如果您使用 `"level": "info"` 运行相同的请求，则有超过 50 个文档匹配。OpenSearch 在阈值处停止计数并返回下限：

```json
{
  "hits": {
    "total": {
      "value": 50,
      "relation": "gte"
    },
    "max_score": null,
    "hits": []
  }
}
```

### 示例：禁用命中计数

如果您的应用程序不显示匹配数，请将 `track_total_hits` 设置为 `false`：

```json
GET /logs/_search
{
  "size": 2,
  "_source": false,
  "track_total_hits": false,
  "query": {
    "term": {
      "level": "error"
    }
  }
}
```
{% include copy-curl.html %}

`hits` 对象包含匹配的文档但没有 `total` 对象：

```json
{
  "hits": {
    "max_score": 1.0,
    "hits": [
      {
        "_index": "logs",
        "_id": "1",
        "_score": 1.0
      },
      {
        "_index": "logs",
        "_id": "301",
        "_score": 1.0
      }
    ]
  }
}
```

## `ext` 对象
**引入版本 2.10**
{: .label .label-purple }

插件作者可以向搜索请求和搜索响应添加 `ext` 对象。`ext` 对象包含特定于插件的字段，允许插件在请求中传递其他参数或在响应中返回其他信息。

### 在搜索响应中使用 `ext`

插件可以向搜索响应添加 `ext` 对象以包含特定于插件的响应字段。例如，在对话式搜索中，检索增强生成 (RAG) 的结果是单个"命中"（答案）。插件作者可以将此答案作为 `ext` 对象的一部分包含在搜索响应中，使其与搜索命中分开。在以下示例响应中，RAG 结果位于 `ext.retrieval_augmented_generation.answer` 字段中：

```json
{
  "took": 3,
  "timed_out": false,
  "_shards": {
    "total": 3,
    "successful": 3,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 110,
      "relation": "eq"
    },
    "max_score": 0.55129033,
    "hits": [
      {
       "_index": "...",
        "_id": "...",
        "_score": 0.55129033,
        "_source": {
          "text": "...",
          "title": "..."
        }
      },
      {
      ...
      }
      ...
      {
      ...
      }
    ],
  }, // end of hits
  "ext": {
    "retrieval_augmented_generation": { // a search response processor
      "answer": "RAG answer"
    }
  }
}
```

### 在搜索请求中使用 `ext`

插件还可以在搜索请求中接受 `ext` 对象以提供特定于插件的参数。请求中 `ext` 对象的结构和内容取决于插件实现。有关请求 `ext` 对象中支持的特定字段，请查阅您的插件文档。

以下示例显示了包含 `ext` 对象的搜索请求。`ext` 中的确切字段取决于安装了哪些插件以及它们接受哪些参数：

```json
POST /my-index/_search
{
  "query": {
    "match": {
      "field": "value"
    }
  },
  "ext": {
    "my_plugin": {
      "custom_parameter": "value"
    }
  }
}
```

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:data/read/search`。
