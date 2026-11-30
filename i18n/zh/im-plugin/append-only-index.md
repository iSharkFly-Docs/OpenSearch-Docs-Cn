---
layout: default
title: 仅追加索引
nav_order: 30
---

# 仅追加索引

仅追加索引是一种不可变索引，只允许文档摄取（追加），同时在初始文档创建后阻止所有更新或删除操作。当您为索引启用仅追加设置时，OpenSearch 会阻止对现有文档的任何修改。您只能向索引中添加新文档。

当您将索引配置为仅追加时，以下操作将返回错误：

- 文档更新调用（Update API）
- 文档删除调用（Delete API）
- 按查询更新调用
- 按查询删除调用
- 使用 update、delete 或 upsert 操作进行的批量 API 调用
- 包含带有自定义文档 ID 的索引操作的批量 API 调用

由于仅追加索引不执行更新或删除操作，因此它跳过软删除和版本跟踪，从而减少存储使用并减少段合并期间的工作量。对于摄取后不会被修改的数据（例如日志、指标、可观测性数据或安全事件），请使用仅追加索引。

## 创建仅追加索引

以下请求创建一个名为 `my-append-only-index` 的新索引，并禁用所有更新：

```json
PUT /my-append-only-index
{
  "settings": {
    "index.append_only.enabled": true
  }
}
```
{% include copy-curl.html %}

索引设置为仅追加后，无法更改为其他索引类型。
{: .warning}


要将现有索引的数据追加到新的仅追加索引，请使用 Reindex API。由于仅追加索引不支持自定义文档 ID，因此您需要将源索引的 `ctx._id` 设置为 `null`。这允许通过重新索引添加文档。

以下示例将文档从源索引（`my-source-index`）重新索引到新的仅追加索引。首先创建源索引：

```json
POST /my-source-index/_doc?refresh=true
{
  "message": "login attempt"
}
```
{% include copy-curl.html %}

然后将其文档重新索引到仅追加索引：

```json
POST /_reindex
{
  "source": {
    "index": "my-source-index"
  },
  "dest": {
    "index": "my-append-only-index"
  },
  "script": {
    "source": "ctx._id = null",
    "lang": "painless"
  }
}

```
{% include copy-curl.html %}

## 批量索引的自适应分片选择
**3.5 版本引入**
{: .label .label-purple }

对于仅追加索引，当您不显式指定 `_id` 时，OpenSearch 会自动为写入路由生成一个随机的 `_id`。在批量写入中，单个批量条目可能会被拆分为数十个子批量并分派到不同的分片，这会导致显著的长尾延迟，并显著降低写入性能。

自适应分片选择保证单个批量条目的所有子批量都路由到同一分片，从而实现批量写入性能的大幅提升。

`index.bulk.adaptive_shard_selection.enabled` 设置是动态的，因此您可以在现有的仅追加索引上启用它：

```json
PUT /my-append-only-index/_settings
{
  "index.bulk.adaptive_shard_selection.enabled": "true"
}
```
{% include copy-curl.html %}

您还可以在创建索引时设置它：

```json
PUT /my-new-append-only-index
{
  "settings": {
    "index.append_only.enabled": "true",
    "index.bulk.adaptive_shard_selection.enabled": "true"
  }
}
```
{% include copy-curl.html %}

有关更多信息，请参阅[索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/)。
