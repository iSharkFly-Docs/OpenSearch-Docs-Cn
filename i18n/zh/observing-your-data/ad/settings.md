---
layout: default
title: 设置
parent: 异常检测
nav_order: 4
redirect_from: 
  - /monitoring-plugins/ad/settings/
---

# 异常检测设置

异常检测插件向标准 OpenSearch 集群设置添加了多个设置。
这些设置是动态的，因此你可以更改插件的默认行为而无需重启集群。要了解有关静态和动态设置的更多信息，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

你可以将设置标记为 `persistent`（持久）或 `transient`（临时）。

例如，要更新结果索引的保留期：

```json
PUT _cluster/settings
{
  "transient": {
    "plugins.anomaly_detection.ad_result_history_retention_period": "5m"
  }
}
```

设置 | 默认值 | 描述
:--- | :--- | :---
plugins.anomaly_detection.enabled | True | 异常检测插件是否启用。如果禁用，所有检测器立即停止运行。
plugins.anomaly_detection.max_anomaly_detectors | 1,000 | 用户可以创建的非高基数检测器（无类别字段）的最大数量。
plugins.anomaly_detection.max_multi_entity_anomaly_detectors | 10 | 集群中高基数检测器（有类别字段）的最大数量。
plugins.anomaly_detection.max_anomaly_features | 5 | 检测器的最大特征数。
plugins.anomaly_detection.ad_result_history_rollover_period | 12h | 检查滚动条件的频率。如果为 `true`，异常检测插件将结果索引滚动到新索引。
plugins.anomaly_detection.ad_result_history_max_docs_per_shard | 1,350,000,000 | 结果索引单个分片中的最大文档数。异常检测插件只计算主分片中已刷新的文档。
plugins.anomaly_detection.max_entities_per_query | 1,000,000 | 高基数检测器每个检测间隔的最大唯一值。默认情况下，如果类别字段在检测器间隔中有超过配置的唯一值，异常检测插件会按类别值的自然顺序（例如，实体 `ab` 在 `bc` 之前）对它们进行排序，然后选择顶部值。
plugins.anomaly_detection.max_entities_for_preview | 5 | 高基数检测器预览操作显示的最大唯一类别字段值。默认情况下，如果类别字段在检测器间隔中有超过配置的唯一值，异常检测插件会按类别值的自然顺序（例如，实体 `ab` 在 `bc` 之前）对它们进行排序，然后选择顶部值。
plugins.anomaly_detection.max_primary_shards | 10 | 异常检测索引可以拥有的最大主分片数。
plugins.anomaly_detection.filter_by_backend_roles | False | 当你启用安全插件并将其设置为 `true` 时，异常检测插件会根据用户的后端角色过滤结果。
plugins.anomaly_detection.max_batch_task_per_node | 10 | 启动历史分析会触发批处理任务。此设置是每个数据节点可以运行的批处理任务数。你可以将此设置从 1 调整到 1,000。如果数据节点无法支持所有批处理任务，并且你不确定数据节点是否能够运行更多历史分析，请添加更多数据节点，而不是将此设置更改为更高的值。增加此值可能会给每个数据节点带来更多负载。
plugins.anomaly_detection.max_old_ad_task_docs_per_detector | 1 | 你可以多次对同一检测器运行历史分析。对于每次运行，异常检测插件都会创建一个新任务。此设置是插件保留的先前任务数。将此值设置为至少 1 以跟踪其上次运行。你可以保留最多 1,000 个旧任务以避免压垮集群。
plugins.anomaly_detection.batch_task_piece_size | 1,000 | 历史任务的日期范围被分成较小的片段，异常检测插件逐片运行任务。每个片段默认包含 1,000 个检测间隔。例如，如果检测器间隔是 1 分钟，一个片段是 1,000 分钟，则每 1,000 分钟查询一次特征数据。你可以将此设置从 1 更改为 10,000。
plugins.anomaly_detection.batch_task_piece_interval_seconds | 5 | 在同一历史分析任务的两个片段之间添加时间间隔。此间隔防止任务消耗太多可用资源并使其他操作（如搜索和批量索引）饥饿。你可以将此设置从 1 更改为 600 秒。
plugins.anomaly_detection.max_top_entities_for_historical_analysis | 1,000 | 高基数检测器历史分析运行的最大顶级实体数。范围是 1 到 10,000。
plugins.anomaly_detection.max_running_entities_per_detector_for_historical_analysis | 10 | 高基数检测器分析可以并行运行的实体任务数。集群上可用的任务槽也会影响并行运行的实体数。如果集群有 3 个数据节点，每个数据节点默认有 10 个任务槽。假设你已经有两个高基数检测器，每个都运行 10 个实体。如果你启动一个占用 1 个任务槽的单实体检测器，可用的任务槽数是 10 * 3 - 10 * 2 - 1 = 9。如果你现在启动一个新的高基数检测器，检测器只能并行运行 9 个实体而不是 10 个。你可以根据集群的能力将此值从 1 调整到 1,000。如果你设置更高的值，异常检测插件会更快地运行历史分析，但也会消耗更多资源。
plugins.anomaly_detection.max_cached_deleted_tasks | 1,000 | 你可以根据需要多次对单个检测器重新运行历史分析。异常检测插件只保留有限数量的旧任务，默认 1 个旧任务。如果你对检测器运行三次历史分析，最旧的任务将被删除。由于历史分析在短时间内生成大量异常结果，因此有必要清理已删除任务的异常结果。使用此字段，你可以配置最多缓存多少已删除任务。插件在删除任务时清理任务的结果。如果插件未能执行此清理，它会将任务的结果添加到缓存中，每小时的 cron 作业执行清理。你可以使用此设置来限制多少旧任务被放入缓存以避免 DDoS 攻击。一小时后，如果你仍然在缓存中找到旧任务结果，请使用[删除检测器结果 API]({{site.url}}{{site.baseurl}}/monitoring-plugins/ad/api/#delete-detector-results)手动删除任务结果。你可以将此设置从 1 调整到 10,000。
plugins.anomaly_detection.delete_anomaly_result_when_delete_detector | False | 当你删除检测器时，异常检测插件是否删除异常结果。如果你想节省一些磁盘空间，特别是如果你有高基数检测器生成大量结果，请将此字段设置为 true。或者，你可以使用[删除检测器结果 API]({{site.url}}{{site.baseurl}}/monitoring-plugins/ad/api/#delete-detector-results)手动删除结果。
plugins.anomaly_detection.dedicated_cache_size | 10 | 如果高基数检测器的实时分析成功启动，异常检测插件保证每个节点在内存中保留 10 个（可通过此设置动态调整）实体的模型。如果实体数量超过此限制，插件会将额外实体的模型放入所有检测器共享的内存空间。实际实体数量因你可用的内存和实体的频率而异。如果你希望插件保证在内存中保留更多实体的模型，并且你的集群有足够的内存，你可以增加此设置值。
plugins.anomaly_detection.max_concurrent_preview | 2 | 最大并发预览数。你可以使用此设置来限制资源使用。
plugins.anomaly_detection.model_max_size_percent | 0.1 | 模型内存百分比的上限。
plugins.anomaly_detection.door_keeper_in_cache.enabled | False | 当设置为 `true` 时，OpenSearch 会在非活动实体缓存前放置一个布隆过滤器，以过滤掉不太可能出现超过一次的项目。
plugins.anomaly_detection.hcad_cold_start_interpolation.enabled | False | 当设置为 `true` 时，在高基数异常检测（HCAD）冷启动中启用插值。
