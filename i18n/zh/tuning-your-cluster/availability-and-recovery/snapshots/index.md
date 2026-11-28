---
layout: default
title: 快照
nav_order: 5
has_children: true
parent: 可用性和恢复
redirect_from: 
  - /opensearch/snapshots/
  - /opensearch/snapshots/index/
has_toc: false
---

# 快照

快照是集群索引和状态的备份。状态包括集群设置、节点信息、索引元数据（映射、设置或模板）和分片分配。

快照有两个主要用途：

- **从故障中恢复**

  例如，如果集群健康状态变为红色，你可能会从快照恢复红色索引。

- **从一个集群迁移到另一个集群**

  例如，如果你从概念验证集群迁移到生产集群，你可能会获取前者的快照并在后者上恢复它。


你可以使用[快照 API]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-restore/) 获取和恢复快照。

如果你需要自动创建快照，可以使用[快照管理]({{site.url}}{{site.baseurl}}/opensearch/snapshots/snapshot-management/)功能。
