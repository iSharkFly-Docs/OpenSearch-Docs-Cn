---
layout: default
title: Google Cloud 身份验证
has_children: false
nav_order: 60
parent: 连接器
grand_parent: 连接到外部托管的模型
great_grand_parent: 集成 ML 模型
---

# Google Cloud 身份验证
**3.9 版本引入**
{: .label .label-purple }

`google_cloud` 连接器协议使 OpenSearch 能够调用 Google Cloud Vertex AI 模型。OpenSearch 生成并刷新 Google Cloud OAuth 2.0 访问令牌，并向每个请求添加 `Authorization` 标头，因此您无需手动提供或轮换令牌。此协议是 AWS 服务的 [`aws_sigv4` 协议]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/aws-sigv4/)的 Google Cloud 等效协议。

Google 已将 Vertex AI 重命名为 Gemini Enterprise Agent Platform。连接器调用的 API 端点（如 `aiplatform.googleapis.com`）未更改，因此现有连接器不需要修改。
{: .note}

## 先决条件

在创建 `google_cloud` 连接器之前，请在您的 Google Cloud 项目中启用 Vertex AI，并准备服务帐户密钥或（对于托管在 Google Cloud 上的节点）工作负载身份。然后按照以下步骤配置集群设置：

1. 启用 `google_cloud` 协议，该协议默认情况下处于禁用状态。要启用它，请将 `plugins.ml_commons.connector.vertexai_enabled` 集群设置设置为 `true`：

   ```json
   PUT /_cluster/settings
   {
     "persistent": {
       "plugins.ml_commons.connector.vertexai_enabled": true
     }
   }
   ```
   {% include copy-curl.html %}

1. 如果您更改了 `plugins.ml_commons.trusted_connector_endpoints_regex` 设置或使用早于 3.10 的 OpenSearch 版本，请将 Vertex AI 主机添加到受信任的连接器端点。从 OpenSearch 3.10 开始，此设置的默认值包括 Vertex AI 主机。

   首先，检索当前列表：

   ```json
   GET /_cluster/settings?include_defaults=true&filter_path=**.trusted_connector_endpoints_regex
   ```
   {% include copy-curl.html %}

   然后通过附加 Vertex AI 模式来更新列表：

   ```json
   PUT /_cluster/settings
   {
     "persistent": {
       "plugins.ml_commons.trusted_connector_endpoints_regex": [
         "<every pattern from the preceding response>",
         "^https://([a-z0-9][a-z0-9-]*-)?aiplatform\\.googleapis\\.com/.*$"
       ]
     }
   }
   ```
   {% include copy-curl.html %}

   新列表会覆盖现有列表。如果它只包含 Vertex AI 模式，则 OpenSearch 会阻止连接到其他提供商（如 Amazon Bedrock 或 OpenAI）。有关默认列表，请参阅[添加受信任的端点]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/#adding-trusted-endpoints)。
   {: .warning}

## 身份验证模式

`google_cloud` 协议支持两种身份验证模式。

### 服务帐户密钥模式

在 `credential` 对象中提供服务帐户的 `private_key` 和 `client_email`：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "Vertex AI Connector: Gemini",
    "description": "Vertex AI Gemini generateContent connector",
    "version": 1,
    "protocol": "google_cloud",
    "parameters": {
        "project_id": "<project_id>",
        "location": "us-central1",
        "model": "gemini-2.5-flash",
        "scopes": "https://www.googleapis.com/auth/cloud-platform"
    },
    "credential": {
        "private_key": "<private_key>",
        "client_email": "<client_email>",
        "token_uri": "https://oauth2.googleapis.com/token"
    },
    "actions": [
        {
            "action_type": "predict",
            "method": "POST",
            "url": "https://${parameters.location}-aiplatform.googleapis.com/v1/projects/${parameters.project_id}/locations/${parameters.location}/publishers/google/models/${parameters.model}:generateContent",
            "headers": {
                "Content-Type": "application/json"
            },
            "request_body": "{\"contents\":[{\"role\":\"user\",\"parts\":[{\"text\":\"${parameters.prompt}\"}]}]}"
        }
    ]
}
```
{% include copy-curl.html %}

### 应用程序默认凭证模式

在托管在 Google Cloud 上的节点上，使用应用程序默认凭证 (ADC) 或工作负载身份而不是服务帐户密钥。在 `parameters` 中将 `auth_mode` 设置为 `adc`，并省略 `credential` 对象：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "Vertex AI Connector: Gemini (ADC)",
    "description": "Vertex AI Gemini generateContent connector using ADC",
    "version": 1,
    "protocol": "google_cloud",
    "parameters": {
        "project_id": "<project_id>",
        "location": "us-central1",
        "model": "gemini-2.5-flash",
        "auth_mode": "adc",
        "scopes": "https://www.googleapis.com/auth/cloud-platform"
    },
    "actions": [
        {
            "action_type": "predict",
            "method": "POST",
            "url": "https://${parameters.location}-aiplatform.googleapis.com/v1/projects/${parameters.project_id}/locations/${parameters.location}/publishers/google/models/${parameters.model}:generateContent",
            "headers": {
                "Content-Type": "application/json"
            },
            "request_body": "{\"contents\":[{\"role\":\"user\",\"parts\":[{\"text\":\"${parameters.prompt}\"}]}]}"
        }
    ]
}
```
{% include copy-curl.html %}

仅在托管在 Google Cloud 上的节点上使用 ADC 模式。ADC 从节点环境解析凭证，这需要联系 Google Cloud 元数据服务器。服务帐户密钥和 ADC 模式是互斥的：如果在 ADC 模式下包含 `credential` 对象，则它不得包含 `private_key` 或 `client_email`。否则 OpenSearch 会拒绝连接器。

## 请求体字段

当 `protocol` 设置为 `google_cloud` 时，`credential` 对象支持以下字段。

| 字段 | 数据类型 | 必需/可选 | 描述 |
|:---|:---|:---|:---|
| `private_key` | String | 服务帐户密钥模式下必需 | 服务帐户的私钥。在 ADC 模式下省略。 |
| `client_email` | String | 服务帐户密钥模式下必需 | 服务帐户的客户端电子邮件。在 ADC 模式下省略。 |
| `token_uri` | String | 可选 | Google OAuth 2.0 令牌端点。默认值为 `https://oauth2.googleapis.com/token`。URL 必须使用 HTTPS，主机必须是 `oauth2.googleapis.com`，端口必须是 `443` 或省略。 |

当 `protocol` 设置为 `google_cloud` 时，`parameters` 对象支持以下字段。

| 字段 | 数据类型 | 必需/可选 | 描述 |
|:---|:---|:---|:---|
| `project_id` | String | 必需 | 您的 Google Cloud 项目 ID。 |
| `location` | String | 必需 | Vertex AI 区域，例如 `us-central1`。 |
| `model` | String | 必需 | Vertex AI 模型 ID，例如 `gemini-2.5-flash`。 |
| `auth_mode` | String | 可选 | 设置为 `adc` 以使用应用程序默认凭证或工作负载身份。在服务帐户密钥模式下省略。 |
| `scopes` | String | 可选 | 要请求的 OAuth 2.0 范围。指定单个范围。默认值为 `https://www.googleapis.com/auth/cloud-platform`。 |

## 后续步骤

- 要查找您的模型的蓝图（包括 Gemini、嵌入、流式传输和批量推理），请参阅 [OpenSearch 提供的连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/supported-connectors/)。
- 要注册和部署使用此连接器的模型，请参阅[连接到外部托管的模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。
