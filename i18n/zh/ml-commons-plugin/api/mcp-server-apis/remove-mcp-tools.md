---
title: 移除 MCP 工具
---

# 移除 MCP 工具 API
<Badge type="tip" text="3.0 版本引入" />

使用此 API 按名称删除一个或多个基于模型上下文协议 (MCP) 的工具。

## 端点

```json
POST /_plugins/_ml/mcp/tools/_remove
```

## 示例请求

```json
POST /_plugins/_ml/mcp/tools/_remove
[
 "GoogleSearchTool", "ListIndexTool"
]
```

## 示例响应

OpenSearch 返回节点 ID 以及每个节点的工具删除状态：

```json
{
    "_ZNV5BrNTVm6ilcM7Jn1pw": {
        "removed": true
    },
    "NZ9aiUCrSp2b5KBqdJGJKw": {
        "removed": true
    }
}
```

## 所需权限

如果您使用安全插件，请确保您具有适当的权限：`cluster:admin/opensearch/ml/mcp_tools/remove`。
