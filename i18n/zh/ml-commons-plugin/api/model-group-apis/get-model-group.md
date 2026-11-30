---
layout: default
title: 获取模型组
parent: 模型组 API
grand_parent: ML API
nav_order: 30
---

# 获取模型组 API

2.12 版本引入
{: .label .label-purple }

获取模型组 API 根据模型组的 ID 返回有关模型组的信息。

如果在您的集群上启用了模型访问控制，则只有所有者或具有匹配后端角色的用户才能获取私有模型组。任何用户都可以获取任何公共模型组。

如果在您的集群上禁用了模型访问控制，则具有 `get model group API` 权限的用户可以获取任何模型组。

有关更多信息，请参阅[模型访问控制]({{site.url}}{{site.baseurl}}/ml-commons-plugin/model-access-control/)。

## 路径和 HTTP 方法

```json
GET /_plugins/_ml/model_groups/{model_group_id}
```

### 示例请求

以下示例请求根据模型组的 ID 获取模型组：

```json
GET /_plugins/_ml/model_groups/{model_group_id}
```
{% include copy-curl.html %}

### 示例响应

以下响应返回模型组信息，包括模型组的名称、版本、描述、访问级别和创建信息：

```json
{
  "name": "test_model_group",
  "latest_version": 0,
  "description": "This is a public model group",
  "access": "public",
  "created_time": 1715112992748,
  "last_updated_time": 1715112992748
}
```
