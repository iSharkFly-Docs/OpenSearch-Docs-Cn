---
layout: default
title: 快速入门
nav_order: 2
---

# OpenSearch Benchmark 快速入门

本教程概述了如何快速安装 OpenSearch Benchmark 并运行你的第一个 OpenSearch Benchmark 工作负载。

## 前提条件

要执行快速入门步骤，你需要满足以下前提条件：

- 当前活动的 OpenSearch 集群。有关如何创建 OpenSearch 集群的说明，请参阅[创建集群]({{site.url}}{{site.baseurl}}//tuning-your-cluster/index/)。
- Git 2.3 或更高版本。
- Python 3.8 或更高版本

## 设置 OpenSearch 集群

如果你还没有活动的 OpenSearch 集群，可以启动一个新的 OpenSearch 集群与 OpenSearch Benchmark 一起使用。

- 使用 **Docker Compose**。有关如何使用 Docker Compose 的说明，请参阅 [OpenSearch 快速入门]({{site.url}}{{site.baseurl}}/quickstart/)。
- 使用 **Tar**。有关如何使用 Tar 安装 OpenSearch 的说明，请参阅[安装 OpenSearch > Tarball]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/tar#step-1-download-and-unpack-opensearch)。

OpenSearch Benchmark 尚未在 Windows 版本的 OpenSearch 上进行测试。
{: .note}

安装后，你可以通过访问 `localhost:9200` 来验证 OpenSearch 是否正在运行。如果你在启用安全插件的情况下运行集群，OpenSearch 将期望使用用户名 "admin" 和密码 "admin" 进行 SSL 连接。但是，由于 localhost 地址不是唯一的公共地址，没有证书颁发机构会为其颁发 SSL 证书，因此需要使用 `-k` 选项禁用证书检查。

使用以下命令验证 OpenSearch 是否正在运行（禁用 SSL 证书检查）：

```bash
curl -k -u admin:<custom-admin-password> https://localhost:9200			# "-k" 选项跳过 SSL 证书检查

{
  "name" : "147ddae31bf8.opensearch.org",
  "cluster_name" : "opensearch",
  "cluster_uuid" : "n10q2RirTIuhEJCiKMkpzw",
  "version" : {
    "distribution" : "opensearch",
    "number" : "2.10.0",
    "build_type" : "tar",
    "build_hash" : "eee49cb340edc6c4d489bcd9324dda571fc8dc03",
    "build_date" : "2023-09-20T23:54:29.889267151Z",
    "build_snapshot" : false,
    "lucene_version" : "9.7.0",
    "minimum_wire_compatibility_version" : "7.10.0",
    "minimum_index_compatibility_version" : "7.0.0"
  },
  "tagline" : "The OpenSearch Project: https://opensearch.org/"
}
```

集群运行后，你现在可以安装 OpenSearch Benchmark。

## 安装 OpenSearch Benchmark

要使用 Docker 安装 OpenSearch Benchmark，请参阅[安装 OpenSearch Benchmark > 使用 Docker 安装]({{site.url}}{{site.baseurl}}/benchmark/user-guide/installing-benchmark/#installing-with-docker)。
{: .tip}

要从 PyPi 安装 OpenSearch Benchmark，请输入以下 `pip` 命令：

```bash
pip3 install opensearch-benchmark
```
{% include copy.html %}

安装完成后，输入以下命令验证 OpenSearch Benchmark 是否正在运行：

```bash
opensearch-benchmark --help
```

如果成功，OpenSearch 返回以下响应：

```bash
$ opensearch-benchmark --help
usage: opensearch-benchmark [-h] [--version] {execute-test,list,info,create-workload,generate,compare,download,install,start,stop} ...

   ____                  _____                      __       ____                  __                         __
  / __ \____  ___  ____ / ___/___  ____ ___________/ /_     / __ )___  ____  _____/ /_  ____ ___  ____ ______/ /__
 / / / / __ \/ _ \/ __ \\__ \/ _ \/ __ `/ ___/ ___/ __ \   / __  / _ \/ __ \/ ___/ __ \/ __ `__ \/ __ `/ ___/ //_/
/ /_/ / /_/ /  __/ / / /__/ /  __/ /_/ / /  / /__/ / / /  / /_/ /  __/ / / / /__/ / / / / / / / / /_/ / /  / ,<
\____/ .___/\___/_/ /_/____/\___/\__,_/_/   \___/_/ /_/  /_____/\___/_/ /_/\___/_/ /_/_/ /_/ /_/\__,_/_/  /_/|_|
    /_/

 A benchmarking tool for OpenSearch

optional arguments:
  -h, --help            show this help message and exit
  --version             show program's version number and exit

subcommands:
  {execute-test,list,info,create-workload,generate,compare,download,install,start,stop}
    execute-test        Run a benchmark
    list                List configuration options
    info                Show info about a workload
    create-workload     Create a Benchmark workload from existing data
    generate            Generate artifacts
    compare             Compare two test_executions
    download            Downloads an artifact
    install             Installs an OpenSearch node locally
    start               Starts an OpenSearch node locally
    stop                Stops an OpenSearch node locally

Find out more about Benchmark at https://opensearch.org/docs
```

## 运行你的第一个基准测试

你现在可以运行你的第一个基准测试。以下基准测试使用 [percolator](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/percolator) 工作负载。


### 理解工作负载命令标志

基准测试使用 [`execute-test`]({{site.url}}{{site.baseurl}}/benchmark/commands/execute-test/) 命令运行，使用以下命令标志：

有关其他 `execute_test` 命令标志，请参阅 [execute-test]({{site.url}}{{site.baseurl}}/benchmark/commands/execute-test/) 参考。一些常用选项包括 `--workload-params`、`--exclude-tasks` 和 `--include-tasks`。
{: .tip}

* `--pipeline=benchmark-only`：通知 OSB 用户希望提供自己的 OpenSearch 集群。
- `workload=percolator`：OpenSearch Benchmark 使用的工作负载名称。
* `--target-host="<OpenSearch Cluster Endpoint>"`：指示将进行基准测试的目标集群或主机。在此处输入你的 OpenSearch 集群端点。
* `--client-options="basic_auth_user:'<Basic Auth Username>',basic_auth_password:'<Basic Auth Password>'"`：OpenSearch 集群的用户名和密码。
* `--test-mode`：允许用户运行工作负载而不运行整个持续时间。当此标志存在时，Benchmark 运行工作负载中每个任务的前一千个操作。这仅用于完整性检查——产生的指标没有意义。

`--distribution-version` 表示 Benchmark 在配置时将使用的 OpenSearch 版本。运行时，`execute-test` 命令将在连接到 OpenSearch 集群时解析正确的分发版本。

### 运行工作负载

要使用 OpenSearch Benchmark 运行 [percolator](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/percolator) 工作负载，请使用以下 `execute-test` 命令：

```bash
opensearch-benchmark execute-test --pipeline=benchmark-only --workload=percolator --target-host=https://localhost:9200 --client-options=basic_auth_user:admin,basic_auth_password:admin,verify_certs:false --test-mode
```
{% include copy.html %}

当 `execute_test` 命令运行时，`percolator` 工作负载中的所有任务和操作按顺序运行。

### 验证测试

OpenSearch Benchmark 测试运行后，请执行以下步骤验证它是否正确运行：

- 记录你计划运行基准测试的 OpenSearch 或 OpenSearch Dashboards 索引中的文档数量。
- 在 OpenSearch Benchmark 返回的结果中，比较特定工作负载的 `workload.json` 文件，并验证文档数量是否匹配。例如，根据 [percolator](https://github.com/opensearch-project/opensearch-benchmark-workloads/blob/main/percolator/workload.json#L19) `workload.json` 文件，你应该期望在集群中看到 `2000000` 个文档。

### 理解结果

基准测试完成后，OpenSearch Benchmark 返回以下响应：

```bash
------------------------------------------------------
    _______             __   _____
   / ____(_)___  ____ _/ /  / ___/_________  ________
  / /_  / / __ \/ __ `/ /   \__ \/ ___/ __ \/ ___/ _ \
 / __/ / / / / / /_/ / /   ___/ / /__/ /_/ / /  /  __/
/_/   /_/_/ /_/\__,_/_/   /____/\___/\____/_/   \___/
------------------------------------------------------

|                                                         Metric |                                       Task |       Value |   Unit |
|---------------------------------------------------------------:|-------------------------------------------:|------------:|-------:|
|                     Cumulative indexing time of primary shards |                                            |     0.02655 |    min |
...
|                                                 Min Throughput |                                      index |     3008.97 | docs/s |
|                                                Mean Throughput |                                      index |     3008.97 | docs/s |
|                                              Median Throughput |                                      index |     3008.97 | docs/s |
|                                                 Max Throughput |                                      index |     3008.97 | docs/s |
|                                        50th percentile latency |                                      index |     351.059 |     ms |
|                                       100th percentile latency |                                      index |     365.058 |     ms |
|                                   50th percentile service time |                                      index |     351.059 |     ms |
|                                  100th percentile service time |                                      index |     365.058 |     ms |
|                                                     error rate |                                      index |           0 |      % |
...

--------------------------------
[INFO] SUCCESS (took 18 seconds)
--------------------------------
```

`percolator` 工作负载运行的每个任务代表测试运行时执行的特定 OpenSearch API 操作（如 Bulk 或 Search）。输出摘要中的每个任务包含以下信息：

* **吞吐量：**每秒成功的 OpenSearch 操作数。
* **延迟：**包括等待时间在内，Benchmark 发送请求和接收响应所需的时间。
* **服务时间：**不包括等待时间，Benchmark 发送请求和接收响应所需的时间。
* **错误率：**任务运行期间不成功或返回 200 错误代码的操作百分比。

有关如何生成摘要报告的更多详细信息，请参阅[摘要报告]({{site.url}}{{site.baseurl}}/benchmark/reference/summary-report/)。


## 在你自己的集群上运行 OpenSearch Benchmark

现在你已经熟悉了在集群上运行 OpenSearch Benchmark，你可以在自己的集群上运行 OpenSearch Benchmark，使用相同的 `execute-test` 命令，替换以下设置。
 
  * 将 `https://localhost:9200` 替换为你的目标集群端点。这可以是像 `https://search.mydomain.com` 这样的 URI 或 `HOST:PORT` 格式。
  * 如果集群配置了基本身份验证，请将命令行中的用户名和密码替换为适当的凭据。
  * 如果你不是将 `localhost` 指定为目标集群，请删除 `verify_certs:false` 指令。此指令仅在未设置 SSL 证书的集群上需要。
  * 如果你使用 `HOST:PORT` 格式并计划使用 SSL/TLS，请指定 `https://`，或将 `use_ssl:true` 指令添加到 `--client-options` 字符串选项。
  * 删除 `--test-mode` 标志以运行完整工作负载，而不是缩写测试。

你可以复制以下命令模板在自己的终端中使用：

```bash
opensearch-benchmark execute-test --pipeline=benchmark-only --workload=percolator --target-host=<OpenSearch Cluster Endpoint> --client-options=basic_auth_user:admin,basic_auth_password:admin
```
{% include copy.html %}

## 后续步骤

请参阅以下资源以了解有关 OpenSearch Benchmark 的更多信息：

- [用户指南]({{site.url}}{{site.baseurl}}/benchmark/user-guide/index/)：深入了解 OpenSearch Benchmark 如何帮助你跟踪集群的性能。
- [教程]({{site.url}}{{site.baseurl}}/benchmark/tutorials/index/)：使用分步指南了解更高级的 Benchmark 配置和功能。
