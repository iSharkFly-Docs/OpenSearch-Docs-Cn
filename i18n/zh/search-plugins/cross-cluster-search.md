---
layout: default
title: 跨集群搜索
nav_order: 230
redirect_from:
 - /security/access-control/cross-cluster-search/
 - /security-plugin/access-control/cross-cluster-search/
---

# 跨集群搜索

您可以在 OpenSearch 中使用跨集群搜索（CCS）来搜索和分析多个集群的数据，使您能够从分布式数据源中获得见解。跨集群搜索默认情况下可与安全插件一起使用，但您需要配置每个集群以允许来自其他集群的远程连接。这涉及设置远程集群连接和配置访问权限。

---

#### 目录
1. TOC
{:toc}


---

## 先决条件

在配置跨集群搜索之前，请确保满足以下先决条件：

- 如果您已在参与跨集群搜索的集群中任何节点的 `opensearch.yml` 中覆盖了 `node.roles`，请确保 `node.roles` 设置包含 `remote_cluster_client` 角色：

   ```yaml
   node.roles: [<other_roles>, remote_cluster_client]
   ```
   {% include copy.html %}

## 身份验证流程

以下序列描述了使用跨集群搜索从*协调集群*访问*远程集群*时的身份验证流程。您可以在远程集群和协调集群上使用不同的身份验证和授权配置，但我们建议在两者上使用相同的设置。

1. 安全插件在协调集群上对用户进行身份验证。
1. 安全插件在协调集群上获取用户的后端角色。
1. 包含已验证用户的调用被转发到远程集群。
1. 在远程集群上评估用户的权限。

## 远程集群角色评估
**3.9 版本引入**
{: .label .label-purple }

默认情况下，远程集群使用从协调集群传播的安全角色和自己的角色映射的组合来评估权限。因此，在协调集群上拥有广泛权限（例如 `all_access`）的用户在远程集群上也会获得这些相同的权限。

要使远程集群独立控制 CCS 用户接收的权限，请在远程集群上设置以下集群设置：

```json
PUT /_cluster/settings
{
  "persistent": {
    "plugins.security.ccs.ignore_source_security_roles": true
  }
}
```
{% include copy-curl.html %}

当 `plugins.security.ccs.ignore_source_security_roles` 为 `true` 时，远程集群会剥离从协调集群传播的安全角色，并仅通过自己的 `roles_mapping.yml` 配置评估访问权限。然后，您可以在每个集群上独立定义 CCS 用户权限。该设置默认为 `false`，因此现有的 CCS 部署不受影响。

### 限制

该设置具有以下限制：

- 远程集群不会重新验证 CCS 用户的身份，因此它不会查阅 `internal_users.yml` 中的角色分配。启用此设置后，您必须使用 `roles_mapping.yml` 授予 CCS 用户对远程集群的访问权限。在 `internal_users.yml` 中使用 `opendistro_security_roles` 进行的角色分配对 CCS 用户授权没有影响。
- 该设置仅适用于跨集群搜索请求。其他跨集群操作不受影响。

## 设置权限

要查询远程集群上的索引，用户必须具有 `READ` 或 `SEARCH` 权限。此外，当搜索请求包含查询参数 `ccs_minimize_roundtrips=false`（告诉 OpenSearch 不要最小化对远程集群的传出和传入请求）时，用户需要具有以下附加索引权限：

```
indices:admin/shards/search_shards
```

有关 `ccs_minimize_roundtrips` 参数的更多信息，请参阅搜索 API 的[参数]({{site.url}}{{site.baseurl}}/api-reference/search/#query-parameters)列表。

#### 示例 roles.yml 配置

```yml
humanresources:
  cluster:
    - CLUSTER_COMPOSITE_OPS_RO
  indices:
    'humanresources':
      '*':
        - READ
        - indices:admin/shards/search_shards # 当搜索请求包含参数设置 'ccs_minimize_roundtrips=false' 时需要。
```


#### OpenSearch Dashboards 中的示例角色

![OpenSearch Dashboards 创建跨集群搜索角色面板]({{site.url}}{{site.baseurl}}/images/security-ccs.png)


## Docker 设置示例

要定义 Docker 权限，将以下示例文件保存为 `docker-compose.yml` 并运行 `docker compose up` 以在同一网络上启动两个单节点集群：

```yml
version: '3'
services:
  opensearch-ccs-node1:
    image: opensearchproject/opensearch:{{site.opensearch_version}}
    container_name: opensearch-ccs-node1
    environment:
      - cluster.name=opensearch-ccs-cluster1
      - discovery.type=single-node
      - bootstrap.memory_lock=true # 与下面的 memlock 设置一起，禁用交换
      - "OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m" # 最小和最大 Java 堆大小，建议都设置为系统 RAM 的 50%
      - "OPENSEARCH_INITIAL_ADMIN_PASSWORD=<custom-admin-password>" # 演示配置使用的初始管理员密码
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - opensearch-data1:/usr/share/opensearch/data
    ports:
      - 9200:9200
    networks:
      - opensearch-net

  opensearch-ccs-node2:
    image: opensearchproject/opensearch:{{site.opensearch_version}}
    container_name: opensearch-ccs-node2
    environment:
      - cluster.name=opensearch-ccs-cluster2
      - discovery.type=single-node
      - bootstrap.memory_lock=true # 与下面的 memlock 设置一起，禁用交换
      - "OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m" # 最小和最大 Java 堆大小，建议都设置为系统 RAM 的 50%
      - "OPENSEARCH_INITIAL_ADMIN_PASSWORD=<custom-admin-password>" # 演示配置使用的初始管理员密码
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - opensearch-data2:/usr/share/opensearch/data
    ports:
      - 9250:9200
    networks:
      - opensearch-net

volumes:
  opensearch-data1:
  opensearch-data2:

networks:
  opensearch-net:
```

集群启动后，使用以下命令验证每个集群的名称：

```json
curl -XGET -u 'admin:<custom-admin-password>' -k 'https://localhost:9200'
{
  "cluster_name" : "opensearch-ccs-cluster1",
  ...
}

curl -XGET -u 'admin:<custom-admin-password>' -k 'https://localhost:9250'
{
  "cluster_name" : "opensearch-ccs-cluster2",
  ...
}
```

两个集群都在 `localhost` 上运行，因此重要的标识符是端口号。在这种情况下，使用端口 9200（`opensearch-ccs-node1`）作为远程集群，端口 9250（`opensearch-ccs-node2`）作为协调集群。

要获取远程集群的 IP 地址，首先识别其容器 ID：

```bash
docker ps
CONTAINER ID    IMAGE                                       PORTS                                                      NAMES
6fe89ebc5a8e    opensearchproject/opensearch:{{site.opensearch_version}}   0.0.0.0:9200->9200/tcp, 9600/tcp, 9300/tcp   opensearch-ccs-node1
2da08b6c54d8    opensearchproject/opensearch:{{site.opensearch_version}}   9300/tcp, 0.0.0.0:9250->9200/tcp, 9600/tcp   opensearch-ccs-node2
```

然后获取该容器的 IP 地址：

```bash
docker inspect --format='{% raw %}{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}{% endraw %}' 6fe89ebc5a8e
172.31.0.3
```

在协调集群上，为每个"种子节点"添加远程集群名称和 IP 地址（带端口 9300）。在这种情况下，您只有一个种子节点：

```json
curl -k -XPUT -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9250/_cluster/settings' -d '
{
  "persistent": {
    "cluster.remote": {
      "opensearch-ccs-cluster1": {
        "seeds": ["172.31.0.3:9300"]
      }
    }
  }
}'
```
所有 cURL 请求也可以使用 OpenSearch Dashboards Dev Tools 发送。
{: .tip }
下图显示了使用 Dev Tools 的 cURL 请求示例。
![用于配置跨集群搜索远程集群的 OpenSearch Dashboards Dev Tools 请求]({{site.url}}{{site.baseurl}}/images/ccs-devtools.png)

在远程集群上，索引一个文档：

```bash
curl -XPUT -k -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://localhost:9200/books/_doc/1' -d '{"Dracula": "Bram Stoker"}'
```

此时，跨集群搜索可以工作了。您可以使用 `admin` 用户测试它：

```bash
curl -XGET -k -u 'admin:<custom-admin-password>' 'https://localhost:9250/opensearch-ccs-cluster1:books/_search?pretty'
{
  ...
  "hits": [{
    "_index": "opensearch-ccs-cluster1:books",
    "_id": "1",
    "_score": 1.0,
    "_source": {
      "Dracula": "Bram Stoker"
    }
  }]
}
```

要继续测试，在两个集群上创建一个新用户：

```bash
curl -XPUT -k -u 'admin:<custom-admin-password>' 'https://localhost:9200/_plugins/_security/api/internalusers/booksuser' -H 'Content-Type: application/json' -d '{"password":"password"}'
curl -XPUT -k -u 'admin:<custom-admin-password>' 'https://localhost:9250/_plugins/_security/api/internalusers/booksuser' -H 'Content-Type: application/json' -d '{"password":"password"}'
```

然后使用 `booksuser` 运行与之前相同的搜索：

```json
curl -XGET -k -u booksuser:password 'https://localhost:9250/opensearch-ccs-cluster1:books/_search?pretty'
{
  "error" : {
    "root_cause" : [
      {
        "type" : "security_exception",
        "reason" : "no permissions for [indices:admin/shards/search_shards, indices:data/read/search] and User [name=booksuser, roles=[], requestedTenant=null]"
      }
    ],
    "type" : "security_exception",
    "reason" : "no permissions for [indices:admin/shards/search_shards, indices:data/read/search] and User [name=booksuser, roles=[], requestedTenant=null]"
  },
  "status" : 403
}
```

注意权限错误。在远程集群上，创建一个具有适当权限的角色，并将 `booksuser` 映射到该角色：

```bash
curl -XPUT -k -u 'admin:<custom-admin-password>' -H 'Content-Type: application/json' 'https://localhost:9200/_plugins/_security/api/roles/booksrole' -d '{"index_permissions":[{"index_patterns":["books"],"allowed_actions":["indices:admin/shards/search_shards","indices:data/read/search"]}]}'
curl -XPUT -k -u 'admin:<custom-admin-password>' -H 'Content-Type: application/json' 'https://localhost:9200/_plugins/_security/api/rolesmapping/booksrole' -d '{"users" : ["booksuser"]}'
```

两个集群都必须有用户角色，但只有远程集群需要角色和映射。在这种情况下，协调集群处理身份验证（即"此请求是否包含有效的用户凭据？"），而远程集群处理授权（即"此用户可以访问此数据吗？"）。
{: .tip }

最后，重复搜索：

```bash
curl -XGET -k -u booksuser:password 'https://localhost:9250/opensearch-ccs-cluster1:books/_search?pretty'
{
  ...
  "hits": [{
    "_index": "opensearch-ccs-cluster1:books",
    "_id": "1",
    "_score": 1.0,
    "_source": {
      "Dracula": "Bram Stoker"
    }
  }]
}
```

## 裸机/虚拟机设置示例

如果您在裸机服务器上运行 OpenSearch 或使用虚拟机，您可以运行相同的命令，指定 OpenSearch 集群的 IP（或域）。
例如，为了为跨集群搜索配置远程集群，找到远程节点的 IP 或远程集群的域，并运行以下命令：

```json
curl -k -XPUT -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://opensearch-domain-1:9200/_cluster/settings' -d '
{
  "persistent": {
    "cluster.remote": {
      "opensearch-ccs-cluster2": {
        "seeds": ["opensearch-domain-2:9300"]
      }
    }
  }
}'
```
仅指向远程集群上的一个节点 IP 就足够了，因为集群中的所有节点都将作为节点发现过程的一部分被查询。
{: .tip }

您现在可以跨两个集群运行查询：

```bash
curl -XGET -k -u 'admin:<custom-admin-password>' 'https://opensearch-domain-1:9200/opensearch-ccs-cluster2:books/_search?pretty'
{
  ...
  "hits": [{
    "_index": "opensearch-ccs-cluster2:books",
    "_id": "1",
    "_score": 1.0,
    "_source": {
      "Dracula": "Bram Stoker"
    }
  }]
}
```

## Kubernetes/Helm 设置示例
如果您使用 Kubernetes 集群部署 OpenSearch，您需要使用 `LoadBalancer` 或 `Ingress` 配置远程集群。使用以下 [Helm]({{site.url}}{{site.baseurl}}/install-and-configure/install-opensearch/helm/) 示例创建的 Kubernetes 服务是 `ClusterIP` 类型的，只能从集群内部访问；因此，您必须使用外部可访问的端点：

```bash
curl -k -XPUT -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://opensearch-domain-1:9200/_cluster/settings' -d '
{
  "persistent": {
    "cluster.remote": {
      "opensearch-ccs-cluster2": {
        "seeds": ["ingress:9300"]
      }
    }
  }
}'
```

## 代理设置

您可以在运行在代理后面的集群上配置跨集群搜索。有许多方法可以配置反向代理，并有各种代理可供选择。以下示例演示了没有 TLS 终止的基本 NGINX 反向代理配置，尽管有许多代理和反向代理可供选择。要使此示例工作，OpenSearch 必须同时启用传输和 HTTP TLS 加密。有关配置 TLS 加密的更多信息，请参阅[配置 TLS 证书]({{site.url}}{{site.baseurl}}/security/configuration/tls/)。

### 先决条件

要使用代理模式，请满足以下先决条件：

- 确保源集群的节点能够连接到配置的 `proxy_address`。
- 确保代理可以将连接路由到远程集群节点。

### 代理配置

以下是 HTTP 和传输通信的基本 NGINX 配置：

```
stream {
    upstream opensearch-transport {
        server <opensearch>:9300;
    }
    upstream opensearch-http {
        server <opensearch>:9200;
    }
    server {
        listen 8300;
        ssl_certificate /.../{{site.opensearch_version}}/config/esnode.pem;
        ssl_certificate_key /.../{{site.opensearch_version}}/config/esnode-key.pem;
        ssl_trusted_certificate /.../{{site.opensearch_version}}/config/root-ca.pem;
        proxy_pass opensearch-transport;
        ssl_preread on;
    }
    server {
        listen 443;
        listen [::]:443;
        ssl_certificate /.../{{site.opensearch_version}}/config/esnode.pem;
        ssl_certificate_key /.../{{site.opensearch_version}}/config/esnode-key.pem;
        ssl_trusted_certificate /.../{{site.opensearch_version}}/config/root-ca.pem;
        proxy_pass opensearch-http;
        ssl_preread on;
    }
}
```

HTTP 和传输通信的监听端口分别设置为 `443` 和 `8300`。

### OpenSearch 配置

可以使用以下命令将远程集群配置为指向 `proxy`：

```bash
curl -k -XPUT -H 'Content-Type: application/json' -u 'admin:<custom-admin-password>' 'https://opensearch:9200/_cluster/settings' -d '
{
  "persistent": {
    "cluster.remote": {
      "opensearch-remote-cluster": {
        "mode": "proxy",
        "proxy_address": "<remote-cluster-proxy>:8300"
      }
    }
  }
}'
```

请注意[代理配置]({{site.url}}{{site.baseurl}}/search-plugins/cross-cluster-search/#proxy-configuration)部分中先前配置的端口 `8300`。

## 相关文档

- 要在 Event analytics 或 Observability 工作区中使用 PPL 查询远程集群，请参阅[使用可观测性应用进行跨集群搜索]({{site.url}}{{site.baseurl}}/observing-your-data/cross-cluster-search/)。
- 要获取连接到集群的远程集群的信息，请参阅[远程集群信息]({{site.url}}{{site.baseurl}}/api-reference/cluster-api/remote-info/)。
