---
layout: default
title: Clean up snapshot repository
parent: Snapshot APIs
nav_order: 45
---

# 清理快照存储库 API
**引入版本 1.0**
{: .label .label-purple }

清理快照存储库 API 用于清除快照存储库中不再被任何现有快照引用的数据。

## 端点

```json
POST /_snapshot/{repository}/_cleanup
```


## 路径参数

下表列出了可用的路径参数。

| 参数 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `repository` | String | 快照存储库的名称。 |

## 查询参数

下表列出了可用的查询参数。所有查询参数都是可选的。

| 参数 |  数据类型 | 描述 |
| :--- | :--- | :--- |
| `cluster_manager_timeout` | Time | 等待集群管理器节点响应的时间。以前称为 `master_timeout`。可选。默认值为 30 秒。 |
| `timeout` | Time | 等待操作完成的时间。可选。|

## 示例请求

以下请求从存储库 `my_backup` 中删除所有过期数据：

<!-- spec_insert_start
component: example_code
rest: POST /_snapshot/my_backup/_cleanup
-->
{% capture step1_rest %}
POST /_snapshot/my_backup/_cleanup
{% endcapture %}

{% capture step1_python %}


response = client.snapshot.cleanup_repository(
  repository = "my_backup"
)

{% endcapture %}

{% include code-block.html
    rest=step1_rest
    python=step1_python %}
<!-- spec_insert_end -->


## 示例响应

```json
{
	"results":{
		"deleted_bytes":40,
		"deleted_blobs":8
	}
}
```

## 响应体字段

下表列出了所有响应体字段。

| 字段 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| `deleted_bytes` | Integer | 删除数据后在快照中释放的字节数。 |
| `deleted_blobs` | Integer | 请求从存储库中清除的二进制大对象（BLOB）数量。 |
