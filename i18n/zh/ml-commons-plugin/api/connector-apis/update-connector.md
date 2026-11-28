---
layout: default
title: 更新连接器
parent: 连接器 API
grand_parent: ML Commons API
nav_order: 27
---

# 更新连接器
**2.12 版本引入**
{: .label .label-purple }

使用此 API 根据 `model_ID` 更新独立连接器。要更新在特定模型中创建的连接器，请使用[更新模型 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/update-model/)。

在更新独立连接器之前，您必须取消部署使用该连接器的所有模型。有关取消部署模型的信息，请参阅[取消部署模型 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/undeploy-model/)。
{: .note}

使用此 API，您可以更新[请求字段](#request-fields)部分中列出的连接器字段，并向连接器添加可选字段。您无法使用此 API 从连接器中删除字段。

有关此 API 的用户访问权限信息，请参阅[模型访问控制注意事项]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/index/#model-access-control-considerations)。

## 路径和 HTTP 方法

```json
PUT /_plugins/_ml/connectors/<connector_id>
```

## 请求字段

下表列出了可更新的字段。有关所有连接器字段的更多信息，请参阅[蓝图配置参数]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/blueprints#configuration-parameters)。

| 字段 | 数据类型 | 描述 |
| :---  | :--- | :--- |
| `name` | 字符串 | 连接器的名称。 |
| `description` | 字符串 | 连接器的描述。 |
| `version` | 整数 | 连接器的版本。 |
| `protocol` | 字符串 | 连接的协议。对于 AWS 服务（如 Amazon SageMaker 和 Amazon Bedrock），使用 `aws_sigv4`。对于所有其他服务，使用 `http`。 |
| `parameters` | JSON 对象 | 默认连接器参数，包括 `endpoint` 和 `model`。此字段中包含的任何参数都可以被预测请求中指定的参数覆盖。 |
| `credential` | JSON 对象 | 定义连接到所选端点所需的任何凭证变量。ML Commons 使用 **AES/GCM/NoPadding** 对称加密来加密您的凭证。当首次连接到集群时，OpenSearch 会创建一个随机的 32 字节加密密钥，并持久化在 OpenSearch 的系统索引中。因此，您不需要手动设置加密密钥。 |
| `actions` | JSON 数组 | 定义可在连接器中运行的操作。如果您是创建连接的管理员，请添加所需连接的[蓝图]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/blueprints/)。 |
| `backend_roles` | JSON 数组 | OpenSearch 后端角色列表。有关设置后端角色的更多信息，请参阅[为用户分配后端角色]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control#assigning-backend-roles-to-users)。 |
| `access_mode` | 字符串 | 设置模型的访问模式，可以是 `public`、`restricted` 或 `private`。默认值为 `private`。有关 `access_mode` 的更多信息，请参阅[模型组]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control#model-groups)。 |

#### 请求示例

```json
PUT /_plugins/_ml/connectors/u3DEbI0BfUsSoeNTti-1
{
  "description": "The connector to public OpenAI model service for GPT 3.5"
}
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "_index": ".plugins-ml-connector",
  "_id": "u3DEbI0BfUsSoeNTti-1",
  "_version": 2,
  "result": "updated",
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 2,
  "_primary_term": 1
}
```