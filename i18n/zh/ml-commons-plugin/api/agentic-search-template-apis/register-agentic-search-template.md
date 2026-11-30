---
layout: default
title: 注册代理搜索模板
parent: 代理搜索模板 API
grand_parent: ML API
nav_order: 10
---

# 注册代理搜索模板 API
**3.10 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想留下反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/opensearch-agent-server/issues/150)。
{: .warning}

使用此 API 为代理搜索注册存储的搜索模板。在注册之前，请使用[创建或更新存储脚本 API]({{site.url}}{{site.baseurl}}/api-reference/script-apis/create-stored-script/) 存储模板。

在注册期间，OpenSearch 读取存储的模板和索引映射，派生参数架构（除非您提供一个），并验证模板在填充所有参数和仅填充必需参数时都能呈现有效的 JSON。OpenSearch 会拒绝未通过此验证的模板。

## 端点

```json
POST /_plugins/_ml/agentic_search_templates
```

## 请求体字段

下表列出了可用的请求体字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`template_id` | String | 必需 | 使用 `PUT _scripts/<template_id>` 存储的搜索模板的 ID。也用作代理搜索模板 ID。
`index` | String | 必需 | 模板搜索的索引。[`SearchTemplateFillTool`]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agents-tools/tools/search-template-fill-tool/) 仅在此索引或解析为其中索引的别名或索引模式上使用该模板进行搜索。有关 OpenSearch 代理服务器如何使用此索引的信息，请参阅[在代理服务器中填充模板]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/agentic-search-templates/agent-server/#step-1-create-a-connector-to-the-agent-server)。
`description` | String | 可选 | 模板搜索内容的描述。用于在多个模板中进行选择。如果您同时省略 `description` 和 `param_schema`，OpenSearch 会尝试从模板派生描述。
`param_schema` | Object | 可选 | 参数架构。如果省略，OpenSearch 将从模板和索引映射派生它。如果提供，它将按发送的方式存储，并且每个参数都必须出现在模板中。请参阅[`param_schema` 对象](#the-param_schema-object)。

### param_schema 对象

`param_schema` 对象将每个模板参数映射到具有以下字段的对象。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`type` | String | 必需 | 参数类型。派生的架构使用 `string`、`number`、`boolean` 或 `array`。`array` 参数作为原始 JSON 字符串传递，必须使用三个大括号（`{% raw %}{{{param}}}{% endraw %}`）呈现。
`required` | Boolean | 可选 | LLM 是否必须提供参数。默认值为 `false`。
`enum` | Array | 可选 | 允许的值。每个值必须匹配 `type`：`number` 的数字、`boolean` 的布尔值，否则为字符串。对于名为 `field` 或 `sort_by` 的参数，或名称以 `_field` 结尾的参数，派生的架构从索引映射的字段名称中获取允许的值。当参数设置排序字段时，仅列出可排序字段；例如，省略 `text` 字段，但包括其 `keyword` 子字段。
`description` | String | 可选 | 向 LLM 描述参数。
`source` | String | 可选 | 当 `enum` 包含来自索引映射的字段名称时，在派生的架构中设置为 `mapping`。

## 示例请求：派生参数架构

```json
POST /_plugins/_ml/agentic_search_templates
{
  "template_id": "product_search",
  "index": "products",
  "description": "Product search by title with an optional category filter and an optional descending sort"
}
```
{% include copy-curl.html %}

## 示例请求：提供参数架构

```json
POST /_plugins/_ml/agentic_search_templates
{
  "template_id": "similar_search",
  "index": "products",
  "description": "Fuzzy search for products similar to a name",
  "param_schema": {
    "query_text": {
      "type": "string",
      "required": true,
      "description": "The product name to match. May contain misspellings."
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "template_id": "similar_search",
  "status": "created"
}
```

如果已注册具有相同 ID 的代理搜索模板，API 将返回 `409` 错误。如果不存在具有指定 ID 的存储脚本，API 将返回 `400` 错误。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:admin/opensearch/ml/agentic_search_templates/register`。由于 OpenSearch 以调用用户的身份读取存储的脚本和索引，因此您还需要对指定索引具有 `cluster:admin/script/get` 和 `indices:admin/get` 权限。

## 相关文档

- [填充搜索模板]({{site.url}}{{site.baseurl}}/vector-search/ai-search/agentic-search/agentic-search-templates/index/)
- [搜索模板]({{site.url}}{{site.baseurl}}/api-reference/search-apis/search-template/index/)
