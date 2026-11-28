---
title: 删除连接器
---

# 删除连接器

删除独立连接器。有关更多信息，请参阅[连接器](/ml-commons-plugin/remote-models/connectors)。

## 路径和 HTTP 方法

```json
DELETE /_plugins/_ml/connectors/<connector_id>
```

#### 请求示例

```json
DELETE /_plugins/_ml/connectors/KsAo1YsB0jLkkocY6j4U
```

#### 响应示例

```json
{
  "_index" : ".plugins-ml-connector",
  "_id" : "KsAo1YsB0jLkkocY6j4U",
  "_version" : 1,
  "result" : "deleted",
  "_shards" : {
    "total" : 2,
    "successful" : 2,
    "failed" : 0
  },
  "_seq_no" : 27,
  "_primary_term" : 18
}
```
