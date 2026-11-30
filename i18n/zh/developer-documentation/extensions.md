---
title: 扩展
---

# 扩展

::: danger 警告
扩展（Extensions）是一项实验性功能。因此，我们不建议在生产环境中使用扩展。如需了解扩展的最新进展，或者希望提供有助于改进该功能的反馈，请参阅 [GitHub 上的 issue](https://github.com/opensearch-project/OpenSearch/issues/2447)。
:::

在引入扩展之前，插件是扩展 OpenSearch 功能的唯一方式。然而，插件存在明显的缺点：它们需要频繁更新才能与 OpenSearch 核心保持同步；由于它们与 OpenSearch 运行在同一进程中，因此会带来安全风险；而且更新或安装插件需要完全重启集群。此外，一旦插件发生故障，可能会对集群造成致命影响。

扩展提供了一种更简单、更安全的 OpenSearch 定制方式。扩展支持插件的所有功能，并允许你为 OpenSearch 构建更多模块化功能。[OpenSearch SDK for Java](https://github.com/opensearch-project/opensearch-sdk-java/) 提供了可用于开发扩展的类和接口库。扩展与 OpenSearch 核心解耦，无需频繁更新。此外，扩展可以运行在单独的进程中或另一个节点上，并且可以在集群运行时安装。

## 入门

参考以下文档开始使用扩展：

### 第 1 步：了解基础知识

阅读[设计文档](https://opensearch-project.github.io/opensearch-sdk-java/DESIGN.html)，了解扩展的架构以及扩展的工作原理。

### 第 2 步：动手试用

按照[开发者指南中"入门"部分](https://opensearch-project.github.io/opensearch-sdk-java/DEVELOPER_GUIDE.html#getting-started)的详细步骤，尝试运行 Hello World 示例扩展。

### 第 3 步：创建你自己的扩展

按照[本教程](https://opensearch-project.github.io/opensearch-sdk-java/CREATE_YOUR_FIRST_EXTENSION.html)中的说明，开发一个自定义的增删改查（CRUD）扩展。

### 第 4 步：了解如何部署扩展

有关构建、测试和运行扩展的说明，请参阅[开发者指南中"开发你自己的扩展"部分](https://opensearch-project.github.io/opensearch-sdk-java/DEVELOPER_GUIDE.html#developing-your-own-extension)。

<!-- TODO: add the link after the release
## Extensions Javadoc

For a complete extensions class hierarchy, see the [Javadoc](Link TBD).
-->

## 插件迁移

[异常检测（Anomaly Detection）插件](https://github.com/opensearch-project/anomaly-detection)现已[以扩展的形式实现](https://github.com/opensearch-project/anomaly-detection/tree/feature/extensions)。详情请参阅[此 GitHub issue](https://github.com/opensearch-project/OpenSearch/issues/3635)。

有关将现有插件迁移为扩展的建议，请参阅[插件迁移文档](https://opensearch-project.github.io/opensearch-sdk-java/PLUGIN_MIGRATION.html)。
