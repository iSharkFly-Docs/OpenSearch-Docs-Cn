---
layout: default
title: 重新索引数据
nav_order: 15
redirect_from:
  - /opensearch/reindex-data/
  - /im-plugin/reindex-data/
---

# 重新索引数据

重新索引数据意味着将文档从一个索引复制到另一个索引，你可以在此期间应用转换或过滤。重新索引在以下场景中很有用：

- 更改索引的映射或设置
- 迁移到新的分片策略
- 将多个索引合并为一个
- 对数据应用管道中的入站处理器
- 在集群之间复制数据

---

#### 目录
1. TOC
{:toc}


---

## 重新索引 API

重新索引 API 请求包含 `source` 和 `dest` 对象：

```json
POST _reindex
{
  "source": {
    "index": "my-source-index"
  },
  "dest": {
    "index": "my-dest-index"
  }
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "took": 28,
  "timed_out": false,
  "total": 2,
  "updated": 0,
  "created": 2,
  "deleted": 0,
  "batches": 1,
  "version_conflicts": 0,
  "noops": 0,
  "retries": {
    "bulk": 0,
    "search": 0
  },
  "throttled_millis": 0,
  "requests_per_second": -1,
  "throttled_until_millis": 0,
  "failures": []
}
```

## 过滤源数据

你可以使用查询过滤要重新索引的文档：

```json
POST _reindex
{
  "source": {
    "index": "my-source-index",
    "query": {
      "term": {
        "status": "published"
      }
    }
  },
  "dest": {
    "index": "my-dest-index"
  }
}
```
{% include copy-curl.html %}

## 选择字段

要仅重新索引特定字段，请使用 `_source` 字段过滤：

```json
POST _reindex
{
  "source": {
    "index": "my-source-index",
    "_source": ["field1", "field2"]
  },
  "dest": {
    "index": "my-dest-index"
  }
}
```
{% include copy-curl.html %}

## 应用入站管道

你可以在重新索引期间应用入站管道来转换文档：

```json
POST _reindex
{
  "source": {
    "index": "my-source-index"
  },
  "dest": {
    "index": "my-dest-index",
    "pipeline": "my-pipeline"
  }
}
```
{% include copy-curl.html %}

## 从多个索引重新索引

你可以从多个源索引重新索引到单个目标索引：

```json
POST _reindex
{
  "source": {
    "index": ["my-index-1", "my-index-2", "my-index-3"]
  },
  "dest": {
    "index": "my-combined-index"
  }
}
```
{% include copy-curl.html %}

你也可以使用索引模式：

```json
POST _reindex
{
  "source": {
    "index": "my-index-*"
  },
  "dest": {
    "index": "my-combined-index"
  }
}
```
{% include copy-curl.html %}

## 从远程集群重新索引

你可以从远程 OpenSearch 集群重新索引数据：

```json
POST _reindex
{
  "source": {
    "remote": {
      "host": "https://remote-host:9200",
      "username": "admin",
      "password": "admin"
    },
    "index": "my-remote-index"
  },
  "dest": {
    "index": "my-local-index"
  }
}
```
{% include copy-curl.html %}

在使用远程重新索引之前，你需要在 `opensearch.yml` 中将远程集群列入白名单：

```yaml
reindex.remote.whitelist: "remote-host:9200"
```

## 切片重新索引

对于大型索引，你可以使用切片来并行化重新索引操作。每个切片从源索引处理一部分文档：

```json
POST _reindex?slices=5
{
  "source": {
    "index": "my-source-index"
  },
  "dest": {
    "index": "my-dest-index"
  }
}
```
{% include copy-curl.html %}

你可以将 `slices` 设置为 `auto` 让 OpenSearch 决定切片数量：

```json
POST _reindex?slices=auto
{
  "source": {
    "index": "my-source-index"
  },
  "dest": {
    "index": "my-dest-index"
  }
}
```
{% include copy-curl.html %}

## 节流

你可以通过设置每秒请求数来限制重新索引操作的速度：

```json
POST _reindex?requests_per_second=1000
{
  "source": {
    "index": "my-source-index"
  },
  "dest": {
    "index": "my-dest-index"
  }
}
```
{% include copy-curl.html %}

## 异步重新索引

对于长时间运行的重新索引操作，你可以异步运行它：

```json
POST _reindex?wait_for_completion=false
{
  "source": {
    "index": "my-source-index"
  },
  "dest": {
    "index": "my-dest-index"
  }
}
```
{% include copy-curl.html %}

这将返回一个任务 ID：

```json
{
  "task": "oTUltX4IQMOUUVeiohTt8A:12345"
}
```

你可以使用任务 API 检查任务状态：

```json
GET _tasks/oTUltX4IQMOUUVeiohTt8A:12345
```
{% include copy-curl.html %}

## 取消重新索引任务

要取消正在运行的重新索引任务：

```json
POST _tasks/oTUltX4IQMOUUVeiohTt8A:12345/_cancel
```
{% include copy-curl.html %}

## 版本控制

默认情况下，重新索引会创建目标索引中缺少的文档，并使用已更新版本号的源文档更新现有文档。你可以使用 `version_type` 设置更改此行为：

- `internal`（默认）：使用 `_version` 进行乐观并发控制
- `external`：保留原始文档版本号
- `external_gt`：仅当源版本大于目标版本时才更新
- `external_gte`：仅当源版本大于或等于目标版本时才更新

```json
POST _reindex
{
  "source": {
    "index": "my-source-index"
  },
  "dest": {
    "index": "my-dest-index",
    "version_type": "external"
  }
}
```
{% include copy-curl.html %}

## 冲突处理

当版本冲突发生时，你可以配置 `conflicts` 设置来选择如何处理：

- `abort`（默认）：操作失败
- `proceed`：继续操作，冲突的文档在响应中计数

```json
POST _reindex
{
  "conflicts": "proceed",
  "source": {
    "index": "my-source-index"
  },
  "dest": {
    "index": "my-dest-index"
  }
}
```
{% include copy-curl.html %}
