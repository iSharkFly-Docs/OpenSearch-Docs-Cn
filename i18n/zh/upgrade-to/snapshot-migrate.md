---
title: 使用快照迁移数据
---

# 使用快照迁移数据

一种常用的方法是：为 Elasticsearch OSS 6.x 或 7.x 的索引创建[快照](/tuning-your-cluster/availability-and-recovery/snapshots/snapshot-restore)，[创建一个 OpenSearch 集群](/install-and-configure/install-opensearch/)，在新集群上恢复该快照，然后将客户端指向新的主机。

快照方式可能意味着需要并行运行两个集群，但它让你能够在修改 Elasticsearch OSS 集群之前，先验证 OpenSearch 集群的运行是否满足你的需求。
