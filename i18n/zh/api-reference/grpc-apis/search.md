---
layout: default
title: Search (gRPC)
parent: gRPC APIs
nav_order: 10
---

# Search API (gRPC)
**3.0 版本引入**
{: .label .label-purple }


This is an experimental feature and is not recommended for use in a production environment。For updates on the progress of the feature or if you want to leave feedback, see the associated [GitHub issue](https://github.com/opensearch-project/OpenSearch/issues/16787)。
{: .warning}

gRPC Search API 通过 gRPC 使用 protocol buffers 提供了一个高性能的二进制接口来运行[查询]({{site.url}}{{site.baseurl}}/api-reference/search/)。它镜像了 HTTP Search API 的功能，同时受益于 protobuf 类型契约和 gRPC 传输。gRPC APIs 是低延迟、高吞吐量应用程序的理想选择。

## 前提条件

要提交 gRPC 请求，您必须在客户端拥有一套 protobufs。有关获取 protobufs 的方法，请参阅[使用 gRPC APIs]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/index/#how-to-use-grpc-apis)。

## gRPC 服务和方法

gRPC Document APIs 位于 [`SearchService`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/services/search_service.proto#L22) 中。

您可以通过调用 [`Search`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/services/search_service.proto#L23) gRPC 方法提交批量请求。该方法接受一个 `SearchService` 并返回一个 [`SearchRequest`](#searchrequest-字段) [`SearchResponse`](#searchresponse-字段)。

See [Supported Queries](#supported-queries) for supported search queries。Additional query types will be supported in future versions。
{: .note}

## 请求字段

The gRPC Search API supports the following request fields。

### SearchRequest 字段

The [`SearchRequest`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L20) message accepts the following fields。除了 fields are optional。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `index` | `repeated string` | A list of indexes to search。If not provided, defaults to all indexes。|
| `x_source` | [`SourceConfigParam`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1251) | Controls whether to return the full `_source`, no `_source`, or only specific fields from `_source` 指定为 response。|
| `x_source_excludes` | `repeated string` | Fields to exclude from `_source`。Ignored if `source` is `false`。|
| `x_source_includes` | `repeated string` | Fields to include in `_source`。Ignored if `source` is `false`。 |
| `allow_no_indices` | `bool` | Whether to ignore wildcards that match no indexes。Default is `true`。|
| `allow_partial_search_results` | `bool` | Whether to return partial results upon an error or timeout。Default is `true`。|
| `analyze_wildcard` | `bool` | Whether to analyze wildcard/prefix queries。Default is `false`。 |
| `batched_reduce_size` | `int32` | 该number of shards to reduce on a node。Default is `512`。 |
| `cancel_after_time_interval` | `string` | 该time after which the request will be canceled。Default is `-1`。|
| `ccs_minimize_roundtrips` | `bool` | Whether to minimize round trips between the node and remote clusters。Default is `true`。 |
| `default_operator` | [`Operator`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3646) | 该default operator for query strings。Valid values are `AND` or `OR`。Default is `OR`。 |
| `df` | `string` | 该default field for query strings without field prefixes。 |
| `docvalue_fields` | `repeated string` | 该fields to return 中将 doc values。|
| `expand_wildcards` | `repeated` [`ExpandWildcard`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3567) | 该type of index that wildcard expressions can match。Valid values are `all` (match any index), `open` (match open, non-hidden indexes), `closed` (match closed, non-hidden indexes), `hidden` (match hidden indexes), and `none` (deny wildcard expressions)。Default is `open`。|
| `ignore_throttled` | `bool` | Whether to ignore frozen indexes when resolving aliases。Default is `true`。|
| `ignore_unavailable` | `bool` | Whether to ignore unavailable indexes or shards。Default is `false`。|
| `max_concurrent_shard_requests` | `int32` | 该number of concurrent shard requests per node。Default is `5`。|
| `phase_took` | `bool` | Whether to return phase-level `took` values。Default is `false`。|
| `pre_filter_shard_size` | `int32` | 该threshold at which to trigger prefiltering by shard size。Default is `128`。|
| `preference` | `string` | 该shard or node preferences for query execution。|
| `q` | `string` | 该query string in [Lucene syntax]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/#query-string-syntax)。|
| `request_cache` | `bool` | Whether to use the request cache。Defaults to the index's settings。|
| `total_hits_as_int` | `bool` | Whether to return the number of total hits 中将 an integer。Default is `false`。|
| `routing` | `repeated string` | 该routing values used to direct requests to specific shards。|
| `scroll` | `string` | 该amount of time to keep the search context alive for scrolling。|
| `search_type` | [`SearchType`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3576) | 该method for calculating relevance scores。Valid values are `QUERY_THEN_FETCH` and `DFS_QUERY_THEN_FETCH`。Default is `QUERY_THEN_FETCH`。|
| `suggest_field` | `string` | 该field on which to base suggestions。|
| `suggest_mode` | [`SuggestMode`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3582) | 该suggestion mode (for example, `always`, `missing`, `popular`)。|
| `suggest_size` | `int32` | 该number of suggestions to return。|
| `suggest_text` | `string` | 该input text for generating suggestions。|
| `typed_keys` | `bool` | Whether to include type information in aggregation and suggestion keys。Default is `true`。|
| `search_request_body` | [`SearchRequestBody`](#searchrequestbody-fields) | 该main search request payload, including the query and filters。|
| `global_params` | [`GlobalParams`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1150) | Global parameters for the request。可选。|

### SearchRequestBody 字段

The [`SearchRequestBody`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L123) message accepts the following fields。除了 fields are optional。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `collapse` | [`FieldCollapse`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1974) | Groups the results by a field。Returns only the top document per group。|
| `explain` | `bool` | Returns scoring explanations for matched documents。|
| `ext` | [`ObjectMap`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3890) | Plugin-specific metadata, for example, for extensions like RAG。|
| `from` | `int32` | 该starting index for paginated results。Default is `0`。|
| `highlight` | [`Highlight`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1728) | Highlights matched terms 指定为 result snippets。|
| `track_total_hits` | [`TrackHits`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L252) | Whether to return the total hit count。|
| `indices_boost` | `map<string, float>` | **Deprecated。** Use `indices_boost_2` instead。|
| `docvalue_fields` | `repeated` [`FieldAndFormat`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1965) | 该fields to return in their `doc_values` form。You can include a format for the returned values (for example, a date format)。For `knn_vector` fields, supported formats are `binary` (default, Base64-encoded) and `array` (JSON numeric arrays)。For more information, see [Retrieving vector fields using `docvalue_fields`]({{site.url}}{{site.baseurl}}/search-plugins/searching-data/retrieve-specific-fields/#retrieving-vector-fields-using-docvalue_fields)。|
| `min_score` | `float` | 该minimum score required in order for a document to be included 指定为 results。|
| `post_filter` | [`QueryContainer`](#querycontainer-fields) | Filters hits after aggregations are applied。|
| `profile` | `bool` | Enables profiling to analyze query performance。|
| `search_pipeline` | `string` | 该name of the search pipeline to apply。|
| `verbose_pipeline` | `bool` | Enables verbose logging 指定为 search pipeline。|
| `query` | [`QueryContainer`](#querycontainer-fields) | 该query domain-specific language (DSL) for the search。|
| `rescore` | `repeated` [`Rescore`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L504) | Reranks the top N hits to improve precision。|
| `script_fields` | `map<string, `[`ScriptField`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1677)`>` | Custom fields whose values are computed by scripts。|
| `search_after` | `repeated` [`FieldValue`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2637) | Cursor-based pagination using values from the previous page。|
| `size` | `int32` | 该number of results to return。Default is `10`。|
| `slice` | [`SlicedScroll`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L513) | Splits scroll context into slices for parallel processing。|
| `sort` | `repeated` [`SortCombinations`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1693) | 该sorting rules (for example, by field, score, or custom order)。|
| `x_source` | [`SourceConfig`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1267) | Controls whether to return the full `_source`, no `_source`, or only specific fields from `_source` 指定为 response。|
| `fields` | `repeated` [`FieldAndFormat`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1965) | Additional fields to return, with formatting options。|
| `terminate_after` | `int32` | 该maximum number of matching documents (hits) to process before early termination。Default is `0`。|
| `timeout` | `string` | 该maximum amount of time to wait for query execution。|
| `track_scores` | `bool` | Whether to return document scores 指定为 results。|
| `include_named_queries_score` | `bool` | Whether to include scores for named queries。|
| `version` | `bool` | Whether to include the document version 指定为 response。|
| `seq_no_primary_term` | `bool` | Whether to include the sequence number and primary term for each hit。|
| `stored_fields` | `repeated string` | 该stored fields to return (excludes `_source` unless re-enabled)。|
| `pit` | [`PointInTimeReference`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L612) | 该Point in Time reference used to search a fixed snapshot。|
| `stats` | `repeated string` | 该tagging or logging fields to associate with the request。|
| `derived` | `map<string, `[`DerivedField`](#derivedfield-fields)`>` | Dynamically computed fields returned 指定为 response。|
| `indices_boost_2` | `repeated` [`FloatMap`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3004) | 该current protobuf representation for per-index boost multipliers。响应中的每个 entry contains an index-to-boost mapping。|
| `aggregations` | `map<string, `[`AggregationContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3026)`>` | Aggregations to compute 中将 part of the search request。|

### DerivedField 字段

The [`DerivedField`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L228) message is used for dynamically computed fields that are calculated during search execution中的单个文档级操作。它接受以下字段。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `name` | `string` | 该name of the derived field。必需。|
| `type` | `string` | 该data type of the derived field。必需。|
| `script` | [`Script`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1171) | 该script that computes the field value。必需。|
| `prefilter_field` | `string` | 该field to use for prefiltering to optimize script execution。可选。|
| `properties` | [`ObjectMap`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3890) | Additional properties for the derived field。可选。|
| `ignore_malformed` | `bool` | Whether to ignore malformed values during field computation。可选。|
| `format` | `string` | 该format to apply to the field value (for example, date formatting)。可选。|

### QueryContainer 字段

`QueryContainer` is the entry point for all supported query types。

在每个 `QueryContainer` 字段中提供。

Note that some query types are currently unsupported。See [Supported queries](#supported-queries) for the current list of implemented query types。
{: .note}

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `bool` | [`BoolQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2133) | A Boolean query that combines multiple clauses using `AND`, `OR`, or `NOT` logic。Must be the only field set。|
| `constant_score` | [`ConstantScoreQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2171) | Wraps a filter 并在ssigns a constant relevance score to all matching documents。Must be the only field set。|
| `function_score` | [`FunctionScoreQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2183) | Adjusts the scores of the results using custom functions。Must be the only field set。|
| `exists` | [`ExistsQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1986) | Matches documents that contain a specific field。Must be the only field set。|
| `fuzzy` | [`FuzzyQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2593) | Matches terms similar to the search term (fuzzy matching)。Must be the only field set。|
| `ids` | [`IdsQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2648) | Matches documents by `_id` values。Must be the only field set。|
| `prefix` | [`PrefixQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2309) | Matches terms with a specific prefix。Must be the only field set。|
| `range` | [`RangeQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2460) | Matches terms within a specified range。Must be the only field set。|
| `regexp` | [`RegexpQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2391) | Matches terms using regular expressions。Must be the only field set。|
| `term` | [`TermQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2421) | Matches exact terms (no analysis)。Must be the only field set。|
| `terms` | [`TermsQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1587) | Matches any document containing one or more specified terms in a field。Must be the only field set。|
| `terms_set` | [`TermsSetQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2370) | Matches documents containing a minimum number of exact terms in a field。Must be the only field set。|
| `wildcard` | [`WildcardQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1998) | Matches terms using a wildcard pattern。Must be the only field set。|
| `match` | [`MatchQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2082) | Performs a full-text match on text or exact-value fields。Must be the only field set。|
| `match_bool_prefix` | [`MatchBoolPrefixQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2668) | Matches full words and prefixes in a Boolean-style query。Must be the only field set。|
| `match_phrase` | [`MatchPhraseQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2746) | Matches an exact phrase in order。Must be the only field set。|
| `match_phrase_prefix` | [`MatchPhrasePrefixQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2719) | Matches a phrase in which the last term is treated 中将 a prefix。Must be the only field set。|
| `multi_match` | [`MultiMatchQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2770) | Searches multiple fields using a single query string。Must be the only field set。|
| `knn` | [`KnnQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2023) | A k-NN query across vector fields。Must be the only field set。|
| `match_all` | [`Match除了Query`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2659) | Matches all documents 指定为 index。Must be the only field set。|
| `match_none` | [`MatchNoneQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2710) | Matches no documents。Must be the only field set。|
| `nested` | [`NestedQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1602) | Wraps a query targeting nested fields。Must be the only field set。|
| `geo_distance` | [`GeoDistanceQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1560) | Returns documents containing geopoints within a specified distance from a provided geopoint。Must be the only field set。|
| `geo_bounding_box` | [`GeoBoundingBoxQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1483) | Returns documents containing geopoints within a specified bounding box。Must be the only field set。|
| `script` | [`ScriptQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1471) | Filters documents based on a custom condition written in Painless scripting language。Must be the only field set。|
| `hybrid` | [`HybridQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1453) | Combines relevance scores from multiple queries into one score。Must be the only field set。|

## 支持的查询

The gRPC Search API supports the following query types：
* Term-level： `exists`, `fuzzy`, `ids`, `prefix`, `range`, `regexp`, `term`, `terms`, `terms_set`, `wildcard`
* Full-text： `match`, `match_bool_prefix`, `match_phrase`, `match_phrase_prefix`, `multi_match`
* Match all： `match_all`, `match_none`
* Compound queries： `bool`, `constant_score`, `function_score`, `hybrid`
* Geographic： `geo_bounding_box`, `geo_distance`
* Joining queries： `nested`
* Specialized queries： `knn`, `script`

For more information about these query types, see [Query DSL]({{site.url}}{{site.baseurl}}/query-dsl/)。

### Term-level query fields

The following sections describe the fields for each term-level query 字段中提供。

#### ExistsQuery 字段

The [`ExistsQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1986) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The name of the field to search。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|

#### FuzzyQuery 字段

The [`FuzzyQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2593) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The field against which to run a search query。|
| `value` | [`FieldValue`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2637) | 必需。The term to search for 指定为 specified field。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `max_expansions` | `optional int32` | 该maximum number of terms to which the query can expand。Default is `50`。|
| `prefix_length` | `optional int32` | 该number of leading characters that are not considered in fuzziness。Default is `0`。|
| `rewrite_deprecated` | `optional` [`MultiTermQueryRewrite`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3652) | **Deprecated。** Use `rewrite` instead。|
| `transpositions` | `optional bool` | Specifies whether to allow transpositions of two adjacent characters 中将 edits。Default is `true`。|
| `fuzziness` | `optional` [`Fuzziness`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2626) | 该number of character edits (insert, delete, or substitute) that it takes to change one word to another when determining whether a term matched a value。|
| `rewrite` | `optional string` | Determines how OpenSearch rewrites the query。See [Rewrite parameter values](#rewrite-parameter-values)。Default is `constant_score`。|

#### IdsQuery 字段

The [`IdsQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2648) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `values` | `repeated string` | 该document IDs to search for。|

#### PrefixQuery 字段

The [`PrefixQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2309) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The field against which to run a search query。|
| `value` | `string` | 必需。The term to search for 指定为 specified field。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `rewrite_deprecated` | `optional` [`MultiTermQueryRewrite`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3652) | **Deprecated。** Use `rewrite` instead。|
| `case_insensitive` | `optional bool` | 除了ows ASCII case-insensitive matching。Default is `false`。|
| `rewrite` | `optional string` | Determines how OpenSearch rewrites the query。See [Rewrite parameter values](#rewrite-parameter-values)。Default is `constant_score`。|

#### RangeQuery 字段

The [`RangeQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2460) message is a `oneof` type that can contain either a [`NumberRangeQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2469) or a [`DateRangeQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2530)。

##### NumberRangeQuery 字段

The `NumberRangeQuery` message accepts the following fields。

he `NumberRangeQuery` message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The field against which to run a search query。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `relation` | `optional` [`RangeRelation`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3589) | Indicates how the range query matches values for range fields。|
| `gt` | `optional double` | Greater than。|
| `gte` | `optional double` | Greater than or equal to。|
| `lt` | `optional double` | Less than。|
| `lte` | `optional double` | Less than or equal to。|
| `from` | `optional` [`NumberRangeQuery除了OfFrom`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2508) | 该starting value for the range。|
| `to` | `optional` [`NumberRangeQuery除了OfTo`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2519) | 该ending value for the range。|
| `include_lower` | `optional bool` | Whether to include the lower bound。|
| `include_upper` | `optional bool` | Whether to include the upper bound。|

##### DateRangeQuery 字段

 The `DateRangeQuery` message accepts the following fields。

The `DateRangeQuery` message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The field against which to run a search query。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `relation` | `optional` [`RangeRelation`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3589) | Indicates how the range query matches values for range fields。|
| `gt` | `optional string` | Greater than。|
| `gte` | `optional string` | Greater than or equal to。|
| `lt` | `optional string` | Less than。|
| `lte` | `optional string` | Less than or equal to。|
| `from` | `optional` [`DateRangeQuery除了OfFrom`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2575) | 该starting value for the range。|
| `to` | `optional` [`DateRangeQuery除了OfTo`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2584) | 该ending value for the range。|
| `format` | `optional string` | 该date format pattern。|
| `time_zone` | `optional string` | 该time zone identifier。|
| `include_lower` | `optional bool` | Whether to include the lower bound。|
| `include_upper` | `optional bool` | Whether to include the upper bound。|

#### RegexpQuery 字段

The [`RegexpQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2391) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The field against which to run a search query。|
| `value` | `string` | 必需。A regular expression for terms to search for 指定为 provided field。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `case_insensitive` | `optional bool` | 除了ows case-insensitive matching of the regular expression。Default is `false`。|
| `flags` | `optional string` | Enables optional operators for the regular expression。|
| `max_determinized_states` | `optional int32` | 该maximum number of automaton states the query requires。Default is `10000`。|
| `rewrite_deprecated` | `optional` [`MultiTermQueryRewrite`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3652) | **Deprecated。** Use `rewrite` instead。|
| `rewrite` | `optional string` | Determines how OpenSearch rewrites and scores multi-term queries。See [Rewrite parameter values](#rewrite-parameter-values)。Default is `constant_score`。|

#### TermQuery 字段

The [`TermQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2421) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The field against which to run a search query。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `value` | [`FieldValue`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2637) | 必需。The term to search for 指定为 provided field。Must exactly match the field value。|
| `case_insensitive` | `optional bool` | 除了ows ASCII case-insensitive matching。Default is `false`。|

#### TermsQuery 字段

The [`TermsQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1587) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `value_type` | `optional` [`TermsQueryValueType`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3612) | 该types of values used for filtering。Valid values are `default` and `bitmap`。Default is `default`。|
| `terms` | `map<string, `[`TermsQueryField`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2333)`>` | A map of field names to term values or term lookups。|

#### TermsQueryField 字段

The [`TermsQueryField`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2333) message accepts one of the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `value` | [`FieldValueArray`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2365) | An explicit list of term values to match。|
| `lookup` | [`TermsLookup`](#termslookup-fields) | Fetches the term values from another document。|

#### TermsLookup 字段

The [`TermsLookup`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2342) message accepts the following fields。Set either `id_2` or `query` to identify the lookup document。If neither is set, the deprecated `id` field is used。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `index` | `string` | 该name of the index from which to fetch the terms。|
| `path` | `string` | 该path to the field 指定为 lookup document that contains the term values。|
| `id_2` | `string` | 该ID of the document from which to fetch the terms。|
| `query` | [`QueryContainer`](#querycontainer-fields) | A query that selects the document or documents from which to fetch the terms。|
| `routing` | `optional string` | 该routing value used to locate the lookup document。|
| `store` | `optional bool` | Whether to read the term values from the stored field instead of `_source`。|
| `id` | `string` | **Deprecated。** Use `id_2` instead。The ID of the document from which to fetch the terms。|

#### TermsSetQuery 字段

The [`TermsSetQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2370) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The field against which to run a search query。|
| `terms` | `repeated string` | 必需。The array of terms to search for 指定为 specified field。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `minimum_should_match_field` | `optional string` | 该name of the numeric field that specifies the number of matching terms required。|
| `minimum_should_match_script` | `optional` [`Script`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1171) | A script that returns the number of matching terms required。|

#### WildcardQuery 字段

The [`WildcardQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1998) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The field against which to run a search query。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `case_insensitive` | `optional bool` | 除了ows case-insensitive matching。Default is `false`。|
| `rewrite_deprecated` | `optional` [`MultiTermQueryRewrite`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3652) | **Deprecated。** Use `rewrite` instead。|
| `value` | `optional string` | A wildcard pattern used for matching terms 指定为 specified field。Required when `wildcard` is not set。|
| `wildcard` | `optional string` | A wildcard pattern used for matching terms 指定为 specified field。Required when `value` is not set。|
| `rewrite` | `optional string` | Determines how OpenSearch rewrites the query。See [Rewrite parameter values](#rewrite-parameter-values)。Default is `constant_score`。|

### Full-text query fields

The following sections describe the fields for each full-text query 字段中提供。

The following sections describe the fields for each full-text query 字段中提供。

#### MatchQuery 字段

The [`MatchQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2082) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The field against which to run a search query。|
| `query` | [`FieldValue`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2637) | 必需。The query string to use for search。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `analyzer` | `optional string` | 该analyzer used to tokenize the query string text。|
| `auto_generate_synonyms_phrase_query` | `optional bool` | Specifies whether to create a match phrase query automatically for multi-term synonyms。|
| `fuzziness` | `optional` [`Fuzziness`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2626) | 该number of character edits (insertions, deletions, substitutions, or transpositions) that it takes to change one word to another when determining whether a term matched a value。|
| `fuzzy_rewrite_deprecated` | `optional` [`MultiTermQueryRewrite`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3652) | **Deprecated。** Use `fuzzy_rewrite` instead。|
| `fuzzy_transpositions` | `optional bool` | Adds swaps of adjacent characters to the fuzziness operations。Default is `true`。|
| `lenient` | `optional bool` | Ignores data type mismatches between the query and the document field。Default is `false`。|
| `max_expansions` | `optional int32` | 该maximum number of terms to which the query can expand。Default is `50`。|
| `minimum_should_match` | `optional` [`MinimumShouldMatch`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2160) | 该number of terms that need to match for the document to be considered a match。|
| `operator` | `optional` [`Operator`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3646) | Whether all terms need to match (`AND`) or only one term needs to match (`OR`)。Default is `OR`。|
| `prefix_length` | `optional int32` | 该number of leading characters that are not considered in fuzziness。Default is `0`。|
| `zero_terms_query` | `optional` [`ZeroTermsQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3606) | Specifies whether to match no documents (`none`) or all documents (`all`) when the analyzer removes all terms。Default is `none`。|
| `fuzzy_rewrite` | `optional string` | Determines how OpenSearch rewrites the query。See [Rewrite parameter values](#rewrite-parameter-values)。Default is `constant_score`。|

#### MatchBoolPrefixQuery 字段

The [`MatchBoolPrefixQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2668) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The field against which to run a search query。|
| `query` | `string` | 必需。The terms to search for 指定为 provided field。The last term is used in a prefix query。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `analyzer` | `optional string` | 该analyzer used to tokenize the query string text。|
| `fuzziness` | `optional` [`Fuzziness`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2626) | 该number of character edits (insertions, deletions, substitutions, or transpositions) that it takes to change one word to another when determining whether a term matched a value。|
| `fuzzy_rewrite_deprecated` | `optional` [`MultiTermQueryRewrite`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3652) | **Deprecated。** Use `fuzzy_rewrite` instead。|
| `fuzzy_transpositions` | `optional bool` | Adds swaps of adjacent characters to the fuzziness operations。Default is `true`。|
| `max_expansions` | `optional int32` | 该maximum number of terms to which the query can expand。Default is `50`。|
| `minimum_should_match` | `optional` [`MinimumShouldMatch`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2160) | 该number of terms that need to match for the document to be considered a match。|
| `operator` | `optional` [`Operator`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3646) | Whether all terms need to match (`AND`) or only one term needs to match (`OR`)。Default is `OR`。|
| `prefix_length` | `optional int32` | 该number of leading characters that are not considered in fuzziness。Default is `0`。|
| `fuzzy_rewrite` | `optional string` | Determines how OpenSearch rewrites the query。See [Rewrite parameter values](#rewrite-parameter-values)。Default is `constant_score`。|

#### MatchPhraseQuery 字段

The [`MatchPhraseQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2746) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The field against which to run a search query。|
| `query` | `string` | 必需。The query string to use for search。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `analyzer` | `optional string` | 该analyzer used to tokenize the query string text。|
| `slop` | `optional int32` | 该number of other words permitted between words 指定为 query phrase。Default is `0` (exact match)。|
| `zero_terms_query` | `optional` [`ZeroTermsQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3606) | Specifies whether to match no documents (`none`) or all documents (`all`) when the analyzer removes all terms。Default is `none`。|

#### MatchPhrasePrefixQuery 字段

The [`MatchPhrasePrefixQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2719) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `field` | `string` | 必需。The field against which to run a search query。|
| `query` | `string` | 必需。The query string to use for search。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `analyzer` | `optional string` | 该analyzer used to tokenize the query string text。|
| `max_expansions` | `optional int32` | 该maximum number of terms to which the query can expand。Default is `50`。|
| `slop` | `optional int32` | 该number of other words permitted between words 指定为 query phrase。Default is `0` (exact match)。|
| `zero_terms_query` | `optional` [`ZeroTermsQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3606) | Specifies whether to match no documents (`none`) or all documents (`all`) when the analyzer removes all terms。Default is `none`。|

#### MultiMatchQuery 字段

The [`MultiMatchQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2770) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `query` | `string` | 必需。The query string to use for search。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `analyzer` | `optional string` | 该analyzer used to tokenize the query string text。|
| `auto_generate_synonyms_phrase_query` | `optional bool` | Specifies whether to create a match phrase query automatically for multi-term synonyms。Default is `true`。|
| `fields` | `repeated string` | 该list of fields in which to search。|
| `fuzzy_rewrite_deprecated` | `optional` [`MultiTermQueryRewrite`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3652) | **Deprecated。** Use `fuzzy_rewrite` instead。|
| `fuzziness` | `optional` [`Fuzziness`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2626) | 该number of character edits (insertions, deletions, substitutions, or transpositions) that it takes to change one word to another when determining whether a term matched a value。|
| `fuzzy_transpositions` | `optional bool` | Adds swaps of adjacent characters to the fuzziness operations。Default is `true`。|
| `lenient` | `optional bool` | Ignores data type mismatches between the query and the document field。Default is `false`。|
| `max_expansions` | `optional int32` | 该maximum number of terms to which the query can expand。Default is `50`。|
| `minimum_should_match` | `optional` [`MinimumShouldMatch`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2160) | 该number of terms that need to match for the document to be considered a match。|
| `operator` | `optional` [`Operator`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3646) | Whether all terms need to match (`AND`) or only one term needs to match (`OR`)。Default is `OR`。|
| `prefix_length` | `optional int32` | 该number of leading characters that are not considered in fuzziness。Default is `0`。|
| `slop` | `optional int32` | 该number of other words permitted between words 指定为 query phrase。Supported for `phrase` and `phrase_prefix` query types。|
| `tie_breaker` | `optional float` | A factor between `0` and `1.0` used to assign more weight to documents matching multiple query clauses。|
| `type` | `optional` [`TextQueryType`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3596) | 该multi-match query type。Valid values are `best_fields`, `most_fields`, `cross_fields`, `phrase`, `phrase_prefix`, `bool_prefix`。Default is `best_fields`。|
| `zero_terms_query` | `optional` [`ZeroTermsQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3606) | Specifies whether to match no documents (`none`) or all documents (`all`) when the analyzer removes all terms。Default is `none`。|
| `fuzzy_rewrite` | `optional string` | Determines how OpenSearch rewrites the query。See [Rewrite parameter values](#rewrite-parameter-values)。Default is `constant_score`。|

#### Match除了Query 字段

The [`Match除了Query`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2659) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|

#### MatchNoneQuery 字段

The [`MatchNoneQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2710) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|

### Compound query fields

The following sections describe the fields for each compound query 字段中提供。

The following sections describe the fields for each compound query 字段中提供。

#### BoolQuery 字段

The [`BoolQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2133) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `filter` | `repeated` [`QueryContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2142) | 该clause (query) that must appear in matching documents。The query score is ignored。|
| `minimum_should_match` | `optional` [`MinimumShouldMatch`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2145) | 该minimum number of `should` clauses that must match。|
| `must` | `repeated` [`QueryContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2148) | 该clause (query) must appear in matching documents and contributes to the score。|
| `must_not` | `repeated` [`QueryContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2151) | 该clause (query) that must not appear in matching documents。A score of `0` is returned for all documents。|
| `should` | `repeated` [`QueryContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2154) | 该clause (query) that should appear 指定为 matching document。|
| `adjust_pure_negative` | `optional bool` | Ensures correct behavior when a query contains only `must_not` clauses。Default is `true`。|

#### ConstantScoreQuery 字段

The [`ConstantScoreQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2171) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `filter` | [`QueryContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1368) | 必需。The filter query that a document must match to be returned 指定为 results。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|

#### FunctionScoreQuery 字段

The [`FunctionScoreQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2183) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `boost_mode` | `optional` [`FunctionBoostMode`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3626) | Determines how the computed function score is combined with the query score。|
| `functions` | `repeated` [`FunctionScoreContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2210) | 该score functions。响应中的每个 entry may set `filter`, `weight`, and one of `exp`, `gauss`, `linear`, `field_value_factor`, `random_score`, or `script_score`。|
| `max_boost` | `optional float` | 该maximum boost value that a function can apply to a document score。|
| `min_score` | `optional float` | Excludes documents with a score below this threshold from the results。|
| `query` | `optional` [`QueryContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1368) | 该query used to select documents before applying score functions。|
| `score_mode` | `optional` [`FunctionScoreMode`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3636) | Determines how scores from multiple functions are combined into a single score。|

For more information, see [Function score query]({{site.url}}{{site.baseurl}}/query-dsl/compound/function-score/)。

### Joining query fields

The following sections describe the fields for each joining query 字段中提供。

The following sections describe the fields for each joining query 字段中提供。

#### NestedQuery 字段

The [`NestedQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1602) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `path` | `string` | 必需。The path to a field or an array of paths to fields in which to search。|
| `query` | [`QueryContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1368) | 必需。The query to run on the nested objects within the specified path。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `ignore_unmapped` | `optional bool` | Set to `true` to ignore an unmapped field and not match any documents。Default is `false`。|
| `inner_hits` | `optional` [`InnerHits`](#innerhits-fields) | If provided, returns the underlying hits that matched the query。|
| `score_mode` | `optional` [`ChildScoreMode`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3800) | Defines how scores of matching inner documents influence the parent document's score。|

### Geographic query fields

The following sections describe the fields for each geographic query 字段中提供。

The following sections describe the fields for each geographic query 字段中提供。

#### GeoBoundingBoxQuery 字段

A geo-bounding box query returns documents whose geopoints are within the bounding box specified 指定为 query。The [`GeoBoundingBoxQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1483) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `type` | `optional` [`GeoExecution`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3815) | 该execution type for the geographic query。|
| `validation_method` | `optional` [`GeoValidationMethod`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3662) | 该validation method。Valid values are `IGNORE_MALFORMED`, `COERCE`, and `STRICT`。Default is `STRICT`。|
| `ignore_unmapped` | `optional bool` | Specifies whether to ignore an unmapped field。Default is `false`。|
| `bounding_box` | `map<string, `[`GeoBounds`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1504)`>` | A map of field names to geobounds defining the bounding box。|

#### GeoDistanceQuery 字段

A geodistance query returns documents with geopoints that are within a specified distance from the provided geopoint。The [`GeoDistanceQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1560) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `distance` | `string` | 必需。The distance within which to match the points。This distance is the radius of a circle centered at the specified point。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `distance_type` | `optional` [`GeoDistanceType`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3750) | Specifies how to calculate the distance。Valid values are `arc` and `plane`。Default is `arc`。|
| `validation_method` | `optional` [`GeoValidationMethod`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3662) | 该validation method。Valid values are `IGNORE_MALFORMED`, `COERCE`, and `STRICT`。Default is `STRICT`。|
| `ignore_unmapped` | `optional bool` | Set to `true` to ignore an unmapped field and not match any documents。Default is `false`。|
| `unit` | `optional` [`DistanceUnit`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3787) | 该unit of distance measurement。|
| `location` | `map<string, `[`GeoLocation`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1214)`>` | A map of field names to `geolocations` specifying the center point。|

### Specialized query fields

The following sections describe the fields for each specialized query 字段中提供。

For `knn` query fields, see [k-NN (gRPC)]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/knn/)。

#### ScriptQuery 字段

A script query filters documents based on a custom condition written 指定为 Painless scripting language。For more information, see [Painless scripting language]({{site.url}}{{site.baseurl}}/scripting/painless/)。The [`ScriptQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1471) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `script` | [`Script`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1171) | 必需。The script to execute for filtering documents。|
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|

#### HybridQuery 字段

A hybrid query combines relevance scores from multiple queries into one score for a given document。The [`HybridQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1453) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `boost` | `optional float` | A floating-point number used to decrease or increase the relevance scores of the query。Default is `1.0`。|
| `x_name` | `optional string` | A query name for query tagging。|
| `queries` | `repeated` [`QueryContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1368) | An array of one or more query clauses that are used to match documents。A document must match at least one query clause in order to be returned 指定为 results。The documents' relevance scores from all query clauses are combined into one score by applying a search pipeline。The maximum number of query clauses is 5。|
| `pagination_depth` | `optional int32` | 该pagination depth for the hybrid query。|
| `filter` | `optional` [`QueryContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1368) | A filter to apply to all subqueries of the hybrid query。|

### AggregationContainer 字段

`AggregationContainer` defines the aggregation to run。Specify exactly one of the following fields in each `AggregationContainer` 字段中提供。

The gRPC Search API supports only the following aggregation types： `max`, `min`, and `terms`。
{: .note}

The [`AggregationContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3026) message wraps a single aggregation definition 并在ccepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `meta` | [`ObjectMap`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3890) | 可选 custom metadata attached to the aggregation。|
| `max` | [`MaxAggregation`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3101) | A [`max`]({{site.url}}{{site.baseurl}}/aggregations/metric/maximum/) metric aggregation。Must be the only aggregation type set。|
| `min` | [`MinAggregation`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3115) | A [`min`]({{site.url}}{{site.baseurl}}/aggregations/metric/minimum/) metric aggregation。Must be the only aggregation type set。|
| `terms_aggregation` | [`TermsAggregation`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3179) | A [`terms`]({{site.url}}{{site.baseurl}}/aggregations/bucket/terms/) bucket aggregation that groups documents by term values。Must be the only aggregation type set。|

### Common message values

The following sections describe the values used by common message types。

#### Fuzziness

The [`Fuzziness`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2626) message is a `oneof` type that accepts the following values。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `string` | `string` | `AUTO` generates an edit distance based on the length of the term。You can optionally provide `AUTO：[low],[high]`。|
| `int32` | `int32` | `0`, `1`, or `2`： The maximum allowed [Damerau–Levenshtein distance](https://en。wikipedia。org/wiki/Damerau%E2%80%93Levenshtein_distance)。For more information, see [Fuzziness]({{site.url}}{{site.baseurl}}/query-dsl/fuzziness/)。|

#### Rewrite parameter values

Multi-term queries like `wildcard`, `prefix`, `regexp`, `fuzzy`, and `range` expand internally into sets of terms。The `rewrite` and `fuzzy_rewrite` parameters control how these term expansions are executed and scored。

The rewrite parameter gives you control over how multi-term queries behave internally。

| Value | Scoring | Performance | Notes |
| ：---- | ：---- | ：---- | ：---- |
| `constant_score` | Same score for all matches | Best | Default mode, ideal for filters。|
| `scoring_boolean` | TF/IDF-based | Moderate | Full relevance scoring。|
| `constant_score_boolean` | Same score with Boolean structure | Moderate | Use with `must_not` or `minimum_should_match`。|
| `top_terms_<n>` | TF/IDF on top `<n>` terms | Efficient | Truncates expansion to top scoring terms。|
| `top_terms_boost_<n>` | Static boosts | Fast | Less accurate scoring。|
| `top_terms_blended_freqs_<n>` | Blended score | Balanced | Best scoring/efficiency trade-off。|

{: .note}

#### MinimumShouldMatch

The [`MinimumShouldMatch`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2160) message is a `oneof` type that accepts the following values。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `int32` | `int32` | An integer specifying the minimum number of terms that should match。|
| `string` | `string` | A string specifying a percentage or combination。See [Minimum should match]({{site.url}}{{site.baseurl}}/query-dsl/minimum-should-match/)。|

#### FieldValue

The [`FieldValue`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2637) message represents a field value 并在ccepts the following values。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `bool` | `optional bool` | A Boolean value。|
| `general_number` | `optional` [`GeneralNumber`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3915) | A numeric value。|
| `string` | `optional string` | A string value。|
| `null_value` | `optional` [`NullValue`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3925) | A null value。|

#### InnerHits 字段

The [`InnerHits`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1626) message accepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `name` | `optional string` | 该name to be used for the particular inner hit definition 指定为 response。|
| `size` | `optional int32` | 该maximum number of hits to return in `inner_hits`。|
| `from` | `optional int32` | 该starting document offset for an inner hit。|
| `collapse` | `optional` [`FieldCollapse`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1974) | Groups search results by a particular field value。|
| `docvalue_fields` | `repeated` [`FieldAndFormat`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1965) | 该fields that OpenSearch should return using their `doc_values`。|
| `explain` | `optional bool` | Whether to return details about how OpenSearch computed the document's score。Default is `false`。|
| `highlight` | `optional` [`Highlight`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1728) | Highlighting emphasizes the search term(s) 指定为 results。|
| `ignore_unmapped` | `optional bool` | Specifies how to treat an unmapped field。Default is `false`。|
| `script_fields` | `map<string, `[`ScriptField`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1677)`>` | Custom fields whose values are computed using scripts。|
| `seq_no_primary_term` | `optional bool` | Whether to return sequence number and primary term of the last operation of each document hit。|


除了 of the following examples show valid request payloads that can be sent to the `SearchService/Search` gRPC method。

### Match all query

A `match_all` query returns all documents 指定为 index。For example, the following request returns a maximum of 50 documents from the index：

```json
{
  "search_request_body": {
    "query": {
      "match_all": {}
    },
    "size": 50
  }
}
```
{% include copy。html %}

### Term query

A `term` query matches a single field with a specific term。For example, the following query searches for titles containing the word `Rush`：

```json
{
  "index": "my_index",
  "search_request_body": {
    "query": {
      "term": {
        "field": "title",
        "value": {
          "string_value": "Rush"
        },
        "case_insensitive": true
      }
    }
  }
}
```
{% include copy。html %}

### Terms query

A `terms` query matches documents in which a specific field contains any value from a list。For example, the following query searches for lines with the IDs `61809` and `61810`：

```json
{
  "search_request_body": {
    "query": {
      "terms": {
        "terms": {
          "line_id": {
            "value": {
              "field_value_array": [
                { "string": "61809" },
                { "string": "61810" }
              ]
            }
          }
        }
      }
    }
  }
}
```
{% include copy。html %}

### Terms query with a terms lookup

A `terms` query with a `terms` lookup is a specialized form of the `terms` query that allows you to fetch the terms for filtering from another document in your cluster rather than specifying them directly 指定为 query。The lookup document is identified by either `id_2` (a document ID) or `query` (a query that selects the source document or documents)。For example, the following request matches documents 指定为 `students` index whose `_id` matches one of the values 指定为 `enrolled` array of the `classes` document with the ID `class_1`：

```json
{
  "search_request_body": {
    "query": {
      "terms": {
        "terms": {
          "_id": {
            "lookup": {
              "index": "classes",
              "id_2": "class_1",
              "path": "enrolled"
            }
          }
        }
      }
    }
  }
}
```
{% include copy。html %}

To select the lookup document using a query rather than an ID, use the `query` field：

```json
{
  "search_request_body": {
    "query": {
      "terms": {
        "terms": {
          "_id": {
            "lookup": {
              "index": "classes",
              "path": "enrolled",
              "query": {
                "match_all": {}
              }
            }
          }
        }
      }
    }
  }
}
```
{% include copy。html %}

The deprecated `id` field is still honored for backward compatibility when neither `id_2` nor `query` is set：

```json
{
  "search_request_body": {
    "query": {
      "terms": {
        "terms": {
          "_id": {
            "lookup": {
              "index": "classes",
              "id": "class_1",
              "path": "enrolled"
            }
          }
        }
      }
    }
  }
}
```
{% include copy。html %}


### Match none query

A `match_none` query matches none of the documents：

```json
{
  "search_request_body": {
    "query": {
      "match_none": {}
    }
  }
}
```
{% include copy。html %}

## 响应字段

The gRPC Search API returns the following response fields。

### SearchResponse 字段

The following table lists the supported fields for the [`SearchResponse`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L262) 字段中提供。

The source documents are returned 中将 bytes。Use Base64 decoding to read the `_source` field 指定为 gRPC response。
{: .note}

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `took` | `int64` | 该amount of time taken to process the search request, in milliseconds。|
| `timed_out` | `bool` | Whether the search timed out。|
| `x_shards` | [`ShardStatistics`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1311) | 该shard-level success/failure/total metadata。|
| `phase_took` | [`PhaseTook`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L330) | 该phase-level `took` time values 指定为 response。|
| `hits` | [`HitsMetadata`](#hitsmetadata-fields) | 该main document results and metadata。|
| `processor_results` | `repeated` [`ProcessorExecutionDetail`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L306) | Processor execution details。|
| `x_clusters` | [`ClusterStatistics`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L471) | Information about the search on each cluster when searching remote clusters。|
| `fields` | [`ObjectMap`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3890) | **Deprecated。** Retrieved specific fields 指定为 search response。|
| `num_reduce_phases` | `int32` | 该number of times that the coordinating node aggregates results from batches of shard responses。|
| `profile` | [`Profile`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L483) | Profiling data for query execution (debugging/performance insights)。|
| `pit_id` | `string` | 该Point in Time ID。|
| `x_scroll_id` | `string` | 该identifier for the search and its search context。|
| `terminated_early` | `bool` | Whether the query was terminated early。|
| `aggregations` | `map<string, `[`Aggregate`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3009)`>` | Aggregation results returned with the search response。|

### Aggregate 字段

The [`Aggregate`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3009) message represents a single aggregation result 并在ccepts the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `dterms` | [`DoubleTermsAggregate`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3040) | A `terms` aggregation with double-valued bucket keys。|
| `lterms` | [`LongTermsAggregate`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3066) | A `terms` aggregation with signed-long bucket keys。|
| `max` | [`SingleMetricAggregateBase`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3129) | 该result of a `max` aggregation。|
| `min` | [`SingleMetricAggregateBase`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3129) | 该result of a `min` aggregation。|
| `sterms` | [`StringTermsAggregate`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3155) | A `terms` aggregation with string bucket keys。|
| `ulterms` | [`UnsignedLongTermsAggregate`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3268) | A `terms` aggregation with unsigned-long bucket keys。|
| `umterms` | [`UnmappedTermsAggregate`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3256) | A `terms` aggregation result for unmapped fields。|

### HitsMetadata 字段

The `HitsMetadata` object contains information about the search results, including the total number of matching documents 并在n array of individual document matches。It includes the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `total` | [`HitsMetadataTotal`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L351) | Metadata about the total number of matching documents (value \+ relation)。|
| `max_score` | [`HitsMetadataMaxScore`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L360) | 该highest relevance score of the returned hits (may be `null`)。|
| `hits` | `repeated` [`HitsMetadataHitsInner`](#hitsmetadatahitsinner-fields) | 该actual list of matched documents。响应中的每个 hit includes core fields like `index`, `id`, `score`, and `source`, along with additional optional fields。|

### HitsMetadataHitsInner 字段

响应中的每个 `HitsMetadataHitsInner` represents a single document matched by the query and contains the following fields。

| 字段 | Protobuf 类型 | 描述 |
| ：---- | ：---- | ：---- |
| `x_type` | `string` | 该document type。|
| `x_index` | `string` | 该name of the index containing the returned document。|
| `x_id` | `string` | 该unique ID for the document within the index。|
| `x_score` | [`HitXScore`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L395) | 该relevance score of the hit。|
| `x_explanation` | [`Explanation`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L826) | A text explanation of how the `_score` was calculated。|
| `fields` | [`ObjectMap`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3890) | 该document field values。|
| `highlight` | `map<string, `[`StringArray`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1262)`>` | 该highlighted fields and fragments per hit。|
| `inner_hits` | `map<string, `[`InnerHitsResult`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L389)`>` | 该matching nested documents from a different scope that contributed to the overall query result。|
| `matched_queries` | `repeated string` | **Deprecated。** A list of query names matching the document。|
| `x_nested` | [`NestedIdentity`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L838) | 该path to the inner nested object from which the hit originated。|
| `x_ignored` | `repeated string` | A list of ignored fields。|
| `ignored_field_values` | `map<string, `[`StringArray`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1262)`>` | Raw, unprocessed values from the document's original JSON。|
| `x_shard` | `string` | 该shard ID from which the hit was retrieved。|
| `x_node` | `string` | 该node ID from which the hit was retrieved。|
| `x_routing` | `string` | 该routing value used for custom shard routing。|
| `x_source` | `bytes` | 该Base64-encoded `_source` document。|
| `x_seq_no` | `int64` | 该sequence number (used for indexing history and versioning)。|
| `x_primary_term` | `int64` | 该primary term number (used for optimistic concurrency control)。|
| `x_version` | `int64` | 该document version number。|
| `sort` | `repeated` [`FieldValue`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2637) | 该sort values used for result sorting。|
| `meta_fields` | [`ObjectMap`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3890) | 该metadata values for the document。|
| `matched_queries_2` | [`HitMatchedQueries`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2851) | 该current protobuf representation of matched query names for the document。|

`source` is Base64 encoded and must be decoded to obtain the JSON document。
{: .note}

## 示例响应

```json
{
  "response_body": {
    "took": 64,
    "timed_out": false,
    "shards": {
      "successful": 1,
      "total": 1
    },
    "hits": {
      "total": {
        "total_hits": {
          "relation": "TOTAL_HITS_RELATION_EQ",
          "value": 1
        }
      },
      "hits": [
        {
          "index": "my_index",
          "id": "3",
          "score": {
            "float_value": 1.0
          },
          "source": "eyAidGl0bGUiOiAiUnVzaCIsICJ5ZWFyIjogMjAxM30=",
          "meta_fields": {}
        }
      ],
      "max_score": {
        "float_value": 1.0
      }
    }
  }
}
```
{% include copy。html %}

## Java gRPC 客户端示例

The following example shows a Java client-side program that submits an example search term query gRPC request and then prints the number of hits returned 指定为 search response：

```java
import org。opensearch.protobufs。*;
import io。grpc。ManagedChannel;
import io。grpc。ManagedChannelBuilder;

public class SearchClient {
    public static void main(String[] args) {
        ManagedChannel channel = ManagedChannelBuilder。forAddress("localhost", 9400)
           。usePlaintext()
           。build();

        SearchServiceGrpc。SearchServiceBlockingStub stub = SearchServiceGrpc。newBlockingStub(channel);

        // Create a term query
        TermQuery termQuery = TermQuery。newBuilder()
           。setField("director")
           。setValue(FieldValue。newBuilder()。setStringValue("Nolan")。build())
           。build();

        // Create query container
        QueryContainer queryContainer = QueryContainer。newBuilder()
           。setTerm(termQuery)
           。build();

        // Create search request body
        SearchRequestBody requestBody = SearchRequestBody。newBuilder()
           。setQuery(queryContainer)
           。setSize(5)
           。build();

        // Create search request
        SearchRequest request = SearchRequest。newBuilder()
           。addIndex("movies")
           。setSearchRequestBody(requestBody)
           。build();

        try {
            SearchResponse response = stub。search(request);

            // Handle the response
            System。out。println("Search took： " + response。getTook() + " ms");
            System。out。println("Timed out： " + response。getTimedOut());

            HitsMetadata hits = response。getHits();
            if (hits。hasTotal()) {
                System。out。println("Total hits： " + hits。getTotal()。getTotalHits()。getValue());
            }

            // Process individual hits
            for (HitsMetadataHitsInner hit ： hits。getHitsList()) {
                System。out。println("Hit ID： " + hit。getXId());
                System。out。println("Hit Index： " + hit。getXIndex());
                if (hit。hasXScore()) {
                    System。out。println("Score： " + hit。getXScore()。getDouble());
                }
            }
        } catch (io。grpc。StatusRuntimeException e) {
            System。err。println("gRPC search request failed with status： " + e。getStatus());
            System。err。println("Error message： " + e。getMessage());
        }

        channel。shutdown();
    }
}
```
{% include copy。html %}

## Python gRPC 客户端示例

The following example shows how to send the same request using a Python client application。

首先，使用 `opensearch-protobufs` 安装 `pip`：

```bash
pip install opensearch-protobufs==1。2。0
```
{% include copy。html %}

Use the following code to send the request：

```python
import grpc

from opensearch.protobufs。schemas import *
from opensearch.protobufs。services import SearchServiceStub


channel = grpc。insecure_channel(
    target="localhost：9400",
)

search_stub = SearchServiceStub(channel)

# Create a term query
term_query = TermQuery(
    field="field",
    value=FieldValue(string="value")
)
query_container = QueryContainer(term=term_query)

# Create a search request
request = SearchRequest(
    search_request_body=SearchRequestBody(query=query_container),
    index=["my-index"]
)

# Send request and handle response
try：
    response = search_stub。Search(request=request)
    if response。hits：
        print("Found {} hits"。format(response。hits。total))
        print(response。hits)
    elif response。timed_out or response。terminated_early：
        print("Request timed out or terminated early")
    elif response。x_shards。failed：
        print("Some shards failed to execute the search")
        print(response。x_shards。failures)
except grpc。RpcError 中将 e：
    if e。code() == StatusCode。UNAVAILABLE：
        print("Failed to reach server： {}"。format(e))
    elif e。code() == StatusCode。PERMISSION_DENIED：
        print("Permission denied： {}"。format(e))
    elif e。code() == StatusCode。INVALID_ARGUMENT：
        print("Invalid argument： {}"。format(e))
finally：
    channel。close()
```
