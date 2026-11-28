---
layout: default
title: 浅层快照
nav_order: 15
parent: 远程支持存储
grand_parent: 可用性和恢复
---

# 浅层快照

浅层复制快照允许你引用整个远程支持仓库中的数据，而不是将段中的所有数据存储在快照仓库中。这使得访问段数据比使用普通快照更快，因为段数据不存储在快照仓库中。

## 启用浅层快照

使用[快照 API]({{site.url}}{{site.baseurl}}/api-reference/snapshots/create-repository/) 并将 `remote_store_index_shallow_copy` 仓库设置设为 `true` 以启用浅层快照复制，如以下示例所示：

```bash
PUT /_snapshot/snap_repo
{
        "type": "s3",
        "settings": {
            "bucket": "test-bucket",
            "base_path": "daily-snaps",
            "remote_store_index_shallow_copy": true
        }
    }
```
{% include copy-curl.html %}

启用后，使用[快照 API]({{site.url}}{{site.baseurl}}/api-reference/snapshots/index/) 的所有请求对于所有快照将保持不变。启用该设置后，我们建议不要禁用该设置。这样做可能会影响数据持久性。

## 注意事项

在使用浅层复制快照之前，请考虑以下几点：

- 浅层复制快照仅适用于远程支持的索引。
- 集群中的所有节点必须使用 OpenSearch 2.10 或更高版本才能利用浅层复制快照。
- 使用浅层复制快照时，当前快照与上一个快照之间的 `incremental` 文件计数和大小为 `0`。
- 浅层复制快照内部不支持可搜索快照。
