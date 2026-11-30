---
layout: default
title: 工作负载参数
parent: 工作负载详解
nav_order: 60
---

# 工作负载参数

工作负载参数允许您自定义工作负载行为，而无需直接编辑工作负载文件。您可以通过在运行时传递参数来控制诸如批量大小、分片数、索引名称和搜索配置等设置。

OpenSearch 基准测试工作负载使用 [Jinja2](https://jinja.palletsprojects.com/) 模板。当您使用 `--workload-params` 标志传递参数时，OpenSearch 基准测试会在执行前将它们注入到工作负载 JSON 文件中。

例如，工作负载的 `index.json` 可能包含以下设置：

```json
{
  "settings": {
    "index.number_of_shards": {% raw %}{{ number_of_shards | default(1) }}{% endraw %},
    "index.number_of_replicas": {% raw %}{{ number_of_replicas | default(0) }}{% endraw %}
  }
}
```

当您使用 `--workload-params='{"number_of_shards": 3}'` 运行基准测试时，OpenSearch 基准测试会将 `{% raw %}{{ number_of_shards | default(1) }}{% endraw %}` 替换为 `3`。您不覆盖的参数使用其默认值。

## 传递参数

您可以通过以下方式传递参数。

### JSON 文件（推荐用于多个参数）

创建一个包含参数的 JSON 文件：

```json
{
  "number_of_shards": 3,
  "number_of_replicas": 1,
  "bulk_size": 5000,
  "target_index_name": "my_index"
}
```
{% include copy.html %}

然后按如下方式引用它：

```bash
opensearch-benchmark run --workload=geonames --workload-params=my-params.json
```
{% include copy.html %}

### 内联 JSON

直接在命令行上传递参数：

```bash
opensearch-benchmark run --workload=geonames --workload-params='{"number_of_shards": 3, "bulk_size": 5000}'
```
{% include copy.html %}

### 逗号分隔的键值对

使用以下格式传递键值对：

```bash
opensearch-benchmark run --workload=geonames --workload-params="number_of_shards:3,bulk_size:5000"
```
{% include copy.html %}

逗号分隔的格式仅支持字符串值。对于数字、布尔值或嵌套对象，请使用 JSON 文件或内联 JSON。
{: .note}

## 参数优先级

当在多个来源中定义相同的参数时，OpenSearch 基准测试按以下顺序应用它们（优先级最高的优先）：

1. **`--workload-params`**（CLI 标志）：覆盖所有其他值。
1. **工作负载模板默认值**：在工作负载 JSON 文件中的 `{% raw %}{{ var | default(value) }}{% endraw %}` 表达式中指定的默认值（例如 `{% raw %}{{ number_of_shards | default(1) }}{% endraw %}`）。
1. **未定义**：如果未指定默认值且未提供参数，OpenSearch 基准测试会引发模板渲染错误。

## 模板语法

本节介绍工作负载文件中使用的最常见模板模式。

### 带默认值的变量

使用 `default` 过滤器在未提供参数时指定回退值。例如，如果在 `--workload-params` 中未提供 `bulk_size`，则表达式将计算为 `5000`：

```json
{% raw %}{{ bulk_size | default(5000) }}{% endraw %}
```
{% include copy.html %}

### 布尔值

对布尔值使用 `tojson` 过滤器以确保正确的 JSON 输出。例如，以下表达式计算为 `false`（不带引号），而不是 `"false"`：

```json
{% raw %}{{ query_cache_enabled | default(false) | tojson }}{% endraw %}
```
{% include copy.html %}

### 字符串值

用引号包裹字符串变量：

```json
{% raw %}"{{ conflicts | default('random') }}"{% endraw %}
```
{% include copy.html %}

### 条件部分

使用 `{% raw %}{% if %}{% endraw %}` 块根据参数是否定义或参数值来包含或排除部分。

#### 仅在定义时包含字段

以下模板有条件地包含 `target-throughput` 字段。如果未使用 `--workload-params` 提供 `target_throughput`，则整个字段将从渲染输出中省略：

```json
{% raw %}{% if target_throughput is defined %}
"target-throughput": {{ target_throughput }},
{% endif %}{% endraw %}
```
{% include copy.html %}

<!-- vale off -->
#### If/else 用于替代值
<!-- vale on -->

使用 `{% raw %}{% else %}{% endraw %}` 提供回退。例如，如果在 `--workload-params` 中将 `use_zstd` 设置为 `true`，则渲染的输出会将 `source-file` 参数设置为 `documents.json.zst`。否则，它将 `source-file` 设置为 `documents.json.bz2`：

```json
{% raw %}{% if use_zstd %}
"source-file": "documents.json.zst",
{% else %}
"source-file": "documents.json.bz2",
{% endif %}{% endraw %}
```
{% include copy.html %}

#### 有条件地添加索引字段

此模式通常用于在 `vectorsearch` 工作负载模板中定义可选字段。`{% raw %}{%- endif %}{% endraw %}`（带破折号）修剪尾随空格和换行符，防止出现空行并避免无效的 JSON 格式（如尾随逗号或错位的结构）：

```json
"properties": {
  {% raw %}{% if id_field_name is defined and id_field_name != "_id" %}
  "{{ id_field_name }}": {
    "type": "keyword"
  },
  {%- endif %}{% endraw %}
  "embedding": {
    "type": "knn_vector",
    "dimension": {% raw %}{{ target_index_dimension }}{% endraw %}
  }
}
```
{% include copy.html %}

#### 基于版本的条件

一些工作负载根据 `distribution_version` 调整其行为，OpenSearch 基准测试根据目标集群自动设置该版本。此模式允许单个工作负载通过有条件地包含特定于版本的操作或设置来支持多个 OpenSearch 版本：

```json
{% raw %}{% if distribution_version is not defined %}
  {% set distribution_version = "2.11.0" %}
{% endif %}

{% if distribution_version.split('.') | map('int') | list >= "2.19.1".split('.') | map('int') | list %}
  {# 包含 2.19.1+ 中可用的功能 #}
{% endif %}{% endraw %}
```
{% include copy.html %}

#### For 循环

使用 `{% raw %}{% for %}{% endraw %}` 循环生成重复的结构：

```json
{% raw %}{% for i in range(1, 101) %}
{
  "name": "query-{{ i }}",
  "operation-type": "search",
  "body": { ... }
},
{% endfor %}{% endraw %}
```
{% include copy.html %}

### 整数转换

当参数必须是整数时，使用 `int` 过滤器：

```json
{% raw %}{{ target_index_dimension | default(768) | int }}{% endraw %}
```
{% include copy.html %}

### 包含外部文件

工作负载通常被组织成多个文件以提高可读性。`{% raw %}{{ benchmark.collect }}{% endraw %}` 助手在渲染时从多个 JSON 文件组成单个工作负载定义。

#### 导入助手

每个使用 `benchmark.collect` 的 `workload.json` 都必须在文件顶部导入它：

```json
{% raw %}{% import "benchmark.helpers" as benchmark with context %}{% endraw %}
```
{% include copy.html %}

`with context` 子句确保所有工作负载参数在包含的文件中可用。

#### 收集操作和测试程序

典型的 `workload.json` 将其操作和测试程序委托给单独的文件：

```json
{% raw %}{% import "benchmark.helpers" as benchmark with context %}{% endraw %}
{
  "version": 2,
  "description": "My workload",
  "indices": [ ... ],
  "corpora": [ ... ],
  "operations": [
    {% raw %}{{ benchmark.collect(parts="operations/*.json") }}{% endraw %}
  ],
  "test_procedures": [
    {% raw %}{{ benchmark.collect(parts="test_procedures/*.json") }}{% endraw %}
  ]
}
```
{% include copy.html %}

`parts` 参数接受 glob 模式。模式 `operations/*.json` 匹配 `operations/` 目录中的所有 JSON 文件，并包含其内容，用逗号分隔。这使主 `workload.json` 保持简洁，而操作和测试程序定义则在单独的文件中定义。

#### 从共享部分组合调度

测试程序可以重用常见的调度片段。例如，`vectorsearch` 工作负载在 `test_procedures/common/` 下有共享的调度：

```
test_procedures/
  common/
    index-only-schedule.json
    search-only-schedule.json
    force-merge-schedule.json
    vespa-search-only-schedule.json
  default.json
```
{% include copy.html %}

`default.json` 中的测试程序从这些部分组成其调度：

```json
{
  "name": "no-train-test",
  "default": true,
  "schedule": [
    {% raw %}{{ benchmark.collect(parts="common/index-only-schedule.json") }}{% endraw %},
    {% raw %}{{ benchmark.collect(parts="common/force-merge-schedule.json") }}{% endraw %},
    {% raw %}{{ benchmark.collect(parts="common/search-only-schedule.json") }}{% endraw %}
  ]
}
```
{% include copy.html %}

每个收集的文件都包含一个或多个调度条目。这些文件中的参数（如 `{% raw %}{{ target_index_name }}{% endraw %}`）从在命令行上传递的相同 `--workload-params` 中解析，因为 `with context` 导入会将所有参数传播到包含的文件。

#### 索引主体文件

索引定义中的 `body` 字段引用映射和设置的单独 JSON 文件：

```json
"indices": [
  {
    "name": "geonames",
    "body": "index.json"
  }
]
```
{% include copy.html %}

`index.json` 文件是一个 Jinja2 模板，就像任何其他工作负载文件一样，因此它可以使用参数：

```json
{
  "settings": {
    "index.number_of_shards": {% raw %}{{ number_of_shards | default(1) }}{% endraw %}
  },
  "mappings": { ... }
}
```
{% include copy.html %}

## 发现可用参数

要查看工作负载支持的参数，请使用 `info` 命令。此命令列出工作负载的测试程序及其可配置参数和默认值：

```bash
opensearch-benchmark info --workload=geonames
```
{% include copy.html %}

您还可以直接检查工作负载源。参数在工作负载 JSON 文件中显示为 `{% raw %}{{ variable_name | default(value) }}{% endraw %}`。主要工作负载文件如下：

- `workload.json` -- 顶级工作负载定义。
- `index.json` -- 索引设置和映射。
- `test_procedures/default.json` -- 测试程序调度。
- `_operations/default.json` -- 操作定义。

## 常见参数

以下参数由大多数官方工作负载支持。

| 参数 | 描述 | 默认值 |
|-----------|-------------|-----------------|
| `number_of_shards` | 创建的索引的主分片数。 | `1` |
| `number_of_replicas` | 创建的索引的副本数。 | `0` |
| `bulk_size` | 每个批量请求的文档数。 | `5000` 或 `10000` |
| `bulk_indexing_clients` | 并发批量索引客户端的数量。 | `8` |
| `ingest_percentage` | 要摄取的文档语料库的百分比。 | `100` |
| `target_throughput` | 每个客户端每秒的目标操作数。 | 无限制 |
| `search_clients` | 并发搜索客户端的数量。 | `1` |
| `cluster_health` | 继续之前所需的集群健康状态。 | `green` |
| `source_enabled` | 是否存储 `_source` 字段。 | `true` |

## 向量搜索工作负载参数

`vectorsearch` 工作负载支持用于向量搜索基准测试的其他参数。

| 参数 | 描述 | 默认值 |
|-----------|-------------|---------|
| `target_index_name` | 向量索引名称。 | `target_index` |
| `target_field_name` | 向量字段名称。| `target_field` |
| `target_index_dimension` | 向量维数。 | `768` |
| `target_index_space_type` | 距离度量。有效值为 `l2`、`innerproduct` 和 `cosinesimil`。 | 变化 |
| `target_index_body` | 索引设置文件的路径。 | `indices/faiss-index.json` |
| `target_index_bulk_size` | 每个批量请求的文档数。 | `500` |
| `target_index_bulk_index_data_set_format` | 语料库格式。有效值为 `hdf5` 和 `bigann`。 | `hdf5` |
| `target_index_bulk_index_data_set_corpus` | 语料库名称（例如 `cohere-1m`）。 | 变化 |
| `target_index_bulk_indexing_clients` | 并发索引客户端的数量。 | `10` |
| `target_index_max_num_segments` | 强制合并后的段数。 | `1` |
| `hnsw_ef_construction` | HNSW 图构建时探索因子。 | `256` |
| `hnsw_ef_search` | HNSW 搜索时探索因子。 | `256` |
| `query_k` | 要检索的最近邻的数量。 | `100` |
| `query_count` | 要运行的查询数。使用 `-1` 表示所有查询。 | `-1` |
| `query_data_set_format` | 查询向量格式。有效值为 `hdf5` 和 `bigann`。 | `hdf5` |
| `query_data_set_corpus` | 查询向量语料库名称。 | 变化 |
| `search_clients` | 并发搜索客户端的数量。 | `1` |
| `neighbors_data_set_corpus` | 用于召回评估的真实邻居语料库。| 变化 |
| `neighbors_data_set_format` | 邻居数据集格式。 | `hdf5` |

### 向量搜索参数文件示例

以下示例显示了 `vectorsearch` 工作负载的完整参数文件：

```json
{
  "target_index_name": "vector_1m",
  "target_field_name": "embedding",
  "target_index_body": "indices/faiss-index.json",
  "target_index_primary_shards": 1,
  "target_index_replica_shards": 0,
  "target_index_dimension": 768,
  "target_index_space_type": "innerproduct",
  "target_index_bulk_size": 500,
  "target_index_bulk_index_data_set_format": "hdf5",
  "target_index_bulk_index_data_set_corpus": "cohere-1m",
  "target_index_bulk_indexing_clients": 10,
  "target_index_max_num_segments": 1,
  "hnsw_ef_construction": 200,
  "hnsw_ef_search": 256,
  "query_k": 100,
  "query_data_set_format": "hdf5",
  "query_data_set_corpus": "cohere-1m",
  "query_count": 10000,
  "search_clients": 1,
  "neighbors_data_set_corpus": "cohere-1m",
  "neighbors_data_set_format": "hdf5"
}
```
{% include copy.html %}

要使用此参数文件，请将其保存为 `params.json` 并使用 `--workload-params` 标志运行基准测试：

```bash
opensearch-benchmark run \
  --pipeline=benchmark-only \
  --workload-path=/path/to/vectorsearch \
  --workload-params=params.json \
  --target-hosts=localhost:9200
```
{% include copy.html %}
