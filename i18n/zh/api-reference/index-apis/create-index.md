---
title: 创建索引
---

# 创建索引
<Badge type="tip" text="1.0 版本引入" />

虽然你可以使用文档作为基础来创建索引，但你也可以创建一个空索引以供以后使用。

创建索引时，你可以指定其映射、设置和别名。

## 路径和 HTTP 方法

```
PUT <index-name>
```

## 索引命名限制

OpenSearch 索引具有以下命名限制：

- 所有字母必须小写。
- 索引名称不能以下划线（`_`）或连字符（`-`）开头。
- 索引名称不能包含空格、逗号或以下字符：

  `:`、`"`、`*`、`+`、`/`、`\`、`|`、`?`、`#`、`>` 或 `<`

## 路径参数

| 参数 | 描述 |
:--- | :--- 
| index | 字符串 | 索引名称。必须符合[索引命名限制](#索引命名限制)。必需。 |

## 查询参数

你可以在请求中包含以下查询参数。所有参数都是可选的。

参数 | 类型 | 描述
:--- | :--- | :---
wait_for_active_shards | 字符串 | 指定 OpenSearch 处理请求之前必须可用的活动分片数。默认为 1（仅主分片）。设置为 `all` 或正整数。大于 1 的值需要副本。例如，如果你指定值为 3，则索引必须在两个额外节点上分布有两个副本才能使请求成功。
cluster_manager_timeout | 时间 | 等待连接到集群管理器节点的时间。默认为 `30s`。
timeout | 时间 | 等待请求返回的时间。默认为 `30s`。

## 请求正文

作为请求的一部分，你可以选择性地为新创建的索引指定[索引设置](/install-and-configure/configuring-opensearch/index-settings)、[映射](/field-types/)和[别名](/im-plugin/index-alias)。

#### 示例请求

```json
PUT /sample-index1
{
  "settings": {
    "index": {
      "number_of_shards": 2,
      "number_of_replicas": 1
    }
  },
  "mappings": {
    "properties": {
      "age": {
        "type": "integer"
      }
    }
  },
  "aliases": {
    "sample-alias1": {}
  }
}
```
