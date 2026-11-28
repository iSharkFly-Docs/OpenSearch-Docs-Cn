---
layout: default
title: 在 OpenSearch Dashboards 中管理机器学习模型
nav_order: 120
redirect_from:
  - /ml-commons-plugin/ml-dashbaord/
---

# 在 OpenSearch Dashboards 中管理机器学习模型
**2.9 版本正式发布**
{: .label .label-purple }

机器学习（ML）集群的管理员可以使用 OpenSearch Dashboards 来管理和检查集群内运行的 ML 模型的状态。这可以帮助 ML 开发人员配置节点以确保其模型高效运行。

您只能使用 API 注册和部署模型。更多信息，请参阅[在 OpenSearch 中使用机器学习模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-serving-framework/)。

## 在 Dashboards 中启用机器学习

在 OpenSearch 2.6 中，ML 功能默认处于禁用状态。要启用它，您需要编辑 `opensearch_dashboards.yml` 中的配置，然后重新启动集群。

要启用该功能：

1. 在您的 OpenSearch 集群中，导航到 Dashboards 主目录；例如，在 Docker 中为 `/usr/share/opensearch-dashboards`。
2. 打开 Dashboards 配置文件 `opensearch_dashboards.yml` 的本地副本。如果您没有副本，请从 GitHub 获取：[`opensearch_dashboards.yml`](https://github.com/opensearch-project/OpenSearch-Dashboards/blob/main/config/opensearch_dashboards.yml)。
3. 将设置 `ml_commons_dashboards.enabled:` 添加到 `opensearch_dashboards.yml`。然后，将其设置为 `ml_commons_dashboards.enabled: true` 并保存配置文件。
4. 重新启动 Dashboards 容器。
5. 通过启动 OpenSearch Dashboards 验证功能配置设置是否已正确创建和配置。机器学习部分应该出现在 **OpenSearch plugins** 下。

## 在 Dashboards 中访问机器学习功能

要在 OpenSearch Dashboards 中访问 ML 功能，请选择 **OpenSearch plugins** > **Machine Learning**。

<img src="{{site.url}}{{site.baseurl}}/images/ml/ml-dashboard/ml-dashboard.png" alt="Machine Learning section in OpenSearch dashboards">

在机器学习部分，您现在可以访问**已部署模型**仪表板。

## 已部署模型仪表板

已部署模型仪表板使管理员能够检查存储在 OpenSearch 集群内的任何模型的状态。

<img src="{{site.url}}{{site.baseurl}}/images/ml/ml-dashboard/deployed-models.png" alt="The deployed models view.">

仪表板包含有关模型的以下信息：

- **名称**：上传时为模型指定的名称。
- **状态**：模型响应的节点数量。
   - 当所有节点都响应时，状态为**绿色**。
   - 当部分节点响应时，状态为**黄色**。
   - 当所有节点都不响应时，状态为**红色**。
- **模型 ID**：模型 ID。
- **操作**：您可以对模型执行的操作。

从 OpenSearch 2.6 开始，唯一可用的操作是**查看状态详情**，如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/ml/ml-dashboard/view-status-details.png" alt="You can view status details under actions.">

选中后，将显示状态详情面板。

面板在内部提供以下详细信息：

- **模型 ID**
- **按节点的模型状态**：模型响应的节点数量。

节点列表让您可以查看模型正在运行的每个节点，包括每个节点的**节点 ID** 和状态，如下图所示。如果您想使用节点的**节点 ID** 来确定节点为何不响应，这将非常有用。

<img src="{{site.url}}{{site.baseurl}}/images/ml/ml-dashboard/model-node-details.png" alt="The status of each node running the model.">

## 后续步骤

有关如何在 OpenSearch 中管理 ML 模型的更多信息，请参阅[在 OpenSearch 中使用机器学习模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-serving-framework/)。
