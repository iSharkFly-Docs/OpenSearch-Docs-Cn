---
layout: default
title: OpenSearch CLI
nav_order: 70
has_children: false
redirect_from:
  - /clients/cli/
---

# OpenSearch CLI

OpenSearch CLI 命令行界面（opensearch-cli）让你可以从命令行管理 OpenSearch 集群并自动化任务。

目前，opensearch-cli 支持[异常检测]({{site.url}}{{site.baseurl}}/monitoring-plugins/ad/)和 [k-NN]({{site.url}}{{site.baseurl}}/search-plugins/knn/) 插件，以及任意 REST API 路径。除此之外，你可以使用 opensearch-cli 创建和删除检测器、启动和停止检测器，以及检查 k-NN 统计信息。

配置文件让你可以轻松访问不同的集群或使用不同的凭据签署请求。opensearch-cli 支持未认证请求、HTTP 基本签名和 Amazon Web Services 的 IAM 签名。

此示例将检测器（`ecommerce-count-quantity`）从预发布集群移动到生产集群：

```bash
opensearch-cli ad get ecommerce-count-quantity --profile staging > ecommerce-count-quantity.json
opensearch-cli ad create ecommerce-count-quantity.json --profile production
opensearch-cli ad start ecommerce-count-quantity.json --profile production
opensearch-cli ad stop ecommerce-count-quantity --profile staging
opensearch-cli ad delete ecommerce-count-quantity --profile staging
```


## 安装

1. [下载](https://opensearch.org/downloads.html){:target='\_blank'}并解压适合你计算机的安装包。

1. 使 `opensearch-cli` 文件可执行：

   ```bash
   chmod +x ./opensearch-cli
   ```

1. 将命令添加到你的路径：

   ```bash
   export PATH=$PATH:$(pwd)
   ```

1. 确认 CLI 正常工作：

   ```bash
   opensearch-cli --version
   ```


## 配置文件

配置文件让你可以轻松在不同的集群和用户凭据之间切换。要开始，使用 `--auth-type`、`--endpoint` 和 `--name` 选项运行 `opensearch-cli profile create`：

```bash
opensearch-cli profile create --auth-type basic --endpoint https://localhost:9200 --name docker-local
```

或者，将配置文件保存到 `~/.opensearch-cli/config.yaml`：

```yaml
profiles:
    - name: docker-local
      endpoint: https://localhost:9200
      user: admin
      password: foobar
    - name: aws
      endpoint: https://some-cluster.us-east-1.es.amazonaws.com
      aws_iam:
        profile: ""
        service: es
```


## 用法

opensearch-cli 命令使用以下语法：

```bash
opensearch-cli <command> <subcommand> <flags>
```

例如，以下命令检索有关检测器的信息：

```bash
opensearch-cli ad get my-detector --profile docker-local
```

要向 OpenSearch CAT API 发送请求，请尝试以下命令：

```bash
opensearch-cli curl get --path _cat/plugins --profile aws
```

使用 `-h` 或 `--help` 标志查看所有支持的命令、子命令或特定命令的用法：

```bash
opensearch-cli -h
opensearch-cli ad -h
opensearch-cli ad get -h
```
