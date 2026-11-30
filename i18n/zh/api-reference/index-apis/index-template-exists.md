---
layout: default
title: 索引模板存在
parent: 索引模板
grand_parent: 索引 API
nav_order: 40
---

# 索引模板存在
**引入版本 1.0**
{: .label .label-purple }

索引模板存在 API 操作用于验证索引模板是否存在。

## 端点

```json
HEAD /_index_template/{template-name}
```

## 路径参数

所有路径参数都是必需的。

| 参数       | 类型   | 描述                                        |
| --------------- | ------ | -------------------------------------------------- |
| `template-name` | String | 要检查是否存在的索引模板的名称。 |

## 查询参数

所有参数都是可选的。

| 参数                 | 类型    | 描述                                                                                          |
| ------------------------- | ------- | ---------------------------------------------------------------------------------------------------- |
| `local` | Boolean | 如果为 true，则请求不从集群管理节点检索状态。默认为 `false`。 |
| `cluster_manager_timeout` | Time | 指定等待与集群管理节点连接的时间。默认为 `30s`。           |

## 示例请求

<!-- spec_insert_start
component: example_code
rest: HEAD /_index_template/my-template
-->
{% capture step1_rest %}
HEAD /_index_template/my-template
{% endcapture %}

{% capture step1_python %}


response = client.indices.exists_index_template(
  name = "my-template"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

如果模板存在，响应返回成功代码：

```json
200 OK
```

如果模板不存在，响应返回失败代码：

```json
404 Not Found
```
