---
layout: default
title: 创建或更新工作流
parent: 工作流 API
nav_order: 10
---

# 创建或更新工作流

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
{: .warning}

创建工作流会将工作流模板的内容添加到流程框架系统索引中。你可以以 JSON 格式（通过指定 `Content-Type: application/json`）或 YAML 格式（通过指定 `Content-Type: application/yaml`）提供工作流。默认情况下，工作流会被验证以帮助识别无效配置，包括：

* 需要未安装的 OpenSearch 插件的工作流步骤。
* 依赖于这些步骤提供的前一节点输入的工作流步骤。
* 具有无效值的工作流步骤字段。
* 包含循环或具有重复 ID 的工作流图（节点/边）配置。

要获取工作流步骤的验证模板，请调用 [Get Workflow Steps API]({{site.url}}{{site.baseurl}}/automating-configurations/api/get-workflow-steps/)。

创建工作流后，将其 `workflow_id` 提供给其他 API。

`POST` 方法创建新工作流。`PUT` 方法更新现有工作流。

你只能在工作流尚未预配时更新它。
{: .note}

## 路径和 HTTP 方法

```json
POST /_plugins/_flow_framework/workflow
PUT /_plugins/_flow_framework/workflow/<workflow_id>
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `workflow_id` | String | 要更新的工作流的 ID。`PUT` 方法必需。 |

## 查询参数

工作流通常在单独的步骤中创建和预配。但是，一旦你彻底测试了工作流，可以通过包含 `provision` 查询参数来组合创建和预配步骤：

```json
POST /_plugins/_flow_framework/workflow?provision=true
```
{% include copy-curl.html %}

设置为 `true` 时，[Provision Workflow API]({{site.url}}{{site.baseurl}}/automating-configurations/api/provision-workflow/) 会在创建后立即执行。

默认情况下，工作流在创建时会被验证，以确保语法有效且图不包含循环。可以使用 `validation` 查询参数控制此行为。如果 `validation` 设置为 `all`，OpenSearch 将执行完整的模板验证。`validation` 参数的任何其他值都会抑制验证，允许保存不完整/正在进行的模板。要禁用模板验证，请将 `validation` 设置为 `none`：

```json
POST /_plugins/_flow_framework/workflow?validation=none
```
{% include copy-curl.html %}

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `provision` | Boolean | 是否在请求中预配工作流。默认为 `false`。 |
| `validation` | String | 是否验证工作流。有效值为 `all`（验证模板）和 `none`（不验证模板）。默认为 `all`。 |

## 请求字段

下表列出了可用的请求字段。

|字段	|数据类型	|必需/可选	|描述	|
|:---	|:---	|:---	|:---	|
|`name`	|String	|必需	|工作流的名称。	|
|`description`	|String	|可选	|工作流的描述。	|
|`use_case`	|String	|可选	|用例，可与 Search Workflow API 一起使用以查找相关工作流。将来，OpenSearch 可能会提供一些标准用例以便于分类，但目前你可以使用此字段指定自定义值。	|
|`version`	|Object	|可选	|一个键值映射，包含两个字段：`template`（标识模板版本）和 `compatibility`（标识最低要求的 OpenSearch 版本列表）。	|
|`workflows`	|Object	|可选	|工作流映射。目前仅支持 `provision` 键。工作流键的值是一个键值映射，包含 `user_params` 字段以及 `nodes` 和 `edges` 列表。	|

#### 示例请求：注册并部署外部托管的模型（YAML）

要以 YAML 格式提供模板，请在请求头中指定 `Content-Type: application/yaml`：

```bash
curl -XPOST "http://localhost:9200/_plugins/_flow_framework/workflow" -H 'Content-Type: application/yaml'
```

YAML 模板允许注释。
{: .tip}

以下是注册并部署外部托管模型的示例 YAML 模板：

```yaml
# 此名称是必需的
name: createconnector-registerremotemodel-deploymodel
# 其他字段是可选的但很有用
description: This template creates a connector to a remote model, registers it, and
  deploys that model
# 可以搜索具有类似用例的其他模板
use_case: REMOTE_MODEL_DEPLOYMENT
version:
  # 模板可以由其作者进行版本控制
  template: 1.0.0
  # 与 OpenSearch 2.12.0 及更高版本和 3.0.0 及更高版本兼容
  compatibility:
  - 2.12.0
  - 3.0.0
# 可以包含一个或多个工作流，目前仅支持 provision
workflows:
  provision:
    # 这些节点是对应于 ML Commons API 的工作流步骤
    nodes:
    # 此 ID 在此工作流中必须唯一
    - id: create_connector_1
      # 可能有多个相同类型的步骤
      type: create_connector
      # 这些输入匹配 Create Connector API 正文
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
    # 此 ID 在此工作流中必须唯一
    - id: register_model_2
      type: register_remote_model
      # 此步骤需要上一步输出产生的 connector_id
      previous_node_inputs:
        create_connector_1: connector_id
      # 这些输入匹配 Register Model API 正文
      user_inputs:
        name: openAI-gpt-3.5-turbo
        function_name: remote
        description: test model
    # 此 ID 在此工作流中必须唯一
    - id: deploy_model_3
      type: deploy_model
      # 此步骤需要上一步输出产生的 model_id
      previous_node_inputs:
        register_model_2: model_id
    # 由于节点包含 previous_node_inputs，定义这些是可选的
    # 它们将自动添加并包含在存储的模板中
    # 如果需要排序，也可以在此处添加其他边
    edges:
    - source: create_connector_1
      dest: register_model_2
    - source: register_model_2
      dest: deploy_model_3
```
{% include copy-curl.html %}

#### 示例请求：注册并部署远程模型（JSON）

要以 JSON 格式提供模板，请在请求头中指定 `Content-Type: application/json`：

```bash
curl -XPOST "http://localhost:9200/_plugins/_flow_framework/workflow" -H 'Content-Type: application/json'
```
以下 JSON 模板等同于上一节中提供的 YAML 模板：

```json
{
  "name": "createconnector-registerremotemodel-deploymodel",
  "description": "This template creates a connector to a remote model, registers it, and deploys that model",
  "use_case": "REMOTE_MODEL_DEPLOYMENT",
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
            "function_name": "remote",
            "description": "test model"
          }
        },
        {
          "id": "deploy_model_3",
          "type": "deploy_model",
          "previous_node_inputs": {
            "register_model_2": "model_id"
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
        }
      ]
    }
  }
}
```
{% include copy-curl.html %}

#### 示例响应

OpenSearch 响应 `workflow_id`：

```json
{
  "workflow_id" : "8xL8bowB8y25Tqfenm50"
}
```

创建工作流后，你可以使用其他工作流 API 和 `workflow_id`。
