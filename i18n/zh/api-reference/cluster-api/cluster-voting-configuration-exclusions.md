---
layout: default
title: 投票配置排除
parent: 集群 API
nav_order: 75
---

# 投票配置排除 API
**1.0 版本引入**
{: .label .label-purple }

`_cluster/voting_config_exclusions` API 允许您从投票配置中排除一个或多个节点。当您想要安全地从集群中移除具有集群管理器资格的节点或更改当前集群管理器时，这很有用。

## 添加投票配置排除

使用 POST 方法添加投票配置排除。

### 端点
```json
POST /_cluster/voting_config_exclusions
```

### 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数    | 数据类型      | 描述                                                                                                                                                                                                                                                                 |
|:-------------|:---------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `node_ids` | List 或 String | 要从投票配置中排除的节点 ID 的逗号分隔列表。使用此设置时，不能同时指定 `node_names`。要接收有效响应，需要 `node_ids` 或 `node_names` 之一。                                                     |
| `node_names` | List 或 String | 要从投票配置中排除的节点名称的逗号分隔列表。使用此设置时，不能同时指定 `node_ids`。要接收有效响应，需要 `node_ids` 或 `node_names` 之一。                                                     |
| `timeout` | String | 添加投票配置排除时，API 在返回响应之前等待指定的节点从投票配置中排除。如果在满足适当条件之前超时到期，则请求失败并返回错误。 |

### 示例

从投票配置中排除名为 `opensearch-node1` 的节点：

<!-- spec_insert_start
component: example_code
rest: POST /_cluster/voting_config_exclusions?node_names=opensearch-node1
body: 
-->
{% capture step1_rest %}
POST /_cluster/voting_config_exclusions?node_names=opensearch-node1

{% endcapture %}

{% capture step1_python %}


response = client.cluster.post_voting_config_exclusions(
  params = { "node_names": "opensearch-node1" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

或者，您可以将节点 ID 指定为逗号分隔的列表：

<!-- spec_insert_start
component: example_code
rest: POST /_cluster/voting_config_exclusions?node_ids=6ITS4DmNR7OJT1G5lyW8Lw,PEEW2S7-Su2XCA4zUE9_2Q
body: 
-->
{% capture step1_rest %}
POST /_cluster/voting_config_exclusions?node_ids=6ITS4DmNR7OJT1G5lyW8Lw,PEEW2S7-Su2XCA4zUE9_2Q

{% endcapture %}

{% capture step1_python %}


response = client.cluster.post_voting_config_exclusions(
  params = { "node_ids": "6ITS4DmNR7OJT1G5lyW8Lw,PEEW2S7-Su2XCA4zUE9_2Q" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

## 移除投票配置排除

使用 DELETE 方法清除先前从投票配置中排除的节点列表。这通常在排除的节点被安全移除或替换后使用。您可以选择在清除排除之前等待节点从集群中移除。

### 端点

```json
DELETE /_cluster/voting_config_exclusions
```

### 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数          | 数据类型 | 描述                                                                                                                                                                                                                                                                                                                                                                          |
|:-------------------|:----------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `wait_for_removal` | Boolean | 指定在清除投票配置排除列表之前是否等待所有排除的节点从集群中移除。当为 `true` 时，所有排除的节点在此 API 执行任何操作之前都会从集群中移除。当为 `false` 时，即使某些排除的节点仍然存在于集群中，也会清除投票配置排除列表。_（默认：`true`）_ |

### 示例

使用以下请求在不等待节点移除的情况下移除所有投票配置排除：

<!-- spec_insert_start
component: example_code
rest: DELETE /_cluster/voting_config_exclusions?wait_for_removal=false
body: 
-->
{% capture step1_rest %}
DELETE /_cluster/voting_config_exclusions?wait_for_removal=false

{% endcapture %}

{% capture step1_python %}


response = client.cluster.delete_voting_config_exclusions(
  params = { "wait_for_removal": "false" }
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->

