---
title: CAT 模板
---

# CAT 模板
<Badge type="tip" text="1.0 版本引入" />

CAT 模板操作列出索引模板的名称、模式、顺序号和版本号。

## 示例

```
GET _cat/templates?v
```

如果你想获取特定模板或模式的信息：

```
GET _cat/templates/<template_name_or_pattern>
```

## 路径和 HTTP 方法

```
GET _cat/templates
```

## URL 参数

所有 CAT 模板 URL 参数都是可选的。

除了[通用 URL 参数](/api-reference/cat/)外，你还可以指定以下参数：

参数 | 类型 | 描述
:--- | :--- | :---
local | 布尔值 | 是否仅从本地节点返回信息，而不是从集群管理器节点返回。默认为 false。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间量。默认为 30 秒。

## 响应

```
name | index_patterns order version composed_of
tenant_template | [opensearch-dashboards*] | 0  |    
```

要了解有关索引模板的更多信息，请参阅[索引模板](/im-plugin/index-templates)。
