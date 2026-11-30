---
layout: default
title: AWS 签名版本 4 身份验证
has_children: false
nav_order: 50
parent: 连接器
grand_parent: 连接到外部托管的模型
great_grand_parent: 集成 ML 模型
---

# AWS 签名版本 4 身份验证

使用 `aws_sigv4` 协议的连接器会使用 AWS 签名版本 4 对每个请求进行签名。AWS 服务（如 Amazon SageMaker、Amazon Bedrock、Amazon Comprehend 和 Amazon Textract）使用此协议。该协议使用您提供的凭证对每个请求进行签名，并添加所需的 `Authorization` 标头，因此您无需指定。

以下请求创建一个使用 `aws_sigv4` 协议的独立连接器。它显示了协议所需的 `credential` 和 `parameters` 字段。`url` 和 `request_body` 字段特定于您调用的服务和模型：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "sagemaker: embedding",
    "description": "Connector for a SageMaker embedding model",
    "version": 1,
    "protocol": "aws_sigv4",
    "credential": {
        "access_key": "<access_key>",
        "secret_key": "<secret_key>",
        "session_token": "<session_token>"
    },
    "parameters": {
        "region": "us-west-2",
        "service_name": "sagemaker"
    },
    "actions": [
        {
            "action_type": "predict",
            "method": "POST",
            "headers": {
                "content-type": "application/json"
            },
            "url": "https://runtime.sagemaker.${parameters.region}.amazonaws.com/endpoints/<endpoint_name>/invocations",
            "request_body": "[\"${parameters.inputs}\"]"
        }
    ]
}
```
{% include copy-curl.html %}

有关您的服务和模型的完整请求（包括 `url`、`request_body` 和任何处理函数），请参阅 [OpenSearch 提供的连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/supported-connectors/) 中您的平台和模型的蓝图。

## 请求体字段

当 `protocol` 设置为 `aws_sigv4` 时，`credential` 对象支持以下字段。

| 字段 | 数据类型 | 必需/可选 | 描述 |
|:---|:---|:---|:---|
| `access_key` | String | 必需 | AWS 账户的访问密钥。 |
| `secret_key` | String | 必需 | AWS 账户的秘密密钥。 |
| `session_token` | String | 可选 | AWS 账户的临时会话令牌。 |

当 `protocol` 设置为 `aws_sigv4` 时，`parameters` 对象支持以下字段。

| 字段 | 数据类型 | 必需/可选 | 描述 |
|:---|:---|:---|:---|
| `region` | String | 必需 | 托管服务的 AWS 区域。 |
| `service_name` | String | 必需 | 连接器调用的 AWS 服务的名称。 |

## 后续步骤

- 要查找您的服务和模型的蓝图，请参阅 [OpenSearch 提供的连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/supported-connectors/)。
- 要注册和部署使用此连接器的模型，请参阅[连接到外部托管的模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。
