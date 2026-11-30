---
title: 从 Kibana OSS 迁移到 OpenSearch Dashboards
---

# 从 Kibana OSS 迁移到 OpenSearch Dashboards

Kibana OSS 将其可视化和仪表板存储在 Elasticsearch OSS 集群上的一个或多个索引（`.kibana*`）中。因此，在从 Elasticsearch OSS 迁移到 OpenSearch 时，最重要的一步是保持这些索引完好无损。

::: tip 提示
建议在开始迁移之前导出所有 Kibana 对象。在 Kibana 中，依次选择 **Stack Management**、**Saved Objects**、**Export objects**。
:::

1. 将 Elasticsearch OSS 集群迁移到 OpenSearch 之后，停止 Kibana。

1. 为安全起见，备份一份 `<kibana-dir>/config/kibana.yml`。

1. 将 OpenSearch Dashboards 压缩包解压到一个新目录。

1. 将 `<kibana-dir>/config/kibana.yml` 中的设置迁移到 `<dashboards-dir>/config/opensearch_dashboards.yml`。

   一般来说，名称中带有 `elasticsearch` 的设置对应于 `opensearch`（例如 `elasticsearch.shardTimeout` 对应 `opensearch.shardTimeout`），名称中带有 `kibana` 的设置对应于 `opensearchDashboards`（例如 `kibana.defaultAppId` 对应 `opensearchDashboards.defaultAppId`）。其他大多数设置使用相同的名称。

   有关 OpenSearch Dashboards 设置的完整列表，请参阅 [opensearch_dashboards.yml](https://github.com/opensearch-project/OpenSearch-Dashboards/blob/main/config/opensearch_dashboards.yml)。

1. 如果你的 OpenSearch 集群使用了安全（Security）插件，请保留并修改 `opensearch_dashboards.yml` 中的默认设置，尤其是 `opensearch.username` 和 `opensearch.password`。

   如果你在 OpenSearch 集群上禁用了安全插件，请删除或注释掉所有 `opensearch_security` 设置。然后运行 `rm -rf plugins/security-dashboards/` 以移除安全插件。

1. 启动 OpenSearch Dashboards：

   ```
   ./bin/opensearch-dashboards
   ```

1. 登录，并确认你保存的搜索、可视化和仪表板都存在。
