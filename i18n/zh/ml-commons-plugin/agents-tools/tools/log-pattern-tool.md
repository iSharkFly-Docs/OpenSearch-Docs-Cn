---
layout: default
title: 日志模式工具
has_children: false
has_toc: false
nav_order: 37
parent: 工具
grand_parent: 代理和工具
---

<!-- vale off -->
# 日志模式工具
**2.19 版本引入**
{: .label .label-purple }
<!-- vale on -->

`LogPatternTool` 分析使用[查询领域特定语言（DSL）]({{site.url}}{{site.baseurl}}/query-dsl/)或[管道处理语言（PPL）]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index/)查询检索的日志数据，以提取和识别日志消息中重复出现的结构模式。在根据共享模板对相似日志进行分组后，它会返回最常见的模式。每个模式包括代表性的示例日志以及数据集中与该模式匹配的日志条目总数。

OpenSearch 根据请求中存在的 `input` 或 `ppl` 参数来确定您使用的是 DSL 还是 PPL 查询：

- 如果存在 `input` 参数（DSL 查询 JSON 作为字符串），工具将请求解释为 DSL 查询。

- 如果存在 `ppl` 参数且不存在 `input`，工具将请求解释为 PPL 查询。

- 如果两者都提供，工具将优先使用 DSL 查询。

为避免歧义，在运行代理时，请求中仅提供两者之一——`input` 用于 DSL，`ppl` 用于 PPL。

## 步骤 1：注册将运行 LogPatternTool 的流式代理

流式代理按顺序运行一系列工具，返回最后一个工具的输出。要创建流式代理，请发送以下注册代理请求：

```json
POST /_plugins/_ml/agents/_register
{
  "name": "Test_Agent_For_Log_Pattern_Tool",
  "type": "flow",
  "description": "this is a test agent for the LogPatternTool",
  "tools": [
      {
      "type": "LogPatternTool",
      "parameters": {
        "sample_log_size": 1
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
  "agent_id": "OQutgJYBAc35E4_KvI1q"
}
```

## 步骤 2：运行代理

以下示例搜索 OpenSearch Dashboards 示例 Web 日志。要添加示例 Web 日志，请参阅[添加示例数据]({{site.url}}{{site.baseurl}}/dashboards/getting-started/data-setup/#add-sample-data)。该查询不按时间过滤，因此无论何时添加示例数据，它都会返回示例响应中显示的模式。要在您自己的日志上运行示例，请更改 `index` 和查询。

通过发送以下请求运行代理：

```json
POST /_plugins/_ml/agents/OQutgJYBAc35E4_KvI1q/_execute
{
  "parameters": {
    "input": "{\"query\":{\"bool\":{\"filter\":[{\"range\":{\"bytes\":{\"from\":10,\"to\":null,\"include_lower\":true,\"include_upper\":true,\"boost\":1}}}],\"adjust_pure_negative\":true,\"boost\":1}}}",
    "index": "opensearch_dashboards_sample_data_logs"
  }
}
```
{% include copy-curl.html %}

OpenSearch 返回一个 JSON 响应，其中包含在您的数据中找到的最常见日志模式，最多达到指定的限制。每个识别的模式都表示为一个 JSON 对象，具有三个关键组件：模式模板、一组与模式匹配的代表性示例日志以及一个计数，指示该模式在数据集中出现的频率。结构遵循格式 `{"pattern": "...", "sample logs": [...], "total count": N}`，如以下示例响应所示：

```json
{
  "inference_results": [
    {
      "output": [
        {
          "name": "response",
          "result":"""[{"pattern":"<*IP*> - - [<*DATETIME*>] "GET <*> HTTP/<*><*>\" 200 <*> \"-\" \"Mozilla/<*><*> (<*>; Linux <*>_<*>; rv:<*><*><*>) Gecko/<*> Firefox/<*><*><*>\"","sample logs":["223.87.60.27 - - [2018-07-22T00:39:02.912Z] \"GET /opensearch/opensearch-1.0.0.deb_1 HTTP/1.1\" 200 6219 \"-\" \"Mozilla/5.0 (X11; Linux x86_64; rv:6.0a1) Gecko/20110421 Firefox/6.0a1\""],"total count":367},{"pattern":"<*IP*> - - [<*DATETIME*>] \"GET <*> HTTP/<*><*>\" 200 <*> \"-\" \"Mozilla/<*><*> (<*>; Linux <*>) AppleWebKit/<*><*> (KHTML like Gecko) Chrome<*IP*> Safari/<*><*>\"","sample logs":["216.9.22.134 - - [2018-07-22T05:27:11.939Z] \"GET /beats/metricbeat_1 HTTP/1.1\" 200 3629 \"-\" \"Mozilla/5.0 (X11; Linux i686) AppleWebKit/534.24 (KHTML, like Gecko) Chrome/11.0.696.50 Safari/534.24\""],"total count":311},{"pattern":"<*IP*> - - [<*DATETIME*>] \"GET <*> HTTP/<*><*>\" 200 <*> \"-\" \"Mozilla/<*><*> (compatible; MSIE 6<*>; Windows NT 5<*>; <*>; .NET CLR 1<*><*>)\"","sample logs":["99.74.118.237 - - [2018-07-22T03:34:43.399Z] \"GET /beats/metricbeat/metricbeat-6.3.2-amd64.deb_1 HTTP/1.1\" 200 14113 \"-\" \"Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1; .NET CLR 1.1.4322)\""],"total count":269}]"""
        }
      ]
    }
  ]
}
```

## 注册参数

下表列出了代理注册时可用的工具参数。

| 参数 | 类型 | 必需/可选 | 描述 |
|:-----------------|:---------|:-------------------------------------------------|:------------|
| `index` | 字符串 | DSL 查询必需 | 要搜索以进行模式分析的索引。 |
| `input` | 字符串 | DSL 查询必需 | DSL 查询 JSON 作为字符串。如果同时提供 `input` 和 `ppl`，则使用 `input`（DSL）。 |
| `ppl` | 字符串 | PPL 查询必需 | PPL 查询字符串。如果也提供了 `input`，则忽略。 |
| `source_field` | 字符串 | 可选 | 要在结果中返回的字段。可以是单个字段或数组（例如，`["field1", "field2"]`）。 |
| `doc_size` | 整数 | 可选 | 要获取的文档数。默认为 `1000`。 |
| `top_n_pattern` | 整数 | 可选 | 将输出限制为指定数量的最频繁模式。默认为 `3`。 |
| `sample_log_size`| 整数 | 可选 | 每个模式包含的示例日志数。默认为 `20`。 |
| `pattern_field` | 字符串 | 可选 | 要分析以进行模式检测的字段。如果未指定,工具会从第一个文档中选择最长的文本字段。 |
| `variable_count_threshold` | 整数 | 可选 | 日志解析器在将日志分组为模式时用于识别变量标记的阈值。默认为 `5`。 |


## 执行参数

下表列出了运行代理时可用的工具参数。

参数 | 类型 | 必需/可选 | 描述
:--- | :--- |:-----------------------| :---
| `index` | 字符串 | DSL 查询必需 | 要搜索以进行模式分析的索引。 |
| `input` | 字符串 | DSL 查询必需 | DSL 查询 JSON 作为字符串。如果同时提供 `input` 和 `ppl`，则 `input`（DSL）优先。 |
| `ppl` | 字符串 | PPL 查询必需 | PPL 查询字符串。如果也提供了 `input`，则忽略。 |
| `top_n_pattern` | 整数 | 可选 | 将输出限制为指定数量的最频繁模式。覆盖注册期间设置的值。 |
| `sample_log_size` | 整数 | 可选 | 每个模式包含的示例日志数。覆盖注册期间设置的值。 |
| `pattern_field` | 字符串 | 可选 | 要分析以进行模式检测的字段。覆盖注册期间设置的值。 |

## 测试工具

您可以将此工具作为代理工作流程的一部分运行，也可以使用 [Execute Tool API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/execute-tool/) 独立运行。Execute Tool API 对于测试单个工具或执行独立操作很有用。
