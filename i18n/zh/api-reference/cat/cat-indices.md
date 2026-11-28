---
layout: default
title: CAT 索引操作
parent: CAT API
nav_order: 25
has_children: false
redirect_from:
- /opensearch/rest-api/cat/cat-indices/
---

# CAT 索引
**1.0 版本引入**
{: .label .label-purple }

CAT 索引操作列出与索引相关的信息，即它们使用了多少磁盘空间、有多少分片、健康状态等。

## 示例

```
GET _cat/indices?v
```
{% include copy-curl.html %}

要将信息限制为特定索引，请在查询后添加索引名称。

```
GET _cat/indices/<index>?v
```
{% include copy-curl.html %}

如果你想获取多个索引的信息，请用逗号分隔索引：

```json
GET _cat/indices/index1,index2,index3
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET _cat/indices/<index>
GET _cat/indices
```

## URL 参数

所有 URL 参数都是可选的。

除了[通用 URL 参数]({{site.url}}{{site.baseurl}}/api-reference/cat/index/)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
bytes | 字节大小 | 指定字节大小的单位。例如，`7kb` 或 `6gb`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。
health | 字符串 | 根据健康状态限制索引。支持的值为 `green`、`yellow` 和 `red`。
include_unloaded_segments | 布尔值 | 是否包含未加载到内存中的段的信息。默认为 false。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。
pri | 布尔值 | 是否仅返回主分片的信息。默认为 false。
time | 时间 | 指定时间单位。例如，`5d` 或 `7h`。有关更多信息，请参阅[支持的单位]({{site.url}}{{site.baseurl}}/opensearch/units/)。
expand_wildcards | 枚举 | 将通配符表达式展开为具体索引。用逗号组合多个值。支持的值为 `all`、`open`、`closed`、`hidden` 和 `none`。默认为 `open`。


## 响应

```json
health | status | index | uuid | pri | rep | docs.count | docs.deleted | store.size | pri.store.size
green  | open | movies | UZbpfERBQ1-3GSH2bnM3sg | 1 | 1 | 1 | 0 | 7.7kb | 3.8kb
```
