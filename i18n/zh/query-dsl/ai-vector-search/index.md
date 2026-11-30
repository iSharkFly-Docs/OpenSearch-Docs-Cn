---
layout: default
title: AI 和向量搜索查询
has_children: true
nav_order: 55
has_toc: false
redirect_from:
  - /query-dsl/ai-vector-search/
---

# AI 和向量搜索查询

AI 和向量搜索查询使用机器学习模型来转换或增强搜索操作。这些查询将文本或其他输入转换为向量表示以进行相似性搜索，或使用 AI 服务在运行时生成查询参数。

| 查询类型 | 描述 |
| :--- | :--- |
| [Agentic]({{site.url}}{{site.baseurl}}/query-dsl/specialized/agentic/) | 使用 AI 代理动态规划和执行搜索策略。 |
| [k-NN]({{site.url}}{{site.baseurl}}/query-dsl/specialized/k-nn/) | 使用向量嵌入执行近似或精确的最近邻搜索。 |
| [Neural]({{site.url}}{{site.baseurl}}/query-dsl/specialized/neural/) | 在查询时将文本转换为密集向量嵌入以进行语义搜索。 |
| [Neural sparse]({{site.url}}{{site.baseurl}}/query-dsl/specialized/neural-sparse/) | 在查询时将文本转换为稀疏向量嵌入以进行语义搜索。 |
| [Template]({{site.url}}{{site.baseurl}}/query-dsl/specialized/template/) | 包含在查询时由 ML 推理处理器解析的占位符变量。 |
