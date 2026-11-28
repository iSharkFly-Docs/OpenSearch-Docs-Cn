---
layout: default
title: 将 Amazon S3 连接到 OpenSearch
parent: 数据源
nav_order: 15
has_children: true
---

# 将 Amazon S3 连接到 OpenSearch
引入于 2.11 版本
{: .label .label-purple }

从 OpenSearch 2.11 开始，你可以使用 OpenSearch Dashboards UI 将 OpenSearch 连接到你的 Amazon Simple Storage Service (Amazon S3) 数据源。然后你可以查询该数据、优化查询性能、定义表，并在单个 UI 中集成你的 S3 数据。

## 前提条件

要使用 OpenSearch Dashboards 将数据从 Amazon S3 连接到 OpenSearch，你必须具备：

- 对 Amazon S3 和 [AWS Glue Data Catalog](https://github.com/opensearch-project/sql/blob/main/docs/user/ppl/admin/connectors/s3glue_connector.rst#id2) 的访问权限。
- 对 OpenSearch 和 OpenSearch Dashboards 的访问权限。
- 对 OpenSearch 数据源和连接器概念的理解。有关这些概念的信息，请参阅[开发人员文档](https://github.com/opensearch-project/sql/blob/main/docs/user/ppl/admin/datasources.rst#introduction)。

## 连接你的 Amazon S3 数据源

要连接你的 Amazon S3 数据源，请按照以下步骤操作：

1. 从 OpenSearch Dashboards 主菜单中，选择 **管理** > **数据源**。
2. 在 **数据源** 页面上，选择 **新建数据源** > **S3**。示例 UI 如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/data-sources-UI.png" alt="Amazon S3 数据源 UI" width="700"/>

3. 在 **配置 Amazon S3 数据源** 页面上，输入所需的 **数据源详情**、**AWS Glue 身份验证详情**、**AWS Glue 索引存储详情** 和 **查询权限**。示例 UI 如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/S3-config-UI.png" alt="Amazon S3 配置 UI" width="700"/>

4. 选择 **查看配置** 按钮并验证详情。
5. 选择 **连接到 Amazon S3** 按钮。

## 管理你的 Amazon S3 数据源

连接 Amazon S3 数据源后，你可以通过 **管理数据源** 选项卡探索数据。以下步骤指导你使用此功能：

1. 在 **管理数据源** 选项卡上，从列表中选择一个数据源。
2. 在该数据源的页面上，你可以管理数据源、选择用例以及管理访问控制和配置。示例 UI 如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/manage-data-source-UI.png" alt="管理数据源 UI" width="700"/>

3. （可选）探索 Amazon S3 用例，包括查询数据和优化查询性能。转到 **后续步骤** 了解更多关于每个用例的信息。

## 限制

此功能仍在开发中，包括数据集成功能。有关实时更新，请参阅 [GitHub 上的开发人员文档](https://github.com/opensearch-project/opensearch-spark/blob/main/docs/index.md#limitations)。

## 后续步骤

- 了解如何通过 OpenSearch Dashboards [在数据浏览器中查询数据]({{site.url}}{{site.baseurl}}/dashboards/management/query-data-source/)。
- 了解通过查询工作台[优化外部数据源查询性能]({{site.url}}{{site.baseurl}}/dashboards/management/accelerate-external-data/)（如 Amazon S3）的方法。
- 了解 [Amazon S3 和 AWS Glue Data Catalog](https://github.com/opensearch-project/sql/blob/main/docs/user/ppl/admin/connectors/s3glue_connector.rst) 以及与 Amazon S3 数据源一起使用的 API，包括配置设置和查询示例。
- 了解如何通过 OpenSearch Dashboards [管理索引]({{site.url}}{{site.baseurl}}/dashboards/im-dashboards/index/)。
