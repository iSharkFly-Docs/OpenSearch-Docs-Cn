---
layout: default
title: 取消部署模型
parent: 模型 API
grand_parent: ML Commons API
nav_order: 45
---

# 取消部署模型

要从内存中取消部署模型，请使用取消部署操作。

有关此 API 的用户访问权限信息，请参阅[模型访问控制注意事项]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/model-apis/index/#model-access-control-considerations)。

### 路径和 HTTP 方法

```json
POST /_plugins/_ml/models/<model_id>/_undeploy
```

#### 示例请求：从所有 ML 节点取消部署模型

```json
POST /_plugins/_ml/models/MGqJhYMBbbh0ushjm8p_/_undeploy
```
{% include copy-curl.html %}

#### 示例请求：从特定节点取消部署特定模型

```json
POST /_plugins/_ml/models/_undeploy
{
  "node_ids": ["sv7-3CbwQW-4PiIsDOfLxQ"],
  "model_ids": ["KDo2ZYQB-v9VEDwdjkZ4"]
}
```
{% include copy-curl.html %}

#### 示例请求：从所有节点取消部署特定模型

```json
{
  "model_ids": ["KDo2ZYQB-v9VEDwdjkZ4"]
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "sv7-3CbwQW-4PiIsDOfLxQ" : {
    "stats" : {
      "KDo2ZYQB-v9VEDwdjkZ4" : "UNDEPLOYED"
    }
  }
}
```
