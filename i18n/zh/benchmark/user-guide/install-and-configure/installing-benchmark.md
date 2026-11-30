---
layout: default
title: 安装
nav_order: 5
grand_parent: 用户指南
parent: 安装和配置 OpenSearch 基准测试
redirect_from:
  - /benchmark/installing-benchmark/
  - /benchmark/user-guide/installing-benchmark/
---

# 安装 OpenSearch 基准测试

您可以直接在运行 Linux 或 macOS 的主机上安装 OpenSearch 基准测试，也可以在任何兼容主机上的 Docker 容器中运行 OpenSearch 基准测试。本页提供了 OpenSearch 基准测试主机的一般注意事项以及安装 OpenSearch 基准测试的说明。


## 选择合适的硬件

OpenSearch 基准测试可用于配置 OpenSearch 节点以进行测试。如果您打算使用 OpenSearch 基准测试在您的环境中配置节点，则直接在集群中的每个主机上安装 OpenSearch 基准测试。此外，您必须为 OpenSearch 配置集群中的每个主机。有关重要主机设置的指导，请参阅[安装 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/index/)。

请记住，当您在 Docker 容器中运行 OpenSearch 基准测试时，OpenSearch 基准测试无法用于配置 OpenSearch 节点。如果您想使用 OpenSearch 基准测试配置节点，或者如果您想使用 OpenSearch 基准测试守护程序分发基准测试工作负载，则必须使用 Python 和 pip 直接在每个主机上安装 OpenSearch 基准测试。
{: .important}

选择主机时，您还应该考虑要运行哪些工作负载。要查看默认基准测试工作负载的列表，请访问 GitHub 上的 [`opensearch-benchmark-workloads`](https://github.com/opensearch-project/opensearch-benchmark-workloads) 存储库。作为一般规则，请确保 OpenSearch 基准测试主机具有足够的可用存储空间来存储压缩数据和完全解压缩的数据语料库。

如果您想使用默认工作负载进行基准测试，则使用以下表格通过将压缩大小与未压缩大小相加来确定所需的大约最小可用空间量。

| 工作负载名称 | 文档数 | 压缩大小 | 未压缩大小 |
| :----: | :----: | :----: | :----: |
| `eventdata` | 20,000,000 | 756.0 MB | 15.3 GB |
| `geonames` | 11,396,503 | 252.9 MB | 3.3 GB |
| `geopoint` | 60,844,404 | 482.1 MB | 2.3 GB |
| `geopointshape` | 60,844,404 | 470.8 MB | 2.6 GB |
| `geoshape` | 60,523,283 | 13.4 GB | 45.4 GB |
| `http_logs` | 247,249,096 | 1.2 GB | 31.1 GB |
| `nested` | 11,203,029 | 663.3 MB | 3.4 GB |
| `noaa` | 33,659,481 | 949.4 MB | 9.0 GB |
| `nyc_taxis` | 165,346,692 | 4.5 GB | 74.3 GB |
| `percolator` | 2,000,000 | 121.1 kB | 104.9 MB |
| `pmc` | 574,199 | 5.5 GB | 21.7 GB |
| `so` | 36,062,278 | 8.9 GB | 33.1 GB |

您的 OpenSearch 基准测试主机应使用固态硬盘（SSD）进行存储，因为它们执行读写操作的速度明显快于传统的旋转磁盘硬盘。旋转磁盘硬盘可能会引入性能瓶颈，这可能使基准测试结果不可靠且不一致。
{: .tip}

## 在 Linux 和 macOS 上安装

如果您想在 Docker 容器中运行 OpenSearch 基准测试，请参阅[使用 Docker 安装](#installing-with-docker)。OpenSearch 基准测试 Docker 镜像包括所有必需的软件，因此不需要其他步骤。
{: .important}

要直接在 UNIX 主机（例如 Linux 或 macOS）上安装 OpenSearch 基准测试，请确保已安装 **Python 3.8 或更高版本**。

如果您需要有关安装 Python 的帮助，请参阅官方的 [Python 设置和使用](https://docs.python.org/3/using/index.html)文档。

### 检查软件依赖项

在开始安装 OpenSearch 基准测试之前，请检查以下软件依赖项。

使用 [`pyenv`](https://github.com/pyenv/pyenv) 管理主机上的多个 Python 版本。如果您的"系统"Python 版本早于 3.8 版本，这将特别有用。
{: .tip}

- 检查是否安装了 Python 3.8 或更高版本：

  ```bash
  python3 --version
  ```
  {% include copy.html %}

- 检查 `pip` 是否已安装并正常工作：

  ```bash
  pip --version
  ```
  {% include copy.html %}

- _可选_：使用以下命令检查已安装的 `git` 版本是否为 **Git 1.9 或更高版本**。OpenSearch 基准测试安装不需要 `git`，但在您想要执行测试时从存储库获取基准测试工作负载资源时需要它。有关安装 Git 的帮助，请参阅官方 Git [文档](https://git-scm.com/doc)。

  ```bash
  git --version
  ```
  {% include copy.html %}

### 完成安装

安装所需软件后，您可以使用以下命令安装 OpenSearch 基准测试：

```bash
pip install opensearch-benchmark
```
{% include copy.html %}

安装完成后，您可以使用以下命令显示帮助信息：

```bash
opensearch-benchmark -h
```
{% include copy.html %}


现在 OpenSearch 基准测试已安装在您的主机上，您可以了解[配置 OpenSearch 基准测试]({{site.url}}{{site.baseurl}}/benchmark/configuring-benchmark/)。

## 使用 Docker 安装

您可以在 [Docker Hub](https://hub.docker.com/r/opensearchproject/opensearch-benchmark) 或 [Amazon ECR Public Gallery](https://gallery.ecr.aws/opensearchproject/opensearch-benchmark) 上找到 OpenSearch 基准测试的官方 Docker 镜像。


### Docker 限制

当您在 Docker 容器中运行 OpenSearch 基准测试时，某些 OpenSearch 基准测试功能不可用。具体来说，以下限制适用：

- OpenSearch 基准测试无法从多个主机分发负载，例如负载工作器协调器主机。
- OpenSearch 基准测试无法配置 OpenSearch 节点，只能在先前存在的集群上运行测试。您只能使用 `benchmark-only` 管道调用 OpenSearch 基准测试命令。

### 拉取 Docker 镜像

要从 Docker Hub 拉取镜像，请运行以下命令：

```bash
docker pull opensearchproject/opensearch-benchmark:latest
```
{% include copy.html %}

要从 Amazon Elastic Container Registry（Amazon ECR）拉取镜像：

```bash
docker pull public.ecr.aws/opensearchproject/opensearch-benchmark:latest
```
{% include copy.html %}

### 使用 Docker 运行 OpenSearch 基准测试

要运行 OpenSearch 基准测试，请使用 `docker run` 启动容器。OpenSearch 基准测试子命令作为启动容器时的参数传递。然后 OpenSearch 基准测试处理命令，并在请求的操作完成后停止容器。

例如，以下命令将 OpenSearch 基准测试的帮助文本打印到命令行，然后停止容器：

```bash
docker run opensearchproject/opensearch-benchmark -h
```
{% include copy.html %}

### 在 Docker 容器中建立卷持久性

要确保基准测试数据和日志在 Docker 容器停止后持久存在，您必须在 Docker 中运行 OpenSearch 基准测试时将本地目录挂载为卷。

使用 `-v` 选项指定要挂载的本地目录以及容器中附加卷的目录。

以下示例从用户的主目录挂载卷到 OpenSearch 基准测试容器的默认基准测试数据路径 `/opensearch-benchmark/.benchmark`，然后使用 `geonames` 工作负载运行测试基准测试：

```bash
docker run -v $HOME/benchmarks:/opensearch-benchmark/.benchmark opensearchproject/opensearch-benchmark run --target-hosts https://198.51.100.25:9200 --pipeline benchmark-only --workload geonames --client-options basic_auth_user:admin,basic_auth_password:admin,verify_certs:false --test-mode
```
{% include copy.html %}

默认情况下，OpenSearch 基准测试容器以 `benchmark` 用户身份运行，主目录为 `/opensearch-benchmark`，因此 `$HOME/.benchmark` 解析为 `/opensearch-benchmark/.benchmark`。
{: .note}

#### 以 root 用户身份运行 OpenSearch 基准测试

如果您以 `root` 用户身份运行容器，则有效的主目录变为 `/root`，基准测试路径变为 `/root/.benchmark`。在这种情况下，请相应地指定卷挂载：

```bash
docker run -v $HOME/benchmarks:/root/.benchmark opensearchproject/opensearch-benchmark run --target-hosts https://198.51.100.25:9200 --pipeline benchmark-only --workload geonames --client-options basic_auth_user:admin,basic_auth_password:admin,verify_certs:false --test-mode
```
{% include copy.html %}

要了解有关位于 `/opensearch-benchmark/.benchmark` 中的文件和子目录的更多信息，请参阅[配置 OpenSearch 基准测试]({{site.url}}{{site.baseurl}}/benchmark/configuring-benchmark/)。

## 使用测试配置 OpenSearch 集群

OpenSearch 基准测试与 JDK 版本 17、16、15、14、13、12、11 和 8 兼容。
{: .note}

如果您使用 PyPi 安装了 OpenSearch，您还可以通过在 `run` 命令中指定 `distribution-version` 来配置新的 OpenSearch 集群。

如果您计划让基准测试配置集群，您需要告知基准测试基准测试集群的 `JAVA_HOME` 路径的位置。要设置 `JAVA_HOME` 路径并配置集群：

1. 查找您当前使用的 `JAVA_HOME` 路径。打开终端并输入 `/usr/libexec/java_home`。

2. 通过输入上一步中的路径来设置相应的 JDK 版本环境变量。输入 `export JAVA17_HOME=<Java Path>`。

3. 运行 `run` 命令并指示您要使用的 OpenSearch 分发版本：

  ```bash
  opensearch-benchmark run --distribution-version=2.3.0 --workload=geonames --test-mode
  ```

## 目录结构

首次运行 OpenSearch 基准测试后，您可以在 `~/.benchmark` 目录中搜索所有相关文件，包括配置文件。该目录包括以下文件树：

```
# ~/.benchmark Tree
.
├── benchmark.ini
├── benchmarks
│   ├── data
│   │   └── geonames
│   ├── distributions
│   │   ├── opensearch-1.0.0-linux-x64.tar.gz
│   │   └── opensearch-2.3.0-linux-x64.tar.gz
│   ├── test-runs
│   │   ├── 0279b13b-1e54-49c7-b1a7-cde0b303a797
│   │   └── 0279c542-a856-4e88-9cc8-04306378cd38
│   └── workloads
│       └── default
│           └── geonames
├── logging.json
├── logs
│   └── benchmark.log
```

* `benchmark.ini`：包含测试的任何可调整配置。有关如何配置 OpenSearch 基准测试的信息，请参阅[配置 OpenSearch 基准测试]({{site.url}}{{site.baseurl}}/benchmark/configuring-benchmark/)。
* `data`：包含与 OpenSearch 基准测试的[官方工作负载](https://github.com/opensearch-project/opensearch-benchmark-workloads/tree/main/geonames)相关的所有数据语料库和文档。
* `distributions`：包含从 [OpenSearch.org](http://opensearch.org/) 下载并用于配置集群的所有 OpenSearch 分发。
* `test-runs`：包含来自先前 OpenSearch 基准测试运行的每个测试 `execution_id`。
* `workloads`：包含与工作负载相关的所有文件，数据语料库除外。
* `logging.json`：包含与 OpenSearch 基准测试中如何执行日志记录相关的所有配置选项。
* `logs`：包含来自 OpenSearch 基准测试运行的所有日志。当您在运行期间遇到错误时，这会很有帮助。


## 下一步

- [配置 OpenSearch 基准测试]({{site.url}}{{site.baseurl}}/benchmark/configuring-benchmark/)
- [创建自定义工作负载]({{site.url}}{{site.baseurl}}/benchmark/creating-custom-workloads/)
