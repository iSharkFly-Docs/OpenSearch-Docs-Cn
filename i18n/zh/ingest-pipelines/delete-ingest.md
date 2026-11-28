---
layout: default
title: 删除管道
nav_order: 13
redirect_from:
  - /opensearch/rest-api/ingest-apis/delete-ingest/
  - /api-reference/ingest-apis/delete-ingest/
---

# 删除管道
**1.0 版本引入**
{: .label .label-purple }

使用以下请求删除管道。

要删除特定管道，请将管道 ID 作为参数传递：

```json
DELETE /_ingest/pipeline/<pipeline-id>
```
{% include copy-curl.html %}

要删除集群中的所有管道，请使用通配符字符 (`*`)：

```json
DELETE /_ingest/pipeline/*
```
{% include copy-curl.html %}
