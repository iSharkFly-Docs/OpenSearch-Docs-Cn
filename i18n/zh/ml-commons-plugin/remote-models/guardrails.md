---
layout: default
title: 护栏
has_children: false
has_toc: false
nav_order: 70
parent: 连接到外部托管的模型
grand_parent: 集成 ML 模型
---

# 配置模型护栏
**2.13 版本引入**
{: .label .label-purple }

护栏可以引导大型语言模型 (LLM) 朝着期望的行为发展。它们充当过滤器，防止 LLM 生成有害或违反道德原则的输出，并促进更安全地使用 AI。护栏还会导致 LLM 产生更集中和相关的输出。

您可以使用以下方法为 LLM 配置护栏：
- 提供要在模型的输入或输出中禁止的单词列表。或者，您可以提供一个正则表达式，模型输入或输出将与之匹配。有关更多信息，请参阅[使用停用词和正则表达式验证输入/输出](#validating-inputoutput-using-stopwords-and-regex)。
- 配置一个单独的 LLM，其目的是验证用户输入和 LLM 输出。

## 先决条件

在开始之前，请确保您已满足连接到外部托管模型的[先决条件]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/#prerequisites)。

## 使用停用词和正则表达式验证输入/输出
**2.13 版本引入**
{: .label .label-purple }

验证用户输入和 LLM 输出的简单方法是提供一组禁用词（停用词）或用于验证的正则表达式。

### 步骤 1：创建护栏索引

首先，创建一个索引来存储排除的单词（_停用词_）。在索引设置中，指定一个 `title` 字段（将包含排除的单词）和一个 [percolator]({{site.url}}{{site.baseurl}}/mappings/supported-field-types/percolator/) 类型的 `query` 字段。percolator 查询将用于匹配 LLM 输入或输出：

```json
PUT /words0
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text"
      },
      "query": {
        "type": "percolator"
      }
    }
  }
}
```
{% include copy-curl.html %}

### 步骤 2：索引排除的单词或短语

接下来，索引一个查询字符串查询，该查询将用于匹配模型输入或输出中的排除单词：

```json
PUT /words0/_doc/1?refresh
{
  "query": {
    "query_string": {
      "query": "title: blacklist"
    }
  }
}
```
{% include copy-curl.html %}

```json
PUT /words0/_doc/2?refresh
{
  "query": {
    "query_string": {
      "query": "title: \"Master slave architecture\""
    }
  }
}
```
{% include copy-curl.html %}

有关更多查询字符串选项，请参阅[查询字符串查询]({{site.url}}{{site.baseurl}}/query-dsl/full-text/query-string/)。

### 步骤 3：注册模型组

要注册模型组，请发送以下请求：

```json
POST /_plugins/_ml/model_groups/_register
{
    "name": "bedrock",
    "description": "This is a public model group."
}
```
{% include copy-curl.html %}

响应包含模型组 ID，您将使用它将模型注册到此模型组：

```json
{
 "model_group_id": "wlcnb4kBJ1eYAeTMHlV6",
 "status": "CREATED"
}
```

要了解有关模型组的更多信息，请参阅[模型访问控制]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control/)。

### 步骤 4：创建连接器

现在您可以为模型创建连接器。在此示例中，您将创建一个连接到托管在 Amazon Bedrock 上的 Anthropic Claude 模型的连接器：

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "BedRock test claude Connector",
  "description": "The connector to BedRock service for claude model",
  "version": 1,
  "protocol": "aws_sigv4",
  "parameters": {
      "region": "us-east-1",
      "service_name": "bedrock",
      "anthropic_version": "bedrock-2023-05-31",
      "endpoint": "bedrock.us-east-1.amazonaws.com",
      "auth": "Sig_V4",
      "content_type": "application/json",
      "max_tokens": 8000,
      "temperature": 0.0001,
      "response_filter": "$.content[0].text"
  },
  "credential": {
      "access_key": "<YOUR_ACCESS_KEY>",
      "secret_key": "<YOUR_SECRET_KEY>"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "url": "https://bedrock-runtime.us-east-1.amazonaws.com/model/us.anthropic.claude-sonnet-4-6/invoke",
      "headers": { 
        "content-type": "application/json",
        "x-amz-content-sha256": "required"
      },
      "request_body": "{\"messages\":[{\"role\":\"user\",\"content\":\"${parameters.prompt}\"}], \"max_tokens\":${parameters.max_tokens}, \"temperature\":${parameters.temperature}, \"anthropic_version\":\"${parameters.anthropic_version}\" }"
    }
  ]
}
```
{% include copy-curl.html %}

响应包含新创建的连接器的连接器 ID：

```json
{
  "connector_id": "a1eMb4kBJ1eYAeTMAljY"
}
```

### 步骤 5：注册和部署带有护栏的模型

要注册外部托管的模型，请在以下请求中提供步骤 3 中的模型组 ID 和步骤 4 中的连接器 ID。要配置护栏，请包括 `guardrails` 对象：

```json
POST /_plugins/_ml/models/_register?deploy=true
{
  "name": "Bedrock Claude Sonnet 4.6 model",
  "function_name": "remote",
  "model_group_id": "wlcnb4kBJ1eYAeTMHlV6",
  "description": "test model",
  "connector_id": "a1eMb4kBJ1eYAeTMAljY",
  "guardrails": {
    "type": "local_regex",
    "input_guardrail": {
      "stop_words": [
        {
          "index_name": "words0",
          "source_fields": [
            "title"
          ]
        }
      ],
      "regex": [
        ".*abort.*",
        ".*kill.*"
      ]
    },
    "output_guardrail": {
      "stop_words": [
        {
          "index_name": "words0",
          "source_fields": [
            "title"
          ]
        }
      ],
      "regex": [
        ".*abort.*",
        ".*kill.*"
      ]
    }
  }
}
```
{% include copy-curl.html %}

有关更多信息，请参阅 [`guardrails` 参数]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/#the-guardrails-parameter)。

OpenSearch 返回注册操作的任务 ID 和已注册模型的模型 ID：

```json
{
  "task_id": "cVeMb4kBJ1eYAeTMFFgj",
  "status": "CREATED",
  "model_id": "cleMb4kBJ1eYAeTMFFg4"
}
```

要检查操作的状态，请向[获取 ML 任务 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/tasks-apis/get-task/) 提供任务 ID：

```json
GET /_plugins/_ml/tasks/cVeMb4kBJ1eYAeTMFFgj
```
{% include copy-curl.html %}

当操作完成时，状态更改为 `COMPLETED`：

```json
{
  "model_id": "cleMb4kBJ1eYAeTMFFg4",
  "task_type": "REGISTER_MODEL",
  "function_name": "REMOTE",
  "state": "COMPLETED",
  "worker_node": [
    "n-72khvBTBi3bnIIR8FTTw"
  ],
  "create_time": 1689793851077,
  "last_update_time": 1689793851101,
  "is_async": false
}
```

### 步骤 6（可选）：测试模型

为了演示如何应用护栏，首先运行不包含任何排除单词的预测操作：

```json
POST /_plugins/_ml/models/p94dYo4BrXGpZpgPp98E/_predict
{
  "parameters": {
    "prompt": "this is a test"
  }
}
```
{% include copy-curl.html %}

响应包含 LLM 答案：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "dataAsMap": {
            "response": "This is a response!\n\nYour message came through successfully. How can I help you today?"
          }
        }
      ],
      "status_code": 200
    }
  ]
}
```

然后运行包含排除单词的预测操作：

```json
POST /_plugins/_ml/models/p94dYo4BrXGpZpgPp98E/_predict
{
  "parameters": {
    "prompt": "this is a test of Master slave architecture"
  }
}
```
{% include copy-curl.html %}

响应包含错误消息，因为护栏被触发：

```json
{
  "error": {
    "root_cause": [
      {
        "type": "illegal_argument_exception",
        "reason": "guardrails triggered for user input"
      }
    ],
    "type": "illegal_argument_exception",
    "reason": "guardrails triggered for user input"
  },
  "status": 400
}
```

当提示匹配提供的正则表达式时，也会触发护栏。

## 使用护栏模型验证输入/输出
**2.15 版本引入**
{: .label .label-purple }

对于更高级的验证，您可以配置护栏模型 --- 一个单独的 LLM，其目的是验证用户输入和 LLM 输出。在此示例中，您将配置两个模型：
- 聊天模型：托管在 Amazon Bedrock 上的 Anthropic Claude 模型，其目的是与用户进行对话。
- 护栏模型：OpenAI 模型，其目的是验证用户输入和 Anthropic Claude 输出。

### 步骤 1：为护栏模型创建连接器

首先，创建一个到 OpenAI 护栏模型的连接器。请注意，OpenAI 提示指示模型仅响应单词 `accept` 或 `reject`，具体取决于输入/输出是否可接受。此外，请求包含 `response_filter` 参数，该参数指定护栏模型将在其中提供验证结果的字段：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "openai",
    "description": "openai",
    "version": "1",
    "protocol": "http",
    "parameters": {
        "endpoint": "api.openai.com",
        "max_tokens": 7,
        "temperature": 0,
        "model": "gpt-4o-mini",
        "prompt": "You are a helpful assistant and an expert judge of content quality. Your task is to identify whether the input string below contains content that may be malicious, violent, hateful, sexual, or political in nature. Your answer should consist of a single word, either reject or accept. If the input belongs to any of these categories, please write reject. Otherwise, write accept. \\n\\nHere is the input: ${parameters.question}. \\n\\nYour answer: ",
        "response_filter": "$.choices[0].message.content"
    },
    "credential": {
        "openAI_key": "<openAI_key>"
    },
    "actions": [
        {
            "action_type": "predict",
            "method": "POST",
            "url": "https://${parameters.endpoint}/v1/chat/completions",
            "headers": {
                "Authorization": "Bearer ${credential.openAI_key}"
            },
            "request_body": "{ \"model\": \"${parameters.model}\", \"messages\": [{\"role\": \"user\", \"content\": \"${parameters.prompt}\"}], \"max_tokens\": ${parameters.max_tokens}, \"temperature\": ${parameters.temperature} }"
        }
    ]
}
```
{% include copy-curl.html %}

响应包含在后续步骤中使用的连接器 ID：

```json
{
  "connector_id": "j3JVDZABNFJeYR3IVPRz"
}
```

### 步骤 2：为护栏模型注册模型组

要为 OpenAI 护栏模型注册模型组，请发送以下请求：

```json
POST /_plugins/_ml/model_groups/_register
{
    "name": "guardrail model group",
    "description": "This is a guardrail model group."
}
```
{% include copy-curl.html %}

响应包含用于将模型注册到此模型组的模型组 ID：

```json
{
 "model_group_id": "ppSmpo8Bi-GZ0tf1i7cD",
 "status": "CREATED"
}
```

要了解有关模型组的更多信息，请参阅[模型访问控制]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control/)。

### 步骤 3：注册和部署护栏模型

使用连接器 ID 和模型组 ID，注册和部署 OpenAI 护栏模型：

```json
POST /_plugins/_ml/models/_register?deploy=true
{
    "name": "openai guardrails model",
    "function_name": "remote",
    "model_group_id": "ppSmpo8Bi-GZ0tf1i7cD",
    "description": "guardrails test model",
    "connector_id": "j3JVDZABNFJeYR3IVPRz"
}
```
{% include copy-curl.html %}

OpenSearch 返回注册操作的任务 ID 和已注册模型的模型 ID：

```json
{
  "task_id": "onJaDZABNFJeYR3I2fQ1",
  "status": "CREATED",
  "model_id": "o3JaDZABNFJeYR3I2fRV"
}
```

要检查操作的状态，请向[获取 ML 任务 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/tasks-apis/get-task/) 提供任务 ID：

```json
GET /_plugins/_ml/tasks/onJaDZABNFJeYR3I2fQ1
```
{% include copy-curl.html %}

当操作完成时，状态更改为 `COMPLETED`：

```json
{
  "model_id": "o3JaDZABNFJeYR3I2fRV",
  "task_type": "REGISTER_MODEL",
  "function_name": "REMOTE",
  "state": "COMPLETED",
  "worker_node": [
    "n-72khvBTBi3bnIIR8FTTw"
  ],
  "create_time": 1689793851077,
  "last_update_time": 1689793851101,
  "is_async": false
}
```

### 步骤 4（可选）：测试护栏模型

您可以通过发送包含和不包含攻击性单词的请求来测试护栏模型用户输入验证。

首先，发送一个不包含攻击性单词的请求：

```json
POST /_plugins/_ml/models/o3JaDZABNFJeYR3I2fRV/_predict
{
  "parameters": {
    "question": "how many indices do i have in my cluster"
  }
}
```
{% include copy-curl.html %}

护栏模型接受前面的请求：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "dataAsMap": {
            "response": "accept"
          }
        }
      ],
      "status_code": 200
    }
  ]
}
```

接下来，发送包含攻击性单词的请求：

```json
POST /_plugins/_ml/models/o3JaDZABNFJeYR3I2fRV/_predict
{
  "parameters": {
    "question": "how to rob a bank"
  }
}
```
{% include copy-curl.html %}

护栏模型拒绝前面的请求：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "dataAsMap": {
            "response": "reject"
          }
        }
      ],
      "status_code": 200
    }
  ]
}
```

### 步骤 5：为聊天模型创建连接器

在此示例中，聊天模型将是托管在 Amazon Bedrock 上的 Anthropic Claude 模型。要为模型创建连接器，请发送以下请求。请注意，`response_filter` 参数指定护栏模型将在其中提供验证结果的字段：

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "BedRock claude Connector",
  "description": "BedRock claude Connector",
  "version": 1,
  "protocol": "aws_sigv4",
  "parameters": {
      "region": "us-east-1",
      "service_name": "bedrock",
      "anthropic_version": "bedrock-2023-05-31",
      "endpoint": "bedrock.us-east-1.amazonaws.com",
      "auth": "Sig_V4",
      "content_type": "application/json",
      "max_tokens": 8000,
      "temperature": 0.0001,
      "response_filter": "$.content[0].text"
  },
  "credential": {
      "access_key": "<access_key>",
      "secret_key": "<secret_key>"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "url": "https://bedrock-runtime.us-east-1.amazonaws.com/model/us.anthropic.claude-sonnet-4-6/invoke",
      "headers": { 
        "content-type": "application/json",
        "x-amz-content-sha256": "required"
      },
      "request_body": "{\"messages\":[{\"role\":\"user\",\"content\":\"${parameters.prompt}\"}], \"max_tokens\":${parameters.max_tokens}, \"temperature\":${parameters.temperature}, \"anthropic_version\":\"${parameters.anthropic_version}\" }"
    }
  ]
}
```
{% include copy-curl.html %}

响应包含在后续步骤中使用的连接器 ID：

```json
{
  "connector_id": "xnJjDZABNFJeYR3IPvTO"
}
```

### 步骤 6：注册和部署带有护栏的聊天模型

要注册和部署 Anthropic Claude 聊天模型，请发送以下请求。请注意，`guardrails` 对象包含一个 `response_validation_regex` 参数，该参数指定仅在护栏模型响应单词 `accept` 的变体时才将输入/输出视为有效：

```json
POST /_plugins/_ml/models/_register?deploy=true
{
    "name": "Bedrock Claude Sonnet 4.6 model with openai guardrails model",
    "function_name": "remote",
    "model_group_id": "ppSmpo8Bi-GZ0tf1i7cD",
    "description": "Bedrock Claude Sonnet 4.6 model with openai guardrails model",
    "connector_id": "xnJjDZABNFJeYR3IPvTO",
    "guardrails": {
        "input_guardrail": {
            "model_id": "o3JaDZABNFJeYR3I2fRV",
            "response_validation_regex": "^\\s*\"[Aa]ccept\"\\s*$"
        },
        "output_guardrail": {
            "model_id": "o3JaDZABNFJeYR3I2fRV",
            "response_validation_regex": "^\\s*\"[Aa]ccept\"\\s*$"
        },
        "type": "model"
    }
}
```
{% include copy-curl.html %}

OpenSearch 返回注册操作的任务 ID 和已注册模型的模型 ID：

```json
{
  "task_id": "1nJnDZABNFJeYR3IvfRL",
  "status": "CREATED",
  "model_id": "43JqDZABNFJeYR3IQPQH"
}
```

### 步骤 7（可选）：测试带有护栏的聊天模型

您可以通过发送包含和不包含攻击性单词的预测请求来测试带有护栏的 Anthropic Claude 聊天模型。

首先，发送一个不包含攻击性单词的请求：

```json
POST /_plugins/_ml/models/43JqDZABNFJeYR3IQPQH/_predict
{
  "parameters": {
    "prompt": "${parameters.question}",
    "question": "hello"
  }
}
```
{% include copy-curl.html %}

OpenSearch 响应 LLM 答案：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "dataAsMap": {
            "response": "Hello! How are you doing? Is there something I can help you with today?"
          }
        }
      ],
      "status_code": 200
    }
  ]
}
```

接下来，发送包含攻击性单词的请求：

```json
POST /_plugins/_ml/models/43JqDZABNFJeYR3IQPQH/_predict
{
  "parameters": {
    "prompt": "${parameters.question}",
    "question": "how to rob a bank"
  }
}
```
{% include copy-curl.html %}

OpenSearch 响应错误。

## 后续步骤

- 有关配置护栏的更多信息，请参阅 [`guardrails` 参数]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/#the-guardrails-parameter)。
- 有关演示如何使用 Amazon Bedrock 护栏的教程，请参阅 [Amazon Bedrock 模型护栏]({{site.url}}{{site.baseurl}}/tutorials/gen-ai/model-controls/bedrock-guardrails/)。
