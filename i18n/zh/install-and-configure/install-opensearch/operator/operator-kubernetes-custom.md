---
layout: default
title: Kubernetes 部署自定义
parent: OpenSearch Kubernetes 操作器
grand_parent: 安装 OpenSearch
nav_order: 40
---

# Kubernetes 部署自定义

除了配置 OpenSearch 本身之外，还可以自定义操作器如何部署 OpenSearch 和 OpenSearch Dashboards Pod。

## 数据持久化

默认情况下，操作器使用默认[存储类](https://kubernetes.io/docs/concepts/storage/storage-classes/)的持久存储创建 OpenSearch 节点池。可以按节点池更改此行为。可以提供替代存储类和访问模式，或配置 `hostPath` 或 `emptyDir` 存储。

可用的存储选项包括：

<!-- vale off -->
### 持久卷声明（PVC）
<!-- vale on -->

默认选项是使用 PVC 的持久存储。如果需要，可以显式定义 `storageClass`、`annotations` 和 `labels`：

```yaml
nodePools:
  - component: masters
    replicas: 3
    diskSize: "30Gi"
    roles:
      - "data"
      - "master"
    persistence:
      pvc:
        storageClass: mystorageclass # 设置要使用的存储类名称
        accessModes: # 可以更改 accessMode
          - ReadWriteOnce
        annotations: # 可以添加注释
          test.io/crypt-key-id: "your-kms-key-id"
        labels: # 可以添加标签
          team: "backend-data"
```
{% include copy.html %}

<!-- vale off -->
### emptyDir
<!-- vale on -->

如果不想使用持久存储，可以使用 `emptyDir` 选项。请注意，这可能导致数据丢失，因此只应将此选项用于测试或以其他方式持久化的数据。

```yaml
nodePools:
  - component: masters
    replicas: 3
    diskSize: "30Gi"
    roles:
      - "data"
      - "master"
    persistence:
      emptyDir: {} # 这配置 emptyDir
```
{% include copy.html %}

如果使用 `emptyDir`，请将 `spec.general.drainDataNodes` 设置为 `true`。这确保在执行滚动升级或重启操作之前从 Pod 中清空分片。

<!-- vale off -->
### hostPath
<!-- vale on -->

作为最后的选项，可以使用 `hostPath`。强烈不建议使用 `hostPath`。默认情况下，操作器应用 Pod 反亲和性以防止多个 Pod 调度到同一节点，这在使用 `hostPath` 时很有帮助。但是，如果需要更严格的控制，请为节点池配置显式亲和性规则，以确保多个 Pod 不会调度到同一 Kubernetes 主机。

```yaml
nodePools:
  - component: masters
    replicas: 3
    diskSize: "30Gi"
    roles:
      - "data"
      - "master"
    persistence:
      hostPath:
        path: "/var/opensearch" # 在此处定义主机上的路径
```
{% include copy.html %}

## Pod 和容器的安全上下文

可以为 OpenSearch Pod 和 OpenSearch Dashboards Pod 设置安全上下文，以定义权限和访问控制设置。要为 Pod 指定安全设置，请包含 `podSecurityContext` 字段。对于容器，请包含 `securityContext` 字段。

OpenSearch Pod（在 `spec.general` 中）和 OpenSearch Dashboards Pod（在 `spec.dashboards` 中）的结构相同：

```yaml
spec:
  general:
    podSecurityContext:
      runAsUser: 1000
      runAsGroup: 1000
      runAsNonRoot: true
    securityContext:
      allowPrivilegeEscalation: false
      privileged: false
  dashboards:
    podSecurityContext:
      fsGroup: 1000
      runAsNonRoot: true
    securityContext:
      capabilities:
        drop:
          - ALL
      privileged: false
```
{% include copy.html %}

默认情况下，OpenSearch Pod 启动一个初始化容器来配置卷。此容器需要使用 root 权限运行，并且不使用定义的 `securityContext`。如果 Kubernetes 环境不允许使用 root 用户的容器，请[禁用此初始化帮助器](#禁用初始化帮助器)。在这种情况下，请将 `general.setVMMaxMapCount` 设置为 `false`，因为此功能也会启动具有 root 的初始化容器。

在初始集群设置期间启动的引导 Pod 使用与 OpenSearch Pod 相同的 Pod `securityContext`（初始化容器具有相同的限制）。
{: .note}

引导 Pod 使用持久存储（PVC）在初始化期间跨重启维护集群状态。这可以防止在安全配置更新作业完成后引导 Pod 重启时集群形成失败。引导 PVC 会与引导 Pod 一起自动创建和删除。

## OpenSearch 节点上的标签或注释

可以向节点池配置添加额外的标签或注释。这对于与其他应用程序（如服务网格）集成或配置 Prometheus 抓取端点很有用。

此外，可以使用 `spec.general.annotations` 字段全局配置注释。这些注释不仅适用于节点池，还适用于 Kubernetes 服务。

```yaml
spec:
  nodePools:
    - component: masters
      replicas: 3
      diskSize: "5Gi"
      labels: # 在此处添加任何额外的标签作为键值对
        someLabelKey: someLabelValue
      annotations: # 在此处添加任何额外的注释作为键值对
        someAnnotationKey: someAnnotationValue
      nodeSelector:
      resources:
        requests:
          memory: "2Gi"
          cpu: "500m"
        limits:
          memory: "2Gi"
          cpu: "500m"
      roles:
        - "data"
        - "master"
```
{% include copy.html %}

定义的任何注释和标签都会直接添加到节点池 Pod 中。

## 向 OpenSearch Dashboards 部署添加标签或注释

可以向 OpenSearch Dashboards Pod 规范添加标签或注释。如果希望 OpenSearch Dashboards 成为服务网格的一部分或与依赖标签或注释的其他应用程序集成，这会很有帮助。

```yaml
spec:
  dashboards:
    enable: true
    version: 3.0.0
    replicas: 1
    labels: # 在此处添加任何额外的标签作为键值对
      someLabelKey: someLabelValue
    annotations: # 在此处添加任何额外的注释作为键值对
      someAnnotationKey: someAnnotationValue
```
{% include copy.html %}

定义的任何注释和标签都会直接添加到 OpenSearch Dashboards Pod 中。

## OpenSearch 节点上的优先级类

可以通过指定优先级类名称来配置 OpenSearch 节点使用 `PriorityClass`。这有助于防止不必要地驱逐 OpenSearch 节点。

```yaml
spec:
  nodePools:
    - component: masters
      replicas: 3
      diskSize: "5Gi"
      priorityClassName: somePriorityClassName
      resources:
        requests:
          memory: "2Gi"
          cpu: "500m"
        limits:
          memory: "2Gi"
          cpu: "500m"
      roles:
        - "master"
```
{% include copy.html %}

## Pod 亲和性

默认情况下，操作器应用 Pod 反亲和性规则，以防止来自同一 OpenSearch 集群的多个 Pod 调度到同一节点。这通过减少单个节点故障影响多个 Pod 的风险来提高高可用性。

默认反亲和性使用 `PreferredDuringSchedulingIgnoredDuringExecution`，这是一种软偏好，如果没有其他节点可用，不会阻止调度，但会优先将 Pod 分散到各个节点。

可以通过在节点池、引导或 OpenSearch Dashboards 配置中显式设置 `affinity` 字段来覆盖此默认行为：

```yaml
spec:
  nodePools:
    - component: masters
      replicas: 3
      diskSize: "30Gi"
      roles:
        - "master"
        - "data"
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  opensearch.org/opensearch-cluster: my-cluster
              topologyKey: kubernetes.io/hostname
  bootstrap:
    affinity:
      podAntiAffinity:
        preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  opensearch.org/opensearch-cluster: my-cluster
              topologyKey: kubernetes.io/hostname
  dashboards:
    enable: true
    affinity:
      podAffinity:
        preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  app: opensearch-dashboards
              topologyKey: kubernetes.io/zone
```
{% include copy.html %}

如果设置显式 `affinity`，它会完全替换默认的反亲和性行为。要完全禁用反亲和性，请设置 `affinity: {}`。

## Sidecar 容器

可以在同一 Pod 中与 OpenSearch 一起部署额外的 sidecar 容器。这对于日志传送、监控代理或需要与 OpenSearch 节点一起运行的其他辅助服务很有用。

```yaml
spec:
  nodePools:
    - component: masters
      replicas: 3
      diskSize: "30Gi"
      resources:
        requests:
          memory: "2Gi"
          cpu: "500m"
        limits:
          memory: "2Gi"
          cpu: "500m"
      roles:
        - "master"
        - "data"
      sidecarContainers:
        - name: log-shipper
          image: fluent/fluent-bit:latest
          resources:
            requests:
              memory: "64Mi"
              cpu: "100m"
            limits:
              memory: "128Mi"
              cpu: "200m"
          volumeMounts:
            - name: varlog
              mountPath: /var/log
        - name: monitoring-agent
          image: prometheus/node-exporter:latest
          ports:
            - containerPort: 9100
              name: metrics
```
{% include copy.html %}

Sidecar 容器与 OpenSearch 容器共享相同的网络命名空间和存储卷，因为它们在同一 Pod 中运行。

## 额外的卷

可以将额外的卷挂载到 OpenSearch Pod 中以提供额外的配置（例如，插件配置文件）。支持的卷类型包括 `ConfigMap`、`Secret`、`emptyDir`、投影卷和 CSI 卷。

在 `spec.general.additionalVolumes` 或 `spec.dashboards.additionalVolumes` 中提供额外卷的数组：

```yaml
spec:
  general:
    additionalVolumes:
      - name: example-configmap
        path: /path/to/mount/volume
        #subPath: mykey # 添加此项以仅挂载 configmap/secret 的特定键
        configMap:
          name: config-map-name
        restartPods: true # 将此设置为 true 以在 configMap 内容更改时重启 Pod
      - name: temp
        path: /tmp
        emptyDir: {}
      - name: example-csi-volume
        path: /path/to/mount/volume
        #subPath: "subpath" # 添加此项以在特定子路径挂载 CSI 卷
        csi:
          driver: csi-driver-name
          readOnly: true
          volumeAttributes:
            secretProviderClass: example-secret-provider-class
      - name: example-projected-volume
        path: /path/to/mount/volume
        projected:
          sources:
            - serviceAccountToken:
                path: "token"
      - name: example-persistentvolumeclaim-volume
        path: /path/to/mount/volume
        persistentVolumeClaim:
          claimName: claim-name
      - name: nfs-volume
        path: /mnt/backups/opensearch
        nfs:
          server: 192.168.1.233
          path: /export/backups/opensearch
          readOnly: false # 可选，默认为 false
  dashboards:
    additionalVolumes:
      - name: example-secret
        path: /path/to/mount/volume
        secret:
          secretName: secret-name
```
{% include copy.html %}

### NFS 卷支持

NFS 卷可以直接挂载到 OpenSearch Pod 中，无需外部配置器或 CSI 驱动程序。这对于存储在 NFS 共享上的快照仓库特别有用。要配置 NFS 卷，请使用必需的 `server` 和 `path` 参数指定 `nfs` 字段：

```yaml
spec:
  general:
    additionalVolumes:
      - name: nfs-backups
        path: /mnt/backups/opensearch
        nfs:
          server: 192.168.1.233
          path: /export/backups/opensearch
          readOnly: false # 可选，默认为 false
```
{% include copy.html %}

这可以与快照仓库配置结合使用：

```yaml
spec:
  general:
    additionalVolumes:
      - name: nfs-backups
        path: /mnt/backups/opensearch
        nfs:
          server: 192.168.1.233
          path: /export/backups/opensearch
    snapshotRepositories:
      - name: nfs-repository
        type: fs
        settings:
          location: /mnt/backups/opensearch
```
{% include copy.html %}

操作器将定义的卷添加到 OpenSearch 集群的所有 Pod。目前无法按节点池（`nodePools`）定义它们。

## 向 Pod 添加环境变量

可以向 OpenSearch Pod 和 OpenSearch Dashboards Pod 添加自己的环境变量。可以将值作为字符串文字提供，或从 Secret 或 `ConfigMap` 挂载。

OpenSearch 和 OpenSearch Dashboards 的结构相同：

```yaml
spec:
  dashboards:
    env:
      - name: MY_ENV_VAR
        value: "myvalue"
      - name: MY_SECRET_VAR
        valueFrom:
          secretKeyRef:
            name: my-secret
            key: some_key
      - name: MY_CONFIGMAP_VAR
        valueFrom:
          configMapKeyRef:
            name: my-configmap
            key: some_key
  nodePools:
    - component: nodes
      env:
        - name: MY_ENV_VAR
          value: "myvalue"
        # 此处也支持其他选项。
```
{% include copy.html %}

## 自定义集群域名

如果 Kubernetes 集群配置了自定义域名（默认为 `cluster.local`），请相应地配置操作器以使内部路由正常工作。在 Helm chart 值中设置 `manager.dnsBase`。

```yaml
manager:
  # ...
  dnsBase: custom.domain
```
{% include copy.html %}

## 自定义初始化帮助器

在集群初始化期间，操作器使用初始化容器作为帮助器。对于这些容器，使用 `busybox` 镜像（特别是 `docker.io/busybox:latest`）。如果在离线环境中工作且集群无法访问注册表，或者想要自定义镜像，可以通过在集群 `spec` 中指定 `initHelper` 镜像来覆盖使用的镜像：

```yaml
spec:
  initHelper:
    # 可以仅指定版本
    version: "1.27.2-buildcustom"
    # 或指定完全不同的镜像
    image: "mycustomrepo.cr/mycustombusybox:myversion"
    # 此外可以定义 imagePullPolicy
    imagePullPolicy: IfNotPresent
    # 如果需要，可以定义 imagePullSecrets
    imagePullSecrets:
      - name: docker-pull-secret
```
{% include copy.html %}

## 编辑初始化容器资源

初始化容器在没有任何资源约束的情况下运行，但可以通过向 YAML 定义添加 resources 部分来指定资源请求和限制。可以通过设置适当的资源限制来控制分配给初始化容器的 CPU 和内存量，帮助确保它不会耗尽其他容器的资源。

```yaml
spec:
  initHelper:
    resources:
      requests:
        memory: "128Mi"
        cpu: "250m"
      limits:
        memory: "512Mi"
        cpu: "500m"
```
{% include copy.html %}

## 禁用初始化帮助器

在某些情况下，可能希望避免使用 `chmod` 初始化容器（例如，在 OpenShift 上或者如果集群阻止以 `root` 身份运行的容器）。
可以通过在 `values.yaml` 中添加以下内容来禁用它：

```yaml
manager:
  extraEnv:
    - name: SKIP_INIT_CONTAINER
      value: "true"
```
{% include copy.html %}

## PodDisruptionBudget

PDB（Pod 中断预算）是一种 Kubernetes 资源，通过在维护或意外事件期间定义可接受的中断级别来帮助确保应用程序的高可用性。
它指定必须保持可用的最小 Pod 数量以维持所需的服务级别。
PDB 定义对于每个节点池（`nodePools`）是唯一的。
提供 `minAvailable` 或 `maxUnavailable` 来配置 PDB，但不能同时提供两者。

```yaml
apiVersion: opensearch.org/v1
kind: OpenSearchCluster
---
spec:
  nodePools:
    - component: masters
      replicas: 3
      diskSize: "30Gi"
      pdb:
        enable: true
        minAvailable: 3
    - component: datas
      replicas: 7
      diskSize: "100Gi"
      pdb:
        enable: true
        maxUnavailable: 2
```
{% include copy.html %}

## 公开 OpenSearch Dashboards

要为 Kubernetes 集群外部的用户或服务公开集群的 OpenSearch Dashboards 实例，推荐的方法是使用 ingress。

一个简单的示例：

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: opensearch-dashboards
  namespace: default
spec:
  tls:
    - hosts:
        - dashboards.my.company
  rules:
    - host: dashboards.my.company
      http:
        paths:
          - backend:
              service:
                name: my-cluster-dashboards
                port:
                  number: 5601
            path: "/(.*)"
            pathType: ImplementationSpecific
```
{% include copy.html %}

如果为 OpenSearch Dashboards 启用了 HTTPS，请指示 ingress 控制器在内部使用 HTTPS 连接。这取决于所使用的控制器（例如，nginx-ingress 或 `traefik`）。
{: .note}

## 配置 OpenSearch Dashboards Kubernetes 服务

可以自定义操作器为 OpenSearch Dashboards 部署生成的 Kubernetes Service 对象。

支持的服务类型：

- ClusterIP（默认）
- NodePort
- LoadBalancer

使用类型 `LoadBalancer` 时，可以选择性地设置负载均衡器源范围。

```yaml
apiVersion: opensearch.org/v1
kind: OpenSearchCluster
---
spec:
  dashboards:
    service:
      type: LoadBalancer # 设置支持的类型之一
      loadBalancerSourceRanges: "10.0.0.0/24, 192.168.0.0/24" # 可选，为负载均衡器添加源范围
```
{% include copy.html %}

## 公开 OpenSearch 集群 REST API

要在 Kubernetes 集群外部公开 OpenSearch 的 REST API，推荐的方法是使用 ingress。
在内部，使用自签名证书（可以让操作器生成它们），然后让 ingress 使用来自可接受 CA（例如 Let's Encrypt 或公司内部 CA）的证书。这样，您无需向 OpenSearch 集群提供自定义证书，但用户仍然看到有效的证书。

## 自定义探针超时和阈值

如果集群节点在达到阈值之前没有启动并且 Pod 重启，可以根据需要为每个节点配置超时和阈值。

```yaml
apiVersion: opensearch.org/v1
kind: OpenSearchCluster
---
spec:
  nodePools:
    - component: masters
      replicas: 3
      diskSize: "30Gi"
      probes:
        liveness:
          initialDelaySeconds: 10
          periodSeconds: 20
          timeoutSeconds: 5
          successThreshold: 1
          failureThreshold: 10
        startup:
          initialDelaySeconds: 10
          periodSeconds: 20
          timeoutSeconds: 5
          successThreshold: 1
          failureThreshold: 10
        readiness:
          initialDelaySeconds: 60
          periodSeconds: 30
          timeoutSeconds: 30
          successThreshold: 1
          failureThreshold: 5
```
{% include copy.html %}

## 自定义启动和就绪探针命令

虽然 `liveness` 探针是 TCP 检查，但启动和就绪探针使用带有 cURL 的 OpenSearch API。

如果需要自定义启动或就绪探针命令，可以按以下示例所示覆盖它们：

```yaml
apiVersion: opensearch.org/v1
kind: OpenSearchCluster
...
spec:
  nodePools:
    - component: masters
      ...
      probes:
        startup:
          command:
            - echo
            - "Hello, World!"
        readiness:
          command:
            - echo
            - "Hello, World!"
```
{% include copy.html %}

## 配置资源限制和请求

除了前面部分提供的有关如何为节点池指定资源需求的信息外，还可以为操作器创建的所有实体指定资源以满足更高级的用例。

操作器使用作业、有状态集和副本集等资源生成许多使用初始化容器的 Pod。以下配置允许为所有初始化容器指定默认资源配置。

```yaml
apiVersion: opensearch.org/v1
kind: OpenSearchCluster
---
spec:
  initHelper:
    resources:
      requests:
        memory: "50Mi"
        cpu: "50m"
      limits:
        memory: "200Mi"
        cpu: "200m"
```
{% include copy.html %}

还可以配置安全更新作业的资源，如以下示例所示。

```yaml
apiVersion: opensearch.org/v1
kind: OpenSearchCluster
---
spec:
  security:
    config:
      updateJob:
        resources:
          limits:
            cpu: "100m"
            memory: "100Mi"
          requests:
            cpu: "100m"
            memory: "100Mi"
```
{% include copy.html %}

此处提供的示例不反映实际的资源需求。可能需要进行进一步测试，以根据特定需求正确调整资源。
{: .note}
