---
layout: default
title: Geodistance
parent: 地理和 xy 查询
nav_order: 20
---

# Geodistance 查询

geodistance 查询返回包含地理点的文档，这些地理点位于与提供的地理点指定距离内。如果文档包含多个地理点，只要至少有一个地理点匹配查询，该文档就会匹配查询。

搜索的文档字段必须映射为 `geo_point`。
{: .note}

## 示例

创建一个映射，将 `point` 字段映射为 `geo_point`：

```json
PUT testindex1
{
  "mappings": {
    "properties": {
      "point": {
        "type": "geo_point"
      }
    }
  }
}
```
{% include copy-curl.html %}

索引一个地理点，指定其纬度和经度：

```json
PUT testindex1/_doc/1
{
  "point": { 
    "lat": 74.00,
    "lon": 40.71
  }
}
```
{% include copy-curl.html %}

搜索 `point` 对象距离指定 `point` 在指定 `distance` 内的文档：

```json
GET /testindex1/_search
{
  "query": {
    "bool": {
      "must": {
        "match_all": {}
      },
      "filter": {
        "geo_distance": {
          "distance": "50mi",
          "point": {
            "lat": 73.5,
            "lon": 40.5
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

响应包含匹配的文档：

```json
{
  "took": 5,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "testindex1",
        "_id": "1",
        "_score": 1,
        "_source": {
          "point": {
            "lat": 74,
            "lon": 40.71
          }
        }
      }
    ]
  }
}
```

## 参数

Geodistance 查询接受以下参数。

参数 | 数据类型 | 描述
:--- | :--- | :--- 
`_name` | String | 过滤器的名称。可选。
`distance` | String | 匹配点的距离范围。此距离是以指定点为中心的圆的半径。有关支持的距离单位，请参阅 [Distance units]({{site.url}}{{site.baseurl}}/api-reference/units/#distance-units)。必需。
`distance_type` | String | 指定如何计算距离。有效值为 `arc` 或 `plane`（更快但对于长距离或靠近极点的点不准确）。可选。默认值为 `arc`。
`validation_method` | String | 验证方法。有效值为 `IGNORE_MALFORMED`（接受具有无效坐标的地理点）、`COERCE`（尝试将坐标强制转换为有效值）和 `STRICT`（当坐标无效时返回错误）。可选。默认值为 `STRICT`。
`ignore_unmapped` | Boolean | 指定是否忽略未映射的字段。如果设置为 `true`，则查询不会返回包含未映射字段的任何文档。如果设置为 `false`，则在字段未映射时会抛出异常。可选。默认值为 `false`。

## 接受的格式

您可以在索引文档和搜索文档时以地理点字段类型接受的任何[格式]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/geo-point#formats)指定地理点坐标。
