---
layout: default
title: 搜索记忆
parent: 记忆 API
grand_parent: ML Commons API
nav_order: 25
---

# 搜索记忆
**2.12 版本引入**
{: .label .label-purple }

此 API 检索[对话式搜索]({{site.url}}{{site.baseurl}}/search-plugins/conversational-search/)的对话记忆。使用此命令搜索记忆。

启用安全插件后，所有记忆都处于 `private` 安全模式。只有创建记忆的用户才能与该记忆及其消息进行交互。
{: .important}

## 路径和 HTTP 方法

```json
GET /_plugins/_ml/memory/_search
POST /_plugins/_ml/memory/_search
```

#### 请求示例：搜索所有记忆

```json
POST /_plugins/_ml/memory/_search
{
  "query": {
    "match_all": {}
  },
  "size": 1000
}
```
{% include copy-curl.html %}

#### 请求示例：按名称搜索记忆

```json
POST /_plugins/_ml/memory/_search
{
  "query": {
    "term": {
      "name": {
        "value": "conversation"
      }
    }
  }
}
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "took": 1,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 3,
      "relation": "eq"
    },
    "max_score": 0.2195382,
    "hits": [
      {
        "_index": ".plugins-ml-memory-meta",
        "_id": "znCqcI0BfUsSoeNTntd7",
        "_version": 3,
        "_seq_no": 39,
        "_primary_term": 1,
        "_score": 0.2195382,
        "_source": {
          "updated_time": "2024-02-03T20:36:10.252213029Z",
          "create_time": "2024-02-03T20:30:46.395829411Z",
          "application_type": null,
          "name": "Conversation about NYC population",
          "user": "admin"
        }
      },
      {
        "_index": ".plugins-ml-memory-meta",
        "_id": "iXC4bI0BfUsSoeNTjS30",
        "_version": 4,
        "_seq_no": 11,
        "_primary_term": 1,
        "_score": 0.20763937,
        "_source": {
          "updated_time": "2024-02-03T02:59:39.862347093Z",
          "create_time": "2024-02-03T02:07:30.804554275Z",
          "application_type": null,
          "name": "Test conversation for RAG pipeline",
          "user": "admin"
        }
      },
      {
        "_index": ".plugins-ml-memory-meta",
        "_id": "gW8Aa40BfUsSoeNTvOKI",
        "_version": 4,
        "_seq_no": 6,
        "_primary_term": 1,
        "_score": 0.19754036,
        "_source": {
          "updated_time": "2024-02-02T19:01:32.121444968Z",
          "create_time": "2024-02-02T18:07:06.887061463Z",
          "application_type": null,
          "name": "Conversation for a RAG pipeline",
          "user": "admin"
        }
      }
    ]
  }
}
```

## 响应字段

下表列出了所有响应字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `memory_id` | 字符串 | 记忆 ID。 |
| `create_time` | 字符串 | 记忆创建的时间。 |
| `updated_time` | 字符串 | 记忆最后更新的时间。 |
| `name` | 字符串 | 记忆名称。 |
| `user` | 字符串 | 创建记忆的用户的用户名。 |
