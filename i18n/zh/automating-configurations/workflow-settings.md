---
layout: default
title: 工作流设置
nav_order: 30
---

# 工作流设置

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
{: .warning}

以下键代表可配置的工作流设置。

|设置	|数据类型	|默认值	|描述	|
|:---	|:---	|:---	|:---	|
|`plugins.flow_framework.enabled`	|Boolean	|`false`	|Flow Framework API 是否启用。	|
|`plugins.flow_framework.max_workflows`	|Integer	|`1000`	|你可以创建的最大工作流数量。当限制超过 1,000 时，出于性能原因，现有工作流的数量被定义为下限，因此实际最大值可能会略微超过此值。	|
|`plugins.flow_framework.max_workflow_steps`	|Integer	|`50`	|工作流可以包含的最大步骤数。	|
|`plugins.flow_framework.request_timeout`	|时间单位	|`10s`	|REST 请求的默认超时时间，适用于内部搜索查询。	|
|`plugins.flow_framework.task_request_retry_duration`	|时间单位	|`5s`	|当步骤对应于产生 `task_id` 的 API 时，OpenSearch 将以此间隔重试直到完成。	|
