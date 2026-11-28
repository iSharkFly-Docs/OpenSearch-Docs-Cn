---
layout: default
title: 配置 OpenSearch Benchmark
nav_order: 7
parent: 用户指南
redirect_from: /benchmark/configuring-benchmark/
---

# 配置 OpenSearch Benchmark

OpenSearch Benchmark 配置数据存储在 `~/.benchmark/benchmark.ini` 中，该文件在 OpenSearch Benchmark 首次运行时自动创建。

该文件分为以下部分，你可以根据集群的需要进行自定义。

<!-- vale off -->
## meta
<!-- vale on -->

此部分包含有关配置文件的元信息。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `config.version` | 整数 | 配置文件格式的版本。此属性由 OpenSearch Benchmark 管理，不应更改。 |

<!-- vale off -->
## system
<!-- vale on -->

此部分包含当前基准测试环境的全局信息。此信息在安装 OpenSearch Benchmark 的所有机器上应该相同。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `env.name` | 字符串 | 在配置 OpenSearch 指标存储时，用作指标文档中元数据的基准测试环境名称。仅允许字母数字字符。默认为 `local`。 |
| `available.cores` | 整数 | 确定可用 CPU 核心数。OpenSearch Benchmark 旨在为每个核心创建一个 asyncio 事件循环，并在事件循环之间均匀分配给客户端。默认为集群的逻辑 CPU 核心数。 |
| `async.debug` | 布尔值 | 在 OpenSearch Benchmark 的 asyncio 事件循环上启用调试模式。默认为 `false`。 |
| `passenv` | 字符串 | 应传递给 OpenSearch 进行处理的环境变量名称的逗号分隔列表。 |

<!-- vale off -->
## node
<!-- vale on -->

此部分包含可以根据集群需要自定义的节点特定信息。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `root.dir` | 字符串 | 存储所有 OpenSearch Benchmark 数据的目录。OpenSearch Benchmark 控制此目录及其所有子目录。 |
| `src.root.dir` | 字符串 | 调用 OpenSearch 源代码和任何 OpenSearch 插件的目录。仅与[源](#source)基准测试相关。 |

<!-- vale off -->
## source
<!-- vale on -->

此部分包含有关 OpenSearch 源代码树的更多详细信息。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `remote.repo.url` | URL | 检出 OpenSearch 的 URL。默认为 `https://github.com/opensearch-project/OpenSearch.git`。
| `opensearch.src.subdir` | 字符串 | OpenSearch 搜索树相对于 `src.root.dir` 的本地路径。默认为 `OpenSearch`。
| `cache` | 布尔值 | 启用 OpenSearch 的内部源工件缓存，`opensearch*.tar.gz` 和任何插件 zip 文件。工件根据其 Git 修订版进行缓存。默认为 `true`。 |
| `cache.days` | 整数 | 工件应保留在源工件缓存中的天数。默认为 `7`。 |

<!-- vale off -->
## benchmarks
<!-- vale on -->

此部分包含可以在 OpenSearch Benchmark 数据目录中自定义的设置。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `local.dataset.cache` | 字符串 | 存储基准测试数据集的目录。根据运行的基准测试，此目录可能包含数百 GB 的数据。默认路径为 `$HOME/.benchmark/benchmarks/data`。 |

<!-- vale off -->
## results_publishing
<!-- vale on -->

此部分定义如何存储基准测试指标。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `datastore.type` | 字符串 | 如果设置为 `in-memory`，所有指标在运行基准测试时都保留在内存中。如果设置为 `opensearch`，所有指标都写入持久指标存储，数据可用于进一步分析。默认为 `in-memory`。 |
| `sample.queue.size` | 函数 | 可以存储在 OpenSearch Benchmark 内存队列中的指标样本数。默认为 `2^20`。 |
| metrics.request.downsample.factor | 整数 | 确定保存在指标存储中的服务时间和延迟样本数量。默认情况下，保存所有值。如果你想只保留每第 100 个样本，请指定 `100`。这对于避免在具有许多客户端的基准测试中使指标存储不堪重负很有用。默认为 `1`。 |
| `output.processingtime` | 布尔值 | 如果设置为 `true`，OpenSearch 在命令行报告中显示额外的指标处理时间。默认为 `false`。 |

<!-- vale off -->
### `datastore.type` 参数
<!-- vale on -->

当 `datastore.type` 设置为 `opensearch` 时，可以自定义以下报告设置。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `datastore.host` | IP 地址 | 指标存储的主机名，例如 `124.340.200.22`。 |
| datastore.port | 端口 | 指标存储的端口号，例如 `9200`。 |
| `datastore.secure` | 布尔值 | 如果设置为 `false`，OpenSearch 假定 HTTP 连接。如果设置为 true，则假定 HTTPS 连接。 |
| `datastore.ssl.verification_mode` | 字符串 | 当设置为默认值 `full` 时，会检查指标存储的 SSL 证书。要禁用证书验证，请将此值设置为 `none`。 |
| `datastore.ssl.certificate_authorities` | 字符串 | 确定证书颁发机构签名证书的本地文件系统路径。
| `datastore.user` | 用户名 | 设置指标存储的用户名 |
| `datastore.password` | 字符串 | 设置指标存储的密码。或者，可以使用 `OSB_DATASTORE_PASSWORD` 环境变量配置此密码，这样可以避免在纯文本文件中存储凭据。如果两者都定义了密码，则环境变量优先于配置文件。 |
| `datastore.probe.cluster_version` | 字符串 | 启用指标存储版本的自动检测。默认为 `true`。 |
| `datastore.number_of_shards` | 整数 | `opensearch-*` 索引应具有的主分片数。初始索引创建后对此设置的任何更新仅适用于新的 `opensearch-*` 索引。默认为 [OpenSearch 静态索引值]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/#static-index-level-index-settings)。 |
| `datastore.number_of_replicas` | 整数 | 数据存储中每个主分片包含的副本数。初始索引创建后对此设置的任何更新仅适用于新的 `opensearch-*` 索引。默认为 [OpenSearch 静态索引值]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index-settings/#static-index-level-index-settings)。 |

### 示例

你可以使用以下示例在集群中设置报告值。

此示例定义本地网络中不受保护的指标存储：

```
[results_publishing]
datastore.type = opensearch
datastore.host = 192.168.10.17
datastore.port = 9200
datastore.secure = false
datastore.user =
datastore.password =
```

此示例定义到具有自签名证书的本地网络中指标存储的安全连接：

```
[results_publishing]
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

此部分定义如何检索工作负载。所有键都由 OpenSearch 使用语法 `<<workload-repository-name>>.url` 读取，你可以使用 OpenSearch Benchmark CLI `--workload-repository=workload-repository-name"` 选项进行选择。默认情况下，OpenSearch 使用工作负载仓库 `default.url` `https://github.com/opensearch-project/opensearch-benchmark-workloads` 进行选择。

<!-- vale off -->
## defaults
<!-- vale on -->

此部分定义某些 OpenSearch Benchmark CLI 参数的默认值。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `preserve_benchmark_candidate` | 布尔值 | 确定 OpenSearch 安装在基准测试后是否默认保留或清除。要为单个基准测试保留安装，请使用命令行标志 `--preserve-install`。默认为 `false`。

<!-- vale off -->
## distributions
<!-- vale on -->

此部分定义如何分发 OpenSearch 版本。

| 参数 | 类型 | 描述 |
| :---- | :---- | :---- |
| `release.cache` | 布尔值 | 确定新发布的 OpenSearch 版本是否应在本地缓存。 |

## 代理配置

OpenSearch 自动为你下载所有必要的代理数据，包括：

- OpenSearch 发行版，当你指定 `--distribution-version=<OPENSEARCH-VERSION>` 时。
- OpenSearch 源代码，当你指定 Git 修订号时，例如 `--revision=1e04b2w`。
- 从 [OpenSearch GitHub 仓库](https://github.com/opensearch-project/OpenSearch)跟踪的任何元数据。

从 OpenSearch Benchmark 0.5.0 开始，仅支持 `http_proxy`。
{: .warning}

你可以使用 `http_proxy` 将 OpenSearch Benchmark 连接到特定代理，并将代理连接到基准测试工作负载。要添加代理：


1. 将你的代理 URL 添加到 shell 配置文件：

   ```
   export http_proxy=http://proxy.proxy.org:4444/
   ```

2. Source 你的 shell 配置文件并验证代理 URL 是否正确设置：

   ```
   source ~/.bash_profile ; echo $http_proxy
   ```

3. 使用以下命令配置 Git 以连接到你的代理。有关更多信息，请参阅 [Git 文档](https://git-scm.com/docs/git-config)。

   ```
   git config --global http_proxy $http_proxy
   ```

4. 使用 `git clone` 通过以下命令克隆工作负载仓库。如果代理配置正确，克隆将成功。

   ```
   git clone http://github.com/opensearch-project/opensearch-benchmark-workloads.git
   ```

5. 最后，通过检查 `/.benchmark/logs/benchmark.log` 日志来验证 OpenSearch Benchmark 是否可以连接到代理服务器。当 OpenSearch Benchmark 启动时，你应该在日志顶部看到以下内容：

    ```
    Connecting via proxy URL [http://proxy.proxy.org:4444/] to the Internet (picked up from the environment variable [http_proxy]).
    ```

## 日志记录

OpenSearch Benchmark 的日志可以在 `~/.benchmark/logging.json` 文件中配置。有关如何格式化日志文件的更多信息，请参阅以下 Python 文档：

- 有关一般技巧和窍门，请使用 [Python 日志记录 Cookbook](https://docs.python.org/3/howto/logging-cookbook.html)。
- 有关文件格式，请参阅 Python [日志记录配置架构](https://docs.python.org/3/library/logging.config.html#logging-config-dictschema)。
- 有关如何自定义日志输出写入位置的说明，请参阅[日志记录处理程序文档](https://docs.python.org/3/library/logging.handlers.html)。

默认情况下，OpenSearch Benchmark 将所有输出记录到 `~/.benchmark/logs/benchmark.log`。
