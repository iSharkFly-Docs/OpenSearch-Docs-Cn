---
title: 从 Elasticsearch OSS 迁移到 OpenSearch
---

# 从 Elasticsearch OSS 迁移到 OpenSearch

如果你想从现有的 Elasticsearch OSS 集群迁移到 OpenSearch，但又觉得[快照方式](/upgrade-to/snapshot-migrate)不合适，可以将现有节点从 Elasticsearch OSS 迁移到 OpenSearch。

如果你现有的集群运行的是较旧版本的 Elasticsearch OSS，第一步是升级到 6.x 或 7.x 版本。

::: warning 重要
在决定升级到哪个版本的 Elasticsearch OSS 之前，请参阅重大变更（Breaking changes）中的[迁移到 OpenSearch 以及嵌套 JSON 对象数量的限制](/breaking-changes#migrating-to-opensearch-and-limits-on-the-number-of-nested-json-objects)文档，了解该问题是否会影响你的集群，进而影响你的升级和迁移决策。
:::

Elasticsearch OSS 支持两种类型的升级：滚动升级和集群重启升级。

- 滚动升级允许你每次只关闭一个节点，从而将对服务的干扰降到最低。

  滚动升级适用于次要版本之间的升级（例如从 6.5 升级到 6.8），也支持通过单一路径升级到下一个主要版本（例如从 6.8 升级到 7.10.2）。执行这些升级可能需要经过中间版本的升级才能到达目标版本，并且在节点离开和重新加入集群时可能会影响集群性能，但在整个过程中集群始终保持可用。

- 集群重启升级需要关闭所有节点，执行升级，然后重新启动集群。

  集群重启升级适用于次要版本之间（例如从 6.5 升级到 6.8）以及升级到下一个主要版本（例如从 6.x 升级到 7.10.2）。集群重启升级执行速度更快，需要的中间升级更少，但需要停机。

::: info 注意
要将分叉之后的 Elasticsearch 版本（7.11+）迁移到 OpenSearch，可以使用 Logstash。你需要在 Logstash 中使用 Elasticsearch 输入插件从 Elasticsearch 集群中提取数据，并使用 [Logstash Output OpenSearch 插件](https://github.com/opensearch-project/logstash-output-opensearch#configuration-for-logstash-output-opensearch-plugin)将数据写入 OpenSearch 2.x 集群。我们建议使用 Logstash 7.13.4 或更早的版本，因为由于 Elasticsearch 在分叉之后引入的更改，较新的版本在与 OpenSearch 建立连接时可能会遇到兼容性问题。我们强烈建议用户使用自己的数据测试此方案，以确保其有效性。
:::

## 迁移路径

Elasticsearch OSS 版本 | 滚动升级路径 | 集群重启升级路径
:--- | :--- | :---
5.x | 升级到 5.6，升级到 6.8，重新索引所有 5.x 索引，升级到 7.10.2，然后迁移到 OpenSearch。 | 升级到 6.8，重新索引所有 5.x 索引，然后迁移到 OpenSearch。
6.x | 升级到 6.8，升级到 7.10.2，然后迁移到 OpenSearch。 | 迁移到 OpenSearch。
7.x | 迁移到 OpenSearch。 | 迁移到 OpenSearch。

::: info 注意
如果你要迁移的是 Open Distro for Elasticsearch 集群，我们建议先升级到 ODFE 1.13，然后再迁移到 OpenSearch。
:::

## 升级 Elasticsearch OSS

1. 禁用分片分配，以防止在关闭节点时 Elasticsearch OSS 复制分片：

   ```json
   PUT _cluster/settings
   {
     "persistent": {
       "cluster.routing.allocation.enable": "primaries"
     }
   }
   ```

1. 在一个节点（滚动升级）或所有节点（集群重启升级）上停止 Elasticsearch OSS。

   在使用 systemd 的 Linux 发行版上，使用以下命令：

   ```bash
   sudo systemctl stop elasticsearch.service
   ```

   对于压缩包（tarball）安装，找到进程 ID（`ps aux`）并终止该进程（`kill <pid>`）。

1. 升级该节点（滚动升级）或所有节点（集群重启升级）。

   具体命令因包管理器而异，但大致如下所示：

   ```bash
   sudo yum install elasticsearch-oss-7.10.2 --enablerepo=elasticsearch
   ```

   对于压缩包安装，请解压到一个新目录，以确保**不会覆盖**你的 `config`、`data` 和 `logs` 目录。理想情况下，这些目录应该有各自独立的路径，并且*不*与 Elasticsearch 应用程序目录放在一起。然后将 `ES_PATH_CONF` 环境变量设置为包含 `elasticsearch.yml` 的目录（例如 `/etc/elasticsearch/`）。在 `elasticsearch.yml` 中，将 `path.data` 和 `path.logs` 设置为你的 `data` 和 `logs` 目录（例如 `/var/lib/elasticsearch` 和 `/var/log/opensearch`）。

1. 在该节点（滚动升级）或所有节点（集群重启升级）上重新启动 Elasticsearch OSS。

   在使用 systemd 的 Linux 发行版上，使用以下命令：

   ```bash
   sudo systemctl start elasticsearch.service
   ```

   对于压缩包安装，运行 `./bin/elasticsearch -d`。

1. 等待节点重新加入集群（滚动升级）或集群启动（集群重启升级）。检查 `_nodes` 摘要，确认所有节点都可用并运行预期的版本：

   ```bash
   # Elasticsearch OSS
   curl -XGET 'localhost:9200/_nodes/_all?pretty=true'
   # Open Distro for Elasticsearch with Security plugin enabled
   curl -XGET 'https://localhost:9200/_nodes/_all?pretty=true' -u 'admin:<custom-admin-password>' -k
   ```

   具体来说，检查响应中的 `nodes.<node-id>.version` 部分。同时检查 `_cat/indices?v`，确认所有索引都处于绿色（green）状态。

1. （滚动升级）重复第 2 到 5 步，直到所有节点都使用新版本。

1. 所有节点都使用新版本后，重新启用分片分配：

   ```json
   PUT _cluster/settings
   {
     "persistent": {
       "cluster.routing.allocation.enable": "all"
     }
   }
   ```

1. 如果你是从 5.x 升级到 6.x，请[重新索引](/im-plugin/reindex-data)所有索引。

1. 根据需要重复以上所有步骤，直到达到你所需的 Elasticsearch OSS 版本。

## 迁移到 OpenSearch

1. 禁用分片分配，以防止在关闭节点时 Elasticsearch OSS 复制分片：

   ```json
   PUT _cluster/settings
   {
     "persistent": {
       "cluster.routing.allocation.enable": "primaries"
     }
   }
   ```

1. 在一个节点（滚动升级）或所有节点（集群重启升级）上停止 Elasticsearch OSS。

   在使用 systemd 的 Linux 发行版上，使用以下命令：

   ```bash
   sudo systemctl stop elasticsearch.service
   ```

   对于压缩包安装，找到进程 ID（`ps aux`）并终止该进程（`kill <pid>`）。

1. 升级该节点（滚动升级）或所有节点（集群重启升级）。

   1. 将 OpenSearch 压缩包解压到一个新目录，以确保**不会覆盖**你的 Elasticsearch OSS `config`、`data` 和 `logs` 目录。

   1. （可选）将 Elasticsearch OSS 的 `data` 和 `logs` 目录复制或移动到新路径。例如，你可以将 `/var/lib/elasticsearch` 移动到 `/var/lib/opensearch`。

   1. 将 `OPENSEARCH_PATH_CONF` 环境变量设置为包含 `opensearch.yml` 的目录（例如 `/etc/opensearch`）。

   1. 在 `opensearch.yml` 中设置 `path.data` 和 `path.logs`。你可能还希望暂时禁用安全插件。`opensearch.yml` 可能如下所示：

      ```yml
      path.data: /var/lib/opensearch
      path.logs: /var/log/opensearch
      plugins.security.disabled: true
      ```

   1. 将 `elasticsearch.yml` 中的设置迁移到 `opensearch.yml`。大多数设置使用相同的名称。至少需要指定 `cluster.name`、`node.name`、`discovery.seed_hosts` 和 `cluster.initial_cluster_manager_nodes`。

   1. （可选）如果你正在使用会检查特定版本号的旧版客户端（例如 Logstash OSS）连接集群，请在 `opensearch.yml` 中添加[兼容性设置](/tools/)：

      ```yml
      compatibility.override_main_response_version: true
      ```

   1. （可选）将证书添加到 `config` 目录，在 `opensearch.yml` 中配置这些证书，并初始化安全插件。

1. 在该节点（滚动升级）或所有节点（集群重启升级）上启动 OpenSearch。

   对于压缩包，运行 `./bin/opensearch -d`。

1. 等待 OpenSearch 节点重新加入集群（滚动升级）或集群启动（集群重启升级）。检查 `_nodes` 摘要，确认所有节点都可用并运行预期的版本：

   ```bash
   # Security plugin disabled
   curl -XGET 'localhost:9200/_nodes/_all?pretty=true'
   # Security plugin enabled
   curl -XGET -k -u 'admin:<custom-admin-password>' 'https://localhost:9200/_nodes/_all?pretty=true'
   ```

   具体来说，检查响应中的 `nodes.<node-id>.version` 部分。同时检查 `_cat/indices?v`，确认所有索引都处于绿色（green）状态。

1. （滚动升级）重复第 2 到 5 步，直到所有节点都使用 OpenSearch。

1. 所有节点都使用新版本后，重新启用分片分配：

   ```json
   PUT _cluster/settings
   {
     "persistent": {
       "cluster.routing.allocation.enable": "all"
     }
   }
   ```

## 升级工具

`opensearch-upgrade` 工具可以自动执行[迁移到 OpenSearch](/upgrade-to/upgrade-to#migrate-to-opensearch) 中的部分步骤，从而无需进行容易出错的手动操作。

`opensearch-upgrade` 工具具有以下功能：

- 导入所有现有配置，并将其应用到新安装的 OpenSearch 中。
- 安装所有现有的核心插件。

### 限制

`opensearch-upgrade` 工具不会执行端到端的升级：

- 在升级过程中，你需要在集群的每个节点上单独运行该工具。
- 升级节点后，该工具不提供回滚选项，因此请务必遵循最佳实践并做好备份。
- 你必须手动安装所有社区插件（如果有）。
- 该工具只在服务启动时验证密钥库（keystore）设置，因此你必须手动删除所有不受支持的设置，服务才能启动。

### 使用升级工具

使用 [OpenSearch 压缩包](/install-and-configure/install-opensearch/tar)发行版执行滚动升级：

::: info 注意
请查看[迁移路径](/upgrade-to/upgrade-to#migration-paths)，确认你要升级到的版本是否受支持，以及是否需要先升级到受支持的 Elasticsearch OSS 版本。
:::

1. 禁用分片分配，以防止在关闭节点时 Elasticsearch OSS 复制分片：

   ```json
   PUT _cluster/settings
   {
     "persistent": {
       "cluster.routing.allocation.enable": "primaries"
     }
   }
   ```

1. 在任意一个节点上，下载 OpenSearch 压缩包并将其解压到一个新目录。

1. 确保已设置以下环境变量：

    - `ES_HOME` - 现有 Elasticsearch 安装主目录的路径。

      ```bash
      export ES_HOME=/home/workspace/upgrade-demo/node1/elasticsearch-7.10.2
      ```

    - `ES_PATH_CONF` - 现有 Elasticsearch 配置目录的路径。

      ```bash
      export ES_PATH_CONF=/home/workspace/upgrade-demo/node1/os-config
      ```

    - `OPENSEARCH_HOME` - OpenSearch 安装主目录的路径。

      ```bash
      export OPENSEARCH_HOME=/home/workspace/upgrade-demo/node1/opensearch-1.0.0
      ```

    - `OPENSEARCH_PATH_CONF` - OpenSearch 配置目录的路径。

      ```bash
      export OPENSEARCH_PATH_CONF=/home/workspace/upgrade-demo/node1/opensearch-config
      ```

1. `opensearch-upgrade` 工具位于发行版的 `bin` 目录中。在发行版主目录下运行以下命令：

   ::: info 注意
   请确保使用与当前运行 Elasticsearch 服务相同的用户来运行此工具。
   :::

   ```json
   ./bin/opensearch-upgrade
   ```

1. 在该节点上停止 Elasticsearch OSS。

   在使用 systemd 的 Linux 发行版上，使用以下命令：

   ```bash
   sudo systemctl stop elasticsearch.service
   ```

   对于压缩包安装，找到进程 ID（`ps aux`）并终止该进程（`kill <pid>`）。

1. 在该节点上启动 OpenSearch：

   ```json
   ./bin/opensearch -d.
   ```

1. 重复第 2 到 6 步，直到所有节点都使用新版本。

1. 所有节点都使用新版本后，重新启用分片分配：

   ```json
   PUT _cluster/settings
   {
    "persistent": {
       "cluster.routing.allocation.enable": "all"
     }
   }
   ```

### 工作原理

在后台，`opensearch-upgrade` 工具会依次执行以下任务：

1. 在当前节点上查找有效的 Elasticsearch 安装。找到安装后，它会读取 `elasticsearch.yml` 文件以获取端点详细信息，并连接到本地运行的 Elasticsearch 服务。如果该工具找不到 Elasticsearch 安装，它会尝试从 `ES_HOME` 位置获取路径。
1. 验证现有的 Elasticsearch 版本是否与 OpenSearch 版本兼容。它会在控制台打印所收集信息的摘要，并提示你确认是否继续。
1. 将 `elasticsearch.yml` 配置文件中的设置导入到 `opensearch.yml` 配置文件中。
1. 将 `$ES_PATH_CONF/jvm.options.d` 目录中的所有自定义 JVM 选项复制到 `$OPENSEARCH_PATH_CONF/jvm.options.d` 目录中。同样，它还会将 `$ES_PATH_CONF/log4j2.properties` 文件中的日志配置导入到 `$OPENSEARCH_PATH_CONF/log4j2.properties` 文件中。
1. 安装你当前在 `$ES_HOME/plugins` 目录中已安装的核心插件。所有其他第三方社区插件都必须手动安装。
1. 将 `elasticsearch.keystore` 文件中的安全设置（如果有）导入到 `opensearch.keystore` 文件中。如果密钥库文件受密码保护，`opensearch-upgrade` 工具会提示你输入密码。
