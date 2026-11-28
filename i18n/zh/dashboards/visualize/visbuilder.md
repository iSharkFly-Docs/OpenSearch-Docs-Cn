---
layout: default
title: 使用 VisBuilder
parent: 构建数据可视化
nav_order: 100
redirect_from:
  - /dashboards/drag-drop-wizard/
---

# 使用 VisBuilder

VisBuilder 是一个实验性功能，不应在生产环境中使用。有关其进展的更新，或者如果你想留下有助于改进该功能的反馈，请参阅 [GitHub issue](https://github.com/opensearch-project/OpenSearch-Dashboards/issues/2280)。
{: .warning}

你可以使用 OpenSearch Dashboards 中的 VisBuilder 可视化类型通过拖放手势创建数据可视化。使用 VisBuilder，你可以：

* 无需预先选择可视化输出即可立即查看数据。
* 灵活地快速更改可视化类型和索引模式。
* 轻松在多个屏幕之间导航。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/vis-builder-2.png" alt="VisBuilder 新建可视化起始页">

## 在 OpenSearch Dashboards playground 中试用 VisBuilder

如果你想在不本地安装 OpenSearch 的情况下试用 VisBuilder，可以在 [Dashboards playground](https://playground.opensearch.org/app/vis-builder#/) 中进行。VisBuilder 默认启用。

## 在本地试用 VisBuilder

VisBuilder 默认启用。如果你想禁用它，请在 `opensearch_dashboards.yml` 文件中将功能标志 `vis_builder.enabled:` 设置为 `false`，如下所示：

```
# Set the value of this setting to false to disable VisBuilder
# functionality in Visualization.
vis_builder.enabled: false
``` 

按照以下步骤在你的环境中使用 VisBuilder 创建新的可视化：

1. 打开 Dashboards：
    - 如果你没有运行安全插件，请转到 http://localhost:5601。
    - 如果你正在运行安全插件，请转到 https://localhost:5601 并使用你的用户名和密码登录（默认为 admin/admin）。

2. 确认 **启用实验性可视化** 选项已打开。
   - 从顶部菜单中，选择 **管理** > **Dashboards 管理** > **高级设置**。
   - 选择 **可视化** 并验证该选项已打开。
   
   <img src="{{site.url}}{{site.baseurl}}/images/enable-experimental-viz.png" alt="启用实验性可视化" width="600">

3. 从顶部菜单中，选择 **Visualize** **>** **创建可视化** **>** **VisBuilder**。

   <img src="{{site.url}}{{site.baseurl}}/images/dashboards/vis-builder-1.png" alt="选择 VisBuilder 可视化类型" width="550">  

4. 将字段名称从左列拖放到 **配置** 面板以生成可视化。

以下是一个示例可视化。根据你的数据和选择的字段，你的可视化会有所不同。

<img src="{{site.url}}{{site.baseurl}}/images/drag-drop-generated-viz.png" alt="使用示例数据生成的可视化">
