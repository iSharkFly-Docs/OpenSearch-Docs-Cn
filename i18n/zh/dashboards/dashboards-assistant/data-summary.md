---
layout: default
title: 数据摘要
parent: OpenSearch Assistant for OpenSearch Dashboards
nav_order: 30
has_children: false
---

# 数据摘要

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想留下反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/)上的讨论。
{: .warning}

OpenSearch Dashboards Assistant 数据摘要功能使用大型语言模型 (LLM) 帮助您为存储在 OpenSearch 索引中的数据生成摘要。此工具提供了一种从大型数据集获取洞察的高效方式，使您更容易理解和处理 OpenSearch 索引中包含的信息。

## 配置

要配置数据摘要功能，请使用以下步骤。

### 前提条件

在使用数据摘要功能之前，请按以下方式在 OpenSearch Dashboards 中启用查询增强:

1. 在顶部菜单栏上，转到**管理 > Dashboards 管理**。
1. 在左侧导航窗格中，选择**高级设置**。
1. 在设置页面上，将**启用查询增强**切换为**开启**。

### 步骤 1: 启用数据摘要功能

要启用数据摘要功能，请配置以下 `opensearch_dashboards.yml` 设置:

```yaml
queryEnhancements.queryAssist.summary.enabled: true
```
{% include copy.html %}

### 步骤 2: 创建数据摘要代理

要编排数据摘要，请创建一个数据摘要[代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/)。要创建代理，请发送 `POST /_plugins/_flow_framework/workflow?provision=true` 请求并提供代理模板作为负载:

<details markdown="block">
  <summary>
    请求
  </summary>
  {: .text-delta}

```json
POST /_plugins/_flow_framework/workflow?provision=true
{
  "name": "Query Assist Agent",
  "description": "Create a Query Assist Agent using Claude on BedRock",
  "use_case": "REGISTER_AGENT",
  "version": {
    "template": "1.0.0",
    "compatibility": ["2.13.0", "3.0.0"]
  },
  "workflows": {
    "provision": {
      "user_params": {},
      "nodes": [
        {
          "id": "create_claude_connector",
          "type": "create_connector",
          "previous_node_inputs": {},
          "user_inputs": {
            "version": "1",
            "name": "Claude Sonnet 4.6 runtime Connector",
            "protocol": "aws_sigv4",
            "description": "The connector to BedRock service for Claude model",
            "actions": [
              {
                "headers": {
                  "x-amz-content-sha256": "required",
                  "content-type": "application/json"
                },
                "method": "POST",
                "request_body": "{\"messages\":[{\"role\":\"user\",\"content\":[{\"type\":\"text\",\"text\":\"${parameters.prompt}\"}]}],\"anthropic_version\":\"${parameters.anthropic_version}\",\"max_tokens\":${parameters.max_tokens},\"temperature\":${parameters.temperature}}",
                "action_type": "predict",
                "url": "https://bedrock-runtime.us-west-2.amazonaws.com/model/us.anthropic.claude-sonnet-4-6/invoke"
              }
            ],
            "credential": {
                "access_key": "<YOUR_ACCESS_KEY>",
                "secret_key": "<YOUR_SECRET_KEY>",
                "session_token": "<YOUR_SESSION_TOKEN>"
            },
            "parameters": {
              "region": "us-west-2",
              "endpoint": "bedrock-runtime.us-west-2.amazonaws.com",
              "content_type": "application/json",
              "auth": "Sig_V4",
              "max_tokens": "8000",
              "service_name": "bedrock",
              "temperature": "0.0001",
              "response_filter": "$.content[0].text",
              "anthropic_version": "bedrock-2023-05-31"
            }
          }
        },
        {
          "id": "register_claude_model",
          "type": "register_remote_model",
          "previous_node_inputs": {
            "create_claude_connector": "connector_id"
          },
          "user_inputs": {
            "description": "Claude model",
            "deploy": true,
            "name": "claude-sonnet-4-6"
          }
        },
        {
          "id": "create_query_assist_data_summary_ml_model_tool",
          "type": "create_tool",
          "previous_node_inputs": {
            "register_claude_model": "model_id"
          },
          "user_inputs": {
            "parameters": {
              "prompt": "You are an assistant that helps to summarize the data and provide data insights.\nThe data are queried from OpenSearch index through user's question which was translated into PPL query.\nHere is a sample PPL query: `source=<index> | where <field> = <value>`.\nNow you are given ${parameters.sample_count} sample data out of ${parameters.total_count} total data.\nThe user's question is `${parameters.question}`, the translated PPL query is `${parameters.ppl}` and sample data are:\n```\n${parameters.sample_data}\n```\nCould you help provide a summary of the sample data and provide some useful insights with precise wording and in plain text format, do not use markdown format.\nYou don't need to echo my requirements in response."
            },
            "name": "MLModelTool",
            "type": "MLModelTool"
          }
        },
        {
          "id": "create_query_assist_data_summary_agent",
          "type": "register_agent",
          "previous_node_inputs": {
            "create_query_assist_data_summary_ml_model_tool": "tools"
          },
          "user_inputs": {
            "parameters": {},
            "type": "flow",
            "name": "Query Assist Data Summary Agent",
            "description": "this is an query assist data summary agent"
          }
        }
      ]
    }
  }
}
```
{% include copy-curl.html %}

</details>

有关示例代理模板，请参阅 [Flow Framework 示例模板](https://github.com/opensearch-project/flow-framework/tree/2.x/sample-templates)。记下代理 ID；您将在以下步骤中使用它。

### 步骤 3: 创建根代理

接下来，为上一步创建的数据摘要代理创建[根代理]({{site.url}}{{site.baseurl}}/vector-search/ai-search/workflows/workflow-tutorial/#root_agent):

```json
POST /.plugins-ml-config/_doc/os_data2summary
{
  "type": "os_root_agent",
  "configuration": {
    "agent_id": "<DATA_SUMMARY_AGENT_ID>"
  }
}
```
{% include copy-curl.html %}

此示例演示了系统索引。在启用安全的域中，只有超级管理员有权执行此代码。有关进行超级管理员调用的信息，请参阅[系统索引]({{site.url}}{{site.baseurl}}/security/configuration/system-indices/)。有关访问权限，请联系您的系统管理员。
{: .warning}

### 步骤 4: 测试代理

您可以通过使用示例负载调用代理来验证数据摘要代理是否创建成功:

```json
POST /_plugins/_ml/agents/{DATA_SUMMARY_AGENT_ID}/_execute
{
  "parameters": {
	"sample_data":"'[{\"_index\":\"90943e30-9a47-11e8-b64d-95841ca0b247\",\"_source\":{\"referer\":\"http://twitter.com/success/gemini-9a\",\"request\":\"/beats/metricbeat/metricbeat-6.3.2-amd64.deb\",\"agent\":\"Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1; .NET CLR 1.1.4322)\",\"extension\":\"deb\",\"memory\":null,\"ip\":\"239.67.210.53\",\"index\":\"opensearch_dashboards_sample_data_logs\",\"message\":\"239.67.210.53 - - [2018-08-30T15:29:01.686Z] \\\"GET /beats/metricbeat/metricbeat-6.3.2-amd64.deb HTTP/1.1\\\" 404 2633 \\\"-\\\" \\\"Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1; .NET CLR 1.1.4322)\\\"\",\"url\":\"https://artifacts.opensearch.org/downloads/beats/metricbeat/metricbeat-6.3.2-amd64.deb\",\"tags\":\"success\",\"geo\":{\"srcdest\":\"CN:PL\",\"src\":\"CN\",\"coordinates\":{\"lat\":44.91167028,\"lon\":-108.4455092},\"dest\":\"PL\"},\"utc_time\":\"2024-09-05 15:29:01.686\",\"bytes\":2633,\"machine\":{\"os\":\"win xp\",\"ram\":21474836480},\"response\":\"404\",\"clientip\":\"239.67.210.53\",\"host\":\"artifacts.opensearch.org\",\"event\":{\"dataset\":\"sample_web_logs\"},\"phpmemory\":null,\"timestamp\":\"2024-09-05 15:29:01.686\"}}]'",
		"sample_count":1,
		"total_count":383,
		"question":"Are there any errors in my logs?",
		"ppl":"source=opensearch_dashboards_sample_data_logs| where QUERY_STRING(['response'], '4* OR 5*')"}
}
```
{% include copy-curl.html %}

## 生成数据摘要

您可以通过调用 `/api/assistant/data2summary` API 端点来生成数据摘要。`sample_count`、`total_count`、`question` 和 `ppl` 参数是可选的:

```json
POST /api/assistant/data2summary
{
	"sample_data":"'[{\"_index\":\"90943e30-9a47-11e8-b64d-95841ca0b247\",\"_source\":{\"referer\":\"http://twitter.com/success/gemini-9a\",\"request\":\"/beats/metricbeat/metricbeat-6.3.2-amd64.deb\",\"agent\":\"Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1; .NET CLR 1.1.4322)\",\"extension\":\"deb\",\"memory\":null,\"ip\":\"239.67.210.53\",\"index\":\"opensearch_dashboards_sample_data_logs\",\"message\":\"239.67.210.53 - - [2018-08-30T15:29:01.686Z] \\\"GET /beats/metricbeat/metricbeat-6.3.2-amd64.deb HTTP/1.1\\\" 404 2633 \\\"-\\\" \\\"Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1; .NET CLR 1.1.4322)\\\"\",\"url\":\"https://artifacts.opensearch.org/downloads/beats/metricbeat/metricbeat-6.3.2-amd64.deb\",\"tags\":\"success\",\"geo\":{\"srcdest\":\"CN:PL\",\"src\":\"CN\",\"coordinates\":{\"lat\":44.91167028,\"lon\":-108.4455092},\"dest\":\"PL\"},\"utc_time\":\"2024-09-05 15:29:01.686\",\"bytes\":2633,\"machine\":{\"os\":\"win xp\",\"ram\":21474836480},\"response\":\"404\",\"clientip\":\"239.67.210.53\",\"host\":\"artifacts.opensearch.org\",\"event\":{\"dataset\":\"sample_web_logs\"},\"phpmemory\":null,\"timestamp\":\"2024-09-05 15:29:01.686\"}}]'",
    "sample_count":1,
    "total_count":383,
    "question":"Are there any errors in my logs?",
    "ppl":"source=opensearch_dashboards_sample_data_logs| where QUERY_STRING(['response'], '4* OR 5*')"
}
```
{% include copy-curl.html %}

下表描述了 Assistant 数据摘要 API 参数。

参数 | 必需/可选 | 描述
:--- | :--- | :---
`sample_data` | 必需 | 由指定查询返回的数据样本，用作摘要的输入。
`question` | 可选 | 用户关于数据的自然语言问题，用于指导摘要生成。
`ppl` | 可选 | 用于检索数据的管道处理语言 (PPL) 查询；在查询辅助中，这是由 LLM 使用用户的自然语言问题生成的。
`sample_count` | 可选 | 包含在 sample_data 中的条目数。
`total_count` | 可选 | 完整查询结果集中的条目总数。

## 在 OpenSearch Dashboards 中查看数据摘要

要在 OpenSearch Dashboards 中查看警报洞察，请使用以下步骤:

1. 在顶部菜单栏上，转到 **OpenSearch Dashboards > 发现**。

1. 从查询语言下拉列表中，选择 **PPL**。您将在查询文本后看到生成的数据摘要，如下图所示。

    ![数据摘要]({{site.url}}{{site.baseurl}}/images/dashboards-assistant/data-summary.png)
