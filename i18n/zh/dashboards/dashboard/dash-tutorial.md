---
layout: default
title: 仪表板教程
parent: 创建仪表板
nav_order: 5
has_children: false
---

# 教程: 创建仪表板

您可以使用 OpenSearch Dashboards 中的**仪表板**应用程序构建包含数据多个可视化表示的页面。

使用以下教程学习使用**仪表板**应用程序和 OpenSearch 示例数据创建仪表板。示例数据集具有可用于仪表板的现有示例可视化，或者您可以创建自己的可视化。教程演示如何做这两种操作。

有关仪表板 UI 的概述，请参阅[导航仪表板应用程序 UI]({{site.url}}{{site.baseurl}}/dashboards/dashboard/#navigating-the-dashboards-application-ui)。

## 前提条件

此页面上的教程使用 [OpenSearch Playground](https://playground.opensearch.org/app/home#/) 中已安装的[**示例电商数据**](https://playground.opensearch.org/app/home#/tutorial_directory)数据集。

如果您使用 OpenSearch Dashboards 的本地安装并且尚未添加示例数据，请参阅[准备数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/#add-sample-data)。

以下教程假设您使用现有的 OpenSearch Dashboards 安装或使用 [OpenSearch Playground](https://playground.opensearch.org/app/home#/)。根据您使用的是哪一个，某些功能可能不可用。例如，示例数据集可能不包含在您现有的安装中，并且在 OpenSearch Playground 中保存仪表板不是一个选项。
{: .note}

## 创建仪表板

要创建新仪表板，请执行以下步骤:

1. | 在经典导航中 | 在工作区导航中 |
   | :-- | :-- |
   | - 选择 **OpenSearch Dashboards** > **仪表板**。<br/>- 选择**仪表板**。 | 选择**仪表板**。 |

1. | 在经典导航中 | 在工作区导航中 |
   | :-- | :-- |
   | - 在仪表板面板中，选择**创建**。<br/>- 从下拉菜单中，选择**仪表板**。 | 从应用程序菜单中，选择**创建仪表板**。 |

## 添加现有可视化

要将保存的可视化添加到仪表板，请执行以下步骤:

1. 从应用程序面板中，选择**添加现有**。

1. 在**添加面板**对话框中，在**搜索**框中键入 `ecommerce` 以过滤可用可视化列表。

1. 从**添加面板**对话框中，选择 **[eCommerce] Sales by Category**。

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/cross-icon.png" class="inline-icon" alt="关闭图标"/>{:/} (关闭)图标以关闭对话框。

1. 使用[时间过滤器]({{site.url}}{{site.baseurl}}/dashboards/discover/time-filter/)选择 `Last 2 years` 作为时间窗口，如下图所示。

![时间过滤器设置为过去 2 年]({{site.url}}{{site.baseurl}}/images/dashboards/dash-tut-time-2-years.png){: width="40%" }

1. 拖动选择面积图中的窄数据带，如下图所示。

   ![显示拖动选择的可视化]({{site.url}}{{site.baseurl}}/images/dashboards/dash-tut-sales-drag.png){: width="60%" }

   数据调整为跨越数据显示的宽度，刻度自动调整，如下图所示。

   ![按类别销售的面积可视化]({{site.url}}{{site.baseurl}}/images/dashboards/dash-tut-sales-area.png){: width="60%" }

   交互式选择日期范围会导致绝对时间间隔。
   {: .note}

您已创建了一个包含单个面板的仪表板，您将在本教程中继续修改它。按照以下部分所述保存仪表板。


## 保存仪表板

要保存新仪表板，请执行以下步骤:

1. 在**仪表板**工具栏中，选择**保存**。

1. 在**保存仪表板**对话框中，在**标题**框中输入 `[Ecommerce] tutorial dashboard`。

1. 通过选择**将时间与仪表板一起存储**来保存时间过滤器与仪表板。

1. 选择**保存**。

1. 从应用程序菜单中选择**编辑**以继续编辑仪表板。


## 创建可视化

要在**仪表板**中创建新可视化，请执行以下步骤:

1. 从应用程序工具栏中，选择**创建新**。

1. 从**新可视化**窗口中，选择**指标**。

1. 在**新指标/选择源**对话框中，选择索引模式 **opensearch_dashboards_sample_data_ecommerce**。

1. 从工具栏中，选择**保存**。

1. 在**保存可视化**对话框中，输入可视化的标题。对于本教程，输入 `[eCommerce] Order Count`。

1. 选择**保存并返回**。

   **仪表板**应用程序保存指标可视化并将其添加到仪表板，如下图所示。

   ![包含按类别销售和订单计数指标面板的仪表板]({{site.url}}{{site.baseurl}}/images/dashboards/dash-tut-combined.png)


## 添加后续面板

向仪表板添加 Markdown 可视化。请执行以下步骤:

1. 从仪表板工具栏中，选择**添加**。

1. 从**添加面板**对话框中，选择 **[eCommerce] Markdown**。

1. 选择 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/cross-icon.png" class="inline-icon" alt="关闭图标"/>{:/} (关闭)图标以关闭对话框。

   **仪表板**应用程序将 Markdown 面板添加到仪表板，如下图所示。

   ![示例仪表板]({{site.url}}{{site.baseurl}}/images/dashboards/dash-tut-three-panel.png)


## 组织仪表板

您可以通过调整大小和重新排列面板来组织仪表板。移动和调整 Markdown 面板的大小以作为仪表板的标题和描述。请执行以下步骤:

1. 选择并按住面板顶部 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/gear-icon.png" class="inline-icon" alt="选项图标"/>{:/} (选项)图标左侧的任何位置。

1. 将面板拖动到应用程序面板的顶部。

   当您向上移动时，销售按类别面板会自动与 Markdown 面板交换位置。
1. 选择并按住面板右下角的 {::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/resize-icon.png" class="inline-icon" alt="调整大小图标"/>{:/} (调整大小)图标。

1. 拖动以使面板更长更窄，以便它作为仪表板整个上部的横幅。

   指标面板会自动向下移动以为调整大小的 Markdown 面板留出空间。

   生成的仪表板应如下图所示。

   ![示例仪表板]({{site.url}}{{site.baseurl}}/images/dashboards/dash-tut-banner.png)

1. 保存您的仪表板。请参阅[保存仪表板](#saving-a-dashboard)。
