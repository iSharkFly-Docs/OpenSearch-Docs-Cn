---
layout: default
title: 删除代理
parent: 代理 API
grand_parent: ML Commons API
nav_order: 50
---

# 删除代理
**2.12 版本引入**
{: .label .label-purple }

这是一项实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想提供反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/ml-commons/issues/1161)。
{: .warning}

您可以使用此 API 根据 `agent_id` 删除代理。

## 路径和 HTTP 方法

```json
DELETE /_plugins/_ml/agents/<agent_id>
```

#### 请求示例

```json
DELETE /_plugins/_ml/agents/MzcIJX8BA7mbufL6DOwl
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "_index" : ".plugins-ml-agent",
  "_id" : "MzcIJX8BA7mbufL6DOwl",
  "_version" : 2,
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
