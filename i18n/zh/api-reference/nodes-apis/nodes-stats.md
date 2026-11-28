---
layout: default
title: 节点统计
parent: 节点 API
nav_order: 20
---

# 节点统计
**1.0 版本引入**
{: .label .label-purple }

节点统计 API 返回有关集群的统计信息。

## 路径和 HTTP 方法

```json
GET /_nodes/stats
GET /_nodes/<node_id>/stats
GET /_nodes/stats/<metric>
GET /_nodes/<node_id>/stats/<metric>
GET /_nodes/stats/<metric>/<index_metric>
GET /_nodes/<node_id>/stats/<metric>/<index_metric>
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
nodeId | String | 用于过滤结果的节点 ID 的逗号分隔列表。支持[节点过滤器]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/index/#node-filters)。默认为 `_all`。
metric | String | 响应中包含的指标组的逗号分隔列表。例如，`jvm,fs`。请参阅下面的所有索引指标列表。默认为所有指标。
index_metric | String | 响应中包含的索引指标组的逗号分隔列表。例如，`docs,store`。请参阅下面的所有索引指标列表。默认为所有索引指标。

下表列出了所有可用的指标组。

指标 | 描述
:--- |:----
indices | 索引统计，如大小、文档数量以及文档的搜索、索引和删除时间。
os | 有关主机操作系统的统计信息，包括负载、内存和交换空间。
process | 有关进程的统计信息，包括其内存消耗、打开文件描述符和 CPU 使用率。
jvm | 有关 JVM 的统计信息，包括内存池、缓冲池和垃圾回收，以及已加载类的数量。
fs | 文件系统统计，如读/写统计、数据路径和可用磁盘空间。
transport | 有关集群通信中发送/接收的传输层统计信息。
http | 有关 HTTP 层的统计信息。
breaker | 有关字段数据断路器的统计信息。
script | 有关脚本的统计信息，如编译和缓存驱逐。
discovery | 有关集群状态的统计信息。
ingest | 有关摄取管道的统计信息。
adaptive_selection | 有关自适应副本选择的统计信息，使用分片分配感知选择符合条件的节点。
script_cache | 有关脚本缓存的统计信息。
indexing_pressure | 有关节点索引压力的统计信息。
shard_indexing_pressure | 有关分片索引压力的统计信息。
resource_usage_stats | 节点级资源使用统计信息，如 CPU 和 JVM 内存。
admission_control | 有关准入控制的统计信息。

要过滤 `indices` 指标返回的信息，你可以使用特定的 `index_metric` 值。只有在使用以下查询类型时才能使用这些值：

```json
GET _nodes/stats/
GET _nodes/stats/_all
GET _nodes/stats/indices
```

支持以下索引指标：

- docs
- store
- indexing
- get
- search
- merge
- refresh
- flush
- warmer
- query_cache
- fielddata
- completion
- segments
- translog
- request_cache

例如，以下查询请求 `docs` 和 `search` 的统计信息：

```json
GET _nodes/stats/indices/docs,search
```
{% include copy-curl.html %}

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
completion_fields | String | 要包含在完成统计中的字段。支持逗号分隔列表和通配符表达式。
fielddata_fields | String | 要包含在字段数据统计中的字段。支持逗号分隔列表和通配符表达式。
fields | String | 要包含的字段。支持逗号分隔列表和通配符表达式。
groups | String | 要包含在搜索统计中的搜索组的逗号分隔列表。
level | String | 指定统计信息是在集群、索引还是分片级别聚合。有效值为 `indices`、`node` 和 `shard`。
timeout | Time | 设置节点响应的时间限制。默认为 `30s`。
include_segment_file_sizes | Boolean | 如果请求段统计，此字段指定返回每个 Lucene 索引文件的聚合磁盘使用量。默认为 `false`。

#### 示例请求

```json
GET _nodes/stats/
```
{% include copy-curl.html %}

#### 示例响应

选择箭头查看示例响应。

<details markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta}

```json
{
  "_nodes" : {
    "total" : 1,
    "successful" : 1,
    "failed" : 0
  },
  "cluster_name" : "docker-cluster",
  "nodes" : {
    "F-ByTQzVQ3GQeYzQJArJGQ" : {
      "timestamp" : 1664484195257,
      "name" : "opensearch",
      "transport_address" : "127.0.0.1:9300",
      "host" : "127.0.0.1",
      "ip" : "127.0.0.1:9300",
      "roles" : [
        "cluster_manager",
        "data",
        "ingest",
        "remote_cluster_client"
      ],
      "attributes" : {
        "shard_indexing_pressure_enabled" : "true"
      },
      "indices" : {
        "docs" : {
          "count" : 13160,
          "deleted" : 12
        },
        "store" : {
          "size_in_bytes" : 6263461,
          "reserved_in_bytes" : 0
        },
        "indexing" : {
          "index_total" : 0,
          "index_time_in_millis" : 0,
          "index_current" : 0,
          "index_failed" : 0,
          "delete_total" : 204,
          "delete_time_in_millis" : 427,
          "delete_current" : 0,
          "noop_update_total" : 0,
          "is_throttled" : false,
          "throttle_time_in_millis" : 0
        },
        "get" : {
          "total" : 4,
          "time_in_millis" : 18,
          "exists_total" : 4,
          "exists_time_in_millis" : 18,
          "missing_total" : 0,
          "missing_time_in_millis" : 0,
          "current" : 0
        },
        "search" : {
          "open_contexts": 4,
          "query_total": 194,
          "query_time_in_millis": 467,
          "query_current": 0,
          "fetch_total": 194,
          "fetch_time_in_millis": 143,
          "fetch_current": 0,
          "scroll_total": 0,
          "scroll_time_in_millis": 0,
          "scroll_current": 0,
          "point_in_time_total": 0,
          "point_in_time_time_in_millis": 0,
          "point_in_time_current": 0,
          "suggest_total": 0,
          "suggest_time_in_millis": 0,
          "suggest_current": 0,
          "request" : {
            "dfs_pre_query" : {
              "time_in_millis" : 0,
              "current" : 0,
              "total" : 0
            },
            "query" : {
              "time_in_millis" : 200,
              "current" : 2,
              "total" : 12
            },
            "fetch" : {
              "time_in_millis" : 37,
              "current" : 3,
              "total" : 4
            },
            "dfs_query" : {
              "time_in_millis" : 0,
              "current" : 0,
              "total" : 0
            },
            "expand" : {
              "time_in_millis" : 9,
              "current" : 1,
              "total" : 0
            },
            "can_match" : {
              "time_in_millis" : 0,
              "current" : 0,
              "total" : 0
            }
          }
        },
        "merges" : {
          "current" : 0,
          "current_docs" : 0,
          "current_size_in_bytes" : 0,
          "total" : 1,
          "total_time_in_millis" : 5,
          "total_docs" : 12,
          "total_size_in_bytes" : 3967,
          "total_stopped_time_in_millis" : 0,
          "total_throttled_time_in_millis" : 0,
          "total_auto_throttle_in_bytes" : 251658240
        },
        "refresh" : {
          "total" : 74,
          "total_time_in_millis" : 201,
          "external_total" : 57,
          "external_total_time_in_millis" : 314,
          "listeners" : 0
        },
        "flush" : {
          "total" : 28,
          "periodic" : 28,
          "total_time_in_millis" : 1261
        },
        "warmer" : {
          "current" : 0,
          "total" : 45,
          "total_time_in_millis" : 99
        },
        "query_cache" : {
          "memory_size_in_bytes" : 0,
          "total_count" : 0,
          "hit_count" : 0,
          "miss_count" : 0,
          "cache_size" : 0,
          "cache_count" : 0,
          "evictions" : 0
        },
        "fielddata" : {
          "memory_size_in_bytes" : 356,
          "evictions" : 0
        },
        "completion" : {
          "size_in_bytes" : 0,
          "fields" : { }
        },
        "segments" : {
          "count" : 17,
          "memory_in_bytes" : 0,
          "terms_memory_in_bytes" : 0,
          "stored_fields_memory_in_bytes" : 0,
          "term_vectors_memory_in_bytes" : 0,
          "norms_memory_in_bytes" : 0,
          "points_memory_in_bytes" : 0,
          "doc_values_memory_in_bytes" : 0,
          "index_writer_memory_in_bytes" : 0,
          "version_map_memory_in_bytes" : 0,
          "fixed_bit_set_memory_in_bytes" : 288,
          "max_unsafe_auto_id_timestamp" : -1,
          "remote_store" : {
            "upload" : {
              "total_upload_size" : {
                "started_bytes" : 152419,
                "succeeded_bytes" : 152419,
                "failed_bytes" : 0
              },
              "refresh_size_lag" : {
                "total_bytes" : 0,
                "max_bytes" : 0
              },
              "max_refresh_time_lag_in_millis" : 0,
              "total_time_spent_in_millis" : 516,
              "pressure" : {
                "total_rejections" : 0
              }
            },
            "download" : {
              "total_download_size" : {
                "started_bytes" : 0,
                "succeeded_bytes" : 0,
                "failed_bytes" : 0
              },
              "total_time_spent_in_millis" : 0
            }
          },
          "file_sizes" : { }
        },
        "translog" : {
          "operations" : 12,
          "size_in_bytes" : 1452,
          "uncommitted_operations" : 12,
          "uncommitted_size_in_bytes" : 1452,
          "earliest_last_modified_age" : 164160,
          "remote_store" : {
            "upload" : {
              "total_uploads" : {
                "started" : 57,
                "failed" : 0,
                "succeeded" : 57
              },
              "total_upload_size" : {
                "started_bytes" : 16830,
                "failed_bytes" : 0,
                "succeeded_bytes" : 16830
              }
            }
          }
        },
        "request_cache" : {
          "memory_size_in_bytes" : 1649,
          "evictions" : 0,
          "hit_count" : 0,
          "miss_count" : 18
        },
        "recovery" : {
          "current_as_source" : 0,
          "current_as_target" : 0,
          "throttle_time_in_millis" : 0
        }
      },
      "os" : {
        "timestamp" : 1664484195263,
        "cpu" : {
          "percent" : 0,
          "load_average" : {
            "1m" : 0.0,
            "5m" : 0.0,
            "15m" : 0.0
          }
        },
        "mem" : {
          "total_in_bytes" : 13137076224,
          "free_in_bytes" : 9265442816,
          "used_in_bytes" : 3871633408,
          "free_percent" : 71,
          "used_percent" : 29
        },
        "swap" : {
          "total_in_bytes" : 4294967296,
          "free_in_bytes" : 4294967296,
          "used_in_bytes" : 0
        },
        "cgroup" : {
          "cpuacct" : {
            "control_group" : "/",
            "usage_nanos" : 338710071600
          },
          "cpu" : {
            "control_group" : "/",
            "cfs_period_micros" : 100000,
            "cfs_quota_micros" : -1,
            "stat" : {
              "number_of_elapsed_periods" : 0,
              "number_of_times_throttled" : 0,
              "time_throttled_nanos" : 0
            }
          },
          "memory" : {
            "control_group" : "/",
            "limit_in_bytes" : "9223372036854771712",
            "usage_in_bytes" : "1432346624"
          }
        }
      },
      "process" : {
        "timestamp" : 1664484195263,
        "open_file_descriptors" : 556,
        "max_file_descriptors" : 65536,
        "cpu" : {
          "percent" : 0,
          "total_in_millis" : 170870
        },
        "mem" : {
          "total_virtual_in_bytes" : 6563344384
        }
      },
      "jvm" : {
        "timestamp" : 1664484195264,
        "uptime_in_millis" : 21232111,
        "mem" : {
          "heap_used_in_bytes" : 308650480,
          "heap_used_percent" : 57,
          "heap_committed_in_bytes" : 536870912,
          "heap_max_in_bytes" : 536870912,
          "non_heap_used_in_bytes" : 147657128,
          "non_heap_committed_in_bytes" : 152502272,
          "pools" : {
            "young" : {
              "used_in_bytes" : 223346688,
              "max_in_bytes" : 0,
              "peak_used_in_bytes" : 318767104,
              "peak_max_in_bytes" : 0,
              "last_gc_stats" : {
                "used_in_bytes" : 0,
                "max_in_bytes" : 0,
                "usage_percent" : -1
              }
            },
            "old" : {
              "used_in_bytes" : 67068928,
              "max_in_bytes" : 536870912,
              "peak_used_in_bytes" : 67068928,
              "peak_max_in_bytes" : 536870912,
              "last_gc_stats" : {
                "used_in_bytes" : 34655744,
                "max_in_bytes" : 536870912,
                "usage_percent" : 6
              }
            },
            "survivor" : {
              "used_in_bytes" : 18234864,
              "max_in_bytes" : 0,
              "peak_used_in_bytes" : 32721280,
              "peak_max_in_bytes" : 0,
              "last_gc_stats" : {
                "used_in_bytes" : 18234864,
                "max_in_bytes" : 0,
                "usage_percent" : -1
              }
            }
          }
        },
        "threads" : {
          "count" : 80,
          "peak_count" : 80
        },
        "gc" : {
          "collectors" : {
            "young" : {
              "collection_count" : 18,
              "collection_time_in_millis" : 199
            },
            "old" : {
              "collection_count" : 0,
              "collection_time_in_millis" : 0
            }
          }
        },
        "buffer_pools" : {
          "mapped" : {
            "count" : 23,
            "used_in_bytes" : 6232113,
            "total_capacity_in_bytes" : 6232113
          },
          "direct" : {
            "count" : 63,
            "used_in_bytes" : 9050069,
            "total_capacity_in_bytes" : 9050068
          },
          "mapped - 'non-volatile memory'" : {
            "count" : 0,
            "used_in_bytes" : 0,
            "total_capacity_in_bytes" : 0
          }
        },
        "classes" : {
          "current_loaded_count" : 20693,
          "total_loaded_count" : 20693,
          "total_unloaded_count" : 0
        }
      },
      "thread_pool" : {
        "OPENSEARCH_ML_TASK_THREAD_POOL" : {
          "threads" : 0,
          "queue" : 0,
          "active" : 0,
          "rejected" : 0,
          "largest" : 0,
          "completed" : 0
        },
        "ad-batch-task-threadpool" : {
          "threads" : 0,
          "queue" : 0,
          "active" : 0,
          "rejected" : 0,
          "largest" : 0,
          "completed" : 0
        },
        ...
      },
      "fs" : {
        "timestamp" : 1664484195264,
        "total" : {
          "total_in_bytes" : 269490393088,
          "free_in_bytes" : 261251477504,
          "available_in_bytes" : 247490805760
        },
        "data" : [
          {
            "path" : "/usr/share/opensearch/data/nodes/0",
            "mount" : "/ (overlay)",
            "type" : "overlay",
            "total_in_bytes" : 269490393088,
            "free_in_bytes" : 261251477504,
            "available_in_bytes" : 247490805760
          }
        ],
        "io_stats" : { }
      },
      "transport" : {
        "server_open" : 0,
        "total_outbound_connections" : 0,
        "rx_count" : 0,
        "rx_size_in_bytes" : 0,
        "tx_count" : 0,
        "tx_size_in_bytes" : 0
      },
      "http" : {
        "current_open" : 5,
        "total_opened" : 1108
      },
      "breakers" : {
        "request" : {
          "limit_size_in_bytes" : 322122547,
          "limit_size" : "307.1mb",
          "estimated_size_in_bytes" : 0,
          "estimated_size" : "0b",
          "overhead" : 1.0,
          "tripped" : 0
        },
        "fielddata" : {
          "limit_size_in_bytes" : 214748364,
          "limit_size" : "204.7mb",
          "estimated_size_in_bytes" : 356,
          "estimated_size" : "356b",
          "overhead" : 1.03,
          "tripped" : 0
        },
        "in_flight_requests" : {
          "limit_size_in_bytes" : 536870912,
          "limit_size" : "512mb",
          "estimated_size_in_bytes" : 0,
          "estimated_size" : "0b",
          "overhead" : 2.0,
          "tripped" : 0
        },
        "parent" : {
          "limit_size_in_bytes" : 510027366,
          "limit_size" : "486.3mb",
          "estimated_size_in_bytes" : 308650480,
          "estimated_size" : "294.3mb",
          "overhead" : 1.0,
          "tripped" : 0
        }
      },
      "script" : {
        "compilations" : 0,
        "cache_evictions" : 0,
        "compilation_limit_triggered" : 0
      },
      "discovery" : {
        "cluster_state_queue" : {
          "total" : 0,
          "pending" : 0,
          "committed" : 0
        },
        "published_cluster_states" : {
          "full_states" : 2,
          "incompatible_diffs" : 0,
          "compatible_diffs" : 10
        },
        "cluster_state_stats" : {
          "overall" : {
            "update_count" : 9,
            "total_time_in_millis" : 807,
            "failed_count" : 0
          },
          "remote_upload" : {
            "success_count" : 9,
            "failed_count" : 0,
            "total_time_in_millis" : 116,
            "cleanup_attempt_failed_count" : 0
          }
        }
      },
      "ingest" : {
        "total" : {
          "count" : 0,
          "time_in_millis" : 0,
          "current" : 0,
          "failed" : 0
        },
        "pipelines" : { }
      },
      "search_pipeline" : {
        "total_request" : {
          "count" : 5,
          "time_in_millis" : 158,
          "current" : 0,
          "failed" : 0
        },
        "total_response" : {
          "count" : 2,
          "time_in_millis" : 1,
          "current" : 0,
          "failed" : 0
        },
        "pipelines" : {
          "public_info" : {
            "request" : {
              "count" : 3,
              "time_in_millis" : 71,
              "current" : 0,
              "failed" : 0
            },
            "response" : {
              "count" : 0,
              "time_in_millis" : 0,
              "current" : 0,
              "failed" : 0
            },
            "request_processors" : [
              {
                "filter_query:abc" : {
                  "type" : "filter_query",
                  "stats" : {
                    "count" : 1,
                    "time_in_millis" : 0,
                    "current" : 0,
                    "failed" : 0
                  }
                }
              },
            ]
              ...
            "response_processors" : [
              {
                "rename_field" : {
                  "type" : "rename_field",
                  "stats" : {
                    "count" : 2,
                    "time_in_millis" : 1,
                    "current" : 0,
                    "failed" : 0
                  }
                }
              }
            ]
          },
          ...
        }
      },
      "adaptive_selection" : {
        "F-ByTQzVQ3GQeYzQJArJGQ" : {
          "outgoing_searches" : 0,
          "avg_queue_size" : 0,
          "avg_service_time_ns" : 501024,
          "avg_response_time_ns" : 794105,
          "rank" : "0.8"
        }
      },
      "script_cache" : {
        "sum" : {
          "compilations" : 0,
          "cache_evictions" : 0,
          "compilation_limit_triggered" : 0
        },
        "contexts" : [
          {
            "context" : "aggregation_selector",
            "compilations" : 0,
            "cache_evictions" : 0,
            "compilation_limit_triggered" : 0
          },
          {
            "context" : "aggs",
            "compilations" : 0,
            "cache_evictions" : 0,
            "compilation_limit_triggered" : 0
          },
          ...
        ]
      },
      "indexing_pressure" : {
        "memory" : {
          "current" : {
            "combined_coordinating_and_primary_in_bytes" : 0,
            "coordinating_in_bytes" : 0,
            "primary_in_bytes" : 0,
            "replica_in_bytes" : 0,
            "all_in_bytes" : 0
          },
          "total" : {
            "combined_coordinating_and_primary_in_bytes" : 40256,
            "coordinating_in_bytes" : 40256,
            "primary_in_bytes" : 45016,
            "replica_in_bytes" : 0,
            "all_in_bytes" : 40256,
            "coordinating_rejections" : 0,
            "primary_rejections" : 0,
            "replica_rejections" : 0
          },
          "limit_in_bytes" : 53687091
        }
      },
      "shard_indexing_pressure" : {
        "stats" : { },
        "total_rejections_breakup_shadow_mode" : {
          "node_limits" : 0,
          "no_successful_request_limits" : 0,
          "throughput_degradation_limits" : 0
        },
        "enabled" : false,
        "enforced" : false
      },
      "resource_usage_stats": {
        "nxLWtMdXQmWA-ZBVWU8nwA": {
          "timestamp": 1698401391000,
          "cpu_utilization_percent": "0.1",
          "memory_utilization_percent": "3.9"
        }
      },
      "admission_control": {
        "global_cpu_usage": {
          "transport": {
            "rejection_count": {
              "search": 3,
              "indexing": 1
            }
          }
        }
      }
    }
  }
}
```
</details>

## 响应字段

下表列出了所有响应字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| _nodes | Object | 有关返回节点的统计信息。 |
| _nodes.total | Integer | 此请求的节点总数。 |
| _nodes.successful | Integer | 请求成功的节点数量。 |
| _nodes.failed | Integer | 请求失败的节点数量。如果有请求失败的节点，则包含失败消息。 |
| cluster_name | String | 集群的名称。 |
| [nodes](#nodes) | Object | 此请求中包含的节点的统计信息。 |

### `nodes`

`nodes` 对象包含请求返回的所有节点及其 ID。每个节点具有以下属性。

字段 | 数据类型 | 描述
:--- | :--- | :---
timestamp | Integer | 收集节点统计信息的时间，以自纪元以来的毫秒数表示。
name | String | 节点的名称。
transport_address | IP 地址 | 集群中节点用于内部通信的传输层的主机和端口。
host | IP 地址 | 节点的网络主机。
ip | IP 地址 | 节点的 IP 地址和端口。
roles | 数组 | 节点的角色（例如，`cluster_manager`、`data` 或 `ingest`）。
attributes | Object | 节点的属性（例如，`shard_indexing_pressure_enabled`）。
[indices](#indices) | Object | 节点上具有分片的每个索引的索引统计信息。
[os](#os) | Object | 有关节点操作系统的统计信息。
[process](#process) | Object | 节点的进程统计信息。
[jvm](#jvm) | Object | 有关节点 JVM 的统计信息。
[thread_pool](#thread_pool)| Object | 有关节点每个线程池的统计信息。
[fs](#fs) | Object | 有关节点文件存储的统计信息。
[transport](#transport) | Object | 节点的传输统计信息。
http | Object | 节点的 HTTP 统计信息。
http.current_open | Integer | 节点当前打开的 HTTP 连接数。
http.total_opened | Integer | 节点自启动以来打开的 HTTP 连接总数。
[breakers](#breakers) | Object | 有关节点断路器的统计信息。
[script](#script-和-script_cache)| Object | 节点的脚本统计信息。
[script_cache](#script-和-script_cache)| Object | 节点的脚本缓存统计信息。
[discovery](#discovery) | Object | 节点的节点发现统计信息。
[ingest](#ingest) | Object | 节点的摄取统计信息。
[search_pipeline](#search_pipeline) | Object | 与[搜索管道]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/index/)相关的统计信息。
[adaptive_selection](#adaptive_selection) | Object | 有关节点自适应选择的统计信息。
[indexing_pressure](#indexing_pressure) | Object | 与节点索引压力相关的统计信息。
[shard_indexing_pressure](#shard_indexing_pressure) | Object | 与分片级别索引压力相关的统计信息。
[search_backpressure]({{site.url}}{{site.baseurl}}/opensearch/search-backpressure#search-backpressure-stats-api) | Object | 与搜索背压相关的统计信息。
[resource_usage_stats](#resource_usage_stats) | Object | 与节点资源使用相关的统计信息。
[admission_control](#admission_control) | Object | 与节点准入控制相关的统计信息。

### `indices`

`indices` 对象包含此节点上具有分片的每个索引的索引统计信息。每个索引具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
docs | Object | 节点上存在的所有主分片的文档统计信息。
docs.count | Integer | Lucene 报告的文档数量。不包括已删除的文档和尚未分配给段的最近索引文档。嵌套文档单独计数。
docs.deleted | Integer | Lucene 报告的已删除文档数量。不包括尚未影响段的最近删除操作。
store | Object | 有关节点上分片大小的统计信息。
store.size_in_bytes | Integer | 节点上所有分片的总大小。
store.reserved_in_bytes | Integer | 由于快照恢复和对等恢复等活动，分片存储预计将增长的字节数。
indexing | Object | 有关节点索引操作的统计信息。
indexing.index_total | Integer | 节点上的索引操作总数。
indexing.index_time_in_millis | Integer | 所有索引操作的总时间，以毫秒为单位。
indexing.index_current | Integer | 当前正在运行的索引操作数量。
indexing.index_failed | Integer | 失败的索引操作数量。
indexing.delete_total | Integer | 删除总数。
indexing.delete_time_in_millis | Integer | 所有删除操作的总时间，以毫秒为单位。
indexing.delete_current | Integer | 当前正在运行的删除操作数量。
indexing.noop_update_total | Integer | 空操作总数。
indexing.is_throttled | Boolean | 指定是否有任何操作被限流。
indexing.throttle_time_in_millis | Integer | 限流操作的总时间，以毫秒为单位。
get | Object | 有关节点 get 操作的统计信息。
get.total | Integer | get 操作总数。
get.time_in_millis | Integer | 所有 get 操作的总时间，以毫秒为单位。
get.exists_total | Integer | 成功的 get 操作总数。
get.exists_time_in_millis | Integer | 所有成功 get 操作的总时间，以毫秒为单位。
get.missing_total | Integer | 失败的 get 操作数量。
get.missing_time_in_millis | Integer | 所有失败 get 操作的总时间，以毫秒为单位。
get.current | Integer | 当前正在运行的 get 操作数量。
search | Object | 有关节点搜索操作的统计信息。
search.concurrent_avg_slice_count	| Integer | 所有搜索请求的平均切片数。计算为总切片数除以并发搜索请求总数。
search.concurrent_query_total	|Integer | 使用并发段搜索的查询操作总数。
search.concurrent_query_time_in_millis	| Integer | 使用并发段搜索的所有查询操作的总时间，以毫秒为单位。
search.concurrent_query_current	|Integer | 当前正在运行的使用并发段搜索的查询操作数量。
search.open_contexts | Integer | 打开的搜索上下文数量。
search.query_total | Integer | 分片查询操作总数。
search.query_time_in_millis | Integer | 所有分片查询操作的总时间，以毫秒为单位。
search.query_current | Integer | 当前正在运行的分片查询操作数量。
search.fetch_total | Integer | 分片获取操作总数。
search.fetch_time_in_millis | Integer | 所有分片获取操作的总时间，以毫秒为单位。
search.fetch_current | Integer | 当前正在运行的分片获取操作数量。
search.scroll_total | Integer | 分片滚动操作总数。
search.scroll_time_in_millis | Integer | 所有分片滚动操作的总时间，以毫秒为单位。
search.scroll_current | Integer | 当前正在运行的分片滚动操作数量。
search.point_in_time_total | Integer | 自节点上次重启以来创建的分片时间点 (PIT) 上下文总数（已完成和活动）。
search.point_in_time_time_in_millis | Integer | 自节点上次重启以来分片 PIT 上下文保持打开的时间，以毫秒为单位。
search.point_in_time_current | Integer | 当前打开的分片 PIT 上下文数量。
search.suggest_total | Integer | 分片建议操作总数。
search.suggest_time_in_millis | Integer | 所有分片建议操作的总时间，以毫秒为单位。
search.suggest_current | Integer | 当前正在运行的分片建议操作数量。
search.request | Object | 有关节点协调器搜索操作的统计信息。
search.request.dfs_pre_query.time_in_millis | Integer | 所有协调器深度优先搜索 (DFS) 预查询操作的总时间，以毫秒为单位。
search.request.dfs_pre_query.current | Integer | 当前正在运行的协调器 DFS 预查询操作数量。
search.request.dfs_pre_query.total | Integer | 协调器 DFS 预查询操作总数。
search.request.query.time_in_millis | Integer | 所有协调器查询操作的总时间，以毫秒为单位。
search.request.query.current | Integer | 当前正在运行的协调器查询操作数量。
search.request.query.total | Integer | 协调器查询操作总数。
search.request.fetch.time_in_millis | Integer | 所有协调器获取操作的总时间，以毫秒为单位。
search.request.fetch.current | Integer | 当前正在运行的协调器获取操作数量。
search.request.fetch.total | Integer | 协调器获取操作总数。
search.request.dfs_query.time_in_millis | Integer | 所有协调器 DFS 预查询操作的总时间，以毫秒为单位。
search.request.dfs_query.current | Integer | 当前正在运行的协调器 DFS 预查询操作数量。
search.request.dfs_query.total | Integer | 协调器 DFS 预查询操作总数。
search.request.expand.time_in_millis | Integer | 所有协调器展开操作的总时间，以毫秒为单位。
search.request.expand.current | Integer | 当前正在运行的协调器展开操作数量。
search.request.expand.total | Integer | 协调器展开操作总数。
search.request.can_match.time_in_millis | Integer | 所有协调器匹配操作的总时间，以毫秒为单位。
search.request.can_match.current | Integer | 当前正在运行的协调器匹配操作数量。
search.request.can_match.total | Integer | 协调器匹配操作总数。
merges | Object | 有关节点合并操作的统计信息。
merges.current | Integer | 当前正在运行的合并操作数量。
merges.current_docs | Integer | 当前正在运行的文档合并数量。
merges.current_size_in_bytes | Integer | 用于执行当前合并操作的内存大小，以字节为单位。
merges.total | Integer | 合并操作总数。
merges.total_time_in_millis | Integer | 合并的总时间，以毫秒为单位。
merges.total_docs | Integer | 已合并文档的总数。
merges.total_size_in_bytes | Integer | 所有已合并文档的总大小，以字节为单位。
merges.total_stopped_time_in_millis | Integer | 停止合并操作所花费的总时间，以毫秒为单位。
merges.total_throttled_time_in_millis | Integer | 限流合并操作所花费的总时间，以毫秒为单位。
merges.total_auto_throttle_in_bytes | Integer | 自动限流合并操作的总大小，以字节为单位。
refresh | Object | 有关节点刷新操作的统计信息。
refresh.total | Integer | 刷新操作总数。
refresh.total_time_in_millis | Integer | 所有刷新操作的总时间，以毫秒为单位。
refresh.external_total | Integer | 外部刷新操作总数。
refresh.external_total_time_in_millis | Integer | 所有外部刷新操作的总时间，以毫秒为单位。
refresh.listeners | Integer | 刷新监听器的数量。
flush | Object | 有关节点刷写操作的统计信息。
flush.total | Integer | 刷写操作总数。
flush.periodic | Integer | 定期刷写操作总数。
flush.total_time_in_millis | Integer | 所有刷写操作的总时间，以毫秒为单位。
warmer | Object | 有关节点索引预热操作的统计信息。
warmer.current | Integer | 当前索引预热操作的数量。
warmer.total  | Integer | 索引预热操作总数。
warmer.total_time_in_millis | Integer | 所有索引预热操作的总时间，以毫秒为单位。
query_cache | 有关节点查询缓存操作的统计信息。
query_cache.memory_size_in_bytes | Integer | 节点中所有分片的查询缓存使用的内存量。
query_cache.total_count | Integer | 查询缓存中的命中、未命中和缓存查询的总数。
query_cache.hit_count | Integer | 查询缓存中的命中总数。
query_cache.miss_count | Integer | 查询缓存中的未命中总数。
query_cache.cache_size | Integer | 查询缓存的大小，以字节为单位。
query_cache.cache_count | Integer | 查询缓存中的查询数量。
query_cache.evictions | Integer | 查询缓存中的驱逐数量。
fielddata | Object | 有关节点中所有分片的字段数据缓存的统计信息。
fielddata.memory_size_in_bytes | Integer | 节点中所有分片的字段数据缓存使用的总内存量。
fielddata.evictions | Integer | 字段数据缓存中的驱逐数量。
fielddata.fields | Object | 包含所有字段数据字段。
completion | Object | 有关节点中所有分片的完成的统计信息。
completion.size_in_bytes | Integer | 节点中所有分片用于完成的总内存量，以字节为单位。
completion.fields | Object | 包含完成字段。
segments | Object | 有关节点中所有分片的段的统计信息。
segments.count | Integer | 段总数。
segments.memory_in_bytes | Integer | 总内存量，以字节为单位。
segments.terms_memory_in_bytes | Integer | 用于术语的总内存量，以字节为单位。
segments.stored_fields_memory_in_bytes | Integer | 用于存储字段的总内存量，以字节为单位。
segments.term_vectors_memory_in_bytes | Integer | 用于术语向量的总内存量，以字节为单位。
segments.norms_memory_in_bytes | Integer | 用于规范化因子的总内存量，以字节为单位。
segments.points_memory_in_bytes | Integer | 用于点的总内存量，以字节为单位。
segments.doc_values_memory_in_bytes | Integer | 用于文档值的总内存量，以字节为单位。
segments.index_writer_memory_in_bytes | Integer | 所有索引写入器使用的总内存量，以字节为单位。
segments.version_map_memory_in_bytes | Integer | 所有版本映射使用的总内存量，以字节为单位。
segments.fixed_bit_set_memory_in_bytes | Integer | 固定位集使用的总内存量，以字节为单位。固定位集用于嵌套对象和连接字段。
segments.max_unsafe_auto_id_timestamp | Integer | 最近退休的索引请求的时间戳，以自纪元以来的毫秒数表示。
segments.segment_replication | Object | 在节点上启用段复制时，所有主分片的段复制统计信息。
segments.segment_replication.max_bytes_behind | long | 主副本后面的最大字节数。
segments.segment_replication.total_bytes_behind | long | 主副本后面的总字节数。
segments.segment_replication.max_replication_lag | long | 副本追上其主节点所花费的最大时间，以毫秒为单位。
segments.remote_store | Object | 有关远程段存储操作的统计信息。
segments.remote_store.upload | Object | 与上传到远程段存储相关的统计信息。
segments.remote_store.upload.total_upload_size | Object | 上传到远程段存储的数据量，以字节为单位。
segments.remote_store.upload.total_upload_size.started_bytes | Integer | 上传开始后要上传到远程段存储的字节数。
segments.remote_store.upload.total_upload_size.succeeded_bytes | Integer | 成功上传到远程段存储的字节数。
segments.remote_store.upload.total_upload_size.failed_bytes | Integer | 上传到远程段存储失败的字节数。
segments.remote_store.upload.refresh_size_lag | Object | 远程段存储和本地存储之间上传期间的滞后量。
segments.remote_store.upload.refresh_size_lag.total_bytes | Integer | 远程段存储和本地存储之间上传刷新期间滞后的总字节数。
segments.remote_store.upload.refresh_size_lag.max_bytes | Integer | 远程段存储和本地存储之间上传刷新期间的最大滞后量，以字节为单位。
segments.remote_store.upload.max_refresh_time_lag_in_millis | Integer | 远程刷新落后于本地刷新的最大持续时间，以毫秒为单位。
segments.remote_store.upload.total_time_spent_in_millis | Integer | 上传到远程段存储所花费的总时间，以毫秒为单位。
segments.remote_store.upload.pressure | Object | 与段存储上传背压相关的统计信息。
segments.remote_store.upload.pressure.total_rejections | Integer | 由于段存储上传背压而被拒绝的请求总数。
segments.remote_store.download | Object | 与从远程段存储下载相关的统计信息。
segments.remote_store.download.total_download_size | Object | 从远程段存储下载的数据总量。
segments.remote_store.download.total_download_size.started_bytes | Integer | 下载开始后从远程段存储下载的字节数。
segments.remote_store.download.total_download_size.succeeded_bytes | Integer | 成功从远程段存储下载的字节数。
segments.remote_store.download.total_download_size.failed_bytes | Integer | 从远程段存储下载失败的字节数。
segments.remote_store.download.total_time_spent_in_millis | Integer | 从远程段存储下载所花费的总持续时间，以毫秒为单位。
segments.file_sizes | Integer | 有关段文件大小的统计信息。
translog | Object | 有关节点事务日志操作的统计信息。
translog.operations | Integer | 事务日志操作数量。
translog.size_in_bytes | Integer | 事务日志的大小，以字节为单位。
translog.uncommitted_operations | Integer | 未提交的事务日志操作数量。
translog.uncommitted_size_in_bytes | Integer | 未提交事务日志操作的大小，以字节为单位。
translog.earliest_last_modified_age | Integer | 事务日志的最早最后修改时间。
translog.remote_store | Object | 与远程事务日志存储操作相关的统计信息。
translog.remote_store.upload | Object | 与上传到远程事务日志存储相关的统计信息。
translog.remote_store.upload.total_uploads | Object | 同步到远程事务日志存储的次数。
translog.remote_store.upload.total_uploads.started | Integer | 已开始的到远程事务日志存储的上传同步数量。
translog.remote_store.upload.total_uploads.failed | Integer | 到远程事务日志存储的失败上传同步数量。
translog.remote_store.upload.total_uploads.succeeded | Integer | 到远程事务日志存储的成功上传同步数量。
translog.remote_store.upload.total_upload_size | Object | 上传到远程事务日志存储的数据总量。
translog.remote_store.upload.total_upload_size.started_bytes | Integer | 上传开始后正在上传到远程事务日志存储的字节数。
translog.remote_store.upload.total_upload_size.failed_bytes | Integer | 上传到远程事务日志存储失败的字节数。
translog.remote_store.upload.total_upload_size.succeeded_bytes | Integer | 成功上传到远程事务日志存储的字节数。
request_cache | Object | 有关节点请求缓存的统计信息。
request_cache.memory_size_in_bytes | Integer | 请求缓存使用的内存大小，以字节为单位。
request_cache.evictions | Integer | 请求缓存驱逐数量。
request_cache.hit_count | Integer | 请求缓存命中数量。
request_cache.miss_count | Integer | 请求缓存未命中数量。
recovery | Object | 有关节点恢复操作的统计信息。
recovery.current_as_source | Integer | 使用索引分片作为源的恢复操作数量。
recovery.current_as_target | Integer | 使用索引分片作为目标的恢复操作数量。
recovery.throttle_time_in_millis | Integer | 由于限流导致的恢复操作延迟，以毫秒为单位。

### `os`

`os` 对象具有节点的操作系统统计信息并具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
timestamp | Integer | 操作系统统计信息的上次刷新时间，以自纪元以来的毫秒数表示。
cpu | Object | 有关节点 CPU 使用率的统计信息。
cpu.percent | Integer | 系统最近的 CPU 使用率。
cpu.load_average | Object | 有关系统负载平均值的统计信息。
cpu.load_average.1m | Float | 一分钟时间段内的系统负载平均值。
cpu.load_average.5m | Float | 五分钟时间段内的系统负载平均值。
cpu.load_average.15m | Float | 15 分钟时间段内的系统负载平均值。
cpu.mem | Object | 有关节点内存使用的统计信息。
cpu.mem.total_in_bytes | Integer | 物理内存总量，以字节为单位。
cpu.mem.free_in_bytes | Integer | 空闲物理内存总量，以字节为单位。
cpu.mem.used_in_bytes | Integer | 已用物理内存总量，以字节为单位。
cpu.mem.free_percent | Integer | 空闲内存的百分比。
cpu.mem.used_percent | Integer | 已用内存的百分比。
cpu.swap | Object | 有关节点交换空间的统计信息。
cpu.swap.total_in_bytes | Integer | 交换空间总量，以字节为单位。
cpu.swap.free_in_bytes | Integer | 空闲交换空间总量，以字节为单位。
cpu.swap.used_in_bytes | Integer | 已用交换空间总量，以字节为单位。
cpu.cgroup | Object | 包含节点的 cgroup 统计信息。仅适用于 Linux。
cpu.cgroup.cpuacct | Object | 有关节点的 cpuacct 控制组的统计信息。
cpu.cgroup.cpu | Object | 有关节点的 CPU 控制组的统计信息。
cpu.cgroup.memory | Object | 有关节点的内存控制组的统计信息。

### `process`

`process` 对象包含节点的进程统计信息并具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
timestamp | Integer | 进程统计信息的上次刷新时间，以自纪元以来的毫秒数表示。
open_file_descriptors | Integer | 与当前进程关联的已打开文件描述符数量。
max_file_descriptors | Integer | 系统的最大文件描述符数量。
cpu | Object | 有关节点 CPU 的统计信息。
cpu.percent | Integer | 进程的 CPU 使用百分比。
cpu.total_in_millis | Integer | 运行 JVM 的进程使用的总 CPU 时间，以毫秒为单位。
mem  | Object | 有关节点内存的统计信息。
mem.total_virtual_in_bytes | Integer | 保证可供当前运行进程使用的虚拟内存总量，以字节为单位。

### `jvm`

`jvm` 对象包含有关节点 JVM 的统计信息并具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
timestamp | Integer | JVM 统计信息的上次刷新时间，以自纪元以来的毫秒数表示。
uptime_in_millis | Integer | JVM 运行时间，以毫秒为单位。
mem | Object | 节点上 JVM 内存使用的统计信息。
mem.heap_used_in_bytes | Integer | 当前正在使用的内存量，以字节为单位。
mem.heap_used_percent | Integer | 堆当前使用的内存百分比。
mem.heap_committed_in_bytes | Integer | 可供堆使用的内存量，以字节为单位。
mem.heap_max_in_bytes | Integer | 可供堆使用的最大内存量，以字节为单位。
mem.non_heap_used_in_bytes | Integer | 当前使用的非堆内存量，以字节为单位。
mem.non_heap_committed_in_bytes | Integer | 可供使用的最大非堆内存量，以字节为单位。
mem.pools | Object | 有关节点堆内存使用的统计信息。
mem.pools.young | Object | 有关节点年轻代堆内存使用的统计信息。包含使用的内存量、可用的最大内存量和使用的峰值内存量。
mem.pools.old | Object | 有关节点老年代堆内存使用的统计信息。包含使用的内存量、可用的最大内存量和使用的峰值内存量。
mem.pools.survivor | Object | 有关节点幸存者空间内存使用的统计信息。包含使用的内存量、可用的最大内存量和使用的峰值内存量。
threads | Object | 有关节点 JVM 线程使用的统计信息。
threads.count | Integer | JVM 中当前活动的线程数。
threads.peak_count | Integer | JVM 中的最大线程数。
gc.collectors | Object | 有关节点 JVM 垃圾收集器的统计信息。
gc.collectors.young | Integer | 有关收集年轻代对象的 JVM 垃圾收集器的统计信息。
gc.collectors.young.collection_count | Integer | 收集年轻代对象的垃圾收集器数量。
gc.collectors.young.collection_time_in_millis | Integer | 收集年轻代对象的垃圾回收所花费的总时间，以毫秒为单位。
gc.collectors.old | Integer | 有关收集老年代对象的 JVM 垃圾收集器的统计信息。
gc.collectors.old.collection_count | Integer | 收集老年代对象的垃圾收集器数量。
gc.collectors.old.collection_time_in_millis | Integer | 收集老年代对象的垃圾回收所花费的总时间，以毫秒为单位。
buffer_pools | Object | 有关节点 JVM 缓冲池的统计信息。
buffer_pools.mapped | Object | 有关节点映射 JVM 缓冲池的统计信息。
buffer_pools.mapped.count | Integer | 映射缓冲池的数量。
buffer_pools.mapped.used_in_bytes | Integer | 映射缓冲池使用的内存量，以字节为单位。
buffer_pools.mapped.total_capacity_in_bytes | Integer | 映射缓冲池的总容量，以字节为单位。
buffer_pools.direct | Object | 有关节点直接 JVM 缓冲池的统计信息。
buffer_pools.direct.count | Integer | 直接缓冲池的数量。
buffer_pools.direct.used_in_bytes | Integer | 直接缓冲池使用的内存量，以字节为单位。
buffer_pools.direct.total_capacity_in_bytes | Integer | 直接缓冲池的总容量，以字节为单位。
classes | Object | 有关节点 JVM 加载的类的统计信息。
classes.current_loaded_count | Integer | JVM 当前加载的类数量。
classes.total_loaded_count | Integer | JVM 自启动以来加载的类总数。
classes.total_unloaded_count | Integer | JVM 自启动以来卸载的类总数。

### `thread_pool`

`thread_pool` 对象包含所有线程池的列表。每个线程池是一个由其 ID 指定的嵌套对象，包含以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
threads | Integer | 池中的线程数。
queue | Integer | 队列中的线程数。
active | Integer | 池中活动线程的数量。
rejected | Integer | 已被拒绝的任务数量。
largest | Integer | 池中的峰值线程数。
completed | Integer | 已完成的任务数量。
total_wait_time | Integer | 任务在线程池队列中等待的总时间。目前，只有 `search`、`search_throttled` 和 `index_searcher` 线程池支持此指标。

### `fs`

`fs` 对象表示有关节点文件存储的统计信息。它具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
timestamp | Integer | 文件存储统计信息的上次刷新时间，以自纪元以来的毫秒数表示。
total | Object | 节点所有文件存储的统计信息。
total.total_in_bytes | Integer | 所有文件存储的总内存大小，以字节为单位。
total.free_in_bytes | Integer | 所有文件存储中未分配的磁盘空间总量，以字节为单位。
total.available_in_bytes | Integer | 所有文件存储上 JVM 可用的总磁盘空间。表示 OpenSearch 可以使用的实际内存量，以字节为单位。
data | 数组 | 所有文件存储的列表。每个文件存储具有以下属性。
data.path | String | 文件存储的路径。
data.mount | String | 文件存储的挂载点。
data.type | String | 文件存储的类型（例如，overlay）。
data.total_in_bytes | Integer | 文件存储的总大小，以字节为单位。
data.free_in_bytes | Integer | 文件存储中未分配的磁盘空间总量，以字节为单位。
data.available_in_bytes | Integer | 文件存储上 JVM 可用的磁盘空间总量，以字节为单位。
io_stats | Object | 节点的 I/O 统计信息（仅限 Linux）。包括设备、读写操作和 I/O 操作时间。

### `transport`

`transport` 对象具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
server_open | Integer | OpenSearch 节点用于内部通信的入站 TCP 连接数量。
total_outbound_connections | Integer | 节点自启动以来打开的出站传输连接总数。
rx_count | Integer | 节点在内部通信期间收到的 RX（接收）数据包总数。
rx_size_in_bytes | Integer | 节点在内部通信期间收到的 RX 数据包总大小，以字节为单位。
tx_count | Integer | 节点在内部通信期间发送的 TX（传输）数据包总数。
tx_size_in_bytes | Integer | 节点在内部通信期间发送的 TX（传输）数据包总大小，以字节为单位。

### `breakers`

`breakers` 对象包含有关节点断路器的统计信息。每个断路器是一个按名称列出的嵌套对象，包含以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
limit_size_in_bytes | Integer | 断路器的内存限制，以字节为单位。
limit_size | 字节值 | 人类可读格式的断路器内存限制（例如，`307.1mb`）。
estimated_size_in_bytes | Integer | 操作使用的估计内存，以字节为单位。
estimated_size | 字节值 | 人类可读格式的操作估计内存使用（例如，`356b`）。
overhead | Float | 所有估计值乘以的因子，用于计算最终估计值。
tripped | Integer | 断路器被激活以防止内存不足错误的总次数。

### `script` 和 `script_cache`

`script` 和 `script_cache` 对象具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
script | Object | 节点的脚本统计信息。
script.compilations | Integer | 节点的脚本编译总数。
script.cache_evictions| Integer | 脚本缓存清除旧数据的总次数。
script.compilation_limit_triggered | Integer | 断路器限制脚本编译的总次数。
script_cache | Object | 节点的脚本缓存统计信息。
script_cache.sum.compilations | Integer | 节点缓存中的脚本编译总数。
script_cache.sum.cache_evictions| Integer | 脚本缓存清除旧数据的总次数。
script_cache.sum.compilation_limit_triggered | Integer | 断路器限制缓存中脚本编译的总次数。
script_cache.contexts | 对象数组 | 脚本缓存的上下文列表。每个上下文包含其名称、编译数量、缓存驱逐数量以及脚本被断路器限制的次数。

### `discovery`

`discovery` 对象包含节点发现统计信息并具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
cluster_state_queue | Object | 节点的集群状态队列统计信息。
cluster_state_queue.total | Integer | 队列中的集群状态总数。
cluster_state_queue.pending | Integer | 队列中待处理的集群状态数量。
cluster_state_queue.committed | Integer | 队列中已提交的集群状态数量。
published_cluster_states | Object | 节点的已发布集群状态统计信息。
published_cluster_states.full_states | Integer | 已发布集群状态的数量。
published_cluster_states.incompatible_diffs | Integer | 已发布集群状态之间不兼容差异的数量。
published_cluster_states.compatible_diffs | Integer | 已发布集群状态之间兼容差异的数量。
cluster_state_stats | Object | 由活动领导者发布的集群状态更新统计信息。
cluster_state_stats.overall | Object | 总体集群状态更新统计信息。
cluster_state_stats.overall.update_count | Integer | 成功的集群状态更新总数。
cluster_state_stats.overall.total_time_in_millis | Integer | 所有集群状态更新所花费的总时间，以毫秒为单位。
cluster_state_stats.overall.failed_count | Integer | 失败的集群状态更新总数。
cluster_state_stats.remote_upload | Object | 与远程上传相关的集群状态更新统计信息。
cluster_state_stats.remote_upload.success_count | Integer | 成功上传到远程存储的集群状态更新总数。
cluster_state_stats.remote_upload.failed_count | Integer | 上传到远程存储失败的集群状态更新总数。
cluster_state_stats.remote_upload.total_time_in_millis | Integer | 上传到远程存储的所有集群状态更新所花费的总时间，以毫秒为单位。
cluster_state_stats.remote_upload.cleanup_attempt_failed_count | Integer | 尝试从远程存储清理旧集群状态时遇到的失败总数。

### `ingest`

`ingest` 对象包含摄取统计信息并具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
total | Integer | 节点生命周期的摄取统计信息。
total.count | Integer | 节点摄取的文档总数。
total.time_in_millis | Integer | 预处理摄取文档所花费的总时间，以毫秒为单位。
total.current | Integer | 节点当前正在摄取的文档总数。
total.failed | Integer | 节点的失败摄取总数。
pipelines | Object | 节点的摄取管道统计信息。每个管道是一个由其 ID 指定的嵌套对象，具有以下属性。
pipelines._id_.count | Integer | 摄取管道预处理的文档数量。
pipelines._id_.time_in_millis | Integer | 摄取管道预处理文档所花费的总时间，以毫秒为单位。
pipelines._id_.failed | Integer | 摄取管道的失败摄取总数。
pipelines._id_.processors | 对象数组 | 摄取处理器的统计信息。包括当前正在转换的文档数量、已转换文档的总数、失败转换次数以及转换文档所花费的时间。

### `search_pipeline`

`search_pipeline` 对象包含与[搜索管道]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/index/)相关的统计信息并具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
total_request | Object | 与所有搜索请求处理器相关的累积统计信息。
total_request.count | Integer | 搜索请求处理器执行的总次数。
total_request.time_in_millis | Integer | 所有搜索请求处理器执行的总时间，以毫秒为单位。
total_request.current | Integer | 当前正在进行的搜索请求处理器执行总数。
total_request.failed | Integer | 失败的搜索请求处理器执行总数。
total_response | Object | 与所有搜索响应处理器相关的累积统计信息。
total_response.count | Integer | 搜索响应处理器执行的总次数。
total_response.time_in_millis | Integer | 所有搜索响应处理器执行的总时间，以毫秒为单位。
total_response.current | Integer | 当前正在进行的搜索响应处理器执行总数。
total_response.failed | Integer | 失败的搜索响应处理器执行总数。
pipelines | Object | 搜索管道统计信息。每个管道是一个由其 ID 指定的嵌套对象，具有以下行中列出的属性。如果处理器有 `tag`，则处理器的统计信息在名称为 `<processor_type>:<tag>` 的对象中提供（例如，`filter_query:abc`）。所有没有 `tag` 的相同类型处理器的统计信息被聚合并在名称为 `<processor-type>` 的对象中提供（例如，`filter_query`）。
pipelines._id_.request.count | Integer | 搜索管道执行的搜索请求处理器执行次数。
pipelines._id_.request.time_in_millis | Integer | 搜索管道中搜索请求处理器执行的总时间，以毫秒为单位。
pipelines._id_.request.current | Integer | 搜索管道当前正在进行的搜索请求处理器执行次数。
pipelines._id_.request.failed | Integer | 搜索管道的搜索请求处理器执行失败次数。
pipelines._id_.request_processors | 对象数组 | 搜索请求处理器的统计信息。包括执行总数、执行总时间、当前正在进行的执行总数和失败执行次数。
pipelines._id_.response.count | Integer | 搜索管道执行的搜索响应处理器执行次数。
pipelines._id_.response.time_in_millis | Integer | 搜索管道中搜索响应处理器执行的总时间，以毫秒为单位。
pipelines._id_.response.current | Integer | 搜索管道当前正在进行的搜索响应处理器执行次数。
pipelines._id_.response.failed | Integer | 搜索管道的搜索响应处理器执行失败次数。
pipelines._id_.response_processors | 对象数组 | 搜索响应处理器的统计信息。包括执行总数、执行总时间、当前正在进行的执行总数和失败执行次数。

### `adaptive_selection`

`adaptive_selection` 对象包含自适应选择统计信息。每个条目由节点 ID 指定并具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
outgoing_searches | Integer | 节点的出站搜索请求数量。
avg_queue_size | Integer | 搜索请求的滚动平均队列大小（指数加权）。
avg_service_time_ns | Integer | 搜索请求的滚动平均服务时间，以纳秒为单位（指数加权）。
avg_response_time_ns | Integer | 搜索请求的滚动平均响应时间，以纳秒为单位（指数加权）。
rank | String | 路由请求时用于选择分片的节点排名。

### `indexing_pressure`

`indexing_pressure` 对象包含索引压力统计信息并具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
memory | Object | 与索引负载内存消耗相关的统计信息。
memory.current | Object | 与当前索引负载内存消耗相关的统计信息。
memory.current.combined_coordinating_and_primary_in_bytes | Integer | 协调或主阶段索引请求使用的总内存，以字节为单位。如果主阶段在本地运行，节点可以重用协调内存，因此总内存不一定等于协调和主阶段内存使用之和。
memory.current.coordinating_in_bytes | 协调阶段索引请求消耗的总内存，以字节为单位。
memory.current.primary_in_bytes | Integer | 主阶段索引请求消耗的总内存，以字节为单位。
memory.current.replica_in_bytes | Integer | 副本阶段索引请求消耗的总内存，以字节为单位。
memory.current.all_in_bytes | Integer | 协调、主或副本阶段索引请求消耗的总内存。

### `shard_indexing_pressure`

`shard_indexing_pressure` 对象包含[分片索引压力]({{site.url}}{{site.baseurl}}/opensearch/shard-indexing-backpressure)统计信息并具有以下属性。

字段 | 字段类型 | 描述
:--- | :--- | :---
[stats]({{site.url}}{{site.baseurl}}/opensearch/stats-api/) | Object | 有关分片索引压力的统计信息。
total_rejections_breakup_shadow_mode | Object | 如果在影子模式下运行，`total_rejections_breakup_shadow_mode` 对象包含有关节点中所有分片的请求拒绝条件的统计信息。
total_rejections_breakup_shadow_mode.node_limits | Integer | 由于节点内存限制而导致的拒绝总数。当所有分片都达到分配给节点的内存限制（例如，堆大小的 10%）时，分片无法在节点上接收更多流量，索引请求将被拒绝。
total_rejections_breakup_shadow_mode.no_successful_request_limits | Integer | 当节点占用级别超过其软限制且分片有多个等待执行的待处理请求时的拒绝总数。在这种情况下，在系统恢复之前，附加索引请求将被拒绝。
total_rejections_breakup_shadow_mode.throughput_degradation_limits | Integer | 当节点占用级别超过其软限制且分片级别的请求周转时间持续恶化时的拒绝总数。在这种情况下，在系统恢复之前，附加索引请求将被拒绝。
enabled | Boolean | 指定是否为节点开启分片索引压力功能。
enforced | Boolean | 如果为 true，分片索引压力在强制模式下运行（有拒绝）。如果为 false，分片索引压力在影子模式下运行（没有拒绝，但记录统计信息并可在 `total_rejections_breakup_shadow_mode` 对象中检索）。仅在启用分片索引压力时适用。

### `resource_usage_stats`

`resource_usage_stats` 对象包含资源使用统计信息。每个条目由节点 ID 指定并具有以下属性。

字段 | 字段类型 | 描述
:--- |:----------| :---
timestamp | Integer    | 资源使用统计信息的上次刷新时间，以自纪元以来的毫秒数表示。
cpu_utilization_percent | Float      | 在 `node.resource.tracker.global_cpu_usage.window_duration` 设置中配置的时间段内 OpenSearch 进程的平均 CPU 使用率统计信息。
memory_utilization_percent | Float      | 在 `node.resource.tracker.global_jvmmp.window_duration` 设置中配置的时间段内的节点 JVM 内存使用统计信息。

### `admission_control`

`admission_control` 对象包含基于资源消耗的搜索和索引请求拒绝计数并具有以下属性。
字段 | 字段类型 | 描述
:--- | :--- | :---
admission_control.global_cpu_usage.transport.rejection_count.search | Integer | 当节点 CPU 使用限制被突破时传输层中搜索拒绝的总数。在这种情况下，在系统恢复之前，附加搜索请求将被拒绝。
admission_control.global_cpu_usage.transport.rejection_count.indexing | Integer | 当节点 CPU 使用限制被突破时传输层中索引拒绝的总数。在这种情况下，在系统恢复之前，附加索引请求将被拒绝。

## 所需权限

如果你使用安全插件，请确保你拥有适当的权限：`cluster:monitor/nodes/stats`。
