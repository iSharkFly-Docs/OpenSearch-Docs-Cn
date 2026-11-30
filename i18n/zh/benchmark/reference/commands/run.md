---
layout: default
title: run
nav_order: 90
parent: 命令参考
grand_parent: 参考
redirect_from:
  - /benchmark/commands/execute-test/
  - /benchmark/reference/commands/execute-test/
---

<!-- vale off -->
# run 命令
<!-- vale on -->

无论您使用的是随附的 [OpenSearch 基准测试工作负载](https://github.com/opensearch-project/opensearch-benchmark-workloads)还是[自定义工作负载]({{site.url}}{{site.baseurl}}/benchmark/creating-custom-workloads/)，请使用 `run` 命令根据所选工作负载收集有关 OpenSearch 集群性能的数据。

## 用法

以下示例在测试模式下使用 `geonames` 工作负载运行测试：

```
opensearch-benchmark run --workload=geonames --test-mode
```

测试运行后，OpenSearch 基准测试会响应基准测试指标的摘要：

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
|               Median CPU usage |                      |     471.6 |      % |
|             Total Young Gen GC |                      |    16.237 |      s |
|               Total Old Gen GC |                      |     1.796 |      s |
|                     Index size |                      |   2.60124 |     GB |
|                  Total written |                      |   11.8144 |     GB |
|         Heap used for segments |                      |   14.7326 |     MB |
|       Heap used for doc values |                      |  0.115917 |     MB |
|            Heap used for terms |                      |   13.3203 |     MB |
|            Heap used for norms |                      | 0.0734253 |     MB |
|           Heap used for points |                      |    0.5793 |     MB |
|    Heap used for stored fields |                      |  0.643608 |     MB |
|                  Segment count |                      |        97 |        |
|                 Min Throughput |         index-append |   31925.2 | docs/s |
|              Median Throughput |         index-append |   39137.5 | docs/s |
|                 Max Throughput |         index-append |   39633.6 | docs/s |
|      50.0th percentile latency |         index-append |   872.513 |     ms |
|      90.0th percentile latency |         index-append |   1457.13 |     ms |
|      99.0th percentile latency |         index-append |   1874.89 |     ms |
|       100th percentile latency |         index-append |   2711.71 |     ms |
| 50.0th percentile service time |         index-append |   872.513 |     ms |
| 90.0th percentile service time |         index-append |   1457.13 |     ms |
| 99.0th percentile service time |         index-append |   1874.89 |     ms |
|  100th percentile service time |         index-append |   2711.71 |     ms |
|                           ...  |                  ... |       ... |    ... |
|                           ...  |                  ... |       ... |    ... |
|                 Min Throughput |     painless_dynamic |   2.53292 |  ops/s |
|              Median Throughput |     painless_dynamic |   2.53813 |  ops/s |
|                 Max Throughput |     painless_dynamic |   2.54401 |  ops/s |
|      50.0th percentile latency |     painless_dynamic |    172208 |     ms |
|      90.0th percentile latency |     painless_dynamic |    310401 |     ms |
|      99.0th percentile latency |     painless_dynamic |    341341 |     ms |
|      99.9th percentile latency |     painless_dynamic |    344404 |     ms |
|       100th percentile latency |     painless_dynamic |    344754 |     ms |
| 50.0th percentile service time |     painless_dynamic |    393.02 |     ms |
| 90.0th percentile service time |     painless_dynamic |   407.579 |     ms |
| 99.0th percentile service time |     painless_dynamic |   430.806 |     ms |
| 99.9th percentile service time |     painless_dynamic |   457.352 |     ms |
|  100th percentile service time |     painless_dynamic |   459.474 |     ms |

-------------------------------------
[INFO] ✅ SUCCESS (took 2634 seconds)
-------------------------------------
```

## 选项

使用以下选项可针对您的用例自定义 `run` 命令。本节中的选项按其用例分类。

## 常规设置

以下选项定义每个测试的运行方式以及结果的显示方式：

- `--test-mode`：在测试模式下运行给定的工作负载，这在检查工作负载是否有错误时很有用。
- `--user-tag`：定义要在指标记录中用作元信息的用户特定键值对，例如 `intention:baseline-ticket-12345`。
- `--results-format`：定义命令行结果的输出格式，可以是 `markdown` 或 `csv`。默认为 `markdown`。
- `--results-number-align`：定义 `compare` 命令输出结果时的列数字对齐方式。默认为 `right`。
- `--results-file`：当提供文件路径时，将比较结果写入路径中指示的文件。
- `--show-in-results`：确定是否在结果文件中包含比较。


### 分发

以下选项设置基准测试使用的 OpenSearch 和 OpenSearch 插件的版本：

- `--distribution-version`：根据版本号下载指定的 OpenSearch 分发。有关已发布的 OpenSearch 版本的列表，请参阅[版本历史]({{site.url}}{{site.latesturl}}/version-history/)。
- `--distribution-repository`：定义应从中下载 OpenSearch 分发的存储库。默认为 `release`。
- `--revision`：定义用于运行基准测试的当前源代码修订版本。默认为 `current`。
   - `current`：根据您的 OpenSearch 分发使用源树的当前修订版本。
   - `latest`：从源树的主分支获取最新的修订版本。
   - 您还可以使用源树中的时间戳或提交 ID。使用时间戳时，指定 `@ts`，其中"ts"是有效的 ISO 8601 时间戳，例如 `@2013-07-27T10:37:00Z`。
-  `--opensearch-plugins`：定义要安装的 [OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/)。默认情况下，不安装插件。
- `--plugin-params:`：定义一个逗号分隔的 key:value 对列表，这些对逐字注入到所有插件中作为变量。
- `--runtime-jdk`：要使用的 JDK 的主要版本。
- `--client-options`：定义要使用的以逗号分隔的客户端列表。所有选项都传递给 OpenSearch Python 客户端。默认为 `timeout:60`。

### 集群

以下选项与基准测试的目标集群相关。

- `--target-hosts`：定义在使用管道 `benchmark-only` 时应针对的以逗号分隔的主机-端口对列表。默认为 `localhost:9200`。


### 分布式工作负载生成

以下选项帮助想要使用多个主机向基准测试集群生成负载的用户：

- `--worker-ips`：定义协调负载的以逗号分隔的主机列表。默认为 `localhost`。
- `--enable-worker-coordinator-profiling`：启用对 OpenSearch 基准测试工作器协调器性能的分析。默认为 `false`。

### 配置

以下选项有助于自定义 OpenSearch 基准测试如何配置 OpenSearch 和工作负载：

- `--cluster-config-repository`：定义 OpenSearch 基准测试从中加载 `cluster-configs` 和 `cluster-config-instances` 的存储库。
- `--cluster-config-path`：定义 `--cluster-config-instance` 和任何 OpenSearch 插件配置的路径。
- `--cluster-config-revision`：定义 OpenSearch 基准测试应使用的 `cluster-config` 中的特定 Git 修订版本。
- `--cluster-config-instance`：定义要使用的 `--cluster-config-instance`。您可以使用命令 `opensearch-benchmark list cluster-config-instances` 查看可能的配置实例。
- `--cluster-config-instance-params`：作为变量逐字注入到 `cluster-config-instance` 的以逗号分隔的键值对列表。


### 工作负载

以下选项确定使用哪个工作负载来运行测试：

- `--workload-repository`：定义 OpenSearch 基准测试从中加载工作负载的存储库。
- `--workload-path`：定义下载或自定义工作负载的路径。
- `--workload-revision`：定义 OpenSearch 基准测试应使用的工作负载源树中的特定修订版本。
- `--workload`：根据工作负载的名称定义要使用的工作负载。您可以使用 `opensearch-benchmark list workloads` 找到预加载工作负载的列表。

### 测试程序

以下选项定义测试使用的测试程序以及程序中包含的操作：

- `--test-execution-id`：为此测试运行定义唯一的 ID。
定义每个工作负载使用的测试程序。您可以通过在 `info` 命令中指定工作负载来查找工作负载支持的测试程序列表，例如 `opensearch-benchmark info --workload=<workload_name>`。要查找有关特定测试程序的信息，请使用命令 `opensearch-benchmark info --workload=<workload_name> --test-procedure=<test-procedure>`。
- `--include-tasks`：定义要运行的以逗号分隔的测试程序任务列表。默认情况下，运行测试程序数组中列出的所有任务。
- `--exclude-tasks`：定义不运行的以逗号分隔的测试程序任务列表。
- `--enable-assertions`：启用任务的断言检查。默认为 `false`。

### 管道

`--pipeline` 选项选择要运行的管道。您可以通过运行 `opensearch-benchmark list pipelines` 来查找 OpenSearch 基准测试支持的管道列表。


### 遥测

以下选项在 OpenSearch 基准测试上启用遥测设备：

- `--telemetry`：当使用逗号分隔列表提供设备时，启用提供的遥测设备。您可以使用 `opensearch-benchmark list telemetry` 找到可能的遥测设备列表。
- `--telemetry-params`：定义作为参数逐字注入到遥测设备中的以逗号分隔的键值对列表。


### 错误

以下选项设置 OpenSearch 基准测试在运行测试时如何处理错误：

- `--on-error`：控制 OpenSearch 基准测试如何响应错误。默认为 `continue`。
  - `continue`：尽管出现错误，仍继续运行测试。
  - `abort`：发生错误时中止测试。
- `--preserve-install`：保留基准测试候选及其索引。默认为 `false`。
- `--kill-running-processes`：设置为 `true` 时，停止当前正在运行的任何 OpenSearch 基准测试进程，并允许 OpenSearch 基准测试继续运行。默认为 `false`。
