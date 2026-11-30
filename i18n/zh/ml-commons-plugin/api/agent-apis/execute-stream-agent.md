---
layout: default
title: 执行代理流
parent: 代理 API
grand_parent: ML API
nav_order: 25
---

# 执行代理流 API
**3.3 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。要获取功能进展的更新或留下反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/) 的讨论。
{: .warning}

执行代理流 API 提供与[执行代理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-agent/) 相同的功能，但以流式格式返回响应，在数据可用时以块的形式传递数据。这种流式方法对于具有冗长响应的大型语言模型交互特别有益，允许您立即看到部分结果，而不是等待完整响应。

或者，您可以通过 gRPC 流式传输代理执行。有关更多信息，请参阅 [gRPC 执行代理流 API]({{site.url}}{{site.baseurl}}/api-reference/grpc-apis/execute-agent-stream/)。
{: .note}

此 API 支持以下代理类型：

- **会话代理**，具有以下外部托管模型类型：
    - [OpenAI Chat Completion](https://platform.openai.com/docs/api-reference/completions)
    - [Amazon Bedrock Converse Stream](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_ConverseStream.html)

- **AG-UI 代理**，使用 AG-UI 协议请求和响应格式。有关更多信息，请参阅 [AG-UI 代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/ag-ui/)。

## 端点

```json
POST /_plugins/_ml/agents/{agent_id}/_execute/stream
```

## 前提条件

在使用此 API 之前，请确保您已满足以下前提条件。

### 设置您的集群

按照以下步骤设置您的集群。

#### 步骤 1：安装所需的插件

执行代理流 API 依赖于以下插件，这些插件包含在 OpenSearch 发行版中，但必须按如下方式显式安装：

```bash
bin/opensearch-plugin install transport-reactor-netty4
bin/opensearch-plugin install arrow-flight-rpc
```

有关更多信息，请参阅[管理 OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/)。

#### 步骤 2：配置 OpenSearch 设置

将这些设置添加到您的 `opensearch.yml` 文件或 Docker Compose 配置中：

```yaml
opensearch.experimental.feature.transport.stream.enabled: true

# 根据您的安全设置选择一个
http.type: reactor-netty4        # 安全禁用
http.type: reactor-netty4-secure # 安全启用

# 多节点集群设置（如适用）
# 对于 opensearch.yml 使用 network.host IP，对于 Docker 使用节点名称
arrow.flight.publish_host: <ip>
arrow.flight.bind_host: <ip>

# 启用安全的集群设置（如适用）
transport.stream.type.default: FLIGHT-SECURE
flight.ssl.enable: true
transport.ssl.enforce_hostname_verification: false
```
{% include copy.html %}

如果您使用安全演示证书，请在 `opensearch.yml` 文件中将 `plugins.security.ssl.transport.enforce_hostname_verification: false` 更改为 `transport.ssl.enforce_hostname_verification: false`。
{: .note}

有关启用实验性功能的更多信息，请参阅[实验性功能标志]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/experimental/)。

#### 步骤 3：配置 JVM 选项

将这些设置添加到您的 `jvm.options` 文件中：

```yaml
-Dio.netty.allocator.numDirectArenas=1
-Dio.netty.noUnsafe=false
-Dio.netty.tryUnsafe=true
-Dio.netty.tryReflectionSetAccessible=true
--add-opens=java.base/java.nio=org.apache.arrow.memory.core,ALL-UNNAMED
```
{% include copy.html %}

### 配置必要的 API

使用以下步骤配置 API。

#### 步骤 1：启用流式功能标志

要启用流式功能标志，请按如下方式更新集群设置：

```json
PUT /_cluster/settings
{
  "persistent" : {
    "plugins.ml_commons.stream_enabled": true
  }
}
```
{% include copy-curl.html %}

#### 步骤 2：注册兼容的外部托管模型

要注册 OpenAI Chat Completion 模型，请发送以下请求：

```json
POST /_plugins/_ml/models/_register
{
    "name": "OpenAI gpt-4o-mini",
    "function_name": "remote",
    "description": "OpenAI model",
    "connector": {
        "name": "OpenAI Chat Connector",
        "description": "The connector to OpenAI model service for gpt-4o-mini",
        "version": 1,
        "protocol": "http",
        "parameters": {
            "endpoint": "api.openai.com",
            "model": "gpt-4o-mini"
        },
        "credential": {
            "openAI_key": "<your_api_key>"
        },
        "actions": [
            {
                "action_type": "predict",
                "method": "POST",
                "url": "https://${parameters.endpoint}/v1/chat/completions",
                "headers": {
                    "Authorization": "Bearer ${credential.openAI_key}"
                },
                "request_body": "{ \"model\": \"${parameters.model}\", \"messages\": [{\"role\":\"developer\",\"content\":\"${parameters.system_prompt}\"},${parameters._chat_history:-}{\"role\":\"user\",\"content\":\"${parameters.prompt}\"}${parameters._interactions:-}]${parameters.tool_configs:-} }"
            }
        ]
    }
}
```
{% include copy-curl.html %}

要注册 Amazon Bedrock Converse Stream 模型，请发送以下请求：

```json
POST /_plugins/_ml/models/_register
{
    "name": "Amazon Bedrock Converse Stream model",
    "function_name": "remote",
    "description": "Amazon Bedrock Claude model",
    "connector": {
        "name": "Amazon Bedrock Converse",
        "description": "The connector to Amazon Bedrock Converse",
        "version": 1,
        "protocol": "aws_sigv4",
        "credential": {
            "access_key": "<your_aws_access_key>",
            "secret_key": "<your_aws_secret_key>",
            "session_token": "<your_aws_session_token>"
        },
        "parameters": {
            "region": "<your_aws_region>",
            "service_name": "bedrock",
            "model": "us.anthropic.claude-sonnet-4-6"
        },
        "actions": [
            {
                "action_type": "predict",
                "method": "POST",
                "headers": {
                    "content-type": "application/json"
                },
                "url": "https://bedrock-runtime.${parameters.region}.amazonaws.com/model/${parameters.model}/converse",
                "request_body": "{ \"system\": [{\"text\": \"${parameters.system_prompt}\"}], \"messages\": [${parameters._chat_history:-}{\"role\":\"user\",\"content\":[{\"text\":\"${parameters.prompt}\"}]}${parameters._interactions:-}]${parameters.tool_configs:-} }"
            }
        ]
    }
}
```
{% include copy-curl.html %}

#### 步骤 3：注册会话代理

注册代理时，您必须包含与模型类型对应的 `_llm_interface` 参数：
- OpenAI Chat Completion: `openai/v1/chat/completions`
- Amazon Bedrock Converse Stream: `bedrock/converse/claude`

要注册代理，请发送以下请求：

```json
POST /_plugins/_ml/agents/_register
{
    "name": "Chat Agent with RAG",
    "type": "conversational",
    "description": "This is a test agent",
    "llm": {
        "model_id": "<model_id_from_step_2>",
        "parameters": {
            "max_iteration": 5,
            "system_prompt": "You are a helpful assistant. You are able to assist with a wide range of tasks, from answering simple questions to providing in-depth explanations and discussions on a wide range of topics.\nIf the question is complex, you will split it into several smaller questions, and solve them one by one. For example, the original question is:\nhow many orders in last three month? Which month has highest?\nYou will spit into several smaller questions:\n1.Calculate total orders of last three month.\n2.Calculate monthly total order of last three month and calculate which months order is highest. You MUST use the available tools everytime to answer the question",
            "prompt": "${parameters.question}"
        }
    },
    "memory": {
        "type": "conversation_index"
    },
    "parameters": {
        "_llm_interface": "openai/v1/chat/completions"
    },
    "tools": [
        {
            "type": "IndexMappingTool",
            "name": "DemoIndexMappingTool",
            "parameters": {
                "index": "${parameters.index}",
                "input": "${parameters.question}"
            }
        },
        {
            "type": "ListIndexTool",
            "name": "RetrieveIndexMetaTool",
            "description": "Use this tool to get OpenSearch index information: (health, status, index, uuid, primary count, replica count, docs.count, docs.deleted, store.size, primary.store.size)."
        }
    ],
    "app_type": "my_app"
}
```
{% include copy-curl.html %}

## 示例请求：会话代理

```json
POST /_plugins/_ml/agents/{agent_id}/_execute/stream
{
    "parameters": {
        "question": "How many indices are in my cluster?"
    }
}
```
{% include copy-curl.html %}

## 示例响应：会话代理

```json
data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":"[{\"index\":0.0,\"id\":\"call_HjpbrbdQFHK0omPYa6m2DCot\",\"type\":\"function\",\"function\":{\"name\":\"RetrieveIndexMetaTool\",\"arguments\":\"\"}}]","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":"[{\"index\":0.0,\"function\":{\"arguments\":\"{}\"}}]","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":"{\"choices\":[{\"message\":{\"tool_calls\":[{\"type\":\"function\",\"function\":{\"name\":\"RetrieveIndexMetaTool\",\"arguments\":\"{}\"},\"id\":\"call_HjpbrbdQFHK0omPYa6m2DCot\"}]},\"finish_reason\":\"tool_calls\"}]}","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":"","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":"row,health,status,index,uuid,pri(number of primary shards),rep(number of replica shards),docs.count(number of available documents),docs.deleted(number of deleted documents),store.size(store size of primary and replica shards),pri.store.size(store size of primary shards)\n1,green,open,.plugins-ml-model-group,Msb1Y4W5QeiLs5yUQi-VRg,1,1,2,0,17.1kb,5.9kb\n2,green,open,.plugins-ml-memory-message,1IWd1HPeSWmM29qE6rcj_A,1,1,658,0,636.4kb,313.5kb\n3,green,open,.plugins-ml-memory-meta,OETb21fqQJa3Y2hGQbknCQ,1,1,267,7,188kb,93.9kb\n4,green,open,.plugins-ml-config,0mnOWX5gSX2s-yP27zPFNw,1,1,1,0,8.1kb,4kb\n5,green,open,.plugins-ml-model,evYOOKN4QPqtmUjxsDwJYA,1,1,5,5,421.5kb,210.7kb\n6,green,open,.plugins-ml-agent,I0SpBovjT3C6NABCBzGiiQ,1,1,6,0,205.5kb,111.3kb\n7,green,open,.plugins-ml-task,_Urzn9gdSuCRqUaYAFaD_Q,1,1,100,4,136.1kb,45.3kb\n8,green,open,top_queries-2025.09.26-00444,jb7Q1FiLSl-wTxjdSUKs_w,1,1,1736,126,1.8mb,988kb\n9,green,open,.plugins-ml-connector,YaJORo4jT0Ksp24L5cW1uA,1,1,2,0,97.8kb,48.9kb\n","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":"There","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":" are","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":" ","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":"9","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":" indices","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":" in","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":" your","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":" cluster","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":".","is_last":false}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":"","is_last":true}}]}]}
```

## 包含令牌使用情况的示例请求
**3.6 版本引入**
{: .label .label-purple }

要在流式响应中接收详细的令牌使用情况指标，请将 `include_token_usage` 设置为 `true`：

```json
POST /_plugins/_ml/agents/{agent_id}/_execute/stream
{
    "parameters": {
        "question": "How many indices are in my cluster?",
        "include_token_usage": true
    }
}
```
{% include copy-curl.html %}

### 包含令牌使用情况的示例响应

流式响应包括在内容块之后和最终完成块之前发送的 `token_usage` 块：

```json
... (内容块如上所示) ...

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"token_usage","dataAsMap":{"per_turn_usage":[{"turn":1,"model_id":"rk6okJwB_kOxOUbO6853","model_name":"gpt-4o-mini","model_url":"https://api.openai.com/v1/chat/completions","input_tokens":1042,"output_tokens":69,"total_tokens":1111,"cache_read_input_tokens":0}],"per_model_usage":[{"model_id":"rk6okJwB_kOxOUbO6853","model_name":"gpt-4o-mini","model_url":"https://api.openai.com/v1/chat/completions","call_count":1,"input_tokens":1042,"output_tokens":69,"total_tokens":1111,"cache_read_input_tokens":0}]}}]}]}

data: {"inference_results":[{"output":[{"name":"memory_id","result":"LvU1iJkBCzHrriq5hXbN"},{"name":"parent_interaction_id","result":"L_U1iJkBCzHrriq5hXbs"},{"name":"response","dataAsMap":{"content":"","is_last":true}}]}]}
```

## 示例请求：AG-UI 代理
**3.5 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。要获取功能进展的更新或留下反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/) 的讨论。
{: .warning}

AG-UI 代理使用 AG-UI 协议格式进行前端集成：

```json
POST /_plugins/_ml/agents/{agent_id}/_execute/stream
{
    "threadId": "thread-xxxxx",
    "runId": "run-xxxxx",
    "messages": [
        {
            "id": "msg-xxxxx",
            "role": "user",
            "content": "How many indices are in my cluster?"
        }
    ],
    "tools": [],
    "context": [],
    "state": {},
    "forwardedProps": {}
}
```
{% include copy-curl.html %}

## 示例响应：AG-UI 代理

AG-UI 代理使用 AG-UI 协议格式返回 SSE：

```json
data: {"type":"RUN_STARTED","timestamp":1734567890123,"threadId":"thread-xxxxx","runId":"run-xxxxx"}

data: {"type":"TEXT_MESSAGE_START","timestamp":1734567890124,"messageId":"msg-xxxxx","role":"assistant"}

data: {"type":"TEXT_MESSAGE_CONTENT","timestamp":1734567890125,"messageId":"msg-xxxxx","delta":"Your cluster has 9 indices."}

data: {"type":"TEXT_MESSAGE_END","timestamp":1734567890140,"messageId":"msg-xxxxx"}

data: {"type":"RUN_FINISHED","timestamp":1734567890251,"threadId":"thread-xxxxx","runId":"run-xxxxx"}
```

有关完整的 AG-UI 代理文档，包括设置、前提条件、字段定义和实现细节，请参阅 [AG-UI 代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/ag-ui/)。

## 响应体字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述                                                                                                 |
| :--- | :--- |:------------------------------------------------------------------------------------------------------------|
| `inference_results` | 数组 | 包含代理返回的流式响应数据。                                                       |
| `inference_results.output` | 数组 | 包含每个推理结果的输出对象。                                                      |
| `inference_results.output.name` | 字符串 | 输出字段的名称。可以是 `memory_id`、`parent_interaction_id`、`response` 或 `token_usage`。                   |
| `inference_results.output.result` | 字符串 | `memory_id` 和 `parent_interaction_id` 字段的值。                                        |
| `inference_results.output.dataAsMap` | 对象 | 包含响应内容和元数据（适用于 `response` 和 `token_usage` 输出）。                               |
| `inference_results.output.dataAsMap.content` | 字符串 | 代理的响应内容，可以包括工具调用、工具结果或最终文本输出。  |
| `inference_results.output.dataAsMap.is_last` | 布尔值 | 指示这是否是流中的最终块：`true` 表示最后一个块，`false` 表示还有更多块。 |
| `inference_results.output.dataAsMap.token_usage` | 对象 | 代理执行的令牌使用情况指标。在最终完成块之前作为单独的流块传递。仅在 `include_token_usage` 设置为 `true` 时存在。**3.6 版本引入** |

### 流式响应中的令牌使用情况
**3.6 版本引入**
{: .label .label-purple }

要在流式响应中启用令牌使用情况跟踪，请在请求中将 `parameters.include_token_usage` 字段设置为 `true`。启用后，流式响应序列如下：

1. 内容块流式传输（`is_last: false`）
2. 发送包含详细指标的 `token_usage` 块
3. 发送最终完成块（内容为空且 `is_last: true`）

令牌使用块包含与非流式 API 响应相同的结构：

- **`per_turn_usage`**：代理执行期间每次 LLM 调用的令牌使用记录数组。每条记录包括 `turn`（序列号）、`model_id`、`model_name`、`model_url`、`input_tokens`、`output_tokens`、`total_tokens` 和可选的缓存相关字段。
- **`per_model_usage`**：按模型分组的聚合令牌使用情况。每条记录包括 `model_id`、`model_name`、`model_url`、`call_count`（LLM 调用次数）、`input_tokens`、`output_tokens`、`total_tokens` 和可选的缓存相关字段。

有关令牌使用字段的完整描述以及不同模型提供商如何计算令牌，请参阅执行代理 API 文档中的[跟踪令牌使用情况]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-agent/#tracking-token-usage)。
