---
layout: default
title: 获取代理搜索模板
parent: 代理搜索模板 API
grand_parent: ML API
nav_order: 30
---

# 获取代理搜索模板 API
**3.10 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想留下反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/opensearch-agent-server/issues/150)。
{: .warning}

使用此 API 检索已注册的代理搜索模板，包括其参数架构。

## 端点

```json
GET /_plugins/_ml/agentic_search_templates/{template_id}
```

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`template_id` | String | 必需 | 要检索的代理搜索模板的 ID。

## 示例请求

```json
GET /_plugins/_ml/agentic_search_templates/similar_search
```
{% include copy-curl.html %}

## 示例响应

以下响应是在[注册代理搜索模板 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-search-template-apis/register-agentic-search-template/#example-request-provide-the-parameter-schema) 示例中使用提供的参数架构注册的模板的响应：

```json
{
  "template_id": "similar_search",
  "index_binding": "products",
  "description": "Fuzzy search for products similar to a name",
  "param_schema": {
    "query_text": {
      "type": "string",
      "required": true,
      "description": "The product name to match. May contain misspellings."
    }
  },
  "created_time": 1792716795385,
  "last_updated_time": 1792716795385
}
```

如果模板未注册，API 将返回 `404` 错误。

## 响应体字段

下表列出了所有响应体字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`template_id` | String | 代理搜索模板 ID，也是存储脚本 ID。
`index_binding` | String | 模板搜索的索引。
`description` | String | 模板描述（如果提供或派生）。
`param_schema` | Object | 参数架构。请参阅[`param_schema` 对象]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-search-template-apis/register-agentic-search-template/#the-param_schema-object)。
`created_time` | Long | 模板注册的时间（以纪元毫秒为单位）。
`last_updated_time` | Long | 模板最后更新的时间（以纪元毫秒为单位）。
`created_by` | String | 注册模板的用户。仅在启用安全插件时才存在。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:admin/opensearch/ml/agentic_search_templates/get`。
