---
layout: default
title: 获取管道
nav_order: 12
redirect_from:
  - /opensearch/rest-api/ingest-apis/get-ingest/
  - /api-reference/ingest-apis/get-ingest/
---

# 获取管道
**1.0 版本引入**
{: .label .label-purple }

使用获取摄取管道 API 操作检索有关管道的所有信息。

## 检索所有管道的信息

以下示例请求返回有关所有摄取管道的信息：

```json
GET _ingest/pipeline/
```
{% include copy-curl.html %}

## 检索特定管道的信息

以下示例请求返回有关特定管道的信息，本例中为 `my-pipeline`：

```json
GET _ingest/pipeline/my-pipeline
```
{% include copy-curl.html %}

响应包含管道信息：

```json
{
  "my-pipeline": {
    "description": "此管道处理学生数据",
    "processors": [
      {
        "set": {
          "description": "将毕业年份设置为 2023",
          "field": "grad_year",
          "value": 2023
        }
      },
      {
        "set": {
          "description": "将 graduated 设置为 true",
          "field": "graduated",
          "value": true
        }
      },
      {
        "uppercase": {
          "field": "name"
        }
      }
    ]
  }
}
```
