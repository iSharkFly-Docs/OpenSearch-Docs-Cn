---
title: 基于拉取的摄取管理
---

# 基于拉取的摄取管理
<Badge type="tip" text="引入版本 3.0" />

基于拉取的摄取管理 API 控制索引如何从其[基于拉取的摄取](/im-plugin/pull-based-ingestion/)源消费数据。您可以停止和重启摄取，重置分片读取的位置，并检查每个分片轮询器的状态。

## 可用 API

OpenSearch 支持以下基于拉取的摄取管理 API。

| API | 描述 |
| :--- | :--- |
| [暂停摄取](/api-reference/index-apis/pause-ingestion) | 停止从源消费一个或多个索引中所有分片的数据。 |
| [恢复摄取](/api-reference/index-apis/resume-ingestion) | 重启消费数据，可选择从特定偏移量或时间戳开始。 |
| [获取摄取状态](/api-reference/index-apis/get-ingestion-state) | 返回一个或多个索引中每个分片的当前摄取状态。 |
