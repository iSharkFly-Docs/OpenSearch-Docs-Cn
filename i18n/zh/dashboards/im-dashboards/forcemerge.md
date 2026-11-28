---
layout: default
title: 强制合并
parent: 索引管理
nav_order: 30
redirect_from:
  - /dashboards/admin-ui-index/forcemerge/
---

# 强制合并
引入于 2.6 版本
{: .label .label-purple }

OpenSearch Dashboards 允许你使用 **索引管理** 对两个或多个索引执行[强制合并]({{site.url}}{{site.baseurl}}/im-plugin/ism/error-prevention/index#force_merge)操作。

## 强制合并索引

要对两个或多个索引执行强制合并操作，请执行以下步骤：

1. 在 **索引管理** 下，选择 **索引**。

1. 选择要强制合并的索引。

1. 选择 **操作**，然后选择 **强制合并**，如下图所示。

    ![强制合并]({{site.url}}{{site.baseurl}}/images/admin-ui-index/forcemerge1.png)

1. 在 **配置源索引** 下，指定要强制合并的索引。

1. 可选地，在 **高级设置** 下，你可以选择 **冲刷索引** 或 **仅清除删除**，然后指定要合并到的 **最大段数**，如下图所示。

    ![强制合并]({{site.url}}{{site.baseurl}}/images/admin-ui-index/forcemerge2.png)

## 强制合并数据流

要对两个或多个索引执行强制合并操作，请执行以下步骤：

1. 在 **索引管理** 下，选择 **数据流**。

1. 选择要强制合并的数据流。

1. 选择 **操作**，然后选择 **强制合并**。

1. 在 **配置源索引** 下，指定要强制合并的数据流。

1. 可选地，在 **高级设置** 下，你可以选择 **冲刷索引** 或 **仅清除删除**，然后指定要合并到的 **最大段数**，如下图所示。

    ![强制合并]({{site.url}}{{site.baseurl}}/images/admin-ui-index/forcemerge2.png)
