---
layout: default
title: 操作器配置
parent: OpenSearch Kubernetes 操作器
grand_parent: 安装 OpenSearch
nav_order: 10
---

# 操作器配置

可以使用在安装期间提供的 Helm 值来配置操作器本身的常规选项：`helm install opensearch-operator opensearch-operator/opensearch-operator -f values.yaml`。

有关所有支持的值列表，请参阅默认 chart 的 [`values.yaml`](https://github.com/opensearch-project/opensearch-k8s-operator/blob/main/charts/opensearch-operator/values.yaml)。以下是一些重要的配置选项：

```yaml
manager:
  # 操作器的日志级别。可能的值：debug、info、warn、error
  loglevel: info

  # 如果指定，操作器将仅限于监视所需命名空间中的对象。默认是监视所有命名空间。
  # 要监视多个命名空间，可以使用逗号分隔它们的名称或将它们定义为列表。
  # 示例：
  # watchNamespaces: 'ns1,ns2'
  # watchNamespace: [ns1, ns2]
  watchNamespace:

  # 为操作器配置额外的环境变量。也可以从 Secret 或 ConfigMap 中拉取它们。
  extraEnv: []
  #  - name: MY_ENV
  #    value: somevalue
```
{% include copy.html %}

操作器使用准入控制器 webhook 来验证 OpenSearch 自定义资源定义（CRD）。
{: .note}

<!-- vale off -->
## pprof 端点
<!-- vale on -->

要诊断内存问题，可以通过在 `values.yaml` 中添加以下内容来启用标准 Go [`pprof`](https://pkg.go.dev/net/http/pprof) 端点：

```yaml
manager:
  pprofEndpointsEnabled: true
```
{% include copy.html %}

出于安全原因，端点仅在 Pod 内的 `localhost` 上公开。要访问它们，请使用端口转发：

```bash
kubectl port-forward deployment/opensearch-operator-controller-manager 6060
```
{% include copy.html %}

然后从另一个终端使用 Go `pprof` 工具：

```bash
go tool pprof http://localhost:6060/debug/pprof/heap
```
{% include copy.html %}

## 自定义操作器通信 URL

可以通过设置 `operatorClusterURL` 字段来配置操作器在与 OpenSearch 通信时使用自定义 URL：

```yaml
spec:
  general:
    serviceName: my-cluster
    version: "3.0.0"
    httpPort: 9200
    vendor: "opensearch"
    operatorClusterURL: "opensearch.example.com"  # 可选：操作器通信的自定义 FQDN
```
{% include copy.html %}

当有外部证书（例如来自 cert-manager）对特定 FQDN 有效时，请使用此配置。操作器使用此自定义 URL 而不是默认的内部 Kubernetes DNS 名称，允许为外部访问和操作器通信使用相同的证书。
