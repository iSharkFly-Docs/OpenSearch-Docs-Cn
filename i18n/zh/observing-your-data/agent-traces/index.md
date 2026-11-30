---
layout: default
title: 代理监控
parent: 可观测性工作区应用
nav_order: 60
has_children: true
has_toc: false
redirect_from:
  - /observing-your-data/agent-traces/
---

# 代理监控
**3.6 版本引入**
{: .label .label-purple }

代理监控为生成式 AI 应用和大语言模型（LLM）代理提供可观测性。它使用代理追踪，记录 LLM 调用、令牌使用、工具调用和代理推理流程，遵循 OpenTelemetry [生成式 AI 语义约定](https://opentelemetry.io/docs/specs/semconv/gen-ai/)。

## 前提条件

代理监控需要以下组件：

- OpenSearch 集群，将追踪数据存储在 `otel-v1-apm-span-*` 索引中。
- OpenSearch Dashboards 配备可观测性工作区，并将 `explore.enabled` 和 `explore.agentTraces.enabled` 设置设为 `true`。有关更多信息，请参阅[可观测性工作区应用]({{site.url}}{{site.baseurl}}/observing-your-data/exploring-observability-data/)。
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)。
- [OpenSearch Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/)，处理追踪数据并将其写入 OpenSearch。
- 使用 OpenTelemetry [生成式 AI 语义约定](https://opentelemetry.io/docs/specs/semconv/gen-ai/)检测的应用。有关更多信息，请参阅[检测您的应用]({{site.url}}{{site.baseurl}}/observing-your-data/agent-traces/instrument/)。

## 代理追踪工作流

代理追踪工作流包括以下阶段：

1. **检测**：为您的 AI 应用添加可观测性：
   - 使用 [GenAI SDK](https://observability.opensearch.org/docs/send-data/ai-agents/)，其中包含装饰器、增强函数和自动 LLM 检测，支持 OpenAI、Anthropic、Amazon Bedrock 和 LangChain 等库。

2. **规范化**：OpenTelemetry Collector 使用[生成式 AI 语义约定](https://opentelemetry.io/docs/specs/semconv/gen-ai/)标准化 span，确保跨提供商的属性名称一致。

3. **使用本地工具**（可选）：在开发期间使用 [Agent Health](https://observability.opensearch.org/docs/agent-health/) 进行本地调试、评分和评估。

4. **处理**：[OpenSearch Data Prepper]({{site.url}}{{site.baseurl}}/data-prepper/) 将 OpenTelemetry Protocol (OTLP) 数据路由到 OpenSearch，创建服务地图、关联追踪和聚合指标。

5. **查看**：[OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/observing-your-data/agent-traces/agent-tracing/) 将代理追踪显示为层次树、有向无环图 (DAG) 和时间线，以及用于生产监控的指标。

代理追踪支持以下框架和提供商：

- **框架**：Strands Agents、LangGraph、CrewAI 和 OpenAI Agents SDK。
- **提供商**：OpenAI、Anthropic、Amazon Bedrock、LangChain、LlamaIndex 和其他 LLM 提供商。

## 入门

要开始使用代理追踪，请探索以下主题：

- [检测您的应用]({{site.url}}{{site.baseurl}}/observing-your-data/agent-traces/instrument/) -- 安装 SDK 并为您的 AI 代理添加追踪。
- [查看代理追踪]({{site.url}}{{site.baseurl}}/observing-your-data/agent-traces/agent-tracing/) -- 在 OpenSearch Dashboards 中配置和探索代理追踪。
