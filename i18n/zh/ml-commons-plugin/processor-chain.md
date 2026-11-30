---
layout: default
title: 处理器链
has_children: false
nav_order: 40
---

# 处理器链
**3.3 版本引入**
{: .label .label-purple }

处理器链支持灵活的数据转换管道，可以处理输入和输出数据。将多个处理器链接在一起以创建顺序转换，其中每个处理器的输出成为下一个处理器的输入。

处理器提供了一种方法来：

- **转换数据格式**：在不同的数据结构（字符串、JSON、数组）之间转换。
- **提取特定信息**：使用 JSONPath 或正则表达式模式提取相关数据。
- **清理和过滤内容**：删除不需要的字段或应用格式化规则。
- **标准化数据**：确保不同组件之间的数据格式一致。

处理器按照它们在数组中出现的顺序执行。每个处理器接收前一个处理器的输出。
{: .note}

处理器链专门为 ML 工作流设计，与摄取和搜索管道中的处理器不同：

- [**摄取管道**]({{site.url}}{{site.baseurl}}/ingest-pipelines/)：在将文档索引到 OpenSearch 期间转换文档。
- [**搜索管道**]({{site.url}}{{site.baseurl}}/search-plugins/search-pipelines/)：在搜索操作期间转换查询和搜索结果。
- **处理器链**：在 ML Commons 工作流（代理工具、模型输入/输出）中转换数据。

处理器链为 AI/ML 用例提供专门的数据转换能力，例如清理模型响应、从 LLM 输出中提取结构化数据以及准备模型推理的输入。

## 配置

处理器可以在不同的上下文中配置：

- **工具输出**：在工具的 `parameters` 部分添加 `output_processors` 数组。
- **模型输出**：在 `_predict` 调用期间在模型的 `parameters` 部分添加 `output_processors` 数组。
- **模型输入**：在 `_predict` 调用的模型 `parameters` 部分添加 `input_processors` 数组。

有关完整示例，请参见[代理使用示例](#example-usage-with-agents)和[模型使用示例](#example-usage-with-models)。

## 支持的处理器类型

下表列出了所有支持的处理器。

处理器 | 描述
:--- | :---
[`conditional`](#conditional) | 根据条件应用不同的处理器链。
[`extract_json`](#extract_json) | 从文本字符串中提取 JSON 对象或数组。
[`for_each`](#for_each) | 遍历数组元素并对每个元素应用一系列处理器。
[`jsonpath_filter`](#jsonpath_filter) | 使用 JSONPath 表达式提取数据。
[`process_and_set`](#process_and_set) | 对输入应用一系列处理器，并将结果设置在指定的 JSONPath 位置。
[`regex_capture`](#regex_capture) | 从正则表达式匹配中捕获特定组。
[`regex_replace`](#regex_replace) | 使用正则表达式模式替换文本。
[`remove_jsonpath`](#remove_jsonpath) | 使用 JSONPath 从 JSON 对象中删除字段。
[`set_field`](#set_field) | 将字段设置为指定的静态值或从另一个字段复制值。
[`to_string`](#to_string) | 将输入转换为 JSON 字符串表示形式。

### Conditional

根据条件应用不同的处理器链。

**参数**：

- `path`（字符串，可选）：用于提取值以进行条件评估的 JSONPath 表达式。
- `routes`（数组，必需）：条件-处理器映射的数组。
- `default`（数组，可选）：如果没有条件匹配，则使用的默认处理器。

**支持的条件**：

- 精确值匹配：`"value"`
- 数值比较：`">10"`、`"<5"`、`">="`、`"<="`、`"==5"`
- 存在性检查：`"exists"`、`"null"`、`"not_exists"`
- 正则表达式匹配：`"regex:pattern"`
- 包含文本：`"contains:substring"`

**示例配置**：

```json
{
  "type": "conditional",
  "path": "$.status",
  "routes": [
    {
      "green": [
        {"type": "regex_replace", "pattern": "status", "replacement": "healthy"}
      ]
    },
    {
      "red": [
        {"type": "regex_replace", "pattern": "status", "replacement": "unhealthy"}
      ]
    }
  ],
  "default": [
    {"type": "regex_replace", "pattern": "status", "replacement": "unknown"}
  ]
}
```

**示例输入**：

```json
{"index": "test-index", "status": "green", "docs": 100}
```

**示例输出**：

```json
{"index": "test-index", "healthy": "green", "docs": 100}
```

### extract_json

从文本字符串中提取 JSON 对象或数组。

**参数**：

- `extract_type`（字符串，可选）：要提取的 JSON 类型：`"object"`、`"array"` 或 `"auto"`。默认值为 `"auto"`。
- `default`（任意类型，可选）：如果 JSON 提取失败，则使用的默认值。

**示例配置**：

```json
{
  "type": "extract_json",
  "extract_type": "object",
  "default": {}
}
```

**示例输入**：

```json
"The result is: {\"status\": \"success\", \"count\": 5} - processing complete"
```

**示例输出**：

```json
{"status": "success", "count": 5}
```

### for_each

遍历数组元素并对每个元素应用一系列处理器。适用于统一转换数组元素，例如添加缺失字段、过滤内容或规范化数据结构。

**参数**：

- `path`（字符串，必需）：指向要迭代的数组的 JSONPath 表达式。必须使用 `[*]` 表示法表示数组元素。
- `processors`（数组，必需）：要应用于每个数组元素的处理器配置列表。

**行为**：

- 每个元素使用配置的处理器链独立处理。
- 处理器链的输出替换原始元素。
- 如果路径不存在或不指向数组，则返回未更改的输入。
- 如果元素的处理失败，则保留原始元素。

**示例配置**：

```json
{
  "type": "for_each",
  "path": "$.items[*]",
  "processors": [
    {
      "type": "set_field",
      "path": "$.processed",
      "value": true
    }
  ]
}
```

**示例输入**：

```json
{
  "items": [
    {"name": "item1", "value": 10},
    {"name": "item2", "value": 20}
  ]
}
```

**示例输出**：

```json
{
  "items": [
    {"name": "item1", "value": 10, "processed": true},
    {"name": "item2", "value": 20, "processed": true}
  ]
}
```

### jsonpath_filter

使用 JSONPath 表达式提取数据。

**参数**：

- `path`（字符串，必需）：用于提取数据的 JSONPath 表达式。
- `default`（任意类型，可选）：如果找不到路径，则使用的默认值。

**示例配置**：

```json
{
  "type": "jsonpath_filter",
  "path": "$.data.items[*].name",
  "default": []
}
```

**示例输入**：

```json
{"data": {"items": [{"name": "item1"}, {"name": "item2"}]}}
```

**示例输出**：

```json
["item1", "item2"]
```

### process_and_set

对输入应用一系列处理器，并将结果设置在指定的 JSONPath 位置。

**参数**：

- `path`（字符串，必需）：指定设置处理结果位置的 JSONPath 表达式。
- `processors`（数组，必需）：要顺序应用的处理器配置列表。

**路径行为**：

- 如果路径存在，它将使用处理后的值更新。
- 如果路径不存在，处理器链会尝试创建它（适用于简单的嵌套字段）。
- 父路径必须存在才能成功创建新字段。

**示例配置**：

```json
{
  "type": "process_and_set",
  "path": "$.summary.clean_name",
  "processors": [
    {
      "type": "to_string"
    },
    {
      "type": "regex_replace",
      "pattern": "[^a-zA-Z0-9]",
      "replacement": "_"
    }
  ]
}
```

**示例输入**：

```json
{"name": "Test Index!", "status": "active"}
```

**示例输出**：

```json
{"name": "Test Index!", "status": "active", "summary": {"clean_name": "Test_Index_"}}
```

### regex_capture

从输入中的第一个正则表达式匹配中捕获特定组。如果模式不匹配，则返回未更改的输入。有关正则表达式语法详细信息，请参见 [Java 正则表达式语法](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html)。

**参数**：

- `pattern`（字符串，必需）：带有捕获组的正则表达式模式。
- `groups`（字符串或数组，可选）：要捕获的组号。可以是单个数字，如 `"1"`，或数组，如 `"[1, 2, 4]"`。默认值为 `"1"`。

**示例配置**：

```json
{
  "type": "regex_capture",
  "pattern": "(\\d+),(\\w+),(\\w+),([^,]+)",
  "groups": "[1, 4]"
}
```

**示例输入**：

```json
"1,green,open,.plugins-ml-model-group,DCJHJc7pQ6Gid02PaSeXBQ,1,0"
```

**示例输出**：

```json
["1", ".plugins-ml-model-group"]
```

### regex_replace

使用正则表达式模式替换文本。有关正则表达式语法详细信息，请参见 [Java 正则表达式语法](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html)。

**参数**：
- `pattern`（字符串，必需）：要匹配的正则表达式模式。
- `replacement`（字符串，可选）：替换文本。默认值为 `""`。
- `replace_all`（布尔值，可选）：是否替换所有匹配项还是只替换第一个。默认值为 `true`。

**示例配置**：

```json
{
  "type": "regex_replace",
  "pattern": "^.*?\n",
  "replacement": ""
}
```

**示例输入**：

```json
"row,health,status,index\n1,green,open,.plugins-ml-model\n2,red,closed,test-index"
```

**示例输出**：

```json
"1,green,open,.plugins-ml-model\n2,red,closed,test-index"
```

### remove_jsonpath

使用 JSONPath 从 JSON 对象中删除字段。

**参数**：

- `paths`（数组，必需）：标识要删除的字段的 JSONPath 表达式数组。

**示例配置**：

```json
{
  "type": "remove_jsonpath",
  "paths": ["$.sensitive_data"]
}
```

**示例输入**：

```json
{"name": "user1", "sensitive_data": "secret", "public_info": "visible"}
```

**示例输出**：

```json
{"name": "user1", "public_info": "visible"}
```

### set_field

将字段设置为指定的静态值或从另一个字段复制值。

**参数**：

- `path`（字符串，必需）：指定设置值位置的 JSONPath 表达式。
- `value`（任意类型，有条件必需）：要设置的静态值。必须提供 `value` 或 `source_path`。
- `source_path`（字符串，有条件必需）：要从中复制值的 JSONPath 表达式。必须提供 `value` 或 `source_path`。
- `default`（任意类型，可选）：当 `source_path` 不存在时的默认值。仅与 `source_path` 一起使用。

**路径行为**：

- 如果路径存在，它将使用新值更新。
- 如果路径不存在，处理器链会尝试创建它（适用于简单的嵌套字段）。
- 父路径必须存在才能成功创建新字段。

**示例配置（静态值）**：

```json
{
  "type": "set_field",
  "path": "$.metadata.processed_at",
  "value": "2024-03-15T10:30:00Z"
}
```

**示例配置（复制字段）**：

```json
{
  "type": "set_field",
  "path": "$.userId",
  "source_path": "$.user.id",
  "default": "unknown"
}
```

**示例输入**：

```json
{"user": {"id": 123}, "name": "John"}
```

**示例输出**：

```json
{"user": {"id": 123}, "name": "John", "userId": 123, "metadata": {"processed_at": "2024-03-15T10:30:00Z"}}
```

### to_string

将输入转换为 JSON 字符串表示形式。

**参数**：

- `escape_json`（布尔值，可选）：是否转义 JSON 字符。默认值为 `false`。

**示例配置**：

```json
{
  "type": "to_string",
  "escape_json": true
}
```

**示例输入**：

```json
{"name": "test", "value": 123}
```

**示例输出**：

```json
"{\"name\":\"test\",\"value\":123}"
```

## 代理使用示例

以下示例演示了如何将处理器链与代理一起使用。

### 步骤 1：注册带有输出处理器的流代理

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Index Summary Agent",
  "type": "flow",
  "description": "Agent that provides clean index summaries",
  "tools": [
    {
      "type": "ListIndexTool",
      "parameters": {
        "output_processors": [
          {
            "type": "regex_replace",
            "pattern": "^.*?\n",
            "replacement": ""
          },
          {
            "type": "regex_replace",
            "pattern": "(\\d+,\\w+,\\w+,[^,\n]+)[^\n]*",
            "replacement": "$1"
          }
        ]
      }
    }
  ]
}
```
{% include copy-curl.html %}

### 步骤 2：执行代理

使用上一步返回的 `agent_id`：

```json
POST /_plugins/_ml/agents/{agent_id}/_execute
{
  "parameters": {
    "question": "List the indices"
  }
}
```
{% include copy-curl.html %}

如果没有输出处理器，原始 `ListIndexTool` 会返回带有标题和额外列的详细 CSV 输出：

```csv
row,health,status,index,uuid,pri(number of primary shards),rep(number of replica shards),docs.count(number of available documents),docs.deleted(number of deleted documents),store.size(store size of primary and replica shards),pri.store.size(store size of primary shards)
1,green,open,.plugins-ml-model-group,DCJHJc7pQ6Gid02PaSeXBQ,1,0,1,0,12.7kb,12.7kb
2,green,open,.plugins-ml-memory-message,6qVpepfRSCi9bQF_As_t2A,1,0,7,0,53kb,53kb
3,green,open,.plugins-ml-memory-meta,LqP3QMaURNKYDZ9p8dTq3Q,1,0,2,0,44.8kb,44.8kb
```

输出处理器通过以下方式将详细的 CSV 输出转换为干净、可读的格式：

1. **`regex_replace`**：删除 CSV 标题行。
2. **`regex_replace`**：仅保留每行中的行号、健康状态、状态和索引名称。模式捕获行的前四列并匹配行的其余部分，替换 `$1` 将整行替换为捕获的列。由于 `replace_all` 默认为 `true`，因此会处理每一行。

使用输出处理器，代理为每个索引返回一行：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result": "1,green,open,.plugins-ml-model-group\n2,green,open,.plugins-ml-memory-message\n3,green,open,.plugins-ml-memory-meta\n"
        }
      ]
    }
  ]
}
```

## 模型使用示例

以下示例演示了如何在预测 API 调用期间将处理器链与模型一起使用。

### 示例：输入处理器

此示例向您展示如何使用 `input_processors` 在处理之前修改模型输入以替换文本：

```json
POST _plugins/_ml/models/{model_id}/_predict
{
  "parameters": {
    "system_prompt": "You are a helpful assistant.",
    "prompt": "Can you summarize Prince Hamlet of William Shakespeare in around 100 words?",
    "input_processors": [
      {
        "type": "regex_replace",
        "pattern": "100",
        "replacement": "20"
      }
    ]
  }
}
```
{% include copy-curl.html %}

在此示例中，`regex_replace` 处理器在将提示发送到模型之前对其进行修改，将"100 words"更改为"20 words"。

### 示例：输出处理器

此示例向您展示如何使用 `output_processors` 处理模型输出以提取和格式化 JSON 数据。在此示例中，输出处理器首先使用 JSONPath 从模型响应中提取内容。然后它们从文本响应中解析并提取 JSON 对象：

```json
POST _plugins/_ml/models/{model_id}/_predict
{
  "parameters": {
    "messages": [
      {
        "role": "system",
        "content": [
          {
            "type": "text",
            "text": "${parameters.system_prompt}"
          }
        ]
      },
      {
        "role": "user",
        "content": [
          {
            "type": "text",
            "text": "Can you convert this into a json object: user name is Bob, he likes swimming"
          }
        ]
      }
    ],
    "system_prompt": "You are a helpful assistant",
    "output_processors": [
      {
        "type": "jsonpath_filter",
        "path": "$.choices[0].message.content"
      },
      {
        "type": "extract_json",
        "extract_type": "auto"
      }
    ]
  }
}
```
{% include copy-curl.html %}

如果没有输出处理器，原始响应包含具有大量元数据和嵌套结构的完整模型输出：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "dataAsMap": {
            "id": "test-id",
            "object": "chat.completion",
            "created": 1.759580469E9,
            "model": "gpt-4o-mini-2024-07-18",
            "choices": [
              {
                "index": 0.0,
                "message": {
                  "role": "assistant",
                  "content": "Sure! Here is the information you provided converted into a JSON object:\n\n```json\n{\n  \"user\": {\n    \"name\": \"Bob\",\n    \"likes\": \"swimming\"\n  }\n}\n```",
                  "refusal": null,
                  "annotations": []
                },
                "logprobs": null,
                "finish_reason": "stop"
              }
            ],
            "usage": {
              "prompt_tokens": 33.0,
              "completion_tokens": 42.0,
              "total_tokens": 75.0,
              "prompt_tokens_details": {
                "cached_tokens": 0.0,
                "audio_tokens": 0.0
              },
              "completion_tokens_details": {
                "reasoning_tokens": 0.0,
                "audio_tokens": 0.0,
                "accepted_prediction_tokens": 0.0,
                "rejected_prediction_tokens": 0.0
              }
            },
            "service_tier": "default",
            "system_fingerprint": "test-fingerprint"
          }
        }
      ],
      "status_code": 200
    }
  ]
}
```

使用输出处理器，响应被简化为仅包含提取和解析的 JSON 数据：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "dataAsMap": {
            "user": {
              "name": "Bob",
              "likes": "swimming"
            }
          }
        }
      ],
      "status_code": 200
    }
  ]
}
```
