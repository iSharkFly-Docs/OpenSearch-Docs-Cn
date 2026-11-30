---
layout: default
title: 常见操作
nav_order: 25
redirect_from:
  - /benchmark/user-guide/understanding-workloads/common-operations/
---

# 常见操作

[测试程序]({{site.url}}{{site.baseurl}}/benchmark/reference/workloads/test-procedures/)使用各种操作，这些操作位于工作负载的 `operations` 目录中。本页详细介绍了 OpenSearch Benchmark 工作负载中最常见的操作。

- [常见操作](#常见操作)
  - [bulk](#bulk)
  - [create-index](#create-index)
  - [delete-index](#delete-index)
  - [cluster-health](#cluster-health)
  - [refresh](#refresh)
  - [search](#search)

<!-- vale off -->
## bulk
<!-- vale on -->

`bulk` 操作类型允许您将[批量](/api-reference/document-apis/bulk/)请求作为任务运行。

以下示例显示了 `bulk-size` 为 `5000` 个文档的 `bulk` 操作类型：

```yml
{
  "name": "index-append",
  "operation-type": "bulk",
  "bulk-size": 5000
}
```


<!-- vale off -->
## create-index
<!-- vale on -->

`create-index` 操作运行[创建索引 API](/api-reference/index-apis/create-index/)。它支持以下两种索引创建模式：

- 创建工作负载 `indices` 部分中指定的所有索引
- 创建在操作本身中定义的一个特定索引

以下示例创建工作负载的 `indices` 部分中定义的所有索引。它使用工作负载中定义的所有索引设置，但覆盖分片数量：

```yml
{
  "name": "create-all-indices",
  "operation-type": "create-index",
  "settings": {
    "index.number_of_shards": 1
  },
  "request-params": {
    "wait_for_active_shards": "true"
  }
}
```

以下示例创建一个新索引，其中所有索引设置都在操作主体中指定：

```yml
{
  "name": "create-an-index",
  "operation-type": "create-index",
  "index": "people",
  "body": {
    "settings": {
      "index.number_of_shards": 0
    },
    "mappings": {
      "docs": {
        "properties": {
          "name": {
            "type": "text"
          }
        }
      }
    }
  }
}
```



<!-- vale off -->
## delete-index
<!-- vale on -->

`delete-index` 操作运行[删除索引 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/delete-index/)。与 [`create-index`](#create-index) 操作类似，您可以删除工作负载的 `indices` 部分中找到的所有索引，或根据 `index` 设置中传递的字符串删除一个或多个索引。

以下示例删除工作负载的 `indices` 部分中找到的所有索引：

```yml
{
  "name": "delete-all-indices",
  "operation-type": "delete-index"
}
```

以下示例删除所有 `logs_*` 索引：

```yml
{
  "name": "delete-logs",
  "operation-type": "delete-index",
  "index": "logs-*",
  "only-if-exists": false,
  "request-params": {
    "expand_wildcards": "all",
    "allow_no_indices": "true",
    "ignore_unavailable": "true"
  }
}
```

<!-- vale off -->
## cluster-health
<!-- vale on -->

`cluster-health` 操作运行[集群健康 API]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-health/)，它检查集群健康状态，并根据为 `request-params` 设置的参数返回预期状态。如果返回意外的集群健康状态，操作将报告失败。您可以在 OpenSearch Benchmark `run` 命令中使用 `--on-error` 选项来控制健康检查失败时 OpenSearch Benchmark 的行为。


以下示例创建一个 `cluster-health` 操作，检查任何 `log-*` 索引上的 `green` 健康状态：

```yml
{
  "name": "check-cluster-green",
  "operation-type": "cluster-health",
  "index": "logs-*",
  "request-params": {
    "wait_for_status": "green",
    "wait_for_no_relocating_shards": "true"
  },
  "retry-until-success": true
}

```

<!-- vale off -->
## refresh
<!-- vale on -->

`refresh` 操作运行刷新 API。该 `operation` 不返回元数据。


以下示例刷新所有 `logs-*` 索引：

```yml
{
 "name": "refresh",
 "operation-type": "refresh",
 "index": "logs-*"
}
```


<!-- vale off -->
## search
<!-- vale on -->

`search` 操作运行[搜索 API](/api-reference/search/)，您可以使用它在 OpenSearch Benchmark 索引中运行查询。

以下示例在 `search` 操作中运行 `match_all` 查询：

```yml
{
  "name": "default",
  "operation-type": "search",
  "body": {
    "query": {
      "match_all": {}
    }
  },
  "request-params": {
    "_source_include": "some_field",
    "analyze_wildcard": "false"
  }
}
```
