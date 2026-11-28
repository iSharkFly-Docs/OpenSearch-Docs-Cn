---
layout: default
title: 索引模式
parent: Dashboards 管理
nav_order: 10
---

# 索引模式

索引模式对于访问 OpenSearch 数据至关重要。_索引模式_ 引用一个或多个索引、数据流或索引别名。例如，索引模式可以指向你昨天的日志数据或所有包含该数据的索引。

如果你将数据存储在多个索引中，创建索引模式使你的可视化能够从所有匹配索引模式的索引中检索数据。你需要创建索引模式来定义如何检索数据以及如何格式化字段，以便你可以查询、搜索和显示数据。

## 入门

在本教程中，你将学习创建索引模式。

{::nomarkdown}<img src="{{site.url}}{{site.baseurl}}/images/icons/alert-icon.png" class="inline-icon" alt="警告图标" size="m"/>{:/}**注意**<br>
要创建或修改索引模式，你必须拥有创建、管理和删除权限。请联系你的管理员获取支持。有关更多信息，请参阅[多租户配置]({{site.url}}{{site.baseurl}}/security/multi-tenancy/multi-tenancy-config/#give-roles-access-to-tenants)。
{: .note}

## 前提条件

在创建索引模式之前，你的数据必须已被索引。要了解如何在 OpenSearch 中索引数据，请参阅[管理索引]({{site.url}}{{site.baseurl}}/im-plugin/index/)。

## 最佳实践

创建索引模式时，请考虑以下最佳实践：

- **使索引模式具体化。** 不要创建匹配所有索引的索引模式，而是创建匹配所有以某个前缀开头的索引的索引模式，例如 `my-index-`。索引模式越具体，查询和分析数据就越好。
- **谨慎使用通配符。** 通配符可用于匹配多个索引，但它们也会使管理索引模式变得更加困难。尽量具体地使用通配符。
- **测试索引模式。** 确保测试索引模式以确保它们匹配正确的索引。

## 创建索引模式

如果你添加了示例数据，你就有了可用于分析该数据的索引模式。要为你自己的数据创建索引模式，请按照以下步骤操作。

### 步骤 1：定义索引模式

1. 转到 OpenSearch Dashboards，然后选择 **管理** > **Dashboards 管理** > **索引模式**。
2. 选择 **创建索引模式**。
3. 从 **创建索引模式** 窗口中，通过在 **索引模式名称** 字段中输入索引模式的名称来定义索引模式。一旦你开始输入，Dashboards 会自动添加通配符 `*`。使用通配符有助于将索引模式匹配到多个源或索引。当你开始输入时，会出现一个下拉列表，显示所有匹配索引模式的索引。
4. 选择 **下一步**。

以下图像显示了步骤 1 的示例。请注意，索引模式 `security*` 匹配三个索引。通过使用通配符 `*` 定义模式，你可以查询和可视化索引中的所有数据。

<img src="{{site.url}}{{site.baseurl}}/images/dashboards/index-patterns-step1.png" alt="索引模式步骤 1 UI" width="700"/>

### 步骤 2：配置设置

1. 从下拉菜单中选择 `@timestamp` 以指定 OpenSearch 在根据时间过滤文档时使用的时间字段。选择此时间过滤器确定时间过滤器应用于哪个字段。它可以是请求的时间戳或任何相关的时间戳字段。如果你不想使用时间过滤器，请从下拉菜单中选择该选项。如果你选择此选项，OpenSearch 将返回匹配该模式的索引中的所有数据。

2. 选择 **创建索引模式**。示例如下图所示。

    <img src="{{site.url}}{{site.baseurl}}/images/dashboards/index-pattern-step2.png" alt="索引模式步骤 2 UI" width="700"/>

创建索引模式后，你可以查看匹配索引的映射。在表中，你可以看到字段列表及其数据类型和属性。示例如下图所示。

<img src="{{site.url}}{{site.baseurl}}//images/dashboards/index-pattern-table.png" alt="索引模式表 UI" width="700"/>

## 后续步骤

- [通过可视化了解你的数据]({{site.url}}{{site.baseurl}}/dashboards/visualize/viz-index/)。
- [深入挖掘你的数据]({{site.url}}{{site.baseurl}}/dashboards/discover/index-discover/)。
