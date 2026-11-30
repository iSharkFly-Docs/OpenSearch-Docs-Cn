---
layout: default
title: 删除代理搜索模板
parent: 代理搜索模板 API
grand_parent: ML API
nav_order: 50
---

# 删除代理搜索模板 API
**3.10 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想留下反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/opensearch-agent-server/issues/150)。
{: .warning}

使用此 API 删除已注册的代理搜索模板。删除代理搜索模板不会删除存储的脚本。

## 端点

```json
DELETE /_plugins/_ml/agentic_search_templates/{template_id}
```

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 必需/可选 | 描述
:--- | :--- | :--- | :---
`template_id` | String | 必需 | 要删除的代理搜索模板的 ID。

## 示例请求

```json
DELETE /_plugins/_ml/agentic_search_templates/similar_search
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "template_id": "similar_search",
  "status": "deleted"
}
```

如果模板未注册，API 将返回 `404` 错误。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:admin/opensearch/ml/agentic_search_templates/delete`。
