---
layout: default
title: 获取控制器
parent: 控制器 API
grand_parent: ML Commons API
nav_order: 20
---

# 获取控制器
**2.12 版本引入**
{: .label .label-purple }

使用此 API 通过模型 ID 检索模型控制器的信息。

### 路径和 HTTP 方法

```json
GET /_plugins/_ml/controllers/<model_id>
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `model_id` | 字符串 | 要检索控制器的模型的模型 ID。 |

#### 请求示例

```json
GET /_plugins/_ml/controllers/T_S-cY0BKCJ3ot9qr0aP
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "model_id": "T_S-cY0BKCJ3ot9qr0aP",
  "user_rate_limiter": {
    "user1": {
      "limit": "4",
      "unit": "MINUTES"
    },
    "user2": {
      "limit": "4",
      "unit": "MINUTES"
    }
  }
}
```

如果模型没有定义控制器，OpenSearch 将返回错误：

```json
{
  "error": {
    "root_cause": [
      {
        "type": "status_exception",
        "reason": "Failed to find model controller with the provided model ID: T_S-cY0BKCJ3ot9qr0aP"
      }
    ],
    "type": "status_exception",
    "reason": "Failed to find model controller with the provided model ID: T_S-cY0BKCJ3ot9qr0aP"
  },
  "status": 404
}
```

## 响应字段

有关响应字段的描述，请参阅[创建控制器 API 请求字段]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/controller-apis/create-controller#request-fields)。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:admin/opensearch/ml/controllers/get`。