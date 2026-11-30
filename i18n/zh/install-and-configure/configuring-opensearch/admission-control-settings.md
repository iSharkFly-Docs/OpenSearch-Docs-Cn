---
layout: default
title: 准入控制设置
parent: 配置 OpenSearch
nav_order: 130
---

# 准入控制设置

OpenSearch 提供准入控制设置，通过限制不同类型操作的资源使用来帮助防止集群过载。准入控制监控 CPU 和 I/O 使用情况，并可以在资源利用率超过配置的阈值时拒绝请求。

要了解如何应用这些设置，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

## 传输层设置

OpenSearch 支持以下传输层准入控制设置：

- `admission_control.transport.mode`（动态，字符串）：控制传输层的整体准入控制模式。有效值为：
  - `disabled`（默认）：禁用准入控制。
  - `shadow`：准入控制仅在监控模式下运行，收集指标但不拒绝请求。
  - `enforced`：准入控制在超过阈值时主动拒绝请求。

## 基于 CPU 的准入控制设置

基于 CPU 的准入控制监控 CPU 使用情况，并对不同类型的操作应用限制。所有 CPU 限制都指定为百分比（0--100）。

OpenSearch 支持以下动态的基于 CPU 的准入控制设置：

- `admission_control.cluster.admin.cpu_usage.limit`（动态，长整型）：集群管理操作的 CPU 使用阈值。当 CPU 使用率超过此限制时，可能会拒绝集群管理请求以保持集群稳定性。默认值为 `95`。

- `admission_control.search.cpu_usage.limit`（动态，长整型）：搜索操作的 CPU 使用阈值。当 CPU 使用率超过此限制时，可能会拒绝新的搜索请求以防止集群过载。默认值为 `95`。

- `admission_control.indexing.cpu_usage.limit`（动态，长整型）：索引操作的 CPU 使用阈值。当 CPU 使用率超过此限制时，可能会拒绝索引请求以保持集群性能。默认值为 `95`。

- `admission_control.transport.cpu_usage.mode_override`（动态，字符串）：专门针对基于 CPU 的准入控制覆盖全局传输模式。接受与 `admission_control.transport.mode` 相同的值：`disabled`、`shadow` 或 `enforced`。如果未指定，则使用全局传输模式设置。

## 基于 I/O 的准入控制设置

基于 I/O 的准入控制监控磁盘 I/O 使用情况，并对不同类型的操作应用限制。所有 I/O 限制都指定为百分比（0--100）。

OpenSearch 支持以下基于 I/O 的准入控制设置：

- `admission_control.search.io_usage.limit`（动态，长整型）：搜索操作的 I/O 使用阈值。当 I/O 使用率超过此限制时，可能会拒绝搜索请求。默认值为 `95`。

- `admission_control.indexing.io_usage.limit`（动态，长整型）：索引操作的 I/O 使用阈值。当 I/O 使用率超过此限制时，可能会拒绝索引请求。默认值为 `95`。

- `admission_control.cluster_admin.io_usage.limit`（静态，长整型）：集群管理操作的 I/O 使用阈值。这是一个静态设置，需要集群重启才能修改。默认值为 `100`。

- `admission_control.transport.io_usage.mode_override`（动态，字符串）：专门针对基于 I/O 的准入控制覆盖全局传输模式。接受与 `admission_control.transport.mode` 相同的值：`disabled`、`shadow` 或 `enforced`。如果未指定，则使用全局传输模式设置。
