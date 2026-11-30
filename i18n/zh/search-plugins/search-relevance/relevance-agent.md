---
layout: default
title: 相关性代理
nav_order: 100
parent: 搜索相关性工作台
grand_parent: 优化搜索质量
has_toc: false
---

# 相关性代理
**3.6 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想提供反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/OpenSearch/issues/20602)。
{: .warning}

OpenSearch 相关性代理通过自然语言对话帮助您识别和解决搜索相关性问题。使用嵌入在 OpenSearch Dashboards 中的聊天界面，您可以交互式地诊断问题、获取分步调优指导并执行复杂的工作流程。该代理利用[搜索相关性工作台]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/using-search-relevance-workbench/)提供的工具。

该代理是 [OpenSearch Agent Server](https://github.com/opensearch-project/opensearch-agent-server) 的一部分，这是一个独立的服务，用于托管和协调 OpenSearch 工作流程的 AI 驱动代理。

## 工作原理

当您通过聊天界面提交消息时，**路由器**会分析上下文并在适当时将请求定向到相关性代理。当您在搜索相关性工作台页面或搜索工作区主页上时，路由器会激活相关性代理。

相关性代理作为多代理系统运行。内部协调器解释您的意图并将工作委托给专门的子代理，每个子代理负责相关性调优过程的特定部分。协调器综合来自子代理的结果并将其实时流式传输给您。

## 专门代理

相关性代理协调器协调三个专门的子代理。这些子代理根据您的问题自动调用，不需要单独配置。

### 用户行为分析代理

用户行为分析代理分析[用户行为洞察（UBI）]({{site.url}}{{site.baseurl}}/search-plugins/ubi/)数据以检查参与模式和点击率。它识别高性能和低性能查询，将用户行为与搜索质量问题相关联，并提供指标驱动的洞察以告知调优决策。

### 假设生成代理

假设生成代理检查查询结构和 DSL 配置以分析搜索质量问题。它使用 UBI 数据识别模式，并为改进生成可测试的假设，例如字段权重调整或查询提升策略。在推荐配置更改之前，它使用[成对比较实验]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/comparing-search-results/)验证假设。

### 评估代理

评估代理设计和执行离线相关性评估实验。它在有足够事件数据时从 UBI 点击数据创建[判断列表]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/judgments/)，或在点击数据有限时从 LLM 生成的相关性评分创建判断列表。然后代理使用您的[搜索配置]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/search-configurations/)运行实验，并计算搜索质量指标（NDCG、MAP 和 Precision@K）以比较其性能。

## 先决条件

在使用相关性代理之前，请确保您具有以下组件：

- **OpenSearch Agent Server** -- 代理服务器必须正在运行并连接到您的 OpenSearch 集群。有关设置说明，请参阅 [OpenSearch Agent Server 仓库](https://github.com/opensearch-project/opensearch-agent-server)。
- **OpenSearch Dashboards** -- 聊天界面嵌入在 OpenSearch Dashboards 中。您必须配置 OpenSearch Dashboards 以指向正在运行的代理服务器。
- **大型语言模型（LLM）提供商** -- 为代理服务器配置 LLM。唯一支持的提供商是 [Amazon Bedrock](https://aws.amazon.com/bedrock/)。
- **用户行为洞察（UBI）**（可选）-- 对于行为驱动的分析和从点击数据生成判断，请[启用 UBI]({{site.url}}{{site.baseurl}}/search-plugins/ubi/)并配置它以在集群上收集事件。

## 访问代理

在代理服务器运行且 Dashboards 配置完成后，通过选择 OpenSearch Dashboards 标题中的聊天图标来访问相关性代理。导航到搜索相关性工作台页面或搜索工作区主页以激活代理。

代理实时响应，可能会在执行实验步骤之前请求您的确认。

## 后续步骤

- [设置 OpenSearch Agent Server](https://github.com/opensearch-project/opensearch-agent-server)
- [搜索相关性工作台]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/using-search-relevance-workbench/)
- [用户行为洞察]({{site.url}}{{site.baseurl}}/search-plugins/ubi/)
- [实验]({{site.url}}{{site.baseurl}}/search-plugins/search-relevance/experiments/)
