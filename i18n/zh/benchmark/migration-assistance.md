---
layout: default
title: 迁移协助
nav_order: 110
---

# 从 1.X 迁移到 2.X

对于已经拥有与 OpenSearch Benchmark 集成的系统的用户，我们建议执行以下步骤以平滑过渡到 OpenSearch Benchmark 2.0。

## 更新 Benchmark.ini
OpenSearch Benchmark 依赖于 `benchmark.ini`，默认情况下可以在 `~/.benchmark` 目录中找到。此配置文件提供与指标报告位置、工作负载获取方式等相关的配置。OpenSearch Benchmark 2.0 将 `[results_publishing]` 重命名为 `[reporting]`。

配置文件应如下所示：
```ini
[reporting]
datastore.type = in-memory
datastore.host = <host-url>
datastore.port = <host-port>
datastore.secure = False
datastore.ssl.verification_mode = <ssl-verification-details>
datastore.user = <username>
datastore.password = <password>
...
```

有关如何配置 OpenSearch Benchmark 的信息，请参阅[配置 OpenSearch Benchmark]({{site.url}}{{site.baseurl}}/benchmark/configuring-benchmark/)。

## 更新外部指标数据存储

许多用户使用外部指标数据存储来存储先前测试运行的结果和指标。

OpenSearch Benchmark `1.X` 将测试详细信息存储在具有 `benchmark-test-executions-*` 索引模式的索引中。但是，在 `2.X` 中，它将它们存储在具有 `benchmark-test-runs-*` 索引模式的索引中。我们建议在您的指标数据存储中添加这个新的索引模式，并更新可能仍在使用旧索引模式的仪表板。

旧索引模式 | 新索引模式 |
:--- | :--- |
benchmark-test-executions-* | benchmark-test-runs-* |

## 更新脚本

一些用户使用自定义脚本包装 OpenSearch Benchmark 以运行夜间性能测试。这些脚本可能依赖于在 `2.X` 中已弃用的一些术语。

**查看以下术语并相应地调整您的脚本。**

1.X 术语 | 2.X 术语 |
:--- | :--- |
execute-test, test-execution-id, TestExecution | run, test-run, TestRun |
results_publishing, results_publisher | reporting, publisher |
provision-configs, provision-config-instances | cluster-configs, cluster-config-instances
load-worker-coordinator-hosts | worker-ips |

如果您在将 OpenSearch Benchmark 从 `1.X` 迁移到 `2.X` 时遇到任何问题，请通过以下任何方式联系 OpenSearch Benchmark 维护人员：
- [在 OpenSearch Benchmark Slack 频道中发布问题](https://opensearch.slack.com/archives/C082PLA3VPW)。
- [参加社区会议、办公时间和问题分类](https://www.meetup.com/opensearch/events/309982456/?eventOrigin=group_upcoming_events)。
- [在 OpenSearch Benchmark GitHub 存储库中创建问题](https://github.com/opensearch-project/opensearch-benchmark/issues)。
