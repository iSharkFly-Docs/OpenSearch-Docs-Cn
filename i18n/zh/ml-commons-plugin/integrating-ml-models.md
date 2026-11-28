---
layout: default
title: 集成机器学习模型
nav_order: 15
has_children: true
---

# 集成机器学习模型

OpenSearch 支持机器学习（ML）模型，您可以将其与 k-NN 搜索结合使用来检索语义相似的文档。这种语义搜索功能可以提高应用程序的搜索相关性。

在开始之前，您需要[设置]({{site.url}}{{site.baseurl}}/quickstart/)和[保护]({{site.url}}{{site.baseurl}}/security/index/)您的集群。
{: .tip}

## 选择模型

要将 ML 模型集成到您的搜索工作流程中，请选择以下选项之一：

1. **本地模型**：将模型上传到 OpenSearch 集群并在本地使用。此选项允许您在 OpenSearch 集群中提供模型服务，但可能需要大量系统资源。

    1. **OpenSearch 提供的预训练模型**：此选项只需最少的设置，避免了训练自定义模型所需的时间和精力。

        有关支持的模型列表和使用 OpenSearch 提供的预训练模型的信息，请参阅[预训练模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/)。

    1. **自定义模型**：此选项为您的特定用例提供定制化。

        有关上传模型的信息，请参阅[在 OpenSearch 中使用机器学习模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/using-ml-models/)。

1. **外部托管模型**：此选项允许您连接到托管在第三方平台上的模型。它需要更多设置，但允许使用已经托管在 OpenSearch 以外服务上的模型。
    
    要连接到外部托管的模型，您需要设置连接器：

    - 有关详细步骤的演练，请参阅[连接到外部托管模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。
    - 有关支持的连接器的更多信息，请参阅[连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)。
    - 有关创建自己的连接器的信息，请参阅[连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/blueprints/)。

在 OpenSearch 2.9 及更高版本中，您可以在单个集群中同时集成本地和外部模型。
{: .note}

## 教程

有关分步教程，请参阅[神经搜索教程]({{site.url}}{{site.baseurl}}/search-plugins/neural-search-tutorial/)。

## 使用模型

您可以通过以下方式之一使用 ML 模型：

- [调用模型进行推理](#调用模型进行推理)。
- [使用模型进行搜索](#使用模型进行搜索)。

### 调用模型进行推理

您可以通过调用[预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/) 来调用您的模型。例如，测试文本嵌入模型可以让您看到它们生成的向量嵌入。

通过 ML Commons 插件[训练]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/train/)的模型支持基于模型的算法，如 k-means。在您将模型训练到精度要求后，您可以使用该模型进行推理。或者，您可以使用[训练和预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/train-and-predict/) 来测试您的模型，而无需评估模型的性能。

### 使用模型进行搜索

OpenSearch 支持多种与 ML 模型集成的搜索方法。更多信息，请参阅[搜索方法]({{site.url}}{{site.baseurl}}/search-plugins/index/#search-methods)。

## 禁用模型

当您不想取消部署或删除模型时，可以临时禁用它。通过调用[更新模型 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/update-model/) 并将 `is_enabled` 设置为 `false` 来禁用模型。禁用模型后，它将无法用于[预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/) 请求。如果您禁用了一个未部署的模型，该模型在部署后仍然处于禁用状态。您需要启用它才能用于推理。

## 推理调用速率限制

为模型上的预测 API 调用设置速率限制可以让您降低模型推理成本。您可以在以下级别设置预测 API 调用次数的速率限制：

- **模型级别**：通过调用更新模型 API 并指定 `rate_limiter` 来为模型的所有用户配置速率限制。更多信息，请参阅[更新模型 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/update-model/)。
- **用户级别**：通过创建控制器为模型的特定用户配置速率限制。一个模型可能由多个用户共享；您可以配置控制器为不同用户设置不同的速率限制。更多信息，请参阅[创建控制器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/controller-apis/create-controller/)。

模型级别的速率限制适用于模型的所有用户。如果您同时指定了模型级别的速率限制和用户级别的速率限制，整体速率限制将设置为两者中更严格的那个。例如，如果模型级别限制是每分钟 2 个请求，用户级别限制是每分钟 4 个请求，整体限制将设置为每分钟 2 个请求。

要设置速率限制，您必须提供两个输入：最大请求数和时间范围。OpenSearch 使用这些输入将速率限制计算为最大请求数除以时间范围。例如，如果您将限制设置为每分钟 4 个请求，则速率限制为 `4 个请求 / 1 分钟`，即 `1 个请求 / 0.25 分钟`，或 `1 个请求 / 15 秒`。OpenSearch 按顺序处理预测请求，采用先到先得的方式，并将这些请求限制为每 15 秒 1 个请求。假设有两个用户 Alice 和 Bob 为同一模型调用预测 API，该模型的速率限制为每 15 秒 1 个请求。如果 Alice 调用预测 API，紧接着 Bob 也调用预测 API，OpenSearch 会处理 Alice 的预测请求并拒绝 Bob 的请求。自 Alice 请求后过了 15 秒，Bob 可以再次发送请求，这个请求将被处理。
