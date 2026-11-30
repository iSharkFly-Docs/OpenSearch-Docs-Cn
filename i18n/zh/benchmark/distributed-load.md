---
layout: default
title: 运行分布式负载
nav_order: 32
redirect_from:
  - /benchmark/user-guide/optimizing-benchmarks/distributed-load/
  - /benchmark/user-guide/distributed-load/
---

# 运行分布式负载

OpenSearch Benchmark 负载始终在启动基准测试的同一台机器上运行。但是，您可以使用多个负载驱动程序来生成额外的基准测试负载，特别是对于跨多台机器的大型集群。本教程描述如何在单个集群中跨多台机器分布基准测试负载。

## 系统架构

以下教程使用三节点架构；每个节点在 [Amazon Elastic Compute Cloud (Amazon EC2)](https://docs.aws.amazon.com/ec2/?nc2=h_ql_doc_ec2) 中生成:

- **节点 1**: 节点 1 充当_协调节点_，启用其他两个节点之间的分布和通信。
- **节点 2** 和 **节点 3**: 集群中的其余节点用于生成基准测试的负载。

必须在所有节点上安装 OpenSearch Benchmark。有关安装说明，请参阅[安装 OpenSearch Benchmark]({{site.url}}{{site.baseurl}}/benchmark/user-guide/installing-benchmark/)。

记下每个节点的 IP 地址。本教程使用以下 IP 地址:

- **节点 1 -- 协调节点**: 192.0.1.0
- **节点 2 -- 工作节点**: 198.52.100.0
- **节点 3 -- 工作节点**: 198.53.100.0

## 步骤 1: 启用节点通信

确保为每个节点启用通信。在 AWS 管理控制台中:

1. 转到节点的 EC2 主机。
2. 选择**安全性**，然后选择与节点关联的安全组。
3. 使用**添加入站规则**根据集群的端口范围和流量类型向节点开放流量。

## 步骤 2: 在每个节点上运行守护进程

在每个节点上启动 OpenSearch Benchmark，使用 `--node-ip` 在节点本身上初始化 OpenSearch Benchmark，然后使用 `--coordinator-ip` 将每个节点连接到协调节点。

对于**节点 1**，以下命令将节点标识为协调节点:

```
opensearch-benchmarkd start --node-ip=192.0.1.0 --coordinator-ip=192.0.1.0
```

以下命令使**节点 2** 和**节点 3** 能够侦听协调节点的负载生成指令。

**节点 2**

```
opensearch-benchmarkd start --node-ip=198.52.100.0 --coordinator-ip=192.0.1.0
```

**节点 3**

```
opensearch-benchmarkd start --node-ip=198.53.100.0 --coordinator-ip=192.0.1.0
```

在所有三个节点上运行 OpenSearch Benchmark 并将工作节点设置为侦听协调节点后，您现在可以运行基准测试。

## 步骤 3: 运行基准测试

在**节点 1** 上，运行基准测试，将 `worker-ips` 设置为工作节点的 IP 地址，如以下示例所示:

```
opensearch-benchmark run --pipeline=benchmark-only --workload=eventdata --worker-ips=198.52.100.0,198.53.100.0 --target-hosts=<DOMAIN_ENDPOINT> --client-options=<STANDARD_CLIENT_OPTIONS> --kill-running-processes
```

测试完成后，测试生成的日志将显示在工作节点上。
