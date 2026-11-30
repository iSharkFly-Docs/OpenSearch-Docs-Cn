---
layout: default
title: 请求批处理
has_children: false
nav_order: 85
parent: 连接到外部托管的模型
grand_parent: 集成 ML 模型
---

# 对外部托管模型的请求进行批处理
**3.9 版本引入**
{: .label .label-purple }

OpenSearch 提供了两种技术来控制如何将预测请求分组为对外部托管模型的调用：

- 可以拆分大型预测请求，以便对模型的每次调用都保持在模型端点的限制范围内。

- 可以将小型预测请求组合为对模型的更少调用，这会增加吞吐量，但代价是在每次调用之前有短暂的等待。

这两种技术都是可选的，默认情况下禁用，并且都对输入字符串进行操作。输入字符串是预测请求的 `text_docs` 数组中的一个字符串，例如摄取期间一个文档字段的文本或搜索期间的查询文本。

您在注册模型时在 `batch_inference_config` 参数中配置这两种技术。有关字段描述和默认值，请参阅 [`batch_inference_config` 参数]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/#the-batch_inference_config-parameter)。

这些技术仅适用于其[连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)接受文本文档 (`text_docs`) 输入并按相同顺序为每个输入字符串生成一个结果的外部托管模型。使用 `batch_inference_config` 参数配置的模型会拒绝使用其他输入类型的预测请求。

## 拆分大型预测请求

当一个预测请求中的输入字符串可能超过模型端点对输入字符串数量或组合大小的限制时，请使用请求拆分。这种模式在批量摄取期间很常见，因为[摄取处理器]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/index-processors/)可以在一个预测请求中发送许多文档。

### 选择大小限制

设置 `max_items_per_request`、`max_bytes_per_request` 或两者。使用 [OpenSearch 提供的连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/supported-connectors/)来识别连接器使用的提供商和确切模型。从提供商的确切模型和版本的官方文档或自定义端点的模型服务器配置中获取限制。

`max_items_per_request` 参数限制每次调用模型的输入字符串数量，`max_bytes_per_request` 限制它们的组合大小（以字节为单位）。OpenSearch 将每个输入字符串的大小测量为其 UTF-8 字节长度。字节限制仅计算输入字符串。发送到模型的请求还包含连接器的 `request_body` 模板中定义的其他字段，因此将 `max_bytes_per_request` 设置为低于模型的实际限制，以为它们留出空间。

要稍后更改 `batch_inference_config` 设置，请使用[更新模型 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/update-model/)。OpenSearch 将 `batch_inference_config` 存储在已注册的模型上，因此使用该模型的摄取管道、批量 API 请求和查询不需要任何更改。

### 拆分规则

OpenSearch 将预测请求的 `text_docs` 数组拆分为连续的输入字符串组，保持原始顺序，并在单独的调用中将每个组发送到模型。OpenSearch 将输入字符串添加到当前调用，直到下一个输入字符串会超过 `max_items_per_request` 或 `max_bytes_per_request`，然后开始新的调用。调用可以完全达到限制。例如，考虑以下配置和输入大小：

```text
max_items_per_request = 3
max_bytes_per_request = 10
input sizes in bytes = [4, 3, 5, 2]
```

OpenSearch 创建以下对模型的调用：

```text
Call 1: [4, 3]
Call 2: [5, 2]
```

将 5 字节输入字符串添加到第一个调用会产生 12 字节，因此 OpenSearch 开始第二个调用。两个调用也都保持在三个输入字符串的限制内。

如果原始请求已经在限制范围内，OpenSearch 将其作为单个调用发送到模型。如果单个输入字符串大于 `max_bytes_per_request`，OpenSearch 会不变地发送该输入字符串，模型端点可能会拒绝它。

OpenSearch 等待从原始预测请求创建的所有对模型的调用。如果所有调用都成功，OpenSearch 会按原始输入顺序组合它们的输出。如果任何调用失败，原始预测请求将失败并且不会返回部分结果。

有关为失败的调用配置重试和退避设置的信息，请参阅 [client_config 对象]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/create-connector/#the-client_config-object)。

### 配置请求拆分

要为批处理摄取配置请求拆分，请按照以下步骤操作。

#### 步骤 1：注册摄取模型

注册外部托管的模型，并在[模型注册请求]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/)中提供 `batch_inference_config` 参数。以下请求配置请求拆分而不进行动态批处理：

```json
POST /_plugins/_ml/models/_register?deploy=true
{
  "name": "remote-embedding-model-for-ingest",
  "function_name": "remote",
  "connector_id": "<connector_id>",
  "batch_inference_config": {
    "max_items_per_request": 96,
    "max_bytes_per_request": 4000000
  }
}
```
{% include copy-curl.html %}

注册请求返回任务 ID 和模型 ID。在使用模型 ID 之前，请使用[获取 ML 任务 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/tasks-apis/get-task/) 等待任务达到 `COMPLETED` 状态。

#### 步骤 2：将模型添加到摄取管道

在摄取处理器中使用模型 ID。处理器的 `batch_size` 设置每个预测请求中的文档数量，然后模型的限制将每个预测请求拆分为对模型的调用。以下示例配置一个 [`text_embedding` 处理器]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/text-embedding/)，该处理器在每个预测请求中最多发送 100 个文档。由于步骤 1 中注册的模型将 `max_items_per_request` 设置为 `96`，OpenSearch 将这些请求中的每一个拆分为包含不超过 96 个输入字符串的调用：

```json
PUT /_ingest/pipeline/embedding-pipeline
{
  "processors": [
    {
      "text_embedding": {
        "model_id": "<ingest_model_id>",
        "field_map": {
          "passage_text": "passage_embedding"
        },
        "batch_size": 100
      }
    }
  ]
}
```
{% include copy-curl.html %}

#### 步骤 3：运行批处理摄取

按照[批处理摄取]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/batch-ingestion/)中的描述，将管道与 Bulk API 一起使用。

## 动态批处理小型预测请求

当同一模型的许多小型预测请求接近到达时，动态批处理很有用。这种模式在搜索期间很常见，因为每个[神经查询]({{site.url}}{{site.baseurl}}/query-dsl/specialized/neural/)通常会生成一个包含一个输入字符串（查询文本）的预测请求。

要将动态批处理独立地应用于摄取和搜索，请为两个工作负载注册单独的模型 ID，并仅在搜索模型上启用动态批处理。

要启用动态批处理，请将 `dynamic_batching.enabled` 设置为 `true`。您还必须设置 `max_items_per_request`、`max_bytes_per_request` 或两者。这些限制设置每个批处理调用的最大大小，因此将它们配置为允许每次对模型的调用包含多个输入字符串。有关更多信息，请参阅[选择大小限制](#choosing-the-size-limits)。

OpenSearch 在处理每个预测请求的节点上对其进行排队，并在满足以下任一条件时批量调用模型：

- 累积的输入字符串数量达到配置的 `max_items_per_request` 限制。
- 输入字符串的累积大小（以字节为单位）达到配置的 `max_bytes_per_request` 限制。
- 自收到第一个请求以来经过的时间达到 `dynamic_batching.flush_timeout_ms`。

当流量较低且未达到任何大小限制时，第一个请求会等待完整的 `dynamic_batching.flush_timeout_ms` 值。例如，将该值设置为 `10000` 可能会在调用模型之前增加 10 秒。

### 批处理范围和资源使用

每个批处理属于一个节点上的一个模型 ID：

- 使用不同模型 ID 的请求不共享批处理，即使两个模型引用相同的连接器。
- 路由到不同节点的相同模型的请求进入不同的批处理。
- 相同模型和节点的请求共享批处理。在该批处理中，OpenSearch 将预测输入字段完全相同（除了 `text_docs`）的请求分组。对于直接[预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/) 调用，端点（包括 `{algorithm_name}` 和 `{model_id}`）也必须相同。每个组作为单独的批处理请求发送到模型。

节点上的所有模型共享可用于排队请求的内存。批处理在等待其他请求时和对模型的调用进行时保留内存。如果此内存耗尽，OpenSearch 会在调用模型端点之前拒绝新请求。有关内存设置的信息，请参阅[动态批处理内存设置]({{site.url}}{{site.baseurl}}/ml-commons-plugin/cluster-settings/#dynamic-batching-memory-settings)。

### 响应路由

OpenSearch 将每个输出路由到提供相应输入的请求和位置。如果对模型的调用返回的结果数量与它包含的输入字符串数量不同，OpenSearch 无法路由输出，受影响的请求将失败。

### 为搜索配置动态批处理

要为搜索配置动态批处理，请按照以下步骤操作。

#### 步骤 1：注册启用了动态批处理的搜索模型

使用端点限制注册搜索模型并提供 `dynamic_batching` 参数：

```json
POST /_plugins/_ml/models/_register?deploy=true
{
  "name": "remote-embedding-model-for-search",
  "function_name": "remote",
  "connector_id": "<connector_id>",
  "batch_inference_config": {
    "max_items_per_request": 96,
    "max_bytes_per_request": 4000000,
    "dynamic_batching": {
      "enabled": true,
      "flush_timeout_ms": 50
    }
  }
}
```
{% include copy-curl.html %}

注册请求返回任务 ID 和用于搜索的单独模型 ID。

#### 步骤 2：使用模型生成查询嵌入

注册任务达到 `COMPLETED` 状态后，在所有生成查询嵌入的请求中使用搜索模型 ID。以下示例在 `knn_vector` 字段的[神经查询]({{site.url}}{{site.baseurl}}/query-dsl/specialized/neural/)中指定搜索模型 ID：

```json
GET /my-index/_search
{
  "query": {
    "neural": {
      "passage_embedding": {
        "query_text": "How does remote inference batching work?",
        "model_id": "<search_model_id>",
        "k": 10
      }
    }
  }
}
```
{% include copy-curl.html %}

## 相关文档

- [稀疏编码处理器]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/sparse-encoding/)
- [神经稀疏查询]({{site.url}}{{site.baseurl}}/query-dsl/specialized/neural-sparse/)
- [语义搜索]({{site.url}}{{site.baseurl}}/vector-search/ai-search/semantic-search/)
