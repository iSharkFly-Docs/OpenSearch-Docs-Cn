---
layout: default
title: 代理搜索模板 API
parent: ML API
has_children: true
has_toc: false
nav_order: 80
redirect_from:
  - /ml-commons-plugin/api/agentic-search-template-apis/
---

# 代理搜索模板 API
**3.10 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想留下反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/opensearch-agent-server/issues/150)。
{: .warning}

代理搜索模板 API 注册存储的搜索模板，以便代理搜索可以让大型语言模型 (LLM) 填充其参数，而不是编写完整的查询。有关概述和完整示例，请参阅[填充搜索模板]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/agentic-search-templates/index/)。

OpenSearch 支持以下代理搜索模板 API：

- [注册代理搜索模板]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-search-template-apis/register-agentic-search-template/)
- [获取代理搜索模板]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-search-template-apis/get-agentic-search-template/)
- [列出代理搜索模板]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-search-template-apis/list-agentic-search-templates/)
- [更新代理搜索模板]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-search-template-apis/update-agentic-search-template/)
- [删除代理搜索模板]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-search-template-apis/delete-agentic-search-template/)

启用多租户时不支持代理搜索模板。
{: .note}

## 启用代理搜索模板 API

要启用代理搜索模板 API 和 `SearchTemplateFillTool`，请更新以下集群设置：

```json
PUT _cluster/settings
{
  "persistent": {
    "plugins.ml_commons.agentic_search_template_enabled": true
  }
}
```
{% include copy-curl.html %}

有关启用实验性功能的更多信息，请参阅[实验性功能标志]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/experimental/)。
