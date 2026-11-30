---
layout: default
title: 删除上下文管理
parent: 上下文管理 API
grand_parent: ML API
nav_order: 40
---

# 删除上下文管理 API
**3.5 版本引入**
{: .label .label-purple }

使用此 API 删除上下文管理配置。删除后，代理将无法再使用该上下文管理。

代理存储上下文管理配置的名称，而不是其副本。删除配置后，使用其名称执行已注册的代理将失败并返回 404 错误，使用其名称注册新代理将失败并返回 400 错误。要运行此类代理，请使用相同名称重新创建配置，或在执行代理时在 `context_management_name` 参数中指定不同的配置。
{: .note}

## 端点

```json
DELETE /_plugins/_ml/context_management/{context_management_name}
```

## 路径参数

下表列出了可用的路径参数。

参数 | 数据类型 | 必需/可选 | 说明
:--- | :--- | :--- | :---
`context_management_name` | String | 必需 | 要删除的上下文管理的名称。

## 示例请求

```json
DELETE /_plugins/_ml/context_management/advanced-context-management
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "context_management_name": "advanced-context-management",
  "status": "deleted"
}
```

## 错误响应

如果您尝试删除不存在的上下文管理配置，API 将返回 404 错误，指示未找到资源：

```json
{
  "error": {
    "root_cause": [
      {
        "type": "status_exception",
        "reason": "Context management template not found: sliding_window_max_40000_tokens_managers123"
      }
    ],
    "type": "status_exception",
    "reason": "Context management template not found: sliding_window_max_40000_tokens_managers123"
  },
  "status": 404
}
```

## 相关文档

有关更多信息，请参阅[上下文管理]({{site.url}}{{site.baseurl}}/ml-commons-plugin/context-management/)。