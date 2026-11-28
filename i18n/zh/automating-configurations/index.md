---
layout: default
title: 自动化配置
nav_order: 1
has_children: false
nav_exclude: true
redirect_from: /automating-configurations/
---

# 自动化配置
**2.12 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
{: .warning}

你可以通过为常见用例提供模板来自动化复杂的 OpenSearch 设置和预处理任务。例如，自动化机器学习（ML）设置任务可以简化 OpenSearch ML 功能的使用。

在 OpenSearch 2.12 中，配置自动化仅限于 ML 任务。
{: .info}

OpenSearch 用例模板以 JSON 或 YAML 文档的形式提供设置过程的简洁描述。这些模板描述了用于对话聊天或查询生成、AI 连接器、工具、代理以及其他将 OpenSearch 准备作为生成式模型后端的组件的自动化工作流配置。有关模板示例，请参阅[示例模板](https://github.com/opensearch-project/flow-framework/tree/main/sample-templates)。

## 主要特性

工作流自动化提供以下优势：

* **用例模板**：使用预定义的模板开始，这些模板概述了通用用例的设置过程。
* **可定制的工作流**：根据你的具体用例定制工作流模板。
* **设置自动化**：通过单个 API 调用轻松配置 AI 连接器、工具、代理和其他组件。

## 概述

**模板**在 OpenSearch 中实现工作流自动化。你可以以 JSON 或 YAML 格式提供这些模板。你可以用一系列特定用例所需的步骤来描述一个或多个模板。每个模板由以下元素组成：

* **元数据**：名称、描述、用例类别、模板版本和 OpenSearch 版本兼容性范围。
* **用户输入**：用户提供的参数，这些参数在所有工作流的所有自动化步骤中通用，例如索引名称。
* **工作流**：一个或多个包含以下元素的工作流：
    * **用户输入**：用户提供的参数，这些参数特定于此工作流中的步骤。
    * **工作流步骤**：描述为有向无环图（DAG）的工作流步骤：
        * ***节点***描述流程的步骤，可以并行执行。有关工作流步骤的语法，请参阅[工作流步骤]({{site.url}}{{site.baseurl}}/automating-configurations/workflow-steps/)。
        * ***边***将节点排序为在前一步骤完成后执行，并可以使用前一步骤的输出字段。当节点在 `previous_node_input` 映射中包含引用前一节点工作流步骤的键时，在解析期间会自动将相应的边添加到模板中，为简单起见可以省略。

## 后续步骤

- 有关支持的 API，请参阅[工作流 API]({{site.url}}{{site.baseurl}}/automating-configurations/api/index/)。
- 有关工作流步骤语法，请参阅[工作流步骤]({{site.url}}{{site.baseurl}}/automating-configurations/workflow-steps/)。
- 有关完整示例，请参阅[工作流教程]({{site.url}}{{site.baseurl}}/automating-configurations/workflow-tutorial/)。
- 有关可配置设置，请参阅[工作流设置]({{site.url}}{{site.baseurl}}/automating-configurations/workflow-settings/)。
