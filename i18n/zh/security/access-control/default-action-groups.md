---
layout: default
title: 默认操作组
parent: 访问控制
nav_order: 115
redirect_from:
 - /security/access-control/default-action-groups/
 - /security-plugin/access-control/default-action-groups/
---

# 默认操作组

本页列出了所有默认操作组。通常，创建新操作组最连贯的方式是使用这些默认组和[单个权限]({{site.url}}{{site.baseurl}}/security/access-control/permissions/)的组合。


## 通用

| 操作组 | 描述 | 权限 |
| :--- | :--- | :--- |
| unlimited | 授予对操作组的完全访问权限。可用于 `cluster-` 或 `index-` 级别。等同于 "*"。 | `*` |



## 集群级别

| 操作组 | 描述 | 权限 |
| :--- | :--- | :--- |
| cluster_all | 授予所有集群权限。等同于 `cluster:*`。 | `cluster:*` |
| cluster_monitor | 授予所有集群监控权限。等同于 `cluster:monitor/*`。 | `cluster:monitor/*` |
| cluster_composite_ops_ro | 授予只读权限以执行如 `mget`、`msearch` 或 `mtv` 等请求，以及查询别名的权限。 | `indices:data/read/mget` `indices:data/read/msearch` `indices:data/read/mtv` `indices:admin/aliases/exists*` `indices:admin/aliases/get*` `indices:data/read/scroll` `indices:admin/resolve/index` |
| cluster_composite_ops | 与 `CLUSTER_COMPOSITE_OPS_RO` 相同，但还授予批量权限和所有别名权限。 | `indices:data/write/bulk` `indices:admin/aliases*` `indices:data/write/reindex` `indices:data/read/mget` `indices:data/read/msearch` `indices:data/read/mtv` `indices:admin/aliases/exists*` `indices:admin/aliases/get*` `indices:data/read/scroll` `indices:admin/resolve/index` |
| manage_snapshots | 授予管理快照和存储库的权限。 | `cluster:admin/snapshot/*` `cluster:admin/repository/*` |
| cluster_manage_pipelines | 授予管理摄取管道的权限。 | `cluster:admin/ingest/pipeline/*` |
| cluster_manage_index_templates | 授予管理索引模板的权限。 | `indices:admin/template/*` `indices:admin/index_template/*` `cluster:admin/component_template/*` |


## 索引级别

| 操作组 | 描述 | 权限 |
| :--- | :--- | :--- |
| indices_all | 授予索引上的所有权限。等同于 `indices:*`。 | `indices:*` |
| get | 授予使用 `get` 和 `mget` 操作的权限。 | `indices:data/read/get*` `indices:data/read/mget*` |
| read | 授予索引上的读取权限，如 `search`、获取字段映射、`get` 和 `mget`。 | `indices:data/read*` `indices:admin/mappings/fields/get*` `indices:admin/resolve/index` |
| write | 授予在现有索引中创建和更新文档的权限。 | `indices:data/write*` `indices:admin/mapping/put` |
| delete | 授予删除文档的权限。 | `indices:data/write/delete*` |
| crud | 组合读取、写入和删除操作组。包含在 `data_access` 操作组中。 | `indices:data/read*` `indices:admin/mappings/fields/get*` `indices:admin/resolve/index` `indices:data/write*` `indices:admin/mapping/put` |
| search | 授予搜索文档的权限，包括建议 API。 | `indices:data/read/search*` `indices:data/read/msearch*` `indices:admin/resolve/index` `indices:data/read/suggest*` |
| suggest | 授予使用建议 API 的权限。包含在 `read` 操作组中。 | `indices:data/read/suggest*` |
| create_index | 授予创建索引和映射的权限。 | `indices:admin/create` `indices:admin/mapping/put` |
| indices_monitor | 授予运行所有索引监控操作的权限，如 `recovery`、`segments_info`、`index_stats` 和 `status`）。 | `indices:monitor/*` |
| index | 写入操作组的更有限版本。 | `indices:data/write/index*` `indices:data/write/update*` `indices:admin/mapping/put` `indices:data/write/bulk*` |
| data_access | 将 CRUD 操作组与 `indices:data/*` 组合。 | `indices:data/*` `indices:data/read*` `indices:admin/mappings/fields/get*` `indices:admin/resolve/index` `indices:data/write*` `indices:admin/mapping/put` |
| manage_aliases | 授予管理别名的权限。 | `indices:admin/aliases*` |
| manage | 授予索引的所有监控和管理权限。 | `indices:monitor/*` `indices:admin/*` |
