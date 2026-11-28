---
layout: default
title: 删除快照存储库
parent: 快照 API
nav_order: 3
---

# 删除快照存储库配置
**1.0 版本引入**
{: .label .label-purple }

 删除快照存储库配置。
 
 OpenSearch 中的存储库只是一个配置，它将存储库名称映射到类型（文件系统或 s3 存储库）以及取决于类型的其他信息。配置由文件系统位置或 s3 存储桶支持。当你调用 API 时，物理文件系统或 s3 存储桶本身不会被删除。只有配置被删除。

 要了解有关存储库的更多信息，请参阅[注册或更新快照存储库]({{site.url}}{{site.baseurl}}/api-reference/snapshots/create-repository)。

## 路径参数

参数 | 数据类型 | 描述
:--- | :--- | :---
repository | 字符串 | 要删除的存储库。 |

#### 示例请求

以下请求删除 `my-opensearch-repo` 存储库：

````json
DELETE _snapshot/my-opensearch-repo
````
{% include copy-curl.html %}

#### 示例响应

成功后，响应返回以下 JSON 对象：

````json
{
  "acknowledged" : true
}
````

要验证存储库已删除，请使用[获取快照存储库]({{site.url}}{{site.baseurl}}/api-reference/snapshots/get-snapshot-repository) API，将存储库名称作为 `repository` 路径参数传递。
{: .note}
