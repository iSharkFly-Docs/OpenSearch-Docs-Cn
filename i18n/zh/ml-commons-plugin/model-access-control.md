---
layout: default
title: 模型访问控制
parent: 集成机器学习模型
has_children: false
nav_order: 20
---

# 模型访问控制
**2.9 版本引入**
{: .label .label-purple }

您可以将安全插件与 ML Commons 结合使用，为非管理员用户管理对特定模型的访问。例如，组织中的一个部门可能希望限制其他部门的用户访问其模型。

为实现这一目的，用户被分配一个或多个[_后端角色_]({{site.url}}{{site.baseurl}}/security/access-control/index/)。后端角色不是在用户配置期间为单个用户分配单独的角色，而是提供了一种方法，通过在用户登录时为用户分配后端角色来将一组用户映射到某个角色。例如，用户可能被分配一个包含 `ml_full_access` 角色的 `IT` 后端角色，并拥有对所有 ML Commons 功能的完全访问权限。或者，其他用户可能被分配一个包含 `ml_readonly_access` 角色的 `HR` 后端角色，并被限制为对机器学习（ML）功能的只读访问。鉴于这种灵活性，后端角色可以提供对模型的更细粒度访问，并使将多个用户分配到某个角色比单独映射用户和角色更容易。

## ML Commons 角色

ML Commons 插件有两个保留角色：

- `ml_full_access`：授予对所有 ML 功能的完全访问权限，包括启动新的 ML 任务以及读取或删除模型。
- `ml_readonly_access`：授予对 ML 任务、已训练模型以及与模型集群相关的统计数据的只读访问权限。不授予启动或删除 ML 任务或模型的权限。

## 模型组

为了进行访问控制，模型被组织成_模型组_——特定模型的版本集合。与用户一样，模型组可以被分配一个或多个后端角色。同一模型的所有版本共享相同的模型名称并具有相同的后端角色。

当您创建新的模型组时，您被视为模型_所有者_。即使另一个用户向此模型组注册模型，您仍然是模型及其所有版本的所有者。当模型所有者创建模型组时，所有者可以为此模型组指定以下_访问模式_之一：

- `public`：所有有权访问集群的用户都可以访问此模型组。
- `private`：只有模型所有者或管理员用户可以访问此模型组。
- `restricted`：所有者、管理员用户或共享模型组后端角色之一的任何用户都可以访问此模型组中的任何模型。创建 `restricted` 模型组时，所有者必须将所有者的一个或多个后端角色附加到模型。

管理员可以访问集群中的所有模型组，无论其访问模式如何。
{: .note}

## 模型访问控制先决条件

在使用模型访问控制之前，您必须满足以下先决条件：

1. 在集群上启用安全插件。更多信息，请参阅 [OpenSearch 中的安全性]({{site.url}}{{site.baseurl}}/security/)。
2. 对于 `restricted` 模型组，确保管理员已[为用户分配后端角色](#为用户分配后端角色)。
3. 在集群上[启用模型访问控制](#启用模型访问控制)。

如果不满足任何先决条件，集群中的所有模型都将是 `public` 的，并且可以由任何有权访问集群的用户访问。
{: .note}

## 为用户分配后端角色

创建适当的后端角色并将这些角色分配给用户。后端角色通常来自 [LDAP 服务器]({{site.url}}{{site.baseurl}}/security/configuration/ldap/)或 [SAML 提供者]({{site.url}}{{site.baseurl}}/security/configuration/saml/)，但如果您使用内部用户数据库，可以使用 REST API [手动添加它们]({{site.url}}{{site.baseurl}}/security/access-control/api#create-user)。

只有管理员用户可以为用户分配后端角色。
{: .note}

分配后端角色时，请考虑以下两个用户的示例：`alice` 和 `bob`。

以下请求为用户 `alice` 分配 `analyst` 后端角色：

```json
PUT _plugins/_security/api/internalusers/alice
{
  "password": "alice",
  "backend_roles": [
    "analyst"
  ],
  "attributes": {}
}
```

下一个请求为用户 `bob` 分配 `human-resources` 后端角色：

```json
PUT _plugins/_security/api/internalusers/bob
{
  "password": "bob",
  "backend_roles": [
    "human-resources"
  ],
  "attributes": {}
}
```

最后，最后一个请求为 `alice` 和 `bob` 分配授予他们对 ML Commons 完全访问权限的角色：

```json
PUT _plugins/_security/api/rolesmapping/ml_full_access
{
  "backend_roles": [],
  "hosts": [],
  "users": [
    "alice",
    "bob"
  ]
}
```

如果 `alice` 创建了一个模型组并为其分配了 `analyst` 后端角色，`bob` 将无法访问此模型。

## 启用模型访问控制

您可以按如下方式动态启用模型访问控制：

```json
PUT _cluster/settings
{
  "transient": {
    "plugins.ml_commons.model_access_control_enabled": "true"
  }
}
```
{% include copy-curl.html %}

## 模型访问控制 API

模型访问控制通过模型组 API 实现。这些 API 包括注册、搜索、更新和删除模型组操作。

有关与模型访问控制相关的 API 信息，请参阅[模型组 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-group-apis/index/)。

## 隐藏模型
**2.12 版本引入**
{: .label .label-purple }

要对最终用户（包括集群管理员）隐藏模型详细信息，您可以注册一个_隐藏_模型。如果模型是隐藏的，非超级管理员用户无权调用任何[模型 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/index/)，除了对该模型的[预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/)。

只有超级管理员用户可以注册隐藏模型。隐藏模型可以是 OpenSearch 提供的预训练模型之一、您自己的自定义模型或外部托管的模型。要注册隐藏模型，您首先需要使用[管理员证书]({{site.url}}{{site.baseurl}}/security/configuration/tls/#configuring-admin-certificates)进行身份验证：

```bash
curl -k --cert ./kirk.pem --key ./kirk-key.pem -XGET 'https://localhost:9200/.opendistro_security/_search'
```

超级管理员用户创建的所有模型都会自动注册为隐藏模型。要注册隐藏模型，请向 `_register` 端点发送请求：

```bash
curl -k --cert ./kirk.pem --key ./kirk-key.pem -X POST 'https://localhost:9200/_plugins/_ml/models/_register' -H 'Content-Type: application/json' -d '
{
    "name": "OPENSEARCH_ASSISTANT_MODEL",
    "function_name": "remote",
    "description": "OpenSearch Assistant Model",
    "connector": {
        "name": "Bedrock Claude Connector",
        "description": "The connector to Bedrock Claude",
        "version": 1,
        "protocol": "aws_sigv4",
        "parameters": {
          "region": "us-east-1",
          "service_name": "bedrock"
        },
        "credential": {
            "access_key": "<YOUR_ACCESS_KEY>",
            "secret_key": "<YOUR_SECRET_KEY>",
            "session_token": "<YOUR_SESSION_TOKEN>"
        },
        "actions": [
           {
            "action_type": "predict",
            "method": "POST",
            "headers": {
                "content-type": "application/json"
            },
            "url": "https://bedrock-runtime.us-east-1.amazonaws.com/model/anthropic.claude-v2/invoke",
            "request_body": "{\"prompt\":\"\\n\\nHuman: ${parameters.inputs}\\n\\nAssistant:\",\"max_tokens_to_sample\":300,\"temperature\":0.5,\"top_k\":250,\"top_p\":1,\"stop_sequences\":[\"\\\\n\\\\nHuman:\"]}"
          }
       ]
    }
}'
```
{% include copy.html %}

注册隐藏模型后，只有超级管理员可以对模型调用操作，包括部署、取消部署、删除和获取 API 操作。例如，要部署隐藏模型，请发送以下请求。在此请求中，`q7wLt4sBaDRBsUkl9BJV` 是模型 ID：

```json
curl -k --cert ./kirk.pem --key ./kirk-key.pem -X POST 'https://localhost:9200/_plugins/_ml/models/q7wLt4sBaDRBsUkl9BJV/_deploy'
```
{% include copy.html %}

隐藏模型的 `model_id` 是模型 `name`。隐藏模型包含一个设置为 `true` 的 `is_hidden` 参数。您无法更改隐藏模型的 `is_hidden` 参数。

管理员用户可以通过更新模型的后端角色来更改对模型的访问权限。
