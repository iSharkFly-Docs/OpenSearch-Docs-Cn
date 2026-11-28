---
layout: default
title: 重大变更
nav_order: 5
permalink: /breaking-changes/
---

## 1.x

### 迁移到 OpenSearch 以及嵌套 JSON 对象数量限制

从 Elasticsearch OSS 6.8 版本迁移到 OpenSearch 1.x 版本时，如果集群中包含任何文档，且该文档在所有字段中的嵌套 JSON 对象超过 10,000 个，迁移将失败。Elasticsearch 7.0 版本引入了 `index.mapping.nested_objects.limit` 设置以防止内存溢出错误，并将默认值设为 `10000`。OpenSearch 从诞生之初就采用了此设置，并强制执行嵌套 JSON 对象的限制。但是，由于此设置在 Elasticsearch 6.8 中不存在且不被该版本识别，当任何文档中的嵌套 JSON 对象数量超过默认限制时，迁移到 OpenSearch 1.x 可能导致兼容性问题，阻止 Elasticsearch 6.8 和 OpenSearch 1.x 版本之间的分片重新分配。

因此，我们建议在尝试从 Elasticsearch 6.8 迁移之前评估你的数据是否符合这些限制。


## 2.0.0

### 移除映射类型参数

`type` 参数已从所有 OpenSearch API 端点中移除。取而代之的是，索引可以按文档类型进行分类。更多详情请参见问题 [#1940](https://github.com/opensearch-project/opensearch/issues/1940)。

### 弃用非包容性术语

非包容性术语在 2.x 版本中已弃用，将在 OpenSearch 3.0 中永久移除。我们使用以下替代术语：

- "Whitelist"（白名单）现为 "Allow list"（允许列表）
- "Blacklist"（黑名单）现为 "Deny list"（拒绝列表）
- "Master"（主节点）现为 "Cluster Manager"（集群管理器）

### 添加 OpenSearch 通知插件

在 OpenSearch 2.0 中，告警插件现已与新的通知插件集成。如果你想继续使用告警插件中的通知操作，请安装新的后端插件 `notifications-core` 和 `notifications`。如果你想在 OpenSearch Dashboards 中管理通知，请使用新的 `notificationsDashboards` 插件。更多信息请参见 OpenSearch 文档页面上的[通知]({{site.url}}{{site.baseurl}}/observing-your-data/notifications/index/)。

### 停止支持 JDK 8

Lucene 升级迫使 OpenSearch 停止支持 JDK 8。因此，[Java 高级 REST 客户端]({{site.url}}{{site.baseurl}}/clients/java-rest-high-level/)不再支持 JDK 8。恢复 JDK 8 支持目前是 `opensearch-java` 提案 [#156](https://github.com/opensearch-project/opensearch-java/issues/156)，需要从 Java 客户端中移除 OpenSearch 核心作为依赖项（问题 [#262](https://github.com/opensearch-project/opensearch-java/issues/262)）。


## 2.5.0

### 文本字段通配符查询行为

OpenSearch 2.5 包含一个错误修复，以纠正文本字段上 `wildcard` 查询的 `case_insensitive` 参数行为。因此，在错误修复之前忽略大小写敏感性并错误返回结果的文本字段通配符查询将不会返回相同的结果。更多信息请参见问题 [#8711](https://github.com/opensearch-project/OpenSearch/issues/8711)。
