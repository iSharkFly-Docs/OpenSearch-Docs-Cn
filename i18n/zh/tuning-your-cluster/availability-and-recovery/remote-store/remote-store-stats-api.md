---
layout: default
title: 远程存储统计 API
nav_order: 20
parent: 远程支持存储
grand_parent: 可用性和恢复
---

# 远程存储统计 API

2.8 版本引入
{: .label .label-purple }

使用远程存储统计 API 监控分片级别的远程支持存储性能。

此 API 返回的指标仅与存储在远程支持节点上的索引相关。要获取节点或集群级别索引的聚合输出，请使用[索引统计]({{site.url}}{{site.baseurl}}/api-reference/index-apis/stats/)、[节点统计]({{site.url}}{{site.baseurl}}/api-reference/nodes-apis/nodes-stats/)或[集群统计]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-stats/) API。

## 路径和 HTTP 方法

```json
GET _remotestore/stats/<index_name>
GET _remotestore/stats/<index_name>/<shard_id>
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
`index_name` | 字符串 | 索引名称或索引模式。
`shard_id` | 字符串 | 分片 ID。

## 索引的远程存储统计

使用以下 API 获取所有索引分片的远程存储统计信息。

#### 示例请求

```json
GET _remotestore/stats/<index_name>
```
{% include copy-curl.html %}

#### 示例响应

<details open markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta }

```json
{
    "_shards": {
        "total": 4,
        "successful": 4,
        "failed": 0
    },
    "indices": {
        "remote-index": {
            "shards": {
                "0": [{
                        "routing": {
                            "state": "STARTED",
                            "primary": true,
                            "node": "q1VxWZnCTICrfRc2bRW3nw"
                        },
                        "segment": {
                            "download": {},
                            "upload": {
                                "local_refresh_timestamp_in_millis": 1694171634102,
                                "remote_refresh_timestamp_in_millis": 1694171634102,
                                "refresh_time_lag_in_millis": 0,
                                "refresh_lag": 0,
                                "bytes_lag": 0,
                                "backpressure_rejection_count": 0,
                                "consecutive_failure_count": 0,
                                "total_uploads": {
                                    "started": 5,
                                    "succeeded": 5,
                                    "failed": 0
                                },
                                "total_upload_size": {
                                    "started_bytes": 15342,
                                    "succeeded_bytes": 15342,
                                    "failed_bytes": 0
                                },
                                "remote_refresh_size_in_bytes": {
                                    "last_successful": 0,
                                    "moving_avg": 3068.4
                                },
                                "upload_speed_in_bytes_per_sec": {
                                    "moving_avg": 99988.2
                                },
                                "remote_refresh_latency_in_millis": {
                                    "moving_avg": 44.0
                                }
                            }
                        },
                        "translog": {
                            "upload": {
                                "last_successful_upload_timestamp": 1694171633644,
                                "total_uploads": {
                                    "started": 6,
                                    "failed": 0,
                                    "succeeded": 6
                                },
                                "total_upload_size": {
                                    "started_bytes": 1932,
                                    "failed_bytes": 0,
                                    "succeeded_bytes": 1932
                                },
                                "total_upload_time_in_millis": 21478,
                                "upload_size_in_bytes": {
                                    "moving_avg": 322.0
                                },
                                "upload_speed_in_bytes_per_sec": {
                                    "moving_avg": 2073.8333333333335
                                },
                                "upload_time_in_millis": {
                                    "moving_avg": 3579.6666666666665
                                }
                            },
                            "download": {}
                        }
                    },
                    {
                        "routing": {
                            "state": "STARTED",
                            "primary": false,
                            "node": "EZuen5Y5Sv-eDCLwh9gv-Q"
                        },
                        "segment": {
                            "download": {
                                "last_sync_timestamp": 1694171634148,
                                "total_download_size": {
                                    "started_bytes": 15112,
                                    "succeeded_bytes": 15112,
                                    "failed_bytes": 0
                                },
                                "download_size_in_bytes": {
                                    "last_successful": 2910,
                                    "moving_avg": 1259.3333333333333
                                },
                                "download_speed_in_bytes_per_sec": {
                                    "moving_avg": 382387.3333333333
                                }
                            },
                            "upload": {}
                        },
                        "translog": {
                            "upload": {},
                            "download": {}
                        }
                    }
                ],
                "1": [{
                        "routing": {
                            "state": "STARTED",
                            "primary": false,
                            "node": "q1VxWZnCTICrfRc2bRW3nw"
                        },
                        "segment": {
                            "download": {
                                "last_sync_timestamp": 1694171633181,
                                "total_download_size": {
                                    "started_bytes": 18978,
                                    "succeeded_bytes": 18978,
                                    "failed_bytes": 0
                                },
                                "download_size_in_bytes": {
                                    "last_successful": 325,
                                    "moving_avg": 1265.2
                                },
                                "download_speed_in_bytes_per_sec": {
                                    "moving_avg": 456047.6666666667
                                }
                            },
                            "upload": {}
                        },
                        "translog": {
                            "upload": {},
                            "download": {}
                        }
                    },
                    {
                        "routing": {
                            "state": "STARTED",
                            "primary": true,
                            "node": "EZuen5Y5Sv-eDCLwh9gv-Q"
                        },
                        "segment": {
                            "download": {},
                            "upload": {
                                "local_refresh_timestamp_in_millis": 1694171633122,
                                "remote_refresh_timestamp_in_millis": 1694171633122,
                                "refresh_time_lag_in_millis": 0,
                                "refresh_lag": 0,
                                "bytes_lag": 0,
                                "backpressure_rejection_count": 0,
                                "consecutive_failure_count": 0,
                                "total_uploads": {
                                    "started": 6,
                                    "succeeded": 6,
                                    "failed": 0
                                },
                                "total_upload_size": {
                                    "started_bytes": 19208,
                                    "succeeded_bytes": 19208,
                                    "failed_bytes": 0
                                },
                                "remote_refresh_size_in_bytes": {
                                    "last_successful": 0,
                                    "moving_avg": 3201.3333333333335
                                },
                                "upload_speed_in_bytes_per_sec": {
                                    "moving_avg": 109612.0
                                },
                                "remote_refresh_latency_in_millis": {
                                    "moving_avg": 25.333333333333332
                                }
                            }
                        },
                        "translog": {
                            "upload": {
                                "last_successful_upload_timestamp": 1694171633106,
                                "total_uploads": {
                                    "started": 7,
                                    "failed": 0,
                                    "succeeded": 7
                                },
                                "total_upload_size": {
                                    "started_bytes": 2405,
                                    "failed_bytes": 0,
                                    "succeeded_bytes": 2405
                                },
                                "total_upload_time_in_millis": 27748,
                                "upload_size_in_bytes": {
                                    "moving_avg": 343.57142857142856
                                },
                                "upload_speed_in_bytes_per_sec": {
                                    "moving_avg": 1445.857142857143
                                },
                                "upload_time_in_millis": {
                                    "moving_avg": 3964.0
                                }
                            },
                            "download": {}
                        }
                    }
                ]
            }
        }
    }
}
```
</details>

### 响应字段

远程存储统计 API 的响应正文分为三个类别：

* `routing`：包含与分片路由相关的信息
* `segment`：包含与从远程支持存储传输段相关的统计信息
* `translog`：包含与从远程支持存储传输 translog 相关的统计信息

#### routing

`routing` 对象包含以下字段。

|字段	|描述	|
|:---	|:---	|
| `primary` | 表示分片副本是否为主分片。 |
| `node` | 分片所分配到的节点名称。 |

#### segment

`segment.upload` 对象包含以下字段。

|字段	|描述	|
|:---	|:---	|
| `local_refresh_timestamp_in_millis` | 最后一次成功本地刷新的时间戳（毫秒）。  |
| `remote_refresh_timestamp_in_millis` | 最后一次成功远程刷新的时间戳（毫秒）。 |
| `refresh_time_lag_in_millis` | 远程刷新落后于本地刷新的时间量（毫秒）。 |
| `refresh_lag` | 远程存储落后于本地存储的刷新次数。   |
| `bytes_lag` | 远程存储和本地存储之间的延迟（字节）。  |
| `backpressure_rejection_count` | 由于远程存储中的背压而发出的写入拒绝总数。    |
| `consecutive_failure_count` | 自上次成功刷新以来的连续远程刷新失败次数。  |
| `total_remote_refresh` | 远程刷新总数。  |
| `total_uploads_in_bytes` | 上传到远程存储的所有数据的字节总数。  |
| `remote_refresh_size_in_bytes.last_successful` | 上次成功刷新期间上传的数据大小。  |
| `remote_refresh_size_in_bytes.moving_avg` | 在最后 *N* 次刷新中上传的数据的平均大小（字节）。*N* 在 `remote_store.moving_average_window_size` 设置中定义。有关更多信息，请参阅[远程段背压](https://opensearch.org/docs/latest/tuning-your-cluster/availability-and-recovery/remote-store/remote-segment-backpressure/)。 |
| `upload_latency_in_bytes_per_sec.moving_avg` | 最后 *N* 次上传的远程段上传平均速度（每秒字节数）。*N* 在 `remote_store.moving_average_window_size` 设置中定义。有关更多信息，请参阅[远程段背压](https://opensearch.org/docs/latest/tuning-your-cluster/availability-and-recovery/remote-store/remote-segment-backpressure/)。    |
| `remote_refresh_latency_in_millis.moving_avg` | 在最后 *N* 次远程刷新期间单次远程刷新所需的平均时间（毫秒）。*N* 在 `remote_store.moving_average_window_size` 设置中定义。有关更多信息，请参阅[远程段背压](https://opensearch.org/docs/latest/tuning-your-cluster/availability-and-recovery/remote-store/remote-segment-backpressure/)。    |

`segment.download` 对象包含以下字段。

|字段	|描述	|
|:---	|:---	|
| `last_sync_timestamp`| 自上次成功从远程支持存储下载段文件以来的时间戳（毫秒）。 |
| `total_download_size.started_bytes` | 正在从远程支持存储下载的段文件的字节总数。   |
| `total_download_size.succeeded_bytes` | 成功从远程支持存储下载的段文件的字节总数。 |
| `total_download_size.failed_bytes` | 从远程支持存储下载失败的段文件的字节总数。 |
| `download_size_in_bytes.last_successful` | 上次成功从远程支持存储下载的段文件的大小（字节）。 |
| `download_size_in_bytes.moving_avg`  | 最后 20 次下载的段数据平均大小（字节）。 |
| `download_speed_in_bytes_per_sec.moving_avg` | 最后 20 次下载的平均下载速度（每秒字节数）。 |

#### translog

`translog.upload` 对象包含以下字段。

|字段	|描述	|
|:---	|:---	|
| `last_successful_upload_timestamp`| 自上次成功上传 translog 文件到远程支持存储以来的时间戳（毫秒）。 |
| `total_uploads.started` | 尝试上传同步到远程支持存储的 translog 总数。 |
| `total_uploads.failed` | 上传同步到远程支持存储失败的 translog 总数。   |
| `total_uploads.succeeded` | 成功上传同步到远程支持存储的 translog 总数。  |
| `total_upload_size.started_bytes` | 正在从远程支持存储下载的 translog 文件的字节总数。 |
| `total_upload_size.succeeded_bytes` | 成功上传到远程支持存储的 translog 文件的字节总数。 |
|`total_upload_size.failed_bytes` | 上传到远程支持存储失败的 translog 文件的字节总数。 |
| `total_upload_time_in_millis` | 上传 translog 文件到远程支持存储所花费的总时间（毫秒）。 |
| `upload_size_in_bytes.moving_avg` | 最后 *N* 次下载的 translog 数据平均大小（字节）。*N* 在 `remote_store.moving_average_window_size` 设置中定义。 |
| `upload_speed_in_bytes_per_sec.moving_avg` | 最后 *N* 次上传的 translog 上传平均速度（每秒字节数）。*N* 在 `remote_store.moving_average_window_size` 设置中定义。    |
| `upload_time_in_millis.moving_avg` | 自最后 *N* 次上传以来单次 translog 上传所需的平均时间（毫秒）。*N* 在 `remote_store.moving_average_window_size` 设置中定义。    |

`translog.download` 对象包含以下字段。

|字段	|描述	|
|:---	|:---	|
| `last_successful_download_timestamp` | 自上次成功上传 translog 文件到远程支持存储以来的时间戳（毫秒）。 |
| `total_downloads.succeeded` | 成功从远程支持存储下载同步的 translog 总数。 |
| `total_download_size.succeeded_bytes` | 成功从远程支持存储上传的 translog 文件的字节总数。  |
| `total_download_time_in_millis` | 从远程支持存储下载 translog 文件所花费的总时间（毫秒）。  |
| `download_size_in_bytes.moving_avg`  | 最后 *N* 次下载的 translog 数据平均大小（字节）。*N* 在 `remote_store.moving_average_window_size` 设置中定义。    |
| `download_speed_in_bytes_per_sec.moving_avg` | 最后 *N* 次上传的 translog 下载平均速度（每秒字节数）。*N* 在 `remote_store.moving_average_window_size` 设置中定义。   |
| `download_time_in_millis.moving_avg` |  自最后 *N* 次上传以来单次 translog 下载所需的平均时间（毫秒）。*N* 在 `remote_store.moving_average_window_size` 设置中定义。  |

## 单个分片的远程存储统计

使用以下 API 获取单个分片的远程存储统计信息。

#### 示例请求

```json
GET _remotestore/stats/<index_name>/<shard_id>
```
{% include copy-curl.html %}

#### 示例响应

<details open markdown="block">
  <summary>
    响应
  </summary>
  {: .text-delta }

```json
{
    "_shards": {
        "total": 2,
        "successful": 2,
        "failed": 0
    },
    "indices": {
        "remote-index": {
            "shards": {
                "0": [
                    {
                        "routing": {
                            "state": "STARTED",
                            "primary": true,
                            "node": "q1VxWZnCTICrfRc2bRW3nw"
                        },
                        "segment": {
                            "download": {},
                            "upload": {
                                "local_refresh_timestamp_in_millis": 1694171634102,
                                "remote_refresh_timestamp_in_millis": 1694171634102,
                                "refresh_time_lag_in_millis": 0,
                                "refresh_lag": 0,
                                "bytes_lag": 0,
                                "backpressure_rejection_count": 0,
                                "consecutive_failure_count": 0,
                                "total_uploads": {
                                    "started": 5,
                                    "succeeded": 5,
                                    "failed": 0
                                },
                                "total_upload_size": {
                                    "started_bytes": 15342,
                                    "succeeded_bytes": 15342,
                                    "failed_bytes": 0
                                },
                                "remote_refresh_size_in_bytes": {
                                    "last_successful": 0,
                                    "moving_avg": 3068.4
                                },
                                "upload_speed_in_bytes_per_sec": {
                                    "moving_avg": 99988.2
                                },
                                "remote_refresh_latency_in_millis": {
                                    "moving_avg": 44.0
                                }
                            }
                        },
                        "translog": {
                            "upload": {
                                "last_successful_upload_timestamp": 1694171633644,
                                "total_uploads": {
                                    "started": 6,
                                    "failed": 0,
                                    "succeeded": 6
                                },
                                "total_upload_size": {
                                    "started_bytes": 1932,
                                    "failed_bytes": 0,
                                    "succeeded_bytes": 1932
                                },
                                "total_upload_time_in_millis": 21478,
                                "upload_size_in_bytes": {
                                    "moving_avg": 322.0
                                },
                                "upload_speed_in_bytes_per_sec": {
                                    "moving_avg": 2073.8333333333335
                                },
                                "upload_time_in_millis": {
                                    "moving_avg": 3579.6666666666665
                                }
                            },
                            "download": {}
                        }
                    },
                    {
                        "routing": {
                            "state": "STARTED",
                            "primary": false,
                            "node": "EZuen5Y5Sv-eDCLwh9gv-Q"
                        },
                        "segment": {
                            "download": {
                                "last_sync_timestamp": 1694171634148,
                                "total_download_size": {
                                    "started_bytes": 15112,
                                    "succeeded_bytes": 15112,
                                    "failed_bytes": 0
                                },
                                "download_size_in_bytes": {
                                    "last_successful": 2910,
                                    "moving_avg": 1259.3333333333333
                                },
                                "download_speed_in_bytes_per_sec": {
                                    "moving_avg": 382387.3333333333
                                }
                            },
                            "upload": {}
                        },
                        "translog": {
                            "upload": {},
                            "download": {}
                        }
                    }
                ]
            }
        }
    }
}
```
</details>

### 本地分片的远程存储统计

如果你只想获取服务远程存储统计 API 请求的节点上存在的分片，请将 `local` 查询参数设置为 `true`，如以下示例请求所示：


```json
GET _remotestore/stats/<index_name>?local=true
```
{% include copy-curl.html %}
