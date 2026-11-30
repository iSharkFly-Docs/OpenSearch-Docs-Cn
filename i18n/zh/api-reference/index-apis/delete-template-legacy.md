---

layout: default
title: 删除模板（已弃用）
parent: 索引模板
grand_parent: 索引 API
nav_order: 110
---

# 删除模板
**引入版本 1.0**
{: .label .label-purple }

删除模板 API 已被弃用。请使用新的[删除索引模板]({{site.url}}{{site.baseurl}}/api-reference/index-apis/delete-index-template/) API。
{: .warning}

删除模板 API 操作删除使用旧版 `/_template` 端点创建的索引模板。


## 端点

```json
DELETE /_template/{template-name}
```

## 路径参数

下表列出了可用的路径参数。所有路径参数都是必需的。

| 参数    | 类型   | 描述                                                 |
| :----------- | :----- | :---------------------------------------------------------- |
| `index-name` | String | 要删除的索引的名称。支持通配符表达式。 |

## 查询参数

下表列出了可用的查询参数。所有参数都是可选的。

| 参数       | 类型 | 描述                                                                                  |
| :-------------- | :--- | :------------------------------------------------------------------------------------------- |
| `cluster_manager_timeout` | Time | 指定等待与集群管理器节点连接的时间。默认为 `30s`。 |
| `timeout` | Time | 指定等待操作完成的时间。默认为 `30s`。 |

## 示例请求

<!-- spec_insert_start
component: example_code
rest: DELETE /_template/logging_template
-->
{% capture step1_rest %}
DELETE /_template/logging_template
{% endcapture %}

{% capture step1_python %}


response = client.indices.delete_template(
  name = "logging_template"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

```json
{
  "acknowledged": true
}
```

