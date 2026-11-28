---
layout: default
title: 工作流教程
nav_order: 20
---

# 工作流教程

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
{: .warning}

你可以使用 Chain-of-Thought（CoT）代理自动化常见用例（如对话聊天）的设置。_代理_编排并运行 ML 模型和工具。_工具_执行一组特定任务。本页面提供了设置 CoT 代理的完整示例。有关代理和工具的更多信息，请参阅[代理和工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/)。

设置需要以下 API 请求序列，已预配的资源将用于后续请求。以下列表概述了此工作流所需的步骤。步骤名称对应于模板中的名称：

1. **在集群上部署模型**
    * [`create_connector_1`](#create_connector_1)：创建到外部托管模型的连接器。
    * [`register_model_2`](#register_model_2)：使用你创建的连接器注册模型。
    * [`deploy_model_3`](#deploy_model_3)：部署模型。
1. **使用已部署的模型进行推理**
    * 设置执行特定任务的多个工具：
      * [`cat_index_tool`](#cat_index_tool)：设置一个工具来获取索引信息。
      * [`ml_model_tool`](#ml_model_tool)：设置一个机器学习（ML）模型工具。
    * 设置一个或多个使用这些工具组合的代理：
      * [`sub_agent`](#sub_agent)：创建一个使用 `cat_index_tool` 的代理。
    * 设置代表这些代理的工具：
      * [`agent_tool`](#agent_tool)：包装 `sub_agent` 以便你可以将其用作工具。
    * [`root_agent`](#root_agent)：设置一个根代理，可以将任务委托给工具或另一个代理。

以下部分详细描述了这些步骤。有关完整的工作流模板，请参阅[完整 YAML 工作流模板](#完整-yaml-工作流模板)。

## 工作流图

前一部分描述的工作流被组织成一个[模板](#完整-yaml-工作流模板)。请注意，你可以按多种方式排序步骤。在示例模板中，`ml_model_tool` 步骤指定在 `root_agent` 步骤之前，但你可以在 `deploy_model_3` 步骤之后和 `root_agent` 步骤之前的任何时刻指定它。下图显示了 OpenSearch 为模板中按指定顺序排列的所有步骤创建的有向无环图（DAG）。

![示例工作流步骤图]({{site.url}}{{site.baseurl}}/images/automatic-workflow-dag.png){:style="width: 100%; max-width: 600px;" class="img-centered"}

## 1. 在集群上部署模型

要在集群上部署模型，你需要创建到模型的连接器、注册模型并部署模型。

<!-- vale off -->
### create_connector_1
<!-- vale on -->

工作流的第一步是创建到外部托管模型的连接器（在以下示例中，此步骤称为 `create_connector_1`）。`user_inputs` 字段的内容与 ML Commons [Create Connector API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/create-connector/) 完全匹配：

```yaml
nodes:
- id: create_connector_1
  type: create_connector
  user_inputs:
    name: OpenAI Chat Connector
    description: The connector to public OpenAI model service for GPT 3.5
    version: '1'
    protocol: http
    parameters:
      endpoint: api.openai.com
      model: gpt-3.5-turbo
    credential:
      openAI_key: '12345'
    actions:
    - action_type: predict
      method: POST
      url: https://${parameters.endpoint}/v1/chat/completions
```

当你创建连接器时，OpenSearch 返回一个 `connector_id`，你需要它来注册模型。

<!-- vale off -->
### register_model_2
<!-- vale on -->

注册模型时，`previous_node_inputs` 字段告诉 OpenSearch 从 `create_connector_1` 步骤的输出中获取所需的 `connector_id`。[Register Model API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/) 所需的其他输入包含在 `user_inputs` 字段中：

```yaml
- id: register_model_2
  type: register_remote_model
  previous_node_inputs:
    create_connector_1: connector_id
  user_inputs:
    name: openAI-gpt-3.5-turbo
    function_name: remote
    description: test model
```

此步骤的输出是一个 `model_id`。然后你必须将已注册的模型部署到集群。

<!-- vale off -->
### deploy_model_3
<!-- vale on -->

[Deploy Model API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/deploy-model/) 需要上一步的 `model_id`，如 `previous_node_inputs` 字段中所指定：

```yaml
- id: deploy_model_3
  type: deploy_model
  # 此步骤需要上一步输出产生的 model_id
  previous_node_inputs:
    register_model_2: model_id
```

直接使用 Deploy Model API 时，会返回一个任务 ID，需要使用 [Tasks API](https://opensearch.org/docs/latest/ml-commons-plugin/api/tasks-apis/get-task/) 来确定部署何时完成。自动化工作流消除了手动状态检查，直接返回最终的 `model_id`。

### 排序步骤

要将这些步骤按顺序排列，你必须通过图中的边将它们连接起来。当步骤中存在 `previous_node_input` 字段时，OpenSearch 会自动为此步骤创建一个具有 `source` 和 `dest` 字段的节点。`source` 的输出是 `dest` 所需的输入。例如，`register_model_2` 步骤需要 `create_connector_1` 步骤的 `connector_id`。同样，`deploy_model_3` 步骤需要 `register_model_2` 步骤的 `model_id`。因此，OpenSearch 创建图中的前两条边如下，以匹配输出与所需输入，并在缺少所需输入时引发错误：

```yaml
edges:
- source: create_connector_1
  dest: register_model_2
- source: register_model_2
  dest: deploy_model_3
```

如果你定义了 `previous_node_inputs`，则定义边是可选的。
{: .note}

## 2. 使用已部署的模型进行推理

CoT 代理可以在工具中使用已部署的模型。此步骤并不严格对应于 API，而是代表 [Register Agent API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/) 所需正文的一个组件。这简化了注册请求并允许在多个代理中重用相同的工具。有关代理和工具的更多信息，请参阅[代理和工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/)。

<!-- vale off -->
### cat_index_tool
<!-- vale on -->

你可以配置 CoT 代理使用的其他工具。例如，你可以按如下方式配置 `cat_index_tool`。此工具不依赖于任何前面的步骤：

```yaml
- id: cat_index_tool
  type: create_tool
  user_inputs:
    name: CatIndexTool
    type: CatIndexTool
    parameters:
      max_iteration: 5
```

<!-- vale off -->
### sub_agent
<!-- vale on -->

要在代理配置中使用 `cat_index_tool`，请在代理的 `previous_node_inputs` 字段中将其指定为工具之一。你可以根据需要将其他工具添加到 `previous_node_inputs`。代理还需要一个大型语言模型（LLM）来与工具进行推理。LLM 由 `llm.model_id` 字段定义。此示例假设将使用 `deploy_model_3` 步骤的 `model_id`。但是，如果已部署另一个模型，则可以在 `user_inputs` 字段中包含该先前部署的模型的 `model_id`：

```yaml
- id: sub_agent
  type: register_agent
  previous_node_inputs:
    # 当 llm.model_id 不存在时，可以将其用作后备值
    deploy-model-3: model_id
    cat_index_tool: tools
  user_inputs:
    name: Sub Agent
    type: conversational
    description: this is a test agent
    parameters:
      hello: world
    llm.parameters:
      max_iteration: '5'
      stop_when_no_tool_found: 'true'
    memory:
      type: conversation_index
    app_type: chatbot
```

OpenSearch 将自动创建以下边，以便代理可以从前一节点检索字段：

```yaml
- source: cat_index_tool
  dest: sub_agent
- source: deploy_model_3
  dest: sub_agent
```

<!-- vale off -->
### agent_tool
<!-- vale on -->

你可以将代理用作另一个代理的工具。注册代理会在输出中产生一个 `agent_id`。以下步骤定义了一个使用上一步 `agent_id` 的工具：

```yaml
- id: agent_tool
  type: create_tool
  previous_node_inputs:
    sub_agent: agent_id
  user_inputs:
    name: AgentTool
    type: AgentTool
    description: Agent Tool
    parameters:
      max_iteration: 5
```

OpenSearch 自动创建一条边连接，因为此步骤指定了 `previous_node_input`：

```yaml
- source: sub_agent
  dest: agent_tool
```

<!-- vale off -->
### ml_model_tool
<!-- vale on -->

工具可以引用 ML 模型。此示例从前一步骤中部署的模型获取所需的 `model_id`：

```yaml
- id: ml_model_tool
  type: create_tool
  previous_node_inputs:
    deploy-model-3: model_id
  user_inputs:
    name: MLModelTool
    type: MLModelTool
    alias: language_model_tool
    description: A general tool to answer any question.
    parameters:
      prompt: Answer the question as best you can.
      response_filter: choices[0].message.content
```

OpenSearch 自动创建一条边以使用 `previous_node_input`：

```yaml
- source: deploy-model-3
  dest: ml_model_tool
```

<!-- vale off -->
### root_agent
<!-- vale on -->

对话聊天应用程序将与单个根代理通信，该代理在其 `tools` 字段中包含 ML 模型工具和代理工具。它还将从已部署的模型中获取 `llm.model_id`。某些代理要求工具按特定顺序排列，可以通过在用户输入中包含 `tools_order` 字段来强制执行：

```yaml
- id: root_agent
  type: register_agent
  previous_node_inputs:
    deploy-model-3: model_id
    ml_model_tool: tools
    agent_tool: tools
  user_inputs:
    name: DEMO-Test_Agent_For_CoT
    type: conversational
    description: this is a test agent
    parameters:
      prompt: Answer the question as best you can.
    llm.parameters:
      max_iteration: '5'
      stop_when_no_tool_found: 'true'
    tools_order: ['agent_tool', 'ml_model_tool']
    memory:
      type: conversation_index
    app_type: chatbot
```

OpenSearch 自动为 `previous_node_input` 源创建边：

```yaml
- source: deploy-model-3
  dest: root_agent
- source: ml_model_tool
  dest: root_agent
- source: agent_tool
  dest: root_agent
```

有关 OpenSearch 为此工作流创建的完整 DAG，请参阅[工作流图](#工作流图)。

## 完整 YAML 工作流模板

以下是包含 YAML 格式所有 `provision` 工作流步骤的最终模板：

<details open markdown="block">
  <summary>
    YAML 模板
  </summary>
  {: .text-delta}

```yaml
# 此模板演示了为 Chain-of-Thought 聊天机器人预配资源
name: tool-register-agent
description: test case
use_case: REGISTER_AGENT
version:
  template: 1.0.0
  compatibility:
  - 2.12.0
  - 3.0.0
workflows:
  # 此工作流定义了使用 Provision Workflow API 时要执行的操作
  provision:
    nodes:
    # 前三个节点创建到远程模型的连接器，注册并部署该模型
    - id: create_connector_1
      type: create_connector
      user_inputs:
        name: OpenAI Chat Connector
        description: The connector to public OpenAI model service for GPT 3.5
        version: '1'
        protocol: http
        parameters:
          endpoint: api.openai.com
          model: gpt-3.5-turbo
        credential:
          openAI_key: '12345'
        actions:
        - action_type: predict
          method: POST
          url: https://${parameters.endpoint}/v1/chat/completions
    - id: register_model_2
      type: register_remote_model
      previous_node_inputs:
        create_connector_1: connector_id
      user_inputs:
        # 可以在此处添加 deploy: true 而不是下面的部署步骤
        name: openAI-gpt-3.5-turbo
        description: test model
    - id: deploy_model_3
      type: deploy_model
      previous_node_inputs:
        register_model_2: model_id
    # 为示例目的，deploy_model_3 步骤输出获得的 model_id 将用于下面的多个步骤
    # 但是，任何其他已部署的 model_id 都可以用于这些步骤
    # 这是 Agent Framework 的一个示例工具
    - id: cat_index_tool
      type: create_tool
      user_inputs:
        name: CatIndexTool
        type: CatIndexTool
        parameters:
          max_iteration: 5
    # 这个简单的代理只有一个工具，但可以配置多个工具
    - id: sub_agent
      type: register_agent
      previous_node_inputs:
        deploy-model-3: model_id
        cat_index_tool: tools
      user_inputs:
        name: Sub Agent
        type: conversational
        parameters:
          hello: world
        llm.parameters:
          max_iteration: '5'
          stop_when_no_tool_found: 'true'
        memory:
          type: conversation_index
        app_type: chatbot
    # 代理本身可以在嵌套关系中用作工具
    - id: agent_tool
      type: create_tool
      previous_node_inputs:
        sub_agent: agent_id
      user_inputs:
        name: AgentTool
        type: AgentTool
        parameters:
          max_iteration: 5
    # ML 模型可以用作工具
    - id: ml_model_tool
      type: create_tool
      previous_node_inputs:
        deploy-model-3: model_id
      user_inputs:
        name: MLModelTool
        type: MLModelTool
        alias: language_model_tool
        parameters:
          prompt: Answer the question as best you can.
          response_filter: choices[0].message.content
    # 这个最终代理将是 CoT 聊天用户的接口
    # 使用 flow 代理类型时 tools_order 很重要
    - id: root_agent
      type: register_agent
      previous_node_inputs:
        deploy-model-3: model_id
        ml_model_tool: tools
        agent_tool: tools
      user_inputs:
        name: DEMO-Test_Agent
        type: flow
        parameters:
          prompt: Answer the question as best you can.
        llm.parameters:
          max_iteration: '5'
          stop_when_no_tool_found: 'true'
        tools_order: ['agent_tool', 'ml_model_tool']
        memory:
          type: conversation_index
        app_type: chatbot
    # 这些边都是通过 previous_node_input 自动创建的
    edges:
    - source: create_connector_1
      dest: register_model_2
    - source: register_model_2
      dest: deploy_model_3
    - source: cat_index_tool
      dest: sub_agent
    - source: deploy_model_3
      dest: sub_agent
    - source: sub_agent
      dest: agent_tool
    - source: deploy-model-3
      dest: ml_model_tool
    - source: deploy-model-3
      dest: root_agent
    - source: ml_model_tool
      dest: root_agent
    - source: agent_tool
      dest: root_agent
```
</details>

## 完整 JSON 工作流模板

以下是相同模板的 JSON 格式：

<details open markdown="block">
  <summary>
    JSON 模板
  </summary>
  {: .text-delta}

```json
{
  "name": "tool-register-agent",
  "description": "test case",
  "use_case": "REGISTER_AGENT",
  "version": {
    "template": "1.0.0",
    "compatibility": [
      "2.12.0",
      "3.0.0"
    ]
  },
  "workflows": {
    "provision": {
      "nodes": [
        {
          "id": "create_connector_1",
          "type": "create_connector",
          "user_inputs": {
            "name": "OpenAI Chat Connector",
            "description": "The connector to public OpenAI model service for GPT 3.5",
            "version": "1",
            "protocol": "http",
            "parameters": {
              "endpoint": "api.openai.com",
              "model": "gpt-3.5-turbo"
            },
            "credential": {
              "openAI_key": "12345"
            },
            "actions": [
              {
                "action_type": "predict",
                "method": "POST",
                "url": "https://${parameters.endpoint}/v1/chat/completions"
              }
            ]
          }
        },
        {
          "id": "register_model_2",
          "type": "register_remote_model",
          "previous_node_inputs": {
            "create_connector_1": "connector_id"
          },
          "user_inputs": {
            "name": "openAI-gpt-3.5-turbo",
            "description": "test model"
          }
        },
        {
          "id": "deploy_model_3",
          "type": "deploy_model",
          "previous_node_inputs": {
            "register_model_2": "model_id"
          }
        },
        {
          "id": "cat_index_tool",
          "type": "create_tool",
          "user_inputs": {
            "name": "CatIndexTool",
            "type": "CatIndexTool",
            "parameters": {
              "max_iteration": 5
            }
          }
        },
        {
          "id": "sub_agent",
          "type": "register_agent",
          "previous_node_inputs": {
            "deploy-model-3": "llm.model_id",
            "cat_index_tool": "tools"
          },
          "user_inputs": {
            "name": "Sub Agent",
            "type": "conversational",
            "parameters": {
              "hello": "world"
            },
            "llm.parameters": {
              "max_iteration": "5",
              "stop_when_no_tool_found": "true"
            },
            "memory": {
              "type": "conversation_index"
            },
            "app_type": "chatbot"
          }
        },
        {
          "id": "agent_tool",
          "type": "create_tool",
          "previous_node_inputs": {
            "sub_agent": "agent_id"
          },
          "user_inputs": {
            "name": "AgentTool",
            "type": "AgentTool",
            "parameters": {
              "max_iteration": 5
            }
          }
        },
        {
          "id": "ml_model_tool",
          "type": "create_tool",
          "previous_node_inputs": {
            "deploy-model-3": "model_id"
          },
          "user_inputs": {
            "name": "MLModelTool",
            "type": "MLModelTool",
            "alias": "language_model_tool",
            "parameters": {
              "prompt": "Answer the question as best you can.",
              "response_filter": "choices[0].message.content"
            }
          }
        },
        {
          "id": "root_agent",
          "type": "register_agent",
          "previous_node_inputs": {
            "deploy-model-3": "llm.model_id",
            "ml_model_tool": "tools",
            "agent_tool": "tools"
          },
          "user_inputs": {
            "name": "DEMO-Test_Agent",
            "type": "flow",
            "parameters": {
              "prompt": "Answer the question as best you can."
            },
            "llm.parameters": {
              "max_iteration": "5",
              "stop_when_no_tool_found": "true"
            },
            "tools_order": [
              "agent_tool",
              "ml_model_tool"
            ],
            "memory": {
              "type": "conversation_index"
            },
            "app_type": "chatbot"
          }
        }
      ],
      "edges": [
        {
          "source": "create_connector_1",
          "dest": "register_model_2"
        },
        {
          "source": "register_model_2",
          "dest": "deploy_model_3"
        },
        {
          "source": "cat_index_tool",
          "dest": "sub_agent"
        },
        {
          "source": "deploy_model_3",
          "dest": "sub_agent"
        },
        {
          "source": "sub_agent",
          "dest": "agent_tool"
        },
        {
          "source": "deploy-model-3",
          "dest": "ml_model_tool"
        },
        {
          "source": "deploy-model-3",
          "dest": "root_agent"
        },
        {
          "source": "ml_model_tool",
          "dest": "root_agent"
        },
        {
          "source": "agent_tool",
          "dest": "root_agent"
        }
      ]
    }
  }
}
```
</details>

## 后续步骤

要了解更多关于代理和工具的信息，请参阅[代理和工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/)。
