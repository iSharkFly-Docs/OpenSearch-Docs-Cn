---
layout: default
title: 权限
parent: 访问控制
nav_order: 110
redirect_from:
  - /security-plugin/access-control/permissions/
---

# 权限

Security 插件中的每个权限控制对 OpenSearch 集群可以执行的某些操作的访问，例如索引文档或检查集群健康状态。

大多数权限都是自描述的。例如，`cluster:admin/ingest/pipeline/get` 允许你检索有关摄取管道的信息。*在很多情况下*，权限与特定的 REST API 操作相关，例如 `GET _ingest/pipeline`。

尽管存在这种关联，但权限**并不**直接映射到 REST API 操作。像 `POST _bulk` 和 `GET _msearch` 这样的操作可以在单个请求中访问多个索引并执行多个操作。即使是简单的请求，如 `GET _cat/nodes`，也会执行多个操作以生成其响应。

简而言之，控制对 REST API 的访问是不够的。相反，Security 插件控制对底层 OpenSearch 操作的访问。

例如，考虑以下 `_bulk` 请求：

```json
POST _bulk
{ "delete": { "_index": "test-index", "_id": "tt2229499" } }
{ "index": { "_index": "test-index", "_id": "tt1979320" } }
{ "title": "Rush", "year": 2013 }
{ "create": { "_index": "test-index", "_id": "tt1392214" } }
{ "title": "Prisoners", "year": 2013 }
{ "update": { "_index": "test-index", "_id": "tt0816711" } }
{ "doc" : { "title": "World War Z" } }

```

要使此请求成功，你必须具有 `test-index` 的以下权限：

- indices:data/write/bulk*
- indices:data/write/delete
- indices:data/write/index
- indices:data/write/update

这些权限还允许你添加、更新或删除文档（例如 `PUT test-index/_doc/tt0816711`），因为它们控制的是索引和删除文档的底层 OpenSearch 操作，而不是特定的 API 路径和 HTTP 方法。


## 测试权限

如果你希望用户拥有执行某些功能所需的绝对最小权限集——[最小权限原则](https://en.wikipedia.org/wiki/Principle_of_least_privilege)——最好的方法是以新测试用户身份向集群发送代表性请求。在权限错误的情况下，Security 插件会非常明确地指出缺少哪些权限。考虑此请求和响应：

```json
GET _cat/shards?v

{
  "error": {
    "root_cause": [{
      "type": "security_exception",
      "reason": "no permissions for [indices:monitor/stats] and User [name=test-user, backend_roles=[], requestedTenant=null]"
    }]
  },
  "status": 403
}
```

[创建用户和角色]({{site.url}}{{site.baseurl}}/security/access-control/users-roles/)，将角色映射到用户，然后使用 curl、Postman 或任何其他客户端开始发送签名请求。然后在遇到错误时逐渐向角色添加权限。即使在你解决了一个权限错误后，同一请求可能会生成新的错误；插件只返回它遇到的第一个错误，所以继续尝试直到请求成功。

与其使用单个权限，你通常可以使用默认操作组的组合来实现所需的安全态势。请参阅[默认操作组]({{site.url}}{{site.baseurl}}/security/access-control/default-action-groups/)以获取每个组授予的权限描述。
{: .tip }


## 系统索引权限

系统索引权限在其他权限中是独特的，因为它们将一些传统上仅限管理员的可访问性扩展到非管理员用户。这些权限使普通用户能够修改映射到其角色的任何系统索引。唯一的例外是安全系统索引 `.opendistro_security`，它用于存储 Security 插件的配置 YAML 文件，仅对具有管理员证书的管理员可访问。

除了标准索引权限外，你还可以在 `roles.yml` 配置文件中的 `index_permissions` 下指定系统索引权限（请参阅 [roles.yml]({{site.url}}{{site.baseurl}}/security/configuration/yaml/#rolesyml)）。这涉及两个步骤的过程：1）在 `index_patterns` 部分添加系统索引，以及 2）在角色的 `allowed_actions` 部分指定 `system:admin/system_index`。

例如，授予用户修改存储告警插件配置的系统索引权限由索引模式 `.opendistro-alerting-config` 定义，其允许的操作定义为 `system:admin/system_index`。以下角色显示了如何将此系统索引权限与其他属性一起配置：

```yml
alerting-role:
  reserved: true
  hidden: false
  cluster_permissions:
    - 'cluster:admin/opendistro/alerting/alerts/ack'
    - 'cluster:admin/opendistro/alerting/alerts/get'
  index_permissions:
    - index_patterns:
        - .opendistro-alerting-config
    - allowed_actions:
        - 'system:admin/system_index'
```
{% include copy.html %}

系统索引权限还可以与通配符一起使用，以包含部分系统索引名称的所有变体。这可能很有用，但应谨慎使用以避免无意中授予对系统索引的访问权限。在为角色指定系统索引时，请记住以下注意事项：

* 指定系统索引的全名将访问限制为仅该索引：`.opendistro-alerting-config`。
* 指定系统索引的部分名称以及通配符可以访问以该名称开头的所有系统索引：`.opendistro-anomaly-detector*`。
* 虽然不建议——考虑到此角色定义授予的广泛访问权限——将 `*` 用于索引模式以及 `system:admin/system_index` 作为允许的操作会授予对所有系统索引的访问权限。

  在 `allowed_actions` 下单独输入通配符 `*` 不会自动授予对系统索引的访问权限。必须明确添加允许的操作 `system:admin/system_index`。
  {: .note }

以下示例显示了授予对所有系统索引访问权限的角色：

```yml
index_permissions:
    - index_patterns:
        - '*'
    - allowed_actions:
        - 'system:admin/system_index'
```


### 验证系统索引访问

你可以使用 [CAT indices]({{site.url}}{{site.baseurl}}/api-reference/cat/cat-indices/) 操作查看与权限配置中任何索引模式关联的所有索引，并验证权限是否提供了你预期的访问权限。例如，如果你想验证包含以前缀 `.kibana` 开头的系统索引的权限，你可以运行 `GET /_cat/indices/.kibana*` 调用以返回与该前缀关联的所有索引。

以下示例响应显示了与索引模式 `.kibana*` 关联的三个系统索引：

```json
health | status | index | uuid | pri | rep | docs.count | docs.deleted | store.size | pri.store.size
green open .kibana_1 XmTePICFRoSNf5O5uLgwRw 1 1 220 0 468.3kb 232.1kb
green open .kibana_2 XmTePICFRoSNf5O5uLgwRw 1 1 220 0 468.3kb 232.1kb
green open .kibana_3 XmTePICFRoSNf5O5uLgwRw 1 1 220 0 468.3kb 232.1kb
```


### 启用系统索引权限

具有权限 [`restapi:admin/roles`]({{site.url}}{{site.baseurl}}/security/access-control/api/#access-control-for-the-api) 的用户能够以与在 `roles.yml` 文件中为集群或索引权限相同的方式将系统索引权限映射到所有用户。但是，为了保留对此权限的某些控制，`plugins.security.system_indices.permissions.enabled` 设置允许你启用或禁用系统索引权限功能。此设置默认禁用。要启用系统索引权限功能，请将 `plugins.security.system_indices.permissions.enabled` 设置为 `true`。有关此设置的更多信息，请参阅[启用用户对系统索引的访问]({{site.url}}{{site.baseurl}}/security/configuration/yaml/#enabling-user-access-to-system-indexes)。

请记住，启用此功能并将系统索引权限映射到普通用户会使这些用户可以访问可能包含敏感信息和对集群健康至关重要的配置的索引。我们还建议在将用户映射到 `restapi:admin/roles` 时保持谨慎，因为此权限不仅使用户能够将系统索引权限分配给另一个用户，还能够将任何系统索引的访问权限分配给自己。
{: .warning }


## 集群权限

这些权限用于集群，不能精细应用。例如，你要么有权限拍摄快照（`cluster:admin/snapshot/create`），要么没有。因此，集群权限不能授予用户拍摄选定索引集快照的权限，同时阻止用户拍摄其他索引的快照。

以下权限中对 API 文档的交叉引用仅用于提供对权限的理解。如本节开头所述，权限通常与 API 相关，但不直接映射到它们。
{: .note }


### 摄取 API 权限

请参阅[摄取 API]({{site.url}}{{site.baseurl}}/api-reference/ingest-apis/index/)。

- cluster:admin/ingest/pipeline/delete
- cluster:admin/ingest/pipeline/get
- cluster:admin/ingest/pipeline/put
- cluster:admin/ingest/pipeline/simulate
- cluster:admin/ingest/processor/grok/get

### 异常检测权限

请参阅[异常检测 API]({{site.url}}{{site.baseurl}}/observing-your-data/ad/api/)。

- cluster:admin/opendistro/ad/detector/delete
- cluster:admin/opendistro/ad/detector/info
- cluster:admin/opendistro/ad/detector/jobmanagement
- cluster:admin/opendistro/ad/detector/preview
- cluster:admin/opendistro/ad/detector/run
- cluster:admin/opendistro/ad/detector/search
- cluster:admin/opendistro/ad/detector/stats
- cluster:admin/opendistro/ad/detector/write
- cluster:admin/opendistro/ad/detector/validate
- cluster:admin/opendistro/ad/detectors/get
- cluster:admin/opendistro/ad/result/search
- cluster:admin/opendistro/ad/result/topAnomalies
- cluster:admin/opendistro/ad/tasks/search

### 告警权限

请参阅[告警 API]({{site.url}}{{site.baseurl}}/observing-your-data/alerting/api/)。

- cluster:admin/opendistro/alerting/alerts/ack
- cluster:admin/opendistro/alerting/alerts/get
- cluster:admin/opendistro/alerting/destination/delete
- cluster:admin/opendistro/alerting/destination/email_account/delete
- cluster:admin/opendistro/alerting/destination/email_account/get
- cluster:admin/opendistro/alerting/destination/email_account/search
- cluster:admin/opendistro/alerting/destination/email_account/write
- cluster:admin/opendistro/alerting/destination/email_group/delete
- cluster:admin/opendistro/alerting/destination/email_group/get
- cluster:admin/opendistro/alerting/destination/email_group/search
- cluster:admin/opendistro/alerting/destination/email_group/write
- cluster:admin/opendistro/alerting/destination/get
- cluster:admin/opendistro/alerting/destination/write
- cluster:admin/opendistro/alerting/monitor/delete
- cluster:admin/opendistro/alerting/monitor/execute
- cluster:admin/opendistro/alerting/monitor/get
- cluster:admin/opendistro/alerting/monitor/search
- cluster:admin/opendistro/alerting/monitor/write

### 异步搜索权限

请参阅[异步搜索]({{site.url}}{{site.baseurl}}/search-plugins/async/index/)。

- cluster:admin/opendistro/asynchronous_search/stats
- cluster:admin/opendistro/asynchronous_search/delete
- cluster:admin/opendistro/asynchronous_search/get
- cluster:admin/opendistro/asynchronous_search/submit

### 索引状态管理权限

请参阅 [ISM API]({{site.url}}{{site.baseurl}}/im-plugin/ism/api/)。

- cluster:admin/opendistro/ism/managedindex/add
- cluster:admin/opendistro/ism/managedindex/change
- cluster:admin/opendistro/ism/managedindex/remove
- cluster:admin/opendistro/ism/managedindex/explain
- cluster:admin/opendistro/ism/managedindex/retry
- cluster:admin/opendistro/ism/policy/write
- cluster:admin/opendistro/ism/policy/get
- cluster:admin/opendistro/ism/policy/search
- cluster:admin/opendistro/ism/policy/delete

### 索引汇总权限

请参阅[索引汇总 API]({{site.url}}{{site.baseurl}}/im-plugin/index-rollups/rollup-api/)。

- cluster:admin/opendistro/rollup/index
- cluster:admin/opendistro/rollup/get
- cluster:admin/opendistro/rollup/search
- cluster:admin/opendistro/rollup/delete
- cluster:admin/opendistro/rollup/start
- cluster:admin/opendistro/rollup/stop
- cluster:admin/opendistro/rollup/explain

### 报告权限

请参阅[使用 Dashboards 界面创建报告]({{site.url}}{{site.baseurl}}/dashboards/reporting/)。

- cluster:admin/opendistro/reports/definition/create
- cluster:admin/opendistro/reports/definition/update
- cluster:admin/opendistro/reports/definition/on_demand
- cluster:admin/opendistro/reports/definition/delete
- cluster:admin/opendistro/reports/definition/get
- cluster:admin/opendistro/reports/definition/list
- cluster:admin/opendistro/reports/instance/list
- cluster:admin/opendistro/reports/instance/get
- cluster:admin/opendistro/reports/menu/download

### 转换作业权限

请参阅[转换 API]({{site.url}}{{site.baseurl}}/im-plugin/index-transforms/transforms-apis/)

- cluster:admin/opendistro/transform/index
- cluster:admin/opendistro/transform/get
- cluster:admin/opendistro/transform/preview
- cluster:admin/opendistro/transform/delete
- cluster:admin/opendistro/transform/start
- cluster:admin/opendistro/transform/stop
- cluster:admin/opendistro/transform/explain

### 可观测性权限

请参阅[可观测性安全]({{site.url}}{{site.baseurl}}/observing-your-data/observability-security/)。

- cluster:admin/opensearch/observability/create
- cluster:admin/opensearch/observability/update
- cluster:admin/opensearch/observability/delete
- cluster:admin/opensearch/observability/get

### 跨集群复制

请参阅[跨集群复制安全]({{site.url}}{{site.baseurl}}/tuning-your-cluster/replication-plugin/permissions/)。

- cluster:admin/plugins/replication/autofollow/update

### 重新索引

请参阅[重新索引文档]({{site.url}}{{site.baseurl}}/api-reference/document-apis/reindex/)。

- cluster:admin/reindex/rethrottle

### 快照存储库权限

请参阅[快照 API]({{site.url}}{{site.baseurl}}/api-reference/snapshots/index/)。

- cluster:admin/repository/delete
- cluster:admin/repository/get
- cluster:admin/repository/put
- cluster:admin/repository/verify

### 重新路由

请参阅[集群管理器任务限流]({{site.url}}{{site.baseurl}}/tuning-your-cluster/cluster-manager-task-throttling/)。

- cluster:admin/reroute

### 脚本权限

请参阅[脚本 API]({{site.url}}{{site.baseurl}}/api-reference/script-apis/index/)。

- cluster:admin/script/delete
- cluster:admin/script/get
- cluster:admin/script/put

### 更新设置权限

请参阅索引 API 页面上的[更新设置]({{site.url}}{{site.baseurl}}/api-reference/index-apis/update-settings/)。

- cluster:admin/settings/update

### 快照权限

请参阅[快照 API]({{site.url}}{{site.baseurl}}/api-reference/snapshots/index/)。

- cluster:admin/snapshot/create
- cluster:admin/snapshot/delete
- cluster:admin/snapshot/get
- cluster:admin/snapshot/restore
- cluster:admin/snapshot/status
- cluster:admin/snapshot/status*

### 任务权限

请参阅 API 参考部分中的[任务]({{site.url}}{{site.baseurl}}/api-reference/tasks/)。

- cluster:admin/tasks/cancel
- cluster:admin/tasks/test
- cluster:admin/tasks/testunblock

### 安全分析权限

请参阅 [API 工具]({{site.url}}{{site.baseurl}}/security-analytics/api-tools/index/)。

| **权限** | **描述** |
| :--- | :--- |
| cluster:admin/opensearch/securityanalytics/alerts/get | 获取告警的权限 |
| cluster:admin/opensearch/securityanalytics/alerts/ack | 确认告警的权限 |
| cluster:admin/opensearch/securityanalytics/detector/get | 获取检测器的权限 |
| cluster:admin/opensearch/securityanalytics/detector/search | 搜索检测器的权限 |
| cluster:admin/opensearch/securityanalytics/detector/write | 创建和更新检测器的权限 |
| cluster:admin/opensearch/securityanalytics/detector/delete | 删除检测器的权限 |
| cluster:admin/opensearch/securityanalytics/findings/get | 获取发现的权限 |
| cluster:admin/opensearch/securityanalytics/mapping/get | 按索引获取字段映射的权限 |
| cluster:admin/opensearch/securityanalytics/mapping/view/get | 按索引获取字段映射并查看已映射和未映射字段的权限 |
| cluster:admin/opensearch/securityanalytics/mapping/create | 创建字段映射的权限 |
| cluster:admin/opensearch/securityanalytics/mapping/update | 更新字段映射的权限 |
| cluster:admin/opensearch/securityanalytics/rules/categories | 获取所有规则类别的权限 |
| cluster:admin/opensearch/securityanalytics/rule/write | 创建和更新规则的权限 |
| cluster:admin/opensearch/securityanalytics/rule/search | 搜索规则的权限 |
| cluster:admin/opensearch/securityanalytics/rules/validate | 验证规则的权限 |
| cluster:admin/opensearch/securityanalytics/rule/delete | 删除规则的权限 |

### 监控权限

用于监控集群的集群权限适用于只读操作，例如检查集群健康状态和获取有关节点使用情况或集群中运行的任务的信息。

请参阅 [REST API 参考]({{site.url}}{{site.baseurl}}/api-reference/index/)。

- cluster:monitor/allocation/explain
- cluster:monitor/health
- cluster:monitor/main
- cluster:monitor/nodes/hot_threads
- cluster:monitor/nodes/info
- cluster:monitor/nodes/liveness
- cluster:monitor/nodes/stats
- cluster:monitor/nodes/usage
- cluster:monitor/remote/info
- cluster:monitor/state
- cluster:monitor/stats
- cluster:monitor/task
- cluster:monitor/task/get
- cluster:monitor/tasks/lists

### 索引模板

索引模板权限用于索引，但全局应用于集群。

请参阅[索引模板]({{site.url}}{{site.baseurl}}/im-plugin/index-templates/)。

- indices:admin/index_template/delete
- indices:admin/index_template/get
- indices:admin/index_template/put
- indices:admin/index_template/simulate
- indices:admin/index_template/simulate_index


## 索引权限

这些权限适用于索引或索引模式。你可能希望用户对所有索引（即 `*`）具有读取访问权限，但仅对少数索引（例如 `web-logs` 和 `product-catalog`）具有写入访问权限。

<!-- vale off -->

| **权限** | **描述** |
| :--- | :--- |
| `indices:admin/aliases` | [索引别名]({{site.url}}{{site.baseurl}}/im-plugin/index-alias/)的权限。 |
| `indices:admin/aliases/get` | 获取[索引别名]({{site.url}}{{site.baseurl}}/im-plugin/index-alias/)的权限。 |
| `indices:admin/analyze` | 使用[分析 API]({{site.url}}{{site.baseurl}}/api-reference/analyze-apis/) 的权限。 |
| `indices:admin/cache/clear` | [清除缓存]({{site.url}}{{site.baseurl}}/api-reference/index-apis/clear-index-cache/)的权限。 |
| `indices:admin/close` | [关闭索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/close-index/)的权限。 |
| `indices:admin/close*` | [关闭索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/close-index/)的权限。 |
| `indices:admin/create` | [创建索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/create-index/)的权限。 |
| `indices:admin/data_stream/create` | 创建[数据流]({{site.url}}{{site.baseurl}}/dashboards/im-dashboards/datastream/#creating-a-data-stream)的权限。 |
| `indices:admin/data_stream/delete` | [删除数据流]({{site.url}}{{site.baseurl}}/dashboards/im-dashboards/datastream/#deleting-a-data-stream)的权限。 |
| `indices:admin/data_stream/get` | [获取数据流]({{site.url}}{{site.baseurl}}/dashboards/im-dashboards/datastream/#viewing-a-data-stream)的权限。 |
| `indices:admin/delete` | [删除索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/delete-index/)的权限。 |
| `indices:admin/exists` | 使用[存在查询]({{site.url}}{{site.baseurl}}/query-dsl/term/exists/)的权限。 |
| `indices:admin/flush` | [刷新索引]({{site.url}}{{site.baseurl}}/dashboards/im-dashboards/index-management/#flushing-an-index)的权限。 |
| `indices:admin/flush*` | [刷新索引]({{site.url}}{{site.baseurl}}/dashboards/im-dashboards/index-management/#flushing-an-index)的权限。 |
| `indices:admin/forcemerge` | 强制合并索引和数据流的权限。 |
| `indices:admin/get` | 获取索引和映射的权限。 |
| `indices:admin/mapping/put` | 向索引添加新映射和字段的权限。 |
| `indices:admin/mappings/fields/get` | 获取映射字段的权限。 |
| `indices:admin/mappings/fields/get*` | 获取映射字段的权限。 |
| `indices:admin/mappings/get` | [获取映射]({{site.url}}{{site.baseurl}}/security-analytics/api-tools/mappings-api/#get-mappings)的权限。 |
| `indices:admin/open` | [打开索引]({{site.url}}{{site.baseurl}}/api-reference/index-apis/open-index/)的权限。 |
| `indices:admin/plugins/replication/index/setup/validate` | 验证与[远程集群]({{site.url}}{{site.baseurl}}/tuning-your-cluster/replication-plugin/getting-started/#set-up-a-cross-cluster-connection)连接的权限。 |
| `indices:admin/plugins/replication/index/start` | [启动跨集群复制]({{site.url}}{{site.baseurl}}/tuning-your-cluster/replication-plugin/getting-started/#start-replication)的权限。 |
| `indices:admin/plugins/replication/index/pause` | 暂停跨集群复制的权限。 |
| `indices:admin/plugins/replication/index/resume` | 恢复跨集群复制的权限。 |
| `indices:admin/plugins/replication/index/stop` | 停止跨集群复制的权限。 |
| `indices:admin/plugins/replication/index/update` | 更新跨集群复制设置的权限。 |
| `indices:admin/plugins/replication/index/status_check` | 检查跨集群复制状态的权限。 |
| `indices:admin/refresh` | 使用[索引刷新 API]({{site.url}}{{site.baseurl}}/dashboards/im-dashboards/index-management/#refreshing-an-index) 的权限。 |
| `indices:admin/refresh*` | 使用索引刷新 API 的权限。 |
| `indices:admin/resolve/index` | 解析索引名称、索引别名和数据流的权限。 |
| `indices:admin/rollover` | 执行[索引滚动]({{site.url}}{{site.baseurl}}/dashboards/im-dashboards/rollover/)的权限。 |
| `indices:admin/seq_no/global_checkpoint_sync` | 执行全局检查点同步的权限。 |
| `indices:admin/settings/update` | [更新索引设置]({{site.url}}{{site.baseurl}}/api-reference/index-apis/update-settings/)的权限。 |
| `indices:admin/shards/search_shards` | 执行[跨集群搜索]({{site.url}}{{site.baseurl}}/security/access-control/cross-cluster-search/)的权限。 |
| `indices:admin/template/delete` | [删除索引模板]({{site.url}}{{site.baseurl}}/im-plugin/index-templates/#delete-a-template)的权限。 |
| `indices:admin/template/get` | [获取索引模板]({{site.url}}{{site.baseurl}}/im-plugin/index-templates/#retrieve-a-template)的权限。 |
| `indices:admin/template/put` | [创建索引模板]({{site.url}}{{site.baseurl}}/im-plugin/index-templates/#create-a-template)的权限。 |
| `indices:admin/upgrade` | 管理员执行升级的权限。 |
| `indices:admin/validate/query` | 验证特定查询的权限。 |
| `indices:data/read/explain` | 运行 [Explain API]({{site.url}}{{site.baseurl}}/api-reference/explain/) 的权限。 |
| `indices:data/read/field_caps` | 运行[字段能力 API]({{site.url}}{{site.baseurl}}/field-types/supported-field-types/alias/#using-aliases-in-field-capabilities-api-operations) 的权限。 |
| `indices:data/read/field_caps*` | 运行字段能力 API 的权限。 |
| `indices:data/read/get` | 读取索引数据的权限。 |
| `indices:data/read/mget` | 在一个请求中运行[多个 GET 操作]({{site.url}}{{site.baseurl}}/api-reference/document-apis/multi-get/)的权限。 |
| `indices:data/read/mget*` | 在一个请求中运行多个 GET 操作的权限。 |
| `indices:data/read/msearch` | 将[多个搜索]({{site.url}}{{site.baseurl}}/api-reference/multi-search/)请求合并到单个请求中运行的权限。 |
| `indices:data/read/msearch/template` | 将[多个搜索模板]({{site.url}}{{site.baseurl}}/api-reference/search-template/#multiple-search-templates)打包并在单个请求中发送到 OpenSearch 集群的权限。 |
| `indices:data/read/mtv` | 通过单个请求检索多个词向量的权限。 |
| `indices:data/read/mtv*` | 通过单个请求检索多个词向量的权限。 |
| `indices:data/read/plugins/replication/file_chunk` | 在分段复制期间检查文件的权限。 |
| `indices:data/read/plugins/replication/changes` | 更改分段复制设置的权限。 |
| `indices:data/read/scroll` | 滚动数据的权限。 |
| `indices:data/read/scroll/clear` | 清除读取滚动数据的权限。 |
| `indices:data/read/search` | [搜索]({{site.url}}{{site.baseurl}}/api-reference/search/)数据的权限。 |
| `indices:data/read/search*` | 搜索数据的权限。 |
| `indices:data/read/search/template` | 读取搜索模板的权限。 |
| `indices:data/read/tv` | 检索特定文档字段中术语的信息和统计数据的权限。 |
| `indices:data/write/bulk` | 运行[批量]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/)请求的权限。 |
| `indices:data/write/bulk*` | 运行批量请求的权限。 |
| `indices:data/write/delete` | [删除文档]({{site.url}}{{site.baseurl}}/api-reference/document-apis/delete-document/)的权限。 |
| `indices:data/write/delete/byquery` | 删除[匹配查询]({{site.url}}{{site.baseurl}}/api-reference/document-apis/delete-by-query/)的所有文档的权限。 |
| `indices:data/write/plugins/replication/changes` | 更改索引内数据复制配置和设置的权限。 |
| `indices:data/write/index` | 向现有索引添加文档的权限。另请参阅[索引文档]({{site.url}}{{site.baseurl}}/api-reference/document-apis/index-document/)。 |
| `indices:data/write/reindex` | 运行[重新索引]({{site.url}}{{site.baseurl}}/im-plugin/reindex-data/)的权限。 |
| `indices:data/write/update` | 更新索引的权限。 |
| `indices:data/write/update/byquery` | 运行脚本更新[匹配查询]({{site.url}}{{site.baseurl}}/api-reference/document-apis/update-by-query/)的所有文档的权限。 |
| `indices:monitor/data_stream/stats` | 流式统计数据的权限。 |
| `indices:monitor/recovery` | 访问恢复统计数据的权限。 |
| `indices:monitor/segments` | 访问分段统计数据的权限。 |
| `indices:monitor/settings/get` | 获取监控设置的权限。 |
| `indices:monitor/shard_stores` | 访问分片存储统计数据的权限。 |
| `indices:monitor/stats` | 访问监控统计数据的权限。 |
| `indices:monitor/upgrade` | 访问升级统计数据的权限。 |

<!-- vale on -->


## Security REST 权限

这些权限适用于 REST API 以控制对端点的访问。授予对任何这些权限的访问将允许用户更改 Security 插件的基本操作组件。
允许访问这些端点有可能触发集群中的操作更改。请谨慎操作。
{: .warning }

- restapi:admin/actiongroups
- restapi:admin/allowlist
- restapi:admin/internalusers
- restapi:admin/nodesdn
- restapi:admin/roles
- restapi:admin/rolesmapping
- restapi:admin/ssl/certs/info
- restapi:admin/ssl/certs/reload
- restapi:admin/tenants
