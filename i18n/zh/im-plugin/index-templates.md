---
layout: default
title: 索引模板
nav_order: 7
has_children: true
redirect_from:
  - /opensearch/index-templates/
  - /im-plugin/index-templates/
---

# 索引模板

索引模板让你可以初始化具有预定义映射和设置的新索引。例如，如果你持续地将日志数据索引到 OpenSearch 中，可以定义一个索引模板，使所有这些索引具有相同数量的分片和副本。

---

#### 目录
1. TOC
{:toc}

---

## 创建模板

要创建索引模板，请使用索引模板 API 的 POST 请求：

```json
POST _index_template
```

此命令接受请求体，其中指定了索引模式、组件模板以及要与匹配的索引关联的任何模板设置和映射。模板还支持以下参数：

- 确定应用顺序的优先级值
- `composed_of`：定义要应用的组件模板列表
- `version`：模板的版本号

### 组件模板

组件模板是创建索引模板的可重用构建块，可以由索引模板中的 `composed_of` 属性引用。组件模板让你可以将模板配置分解为更小的可重用组件，从而支持模块化组合。

组件模板可以定义设置、映射或别名：

```json
PUT _component_template/my_mappings
{
  "template": {
    "mappings": {
      "properties": {
        "age": {
          "type": "integer"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

组件模板作为独立实体没有任何效果。它必须包含在索引模板的 `composed_of` 列表中才能与索引关联。

### 组件与索引模板组合

假设有以下两个组件模板：

**my_mappings**

```json
PUT _component_template/my_mappings
{
  "template": {
    "mappings": {
      "properties": {
        "age": {
          "type": "integer"
        }
      }
    }
  }
}
```
{% include copy-curl.html %}

**my_settings**

```json
PUT _component_template/my_settings
{
  "template": {
    "settings": {
      "number_of_shards": 2,
      "number_of_replicas": 1
    }
  }
}
```
{% include copy-curl.html %}

你可以在索引模板中引用这些组件：

```json
PUT _index_template/my_index_template
{
  "index_patterns": ["my-index-*"],
  "composed_of": ["my_mappings", "my_settings"],
  "template": {
    "aliases": {
      "my-alias": {}
    }
  },
  "priority": 200,
  "version": 1
}
```
{% include copy-curl.html %}

匹配索引模式 `my-index-*` 的任何新创建的索引都将应用这些组件设置。

### 模板优先级

当多个模板匹配时，每个模板的 `priority` 参数（优先级越高，值越大）决定了应用哪个模板。模板优先级必须大于或等于零。
如果优先级相同或未指定，则按以下规则解决：

- 如果新模板不会与同一优先级的任何现有模板共享索引模式，则使用新模板。
- 如果它与一个现有模板共享索引模式，则抛出错误。

## 查看模板

在创建索引模板之前，你可以通过创建模板 API 的干运行来验证模板是否适用于某些索引：

```json
POST _index_template/_simulate_index/<index_name>
```

这将返回将应用于指定索引的模板。

你可以通过针对模板运行 GET 请求来查看已创建的索引模板：

```json
GET _index_template/<template_name>
```

要列出所有模板：

```json
GET _index_template
```

## 删除模板

你可以通过 DELETE 请求删除索引模板：

```json
DELETE _index_template/<template_name>
```

## 索引模板选项

你可以在创建索引模板时使用以下选项。

选项 | 类型 | 描述
:--- | :--- | :---
`index_patterns` | 数组 | 要应用此模板的索引模式数组。
`composed_of` | 数组 | 组件模板的有序列表。
`template` | 对象 | 要应用的模板。可能包括映射、设置或别名。
`priority` | 整数 | 模板优先级。有效值为 0 及以上，较高的值具有更高的优先级。
`version` | 整数 | 用于管理索引模板的版本号。
`_meta` | 对象 | 有关模板的用户指定元数据。

## 组件模板选项

你可以在创建组件模板时使用以下选项。

选项 | 类型 | 描述
:--- | :--- | :---
`template` | 对象 | 要应用的模板。可能包括映射、设置或别名。
`version` | 整数 | 用于管理组件模板的版本号。
`_meta` | 对象 | 有关模板的用户指定元数据。

## 旧版索引模板

旧版索引模板（使用 `_template` 端点而不是 `_index_template`）使用较旧的格式，仍然有效但不推荐用于新的实现。可组合模板提供更大的灵活性，推荐用于所有新模板。

以下示例使用旧版索引模板格式创建一个名为 `daily_logs` 的模板，并将其应用于所有匹配 `logs-2020-01-*` 索引模式的索引：

```json
PUT _template/daily_logs
{
  "index_patterns": [
    "logs-2020-01-*"
  ],
  "order": 1,
  "settings": {
    "number_of_shards": 4,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "timestamp": {
        "type": "date",
        "format": "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis"
      },
      "value": {
        "type": "double"
      }
    }
  }
}
```
{% include copy-curl.html %}

#### 示例响应

```json
{
  "acknowledged": true
}
```
