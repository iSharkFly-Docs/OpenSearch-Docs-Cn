---
layout: default
title: 禁用安全
parent: 配置
nav_order: 40
redirect_from: 
 - /security-plugin/configuration/disable/
---

# 禁用安全

你可能希望临时禁用 Security 插件以使测试或内部使用更加简单。Security 插件实际上是两个插件：一个用于 OpenSearch，一个用于 OpenSearch Dashboards。你可以独立使用 OpenSearch 插件，但 OpenSearch Dashboards 插件需要安全的 OpenSearch 集群。

要禁用 OpenSearch Security 插件，请在 `opensearch.yml` 中添加以下行：

```yml
plugins.security.disabled: true
```


## 删除 OpenSearch 插件

更永久的选择是完全删除 Security 插件：

1. 删除所有节点上的 `plugins/opensearch-security` 文件夹。
1. 从 `opensearch.yml` 中删除所有 `plugins.security.*` 配置条目。
1. 使用以下命令卸载 Security 插件：
```bash
/usr/share/opensearch/opensearch-plugin remove opensearch-security
```

要在 Docker 镜像上执行这些步骤，请参阅[使用插件]({{site.url}}{{site.baseurl}}/opensearch/install/docker#working-with-plugins)。

禁用或删除插件会暴露 Security 插件的配置索引。如果该索引包含敏感信息，请务必通过其他方式保护它。如果你不再需要该索引，请将其删除。
{: .warning }


## 删除 OpenSearch Dashboards 插件

如果你在 `opensearch.yml` 中禁用了 Security 插件（或完全删除了该插件）并且仍想使用 OpenSearch Dashboards，你必须删除相应的 OpenSearch Dashboards 插件。有关更多信息，请参阅 [OpenSearch Dashboards 删除插件]({{site.url}}{{site.baseurl}}/install-and-configure/install-dashboards/plugins/#remove-plugins)。

请参阅以下安装类型以删除 OpenSearch Dashboards 插件。

### Docker

1. 从 `opensearch_dashboards.yml` 中删除所有 Security 插件配置设置，或将示例文件放在与 `Dockerfile` 相同的文件夹中：

   ```yml
   ---
   server.name: opensearch-dashboards
   server.host: "0.0.0.0"
   opensearch.hosts: http://localhost:9200
   ```

1. 创建一个新的 `Dockerfile`：

   ```
   FROM opensearchproject/opensearch-dashboards:{{site.opensearch_dashboards_version}}
   RUN /usr/share/opensearch-dashboards/bin/opensearch-dashboards-plugin remove securityDashboards
   COPY --chown=opensearch-dashboards:opensearch-dashboards opensearch_dashboards.yml /usr/share/opensearch-dashboards/config/
   ```

1. 要构建新的 Docker 镜像，运行以下命令：

   ```bash
   docker build --tag=opensearch-dashboards-no-security .
   ```

1. 在 `docker-compose.yml` 中，将 `opensearchproject/opensearch-dashboards:{{site.opensearch_dashboards_version}}` 更改为 `opensearch-dashboards-no-security`。
1. 将 `OPENSEARCH_HOSTS` 或 `opensearch.hosts` 更改为 `http://` 而不是 `https://`。
1. 输入 `docker-compose up`。

### Tarball

1. 导航到 OpenSearch Dashboards 安装文件夹中的 `/bin` 目录，并按 `Ctrl + C` 停止正在运行的 OpenSearch Dashboards 实例。

1. 运行以下命令卸载 Security 插件：

   ```bash
   ./bin/opensearch-dashboards-plugin remove securityDashboards
   ```

1. 从 `opensearch_dashboards.yml` 文件中删除所有 Security 插件配置设置，或使用以下示例文件：

   ```yml
   ---
   server.name: opensearch-dashboards
   server.host: "0.0.0.0"
   opensearch.hosts: http://localhost:9200
   ```
1. 启动 OpenSearch Dashboards。
   ```bash
   ./bin/opensearch-dashboards
   ```
   
### RPM 和 Debian

1. 使用以下命令停止正在运行的 OpenSearch Dashboards 实例：

   ```bash
   sudo systemctl stop opensearch-dashboards
   ```

1. 导航到 OpenSearch Dashboards 文件夹 `/usr/share/opensearch-dashboards` 并运行以下命令卸载 Security 插件：

   ```bash
   ./bin/opensearch-dashboards-plugin remove securityDashboards
   ```

1. 从 `opensearch_dashboards.yml` 文件中删除所有 Security 插件配置设置，或将示例文件放在 `/etc/opensearch_dashboards` 文件夹中：

   ```yml
   ---
   server.name: opensearch-dashboards
   server.host: "0.0.0.0"
   opensearch.hosts: http://localhost:9200
   ```
1. 启动 OpenSearch Dashboards：
   ```bash
   sudo systemctl start opensearch-dashboards
   ```
