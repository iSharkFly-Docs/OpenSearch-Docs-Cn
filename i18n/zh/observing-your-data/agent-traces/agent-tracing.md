---
layout: default
title: 查看代理追踪
parent: 代理监控
grand_parent: 可观测性工作区应用
nav_order: 20
---

# 查看代理追踪
**3.6 版本引入**
{: .label .label-purple }

OpenSearch Dashboards 中的**代理追踪**页面允许您探索、调试和监控大语言模型（LLM）代理执行追踪。您可以在多个同步可视化中查看追踪、检查 span 详细信息，并分析代理 AI 应用的指标。

## 启用代理追踪

代理追踪功能包含在默认的 OpenSearch 发行版中。要启用代理追踪，请将以下功能标志添加到您的 `opensearch_dashboards.yml` 配置文件中：

```yaml
workspace.enabled: true
explore.enabled: true
explore.agentTraces.enabled: true
```
{% include copy.html %}

更新配置后，重新启动 OpenSearch Dashboards 以使更改生效。

默认的 OpenSearch 发行版默认启用 [PPL]({{site.url}}{{site.baseurl}}/search-plugins/sql/ppl/index/) 查询支持。如果您运行的是最小发行版的 OpenSearch，请在使用代理追踪之前[安装 SQL 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/)。
{: .note}

## 理解追踪和 span

在代理追踪中，**追踪**代表完整的执行流程（例如单个代理调用），而 **span** 代表该追踪中的各个操作（例如 LLM 调用、工具执行或检索操作）。每个追踪由一个或多个以父子层次结构组织的 span 组成。

### Span 类别

代理追踪根据 `gen_ai.operation.name` 属性将 span 分类。每个类别在**代理追踪**页面中都有不同的颜色和图标。

| 类别 | 操作名称 | 描述 |
| :--- | :--- | :--- |
| Agent | `invoke_agent`、`create_agent` | 代理调用和初始化。 |
| LLM | `chat`、`text_completion`、`generate_content` | LLM 聊天完成、文本完成和内容生成请求。 |
| Tool | `execute_tool` | 工具和函数调用。 |
| Embeddings | `embeddings` | 嵌入生成请求。 |
| Retrieval | `retrieval` | 文档或数据检索操作。 |
| Other | 未映射的操作 | 不匹配已知类别的操作。 |

### Span 属性

当您使用 [`opensearch-genai-observability-sdk-py` SDK]({{site.url}}{{site.baseurl}}/observing-your-data/agent-traces/instrument/) 检测应用时，会自动创建具有所需属性的 span。下表列出了核心 OpenTelemetry 属性和生成式 AI 语义约定属性。

#### 核心属性

下表列出了核心 OpenTelemetry 属性。

| 属性 | 必需 | 描述 |
| :--- | :--- | :--- |
| `traceId` | 是 | 追踪的唯一标识符。 |
| `spanId` | 是 | span 的唯一标识符。 |
| `parentSpanId` | 否 | 父 span 的标识符。对于根 span 为空。 |
| `startTime` | 是 | span 开始时间戳。 |
| `endTime` | 是 | span 结束时间戳。 |
| `durationInNanos` | 是 | span 持续时间，以纳秒为单位。 |
| `status.code` | 是 | span 状态代码。有效值为 `OK`（成功）、`ERROR`（失败）或 `UNSET`（未显式设置时的默认状态）。 |

#### 生成式 AI 属性

下表列出了生成式 AI 语义约定属性。

| 属性 | 必需 | 描述 |
| :--- | :--- | :--- |
| `gen_ai.operation.name` | 是 | 操作类型。有效值为 `chat`、`invoke_agent`、`execute_tool`、`create_agent`、`text_completion`、`embeddings` 或 `retrieval`。用于 span 分类、过滤和选项卡查询。 |
| `gen_ai.provider.name` | 是 | 生成式 AI 提供商名称（例如 `openai`、`anthropic`）。 |
| `gen_ai.agent.name` | 可选 | GenAI 代理的人类可读名称。 |
| `gen_ai.request.model` | 可选 | 请求发送到的模型名称。 |
| `gen_ai.usage.input_tokens` | 可选 | 消耗的输入令牌数。 |
| `gen_ai.usage.output_tokens` | 可选 | 生成的输出令牌数。 |
| `gen_ai.input.messages` | 可选 | 作为模型输入提供的聊天历史或提示。 |
| `gen_ai.output.messages` | 可选 | 模型返回的消息或完成。 |
| `gen_ai.tool.name` | 可选 | 代理使用的工具名称。仅适用于 `execute_tool` 操作 span。 |
| `gen_ai.tool.call.id` | 可选 | 工具调用标识符。仅适用于 `execute_tool` 操作 span。 |

## 数据管道

代理追踪遵循以下数据管道：

1. 经过检测的 LLM 应用通过 gRPC 或 HTTP 发送 OpenTelemetry Protocol (OTLP) 数据。
2. OpenTelemetry Collector 处理和路由数据。
3. [Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/index/) 使用 `otel_trace_raw` 处理器将数据摄取到 OpenSearch。
4. OpenSearch 将追踪数据存储在 `otel-v1-apm-span-*` 索引中。
5. OpenSearch Dashboards 在**代理追踪**页面中显示追踪。

## 使用界面

要访问代理追踪，在您的可观测性工作区中，在左侧导航中选择**代理监控** > **追踪**或**代理监控** > **Span**。两者都会打开**代理追踪**页面，分别位于**追踪**选项卡或 **Span** 选项卡上。

**代理追踪**页面包括以下组件。

### 追踪选项卡

追踪选项卡在分页表中显示根级追踪。您可以展开一行以内联查看子 span。

下图显示了追踪选项卡。

![显示根级代理追踪的追踪选项卡]({{site.url}}{{site.baseurl}}/images/agent-traces/traces-table.png)

### Span 选项卡

Span 选项卡显示所有生成式 AI span，而不仅仅是根追踪。使用此选项卡可检查多个追踪中的各个操作。该表包含与[追踪选项卡](#追踪选项卡)相同的列。

下图显示了 Span 选项卡。

![显示所有生成式 AI span 的 Span 选项卡]({{site.url}}{{site.baseurl}}/images/agent-traces/spans-table.png)

## 追踪详细信息

在追踪或 Span 选项卡中选择一行以打开追踪详细信息。追踪详细信息提供三个同步可视化视图和一个 span 详细信息面板。在任何视图中选择一个 span 都会在所有三个视图中突出显示它。

### 代理图

代理图使用 Dagre 布局算法将追踪呈现为有向无环图 (DAG)。父 span 向下流向子 span，兄弟 span 水平排列。

下图显示了代理图视图。

![显示 DAG 可视化的代理图]({{site.url}}{{site.baseurl}}/images/agent-traces/agent-graph.png)

图中的每个节点包括以下元素：

- 指示 span 类别（例如 Agent、LLM 或 Tool）的颜色编码徽章。
- span 名称，截断为 37 个字符。
- 显示 span 持续时间占总追踪时间百分比的条形图。
- 对于状态为 `ERROR` 的 span 显示的红色徽章。

代理图提供以下控件：

- 将缩放从 0.1x 调整到 2x。
- 重置视口以显示所有节点。

选择一个节点以在 span 详细信息面板中查看其详细信息。选择背景以取消选择节点。

### 追踪树视图

追踪树视图在可展开的层次结构中显示所有 span。每行显示以下信息：

- 颜色编码的 span 类别。
- 操作名称。
- 操作消耗的令牌数。
- span 持续时间。

展开或折叠节点以导航父子关系。

下图显示了追踪树视图。

![显示层次 span 结构的追踪树视图]({{site.url}}{{site.baseurl}}/images/agent-traces/trace-tree.png)

### 时间线视图

时间线视图呈现一个甘特图样式的图表，按时间顺序显示 span 持续时间。每个 span 显示为具有以下特征的水平条：

- 条形宽度对应于 span 持续时间。
- 条形颜色与 span 类别颜色匹配。
- 缩进反映 span 层次深度。

重叠的条形指示并发操作。使用此视图可识别瓶颈并了解代理的顺序和并行执行模式。

下图显示了时间线视图。

![显示甘特图样式 span 图表的时间线视图]({{site.url}}{{site.baseurl}}/images/agent-traces/timeline.png)

### Span 详细信息面板

右侧面板显示有关所选 span 的详细信息，包括所有 JSON 属性和执行时间。
