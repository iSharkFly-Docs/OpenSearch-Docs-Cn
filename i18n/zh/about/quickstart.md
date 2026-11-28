---
layout: default
title: 快速入门
nav_order: 3
permalink: /quickstart/
redirect_from: 
  - /opensearch/install/quickstart/
---

# 快速入门

通过使用 [Docker](https://www.docker.com/) 部署容器来开始使用 OpenSearch 和 OpenSearch Dashboards。在继续之前，你需要在本地机器上[安装 Docker](https://docs.docker.com/get-docker/) 和 [Docker Compose](https://github.com/docker/compose)。

本指南中使用的 Docker Compose 命令带有连字符（例如 `docker-compose`）。如果你在机器上安装了 Docker Desktop，它会自动安装捆绑版本的 Docker Compose，那么你应该去掉连字符。例如，将 `docker-compose` 更改为 `docker compose`。
{: .note}

## 启动集群

你需要一个特殊的文件，称为 Compose 文件，Docker Compose 使用它来定义和创建集群中的容器。OpenSearch 项目提供了一个示例 Compose 文件，你可以用它来入门。通过查看官方 [Compose 规范](https://docs.docker.com/compose/compose-file/)了解更多关于使用 Compose 文件的信息。

1. 在机器上运行 OpenSearch 之前，你应该禁用主机上的内存分页和交换性能以提高性能，并增加 OpenSearch 可用的内存映射数量。有关更多信息，请参见[重要系统设置]({{site.url}}{{site.baseurl}}/opensearch/install/important-settings/)。
    ```bash
    # 禁用内存分页和交换。
    sudo swapoff -a

    # 编辑定义主机最大映射计数的 sysctl 配置文件。
    sudo vi /etc/sysctl.conf

    # 将最大映射计数设置为推荐值 262144。
    vm.max_map_count=262144

    # 重新加载内核参数。
    sudo sysctl -p
    ```  
1. 将示例 Compose 文件下载到你的主机。你可以使用 `curl` 和 `wget` 等命令行工具下载文件，也可以使用 Web 浏览器手动从 OpenSearch 项目 documentation-website 仓库复制 [docker-compose.yml](https://github.com/opensearch-project/documentation-website/blob/{{site.opensearch_major_minor_version}}/assets/examples/docker-compose.yml)。
    ```bash
    # 使用 cURL：
    curl -O https://raw.githubusercontent.com/opensearch-project/documentation-website/{{site.opensearch_major_minor_version}}/assets/examples/docker-compose.yml

    # 使用 wget：
    wget https://raw.githubusercontent.com/opensearch-project/documentation-website/{{site.opensearch_major_minor_version}}/assets/examples/docker-compose.yml
    ```
1. 在终端应用程序中，导航到包含刚下载的 `docker-compose.yml` 文件的目录，然后运行以下命令以作为后台进程创建和启动集群。
    ```bash
    docker-compose up -d
    ```
1. 使用 `docker-compose ps` 命令确认容器正在运行。你应该看到类似以下的输出：
    ```bash
    $ docker-compose ps
    NAME                    COMMAND                  SERVICE                 STATUS              PORTS
    opensearch-dashboards   "./opensearch-dashbo…"   opensearch-dashboards   running             0.0.0.0:5601->5601/tcp
    opensearch-node1        "./opensearch-docker…"   opensearch-node1        running             0.0.0.0:9200->9200/tcp, 9300/tcp, 0.0.0.0:9600->9600/tcp, 9650/tcp
    opensearch-node2        "./opensearch-docker…"   opensearch-node2        running             9200/tcp, 9300/tcp, 9600/tcp, 9650/tcp
    ```
1. 查询 OpenSearch REST API 以验证服务正在运行。你应该使用 `-k`（也写作 `--insecure`）来禁用主机名检查，因为默认安全配置使用演示证书。使用 `-u` 传递默认用户名和密码（`admin:<custom-admin-password>`）。
    ```bash
    curl https://localhost:9200 -ku admin:<custom-admin-password>
    ```
    示例响应：
    ```json
    {
        "name" : "opensearch-node1",
        "cluster_name" : "opensearch-cluster",
        "cluster_uuid" : "W0B8gPotTAajhMPbC9D4ww",
        "version" : {
            "distribution" : "opensearch",
            "number" : "2.6.0",
            "build_type" : "tar",
            "build_hash" : "7203a5af21a8a009aece1474446b437a3c674db6",
            "build_date" : "2023-02-24T18:58:37.352296474Z",
            "build_snapshot" : false,
            "lucene_version" : "9.5.0",
            "minimum_wire_compatibility_version" : "7.10.0",
            "minimum_index_compatibility_version" : "7.0.0"
        },
        "tagline" : "The OpenSearch Project: https://opensearch.org/"
    }
    ```
1. 通过在运行 OpenSearch 集群的同一主机上的 Web 浏览器中打开 `http://localhost:5601/` 来探索 OpenSearch Dashboards。默认用户名是 `admin`，默认密码在你的 `docker-compose.yml` 文件中的 `OPENSEARCH_INITIAL_ADMIN_PASSWORD=<custom-admin-password>` 设置中设定。

## 使用示例数据创建索引和字段映射

使用 OpenSearch 项目提供的数据集创建索引并定义字段映射。相同的虚构电子商务数据也用于 OpenSearch Dashboards 中的示例可视化。要了解更多信息，请参见 [OpenSearch Dashboards 入门]({{site.url}}{{site.baseurl}}/dashboards/index/)。

1. 下载 [ecommerce-field_mappings.json](https://github.com/opensearch-project/documentation-website/blob/{{site.opensearch_major_minor_version}}/assets/examples/ecommerce-field_mappings.json)。此文件为你将使用的示例数据定义了[映射]({{site.url}}{{site.baseurl}}/opensearch/mappings/)。
    ```bash
    # 使用 cURL：
    curl -O https://raw.githubusercontent.com/opensearch-project/documentation-website/{{site.opensearch_major_minor_version}}/assets/examples/ecommerce-field_mappings.json

    # 使用 wget：
    wget https://raw.githubusercontent.com/opensearch-project/documentation-website/{{site.opensearch_major_minor_version}}/assets/examples/ecommerce-field_mappings.json
    ```
1. 下载 [ecommerce.json](https://github.com/opensearch-project/documentation-website/blob/{{site.opensearch_major_minor_version}}/assets/examples/ecommerce.json)。此文件包含格式化的索引数据，以便可以通过批量 API 摄取。要了解更多信息，请参见[索引数据]({{site.url}}{{site.baseurl}}/opensearch/index-data/)和[批量]({{site.url}}{{site.baseurl}}/api-reference/document-apis/bulk/)。
    ```bash
    # 使用 cURL：
    curl -O https://raw.githubusercontent.com/opensearch-project/documentation-website/{{site.opensearch_major_minor_version}}/assets/examples/ecommerce.json

    # 使用 wget：
    wget https://raw.githubusercontent.com/opensearch-project/documentation-website/{{site.opensearch_major_minor_version}}/assets/examples/ecommerce.json
    ```
1. 使用映射文件定义字段映射。
    ```bash
    curl -H "Content-Type: application/x-ndjson" -X PUT "https://localhost:9200/ecommerce" -ku admin:<custom-admin-password> --data-binary "@ecommerce-field_mappings.json"
    ```
1. 将索引上传到批量 API。
    ```bash
    curl -H "Content-Type: application/x-ndjson" -X PUT "https://localhost:9200/ecommerce/_bulk" -ku admin:<custom-admin-password> --data-binary "@ecommerce.json"
    ```
1. 使用搜索 API 查询数据。以下命令提交一个查询，将返回 `customer_first_name` 为 `Sonya` 的文档。
    ```bash
    curl -H 'Content-Type: application/json' -X GET "https://localhost:9200/ecommerce/_search?pretty=true" -ku admin:<custom-admin-password> -d' {"query":{"match":{"customer_first_name":"Sonya"}}}'
    ```
    提交到 OpenSearch REST API 的查询默认返回扁平的 JSON。对于人类可读的响应体，使用查询参数 `pretty=true`。有关 `pretty` 和其他有用查询参数的更多信息，请参见[常用 REST 参数]({{site.url}}{{site.baseurl}}/opensearch/common-parameters/)。
1. 通过在运行 OpenSearch 集群的同一主机上的 Web 浏览器中打开 `http://localhost:5601/` 来访问 OpenSearch Dashboards。默认用户名是 `admin`，密码在你的 `docker-compose.yml` 文件中的 `OPENSEARCH_INITIAL_ADMIN_PASSWORD=<custom-admin-password>` 设置中设定。
1. 在顶部菜单栏，转到**管理 > 开发工具**。
1. 在控制台的左侧窗格中，输入以下内容：
    ```json
    GET ecommerce/_search
    {
        "query": {
            "match": {
                "customer_first_name": "Sonya"
            }
        }
    }
    ```
1. 选择请求右上角的三角形图标以提交查询。你也可以通过按 `Ctrl+Enter`（Mac 用户为 `Cmd+Enter`）来提交请求。要了解更多关于使用 OpenSearch Dashboards 控制台提交查询的信息，请参见[在控制台中运行查询]({{site.url}}{{site.baseurl}}/dashboards/run-queries/)。

## 下一步

你成功部署了自己的 OpenSearch 集群和 OpenSearch Dashboards，并添加了一些示例数据。现在你可以更详细地了解配置和功能。以下是一些关于从哪里开始的建议：
- [关于安全插件]({{site.url}}{{site.baseurl}}/security/index/)
- [OpenSearch 配置]({{site.url}}{{site.baseurl}}/install-and-configure/configuring-opensearch/)
- [OpenSearch 插件安装]({{site.url}}{{site.baseurl}}/opensearch/install/plugins/)
- [OpenSearch Dashboards 入门]({{site.url}}{{site.baseurl}}/dashboards/index/)
- [OpenSearch 工具]({{site.url}}{{site.baseurl}}/tools/index/)
- [索引 API]({{site.url}}{{site.baseurl}}/api-reference/index-apis/index/)

## 常见问题

如果你的容器无法启动或意外退出，请查看这些常见问题和建议的解决方案。

### Docker 命令需要提升权限

通过将你的用户添加到 `docker` 用户组来消除使用 `sudo` 运行 Docker 命令的需要。有关更多信息，请参见 Docker 的 [Linux 安装后步骤](https://docs.docker.com/engine/install/linux-postinstall/)。
```bash
sudo usermod -aG docker $USER
```

### 错误消息："-bash: docker-compose: command not found"

如果你安装了 Docker Desktop，那么 Docker Compose 已经安装在你的机器上。尝试使用 `docker compose`（不带连字符）而不是 `docker-compose`。请参见[使用 Docker Compose](https://docs.docker.com/get-started/08_using_compose/)。

### 错误消息："docker: 'compose' is not a docker command."

如果你安装了 Docker Engine，那么你必须单独安装 Docker Compose，并且你将使用命令 `docker-compose`（带连字符）。请参见 [Docker Compose](https://github.com/docker/compose)。

### 错误消息："max virtual memory areas vm.max_map_count [65530] is too low"

如果你的主机的 `vm.max_map_count` 太低，OpenSearch 将无法启动。如果你在服务日志中看到以下错误，请查看[重要系统设置]({{site.url}}{{site.baseurl}}/opensearch/install/important-settings/)并适当设置 `vm.max_map_count`。
```bash
opensearch-node1         | ERROR: [1] bootstrap checks failed
opensearch-node1         | [1]: max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
opensearch-node1         | ERROR: OpenSearch did not exit normally - check the logs at /usr/share/opensearch/logs/opensearch-cluster.log
```
