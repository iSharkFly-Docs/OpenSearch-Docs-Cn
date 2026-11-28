---
layout: default
title: 关闭索引
parent: 索引 API
nav_order: 20
redirect_from:
  - /opensearch/rest-api/index-apis/close-index/
---

# 关闭索引
**1.0 版本引入**
{: .label .label-purple }

关闭索引 API 操作关闭索引。一旦索引关闭，你就无法向其添加数据或搜索索引中的任何数据。

#### 示例

```json
POST /sample-index/_close
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
POST /<index-name>/_close
```

## URL 参数

所有参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
&lt;index-name&gt; | 字符串 | 要关闭的索引。可以是多个索引名称的逗号分隔列表。使用 `_all` 或 * 关闭所有索引。
allow_no_indices | 布尔值 | 是否忽略不匹配任何索引的通配符。默认为 true。
expand_wildcards | 字符串 | 将通配符表达式扩展到不同的索引。用逗号组合多个值。可用值为 all（匹配所有索引）、open（匹配打开的索引）、closed（匹配关闭的索引）、hidden（匹配隐藏索引）和 none（不接受通配符表达式）。默认为 open。
ignore_unavailable | 布尔值 | 如果为 true，OpenSearch 不搜索缺失或关闭的索引。默认为 false。
wait_for_active_shards | 字符串 | 指定 OpenSearch 处理请求之前必须可用的活动分片数。默认为 1（仅主分片）。设置为 all 或正整数。大于 1 的值需要副本。例如，如果你指定值为 3，则索引必须在两个额外节点上分布有两个副本才能使请求成功。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间。默认为 `30s`。
timeout | 时间 | 等待集群响应的时间。默认为 `30s`。


## 响应
```json
{
  "acknowledged": true,
  "shards_acknowledged": true,
  "indices": {
    "sample-index1": {
      "closed": true
    }
  }
}
```
