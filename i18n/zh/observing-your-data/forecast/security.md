---
layout: default
title: 预测安全性
nav_order: 10
parent: 预测
has_children: false
---

# 预测安全性

预测使用与异常检测相同的安全框架。本页说明如何为用户配置权限以创建、运行和查看预测器；如何限制对系统索引的访问；以及如何跨团队隔离预测结果。

要使用资源共享控制对单个预测器的访问，请参阅[预测器访问控制]({{site.url}}{{site.baseurl}}/observing-your-data/forecast/forecaster-access-control/)。

在所有示例中，将凭据、索引名称和角色名称替换为适合您环境的值。
{: .note}

## 预测创建的索引

下表描述了预测 API 使用的索引及其对常规用户的可见性。

| 索引模式 | 用途 | 对常规用户可见？ |
|---------------|---------|---------------------------|
| `.opensearch-forecasters` | 存储预测器配置。 | 否 |
| `.opensearch-forecast-checkpoints` | 存储模型快照（检查点）。 | 否 |
| `.opensearch-forecast-state` | 存储实时和一次性预测的任务元数据。 | 否 |
| `opensearch-forecast-result*` | 存储回测和实时预测的预测结果。 | 是 |

用户不需要直接访问 `.opensearch-forecast-checkpoints`；它由预测内部使用。  

要查看 `.opensearch-forecasters`，请使用[获取预测器]({{site.url}}{{site.baseurl}}/observing-your-data/forecast/api/#get-forecaster)或[搜索预测器]({{site.url}}{{site.baseurl}}/observing-your-data/forecast/api/#search-forecasters) API。

要查看 `.opensearch-forecast-state`，请使用带 `?task=true` 查询参数的[获取预测器]({{site.url}}{{site.baseurl}}/observing-your-data/forecast/api/#get-forecaster) API，或直接调用[搜索任务]({{site.url}}{{site.baseurl}}/observing-your-data/forecast/api/#search-tasks) API。


## 集群权限

每个预测 API 路由映射到特定的集群级权限，如下表所示。您必须向管理或与预测器交互的角色授予这些权限。

| 路由 | 必需权限 |
|:------------|:---------------------|
| `POST /_plugins/_forecast/forecasters` | `cluster:admin/plugin/forecast/forecaster/write` |
| `PUT /_plugins/_forecast/forecasters/{id}` | `cluster:admin/plugin/forecast/forecaster/write` |
| `POST /_plugins/_forecast/forecasters/_validate` | `cluster:admin/plugin/forecast/forecaster/validate` |
| `POST /_plugins/_forecast/forecasters/_suggest/{types}` | `cluster:admin/plugin/forecast/forecaster/suggest` |
| `GET /_plugins/_forecast/forecasters/{id}` <br>`GET /_plugins/_forecast/forecasters/{id}?task=true` | `cluster:admin/plugin/forecast/forecasters/get` |
| `DELETE /_plugins/_forecast/forecasters/{id}` | `cluster:admin/plugin/forecast/forecaster/delete` |
| `POST /_plugins/_forecast/forecasters/{id}/_start` <br>`POST /_plugins/_forecast/forecasters/{id}/_stop` | `cluster:admin/plugin/forecast/forecaster/jobmanagement` |
| `POST /_plugins/_forecast/forecasters/{id}/_run_once` | `cluster:admin/plugin/forecast/forecaster/runOnce` |
| `POST /_plugins/_forecast/forecasters/_search` <br>`GET /_plugins/_forecast/forecasters/_search` | `cluster:admin/plugin/forecast/forecasters/search` |
| `GET /_plugins/_forecast/forecasters/tasks/_search` | `cluster:admin/plugin/forecast/tasks/search` |
| `POST /_plugins/_forecast/forecasters/{id}/results/_topForecasts` | `cluster:admin/plugin/forecast/result/topForecasts` |
| `GET /_plugins/_forecast/forecasters/{id}/_profile` | `cluster:admin/plugin/forecast/forecasters/profile` |
| `GET /_plugins/_forecast/stats` | `cluster:admin/plugin/forecast/forecaster/stats` |
| `GET /_plugins/_forecast/forecasters/count` <br>`GET /_plugins/_forecast/forecasters/match` | `cluster:admin/plugin/forecast/forecaster/info` |

## 必需角色

预测用户需要三种类型的权限，基于以下职责：

- 管理预测作业
- 读取源数据
- 访问预测结果

这些职责对应于三个不同的安全层，如下表所示。

| 层 | 控制内容 | 典型角色 |
|-------|------------------|--------------|
| **预测器控制** | 创建、编辑、启动、停止、删除或查看预测器配置的权限。 | `forecast_full_access` <br>（管理生命周期）<br>或<br>`forecast_read_access` <br>（仅查看） |
| **数据源读取** | 授予预测器查询用于训练和预测的原始指标索引的权限。 | 自定义角色，例如 `data_source_read` |
| **结果读取** | 授予用户和告警监视器访问 `opensearch-forecast-result*` 中文档的权限。 | 自定义角色，例如 `forecast_result_read` |


内置角色 `forecast_full_access` 和 `forecast_read_access` 仅适用于预测 API。它们**不**包括源或结果索引的权限——必须单独授予这些权限。
{: .note}


### 预测器控制角色

预测 API 包括两个内置角色，您可以按原样使用它们，或将其用作创建自定义角色的模板：

- `forecast_read_access` – 适用于需要对预测器进行只读访问的分析师。此角色允许用户查看预测器详细信息和结果，但不能创建、修改、启动、停止或删除预测器。


- `forecast_full_access` – 适用于负责管理预测器整个生命周期的用户，包括创建、编辑、启动、停止和删除它们。此角色**不**授予对源索引的访问权限。要创建预测器，用户还必须具有索引级权限，包括对预测器读取的任何索引或别名的 `search` 操作。

以下示例显示了如何定义这些角色：

```yaml
forecast_read_access:
  reserved: true
  cluster_permissions:
    - 'cluster:admin/plugin/forecast/forecaster/info'
    - 'cluster:admin/plugin/forecast/forecaster/stats'
    - 'cluster:admin/plugin/forecast/forecaster/suggest'
    - 'cluster:admin/plugin/forecast/forecaster/validate'
    - 'cluster:admin/plugin/forecast/forecasters/get'
    - 'cluster:admin/plugin/forecast/forecaster/info'
    - 'cluster:admin/plugin/forecast/forecasters/search'
    - 'cluster:admin/plugin/forecast/result/topForecasts'
    - 'cluster:admin/plugin/forecast/tasks/search'
  index_permissions:
    - index_patterns:
        - 'opensearch-forecast-result*'
      allowed_actions:
        - 'indices:admin/mappings/fields/get*'
        - 'indices:admin/resolve/index'
        - 'indices:data/read*'

forecast_full_access:
  reserved: true
  cluster_permissions:
    - 'cluster:admin/plugin/forecast/*'
    - 'cluster:admin/settings/update'
    - 'cluster_monitor'
  index_permissions:
    - index_patterns:
        - '*'
      allowed_actions:
        - 'indices:admin/aliases/get'
        - 'indices:admin/mapping/get'
        - 'indices:admin/mapping/put'
        - 'indices:admin/mappings/fields/get*'
        - 'indices:admin/mappings/get'
        - 'indices:admin/resolve/index'
        - 'indices:data/read*'
        - 'indices:data/read/field_caps*'
        - 'indices:data/read/search'
        - 'indices:data/write*'
        - 'indices_monitor'
```
{% include copy.html %}

这些角色不包括特定源或结果索引的默认 `index_permissions`。这是有意为之的，允许您根据数据访问要求添加自己的模式。

### 数据源 `read` 角色

每个预测器使用创建用户的凭据查询源索引。要启用此功能，您必须为该用户授予对您自己的数据索引的读取权限。

以下示例请求创建了一个允许对 `network-metrics` 索引进行读取访问的最小角色：

```json
PUT _plugins/_security/api/roles/data_source_read
{
  "index_permissions": [{
    "index_patterns": ["network-metrics"],
    "allowed_actions": ["read"]
  }]
}
```
{% include copy-curl.html %}

您可以修改 `index_patterns` 以匹配您的实际数据源。

### 结果读取角色

`forecast_result_read` 角色允许用户查看预测结果并配置查询这些结果的告警监视器。

以下示例请求定义了一个角色，该角色授予对匹配 `opensearch-forecast-result*` 模式的所有索引的读取访问权限：

```json
PUT _plugins/_security/api/roles/forecast_result_read
{
  "index_permissions": [{
    "index_patterns": ["opensearch-forecast-result*"],
    "allowed_actions": ["read"]
  }]
}
```
{% include copy-curl.html %}

如果您需要在团队之间隔离结果数据，可以使用带有后端角色过滤器的文档级安全性（DLS）增强此角色，如以下部分所示。

### 示例安全角色配置

以下示例请求创建 `devOpsEngineer` 用户并分配预测所需的所有三个角色：

```json
PUT _plugins/_security/api/internalusers/devOpsEngineer
{
  "password": "DevOps2024!",
  "opendistro_security_roles": [
    "forecast_full_access",
    "data_source_read",
    "forecast_result_read"
  ]
}
```
{% include copy-curl.html %}

此配置启用以下功能：

- `devOpsEngineer` 可以管理预测器（`forecast_full_access`）。
- 预测器可以成功查询源索引（`data_source_read`）。
- 用户和任何配置的监视器可以读取预测结果（`forecast_result_read`）。

要授予对预测器配置的只读访问权限，请将 `forecast_full_access` 替换为 `forecast_read_access`。

---

## （高级）按后端角色限制访问

您可以使用后端角色强制执行**特定于团队的隔离**。此模式允许不同的团队独立操作预测器，同时分离配置和结果。

该模型包括三层：

1. **配置隔离** – 预测 API 仅限于具有匹配后端角色的用户。
2. **结果隔离** – DLS 限制对 `opensearch-forecast-result*` 中预测结果的访问。
3. **源数据访问** – 最小只读角色使每个预测器能够扫描其自己的索引。

以下部分说明了如何配置每一层。

### 为用户分配后端角色

在大多数环境中，后端角色通过 LDAP 或 SAML 分配。但是，如果您使用的是内部用户数据库，则可以手动设置它们，如以下示例所示：

```json
# 分析师
PUT _plugins/_security/api/internalusers/alice
{
  "password": "alice",
  "backend_roles": ["analyst"]
}

# HR 员工
PUT _plugins/_security/api/internalusers/bob
{
  "password": "bob",
  "backend_roles": ["human-resources"]
}
```

然后可以使用这些后端角色按团队控制对预测器和预测结果的访问。

### 为配置访问启用后端角色过滤

要按团队隔离预测器配置，请在集群级别启用后端角色过滤：


```bash
PUT _cluster/settings
{
  "persistent": {
    "plugins.forecast.filter_by_backend_roles": true
  }
}
```
{% include copy-curl.html %}

启用此设置后，OpenSearch 在每个预测器文档中记录创建者的后端角色。只有具有匹配后端角色的用户才能查看、编辑或删除该预测器。

### 为每个团队创建 `result‑access` 角色

预测结果存储在共享索引中，因此使用 DLS 按后端角色限制访问。

以下示例请求创建了一个角色，该角色允许具有 `analyst` 后端角色的用户仅读取和写入其团队的预测结果：


```json
PUT _plugins/_security/api/roles/forecast_analyst_result_access
{
  "index_permissions": [{
    "index_patterns": ["opensearch-forecast-result*"],
    "dls": """
    {
      "bool": {
        "filter": [{
          "nested": {
            "path": "user",
            "query": {
              "term": {
                "user.backend_roles.keyword": "analyst"
              }
            },
            "score_mode": "none"
          }
        }]
      }
    }""",
    "allowed_actions": ["read","write"]
  }]
}
```
{% include copy-curl.html %}

要为另一个团队（例如 `human-resources`）隔离结果，请创建一个单独的角色（例如，`forecast_human_resources_result_access`）并更新术语值以匹配适当的后端角色。

### 定义 `data-source` 读取访问权限

`data_source_read` 角色的定义方式与前面示例中的相同。它授予对每个预测器用于训练和预测的指标索引的最小读取访问权限。

您可以跨团队重用此角色，或者如果需要按索引限制，则创建单独的版本。

### 将用户映射到三个角色

以下示例使用 `analyst` 后端角色将用户 `alice` 映射到所有三个必需角色——`full_access`、`result_access` 和 `data_source_read`：

```json
PUT _plugins/_security/api/internalusers/alice
{
  "password": "alice",
  "backend_roles": ["analyst"],
  "opendistro_security_roles": [
    "forecast_full_access",
    "forecast_analyst_result_access",
    "data_source_read"
  ]
}
```
{% include copy-curl.html %}

通过此配置，Alice 可以：

- 仅创建、启动、停止和删除标记有 `analyst` 后端角色的预测器。
- 仅查看标记有 `analyst` 后端角色的预测结果。
- 读取 `network-metrics` 索引作为其预测器的源。

要配置第二个用户，例如来自 HR 团队的 `bob`，请使用 `human-resources` 后端角色和 `forecast_human_resources_result_access` 进行并行设置。

### 没有后端角色的用户

如果用户具有 `forecast_read_access` 角色但没有后端角色，他们将无法查看任何预测器。后端角色过滤强制执行严格匹配，并阻止访问与用户角色不一致的配置。

---

## 使用细粒度访问控制选择远程索引

要将远程索引用作预测器的数据源，请按照[跨集群搜索]({{site.url}}{{site.baseurl}}/search-plugins/cross-cluster-search/)文档的[身份验证流程]({{site.url}}{{site.baseurl}}/search-plugins/cross-cluster-search/#authentication-flow)部分中概述的步骤操作。

要成功，用户必须：

- 使用本地和远程集群中都存在的安全角色。
- 在两个集群中将该角色映射到相同的用户名。

### 示例：在本地集群中创建新用户

使用以下命令，在本地集群中创建可以创建预测器的新用户：

```bash
curl -XPUT -k -u 'admin:<custom-admin-password>' \
  'https://localhost:9200/_plugins/_security/api/internalusers/forecastuser' \
  -H 'Content-Type: application/json' \
  -d '{"password":"password"}'
```
{% include copy.html %}

使用以下命令，将新用户映射到 `forecast_full_access` 角色：

```
curl -XPUT -k -u 'admin:<custom-admin-password>' \
  'https://localhost:9200/_plugins/_security/api/rolesmapping/forecast_full_access' \
  -H 'Content-Type: application/json' \
  -d '{"users":["forecastuser"]}'
```
{% include copy.html %}

在远程集群中，创建相同的用户并将 `forecast_full_access` 映射到该角色，如以下命令所示：

```bash
# 创建用户
curl -XPUT -k -u 'admin:<custom-admin-password>' \
  'https://localhost:9250/_plugins/_security/api/internalusers/forecastuser' \
  -H 'Content-Type: application/json' \
  -d '{"password":"password"}'

# 映射角色
curl -XPUT -k -u 'admin:<custom-admin-password>' \
  'https://localhost:9250/_plugins/_security/api/rolesmapping/forecast_full_access' \
  -H 'Content-Type: application/json' \
  -d '{"users":["forecastuser"]}'
```
{% include copy-curl.html %}

### 在两个集群中授予源索引读取访问权限

要创建预测器，用户还需要对预测器读取的每个源索引、别名或模式的 `search` 或 `read` [操作组]({{site.url}}{{site.baseurl}}/security/access-control/default-action-groups/)的索引级权限。读取远程索引时，权限检查在两个集群中都会发生。在两个位置定义和映射相同的角色。


在本地集群中，定义一个授予对源索引访问权限的 `read` 角色，并将其映射到预测用户，如以下命令所示：

```bash
# 创建可以搜索数据的角色
curl -XPUT -k -u 'admin:<custom-admin-password>' \
  'https://localhost:9200/_plugins/_security/api/roles/data_source_read' \
  -H 'Content-Type: application/json' \
  -d '{
        "index_permissions":[{
          "index_patterns":["network-requests"],
          "allowed_actions":["search"]
        }]
      }'

# 将角色映射到 forecastuser
curl -XPUT -k -u 'admin:<custom-admin-password>' \
  'https://localhost:9200/_plugins/_security/api/rolesmapping/data_source_read' \
  -H 'Content-Type: application/json' \
  -d '{"users":["forecastuser"]}'
```
{% include copy-curl.html %}

在远程集群中，定义相同的角色并将其映射到相同的用户以确保权限跨集群镜像，如以下命令所示：

```
# 创建相同的角色
curl -XPUT -k -u 'admin:<custom-admin-password>' \
  'https://localhost:9250/_plugins/_security/api/roles/data_source_read' \
  -H 'Content-Type: application/json' \
  -d '{
        "index_permissions":[{
          "index_patterns":["network-requests"],
          "allowed_actions":["search"]
        }]
      }'

# 将角色映射到相同的用户
curl -XPUT -k -u 'admin:<custom-admin-password>' \
  'https://localhost:9250/_plugins/_security/api/rolesmapping/data_source_read' \
  -H 'Content-Type: application/json' \
  -d '{"users":["forecastuser"]}'
```
{% include copy-curl.html %}


### 向本地集群注册远程集群

使用 `cluster.remote.<alias>.seeds` 设置下的种子节点向本地集群注册远程集群。在 OpenSearch 中，这称为添加 `follower` 集群。

假设远程集群在传输端口 `9350` 上侦听，请在本地集群中运行以下命令：

```
curl -X PUT "https://localhost:9200/_cluster/settings" \
  -H "Content-Type: application/json" \
  -u "admin:<custom-admin-password>" \
  -d '{
    "persistent": {
      "cluster.remote": {
        "follower": {
          "seeds": [ "127.0.0.1:9350" ]
        }
      }
    }
  }'
```
{% include copy.html %}


- 如果远程节点位于不同的主机上，请将 `127.0.0.1` 替换为远程节点的传输层 IP。
- 别名 `follower` 可以是您选择的任何名称，并将在引用远程索引或配置跨集群复制时使用。
{: .note}

---

## 自定义结果索引权限

您可以为预测结果指定自定义索引，而不是使用默认结果索引。如果自定义索引尚不存在，则在您创建预测器并启动实时分析或测试运行时，它将自动创建。

如果自定义索引已存在，预测 API 会检查索引映射是否与预期的预测结果结构匹配。为了确保兼容性，索引必须符合 [`forecast-results.json`](https://github.com/opensearch-project/anomaly-detection/blob/main/src/main/resources/mappings/forecast-results.json) 文件中定义的架构。

当用户创建预测器时——无论是在 OpenSearch Dashboards 中还是通过调用预测 API——系统会验证用户是否具有自定义索引的以下索引级权限：

- `indices:admin/create` – 创建和滚动自定义结果索引所需。
- `indices:admin/aliases` – 创建和管理索引别名所需。
- `indices:data/write/index` – 将预测结果写入索引（单流预测器）所需。
- `indices:data/read/search` – 显示预测结果时搜索自定义索引所需。
- `indices:data/write/delete` – 删除较旧的预测结果和管理磁盘使用所需。
- `indices:data/write/bulk*` – 必需，因为预测使用批量 API 写入结果。

## 下一步

有关 TLS、身份验证后端、租户隔离和审计日志记录的更多信息，请参阅[安全插件文档]({{site.url}}{{site.baseurl}}/security/)。
