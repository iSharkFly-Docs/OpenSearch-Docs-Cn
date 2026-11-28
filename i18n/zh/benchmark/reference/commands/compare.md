---
layout: default
title: compare
nav_order: 55
parent: 命令参考
grand_parent: OpenSearch Benchmark 参考
redirect_from: /benchmark/commands/compare/
---

<!-- vale off -->
# compare
<!-- vale on -->

`compare` 命令帮助你分析两个基准测试之间的差异。这可以帮助你根据特定的 Git 修订版分析从之前的测试进行的更改对性能的影响。

## 用法

你可以使用 `TestExecution IDs` 比较两个不同的工作负载测试。要查找从特定工作负载运行的测试列表，请使用 `opensearch-benchmark list test_executions`。你应该收到类似以下的输出：


```
   ____                  _____                      __       ____                  __                         __
  / __ \____  ___  ____ / ___/___  ____ ___________/ /_     / __ )___  ____  _____/ /_  ____ ___  ____ ______/ /__
 / / / / __ \/ _ \/ __ \\__ \/ _ \/ __ `/ ___/ ___/ __ \   / __  / _ \/ __ \/ ___/ __ \/ __ `__ \/ __ `/ ___/ //_/
/ /_/ / /_/ /  __/ / / /__/ /  __/ /_/ / /  / /__/ / / /  / /_/ /  __/ / / / /__/ / / / / / / / / /_/ / /  / ,<
\____/ .___/\___/_/ /_/____/\___/\__,_/_/   \___/_/ /_/  /_____/\___/_/ /_/\___/_/ /_/_/ /_/ /_/\__,_/_/  /_/|_|
    /_/
Recent test-executions:

Recent test_executions:

TestExecution ID                      TestExecution Timestamp    Workload    Workload Parameters    TestProcedure        ProvisionConfigInstance    User Tags    workload Revision    Provision Config Revision
------------------------------------  -------------------------  ----------  ---------------------  -------------------  -------------------------  -----------  -------------------  ---------------------------
729291a0-ee87-44e5-9b75-cc6d50c89702  20230524T181718Z           geonames                           append-no-conflicts  4gheap                                  30260cf
f91c33d0-ec93-48e1-975e-37476a5c9fe5  20230524T170134Z           geonames                           append-no-conflicts  4gheap                                  30260cf
d942b7f9-6506-451d-9dcf-ef502ab3e574  20230524T144827Z           geonames                           append-no-conflicts  4gheap                                  30260cf
a33845cc-c2e5-4488-a2db-b0670741ff9b  20230523T213145Z           geonames                           append-no-conflicts  

```

然后使用 `compare` 调用 `--baseline` 测试和 `--contender` 测试进行比较。

```
opensearch-benchmark compare --baseline=417ed42-6671-9i79-11a1-e367636068ce --contender=beb154e4-0a05-4f45-ad9f-e34f9a9e51f7
```

你应该收到以下响应，比较两个测试的最终基准测试指标：

```
   ____                  _____                      __       ____                  __                         __
  / __ \____  ___  ____ / ___/___  ____ ___________/ /_     / __ )___  ____  _____/ /_  ____ ___  ____ ______/ /__
 / / / / __ \/ _ \/ __ \\__ \/ _ \/ __ `/ ___/ ___/ __ \   / __  / _ \/ __ \/ ___/ __ \/ __ `__ \/ __ `/ ___/ //_/
/ /_/ / /_/ /  __/ / / /__/ /  __/ /_/ / /  / /__/ / / /  / /_/ /  __/ / / / /__/ / / / / / / / / /_/ / /  / ,<
\____/ .___/\___/_/ /_/____/\___/\__,_/_/   \___/_/ /_/  /_____/\___/_/ /_/\___/_/ /_/_/ /_/ /_/\__,_/_/  /_/|_|
    /_/

Comparing baseline
  TestExecution ID: 729291a0-ee87-44e5-9b75-cc6d50c89702
  TestExecution timestamp: 2023-05-24 18:17:18 

with contender
  TestExecution ID: a33845cc-c2e5-4488-a2db-b0670741ff9b
  TestExecution timestamp: 2023-05-23 21:31:45


------------------------------------------------------
    _______             __   _____
   / ____(_)___  ____ _/ /  / ___/_________  ________
  / /_  / / __ \/ __ `/ /   \__ \/ ___/ __ \/ ___/ _ \
 / __/ / / / / / /_/ / /   ___/ / /__/ /_/ / /  /  __/
/_/   /_/_/ /_/\__,_/_/   /____/\___/\____/_/   \___/
------------------------------------------------------
                                              Metric    Baseline    Contender               Diff
----------------------------------------------------  ----------  -----------  -----------------
                    Min Indexing Throughput [docs/s]       19501        19118  -383.00000
                 Median Indexing Throughput [docs/s]       20232      19927.5  -304.45833
                    Max Indexing Throughput [docs/s]       21172        20849  -323.00000
                           Total indexing time [min]     55.7989       56.335    +0.53603
                              Total merge time [min]     12.9766      13.3115    +0.33495
                            Total refresh time [min]     5.20067      5.20097    +0.00030
                              Total flush time [min]   0.0648667    0.0681833    +0.00332
                     Total merge throttle time [min]    0.796417     0.879267    +0.08285
           Query latency term (50.0 percentile) [ms]     2.10049      2.15421    +0.05372
           Query latency term (90.0 percentile) [ms]     2.77537      2.84168    +0.06630
          Query latency term (100.0 percentile) [ms]     4.52081      5.15368    +0.63287
    Query latency country_agg (50.0 percentile) [ms]     112.049      110.385    -1.66392
    Query latency country_agg (90.0 percentile) [ms]     128.426      124.005    -4.42138
   Query latency country_agg (100.0 percentile) [ms]     155.989      133.797   -22.19185
         Query latency scroll (50.0 percentile) [ms]     16.1226      14.4974    -1.62519
         Query latency scroll (90.0 percentile) [ms]     17.2383      15.4079    -1.83043
        Query latency scroll (100.0 percentile) [ms]     18.8419      18.4241    -0.41784
...
```

## 选项

你可以使用以下选项自定义测试比较的结果：

- `--baseline`：用于比较竞争者 TestExecution 的基线 TestExecution ID。
- `--contender`：要与基线进行比较的竞争者 TestExecution ID。
- `--results-format`：定义命令行结果的输出格式，`markdown` 或 `csv`。默认为 `markdown`。
- `--results-number-align`：定义 `compare` 命令输出结果时的列数字对齐方式。默认为 `right`。
- `--results-file`：当提供文件路径时，将比较结果写入路径中指定的文件。
- `--show-in-results`：确定是否在结果文件中包含比较。
