---
layout: default
title: 别名
parent: 索引 API
nav_order: 5
redirect_from: 
 - /opensearch/rest-api/alias/
 - /api-reference/alias/
---

# 别名
**1.0 版本引入**
{: .label .label-purple }

别名是一个虚拟指针，你可以使用它来引用一个或多个索引。创建和更新别名是原子操作，因此你可以重新索引数据并将别名指向它而不会有任何停机时间。


## 示例

```json
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "movies",
        "alias": "movies-alias1"
      }
    },
    {
      "remove": {
        "index": "old-index",
        "alias": "old-index-alias"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
POST _aliases
```

## URL 参数

所有别名参数都是可选的。

参数 | 数据类型 | 描述
:--- | :--- | :---
cluster_manager_timeout | 时间 | 等待集群管理器节点响应的时间量。默认为 `30s`。
timeout | 时间 | 等待集群响应的时间量。默认为 `30s`。

## 请求正文

在请求正文中，你需要指定要执行的操作、别名名称以及要与别名关联的索引。其他字段是可选的。

字段 | 数据类型 | 描述 | 必需
:--- | :--- | :--- | :---
actions | 数组 | 你要对索引执行的操作集。有效选项为：`add`、`remove` 和 `remove_index`。数组中必须至少有一个操作。 | 是
add | 不适用 | 向指定索引添加别名。 | 否
remove | 不适用 | 从指定索引删除别名。 | 否
remove_index | 不适用 | 删除索引。 | 否
index | 字符串 | 要与别名关联的索引名称。支持通配符表达式。 | 如果正文中未提供 `indices` 字段，则为是
indices | 数组 | 要与别名关联的索引名称数组。 | 如果正文中未提供 `index` 字段，则为是
alias | 字符串 | 别名的名称。 | 如果正文中未提供 `aliases` 字段，则为是
aliases | 数组 | 别名名称数组。 | 如果正文中未提供 `alias` 字段，则为是
filter | 对象 | 与别名一起使用的过滤器，使别名指向索引的过滤部分。 | 否
is_hidden | 布尔值 | 指定别名是否应从包含通配符表达式的结果中隐藏 | 否
must_exist | 布尔值 | 指定要删除的别名是否必须存在。 | 否
is_write_index | 布尔值 | 指定索引是否应为写入索引。一个别名一次只能有一个写入索引。如果向链接到多个索引的别名提交写入请求，OpenSearch 仅在写入索引上执行请求。 | 否
routing | 字符串 | 用于为特定操作分配自定义值到分片。 | 否
index_routing | 字符串 | 仅为索引操作分配自定义值到分片。 | 否
search_routing | 字符串 | 仅为搜索操作分配自定义值到分片。 | 否

## 响应

```json
{
    "acknowledged": true
}
```

有关更多别名 API 操作，请参阅[索引别名]({{site.url}}{{site.baseurl}}/opensearch/index-alias/)。
