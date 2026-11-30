---
layout: default
title: 动态标头替换
has_children: false
nav_order: 70
parent: 连接器
grand_parent: 连接到外部托管的模型
great_grand_parent: 集成 ML 模型
---

# 动态标头替换
**3.7 版本引入**
{: .label .label-purple }

默认情况下，连接器标头在连接器创建时解析一次。动态连接器标头允许您在标头值中使用 `${parameters.*}` 占位符，以便在预测时替换每个请求的值。这对于将请求范围的元数据（如事务 ID、关联 ID 或跟踪令牌）传递给外部托管的模型端点很有用。

## 配置动态标头

要配置动态标头，请在连接器的 `actions[].headers` 字段中使用 `${parameters.*}` 占位符定义标头。您可以选择在顶级 `parameters` 字段中为参数设置默认值。

以下示例使用占位符端点 `api.example.com`。连接器 URL 必须与 `plugins.ml_commons.trusted_connector_endpoints_regex` 中的模式匹配，因此请将端点替换为您的模型端点或将其添加到受信任的端点。有关更多信息，请参阅[添加受信任的端点]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/#adding-trusted-endpoints)。

要创建包含动态标头的连接器，请发送以下请求：

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "My connector",
  "description": "Connector with dynamic headers",
  "version": 1,
  "protocol": "http",
  "parameters": {
    "endpoint": "api.example.com",
    "request_id": "default-request-id"
  },
  "credential": {
    "api_key": "test-api-key"
  },
  "actions": [{
    "action_type": "predict",
    "method": "POST",
    "url": "https://${parameters.endpoint}/predict",
    "headers": {
      "Authorization": "${credential.api_key}",
      "X-Test-Request-Id": "${parameters.request_id}"
    },
    "request_body": "{ \"input\": \"${parameters.input}\" }"
  }]
}
```
{% include copy-curl.html %}

在预测时，在 `_predict` 请求的 `parameters` 字段中传递运行时值：

```json
POST /_plugins/_ml/models/{model_id}/_predict
{
  "parameters": {
    "request_id": "request-123",
    "input": "hello world"
  }
}
```
{% include copy-curl.html %}

发送到远程端点的结果 HTTP 请求包括替换的标头：

```json
POST https://api.example.com/predict
Authorization: test-api-key
X-Test-Request-Id: request-123
```

如果未提供运行时值且未在连接器的 `parameters` 字段中设置默认值，则预测请求将被拒绝并返回 400 错误。要避免这种情况，请在连接器的 `parameters` 字段中为参数定义默认值。如果未提供运行时值，则使用默认值。

## 安全限制

以下标头不能包含 `${parameters.*}` 占位符。使用它们会在连接器创建或更新时返回 400 错误。请改用 `${credential.*}` 进行身份验证标头：

- 凭证标头：
  - `Authorization`
  - `Proxy-Authorization`
  - `Cookie`
  - `X-API-Key`
  - `X-Auth-Token`
  - `X-Auth-Header`

- IP 和主机欺骗标头：
  - `Host`
  - `X-Forwarded-Host`
  - `X-Forwarded-Server`
  - `X-Forwarded-For`
  - `Forwarded`
  - `X-Real-IP`
  - `X-Client-IP`
  - `CF-Connecting-IP`
  - `True-Client-IP`
  - `X-Originating-IP`

## 运行时验证

在替换之前，OpenSearch 会转义 `_predict` 请求中参数值中的特殊字符。运行时值中的换行符作为两个字符 `\n` 到达标头，其他控制字符作为转义序列（如 `\u0001`）到达。以下值在替换时不转义：

- `_predict` 请求的 `no_escape_params` 参数中列出的参数值
- 有效的 JSON 对象或数组的值
- 来自连接器的 `parameters` 字段的默认值

在预测时，在将请求发送到模型端点之前，会验证替换的标头值。标头未通过以下任何检查的预测请求将返回 400 错误：

- 包含回车符 (`\r`)、换行符 (`\n`) 或其他控制字符（`0x00–0x1F`，制表符除外，以及 `0x7F`）的标头值将被拒绝，以防止 HTTP 响应拆分。由于运行时值已转义，这仅适用于在不转义的情况下替换的值。
- 每个标头（包括其名称和值）不得超过 8 KB（8,192 个字符）。
- 所有标头名称和值的组合大小不得超过 64 KB（65,536 个字符）。

大小限制适用于转义值，因此转义序列计入它们。例如，运行时值中的 `"` 字符计为两个字符 (`\"`)。

## 后续步骤

- 有关所有连接器字段的描述，请参阅[创建连接器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/create-connector/#request-body-fields)。
- 有关向连接器提供身份验证凭证的信息，请参阅[连接器身份验证]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connector-authentication/)中您平台协议的身份验证方法。
