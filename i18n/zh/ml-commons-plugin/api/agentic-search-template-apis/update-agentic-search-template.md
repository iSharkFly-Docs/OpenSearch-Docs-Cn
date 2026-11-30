---
layout: default
title: 更新代理搜索模板
parent: 代理搜索模板 API
grand_parent: ML API
nav_order: 20
---

# 更新代理搜索模板 API
**3.10 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想留下反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/opensearch-agent-server/issues/150)。
{: .warning}

使用此 API 更新已注册的代理搜索模板的描述或参数架构。要更改查询本身，请更新存储的脚本。要更改模板搜索的索引，请删除模板并重新注册。

OpenSearch 代理服务器会将每个模板的参数架构缓存 60 秒，因此更新可能需要长达 60 秒才能到达代理服务器。

## 端点

```json
PUT /_plugins/_ml/agentic_search_templates/{template_id}
```

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`template_id` | String | 必需 | 要更新的代理搜索模板的 ID。

## 请求体字段

下表列出了可用的请求体字段。

字段 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`description` | String | 可选 | 模板搜索内容的描述。
`param_schema` | Object | 可选 | 对参数架构的更改。对于您指定的每个参数，您提供的字段将替换存储的字段，而其他字段保持不变。您不能添加不在存储架构中的参数。OpenSearch 在保存之前会根据模板验证合并的架构。请参阅[`param_schema` 对象]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-search-template-apis/register-agentic-search-template/#the-param_schema-object)。

## 示例请求

以下请求将为 `product_search` 模板派生的 `sort_by` 参数限制为 `price` 字段，并保持参数的其他字段不变：

```json
PUT /_plugins/_ml/agentic_search_templates/product_search
{
  "param_schema": {
    "sort_by": {
      "enum": ["price"]
    }
  }
}
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "_index": ".plugins-ml-agentic-search-templates",
  "_id": "product_search",
  "_version": 2,
  "result": "updated",
  "forced_refresh": true,
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 1,
  "_primary_term": 1
}
```

如果模板未注册，API 将返回 `404` 错误。如果合并的架构无效或模板无法使用它呈现有效的 JSON，API 将返回 `400` 错误。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:admin/opensearch/ml/agentic_search_templates/update`。
