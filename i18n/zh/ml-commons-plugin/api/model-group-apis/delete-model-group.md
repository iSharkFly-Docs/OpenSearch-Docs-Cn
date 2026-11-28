---
layout: default
title: 删除模型组
parent: 模型组 API
grand_parent: ML Commons API
nav_order: 40
---

# 删除模型组

只有当模型组不包含任何模型版本时，你才能删除该模型组。
{: .important}

如果你的集群启用了模型访问控制，只有所有者或具有匹配后端角色的用户才能删除模型组。任何用户都可以删除任何公开模型组。

如果你的集群禁用了模型访问控制，具有 `delete model group API` 权限的用户可以删除任何模型组。

管理员用户可以删除任何模型组。
{: .note}

当你删除模型组中的最后一个模型版本时，该模型组会自动从索引中删除。
{: .important}

有关更多信息，请参阅[模型访问控制]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control/)。

#### 示例请求

```json
DELETE _plugins/_ml/model_groups/<model_group_id>
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "_index": ".plugins-ml-model-group",
  "_id": "l8nnQogByXnLJ-QNpEk2",
  "_version": 5,
  "result": "deleted",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 70,
  "_primary_term": 23
}
```
