---
layout: default
title: 获取工作流步骤
parent: 工作流 API
nav_order: 50
---

# 获取工作流步骤

这是一个实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果你想提供反馈，请参阅相关的 [GitHub issue](https://github.com/opensearch-project/flow-framework/issues/475)。
{: .warning}

OpenSearch 通过使用验证模板来验证工作流，该模板列出了所有步骤所需的输入、生成的输出和所需的插件。例如，对于 `register_remote_model` 步骤，验证模板如下所示：

```json
{
  "register_remote_model": {
    "inputs": [
      "name",
      "connector_id"
    ],
    "outputs": [
      "model_id",
      "register_model_status"
    ],
    "required_plugins": [
      "opensearch-ml"
    ]
  }
}
```

Get Workflow Steps API 检索此文件。

## 路径和 HTTP 方法

```json
GET /_plugins/_flow_framework/workflow/_steps
```

#### 示例请求

```json
GET /_plugins/_flow_framework/workflow/_steps
```
{% include copy-curl.html %}


#### 示例响应

OpenSearch 响应包含步骤的验证模板。返回步骤中字段的顺序可能与原始 JSON 不完全匹配，但功能相同。

要以 YAML 格式检索模板，请在请求头中指定 `Content-Type: application/yaml`：

```bash
curl -XGET "http://localhost:9200/_plugins/_flow_framework/workflow/8xL8bowB8y25Tqfenm50" -H 'Content-Type: application/yaml'
```

要以 JSON 格式检索模板，请在请求头中指定 `Content-Type: application/json`：

```bash
curl -XGET "http://localhost:9200/_plugins/_flow_framework/workflow/8xL8bowB8y25Tqfenm50" -H 'Content-Type: application/json'
```
