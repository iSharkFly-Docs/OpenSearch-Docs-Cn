---
layout: default
title: Geopolygon
parent: 地理和 xy 查询
nav_order: 30
---

# Geopolygon 查询

geopolygon 查询返回包含位于指定多边形内的地理点的文档。如果文档包含多个地理点，只要至少有一个地理点匹配查询，该文档就会匹配查询。

多边形由坐标形式的顶点列表指定。与为地理形状字段指定多边形不同，多边形不必闭合（不需要将第一个和最后一个点指定为相同）。尽管点不必按顺时针或逆时针顺序排列，但建议您按这两种顺序之一列出它们。这将确保捕获正确的多边形。

搜索的文档字段必须映射为 `geo_point`。
{: .note}

## 示例

创建一个映射，将 `point` 字段映射为 `geo_point`：

```json
PUT /testindex1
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
    "lat": 73.71,
    "lon": 41.32
  }
}
```
{% include copy-curl.html %}

搜索 `point` 对象位于指定 `geo_polygon` 内的文档：

```json
GET /testindex1/_search
{
  "query": {
    "bool": {
      "must": {
        "match_all": {}
      },
      "filter": {
        "geo_polygon": {
          "point": {
            "points": [
              { "lat": 74.5627, "lon": 41.8645 },
              { "lat": 73.7562, "lon": 42.6526 },
              { "lat": 73.3245, "lon": 41.6189 },
              { "lat": 74.0060, "lon": 40.7128 }
           ]
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

前面请求中指定的多边形是下图中描绘的四边形。匹配的文档位于此四边形内。四边形顶点的坐标以 `(纬度, 经度)` 格式指定。

![在指定的四边形内搜索点]({{site.url}}{{site.baseurl}}/images/geopolygon-query.png)

响应包含匹配的文档：

```json
{
  "took": 6,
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
            "lat": 73.71,
            "lon": 41.32
          }
        }
      }
    ]
  }
}
```

在前面的搜索请求中，您以顺时针顺序指定了多边形顶点：

```json
"geo_polygon": {
    "point": {
    "points": [
        { "lat": 74.5627, "lon": 41.8645 },
        { "lat": 73.7562, "lon": 42.6526 },
        { "lat": 73.3245, "lon": 41.6189 },
        { "lat": 74.0060, "lon": 40.7128 }
    ]
    }
}
```

或者，您可以以逆时针顺序指定顶点：

```json
"geo_polygon": {
    "point": {
    "points": [
        { "lat": 74.5627, "lon": 41.8645 },
        { "lat": 74.0060, "lon": 40.7128 },
        { "lat": 73.3245, "lon": 41.6189 },
        { "lat": 73.7562, "lon": 42.6526 }
    ]
    }
}
```

结果查询响应包含相同的匹配文档。

但是，如果您以以下顺序指定顶点：

```json
"geo_polygon": {
    "point": {
    "points": [
        { "lat": 74.5627, "lon": 41.8645 },
        { "lat": 74.0060, "lon": 40.7128 },
        { "lat": 73.7562, "lon": 42.6526 },
        { "lat": 73.3245, "lon": 41.6189 }
    ]
    }
}
```

响应不返回任何结果。

## 参数

Geopolygon 查询接受以下参数。

参数 | 数据类型 | 描述
:--- | :--- | :--- 
`_name` | String | 过滤器的名称。可选。
`validation_method` | String | 验证方法。有效值为 `IGNORE_MALFORMED`（接受具有无效坐标的地理点）、`COERCE`（尝试将坐标强制转换为有效值）和 `STRICT`（当坐标无效时返回错误）。可选。默认值为 `STRICT`。
`ignore_unmapped` | Boolean | 指定是否忽略未映射的字段。如果设置为 `true`，则查询不会返回包含未映射字段的任何文档。如果设置为 `false`，则在字段未映射时会抛出异常。可选。默认值为 `false`。

## 接受的格式

您可以在索引文档和搜索文档时以地理点字段类型接受的任何[格式]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/geo-point#formats)指定地理点坐标。
