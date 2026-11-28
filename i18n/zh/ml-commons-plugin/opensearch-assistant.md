---
layout: default
title: OpenSearch Assistant 工具包
has_children: false
has_toc: false
nav_order: 28
---

# OpenSearch Assistant 工具包
**2.12 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关该功能进展的更新或如果您想提供反馈，请参阅相关的 [OpenSearch 论坛帖子](https://forum.opensearch.org/t/feedback-opensearch-assistant/16741)。
{: .warning}

OpenSearch Assistant 工具包帮助您为 OpenSearch Dashboards 创建 AI 驱动的助手。该工具包包含以下元素：

- [**代理和工具**]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/index/)：_代理_与大型语言模型（LLM）接口并执行高级任务，如摘要或从自然语言生成管道处理语言（PPL）查询。代理的高级任务由称为_工具_的低级任务组成，这些工具可被多个代理重用。
- [**配置自动化**]({{site.url}}{{site.baseurl}}/automating-configurations/index/)：使用模板为人工智能和机器学习（AI/ML）应用程序设置基础设施。例如，您可以自动配置用于聊天或从自然语言生成 PPL 查询的代理。
- [**OpenSearch Dashboards 的 OpenSearch Assistant**]({{site.url}}{{site.baseurl}}/dashboards/dashboards-assistant/index/)：这是 AI 驱动助手的 OpenSearch Dashboards UI。助手的工作流程通过各种代理和工具进行配置。
 
## 启用 OpenSearch Assistant

要启用 OpenSearch Assistant，请执行以下步骤：

- 通过配置以下设置启用代理框架和检索增强生成（RAG）：
    ```yaml
    plugins.ml_commons.agent_framework_enabled: true
    plugins.ml_commons.rag_pipeline_feature_enabled: true
    ```
    {% include copy.html %}
- 通过配置以下设置启用助手：
    ```yaml
    assistant.chat.enabled: true
    observability.query_assist.enabled: true
    ```
    {% include copy.html %}

有关启用实验性功能的方法的更多信息，请参阅[实验性功能标志]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/experimental/)。

## 后续步骤

- 有关 OpenSearch Assistant UI 的更多信息，请参阅 [OpenSearch Dashboards 的 OpenSearch Assistant]({{site.url}}{{site.baseurl}}/dashboards/dashboards-assistant/index/)
