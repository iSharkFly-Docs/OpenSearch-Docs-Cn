---
layout: default
title: Grok 调试器
parent: 使用开发工具
grand_parent: 探索数据
nav_order: 20
---

# Grok 调试器

使用开发工具中的 **Grok 调试器**选项卡在将 [Grok 模式]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/grok/)用于摄取管道之前构建和测试它们。Grok 模式将非结构化日志数据解析为结构化字段。Grok 调试器根据您提供的示例文本测试模式，因此不需要任何已索引的数据。

## 测试 Grok 模式

要测试 Grok 模式，请执行以下步骤:

1. 导航到**开发工具**并在页面顶部选择 **Grok 调试器**。
1. 在**示例日志**字段中，输入示例日志消息。例如，输入以下 Apache 访问日志条目:

      ```
      127.0.0.1 - alice [15/Mar/2026:10:32:41 -0700] "GET /products/1234 HTTP/1.1" 200 2326
      ```
      {% include copy.html %}

1. 在 **Grok 模式**字段中，输入要针对示例日志测试的模式:

   ```
   %{IPORHOST:client_ip} - %{USER:user} \[%{HTTPDATE:timestamp}\] "%{WORD:method} %{URIPATHPARAM:request} HTTP/%{NUMBER:http_version}" %{NUMBER:status} %{NUMBER:bytes}
   ```
   {% include copy.html %}

1. 选择**模拟**。

**结果**窗格显示**模式匹配**并列出提取的字段及其值，如下图所示。

![Grok 调试器]({{site.url}}{{site.baseurl}}/images/dev-tools/grok-debugger.png)

要清除两个字段和结果，请选择**清除**。

要打开 Grok 处理器文档，请选择 **Grok 文档**。

## 配置高级设置

要定义您自己的模式或返回每个匹配项，请选择**高级设置**。您可以配置以下设置:

- **自定义模式定义**: 定义内置模式集中不包含的模式。按 `PATTERN_NAME pattern_regex` 格式每行输入一个模式。定义自定义模式后，您可以使用 `%{PATTERN_NAME:field_name}` 语法在 **Grok 模式**字段中引用它。
- **捕获所有匹配项**: 返回模式的所有匹配项，而不是仅返回第一个匹配项。

## 后续步骤

- 有关 Grok 处理器和可用内置模式的信息，请参阅 [Grok 处理器]({{site.url}}{{site.baseurl}}/ingest-pipelines/processors/grok/)。
- 有关创建摄取管道的信息，请参阅[摄取管道]({{site.url}}{{site.baseurl}}/ingest-pipelines/)。
