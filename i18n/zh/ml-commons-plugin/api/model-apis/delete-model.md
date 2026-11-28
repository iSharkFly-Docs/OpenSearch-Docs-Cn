---
title: 删除模型
---

# 删除模型

根据 `model_id` 删除模型。

::: warning IMPORTANT
当你删除模型组中的最后一个模型版本时，该模型组会自动从索引中删除。
:::

有关此 API 的用户访问权限信息，请参阅[模型访问控制注意事项](/ml-commons-plugin/api/model-apis/#model-access-control-considerations)。

## 路径和 HTTP 方法

```json
DELETE /_plugins/_ml/models/<model_id>
```

#### 示例请求

```json
DELETE /_plugins/_ml/models/MzcIJX8BA7mbufL6DOwl
```

#### 示例响应

```json
{
  "_index" : ".plugins-ml-model",
  "_id" : "MzcIJX8BA7mbufL6DOwl",
  "_version" : 2,
  "result" : "deleted",
  "_shards" : {
    "total" : 2,
    "successful" : 2,
    "failed" : 0
  },
  "_seq_no" : 27,
  "_primary_term" : 18
}
```
