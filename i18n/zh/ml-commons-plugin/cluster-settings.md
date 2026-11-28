---
layout: default
title: ML Commons 集群设置
has_children: false
nav_order: 10
---

# ML Commons 集群设置


要为机器学习（ML）增强和自定义您的 OpenSearch 集群，您可以在 'opensearch.yml' 文件中为 ML Commons 插件添加和修改多个配置设置。

要了解有关静态和动态设置的更多信息，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

## ML 节点

默认情况下，ML 任务和模型仅在 ML 节点上运行。当配置为不带 `data` 节点角色时，ML 节点不存储任何分片，而是在运行时计算资源需求。要使用 ML 节点，请在 `opensearch.yml` 文件中创建一个节点。为您的节点指定一个自定义名称，并将节点角色定义为 `ml`：

```yml
node.roles: [ ml ]
```

### 设置具有专用 ML 节点的集群

要设置具有专用 ML 节点的集群，请参阅示例 [Docker compose 文件](https://github.com/opensearch-project/ml-commons/blob/main/docs/docker/docker-compose.yml)。

## 仅在 ML 节点上运行任务和模型

如果为 `true`，ML Commons 任务和模型仅在 ML 节点上运行 ML 任务。如果为 `false`，任务和模型首先在 ML 节点上运行。如果不存在 ML 节点，则任务和模型在数据节点上运行。

我们建议在专用 ML 节点上运行 ML 工作负载，而不是在数据节点上。从 OpenSearch 2.5 开始，默认情况下 ML 任务仅在 ML 节点上运行。要在数据节点上测试模型，请将 `plugins.ml_commons.only_run_on_ml_node` 设置为 `false`。

我们建议在生产集群上将 `plugins.ml_commons.only_run_on_ml_node` 设置为 `true`。
{: .tip}


### 设置

```
plugins.ml_commons.only_run_on_ml_node: true
```

### 值

- 默认值：`true`
- 值范围：`true` 或 `false`

## 将任务分派到 ML 节点

`round_robin` 使用轮询路由将 ML 任务分派到 ML 节点。`least_load` 从所有 ML 节点收集运行时信息，如 JVM 堆内存使用情况和正在运行的任务，然后将任务分派到负载最低的 ML 节点。


### 设置

```
plugins.ml_commons.task_dispatch_policy: round_robin
```


### 值

- 默认值：`round_robin`
- 值范围：`round_robin` 或 `least_load`

## 设置每个节点的 ML 任务数

设置每个 ML 节点上可以运行的 ML 任务数。当设置为 `0` 时，任何节点上都不会运行 ML 任务。

### 设置

```
plugins.ml_commons.max_ml_task_per_node: 10
```

### 值

- 默认值：`10`
- 值范围：[0, 10,000]

## 设置每个节点的 ML 模型数

设置可以部署到每个 ML 节点的 ML 模型数。当设置为 `0` 时，任何节点上都不能部署 ML 模型。

### 设置

```
plugins.ml_commons.max_model_on_node: 10
```

### 值

- 默认值：`10`
- 值范围：[0, 10,000]

## 设置同步作业间隔

当使用 [Profile API]({{site.url}}{{site.baseurl}}/ml-commons-plugin/api/profile/) 返回运行时信息时，ML Commons 将运行一个定期作业来同步每个节点上新部署或取消部署的模型。当设置为 `0` 时，ML Commons 立即停止同步作业。


### 设置

```
plugins.ml_commons.sync_up_job_interval_in_seconds: 3
```

### 值

- 默认值：`3`
- 值范围：[0, 86,400]

## 预测监控请求

控制一个节点上监控多少个预测请求。如果设置为 `0`，OpenSearch 会清除缓存中所有监控的预测请求，并且不会监控新的预测请求。

### 设置

```
plugins.ml_commons.monitoring_request_count: 100
```

### 值范围

- 默认值：`100`
- 值范围：[0, 10,000,000]

## 每个节点的注册模型任务

控制一个节点上可以并行运行多少个注册模型任务。如果设置为 `0`，则无法在任何节点上运行注册模型任务。

### 设置

```
plugins.ml_commons.max_register_model_tasks_per_node: 10
```


### 值

- 默认值：`10`
- 值范围：[0, 10]


## 每个节点的部署模型任务

控制一个节点上可以并行运行多少个部署模型任务。如果设置为 0，则无法将模型部署到任何节点。

### 设置

```
plugins.ml_commons.max_deploy_model_tasks_per_node: 10
```

### 值

- 默认值：`10`
- 值范围：[0, 10]

## 使用 URL 注册模型

此设置使您能够使用 URL 注册模型。默认情况下，ML Commons 仅允许从 OpenSearch 模型仓库注册[预训练]({{site.url}}{{site.baseurl}}//ml-commons-plugin/pretrained-models/)模型。

### 设置

```
plugins.ml_commons.allow_registering_model_via_url: false
```

### 值

- 默认值：false
- 有效值：`false`、`true`

## 使用本地文件注册模型

此设置使您能够使用本地文件注册模型。默认情况下，ML Commons 仅允许从 OpenSearch 模型仓库注册[预训练]({{site.url}}{{site.baseurl}}//ml-commons-plugin/pretrained-models/)模型。

### 设置

```
plugins.ml_commons.allow_registering_model_via_local_file: false
```

### 值

- 默认值：false
- 有效值：`false`、`true`

## 添加受信任 URL

默认值允许您从任何 http/https/ftp/本地文件注册模型文件。您可以更改此值以限制受信任的模型 URL。


### 设置

此受信任 URL 设置的默认 URL 值不安全。为了安全起见，请使用您自己的正则表达式字符串指向包含您模型的受信任仓库，例如 `https://github.com/opensearch-project/ml-commons/blob/2.x/ml-algorithms/src/test/resources/org/opensearch/ml/engine/algorithms/text_embedding/*`。
{: .warning }


```
plugins.ml_commons.trusted_url_regex: <model-repository-url>
```

### 值

- 默认值：`"^(https?|ftp|file)://[-a-zA-Z0-9+&@#/%?=~_|!:,.;]*[-a-zA-Z0-9+&@#/%=~_|]"`
- 值范围：Java 正则表达式（regex）字符串

## 分配任务超时

分配 ML 任务将存活多少秒。超时后，任务将失败。

### 设置

```
plugins.ml_commons.ml_task_timeout_in_seconds: 600
```

### 值

- 默认值：600
- 值范围：[1, 86,400]

## 设置原生内存阈值

设置一个断路器，在运行 ML 任务之前检查所有系统内存使用情况。如果原生内存超过阈值，OpenSearch 将抛出异常并停止运行任何 ML 任务。

值基于可用内存的百分比。当设置为 `0` 时，不会运行任何 ML 任务。当设置为 `100` 时，断路器关闭且不存在阈值。

从 OpenSearch 2.5 开始，ML Commons 运行原生内存断路器以避免在加载过多模型时出现内存不足错误。默认情况下，原生内存阈值为 90%。如果内存使用超过阈值，ML Commons 将返回错误。出于测试目的，您可以通过将 `plugins.ml_commons.native_memory_threshold` 设置为 100 来禁用断路器。

### 设置

```
plugins.ml_commons.native_memory_threshold: 90
```

### 值

- 默认值：90
- 值范围：[0, 100]

## 允许自定义部署计划

启用后，此设置授予用户根据该用户的权限将模型部署到特定 ML 节点的能力。

### 设置

```
plugins.ml_commons.allow_custom_deployment_plan: false
```

### 值

- 默认值：false
- 有效值：`false`、`true`

## 启用自动重新部署

此设置在集群故障时自动重新部署已部署或部分部署的模型。如果集群内的所有 ML 节点都崩溃，模型将切换到 `DEPLOYED_FAILED` 状态，并且必须手动部署模型。

### 设置

```
plugins.ml_commons.model_auto_redeploy.enable: false
```

### 值

- 默认值：false
- 有效值：`false`、`true`

## 设置自动重新部署的重试次数

此设置设置当集群中的 ML 节点故障或新 ML 节点加入集群时，已部署或部分部署的模型尝试重新部署的次数限制。

### 设置

```
plugins.ml_commons.model_auto_redeploy.lifetime_retry_times: 3
```

### 值

- 默认值：3
- 值范围：[0, 100]

## 设置自动重新部署成功率

此设置根据集群中可用的 ML 节点设置模型自动重新部署的成功率。例如，如果集群内的 ML 节点崩溃，自动重新部署协议会添加另一个节点或重试崩溃的节点。如果比率为 `0.7` 且 70% 的所有 ML 节点在自动重新部署激活时成功重新部署模型，则重新部署成功。如果模型在少于 70% 的可用 ML 节点上重新部署，自动重新部署将重试，直到重新部署成功或 OpenSearch 达到[最大重试次数](#设置自动重新部署的重试次数)。

### 设置

```
plugins.ml_commons.model_auto_redeploy_success_ratio: 0.8
```

### 值

- 默认值：0.8
- 值范围：[0, 1]

## 运行基于 Python 的模型

当设置为 `true` 时，此设置启用运行 OpenSearch 支持的基于 Python 的模型的能力，例如[指标关联]({{site.url}}{{site.baseurl}}/ml-commons-plugin/algorithms/#metrics-correlation)。

### 设置

```
plugins.ml_commons.enable_inhouse_python_model: false
```

### 值

- 默认值：false
- 有效值：`false`、`true`

## 为连接器启用访问控制

当设置为 `true` 时，该设置允许管理员使用 `backend_roles` 控制对连接器 API 的访问和权限。

### 设置

```
plugins.ml_commons.connector_access_control_enabled: true
```

### 值

- 默认值：false
- 有效值：`false`、`true`
