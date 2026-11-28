---
layout: default
title: 控制器 API
parent: ML Commons API
has_children: true
has_toc: false
nav_order: 29
redirect_from: /ml-commons-plugin/api/controller-apis/
---

# 控制器 API
**2.12 版本引入**
{: .label .label-purple }

您可以通过调用控制器 API 为模型的特定用户或多个用户配置速率限制。

ML Commons 支持以下控制器级别的 API：

- [创建或更新控制器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/controller-apis/create-controller/)
- [获取控制器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/controller-apis/get-controller/)
- [删除控制器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/controller-apis/delete-controller/)

## 所需权限

要调用控制器 API，您必须具有 `cluster:admin/opensearch/ml/controllers/` 权限。有关每个控制器 API 的更多信息，请参阅上述部分中的链接。