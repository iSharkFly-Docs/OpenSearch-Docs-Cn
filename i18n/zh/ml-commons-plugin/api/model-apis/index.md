---
title: 模型 API
---

# 模型 API

ML Commons 支持以下模型级别的 API：

- [注册模型](/ml-commons-plugin/api/model-apis/register-model)
- [部署模型](/ml-commons-plugin/api/model-apis/deploy-model)
- [获取模型](/ml-commons-plugin/api/model-apis/get-model)
- [搜索模型](/ml-commons-plugin/api/model-apis/search-model)
- [更新模型](/ml-commons-plugin/api/model-apis/update-model)
- [取消部署模型](/ml-commons-plugin/api/model-apis/undeploy-model)
- [删除模型](/ml-commons-plugin/api/model-apis/delete-model)
- [预测](/ml-commons-plugin/api/train-predict/predict)（调用模型）

## 模型访问控制注意事项

对于启用了模型访问控制的集群，用户可以按以下方式对具有指定访问级别的模型组中的模型执行 API 操作：

- `public`（公开）模型组：任何用户。
- `restricted`（受限）模型组：仅限模型所有者或与模型组共享至少一个后端角色的用户。
- `private`（私有）模型组：仅限模型所有者。

对于禁用了模型访问控制的集群，任何用户都可以对任何模型组中的模型执行 API 操作。

管理员用户可以对任何模型组中的模型执行 API 操作。

有关更多信息，请参阅[模型访问控制](/ml-commons-plugin/model-access-control)。
