---
layout: default
title: 摄取 API
has_children: false
nav_order: 40
redirect_from:
  - /opensearch/rest-api/ingest-apis/index/
---

# 摄取 API
**1.0 版本引入**
{: .label .label-purple }

摄取 API 是将数据加载到系统中的宝贵工具。摄取 API 与[摄取管道]({{site.url}}{{site.baseurl}}/api-reference/ingest-apis/ingest-pipelines/)和[摄取处理器]({{site.url}}{{site.baseurl}}/api-reference/ingest-apis/ingest-processors/)协同工作，以处理或转换来自各种来源和各种格式的数据。

## 摄取管道 API

使用以下 API 简化、保护和扩展 OpenSearch 数据摄取：

- [创建管道]({{site.url}}{{site.baseurl}}/api-reference/ingest-apis/create-ingest/)：使用此 API 创建或更新管道配置。
- [获取管道]({{site.url}}{{site.baseurl}}/api-reference/ingest-apis/get-ingest/)：使用此 API 检索管道配置。
- [模拟管道]({{site.url}}{{site.baseurl}}/api-reference/ingest-apis/simulate-ingest/)：使用此管道测试管道配置。
- [删除管道]({{site.url}}{{site.baseurl}}/api-reference/ingest-apis/delete-ingest/)：使用此 API 删除管道配置。
