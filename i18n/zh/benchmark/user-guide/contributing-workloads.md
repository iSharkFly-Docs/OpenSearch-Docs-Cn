---
layout: default
title: 分享自定义工作负载
nav_order: 11
parent: 用户指南
---

# 分享自定义工作负载

你可以通过将自定义工作负载上传到 GitHub 上的[工作负载仓库](https://github.com/opensearch-project/opensearch-benchmark-workloads/)与其他 OpenSearch 用户分享。

确保工作负载数据集中包含的任何数据不包含专有数据或个人身份信息（PII）。

要分享自定义工作负载，请按照以下步骤操作。

## 创建 README.md

提供详细的 `README.MD` 文件，包括以下内容：

- 工作负载的用途。在创建工作负载描述时，请考虑其具体用途以及该用例与[工作负载仓库](https://github.com/opensearch-project/opensearch-benchmark-workloads/)中其他工作负载的不同之处。
- 数据集中的示例文档，帮助用户了解数据的结构。
- 可用于自定义工作负载的工作负载参数。
- 工作负载中包含的默认测试过程列表以及工作负载可以运行的其他测试过程。
- 测试运行后工作负载产生的输出示例。
- 开源许可证副本，授予用户和 OpenSearch Benchmark 使用数据集的权限。

有关工作负载 README 文件的示例，请访问 `http_logs` [README](https://github.com/opensearch-project/opensearch-benchmark-workloads/blob/main/http_logs/README.md)。

## 验证工作负载的结构

工作负载必须包含以下文件：

- `workload.json`
- `index.json`
- `files.txt`
- `test_procedures/default.json`
- `operations/default.json`

两个 `default.json` 文件名都可以自定义为描述性名称。工作负载可以包含可选的 `workload.py` 文件以添加更多动态功能。有关文件内容的更多信息，请访问[工作负载解析]({{site.url}}{{site.baseurl}}/benchmark/user-guide/understanding-workloads/anatomy-of-a-workload/)。

## 测试工作负载

所有贡献给 OpenSearch Benchmark 的工作负载必须满足以下测试要求：

- 所有运行以探索和产生工作负载示例的测试必须针对 OpenSearch 集群。
- 工作负载必须通过所有集成测试。按照以下步骤确保工作负载通过集成测试：
   1. 将工作负载添加到你 fork 的[工作负载仓库](https://github.com/opensearch-project/opensearch-benchmark-workloads/)副本中。确保你已经 fork 了 `opensearch-benchmark-workloads` 仓库和 [OpenSearch Benchmark](https://github.com/opensearch-project/opensearch-benchmark) 仓库。
   3. 在你 fork 的 OpenSearch Benchmark 仓库中，更新 `/osbenchmark/it/resources` 目录中的 `benchmark-os-it.ini` 和 `benchmark-in-memory.ini` 文件，使其指向包含你工作负载的 fork 工作负载仓库。
   4. 修改 `.ini` 文件后，将更改提交到用于测试的分支。
   6. 通过选择提交更改的分支，使用 GitHub actions 运行集成测试。验证测试是否按预期运行。
   7. 如果集成测试按预期运行，请转到你 fork 的工作负载仓库，将工作负载更改合并到分支 `1` 和 `2`。这样你的工作负载就可以出现在两个主要版本的 OpenSearch Benchmark 中。

## 创建 PR

测试工作负载后，从你的 fork 向 `opensearch-project` [工作负载仓库](https://github.com/opensearch-project/opensearch-benchmark-workloads/)创建拉取请求（PR）。在 PR 描述中添加示例输出和摘要结果。OpenSearch Benchmark 维护者将审查 PR。

PR 获得批准后，你必须分享数据集的数据语料库。然后 OpenSearch Benchmark 团队可以将数据集添加到共享的 S3 存储桶中。如果你的数据语料库存储在 S3 存储桶中，可以使用 [AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/create-s3-location.html) 分享数据语料库。否则，你必须通知维护者数据语料库的位置。
