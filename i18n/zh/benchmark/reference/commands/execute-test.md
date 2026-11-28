---
layout: default
title: execute-test
nav_order: 65
parent: 命令参考
grand_parent: OpenSearch Benchmark 参考
redirect_from: /benchmark/commands/execute-test/
---

<!-- vale off -->
# execute-test
<!-- vale on -->

无论你使用的是包含的 [OpenSearch Benchmark 工作负载](https://github.com/opensearch-project/opensearch-benchmark-workloads)还是[自定义工作负载]({{site.url}}{{site.baseurl}}/benchmark/creating-custom-workloads/)，都可以使用 `execute-test` 命令根据所选工作负载收集有关 OpenSearch 集群性能的数据。

## 用法

以下示例在测试模式下使用 `geonames` 工作负载执行测试：

```
opensearch-benchmark execute-test --workload=geonames --test-mode 
```

测试运行后，OpenSearch Benchmark 会返回基准测试指标摘要：

```
------------------------------------------------------
    _______             __   _____
   / ____(_)___  ____ _/ /  / ___/_________  ________
  / /_  / / __ \/ __ `/ /   \__ \/ ___/ __ \/ ___/ _ \
 / __/ / / / / / /_/ / /   ___/ / /__/ /_/ / /  /  __/
/_/   /_/_/ /_/\__,_/_/   /____/\___/\____/_/   \___/
------------------------------------------------------

|                         Metric |                 Task |     Value |   Unit |
|-------------------------------:|---------------------:|----------:|-------:|
|            Total indexing time |                      |   28.0997 |    min |
|               Total merge time |                      |   6.84378 |    min |
|             Total refresh time |                      |   3.06045 |    min |
|               Total flush time |                      |  0.106517 |    min |
|      Total merge throttle time |                      |   1.28193 |    min |
...
|                 Min Throughput |     painless_dynamic |   2.53292 |  ops/s |
|              Median Throughput |     painless_dynamic |   2.53813 |  ops/s |
|                 Max Throughput |     painless_dynamic |   2.54401 |  ops/s |
...

----------------------------------
[INFO] SUCCESS (took 2634 seconds)
----------------------------------
```

## 选项

使用以下选项根据你的用例自定义 `execute-test` 命令。本节中的选项按用例分类。

## 常规设置

以下选项影响每个测试的运行方式以及结果的显示方式：

- `--test-mode`：在测试模式下运行给定工作负载，这在检查工作负载是否有错误时很有用。
- `--user-tag`：定义用于在指标记录中作为元信息使用的用户特定键值对，例如 `intention:baseline-ticket-12345`。
- `--results-format`：定义命令行结果的输出格式，`markdown` 或 `csv`。默认为 `markdown`。
- `--results-number-align`：定义 `compare` 命令输出结果时的列数字对齐方式。默认为 `right`。
- `--results-file`：当提供文件路径时，将比较结果写入路径中指定的文件。
- `--show-in-results`：确定是否在结果文件中包含比较。


### 发行版

以下选项设置基准测试使用的 OpenSearch 和 OpenSearch 插件版本：

- `--distribution-version`：根据版本号下载指定的 OpenSearch 发行版。有关已发布的 OpenSearch 版本列表，请参阅[版本历史](https://opensearch.org/docs/version-history/)。
- `--distribution-repository`：定义应该从中下载 OpenSearch 发行版的仓库。默认为 `release`。
- `--revision`：定义用于运行基准测试的当前源代码修订版。默认为 `current`。
   - `current`：根据你的 OpenSearch 发行版使用源代码树的当前修订版。
   - `latest`：从源代码树的主分支获取最新修订版。
   - 你也可以使用源代码树中的时间戳或提交 ID。使用时间戳时，指定 `@ts`，其中 "ts" 是有效的 ISO 8601 时间戳，例如 `@2013-07-27T10:37:00Z`。
-  `--opensearch-plugins`：定义要安装的 [OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/)。默认情况下，不安装任何插件。
- `--plugin-params:`：定义逗号分隔的 key:value 对列表，这些对会原样注入到所有插件作为变量。
- `--runtime-jdk`：要使用的 JDK 主版本。
- `--client-options`：定义逗号分隔的客户端列表。所有选项都传递给 OpenSearch Python 客户端。默认为 `timeout:60`。

### 集群

以下选项与基准测试的目标集群相关。

- `--target-hosts`：如果使用 `benchmark-only` 管道，则定义逗号分隔的 host-port 对列表作为目标。默认为 `localhost:9200`。


### 分布式工作负载生成

以下选项帮助那些想要使用多个主机向基准测试集群生成负载的用户：

- `--load-worker-coordinator-hosts`：定义逗号分隔的协调负载的主机列表。默认为 `localhost`。
- `--enable-worker-coordinator-profiling`：启用 OpenSearch Benchmark 工作协调器性能分析。默认为 `false`。

### 配置

以下选项帮助自定义 OpenSearch Benchmark 如何配置 OpenSearch 和工作负载：

- `--provision-config-repository`：定义 OpenSearch Benchmark 加载 `provision-configs` 和 `provision-config-instances` 的仓库。
- `--provision-config-path`：定义要使用的 `--provision-config-instance` 和任何 OpenSearch 插件配置的路径。
- `--provision-config-revision`：定义 OpenSearch Benchmark 应该使用的 `provision-config` 中的特定 Git 修订版。
- `--provision-config-instance`：定义要使用的 `--provision-config-instance`。你可以使用命令 `opensearch-benchmark list provision-config-instances` 查看可能的配置实例。
- `--provision-config-instance-params`：逗号分隔的键值对列表，原样注入为 `provision-config-instance` 的变量。


### 工作负载

以下选项确定使用哪个工作负载来运行测试：

- `--workload-repository`：定义 OpenSearch Benchmark 加载工作负载的仓库。
- `--workload-path`：定义下载的或自定义工作负载的路径。
- `--workload-revision`：定义 OpenSearch Benchmark 应该使用的工作负载源代码树中的特定修订版。
- `--workload`：根据工作负载的名称定义要使用的工作负载。你可以使用 `opensearch-benchmark list workloads` 找到预加载工作负载的列表。

### 测试过程

以下选项定义测试使用的测试过程以及过程中包含的操作：

- `--test-execution-id`：定义此测试运行的唯一 ID。
定义与每个工作负载一起使用的测试过程。你可以通过在 `info` 命令中指定工作负载来查找工作负载支持的测试过程列表，例如 `opensearch-benchmark info --workload=<workload_name>`。要查找特定测试过程的信息，请使用命令 `opensearch-benchmark info --workload=<workload_name> --test-procedure=<test-procedure>`。
- `--include-tasks`：定义逗号分隔的要运行的测试过程任务列表。默认情况下，运行测试过程数组中列出的所有任务。
- `--exclude-tasks`：定义逗号分隔的不运行的测试过程任务列表。
- `--enable-assertions`：启用任务的断言检查。默认为 `false`。

### 管道

`--pipeline` 选项选择要运行的管道。你可以通过运行 `opensearch-benchmark list pipelines` 找到 OpenSearch Benchmark 支持的管道列表。


### 遥测

以下选项在 OpenSearch Benchmark 上启用遥测设备：

- `--telemetry`：当使用逗号分隔的列表提供设备时启用提供的遥测设备。你可以使用 `opensearch-benchmark list telemetry` 找到可能的遥测设备列表。
- `--telemetry-params`：定义逗号分隔的键值对列表，原样注入到遥测设备作为参数。


### 错误

以下选项设置 OpenSearch Benchmark 在运行测试时如何处理错误：

- `--on-error`：控制 OpenSearch Benchmark 如何响应错误。默认为 `continue`。
  - `continue`：尽管出现错误仍继续运行测试。
  - `abort`：发生错误时中止测试。
- `--preserve-install`：保留 Benchmark 候选及其索引。默认为 `false`。
- `--kill-running-processes`：当设置为 `true` 时，停止当前运行的任何 OpenSearch Benchmark 进程并允许 OpenSearch Benchmark 继续运行。默认为 `false`。
