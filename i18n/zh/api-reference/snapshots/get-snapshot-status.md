---
layout: default
title: 获取快照状态
parent: 快照 API
nav_order: 8
---

# 获取快照状态
**1.0 版本引入**
{: .label .label-purple }

返回快照创建期间和之后快照状态的详细信息。

要了解快照创建，请参阅[创建快照]({{site.url}}{{site.baseurl}}/api-reference/snapshots/create-snapshot)。

如果你使用安全插件，则必须拥有 `monitor_snapshot`、`create_snapshot` 或 `manage cluster` 权限。
{: .note}

## 路径参数

路径参数是可选的。

| 参数 | 数据类型 | 描述 | 
:--- | :--- | :---
| repository | String | 包含快照的存储库。 |
| snapshot | String | 要返回的快照。 |

三种请求变体提供了灵活性：

* `GET _snapshot/_status` 返回所有存储库中所有当前正在运行的快照的状态。

* `GET _snapshot/<repository>/_status` 仅返回指定存储库中当前正在运行的快照的状态。这是首选变体。

* `GET _snapshot/<repository>/<snapshot>/_status` 返回指定存储库中所有快照的状态，无论它们是否正在运行。

使用 API 返回非当前运行快照的状态可能非常昂贵：(1) 对机器资源而言，(2) 如果在云中运行则对处理时间而言。对于每个快照，每个请求都会导致从快照的所有分片读取文件。
{: .warning}

## 请求字段

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| ignore_unavailable | Boolean | 如何处理不可用快照的请求。如果为 `false`，请求对不可用快照返回错误。如果为 `true`，请求忽略不可用快照，例如那些已损坏或暂时无法返回的快照。默认为 `false`。|

#### 示例请求

以下请求返回 `my-opensearch-repo` 存储库中 `my-first-snapshot` 的状态。不可用快照将被忽略。

````json
GET _snapshot/my-opensearch-repo/my-first-snapshot/_status
{
   "ignore_unavailable": true 
}
````
{% include copy-curl.html %}

#### 示例响应

以下示例对应于上面[示例请求](#示例请求)部分中的请求。

`GET _snapshot/my-opensearch-repo/my-first-snapshot/_status` 请求返回以下字段：

````json
{
  "snapshots" : [
    {
      "snapshot" : "my-first-snapshot",
      "repository" : "my-opensearch-repo",
      "uuid" : "dCK4Qth-TymRQ7Tu7Iga0g",
      "state" : "SUCCESS",
      "include_global_state" : true,
      "shards_stats" : {
        "initializing" : 0,
        "started" : 0,
        "finalizing" : 0,
        "done" : 7,
        "failed" : 0,
        "total" : 7
      },
      "stats" : {
        "incremental" : {
          "file_count" : 31,
          "size_in_bytes" : 24488927
        },
        "total" : {
          "file_count" : 31,
          "size_in_bytes" : 24488927
        },
        "start_time_in_millis" : 1660666841667,
        "time_in_millis" : 14054
      },
      "indices" : {
        ".opensearch-observability" : {
          "shards_stats" : {
            "initializing" : 0,
            "started" : 0,
            "finalizing" : 0,
            "done" : 1,
            "failed" : 0,
            "total" : 1
          },
          "stats" : {
            "incremental" : {
              "file_count" : 1,
              "size_in_bytes" : 208
            },
            "total" : {
              "file_count" : 1,
              "size_in_bytes" : 208
            },
            "start_time_in_millis" : 1660666841868,
            "time_in_millis" : 201
          },
          "shards" : {
            "0" : {
              "stage" : "DONE",
              "stats" : {
                "incremental" : {
                  "file_count" : 1,
                  "size_in_bytes" : 208
                },
                "total" : {
                  "file_count" : 1,
                  "size_in_bytes" : 208
                },
                "start_time_in_millis" : 1660666841868,
                "time_in_millis" : 201
              }
            }
          }
        },
        "shakespeare" : {
          "shards_stats" : {
            "initializing" : 0,
            "started" : 0,
            "finalizing" : 0,
            "done" : 1,
            "failed" : 0,
            "total" : 1
          },
          "stats" : {
            "incremental" : {
              "file_count" : 4,
              "size_in_bytes" : 18310117
            },
            "total" : {
              "file_count" : 4,
              "size_in_bytes" : 18310117
            },
            "start_time_in_millis" : 1660666842470,
            "time_in_millis" : 13050
          },
          "shards" : {
            "0" : {
              "stage" : "DONE",
              "stats" : {
                "incremental" : {
                  "file_count" : 4,
                  "size_in_bytes" : 18310117
                },
                "total" : {
                  "file_count" : 4,
                  "size_in_bytes" : 18310117
                },
                "start_time_in_millis" : 1660666842470,
                "time_in_millis" : 13050
              }
            }
          }
        },
        "opensearch_dashboards_sample_data_flights" : {
          "shards_stats" : {
            "initializing" : 0,
            "started" : 0,
            "finalizing" : 0,
            "done" : 1,
            "failed" : 0,
            "total" : 1
          },
          "stats" : {
            "incremental" : {
              "file_count" : 10,
              "size_in_bytes" : 6132245
            },
            "total" : {
              "file_count" : 10,
              "size_in_bytes" : 6132245
            },
            "start_time_in_millis" : 1660666843476,
            "time_in_millis" : 6221
          },
          "shards" : {
            "0" : {
              "stage" : "DONE",
              "stats" : {
                "incremental" : {
                  "file_count" : 10,
                  "size_in_bytes" : 6132245
                },
                "total" : {
                  "file_count" : 10,
                  "size_in_bytes" : 6132245
                },
                "start_time_in_millis" : 1660666843476,
                "time_in_millis" : 6221
              }
            }
          }
        },
        ".opendistro-reports-definitions" : {
          "shards_stats" : {
            "initializing" : 0,
            "started" : 0,
            "finalizing" : 0,
            "done" : 1,
            "failed" : 0,
            "total" : 1
          },
          "stats" : {
            "incremental" : {
              "file_count" : 1,
              "size_in_bytes" : 208
            },
            "total" : {
              "file_count" : 1,
              "size_in_bytes" : 208
            },
            "start_time_in_millis" : 1660666843076,
            "time_in_millis" : 200
          },
          "shards" : {
            "0" : {
              "stage" : "DONE",
              "stats" : {
                "incremental" : {
                  "file_count" : 1,
                  "size_in_bytes" : 208
                },
                "total" : {
                  "file_count" : 1,
                  "size_in_bytes" : 208
                },
                "start_time_in_millis" : 1660666843076,
                "time_in_millis" : 200
              }
            }
          }
        },
        ".opendistro-reports-instances" : {
          "shards_stats" : {
            "initializing" : 0,
            "started" : 0,
            "finalizing" : 0,
            "done" : 1,
            "failed" : 0,
            "total" : 1
          },
          "stats" : {
            "incremental" : {
              "file_count" : 1,
              "size_in_bytes" : 208
            },
            "total" : {
              "file_count" : 1,
              "size_in_bytes" : 208
            },
            "start_time_in_millis" : 1660666841667,
            "time_in_millis" : 201
          },
          "shards" : {
            "0" : {
              "stage" : "DONE",
              "stats" : {
                "incremental" : {
                  "file_count" : 1,
                  "size_in_bytes" : 208
                },
                "total" : {
                  "file_count" : 1,
                  "size_in_bytes" : 208
                },
                "start_time_in_millis" : 1660666841667,
                "time_in_millis" : 201
              }
            }
          }
        },
        ".kibana_1" : {
          "shards_stats" : {
            "initializing" : 0,
            "started" : 0,
            "finalizing" : 0,
            "done" : 1,
            "failed" : 0,
            "total" : 1
          },
          "stats" : {
            "incremental" : {
              "file_count" : 13,
              "size_in_bytes" : 45733
            },
            "total" : {
              "file_count" : 13,
              "size_in_bytes" : 45733
            },
            "start_time_in_millis" : 1660666842673,
            "time_in_millis" : 2007
          },
          "shards" : {
            "0" : {
              "stage" : "DONE",
              "stats" : {
                "incremental" : {
                  "file_count" : 13,
                  "size_in_bytes" : 45733
                },
                "total" : {
                  "file_count" : 13,
                  "size_in_bytes" : 45733
                },
                "start_time_in_millis" : 1660666842673,
                "time_in_millis" : 2007
              }
            }
          }
        },
        ".opensearch-notifications-config" : {
          "shards_stats" : {
            "initializing" : 0,
            "started" : 0,
            "finalizing" : 0,
            "done" : 1,
            "failed" : 0,
            "total" : 1
          },
          "stats" : {
            "incremental" : {
              "file_count" : 1,
              "size_in_bytes" : 208
            },
            "total" : {
              "file_count" : 1,
              "size_in_bytes" : 208
            },
            "start_time_in_millis" : 1660666842270,
            "time_in_millis" : 200
          },
          "shards" : {
            "0" : {
              "stage" : "DONE",
              "stats" : {
                "incremental" : {
                  "file_count" : 1,
                  "size_in_bytes" : 208
                },
                "total" : {
                  "file_count" : 1,
                  "size_in_bytes" : 208
                },
                "start_time_in_millis" : 1660666842270,
                "time_in_millis" : 200
              }
            }
          }
        }
      }
    }
  ]
}
````

## 响应字段

| 字段 | 数据类型 | 描述 | 
:--- | :--- | :---
| repository | String | 包含快照的存储库名称。 |
| snapshot | String | 快照名称。 |
| uuid | String | 快照通用唯一标识符 (UUID)。 |
| state | String | 快照的当前状态。请参阅[快照状态](#快照状态)。 |
| include_global_state | Boolean | 快照中是否包含当前集群状态。 |
| shards_stats | Object | 快照的分片计数。请参阅[分片统计](#分片统计)。 |
| stats | Object | 快照中包含的文件详细信息。`file_count`：文件数量。`size_in_bytes`：所有文件大小的总和。请参阅[快照文件统计](#快照文件统计)。 |
| index | 对象列表 | 包含快照中索引信息的对象列表。请参阅[索引对象](#索引对象)。|

##### 快照状态

| 状态 | 描述 | 
:--- | :--- |
| FAILED | 快照因错误终止，未存储任何数据。 |
| IN_PROGRESS | 快照当前正在运行。 |
| PARTIAL | 全局集群状态已存储，但至少一个分片的数据未存储。[创建快照]({{site.url}}{{site.baseurl}}/api-reference/snapshots/create-snapshot)响应的 `failures` 属性包含附加详细信息。 |
| SUCCESS | 快照完成，所有分片都已成功存储。 |

##### 分片统计

所有属性值都是整数。

| 属性 | 描述 | 
:--- | :--- |
| initializing | 仍在初始化的分片数量。 |
| started | 已启动但尚未完成的分片数量。 |
| finalizing | 正在完成但尚未完成的分片数量。 |
| done | 成功初始化、启动和完成的分片数量。 |
| failed | 未能包含在快照中的分片数量。 |
| total | 快照中包含的分片总数。 |

##### 快照文件统计

| 属性 | 类型 | 描述 | 
:--- | :--- | :--- |
| incremental | Object | 在快照创建期间仍需复制的文件数量和大小。对于已完成的快照，`incremental` 提供尚未在存储库中且作为增量快照的一部分复制的文件数量和大小。 |
| processed | Object | 已上传到快照的文件数量和大小。在文件上传后，已处理的 `file_count` 和 `size_in_bytes` 在统计信息中递增。 |
| total | Object | 快照引用的文件总数和大小。 | 
| start_time_in_millis | Long | 快照创建开始的时间（以毫秒为单位）。 |
| time_in_millis | Long | 快照完成所花费的总时间（以毫秒为单位）。 |

##### 索引对象

| 属性 | 类型 | 描述 | 
:--- | :--- | :--- |
| shards_stats | Object | 请参阅[分片统计](#分片统计)。 |
| stats | Object | 请参阅[快照文件统计](#快照文件统计)。 |
| shards | 对象列表 | 包含快照中分片信息的对象列表。分片的属性在下面以粗体文本列出。<br /><br /> **stage**：快照中分片的当前状态。分片状态包括：<br /><br /> * DONE：快照中成功存储到存储库中的分片数量。<br /><br /> * FAILURE：快照中未成功存储到存储库中的分片数量。<br /><br /> * FINALIZE：快照中正在完成存储到存储库阶段的分片数量。<br /><br />* INIT：快照中正在初始化存储到存储库阶段的分片数量。<br /><br />* STARTED：快照中正在存储到存储库启动阶段的分片数量。<br /><br /> **stats**：请参阅[快照文件统计](#快照文件统计)。<br /><br /> **total**：快照引用的文件总数和大小。<br /><br /> **start_time_in_millis**：快照创建开始的时间（以毫秒为单位）。<br /><br /> **time_in_millis**：快照完成所花费的总时间（以毫秒为单位）。 |
