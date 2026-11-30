---
layout: default
title: 列出代理搜索模板
parent: 代理搜索模板 API
grand_parent: ML API
nav_order: 40
---

# 列出代理搜索模板 API
**3.10 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想留下反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/opensearch-agent-server/issues/150)。
{: .warning}

使用此 API 列出已注册的代理搜索模板。

## 端点

```json
GET /_plugins/_ml/agentic_search_templates
```

## 查询参数

下表列出了可用的查询参数。

参数 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`from` | Integer | 可选 | 分页的起始索引。必须为非负数。默认值为 `0`。
`size` | Integer | 可选 | 要返回的最大模板数量。有效值为 1–1000。默认值为 `10`。

## 示例请求

```json
GET /_plugins/_ml/agentic_search_templates?from=0&size=10
```
{% include copy-curl.html %}

## 示例响应

以下响应列出了一个已注册的模板：

```json
{
  "total": 1,
  "templates": [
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
  ]
}
```

## 响应体字段

下表列出了所有响应体字段。

字段 | 数据类型 | 描述
:--- | :--- | :---
`total` | Long | 已注册模板的总数。
`templates` | Array | 请求页面上的模板。每个模板包含[获取代理搜索模板 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-search-template-apis/get-agentic-search-template/#response-body-fields) 中描述的字段。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:admin/opensearch/ml/agentic_search_templates/list`。
