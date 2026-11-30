---
layout: default
title: HTTP 身份验证
has_children: false
nav_order: 40
parent: 连接器
grand_parent: 连接到外部托管的模型
great_grand_parent: 集成 ML 模型
---

# HTTP 身份验证

使用 `http` 协议的连接器使用连接器的 `credential` 对象中的值对外部托管的模型进行身份验证。大多数端点接受令牌（如 API 密钥），连接器在请求标头中传递该令牌。需要双向 TLS (mTLS) 的端点接受客户端证书。

## 令牌身份验证

要使用令牌进行身份验证，请在 `credential` 对象中提供令牌，并使用 `${credential.*}` 占位符从请求标头引用它。字段名称是任意的 --- 您的平台的蓝图指定要使用的名称，例如 `openAI_key` 或 `cohere_key`：

```json
POST /_plugins/_ml/connectors/_create
{
    "name": "OpenAI Chat Connector",
    "description": "The connector to public OpenAI model service for gpt-4o-mini",
    "version": 1,
    "protocol": "http",
    "parameters": {
        "endpoint": "api.openai.com",
        "model": "gpt-4o-mini"
    },
    "credential": {
        "openAI_key": "<openai_key>"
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

有关您的平台期望的令牌字段名称和标头格式，请参阅 [OpenSearch 提供的连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/supported-connectors/)中您的平台和模型的蓝图。

## 客户端证书身份验证
**3.9 版本引入**
{: .label .label-purple }

客户端证书身份验证（也称为双向 TLS (mTLS)）允许连接器在连接到外部托管的模型时提供客户端证书。连接的双方在 TLS 握手期间相互验证：端点使用服务器证书证明其身份，连接器使用客户端证书证明其身份。当模型端点需要客户端证书而不是在请求标头中传递的令牌时，请使用 mTLS。

要启用 mTLS，请在连接器的 `client_config` 对象中将 `mutual_tls_enabled` 设置为 `true`，并在连接器的 `credential` 对象中提供证书材料。

### 请求体字段

当 `mutual_tls_enabled` 设置为 `true` 时，`credential` 对象支持以下证书字段。提供证书内容本身，可以是将换行符转义为 `\n` 的 PEM 文本，也可以是 Base64 编码的内容；不支持文件路径。OpenSearch 以与任何其他凭证相同的方式加密这些字段，并使它们在每个节点上可用，因此您无需将证书文件复制到各个节点。

| 字段  | 数据类型 | 必需/可选 | 描述 |
|:---|:---|:---|:---|
| `client_cert_pem` | String | 当 `keystore_type` 为 `PEM` 时必需 | PEM 格式的客户端证书。要提供由中间证书颁发机构 (CA) 颁发的证书，请包括完整的链，首先按叶证书排序。 |
| `client_key_pem` | String | 当 `keystore_type` 为 `PEM` 时必需 | PEM 格式的客户端私钥。必须是未加密的 PKCS #8 密钥（`-----BEGIN PRIVATE KEY-----`）；不支持 PKCS #1 密钥。 |
| `client_cert_pkcs12` | String | 当 `keystore_type` 为 `PKCS12` 时必需 | 包含客户端证书和私钥的 Base64 编码的 PKCS12 密钥库。 |
| `keystore_password` | String | 可选 | 保护 PKCS12 密钥库的密码。对于没有密码的密钥库，请省略它。 |
| `ca_cert_pem` | String | 可选 | PEM 格式的一个或多个 CA 证书，用于验证端点的服务器证书。接受中间证书和根证书的捆绑包。如果省略，则使用 Java 默认信任库。当端点使用私有 CA 时提供此字段。 |

`mutual_tls_enabled` 和 `keystore_type` 字段属于连接器的 `client_config` 对象。有关两者的描述，请参阅 [client_config 对象]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/create-connector/#the-client_config-object)。

### 先决条件

在配置 mTLS 之前，请确保满足以下要求：

- 在集群上启用客户端证书身份验证。它默认情况下处于禁用状态，将 `mutual_tls_enabled` 设置为 `true` 的连接器请求将被拒绝并返回 `403` 错误，直到您启用它。要启用它，请将 `plugins.ml_commons.connector.mutual_tls_enabled` 集群设置设置为 `true`：

  ```json
  PUT /_cluster/settings
  {
    "persistent": {
      "plugins.ml_commons.connector.mutual_tls_enabled": true
    }
  }
  ```
  {% include copy-curl.html %}

- 连接器使用 `http` 协议。有关更多信息，请参阅[限制](#restrictions)。
- 端点 URL 与受信任的端点匹配。有关更多信息，请参阅[添加受信任的端点]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index#adding-trusted-endpoints)。
- PEM 格式的私钥未加密且使用 PKCS #8 编码（`-----BEGIN PRIVATE KEY-----`）。不支持 PKCS #1 密钥（`-----BEGIN RSA PRIVATE KEY-----`）。要将 PKCS #1 密钥转换为 PKCS #8，请使用以下命令：

```bash
openssl pkcs8 -topk8 -inform PEM -outform PEM -nocrypt -in rsa_key.pem -out pkcs8_key.pem
```
{% include copy.html %}

Base64 编码的 PEM 值会自动检测和解码。由于 Base64 编码避免了手动转义换行符，因此它是多行证书的更方便选项。要对证书或密钥进行 Base64 编码，请使用以下命令：

```bash
base64 -i client-cert.pem
```
{% include copy.html %}

### 使用 PEM 证书

要使用 PEM 证书和私钥进行身份验证，请将 `keystore_type` 设置为 `PEM` 并提供 `client_cert_pem` 和 `client_key_pem`：

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "Externally hosted model connector with mutual TLS",
  "description": "A connector that authenticates using a client certificate",
  "version": 1,
  "protocol": "http",
  "parameters": {
    "endpoint": "api.example.com"
  },
  "credential": {
    "client_cert_pem": "<BASE64-ENCODED CLIENT CERTIFICATE>",
    "client_key_pem": "<BASE64-ENCODED PRIVATE KEY>",
    "ca_cert_pem": "<BASE64-ENCODED CA CERTIFICATE>"
  },
  "client_config": {
    "mutual_tls_enabled": true,
    "keystore_type": "PEM"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "url": "https://${parameters.endpoint}/predict",
      "headers": {
        "content-type": "application/json"
      },
      "request_body": "{ \"input\": \"${parameters.input}\" }"
    }
  ]
}
```
{% include copy-curl.html %}

由于 `PEM` 是默认值，因此在使用 PEM 证书时可以省略 `keystore_type`。
{: .note}

### 使用 PKCS12 密钥库

要使用 PKCS12 密钥库进行身份验证，请将 `keystore_type` 设置为 `PKCS12` 并在 `client_cert_pkcs12` 中提供 Base64 编码的密钥库。PKCS12 密钥库是二进制的，因此必须始终进行 Base64 编码：

```json
POST /_plugins/_ml/connectors/_create
{
  "name": "Externally hosted model connector with a PKCS12 keystore",
  "description": "A connector that authenticates using a client certificate",
  "version": 1,
  "protocol": "http",
  "parameters": {
    "endpoint": "api.example.com"
  },
  "credential": {
    "client_cert_pkcs12": "<BASE64-ENCODED PKCS12 KEYSTORE>",
    "keystore_password": "<KEYSTORE PASSWORD>",
    "ca_cert_pem": "<BASE64-ENCODED CA CERTIFICATE>"
  },
  "client_config": {
    "mutual_tls_enabled": true,
    "keystore_type": "PKCS12"
  },
  "actions": [
    {
      "action_type": "predict",
      "method": "POST",
      "url": "https://${parameters.endpoint}/predict",
      "headers": {
        "content-type": "application/json"
      },
      "request_body": "{ \"input\": \"${parameters.input}\" }"
    }
  ]
}
```
{% include copy-curl.html %}

要从现有的 PEM 证书和密钥创建 PKCS12 密钥库并对其进行 Base64 编码，请使用以下命令：

```bash
openssl pkcs12 -export -in client-cert.pem -inkey client-key.pem -out client.p12 -name client
base64 -i client.p12
```
{% include copy.html %}

### 证书链和自定义 CA 证书

如果您的客户端证书由中间证书颁发机构 (CA) 颁发，请在 `client_cert_pem` 中包含完整的链。首先按叶排序链，然后是每个颁发的中间证书，以便每个证书由其后面的证书颁发。错序的链将被拒绝，并显示标识所涉及证书的错误。

`ca_cert_pem` 字段是可选的，它控制如何验证端点的服务器证书：

- 如果您提供 `ca_cert_pem`，OpenSearch 仅根据它包含的证书验证服务器证书。该字段接受捆绑包，因此您可以包括中间证书和根证书。当端点使用私有 CA 时提供此字段。
- 如果省略 `ca_cert_pem`，OpenSearch 将根据 Java 默认信任库验证服务器证书。

由于私有 CA 通常不存在于默认信任库中，请提供 `ca_cert_pem` 而不是将 `skip_ssl_verification` 设置为 `true`。启用 mTLS 时会拒绝跳过验证。
{: .important}

### 轮换证书

要轮换即将到期的证书，请在更新请求中发送新的证书材料，如[更新连接器凭证]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/#updating-connector-credentials)中所述。您无需取消部署模型或重新启动任何节点。

OpenSearch 检测到更改并为后续预测请求构建新的 HTTP 客户端。被替换的客户端在宽限期后关闭，因此已在进行中的请求针对先前的证书完成。

### 限制

以下限制适用于客户端证书身份验证：

- mTLS 仅适用于使用 `http` 协议的连接器，不适用于流式请求。创建使用另一个协议（如 `aws_sigv4`）且 `mutual_tls_enabled` 设置为 `true` 的连接器会返回 `400` 错误。
- `skip_ssl_verification` 和 `mutual_tls_enabled` 不能都设置为 `true`。禁用服务器证书验证会删除双向 TLS 的双向部分，因此请提供 `ca_cert_pem` 以根据私有 CA 验证服务器证书。
- 启用 mTLS 时，`credential` 对象不能包含 `api_key`。OpenSearch 强制执行仅证书身份验证并拒绝混合身份验证方法。
- 证书字段不支持文件路径。提供证书内容本身。
- 证书材料以及前面的 `skip_ssl_verification` 和 `api_key` 限制在第一个预测请求时验证。具有无效证书配置的连接器已成功创建，并在首次使用时失败。

## 后续步骤

- 要查找您的平台和模型的蓝图，请参阅 [OpenSearch 提供的连接器蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/supported-connectors/)。
- 要注册和部署使用此连接器的模型，请参阅[连接到外部托管的模型]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/index/)。
- 有关所有连接器字段（包括 `client_config` 对象）的描述，请参阅[创建连接器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/create-connector/#request-body-fields)。
