---
layout: default
title: 工作负载参考
nav_order: 60
parent: OpenSearch Benchmark 参考
has_children: true
redirect_from: /benchmark/workloads/index/
---

# OpenSearch Benchmark 工作负载参考

工作负载是一个或多个基准测试场景的规范。工作负载通常包括以下内容：

- 一个或多个被摄取到索引中的数据流
- 作为基准测试的一部分调用的一组查询和操作

本节提供自定义或使用工作负载时可以使用的选项和示例列表。

有关工作负载组成的更多信息，请参阅[工作负载解析](({{site.url}}{{site.baseurl}}/benchmark/understanding-workloads/anatomy-of-a-workload/)。


## 工作负载示例

如果你想在创建自己的工作负载之前尝试某些工作负载，请使用以下示例。

### 无节流运行

在以下示例中，OpenSearch Benchmark 对 `movies` 索引运行 1 小时的无节流批量索引操作：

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
    "operation": "bulk",
    "warmup-time-period": 120,
    "time-period": 3600,
    "clients": 8
  }
]
}
```

### 单任务工作负载

以下工作负载运行具有单个任务的基准测试：`match_all` 查询。由于没有指定 `clients`，因此只使用一个客户端。根据 `schedule`，工作负载以每秒 10 个操作的速度运行 `match_all` 查询（1 个客户端），使用 100 次迭代进行预热，并使用接下来的 100 次迭代来测量基准测试：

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
{
  "schedule": [
    {
      "operation": {
        "operation-type": "search",
        "index": "_all",
        "body": {
          "query": {
            "match_all": {}
          }
        }
      },
      "warmup-iterations": 100,
      "iterations": 100,
      "target-throughput": 10
    }
  ]
}
}
```

## 后续步骤

- 有关配置 OpenSearch Benchmark 的更多信息，请参阅[配置 OpenSearch Benchmark]({{site.url}}{{site.baseurl}}/benchmark/configuring-benchmark/)。
- 有关 OpenSearch Benchmark 预打包工作负载的列表，请参阅 [opensearch-benchmark-workloads](https://github.com/opensearch-project/opensearch-benchmark-workloads) 仓库。
