---
layout: default
title: 配置
nav_order: 7
grand_parent: 用户指南
parent: 安装和配置 OpenSearch 基准测试
redirect_from:
  - /benchmark/configuring-benchmark/
  - /benchmark/user-guide/configuring-benchmark/
  - /benchmark/tutorials/sigv4/
---

# 配置 OpenSearch 基准测试

OpenSearch 基准测试配置数据存储在 `~/.benchmark/benchmark.ini` 中，该文件在 OpenSearch 基准测试首次运行时自动创建。

该文件分为以下部分，您可以根据集群的需要进行自定义。

## client_options

本节说明如何在基准测试执行期间使用 `--client-options` 命令行标志自定义客户端级别的设置。

您可以使用 `--client-options` 标志向 OpenSearch 基准测试传递特定于客户端的参数。这些参数允许您控制低级客户端行为，例如超时、身份验证方法和 SSL 设置。

`--client-options` 标志接受以逗号分隔的键值对列表，如以下示例所示：

```bash
--client-options=timeout:120,verify_certs:false
```

您可以使用以下设置自定义 `--client-options`。

| 选项 | 类型 | 描述 |
| :---- | :---- | :---- |
| `timeout` | 整数 | 设置请求超时值（以秒为单位）。 |
| `verify_certs` | 布尔值 | 确定连接到 OpenSearch 集群时是否验证 SSL 证书。 |
| `basic_auth_user` | 字符串 | 用于对 OpenSearch 集群进行身份验证的用户名（如果启用了身份验证）。 |
| `basic_auth_password` | 字符串 | 用于对 OpenSearch 集群进行身份验证的密码（如果启用了身份验证）。 |

此示例使用 2 分钟超时和禁用证书验证运行基准测试：

```bash
opensearch-benchmark run \
--target-hosts=https://localhost:9200 \
--pipeline=benchmark-only \
--workload=geonames \
--client-options=timeout:120,verify_certs:false
```

<!-- vale off -->
## meta
<!-- vale on -->

本节包含有关配置文件的元信息。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `config.version` | 整数 | 配置文件格式的版本。此属性由 OpenSearch 基准测试管理，不应更改。 |

<!-- vale off -->
## system
<!-- vale on -->

本节包含当前基准测试环境的全局信息。此信息在安装 OpenSearch 基准测试的所有机器上应该相同。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `env.name` | 字符串 | 配置 OpenSearch 指标存储时用作指标文档中的元数据的基准测试环境的名称。仅允许字母数字字符。默认为 `local`。 |
| `available.cores` | 整数 | 确定可用 CPU 核心的数量。OpenSearch 基准测试旨在为每个核心创建一个 `asyncio` 事件循环，并将其均匀分配给客户端。默认为集群的逻辑 CPU 核心数。 |
| `async.debug` | 布尔值 | 在 OpenSearch 基准测试的 `asyncio` 事件循环上启用调试模式。默认为 `false`。 |
| `passenv` | 字符串 | 应传递给 OpenSearch 进行处理的环境变量名称的逗号分隔列表。 |

<!-- vale off -->
## node
<!-- vale on -->

本节包含特定于节点的信息，可以根据集群的需要进行自定义。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `root.dir` | 字符串 | 存储所有 OpenSearch 基准测试数据的目录。OpenSearch 基准测试假定控制此目录及其所有子目录。 |
| `src.root.dir` | 字符串 | 从中调用 OpenSearch 源代码和任何 OpenSearch 插件的目录。仅与[源](#source)的基准测试相关。 |

<!-- vale off -->
## source
<!-- vale on -->

本节包含有关 OpenSearch 源树的更多详细信息。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `remote.repo.url` | URL | 从中检出 OpenSearch 的 URL。默认为 `https://github.com/opensearch-project/OpenSearch.git`。
| `opensearch.src.subdir` | 字符串 | OpenSearch 搜索树的 `src.root.dir` 相对的本地路径。默认为 `OpenSearch`。
| `cache` | 布尔值 | 启用 OpenSearch 的内部源工件缓存、`opensearch*.tar.gz` 和任何插件 zip 文件。工件根据其 Git 修订版本缓存。默认为 `true`。 |
| `cache.days` | 整数 | 工件应保留在源工件缓存中的天数。默认为 `7`。 |

<!-- vale off -->
## benchmarks
<!-- vale on -->

本节包含可以在 OpenSearch 基准测试数据目录中自定义的设置。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `local.dataset.cache` | 字符串 | 存储基准测试数据集的目录。根据运行的基准测试，此目录可能包含数百 GB 的数据。默认路径为 `$HOME/.benchmark/benchmarks/data`。 |

<!-- vale off -->
## reporting
<!-- vale on -->

本节定义如何存储基准测试指标。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `datastore.type` | 字符串 | 如果设置为 `in-memory`，则在运行基准测试时将所有指标保存在内存中。如果设置为 `opensearch`，则所有指标都会写入持久指标存储，并且数据可用于进一步分析。默认为 `in-memory`。 |
| `sample.queue.size` | 函数 | 可以存储在 OpenSearch 基准测试内存队列中的指标样本数。默认为 `2^20`。 |
| metrics.request.downsample.factor | 整数 |（默认值：1）：确定在指标存储中保存多少服务时间和延迟样本。默认情况下，保存所有值。例如，如果您想只保留每 100 个样本，请指定 `100`。这对于避免在具有许多客户端的基准测试中使指标存储不堪重负很有用。默认为 `1`。 |
| `output.processingtime` | 布尔值 | 如果设置为 `true`，OpenSearch 在命令行报告中显示额外的指标处理时间。默认为 `false`。 |

<!-- vale off -->
### `datastore.type` 参数
<!-- vale on -->

当 `datastore.type` 设置为 `opensearch` 时，可以自定义以下报告设置。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `datastore.host` | IP 地址 | 指标存储的主机名，例如 `124.340.200.22`。 |
| `datastore.port`| 端口 | 指标存储的端口号，例如 `9200`。 |
| `datastore.secure` | 布尔值 | 如果设置为 `false`，OpenSearch 假定 HTTP 连接。如果设置为 true，则假定 HTTPS 连接。 |
| `datastore.ssl.verification_mode` | 字符串 | 当设置为默认值 `full` 时，会检查指标存储的 SSL 证书。要禁用证书验证，请将此值设置为 `none`。 |
| `datastore.ssl.certificate_authorities` | 字符串 | 确定证书颁发机构签名证书的本地文件系统路径。
| `datastore.user` | 用户名 | 设置指标存储的用户名 |
| `datastore.password` | 字符串 | 设置指标存储的密码。或者，可以使用 `OSB_DATASTORE_PASSWORD` 环境变量配置此密码，这样可以避免在纯文本文件中存储凭据。如果两者都定义了密码，则环境变量优先于配置文件。 |
| `datastore.probe.cluster_version` | 字符串 | 启用指标存储版本的自动检测。默认为 `true`。 |
| `datastore.number_of_shards` | 整数 | `opensearch-*` 索引应具有的主分片数。初始索引创建后对此设置的任何更新仅适用于新的 `opensearch-*` 索引。默认为 [OpenSearch 静态索引值]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/#static-index-settings)。 |
| `datastore.number_of_replicas` | 整数 | 数据存储中每个主分片包含的副本数。初始索引创建后对此设置的任何更新仅适用于新的 `opensearch-*` 索引。默认为 [OpenSearch 静态索引值]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/#static-index-settings)。 |

### 示例

您可以使用以下示例在集群中设置报告值。

此示例定义本地网络中不受保护的指标存储：

```
[reporting]
datastore.type = opensearch
datastore.host = 192.168.10.17
datastore.port = 9200
datastore.secure = false
datastore.user =
datastore.password =
```

此示例定义到本地网络中具有自签名证书的指标存储的安全连接：

```
[reporting]
datastore.type = opensearch
datastore.host = 192.168.10.22
datastore.port = 9200
datastore.secure = true
datastore.ssl.verification_mode = none
datastore.user = user-name
datastore.password = the-password-to-your-cluster
```

<!-- vale off -->
## workloads
<!-- vale on -->

本节定义如何检索工作负载。所有键都由 OpenSearch 使用语法 `<<workload-repository-name>>.url` 读取，您可以使用 OpenSearch 基准测试 CLI `--workload-repository=workload-repository-name"` 选项进行选择。默认情况下，OpenSearch 使用 `default.url` `https://github.com/opensearch-project/opensearch-benchmark-workloads` 选择工作负载存储库。

<!-- vale off -->
## defaults
<!-- vale on -->

本节定义某些 OpenSearch 基准测试 CLI 参数的默认值。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `preserve_benchmark_candidate` | 布尔值 | 确定 OpenSearch 安装在基准测试后默认是保留还是擦除。要保留单个基准测试的安装，请使用命令行标志 `--preserve-install`。默认为 `false`。

<!-- vale off -->
## distributions
<!-- vale on -->

本节定义如何分发 OpenSearch 版本。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `release.cache` | 布尔值 | 确定是否应在本地缓存新发布的 OpenSearch 版本。 |

## 使用 AWS 签名版本 4 运行 OpenSearch 基准测试

OpenSearch 基准测试支持 AWS 签名版本 4 身份验证。要使用 AWS 签名版本 4 运行 OpenSearch 基准测试，您需要设置 [AWS 身份和访问管理（IAM）用户或角色](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create.html)，并使用 AWS 签名版本 4 身份验证为其提供对 OpenSearch 集群的访问权限。

是使用 IAM 角色还是用户取决于测试集群的访问管理要求。有关是使用 IAM 角色还是用户的更多信息，请参阅[何时创建 IAM 用户（而不是角色）](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html#id_which-to-choose)。

### OpenSearch 基准测试版本 1.15.0 及更高版本

从 OpenSearch 基准测试版本 1.15.0 开始，您可以使用基于会话的身份验证，该身份验证会自动处理临时凭据生成和刷新。此方法无需手动导出 AWS 凭据：

1. 在 AWS 管理控制台中创建 IAM 角色或用户，该角色或用户具有访问 OpenSearch 集群的必要权限。确保该角色或用户具有附加的 OpenSearch 访问所需的策略。

2. 使用 `--client-options=amazon_aws_log_in:session` 标志运行以下 `execute-test` 命令。OpenSearch 基准测试将自动生成临时凭据并处理自动刷新：

   ```bash
   opensearch-benchmark execute-test \
   --target-hosts=<CLUSTER ENDPOINT> \
   --pipeline=benchmark-only \
   --workload=geonames \
   --client-options=timeout:120,amazon_aws_log_in:session,region:<region>,service:<aoss for serverless, es for managed service>
   ```
   {% include copy.html %}

### OpenSearch 基准测试版本 1.14.0 及更早版本

对于 1.15.0 之前的 OpenSearch 基准测试版本，请使用环境变量方法：

1. 在 AWS 管理控制台中创建 IAM 角色或用户。

2. 设置环境变量。如果您使用 Amazon OpenSearch Serverless 进行测试，请将 `OSB_SERVICE` 设置为 `aoss`。

   - 对于 IAM 用户，配置以下环境变量：

   ```bash
   export OSB_AWS_ACCESS_KEY_ID=<IAM USER AWS ACCESS KEY ID>
   export OSB_AWS_SECRET_ACCESS_KEY=<IAM USER AWS SECRET ACCESS KEY>
   export OSB_REGION=<YOUR REGION>
   export OSB_SERVICE=es
   ```
   {% include copy.html %}

   - 对于 IAM 角色，配置以下环境变量：

   ```bash
   export OSB_AWS_ACCESS_KEY_ID=<IAM Role AWS ACCESS KEY ID>
   export OSB_AWS_SECRET_ACCESS_KEY=<IAM Role AWS SECRET ACCESS KEY>
   export OSB_AWS_SESSION_TOKEN=<IAM Role SESSION TOKEN>
   export OSB_REGION=<YOUR REGION>
   export OSB_SERVICE=es
   ```
   {% include copy.html %}


3. 使用 `--client-options=amazon_aws_log_in:environment` 标志自定义并运行以下 `run` 命令。此标志将导出的凭据的位置提供给 OpenSearch 基准测试。

   ```bash
   opensearch-benchmark run \
   --target-hosts=<CLUSTER ENDPOINT> \
   --pipeline=benchmark-only \
   --workload=geonames \
   --client-options=timeout:120,amazon_aws_log_in:environment
   ```
   {% include copy.html %}


## 代理配置

OpenSearch 会自动为您下载所有必要的代理数据，包括：

- OpenSearch 分发，当您指定 `--distribution-version=<OPENSEARCH-VERSION>` 时。
- OpenSearch 源代码，当您指定 Git 修订号时，例如 `--revision=1e04b2w`。
- 从 [OpenSearch GitHub 存储库](https://github.com/opensearch-project/OpenSearch)跟踪的任何元数据。

从 OpenSearch 基准测试 0.5.0 开始，仅支持 `http_proxy`。
{: .warning}

您可以使用 `http_proxy` 将 OpenSearch 基准测试连接到特定代理，并将代理连接到基准测试工作负载。要添加代理：


1. 将代理 URL 添加到 shell 配置文件：

   ```
   export http_proxy=http://proxy.proxy.org:4444/
   ```

2. 获取 shell 配置文件并验证代理 URL 是否设置正确：

   ```
   source ~/.bash_profile ; echo $http_proxy
   ```

3. 使用以下命令配置 Git 以连接到代理。有关更多信息，请参阅 [Git 文档](https://git-scm.com/docs/git-config)。

   ```
   git config --global http_proxy $http_proxy
   ```

4. 使用 `git clone` 通过以下命令克隆工作负载存储库。如果代理配置正确，克隆将成功。

   ```
   git clone http://github.com/opensearch-project/opensearch-benchmark-workloads.git
   ```

5. 最后，通过检查 `/.benchmark/logs/benchmark.log` 日志来验证 OpenSearch 基准测试是否可以连接到代理服务器。当 OpenSearch 基准测试启动时，您应该在日志顶部看到以下内容：

    ```
    Connecting via proxy URL [http://proxy.proxy.org:4444/] to the Internet (picked up from the environment variable [http_proxy]).
    ```

## 日志记录

OpenSearch 基准测试的日志可以在 `~/.benchmark/logging.json` 文件中配置。有关如何格式化日志文件的更多信息，请参阅以下 Python 文档：

- 有关一般提示和技巧，请使用 [Python 日志记录 Cookbook](https://docs.python.org/3/howto/logging-cookbook.html)。
- 有关文件格式，请参阅 Python [日志记录配置架构](https://docs.python.org/3/library/logging.config.html#logging-config-dictschema)。
- 有关如何自定义日志输出写入位置的说明，请参阅[日志记录处理程序文档](https://docs.python.org/3/library/logging.handlers.html)。

默认情况下，OpenSearch 基准测试将所有输出记录到 `~/.benchmark/logs/benchmark.log`。
