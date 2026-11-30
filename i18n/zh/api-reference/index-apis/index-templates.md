---
layout: default
title: 索引模板
parent: 索引 API
nav_order: 50
has_children: true
has_toc: false
---

# 索引模板 API

索引模板 API 允许您创建和管理模板，这些模板会自动将设置、映射和别名应用于与特定模式匹配的新索引。模板提供了一种强大的方式来确保索引之间的一致性。

您可以在模板请求正文中添加注释，例如解释为什么使用某个设置。有关更多信息，请参阅[请求正文中的注释]({{site.url}}{{site.baseurl}}/api-reference/common-parameters/#comments-in-request-bodies)。

## 可用 API

OpenSearch 支持以下索引模板 API。

| API | 描述 |
|-----|-------------|
| [创建索引模板]({{site.url}}{{site.baseurl}}/api-reference/index-apis/create-index-template/) | 创建或更新索引模板。 |
| [删除索引模板]({{site.url}}{{site.baseurl}}/api-reference/index-apis/delete-index-template/) | 删除索引模板。 |
| [获取索引模板]({{site.url}}{{site.baseurl}}/api-reference/index-apis/get-index-template/) | 返回关于一个或多个索引模板的信息。 |
| [索引模板存在]({{site.url}}{{site.baseurl}}/api-reference/index-apis/index-template-exists/) | 检查索引模板是否存在。 |
| [模拟索引模板]({{site.url}}{{site.baseurl}}/api-reference/index-apis/simulate-index-template/) | 模拟索引模板的应用。 |
| [组件模板]({{site.url}}{{site.baseurl}}/api-reference/index-apis/component-template/) | 管理可在索引模板中重用的组件模板。 |

## 传统模板 API

OpenSearch 还支持以下传统模板 API 以实现向后兼容。这些 API 使用较旧的模板格式，已弃用，建议使用前面的索引模板 API。

| API | 描述 |
|-----|-------------|
| [发布模板（传统）]({{site.url}}{{site.baseurl}}/api-reference/index-apis/post-template-legacy/) | 使用 POST 创建或更新传统索引模板。 |
| [放置模板（传统）]({{site.url}}{{site.baseurl}}/api-reference/index-apis/put-template-legacy/) | 使用 PUT 创建或更新传统索引模板。 |
| [获取模板（传统）]({{site.url}}{{site.baseurl}}/api-reference/index-apis/get-template-legacy/) | 返回关于一个或多个传统索引模板的信息。 |
| [模板存在（传统）]({{site.url}}{{site.baseurl}}/api-reference/index-apis/template-exists-legacy/) | 检查传统索引模板是否存在。 |
| [删除模板（传统）]({{site.url}}{{site.baseurl}}/api-reference/index-apis/delete-template-legacy/) | 删除传统索引模板。 |
