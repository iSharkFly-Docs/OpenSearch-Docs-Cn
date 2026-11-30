---
layout: default
title: 创建记忆容器
parent: 代理记忆 API
grand_parent: ML API
nav_order: 10
---

# 创建记忆容器 API
**3.3 版本引入**
{: .label .label-purple }

使用此 API 创建[记忆容器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#memory-containers)以存储代理记忆。该容器可以关联两种模型类型：

- 文本嵌入模型，用于对消息进行向量化以便搜索。使用文本嵌入模型进行密集向量嵌入，或使用稀疏编码模型进行稀疏向量格式。如果未指定嵌入模型，则消息会被存储但不能用于基于向量的搜索。
- 大型语言模型 (LLM)，用于对消息进行推理以生成事实或处理后的内容。如果未指定 LLM，则消息会被直接存储，而不应用推理。长期记忆需要同时配置 LLM 模型和嵌入模型。

有关更多信息，请参阅[集成 ML 模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/integrating-ml-models/)。

LLM 连接器必须支持 `system_prompt` 和 `user_prompt` 参数以进行代理记忆处理。默认的 `llm_result_path` 是 Amazon Bedrock Converse API 响应路径（`"$.output.message.content[0].text"`）。如果使用 OpenAI GPT 模型，请将 `llm_result_path` 设置为 `$.choices[0].message.content`。
{: .note}

创建记忆容器后，将其 `memory_container_id` 提供给其他 API。

## 创建的索引

为记忆容器创建的索引取决于您提供的 `configuration`。下表总结了相关行为。

配置 | 创建的索引 | 功能
:--- | :--- | :---
无 `configuration` 或无 `strategies` | 工作记忆 + 会话（除非 `disable_session` 为 `true`） | 原始消息存储和检索。无语义搜索，无长期记忆，无事实提取。
带有 `strategies`（需要 `llm_id`、`embedding_model_id` 和 `embedding_model_type`） | 工作记忆 + 会话 + 长期记忆 + 历史记录（除非 `disable_session` 为 `true`） | 语义搜索、事实提取、记忆整合（ADD/UPDATE/DELETE 决策）以及所有长期记忆更改的审计跟踪。

每种索引类型都有特定用途：

- **工作记忆**：存储接收到的原始消息。始终创建。
- **会话**：跟踪对话会话及其元数据。默认创建。要禁用会话跟踪，请将 `disable_session` 设置为 `true`。
- **长期记忆**：存储通过策略提取的事实和持久知识。仅在配置策略时创建。
- **历史记录**：审计跟踪，记录对长期记忆的每次 ADD、UPDATE 和 DELETE 操作。仅在配置策略时创建。可通过将 `disable_history` 设置为 `true` 来选择退出。

## 前提条件

如果您想使用其中一种模型类型来处理记忆，请在 OpenSearch 中注册模型。

### 嵌入模型

注册本地或外部托管的嵌入模型。OpenSearch 支持文本嵌入和稀疏编码模型。

有关在本地使用模型的更多信息，请参阅[在 OpenSearch 中使用 ML 模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/using-ml-models/)。有关支持的模型列表，请参阅[OpenSearch 提供的预训练模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/pretrained-models/#supported-pretrained-models)。


有关使用外部托管模型的更多信息，请参阅[连接到外部托管的模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。例如，要注册外部托管的 Amazon Titan Embeddings 模型，请发送以下请求：

```json
POST /_plugins/_ml/models/_register
{
    "name": "Bedrock embedding model",
    "function_name": "remote",
    "description": "test model",
    "connector": {
        "name": "Amazon Bedrock Connector: embedding",
        "description": "The connector to bedrock Titan embedding model",
        "version": 1,
        "protocol": "aws_sigv4",
        "parameters": {
              "region": "us-east-1",
              "service_name": "bedrock",
              "model": "amazon.titan-embed-text-v2:0",
              "dimensions": 1024,
             "normalize": true,
             "embeddingTypes": [
              "float"
            ]
        },
        "credential": {
             "access_key": "...",
             "secret_key": "...",
             "session_token": "..."
        },
        "actions": [
            {
                "action_type": "predict",
                "method": "POST",
                "url": "https://bedrock-runtime.${parameters.region}.amazonaws.com/model/${parameters.model}/invoke",
                "headers": {
                    "content-type": "application/json",
                    "x-amz-content-sha256": "required"
                },
                "request_body": """{ "inputText": "${parameters.inputText}", "dimensions": ${parameters.dimensions}, "normalize": ${parameters.normalize}, "embeddingTypes": ${parameters.embeddingTypes} }""",
                "pre_process_function": "connector.pre_process.bedrock.embedding",
                "post_process_function": "connector.post_process.bedrock.embedding"
            }
        ]
    }
}
```
{% include copy-curl.html %}

### LLM


要注册 Anthropic Claude 模型，请发送以下请求：

```json
POST /_plugins/_ml/models/_register
{
    "name": "Bedrock infer model",
    "function_name": "remote",
    "description": "test model",
    "connector": {
        "name": "Amazon Bedrock Connector: Chat",
        "description": "The connector to bedrock Claude Sonnet 4.6 model",
        "version": 1,
        "protocol": "aws_sigv4",
        "parameters": {
            "region": "us-east-1",
            "service_name": "bedrock",
            "max_tokens": 8000,
            "temperature": 1,
            "model": "us.anthropic.claude-sonnet-4-6"
        },
        "credential": {
            "access_key": "...",
            "secret_key": "...",
            "session_token": "..."
            },
        "actions": [
            {
            "action_type": "predict",
            "method": "POST",
            "headers": {
                "content-type": "application/json"
            },
            "url": "https://bedrock-runtime.${parameters.region}.amazonaws.com/model/${parameters.model}/converse",
            "request_body": "{ \"inferenceConfig\": { \"maxTokens\": ${parameters.max_tokens}, \"temperature\": ${parameters.temperature} }, \"system\": [{\"text\": \"${parameters.system_prompt}\"}], \"messages\": [ { \"role\": \"user\", \"content\": [ {\"text\": \"${parameters.user_prompt}\" }] }]}"
            }
        ]
    }
}
```
{% include copy-curl.html %}

Claude 模型需要 `system_prompt` 参数。
{: .note}

要使 LLM 以固定的 JSON 模式返回提取的事实，请在连接器的 `predict` 操作中将 `supports_structured_output` 设置为 `true`。有关更多信息，请参阅 [actions 对象]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/create-connector/#the-actions-object)。

有关使用外部托管模型的更多信息，请参阅[连接到外部托管的模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。

## 端点

```json
POST /_plugins/_ml/memory_containers/_create
```

## 请求体字段

下表列出了可用的请求体字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`name` | String | 必需 | 记忆容器的名称。
`memory_container_id` | String | 可选 | 记忆容器的唯一标识符。如果省略，OpenSearch 会自动生成一个。
`description` | String | 可选 | 记忆容器的描述。
`configuration` | Object | 可选 | 记忆容器配置。如果未提供，将使用默认配置，该配置创建一个仅具有工作记忆且无 AI 功能的容器。要获得包括语义搜索和长期记忆在内的完整功能，请提供带有模型 ID 和策略的配置。请参阅 [`configuration` 对象](#the-configuration-object)。
`backend_roles` | Array | 可选 | 用于访问控制的后端角色列表。每个角色最多 128 个字符，只能包含字母数字字符和 `:+=,.@-_/`。

### configuration 对象

`configuration` 对象支持以下字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`embedding_model_type` | String | 可选 | 嵌入模型类型。支持的类型为 `TEXT_EMBEDDING` 和 `SPARSE_ENCODING`。如果提供了 `embedding_model_id`，则为必需。
`embedding_model_id` | String | 可选 | 嵌入模型 ID。如果提供了 `embedding_model_type`，则为必需。
`embedding_dimension` | Integer | 可选 | 嵌入模型的维度。如果 `embedding_model_type` 为 `TEXT_EMBEDDING`，则为必需。如果 `embedding_model_type` 为 `SPARSE_ENCODING`，则不允许使用。
`llm_id` | String | 可选 | 用于处理和推理的 LLM 模型 ID。
`index_prefix` | String | 可选 | 记忆索引的自定义前缀。如果未指定，则使用默认前缀：当 `use_system_index` 为 `true` 时为 `default`，当 `use_system_index` 为 `false` 时为 8 字符随机 UUID。
`use_system_index` | Boolean | 可选 | 是否使用系统索引（以 `.plugins-ml-am-` 为前缀的隐藏索引）。默认为 `true`。
`disable_history`  | Boolean | 可选 | 是否禁用历史记录审计跟踪索引。默认为 `false`。此设置仅在配置策略时生效，因为历史记录索引记录长期记忆的更改。如果没有策略，无论此设置如何，都不会创建长期记忆或历史记录索引。
`disable_session`  | Boolean | 可选 | 是否禁用会话跟踪索引。默认为 `false`（默认启用会话）。设置为 `true` 以禁用会话跟踪。
`max_infer_size`   | Integer | 可选 | 在记忆整合期间检索的相似现有记忆的最大数量，用于做出 ADD/UPDATE/DELETE 决策。默认为 `5`。最大为 `10`。
`index_settings`   | Object | 可选 | 为此容器创建的记忆存储索引的自定义 OpenSearch 索引设置。每种记忆类型（`sessions`、`working`、`long_term` 和 `history`）使用自己的索引。请参阅 [`index_settings` 对象](#the-index_settings-object)。
`strategies` | Array | 可选 | [记忆处理策略]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#memory-processing-strategies)数组。提供策略时，需要 `llm_id` 和嵌入模型字段（`embedding_model_id`、`embedding_model_type`）。请参阅 [`strategies` 数组](#the-strategies-array)。
`parameters` | Object | 可选 | 记忆容器的全局参数。请参阅 [`parameters` 对象](#the-parameters-object)。
`retention_policy` | Object | 可选 | 每种记忆类型的保留限制。需要 `plugins.ml_commons.memory.retention_enabled` 为 `true`。有关更多信息，请参阅[代理记忆保留]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory-retention/)。

### index_settings 对象

您可以为将要创建的用于存储记忆数据的存储索引自定义 OpenSearch 索引设置。每种记忆类型使用专用索引，您可以配置分片数和副本数等设置以优化性能。

索引设置仅在创建索引时应用。如果另一个记忆容器已使用相同的 `index_prefix`，则会重用现有索引并忽略指定的设置。
{: .note}

以下示例展示了如何在 `configuration` 对象中指定自定义索引设置：

```json
POST /_plugins/_ml/memory_containers/_create
{
  "name": "my-memory-container",
  "configuration": {
    "embedding_model_type": "TEXT_EMBEDDING",
    "embedding_model_id": "your-model-id",
    "embedding_dimension": 1024,
    "index_settings": {
      "session_index": {
        "index": {
          "number_of_shards": "2",
          "number_of_replicas": "2"
        }
      },
      "working_memory_index": {
        "index": {
          "number_of_shards": "2",
          "number_of_replicas": "2"
        }
      },
      "long_term_memory_index": {
        "index": {
          "number_of_shards": "2",
          "number_of_replicas": "2"
        }
      },
      "long_term_memory_history_index": {
        "index": {
          "number_of_shards": "2",
          "number_of_replicas": "2"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

### strategies 数组

`strategies` 数组中的每个策略支持以下字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`type` | String | 必需 | 策略类型。有效值为 `SEMANTIC`、`USER_PREFERENCE` 和 `SUMMARY`。
`namespace` | Array | 必需 | 用于组织记忆的[命名空间]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#namespaces)维度数组（例如，`["user_id"]` 或 `["agent_id", "session_id"]`）。
`configuration` | Object | 可选 | 特定于策略的配置。请参阅 [`strategies.configuration` 对象](#the-strategies-configuration-object)。
`enabled`       | Boolean             | 可选 | 是否在记忆容器中启用该策略。默认为 `true`。

### strategies configuration 对象

`strategies.configuration` 对象支持以下字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`llm_result_path` | String | 可选 | 用于从响应中提取 LLM 结果的 JSONPath 表达式。默认为 Amazon Bedrock Converse API 响应路径（`"$.output.message.content[0].text"`）。
`system_prompt` | String | 可选 | 用于覆盖默认策略提示的自定义系统提示。提示必须包含单词 `JSON` 和引号键 `"facts"`，并且必须指示 LLM 返回包含 `facts` 字符串数组的 JSON 对象。否则，事实提取将失败，错误将记录在历史记录索引中。
`llm_id` | String | 可选 | 此策略的 LLM 模型 ID。覆盖全局 LLM 设置。

### parameters 对象

`parameters` 对象支持以下字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`llm_result_path` | String | 可选 | 用于从响应中提取 LLM 结果的全局 JSONPath 表达式。默认为 Amazon Bedrock Converse API 响应路径（`"$.output.message.content[0].text"`）。
`session` | Object | 可选 | 当在没有 `session_id` 的情况下添加对话记忆时，LLM 生成的会话摘要参数。请参阅 [`session` 对象](#the-session-object)。

### session 对象

`session` 对象支持以下字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`max_summary_size` | Integer | 可选 | 会话摘要中的最大单词数。默认为 `10`。
`system_prompt` | String | 可选 | 替换默认会话摘要提示的自定义系统提示。

OpenSearch 会将 `session` 对象中的任何其他字段作为连接器参数传递给 LLM 以进行摘要请求。例如，如果连接器的请求体使用 `${parameters.max_tokens}`，则在 `session` 对象中设置 `max_tokens` 会限制会话摘要的 LLM 响应长度。

## 示例请求：最小记忆容器

以下请求创建一个仅具有工作记忆（原始消息存储）的最小记忆容器。未配置 AI 模型或策略：

```json
POST /_plugins/_ml/memory_containers/_create
{
  "name": "simple-message-store"
}
```
{% include copy-curl.html %}

此请求创建一个具有工作记忆和会话索引的容器。可以按 ID 存储和检索消息，但语义搜索和长期记忆功能不可用。

## 示例请求：带策略的基本记忆容器

```json
POST /_plugins/_ml/memory_containers/_create
{
  "name": "agentic memory test",
  "description": "Store conversations with semantic search and summarization",
  "configuration": {
    "embedding_model_type": "TEXT_EMBEDDING",
    "embedding_model_id": "<embedding_model_id>",
    "embedding_dimension": 1024,
    "llm_id": "<llm_id>",
    "strategies": [
      {
        "type": "SEMANTIC",
        "namespace": ["user_id"]
      }
    ]
  }
}
```
{% include copy-curl.html %}

此请求创建一个具有工作记忆、会话、长期记忆和历史记录索引的容器。`SEMANTIC` 策略使用 LLM 从消息中提取事实，并使用嵌入模型对这些事实进行基于向量的语义搜索。

## 示例请求：具有多个策略的高级记忆容器

```json
POST /_plugins/_ml/memory_containers/_create
{
  "name": "agentic memory test",
  "description": "Store conversations with semantic search and summarization",
  "configuration": {
    "embedding_model_type": "TEXT_EMBEDDING",
    "embedding_model_id": "<embedding_model_id>",
    "embedding_dimension": 1024,
    "llm_id": "<llm_id>",
    "index_prefix": "my_custom_prefix",
    "use_system_index": false,
    "strategies": [
      {
        "type": "SEMANTIC",
        "namespace": ["agent_id"],
        "configuration": {
          "llm_result_path": "$.output.message.content[0].text",
          "system_prompt": "Extract semantic information from user conversations. Return only a JSON object in the format {\"facts\": [\"<fact>\"]}.",
          "llm_id": "<custom_llm_id>"
        }
      },
      {
        "type": "USER_PREFERENCE",
        "namespace": ["agent_id"],
        "configuration": {
          "llm_result_path": "$.output.message.content[0].text"
        }
      },
      {
        "type": "SUMMARY",
        "namespace": ["agent_id"],
        "configuration": {
          "llm_result_path": "$.output.message.content[0].text"
        }
      }
    ],
    "parameters": {
      "llm_result_path": "$.output.message.content[0].text"
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

响应包含可用于检索或删除容器的 `memory_container_id`：

```json
{
    "memory_container_id": "SdjmmpgBOh0h20Y9kWuN",
    "status": "created"
}
```
