---
layout: default
title: 索引别名
nav_order: 10
has_children: false
redirect_from:
  - /opensearch/index-alias/
  - /im-plugin/index-alias/
---

# 索引别名

别名是一个或多个索引的虚拟指针。使用别名可以让你无需更改代码即可更改索引，简化大型数据集的管理，并减少对生产停机时间的担忧。

以下是几种使用别名的方式：

- 如果你处理时间序列数据且需要在每天、每周或每月轮换索引，可以使用别名指向当前的写入索引，然后在每次轮换时更新别名。
- 如果你需要重新索引数据或从一个索引迁移数据到另一个索引，可以使用别名将流量无缝切换到新索引。

---

#### 目录
1. TOC
{:toc}


---

## 创建别名

要在创建索引期间创建别名，请在 `aliases` 属性中指定它们：

```json
PUT my-index
{
  "aliases": {
    "my-alias": {}
  }
}
```
{% include copy-curl.html %}

这创建了一个名为 `my-alias` 的别名，指向索引 `my-index`。

你也可以使用别名 API 在现有索引上创建别名：

```json
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "my-index",
        "alias": "my-alias"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 查看别名

要列出指向指定索引的所有别名，请使用以下请求：

```json
GET my-index/_alias
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "my-index": {
    "aliases": {
      "my-alias": {}
    }
  }
}
```

要获取关于特定别名及其相关索引的信息：

```json
GET _alias/my-alias
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "my-index": {
    "aliases": {
      "my-alias": {}
      }
   }
}
```

## 删除别名

要从索引中删除一个或多个别名：

```json
POST _aliases
{
  "actions": [
    {
      "remove": {
        "index": "my-index",
        "alias": "my-alias"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 修改别名

原子操作对于更新别名而不停机特别有用。你可以在同一操作中添加和删除别名，使索引切换无缝进行：

```json
POST _aliases
{
  "actions": [
    {
      "remove": {
        "index": "my-index",
        "alias": "my-alias"
      }
    },
    {
      "add": {
        "index": "my-index-2",
        "alias": "my-alias"
      }
    }
  ]
}
```
{% include copy-curl.html %}

这个请求原子地将 `my-alias` 从 `my-index` 更新到 `my-index-2`。

## 添加过滤器

你可以使用过滤器创建索引数据的不同视图。这种*过滤别名*让你可以通过将过滤器与别名关联来将搜索限制在索引数据的子集。

以下请求创建一个带有过滤器的别名，只返回 `status` 字段值为 `published` 的文档：

```json
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "my-index",
        "alias": "published-articles",
        "filter": {
          "term": {
            "status": "published"
          }
        }
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 路由

你可以使用别名上的路由来限制特定分片。结合过滤别名使用，可以在搜索特定数据时减少搜索延迟。

```json
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "my-index",
        "alias": "my-alias",
        "routing": "my-routing-value"
      }
    }
  ]
}
```
{% include copy-curl.html %}

你可以使用 `search_routing` 和 `index_routing` 为搜索和索引操作指定不同的路由值：

```json
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "my-index",
        "alias": "my-alias",
        "search_routing": "search-routing-value",
        "index_routing": "index-routing-value"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 写入索引

如果一个别名指向多个索引，你可以通过设置 `is_write_index` 为 `true` 来指定一个索引作为写入索引。这让你可以在别名上执行写入操作，而 OpenSearch 将文档路由到写入索引：

```json
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "my-index",
        "alias": "my-alias",
        "is_write_index": true
      }
    },
    {
      "add": {
        "index": "my-index-2",
        "alias": "my-alias"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 隐藏索引

默认情况下，别名匹配所有索引，包括隐藏索引。要从别名中排除隐藏索引，请将 `expand_wildcards` 参数设置为 `open`：

```json
GET my-alias/_search?expand_wildcards=open
```
{% include copy-curl.html %}

## 别名 API 参数

别名 API 操作接受以下参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`index` | 字符串 | 要与别名关联的索引名称或通配符表达式。必需。
`alias` | 字符串 | 别名的名称。必需。
`filter` | 对象 | 用于限制文档的过滤器查询。可选。
`is_hidden` | 布尔值 | 如果为 `true`，则隐藏别名。可选。默认为 `false`。
`is_write_index` | 布尔值 | 如果为 `true`，则将索引设置为别名的写入索引。可选。默认为 `false`。
`must_exist` | 布尔值 | 如果为 `true`，则别名的索引或索引必须存在才能执行操作。可选。默认为 `false`。
`routing` | 字符串 | 搜索和索引操作的路由值。可选。
`search_routing` | 字符串 | 搜索操作的路由值。可选。
`index_routing` | 字符串 | 索引操作的路由值。可选。
