---
layout: default
title: OpenSearch Kubernetes 操作器
parent: 安装 OpenSearch
nav_order: 10
has_children: true
redirect_from:
  - /clients/k8s-operator/
  - /tools/k8s-operator/
  - /install-and-configure/install-opensearch/operator/
---

# OpenSearch Kubernetes 操作器

OpenSearch Kubernetes 操作器是一个开源的 Kubernetes 操作器，可帮助自动化在容器化环境中部署和配置 OpenSearch 和 OpenSearch Dashboards。该操作器可以管理多个 OpenSearch 集群，并可根据需要进行扩容和缩容。

## 安装操作器

操作器的 Helm chart 安装了一个验证 webhook，其证书由 [cert-manager](https://cert-manager.io/) 颁发，因此在安装操作器之前，必须在 Kubernetes 集群中安装 cert-manager。如果未安装 cert-manager，操作器安装将失败。有关其他选项，请参阅 [Webhooks](https://github.com/opensearch-project/opensearch-k8s-operator/blob/main/docs/userguide/webhooks.md)。

使用 Helm 安装操作器，请按以下步骤操作：

1. 安装 `cert-manager`。首先，添加 `cert-manager` Helm 仓库：

   ```bash
   helm repo add jetstack https://charts.jetstack.io
   ```
   {% include copy.html %}

   然后安装 `cert-manager` 及其自定义资源定义：

   ```bash
   helm install cert-manager jetstack/cert-manager --namespace cert-manager --create-namespace --set crds.enabled=true
   ```
   {% include copy.html %}

1. 添加操作器 Helm 仓库：

   ```bash
   helm repo add opensearch-operator https://opensearch-project.github.io/opensearch-k8s-operator/
   ```
   {% include copy.html %}

1. 更新本地 Helm chart 信息。如果之前已添加仓库，此步骤确保 Helm 安装最新的操作器版本：

   ```bash
   helm repo update
   ```
   {% include copy.html %}

1. 安装操作器：

   ```bash
   helm install opensearch-operator opensearch-operator/opensearch-operator
   ```
   {% include copy.html %}


## 快速入门

成功安装操作器后，可以通过在 Kubernetes 中创建自定义 `OpenSearchCluster` 对象来部署第一个 OpenSearch 集群。

以下步骤展示如何部署最小化集群，仅用于演示目的。要了解如何为生产环境配置和管理集群，请参阅[配置和管理](#配置和管理)。
{: .important}

按照以下步骤部署集群、验证其运行状态、访问集群以及完成后清理资源：

1. 创建包含以下内容的 `cluster.yaml` 文件：

    ```yaml
    apiVersion: opensearch.org/v1
    kind: OpenSearchCluster
    metadata:
      name: my-first-cluster
      namespace: default
    spec:
      security:
        tls:
          transport:
            generate: true
          http:
            generate: true
      general:
        serviceName: my-first-cluster
        version: "3"
      dashboards:
        enable: true
        version: "3"
        replicas: 1
        resources:
          requests:
            memory: "512Mi"
            cpu: "200m"
          limits:
            memory: "512Mi"
            cpu: "200m"
      nodePools:
        - component: nodes
          replicas: 3
          diskSize: "5Gi"
          nodeSelector:
          resources:
            requests:
              memory: "2Gi"
              cpu: "500m"
            limits:
              memory: "2Gi"
              cpu: "500m"
          roles:
            - "cluster_manager"
            - "data"
    ```
    {% include copy.html %}

    `version` 值必须是带引号的字符串。`security.tls` 部分是必需的：如果省略它，OpenSearch Pod 将永远无法就绪。`security.tls` 部分启用 Security 插件，`generate: true` 指示操作器生成自签名 TLS 证书。操作器还会创建包含随机生成密码的 `my-first-cluster-admin-password` 和 `my-first-cluster-dashboards-password` Secret。有关详细信息，请参阅 [TLS]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-opensearch-config/#tls) 和[用户和角色管理]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-security/)。
    {: .note}

1. 运行以下命令创建集群：

    ```bash
    kubectl apply -f cluster.yaml
    ```
    {% include copy.html %}

1. （可选）通过运行以下命令监控集群状态：

    ```bash
    watch -n 2 kubectl get pods
    ```
    {% include copy.html %}

    操作器会创建多个 Pod：

    - 一个引导 Pod（`my-first-cluster-bootstrap-0`），用于帮助初始集群管理器发现。
    - 三个 OpenSearch 集群 Pod（`my-first-cluster-nodes-0`、`my-first-cluster-nodes-1` 和 `my-first-cluster-nodes-2`），以 `nodes` 节点池命名。
    - 一个 OpenSearch Dashboards 实例的 Pod（`my-first-cluster-dashboards-<id>`）。
    - 一个作业 Pod（`my-first-cluster-securityconfig-update-<id>`），应用安全配置后显示 `Completed` 状态。

    当三个 OpenSearch Pod 和 OpenSearch Dashboards Pod 在 `READY` 列中显示 `1/1` 时，集群已就绪，大约需要 3 分钟。然后操作器会移除引导 Pod。现在可以使用端口转发连接到集群。

1. 从 `my-first-cluster-admin-password` Secret 中检索为 `admin` 用户生成的密码：

    ```bash
    kubectl get secret my-first-cluster-admin-password -o jsonpath='{.data.password}' | base64 -d; echo
    ```
    {% include copy.html %}

1. 访问 OpenSearch Dashboards 或使用 OpenSearch REST API：

    - 要访问 OpenSearch Dashboards，运行以下命令启动端口转发：

        ```bash
        kubectl port-forward svc/my-first-cluster-dashboards 5601
        ```
        {% include copy.html %}

        然后在浏览器中访问 [`http://localhost:5601`](http://localhost:5601)，使用上一步检索到的密码以 `admin` 用户身份登录。

    - 要使用 OpenSearch REST API，运行以下命令启动端口转发：

        ```bash
        kubectl port-forward svc/my-first-cluster 9200
        ```
        {% include copy.html %}

        然后打开第二个终端并运行以下命令，将 `<admin-password>` 替换为上一步检索到的密码：

        ```bash
        curl -k -u 'admin:<admin-password>' "https://localhost:9200/_cat/nodes?v"
        ```
        {% include copy.html %}

        响应将列出三个已部署的节点。

1. 要删除集群，运行以下命令：

    ```bash
    kubectl delete -f cluster.yaml
    ```
    {% include copy.html %}

    这会删除操作器创建的 Kubernetes 资源，但不会删除持久卷。要完全清理，需删除 PVC：

    ```bash
    kubectl delete pvc -l opensearch.org/opensearch-cluster=my-first-cluster
    ```
    {% include copy.html %}

不支持单节点集群。集群必须至少有 3 个配置了 `master` 或 `cluster_manager` 角色的节点。
{: .note}

## 配置和管理

部署集群后，可以使用以下指南配置和管理集群：

- [操作器配置]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-config/)：操作器级别的设置，如日志级别、命名空间和 `pprof` 端点。
- [OpenSearch 集群配置]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-opensearch-config/)：OpenSearch 特定的设置，包括节点池、TLS、插件和密钥库管理。
- [OpenSearch Dashboards 配置]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-dashboards-config/)：OpenSearch Dashboards 设置，包括身份验证、基础路径和 TLS。
- [Kubernetes 部署自定义]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-kubernetes-custom/)：Kubernetes 级别的设置，如持久化、安全上下文、卷和探针。
- [集群操作]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-cluster-ops/)：集群生命周期操作，包括恢复、升级和卷扩展。
- [用户和角色管理]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-security/)：安全设置、用户、角色和访问控制。
- [高级管理]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/operator/operator-advanced/)：监控、ISM 策略、索引模板和快照策略。

## 操作器发布

请注意以下关于操作器发布的信息：

- 有关操作器和 OpenSearch 发布版本的兼容性矩阵，请参阅[兼容性](https://github.com/opensearch-project/opensearch-k8s-operator/blob/main/README.md#compatibility)。
- 仓库中的 [OpenSearch 操作器用户指南](https://github.com/opensearch-project/opensearch-k8s-operator/blob/main/docs/userguide/main.md)对应于代码的当前开发状态。要查看特定发布版本的文档，请在 GitHub 菜单中切换到版本标签。
- 功能请求作为 GitHub issue 进行跟踪。如果希望实现某个功能并找到相应的 issue，请注意，标记为已完成的 issue 意味着该功能已在开发版本中实现。该功能可能还需要一些时间才能包含在正式发布中。如果不确定，请查看 GitHub 上的项目发布列表，查看该功能是否出现在发布说明中。

## 后续步骤

- 在生产环境中使用集群之前，请参阅[为生产准备集群]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/index/#preparing-a-cluster-for-production)和[为生产准备 OpenSearch Dashboards]({{site.url}}{{site.baseurl}}/install-and-configure/install-dashboards/index/#preparing-opensearch-dashboards-for-production)。

- 有关在 Kubernetes 上自定义 OpenSearch 集群的更多信息，包括数据持久化、身份验证方法和扩展，请参阅 [OpenSearch Kubernetes 操作器用户指南](https://github.com/opensearch-project/opensearch-k8s-operator/blob/main/docs/userguide/main.md)。

- 要为 OpenSearch Kubernetes 操作器的开发做出贡献，请参阅仓库的[设计文档](https://github.com/opensearch-project/opensearch-k8s-operator/blob/main/docs/designs/high-level.md)。

- 有关更多信息，请参阅 [OpenSearch 操作器](https://operatorhub.io/operator/opensearch-operator)。
