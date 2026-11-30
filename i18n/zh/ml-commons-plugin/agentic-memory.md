---
layout: default
title: 代理记忆
parent: 记忆和上下文
has_children: true
has_toc: false
nav_order: 10
---

# 代理记忆
**3.3 版本引入**
{: .label .label-purple }

代理记忆使 AI 代理能够在对话中学习、记忆和推理结构化信息。与只存储消息历史的简单对话记忆不同，代理记忆提供持久的智能存储，帮助代理维护上下文、学习用户偏好，并随时间改进其响应。

使用代理记忆，您可以构建能够执行以下操作的 AI 代理：

- 在多个对话会话中记住用户偏好
- 从过去的交互中学习以提供更个性化的响应
- 维护超出简单消息历史的对话上下文
- 存储和检索从对话中提取的事实知识
- 跟踪代理执行轨迹以进行调试和分析
- 在不同用户、会话或代理实例之间组织信息

代理记忆旨在与 OpenSearch 的内部[代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/)和外部代理框架（如 LangChain 和 LangGraph）集成。

>   **重要**：
>   
>   OpenSearch 中的代理记忆功能作为一个框架提供，使您能够为 AI 代理构建和管理记忆。作为记忆容器的管理员或所有者，您负责实现的配置、管理和安全性。
> 您负责以下内容：
>   - 数据访问控制：为存储在记忆容器中的对话数据实施和强制执行所有必要的数据访问控制。这包括但不限于配置适当的索引级别权限、文档级别安全性（DLS）或其他限制访问的机制。当 use_system_index 选项设置为 false 时，这项责任尤其关键，因为数据将存储在需要明确权限管理的标准索引中。
>   - 自定义系统提示管理：如果您选择使用自定义系统提示而不是默认提示，您需要负责该提示的内容、管理和行为。OpenSearch 不对用户定义的系统提示产生的输出或交互负责。
>   未能正确配置和保护您的代理记忆实现可能导致未经授权的数据访问、数据泄露或意外的代理行为。
{: .warning}

## 记忆容器

代理记忆被组织成_记忆容器_，这些容器保存特定用例（例如聊天机器人、研究助手或客户服务代理）的所有记忆类型。

每个容器可以配置以下组件：

- 文本嵌入模型：用于语义搜索功能。
- 大型语言模型（LLM）：用于推理和知识提取。
- [记忆处理策略](#memory-processing-strategies)：用于定义如何处理或提取记忆。
- [命名空间](#namespaces)：用于按上下文、用户、代理或会话分区和隔离记忆。

例如，要创建具有两个策略的记忆容器，请发送以下请求：

```json
POST /_plugins/_ml/memory_containers/_create
{
  "name": "customer-service-agent",
  "description": "Memory container for customer service agent",
  "configuration": {
    "embedding_model_type": "TEXT_EMBEDDING",
    "embedding_model_id": "your-embedding-model-id",
    "embedding_dimension": 1024,
    "llm_id": "your-llm-model-id",
    "strategies": [
      {
        "type": "USER_PREFERENCE",
        "namespace": ["user_id"]
      },
      {
        "type": "SUMMARY",
        "namespace": ["user_id", "session_id"]
      }
    ]
  }
}
```
{% include copy-curl.html %}

## 记忆类型

每个记忆容器可以存储四种不同类型的记忆：

- `sessions` -- 管理对话会话及其元数据。每个会话代表用户和代理之间的独特交互上下文，包含特定于会话的信息，例如开始时间、参与者和会话状态。

- `working` -- 存储代理在持续交互期间使用的活动对话数据和结构化信息。这包括最近的消息、当前上下文、代理状态、执行轨迹以及立即处理所需的临时数据。

- `long-term` -- 包含随时间从对话中提取的处理后的知识和事实。当启用推理时，LLM 从工作记忆中提取关键见解、用户偏好和重要信息，并将它们存储为持久知识。

- `history` -- 维护记忆容器中所有记忆操作（添加、更新、删除）的审计跟踪。这提供了记忆如何随时间演变和变化的全面日志。

## 有效负载类型

添加记忆时，您可以指定不同的有效负载类型：

- `conversational` -- 存储用户和助手之间的对话消息。
- `data` -- 存储结构化的非对话数据，例如代理状态、检查点或参考信息。

要添加带有推理的对话记忆，请发送以下请求：

```json
POST /_plugins/_ml/memory_containers/{container_id}/memories
{
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "text": "I prefer email notifications over SMS",
          "type": "text"
        }
      ]
    },
    {
      "role": "assistant",
      "content": [
        {
          "text": "I've noted your preference for email notifications",
          "type": "text"
        }
      ]
    }
  ],
  "namespace": {
    "user_id": "user123",
    "session_id": "session456"
  },
  "payload_type": "conversational",
  "infer": true
}
```
{% include copy-curl.html %}

要添加代理状态数据，请发送以下请求：

```json
POST /_plugins/_ml/memory_containers/{container_id}/memories
{
  "structured_data": {
    "agent_state": "researching",
    "current_task": "analyze customer feedback",
    "progress": 0.75
  },
  "namespace": {
    "agent_id": "research-agent-1",
    "session_id": "session456"
  },
  "payload_type": "data",
  "infer": false
}
```
{% include copy-curl.html %}

## 推理模式

您可以使用 `infer` 参数控制 OpenSearch 如何处理记忆：

- `false`（默认）-- 在 `working` 记忆中存储原始消息和数据，不进行 LLM 处理。
- `true` -- 使用配置的 LLM 从内容中提取关键信息和知识。

## 记忆处理策略

记忆容器可以使用以下_策略_来自动处理和组织记忆：

- `SEMANTIC` -- 按含义和内容相似性对相关记忆进行分组。
- `USER_PREFERENCE` -- 从对话中提取并存储用户偏好。
- `SUMMARY` -- 创建对话内容的浓缩摘要。

策略是可选的；您可以创建不带策略的容器以满足简单的存储需求。

## 命名空间

_命名空间_通过使用诸如 `user_id`、`session_id` 或 `agent_id` 之类的标识符对记忆进行分组，从而在容器中组织记忆。这允许您为不同的用户或对话会话分隔记忆。

要按命名空间搜索记忆，请发送以下请求：

```json
GET /_plugins/_ml/memory_containers/{container_id}/memories/long-term/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "term": {
            "namespace.user_id": "user123"
          }
        }
      ]
    }
  }
}
```
{% include copy-curl.html %}

## 示例用例

以下示例演示了如何使用代理记忆。

### 个性化聊天机器人

创建一个随时间学习用户偏好的记忆容器：

- 在启用推理的情况下将对话存储在 `working` 记忆中。
- 使用 `USER_PREFERENCE` 策略将用户偏好提取到 `long-term` 记忆中。
- 使用命名空间分隔不同用户的记忆。

### 研究助手代理

构建一个从研究会话中积累知识的代理：

- 在 `working` 记忆中存储研究查询和结果。
- 使用 `SEMANTIC` 策略对相关研究主题进行分组。
- 维护 `history` 以跟踪知识随时间的演变。

### 客户服务代理

开发一个记住客户交互的代理：

- 通过推理存储客户对话以提取关键问题。
- 使用 `SUMMARY` 策略创建简洁的交互摘要。
- 使用命名空间按客户 ID 组织。

## 入门

要在您的代理中实现代理记忆：

1. **[创建记忆容器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/create-memory-container/)**，并配置适当的模型和策略。
2. **[添加记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/add-memory/)**在代理交互期间。
3. **[搜索和检索]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/search-memory/)**相关记忆以为代理响应提供信息。
4. **[更新记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/update-memory/)**随着对话的发展。

有关详细的 API 文档，请参见[代理记忆 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/)。

## 检查记忆数据（OpenSearch 代理）

在执行配置了代理记忆的 OpenSearch 代理后，您可以使用[获取记忆 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/get-memory/) 或[搜索记忆 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/search-memory/) 检查会话和跟踪数据：

1. 通过 `memory_id` 检索会话：

```json
GET /_plugins/_ml/memory_containers/{memory_container_id}/memories/sessions/{memory_id}
```
{% include copy-curl.html %}

2. 通过交互 ID（代理执行输出中的 `parent_interaction_id`）检索消息：

```json
GET /_plugins/_ml/memory_containers/{memory_container_id}/memories/working/{interaction_id}
```
{% include copy-curl.html %}

3. 使用 `namespace.session_id = <memory_id>` 获取会话的完整工作记忆跟踪数据：

```json
GET /_plugins/_ml/memory_containers/{memory_container_id}/memories/working/_search
{
  "query": {
    "match": {
      "namespace.session_id": "<memory_id>"
    }
  },
  "sort": [
    {
      "created_time": {
        "order": "asc"
      }
    }
  ]
}
```
{% include copy-curl.html %}

## 下一步

- 了解[代理记忆保留]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory-retention/)。
- 探索[记忆容器配置]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/create-memory-container/)选项。
- 查看完整的[代理记忆 API 参考]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/)。
- 有关使用代理记忆作为使用 Strands Agents 构建的代理的长期记忆的教程，请参见[将代理记忆与 Strands Agents 结合使用]({{site.url}}{{site.baseurl}}/tutorials/gen-ai/agents/agentic-memory-strands/)。
