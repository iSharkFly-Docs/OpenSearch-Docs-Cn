---
layout: default
title: 模板存在（已弃用）
parent: 索引模板
grand_parent: 索引 API
nav_order: 100
---

# 模板存在
**引入版本 1.0**
{: .label .label-purple }

模板存在 API 已被弃用。请使用新的[索引模板存在]({{site.url}}{{site.baseurl}}/api-reference/index-apis/index-template-exists/) API。
{: .warning}

模板存在 API 操作用于验证使用旧版 `/_template` 端点创建的一个或多个索引模板是否存在。

## 端点

```json
HEAD /_template/{template-name}
```

## 路径参数

下表列出了可用的路径参数。所有参数都是必需的。

| 参数       | 类型   | 描述                                                                      |
| :-------------- | :----- | :------------------------------------------------------------------------------- |
| `template-name` | String | 要检查的索引模板的名称。接受通配符表达式。               |

## 查询参数

下表列出了可用的查询参数。所有参数都是可选的。

| 参数                  | 类型    | 描述                                                                                          |
| :------------------------- | :------ | :--------------------------------------------------------------------------------------------------- |
| `flat_settings` | Boolean | 如果为 `true`，则以扁平格式返回设置。默认值为 `false`。                                       |
| `local` | Boolean | 如果为 `true`，则请求不从集群管理节点检索状态。默认值为 `false`。 |
| `cluster_manager_timeout` | Time | 指定等待与集群管理节点连接的时间。默认值为 `30s`。           |

## 示例请求

<!-- spec_insert_start
component: example_code
rest: HEAD /_template/logging_template
-->
{% capture step1_rest %}
HEAD /_template/logging_template
{% endcapture %}

{% capture step1_python %}


response = client.indices.exists_template(
  name = "logging_template"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 示例响应

如果模板存在，则返回 `200 OK` 状态且没有响应体。如果模板不存在，则返回 `404 Not Found`。

