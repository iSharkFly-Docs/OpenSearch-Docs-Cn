---
layout: default
title: 集群管理器任务限流
nav_order: 10
has_children: false
---

# 集群管理器任务限流

对于许多集群状态更新，例如定义映射或创建索引，节点会向集群管理器提交任务。集群管理器维护一个这些任务的待处理任务队列，并在单线程环境中运行它们。当节点发送数以万计的资源密集型任务（如 `put-mapping` 或快照任务）时，这些任务可能会在队列中堆积并淹没集群管理器。这会影响集群管理器的性能，进而可能影响整个集群的可用性。

第一道防线是在调用节点中实施机制，以避免对集群管理器的任务过载。然而，即使有这些机制，集群管理器也需要一种内置的方式来保护自己：集群管理器任务限流。

要启用集群管理器任务限流，你需要设置限流阈值。集群管理器使用限流阈值来确定是否拒绝任务。

集群管理器根据任务类型拒绝任务。对于任何传入的任务，集群管理器评估待处理任务队列中相同类型任务的总数。如果此数量超过该任务类型的阈值，集群管理器将拒绝传入的任务。拒绝任务不会影响其他类型的任务。例如，如果集群管理器拒绝了 `put-mapping` 任务，它仍然可以接受后续的 `create-index` 任务。

当集群管理器拒绝任务时，节点执行指数退避重试以重新提交任务给集群管理器。如果重试在超时期限内不成功，OpenSearch 返回集群超时错误。

## 设置限流阈值

你可以通过在 `cluster_manager.throttling.thresholds` 对象中指定阈值并更新 [OpenSearch 集群设置]({{site.url}}{{site.baseurl}}/api-reference/cluster-settings)来设置限流阈值。该设置是动态的，因此你可以在不重启集群的情况下更改此功能的默认行为。

默认情况下，所有任务类型的限流都是禁用的。
{: .note}

请求格式如下：

```json
PUT _cluster/settings
{
  "persistent": {
    "cluster_manager.throttling.thresholds" : {
      "<task-type>" : {
          "value" : <threshold limit>
      }
    }
  }
}
```

下表描述了 `cluster_manager.throttling.thresholds` 对象。

字段名称 | 描述
:--- | :---
task-type | 任务类型。有关有效值的列表，请参阅[支持的任务类型](#支持的任务类型)。
value | 集群管理器待处理任务队列中 `task-type` 类型任务的最大数量。默认为 `-1`（无任务限流）。

## 支持的任务类型

支持以下任务类型：

- `create-index`
- `update-settings`
- `cluster-update-settings`
- `auto-create`
- `delete-index`
- `delete-dangling-index`
- `create-data-stream`
- `remove-data-stream`
- `rollover-index`
- `index-aliases`
- `put-mapping`
- `create-index-template`
- `remove-index-template`
- `create-component-template`
- `remove-component-template`
- `create-index-template-v2`
- `remove-index-template-v2`
- `put-pipeline`
- `delete-pipeline`
- `create-persistent-task`
- `finish-persistent-task`
- `remove-persistent-task`
- `update-task-state`
- `put-script`
- `delete-script`
- `put-repository`
- `delete-repository`
- `create-snapshot`
- `delete-snapshot`
- `update-snapshot-state`
- `restore-snapshot`
- `cluster-reroute-api`

#### 示例请求

以下请求将 `put-mapping` 任务类型的限流阈值设置为 100：

```json
PUT _cluster/settings
{
  "persistent": {
    "cluster_manager.throttling.thresholds": {
      "put-mapping": {
        "value": 100
      }
    }
  }
}
```

将阈值设置为 `-1` 以禁用任务类型的限流。
{: .note}
