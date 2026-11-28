---
layout: default
title: 创建连接器
parent: 连接器 API
grand_parent: ML Commons API
nav_order: 10
---

# 创建连接器

创建独立连接器。有关更多信息，请参阅[连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/)。

## 路径和 HTTP 方法

```json
POST /_plugins/_ml/connectors/_create
```

## 请求字段

有关请求字段列表，请参阅[蓝图配置参数]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/blueprints#configuration-parameters)。

#### 请求示例

要创建独立连接器，请向 `connectors/_create` 端点发送请求，并提供[连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/blueprints/)中描述的所有参数：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "OpenAI Chat Connector",
    "description": "The connector to public OpenAI model service for GPT 3.5",
    "version": 1,
    "protocol": "http",
    "parameters": {
        "endpoint": "api.openai.com",
        "model": "gpt-3.5-turbo"
    },
    "credential": {
        "openAI_key": "..."
    },
    "actions": [
        {
            "action_type": "predict",
            "method": "POST",
            "url": "https://${parameters.endpoint}/v1/chat/completions",
            "headers": {
                "Authorization": "Bearer ${credential.openAI_key}"
            },
            "request_body": "{ \"model\": \"${parameters.model}\", \"messages\": ${parameters.messages} }"
        }
    ]
}
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "connector_id": "a1eMb4kBJ1eYAeTMAljY"
}
```