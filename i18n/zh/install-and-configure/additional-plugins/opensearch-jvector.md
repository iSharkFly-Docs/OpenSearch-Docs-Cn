---
layout: default
title: OpenSearch JVector 插件
parent: 附加插件
grand_parent: 管理 OpenSearch 插件
nav_order: 30
---

# OpenSearch JVector 插件
**3.5 版本引入**
{: .label .label-purple }

`opensearch-jvector` 插件为[向量搜索]({{site.url}}{{site.baseurl}}/vector-search/)提供 `jvector` 引擎。该引擎使用 [JVector](https://github.com/datastax/jvector) 库在纯 Java 中实现 DiskANN 风格的近似最近邻搜索，因此不需要本机库和 Java 本机接口（JNI）层。它支持最多 16,000 维的向量和包含数十亿文档的索引，您可以使用聚合和过滤子句优化搜索，就像使用内置引擎一样。

由于 `jvector` 引擎从磁盘读取的量化向量构建索引，因此随着数据集增长超过可用内存，内存使用量保持有界。该引擎还接受并发插入并增量合并段，因此避免了连续索引使用内置引擎导致的图重建。这些特性使其适用于推荐系统、图像和视频相似性搜索、语义文档搜索以及索引数百万到数十亿向量的欺诈检测管道。

该插件取代了 k-NN 插件，因此它还提供了 `lucene` 引擎，其工作方式与 k-NN 插件中的相同。`faiss` 和 `nmslib` 引擎不可用。

`opensearch-jvector` 插件不包含在任何 OpenSearch 发行版中，并且不能与 k-NN 插件一起运行。安装它需要删除 `opensearch-knn`。
{: .note}

## 功能

`jvector` 引擎提供以下功能：

- 由于该引擎是用纯 Java 编写的，不需要本机库或 JNI 层，因此部署和维护比内置引擎更简单。
- 索引完全是线程安全的，接受并发插入和更新，随着 CPU 核心数量的增加几乎线性扩展。摄取吞吐量不依赖于合并操作来实现并行性。
- 向量可以增量添加到现有索引中，避免了频繁更新所需的完整索引重建，特别是对于大型基于图的索引。
- 量化码本在合并期间增量优化。这提高了搜索准确性和召回率，而无需重新计算码本，并减少了计算开销。
- DiskANN 风格的量化与重新排序相结合，这使得对于大于可用内存的数据集保持高召回率，对于这些数据集，内存索引是不可行的。
- 乘积量化（PQ）使用单指令多数据（SIMD）优化和单独的码本，提供快速搜索和低内存使用。
- 高级量化技术，如非均匀向量量化（NVQ）和各向异性 PQ，比标准量化更准确地计算相似性，并使用更少的资源。

## 与 k-NN 插件的比较

下表比较了内置 k-NN 插件和 `opensearch-jvector` 插件。最后三行描述了 `jvector` 引擎；`lucene` 引擎与 k-NN 插件中的相同。

| 方面 | k-NN 插件 | JVector 插件 |
| :--- | :--- | :--- |
| 引擎 | `faiss`、`lucene` 和 `nmslib`（已弃用） | `jvector` 和 `lucene` |
| 方法 | `hnsw` 和 `ivf` | `jvector` 的 `disk_ann` 和 `lucene` 的 `hnsw` |
| 默认引擎 | `faiss` | `jvector` |
| 包含在发行版中 | 是 | 否 |
| 并发摄取 | 因引擎而异 | `jvector` 引擎接受并发插入 |
| 索引更新成本 | 段合并时重建图 | 合并是增量的，没有完整的图重建 |
| 内存使用 | 向量保存在内存中，除非您配置磁盘模式 | 向量被量化并从磁盘读取 |

有关 `jvector` 引擎支持的方法、参数和空间类型，请参阅 [JVector 引擎]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/knn-methods-engines/#jvector-engine)。

## 安装

删除 k-NN 插件会使使用 `faiss` 或 `nmslib` 引擎的索引不可读。在开始之前，确认集群中没有索引使用这两个引擎，或者在 k-NN 插件仍然安装时使用 `lucene` 引擎重新索引该数据。使用 `lucene` 引擎的索引在安装 `opensearch-jvector` 插件后仍然可搜索。
{: .warning}

在集群中的每个节点上重复以下步骤：

1. 在节点上停止 OpenSearch。
1. 删除神经搜索和 k-NN 插件。首先删除 `opensearch-neural-search`，因为它依赖于 `opensearch-knn`：

    ```bash
    bin/opensearch-plugin remove opensearch-neural-search
    bin/opensearch-plugin remove opensearch-knn
    ```
    {% include copy.html %}

1. 使用插件的 Maven 坐标从 Maven Central 安装 `opensearch-jvector` 插件：

    ```bash
    bin/opensearch-plugin install org.opensearch.plugin:opensearch-jvector-plugin:{{site.opensearch_version}}.0
    ```
    {% include copy.html %}

    通过 Maven 坐标安装需要直接连接到 Maven Central。如果节点通过代理或本地存储库连接，请改为从其 URL 安装插件：

    ```bash
    bin/opensearch-plugin install https://repo1.maven.org/maven2/org/opensearch/plugin/opensearch-jvector-plugin/{{site.opensearch_version}}.0/opensearch-jvector-plugin-{{site.opensearch_version}}.0.zip
    ```
    {% include copy.html %}

1. 在节点上启动 OpenSearch。

有关可用插件版本的完整列表，请参阅 Maven Central 中的 [`opensearch-jvector-plugin` 目录](https://repo1.maven.org/maven2/org/opensearch/plugin/opensearch-jvector-plugin/)。要跳过请求确认插件附加权限的提示，请将 `--batch` 选项添加到 `install` 命令。有关更多信息，请参阅[管理 OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/#installing-a-plugin-using-maven-coordinates)。

要确认插件已安装，请使用 [CAT Plugins API]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-plugins/)：

```json
GET _cat/plugins?v
```
{% include copy-curl.html %}

响应包含每个节点上的 `opensearch-jvector` 行。

## 支持的 OpenSearch 功能

该插件支持以下 OpenSearch 向量搜索功能。

| 功能 | 在插件版本中可用 |
| :--- | :--- |
| [乘积量化（PQ）]({{site.url}}{{site.baseurl}}/vector-search/optimizing-storage/knn-vector-quantization/) | 3.5.0 |
| [最大边际相关性（MMR）重新排序]({{site.url}}{{site.baseurl}}/vector-search/specialized-operations/vector-search-mmr/) | 3.6.0 |
| [派生源]({{site.url}}{{site.baseurl}}/mappings/metadata-fields/source/#derived-source) | 3.6.0 |

## 限制

该插件具有以下限制：

- 该插件不是任何 OpenSearch 发行版的一部分，因此您必须在每个节点上手动安装它。
- 该插件和 `opensearch-knn` 不能安装在同一个集群中。
- 上游 `opensearch-neural-search` 插件无法识别 `jvector` 引擎，因此神经和混合查询不可用。

## 相关文档

- [JVector 引擎]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/knn-methods-engines/#jvector-engine)
- [管理 OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/)
- [向量搜索]({{site.url}}{{site.baseurl}}/vector-search/)
- [使用 JVector 高效过滤器]({{site.url}}{{site.baseurl}}/vector-search/filter-search-knn/efficient-knn-filtering/#using-a-jvector-efficient-filter)
