---
layout: default
title: download
nav_order: 60
parent: 命令参考
grand_parent: OpenSearch Benchmark 参考
redirect_from: /benchmark/commands/download/
---

<!-- vale off -->
# download
<!-- vale on -->

使用 `download` 命令选择要下载的 OpenSearch 发行版本。

## 用法

以下示例下载 OpenSearch 版本 2.7.0：

```
opensearch-benchmark download --distribution-version=2.7.0 
```

Benchmark 然后返回 OpenSearch 工件的位置：

```
{
  "opensearch": "/Users/.benchmark/benchmarks/distributions/opensearch-2.7.0.tar.gz" 
}
```

## 选项

使用以下选项自定义 OpenSearch Benchmark 如何下载 OpenSearch：

- `--provision-config-repository`：定义 OpenSearch Benchmark 加载 `provision-configs` 和 `provision-config-instances` 的仓库。
- `--provision-config-revision`：定义 OpenSearch Benchmark 应该使用的 `provision-config` 中的特定 Git 修订版。
- `--provision-config-path`：定义要使用的 `--provision-config-instance` 和任何 OpenSearch 插件配置的路径。
- `--distribution-version`：根据版本号下载指定的 OpenSearch 发行版。有关已发布的 OpenSearch 版本列表，请参阅[版本历史](https://opensearch.org/docs/version-history/)。
- `--distribution-repository`：定义应该从中下载 OpenSearch 发行版的仓库。默认为 `release`。
- `--provision-config-instance`：定义要使用的 `--provision-config-instance`。你可以使用命令 `opensearch-benchmark list provision-config-instances` 查看可能的配置实例。
- `--provision-config-instance-params`：逗号分隔的键值对列表，原样注入为 `provision-config-instance` 的变量。
- `--target-os`：应该为其下载 OpenSearch 工件的目标操作系统（OS）。默认为当前操作系统。
- `--target-arch`：应该为其下载工件的 CPU 架构名称。
