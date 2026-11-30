---
layout: default
title: 版本历史
nav_order: 105
---

# OpenSearch Benchmark 版本历史

本页详细介绍了 OpenSearch Benchmark 各版本的高级变更。

## OpenSearch Benchmark 2.0 中更新的术语

OpenSearch Benchmark 2.0 引入了更新的术语,以增强用户体验并提供更直观的基准测试工作流程。

1.X 术语 | 2.X 术语 |
:--- | :--- |
execute-test, test-execution-id, TestExecution | run, test-run, TestRun |
results_publishing, results_publisher | reporting, publisher |
provision-configs, provision-config-instances | cluster-configs, cluster-config-instances
load-worker-coordinator-hosts | worker-ips |

## 版本历史

OpenSearch Benchmark 版本 | 发布要点 | 发布日期
:--- | :--- | :---
[2.0.0](https://github.com/opensearch-project/opensearch-build/blob/main/release-notes/opensearch-release-notes-3.1.0.md) | 引入新机制以增强用户体验和直观的基准测试工作流程。添加新功能,如合成数据生成、数据流式传输和可视化。 | 2025年8月21日
[1.15.0](https://github.com/opensearch-project/opensearch-benchmark/releases/tag/1.15.0) | 使用户能够使用基于会话的身份验证,该身份验证可自动处理临时凭证生成和刷新,从而无需手动导出 AWS 凭证。向 compare 命令添加百分比差异。解决 execute-test 的错误 | 2025年8月7日
