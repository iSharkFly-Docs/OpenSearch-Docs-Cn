---
layout: default
title: 高级设置
parent: Dashboards 管理
nav_order: 40
---

# 高级设置
更新于 2.10 版本
{: .label .label-purple }

使用 **高级设置** 页面修改控制 OpenSearch Dashboards 行为的设置。这些设置可用于自定义应用程序的外观和感觉、更改某些功能的行为等。以下图像显示了界面的视图。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/advanced-settings-ui.png" alt="高级设置界面" width="700"/>

要访问 **高级设置**，请转到 **Dashboards 管理** 并选择 **高级设置**。该页面分为几个部分，每个部分包含一组相关设置。你可以通过编辑字段来修改这些设置。完成更改后，选择 **保存** 以应用更改。

{::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/alert-icon.png" class="inline-icon" alt="警告图标"/>{:/} **注意**<br>某些设置需要你修改 [`opensearch_dashboards.yml` 文件](https://github.com/opensearch-project/OpenSearch-Dashboards/blob/main/config/opensearch_dashboards.yml)并重新启动 OpenSearch Dashboards。
{: .note}

## 所需权限

要修改设置，你必须拥有更改权限。有关向租户分配角色访问权限的指导，请参阅[多租户配置](https://opensearch.org/docs/latest/security/multi-tenancy/multi-tenancy-config/#give-roles-access-to-tenants)。
