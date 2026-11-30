---
layout: default
title: 代理记忆保留
parent: 代理记忆
grand_parent: 记忆和上下文
nav_order: 30
---

# 代理记忆保留
**3.8 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关该功能进展的更新或如果您想留下反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/) 上的讨论。
{: .warning}

默认情况下，代理记忆会无限期累积，这会增加存储使用量并可能导致代理检索到过时的记忆。要自动删除旧的或过量的记忆，请为 [记忆容器]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/#memory-containers) 定义一个_保留策略_。保留策略为每种记忆类型指定年龄限制、数量限制或两者兼有。后台作业按计划强制执行该策略。它删除超过数量限制的 `sessions`、`long-term` 和 `history` 记忆，或删除超过年龄限制的 `sessions` 和 `long-term` 记忆。相比之下，`working` 记忆不受保留策略约束，当其父会话不再存在时会被删除。要控制 `working` 记忆的保留时间，请为 `sessions` 配置保留策略。

您可以通过固定 `sessions` 和 `long-term` 记忆，使其不受保留策略约束。有关更多信息，请参见[固定记忆](#pinning-memories)。

## 启用记忆保留

保留功能默认禁用。要在整个集群范围内启用它，请配置以下动态集群设置：

```json
PUT /_cluster/settings
{
  "persistent": {
    "plugins.ml_commons.memory.retention_enabled": true
  }
}
```
{% include copy-curl.html %}

## 定义保留策略

`retention_policy` 对象在容器的 `configuration` 对象中指定，并将每种记忆类型映射到该类型的保留限制。将 `{memory_type}` 替换为 `sessions`、`long-term` 或 `history`：

```json
"configuration": {
  "retention_policy": {
    "{memory_type}": {
      "retention_days": 90,
      "max_count": 5000
    }
  }
}
```

每个 `{memory_type}` 对象接受以下可选字段。当两个字段都设置时，如果记忆违反任一规则都会被删除。

字段 | 数据类型 | 支持的记忆类型 | 描述
:--- | :--- | :--- | :---
`retention_days` | 整数 | `sessions`, `long-term` | 删除超过此天数的记忆，从记忆的 `last_updated_time` 开始计算。
`max_count` | 整数 | `sessions`, `long-term`, `history` | 最多保留此数量的记忆，优先删除最旧的。会话和长期记忆按 `last_updated_time` 排序；历史记忆按 `created_time` 排序。

保留规则仅在容器存储该记忆类型时才生效。要存储 `long-term` 和 `history` 记忆，您必须配置 `strategies`；否则，这些类型的保留规则将无效。有关更多信息，请参见[创建的索引]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/create-memory-container/#the-created-indexes)。
{: .note}

### 配置保留策略

要在创建记忆容器时配置策略，请在创建请求中包含 `retention_policy` 字段。以下示例创建一个具有会话跟踪、策略和保留策略的容器，该策略保留最多 5,000 个会话 90 天，并将长期记忆限制为 2,000 个条目：

```json
POST /_plugins/_ml/memory_containers/_create
{
  "name": "my-agent-memory",
  "configuration": {
    "embedding_model_type": "TEXT_EMBEDDING",
    "embedding_model_id": "your-embedding-model-id",
    "embedding_dimension": 1024,
    "llm_id": "your-llm-model-id",
    "strategies": [
      {
        "type": "SEMANTIC",
        "namespace": ["user_id"]
      }
    ],
    "retention_policy": {
      "sessions": {
        "retention_days": 90,
        "max_count": 5000
      },
      "long-term": {
        "max_count": 2000
      }
    }
  }
}
```
{% include copy-curl.html %}

您还可以随时通过在更新请求中发送 `retention_policy` 对象来为现有容器添加保留策略：

```json
PUT /_plugins/_ml/memory_containers/{memory_container_id}
{
  "configuration": {
    "retention_policy": {
      "sessions": {
        "retention_days": 90,
        "max_count": 5000
      },
      "long-term": {
        "max_count": 2000
      }
    }
  }
}
```
{% include copy-curl.html %}

策略适用于容器中的所有记忆，包括在您添加策略之前创建的记忆。例如，向持有 10,000 个会话的容器添加 `max_count` 为 100 将删除 9,900 个最近最少更新的会话。要保留特定记忆，请在添加策略之前[固定](#pinning-memories)它们。
{: .warning}

### 查看保留策略

要查看存储的策略，请使用 [获取记忆容器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/get-memory-container/) 检索容器：

```json
GET /_plugins/_ml/memory_containers/{memory_container_id}
```
{% include copy-curl.html %}

### 更新保留策略

更新 `retention_policy` 会将您的更改合并到现有策略中，而不是替换它。您省略的记忆类型和字段将保持不变。

要删除单个字段，将其设置为 `null`。例如，以下请求通过从 `sessions` 中删除 `retention_days` 来更新[配置保留策略](#configuring-a-retention-policy)示例中的策略，同时保持 5,000 的 `max_count`：

```json
PUT /_plugins/_ml/memory_containers/{memory_container_id}
{
  "configuration": {
    "retention_policy": {
      "sessions": {
        "retention_days": null
      }
    }
  }
}
```
{% include copy-curl.html %}

### 禁用容器的保留功能

要禁用整个容器的保留功能，将 `retention_policy` 设置为 `null`：

```json
PUT /_plugins/_ml/memory_containers/{memory_container_id}
{
  "configuration": {
    "retention_policy": null
  }
}
```
{% include copy-curl.html %}

将 `retention_policy` 设置为 `null` 与省略它不同。省略策略会使容器符合[集群级别默认设置](#default-settings)的条件；将其设置为 `null` 会使容器免受这些默认设置的影响。即使在集群范围内禁用保留功能时，您也可以发送此请求。

## 固定记忆

固定记忆可使其在容器的[保留策略](#defining-a-retention-policy)下免于删除。您可以固定 `sessions` 和 `long-term` 记忆。固定 `sessions` 会保留其所有 `working` 记忆。由于固定的记忆永远不会被删除，它们可能会随时间累积。要减小容器大小，请取消固定不再需要保护的 `sessions`。

固定可保护记忆免于删除，但不会改变其年龄。记忆的年龄从其 `last_updated_time` 开始计算，只有当其内容发生变化时才会推进，例如当 `working` 记忆添加到会话或 `long-term` 记忆更新时。固定不会更新此时间戳，因此如果您以后取消固定记忆，其年龄仍然反映其上次内容更改，并且可能立即符合删除条件。

使用以下请求字段固定记忆。

字段 | 数据类型 | 描述
:--- | :--- | :---
`pinned` | 布尔值 | 设置为 `true` 以固定记忆或设置为 `false` 以取消固定。对 `sessions` 和 `long-term` 记忆有效。

以下示例固定记忆（将 `memory_type` 指定为 `sessions` 或 `long-term`）：

```json
PUT /_plugins/_ml/memory_containers/{memory_container_id}/memories/{memory_type}/{memory_id}
{
  "pinned": true
}
```
{% include copy-curl.html %}

## 保留作业

后台作业按[计划](#retention-job-schedule)（默认每 24 小时）强制执行保留策略。由于强制执行是按计划而不是连续的，因此已超过其年龄或数量限制的记忆仍会在搜索结果中返回，直到作业下次运行并删除它。

记忆将根据以下限制进行评估：

- `retention_days` 从记忆的 `last_updated_time` 开始计算。向会话添加 `working` 记忆会推进会话的时间戳，因此活动对话会被保留。固定记忆不会推进它。
- `max_count` 适用于任何年龄。如果容器持有的某类型非固定记忆超过 `max_count`，则会删除最旧的记忆，直到剩余 `max_count` 个，即使它们比 `retention_days` 新。
- 当记忆类型设置两个限制时，如果记忆超过任一限制，则会被删除。

在强制执行 `max_count` 时，每次运行最多删除容器中每种记忆类型的 50,000 个记忆。较大的积压会在连续的运行中减少，因此远远超过其 `max_count` 的容器可能需要几次运行才能达到限制。基于 `retention_days` 的删除不受限制。

当作业驱逐 `sessions` 记忆时，它首先删除其 `working` 记忆，以便不会创建孤儿。手动删除 `sessions` 记忆不会删除其 `working` 记忆，从而使它们成为孤儿。在强制执行策略后，作业会删除 `created_time` 早于 `orphan_ttl_days` 的孤儿 `working` 记忆。作业第一次检查容器是否有孤儿时，它会记录基线并不删除任何内容，因此该容器中的孤儿删除在基线之后 `orphan_ttl_days` 开始。

孤儿清理仅针对具有保留策略且创建时 `disable_session` 设置为 `false`（默认值）的容器运行。在没有保留策略的容器中，孤儿 `working` 记忆将无限期保留。

创建时 `disable_session` 设置为 `true` 的容器不存储 `sessions` 记忆，因此前述两种机制都不适用于它。其 `working` 记忆仅通过 `plugins.ml_commons.memory.working_memory_ttl_days` 设置删除，该设置默认禁用。在您将其设置为正值之前，这些容器会无限期保留 `working` 记忆。有关更多信息，请参见[记忆保留设置](#memory-retention-settings)。

当多租户处于活动状态时，作业将被禁用。在这种情况下，即使对于具有策略的容器，也不会强制执行保留。

## 暂停保留

要在保留配置的保留策略的同时暂停保留，请将 `plugins.ml_commons.memory.retention_enabled` 设置为 `false`。将其设置回 `true` 将恢复强制执行。

## 记忆保留设置

您可以使用以下动态集群设置自定义保留行为：

- `plugins.ml_commons.memory.retention_enabled`（布尔值）：在整个集群范围内启用保留。当此设置为 `false` 时，保留作业不会删除任何内容，并且容器 API 会拒绝 `retention_policy`。默认值为 `false`。

- `plugins.ml_commons.memory.retention_job_throttle_seconds`（整数）：指定保留作业在处理删除了记忆的容器后，在继续处理下一个容器之前暂停多长时间。增加此值以减少集群负载。有效值在 `[1, 60]` 范围内。默认值为 `5`。

- `plugins.ml_commons.memory.working_memory_ttl_days`（整数）：在创建 `working` 记忆后此天数删除它。仅适用于创建时 `disable_session` 设置为 `true` 的容器。由于这些容器不存储 `sessions` 记忆，因此此设置是删除其 `working` 记忆的唯一机制。有效值在 `[1, 365]` 范围内。默认值为 `-1`（禁用）。

- `plugins.ml_commons.memory.orphan_ttl_days`（整数）：删除其父 `sessions` 记忆不再存在的 `working` 记忆，从 `working` 记忆的 `created_time` 开始计算。有关更多信息，请参见[保留作业](#retention-job)。有效值在 `[1, 365]` 范围内。默认值为 `7`。

### 默认设置

默认设置适用于未设置自己保留策略的任何容器。它们仅在[为集群启用保留](#enabling-memory-retention)后生效；在此之前，它们会被存储但不起作用。一旦启用保留，下一个计划的作业将把它们应用于没有策略的容器，并删除超过默认值的任何记忆，包括在您设置默认值之前创建的记忆。

默认值仅应用于容器一次；稍后更改这些设置不会更新已应用默认值的容器。要使容器免受默认值的影响，请将其 `retention_policy` 设置为 `null`。要在应用默认值后更新容器的策略，请使用[更新记忆容器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/update-memory-container/)。

以下每个动态设置提供[保留策略](#defining-a-retention-policy)一个字段的默认值。默认值 `-1` 表示该字段不应用默认值：

- `plugins.ml_commons.memory.default_session_retention_days`（整数）：设置 `sessions` 记忆的默认 `retention_days`。有效值在 `[1, 3650]` 范围内。默认值为 `-1`。

- `plugins.ml_commons.memory.default_session_max_count`（整数）：设置 `sessions` 记忆的默认 `max_count`。有效值在 `[1, 1000000]` 范围内。默认值为 `-1`。

- `plugins.ml_commons.memory.default_long_term_max_count`（整数）：设置 `long-term` 记忆的默认 `max_count`。有效值在 `[1, 1000000]` 范围内。默认值为 `-1`。

- `plugins.ml_commons.memory.default_history_max_count`（整数）：设置 `history` 记忆的默认 `max_count`。有效值在 `[1, 10000000]` 范围内。默认值为 `-1`。

### 保留作业计划

<!-- TODO: When this feature goes GA, revisit the retention_job_interval_hours behavior (currently static-like; dynamic interval updates are planned for a future release). -->

以下设置控制保留作业计划。在启动集群之前在 `opensearch.yml` 中设置它。作业在启动时首次计划时读取一次；通过集群设置 API 在运行的集群上更新它不会生效：

- `plugins.ml_commons.memory.retention_job_interval_hours`（整数）：指定保留作业运行的频率（以小时为单位）。有效值在 `[1, 168]` 范围内。默认值为 `24`。

## 下一步

- 有关记忆容器和代理记忆的更多信息，请参见[代理记忆]({{site.url}}{{site.baseurl}}/ml-commons-plugin/agentic-memory/)。
- 有关容器创建 API 参考，请参见[创建记忆容器 API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/agentic-memory-apis/create-memory-container/)。
