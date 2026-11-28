---
layout: default
title: 工作流步骤
nav_order: 10
---

# 工作流步骤

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
{: .warning}

_工作流步骤_构成流程自动化的基本"构建块"。大多数步骤直接对应于 OpenSearch 或插件 API 操作，例如对机器学习（ML）连接器、模型和代理的 CRUD 操作。某些步骤通过在多个步骤中重用这些 API 期望的正文来简化配置。例如，一旦配置了一个_工具_，你可以将其与多个_代理_一起使用。

## 工作流步骤字段

工作流步骤正在积极开发中，以扩展自动化功能。工作流步骤（图节点）配置包括以下字段。

|字段	|数据类型	|必需/可选	|描述	|
|:---	|:---	|:---	|:---	|
|`id`	|String	|必需	|步骤的用户提供的 ID。ID 在给定工作流中必须唯一，对于标识步骤创建的资源很有用。例如，`register_agent` 步骤可能返回已注册的 `agent_id`。使用此 ID，你可以确定哪个步骤产生了哪个资源。	|
|`type`	|String	|必需	|要执行的操作类型，例如 `deploy_model`，对应于该步骤使用的 API。多个步骤可能共享相同的类型，但每个步骤必须有自己唯一的 ID。有关支持的类型列表，请参阅[工作流步骤类型](#工作流步骤类型)。	|
|`previous_node_inputs`	|Object	|可选	|一个键值映射，指定由工作流中前一步骤产生的用户输入。对于每个键值对，键是前一步骤的 `id`，值是将作为工作流中前一步骤输出产生的 API 正文字段名称（如 `model_id`）。例如，`register_remote_model`（键）可能产生后续 `deploy_model` 步骤所需的 `model_id`（值）。<br>图边会自动添加到工作流中，将前一步骤的键连接为源，将当前节点连接为目标。<br>在某些情况下，你可以在此字段中包含[附加输入](#附加字段)。	|
|`user_inputs`	|Object	|可选	|此特定步骤对应 API 支持的输入的键值映射。某些输入对于 API 是必需的，而其他输入是可选的。如果已知，必需输入可以在此处指定，或在 `previous_node_inputs` 字段中指定。[Get Workflow Steps API]({{site.url}}{{site.baseurl}}/automating-configurations/api/get-workflow-steps/) 标识必需输入和步骤输出。<br>替换在字符串值、字符串列表和具有字符串值的映射中受支持。模式 `{% raw %}${{previous_step_id.output_key}}{% endraw %}` 将被前一步骤输出中具有给定键的值替换。例如，如果用户输入中的参数映射包含一个键 `embedding_model_id`，其值为 `{% raw %}${{deploy_embedding_model.model_id}}{% endraw %}`，则 `deploy_embedding_model` 步骤的 `model_id` 输出将在此处被替换。这执行与 `previous_node_input` 映射类似的功能，但不经过验证且不会自动推断边。<br>在某些情况下，你可以在此字段中包含[附加输入](#附加字段)。	|

## 工作流步骤类型

下表列出了工作流步骤类型。这些步骤的 `user_inputs` 字段直接对应于链接的 API。

|步骤类型	|对应 API	|描述	|
|---	|---	|---	|
|`noop`	|无 API	|一个不执行任何操作的无操作（no-op）步骤。在某些情况下，它可能对同步并行步骤有用。	|
|`create_connector`	|[Create Connector]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/create-connector/)	|创建到第三方平台上托管的模型的连接器。	|
|`delete_connector`	|[Delete Connector]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/delete-connector/)	|删除到第三方平台上托管的模型的连接器。	|
|`register_model_group`	|[Register Model Group]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-group-apis/register-model-group/)	|注册模型组。当组中没有模型时，模型组将自动删除。	|
|`register_remote_model`	|[Register Model（远程）]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/#register-a-model-hosted-on-a-third-party-platform)	|注册托管在第三方平台上的模型。如果 `user_inputs` 字段包含设置为 `true` 的 `deploy` 键，则还会部署模型。	|
|`register_local_pretrained_model`	|[Register Model（预训练）]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/#register-a-pretrained-text-embedding-model)	|注册托管在你的 OpenSearch 集群上的 OpenSearch 提供的预训练文本嵌入模型。如果 `user_inputs` 字段包含设置为 `true` 的 `deploy` 键，则还会部署模型。	|
|`register_local_sparse_encoding_model`	|[Register Model（稀疏编码）]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/#register-a-pretrained-sparse-encoding-model)	|注册托管在你的 OpenSearch 集群上的 OpenSearch 提供的预训练稀疏编码模型。如果 `user_inputs` 字段包含设置为 `true` 的 `deploy` 键，则还会部署模型。	|
|`register_local_custom_model`	|[Register Model（自定义）]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/#register-a-custom-model)	|注册托管在你的 OpenSearch 集群上的自定义模型。如果 `user_inputs` 字段包含设置为 `true` 的 `deploy` 键，则还会部署模型。	|
|`delete_model`	|[Delete Model]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/delete-model/)	|注销并删除模型。	|
|`deploy_model`	|[Deploy Model]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/deploy-model/)	|将已注册的模型部署到内存中。	|
|`undeploy_model`	|[Undeploy Model]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/undeploy-model/)	|从内存中取消部署已部署的模型。	|
|`register_agent`	|[Register Agent API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/)	|作为 ML Commons Agent Framework 的一部分注册代理。	|
|`delete_agent`	|[Delete Agent API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/)	|删除代理。	|
|`create_tool`	|无 API	|一个特殊情况的非 API 步骤，封装了 ML Commons Agent Framework 中代理的工具规范。这些将作为 `previous_node_inputs` 列出在适当的注册代理步骤中，其值设置为 `tools`。	|

## 附加字段

在指定时，你可以在 `user_inputs` 字段中包含以下附加字段。

|字段	|数据类型	|描述	|
|---	|---	|---	|
|`node_timeout`	|时间单位	|此步骤的用户提供的超时时间。例如，`20s` 表示 20 秒超时。	|
|`deploy`	|Boolean	|适用于 Register Model 步骤类型。如果设置为 `true`，还会执行 Deploy Model 步骤。	|
|`tools_order`	|List	|仅适用于 Register Agent 步骤类型。指定 `tools` 的顺序。例如，指定 `["foo_tool", "bar_tool"]` 以按该顺序排列这些工具。	|

在指定时，你可以在 `previous_node_inputs` 字段中包含以下附加字段。

|字段	|数据类型	|描述	|
|---	|---	|---	|
|`model_id`	|String	|`model_id` 用作多个步骤的输入。作为 Register Agent 步骤类型的特殊情况，如果 `user_inputs` 中不存在 `llm.model_id` 字段且 `previous_node_inputs` 中也不存在，则前一节点的 `model_id` 字段可以用作模型 ID 的备份。	|

## 示例工作流步骤

有关示例工作流步骤实现，请参阅[工作流教程]({{site.url}}{{site.baseurl}}/automating-configurations/workflow-tutorial/)。
