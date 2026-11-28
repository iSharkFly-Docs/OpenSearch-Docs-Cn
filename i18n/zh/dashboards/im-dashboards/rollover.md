---
layout: default
title: 滚动更新
parent: 索引管理
nav_order: 40
redirect_from:
  - /dashboards/admin-ui-index/rollover/
---

# 滚动更新
引入于 2.6 版本
{: .label .label-purple }

OpenSearch Dashboards 允许你使用 **索引管理** 执行[索引滚动更新]({{site.url}}{{site.baseurl}}/im-plugin/ism/error-prevention/index/#rollover)操作。

## 数据流

要对数据流执行滚动更新操作，请执行以下步骤：

1. 在 **索引管理** 下，选择 **数据流**。

1. 选择 **操作**，然后选择 **滚动更新**，如下图所示。

    ![滚动更新]({{site.url}}{{site.baseurl}}/images/admin-ui-index/rollover1.png)

1. 在 **配置源** 下，选择要执行滚动更新操作的源数据流。

1. 选择 **滚动更新**，如下图所示。

    ![滚动更新]({{site.url}}{{site.baseurl}}/images/admin-ui-index/rollover3.png)

## 别名

要对别名执行滚动更新操作，请执行以下步骤：

1. 在 **索引管理** 下，选择 **别名**。

1. 选择 **操作**，然后选择 **滚动更新**，如下图所示。

    ![滚动更新]({{site.url}}{{site.baseurl}}/images/admin-ui-index/rollover2.png)

1. 在 **配置源** 下，选择要执行滚动更新操作的源别名。

1. 如果别名不包含写入索引，系统将提示你分配一个写入索引，如下图所示。

    ![滚动更新]({{site.url}}{{site.baseurl}}/images/admin-ui-index/rollover4.png)

1. 在 **配置新的滚动更新索引** 下的 **定义索引** 窗格中，指定索引名称和可选的索引别名。

1. 在 **索引设置** 下，指定主分片数量、副本数量和刷新间隔，如下图所示。

    ![滚动更新]({{site.url}}{{site.baseurl}}/images/admin-ui-index/rollover5.png)

1. 选择 **滚动更新**。
