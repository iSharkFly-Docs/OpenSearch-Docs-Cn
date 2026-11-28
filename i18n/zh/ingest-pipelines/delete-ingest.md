---
title: 删除管道
---

# 删除管道
<Badge type="tip" text="1.0 版本引入" />

使用以下请求删除管道。

要删除特定管道，请将管道 ID 作为参数传递：

```json
DELETE /_ingest/pipeline/<pipeline-id>
```

要删除集群中的所有管道，请使用通配符字符 (`*`)：

```json
DELETE /_ingest/pipeline/*
```
