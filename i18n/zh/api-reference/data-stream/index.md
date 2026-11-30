---
layout: default
title: 数据流 API
nav_order: 40
has_children: true
has_toc: false
redirect_from:
  - /api-reference/data-stream/
---

# 数据流 API

使用数据流 API 创建和删除[数据流]({{site.url}}{{site.baseurl}}/im-plugin/data-streams/)，修改其后备索引，并检索有关它们的信息和统计数据。

## 可用 API

OpenSearch 支持以下数据流 API。

| API | 描述 |
|-----|-------------|
| [创建数据流]({{site.url}}{{site.baseurl}}/api-reference/data-stream/create-data-stream/) | 创建数据流。 |
| [获取数据流]({{site.url}}{{site.baseurl}}/api-reference/data-stream/data-stream-info/) | 返回有关一个或多个数据流的信息。 |
| [获取数据流统计信息]({{site.url}}{{site.baseurl}}/api-reference/data-stream/data-stream-stats/) | 返回一个或多个数据流的统计信息。 |
| [修改数据流]({{site.url}}{{site.baseurl}}/api-reference/data-stream/modify-data-stream/) | 添加或删除数据流的后备索引。 |
| [删除数据流]({{site.url}}{{site.baseurl}}/api-reference/data-stream/delete-data-stream/) | 删除数据流及其后备索引。 |

## 相关文档

- 有关数据流的更多信息（包括何时使用它们），请参阅[数据流]({{site.url}}{{site.baseurl}}/im-plugin/data-streams/)。
