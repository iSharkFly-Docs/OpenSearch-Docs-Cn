---
layout: default
title: 创建控制器
parent: 控制器 API
grand_parent: ML Commons API
nav_order: 10
---

# 创建或更新控制器
**2.12 版本引入**
{: .label .label-purple }

使用此 API 为模型创建或更新控制器。一个模型可能由多个用户共享。控制器设置用户对模型进行[预测 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/train-predict/predict/) 调用次数的速率限制。控制器由针对不同用户的一组速率限制器组成。

只有在注册模型并获得模型 ID 后，才能为模型创建控制器。
{: .tip}

POST 方法创建新控制器。PUT 方法更新现有控制器。

要了解如何为所有用户在模型级别设置速率限制，请参阅[更新模型 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/update-model/)。速率限制设置为模型级别限制或用户级别限制中更严格的那个。例如，如果模型级别限制是每分钟 2 个请求，而用户级别限制是每分钟 4 个请求，则整体限制将设置为每分钟 2 个请求。

## 路径和 HTTP 方法

```json
POST /_plugins/_ml/controllers/<model_id>
PUT /_plugins/_ml/controllers/<model_id>
```
{% include copy-curl.html %}

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 描述
:--- | :--- | :---
`model_id` | 字符串 | 要设置速率限制的模型的模型 ID。必需。

## 请求字段

下表列出了可用的请求字段。

字段 | 数据类型 | 必需/可选 | 描述
:---  | :--- | :--- | :---
`user_rate_limiter`| 对象 | 必需 | 限制用户对模型调用预测 API 的次数。有关更多信息，请参阅[速率限制推理调用]({{site.url}}{{site.baseurl}}/ml-commons-plugin/integrating-ml-models/#rate-limiting-inference-calls)。

`user_rate_limiter` 对象包含每个用户的对象，按用户名指定。用户对象包含以下字段。

字段 | 数据类型 | 描述
:---  | :--- | :--- 
`limit` | 整数 | 用户每 `unit` 时间内对模型调用预测 API 的最大次数。默认情况下，预测 API 调用次数没有限制。一旦设置了限制，就无法将其重置为无限制。作为替代方案，您可以指定一个高限制值和一个小时间单位，例如每纳秒 1 个请求。
`unit` | 字符串 | 速率限制器的时间单位。有效值为 `DAYS`、`HOURS`、`MICROSECONDS`、`MILLISECONDS`、`MINUTES`、`NANOSECONDS` 和 `SECONDS`。


#### 请求示例：创建控制器

```json
POST _plugins/_ml/controllers/mtw-ZI0B_1JGmyB068C0
{
  "user_rate_limiter": {
    "user1": {
      "limit": 4,
      "unit": "MINUTES"
    },
    "user2": {
      "limit": 4,
      "unit": "MINUTES"
    }
  }
}
```
{% include copy-curl.html %}

#### 响应示例

```json
{
  "model_id": "mtw-ZI0B_1JGmyB068C0",
  "status": "CREATED"
}
```

#### 请求示例：更新单个用户的速率限制

要更新 `user1` 的限制，请发送 PUT 请求并指定更新的信息：

```json
PUT _plugins/_ml/controllers/mtw-ZI0B_1JGmyB068C0
{
  "user_rate_limiter": {
    "user1": {
      "limit": 6,
      "unit": "MINUTES"
    }
  }
}
```
{% include copy-curl.html %}

这将仅更新 `user1` 对象，保持所有其他用户限制不变：

```json
{
  "model_id": "mtw-ZI0B_1JGmyB068C0",
  "user_rate_limiter": {
    "user1": {
      "limit": "6",
      "unit": "MINUTES"
    },
    "user2": {
      "limit": "4",
      "unit": "MINUTES"
    }
  }
}
```

#### 响应示例

```json
{
  "_index": ".plugins-ml-controller",
  "_id": "mtw-ZI0B_1JGmyB068C0",
  "_version": 2,
  "result": "updated",
  "forced_refresh": true,
  "_shards": {
    "total": 2,
    "successful": 2,
    "failed": 0
  },
  "_seq_no": 1,
  "_primary_term": 1
}
```

#### 请求示例：删除单个用户的速率限制

要删除 `user2` 的限制，请发送包含所有其他用户限制的 POST 请求： 

```json
POST _plugins/_ml/controllers/mtw-ZI0B_1JGmyB068C0
{
  "user_rate_limiter": {
    "user1": {
      "limit": 6,
      "unit": "MINUTES"
    }
  }
}
```
{% include copy-curl.html %}

这将用新信息覆盖控制器：

```json
{
  "model_id": "mtw-ZI0B_1JGmyB068C0",
  "user_rate_limiter": {
    "user1": {
      "limit": "6",
      "unit": "MINUTES"
    }
  }
}
```

#### 响应示例

```json
{
  "_index": ".plugins-ml-controller",
  "_id": "mtw-ZI0B_1JGmyB068C0",
  "_version": 2,
  "result": "updated",
  "forced_refresh": true,
  "_shards": {
    "total": 2,
    "successful": 2,
    "failed": 0
  },
  "_seq_no": 1,
  "_primary_term": 1
}
```

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:admin/opensearch/ml/controllers/create` 和 `cluster:admin/opensearch/ml/controllers/update`。