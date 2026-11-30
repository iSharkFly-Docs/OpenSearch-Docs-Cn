---
layout: default
title: 判断
nav_order: 8
parent: 搜索相关性工作台
grand_parent: 优化搜索质量
has_children: false
---

# 判断

判断是在特定查询上下文中分配给特定文档的相关性评分。多个判断被组合成判断列表。
通常，判断分为两种类型---隐式和显式：

- 隐式判断是从用户行为中派生的评分（例如，用户搜索后看到并选择了什么？）。
- 传统上由人类产生显式判断，但大型语言模型（LLM）越来越多地用于此任务。

搜索相关性工作台（SRW）支持所有类型的判断：

- 使用 LLM 作为自动评判员（称为 LLM-as-a-Judge 的方法），通过使用提示评估搜索结果来生成判断。
- 基于符合用户行为洞察（UBI）模式规范的数据生成隐式判断。
- 导入在 SRW 外部使用流程收集的判断。

## 使用 LLM-as-a-Judge

当您没有人工标注员可用时，或者您需要将判断数量扩展到超出人类能力范围时，可以在 SRW 中使用 LLM 生成显式判断。

有关分步说明，请参阅[使用 LLM-as-a-Judge 进行搜索相关性评估]({{site.url}}{{site.baseurl}}/tutorials/llm-as-a-judge-tutorial/)。

### 先决条件

要使用 LLM-as-a-Judge，请配置以下组件：

- 用于生成判断的 LLM 连接器。有关更多信息，请参阅[连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)。
- 查询集：与 `size` 参数一起，查询集定义了生成判断的范围。对于每个查询，从指定索引检索前 k 个文档，其中 k 由 `size` 参数定义。
- 搜索配置：搜索配置定义如何检索文档以用于查询-文档对。

AI 辅助判断流程包括以下步骤：

- 对于每个查询，使用定义的搜索配置（包括索引信息）检索前 k 个文档。查询和结果列表中的每个文档创建一个查询-文档对。
- 然后使用预定义提示调用 LLM，为每个查询-文档对生成判断。
- 所有生成的判断都存储在判断列表中。

要创建判断列表，请提供 LLM 的模型 ID、可用的查询集和已创建的搜索配置。

以下示例使用通用提示模板，评分范围为 0.0 到 1.0。为了减少发送到 LLM 的数据量（从而降低成本），请使用 `contextFields` 参数指定每个结果中要包含的字段：

```json
PUT _plugins/_search_relevance/judgments
{
    "name":"AI-assisted judgment list",
    "description": "Uses gpt-4o-mini to evaluate product search results",
    "type":"LLM_JUDGMENT",
    "modelId":"N8AE1osB0jLkkocYjz7D",
    "querySetId":"5f0115ad-94b9-403a-912f-3e762870ccf6",
    "searchConfigurationList":["2f90d4fd-bd5e-450f-95bb-eabe4a740bd1"],
    "size":5,
    "contextFields": ["title", "description", "category"],
    "llmJudgmentRatingType": "SCORE0_1",
    "promptTemplate": "Rate the relevance of these search results {% raw %}{{hits}}{% endraw %} for the query '{% raw %}{{queryText}}{% endraw %}' on a scale of 0-1, where 0 is completely irrelevant and 1 is perfectly relevant. Consider the product title, description, and category."
}
```
{% include copy-curl.html %}

### 请求正文字段

下表列出了创建基于 LLM 的判断的参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `name` | 字符串 | 判断列表的名称。 |
| `description` | 字符串 | 可选。判断列表的描述。 |
| `type` | 字符串 | 设置为 `LLM_JUDGMENT`。 |
| `modelId` | 字符串 | 用于生成判断的已部署机器学习（ML）模型的 ID。必须是连接到外部 LLM 服务的远程模型。 |
| `querySetId` | 字符串 | 包含要评估的查询的查询集 ID。 |
| `searchConfigurationList` | 字符串数组 | 用于检索要评估的文档的搜索配置 ID 列表。 |
| `size` | 整数 | 每个查询要检索和评估的顶部文档数。默认为 `10`。 |
| `tokenLimit` | 整数 | 单个请求中发送到 LLM 的最大令牌数。当总内容超过此限制时，用于批量处理文档。默认为 `4,000`。 |
| `contextFields` | 字符串数组 | 可选。指定向 LLM 发送内容时要包含的文档字段。如果未指定，则发送整个文档源。使用此参数可降低成本并使 LLM 专注于相关字段。 |
| `ignoreFailure` | 布尔值 | 如果 LLM 无法为某些文档生成判断，是否继续处理其他文档。默认为 `false`。 |
| `llmJudgmentRatingType` | 字符串 | 要使用的评分量表类型。有效值为 `SCORE0_1`（0--1 数字量表）和 `RELEVANT_IRRELEVANT`（二元相关/不相关）。对于 NDCG 等分级相关性指标使用 `SCORE0_1`。对于精确率和召回率等二元指标使用 `RELEVANT_IRRELEVANT`。 |
| `promptTemplate` | 字符串 | 可选。LLM 的自定义提示模板。支持 {% raw %}`{{queryText}}`{% endraw %} 和 {% raw %}`{{hits}}`{% endraw %} 占位符。如果未提供，则使用默认模板。 |
| `existingJudgments` | 字符串数组 | 可选。最多 5 个现有判断 ID 的列表，其评分将被重用。对于每个查询-文档对，SRW 按顺序检查这些判断，使用找到的第一个匹配项的评分。只有在这些判断中没有现有评分的对才会发送到 LLM 进行评估。 |
| `overwriteCache` | 布尔值 | 可选。已弃用。接受但被忽略。全局判断缓存已移除。 |

### 重试失败的判断请求

生成判断会为每个查询-文档对发送一个 LLM 请求。在大规模时偶尔失败是预期的：例如，提供商可能会限制请求或请求可能超时。要自动重试这些请求，请使用连接器的 `client_config` 设置（`max_retry_times`、`retry_backoff_policy` 和相关选项）在用于判断的连接器上配置重试。有关更多信息，请参阅 [client_config 对象]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/create-connector/#the-client_config-object)。

### 重试失败的文档

本节仅适用于 `LLM_JUDGMENT` 列表。

即使某些文档没有收到评分（例如因为 LLM 提供商限制或超时了这些请求），判断列表也可以以 `COMPLETED` 状态完成。未评分的文档出现在每个查询的 `failures` 数组中，运行的总体计数出现在判断列表的 `metadata` 字段中，如[查看判断列表](#查看判断列表)所示。您可以通过向 `_retry` 端点发送带有判断列表 ID 的 `POST` 请求来仅重试失败的文档，而不是重新生成整个判断列表。

#### 端点

```json
POST _plugins/_search_relevance/judgments/{judgment_list_id}/_retry
```

#### 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `judgment_list_id` | 字符串 | 要重试其失败文档的判断列表 ID。 |

#### 示例请求

```json
POST _plugins/_search_relevance/judgments/b54f791a-3b02-49cb-a06c-46ab650b2ade/_retry
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "judgment_id": "b54f791a-3b02-49cb-a06c-46ab650b2ade",
  "status": "RETRYING",
  "message": "Retrying failed documents"
}
```

重试异步运行，仅为之前失败的文档生成新评分；已成功的评分保持不变。响应立即返回，`status` 为 `RETRYING`。要跟踪进度，请检索判断列表并检查其 `status`，如[查看判断列表](#查看判断列表)所述。如果单个文档仍然无法获得评分（例如，因为 LLM 提供商仍在限制请求），判断列表的 `status` 将返回 `COMPLETED`---检查 `failures` 数组和 `metadata` 字段以查看哪些文档仍未评分。如果重试过程本身失败（例如，由于内部错误），判断列表的 `status` 将变为 `ERROR`。

#### 状态值

下表列出了判断列表可能的 `status` 值。

| 状态 | 描述 |
| :--- | :--- |
| `PROCESSING` | 判断列表正在生成中。 |
| `COMPLETED` | 生成（或重试）已完成。某些文档可能仍未评分：检查 `failures` 数组和 `metadata` 字段以验证文档评分。 |
| `RETRYING` | 正在重试之前失败的文档。 |
| `ERROR` | 重试过程本身在内部失败。这与单个文档无法获得评分不同，后者仍会导致 `COMPLETED` 状态。 |

### 自定义提示模板

您可以自定义提示模板以关注相关性的特定方面：

```json
PUT /_plugins/_search_relevance/judgments
{
  "name": "Custom Prompt Judgment",
  "type": "LLM_JUDGMENT",
  "modelId": "MODEL_ID_HERE",
  "querySetId": "QUERY_SET_ID_HERE",
  "searchConfigurationList": ["SEARCH_CONFIGURATION_ID_HERE"],
  "promptTemplate": "As an e-commerce search expert, evaluate how well these products {% raw %}{{hits}}{% endraw %} match the user's search for '{% raw %}{{queryText}}{% endraw %}'. Consider product relevance, brand reputation, and price competitiveness. Rate each result from 0-1.",
  "llmJudgmentRatingType": "SCORE0_1"
}
```
{% include copy-curl.html %}

### 二元相关性判断

对于更简单的相关性评估，您可以使用二元（相关/不相关）判断：

```json
PUT /_plugins/_search_relevance/judgments
{
  "name": "Binary LLM Judgment",
  "type": "LLM_JUDGMENT",
  "modelId": "MODEL_ID_HERE",
  "querySetId": "QUERY_SET_ID_HERE",
  "searchConfigurationList": ["SEARCH_CONFIGURATION_ID_HERE"],
  "llmJudgmentRatingType": "RELEVANT_IRRELEVANT",
  "promptTemplate": "Determine if these search results {% raw %}{{hits}}{% endraw %} are relevant or irrelevant for the query '{% raw %}{{queryText}}{% endraw %}'. Consider exact matches and semantic relevance."
}
```
{% include copy-curl.html %}

### 使用不同的 LLM 提供商

LLM-as-a-Judge 可与您可以使用 [ML Commons 连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)连接的任何 LLM 提供商配合使用。蓝图可用于 OpenAI、Azure OpenAI、DeepSeek、Ollama、Google Gemini 和 Amazon Bedrock。有关更多信息，请参阅 [OpenSearch 提供的连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/supported-connectors/#llm-judgment-blueprints-for-search-relevance-workbench)。

#### Amazon Bedrock 示例

以下示例为 Amazon Bedrock 上的 Anthropic Claude 模型创建连接器：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "Amazon Bedrock Anthropic Claude",
    "description": "Anthropic Claude via Bedrock for SRW LLM judgments",
    "version": 1,
    "protocol": "aws_sigv4",
    "credential": {
        "access_key": "<YOUR AWS ACCESS KEY>",
        "secret_key": "<YOUR AWS SECRET KEY>"
    },
    "parameters": {
        "region": "<YOUR AWS REGION>",  // 示例：us-east-1
        "service_name": "bedrock",
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 8000,
        "model": "<INFERENCE_PROFILE_ID>"  // 示例：us.anthropic.claude-haiku-4-5-20251001-v1:0
    },
    "client_config": {
        "max_retry_times": 3,
        "retry_backoff_policy": "exponential_full_jitter"
    },
    "actions": [
        {
            "action_type": "predict",
            "method": "POST",
            "headers": {
                "content-type": "application/json"
            },
            "url": "https://bedrock-runtime.${parameters.region}.amazonaws.com/model/${parameters.model}/invoke",
            "request_body": "{\"anthropic_version\":\"${parameters.anthropic_version}\",\"max_tokens\":${parameters.max_tokens},\"system\":\"${parameters.system_prompt}\",\"messages\":[{\"role\":\"user\",\"content\":[{\"type\":\"text\",\"text\":\"${parameters.user_prompt}\"}]}]}",
            "post_process_function": "def text = params.content[0].text; return '{\"name\":\"response\",\"dataAsMap\":{\"response\":\"' + escape(text) + '\"}}'"
        }
    ]
}
```
{% include copy-curl.html %}

## 隐式判断

隐式判断是从过去的用户交互中派生的。SRW 支持点击超过预期点击（COEC）点击模型，该模型使用*展示*和*点击*信号来计算判断。

输入数据必须遵循 [UBI 索引模式]({{site.url}}{{site.baseurl}}/search-plugins/ubi/schemas/)。COEC 使用 `ubi_events` 索引中 `action_name` 为 `impression` 或 `click` 的每个事件。使用 `ubiEventsIndex` 参数从不同名称的索引中读取。

COEC 通过将点击总数除以在该排名处观察到的展示总数来计算每个排名的预期点击率（CTR），基于 `ubi_events` 中的所有事件。这个比率代表该位置的预期 CTR。

对于查询后显示在命中列表中的每个文档，该排名的平均 CTR 作为查询-文档对的预期值。COEC 计算查询-文档对的实际 CTR，并将其除以此预期的基于排名的 CTR。因此，CTR 高于该排名平均值的查询-文档对的判断值大于 1。相反，如果 CTR 低于平均值，则判断值低于 1。

根据跟踪实现，可以在 `ubi_events` 索引中记录单个查询的多次点击。因此，平均 CTR 有时可能超过 1（或 100%）。
{: .note}

对于出现在不同位置的查询-文档观察，假定所有展示和点击都发生在最低（最佳）位置。这种聚合方法使最终判断偏向较低值，反映了排名较高的结果通常获得较高 CTR 的常见趋势。
{: .note}

### 示例请求

以下示例使用 COEC 点击模型创建隐式判断列表：

```json
PUT _plugins/_search_relevance/judgments
{
  "name": "Implicit Judgments",
  "clickModel": "coec",
  "type": "UBI_JUDGMENT",
  "maxRank": 20
}
```
{% include copy-curl.html %}

### 请求正文字段

下表列出了创建隐式判断的参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `name` | 字符串 | 判断列表的名称。 |
| `clickModel` | 字符串 | 用于计算隐式判断的模型。仅支持 `coec`（点击超过预期点击）。 |
| `type` | 字符串 | 设置为 `UBI_JUDGMENT`。 |
| `maxRank` | 整数 | 在判断计算中包含事件时要考虑的最大排名。 |
| `startDate` | 日期 | 一个可选的起始日期，从该日期开始考虑用于隐式判断生成的行为数据事件。格式为 `yyyy-MM-dd`。 |
| `endDate` | 日期 | 一个可选的结束日期，直到该日期考虑用于隐式判断生成的行为数据事件。格式为 `yyyy-MM-dd`。 |
| `ubiEventsIndex` | 字符串 | 包含要分析的 UBI 事件的索引的可选名称。默认为 `ubi_events`。当您的 UBI 事件存储在具有不同名称的索引中时，请指定此参数。 |

## 导入判断

您可能已经有用于生成判断的外部流程。无论判断类型或生成方式如何，您都可以将它们导入 SRW。

### 示例请求

以下示例为两个查询导入一组判断：

```json
PUT _plugins/_search_relevance/judgments
{
  "name": "Imported Judgments",
  "description": "Judgments generated outside SRW",
  "type": "IMPORT_JUDGMENT",
  "judgmentRatings": [
    {
      "query": "red dress",
        "ratings": [
          {
                    "docId": "B077ZJXCTS",
                    "rating": "3.000"
          },
          {
                    "docId": "B071S6LTJJ",
                    "rating": "2.000"
          },
          {
                    "docId": "B01IDSPDJI",
                    "rating": "2.000"
          },
          {
                    "docId": "B07QRCGL3G",
                    "rating": "0.000"
          },
          {
                    "docId": "B074V6Q1DR",
                    "rating": "1.000"
          }
        ]
      },
      {
        "query": "blue jeans",
        "ratings": [
          {
                    "docId": "B07L9V4Y98",
                    "rating": "0.000"
          },
          {
                    "docId": "B01N0DSRJC",
                    "rating": "1.000"
          },
          {
                    "docId": "B001CRAWCQ",
                    "rating": "1.000"
          },
          {
                    "docId": "B075DGJZRM",
                    "rating": "2.000"
          },
          {
                    "docId": "B009ZD297U",
                    "rating": "2.000"
          }
        ]
      }
  ]
}
```
{% include copy-curl.html %}

### 请求正文字段

下表列出了导入判断的参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `name` | 字符串 | 判断列表的名称。 |
| `description` | 字符串 | 判断列表的可选描述。 |
| `type` | 字符串 | 设置为 `IMPORT_JUDGMENT`。 |
| `judgmentRatings` | 数组 | 包含判断的 JSON 对象列表。判断按查询分组，每个包含一个嵌套映射，其中文档 ID（`docId`）作为键，其浮点评分作为值。 |

## 管理判断列表

您可以使用以下 API 检索或删除判断列表。

### 查看判断列表

通过 ID 检索判断列表。

#### 端点

```json
GET _plugins/_search_relevance/judgments/{judgment_list_id}
```

#### 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `judgment_list_id` | 字符串 | 要检索的判断列表的 ID。 |

#### 示例请求

```json
GET _plugins/_search_relevance/judgments/b54f791a-3b02-49cb-a06c-46ab650b2ade
```
{% include copy-curl.html %}

#### 示例响应

<details open markdown="block">
  <summary>
    响应
  </summary>

```json
{
  "took": 36,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": [
      {
        "_index": "search-relevance-judgment",
        "_id": "b54f791a-3b02-49cb-a06c-46ab650b2ade",
        "_score": 1,
        "_source": {
          "id": "b54f791a-3b02-49cb-a06c-46ab650b2ade",
          "timestamp": "2025-06-11T06:07:23.766Z",
          "name": "LLM Judgments",
          "status": "COMPLETED",
          "type": "LLM_JUDGMENT",
          "metadata": {
            "totalQueries": 2,
            "successfulQueries": 1,
            "failedQueries": 1,
            "lastFailureReason": "Rate limit exceeded"
          },
          "judgmentRatings": [
            {
              "query": "red dress",
              "ratings": [
                {
                  "rating": "3.000",
                  "docId": "B077ZJXCTS"
                },
                {
                  "rating": "2.000",
                  "docId": "B071S6LTJJ"
                },
                {
                  "rating": "0.000",
                  "docId": "B07QRCGL3G"
                },
                {
                  "rating": "1.000",
                  "docId": "B074V6Q1DR"
                }
              ],
              "failures": [
                {
                  "docId": "B01IDSPDJI"
                }
              ]
            },
            {
              "query": "blue jeans",
              "ratings": [
                {
                  "rating": "0.000",
                  "docId": "B07L9V4Y98"
                },
                {
                  "rating": "1.000",
                  "docId": "B01N0DSRJC"
                },
                {
                  "rating": "1.000",
                  "docId": "B001CRAWCQ"
                },
                {
                  "rating": "2.000",
                  "docId": "B075DGJZRM"
                },
                {
                  "rating": "2.000",
                  "docId": "B009ZD297U"
                }
              ]
            }
          ]
        }
      }
    ]
  }
}
```

</details>

未评分的文档出现在每个查询的 `failures` 数组中。运行的总体计数出现在判断列表的 `metadata` 字段中。要仅重试 `LLM_JUDGMENT` 列表中失败的文档，请参阅[重试失败的文档](#重试失败的文档)。

### 删除判断列表

通过 ID 删除判断列表。

#### 端点

```json
DELETE _plugins/_search_relevance/judgments/{judgment_list_id}
```

#### 示例请求

```json
DELETE _plugins/_search_relevance/judgments/b54f791a-3b02-49cb-a06c-46ab650b2ade
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "_index": "search-relevance-judgment",
  "_id": "b54f791a-3b02-49cb-a06c-46ab650b2ade",
  "_version": 3,
  "result": "deleted",
  "forced_refresh": true,
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 156,
  "_primary_term": 1
}
```

### 搜索判断列表

使用查询领域特定语言（DSL）搜索判断列表。响应默认排除 `judgmentRatings.ratings`；要包含它，请在查询中指定 `_source` 字段。

#### 端点

```json
GET _plugins/_search_relevance/judgments/_search
POST _plugins/_search_relevance/judgments/_search
```

#### 示例请求

以下示例搜索包含确切查询 `red dress` 的判断列表：

```json
GET _plugins/_search_relevance/judgments/_search
{
  "query": {
    "nested": {
      "path": "judgmentRatings",
      "query": {
        "match_phrase": {
          "judgmentRatings.query": "red dress"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "took": 29,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 4.5558767,
    "hits": [
      {
        "_index": "search-relevance-judgment",
        "_id": "505d00cf-2fce-422b-bb97-2e3a95ce9446",
        "_score": 4.5558767,
        "_source": {
          "metadata": {},
          "name": "Imported Judgments",
          "judgmentRatings": [
            {
              "query": "red dress"
            },
            {
              "query": "blue jeans"
            }
          ],
          "id": "505d00cf-2fce-422b-bb97-2e3a95ce9446",
          "type": "IMPORT_JUDGMENT",
          "timestamp": "2026-01-28T18:16:44.218Z",
          "status": "COMPLETED"
        }
      }
    ]
  }
}
```

## 相关文档

- [使用 LLM-as-a-Judge 进行搜索相关性评估]({{site.url}}{{site.baseurl}}/tutorials/llm-as-a-judge-tutorial/)
