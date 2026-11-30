---
layout: default
title: 删除索引模板
parent: 索引模板
grand_parent: 索引 API
nav_order: 20
---

# 删除索引模板 API
**引入版本 1.0**
{: .label .label-purple }

删除索引模板 API 删除一个或多个索引模板。

## 端点

```json
DELETE /_index_template/{template-name}
```

## 路径参数

参数 | 类型 | 描述
:--- | :--- | :---
`template-name` | String | 索引模板的名称。您可以在一个请求中通过用逗号分隔模板名称来删除多个模板。当请求中使用多个模板名称时，不支持通配符。

## 查询参数

支持以下可选查询参数。

参数 | 类型 | 描述
:--- | :--- | :---
`cluster_manager_timeout` | Time | 等待与集群管理器节点连接的时间量。默认为 `30s`。
`timeout` | Time | 操作等待响应的时间量。默认为 `30s`。

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`indices:admin/index_template/delete`。
