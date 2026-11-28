---
layout: default
title: indices
parent: 工作负载参考
grand_parent: OpenSearch Benchmark 参考
nav_order: 65
redirect_from: /benchmark/workloads/indices/
---

<!-- vale off -->
# indices
<!-- vale on -->

`indices` 元素包含工作负载中使用的所有索引的列表。

## 示例

```json
"indices": [
    {
      "name": "geonames",
      "body": "geonames-index.json",
    }
]
```

## 配置选项

使用以下选项配置 `indices`：

参数 | 必需 | 类型 | 描述
:--- | :--- | :--- | :---
`name` | 是 | 字符串 | 索引模板的名称。
`body` | 否 | 字符串 | 对应于 Create Index API 正文中使用的索引定义的文件名。
