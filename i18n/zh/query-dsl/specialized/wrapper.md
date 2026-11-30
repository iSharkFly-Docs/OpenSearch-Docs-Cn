---

layout: default
title: Wrapper
parent: 专用查询
nav_order: 80
---

# Wrapper 查询

`wrapper` 查询允许您以 Base64 编码的 JSON 格式提交完整的查询。当查询必须嵌入到仅支持字符串值的上下文中时，这很有用。

仅在需要管理系统约束时使用此查询。为了可读性和可维护性，尽可能使用标准的基于 JSON 的查询更好。

## 示例

创建一个名为 `products` 的索引，并具有以下映射：

```json
PUT /products
{
  "mappings": {
    "properties": {
      "title": { "type": "text" }
    }
  }
}
```
{% include copy-curl.html %}

索引示例文档：

```json
POST /products/_bulk
{ "index": { "_id": 1 } }
{ "title": "Wireless headphones with noise cancellation" }
{ "index": { "_id": 2 } }
{ "title": "Bluetooth speaker" }
{ "index": { "_id": 3 } }
{ "title": "Over-ear headphones with rich bass" }
```
{% include copy-curl.html %}

将以下查询编码为 Base64 格式：

```bash
echo -n '{ "match": { "title": "headphones" } }' | base64
```
{% include copy.html %}

执行编码的查询：

```json
POST /products/_search
{
  "query": {
    "wrapper": {
      "query": "eyAibWF0Y2giOiB7ICJ0aXRsZSI6ICJoZWFkcGhvbmVzIiB9IH0="
    }
  }
}
```
{% include copy-curl.html %}

响应包含两个匹配的文档：

```json
{
  ...
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 0.20098841,
    "hits": [
      {
        "_index": "products",
        "_id": "1",
        "_score": 0.20098841,
        "_source": {
          "title": "Wireless headphones with noise cancellation"
        }
      },
      {
        "_index": "products",
        "_id": "3",
        "_score": 0.18459359,
        "_source": {
          "title": "Over-ear headphones with rich bass"
        }
      }
    ]
  }
}
```
