---
layout: default
title: CAT 计数
parent: CAT API
nav_order: 10
has_children: false
redirect_from:
- /opensearch/rest-api/cat/cat-count/

---

# CAT 计数
**1.0 版本引入**
{: .label .label-purple }

CAT 计数操作列出集群中的文档数量。

## 示例

```json
GET _cat/count?v
```
{% include copy-curl.html %}

要查看特定索引或别名中的文档数量，请在查询后添加索引或别名名称：

```json
GET _cat/count/<index_or_alias>?v
```
{% include copy-curl.html %}

如果你想获取多个索引或别名的信息，请用逗号分隔索引或别名名称：

```json
GET _cat/count/index_or_alias_1,index_or_alias_2,index_or_alias_3
```
{% include copy-curl.html %}

## 路径和 HTTP 方法

```
GET _cat/count?v
GET _cat/count/<index>?v
```

## URL 参数

所有 CAT 计数 URL 参数都是可选的。你可以指定任何[通用 URL 参数]({{site.url}}{{site.baseurl}}/api-reference/cat/index)。


## 响应

以下响应显示总体文档数为 1625：

```json
epoch      | timestamp | count
1624237738 | 01:08:58  | 1625
```
