---
layout: default
title: k-NN（gRPC）
parent: gRPC APIs
nav_order: 30
---

# k-NN（gRPC）API
**3.2 版本引入**
{: .label .label-purple }


gRPC k-NN API 已正式发布。但是，随着功能在未来版本中的成熟，protobuf 结构可能会有更新。

gRPC k-NN API 提供了一个高效的二进制编码接口，用于使用 protocol buffers 通过 gRPC 执行 k-近邻搜索。k-NN 插件为向量相似性搜索提供了特定的搜索查询类型。与传统的基于 HTTP 的方法相比，此 API 提供了卓越的性能，非常适合大规模机器学习和向量数据库应用。

有关基于 HTTP 的 k-NN 查询的信息，请参阅 [k-NN 查询]({{site.url}}{{site.baseurl}}/query-dsl/specialized/k-nn/)。

## 先决条件

要提交 gRPC 请求，您必须在客户端拥有一组 protobuf。有关获取 protobuf 的方法，请参阅[使用 gRPC API]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/index/#how-to-use-grpc-apis)。

## gRPC 服务和方法

gRPC k-NN API 位于 [`SearchService`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/services/search_service.proto#L22) 中，这是用于一般搜索操作的相同服务。

您可以通过在 `SearchService` 中调用 [`Search`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/services/search_service.proto#L23) gRPC 方法，在搜索请求中使用 [`KnnQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2023) 来提交 k-NN 搜索请求。该方法接受一个 [`SearchRequest`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L20) 并返回一个 [`SearchResponse`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L262)。

gRPC 实现使用与 HTTP API 相同的底层 k-NN 功能，同时通过 protocol buffer 序列化提供改进的性能。

## KnnQuery 字段

gRPC k-NN API 在 [`QueryContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1368) 中使用 [`KnnQuery`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2023) 消息进行 k-NN 搜索。`KnnQuery` 消息接受以下字段。

| 字段 | Protobuf 类型 | 描述 |
| :---- | :---- | :---- |
| `field` | `string` | 要执行搜索查询的向量字段。必需。 |
| `vector` | `repeated float` | 查询向量。必须与向量字段具有相同的维度数。可选。 |
| `k` | `int32` | 要作为热门结果返回的最近邻数量。可选。 |
| `min_score` | `float` | 邻居被视为匹配项所需的最小相似度分数。可选。 |
| `max_distance` | `float` | 邻居被视为匹配项所需的向量空间中的最大物理距离。可选。 |
| `filter` | [`QueryContainer`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L1368) | k-NN 搜索查询的过滤器。请参阅[过滤器限制](#filter-limitations)。可选。 |
| `boost` | `float` | 用于增加或减少相关性分数的提升值。默认值为 1.0。可选。 |
| `underscore_name` | `string` | 用于查询标记的查询名称（JSON 键：`_name`）。可选。 |
| `method_parameters` | [`ObjectMap`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L3890) | 特定于算法的参数（例如，`ef_search` 或 `nprobes`）。可选。 |
| `rescore` | [`KnnQueryRescore`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L2073) | 用于提高准确性的重新评分配置。在 2.17 之后的版本中可用。可选。 |
| `expand_nested_docs` | `bool` | 当为 `true` 时，检索每个父文档中所有嵌套字段文档的分数。与嵌套查询一起使用。可选。 |

## 示例请求

以下示例显示了带有 k-NN 查询的 gRPC 搜索请求。它在 `vector_index` 索引的 `my_vector` 字段中搜索与查询向量 `[0.1, 0.2, 0.3, 0.4]` 最相似的 10 个向量：

```json
{
  "index": ["vector_index"],
  "search_request_body": {
    "query": {
      "knn": {
        "field": "my_vector",
        "vector": [0.1, 0.2, 0.3, 0.4],
        "k": 10
      }
    },
    "size": 10
  }
}
```
{% include copy.html %}

## Java gRPC 客户端示例

以下是使用 gRPC k-NN API 的基本示例（实际实现取决于您的 gRPC 客户端设置）：

```java
import org.opensearch.protobufs.*;
import io.grpc.ManagedChannel;
import io.grpc.ManagedChannelBuilder;

public class KnnGrpcClient {
    public static void main(String[] args) {
        ManagedChannel channel = ManagedChannelBuilder.forAddress("localhost", 9400)
                .usePlaintext()
                .build();

        // 为搜索操作创建 gRPC stub
        SearchServiceGrpc.SearchServiceBlockingStub searchStub =
            SearchServiceGrpc.newBlockingStub(channel);

        // 使用 protocol buffers 构建 k-NN 查询
        QueryContainer knnQuery = QueryContainer.newBuilder()
            .setKnn(KnnQuery.newBuilder()
                .setField("my_vector")
                .addAllVector(Arrays.asList(0.1f, 0.2f, 0.3f, 0.4f))
                .setK(10)
                .build())
            .build();

        // 创建搜索请求
        SearchRequest request = SearchRequest.newBuilder()
            .addIndex("vector_index")
            .setSearchRequestBody(SearchRequestBody.newBuilder()
                .setQuery(knnQuery)
                .setSize(10)
                .build())
            .build();

        // 执行搜索
        try {
            SearchResponse response = searchStub.search(request);

            // 处理响应
            System.out.println("搜索耗时: " + response.getTook() + " ms");

            HitsMetadata hits = response.getHits();
            if (hits.hasTotal()) {
                System.out.println("找到 " + hits.getTotal().getTotalHits().getValue() + " 个结果");
            }

            // 处理带有相似度分数的 k-NN 结果
            for (HitsMetadataHitsInner hit : hits.getHitsList()) {
                System.out.println("文档 ID: " + hit.getXId());
                if (hit.hasXScore()) {
                    System.out.println("相似度分数: " + hit.getXScore().getDouble());
                }
            }
        } catch (io.grpc.StatusRuntimeException e) {
            System.err.println("gRPC k-NN 搜索请求失败，状态: " + e.getStatus());
            System.err.println("错误消息: " + e.getMessage());
        }

        channel.shutdown();
    }
}
```
{% include copy.html %}

## 响应字段

k-NN 搜索请求返回与常规搜索操作相同的 [`SearchResponse`](https://github.com/opensearch-project/opensearch-protobufs/blob/1.7.0/protos/schemas/common.proto#L262) 结构。有关响应字段的信息，请参阅[搜索（gRPC）响应字段]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/search/#response-fields)。

响应包括标准搜索元数据（`took`、`timed_out` 和 `shards`）以及一个包含 k-NN 文档及其相似度分数的 `hits` 数组。

## 过滤器限制

与 HTTP API 相比，gRPC k-NN API 对 `filter` 子句的支持有限。有关 gRPC 中当前支持的查询类型列表，请参阅[搜索 API QueryContainer 文档]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/search/#querycontainer-fields)和[支持的查询]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/search/#supported-queries)。

对于复杂的过滤要求，请考虑使用 HTTP k-NN API，简化过滤逻辑，或等待下一版本的 k-NN gRPC。



## 相关 API

- [搜索（gRPC）]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/search/) - 一般 gRPC 搜索功能
- [批量操作（gRPC）]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/bulk/) - 使用 gRPC 的批量操作
- [k-NN 查询]({{site.url}}{{site.baseurl}}/query-dsl/specialized/k-nn/) - 基于 HTTP 的 k-NN 查询文档

## 下一步

- 了解更多关于 [OpenSearch 中的向量搜索]({{site.url}}{{site.baseurl}}/search-plugins/knn/index/)。
- 探索 [k-NN 索引设置]({{site.url}}{{site.baseurl}}/search-plugins/knn/knn-index/)。
- 查看 [k-NN 性能调优]({{site.url}}{{site.baseurl}}/search-plugins/knn/performance-tuning/)。
- 阅读 [gRPC 配置]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/index/#grpc-settings)。
