---
layout: default
title: OpenSearch Kubernetes 操作器
nav_order: 80
has_children: false
---

OpenSearch Kubernetes 操作器是一个开源 Kubernetes 操作器，可帮助在容器化环境中自动部署和配置 OpenSearch 和 OpenSearch Dashboards。该操作器可以管理多个 OpenSearch 集群，并可根据你的需求进行扩展和缩减。


## 安装

有两种方式开始使用该操作器：

- [使用 Helm chart](#使用-helm-chart)。
- [使用本地安装](#使用本地安装)。

### 使用 Helm chart

如果你使用 Helm 管理 Kubernetes 集群，可以使用存储在 Artifact Hub 中的 OpenSearch Kubernetes 操作器云原生计算基金会（CNCF）项目。Artifact Hub 是一个基于 Web 的应用程序，用于查找、安装和发布 CNCF 包。

首先，登录到你的 Kubernetes 集群并从 [Artifact Hub](https://artifacthub.io/packages/helm/opensearch-operator/opensearch-operator/) 添加 Helm 仓库。

```
helm repo add opensearch-operator https://opensearch-project.github.io/opensearch-k8s-operator/
```

确保该仓库已包含在你的 Kubernetes 集群中。

```
helm repo list | grep opensearch
```

`opensearch` 和 `opensearch-operator` 仓库都会出现在仓库列表中。


安装管理 OpenSearch Kubernetes 操作器所有操作的管理器。

```
helm install opensearch-operator opensearch-operator/opensearch-operator
```

安装完成后，操作器返回部署信息，状态为 `STATUS: deployed`。然后你可以配置并启动你的 [OpenSearch 集群](#部署新的-opensearch-集群)。

### 使用本地安装

如果你想在现有机器上创建新的 Kubernetes 集群，请使用本地安装。

如果这是你第一次运行 Kubernetes 并且打算在笔记本电脑上运行这些说明，请确保已安装以下软件：

- [Kubernetes](https://kubernetes.io/docs/tasks/tools/)
- [Docker](https://docs.docker.com/engine/install/)
- [minikube](https://minikube.sigs.k8s.io/docs/start/)

在运行安装步骤之前，确保你有一个本地运行的 Kubernetes 环境。使用 minikube 时，打开一个新的终端窗口并输入 `minikube start`。Kubernetes 现在将使用一个容器化的 minikube 集群，命名空间为 `default`。

然后按以下步骤安装 OpenSearch Kubernetes 操作器：

1. 在你首选的目录中，克隆 [OpenSearch Kubernetes 操作器仓库](https://github.com/Opster/opensearch-k8s-operator)。使用 `cd` 进入仓库目录。
2. 进入 `opensearch-operator` 文件夹。
3. 输入 `make build manifests`。
4. 启动 Kubernetes 集群。使用 minikube 时，打开一个新的终端窗口并输入 `minikube start`。Kubernetes 现在将使用一个容器化的 minikube 集群，命名空间为 `default`。确保 `~/.kube/config` 指向该集群。

```yml
apiVersion: v1
clusters:
- cluster:
    certificate-authority: /Users/naarcha/.minikube/ca.crt
    extensions:
    - extension:
        last-update: Mon, 29 Aug 2022 10:11:47 CDT
        provider: minikube.sigs.k8s.io
        version: v1.26.1
      name: cluster_info
    server: https://127.0.0.1:61661
  name: minikube
contexts:
- context:
    cluster: minikube
    extensions:
    - extension:
        last-update: Mon, 29 Aug 2022 10:11:47 CDT
        provider: minikube.sigs.k8s.io
        version: v1.26.1
      name: context_info
    namespace: default
    user: minikube
  name: minikube
current-context: minikube
kind: Config
preferences: {}
users:
- name: minikube
  user:
    client-certificate: /Users/naarcha/.minikube/profiles/minikube/client.crt
    client-key: /Users/naarcha/.minikube/profiles/minikube/client.key
```    
   
5. 输入 `make install` 创建在 Kubernetes 集群中运行的 CustomResourceDefinition。
6. 启动 OpenSearch Kubernetes 操作器。输入 `make run`。

## 验证 Kubernetes 部署

要确保 Kubernetes 将 OpenSearch Kubernetes 操作器识别为命名空间，输入 `k get ns | grep opensearch`。`opensearch` 和 `opensearch-operator-system` 都应显示为 `Active`。

在操作器处于活动状态后，使用 `k get pod -n opensearch-operator-system` 确保操作器的 pod 正在运行。

```
NAME                                              READY   STATUS   RESTARTS   AGE
opensearch-operator-controller-manager-<pod-id>   2/2     Running  0          25m
```

Kubernetes 集群运行后，你现在可以在集群中运行 OpenSearch。

## 部署新的 OpenSearch 集群

从你克隆的 OpenSearch Kubernetes 操作器仓库，导航到 `opensearch-operator/examples` 目录。在那里你会找到 `opensearch-cluster.yaml` 文件，可以根据集群需求进行自定义，包括作为新 OpenSearch 集群所在命名空间的 `clusterName`。

配置好集群后，运行 `kubectl apply` 命令。

```
kubectl apply -f opensearch-cluster.yaml
```

操作器会创建多个 pod，包括一个引导 pod、三个 OpenSearch 集群 pod 和一个 Dashboards pod。要连接到集群，使用 `port-forward` 命令。

```
kubectl port-forward svc/my-cluster-dashboards 5601
```

在你首选的浏览器中打开 http://localhost:5601，使用默认演示凭据 `admin / admin` 登录。你也可以通过转发到端口 9200 对 OpenSearch REST API 运行 curl 命令。

```
kubectl port-forward svc/my-cluster 9200
```

要删除 OpenSearch 集群，请删除集群资源。以下命令删除集群命名空间及其所有资源。

```
kubectl delete -f opensearch-cluster.yaml
```

## 后续步骤

要了解更多关于如何自定义 Kubernetes OpenSearch 集群的信息，包括数据持久化、认证方法和扩展，请参阅 [OpenSearch Kubernetes 操作器用户指南](https://github.com/Opster/opensearch-k8s-operator/blob/main/docs/userguide/main.md)。

如果你想为 OpenSearch Kubernetes 操作器的开发做出贡献，请参阅仓库[设计文档](https://github.com/Opster/opensearch-k8s-operator/blob/main/docs/designs/high-level.md)。
