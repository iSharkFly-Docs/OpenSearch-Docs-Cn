---
layout: default
title: 草稿板工具
has_children: false
has_toc: false
nav_order: 60
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# 草稿板工具
**3.3 版本引入**
{: .label .label-purple }
<!-- vale on -->

草稿板工具由 `WriteToScratchPadTool` 和 `ReadFromScratchPadTool` 组成，它们使代理能够在运行时存储和检索中间思路和结果。这些工具作为单个代理执行会话的临时内存，允许代理在工具执行期间做笔记并存储重要发现。

草稿板作为运行时内存，仅在单个代理执行期间持久存在。当您调用代理的 `_execute` API 时，会为该会话创建一个新的草稿板。除 `persistent_notes` 外的所有笔记和数据在执行完成时都会被清除，确保每次执行都从新的草稿板开始。
{: .important}

## 用例

- **任务分解**：在单个执行中的多步操作期间存储研究计划、中间发现和进度笔记。
- **临时状态管理**：在当前代理执行会话期间维护上下文和累积的知识。
- **多步工作流程**：在复杂任务中搜索后保存关键发现，以构建全面的响应。
- **执行规划**：在复杂操作期间存储和引用逐步计划。

## 草稿板生命周期

草稿板遵循简单的生命周期：

1. **创建**：当代理执行开始时，会创建一个新的空草稿板。
2. **使用**：在执行期间，代理可以多次读取和写入草稿板。
3. **清理**：执行完成时会自动清除草稿板。

每次调用代理的 `_execute` API 都会创建一个新的草稿板，确保执行之间相互隔离。

## 最佳实践

- **结构化笔记**：鼓励代理在草稿板中维护有组织的结构化笔记。
- **定期更新**：让代理在每个重要步骤或发现后更新草稿板。
- **会话感知**：记住草稿板内容是临时的，并且特定于当前执行。
- **高效使用**：使用草稿板存储在执行期间需要多次引用的中间结果。

## 示例：使用草稿板工具构建研究代理

使用以下步骤构建带有草稿板工具的研究代理。

### 步骤 1：注册并部署模型

注册一个支持代理框架的对话模型。以下示例使用 Anthropic Claude：

```json
POST /_plugins/_ml/models/_register?deploy=true
{
  "name": "Claude Sonnet for Research Agent",
  "function_name": "remote",
  "description": "Claude model for research agent with scratchpad",
  "connector": {
    "name": "Bedrock Claude Sonnet Connector",
    "description": "Amazon Bedrock connector for Claude Sonnet",
    "version": 1,
    "protocol": "aws_sigv4",
    "parameters": {
      "region": "us-east-1",
      "service_name": "bedrock",
      "model": "us.anthropic.claude-sonnet-4-6"
    },
    "credential": {
      "access_key": "${AWS_ACCESS_KEY_ID}",
      "secret_key": "${AWS_SECRET_ACCESS_KEY}",
      "session_token": "${AWS_SESSION_TOKEN}"
    },
    "actions": [
      {
        "action_type": "predict",
        "method": "POST",
        "url": "https://bedrock-runtime.${parameters.region}.amazonaws.com/model/${parameters.model}/converse",
        "headers": {
          "content-type": "application/json"
        },
        "request_body": """{"system": [{"text": "${parameters.system_prompt}"}], "messages": [${parameters._chat_history:-}{"role":"user","content":[{"text":"${parameters.prompt}"}]}${parameters._interactions:-}]${parameters.tool_configs:-}, "inferenceConfig": {"maxTokens": 8000, "temperature": 0}}"""
      }
    ]
  }
}
```
{% include copy-curl.html %}

### 步骤 2：注册带有草稿板工具的代理

注册一个对话代理，包括草稿板工具和其他研究工具：

```json
POST /_plugins/_ml/agents/_register
{
    "name": "Research Agent with Scratchpad",
    "type": "conversational",
    "description": "Research assistant with persistent scratchpad memory",
    "app_type": "rag",
    "llm": {
        "model_id": "<your-model-id>",
        "parameters": {
            "max_iteration": 50,
            "system_prompt": "You are a sophisticated research assistant with access to OpenSearch indices and a persistent scratchpad for note-taking.\n\nYour Research Workflow:\n1. Check Scratchpad: Before starting a new research task, check your scratchpad to see if you have any relevant information already saved\n2. Create Research Plan: Create a structured research plan\n3. Write to Scratchpad: Save the research plan and any important information to your scratchpad\n4. Use Search: Gather information using OpenSearch search queries\n5. Update Scratchpad: After each search, update your scratchpad with new findings\n6. Iterate: Repeat searching and updating until you have comprehensive information\n7. Complete Task: Provide a thorough response based on your accumulated research\n\nRemember: Your scratchpad is temporary memory for this execution session only. Use it to organize your thoughts and findings during this task.",
            "prompt": "${parameters.question}"
        }
    },
    "memory": {
        "type": "conversation_index"
    },
    "parameters": {
        "_llm_interface": "bedrock/converse/claude"
    },
    "tools": [
        {
            "type": "SearchIndexTool"
        },
        {
            "type": "ListIndexTool"
        },
        {
            "type": "IndexMappingTool"
        },
        {
            "type": "ReadFromScratchPadTool",
            "name": "ReadFromScratchPadTool",
            "parameters": {
                "persistent_notes": "You are a helpful researcher. Before making searches, use the ListIndexTool to discover available indices. Write down important notes after using tools."
            }
        },
        {
            "type": "WriteToScratchPadTool",
            "name": "WriteToScratchPadTool"
        }
    ]
}
```
{% include copy-curl.html %}

### 步骤 3：执行代理

使用研究问题执行代理：

```json
POST /_plugins/_ml/agents/{your-agent-id}/_execute?async=true
{
    "parameters": {
        "question": "How many residents are in New York?"
    }
}
```
{% include copy-curl.html %}


代理将：
1. 读取其草稿板以检查现有的相关信息（新执行开始时为空）。
2. 创建并保存研究计划到草稿板。
3. 执行搜索并使用发现更新草稿板。
4. 根据累积的研究提供全面的答案。

因为请求指定了 `async=true`，OpenSearch 返回一个任务 ID，而不等待代理完成。响应还包含 `memory_id` 和 `parent_interaction_id`：

```json
{
  "task_id": "pfztP6EBqoCArR_TRGp7",
  "status": "RUNNING",
  "response": {
    "memory_id": "o_ztP6EBqoCArR_TRGpJ",
    "parent_interaction_id": "pPztP6EBqoCArR_TRGpo"
  }
}
```

注意 `parent_interaction_id`，以便稍后跟踪步骤。有关更多信息，请参阅[查看草稿板活动](#viewing-scratchpad-activity)。

要获取代理的答案，请使用 `task_id` 发送 [Get ML Task API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/tasks-apis/get-task/) 请求。当任务 `state` 为 `COMPLETED` 时，任务 `response` 包含代理的 `inference_results`。

## 工具参数

以下是草稿板工具的参数。

### ReadFromScratchPadTool

以下是添加到代理时使用的**注册参数**。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`persistent_notes` | 字符串 | 可选 | 首次创建时要存储在草稿板中的初始笔记或指令。

以下是直接调用工具时使用的**执行参数**。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- |:------------------| :---
`persistent_notes` | 字符串 | 可选 | 要存储在草稿板中的初始笔记或指令。

### WriteToScratchPadTool

以下是添加到代理时使用的**注册参数**。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`return_history` | 布尔值 | 可选 | 当设置为 `true` 时，在写入后返回完整的草稿板内容。当为 `false` 或省略（默认）时，返回新添加的笔记和确认。

以下是直接调用工具时使用的**执行参数**。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`notes` | 字符串 | 必需 | 要写入草稿板的内容。
`return_history` | 布尔值 | 可选 | 当设置为 `true` 时，在写入后返回完整的草稿板内容。当为 `false` 或省略（默认）时，返回新添加的笔记和确认。


## 测试工具

您可以直接使用 Tools API 执行两个草稿板工具，并在将它们注册到代理之前测试其响应。

### 测试 ReadFromScratchPadTool

```json
POST /_plugins/_ml/tools/_execute/ReadFromScratchPadTool
{
  "parameters": {
    "persistent_notes": "You are a helpful researcher to conduct searches in OpenSearch cluster. Before making the search, please remember to use the listIndexTool to figure out what are the available indices first. When using listIndexTool, remember the index name has to be in an array format. Please write down important notes after tool used."
  }
}
```
{% include copy-curl.html %}

当提供 `persistent_notes` 时，工具会尝试在响应中显示持久笔记：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": """Notes from scratchpad:
- You are a helpful researcher to conduct searches in OpenSearch cluster. Before making the search, please remember to use the listIndexTool to figure out what are the available indices first. When using listIndexTool, remember the index name has to be in an array format. Please write down important notes after tool used."""
        }
      ]
    }
  ]
}
```

您还可以使用空的 `persistent_notes` 字段进行测试：

```json 
POST /_plugins/_ml/tools/_execute/ReadFromScratchPadTool
{
  "parameters": {
    "persistent_notes": ""
  }
}
```
{% include copy-curl.html %}

响应表示草稿板为空：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "Scratchpad is empty."
        }
      ]
    }
  ]
}
```

### 测试 WriteToScratchPadTool

您可以直接使用 Tools API 执行 `WriteToScratchPadTool`，并在将其注册到代理之前测试工具响应。

```json
POST /_plugins/_ml/tools/_execute/WriteToScratchPadTool
{
  "parameters": {
    "notes": "Research Plan for OpenSearch History and ML Evolution:\\n\\n1. OpenSearch version history, major releases after v2.0\\n2. For each major release:\\n    a. Key architectural upgrades\\n    b. New machine learning capabilities, especially ML Commons Agent framework \\n    c. Descriptions of major Agent tools added\\n    d. GitHub issue IDs tied to Agent framework features\\n3. Look for official OpenSearch documentation, release notes, blogs\\n4. Search code repositories for more technical details on ML changes\\n"
  }
}
```
{% include copy-curl.html %}

以下是工具输出的示例响应：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "Wrote to scratchpad: Research Plan for OpenSearch History and ML Evolution:\\n\\n1. OpenSearch version history, major releases after v2.0\\n2. For each major release:\\n    a. Key architectural upgrades\\n    b. New machine learning capabilities, especially ML Commons Agent framework \\n    c. Descriptions of major Agent tools added\\n    d. GitHub issue IDs tied to Agent framework features\\n3. Look for official OpenSearch documentation, release notes, blogs\\n4. Search code repositories for more technical details on ML changes\\n"
        }
      ]
    }
  ]
}
```

您可以将 `return_history` 参数设置为 `true` 以在写入后获取完整的草稿板内容：

```json
POST /_plugins/_ml/tools/_execute/WriteToScratchPadTool
{
  "parameters": {
    "notes": "Research Plan for OpenSearch History and ML Evolution:\\n\\n1. OpenSearch version history, major releases after v2.0\\n2. For each major release:\\n    a. Key architectural upgrades\\n    b. New machine learning capabilities, especially ML Commons Agent framework \\n    c. Descriptions of major Agent tools added\\n    d. GitHub issue IDs tied to Agent framework features\\n3. Look for official OpenSearch documentation, release notes, blogs\\n4. Search code repositories for more technical details on ML changes\\n",
    "return_history": true
  }
}
```
{% include copy-curl.html %}

响应包含完整的草稿板内容：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": """Scratchpad updated. Full content:
- Research Plan for OpenSearch History and ML Evolution:\n\n1. OpenSearch version history, major releases after v2.0\n2. For each major release:\n    a. Key architectural upgrades\n    b. New machine learning capabilities, especially ML Commons Agent framework \n    c. Descriptions of major Agent tools added\n    d. GitHub issue IDs tied to Agent framework features\n3. Look for official OpenSearch documentation, release notes, blogs\n4. Search code repositories for more technical details on ML changes\n"""
        }
      ]
    }
  ]
}
```

## 查看草稿板活动

您可以通过检查执行跟踪来监控代理如何使用草稿板：

```json
GET /_plugins/_ml/memory/message/{parent_interaction_id}/traces?next_token=0
```
{% include copy-curl.html %}

跟踪显示草稿板读取和写入的序列，演示代理如何在执行会话期间积累知识。

## 相关文档

- [代理和工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/)
- [对话代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/)
