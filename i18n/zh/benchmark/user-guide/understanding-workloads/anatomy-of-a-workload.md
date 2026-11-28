---
layout: default
title: 工作负载解析
nav_order: 15
grand_parent: 用户指南
parent: 理解工作负载
---

# 工作负载解析

所有工作负载都包含以下文件和目录：

- [workload.json](#workloadjson)：包含所有工作负载设置。
- [index.json](#indexjson)：包含文档映射和参数以及索引设置。
- [files.txt](#filestxt)：包含数据语料库文件名。
- [_test-procedures](#_operations-和-_test-procedures)：大多数工作负载只包含一个默认测试过程，配置在 `default.json` 中。
- [_operations](#_operations-和-_test-procedures)：包含测试过程中使用的所有操作。
- workload.py：为测试添加更多动态功能。

## workload.json

以下示例工作负载显示了创建 `workload.json` 文件所需的所有基本元素。你可以在自己的基准测试配置中运行此工作负载，以了解所有元素如何协同工作：

```json
{
  "description": "Tutorial benchmark for OpenSearch Benchmark",
  "indices": [
    {
      "name": "movies",
      "body": "index.json"
    }
  ],
  "corpora": [
    {
      "name": "movies",
      "documents": [
        {
          "source-file": "movies-documents.json",
          "document-count": 11658903, # 从命令行获取文档数量
          "uncompressed-bytes": 1544799789 # 从命令行获取未压缩字节数
        }
      ]
    }
  ],
  "schedule": [
    {
      "operation": {
        "operation-type": "create-index"
      }
    },
    {
      "operation": {
        "operation-type": "cluster-health",
        "request-params": {
          "wait_for_status": "green"
        },
        "retry-until-success": true
      }
    },
    {
      "operation": {
        "operation-type": "bulk",
        "bulk-size": 5000
      },
      "warmup-time-period": 120,
      "clients": 8
    },
    {
      "operation": {
        "name": "query-match-all",
        "operation-type": "search",
        "body": {
          "query": {
            "match_all": {}
          }
        }
      },
      "iterations": 1000,
      "target-throughput": 100
    }
  ]
}
```

工作负载通常包括以下元素：

- [indices]({{site.url}}{{site.baseurl}}/benchmark/workloads/indices/)：定义工作负载使用的相关索引和索引模板。
- [corpora]({{site.url}}{{site.baseurl}}/benchmark/workloads/corpora/)：定义工作负载使用的所有文档语料库。
- `schedule`：定义操作及其内联运行的顺序。或者，你可以使用 `operations` 对操作进行分组，并使用 `test_procedures` 参数指定操作顺序。
- `operations`：**可选**。描述工作负载可用的操作以及它们的参数化方式。

### Indices

要创建索引，请指定其 `name`。要向索引添加定义，请使用 `body` 选项并将其指向包含索引定义的 JSON 文件。有关更多信息，请参阅 [Indices]({{site.url}}{{site.baseurl}}/benchmark/workloads/indices/)。

### Corpora

`corpora` 元素需要包含文档语料库的索引名称，例如 `movies`，以及定义文档语料库的参数列表。此列表包括以下参数：

-  `source-file`：包含工作负载相应文档的文件名。在本地使用 OpenSearch Benchmark 时，文档包含在 JSON 文件中。提供 `base_url` 时，使用压缩文件格式：`.zip`、`.bz2`、`.zst`、`.gz`、`.tar`、`.tar.gz`、`.tgz` 或 `.tar.bz2`。压缩文件必须包含一个包含名称的 JSON 文件。
-  `document-count`：`source-file` 中的文档数量，它决定哪个客户端索引与文档语料库的哪些部分相关。每个第 N 个客户端被分配文档语料库的第 N 部分以摄取到测试集群中。当使用包含具有父子关系的文档的源时，请指定父文档的数量。
- `uncompressed-bytes`：解压缩后源文件的大小（以字节为单位），指示解压缩的源文件需要多少磁盘空间。
- `compressed-bytes`：解压缩前源文件的大小（以字节为单位）。这可以帮助你评估集群摄取文档所需的时间量。

### Operations

`operations` 元素列出工作负载执行的 OpenSearch API 操作。例如，你可以列出一个名为 `create-index` 的操作，该操作在基准测试集群中创建一个索引，OpenSearch Benchmark 可以向其写入文档。操作通常列在 `schedule` 元素内部。

### Schedule

`schedule` 元素包含按指定顺序运行的操作列表，如以下 JSON 示例所示：

```json
  "schedule": [
    {
      "operation": {
        "operation-type": "create-index"
      }
    },
    {
      "operation": {
        "operation-type": "cluster-health",
        "request-params": {
          "wait_for_status": "green"
        },
        "retry-until-success": true
      }
    },
    {
      "operation": {
        "operation-type": "bulk",
        "bulk-size": 5000
      },
      "warmup-time-period": 120,
      "clients": 8
    },
    {
      "operation": {
        "name": "query-match-all",
        "operation-type": "search",
        "body": {
          "query": {
            "match_all": {}
          }
        }
      },
      "iterations": 1000,
      "target-throughput": 100
    }
  ]
}
```

根据此 `schedule`，操作将按以下顺序运行：

1. `create-index` 操作创建一个索引。索引保持为空，直到 `bulk` 操作添加带有基准测试数据的文档。
2. `cluster-health` 操作在运行工作负载之前评估集群的健康状态。在 JSON 示例中，工作负载等待直到集群的健康状态为 `green`。
   - `bulk` 操作运行 `bulk` API 同时索引 `5000` 个文档。
   - 在基准测试之前，工作负载等待直到指定的 `warmup-time-period` 过去。在 JSON 示例中，预热期为 `120` 秒。
3. `clients` 字段定义将并发运行批量索引操作的客户端数量，在此示例中为 8 个。
4. `search` 操作运行 `match_all` 查询，以在 `bulk` API 使用指定客户端索引文档后匹配所有文档。
   - `iterations` 字段定义每个客户端运行 `search` 操作的次数。基准测试报告会根据此数字自动调整百分位数。要生成精确的百分位数，基准测试需要运行至少 1,000 次迭代。
   - `target-throughput` 字段定义每个客户端每秒执行的请求数。设置后，该设置可以帮助减少基准测试延迟。例如，每秒 100 个请求的 `target-throughput` 除以 8 个客户端意味着每个客户端每秒将发出 12 个请求。有关 OpenSearch Benchmark 中如何定义目标吞吐量的更多信息，请参阅[吞吐量和延迟](https://opensearch.org/docs/latest/benchmark/user-guide/concepts/#throughput-and-latency)。

## index.json

`index.json` 文件定义 `create-index` 操作期间工作负载文档的数据映射、索引参数和索引设置。

当 OpenSearch Benchmark 为工作负载创建索引时，它使用 `index.json` 文件中的索引设置和映射模板。`index.json` 文件中的映射基于工作负载语料库中单个文档的映射，该语料库存储在 `files.txt` 文件中。以下是 `nyc_taxis` 工作负载的 `index.json` 文件示例。你可以自定义字段，如 `number_of_shards`、`number_of_replicas`、`query_cache_enabled` 和 `requests_cache_enabled`。

```json
{
  "settings": {
    "index.number_of_shards": {% raw %}{{number_of_shards | default(1)}}{% endraw %},
    "index.number_of_replicas": {% raw %}{{number_of_replicas | default(0)}}{% endraw %},
    "index.queries.cache.enabled": {% raw %}{{query_cache_enabled | default(false) | tojson}}{% endraw %},
    "index.requests.cache.enable": {% raw %}{{requests_cache_enabled | default(false) | tojson}}{% endraw %}
  },
  "mappings": {
    "_source": {
      "enabled": {% raw %}{{ source_enabled | default(true) | tojson }}{% endraw %}
    },
    "properties": {
      "surcharge": {
        "scaling_factor": 100,
        "type": "scaled_float"
      },
      "dropoff_datetime": {
        "type": "date",
        "format": "yyyy-MM-dd HH:mm:ss"
      },
      "trip_type": {
        "type": "keyword"
      },
      "mta_tax": {
        "scaling_factor": 100,
        "type": "scaled_float"
      },
      "rate_code_id": {
        "type": "keyword"
      },
      "passenger_count": {
        "type": "integer"
      },
      "pickup_datetime": {
        "type": "date",
        "format": "yyyy-MM-dd HH:mm:ss"
      },
      "tolls_amount": {
        "scaling_factor": 100,
        "type": "scaled_float"
      },
      "tip_amount": {
        "type": "half_float"
      },
      "payment_type": {
        "type": "keyword"
      },
      "extra": {
        "scaling_factor": 100,
        "type": "scaled_float"
      },
      "vendor_id": {
        "type": "keyword"
      },
      "store_and_fwd_flag": {
        "type": "keyword"
      },
      "improvement_surcharge": {
        "scaling_factor": 100,
        "type": "scaled_float"
      },
      "fare_amount": {
        "scaling_factor": 100,
        "type": "scaled_float"
      },
      "ehail_fee": {
        "scaling_factor": 100,
        "type": "scaled_float"
      },
      "cab_color": {
        "type": "keyword"
      },
      "dropoff_location": {
        "type": "geo_point"
      },
      "vendor_name": {
        "type": "text"
      },
      "total_amount": {
        "scaling_factor": 100,
        "type": "scaled_float"
      },
      "trip_distance": {% raw %}{%- if trip_distance_mapping is defined %} {{ trip_distance_mapping | tojson }} {%- else %}{% endraw %} {
        "scaling_factor": 100,
        "type": "scaled_float"
      }{% raw %}{%- endif %}{% endraw %},
      "pickup_location": {
        "type": "geo_point"
      }
    },
    "dynamic": "strict"
  }
}
```

## files.txt

`files.txt` 文件列出存储工作负载数据的文件，这些文件通常存储在压缩的 JSON 文件中。

## _operations 和 _test-procedures

为了使工作负载更易于阅读，`_operations` 和 `_test-procedures` 被分成两个目录。

`_operations` 目录包含一个 `default.json` 文件，列出测试过程可以使用的所有支持的操作。某些工作负载，如 `nyc_taxis`，包含一个额外的 `.json` 文件，列出特定功能的操作，如 `snapshot` 操作。以下 JSON 示例显示了 `nyc_taxis` 工作负载的操作列表：

```json
    {
      "name": "index",
      "operation-type": "bulk",
      "bulk-size": {% raw %}{{bulk_size | default(10000)}}{% endraw %},
      "ingest-percentage": {% raw %}{{ingest_percentage | default(100)}}{% endraw %}
    },
    {
      "name": "update",
      "operation-type": "bulk",
      "bulk-size": {% raw %}{{bulk_size | default(10000)}},
      "ingest-percentage": {{ingest_percentage | default(100)}},
      "conflicts": "{{conflicts | default('random')}}",
      "on-conflict": "{{on_conflict | default('update')}}",
      "conflict-probability": {{conflict_probability | default(25)}},
      "recency": {{recency | default(0)}}{% endraw %}
    },
    {
      "name": "wait-until-merges-finish",
      "operation-type": "index-stats",
      "index": "_all",
      "condition": {
        "path": "_all.total.merges.current",
        "expected-value": 0
      },
      "retry-until-success": true,
      "include-in-reporting": false
    },
    {
      "name": "default",
      "operation-type": "search",
      "body": {
        "query": {
          "match_all": {}
        }
      }
    },
    {
      "name": "range",
      "operation-type": "search",
      "body": {
        "query": {
          "range": {
            "total_amount": {
              "gte": 5,
              "lt": 15
            }
          }
        }
      }
    },
    {
      "name": "distance_amount_agg",
      "operation-type": "search",
      "body": {
        "size": 0,
        "query": {
          "bool": {
            "filter": {
              "range": {
                "trip_distance": {
                  "lt": 50,
                  "gte": 0
                }
              }
            }
          }
        },
        "aggs": {
          "distance_histo": {
            "histogram": {
              "field": "trip_distance",
              "interval": 1
            },
            "aggs": {
              "total_amount_stats": {
                "stats": {
                  "field": "total_amount"
                }
              }
            }
          }
        }
      }
    },
    ...
```

`_test-procedures` 目录包含一个 `default.json` 文件，设置工作负载执行的操作顺序。与 `_operations` 目录类似，`_test-procedures` 目录也可以包含特定功能的测试过程，如 `nyc_taxis` 的 `searchable_snapshots.json`。以下示例显示了 `nyc_taxis` 的可搜索快照测试过程：

```json
 {
      "name": "searchable-snapshot",
      "description": "Measuring performance for Searchable Snapshot feature. Based on the default test procedure 'append-no-conflicts'.",
      "schedule": [
        {
          "operation": "delete-index"
        },
        {
          "operation": {
            "operation-type": "create-index",
            "settings": {% raw %}{%- if index_settings is defined %} {{ index_settings | tojson }} {%- else %}{
              "index.codec": "best_compression",
              "index.refresh_interval": "30s",
              "index.translog.flush_threshold_size": "4g"
            }{%- endif %}{% endraw %}
          }
        },
        ...
      ]
    }
```

## 后续步骤

现在你已经熟悉了工作负载的结构，请参阅[选择工作负载]({{site.url}}{{site.baseurl}}/benchmark/user-guide/understanding-workloads/choosing-a-workload/)的标准。
