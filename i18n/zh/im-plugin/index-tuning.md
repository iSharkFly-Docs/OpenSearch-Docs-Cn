---
layout: default
title: 调优索引
nav_order: 80
has_children: true
has_toc: false
---

# 调优索引

本页上的设置更改索引在磁盘上存储数据的方式、其文档在段内的排序方式、匹配文档的评分方式以及它如何向其他功能宣传自己。其中大多数是静态的，因此您在创建索引时设置它们，之后无法更改，除非重新索引。

| 主题 | 描述 |
| :--- | :--- |
| [刷新搜索分析器]({{site.url}}{{site.baseurl}}/im-plugin/refresh-analyzer/) | 在不关闭或重新索引索引的情况下更新搜索分析器的同义词列表。 |
| [索引排序]({{site.url}}{{site.baseurl}}/im-plugin/index-sorting/) | 在每个段内对文档进行排序，以便提前终止可以在扫描每个文档之前停止搜索。 |
| [索引编解码器]({{site.url}}{{site.baseurl}}/im-plugin/index-codecs/) | 选择用于存储字段的压缩算法，权衡索引大小与索引和搜索性能。 |
| [相似度]({{site.url}}{{site.baseurl}}/im-plugin/similarity/) | 配置对匹配文档进行评分和排名的算法。 |
| [索引上下文]({{site.url}}{{site.baseurl}}/im-plugin/index-context/) | 为用例（例如日志或指标）应用预定义的设置和映射集。 |

## 相关文档

- [索引设置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/)
- [映射和字段类型]({{site.url}}{{site.baseurl}}/field-types/)
- [索引速度调优]({{site.url}}{{site.baseurl}}/tuning-your-cluster/performance-tuning/indexing-speed/)
