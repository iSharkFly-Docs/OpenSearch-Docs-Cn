---
layout: default
title: 工具
parent: 代理和工具
has_children: true
has_toc: false
nav_order: 20
redirect_from: 
  - /ml-commons-plugin/extensibility/index/
---

# 工具
**2.12 版本引入**
{: .label .label-purple }

_工具_ 执行一组特定的任务。下表列出了 OpenSearch 支持的所有工具。

通过提供工具的 `type`、`parameters` 以及可选的 `description` 来指定工具。例如，您可以按以下方式指定 `AgentTool`：

```json
{
  "type": "AgentTool",
  "description": "A general agent to answer any question",
  "parameters": {
    "agent_id": "9X7xWI0Bpc3sThaJdY9i"
  }
}
```

每个工具都有一组特定于该工具的参数列表。在上面的示例中，`AgentTool` 接受它将运行的代理的 `agent_id`。有关参数列表，请参阅每个工具的文档。

| 工具 | 描述 |
|:---	|:---	|
|[`AgentTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/agent-tool/)	| 运行任何代理。|
|[`CatIndexTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/cat-index-tool/)	| 检索 OpenSearch 集群的索引信息。|
|[`IndexMappingTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index-mapping-tool/)	| 检索索引的映射和设置信息。|
|[`MLModelTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/ml-model-tool/)	| 运行机器学习模型。|
|[`NeuralSparseSearchTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/neural-sparse-tool/)	| 执行稀疏向量检索。|
|[`PPLTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/ppl-tool/)	| 将自然语言转换为管道处理语言 (PPL) 查询。|
|[`RAGTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/rag-tool/)	| 使用神经搜索或神经稀疏搜索检索文档，并集成大型语言模型来总结答案。|
|[`SearchAlertsTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/search-alerts-tool/)	| 搜索告警。|
|[`SearchAnomalyDetectorsTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/search-anomaly-detectors/)	| 搜索异常检测器。|
|[`SearchAnomalyResultsTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/search-anomaly-results/)	| 搜索异常检测器生成的异常检测结果。|
|[`SearchIndexTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/search-index-tool/)	| 使用查询领域特定语言 (DSL) 编写的查询搜索索引。|
|[`SearchMonitorsTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/search-monitors-tool/)	| 搜索告警监控器。|
|[`VectorDBTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/vector-db-tool/)	| 执行稠密向量检索。|
|[`VisualizationTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/visualization-tool/)	| 在 OpenSearch Dashboards 中查找可视化。|

## 开发者信息

代理和工具框架是灵活且可扩展的。您可以在[工具库](https://github.com/opensearch-project/skills/tree/main/src/main/java/org/opensearch/agent/tools)中找到 OpenSearch 提供的工具列表。对于不同的用例，您可以通过实现 [_Tool_ 接口](https://github.com/opensearch-project/ml-commons/blob/2.x/spi/src/main/java/org/opensearch/ml/common/spi/tools/Tool.java)来构建自己的工具。
