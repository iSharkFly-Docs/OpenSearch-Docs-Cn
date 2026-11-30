---
layout: default
title: 代理记忆 API
parent: ML API
has_children: true
has_toc: false
nav_order: 70
redirect_from: 
  - /ml-commons-plugin/api/agentic-memory-apis/
---

# 代理记忆 API
**3.3 版本引入**
{: .label .label-purple }

代理记忆 API 为 AI 代理提供持久化的记忆管理功能。有关概念、用例和入门信息的概述，请参阅[代理记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/)。

## 禁用代理记忆 API

代理记忆 API 默认启用。要禁用代理记忆 API，请更新以下集群设置：

```json
PUT /_cluster/settings
{
  "persistent": {
      "plugins.ml_commons.agentic_memory_enabled": false
  }
}
```
{% include copy-curl.html %}

OpenSearch 支持以下记忆容器 API：

- [创建记忆容器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/create-memory-container/)
- [获取记忆容器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/get-memory-container/)
- [更新记忆容器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/update-memory-container/)
- [删除记忆容器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/delete-memory-container/)
- [搜索记忆容器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/search-memory-container/)

OpenSearch 支持以下记忆 API：

- [添加记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/add-memory/)
- [创建会话]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/create-session/)
- [获取记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/get-memory/)
- [更新记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/update-memory/)
- [删除记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/delete-memory/)
- [搜索记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/search-memory/)
- [语义搜索记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/semantic-search-memory/)
- [混合搜索记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/hybrid-search-memory/)
