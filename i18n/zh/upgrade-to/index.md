---
title: 关于迁移过程
---

# 关于迁移过程

从 Elasticsearch OSS 迁移到 OpenSearch 的过程，取决于你当前使用的 Elasticsearch OSS 版本、安装类型、对停机时间的容忍度以及对成本的敏感程度。我们无法提供涵盖所有情况的具体步骤，因此这里给出该过程的一般性指导。

共有三种方式：

- 使用快照将 [Elasticsearch OSS 数据迁移](/upgrade-to/snapshot-migrate)到新的 OpenSearch 集群。此方法可能会产生停机时间。
- 在现有节点上执行[重启升级或滚动升级](/upgrade-to/upgrade-to)。重启升级会升级整个集群并重新启动它，而滚动升级则需要逐个升级并重启集群中的节点。
- 用新的 OpenSearch 节点替换现有的 Elasticsearch OSS 节点。在升级 [Docker 集群](/upgrade-to/docker-upgrade-to)时，最常用的是节点替换方式。

无论采用哪种方式，为了防止数据丢失，我们都建议你在任何迁移之前为所有索引创建[快照](/tuning-your-cluster/availability-and-recovery/snapshots/snapshot-restore)。

如果你现有的客户端包含版本检查（例如较新版本的 Logstash OSS 和 Filebeat OSS），请在升级前[检查兼容性](/tools/#compatibility-matrices)。

有关 OpenSearch 迁移工具的更多信息，请参阅 [OpenSearch 升级、迁移和比较工具](/tools/#opensearch-upgrade-migration-and-comparison-tools)。

## 从 Open Distro 升级

有关从 Open Distro 升级到 OpenSearch 的步骤，请参阅博客文章 [How To: Upgrade from Open Distro to OpenSearch](https://opensearch.org/blog/technical-posts/2021/07/how-to-upgrade-from-opendistro-to-opensearch/)。
