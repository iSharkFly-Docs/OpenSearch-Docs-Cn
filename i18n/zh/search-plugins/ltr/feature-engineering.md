---
layout: default
title: 特征工程
nav_order: 40
parent: 学习排序
grand_parent: 优化搜索质量
has_children: false
---

# 特征工程

以下部分描述了您在开发学习排序（LTR）解决方案时可能遇到的常见特征工程任务。

## 获取原始术语统计信息

许多 LTR 解决方案在训练中使用原始术语统计信息，例如以下内容：
- **总术语频率（`raw_ttf`）：**术语在整个索引中出现的总次数。
- **文档频率（`raw_df`）：**术语出现的文档数。
- **术语频率（`raw_tf`）：**术语在特定文档中出现的次数。
- **经典 IDF（`classic_idf`）：**逆文档频率（IDF）计算 `log((NUM_DOCS+1)/(raw_df+1)) + 1`。

学习排序插件提供了一个 `match_explorer` 查询原语，可以为您提取这些统计信息，如以下示例所示：

```json
POST tmdb/_search
{
    "query": {
        "match_explorer": {
            "type": "max_raw_df",
            "query": {
                "match": {
                    "title": "rambo rocky"
                }
            }
        }
    }
}
```
{% include copy-curl.html %}

查询返回术语 `rambo` 和 `rocky` 之间的最高文档频率。

您可以使用诸如 `max`、`min`、`sum` 和 `stddev` 之类的操作与统计信息一起使用，以获取所需的信息。

### 术语位置统计

您可以在 `type` 前面加上所需的操作（`min`、`max`、`avg`）来计算术语位置的相应统计信息。如果文档中不存在术语，则结果将为 `0`。

可用的统计信息包括以下内容：

- `min_raw_tp`（最小原始术语位置）：此统计信息查找文档中任何搜索术语的最早位置。例如，对于查询 `dance monkey`，如果 `dance` 出现在位置 [2, 5, 9] 而 `monkey` 出现在 [1, 4]，则最小值为 1。
- `max_raw_tp`（最大原始术语位置）：此统计信息查找文档中任何搜索术语的最晚位置。使用前面的示例，最大值为 9。
- `avg_raw_tp`（平均原始术语位置）：此统计信息计算任何查询术语的平均术语位置。使用前面的示例，`dance` 的平均值为 5.33 [(2+5+9)/3)]，`monkey` 的平均值为 2.5 [(1+4)/2]，总体平均值为 3.91。
- `unique_terms_count`：提供查询中唯一搜索术语的计数。

## 文档特定特征

在开发 LTR 解决方案时，您可能需要合并特定于文档而不是查询与文档之间关系的特征。这些文档特定特征可以包括与受欢迎程度或最近性相关的指标。

`function_score` 查询提供了提取这些文档特定特征的功能。以下示例查询显示了如何使用它将 `vote_average` 字段合并为特征：

```json
{
    "query": {
        "function_score": {
            "functions": [{
                "field_value_factor": {
                    "field": "vote_average",
                    "missing": 0
                }
            }],
            "query": {
                "match_all": {}
            }
        }
    }
}
```
{% include copy-curl.html %}

在示例中，查询的分数由 `vote_average` 字段的值确定，该字段可能是文档受欢迎程度或质量的度量。

## 索引漂移

在使用定期更新的索引时，重要的是要考虑您观察到的趋势和模式可能不会随着时间的推移保持不变。随着用户行为、内容和其他因素的变化，您的索引可能会漂移。例如，在电子商务商店中，您可能会发现凉鞋在夏季很受欢迎，但在冬季几乎找不到。同样，在一个时间段内推动购买或参与的特征在另一个时间段可能不那么重要。

## 后续步骤

了解[记录特征分数]({{site.url}}{{site.baseurl}}/search-plugins/ltr/logging-features/)。
