---
layout: default
title: 集群信息
nav_order: 45
parent: 集群 API
has_children: false
---

# 集群信息 API
**1.0 版本引入**
{: .label .label-purple }

集群信息 API (`/`) 检索有关正在运行的 OpenSearch 集群和节点的信息，包括版本、构建详细信息和集群名称。这是验证集群是否可访问并发现 OpenSearch 版本的最简单方法。

## 端点

```json
GET /
HEAD /
```

- `GET /` 返回包含集群和版本详细信息的 JSON 正文。
- `HEAD /` 仅返回 HTTP 状态（如果可访问则为 200），用于轻量级健康检查。

## 示例请求

要获取集群的版本和构建信息，请发送以下请求：

```json
GET /
```
{% include copy-curl.html %}

## 示例响应

```json
{
  "name": "opensearch-node1",
  "cluster_name": "opensearch-cluster",
  "cluster_uuid": "sQj1b9cZQICv0b8iYc3y5A",
  "version": {
    "distribution": "opensearch",
    "number": "3.2.0",
    "build_type": "tar",
    "build_hash": "abc123def456",
    "build_date": "2025-06-18T12:34:56.000Z",
    "build_snapshot": false,
    "lucene_version": "9.10.0",
    "minimum_wire_compatibility_version": "7.10.0",
    "minimum_index_compatibility_version": "7.0.0"
  },
  "tagline": "The OpenSearch Project: https://opensearch.org/"
}
```

## 响应体字段

字段 | 类型 | 描述
:--- | :--- | :---
`name` | String | 处理请求的节点的名称。
`cluster_name` | String | 集群的名称。
`cluster_uuid` | String | 集群的通用唯一标识符 (UUID)。
`tagline` | String | 标语字符串。
`version` | Object | 包含版本和构建元数据的对象。
`version.distribution` | String | 分发标识符，通常为 `opensearch`。
`version.number` | String | OpenSearch 版本号，例如 `3.2.0`。
`version.build_type` | String | 分发类型。
`version.build_hash` | String | 创建构建的提交哈希。
`version.build_date` | String | ISO 8601 格式的构建时间戳。
`version.build_snapshot` | Boolean | 构建是否为快照构建。
`version.lucene_version` | String | 此构建使用的 Lucene 版本。
`version.minimum_wire_compatibility_version` | String | 最小兼容传输协议版本。
`version.minimum_index_compatibility_version` | String | 可以读取的最小索引版本。
