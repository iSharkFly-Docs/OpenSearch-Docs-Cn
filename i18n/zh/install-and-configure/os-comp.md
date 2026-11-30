---
layout: default
title: 兼容的操作系统
nav_order: 120
---

# 兼容的操作系统

OpenSearch 和 OpenSearch Dashboards 与使用 [`systemd`](https://en.wikipedia.org/wiki/Systemd) 的 Red Hat Enterprise Linux (RHEL) 和基于 Debian 的 Linux 发行版兼容，如 Amazon Linux 和 Ubuntu 长期支持 (LTS)。虽然 OpenSearch 和 OpenSearch Dashboards 应该可以在大多数 Linux 发行版上运行，但我们只测试其中的一部分。

## 支持的操作系统

下表列出了我们为 OpenSearch 和 OpenSearch Dashboards {{site.opensearch_major_minor_version}} 测试的操作系统版本。要查看为不同 OpenSearch 版本测试的操作系统，请在文档版本选择器中选择该版本。

操作系统 | 版本
:---------- | :-------- 
Rocky Linux | 8
Alma Linux | 8
Amazon Linux | 2023
Ubuntu | 24.04
Windows Server | 2019


## 更改日志

下表列出了对操作系统兼容性所做的更改。

| 日期       | 问题 | PR | 详细信息 |
|:-----------|:-------|:-------|:--------------------------|
| `2026-09-29` | [`opensearch-build` 问题 5227](https://github.com/opensearch-project/opensearch-build/issues/5227) | [PR 12853](https://github.com/opensearch-project/documentation-website/pull/12853) | 移除 [Amazon Linux 2](https://aws.amazon.com/amazon-linux-2/faqs/) |
| `2025-02-06` | [`opensearch-build` 问题 5270](https://github.com/opensearch-project/opensearch-build/issues/5270) | [PR 9165](https://github.com/opensearch-project/documentation-website/pull/9165) | 移除 [Ubuntu 20.04](https://ubuntu.com/blog/ubuntu-20-04-lts-end-of-life-standard-support-is-coming-to-an-end-heres-how-to-prepare) |
| `2024-07-23` | [`opensearch-build` 问题 4379](https://github.com/opensearch-project/opensearch-build/issues/4379) | [PR 7821](https://github.com/opensearch-project/documentation-website/pull/7821) | 移除 [CentOS7](https://blog.centos.org/2023/04/end-dates-are-coming-for-centos-stream-8-and-centos-linux-7/) |
| `2024-03-08` | [`opensearch-build` 问题 4573](https://github.com/opensearch-project/opensearch-build/issues/4573) | [PR 6637](https://github.com/opensearch-project/documentation-website/pull/6637) | 移除 CentOS8，添加 Almalinux8/Rockylinux8，并移除 Ubuntu 16.04/18.04，因为我们目前只在 20.04 上测试 |
| `2023-06-06` | [`documentation-website` 问题 4217](https://github.com/opensearch-project/documentation-website/issues/4217) | [PR 4218](https://github.com/opensearch-project/documentation-website/pull/4218) | 支持矩阵创建 |
