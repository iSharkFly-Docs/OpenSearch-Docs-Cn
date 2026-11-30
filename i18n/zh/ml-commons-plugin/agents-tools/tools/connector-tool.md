---
layout: default
title: 连接器工具
has_children: false
has_toc: false
nav_order: 20
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# 连接器工具
**2.15 版本引入**
{: .label .label-purple }
<!-- vale on -->

`ConnectorTool` 使用[连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)来调用任何 REST API 功能。例如，您可以使用 `ConnectorTool` 通过其 REST API 接口调用 Lambda 函数。

## 步骤 1：注册带有执行操作的连接器

`ConnectorTool` 只能在连接器内运行 `execute` 操作。在创建 `ConnectorTool` 之前，您需要配置连接器并在 `actions` 数组中提供 `execute` 操作。`execute` 操作用于调用 REST API 端点上的函数。它类似于 `predict` 操作，后者用于调用机器学习（ML）模型。

在本示例中，您将为一个简单的 AWS Lambda 函数创建连接器，该函数接受两个整数并返回它们的和。该函数托管在专用端点上，具有特定的 URL，您将在 `url` 参数中提供。有关更多信息，请参阅 [Lambda 函数 URL](https://docs.aws.amazon.com/lambda/latest/dg/lambda-urls.html)。

要创建连接器，请发送以下请求：

```json
POST _plugins/_ml/connectors/_create
{
  "name": "Lambda connector of simple calculator",
  "description": "Demo connector of lambda function",
  "version": 1,
  "protocol": "aws_sigv4",
  "parameters": {
    "region": "<YOUR AWS REGION>",
    "service_name": "lambda"
  },
  "credential": {
    "access_key": "<YOUR ACCESS KEY>",
    "secret_key": "<YOUR SECRET KEY>",
    "session_token": "<YOUR SESSION TOKEN>"
  },
  "actions": [
    {
      "action_type": "execute",
      "method": "POST",
      "url": "<YOUR LAMBDA FUNCTION URL>",
      "headers": {
        "content-type": "application/json"
      },
      "request_body": "{ \"number1\":\"${parameters.number1}\", \"number2\":\"${parameters.number2}\" }"
    }
  ]
}
```
{% include copy-curl.html %} 

OpenSearch 返回一个连接器 ID：

```json
{
  "connector_id": "Zz1XEJABXWrLmr4mewEF"
}
```

## 步骤 2：注册将运行 ConnectorTool 的流式代理

在本示例中，Lambda 函数将两个输入数字相加，并在 `result` 字段中返回它们的和：

```json
{
  "result": 5
}
```

默认情况下，`ConnectorTool` 期望来自 Lambda 函数的响应包含一个名为 `response` 的字段。但是，在本示例中，Lambda 函数响应不包含 `response` 字段。要从 `result` 字段中检索结果，您需要提供一个 `response_filter`，指定指向 `result` 字段的 [JSON 路径](https://github.com/json-path/JsonPath) (`$.result`)。使用 `response_filter`，`ConnectorTool` 将使用指定的 JSON 路径检索结果，并在 `response` 字段中返回它。

要配置 Lambda 函数工作流程，请创建一个流式代理。流式代理按顺序运行一系列工具，并返回最后一个工具的输出。要创建流式代理，请发送以下注册代理请求，提供上一步的连接器 ID 和 `response_filter`：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Demo agent of Lambda connector",
  "type": "flow",
  "description": "This is a demo agent",
  "app_type": "demo",
  "tools": [
    {
      "type": "ConnectorTool",
      "name": "lambda_function",
      "parameters": {
        "connector_id": "Zz1XEJABXWrLmr4mewEF",
        "response_filter": "$.result"
      }
    }
  ]
}
```
{% include copy-curl.html %} 

有关参数描述，请参阅[注册参数](#register-parameters)。

OpenSearch 返回一个代理 ID：

```json
{
  "agent_id": "az1XEJABXWrLmr4miAFj"
}
```

## 步骤 3：运行代理

然后，通过发送以下请求运行代理：

```json
POST /_plugins/_ml/agents/az1XEJABXWrLmr4miAFj/_execute
{
  "parameters": {
    "number1": 2,
    "number2": 3
  }
}
```
{% include copy-curl.html %} 

OpenSearch 返回 Lambda 函数执行的输出。在输出中，字段名称为 `response`，`result` 字段包含 Lambda 函数结果：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": 5
        }
      ]
    }
  ]
}
```

## 注册参数

下表列出了注册代理时可用的所有工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`connector_id` | 字符串 | 必需 | 配置了调用 API 的 `execute` 操作的连接器的连接器 ID。
`response_filter` | 字符串 | 可选 | 包含调用 API 结果的响应字段的 [JSON 路径](https://github.com/json-path/JsonPath)。如果未指定 `response_filter`，则 `ConnectorTool` 期望 API 响应位于名为 `response` 的字段中。

## 执行参数

运行代理时，您可以在连接器的 `execute` 操作的 `request_body` 中定义 API 调用所需的任何参数。在本示例中，参数为 `number1` 和 `number2`：

```json
"actions": [
    {
      "action_type": "execute",
      "method": "POST",
      "url": "<YOUR LAMBDA FUNCTION URL>",
      "headers": {
        "content-type": "application/json"
      },
      "request_body": "{ \"number1\":\"${parameters.number1}\", \"number2\":\"${parameters.number2}\" }"
    }
  ]
```

## 测试工具

您可以将此工具作为代理工作流程的一部分运行，也可以使用 [Execute Tool API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/execute-tool/) 独立运行。Execute Tool API 对于测试单个工具或执行独立操作很有用。
