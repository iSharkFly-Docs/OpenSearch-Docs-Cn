---
layout: default
title: 缓存设置
parent: 配置 OpenSearch
nav_order: 70
---

# 缓存设置

OpenSearch 提供各种缓存设置以优化内存使用和性能。这些设置控制 OpenSearch 如何管理缓存的数据结构和缓存操作的内存分配。

要了解如何应用这些设置，请参阅[配置 OpenSearch]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/index/)。

## 缓存回收器设置

缓存回收器管理内存页的重用以减少垃圾收集开销。OpenSearch 支持以下缓存回收器设置：

- `cache.recycler.page.limit.heap`（静态，字节大小）：页缓存回收器堆使用的内存大小限制。默认值为堆的 `10%`。

- `cache.recycler.page.weight.bytes`（静态，双精度）：缓存回收器中字节页回收的权重因子。默认值为 `1.0`。最小值为 `0.0`。

- `cache.recycler.page.weight.ints`（静态，双精度）：缓存回收器中整数页回收的权重因子。默认值为 `1.0`。最小值为 `0.0`。

- `cache.recycler.page.weight.longs`（静态，双精度）：缓存回收器中长整型页回收的权重因子。默认值为 `1.0`。最小值为 `0.0`。

- `cache.recycler.page.weight.objects`（静态，双精度）：缓存回收器中对象页回收的权重因子。对象页不太有用，因此默认给予较低的权重。默认值为 `0.1`。最小值为 `0.0`。
