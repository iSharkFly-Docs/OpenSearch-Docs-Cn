---
layout: default
title: 获取工作流
parent: 工作流 API
nav_order: 20
---

# 获取工作流

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
{: .warning}

Get Workflow API 检索工作流模板。

## 路径和 HTTP 方法

```json
GET /_plugins/_flow_framework/workflow/<workflow_id>
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `workflow_id` | String | 要检索的工作流的 ID。必需。 |

#### 示例请求

```json
GET /_plugins/_flow_framework/workflow/8xL8bowB8y25Tqfenm50
```
{% include copy-curl.html %}

#### 示例响应

要以 YAML 格式检索模板，请在请求头中指定 `Content-Type: application/yaml`：

```bash
curl -XGET "http://localhost:9200/_plugins/_flow_framework/workflow/8xL8bowB8y25Tqfenm50" -H 'Content-Type: application/yaml'
```

要以 JSON 格式检索模板，请在请求头中指定 `Content-Type: application/json`：

```bash
curl -XGET "http://localhost:9200/_plugins/_flow_framework/workflow/8xL8bowB8y25Tqfenm50" -H 'Content-Type: application/json'
```

OpenSearch 响应存储的模板，其内容与[创建工作流]({{site.url}}{{site.baseurl}}/automating-configurations/api/create-workflow/)请求的正文相同。返回模板中字段的顺序可能与原始模板不完全匹配，但功能相同。
