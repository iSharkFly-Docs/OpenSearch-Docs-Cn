---
layout: default
title: 连接器身份验证
has_children: false
nav_order: 30
parent: 连接器
grand_parent: 连接到外部托管的模型
great_grand_parent: 集成 ML 模型
---

# 连接器身份验证

连接器使用其 `credential` 对象中的值对外部托管的模型进行身份验证。身份验证方法在连接器的 `protocol` 字段中指定，并由您要连接的平台确定。每个协议都有自己的凭证字段和集群先决条件。

下表列出了可用的协议。

| 协议 | 平台 | 文档 |
|:---|:---|:---|
| `http` | 没有专用协议的平台，包括 OpenAI、Cohere、Azure OpenAI、DeepSeek、Ollama、Aleph Alpha 和 Yandex Cloud | [HTTP 身份验证]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/http-authentication/) |
| `aws_sigv4` | AWS 服务，如 Amazon SageMaker、Amazon Bedrock、Amazon Comprehend 和 Amazon Textract | [AWS 签名版本 4 身份验证]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/aws-sigv4/) |
| `google_cloud` | Google Cloud Vertex AI | [Google Cloud 身份验证]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/google-cloud/) |

`aws_sigv4` 和 `google_cloud` 协议会为您生成并刷新短期访问令牌，因此您无需手动提供或轮换令牌。`http` 协议传递您提供的凭证，通常是令牌，如 API 密钥。要查找您的平台和模型的协议，请参阅 [OpenSearch 提供的连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/supported-connectors/)。

需要双向 TLS (mTLS) 的端点接受客户端证书而不是令牌。这仅适用于使用 `http` 协议的连接器。有关更多信息，请参阅[客户端证书身份验证]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/http-authentication/#client-certificate-authentication)。

## 后续步骤

- 有关所有连接器字段（包括 `client_config` 对象）的描述，请参阅[创建连接器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/create-connector/#request-body-fields)。
- 要更改现有连接器的凭证，请参阅[更新连接器凭证]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/#updating-connector-credentials)。
