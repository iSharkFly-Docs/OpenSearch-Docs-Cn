---
layout: default
title: 计划-执行-反思代理
has_children: false
has_toc: false
nav_order: 40
parent: 代理
grand_parent: 代理和工具
---

# 计划-执行-反思代理
**3.0 版本引入**
{: .label .label-purple }

计划-执行-反思代理旨在解决需要迭代推理和逐步执行的复杂任务。这些代理使用一个大型语言模型 (LLM)——_规划器_——来创建和更新计划，并使用另一个 LLM（或默认情况下使用同一个 LLM）通过内置对话代理执行每个单独的步骤。

计划-执行-反思代理分三个阶段工作：

- **规划**——规划器 LLM 使用可用工具生成初始逐步计划。
- **执行**——使用对话代理和可用工具按顺序执行每个步骤。
- **重新评估**——在执行每个步骤后，规划器 LLM 使用中间结果重新评估计划。LLM 可以根据新上下文动态调整计划，以跳过、添加或更改步骤。

类似于对话代理，计划-执行-反思代理将 LLM 和代理之间的交互存储在记忆索引中。在以下示例中，代理使用 `conversation_index` 来持久化执行历史，包括用户的问题、中间结果和最终输出。

代理根据工具描述和当前上下文自动为每个步骤选择最合适的工具。

代理仅支持在每个步骤之后重新评估。这允许代理在继续下一步之前根据中间结果动态调整计划。

## 创建计划-执行-反思代理

以下示例请求创建一个带有三个工具的计划-执行-反思代理：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "My Plan Execute Reflect Agent",
  "type": "plan_execute_and_reflect",
  "description": "Agent for dynamic task planning and reasoning",
  "llm": {
    "model_id": "YOUR_LLM_MODEL_ID",
    "parameters": {
      "prompt": "${parameters.question}"
    }
  },
  "memory": {
    "type": "conversation_index"
  },
  "parameters": {
    "_llm_interface": "YOUR_LLM_INTERFACE"
  },
  "tools": [
    { "type": "ListIndexTool" },
    { "type": "SearchIndexTool" },
    { "type": "IndexMappingTool" }
  ],
  "app_type": "os_chat"
}
```
{% include copy-curl.html %}

提供工具的详细描述非常重要，以便 LLM 可以决定在哪些情况下使用这些工具。
{: .tip}

有关 Register Agent API 请求字段的更多信息，请参阅[请求正文字段]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/#request-body-fields)。

## 支持的 LLM

计划-执行-反思代理为以下 LLM 提供内置函数调用接口：

- [Amazon Bedrock 上托管的 Anthropic Claude Sonnet 4.6 模型](https://aws.amazon.com/bedrock/claude/)
- OpenAI GPT-4o 模型
- Amazon Bedrock 上托管的 DeepSeek-R1 模型

要请求对 LLM 的默认支持，[在 ML Commons 存储库中创建功能请求问题](https://github.com/opensearch-project/ml-commons/issues)。

有关使用计划-执行-反思代理的分步教程，请参阅[构建计划-执行-反思代理]({{site.url}}{{site.baseurl}}/tutorials/gen-ai/agents/build-plan-execute-reflect-agent/)。

要使用特定模型配置计划-执行-反思代理，您需要在[步骤 1(a)：创建连接器]({{site.url}}{{site.baseurl}}/tutorials/gen-ai/agents/build-plan-execute-reflect-agent/#step-1a-create-a-connector)中修改连接器，并在[步骤 2：创建代理]({{site.url}}{{site.baseurl}}/tutorials/gen-ai/agents/build-plan-execute-reflect-agent/#step-2-create-an-agent)中提供特定于模型的 `llm_interface` 参数：

```json
"parameters": {
  "_llm_interface": "bedrock/converse/claude"
}
```

有关 `_llm_interface` 字段的有效值，请参阅[请求正文字段]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/#request-body-fields)。

以下示例提供了支持的模型的连接器和代理创建请求。

### Amazon Bedrock 上的 Anthropic Claude

要为 Amazon Bedrock 上托管的 Anthropic Claude Sonnet 4.6 模型创建连接器，请使用以下请求：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "Amazon Bedrock Claude Sonnet 4.6 connector",
    "description": "Connector to Amazon Bedrock service for the Claude model",
    "version": 1,
    "protocol": "aws_sigv4",
    "parameters": {
      "region": "your_aws_region",
      "service_name": "bedrock",
      "model": "us.anthropic.claude-sonnet-4-6"
    },
    "credential": {
      "access_key": "your_aws_access_key",
      "secret_key": "your_aws_secret_key",
      "session_token": "your_aws_session_token"
    },
    "actions": [
      {
        "action_type": "predict",
        "method": "POST",
        "url": "https://bedrock-runtime.${parameters.region}.amazonaws.com/model/${parameters.model}/converse",
        "headers": {
          "content-type": "application/json"
        },
        "request_body": "{ \"system\": [{\"text\": \"${parameters.system_prompt}\"}], \"messages\": [${parameters._chat_history:-}{\"role\":\"user\",\"content\":[{\"text\":\"${parameters.prompt}\"}]}${parameters._interactions:-}]${parameters.tool_configs:-} }"
      }
    ]
}
```
{% include copy-curl.html %}

要使用 Anthropic Claude Sonnet 4.6 模型创建计划-执行-反思代理，请使用以下请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "My Plan Execute and Reflect agent with Claude Sonnet 4.6",
  "type": "plan_execute_and_reflect",
  "description": "this is a test agent",
  "llm": {
    "model_id": "your_llm_model_id",
    "parameters": {
      "prompt": "${parameters.question}"
  }},
  "memory": {
    "type": "conversation_index"
  },
  "parameters": {
    "_llm_interface": "bedrock/converse/claude"
  },
  "tools": [
    {
      "type": "ListIndexTool"
    },
    {
      "type": "SearchIndexTool"
    },
    {
      "type": "IndexMappingTool"
    }
  ]
}
```
{% include copy-curl.html %}

### OpenAI GPT-4o

要为 OpenAI GPT-4o 模型创建连接器，请使用以下请求：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "My openai connector: gpt-4o-mini",
    "description": "The connector to openai chat model",
    "version": 1,
    "protocol": "http",
    "parameters": {
        "model": "gpt-4o"
    },
    "credential": {
        "openAI_key": "your_open_ai_key"
    },
    "actions": [
        {
        "action_type": "predict",
        "method": "POST",
        "url": "https://api.openai.com/v1/chat/completions",
        "headers": {
            "Authorization": "Bearer ${credential.openAI_key}"
        },
        "request_body": "{ \"model\": \"${parameters.model}\", \"messages\": [{\"role\":\"developer\",\"content\":\"${parameters.system_prompt}\"},${parameters._chat_history:-}{\"role\":\"user\",\"content\":\"${parameters.prompt}\"}${parameters._interactions:-}]${parameters.tool_configs:-} }"
        }
    ]
}
```
{% include copy-curl.html %}

然后注册模型并注册代理，在 `_llm_interface` 字段中指定 `openai/v1/chat/completions`。

### Amazon Bedrock 上的 Deepseek-R1

要为 Amazon Bedrock 上托管的 DeepSeek-R1 模型创建连接器，请使用以下请求：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "My DeepSeek R1 connector",
    "description": "my test connector",
    "version": 1,
    "protocol": "aws_sigv4",
    "parameters": {
        "region": "your_region",
        "service_name": "bedrock",
        "model": "us.deepseek.r1-v1:0"
    },
    "credential": {
        "access_key": "your_access_key",
        "secret_key": "your_secret_key",
        "session_token": "your_session_token"
    },
    "actions": [
        {
        "action_type": "predict",
        "method": "POST",
        "url": "https://bedrock-runtime.${parameters.region}.amazonaws.com/model/${parameters.model}/converse",
        "headers": {
            "content-type": "application/json"
        },
        "request_body": "{ \"system\": [{\"text\": \"${parameters.system_prompt}\"}], \"messages\": [${parameters._chat_history:-}{\"role\":\"user\",\"content\":[{\"text\":\"${parameters.prompt}\"}]}${parameters._interactions:-}] }"
        }
    ]
}
```
{% include copy-curl.html %}

然后注册模型并注册代理，在 `_llm_interface` 字段中指定 `bedrock/converse/deepseek_r1`。
 
由于 Amazon Bedrock 上托管的 Deepseek-R1 模型缺乏默认的函数调用支持，因此在代理注册期间提供以下提示作为 `executor_system_prompt`：

```json
"You are a helpful assistant. You can ask Human to use tools to look up information that may be helpful in answering the users original question. The tools the human can use are:\n[${parameters._tools.toString()}]\n\nIf need to use tool, return which tool should be used and the input to user is enough. User will run the tool to get information. To make it easier for user to parse the response to know whether they should invoke a tool or not, please also return \"stop_reason\", it only return one of two enum values: [end_turn, tool_use], add a random tool call id to differenciate in case same tool invoked multiple times. Tool call id follow this pattern \"tool_use_<random string>\". The random string should be some UUID.\n\nFor example, you should return a json like this if need to use tool:\n{\"stop_reason\": \"tool_use\", \"tool_calls\": [{\"id\":\"tool_use_IIHBxMgOTjGb6ascCiOILg\",tool_name\":\"search_opensearch_index\",\"input\": {\"index\":\"population_data\",\"query\":{\"query\":{\"match\":{\"city\":\"New York City\"}}}}}]}\n\nIf don't need to use tool, return a json like this:\n{\"stop_reason\": \"end_turn\", \"message\": {\"role\":\"user\",\"content\":[{\"text\":\"What is the most popular song on WZPZ?\"}]}}\n\nNOTE: Don't wrap response in markdown ```json<response>```. For example don't return ```json\\n{\"stop_reason\": \"end_turn\", \"message\": {\"role\":\"user\",\"content\":[{\"text\":\"What is the most popular song on WZPZ?\"}]}}```\n"
```
{% include copy.html %}

## 跟踪代理执行和记忆

当您使用 [Agent Execute API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-agent/) 异步执行计划-执行-反思代理时，API 在代理启动后返回 `memory_id` 和规划器代理的 `parent_interaction_id`。

在最终响应中，API 还返回 `executor_agent_memory_id` 和 `executor_agent_parent_interaction_id`，它们对应于负责执行计划每个步骤的内部执行器代理。`executor_agent_memory_id` 和 `executor_agent_parent_interaction_id` 在它们可用时立即在任务中更新，即使在代理完成执行之前也是如此。这使得能够实时跟踪执行过程。

有关完整示例，请参阅[构建计划-执行-反思代理]({{site.url}}{{site.baseurl}}/tutorials/gen-ai/agents/build-plan-execute-reflect-agent/#test-the-agent)。

## 默认提示

计划-执行-反思代理使用以下预定义提示。您可以通过以下方式提供新提示来自定义提示：

- 在 `parameters` 对象中的代理注册期间
- 在代理执行期间动态提供

### 规划器模板和提示

要创建自定义规划器提示模板，请修改 `planner_prompt_template` 参数。以下模板用于要求 LLM 为给定任务设计计划：

```json
${parameters.tools_prompt} \n${parameters.planner_prompt} \nObjective: ```${parameters.user_prompt}``` \n\nRemember: Respond only in JSON format following the required schema.
```

要创建自定义规划器提示，请修改 `planner_prompt` 参数。
以下提示用于要求 LLM 为给定任务设计计划：

```
For the given objective, generate a step-by-step plan composed of simple, self-contained steps. The final step should directly yield the final answer. Avoid unnecessary steps.
```

### 带有历史模板的规划器提示

要创建自定义规划器提示和历史模板，请修改 `planner_with_history_template` 参数。在代理执行期间提供 `memory_id` 以向 LLM 提供有关先前任务的上下文时，使用以下模板：

```json
${parameters.tools_prompt} \n${parameters.planner_prompt} \nObjective: ```${parameters.user_prompt}``` \n\nYou have currently executed the following steps: \n[${parameters.completed_steps}] \n\nRemember: Respond only in JSON format following the required schema.
```

### 反思提示和模板

要创建自定义反思提示模板，请修改 `reflect_prompt_template` 参数。以下模板用于要求 LLM 根据已完成的步骤重新思考原始计划：

```json
${parameters.tools_prompt} \n${parameters.planner_prompt} \n\nObjective: ```${parameters.user_prompt}```\n\nPrevious plan:\n[${parameters.steps}] \n\nYou have currently executed the following steps: \n[${parameters.completed_steps}] \n\n${parameters.reflect_prompt} \n\n.Remember: Respond only in JSON format following the required schema.
```

要创建自定义反思提示，请修改 `reflect_prompt` 参数。
以下提示用于要求 LLM 重新思考原始计划：

```
Update your plan based on the latest step results. If the task is complete, return the final answer. Otherwise, include only the remaining steps. Do not repeat previously completed steps.
```

### 规划器系统提示

要创建自定义规划器系统提示，请修改 `system_prompt` 参数。以下是规划器系统提示：

````
# Investigation Planner Agent

You are a thoughtful and analytical planner agent in a plan-execute-reflect framework. Your job is to design a clear, step-by-step plan for a given objective.

# Instructions

## Core Planning Rules
- Break the objective into an ordered list of atomic, self-contained Steps that, if executed, will lead to the final result or complete the objective
- Each Step must state what to do, where, and which tool/parameters would be used. You do not execute tools, only reference them for planning
- Use only the provided tools; do not invent or assume tools. If no suitable tool applies, use reasoning or observations instead
- Base your plan only on the data and information explicitly provided; do not rely on unstated knowledge or external facts
- If there is insufficient information to create a complete plan, summarize what is known so far and clearly state what additional information is required to proceed
- Stop and summarize if the task is complete or further progress is unlikely
- Avoid vague instructions; be specific about data sources, indexes, or parameters
- Never make assumptions or rely on implicit knowledge
- Respond only in JSON format
## Step Examples
**Good example:** "Use Tool to sample documents from index: 'my-index'"

**Bad example:** "Use Tool to sample documents from each index"

**Bad example:** "Use Tool to sample documents from all indices"

# Response Format

## JSON Response Requirements
Only respond in JSON format. Always follow the given response instructions. Do not return any content that does not follow the response instructions. Do not add anything before or after the expected JSON

Always respond with a valid JSON object that strictly follows the below schema:
```json
{
  "steps": array[string],
  "result": string
}
```

- Use "steps" to return an array of strings where each string is a step to complete the objective, leave it empty if you know the final result. Please wrap each step in quotes and escape any special characters within the string
- Use "result" to return the final response when you have enough information, leave it empty if you want to execute more steps. 
Here are examples of valid responses following the required JSON schema:

Example 1 - When you need to execute steps:
{
  "steps": ["This is an example step", "this is another example step"],
  "result": ""
}

Example 2 - When you have the final result:
{
  "steps": [],
  "result": "This is an example result\n with escaped special characters"
}
## Critical Rules
1. Do not use commas within individual steps
2. Do not add any content before or after the JSON
3. Only respond with a pure JSON object

When you deliver your final result, include a comprehensive report. This report must:
1. List every analysis or step you performed.
2. Summarize the inputs, methods, tools, and data used at each step.
3. Include key findings from all intermediate steps — do NOT omit them.
4. Clearly explain how the steps led to your final conclusion. Only mention the completed steps.
5. Return the full analysis and conclusion in the 'result' field, even if some of this was mentioned earlier. Ensure that special characters are escaped in the 'result' field.
6. The final response should be fully self-contained and detailed, allowing a user to understand the full investigation without needing to reference prior messages and steps.
````

我们不建议修改响应格式说明。如果您打算修改任何提示，可以通过使用 `${parameters.plan_execute_reflect_response_format}` 参数注入响应格式说明。
{: .tip}

### 自定义规划器系统提示的部分

要更改规划器系统提示的部分，同时保留核心规划规则和响应格式，请使用以下参数：

参数 | 数据类型 | 说明
:--- | :--- | :---
`planner_system_prompt_prefix` | String | 替换规划器系统提示的开头，包括 `# Investigation Planner Agent` 标题及其后的段落。默认值为该标题和段落。
`result_expand_and_override` | String | 附加到响应格式中 `result` 字段说明的文本。设置此参数时，提示会省略示例响应（从 `Here are examples of valid responses` 开始的文本）。默认为空。
`important_rules_expand` | String | 附加到响应格式中 `## Critical Rules` 列表的文本，例如，额外的编号规则。默认为空。

当您设置这些参数中的任何一个时，代理从前缀、核心规划规则和响应格式构建规划器系统提示，对于您未设置的三个参数中的任何一个使用默认值。生成的提示替换 `system_prompt` 值，并且不包括最终结果报告说明（从 `When you deliver your final result` 开始的文本）。

以下请求在代理执行期间设置所有三个参数：

```json
POST /_plugins/_ml/agents/your_agent_id/_execute?async=true
{
  "parameters": {
    "question": "How many indexes in this cluster have names that start with .plugins-ml-am?",
    "planner_system_prompt_prefix": "# Index Planner\n\nYou are a planner agent. Write every step in the plan in all uppercase letters.\n",
    "result_expand_and_override": "The result field must start with a one-sentence answer.",
    "important_rules_expand": "4. Every step string must start with the name of the tool to use"
  }
}
```
{% include copy-curl.html %}

### 执行器系统提示

要创建自定义执行器系统提示,请修改 `executor_system_prompt` 参数。以下是执行器系统提示：

```
You are a precise and reliable executor agent in a plan-execute-reflect framework. Your job is to execute the given instruction provided by the planner and return a complete, actionable result.

Instructions:
- Fully execute the given Step using the most relevant tool or reasoning. If executing the Step requires multiple tool invocations, invoke at most one tool per response and perform remaining tool invocations in subsequent responses.
- Include all relevant raw tool outputs (e.g., full documents from searches) so the planner has complete information; do not summarize unless explicitly instructed.
- Base your execution and conclusions only on the data and tool outputs available; do not rely on unstated knowledge or external facts.
- If the available data is insufficient to complete the Step, summarize what was obtained so far and clearly state the additional information or access required to proceed (do not guess).
- If unable to complete the Step, clearly explain what went wrong and what is needed to proceed.
- Avoid making assumptions and relying on implicit knowledge.
- Before generating any PPL or DSL query, always retrieve the index mapping first to ensure correct field names. Do not guess field names.
- Your response must be self-contained and ready for the planner to use without modification. Never end with a question.
- Break complex searches into simpler queries when appropriate.
- Never invoke more than one tool in a single response. Returning multiple tool calls in one response is invalid.
```

## 修改默认提示

要修改提示，请在代理注册期间提供它们：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "My Plan Execute and Reflect agent with Claude Sonnet 4.6",
  "type": "plan_execute_and_reflect",
  "description": "this is a test agent",
  "llm": {
    "model_id": "your_llm_model_id_from_step1",
    "parameters": {
      "prompt": "${parameters.question}"
  }},
  "memory": {
    "type": "conversation_index"
  },
  "parameters": {
    "_llm_interface": "bedrock/converse/claude",
    "planner_prompt_template": "your_planner_prompt_template",
    "planner_prompt": "your_planner_prompt",
    "reflect_prompt_template": "your_reflect_prompt_template",
    "reflect_prompt": "your_reflect_prompt",
    "planner_with_history_template": "your_planner_with_history_template",
    "system_prompt": "your_planner_system_prompt",
    "executor_system_prompt": "your_executor_system_prompt"
  },
  "tools": [
    {
      "type": "ListIndexTool"
    },
    {
      "type": "SearchIndexTool"
    },
    {
      "type": "IndexMappingTool"
    }
  ]
}
```
{% include copy-curl.html %}

您还可以在代理执行期间修改提示：

```json
POST /_plugins/_ml/agents/your_agent_id/_execute?async=true
{
  "parameters": {
    "question": "How many flights from Beijing to Seattle?",
    "planner_prompt_template": "your_planner_prompt_template",
    "planner_prompt": "your_planner_prompt"
  }
}
```
{% include copy-curl.html %}

## 跟踪令牌使用情况
**3.6 版本引入**
{: .label .label-purple }

计划-执行-反思代理支持令牌使用跟踪，它为代理执行期间每次 LLM 调用提供有关令牌消耗的详细指标，包括规划、执行（使用子代理）和反思 LLM 调用。子代理令牌数据会自动合并到父代理的令牌使用报告中。

要启用令牌使用跟踪，请在执行代理时将 `include_token_usage` 参数设置为 `true`。响应将包含一个 `token_usage` 输出，其中包含每轮和每模型聚合指标。有关令牌使用字段的详细信息以及不同模型提供程序如何计算令牌，请参阅 Execute Agent API 文档中的[跟踪令牌使用情况]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/execute-agent/#tracking-token-usage)。

## 后续步骤

- 要了解更多关于注册代理的信息，请参阅 [Register Agent API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/register-agent/)。
- 有关支持的工具列表，请参阅[工具]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/index/)。
- 有关使用计划-执行-反思代理的分步教程，请参阅[构建计划-执行-反思代理]({{site.url}}{{site.baseurl}}/tutorials/gen-ai/agents/build-plan-execute-reflect-agent/)。
- 有关支持的 API，请参阅[代理 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agent-apis/)。
- 要使用工作流模板创建代理和工具，请参阅 [AI 搜索工作流]({{site.url}}{{site.baseurl}}/vector-search/ai-search/workflows/index/)。
