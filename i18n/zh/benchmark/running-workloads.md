---
layout: default
title: 运行工作负载
nav_order: 30
redirect_from:
  - /benchmark/user-guide/running-workloads/
  - /benchmark/user-guide/working-with-workloads/running-workloads/
  - /benchmark/user-guide/working-with-workloads/
---

# 运行工作负载

一旦您完全了解 OpenSearch Benchmark [工作负载]({{site.url}}{{site.baseurl}}/benchmark/anatomy-of-a-workload/)的各个组成部分，您就可以运行您的第一个工作负载。

## 步骤 1：查找工作负载名称

要了解有关 OpenSearch Benchmark 中包含的标准工作负载的更多信息，请使用以下命令：

```
opensearch-benchmark list workloads
```
{% include copy.html %}

将显示 OpenSearch Benchmark 支持的所有工作负载的列表。查看该列表并选择最类似于您的集群用例的工作负载。

## 步骤 2：运行测试

选择工作负载后，您可以使用 `opensearch-benchmark run` 命令调用该工作负载。将 `--target-host` 替换为集群的 `host:port` 对，将 `--client-options` 替换为访问集群所需的任何授权选项。以下示例在本地主机上运行 `nyc_taxis` 工作负载以进行测试。

如果您想在外部集群上运行测试，请参阅[在您自己的集群上运行工作负载](#运行外部集群上的工作负载)。

```bash
opensearch-benchmark run --pipeline=benchmark-only --workload=nyc_taxis --target-host=https://localhost:9200 --client-options=basic_auth_user:admin,basic_auth_password:admin,verify_certs:false
```
{% include copy.html %}


测试结果将显示在 `run` 命令中 `--output-path` 选项设置的目录中。

### 测试模式

如果您想在测试模式下运行测试以确保您的工作负载按预期运行，请在 `run` 命令中添加 `--test-mode` 选项。测试模式仅从提供的每个索引中提取前 1,000 个文档，并对它们运行查询操作。

### 使用 `--workload-params`

您可以通过使用 `--workload-params` 选项传递特定于工作负载的参数来自定义工作负载的行为。此标志接受以逗号分隔的键值对列表，这些键值对会覆盖工作负载的 `workload.json` 文件中定义的默认值。

例如，某些工作负载允许您配置索引的文档数量、用于查询执行的客户端数量或索引名称。这些参数对于根据您的特定用例或基础设施约束定制基准测试至关重要。

要传递工作负载参数，请使用以下语法：

```bash
--workload-params="number_of_documents:100000,index_name:custom-index"
```

将此选项添加到您的 `run` 命令中，如以下示例所示：

```bash
opensearch-benchmark run \
--pipeline=benchmark-only \
--workload=nyc_taxis \
--target-host=https://localhost:9200 \
--client-options=basic_auth_user:admin,basic_auth_password:admin,verify_certs:false \
--workload-params="bulk_size:500,index_name:nyc_custom"
```

可用的工作负载参数可以在 [OpenSearch Benchmark Workloads GitHub 存储库](https://github.com/opensearch-project/opensearch-benchmark-workloads)中每个工作负载的 `README` 中找到。
{: .tip}




## 步骤 3：验证测试

运行 OpenSearch Benchmark 测试后，请采取以下步骤验证它是否正确运行：

1. 记下您计划对其运行基准测试的 OpenSearch 或 OpenSearch Dashboards 索引中的文档数量。
2. 在 OpenSearch Benchmark 返回的结果中，比较您特定工作负载的 `workload.json` 文件，并验证文档计数是否与文档数量匹配。例如，根据 [nyc_taxis](https://github.com/opensearch-project/opensearch-benchmark-workloads/blob/main/nyc_taxis/workload.json#L20) `workload.json` 文件，您应该期望在集群中看到 `165346692` 个文档。

## 预期结果

基准测试完成后，OSB 返回以下响应：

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
|             Min cumulative indexing time across primary shards |                                            |           0 |    min |
|          Median cumulative indexing time across primary shards |                                            |  0.00176667 |    min |
|             Max cumulative indexing time across primary shards |                                            |   0.0140333 |    min |
|            Cumulative indexing throttle time of primary shards |                                            |           0 |    min |
|    Min cumulative indexing throttle time across primary shards |                                            |           0 |    min |
| Median cumulative indexing throttle time across primary shards |                                            |           0 |    min |
|    Max cumulative indexing throttle time across primary shards |                                            |           0 |    min |
|                        Cumulative merge time of primary shards |                                            |   0.0102333 |    min |
|                       Cumulative merge count of primary shards |                                            |           3 |        |
|                Min cumulative merge time across primary shards |                                            |           0 |    min |
|             Median cumulative merge time across primary shards |                                            |           0 |    min |
|                Max cumulative merge time across primary shards |                                            |   0.0102333 |    min |
|               Cumulative merge throttle time of primary shards |                                            |           0 |    min |
|       Min cumulative merge throttle time across primary shards |                                            |           0 |    min |
|    Median cumulative merge throttle time across primary shards |                                            |           0 |    min |
|       Max cumulative merge throttle time across primary shards |                                            |           0 |    min |
|                      Cumulative refresh time of primary shards |                                            |   0.0709333 |    min |
|                     Cumulative refresh count of primary shards |                                            |         118 |        |
|              Min cumulative refresh time across primary shards |                                            |           0 |    min |
|           Median cumulative refresh time across primary shards |                                            |  0.00186667 |    min |
|              Max cumulative refresh time across primary shards |                                            |   0.0511667 |    min |
|                        Cumulative flush time of primary shards |                                            |  0.00963333 |    min |
|                       Cumulative flush count of primary shards |                                            |           4 |        |
|                Min cumulative flush time across primary shards |                                            |           0 |    min |
|             Median cumulative flush time across primary shards |                                            |           0 |    min |
|                Max cumulative flush time across primary shards |                                            |  0.00398333 |    min |
|                                        Total Young Gen GC time |                                            |           0 |      s |
|                                       Total Young Gen GC count |                                            |           0 |        |
|                                          Total Old Gen GC time |                                            |           0 |      s |
|                                         Total Old Gen GC count |                                            |           0 |        |
|                                                     Store size |                                            | 0.000485923 |     GB |
|                                                  Translog size |                                            | 2.01873e-05 |     GB |
|                                         Heap used for segments |                                            |           0 |     MB |
|                                       Heap used for doc values |                                            |           0 |     MB |
|                                            Heap used for terms |                                            |           0 |     MB |
|                                            Heap used for norms |                                            |           0 |     MB |
|                                           Heap used for points |                                            |           0 |     MB |
|                                    Heap used for stored fields |                                            |           0 |     MB |
|                                                  Segment count |                                            |          32 |        |
|                                                 Min Throughput |                                      index |     3008.97 | docs/s |
|                                                Mean Throughput |                                      index |     3008.97 | docs/s |
|                                              Median Throughput |                                      index |     3008.97 | docs/s |
|                                                 Max Throughput |                                      index |     3008.97 | docs/s |
|                                        50th percentile latency |                                      index |     351.059 |     ms |
|                                       100th percentile latency |                                      index |     365.058 |     ms |
|                                   50th percentile service time |                                      index |     351.059 |     ms |
|                                  100th percentile service time |                                      index |     365.058 |     ms |
|                                                     error rate |                                      index |           0 |      % |
|                                                 Min Throughput |                   wait-until-merges-finish |       28.41 |  ops/s |
|                                                Mean Throughput |                   wait-until-merges-finish |       28.41 |  ops/s |
|                                              Median Throughput |                   wait-until-merges-finish |       28.41 |  ops/s |
|                                                 Max Throughput |                   wait-until-merges-finish |       28.41 |  ops/s |
|                                       100th percentile latency |                   wait-until-merges-finish |     34.7088 |     ms |
|                                  100th percentile service time |                   wait-until-merges-finish |     34.7088 |     ms |
|                                                     error rate |                   wait-until-merges-finish |           0 |      % |
|                                                 Min Throughput |     percolator_with_content_president_bush |       36.09 |  ops/s |
|                                                Mean Throughput |     percolator_with_content_president_bush |       36.09 |  ops/s |
|                                              Median Throughput |     percolator_with_content_president_bush |       36.09 |  ops/s |
|                                                 Max Throughput |     percolator_with_content_president_bush |       36.09 |  ops/s |
|                                       100th percentile latency |     percolator_with_content_president_bush |     35.9822 |     ms |
|                                  100th percentile service time |     percolator_with_content_president_bush |     7.93048 |     ms |
|                                                     error rate |     percolator_with_content_president_bush |           0 |      % |

[...]

|                                                 Min Throughput |          percolator_with_content_ignore_me |        16.1 |  ops/s |
|                                                Mean Throughput |          percolator_with_content_ignore_me |        16.1 |  ops/s |
|                                              Median Throughput |          percolator_with_content_ignore_me |        16.1 |  ops/s |
|                                                 Max Throughput |          percolator_with_content_ignore_me |        16.1 |  ops/s |
|                                       100th percentile latency |          percolator_with_content_ignore_me |     131.798 |     ms |
|                                  100th percentile service time |          percolator_with_content_ignore_me |     69.5237 |     ms |
|                                                     error rate |          percolator_with_content_ignore_me |           0 |      % |
|                                                 Min Throughput | percolator_no_score_with_content_ignore_me |       29.37 |  ops/s |
|                                                Mean Throughput | percolator_no_score_with_content_ignore_me |       29.37 |  ops/s |
|                                              Median Throughput | percolator_no_score_with_content_ignore_me |       29.37 |  ops/s |
|                                                 Max Throughput | percolator_no_score_with_content_ignore_me |       29.37 |  ops/s |
|                                       100th percentile latency | percolator_no_score_with_content_ignore_me |     45.5703 |     ms |
|                                  100th percentile service time | percolator_no_score_with_content_ignore_me |      11.316 |     ms |
|                                                     error rate | percolator_no_score_with_content_ignore_me |           0 |      % |



-----------------------------------
[INFO] ✅ SUCCESS (took 18 seconds)
-----------------------------------
```



## 运行外部集群上的工作负载

现在您已经熟悉了在本地集群上运行 OpenSearch Benchmark，您可以在外部集群上运行它，如以下步骤所述：

1. 将 `https://localhost:9200` 替换为您的目标集群端点。这可以是统一资源标识符 (URI)，例如 `https://search.mydomain.com`，或 `HOST:PORT` 规范。
2. 如果集群配置了基本身份验证，请将命令行中的用户名和密码替换为适当的凭据。
3. 如果您没有将 `localhost` 指定为目标集群，请删除 `verify_certs:false` 指令。此指令仅对没有 SSL 证书的集群是必需的。
4. 如果您使用 `HOST:PORT` 规范并计划使用 SSL 或 TLS，请指定 `https://` 或将 `use_ssl:true` 指令添加到 `--client-options` 字符串选项。
5. 删除 `--test-mode` 标志以运行完整的工作负载而不是缩写测试。

您可以复制以下命令模板以在您自己的终端中使用它：

```bash
opensearch-benchmark run --pipeline=benchmark-only --workload=nyc_taxis --target-host=<OpenSearch Cluster Endpoint> --client-options=basic_auth_user:admin,basic_auth_password:admin
```
{% include copy.html %}
