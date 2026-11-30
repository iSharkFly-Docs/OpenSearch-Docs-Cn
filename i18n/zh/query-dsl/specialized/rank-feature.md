---
layout: default
title: Rank feature
parent: 专用查询
nav_order: 75
---

# Rank feature

使用 `rank_feature` 查询根据文档中的数值（如相关性分数、流行度或新鲜度）来提升文档分数。如果您想使用数值特征微调相关性排名，此查询非常理想。与[全文查询]({{site.url}}{{site.baseurl}}/query-dsl/full-text/index/)不同，`rank_feature` 仅关注数值信号；当与复合查询（如 `bool`）中的其他查询组合时，它最为有效。

`rank_feature` 查询期望目标字段被映射为 [`rank_feature` 字段类型]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/rank/)。这使内部优化的评分能够实现快速高效的提升。

分数影响取决于字段值和使用的可选 `saturation`、`log` 或 `sigmoid` 函数。这些函数在查询时动态应用以计算最终文档分数；它们不会更改或存储文档本身中的任何值。

## 参数

`rank_feature` 查询支持以下参数。

| 参数               | 数据类型 | 必需/可选 | 描述                                                                                                                                                      |
| ----------------------- | --------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `field`                 | String    | 必需          | 贡献文档评分的 `rank_feature` 或 `rank_features` 字段。                                                                                  |
| `boost`                 | Float     | 可选          | 应用于分数的乘数。默认值为 `1.0`。0 和 1 之间的值会降低分数；大于 1 的值会放大分数。                                         |
| `saturation`            | Object    | 可选          | 对特征值应用饱和函数。提升随值增长但在超过 `pivot` 后趋于平缓。如果未提供其他函数，则为默认函数。`saturation`、`log` 或 `sigmoid` 只能同时使用一个。|
| `log`                   | Object    | 可选          | 使用基于字段值的对数评分函数。最适合大范围值。`saturation`、`log` 或 `sigmoid` 只能同时使用一个。                                                                  |
| `sigmoid`               | Object    | 可选          | 对分数影响应用 S 形曲线，由 `pivot` 和 `exponent` 控制。`saturation`、`log` 或 `sigmoid` 只能同时使用一个。                                                                        |
| `positive_score_impact` | Boolean   | 可选          | 当为 `false` 时，较低的值得分更高。对于价格等特征很有用，其中较小更好。在映射中定义。默认值为 `true`。         |

## 示例

以下示例演示如何定义和使用 `rank_feature` 字段来影响文档评分。

### 创建带有 rank feature 字段的索引

定义一个带有 `rank_feature` 字段的索引来表示像 `popularity` 这样的信号：

```json
PUT /products
{
  "mappings": {
    "properties": {
      "title": { "type": "text" },
      "popularity": { "type": "rank_feature" }
    }
  }
}
```
{% include copy-curl.html %}

### 索引示例文档

添加具有不同流行度值的示例产品：

```json
POST /products/_bulk
{ "index": { "_id": 1 } }
{ "title": "Wireless Earbuds", "popularity": 1 }
{ "index": { "_id": 2 } }
{ "title": "Bluetooth Speaker", "popularity": 10 }
{ "index": { "_id": 3 } }
{ "title": "Portable Charger", "popularity": 25 }
{ "index": { "_id": 4 } }
{ "title": "Smartwatch", "popularity": 50 }
{ "index": { "_id": 5 } }
{ "title": "Noise Cancelling Headphones", "popularity": 100 }
{ "index": { "_id": 6 } }
{ "title": "Gaming Laptop", "popularity": 250 }
{ "index": { "_id": 7 } }
{ "title": "4K Monitor", "popularity": 500 }
```
{% include copy-curl.html %}

### 基本 rank feature 查询

您可以使用 `rank_feature` 根据 `popularity` 分数提升结果：

```json
POST /products/_search
{
  "query": {
    "rank_feature": {
      "field": "popularity"
    }
  }
}
```
{% include copy-curl.html %}

此查询本身不执行过滤。相反，它根据 `popularity` 的值对所有文档进行评分。较高的值产生较高的分数：

```json
{
  ...
  "hits": {
    "total": {
      "value": 7,
      "relation": "eq"
    },
    "max_score": 0.9252834,
    "hits": [
      {
        "_index": "products",
        "_id": "7",
        "_score": 0.9252834,
        "_source": {
          "title": "4K Monitor",
          "popularity": 500
        }
      },
      ...
    ]
  }
}
```

### 与全文搜索结合

要过滤相关结果并根据流行度提升它们，请使用以下请求。此查询对所有匹配"headphones"的文档进行排名，并提升流行度较高的文档：

```json
POST /products/_search
{
  "query": {
    "bool": {
      "must": {
        "match": {
          "title": "headphones"
        }
      },
      "should": {
        "rank_feature": {
          "field": "popularity"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}


### boost 参数

`boost` 参数允许您缩放 rank_feature 子句的分数贡献。它在复合查询（如 `bool`）中特别有用，您可以控制数值字段（如流行度、新鲜度或相关性分数）对最终文档排名的影响程度。

在以下示例中，`bool` 查询匹配 `title` 中包含词项"headphones"的文档，并使用 `boost` 为 `2.0` 的 `rank_feature` 子句提升更受欢迎的结果。这将 `rank_feature` 分数对整体文档分数的贡献加倍：

```json
POST /products/_search
{
  "query": {
    "bool": {
      "must": {
        "match": {
          "title": "headphones"
        }
      },
      "should": {
        "rank_feature": {
          "field": "popularity",
          "boost": 2.0
        }
      }
    }
  }
}
```
{% include copy-curl.html %}


### 配置评分函数

默认情况下，`rank_feature` 查询使用从字段派生的 `pivot` 值的 `saturation` 函数。您可以显式将函数设置为 `saturation`、`log` 或 `sigmoid`。

#### Saturation 函数

`saturation` 函数是 `rank_feature` 查询中使用的默认评分方法。它为具有较大特征值的文档分配较高的分数，但当值超过指定的 `pivot` 时，分数的增加变得更加平缓。当您想对非常大的值给予递减回报时，这很有用，例如在避免过度奖励极高数字的同时提升 `popularity`。计算分数的公式为 `rank_feature 字段的值 / (rank_feature 字段的值 + pivot)`。产生的分数始终在 `0` 和 `1` 之间。如果未提供 `pivot`，则使用索引中所有 `rank_feature` 值的近似几何平均值。

以下示例使用 `pivot` 为 `50` 的 `saturation`：

```json
POST /products/_search
{
  "query": {
    "rank_feature": {
      "field": "popularity",
      "saturation": {
        "pivot": 50
      }
    }
  }
}
```
{% include copy-curl.html %}

`pivot` 定义评分增长减慢的点。高于 `pivot` 的值仍会增加分数，但回报递减。

#### Log 函数

当 `rank_feature` 字段包含大范围值时，`log` 函数很有帮助。它对 `score` 应用对数刻度，这减少了极高值的影响，并有助于在宽值分布范围内归一化评分。当低值之间的小差异应该比高值之间的大差异更有影响力时，这特别有用。分数使用公式 `log(scaling_factor + rank_feature 字段)` 计算。以下示例使用 `scaling_factor` 为 `2`：

```json
POST /products/_search
{
  "query": {
    "rank_feature": {
      "field": "popularity",
      "log": {
        "scaling_factor": 2
      }
    }
  }
}
```
{% include copy-curl.html %}

#### Sigmoid 函数

`sigmoid` 函数提供平滑的 S 形评分曲线，当您想控制评分影响的陡度和中点时特别有用。分数使用公式 `rank feature 字段值^exp / (rank feature 字段值^exp + pivot^exp)` 计算。以下示例使用配置了 `pivot` 和 `exponent` 的 `sigmoid` 函数。`pivot` 定义分数为 0.5 的值。`exponent` 控制曲线的陡度。较低的值导致围绕 `pivot` 更急剧的过渡：

```json
POST /products/_search
{
  "query": {
    "rank_feature": {
      "field": "popularity",
      "sigmoid": {
        "pivot": 50,
        "exponent": 0.5
      }
    }
  }
}
```
{% include copy-curl.html %}

#### 反转分数影响

默认情况下，较高的值导致较高的分数。如果您希望较低的值产生较高的分数（例如，较低的价格更相关），请在创建索引时将 `positive_score_impact` 设置为 `false`：

```json
PUT /products_new
{
  "mappings": {
    "properties": {
      "popularity": {
        "type": "rank_feature",
        "positive_score_impact": false
      }
    }
  }
}
```
{% include copy-curl.html %}
