---
layout: default
title: 配置和使用多个数据源
parent: 数据源
nav_order: 10
redirect_from: 
  - /dashboards/discover/multi-data-sources/
---

# 配置和使用多个数据源

你可以在 OpenSearch Dashboards 中摄取、处理和分析来自多个数据源的数据。你可以在 **Dashboards 管理** > **数据源** 应用程序中配置数据源，如下图所示。


<img src="{{site.url}}{{site.baseurl}}/images/dashboards/data-sources-management.png" alt="Dashboards 管理数据源主屏幕" width="700">

## 入门

以下教程指导你配置和使用多个数据源。

### 步骤 1：修改 YAML 文件设置

要使用多个数据源，你必须启用 `data_source.enabled` 设置。默认情况下它是禁用的。要启用多个数据源：

1. 打开 OpenSearch Dashboards 配置文件 `opensearch_dashboards.yml` 的本地副本。如果你没有副本，可以在 GitHub 上获取 [`opensearch_dashboards.yml`](https://github.com/opensearch-project/OpenSearch-Dashboards/blob/main/config/opensearch_dashboards.yml)。
2. 将 `data_source.enabled:` 设置为 `true` 并保存 YAML 文件。
3. 重新启动 OpenSearch Dashboards 容器。
4. 通过连接到 OpenSearch Dashboards 并查看 **Dashboards 管理** 导航菜单来验证配置设置是否正确配置。**数据源** 出现在侧边栏中。你将看到类似于以下图像的视图。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/multidatasources.png" alt="Dashboards 管理中侧边栏中的数据源" width="700">

### 步骤 2：创建新的数据源连接

数据源连接指定连接到数据源所需的参数。这些参数构成数据源的连接字符串。

要创建新的数据源连接：

1. 从 OpenSearch Dashboards 主菜单中，选择 **Dashboards 管理** > **数据源** > **创建数据源连接**。
2. 添加所需信息到每个字段以配置 **连接详情** 和 **身份验证方法**。
   
    - 在 **连接详情** 下，输入标题和端点 URL。在本教程中，使用 URL `http://localhost:5601/app/management/opensearch-dashboards/dataSources`。输入描述是可选的。

    - 在 **身份验证方法** 下，从下拉列表中选择身份验证方法。选择身份验证方法后，将出现该方法的适用字段。然后你可以输入所需的详细信息。身份验证方法选项包括：
      - **无身份验证**：不使用身份验证连接到数据源。
      - **用户名和密码**：使用基本的用户名和密码连接到数据源。
      - **AWS SigV4**：使用 AWS Signature Version 4 身份验证请求连接到数据源。AWS Signature Version 4 需要访问密钥和秘密密钥。
            - 对于 AWS Signature Version 4 身份验证，首先指定 **区域**。接下来，在 **服务名称** 列表中选择 OpenSearch 服务。选项包括 **Amazon OpenSearch Service** 和 **Amazon OpenSearch Serverless**。最后，输入用于授权的 **访问密钥** 和 **秘密密钥**。
      
      有关 AWS 账户可用 AWS 区域的信息，请参阅[可用区域](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html#concepts-available-regions)。有关 AWS Signature Version 4 身份验证请求的更多信息，请参阅[身份验证请求 (AWS Signature Version 4)](https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-authenticating-requests.html)。
      {: .note}

    - 在所有必填字段中输入适当的详细信息后，**测试连接** 和 **创建数据源** 按钮将变为活动状态。你可以选择 **测试连接** 以确认连接有效。

3. 选择 **创建数据源** 以保存设置。连接已创建。活动窗口返回到 **数据源** 主页面，新连接出现在数据源列表中。

4. 编辑或更新数据源连接。

    - 要对数据源连接进行更改，请在 **数据源** 主页面的列表中选择一个连接。**连接详情** 窗口将打开。

    - 要对 **连接详情** 进行更改，请编辑 **标题** 和 **描述** 字段中的一个或两个，然后选择屏幕右下角的 **保存更改**。你也可以在此处取消更改。要更改 **身份验证方法**，请选择不同的身份验证方法，输入你的凭据（如适用），然后选择屏幕右下角的 **保存更改**。更改已保存。

        - 当 **用户名和密码** 是所选的身份验证方法时，你可以通过选择 **密码** 字段旁边的 **更新存储的密码** 来更新密码。在弹出窗口中，在第一个字段中输入新密码，然后在第二个字段中再次输入以确认。在弹出窗口中选择 **更新存储的密码**。新密码已保存。选择 **测试连接** 以确认连接有效。

        - 当 **AWS SigV4** 是所选的身份验证方法时，你可以通过选择 **更新存储的 AWS 凭据** 来更新凭据。在弹出窗口中，在第一个字段中输入新的访问密钥，在第二个字段中输入新的秘密密钥。在弹出窗口中选择 **更新存储的 AWS 凭据**。新凭据已保存。选择屏幕右上角的 **测试连接** 以确认连接有效。

5. 通过选中标题左侧的复选框然后选择 **删除 1 个连接** 来删除数据源连接。支持选择多个复选框以删除多个连接。或者，选择垃圾桶图标 ({::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/dashboards/trash-can-icon.png" class="inline-icon" alt="垃圾桶图标"/>{:/})。

示例数据源连接屏幕如下图所示。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/data-source-connection.png" alt="数据源连接屏幕" width="700">

### 通过开发工具控制台选择多个数据源

或者，你可以通过[开发工具]({{site.url}}{{site.baseurl}}/dashboards/dev-tools/index-dev/)控制台选择多个数据源。此选项提供了处理更广泛数据范围并深入了解代码和应用程序的能力。

观看以下 10 秒视频了解其实际操作。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/multidata-dev-tools.gif" alt="开发工具中的多个数据源演示">{: .img-fluid}

要通过开发工具控制台选择数据源，请按照以下步骤操作：

1. 找到你的 `opensearch_dashboards.yml` 副本并在你选择的编辑器中打开它。
2. 将 `data_source.enabled` 设置为 `true`。
3. 连接到 OpenSearch Dashboards 并在菜单中选择 **开发工具**。
4. 在 **控制台** 的编辑器窗格中输入以下查询，然后选择播放按钮：

    ```json
    GET /_cat/indices
    ```
    {% include copy-curl.html %}

5. 从 **数据源** 下拉菜单中选择一个数据源，然后查询该源。
6. 对你要选择的每个数据源重复上述步骤。

### 从连接的数据源将保存的对象上传到仪表板
要将保存的对象从连接的数据源上传到具有多个数据源的仪表板，请从数据源的 **保存的对象管理** 页面将它们导出为 NDJSON 文件。然后将该文件上传到仪表板的 **保存的对象管理** 页面。这种方法可以更容易地在仪表板之间传输保存的对象。以下 20 秒视频显示了此功能的实际操作。


<img src="{{site.url}}{{site.baseurl}}/images/dashboards/import_saved_objects_with_file_upload.gif" alt="保存的对象管理中的多个数据源">{: .img-fluid}

按照以下步骤从连接的数据源导入保存的对象：

1. 找到你的 `opensearch_dashboards.yml` 文件并在你喜欢的文本编辑器中打开它。
2. 将 `data_source.enabled` 设置为 `true`。
3. 连接到 OpenSearch Dashboards 并转到 **Dashboards 管理** > **保存的对象**。
4. 选择 **导入** > **选择文件** 并上传从连接的数据源获取的文件。
5. 从下拉菜单中选择适当的 **数据源**，设置你的 **冲突管理** 选项，然后选择 **导入** 按钮。

## 后续步骤

配置好多个数据源后，你可以开始探索这些数据。请参阅以下资源了解更多信息：

- 了解如何通过 OpenSearch Dashboards [管理索引模式]({{site.url}}{{site.baseurl}}/dashboards/management/index-patterns/)。
- 了解如何通过 OpenSearch Dashboards [使用索引管理进行数据索引]({{site.url}}{{site.baseurl}}/dashboards/im-dashboards/index/)。
- 了解如何[通过 OpenSearch Dashboards 连接 OpenSearch 和 Amazon S3]({{site.url}}{{site.baseurl}}/dashboards/management/S3-data-source/)。
- 了解[集成工具]({{site.url}}{{site.baseurl}}/integrations/index/)，它使你能够灵活地使用各种数据摄取方法并从 Dashboards UI 连接数据。

## 限制

此功能有一些限制：

* 多数据源功能仅支持基于索引模式的可视化。
* 不支持可视化类型 Time Series Visual Builder (TSVB)、Vega 和 Vega-Lite 以及 timeline。
* 不支持外部插件（如甘特图）和非可视化插件（如开发人员控制台）。
