---
layout: default
title: 注册快照存储库
parent: 快照 API
nav_order: 1
---

# 注册或更新快照存储库
**1.0 版本引入**
{: .label .label-purple }

你可以使用快照 API 注册新的存储库来存储快照或更新现有存储库的信息。

有两种类型的快照存储库：

* 文件系统（`fs`）：有关创建 `fs` 存储库的说明，请参阅[注册存储库共享文件系统]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/snapshots/snapshot-restore/#shared-file-system)。

* Amazon Simple Storage Service（Amazon S3）存储桶（`s3`）：有关创建 `s3` 存储库的说明，请参阅[注册存储库 Amazon S3]({{site.url}}{{site.baseurl}}/tuning-your-cluster/availability-and-recovery/snapshots/snapshot-restore/#amazon-s3)。

有关创建存储库的说明，请参阅[注册存储库]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore#register-repository)。

## 路径和 HTTP 方法

```
POST /_snapshot/my-first-repo/ 
PUT /_snapshot/my-first-repo/
```

## 路径参数

参数 | 数据类型 | 描述
:--- | :--- | :---
repository | 字符串 | 存储库名称 |

## 请求参数

请求参数取决于存储库类型：`fs` 或 `s3`。

### fs 存储库

请求字段 | 描述
:--- | :---
`location` | 快照的文件系统目录，例如文件服务器的挂载目录或 Samba 共享。必须可供所有节点访问。必需。
`chunk_size` | 在快照操作期间将大文件分成块（例如 `64mb`、`1gb`），这对云存储提供商很重要，对共享文件系统则不太重要。默认为 `null`（无限制）。可选。
`compress` | 是否压缩元数据文件。此设置不影响数据文件，根据索引设置，数据文件可能已被压缩。默认为 `false`。可选。
`max_restore_bytes_per_sec` | 快照恢复的最大速率。默认为每秒 40 MB（`40m`）。可选。
`max_snapshot_bytes_per_sec` | 快照创建的最大速率。默认为每秒 40 MB（`40m`）。可选。
`remote_store_index_shallow_copy` | 布尔值 | 确定远程存储索引的快照是否作为浅拷贝捕获。默认为 `false`。
`readonly` | 存储库是否为只读。在从一个集群（注册时 `"readonly": false`）迁移到另一个集群（注册时 `"readonly": true`）时很有用。可选。

#### 示例请求

以下示例使用本地目录 `/mnt/snapshots` 作为 `location` 注册 `fs` 存储库。

```json
PUT /_snapshot/my-fs-repository
{
  "type": "fs",
  "settings": {
    "location": "/mnt/snapshots"
  }
}
```
{% include copy-curl.html %}

#### s3 存储库

请求字段 | 描述
:--- | :---
`base_path` | 存储桶内要存储快照的路径（例如 `my/snapshot/directory`）。可选。如果未指定，快照存储在 S3 存储桶根目录。
`bucket` | S3 存储桶的名称。必需。
`buffer_size` | 超过此阈值后，块（`chunk_size` 大小）应分成片段（`buffer_size` 大小）并使用不同的 API 发送到 S3。默认为两个值中较小的一个：100 MB 或 Java 堆的 5%。有效值在 `5mb` 和 `5gb` 之间。我们不建议更改此选项。
`canned_acl` | S3 有几种[预设 ACL](https://docs.aws.amazon.com/AmazonS3/latest/dev/acl-overview.html#canned-acl)，`repository-s3` 插件可以在 S3 中创建对象时添加到对象。默认为 `private`。可选。
`chunk_size` | 在快照操作期间将文件分成块（例如 `64mb`、`1gb`），这对云存储提供商很重要，对共享文件系统则不太重要。默认为 `1gb`。可选。
`client` | 指定客户端设置（例如 `s3.client.default.access_key`）时，可以使用 `default` 以外的字符串（例如 `s3.client.backup-role.access_key`）。如果使用了备用名称，请更改此值以匹配。默认值和推荐值为 `default`。可选。
`compress` | 是否压缩元数据文件。此设置不影响数据文件，根据索引设置，数据文件可能已被压缩。默认为 `false`。可选。
`disable_chunked_encoding` | 禁用分块编码以兼容某些存储服务。默认为 `false`。可选。
`max_restore_bytes_per_sec` | 快照恢复的最大速率。默认为每秒 40 MB（`40m`）。可选。
`max_snapshot_bytes_per_sec` | 快照创建的最大速率。默认为每秒 40 MB（`40m`）。可选。
`readonly` | 存储库是否为只读。在从一个集群（注册时 `"readonly": false`）迁移到另一个集群（注册时 `"readonly": true`）时很有用。可选。
`remote_store_index_shallow_copy` | 布尔值 | 远程存储索引的快照是否作为浅拷贝捕获。默认为 `false`。
`server_side_encryption` | 是否加密 S3 存储桶中的快照文件。此设置使用带有 S3 管理密钥的 AES-256。请参阅[使用服务器端加密保护数据](https://docs.aws.amazon.com/AmazonS3/latest/dev/serv-side-encryption.html)。默认为 false。可选。
`storage_class` | 指定快照文件的 [S3 存储类](https://docs.aws.amazon.com/AmazonS3/latest/dev/storage-class-intro.html)。默认为 `standard`。不要使用 `glacier` 和 `deep_archive` 存储类。可选。

对于 `base_path` 参数，输入 S3 存储桶详细信息时不要输入 `s3://` 前缀。只需要存储桶名称。
{: .note}

#### 示例请求

以下请求在名为 `my-open-search-bucket` 的现有存储桶中注册一个名为 `my-opensearch-repo` 的新 S3 存储库。默认情况下，所有快照都存储在 `my/snapshot/directory` 中。

```json
PUT /_snapshot/my-opensearch-repo
{
  "type": "s3",
  "settings": {
    "bucket": "my-open-search-bucket",
    "base_path": "my/snapshot/directory"
  }
}
```
{% include copy-curl.html %}

#### 示例响应

成功后，返回以下 JSON 对象：

```json
{
  "acknowledged": true
}
```

要验证存储库已注册，请使用[获取快照存储库]({{site.url}}{{site.baseurl}}/api-reference/snapshots/get-snapshot-repository) API，将存储库名称作为 `repository` 路径参数传递。
{: .note}
