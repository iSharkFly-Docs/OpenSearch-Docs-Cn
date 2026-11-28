---
layout: default
title: 执行代理
parent: 代理 API
grand_parent: ML Commons API
nav_order: 20
---

# 执行代理
**2.12 版本引入**
{: .label .label-purple }

这是一项实验性功能，不建议在生产环境中使用。有关功能进展的更新或如果您想提供反馈，请参阅相关的 [GitHub 问题](https://github.com/opensearch-project/ml-commons/issues/1161)。
{: .warning}

当执行代理时，它会运行配置的工具。

### 路径和 HTTP 方法

```json
POST /_plugins/_ml/agents/<agent_id>/_execute
```

## 请求字段

下表列出了可用的请求字段。

字段 | 数据类型 | 必需/可选 | 描述
:---  | :--- | :--- 
`parameters`| 对象 | 必需 | 代理所需的参数。
`parameters.verbose`| 布尔值 | 可选 | 提供详细输出。

#### 请求示例

```json
POST /_plugins/_ml/agents/879v9YwBjWKCe6Kg12Tx/_execute
{
  "parameters": {
    "question": "what's the population increase of Seattle from 2021 to 2023"
  }
}
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "inference_results": [
    {
      "output": [
        {
          "result": """ Based on the given context, the key information is:

The metro area population of Seattle in 2021 was 3,461,000.
The metro area population of Seattle in 2023 is 3,519,000.

To calculate the population increase from 2021 to 2023:

Population in 2023 (3,519,000) - Population in 2021 (3,461,000) = 58,000

Therefore, the population increase of Seattle from 2021 to 2023 is 58,000."""
        }
      ]
    }
  ]
}
```
