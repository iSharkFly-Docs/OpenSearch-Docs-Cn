---
layout: default
title: 共享自定义工作负载
parent: 创建自定义工作负载
nav_order: 20
redirect_from:
  - /benchmark/user-guide/contributing-workloads/
  - /benchmark/user-guide/working-with-workloads/contributing-workloads/
---

# 共享自定义工作负载

您可以通过将自定义工作负载上传到 GitHub 上的[工作负载仓库](https://github.com/opensearch-project/opensearch-benchmark-workloads/)来与其他 OpenSearch 用户共享。

确保工作负载数据集中包含的任何数据不包含专有数据或个人身份信息 (PII)。

要共享自定义工作负载，请按照以下步骤操作。

## 创建 README.md

提供详细的 `README.MD` 文件，其中包括以下内容:

- 工作负载的用途。在为工作负载创建描述时，请考虑其具体用途以及该用例与[工作负载仓库](https://github.com/opensearch-project/opensearch-benchmark-workloads/)中其他用例的区别。
- 来自数据集的示例文档，帮助用户了解数据结构。
- 可用于自定义工作负载的工作负载参数。
- 工作负载中包含的默认测试程序列表以及工作负载可以运行的其他测试程序。
- 测试运行后工作负载产生的输出示例。
- 开源许可证副本，该许可证授予用户和 OpenSearch Benchmark 使用数据集的权限。

有关示例工作负载 `README` 文件，请转到 `http_logs` [`README`](https://github.com/opensearch-project/opensearch-benchmark-workloads/blob/main/http_logs/README.md)。

## 验证工作负载的结构

工作负载必须包含以下文件:

- `workload.json`
- `index.json`
- `files.txt`
- `test_procedures/default.json`
- `operations/default.json`

两个 `default.json` 文件名都可以自定义为具有描述性的名称。工作负载可以包含可选的 `workload.py` 文件以添加更多动态功能。有关文件内容的更多信息，请转到[工作负载剖析]({{site.url}}{{site.baseurl}}/benchmark/anatomy-of-a-workload/)。

## 测试工作负载

贡献给 OpenSearch Benchmark 的所有工作负载必须满足以下测试要求:

- 运行以探索和生成工作负载示例的所有测试都必须针对 OpenSearch 集群。
- 工作负载必须通过所有集成测试。按照以下步骤确保工作负载通过集成测试:
   1. 将工作负载添加到[工作负载仓库](https://github.com/opensearch-project/opensearch-benchmark-workloads/)的分支副本中。确保您已经分支了 `opensearch-benchmark-workloads` 仓库和 [OpenSeach Benchmark](https://github.com/opensearch-project/opensearch-benchmark) 仓库。
   3. 在您分支的 OpenSearch Benchmark 仓库中，更新 `/osbenchmark/it/resources` 目录中的 `benchmark-os-it.ini` 和 `benchmark-in-memory.ini` 文件，使其指向包含您的工作负载的分支工作负载仓库。
   4. 修改 `.ini` 文件后，将更改提交到分支以进行测试。
   6. 通过选择您提交更改的分支，使用 GitHub actions 运行集成测试。验证测试是否按预期运行。
   7. 如果集成测试按预期运行，请转到分支的工作负载仓库，并将工作负载更改合并到分支 `1` 和 `2`。这允许您的工作负载出现在 OpenSearch Benchmark 的两个主要版本中。

## 创建 PR

测试工作负载后，从您的分支创建一个拉取请求 (PR) 到 `opensearch-project` [工作负载仓库](https://github.com/opensearch-project/opensearch-benchmark-workloads/)。将示例输出和摘要结果添加到 PR 描述中。OpenSearch Benchmark 维护者将审查 PR。

PR 获得批准后，您必须共享数据集的数据语料库。然后，OpenSearch Benchmark 团队可以将数据集添加到共享的 S3 存储桶中。如果您的数据语料库存储在 S3 存储桶中，则可以使用 [AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/create-s3-location.html) 共享数据语料库。否则，您必须告知维护者数据语料库的位置。
