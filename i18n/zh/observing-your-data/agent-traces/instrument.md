---
layout: default
title: 检测您的应用
parent: 代理监控
grand_parent: 可观测性工作区应用
nav_order: 10
---

# 检测您的应用
**3.6 版本引入**
{: .label .label-purple }

`opensearch-genai-observability-sdk-py` 包使用 [OpenTelemetry](https://opentelemetry.io/) 检测 Python AI 代理。SDK 提供两种检测方法：

- **自动检测**：自动捕获受支持提供商（OpenAI、Anthropic、Amazon Bedrock、LangChain、LlamaIndex）的 LLM 调用，无需代码更改。
- **手动检测**：使用 `@observe` 装饰器追踪自定义代理逻辑、工具调用和编排代码。

对于大多数应用，结合两种方法：为 LLM 调用启用自动检测，并为特定于应用的操作使用 `@observe`。

## 前提条件

在开始之前，请确保您具有以下内容：

- Python 3.10 或更高版本。
- 配置了用于追踪摄取的 [Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/index/) 的 OpenSearch 集群。
- 用于使用生成式 AI 语义约定规范化 span 的 [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)。

## 安装

安装基础包：

```bash
pip install opensearch-genai-observability-sdk-py
```
{% include copy.html %}

要为特定提供商启用自动检测，请安装相应的可选依赖项。例如，要检测 OpenAI 和 LangChain：

```bash
pip install opensearch-genai-observability-sdk-py[openai,langchain]
```
{% include copy.html %}

以下提供商支持自动检测：

| 提供商 | 包名称 |
| :--- | :--- |
| OpenAI | `openai` |
| Anthropic | `anthropic` |
| Amazon Bedrock | `bedrock` |
| Google | `google` |
| LangChain | `langchain` |
| LlamaIndex | `llamaindex` |

## 核心 API

以下部分描述了核心 API 函数。

<!-- vale off -->
### register()
<!-- vale on -->

`register()` 函数配置 OpenTelemetry 追踪器和导出器。在应用启动时调用一次：

```python
from opentelemetry_genai_sdk import register

register(
    endpoint="http://localhost:4318",
    service_name="my-agent-app",
    protocol="http",
    auto_instrument=True
)
```
{% include copy.html %}

下表描述了 `register()` 参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `endpoint` | String | OpenTelemetry Protocol (OTLP) 端点 URL。默认为 OpenTelemetry Collector 的 `http://localhost:4318`。 |
| `service_name` | String | 追踪数据中应用的标识符。 |
| `protocol` | String | 传输协议。有效值为 `http` 和 `grpc`。 |
| `auto_instrument` | Boolean | 当为 `true` 时，自动发现并启用已安装的提供商检测包。默认为 `false`。 |

<!-- vale off -->
### @observe 装饰器
<!-- vale on -->

`@observe` 装饰器包装函数以自动创建 span。使用它追踪代理调用、工具调用和其他操作：

```python
from opentelemetry_genai_sdk import observe, Op

@observe(op=Op.INVOKE_AGENT)
def run_agent(prompt: str):
    # 代理逻辑
    return response

@observe(op=Op.EXECUTE_TOOL)
def search_database(query: str):
    # 工具逻辑
    return results
```
{% include copy.html %}

装饰器支持同步函数、异步函数、生成器和异步生成器。Span 名称从函数名称自动生成，或者您可以使用 `name_from` 参数提供自定义名称。

<!-- vale off -->
### enrich()
<!-- vale on -->

`enrich()` 函数向活动 span 添加 GenAI 语义属性：

```python
from opentelemetry_genai_sdk import enrich

enrich(
    model="gpt-4o-mini",
    provider="openai",
    input_tokens=150,
    output_tokens=50,
    finish_reason="stop"
)
```
{% include copy.html %}

<!-- vale off -->
### score()
<!-- vale on -->

`score()` 函数将评估指标附加到追踪或单个 span：

```python
from opentelemetry_genai_sdk import score

score(
    trace_id="abc123",
    name="relevance",
    value=0.95,
    explanation="Response directly addresses the query"
)
```
{% include copy.html %}

## 操作类型

`Op` 类提供标准化的操作名称，映射到 [GenAI 语义约定](https://opentelemetry.io/docs/specs/semconv/gen-ai/)。这些操作类型决定了 span 在**代理追踪**页面中的分类和显示方式。

| 操作 | 常量 | 描述 |
| :--- | :--- | :--- |
| 调用代理 | `Op.INVOKE_AGENT` | 根级代理调用。 |
| 执行工具 | `Op.EXECUTE_TOOL` | 代理内的工具或函数调用。 |
| 聊天 | `Op.CHAT` | LLM 聊天完成请求。 |
| 创建代理 | `Op.CREATE_AGENT` | 代理初始化。 |
| 检索 | `Op.RETRIEVAL` | 文档或数据检索操作。 |
| 嵌入 | `Op.EMBEDDINGS` | 嵌入生成请求。 |
| 文本完成 | `Op.TEXT_COMPLETION` | 文本完成请求。 |

## 框架集成

SDK 与流行的代理框架集成。通用模式是将自动检测（用于 LLM 调用）与手动 `@observe` 装饰器（用于特定于代理的逻辑）结合使用。

### Strands Agents

Strands 支持两种方法：
- **原生 OpenTelemetry**：使用 `StrandsTelemetry` 自动为代理调用、工具执行和 LLM 交互发出 span。
- **手动装饰**：在自定义函数上使用 `@observe` 进行额外检测。

### LangGraph

使用 `@observe` 包装 LangGraph 节点和编排层。启用自动检测以自动捕获节点内的模型调用。

<!-- vale off -->
### CrewAI
<!-- vale on -->

使用 `@observe` 包装 crew 执行函数。安装适当的提供商包（例如 `[openai]`）以自动捕获 crew 成员进行的 LLM 调用。

<!-- vale off -->
### OpenAI Agents SDK
<!-- vale on -->

启用自动检测以实现全面的 LLM 覆盖。使用 `@observe` 补充顶层协调逻辑和自定义操作。

### Amazon Bedrock

安装 `[bedrock]` 以自动捕获 `converse` 和 `invoke_model` 调用。对代理编排和自定义工具实现使用 `@observe`。

## 下一步

检测应用后，配置 OpenSearch Dashboards 以查看您的追踪。有关配置和可视化选项，请参阅[查看代理追踪]({{site.url}}{{site.baseurl}}/observing-your-data/agent-traces/agent-tracing/)。
