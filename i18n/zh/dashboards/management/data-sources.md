---
layout: default
title: 数据源
nav_order: 110
has_children: true
---

# 数据源

OpenSearch 数据源是 OpenSearch 可以连接并从中摄取数据的应用程序。一旦你的数据源已连接并且数据已被摄取，就可以使用 [REST API]({{site.url}}{{site.baseurl}}/api-reference/index/) 或 OpenSearch Dashboards UI 对其进行索引、搜索和分析。

本文档重点介绍使用 OpenSearch Dashboards 界面连接和管理数据源。有关使用 API 连接数据源的信息，请参阅[后续步骤](#后续步骤)下链接的开发人员资源。

## 前提条件

连接数据源到 OpenSearch 的第一步是在你的系统上安装 OpenSearch 和 OpenSearch Dashboards。你可以按照 [OpenSearch 文档]({{site.url}}{{site.baseurl}}/install-and-configure/index/)中的安装说明来安装这些工具。

安装 OpenSearch 和 OpenSearch Dashboards 后，你可以使用 Dashboards 将数据源连接到 OpenSearch，然后使用 Dashboards 管理数据源、基于这些数据源创建索引模式、针对特定数据源运行查询，以及在一个仪表板中组合可视化。

需要配置 [YAML 文件]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/#configuration-file)并安装 `dashboards-observability` 和 `opensearch-sql` 插件。有关更多信息，请参阅 [OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/)。

## 创建数据源连接

数据源连接指定连接到数据源所需的参数。这些参数构成数据源的连接字符串。使用 Dashboards，你可以添加新的数据源连接或管理现有的数据源连接。

以下步骤指导你完成创建数据源连接的基础知识：

1. 从 OpenSearch Dashboards 主菜单中，选择 **Dashboards 管理** > **数据源** > **创建数据源连接**。UI 如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/data-source-UI.png" alt="连接数据源 UI" width="700"/>

2. 通过在 **连接详情** 和 **身份验证方法** 字段中输入适当的信息来创建数据源连接。
   
   - 在 **连接详情** 下，输入标题和端点 URL。在本教程中，使用 URL `http://localhost:5601/app/management/opensearch-dashboards/dataSources`。输入描述是可选的。

   - 在 **身份验证方法** 下，从下拉列表中选择身份验证方法。选择身份验证方法后，将出现该方法的适用字段。然后你可以输入所需的详细信息。身份验证方法选项包括：
       - **无身份验证**：不使用身份验证连接到数据源。
       - **用户名和密码**：使用基本的用户名和密码连接到数据源。
       - **AWS SigV4**：使用 AWS Signature Version 4 身份验证请求连接到数据源。AWS Signature Version 4 需要访问密钥和秘密密钥。
         - 对于 AWS Signature Version 4 身份验证，首先指定 **区域**。接下来，在 **服务名称** 列表中选择 OpenSearch 服务。选项包括 **Amazon OpenSearch Service** 和 **Amazon OpenSearch Serverless**。最后，输入用于授权的 **访问密钥** 和 **秘密密钥**。

    填充所需字段后，**测试连接** 和 **创建数据源** 按钮将变为活动状态。你可以选择 **测试连接** 以确认连接有效。

3. 选择 **创建数据源** 以保存设置。连接已创建。活动窗口返回到 **数据源** 主页面，新连接出现在数据源列表中。

4. 要删除数据源连接，请选中数据源 **标题** 左侧的复选框，然后选择 **删除 1 个连接** 按钮。支持选择多个复选框以删除多个连接。示例 UI 如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/delete-data-source.png" alt="删除数据源 UI" width="700"/>

### 修改数据源连接

要对数据源连接进行更改，请在 **数据源** 主页面的列表中选择一个连接。**连接详情** 窗口将打开。

要对 **连接详情** 进行更改，请编辑 **标题** 和 **描述** 字段中的一个或两个，然后选择屏幕右下角的 **保存更改**。你也可以在此处取消更改。要更改 **身份验证方法**，请选择不同的身份验证方法，输入你的凭据（如适用），然后选择屏幕右下角的 **保存更改**。更改已保存。

当 **用户名和密码** 是所选的身份验证方法时，你可以通过选择 **密码** 字段旁边的 **更新存储的密码** 来更新密码。在弹出窗口中，在第一个字段中输入新密码，然后在第二个字段中再次输入以确认。在弹出窗口中选择 **更新存储的密码**。新密码已保存。选择 **测试连接** 以确认连接有效。

当 **AWS SigV4** 是所选的身份验证方法时，你可以通过选择 **更新存储的 AWS 凭据** 来更新凭据。在弹出窗口中，在第一个字段中输入新的访问密钥，在第二个字段中输入新的秘密密钥。在弹出窗口中选择 **更新存储的 AWS 凭据**。新凭据已保存。选择屏幕右上角的 **测试连接** 以确认连接有效。

要删除数据源连接，请选择删除图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dashboards/trash-can-icon.png" class="inline-icon" alt="删除图标"/>{:/})。

## 创建索引模式

创建数据源连接后，你可以为数据源创建索引模式。_索引模式_ 是 OpenSearch 用于从数据源创建数据索引的模板。有关更多信息和教程，请参阅[索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)。

## 后续步骤

- 了解如何通过 OpenSearch Dashboards [管理索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)。
- 了解如何通过 OpenSearch Dashboards [使用索引管理进行数据索引]({{site.url}}{{site.baseurl}}/dashboards/im-dashboards/index/)。
- 了解如何连接[多个数据源]({{site.url}}{{site.baseurl}}/dashboards/management/multi-data-sources/)。
- 了解如何[通过 OpenSearch Dashboards 连接 OpenSearch 和 Amazon S3]({{site.url}}{{site.baseurl}}/dashboards/management/S3-data-source/)。
- 了解[集成]({{site.url}}{{site.baseurl}}/integrations/index/)工具，它使你能够灵活地使用各种数据摄取方法并从 Dashboards UI 连接数据。
