---
layout: default
title: 创建和恢复快照
parent: 快照
nav_order: 10
has_children: false
grand_parent: 可用性和恢复
redirect_from: 
  - /opensearch/snapshots/snapshot-restore/
  - /opensearch/snapshot-restore/
  - /availability-and-recovery/snapshots/snapshot-restore/
---

# 创建和恢复快照

快照不是即时的。它们需要时间来完成，不代表集群的完美时间点视图。当快照正在进行时，你仍然可以索引文档并向集群发送其他请求，但新文档和对现有文档的更新通常不包含在快照中。快照包含 OpenSearch 启动快照时存在的主分片。根据快照线程池的大小，不同的分片可能在略有不同的时间被包含在快照中。

OpenSearch 快照是增量的，这意味着它们只存储自上次成功快照以来发生变化的数据。频繁和不频繁快照之间的磁盘使用差异通常很小。

换句话说，每小时创建一周的快照（共 168 个快照）可能不会比在周末创建单个快照使用更多的磁盘空间。此外，你越频繁地创建快照，它们完成所需的时间就越少。一些 OpenSearch 用户每 30 分钟创建一次快照。

如果你需要删除快照，请确保使用 OpenSearch API 而不是导航到存储位置并清除文件。来自集群的增量快照通常共享大量相同的数据；当你使用 API 时，OpenSearch 只删除没有其他快照使用的数据。
{: .tip }

---

<details markdown="block">
  <summary>
    目录
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 注册仓库

在创建快照之前，你必须"注册"快照仓库。快照仓库只是一个存储位置：共享文件系统、Amazon Simple Storage Service (Amazon S3)、Hadoop 分布式文件系统 (HDFS) 或 Azure Storage。


### 共享文件系统

1. 要使用共享文件系统作为快照仓库，请将其添加到 `opensearch.yml`：

   ```yml
   path.repo: ["/mnt/snapshots"]
   ```

   在 RPM 和 Debian 安装中，然后可以挂载文件系统。如果使用 Docker 安装，请在启动集群之前将文件系统添加到 `docker-compose.yml` 中的每个节点：

   ```yml
   volumes:
     - /Users/jdoe/snapshots:/mnt/snapshots
   ```

1. 然后使用 REST API 注册仓库：

   ```json
   PUT /_snapshot/my-fs-repository
   {
     "type": "fs",
     "settings": {
       "location": "/mnt/snapshots"
     }
   }
   ```
  {% include copy-curl.html %}

你很可能不需要指定除 `location` 之外的任何参数。有关允许的请求参数，请参阅[注册或更新快照仓库 API](https://opensearch.org/docs/latest/api-reference/snapshots/create-repository/)。

### Amazon S3

1. 要使用 Amazon S3 存储桶作为快照仓库，请在所有节点上安装 `repository-s3` 插件：

   ```bash
   sudo ./bin/opensearch-plugin install repository-s3
   ```

   如果使用 Docker 安装，请参阅[使用插件]({{site.url}}{{site.baseurl}}/opensearch/install/docker#working-with-plugins)。你的 `Dockerfile` 应该类似于：

   ```
   FROM opensearchproject/opensearch:{{site.opensearch_version}}

   ENV AWS_ACCESS_KEY_ID <access-key>
   ENV AWS_SECRET_ACCESS_KEY <secret-key>

   # 可选
   ENV AWS_SESSION_TOKEN <optional-session-token>

   RUN /usr/share/opensearch/bin/opensearch-plugin install --batch repository-s3
   RUN /usr/share/opensearch/bin/opensearch-keystore create

   RUN echo $AWS_ACCESS_KEY_ID | /usr/share/opensearch/bin/opensearch-keystore add --stdin s3.client.default.access_key
   RUN echo $AWS_SECRET_ACCESS_KEY | /usr/share/opensearch/bin/opensearch-keystore add --stdin s3.client.default.secret_key

   # 可选
   RUN echo $AWS_SESSION_TOKEN | /usr/share/opensearch/bin/opensearch-keystore add --stdin s3.client.default.session_token
   ```

   Docker 集群启动后，跳到步骤 7。

   如果你使用 [AWS IAM 实例配置文件](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html)允许 AWS EC2 实例上的 OpenSearch 节点在授予 AWS S3 存储桶访问权限时继承策略角色，请跳到步骤 8。

1. 将你的 AWS 访问密钥和密钥添加到 OpenSearch 密钥库：

   ```bash
   sudo ./bin/opensearch-keystore add s3.client.default.access_key
   sudo ./bin/opensearch-keystore add s3.client.default.secret_key
   ```

1. （可选）如果你使用临时凭证，请添加会话令牌：

   ```bash
   sudo ./bin/opensearch-keystore add s3.client.default.session_token
   ```

1. （可选）如果你通过代理连接到互联网，请添加这些凭证：

   ```bash
   sudo ./bin/opensearch-keystore add s3.client.default.proxy.username
   sudo ./bin/opensearch-keystore add s3.client.default.proxy.password
   ```

1. （可选）将其他设置添加到 `opensearch.yml`：

   ```yml
   s3.client.default.endpoint: s3.amazonaws.com # S3 有备用端点，但你可能不需要更改此值。
   s3.client.default.max_retries: 3 # 请求失败时的重试次数
   s3.client.default.path_style_access: false # 是否使用已弃用的路径样式存储桶 URL。
   # 你可能不需要更改此值，但有关更多信息，请参阅 https://docs.aws.amazon.com/AmazonS3/latest/dev/VirtualHosting.html#path-style-access。
   s3.client.default.protocol: https # http 或 https
   s3.client.default.proxy.host: my-proxy-host # 代理服务器的主机名
   s3.client.default.proxy.port: 8080 # 代理服务器的端口
   s3.client.default.read_timeout: 50s # S3 连接超时
   s3.client.default.use_throttle_retries: true # 客户端是否应在每次连续重试之间等待逐渐更长的时间（指数退避）
   s3.client.default.region: us-east-2 # 要使用的 AWS 区域。对于非 AWS S3 存储，此值是必需的，但没有效果。
   ```

1. （可选）如果你不想使用 AWS 访问密钥和密钥，你可以配置 S3 插件使用 AWS 身份和访问管理 (IAM) 角色服务账户：

   ```bash
   sudo ./bin/opensearch-keystore add s3.client.default.role_arn
   sudo ./bin/opensearch-keystore add s3.client.default.role_session_name
   ```

   如果你不想配置 AWS 访问密钥和密钥，请修改以下 `opensearch.yml` 设置。确保 `repository-s3` 插件可以访问该文件：
   
   ```yml
   s3.client.default.identity_token_file: /usr/share/opensearch/plugins/repository-s3/token
   ```

   如果无法复制，你可以在 `${OPENSEARCH_PATH_CONFIG}` 文件夹中创建指向 Web 身份令牌文件的符号链接：

   ```
   ln -s $AWS_WEB_IDENTITY_TOKEN_FILE "${OPENSEARCH_PATH_CONFIG}/aws-web-identity-token-file"
   ```

   你可以在以下 `opensearch.yml` 设置中通过指定相对于 `${OPENSEARCH_PATH_CONFIG}` 解析的相对路径来引用 Web 身份令牌文件：

   ```yaml
   s3.client.default.identity_token_file: aws-web-identity-token-file
   ```

   IAM 角色至少需要上述设置之一。其他设置将从环境变量中获取（如果可用）：`AWS_ROLE_ARN`、`AWS_WEB_IDENTITY_TOKEN_FILE`、`AWS_ROLE_SESSION_NAME`。

1. 如果你更改了 `opensearch.yml`，则必须重启集群中的每个节点。否则，你只需重新加载安全集群设置：

   ```
   POST /_nodes/reload_secure_settings
   ```
  {% include copy-curl.html %}

1. 如果你还没有 S3 存储桶，请创建一个。要创建快照，你需要访问存储桶的权限。以下 IAM 策略是这些权限的示例：

   ```json
   {
	   "Version": "2012-10-17",
	   "Statement": [{
		   "Action": [
			   "s3:*"
		   ],
		   "Effect": "Allow",
		   "Resource": [
			   "arn:aws:s3:::your-bucket",
			   "arn:aws:s3:::your-bucket/*"
		   ]
	   }]
   }
   ```

1. 使用 REST API 注册仓库：

   ```json
   PUT /_snapshot/my-s3-repository
   {
     "type": "s3",
     "settings": {
       "bucket": "my-s3-bucket",
       "base_path": "my/snapshot/directory"
     }
   }
   ```
   {% include copy-curl.html %}

你很可能不需要指定除 `bucket` 和 `base_path` 之外的任何参数。有关允许的请求参数，请参阅[注册或更新快照仓库 API](https://opensearch.org/docs/latest/api-reference/snapshots/create-repository/)。

## 创建快照

创建快照时，你需要指定两条信息：

- 快照仓库的名称
- 快照的名称

以下快照包含所有索引和集群状态：

```json
PUT /_snapshot/my-repository/1
```
{% include copy-curl.html %}

你还可以添加请求正文来包含或排除某些索引或指定其他设置：

```json
PUT /_snapshot/my-repository/2
{
  "indices": "opensearch-dashboards*,my-index*,-my-index-2016",
  "ignore_unavailable": true,
  "include_global_state": false,
  "partial": false
}
```
{% include copy-curl.html %}

请求字段 | 描述
:--- | :---
`indices` | 你想要包含在快照中的索引。你可以使用 `,` 创建索引列表，使用 `*` 指定索引模式，使用 `-` 排除某些索引。不要在项目之间放置空格。默认为所有索引。
`ignore_unavailable` | 如果 `indices` 列表中的索引不存在，是忽略它还是使快照失败。默认为 `false`。
`include_global_state` | 是否在快照中包含集群状态。默认为 `true`。
`partial` | 是否允许部分快照。默认为 `false`，如果一个或多个分片存储失败，则整个快照失败。

如果你在创建快照后立即请求快照，你可能会看到类似以下内容：

```json
GET /_snapshot/my-repository/2
{
  "snapshots": [{
    "snapshot": "2",
    "version": "6.5.4",
    "indices": [
      "opensearch_dashboards_sample_data_ecommerce",
      "my-index",
      "opensearch_dashboards_sample_data_logs",
      "opensearch_dashboards_sample_data_flights"
    ],
    "include_global_state": true,
    "state": "IN_PROGRESS",
    ...
  }]
}
```
{% include copy-curl.html %}

请注意，快照仍在进行中。如果你想等待快照完成后再继续，请将 `wait_for_completion` 参数添加到你的请求中。快照可能需要一段时间才能完成，因此请考虑此选项是否适合你的用例：

```
PUT _snapshot/my-repository/3?wait_for_completion=true
```
{% include copy-curl.html %}

快照具有以下状态：

状态 | 描述
:--- | :---
SUCCESS | 快照成功存储了所有分片。
IN_PROGRESS | 快照当前正在运行。
PARTIAL | 至少有一个分片未能成功存储。仅当你在创建快照时将 `partial` 设置为 `true` 时才会发生。
FAILED | 快照遇到错误且未存储任何数据。
INCOMPATIBLE | 快照与在此集群上运行的 OpenSearch 版本不兼容。请参阅[冲突和兼容性](#冲突和兼容性)。

如果当前有快照正在进行，则无法创建快照。要检查状态：

```
GET /_snapshot/_status
```
{% include copy-curl.html %}


## 恢复快照

恢复快照的第一步是检索现有快照。要查看所有快照仓库：

```
GET /_snapshot/_all
```
{% include copy-curl.html %}

要查看仓库中的所有快照：

```
GET /_snapshot/my-repository/_all
```
{% include copy-curl.html %}

然后恢复快照：

```
POST /_snapshot/my-repository/2/_restore
```
{% include copy-curl.html %}

就像创建快照时一样，你可以添加请求正文来包含或排除某些索引或指定其他设置：

```json
POST /_snapshot/my-repository/2/_restore
{
  "indices": "opensearch-dashboards*,my-index*",
  "ignore_unavailable": true,
  "include_global_state": false,
  "include_aliases": false,
  "partial": false,
  "rename_pattern": "opensearch-dashboards(.+)",
  "rename_replacement": "restored-opensearch-dashboards$1",
  "index_settings": {
    "index.blocks.read_only": false
  },
  "ignore_index_settings": [
    "index.refresh_interval"
  ]
}
```
{% include copy-curl.html %}

请求参数 | 描述
:--- | :---
`indices` | 你想要恢复的索引。你可以使用 `,` 创建索引列表，使用 `*` 指定索引模式，使用 `-` 排除某些索引。不要在项目之间放置空格。默认为所有索引。
`ignore_unavailable` | 如果 `indices` 列表中的索引不存在，是忽略它还是使恢复操作失败。默认为 false。
`include_global_state` | 是否恢复集群状态。默认为 false。
`include_aliases` | 是否与其关联的索引一起恢复别名。默认为 true。
`partial` | 是否允许恢复部分快照。默认为 false。
`rename_pattern` | 如果你想在恢复时重命名索引，请使用此选项指定与你想要恢复的所有索引匹配的正则表达式。使用捕获组 (`()`) 重用索引名称的部分内容。
`rename_replacement` | 如果你想在恢复时重命名索引，请使用此选项指定替换模式。使用 `$0` 包含整个匹配的索引名称，使用 `$1` 包含第一个捕获组的内容，依此类推。
`index_settings` | 如果你想更改恢复操作期间应用的[索引设置]({{site.url}}{{site.baseurl}}/im-plugin/index-settings/)，请在此处指定。你无法更改 `index.number_of_shards`。
`ignore_index_settings` | 你可以使用集群默认值忽略快照中的某些索引设置，而不是使用 `index_settings` 显式指定新设置。你不能忽略 `index.number_of_shards`、`index.number_of_replicas` 或 `index.auto_expand_replicas`。
`storage_type` | `local` 表示所有快照元数据和索引数据都将下载到本地存储。<br /><br > `remote_snapshot` 表示快照元数据将下载到集群，但远程仓库将保持作为索引数据的权威存储。数据将根据需要下载和缓存以服务查询。集群中至少有一个节点必须配置[搜索角色]({{site.url}}{{site.baseurl}}/security/access-control/users-roles/)才能使用 `remote_snapshot` 类型恢复快照。<br /><br > 默认为 `local`。

### 冲突和兼容性

避免恢复索引时名称冲突的一种方法是使用 `rename_pattern` 和 `rename_replacement` 选项。然后，如有必要，你可以使用 `_reindex` API 合并两者。更简单的方法是在从快照恢复之前删除现有索引。

你可以使用 `_close` API 在从快照恢复之前关闭现有索引，但快照中的索引必须与现有索引具有相同数量的分片。

我们建议在从快照恢复之前停止对集群的写入请求，这有助于避免以下场景：

1. 你删除一个索引，这也会删除其别名。
1. 对现已删除的别名的写入请求创建一个与别名同名的新索引。
1. 由于与新索引的命名冲突，快照中的别名恢复失败。

快照仅向前兼容一个主要版本。如果你有旧快照，有时可以将其恢复到中间集群，重新索引所有索引，创建新快照，然后重复直到达到所需版本，但你可能会发现在新集群中手动索引数据更容易。

## 安全注意事项

如果你使用安全插件，快照有一些额外的限制：

- 要执行快照和恢复操作，用户必须具有内置的 `manage_snapshots` 角色。
- 你无法恢复包含全局状态或 `.opendistro_security` 索引的快照。

如果快照包含全局状态，你必须在执行恢复时排除它。如果你的快照还包含 `.opendistro_security` 索引，要么排除它，要么列出你想要包含的所有其他索引：

```json
POST /_snapshot/my-repository/3/_restore
{
  "indices": "-.opendistro_security",
  "include_global_state": false
}
```
{% include copy-curl.html %}

`.opendistro_security` 索引包含敏感数据，因此我们建议在创建快照时排除它。如果你确实需要从快照恢复该索引，你必须在请求中包含管理员证书：

```bash
curl -k --cert ./kirk.pem --key ./kirk-key.pem -XPOST 'https://localhost:9200/_snapshot/my-repository/3/_restore?pretty'
```
{% include copy-curl.html %}

我们强烈建议不要使用管理员证书恢复 `.opendistro_security`，因为这样做可能会改变整个集群的安全态势。有关备份和恢复安全插件配置的建议过程，请参阅[注意事项]({{site.url}}{{site.baseurl}}/security-plugin/configuration/security-admin/#a-word-of-caution)。
{: .warning}

## 索引编解码器注意事项

有关索引编解码器注意事项，请参阅[索引编解码器]({{site.url}}{{site.baseurl}}/im-plugin/index-codecs/#snapshots)。
