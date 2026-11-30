---
layout: default
title: Search APIs
nav_order: 100
has_children: true
has_toc: false
redirect_from:
  - /api-reference/search-apis/
---

# Search APIs
**引入版本 1.0**
{: .label .label-purple }

OpenSearch 提供了一套全面的搜索相关 API，允许您执行各种搜索操作、测试和验证您的搜索以及使用搜索模板。OpenSearch 支持以下搜索 API。

此页面上列出的端点路径（例如，`GET /{index}/_search`）相对于您的 OpenSearch 主机和端口。完整的 URL 格式为 `https://<host>:<port>/{index}/_search`，其中默认端口为 `9200`。有关连接到 OpenSearch 的更多信息，请参阅[与 OpenSearch 通信]({{site.url}}{{site.baseurl}}/getting-started/communicate/)。
{: .note}

## 核心搜索 API

这些 API 构成了 OpenSearch 搜索功能的基础：

- **[Search]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search/)**：跨一个或多个索引运行搜索查询。
- **[Multi-search]({{site.url}}{{site.baseurl}}/api-reference/search-apis/multi-search/)**：在单个 API 调用中运行多个搜索请求。
- **[Point in Time]({{site.url}}{{site.baseurl}}/api-reference/search-apis/point-in-time-api/)**：创建索引的一致视图以进行搜索操作。
- **[Scroll]({{site.url}}{{site.baseurl}}/api-reference/search-apis/scroll/)**：从搜索查询中检索大量结果。
- **[Count]({{site.url}}{{site.baseurl}}/api-reference/search-apis/count/)**：获取与查询匹配的文档数量。

## 搜索测试 API

这些 API 帮助您测试、调试和优化搜索操作：

- **[Explain]({{site.url}}{{site.baseurl}}/api-reference/search-apis/explain/)**：解释特定文档如何匹配（或不匹配）查询。
- **[Field capabilities]({{site.url}}{{site.baseurl}}/api-reference/search-apis/field-caps/)**：获取跨多个索引的字段功能。
- **[Profile]({{site.url}}{{site.baseurl}}/api-reference/search-apis/profile/)**：分析搜索请求的执行。
- **[Ranking evaluation]({{site.url}}{{site.baseurl}}/api-reference/search-apis/rank-eval/)**：评估搜索结果的质量。
- **[Search shards]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search-shards/)**：获取有关将在其上执行搜索请求的分片的信息。
- **[Validate]({{site.url}}{{site.baseurl}}/api-reference/search-apis/validate/)**：在执行潜在昂贵的查询之前验证它。

## 搜索模板 API

这些 API 允许您使用搜索模板：

- **[Search template]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search-template/)**：使用搜索模板运行参数化搜索查询。
- **[Multi-search template]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search-template/msearch-template/)**：在单个 API 调用中执行多个搜索模板请求。
- **[Render template]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search-template/render-template/)**：通过替换参数来预览从搜索模板生成的最终查询，而不执行搜索。
