---
layout: default
title: 部署模型
parent: 模型 API
grand_parent: ML Commons API
nav_order: 20
---

# 部署模型

部署模型操作从模型索引中读取模型的块，然后创建模型实例并缓存到内存中。此操作需要 `model_id`。

有关此 API 的用户访问权限信息，请参阅[模型访问控制注意事项]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/index/#model-access-control-considerations)。

## 路径和 HTTP 方法

```json
POST /_plugins/_ml/models/<model_id>/_deploy
```

#### 示例请求：部署到所有可用的 ML 节点

在此示例请求中，OpenSearch 将模型部署到任何可用的 OpenSearch ML 节点：

```json
POST /_plugins/_ml/models/WWQI44MBbzI2oUKAvNUt/_deploy
```
{% include copy-curl.html %}

#### 示例请求：部署到特定节点

如果你想保留集群中其他 ML 节点的内存，可以通过在请求体中指定 `node_ids` 将模型部署到特定节点：

```json
POST /_plugins/_ml/models/WWQI44MBbzI2oUKAvNUt/_deploy
{
    "node_ids": ["4PLK7KJWReyX0oWKnBA8nA"]
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "task_id" : "hA8P44MBhyWuIwnfvTKP",
  "status" : "DEPLOYING"
}
```

## 检查模型部署状态

要查看模型部署的状态并检索为新模型版本创建的模型 ID，请将 `task_id` 作为路径参数传递给任务 API：

```json
GET /_plugins/_ml/tasks/hA8P44MBhyWuIwnfvTKP
```
{% include copy-curl.html %}

响应包含模型版本的模型 ID：

```json
{
  "model_id": "Qr1YbogBYOqeeqR7sI9L",
  "task_type": "DEPLOY_MODEL",
  "function_name": "TEXT_EMBEDDING",
  "state": "COMPLETED",
  "worker_node": [
    "N77RInqjTSq_UaLh1k0BUg"
  ],
  "create_time": 1685478486057,
  "last_update_time": 1685478491090,
  "is_async": true
}
```

如果集群或节点重启，你需要重新部署模型。要了解如何设置自动重新部署，请参阅[启用自动重新部署]({{site.url}}{{site.baseurl}}/ml-commons-plugin/cluster-settings/#enable-auto-redeploy)。
{: .tip}
