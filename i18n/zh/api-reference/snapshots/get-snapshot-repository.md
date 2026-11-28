---
layout: default
title: 获取快照存储库
parent: 快照 API
nav_order: 2
---

# 获取快照存储库
**1.0 版本引入**
{: .label .label-purple }

检索有关快照存储库的信息。

要了解有关存储库的更多信息，请参阅[注册存储库]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore#register-repository)。

你还可以在快照创建期间和之后获取快照的详细信息。请参阅[获取快照状态]({{site.url}}{{site.baseurl}}/api-reference/snapshots/get-snapshot-status/)。
{: .note}

## 路径参数

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| repository | 字符串 | 要检索的快照存储库名称的逗号分隔列表。支持通配符（`*`）表达式，包括将通配符与以 `-` 开头的排除模式组合。 |

## 查询参数

| 参数 | 数据类型 | 描述 | 
:--- | :--- | :---
| local | 布尔值 | 是否从本地节点获取信息。可选，默认为 `false`。|
| cluster_manager_timeout | 时间 | 等待连接到主节点的时间量。可选，默认为 30 秒。 |

#### 示例请求

以下请求检索 `my-opensearch-repo` 存储库的信息：

````json
GET /_snapshot/my-opensearch-repo
````
{% include copy-curl.html %}

#### 示例响应

成功后，响应返回存储库信息。此示例是 `s3` 存储库类型。

````json
{
  "my-opensearch-repo" : {
    "type" : "s3",
    "settings" : {
      "bucket" : "my-open-search-bucket",
      "base_path" : "snapshots"
    }
  }
}
````

## 响应字段

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- | 
| type | 字符串 | 存储桶类型：`fs`（文件系统）或 `s3`（s3 存储桶） |
| bucket | 字符串 | S3 存储桶名称。 |
| base_path | 字符串 | 存储桶内存储快照的文件夹。 |
