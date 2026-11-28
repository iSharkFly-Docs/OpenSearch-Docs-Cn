---
layout: default
title: list
nav_order: 80
parent: 命令参考
grand_parent: OpenSearch Benchmark 参考
redirect_from: /benchmark/commands/list/
---

<!-- vale off -->
# list
<!-- vale on -->

`list` 命令列出 OpenSearch Benchmark 使用的以下元素：

- `telemetry`：遥测设备
- `workloads`：工作负载
- `pipelines`：管道
- `test_executions`：工作负载的单次运行
- `provision_config_instances`：已配置的配置实例
- `opensearch-plugins`：OpenSearch 插件


## 用法

以下示例列出任何工作负载测试运行以及每个测试的详细信息：

```
`opensearch-benchmark list test_executions
```

OpenSearch Benchmark 返回有关每个测试的信息。

```
benchmark list test_executions

   ____                  _____                      __       ____                  __                         __
  / __ \____  ___  ____ / ___/___  ____ ___________/ /_     / __ )___  ____  _____/ /_  ____ ___  ____ ______/ /__
 / / / / __ \/ _ \/ __ \\__ \/ _ \/ __ `/ ___/ ___/ __ \   / __  / _ \/ __ \/ ___/ __ \/ __ `__ \/ __ `/ ___/ //_/
/ /_/ / /_/ /  __/ / / /__/ /  __/ /_/ / /  / /__/ / / /  / /_/ /  __/ / / / /__/ / / / / / / / / /_/ / /  / ,<
\____/ .___/\___/_/ /_/____/\___/\__,_/_/   \___/_/ /_/  /_____/\___/_/ /_/\___/_/ /_/_/ /_/ /_/\__,_/_/  /_/|_|
    /_/


Recent test_executions:

TestExecution ID                      TestExecution Timestamp    Workload    Workload Parameters    TestProcedure        ProvisionConfigInstance    User Tags    workload Revision    Provision Config Revision
------------------------------------  -------------------------  ----------  ---------------------  -------------------  -------------------------  -----------  -------------------  ---------------------------
729291a0-ee87-44e5-9b75-cc6d50c89702  20230524T181718Z           geonames                           append-no-conflicts  4gheap                                  30260cf
f91c33d0-ec93-48e1-975e-37476a5c9fe5  20230524T170134Z           geonames                           append-no-conflicts  4gheap                                  30260cf
d942b7f9-6506-451d-9dcf-ef502ab3e574  20230524T144827Z           geonames                           append-no-conflicts  4gheap                                  30260cf
...

-------------------------------
[INFO] SUCCESS (took 0 seconds)
-------------------------------
```

## 选项

你可以使用以下选项配合 `test` 命令：

- `--limit`：限制最近测试运行的搜索结果数量。默认为 `10`。
- `--workload-repository`：定义 OpenSearch Benchmark 加载工作负载的仓库。
- `--workload-path`：定义下载的或自定义工作负载的路径。
- `--workload-revision`：定义 OpenSearch Benchmark 应该使用的工作负载源代码树中的特定修订版。
