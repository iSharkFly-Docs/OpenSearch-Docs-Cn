---
layout: default
title: 缩放
parent: 索引操作
grand_parent: 索引 API
nav_order: 80
---

# 缩放 API
**引入版本 3.0**
{: .label .label-purple }

缩放 API 允许您在索引上启用或禁用 `search_only` 模式。当索引处于 `search_only` 模式时，它仅保留其搜索副本，并缩减主分片和常规副本分片。这种优化有助于在低写入活动期间减少资源消耗，同时保持搜索能力。

此功能支持诸如零扩展部署和读写器分离模式等场景，这可以显著提高生产环境中的资源利用率并降低成本。

如果您使用安全插件，则必须具有 `manage index` 权限。
{: .note}

## 端点

```json
POST /{index}/_scale
```

## 路径参数

下表列出了可用的路径参数。

| 参数 | 必需 | 数据类型 | 描述 |
| :--- | :--- | :--- | :--- |
| `index` | **必需** | String | 要缩放的索引名称。不支持通配符。 |

## 请求体字段

下表列出了可用的请求体字段。

| 字段 | 必需 | 数据类型 | 描述 |
| :--- | :--- | :--- | :--- |
| `search_only` | **必需** | Boolean | 当为 `true` 时，在索引上启用仅搜索模式。当为 `false` 时，禁用仅搜索模式并将索引恢复到正常操作。 |

## 示例请求：启用仅搜索模式

以下请求为名为 `my-index` 的索引启用仅搜索模式：

```json
POST /my-index/_scale
{
  "search_only": true
}
```
{% include copy-curl.html %}

## 示例请求：禁用仅搜索模式

以下请求禁用仅搜索模式并将索引恢复到正常操作：

```json
POST /my-index/_scale
{
  "search_only": false
}
```
{% include copy-curl.html %}

## 示例响应

API 返回以下响应：

```json
{
  "acknowledged": true
}
```
