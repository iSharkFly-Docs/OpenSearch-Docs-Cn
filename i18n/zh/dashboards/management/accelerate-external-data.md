---
layout: default
title: 使用 OpenSearch 索引优化查询性能
parent: 将 Amazon S3 连接到 OpenSearch
grand_parent: 数据源
nav_order: 15
has_children: false
---

# 使用 OpenSearch 索引优化查询性能
引入于 2.11 版本
{: .label .label-purple }


由于网络延迟、数据转换和数据量等原因，使用外部数据源时查询性能可能会变慢。你可以使用 OpenSearch 索引（如跳过索引或覆盖索引）来优化查询性能。_跳过索引_ 使用跳过加速方法（如分区、最小和最大值以及值集）来摄取和创建紧凑的聚合数据结构。这使它们成为直接查询场景的经济选择。_覆盖索引_ 将源中的全部或部分数据摄取到 OpenSearch 中，使其可以使用所有 OpenSearch Dashboards 和插件功能。有关此功能索引过程的全面指导，请参阅 [Flint Index Reference Manual](https://github.com/opensearch-project/opensearch-spark/blob/main/docs/index.md)。

## 数据源用例：加速性能

要开始使用 **数据源** 中可用的 **加速性能** 用例，请按照以下步骤操作：

1. 转到 **OpenSearch Dashboards** > **查询工作台**，然后从左上角的 **数据源** 下拉菜单中选择你的 Amazon S3 数据源。
2. 从左侧导航菜单中选择一个数据库。以下图像显示了使用 `http_logs` 数据库的示例。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/query-workbench-accelerate-data.png" alt="查询工作台加速数据 UI" width="700"/>

3. 在表中查看结果并确认你有所需的数据。
4. 按照以下步骤创建 OpenSearch 索引：
    1. 选择 **加速数据** 按钮。将出现一个弹出窗口。示例如下图所示。

   <img src="{{site.url}}{{site.baseurl}}/images/dashboards/accelerate-data-popup.png" alt="加速数据弹出窗口" width="700"/>

    2. 在 **选择数据字段** 中输入你的详情。在 **数据库** 字段中，选择所需的加速索引：**跳过索引** 或 **覆盖索引**。_跳过索引_ 使用跳过加速方法（如分区、最小/最大和值集）使用紧凑的聚合数据结构来摄取数据。这使它们成为直接查询场景的经济选择。_覆盖索引_ 将源中的全部或部分数据摄取到 OpenSearch 中，使其可以使用所有 OpenSearch Dashboards 和插件功能。
    
5. 在 **索引设置** 下，输入加速索引的信息。有关命名的信息，请选择 **帮助**。请注意，Amazon S3 表一次只能有一个跳过索引。示例如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/skipping-index-settings.png" alt="跳过索引设置" width="700"/>

### 定义跳过索引设置

1. 在 **跳过索引定义** 下，选择 **添加字段** 按钮以定义跳过索引加速方法并选择要添加的字段。示例如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/add-fields-skipping-index.png" alt="跳过索引添加字段" width="700"/> 

2. 选择 **复制查询到编辑器** 按钮以应用你的跳过索引设置。
3. 在表窗格中查看跳过索引查询详情，然后选择 **运行** 按钮。你的索引将添加到包含数据库列表的左侧导航菜单中。示例如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/query-workbench-S3.png" alt="运行跳过或覆盖索引 UI" width="700"/>

### 定义覆盖索引设置

1. 在 **索引设置** 下，输入有效的索引名称。请注意，每个 Amazon S3 表可以有多个覆盖索引。示例如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/covering-index-naming.png" alt="覆盖索引设置" width="700"/>

2. 添加索引名称后，通过选择 **覆盖索引定义** 下的 `(在此处添加字段)` 来定义覆盖索引字段。示例如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/covering-index-fields.png" alt="覆盖索引字段命名" width="700"/>

3. 选择 **复制查询到编辑器** 按钮以应用你的覆盖索引设置。
4. 在表窗格中查看覆盖索引查询详情，然后选择 **运行** 按钮。你的索引将添加到包含数据库列表的左侧导航菜单中。示例 UI 如下图所示。
 
     <img src="{{site.url}}{{site.baseurl}}/images/dashboards/run-index-query-workbench.png" alt="在查询工作台中运行索引" width="700"/>

## 限制

此功能仍在开发中，因此有一些限制。有关实时更新，请参阅 [GitHub 上的开发人员文档](https://github.com/opensearch-project/opensearch-spark/blob/main/docs/index.md#limitations)。
