---
layout: default
title: 命令标志
nav_order: 51
parent: 命令参考
redirect_from: /benchmark/commands/command-flags/
grand_parent: OpenSearch Benchmark 参考
---

# 命令标志
OpenSearch Benchmark 使用命令行标志来更改 Benchmark 的行为。并非所有标志都可以与每个命令一起使用。要找出特定命令支持哪些标志，请输入 `opensearch-benchmark <command> --h`。

所有命令标志都使用以下语法添加到命令：

```bash
opensearch-benchmark <command> --<command-flag>
```

接受逗号分隔值的标志，如 `--telemetry`，也可以接受 JSON 数组。这可以通过传递以 `.json` 结尾的文件路径或作为 JSON 字符串内联来定义。

- 逗号分隔值：`opensearch-benchmark ... --test-procedure="ingest-only,search-aggregations"`
- JSON 文件：`opensearch-benchmark ... --workload-params="params.json"`
- JSON 内联字符串：`opensearch-benchmark  ... --telemetry='["node-stats", "recovery-stats"]'`

<!-- vale off -->
## workload-path
<!-- vale on -->

这可以是包含 `workload.json` 文件的目录，也可以是包含工作负载规范的任意名称的 `.json` 文件。`--workload-path`、`--workload-repository` 和 `--workload` 是互斥的。

<!-- vale off -->
## workload-repository
<!-- vale on -->

这定义了 OpenSearch Benchmark 加载工作负载的仓库。`--workload-path`、`--workload-repository` 和 `--workload` 是互斥的。

<!-- vale off -->
## workload-revision
<!-- vale on -->

定义 OpenSearch Benchmark 应该使用的工作负载源代码树中的特定修订版。

<!-- vale off -->
## workload
<!-- vale on -->

根据工作负载的名称定义要使用的工作负载。你可以使用 `opensearch-benchmark list workloads` 找到预加载工作负载的列表。`--workload-path`、`--workload-repository` 和 `--workload` 是互斥的。

<!-- vale off -->
## workload-params
<!-- vale on -->

定义要注入到工作负载中的变量。注入的变量必须在工作负载中可用。要查看官方工作负载中有效的参数，请从[工作负载仓库](https://github.com/opensearch-project/opensearch-benchmark-workloads)中选择工作负载。

<!-- vale off -->
## test-procedure
<!-- vale on -->

定义与每个工作负载一起使用的测试过程。你可以通过在 `info` 命令中指定工作负载来查找工作负载支持的测试过程列表，例如 `opensearch-benchmark info --workload=<workload_name>`。要查找特定测试过程的信息，请使用命令 `opensearch-benchmark info --workload=<workload_name> --test-procedure=<test-procedure>`。

<!-- vale off -->
## test-execution-id
<!-- vale on -->

定义测试运行的唯一 ID。

<!-- vale off -->
## include-tasks
<!-- vale on -->

定义逗号分隔的要运行的测试过程任务列表。默认情况下，运行测试过程数组中列出的所有任务。

测试按照 `test-procedure` 中定义的顺序执行——而不是按照命令中定义的顺序。

所有任务过滤器区分大小写。

<!-- vale off -->
## exclude-tasks
<!-- vale on -->

定义逗号分隔的不运行的测试过程任务列表。

<!-- vale off -->
## baseline
<!-- vale on -->

用于比较竞争者 TestExecution 的基线 TestExecution ID。

<!-- vale off -->
## contender
<!-- vale on -->

要与基线进行比较的竞争者 TestExecution ID。

<!-- vale off -->
## results-format
<!-- vale on -->

定义命令行结果的输出格式，`markdown` 或 `csv`。默认为 `markdown`。


<!-- vale off -->
## results-number-align
<!-- vale on -->

定义 `compare` 命令输出结果时的列数字对齐方式。默认为 `right`。

<!-- vale off -->
## results-file
<!-- vale on -->

当提供文件路径时，将比较结果写入路径中指定的文件。

<!-- vale off -->
## show-in-results
<!-- vale on -->

确定是否在结果文件中包含比较。

<!-- vale off -->
## provision-config-repository
<!-- vale on -->

定义 OpenSearch Benchmark 加载 `provision-configs` 和 `provision-config-instances` 的仓库。

<!-- vale off -->
## provision-config-revision
<!-- vale on -->

定义 OpenSearch Benchmark 应该使用的 `provision-config` 中的特定 Git 修订版。

<!-- vale off -->
## provision-config-path
<!-- vale on -->

定义要使用的 `--provision-config-instance` 和任何 OpenSearch 插件配置的路径。

<!-- vale off -->
## distribution-version
<!-- vale on -->

根据版本号下载指定的 OpenSearch 发行版。有关已发布的 OpenSearch 版本列表，请参阅[版本历史](https://opensearch.org/docs/version-history/)。

<!-- vale off -->
## distribution-repository
<!-- vale on -->

定义应该从中下载 OpenSearch 发行版的仓库。默认为 `release`。

<!-- vale off -->
## provision-config-instance
<!-- vale on -->

定义要使用的 `--provision-config-instance`。你可以使用命令 `opensearch-benchmark list provision-config-instances` 查看可能的配置实例。

<!-- vale off -->
## provision-config-instance-params
<!-- vale on -->

逗号分隔的键值对列表，原样注入为 `provision-config-instance` 的变量。

<!-- vale off -->
## target-hosts
<!-- vale on -->

如果使用 `benchmark-only` 管道，则定义逗号分隔的 host-port 对列表作为目标。默认为 `localhost:9200`。

<!-- vale off -->
## target-os
<!-- vale on -->

应该为其下载 OpenSearch 工件的目标操作系统（OS）。默认为当前操作系统。

<!-- vale off -->
## target-arch
<!-- vale on -->

应该为其下载工件的 CPU 架构名称。

<!-- vale off -->
## revision
<!-- vale on -->

定义用于运行基准测试的当前源代码修订版。默认为 `current`。

此命令标志可以使用以下选项：

   - `current`：根据你的 OpenSearch 发行版使用源代码树的当前修订版。
   - `latest`：从源代码树的主分支获取最新修订版。

你也可以使用源代码树中的时间戳或提交 ID。使用时间戳时，指定 `@ts`，其中 "ts" 是有效的 ISO 8601 时间戳，例如 `@2013-07-27T10:37:00Z`。

<!-- vale off -->
## opensearch-plugins
<!-- vale on -->

定义要安装的 [OpenSearch 插件]({{site.url}}{{site.baseurl}}/install-and-configure/plugins/)。默认情况下，不安装任何插件。

<!-- vale off -->
## plugin-params
<!-- vale on -->

定义逗号分隔的 key:value 对列表，这些对会原样注入到所���插件作为变量。

<!-- vale off -->
## runtime-jdk
<!-- vale on -->

要使用的 JDK 主版本。


<!-- vale off -->
## client-options
<!-- vale on -->

定义逗号分隔的客户端列表。所有选项都传递给 OpenSearch Python 客户端。默认为 `timeout:60`。

<!-- vale off -->
## load-worker-coordinator-hosts
<!-- vale on -->

定义逗号分隔的协调负载的主机列表。默认为 `localhost`。

<!-- vale off -->
## enable-worker-coordinator-profiling
<!-- vale on -->

启用 OpenSearch Benchmark 工作协调器的性能分析。默认为 `false`。

<!-- vale off -->
## pipeline
<!-- vale on -->

`--pipeline` 选项选择要运行的管道。你可以通过运行 `opensearch-benchmark list pipelines` 找到 OpenSearch Benchmark 支持的管道列表。

<!-- vale off -->
## telemetry
<!-- vale on -->

当使用逗号分隔的列表提供设备时启用提供的遥测设备。你可以使用 `opensearch-benchmark list telemetry` 找到可能的遥测设备列表。

<!-- vale off -->
## telemetry-params
<!-- vale on -->

启用为遥测设备设置参数。接受逗号分隔的键值对列表，每个键值对由冒号分隔或 JSON 文件名。

<!-- vale off -->
## on-error
<!-- vale on -->

控制 OpenSearch Benchmark 如何响应错误。默认为 `continue`。

你可以将以下选项与此命令标志一起使用：

- `continue`：尽管出现错误仍继续运行测试。
- `abort`：发生错误时中止测试。

<!-- vale off -->
## preserve-install
<!-- vale on -->

保留 Benchmark 候选及其索引。默认为 `false`。

<!-- vale off -->
## kill-running-processes
<!-- vale on -->

当设置为 `true` 时，停止当前运行的任何 OpenSearch Benchmark 进程并允许 Benchmark 继续运行。默认为 `false`。

<!-- vale off -->
## chart-spec-path
<!-- vale on -->

设置包含图表规范的 JSON 文件的路径，这些规范可用于生成图表。

<!-- vale off -->
## chart-type
<!-- vale on -->

生成指定的图表类型，`time-series` 或 `bar`。默认为 `time-series`。

<!-- vale off -->
## output-path
<!-- vale on -->

用于图表输出的名称和路径。默认为 `stdout`。

<!-- vale off -->
## limit
<!-- vale on -->

限制最近测试运行的搜索结果数量。默认为 `10`。

<!-- vale off -->
## latency-percentiles
<!-- vale on -->

指定工作负载运行后要报告的延迟百分位数的逗号分隔列表。接受值在 `0` 到 `100` 之间（包括）的 `ints` 或 `floats`。不接受 `min`、`median`、`mean` 或 `max`。默认为 `50,90,99,99.9,99.99,100`。

<!-- vale off -->
## throughput-percentiles
<!-- vale on -->

指定工作负载运行后要报告的吞吐量百分位数列表，除了始终显示的 min/median/mean/max。与 `--latency-percentiles` 类似，该设置接受值在 `0` 到 `100` 之间（包括）的 `ints` 或 `floats`。不接受 `min`、`median`、`mean` 或 `max`。默认为 `None`。

<!-- vale off -->
## randomization-enabled
<!-- vale on -->

启用范围查询中值的随机化，其中值从工作负载的 `workload.py` 文件中用 `register_standard_value_source` 注册的标准值函数中抽取。

标准值函数是一个无参数函数，为特定字段生成随机值对，在包含键 `"gte"`、`"lte"` 和可选 `"format"` 的字典中。

如果此参数为 `True` 但搜索操作没有注册的标准值函数，OpenSearch Benchmark 会引发 `SystemSetupError`。

默认为 `False`。

<!-- vale off -->
## randomization-repeat-frequency
<!-- vale on -->

设置随机查询值可以重复的比例。取值在 `0.0` 到 `1.0` 之间。默认为 `0.3`。此设置在未使用 `--randomization-enabled` 时不起作用。

<!-- vale off -->
## randomization-n
<!-- vale on -->

设置使用随机化时为每个操作生成多少个不同的可重复值对。默认为 `5000`。此设置在未使用 `--randomization-enabled` 时不起作用。
