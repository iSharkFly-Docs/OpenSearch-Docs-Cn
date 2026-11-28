---
layout: default
title: ISM 错误预防
nav_order: 90
has_children: true
has_toc: false
redirect_from:
  - /im-plugin/ism/error-prevention/
  - /im-plugin/ism/error-prevention/index/
---

# ISM 错误预防

错误预防在执行索引状态管理 (ISM) 操作之前验证它们，以防止操作失败。它还在 [Index Explain API]({{site.url}}{{site.baseurl}}/im-plugin/ism/api/#explain-index) 的响应中输出来自操作验证结果的附加信息。每个操作的验证规则和故障排除都在以下部分列出。

---

#### 目录
1. TOC
{:toc}


---

## rollover 

在以下任何条件下，ISM 不会对索引执行 `rollover` 操作：

- [索引不是写入索引]({{site.url}}{{site.baseurl}}/im-plugin/ism/error-prevention/resolutions/#the-index-is-not-the-write-index)。
- [索引没有别名]({{site.url}}{{site.baseurl}}/im-plugin/ism/error-prevention/resolutions/#the-index-does-not-have-an-alias)。
- [滚动策略没有包含 rollover_alias 索引设置]({{site.url}}{{site.baseurl}}/im-plugin/ism/error-prevention/resolutions/#the-rollover-policy-misses-rollover_alias-index-setting)。
- [发生了跳过滚动操作]({{site.url}}{{site.baseurl}}/im-plugin/ism/error-prevention/resolutions/#skipping-rollover-action-is-true)。
- [索引已经使用该别名成功滚动]({{site.url}}{{site.baseurl}}/im-plugin/ism/error-prevention/resolutions/#this-index-has-already-been-rolled-over-successfully)。

## delete 

在以下任何条件下，ISM 不会对索引执行 `delete` 操作：

- 索引不存在。
- 索引名称无效。
- 索引是数据流的写入索引。

## force_merge

如果索引的数据集太大并超过阈值，ISM 不会对索引执行 `force_merge` 操作。

## replica_count

在以下任何条件下，ISM 不会对索引执行 `replica_count` 操作：

- 数据量超过阈值。
- 分片数量超过最大值。

## open

在以下任何条件下，ISM 不会对索引执行 `open` 操作：

- 索引被阻止。
- 分片数量超过最大值。

## read_only

在以下任何条件下，ISM 不会对索引执行 `read_only` 操作：

- 索引被阻止。
- 数据量超过阈值。

## read_write 

如果索引被阻止，ISM 不会对索引执行 `read_write` 操作。


## close

在以下任何条件下，ISM 不会对索引执行 `close` 操作：

- 索引不存在。
- 索引名称无效。

## index_priority

如果索引没有 `read-only-allow-delete` 权限，ISM 不会对索引执行 `index_priority` 操作。

## snapshot

在以下任何条件下，ISM 不会对索引执行 `snapshot` 操作：

- 索引不存在。
- 索引名称无效。

## transition 

在以下任何条件下，ISM 不会对索引执行 `transition` 操作：

- 索引不存在。
- 索引名称无效。
