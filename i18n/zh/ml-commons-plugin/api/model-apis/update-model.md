---
layout: default
title: 更新模型
parent: 模型 API
grand_parent: ML Commons API
nav_order: 40
---

# 更新模型
**2.12 版本引入**
{: .label .label-purple }

根据 `model_ID` 更新模型。

有关此 API 的用户访问权限信息，请参阅[模型访问控制注意事项]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/index/#model-access-control-considerations)。

## 路径和 HTTP 方法

```json
PUT /_plugins/_ml/models/<model_id>
```

## 请求字段

下表列出了可更新的字段。并非所有请求字段都适用于所有模型。要确定该字段是否适用于你的模型类型，请参阅[注册模型 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model/)。

字段 | 数据类型 | 描述
:---  | :--- | :--- 
`connector` | 对象 | 包含托管在第三方平台上的模型的连接器规范。有关更多信息，请参阅[为特定模型创建连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/#creating-a-connector-for-a-specific-model)。有关连接器中可更新字段的信息，请参阅[更新连接器 API 请求字段]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/connector-apis/update-connector/#request-fields)。
`connector_id` | 可选 | 托管在第三方平台上的模型的独立连接器的连接器 ID。有关更多信息，请参阅[独立连接器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/remote-models/connectors/#creating-a-standalone-connector)。要更新独立连接器，你必须取消部署模型、更新连接器，然后重新部署模型。
`description` | 字符串 | 模型描述。 
`is_enabled`| 布尔值 | 指定模型是否启用。禁用模型会使其无法用于预测 API 请求，无论模型的部署状态如何。默认值为 `true`。
`model_config` | 对象 | 模型的配置，包括 `model_type`、`embedding_dimension` 和 `framework_type`。`all_config` 是一个可选的 JSON 字符串，包含所有模型配置。有关更多信息，请参阅 [`model_config` 对象]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/register-model#the-model_config-object)。 |
`model_group_id` | 字符串 | 要将此模型注册到的模型组的模型组 ID。 
`name`| 字符串 | 模型名称。 
`rate_limiter` | 对象 | 限制任何用户调用模型预测 API 的次数。有关更多信息，请参阅[限制推理调用速率]({{site.url}}{{site.baseurl}}/ml-commons-plugin/integrating-ml-models/#rate-limiting-inference-calls)。
`rate_limiter.limit` | 整数 | 任何用户在每个时间 `unit` 内调用模型预测 API 的最大次数。默认情况下，预测 API 调用次数没有限制。一旦设置了限制，就无法将其重置为无限制。作为替代方案，你可以指定一个较大的限制值和一个较小的时间单位，例如每纳秒 1 个请求。
`rate_limiter.unit` | 字符串 | 速率限制器的时间单位。有效值为 `DAYS`、`HOURS`、`MICROSECONDS`、`MILLISECONDS`、`MINUTES`、`NANOSECONDS` 和 `SECONDS`。

#### 示例请求：禁用模型

```json
PUT /_plugins/_ml/models/MzcIJX8BA7mbufL6DOwl
{
    "is_enabled": false
}
```
{% include copy-curl.html %}

#### 示例请求：限制模型的推理调用速率

以下请求将模型的预测 API 调用次数限制为每分钟 4 次：

```json
PUT /_plugins/_ml/models/T_S-cY0BKCJ3ot9qr0aP
{
  "rate_limiter": {
    "limit": "4",
    "unit": "MINUTES"
  }
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "_index": ".plugins-ml-model",
  "_id": "MzcIJX8BA7mbufL6DOwl",
  "_version": 10,
  "result": "updated",
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 48,
  "_primary_term": 4
}
```
