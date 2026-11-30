---
layout: default
title: Geoshape
parent: 地理和 xy 查询
nav_order: 40
---

# Geoshape 查询

使用 geoshape 查询来搜索包含 [geopoint]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/geo-point/) 或 [geoshape]({{site.url}}{{site.baseurl}}/opensearch/supported-field-types/geo-shape/) 字段的文档。您可以使用[在查询中定义的地理形状](#使用新的形状定义)过滤文档，或使用[预索引的地理形状](#使用预索引的形状定义)。

搜索的文档字段必须映射为 `geo_point` 或 `geo_shape`。
{: .note}

## 空间关系

当您向 geoshape 查询提供地理形状时，文档中的 geopoint 和 geoshape 字段将使用以下空间关系与提供的形状进行匹配。

关系 | 描述 | 支持的地理字段类型
:--- | :--- | :--- 
`INTERSECTS` | （默认）匹配地理点或地理形状与查询中提供的形状相交的文档。 | `geo_point`、`geo_shape`
`DISJOINT` | 匹配地理形状与查询中提供的形状不相交的文档。 | `geo_shape`
`WITHIN` | 匹配地理形状完全在查询中提供的形状内的文档。 | `geo_shape`
`CONTAINS` | 匹配地理形状完全包含查询中提供的形状的文档。 | `geo_shape`

## 在 geoshape 查询中定义形状

您可以通过[在查询时提供新的形状定义](#使用新的形状定义)或[引用预索引在另一个索引中的形状名称](#使用预索引的形状定义)来定义用于过滤文档的形状。

## 使用新的形状定义

要向 geoshape 查询提供新形状，请在 `geo_shape` 字段中定义它。您可以使用 [GeoJSON 格式](https://geojson.org/)或 [Well-Known Text (WKT) 格式](https://docs.opengeospatial.org/is/12-063r5/12-063r5.html)定义地理形状。

以下示例说明了如何搜索包含与查询时定义的地理形状匹配的地理形状的文档。

### 步骤 1：创建索引

首先，创建一个索引并将 `location` 字段映射为 `geo_shape`：

```json
PUT /testindex
{
  "mappings": {
    "properties": {
      "location": {
        "type": "geo_shape"
      }
    }
  }
}
```
{% include copy-curl.html %}

### 步骤 2：索引文档

索引一个包含点的文档和另一个包含多边形的文档：

```json
PUT testindex/_doc/1
{
  "location": {
    "type": "point",
    "coordinates": [ 73.0515, 41.5582 ]
  }
}
```
{% include copy-curl.html %}

```json
PUT testindex/_doc/2
{
  "location": {
    "type": "polygon",
    "coordinates": [
      [
        [
          73.0515,
          41.5582
        ],
        [
          72.6506,
          41.5623
        ],
        [
          72.6734,
          41.7658
        ],
        [
          73.0515,
          41.5582
        ]
      ]
    ]
  }
}
```
{% include copy-curl.html %}

### 步骤 3：运行 geoshape 查询

最后，定义一个地理形状来过滤文档。以下部分说明了如何在查询中提供各种地理形状。有关各种地理形状格式的更多信息，请参阅 [Geoshape 字段类型]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/geo-shape/)。

#### Envelope

[`envelope`]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/geo-shape#envelope) 是 `[[minLon, maxLat], [maxLon, minLat]]` 格式的边界矩形。搜索包含与提供的 envelope 相交的地理形状字段的文档：

```json
GET /testindex/_search
{
  "query": {
    "geo_shape": {
      "location": {
        "shape": {
          "type": "envelope",
          "coordinates": [
            [
              71.0589,
              42.3601
            ],
            [
              74.006,
              40.7128
            ]
          ]
        },
        "relation": "WITHIN"
      }
    }
  }
}
```
{% include copy-curl.html %}

响应包含两个文档：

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
      "value": 2,
      "relation": "eq"
    },
    "max_score": 0,
    "hits": [
      {
        "_index": "testindex",
        "_id": "1",
        "_score": 0,
        "_source": {
          "location": {
            "type": "point",
            "coordinates": [
              73.0515,
              41.5582
            ]
          }
        }
      },
      {
        "_index": "testindex",
        "_id": "2",
        "_score": 0,
        "_source": {
          "location": {
            "type": "polygon",
            "coordinates": [
              [
                [
                  73.0515,
                  41.5582
                ],
                [
                  72.6506,
                  41.5623
                ],
                [
                  72.6734,
                  41.7658
                ],
                [
                  73.0515,
                  41.5582
                ]
              ]
            ]
          }
        }
      }
    ]
  }
}
```

#### Point

搜索地理形状字段包含提供的点的文档：

```json
GET /testindex/_search
{
  "query": {
    "geo_shape": {
      "location": {
        "shape": {
          "type": "point",
          "coordinates": [
            72.8000, 
            41.6300
          ]
        },
        "relation": "CONTAINS"
      }
    }
  }
}
```
{% include copy-curl.html %}

#### Linestring

搜索地理形状字段与提供的 linestring 不相交的文档：

```json
GET /testindex/_search
{
  "query": {
    "geo_shape": {
      "location": {
        "shape": {
          "type": "linestring",
          "coordinates": [[74.0060, 40.7128], [71.0589, 42.3601]]
        },
        "relation": "DISJOINT"
      }
    }
  }
}
```
{% include copy-curl.html %}

Linestring geoshape 查询不支持 `WITHIN` 关系。
{: .note}

#### Polygon

在 GeoJSON 格式中，您必须以逆时针顺序列出多边形的顶点，并关闭多边形使第一个顶点和最后一个顶点相同。

搜索地理形状字段在提供的多边形内的文档：

```json
GET /testindex/_search
{
  "query": {
    "geo_shape": {
      "location": {
        "shape": {
          "type": "polygon",
          "coordinates": [
            [
              [74.0060, 40.7128], 
              [73.7562, 42.6526], 
              [71.0589, 42.3601], 
              [74.0060, 40.7128]
            ]
          ]
        },
        "relation": "WITHIN"
      }
    }
  }
}
```
{% include copy-curl.html %}

#### Multipoint

搜索地理形状字段与提供的点不相交的文档：

```json
GET /testindex/_search
{
  "query": {
    "geo_shape": {
      "location": {
        "shape": {
          "type": "multipoint",
          "coordinates" : [
            [74.0060, 40.7128], 
            [71.0589, 42.3601]
          ]
        },
        "relation": "DISJOINT"
      }
    }
  }
}
```
{% include copy-curl.html %}

#### Multilinestring

搜索地理形状字段与提供的线不相交的文档：

```json
GET /testindex/_search
{
  "query": {
    "geo_shape": {
      "location": {
        "shape": {
          "type": "multilinestring",
          "coordinates" : [
            [[74.0060, 40.7128], [71.0589, 42.3601]],
            [[73.7562, 42.6526], [72.6734, 41.7658]]
          ]
        },
        "relation": "disjoint"
      }
    }
  }
}
```
{% include copy-curl.html %}

Multilinestring geoshape 查询不支持 `WITHIN` 关系。
{: .note}

#### Multipolygon

搜索地理形状字段在提供的 multipolygon 内的文档：

```json
GET /testindex/_search
{
  "query": {
    "geo_shape": {
      "location": {
        "shape": {
          "type" : "multipolygon",
          "coordinates" : [
          [
            [
              [74.0060, 40.7128], 
              [73.7562, 42.6526], 
              [71.0589, 42.3601], 
              [74.0060, 40.7128]
            ],
            [
              [73.0515, 41.5582], 
              [72.6506, 41.5623], 
              [72.6734, 41.7658], 
              [73.0515, 41.5582]
            ]
          ],
          [
            [
              [73.9146, 40.8252], 
              [73.8871, 41.0389], 
              [73.6853, 40.9747], 
              [73.9146, 40.8252]
            ]
          ]
        ]
        },
        "relation": "WITHIN"
      }
    }
  }
}
```
{% include copy-curl.html %}

#### Geometry collection

搜索地理形状字段在提供的多边形内的文档：

```json
GET /testindex/_search
{
  "query": {
    "geo_shape": {
      "location": {
        "shape": {
          "type": "geometrycollection",
          "geometries": [
            {
              "type": "polygon",
              "coordinates": [[
                [74.0060, 40.7128], 
                [73.7562, 42.6526], 
                [71.0589, 42.3601], 
                [74.0060, 40.7128]
              ]]
            },
            {
              "type": "polygon",
              "coordinates": [[
                [73.0515, 41.5582], 
                [72.6506, 41.5623], 
                [72.6734, 41.7658], 
                [73.0515, 41.5582]
              ]]
            }
          ]
        },
        "relation": "WITHIN"
      }
    }
  }
}
```
{% include copy-curl.html %}

包含 linestring 或 multilinestring 的 geometry collection 的 geoshape 查询不支持 `WITHIN` 关系。
{: .note}

## 使用预索引的形状定义

在构建 geoshape 查询时，您还可以引用预索引在另一个索引中的形状名称。使用此方法，您可以在索引时定义地理形状，并在搜索时通过名称引用它。

您可以使用 [GeoJSON](https://geojson.org/) 或 [Well-Known Text (WKT)](https://docs.opengeospatial.org/is/12-063r5/12-063r5.html) 格式定义预索引的地理形状。有关各种地理形状格式的更多信息，请参阅 [Geoshape 字段类型]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/geo-shape/)。

`indexed_shape` 对象支持以下参数。

参数 | 必需/可选 | 描述
:--- | :--- | :---
`id` | 必需 | 包含预索引形状的文档的文档 ID。
`index` | 可选 | 包含预索引形状的索引名称。默认值为 `shapes`。
`path` | 可选 | 包含预索引形状的字段名称（作为路径）。默认值为 `shape`。
`routing` | 可选 | 包含预索引形状的文档的路由值。如果形状文档使用自定义路由值进行索引，则为必需。

以下示例说明了如何引用预索引在另一个索引中的形状名称。在此示例中，索引 `pre-indexed-shapes` 包含定义边界的形状，索引 `testindex` 包含针对这些边界进行检查的形状。

首先，创建 `pre-indexed-shapes` 索引并将此索引的 `boundaries` 字段映射为 `geo_shape`：

```json
PUT /pre-indexed-shapes
{
  "mappings": {
    "properties": {
      "boundaries": {
        "type": "geo_shape",
        "orientation" : "left"
      }
    }
  }
}
```
{% include copy-curl.html %}

有关为多边形指定不同顶点方向的更多信息，请参阅 [Polygon]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/geo-shape/#polygon)。

将指定搜索边界的多边形索引到 `pre-indexed-shapes` 索引中。多边形的 ID 为 `search_triangle`。在此示例中，您将以 WKT 格式索引多边形：

```json
PUT /pre-indexed-shapes/_doc/search_triangle
{
  "boundaries": 
    "POLYGON ((74.0060 40.7128, 71.0589 42.3601, 73.7562 42.6526, 74.0060 40.7128))"
}
```
{% include copy-curl.html %}

如果您尚未这样做，请将一个包含点的文档和另一个包含多边形的文档索引到 `testindex` 索引中：

```json
PUT /testindex/_doc/1
{
  "location": {
    "type": "point",
    "coordinates": [ 73.0515, 41.5582 ]
  }
}
```
{% include copy-curl.html %}

```json
PUT /testindex/_doc/2
{
  "location": {
    "type": "polygon",
    "coordinates": [
      [
        [
          73.0515,
          41.5582
        ],
        [
          72.6506,
          41.5623
        ],
        [
          72.6734,
          41.7658
        ],
        [
          73.0515,
          41.5582
        ]
      ]
    ]
  }
}
```
{% include copy-curl.html %}

搜索地理形状在 `search_triangle` 内的文档：

```json
GET /testindex/_search
{
  "query": {
    "bool": {
      "must": {
        "match_all": {}
      },
      "filter": {
        "geo_shape": {
          "location": {
            "indexed_shape": {
              "index": "pre-indexed-shapes",
              "id": "search_triangle",
              "path": "boundaries"
            },
            "relation": "WITHIN"
          }
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

响应包含两个文档：

```json
{
  "took": 11,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 2,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "testindex",
        "_id": "1",
        "_score": 1,
        "_source": {
          "location": {
            "type": "point",
            "coordinates": [
              73.0515,
              41.5582
            ]
          }
        }
      },
      {
        "_index": "testindex",
        "_id": "2",
        "_score": 1,
        "_source": {
          "location": {
            "type": "polygon",
            "coordinates": [
              [
                [
                  73.0515,
                  41.5582
                ],
                [
                  72.6506,
                  41.5623
                ],
                [
                  72.6734,
                  41.7658
                ],
                [
                  73.0515,
                  41.5582
                ]
              ]
            ]
          }
        }
      }
    ]
  }
}
```

## 查询地理点

您还可以使用 geoshape 查询来搜索包含地理点的文档。

地理点字段上的 geoshape 查询仅支持默认的 `INTERSECTS` 空间关系，因此您不需要提供 `relation` 参数。
{: .note}

{: .important }
> 地理点字段上的 geoshape 查询不支持以下地理形状：
> 
> - 点
> - 线串
> - 多点
> - 多线串
> - 包含上述地理形状类型之一的几何集合

创建一个映射，其中 `location` 是 `geo_point`：

```json
PUT /testindex1
{
  "mappings": {
    "properties": {
      "location": {
        "type": "geo_point"
      }
    }
  }
}
```
{% include copy-curl.html %}

将两个点索引到索引中。在此示例中，您将以字符串形式提供地理点坐标：

```json
PUT /testindex1/_doc/1
{
  "location": "41.5623, 72.6506"
}
```
{% include copy-curl.html %}

```json
PUT /testindex1/_doc/2
{
  "location": "76.0254, 39.2467" 
}
```
{% include copy-curl.html %}

有关以各种格式提供地理点坐标的信息，请参阅 [格式]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/geo-point/#formats)。

搜索与提供的多边形相交的地理点：

```json
GET /testindex1/_search
{
  "query": {
    "geo_shape": {
      "location": {
        "shape": {
          "type": "polygon",
          "coordinates": [
            [
              [74.0060, 40.7128], 
              [73.7562, 42.6526], 
              [71.0589, 42.3601], 
              [74.0060, 40.7128]
            ]
          ]
        }
      }
    }
  }
}

```
{% include copy-curl.html %}

响应返回文档 1：

```json
{
  "took": 21,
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
    "max_score": 0,
    "hits": [
      {
        "_index": "testindex1",
        "_id": "1",
        "_score": 0,
        "_source": {
          "location": "41.5623, 72.6506"
        }
      }
    ]
  }
}
```

请注意，当您索引地理点时，您以 `"纬度, 经度"` 格式指定了它们的坐标。当您搜索匹配的文档时，坐标数组为 `[经度, 纬度]` 格式。因此，文档 1 在结果中返回，但文档 2 没有。

## 参数

Geoshape 查询接受以下参数。

参数 | 数据类型 | 描述
:--- | :--- | :--- 
`ignore_unmapped` | Boolean | 指定是否忽略未映射的字段。如果设置为 `true`，则查询不会返回包含未映射字段的任何文档。如果设置为 `false`，则在字段未映射时会抛出异常。可选。默认值为 `false`。

## 昂贵的查询

Geoshape 字段默认在 BKD 树中存储形状，对这些字段的查询无论 [`search.allow_expensive_queries`]({{site.url}}{{site.baseurl}}/query-dsl/index/#expensive-queries) 设置如何都会运行。

使用 `tree` 或 `strategy` 参数映射的 geoshape 字段将形状存储在前缀树中。对前缀树字段的查询仅在 `search.allow_expensive_queries` 为 `true` 时运行。
