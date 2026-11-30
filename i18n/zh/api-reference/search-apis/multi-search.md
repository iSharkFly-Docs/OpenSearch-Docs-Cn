---
layout: default
title: Multi-search
parent: Search APIs
nav_order: 20
redirect_from: 
 - /opensearch/rest-api/multi-search/
 - /api-reference/multi-search/
---

# Multi-Search API
**引入版本 1.0**
{: .label .label-purple }

顾名思义，multi-search 操作允许您将多个搜索请求捆绑到单个请求中。然后，OpenSearch 并行执行搜索，因此与每次搜索发送一个请求相比，您可以更快地获得响应。OpenSearch 独立执行每个搜索，因此一个搜索的失败不会影响其他搜索。


<!-- spec_insert_start
api: msearch
component: endpoints
-->
## 端点
```json
GET  /_msearch
POST /_msearch
GET  /{index}/_msearch
POST /{index}/_msearch
```
<!-- spec_insert_end -->

在路径中指定索引会为其元数据行不包含 `index` 字段的任何搜索设置默认目标。如果您省略路径参数且搜索的元数据行也未指定 `index`，则搜索将针对所有索引运行。


## 查询参数和元数据选项

所有参数都是可选的。某些参数也可以作为每个元数据行的一部分应用于每次搜索。

参数 | 类型 | 描述 | 在元数据行中支持
:--- | :--- | :--- | :---
`allow_no_indices` | Boolean | 是否忽略不匹配任何索引的通配符。默认值为 `true`。 | 是
`cancel_after_time_interval` | Time | 搜索请求将被取消的时间。在父级和子级请求级别都支持。优先顺序为：<br> 1. 子级参数<br> 2. 父级参数<br> 3. [集群设置]({{site.url}}{{site.baseurl}}/api-reference/cluster-settings/)。<br>默认值为 -1。 | 是
`ccs_minimize_roundtrips` | Boolean | OpenSearch 是否应尝试最小化协调节点和远程集群之间的网络往返次数（仅适用于跨集群搜索请求）。默认值为 `true`。 | 否
`expand_wildcards` | Enum | 将通配符表达式扩展为具体索引。将多个值与逗号组合。支持的值为 `all`、`open`、`closed`、`hidden` 和 `none`。默认值为 `open`。 | 是
`ignore_unavailable` | Boolean | 如果索引列表中的索引或分片不存在，是否忽略它而不是使查询失败。默认值为 `false`。 | 是
`include_named_queries_score` | Boolean | 是否返回命名查询的分数。默认值为 `false`。 | 否
`max_concurrent_searches` | Integer | 最大并发搜索数。默认值取决于您的节点数量和搜索线程池大小。较高的值可以提高性能，但有使集群过载的风险。 | 否
`max_concurrent_shard_requests` | Integer | 每个搜索在每个节点上执行的最大并发分片请求数。默认值为 5。较高的值可以提高性能，但有使集群过载的风险。 | 否
`pre_filter_shard_size` | Integer | 触发预过滤往返以消除无法匹配查询的分片（例如，因为日期范围过滤器超出分片的边界）的阈值。当未指定时，如果请求针对超过 128 个分片、针对只读索引或在索引字段上排序，则运行预过滤阶段。默认值为 `128`。 | 否
`rest_total_hits_as_int` | String | `hits.total` 属性是否作为整数 (`true`) 或对象 (`false`) 返回。默认值为 `false`。 | 否
`routing` | String | 用于将请求中的所有搜索路由到特定分片的逗号分隔的自定义路由值。要为各个搜索设置路由，请改用元数据行中的 `routing` 选项。 | 否
`search_type` | String | 影响相关性分数。有效选项为 `query_then_fetch` 和 `dfs_query_then_fetch`。`query_then_fetch` 使用分片的术语和文档频率对文档进行评分（更快，不太准确），而 `dfs_query_then_fetch` 使用所有分片的术语和文档频率（更慢，更准确）。默认值为 `query_then_fetch`。 | 是
`typed_keys` | Boolean | 是否在响应中为聚合名称添加其内部类型前缀。默认值为 `false`。 | 否


## 仅元数据选项

某些选项不能作为参数应用于整个请求。相反，您可以将它们作为每个元数据行的一部分应用于每次搜索。所有选项都是可选的。

选项 | 类型 | 描述
:--- | :--- | :---
`index` | String、string array | 如果您未将索引或多个索引指定为 URL 的一部分（或想要覆盖单个搜索的 URL 值），您可以在此处包含它。示例包括 `"logs-*"` 和 `["my-store", "sample_data_ecommerce"]`。
`preference` | String | 您希望执行搜索的节点或分片。此设置对于测试很有用，但在大多数情况下，默认行为提供最佳搜索延迟。选项包括 `_local`、`_only_local`、`_prefer_nodes`、`_only_nodes` 和 `_shards`。最后三个选项接受节点或分片列表。示例包括 `"_only_nodes:data-node1,data-node2"` 和 `"_shards:0,1`。
`request_cache` | Boolean | 是否缓存结果，这可以提高重复搜索的延迟。默认情况下使用索引的 `index.requests.cache.enable` 设置（对于新索引默认为 `true`）。
`routing` | String | 逗号分隔的自定义路由值，例如 `"routing": "value1,value2,value3"`。与查询参数级别的 `routing`（适用于请求中的所有搜索）不同，此选项仅针对单个搜索的路由。

## 请求正文

multi-search 请求正文使用换行符分隔的 JSON (NDJSON) 格式，在元数据和查询行之间交替：

```
Metadata\n
Query\n
Metadata\n
Query\n

```

- 元数据行包括选项，例如要搜索哪些索引和搜索类型。如果不需要每次搜索覆盖，元数据行可以为空 (`{}`)。
- 查询行使用[查询 DSL]({{site.url}}{{site.baseurl}}/opensearch/query-dsl/)。

与[批量]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/)操作一样，JSON 不需要最小化---空格可以---但它确实需要在单行上。OpenSearch 使用换行符来解析 multi-search 请求，并要求请求正文以换行符结束。

向此端点发送请求时，将 `Content-Type` 标头设置为 `application/x-ndjson`。
{: .note}

### 查询正文字段

每个查询行接受与 [Search API]({{site.url}}{{site.baseurl}}/api-reference/search/) 请求正文相同的参数。下表列出了最常用的字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `query` | Object | 要执行的查询 DSL 表达式。请参阅[查询 DSL]({{site.url}}{{site.baseurl}}/opensearch/query-dsl/)。 |
| `aggregations` | Object | 与搜索一起运行的聚合。请参阅[聚合]({{site.url}}{{site.baseurl}}/aggregations/)。 |
| `from` | Integer | 返回命中的起始偏移量。默认值为 `0`。 |
| `size` | Integer | 要返回的命中数。默认值为 `10`。 |
| `sort` | Array or Object | 对结果进行排序的字段和顺序。 |
| `_source` | Boolean、String 或 Object | 控制在每个命中的 `_source` 中包含哪些字段。 |
| `highlight` | Object | 匹配字段的突出显示配置。 |


## 示例：搜索多个索引

以下示例针对多个索引运行查询，在每个元数据行中指定目标索引：


<!-- spec_insert_start
component: example_code
rest: GET /_msearch
body: |
{ "index": "opensearch_dashboards_sample_data_logs"}
{ "query": { "match_all": {} }, "from": 0, "size": 10}
{ "index": "opensearch_dashboards_sample_data_ecommerce", "search_type": "dfs_query_then_fetch"}
{ "query": { "match_all": {} } }
-->
{% capture step1_rest %}
GET /_msearch
{ "index": "opensearch_dashboards_sample_data_logs"}
{ "query": { "match_all": {} }, "from": 0, "size": 10}
{ "index": "opensearch_dashboards_sample_data_ecommerce", "search_type": "dfs_query_then_fetch"}
{ "query": { "match_all": {} } }
{% endcapture %}

{% capture step1_python %}


response = client.msearch(
  body = '''
{ "index": "opensearch_dashboards_sample_data_logs"}
{ "query": { "match_all": {} }, "from": 0, "size": 10}
{ "index": "opensearch_dashboards_sample_data_ecommerce", "search_type": "dfs_query_then_fetch"}
{ "query": { "match_all": {} } }
'''
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->


## 示例：使用默认索引

当您在 URL 路径中指定索引时，该索引将作为其元数据行不包含 `index` 字段的任何搜索的默认索引。以下示例针对 `products` 索引运行两个查询，而无需在每个元数据行中重复索引名称：

<!-- spec_insert_start
component: example_code
rest: GET /products/_msearch
body: |
{}
{"query": {"match": {"product_name": "headphones"}}, "size": 1}
{}
{"query": {"range": {"price": {"gte": 30, "lte": 50}}}}
-->
{% capture step1_rest %}
GET /products/_msearch
{}
{"query": {"match": {"product_name": "headphones"}}, "size": 1}
{}
{"query": {"range": {"price": {"gte": 30, "lte": 50}}}}
{% endcapture %}

{% capture step1_python %}


response = client.msearch(
  index = "products",
  body = '''
{}
{"query": {"match": {"product_name": "headphones"}}, "size": 1}
{}
{"query": {"range": {"price": {"gte": 30, "lte": 50}}}}
'''
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 使用搜索模板

multi-search API 通过 `_msearch/template` 端点支持[搜索模板]({{site.url}}{{site.baseurl}}/search-plugins/search-template/)。这使您可以执行参数化搜索，将查询结构与搜索时传递的值分开。

### 示例：内联模板

以下请求使用内联模板在单个调用中运行两个参数化搜索：

```json
GET _msearch/template
{"index": "products"}
{"source": {"query": {"match": {"product_name": "{{search_term}}"}}}, "params": {"search_term": "wireless"}}
{"index": "products"}
{"source": {"query": {"range": {"price": {"lte": "{{max_price}}"}}}}, "params": {"max_price": "75"}}

```

### 示例：存储的模板

您还可以按 ID 引用预先注册的模板。首先，创建存储的模板：

```json
POST _scripts/product_search_template
{
  "script": {
    "lang": "mustache",
    "source": {
      "query": {
        "multi_match": {
          "query": "{{query_text}}",
          "fields": ["product_name", "description"]
        }
      },
      "size": "{{result_count}}"
    }
  }
}
```
{% include copy-curl.html %}

```json
POST _scripts/price_range_template
{
  "script": {
    "lang": "mustache",
    "source": {
      "query": {
        "range": {
          "price": {
            "gte": "{{min_price}}",
            "lte": "{{max_price}}"
          }
        }
      },
      "size": "{{result_count}}"
    }
  }
}
```
{% include copy-curl.html %}

然后在 multi-search 请求中使用存储的模板：

```json
GET _msearch/template
{"index": "products"}
{"id": "product_search_template", "params": {"query_text": "bluetooth speaker", "result_count": "5"}}
{"index": "products"}
{"id": "price_range_template", "params": {"min_price": "20", "max_price": "100", "result_count": "3"}}

```

## 示例响应

OpenSearch 以与 multi-search 请求相同的顺序返回一个包含每个搜索结果的数组。

```json
{
  "took" : 2150,
  "responses" : [
    {
      "took" : 2149,
      "timed_out" : false,
      "_shards" : {
        "total" : 1,
        "successful" : 1,
        "skipped" : 0,
        "failed" : 0
      },
      "hits" : {
        "total" : {
          "value" : 10000,
          "relation" : "gte"
        },
        "max_score" : 1.0,
        "hits" : [
          {
            "_index" : "opensearch_dashboards_sample_data_logs",
            "_id" : "_fnhBXsBgv2Zxgu9dZ8Y",
            "_score" : 1.0,
            "_source" : {
              "agent" : "Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1; .NET CLR 1.1.4322)",
              "bytes" : 4657,
              "clientip" : "213.116.129.196",
              "extension" : "zip",
              "geo" : {
                "srcdest" : "CN:US",
                "src" : "CN",
                "dest" : "US",
                "coordinates" : {
                  "lat" : 42.35083333,
                  "lon" : -86.25613889
                }
              },
              "host" : "artifacts.opensearch.org",
              "index" : "opensearch_dashboards_sample_data_logs",
              "ip" : "213.116.129.196",
              "machine" : {
                "ram" : 16106127360,
                "os" : "ios"
              },
              "memory" : null,
              "message" : "213.116.129.196 - - [2018-07-30T14:12:11.387Z] \"GET /opensearch_dashboards/opensearch_dashboards-1.0.0-windows-x86_64.zip HTTP/1.1\" 200 4657 \"-\" \"Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1; .NET CLR 1.1.4322)\"",
              "phpmemory" : null,
              "referer" : "http://twitter.com/success/ellison-onizuka",
              "request" : "/opensearch_dashboards/opensearch_dashboards-1.0.0-windows-x86_64.zip",
              "response" : 200,
              "tags" : [
                "success",
                "info"
              ],
              "timestamp" : "2021-08-02T14:12:11.387Z",
              "url" : "https://artifacts.opensearch.org/downloads/opensearch_dashboards/opensearch_dashboards-1.0.0-windows-x86_64.zip",
              "utc_time" : "2021-08-02T14:12:11.387Z",
              "event" : {
                "dataset" : "sample_web_logs"
              }
            }
          },
          ...
        ]
      },
      "status" : 200
    },
    {
      "took" : 1473,
      "timed_out" : false,
      "_shards" : {
        "total" : 1,
        "successful" : 1,
        "skipped" : 0,
        "failed" : 0
      },
      "hits" : {
        "total" : {
          "value" : 4675,
          "relation" : "eq"
        },
        "max_score" : 1.0,
        "hits" : [
          {
            "_index" : "opensearch_dashboards_sample_data_ecommerce",
            "_id" : "efnhBXsBgv2Zxgu9ap7e",
            "_score" : 1.0,
            "_source" : {
              "category" : [
                "Women's Clothing"
              ],
              "currency" : "EUR",
              "customer_first_name" : "Gwen",
              "customer_full_name" : "Gwen Dennis",
              "customer_gender" : "FEMALE",
              "customer_id" : 26,
              "customer_last_name" : "Dennis",
              "customer_phone" : "",
              "day_of_week" : "Tuesday",
              "day_of_week_i" : 1,
              "email" : "gwen@dennis-family.zzz",
              "manufacturer" : [
                "Tigress Enterprises",
                "Gnomehouse mom"
              ],
              "order_date" : "2021-08-10T16:24:58+00:00",
              "order_id" : 576942,
              "products" : [
                {
                  "base_price" : 32.99,
                  "discount_percentage" : 0,
                  "quantity" : 1,
                  "manufacturer" : "Tigress Enterprises",
                  "tax_amount" : 0,
                  "product_id" : 22182,
                  "category" : "Women's Clothing",
                  "sku" : "ZO0036600366",
                  "taxless_price" : 32.99,
                  "unit_discount_amount" : 0,
                  "min_price" : 14.85,
                  "_id" : "sold_product_576942_22182",
                  "discount_amount" : 0,
                  "created_on" : "2016-12-20T16:24:58+00:00",
                  "product_name" : "Jersey dress - black/red",
                  "price" : 32.99,
                  "taxful_price" : 32.99,
                  "base_unit_price" : 32.99
                },
                {
                  "base_price" : 28.99,
                  "discount_percentage" : 0,
                  "quantity" : 1,
                  "manufacturer" : "Gnomehouse mom",
                  "tax_amount" : 0,
                  "product_id" : 14230,
                  "category" : "Women's Clothing",
                  "sku" : "ZO0234902349",
                  "taxless_price" : 28.99,
                  "unit_discount_amount" : 0,
                  "min_price" : 13.05,
                  "_id" : "sold_product_576942_14230",
                  "discount_amount" : 0,
                  "created_on" : "2016-12-20T16:24:58+00:00",
                  "product_name" : "Blouse - june bug",
                  "price" : 28.99,
                  "taxful_price" : 28.99,
                  "base_unit_price" : 28.99
                }
              ],
              "sku" : [
                "ZO0036600366",
                "ZO0234902349"
              ],
              "taxful_total_price" : 61.98,
              "taxless_total_price" : 61.98,
              "total_quantity" : 2,
              "total_unique_products" : 2,
              "type" : "order",
              "user" : "gwen",
              "geoip" : {
                "country_iso_code" : "US",
                "location" : {
                  "lon" : -118.2,
                  "lat" : 34.1
                },
                "region_name" : "California",
                "continent_name" : "North America",
                "city_name" : "Los Angeles"
              },
              "event" : {
                "dataset" : "sample_ecommerce"
              }
            }
          },
         ...
        ]
      },
      "status" : 200
    }
  ]
}
```

## 响应正文字段

下表列出了顶级响应正文字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `took` | Integer | OpenSearch 处理请求中所有搜索的总时间（以毫秒为单位）。 |
| `responses` | Array | 搜索响应对象数组，按请求中相应搜索的顺序返回。如果特定搜索完全失败，该搜索的数组条目包含 `error` 对象和 `status` 代码，而不是正常的搜索响应。 |

下表列出了 `responses` 数组每个条目中的字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `took` | Integer | OpenSearch 处理单个搜索的时间（以毫秒为单位）。 |
| `timed_out` | Boolean | 搜索是否在完成之前超时。 |
| `_shards` | Object | 有关搜索中涉及的分片数量的信息，包括 `total`、`successful`、`skipped` 和 `failed` 计数。 |
| `hits` | Object | 搜索结果，包括 `total` 命中计数、`max_score` 和匹配的 `hits` 数组。 |
| `status` | Integer | 单个搜索结果的 HTTP 状态代码。值 `200` 表示成功。 |

## 部分响应

如果一个或多个分片在执行期间失败，multi-search API 仍会返回成功分片的结果。`responses` 数组中的每个单独搜索响应都包含一个 `_shards` 对象，该对象报告有多少分片成功以及有多少分片失败，从而允许您确定结果是否完整。

## 所需权限

如果您使用 Security 插件，请确保您具有适当的权限：`indices:data/read/msearch`。
