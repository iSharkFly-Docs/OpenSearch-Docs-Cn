---
layout: default
title: 索引上下文
parent: 调优索引
nav_order: 50
redirect_from:
  - /opensearch/index-context/
---

# 索引上下文
**2.17 版本引入**
{: .label .label-purple }

这是一个实验性功能，不建议在生产环境中使用。有关该功能进展的更新或如果您想留下反馈，请加入 [OpenSearch 论坛](https://forum.opensearch.org/)上的讨论。
{: .warning}

索引上下文声明索引的用例。使用上下文信息，OpenSearch 应用预定的设置和映射集，这提供了以下好处：

- 优化的性能
- 针对您特定用例调优的设置
- 基于 [OpenSearch 集成]({{site.url}}{{site.baseurl}}/integrations/)的准确映射和别名

使用组件模板应用的设置和元数据配置在集群启动时自动加载。以 `@abc_template@` 或应用程序基础配置（ABC）模板开头的组件模板只能通过 `context` 对象声明使用，以防止配置问题。
{: .warning}

## 启用索引上下文

索引上下文需要两个设置，这两个设置都在节点启动时应用。在集群中的每个节点上启用这两个设置，然后重启节点：

1. 将 `opensearch.experimental.feature.application_templates.enabled` 功能标志设置为 `true`。有关更多信息，请参阅[实验性功能标志]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/experimental/)。

2. 将以下行添加到 `opensearch.yml`：

   ```yaml
   cluster.application_templates.enabled: true
   ```
   {% include copy.html %}

不要使用[集群设置 API]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/cluster-settings/) 设置 `cluster.application_templates.enabled`。该 API 接受更新并返回 `200`，但节点随后无法应用结果集群状态，记录未启用功能标志的错误。节点会反复放弃其集群管理器角色，并且每个更改集群状态的请求（例如创建索引）都会停止响应，直到您重启节点。如果将该值设置为持久设置，则在重启后会重新应用。
{: .warning}

`opensearch-system-templates` 插件提供支持每个上下文的组件模板。它与除最小发行版之外的所有 OpenSearch 发行版捆绑在一起。如果使用最小发行版，请使用其中一种[安装方法]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/#installing-plugins)安装它。

## 使用 `context` 设置

将 `context` 设置与 Index API 一起使用以添加特定于用例的上下文。

### 注意事项

在索引创建期间使用 `context` 参数时，请考虑以下事项：

- 如果使用 `context` 参数创建索引，则在索引创建或动态设置更新期间不能包含索引上下文中声明的任何设置。
- 在索引或索引模板上设置索引上下文后，它将成为永久性的。

当您遵守这些限制时，建议的配置或映射将统一应用于指定上下文内的索引数据。

如果未启用 `cluster.application_templates.enabled`，则声明上下文的请求将被拒绝，返回 `400`。

### 示例

以下示例展示如何使用索引上下文。

#### 创建索引

以下示例请求通过将 `metrics` 映射声明为上下文来创建用于存储指标数据的索引：

```json
PUT /my-metrics-index
{
  "context": {
    "name": "metrics"
  }
}
```
{% include copy-curl.html %}

创建后，上下文将添加到索引，并应用相应的设置。要确认这一点，请发送以下请求：

```json
GET /my-metrics-index
```
{% include copy-curl.html %}

响应包含上下文及其应用的设置：

```json
{
    "my-metrics-index": {
        "aliases": {},
        "mappings": {},
        "settings": {
            "index": {
                "codec": "zstd_no_dict",
                "refresh_interval": "60s",
                "number_of_shards": "1",
                "provided_name": "my-metrics-index",
                "merge": {
                    "policy": "log_byte_size"
                },
                "context": {
                    "created_version": "1",
                    "current_version": "1"
                },
                ...
            }
        },
        "context": {
            "name": "metrics",
            "version": "_latest"
        }
    }
}
```


#### 创建索引模板

您还可以在创建索引模板时使用 `context` 参数。以下示例请求创建一个索引模板，其上下文信息为 `logs`：

```json
PUT _index_template/my-logs
{
    "context": {
        "name": "logs",
        "version": "1"
    },
    "index_patterns": [
        "my-logs-*"
    ]
}
```
{% include copy-curl.html %}

使用此索引模板创建的所有索引都将获得关联组件模板提供的元数据。要确认 `context` 已添加到模板，请发送以下请求：

```json
GET _index_template/my-logs
```
{% include copy-curl.html %}

响应包含上下文：

```json
{
    "index_templates": [
        {
            "name": "my-logs",
            "index_template": {
                "index_patterns": [
                    "my-logs-*"
                ],
                "context": {
                    "name": "logs",
                    "version": "1"
                }
            }
        }
    ]
}
```

如果模板直接声明的任何设置、映射或别名与上下文的后备组件模板之间存在任何冲突，则在索引创建期间后者具有更高的优先级。


## 可用的上下文模板

以下模板可以通过 `context` 参数使用：

- `logs`
- `metrics`
- `nginx-logs`
- `amazon-cloudtrail-logs`
- `amazon-elb-logs`
- `amazon-s3-logs`
- `apache-web-logs`
- `k8s-logs`

有关这些模板的更多信息，请参阅 [OpenSearch 系统模板存储库](https://github.com/opensearch-project/opensearch-system-templates/tree/main/src/main/resources/org/opensearch/system/applicationtemplates/v1)。

要查看集群上这些模板的当前版本，请使用 `GET /_component_template`。
