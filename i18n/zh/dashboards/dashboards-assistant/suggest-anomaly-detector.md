---
layout: default
title: 异常检测器建议
parent: OpenSearch Assistant for OpenSearch Dashboards
nav_order: 20
has_children: false
---

# 异常检测器建议

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想留下反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/)上的讨论。
{: .warning}

OpenSearch Dashboards Assistant 可以使用大型语言模型 (LLM) 建议创建异常检测器。LLM 分析 OpenSearch 索引中的数据模式，并为异常检测器推荐配置设置，使您更容易识别数据中的异常活动或趋势。

## 配置

要配置异常检测器建议，请使用以下步骤。

### 前提条件

在使用异常检测器建议之前，请按以下方式在 OpenSearch Dashboards 中启用查询增强:

1. 在顶部菜单栏上，转到**管理 > Dashboards 管理**。
1. 在左侧导航窗格中，选择**高级设置**。
1. 在设置页面上，将**启用查询增强**切换为**开启**。

### 步骤 1: 启用异常检测器建议

要启用异常检测器建议，请配置以下 `opensearch_dashboards.yml` 设置:

```yaml
assistant.smartAnomalyDetector.enabled: true
```
{% include copy.html %}

### 步骤 2: 创建异常检测器建议代理

要编排异常检测器建议，请创建一个异常检测器建议[代理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/agents/)。要创建代理，请发送 `POST /_plugins/_flow_framework/workflow?provision=true` 请求并提供代理模板作为负载。有关更多信息，请参阅[配置 OpenSearch Assistant]({{site.url}}{{site.baseurl}}/dashboards/dashboards-assistant/index/#configuring-opensearch-assistant)。

有关示例代理模板，请参阅 [Flow Framework 示例模板](https://github.com/opensearch-project/flow-framework/tree/2.x/sample-templates)。记下代理 ID；您将在以下步骤中使用它。

### 步骤 3: 配置代理

接下来，配置上一步创建的异常检测器建议代理:

```json
POST /.plugins-ml-config/_doc/os_suggest_ad
{
  "type": "suggest_anomaly_detector_agent",
  "configuration": {
    "agent_id": "<SUGGEST_ANOMALY_DETECTOR_AGENT_ID>"
  }
}
```
{% include copy-curl.html %}

此示例演示了系统索引。在启用安全的域中，只有超级管理员有权执行此代码。有关进行超级管理员调用的信息，请参阅[系统索引]({{site.url}}{{site.baseurl}}/security/configuration/system-indices/)。有关访问权限，请联系您的系统管理员。
{: .warning}

### 步骤 4: 测试代理

您可以通过使用示例负载调用代理来验证代理是否创建成功:

```json
POST /_plugins/_ml/agents/{SUGGEST_ANOMALY_DETECTOR_AGENT_ID}/_execute
{
  "parameters": {
    "index":"sample_weblogs_test"
  }
}
```
{% include copy-curl.html %}

## 在 OpenSearch Dashboards 中查看异常检测器建议

要在 OpenSearch Dashboards 中查看异常检测器建议，请使用以下步骤:

1. 在顶部菜单栏上，转到 **OpenSearch Dashboards > 发现**。

1. 从索引模式下拉列表中，选择一个索引模式。

1. 选择 **AI 助手**下拉列表，然后选择**建议异常检测器**，如下图所示。

    ![点击建议异常检测器操作]({{site.url}}{{site.baseurl}}/images/dashboards-assistant/suggestAD-button.png){: width="420px" }

1. 等待 LLM 填充将用于为索引模式创建异常检测器的**建议异常检测器**字段。然后选择**创建检测器**按钮创建异常检测器，如下图所示。

    ![建议的异常检测器]({{site.url}}{{site.baseurl}}/images/dashboards-assistant/suggestAD-UI.png){: width="800px" }
