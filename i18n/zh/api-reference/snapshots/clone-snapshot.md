---
layout: default
title: Clone snapshot
parent: Snapshot APIs
nav_order: 100
---

# 克隆快照 API
**引入版本 1.0**
{: .label .label-purple }

在原始快照所在的同一存储库中创建快照的全部或部分克隆。


<!-- spec_insert_start
api: snapshot.clone
component: endpoints
-->
## 端点
```json
PUT /_snapshot/{repository}/{snapshot}/_clone/{target_snapshot}
```
<!-- spec_insert_end -->

<!-- spec_insert_start
api: snapshot.clone
component: path_parameters
-->
## 路径参数

下表列出了可用的路径参数。

| 参数 | 必需 | 数据类型 | 描述 |
| :--- | :--- | :--- | :--- |
| `repository` | **必需** | String | 包含快照克隆的存储库名称。 |
| `snapshot` | **必需** | String | 原始快照的名称。 |
| `target_snapshot` | **必需** | String | 克隆快照的名称。 |

<!-- spec_insert_end -->


<!-- spec_insert_start
api: snapshot.clone
component: query_parameters
include_deprecated: false
-->
## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `cluster_manager_timeout` | String | 等待集群管理器节点响应的时间。有关支持的时间单位的更多信息，请参阅[通用参数]({{site.url}}{{site.baseurl}}/api-reference/units/#time-units)。 |

<!-- spec_insert_end -->


## 示例请求

以下请求将索引 `index_a` 和 `index_b` 从 `my_snapshot`（位于快照存储库 `my-opensearch-repo` 中的快照）克隆到同一存储库中名为 `my_new_snapshot` 的新快照：

<!-- spec_insert_start
component: example_code
rest: PUT /_snapshot/my-opensearch-repo/my_snapshot/_clone/my_new_snapshot
body: |
{
	"indices" : "index_a,index_b"
}
-->
{% capture step1_rest %}
PUT /_snapshot/my-opensearch-repo/my_snapshot/_clone/my_new_snapshot
{
	"indices" : "index_a,index_b"
}
{% endcapture %}

{% capture step1_python %}


response = client.snapshot.clone(
  repository = "my-opensearch-repo",
  snapshot = "my_snapshot",
  target_snapshot = "my_new_snapshot",
  body = '''
{
	"indices" : "index_a,index_b"
}
'''
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->


## 示例响应

成功创建快照克隆后，返回以下响应：

```json
{ 
    "acknowledged" : true
}
```

## 所需权限

如果您使用 Security 插件，请确保您具有适当的权限：`cluster:admin/snapshot/clone`。
